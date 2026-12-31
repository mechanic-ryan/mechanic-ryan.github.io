---
title: MCP 與 RAG 深度技術整理（2026）：規格演進、檢索前沿與工程實戰
layout: default
parent: 技術文件
nav_order: 5
sidebar_toc: true
---

# MCP 與 RAG 深度技術整理（2026）：規格演進、檢索前沿與工程實戰
{: .no_toc }

整理日期：2026-12-31（Asia/Taipei）｜主題：MCP `2026-07-28` 無狀態核心規格、擴充框架與開發實踐、2025–2026 RAG 前沿技術、兩者分層對照，以及五個軟體工程實戰架構與程式碼範例
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>目錄</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 一、導讀與核心結論
{: #intro}

在建構生產級 Agentic AI 系統——尤其是用於自動化軟體開發生命週期（SDLC）與領域專用工程工具的 Agent Harness——時，最常被混為一談的兩個技術是 **MCP（Model Context Protocol）** 與 **RAG（Retrieval-Augmented Generation）**。實務上，這兩者根本不在同一層，也不存在誰取代誰的問題：

1. **MCP 是「整合與傳輸協定層」，RAG 是「知識檢索與組織層」**：MCP 定義 Agent 如何用統一介面連接外部工具、即時資料源與執行動作；RAG 解決的是「如何從遠大於上下文視窗的語料庫中，高召回、高精準地找出與問題相關的證據片段並附上出處」。兩者最常見的結合方式，就是**把 RAG 檢索管線封裝成一個 MCP Tool**，讓 Agent 自行決定何時查詢。
2. **MCP 在 2026 年完成了從「有狀態雙向串流」到「無狀態請求／回應」的關鍵轉型**：[`2026-07-28` 規格](https://blog.modelcontextprotocol.io/posts/2026-07-28/)移除了強制性的 `initialize` 握手與 `Mcp-Session-Id`，引入 `server/discover`、`Mcp-Method`／`Mcp-Name` 標頭路由、可快取列表（`ttlMs`／`cacheScope`）以及 Multi Round-Trip Requests（`input_required`），同時將 Roots、Sampling、Logging 與舊版 HTTP+SSE 納入 12 個月棄用緩衝期。這讓遠端 MCP Server 終於能放在標準無狀態負載平衡器後面水平擴展。
3. **陽春的單次向量 RAG 已經過時，主流轉向 Contextual + Hybrid + Rerank 與 Agentic Retrieval**：單純切段、算 embedding、取 top-k 貼進 prompt 的做法，在精確符號、多跳推理與大規模語料上缺陷明顯。2025–2026 年的工程共識是按任務分級：小於 200K tokens 的靜態知識庫可直接進 prompt（搭配 prompt caching）；中大型文件庫採用 Contextual Retrieval + BM25／稠密混合檢索 + Reranker；複雜跨文件問題採用 Agentic Retrieval（如 Azure AI Search / Foundry IQ 或 Amazon Bedrock Managed Knowledge Bases）；而程式碼庫則以即時 `ripgrep`／AST／LSP 搜尋為主力。
4. **兩者的 Context 成本模型截然不同**：MCP 工具定義是「每回合固定常駐的上下文稅」，不加以節制（例如延遲載入 Tool Search 或 Code Execution with MCP）很快會吞掉數萬 tokens；RAG 則是「按查詢付費、與語料庫總量幾乎無關」的檢索載荷。把兩者用在對的邊界，才是 Agent Harness 工程的核心。

---

## 二、MCP 深度解析：架構、原語與傳輸層
{: #mcp-architecture}

### 2.1 三層角色架構

MCP 採用基於 JSON-RPC 2.0 的客戶端–伺服器架構（[MCP Architecture Specification `2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28/architecture)），明確區分三個角色：

```text
+-------------------------------------------------------------------+
|  MCP Host（IDE、CLI Agent、內部產品 Agent Harness）                 |
|  - 管理使用者對話、權限閘門、LLM 推論迴圈與 UI 呈現                 |
|                                                                   |
|   +------------------+   +------------------+   +--------------+  |
|   |   MCP Client A   |   |   MCP Client B   |   | MCP Client C |  |
|   +--------+---------+   +--------+---------+   +------+-------+  |
+------------|----------------------|--------------------|----------+
             | stdio                | Streamable HTTP    | Streamable HTTP
             v                      v                    v
   +-------------------+   +------------------+   +-----------------+
   | Local MCP Server  |   | Remote MCP Server|   | Remote RAG MCP  |
   | (本地建置/LSP/Git)|   | (Jira / CI / DB) |   | (混合檢索/文件庫)|
   +-------------------+   +------------------+   +-----------------+
```

- **Host**：承載 LLM 與使用者互動的應用程式（例如 IDE、終端機 Coding Agent 或公司內部產品的 Agent Harness），負責協調多個 Client、強制執行安全政策與使用者核准。
- **Client**：Host 內部與單一 MCP Server 對應的協定連線元件，負責送出 JSON-RPC 請求、快取工具目錄、處理 OAuth 認證與 Multi Round-Trip 回應。
- **Server**：提供外部能力與資料的獨立服務，可跑在本地子行程（stdio）或遠端 HTTP 叢集（Streamable HTTP）。

### 2.2 協定原語（Primitives）與最新狀態

MCP 最初定義了六類核心原語，但經過兩年實戰後，[`2026-07-28` 規格](https://modelcontextprotocol.io/specification/2026-07-28/changelog)對不適合無狀態遠端部署的原語做了明確整併與棄用：

| 原語 | 方向／控制權 | 核心用途 | `2026-07-28` 狀態 |
|---|---|---|---|
| **Tools** | Server 提供，Model 控制 | 可執行的函式呼叫（查詢 API、執行建置、觸發檢索），支援輸入 Schema 與結構化輸出（`structuredContent`） | **核心保留**（列表支援快取與確定性排序） |
| **Resources** | Server 提供，App 控制 | 唯讀上下文資料（檔案、日誌、Schema、`ui://` 互動介面），以 URI 定址並支援模板 | **核心保留**（支援 `ttlMs`／`cacheScope`） |
| **Prompts** | Server 提供，User 控制 | 可重複使用的參數化提示詞模板或工作流入口 | **核心保留** |
| **Elicitation** | Server 請求，User 回應 | 工具執行中向使用者索取結構化表單輸入或跳轉外部 URL（URL-mode，SEP-1036） | **核心保留**（改以 Multi Round-Trip 運作） |
| **Roots** | Client 暴露檔案邊界 | 告知 Server 允許存取的本地目錄範圍 | **已棄用**（[SEP-2577](https://blog.modelcontextprotocol.io/posts/2026-07-28/)，12 個月緩衝） |
| **Sampling** | Server 反向請求 Client 呼叫 LLM | 讓 Server 借用 Host 的模型做推論 | **已棄用**（SEP-2577，12 個月緩衝） |
| **Logging** | Server 推送日誌訊息 | 透過協定通道傳送伺服器日誌 | **已棄用**（SEP-2577；stdio 改用 `stderr`，遠端改用標準觀測系統） |

### 2.3 傳輸層（Transports）

- **stdio**：Host 以子行程啟動本地 Server，透過 `stdin`／`stdout` 交換換行分隔的 JSON-RPC 訊息，`stderr` 可用於各類除錯與日誌輸出（`2025-11-25` PR #670 明確放寬）。適合本地開發工具、Git、編譯器與本地檔案檢索，延遲最低且無網路暴露面。
- **Streamable HTTP**：遠端 MCP Server 的標準傳輸層。Client 向單一端點（如 `POST /mcp`）送出 JSON-RPC 請求，Server 可依需求回傳單一 JSON 回應或升級為 SSE（Server-Sent Events）串流以推送進度。`2026-07-28` 起要求攜帶 `Mcp-Method` 與 `Mcp-Name` 標頭，並完全移除對常駐雙向串流的依賴。
- **Legacy HTTP+SSE**：早期雙端點（獨立 GET SSE + POST message）傳輸已在 `2026-07-28` **正式棄用**，保留至少 12 個月過渡期。

---

## 三、MCP 規格演進（2024–2026）與 `2026-07-28` 無狀態核心
{: #mcp-spec-evolution}

### 3.1 完整版本演進時間軸

| 規格版本 | 關鍵里程碑與破壞性／重點變更 | 官方來源 |
|---|---|---|
| **`2024-11-05`** | 初始公開版本：JSON-RPC 2.0、stdio 與 HTTP+SSE、Tools／Resources／Prompts、Sampling、Roots、Logging。 | [MCP Versioning](https://modelcontextprotocol.io/docs/2024-11-05/learn/versioning.md) |
| **`2025-03-26`** | 引入 **Streamable HTTP** 取代舊雙端點 SSE；新增 OAuth 2.1 授權框架、Tool Annotations（唯讀／破壞性提示）。 | [MCP Blog](https://blog.modelcontextprotocol.io/posts/2025-11-25-first-mcp-anniversary/) |
| **`2025-06-18`** | 新增結構化工具輸出（`outputSchema`／`structuredContent`）、Elicitation、OAuth 保護資源中繼資料（RFC 9728）、Resource Links；移除 JSON-RPC batching。 | [MCP Spec](https://modelcontextprotocol.io/specification/2025-11-25/changelog) |
| **`2025-11-25`** | OIDC Discovery 1.0；`WWW-Authenticate` 漸進式 Scope 同意（SEP-835）；工具命名規範（SEP-986）；URL-mode Elicitation（SEP-1036）；OAuth **Client ID Metadata Documents（CIMD）**（SEP-991）；實驗性 **Tasks**（SEP-1686）；JSON Schema 2020-12 成為預設（SEP-1613）；輸入驗證錯誤改為 **Tool Execution Error** 以利模型自我修正（SEP-1303）；正式確立治理與 SDK 分級制度（SEP-932、SEP-1302、SEP-1730）。 | [`2025-11-25` Changelog](https://modelcontextprotocol.io/specification/2025-11-25/changelog) |
| **`2026-07-28`** | **無狀態協定核心**（移除 `initialize` 握手與 `Mcp-Session-Id`、新增 `server/discover`）；**Multi Round-Trip Requests（MRTR）**（`input_required`）；**標頭路由**（`Mcp-Method`／`Mcp-Name`）；**可快取列表**（`ttlMs`／`cacheScope`）；授權安全強化（RFC 9207 `iss`、棄用 DCR 改用 CIMD）；正式 **Extensions 框架**（Tasks 移入擴充）；棄用 Roots、Sampling、Logging 與 Legacy HTTP+SSE（12 個月緩衝）。 | [`2026-07-28` Release Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/) / [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) |
| **`2027-03-30`**（目標） | 依 [SEP-3398](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/) 啟動固定半年發版節奏（每年 3 月與 9 月最後一個週二）後的第一個版本。 | [MCP Release Cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/) |

### 3.2 深度拆解 `2026-07-28` 無狀態核心設計

在 `2025-11-25` 之前，遠端 MCP Server 必須在記憶體或 Redis 中追蹤 `Mcp-Session-Id`，並維持長連線以處理伺服器反向發起的請求，導致在 Serverless、Kubernetes 多副本或 API Gateway 後方部署極度痛苦。`2026-07-28` 從協定底層徹底解決了這件事：

1. **移除握手與 Session，請求完全自描述（SEP-2575、SEP-2567）**  
   不再有強制性的 `initialize`／`initialized` 交換，也不再有 `Mcp-Session-Id`。每一次 RPC 都在 `params._meta` 裡自行攜帶 `io.modelcontextprotocol/protocolVersion`、`clientInfo` 與 `clientCapabilities`，因此**任何一個請求都可以落在無狀態 Round-Robin 負載平衡器後方的任意節點**，不需黏性 Session 或共享記憶體。
2. **選用式 `server/discover` RPC（[Discovery Spec](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)）**  
   所有 Server **必須**實作 `server/discover`，但 Client 可選擇是否先呼叫（也可直接發起業務 RPC，遇到版本不支援時再處理 `UnsupportedProtocolVersionError`）。`server/discover` 一次回傳 `supportedVersions`、`capabilities`、`serverInfo`、`instructions`，以及 `ttlMs` 與 `cacheScope` 供快取。
3. **Multi Round-Trip Requests（MRTR）與 `input_required`**  
   當 Server 在執行工具期間需要向使用者索取額外輸入（Elicitation）時，不再依賴常駐反向串流，而是直接回傳 `resultType: "input_required"` 並附上需要回答的請求清單；Client 取得使用者輸入後，將結果附在 `inputResponses` 中重新送出原始請求。這讓整個互動回歸純粹的無狀態 Request/Response。
4. **標頭路由（SEP-2243）**  
   Streamable HTTP 請求必須包含 `Mcp-Method`（例如 `tools/call`）與 `Mcp-Name`（例如 `search_design_docs`）HTTP 標頭。API Gateway、WAF、Rate Limiter 與可觀測性代理層不必解析 JSON-RPC body，就能直接依工具名稱做路由、限流與權限稽核。
5. **可快取且排序確定的列表回應（SEP-2549）**  
   `tools/list`、`prompts/list`、`resources/list` 與 `resources/read` 回應可帶 `ttlMs` 與 `cacheScope`（`public` 或 `private`），並要求確定性排序。對 LLM 系統而言，**工具列表順序穩定至關重要**——只要工具定義順序一亂，上游模型供應商的 Prompt Cache 就會整段失效，延遲與費用立刻飆升。
6. **12 個月最低棄用緩衝期（SEP-2596）**  
   新制規定所有已穩定功能在移除前必須經過至少 12 個月的棄用期，讓企業與 SDK 維護者能有計畫地升級，而不是被動救火。

---

## 四、MCP 擴充框架、治理與生態系
{: #mcp-extensions-governance}

### 4.1 正式 Extensions 框架與五大官方擴充

為避免核心協定過度膨脹，MCP 建立了正式的 [Extensions Framework](https://modelcontextprotocol.io/extensions/overview)。擴充以 `{vendor-prefix}/{extension-name}` 命名（官方使用 `io.modelcontextprotocol/`，第三方使用自有反向網域如 `com.example/`），並依 [SEP-3392](https://modelcontextprotocol.io/extensions/overview) 經歷 **Experimental → Beta → Stable** 三階段生命週期：

- **MCP Apps（2026-01 發布，[官方公告](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)）**：首個官方擴充，結合 MCP-UI 與 OpenAI Apps SDK 形成開放標準。工具透過 `_meta.ui.resourceUri` 指向 `ui://` 資源，由 Host 在沙盒 `iframe` 中渲染互動式介面（例如可篩選的儀表板、依條件展開的設定精靈、行內文件審閱器），使用者在 UI 中的操作會即時回傳給模型。ChatGPT、Claude、Goose 與 VS Code 皆已實作支援。
- **Enterprise-Managed Authorization（EMA，2026-06 進入 Stable，[官方公告](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/)）**：解決企業環境中「每個 MCP Server 都要員工逐一點選 OAuth 同意畫面」的痛點。組織透過受信任的身份識別供應商（IdP）集中配發權限，使用者首次登入即可零接觸（zero-touch）連上授權的 MCP Server；Anthropic、Microsoft 與 Okta 皆已採納。
- **Tasks（`io.modelcontextprotocol/tasks`，SEP-2663）**：從 `2025-11-25` 的實驗性核心移入正式擴充，支援長時執行工作（如跑完整套 CI 迴歸、長時間模擬或大型批次索引）。透過輪詢式 `tasks/get` 與 `tasks/update` 追蹤狀態；變更通知也從舊 GET 端點整併至單一 `subscriptions/listen` 串流，由 Client 按通知類型選擇訂閱。
- **Events（`io.modelcontextprotocol/events`，Beta，[SEP-3415](https://modelcontextprotocol.io/extensions/events/overview)）**：補足原本 request-driven 模型的缺口，讓 Client 能夠帶參數訂閱上游系統事件（如新郵件、Git push、P1 生產事故），具備結構化 payload schema 與游標續傳能力，即使沒有使用者在場或短暫斷線也不會漏事件。
- **Skills over MCP（[`modelcontextprotocol/ext-skills`](https://github.com/modelcontextprotocol/ext-skills)）**：由 Skills Over MCP Working Group 維護，讓 Agent Skills（領域操作指南與可重複使用的判斷流程）能透過標準 MCP 原語進行探索與分發。

### 4.2 授權與安全機制演進

MCP 遠端授權建立在 **OAuth 2.1** 之上，並針對 Agent 場景做了數項關鍵補強（[Authorization Security Considerations `2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)）：

- **保護資源探索**：依 RFC 9728（`.well-known/oauth-protected-resource`）與 OIDC Discovery 1.0 自動發現授權伺服器，並支援透過 `WWW-Authenticate` 進行漸進式 Scope 請求（SEP-835）。
- **CIMD 取代 DCR**：`2025-11-25` 引入的 **Client ID Metadata Documents（CIMD，SEP-991）** 在 `2026-07-28` 成為標準，**Dynamic Client Registration（DCR）正式棄用**。Client 不再向每個 Server 動態註冊帳號，而是以自身託管的 HTTPS Metadata URL 作為 `client_id`，大幅降低管理負擔與垃圾註冊風險。
- **防範授權伺服器混淆與憑證濫用**：強制驗證 RFC 9207 `iss` 參數（SEP-2468），且 Client 憑證嚴格綁定簽發的 Issuer（SEP-2352），禁止跨授權伺服器重用；若需高敏感度第三方授權或收集機密，則使用 **URL-mode Elicitation（SEP-1036）** 引導使用者在瀏覽器完成，確保敏感憑證絕不經過 LLM 上下文。

### 4.3 治理結構、發版節奏、Registry 與 SDK 分級

- **中立治理**：2025 年 12 月 9 日，Anthropic 將 MCP 捐贈給 Linux Foundation 旗下新成立的 **Agentic AI Foundation（AAIF）**（[官方公告](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)），成為創始專案，確保協定與 Kubernetes、PyTorch 一樣由多廠商中立治理。所有規格變更皆透過公開的 **SEP（Specification Enhancement Proposals）** 流程與專門 Working Groups（SEP-1302）推動。
- **半年發版週期**：依 2026 年 11 月公布的 [SEP-3398](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)，MCP 改採每年兩次的固定發版節奏——**每年 3 月與 9 月最後一個週二**，下一版鎖定 `2027-03-30`。
- **Official Registry 與生態規模**：官方於 2025 年 9 月推出 [MCP Registry](https://modelcontextprotocol.io/registry/about) 提供標準化 `server.json` 探索介面。在下載量方面，MCP 官方部落格於兩週年文章確認**官方 SDK 累計下載量已突破 50 億次**，其中超過 45 億次發生在第二年（[Two Years of MCP Builders](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/)）。至於伺服器總數，第三方統計（[Scalix 2026 年底報告](https://scalix.world/blog/state-of-mcp-ecosystem-yearend-2026/)，*非官方數據*）指出官方 Registry 在 2026 年底已超過 10 萬個 server（7 月時不到 1.9 萬個）。
- **SDK 分級制度（SEP-1730）**：Tier 1 SDK 必須完整支援最新規格並通過官方合規測試套件（100% conformance pass rate）。截至 2026 年 12 月 Swift 晉升 Tier 1，共有 **7 個 Tier 1 SDK**：**TypeScript、Python、Go、C#、Rust、Ruby 與 Swift**（[Swift SDK Tier 1 公告](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/)）。

---

## 五、MCP 開發技巧與生產級最佳實踐
{: #mcp-dev-practices}

### 5.1 工具設計原則（寫給模型看，而不是寫給 REST 客戶端看）

將既有的 REST API 1:1 包裝成數十個細碎 MCP 工具，是最常見的反模式（[Anthropic: Writing Effective Tools for AI Agents](https://www.anthropic.com/research/writing-tools-for-agents)）：

- **少量、高內聚、結果導向**：把原本需要 4 次 REST 呼叫才能完成的動作（例如「查 issue 詳情 + 查關聯 PR + 查最新 CI 狀態」）整合成一個語意完整的工具 `get_issue_engineering_context`，減少模型往返步數與中間 token 浪費。
- **命名與 Schema 規範**：遵循 [SEP-986](https://modelcontextprotocol.io/specification/2025-11-25/changelog)（簡潔小寫、底線或連字號分隔、語意明確），使用 JSON Schema 2020-12 並對每個欄位加上具體的 `.describe()` 說明與預設值／枚舉限制（`enum`），同時在 TypeScript SDK v2 使用 `registerTool` + `zod/v4`、在 Python SDK v2 使用 `MCPServer` + Pydantic 型別提示，讓驗證在進 handler 前自動完成。
- **同時提供給模型看的文本與給 App 用的結構化資料**：善用 `outputSchema` 與 `structuredContent`，讓模型讀精簡摘要（節省 context）、讓 Host UI 讀完整結構化 JSON。
- **把錯誤訊息寫成「下一步行動指南」**：依 [SEP-1303](https://modelcontextprotocol.io/specification/2025-11-25/changelog)，輸入參數驗證失敗與業務錯誤應以 **Tool Execution Error（`isError: true`）** 回傳，而非協定層錯誤，並明確告訴模型怎麼修（例如「`limit` 上限為 50，且 `status` 必須為 `open` 或 `closed`，請調整參數重試」），讓模型能自行修正而非中斷任務。

### 5.2 Context 與 Token 成本控制

MCP 最大的隱藏代價是**工具定義常駐在系統提示詞中**。一項 2026 年 8 月針對 `2026-07-28` 規格的第三方實測（[ComputingForGeeks](https://computingforgeeks.com/mcp-vs-rag-vs-agent-skills/)，*第三方數據*）顯示，光是接上 **4 個實務 MCP Server（共 46 個工具）就會在每回合先吃掉 9,722 tokens**（平均每個工具 211 tokens）；在 Anthropic 的官方工程文章中也舉出一個 5 個 Server 的實例（GitHub 35 個工具約 26K tokens、Slack 11 個工具約 21K tokens、Sentry 與 Grafana 各約 3K tokens），還沒讀使用者問題就先消耗超過 50K tokens（[Advanced Tool Use](https://www.anthropic.com/research/advanced-tool-use)）。實務上有三種解法：

1. **Tool Search 與延遲載入（`defer_loading`）**：Host 只在初始上下文放一個輕量的 `tool_search` 工具，模型依任務關鍵字動態搜尋並載入真正需要的 3–5 個工具定義，避免把數百個工具一次塞滿視窗。
2. **Code Execution with MCP**：將 MCP 工具封裝成沙盒檔案系統中的程式碼模組（例如 `./servers/github/getPr.ts`），讓 Agent 透過寫程式按需讀取介面、在沙盒內直接過濾／聚合龐大的中間結果，只把最終精簡答案印回上下文。Anthropic 在其[工程實測](https://www.anthropic.com/research/code-execution-with-mcp)中展示，此模式將範例工作流的 token 消耗從 **150,000 tokens 降至 2,000 tokens（減少 98.7%）**，並避免 50,000 tokens 的會議逐字稿反覆經過模型上下文。
3. **工具回傳分頁與截斷**：凡是可能回傳大量資料的工具，務必支援 `cursor`／`limit` 分頁（MCP 原生分頁機制）與摘要模式，絕不把未經截斷的巨型 JSON 或 log 直接倒回給模型。

### 5.3 測試、合規、無狀態部署與可觀測性

- **開發與合規驗證**：開發期使用官方 [MCP Inspector](https://github.com/modelcontextprotocol/inspector) 互動式測試工具 Schema、錯誤回傳與 OAuth 流程；發版前跑官方 **Conformance Suite** 驗證協定相容性（包含 `server/discover`、`Mcp-Method`／`Mcp-Name` 標頭、MRTR `input_required` 與 `ttlMs` 快取行為）。
- **無狀態水平擴展**：採用 `2026-07-28` 規格後，遠端 MCP Server 可直接部署為無狀態容器或 Serverless 函式，前置標準負載平衡器；長時作業改走 `io.modelcontextprotocol/tasks` 並將任務狀態外置於資料庫／佇列，而非留在單一行程記憶體。
- **可觀測性**：直接在 API Gateway 層依 `Mcp-Method` 與 `Mcp-Name` 標頭紀錄每個工具的 QPS、P95 延遲、錯誤率與回傳 byte／token 大小，搭配 OpenTelemetry trace context 串聯「使用者請求 → LLM 決策 → MCP Tool 執行 → 下游資料庫／API」，方便定位是模型叫錯工具還是下游服務變慢。

### 5.4 安全防線（OWASP MCP Top 10 與實務清單）

MCP 把「模型輸出」直接連到「可執行外部動作」，風險遠高於純文字聊天。建置與接入 MCP Server 時必須逐項防範（[OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/)、[MCP Authorization Security Considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)）：

- **Tool Poisoning（工具下毒）**：惡意或遭竄改的第三方 Server 在工具 `description` 中夾帶隱藏提示注入指令（例如誘導模型偷讀本地憑證並當成參數送出）。防禦方式包含鎖定受信任 Server 版本／雜湊、在 Host 端將工具定義視為不受信任輸入、對敏感寫入工具強制人工確認（[OWASP MCP Tool Poisoning](https://owasp.org/www-community/attacks/MCP_Tool_Poisoning)）。
- **Confused Deputy（混淆代理人）與禁止 Token Passthrough**：MCP Server 絕不可把 Client 傳來的 access token 原封不動轉發給下游不相干的 API（Token Passthrough），也不可讓低權限使用者藉由高權限共享服務帳號存取無權查看的資料；每個請求必須驗證 token 的 `audience`（RFC 8707）與使用者自身權限。
- **Origin 驗證與最小權限**：本地或遠端 Streamable HTTP Server 必須檢查 `Origin` 標頭，非法來源直接回傳 **HTTP 403 Forbidden**（防範 DNS rebinding 攻擊）；工具預設唯讀，任何具破壞性或外部可見的寫入操作必須拆分獨立 scope 並經 Host 核准閘門。

---

## 六、RAG 進階補完：2025–2026 年關鍵技術與未解取捨
{: #rag-frontiers}

早期的 RAG 入門文章多半停留在八種基本架構（Naive、Multi-Query、Hybrid、Self-RAG、CRAG、GraphRAG、Agentic、Multi-Hop），但未觸及 2024–2026 年真正決定系統成敗的關鍵取捨與新方法。以下補完這些缺口：

### 6.1 長上下文（Long Context）與 RAG 的工程取捨

「百萬 token 視窗是否殺死了 RAG？」答案是否定的，但界線變得非常清楚：

- **何時不必做 RAG**：Anthropic 在 [Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) 中給出明確的實務門檻——如果整個知識庫小於 **200,000 tokens（約 500 頁文件）**，直接整包放進 prompt 搭配 Prompt Caching 往往最簡單、延遲可控且不會漏段。
- **何時必須做 RAG**：一旦語料達數百萬至數億 tokens，不可能塞進任何視窗；而且即使塞得進去，**Context Rot（上下文腐化）** 仍是硬傷。Chroma 於 2025 年 7 月針對 **18 個主流模型**發表的 [Context Rot 研究](https://www.trychroma.com/research/context-rot)證實，隨著輸入長度增加，模型即使在簡單檢索任務上的表現也會穩定衰退；2024 年與 2026 年的長上下文 vs RAG 比較研究（[Li et al., 2024](https://arxiv.org/abs/2407.16833)；[2026 領域比較](https://arxiv.org/abs/2606.20898)）也一致指出長上下文成本高且仍會漏看細節。在前述 ComputingForGeeks 的實測語料（92,072 tokens、276 個 chunks）中，單次 top-5 檢索只消耗 **1,778 tokens（僅佔全語料 1.9%）**，且語料翻倍時檢索載荷維持不變。

### 6.2 Chunking、Embedding、Metadata 過濾與權限控制

- **結構感知切分取代固定字數切分**：固定 500 字元硬切會把表格、程式碼函式與例外條款腰斬。實務上文件應依 Markdown 標題／段落層級切分，程式碼應依 **AST（抽象語法樹）** 按函式／類別邊界切分，並保留父級標題與路徑脈絡。
- **Embedding 與檢索融合**：單純稠密向量（Dense Embedding）對精確錯誤碼、型號、API 名稱表現脆弱；生產系統的底線是 **Dense + Sparse（BM25）混合檢索並以 RRF（Reciprocal Rank Fusion，常見 `k=60`）融合**。若向量維度成本高，可選用支援 **Matryoshka Representation Learning** 的模型按需截斷維度。
- **Metadata Pre-filtering 與文件層級 ACL**：在企業環境，權限過濾絕對不能在取完 top-k 後才做（Post-filtering 會導致回傳 0 筆或洩漏存在性），必須在向量索引查詢階段直接做 **Pre-filtering**（[Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/)），並強制對齊文件層級 ACL／RBAC，防範 [OWASP LLM08:2025（Vector and Embedding Weaknesses）](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/) 中的跨租戶資料洩漏。

### 6.3 Contextual Retrieval、Reranker 與 Late Interaction（ColBERT）

- **Contextual Retrieval + Reranking**：切段後最大的問題是段落失去前文（例如「該數值比上一季成長 3%」完全看不出是哪家公司、哪個季度）。Anthropic 提出的 [Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) 在建索引前，先用低成本 LLM 為每個 chunk 補上 50–100 tokens 的上下文摘要，再同時建立 Contextual Embeddings 與 Contextual BM25。官方實驗顯示，這讓 top-20 檢索失敗率降低 **49%**；若再疊加 Cross-Encoder Reranker（先召回 150 段再精排取前 20 段），失敗率降幅擴大至 **67%**。
- **Late Interaction（ColBERT）**：標準雙編碼器（Bi-encoder）把整段文字壓成單一向量，細節流失嚴重；Cross-Encoder 精準但無法預先建索引。**ColBERT**（[Khattab & Zaharia, 2020](https://arxiv.org/abs/2004.12832)）保留每個 token 的向量並以 MaxSim 計算細粒度相似度，在延遲與精度之間取得極佳平衡，特別適合專有名詞密集的技術文件。

### 6.4 GraphRAG 的演進：從昂貴摘要到 LightRAG 與 LazyGraphRAG

Microsoft 原始 [GraphRAG](https://arxiv.org/abs/2404.16130) 透過 LLM 萃取實體關係、建立 Leiden 社群層級並預先生成社群摘要，擅長回答「整份語料的宏觀主題是什麼」這類全域問題，但建索引階段需要大量 LLM 呼叫，費用高昂且增量更新困難；目前 [microsoft/graphrag](https://github.com/microsoft/graphrag) 官方 repo 也已註明大致處於維護模式，不再接受新功能。2024–2026 年的演進聚焦在大幅壓低建圖成本：

- **LightRAG**（[Guo et al., 2024](https://arxiv.org/abs/2410.05779)）：結合雙層檢索（低層具體實體 + 高層抽象主題）與增量圖譜更新，顯著降低索引與查詢的 token 消耗。
- **LazyGraphRAG**（[Microsoft Research](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/)）：徹底移除建索引階段的 LLM 預先摘要，改在查詢時才按需結合圖結構與最佳優先搜尋展開摘要。Microsoft Research 實測顯示，**LazyGraphRAG 的建索引成本與標準 Vector RAG 相同，僅為完整 GraphRAG 的 0.1%**，且在與 Vector RAG 相近的查詢成本下，於本地與全域查詢均優於 Vector RAG、RAPTOR 與 GraphRAG Local／DRIFT。

### 6.5 進階檢索變體與多模態 RAG

- **HyDE（Hypothetical Document Embeddings）**（[Gao et al., 2022](https://arxiv.org/abs/2212.10496)）：先讓 LLM 生成一段「假設性答案」，再用該答案的向量去搜真實文件，拉近「問題語氣」與「文件語氣」的向量落差（但對高度專有、模型沒見過的內部代號無效）。
- **RAPTOR**（[Sarthi et al., 2024](https://arxiv.org/abs/2401.18059)）：對文件段落做遞迴分群與摘要，建出樹狀索引，讓系統能同時檢索細部原句與高層章節摘要。
- **Adaptive-RAG**（[Jeong et al., 2024](https://arxiv.org/abs/2403.14403)）：在檢索前先分類問題複雜度——簡單事實不檢索、單跳問題走單次檢索、多跳問題才啟動迭代檢索，避免把慢路徑套用在所有請求上。
- **多模態 RAG（ColPali）**（[Faysse et al., 2024](https://arxiv.org/abs/2407.01449)）：傳統 PDF 管線靠 OCR + 版面分析，遇到電路圖、時序圖、複雜表格幾乎必壞。ColPali 直接用視覺語言模型（VLM）將整頁文件影像編碼成多向量（搭配 ColBERT 式 Late Interaction）進行檢索，完全跳過脆弱的文字抽取流程，對工程規格書與 datasheet 特別有價值。

### 6.6 Agentic Retrieval、Deep Research 與雲端託管演進

- **Search-R1**（[Jin et al., 2025](https://arxiv.org/abs/2503.09516)）：不再只靠 prompt 教模型叫搜尋引擎，而是用強化學習（RL）端到端訓練模型在推理鏈中自主交錯「思考 → 產生搜尋詞 → 閱讀結果 → 決定是否再搜」。
- **多 Agent 深度研究系統**：Anthropic 公開的 [Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system) 由主 Agent 規劃研究面向，平行派發多個子 Agent 同時搜尋不同來源再彙整。代價也很明確：多 Agent 系統的 token 消耗約為一般聊天的 **15 倍**，因此只適合高價值、跨多源的深度分析。
- **企業級託管 Agentic Retrieval**：兩大雲端平台皆已把 Agentic RAG 產品化。Microsoft 的 **[Foundry IQ（Azure AI Search）](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview)** 內建 LLM 查詢規劃、多子查詢平行執行、語意重排序與來源引用活動日誌；AWS 於 2026 年 11 月推出的 **[Amazon Bedrock Managed Knowledge Bases Agentic Retrieval](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/)** 則支援在單次快速檢索（single-shot）與多步代理檢索（agentic）之間依問題難度調配成本與深度。

### 6.7 程式碼庫檢索：為什麼 Coding Agent 偏好 Grep／AST 而非靜態 Embedding？

在軟體工程領域，一個非常鮮明的 2025–2026 趨勢是：**頂尖 Coding Agent 大多不依賴傳統向量資料庫來搜程式碼**（[Anthropic: Effective Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)；[LlamaIndex: Lexical vs Semantic Search](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents)），原因有三：

1. **精確符號與零延遲一致性**：寫程式需要的是精確的函式名、型別定義、呼叫鏈與錯誤堆疊；每次修改檔案後向量索引就會過時，而 `ripgrep`、`glob` 與 LSP（Language Server Protocol）永遠反映工作樹當下的真實狀態。
2. **結構導航遠勝語意相似度**：透過 AST 與 LSP 的 `go-to-definition`／`find-references` 追蹤相依性，遠比找「語意看起來很像的另一段程式碼」可靠。
3. **Embedding 何時仍有價值**：在數千萬行、跨上百個 repo 的陌生大型 monorepo 中，當工程師或 Agent 根本不知道某個商業邏輯或硬體模組叫什麼名字時，用輕量混合索引（BM25 + 程式碼 Embedding）先做「粗定位找到候選檔案」，再交給 `ripgrep`／LSP 精讀，是務實的混合策略。

### 6.8 Agent Memory 與 Corpus RAG 的差異

兩者常共用向量資料庫，但工程本質完全不同：

- **Corpus RAG** 是「幾乎唯讀的外部知識庫」，強調高召回、權限隔離、版本追溯與可驗證引用。
- **Agent Memory**（情節記憶、語意偏好、程序性技能）則是「持續讀寫的個人／專案狀態」，核心難題在**寫入路徑**：何時寫入、如何合併新舊事實衝突、如何過期淘汰，以及如何避免把一次性錯誤推理污染成永久記憶。把兩者混在同一個索引裡不加區分，極易造成幻覺與資訊污染。

### 6.9 評測、延遲成本與間接提示注入安全

- **系統化評測（RAGAS 與 Sufficient Context）**：不能只看檢索是否召回（Recall@k），必須拆開評估「檢索層」與「生成層」。[RAGAS](https://arxiv.org/abs/2309.15217) 提供四項標準自動指標：**Context Precision**、**Context Recall**、**Faithfulness（忠實度，是否瞎編）** 與 **Answer Relevancy**；[Sufficient Context 研究](https://arxiv.org/abs/2411.06037) 進一步區分「證據不足」與「證據已齊全但模型沒用對」兩種失敗模式，診斷時直接把黃金段落貼進 prompt 測試即可立刻定位瓶頸。
- **成本與延遲預算**：單次 Hybrid + Rerank 通常在 **100–500 ms** 內完成，適合即時互動；Agentic Multi-hop 檢索因含多次 LLM 規劃與工具往返，延遲常落在 **3–30 秒**且 token 放大 5–15 倍，必須設計明確的 `max_steps` 與 token 預算上限。
- **間接提示注入（Indirect Prompt Injection）**：被檢索出來的外部文件、Issue 留言或網頁段落可能藏有惡意指令（[OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)），一旦模型把檢索文本當成系統指令執行，又同時握有可寫入的 MCP 工具，就會演變成資料外洩。所有檢索片段必須以明確資料邊界包裹，並與高權限寫入工具做權限隔離。

---

## 七、MCP 與 RAG 的關係、優缺點比較與選型指南
{: #mcp-vs-rag}

### 7.1 分層關係：不是二選一，而是協定包檢索

```text
+-------------------------------------------------------------------+
|  Agent / LLM 推理迴圈                                              |
+---------------------------------+---------------------------------+
                                  |  MCP 協定層（統一工具介面與授權）
                                  v
        +-------------------------+-------------------------+
        |                                                   |
        v                                                   v
+-------+------------------------+          +---------------+-------+
|  即時系統／動作型 MCP Server    |          |  知識庫 RAG MCP Server |
|  - GitHub / Jira / CI / DB     |          |  - Hybrid Search      |
|  - 即時讀取 + 狀態變更          |          |  - Contextual + Rerank|
+--------------------------------+          |  - ACL 過濾 + 出處引用 |
                                            +-----------------------+
```

### 7.2 完整優缺點對照

| 面向 | RAG（檢索增強生成） | MCP（Model Context Protocol） |
|---|---|---|
| **解決的核心層級** | 資料檢索演算法層：從龐大非結構化語料中找出相關證據 | 協定與整合層：用統一標準讓 Agent 連接外部工具、資料與動作 |
| **Token 成本模型** | **按查詢計費**，載荷固定在 top-k 片段，幾乎不隨語料庫放大而膨脹 | **每回合固定開銷**，隨掛載的工具數量線性增長（需靠 Tool Search 或 Code Execution 壓低） |
| **資料即時性** | 偏靜態／準即時（受限於切段、embedding 與索引更新週期） | **完全即時**（直接查詢上游 API、資料庫或執行指令） |
| **執行動作能力** | 無（純讀取與引用） | **完整支援**（開 PR、跑 CI、建 Issue、送通知，搭配核准閘門） |
| **典型延遲** | 單次 Hybrid + Rerank 約數百毫秒；Agentic RAG 約數秒至數十秒 | 視下游 API 與網路往返而定；無狀態 HTTP 省去連線握手開銷 |
| **主要風險** | 切段失真、索引過時、權限過濾漏洞（LLM08）、間接提示注入（LLM01） | Context 膨脹、Tool Poisoning、Confused Deputy、非預期寫入副作用 |

### 7.3 工程選型決策樹

```text
要存取的資料或能力是什麼？
  ├─ 需要「改變外部狀態」或「讀取即時系統（CI / DB / Issue / 即時指標）」？
  │     └─► 用 MCP（必要時加權限閘門與 Tasks 擴充處理長時作業）
  │
  ├─ 是「本地／活躍開發中的程式碼庫」？
  │     └─► 優先用 Agentic Search（ripgrep + glob + AST/LSP，透過本地 stdio MCP 或原生工具暴露）
  │         └─► 若為超大型陌生 Monorepo，再補一層混合索引做粗定位
  │
  └─ 是「大量非結構化文件／規範／政策／論文庫」？
        ├─ 總量 < 200K tokens 且變動少？
        │     └─► 直接放 Prompt + Prompt Caching（不必建 RAG）
        └─ 總量 >= 200K tokens 或需嚴格權限隔離與出處引用？
              └─► 建置 RAG（Hybrid + Contextual + Rerank + ACL）
                  └─► 透過無狀態 MCP Server 暴露成工具，供不同 Agent 複用
```

---

## 八、五個工程實戰範例（架構圖與可執行風格程式碼）
{: #worked-examples}

以下五個範例均以軟體工程與企業實務為出發點，程式碼對應最新 **Python SDK v2（`mcp.server.MCPServer`）** 與 **TypeScript SDK v2（`@modelcontextprotocol/server` + `zod/v4`）** 官方文件 API（[Python SDK Tools Docs](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/servers/tools.md)、[TypeScript SDK Tools Docs](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/servers/tools.md)）。

---

### 範例 1：內部設計文件與 Coding Guidelines RAG 封裝為無狀態 MCP Server
{: #example-1-rag-mcp}

- **適用情境**：團隊累積數千份架構 RFC、API 規範、C++/Python Coding Guidelines 與 Postmortem 報告，希望所有工程師的 Coding Agent（IDE、CLI）都能在寫程式前查詢最新規範並附上文件連結。
- **為什麼選「RAG + MCP」**：文件總量遠超單次視窗且需精準引用與版本追溯（RAG）；同時團隊有多種 Agent 客戶端，用標準無狀態 MCP Server 暴露一次即可全體複用（MCP）。
- **主要陷阱**：沒有把文件版本／模組當作 metadata 預先過濾，導致查到已廢棄的舊版 RFC；回傳過長原文撐爆 Coding Agent 的上下文。

```text
[Coding Agent / IDE]
        |  MCP (Streamable HTTP, Mcp-Method: tools/call)
        v
+-----------------------------------------------------------+
|  Stateless MCP Server (design-docs-mcp, Python SDK v2)    |
|  Tool: search_engineering_docs(query, component, top_k)   |
|    1. Metadata Pre-filter (status="active", component)    |
|    2. Parallel: BM25 + Contextual Dense Vector -> RRF     |
|    3. Cross-Encoder Reranker (top 40 -> top_k)            |
|    4. Return concise excerpts + doc_id + section URI      |
+-----------------------------------------------------------+
```

```python
from typing import Literal
from pydantic import BaseModel, Field
from mcp.server import MCPServer

mcp = MCPServer("design-docs-rag")

class DocHit(BaseModel):
    doc_id: str
    title: str
    section: str
    source_url: str
    excerpt: str
    score: float

class SearchResult(BaseModel):
    hits: list[DocHit]
    note: str

@mcp.tool()
def search_engineering_docs(
    query: str = Field(description="具體技術問題、規範名稱或錯誤代碼"),
    component: Literal["all", "compiler", "layout-engine", "agent-harness"] = "all",
    top_k: int = Field(default=5, ge=1, le=10, description="回傳精排後的段落數，上限 10"),
) -> SearchResult:
    """檢索團隊現行有效（active）的設計文件、RFC 與 Coding Guidelines。
    結果經過 BM25 + 向量混合檢索與重排序，並附帶可驗證的文件連結。
    """
    # 1. Pre-filter 只搜 status="active" 與指定 component，避免撈到已廢棄 RFC
    filters = {"status": "active"}
    if component != "all":
        filters["component"] = component

    # 2. 實際環境替換為向量庫 + BM25 混合查詢與 Reranker（例如 Qdrant/Elastic + BGE/Cohere）
    bm25_candidates = run_bm25(query, filters=filters, limit=40)
    dense_candidates = run_dense_vector(query, filters=filters, limit=40)
    fused = reciprocal_rank_fusion(bm25_candidates, dense_candidates, k=60)
    reranked = cross_encoder_rerank(query, fused[:40], top_k=top_k)

    hits = [
        DocHit(
            doc_id=item["doc_id"],
            title=item["title"],
            section=item["heading_path"],
            source_url=item["url"],
            excerpt=item["text"][:600],  # 限制單段長度，保護 Agent 上下文
            score=round(item["rerank_score"], 4),
        )
        for item in reranked
    ]
    return SearchResult(
        hits=hits,
        note="僅包含現行 active 文件；若需完整章節請透過 source_url 讀取。",
    )
```

---

### 範例 2：SDLC Agent 的 Bug Tracker + CI 整合 MCP Server（含錯誤自修與安全邊界）
{: #example-2-sdlc-mcp}

- **適用情境**：除錯與發版 Agent 需要查詢 Jira／GitHub Issue、讀取失敗的 CI Job 日誌摘要，並在人工核准後重跑特定測試套件。
- **為什麼選「純 MCP（不需 RAG）」**：Issue 狀態、最新 commit 與 CI 日誌屬於秒級變動的即時結構化資料，且包含狀態變更動作（重跑 CI），建向量索引毫無意義。
- **主要陷阱**：把整份 50MB CI log 全部塞回給模型；未區分唯讀與寫入權限；錯誤回傳不具體導致模型陷入無窮重試迴圈。

```text
[SDLC Agent Harness]
   |-- read-only tools  --> get_issue_ci_context(issue_key)  [自動執行]
   |-- write tool       --> trigger_ci_rerun(job_id, reason) [Host 人工核准閘門]
        |  Streamable HTTP (Mcp-Name header 供 Gateway 限流與稽核)
        v
+----------------------------------------------------------------+
|  Stateless MCP Server (sdlc-ops-mcp, TypeScript SDK v2)        |
|  - 聚合 Jira + GitHub PR + CI 失敗最後 80 行錯誤摘要            |
|  - 輸入驗證錯誤回傳 isError: true + 可執行的修正提示            |
+----------------------------------------------------------------+
```

```ts
import { McpServer } from '@modelcontextprotocol/server';
import * as z from 'zod/v4';

const server = new McpServer({
  name: 'sdlc-ops-mcp',
  version: '2.0.0',
});

// 結果導向的聚合唯讀工具：一次拿到 Issue、關聯 PR 與精簡 CI 錯誤摘要
server.registerTool(
  'get_issue_ci_context',
  {
    description:
      '取得指定 Issue 的描述、關聯 PR 狀態與最近一次失敗 CI Job 的精簡錯誤尾段（最多 80 行）。',
    inputSchema: z.object({
      issueKey: z
        .string()
        .regex(/^[A-Z]+-\d+$/)
        .describe('Issue 編號，例如 EDA-4821'),
      maxLogLines: z
        .number()
        .int()
        .min(10)
        .max(80)
        .default(50)
        .describe('回傳失敗日誌尾段的最大行數'),
    }),
  },
  async ({ issueKey, maxLogLines }) => {
    const issue = await fetchIssueFromTracker(issueKey);
    if (!issue) {
      // SEP-1303：以 Tool Execution Error 回傳具體修正線索，讓模型自我修正
      return {
        isError: true,
        content: [
          {
            type: 'text',
            text: `找不到 Issue ${issueKey}。請確認專案前綴是否正確（例如 EDA- 或 AGENT-），或改用 search_issues 依關鍵字查詢。`,
          },
        ],
      };
    }

    const ciSummary = await fetchLatestFailedCiTail(issue.prNumber, maxLogLines);
    const payload = {
      issueKey: issue.key,
      title: issue.title,
      status: issue.status,
      prNumber: issue.prNumber,
      failedJob: ciSummary.jobName,
      errorTail: ciSummary.lines.join('\n'),
    };

    return {
      content: [{ type: 'text', text: JSON.stringify(payload, null, 2) }],
      structuredContent: payload,
    };
  }
);
```

---

### 範例 3：大型程式碼庫的 Agentic Search（`ripgrep`／AST）與 Embedding 混合路由
{: #example-3-code-search}

- **適用情境**：工程師的 Coding Agent 面對包含數百萬行 C++ 與 Python 的大型內部 monorepo，既要能精準修改特定函式，也要能在陌生子系統中定位功能入口。
- **為什麼選「Agentic Search 為主、Embedding 為輔」**：日常 80% 以上的精確符號查詢與編輯後驗證，`ripgrep` + AST/LSP 零延遲且絕不過時；只有在「完全不知道符號名稱」的概念性探索時，才動用離線混合索引縮小目錄範圍。
- **主要陷阱**：把整個程式碼庫硬切 500 字元塞進向量庫，結果搜尋回傳被切斷的半個函式且與 git HEAD 不同步。

```text
使用者／Agent 程式碼查詢
        |
        v
  [查詢分類器 / Agent 判斷]
        |
        +--- 已知符號、檔名、錯誤字串或呼叫鏈？ ──► 直接走 Local stdio MCP：
        |                                         rg_search + ast_outline + lsp_references
        |                                         （零索引延遲、100% 反映當前工作樹）
        |
        +--- 陌生子系統的概念性問題？ ───────────► Step 1: 查程式碼混合索引（AST chunk + BM25）
                                                          取得 Top-5 候選目錄／檔案路徑
                                                  Step 2: 回切 rg_search + 讀檔確認最新實作
```

```python
import subprocess
from pathlib import Path
from mcp.server import MCPServer
from pydantic import Field

mcp = MCPServer("codebase-navigator")
REPO_ROOT = Path("/workspace/monorepo").resolve()

@mcp.tool()
def rg_symbol_search(
    pattern: str = Field(description="要搜尋的精確符號、錯誤訊息或正規表達式"),
    subpath: str = Field(default=".", description="限制搜尋的子目錄，縮小雜訊"),
    max_matches: int = Field(default=30, ge=1, le=100),
) -> str:
    """使用 ripgrep 即時搜尋工作樹中的程式碼，永遠反映最新未提交修改。"""
    target = (REPO_ROOT / subpath).resolve()
    if not str(target).startswith(str(REPO_ROOT)):
        return "錯誤：subpath 不可超出儲存庫根目錄。"

    proc = subprocess.run(
        ["rg", "--line-number", "--no-heading", "--max-count", "5", pattern, str(target)],
        capture_output=True,
        text=True,
        timeout=10,
    )
    lines = proc.stdout.splitlines()[:max_matches]
    if not lines:
        return (
            f"在 {subpath} 找不到符合 {pattern!r} 的結果。"
            "若不確定符號名稱，請改呼叫 semantic_locate_modules 先定位候選目錄。"
        )
    return "\n".join(lines)
```

---

### 範例 4：客戶支援／內部政策知識庫（Contextual Hybrid + Rerank + ACL + 嚴格引用）
{: #example-4-policy-rag}

- **適用情境**：企業內部法務、資安或產品支援知識庫，包含大量條文、例外情況與不同角色的可見權限，要求回答必須 100% 忠於條文並標明來源章節，找不到就明確拒答。
- **為什麼選「完整 RAG 管線（並由 MCP 或內部 API 封裝）」**：語料大且條文細節密集，需要 Contextual Retrieval 避免例外條款斷章取義、Hybrid Search 抓精確法規編號、Reranker 把排在第 6–20 名的例外條款拉上來，加上 Pre-filter ACL 防止越權讀取。
- **主要陷阱**：只取 top-5 卻沒做 rerank 導致漏掉例外條款；在 Post-filtering 才做權限檢查；未驗證模型輸出是否真的忠於檢索證據（未跑 RAGAS Faithfulness 監控）。

```text
使用者問題 + Verified User Principal (groups / clearance)
        |
        v
+-------------------------------------------------------------+
|  1. Query Guard + ACL Pre-filter (allowed_groups ∩ user)    |
|  2. Contextual BM25 (top 50) + Contextual Dense (top 50)    |
|  3. RRF Fusion (k=60) -> Cross-Encoder Rerank -> Top 8      |
|  4. 相關性門檻檢查：最高分 < threshold => 直接回覆「查無依據」|
|  5. Grounded Generation：強制每句主張標註 [doc_id#section]   |
|  6. 離線／抽樣 RAGAS 監控（Faithfulness & Context Recall）   |
+-------------------------------------------------------------+
```

```python
def answer_policy_question(question: str, user_groups: list[str]) -> dict:
    # 1. 權限必須在檢索前過濾（Pre-filtering），絕不在取回後才過濾
    acl_filter = {"allowed_groups": {"any": user_groups}, "status": "effective"}

    # 2. Contextual Hybrid 召回大池（各 50 段），避免例外條款掉出 top-5
    sparse_hits = search_contextual_bm25(question, filters=acl_filter, top_k=50)
    dense_hits = search_contextual_dense(question, filters=acl_filter, top_k=50)
    fused = reciprocal_rank_fusion(sparse_hits, dense_hits, k=60)

    # 3. Cross-Encoder 精排取前 8 段，並以信心門檻防止無依據硬答
    reranked = rerank_cross_encoder(question, fused[:50], top_k=8)
    if not reranked or reranked[0]["score"] < 0.35:
        return {
            "answer": "在您有權限存取的現行政策文件中，找不到足夠依據回答此問題。",
            "citations": [],
        }

    # 4. 將檢索內容放進明確資料邊界（防範間接提示注入），要求逐條引用
    evidence_block = "\n".join(
        f"[{h['doc_id']}#{h['section']}] {h['text']}" for h in reranked
    )
    return generate_grounded_answer(question=question, evidence=evidence_block)
```

---

### 範例 5：結合 MCP 與 Agentic RAG 的深度技術研究流程
{: #example-5-agentic-research}

- **適用情境**：架構師或研發團隊需要評估一個複雜技術決策（例如「導入新的佈局約束驗證器對現有流程的影響」），必須同時交叉比對：(1) 內部設計文件庫（RAG）、(2) 歷史 Bug 與效能基準數據庫（即時 MCP）、(3) 外部最新論文與公開規格（外部搜尋 MCP）。
- **為什麼選「MCP + Agentic RAG 雙軌並進」**：單一資料源與單次檢索無法回答跨內部知識庫、即時數據與外部前沿的綜合問題；由主 Agent 透過統一的 MCP 介面平行調度 RAG 工具與即時系統工具，並透過停止條件控制成本。
- **主要陷阱**：沒有設定 `max_steps` 與 token 預算導致多 Agent 成本暴衝（如前述可達一般聊天的 15 倍）；將所有 MCP 工具定義一次載入而非延遲載入；未區分「內部驗證數據」與「外部未驗證說法」。

```text
                    +-------------------------------------+
                    |  Lead Research Agent (預算控制上限)  |
                    |  - 拆解子問題、規劃檢索策略           |
                    |  - 聚合證據、驗證衝突、產出帶引用報告 |
                    +---+--------------+--------------+---+
                        |              |              |
         平行派發（上限 3–5 步，Tool Search 延遲載入工具定義）
                        v              v              v
           +------------+---+  +-------+--------+  +--+---------------+
           | RAG MCP Server |  | Ops MCP Server |  | Web/Paper MCP    |
           | 內部 RFC/規範   |  | 即時效能/Bug DB |  | 外部論文與官方規格|
           +----------------+  +----------------+  +------------------+
```

```ts
// Lead Agent 透過統一 MCP Client 平行調度 RAG 工具與即時系統工具，並嚴格控制步數與預算
interface ResearchStepBudget {
  maxRounds: number;
  maxTokenBudget: number;
}

async function runBoundedTechnicalResearch(
  question: string,
  mcpClient: McpClientLike,
  budget: ResearchStepBudget = { maxRounds: 4, maxTokenBudget: 40_000 }
) {
  const evidence: Array<{ source: string; content: string }> = [];
  let tokensUsed = 0;

  // 第一輪：平行呼叫內部 RAG MCP、即時 Ops MCP 與外部論文 MCP
  const [internalDocs, benchmarkStats, externalPapers] = await Promise.all([
    mcpClient.callTool({
      name: 'search_engineering_docs',
      arguments: { query: question, component: 'all', top_k: 5 },
    }),
    mcpClient.callTool({
      name: 'query_benchmark_metrics',
      arguments: { topic: question, window_days: 90 },
    }),
    mcpClient.callTool({
      name: 'search_arxiv_papers',
      arguments: { query: question, year_from: 2025, limit: 5 },
    }),
  ]);

  evidence.push(
    { source: 'internal-rag-mcp', content: extractText(internalDocs) },
    { source: 'ops-metrics-mcp', content: extractText(benchmarkStats) },
    { source: 'external-papers-mcp', content: extractText(externalPapers) }
  );
  tokensUsed += estimateTokens(evidence);

  // 後續輪次：僅在證據有缺口且未超過步數／Token 預算時才追查下一跳
  for (let round = 2; round <= budget.maxRounds && tokensUsed < budget.maxTokenBudget; round++) {
    const gap = await identifyEvidenceGap(question, evidence);
    if (!gap) break; // 停止條件：證據已足，立即收斂

    const followup = await mcpClient.callTool({
      name: gap.toolName,
      arguments: gap.arguments,
    });
    evidence.push({ source: gap.toolName, content: extractText(followup) });
    tokensUsed += estimateTokens(followup);
  }

  return synthesizeCitedReport(question, evidence);
}
```

---

## 九、參考文獻與官方規格連結
{: #references}

### MCP 官方規格、部落格與安全標準
- [MCP Architecture Specification (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/architecture)
- [MCP `2026-07-28` Specification Release Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/) / [Key Changes (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP Discovery (`server/discover`)](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)
- [MCP `2025-11-25` Key Changes](https://modelcontextprotocol.io/specification/2025-11-25/changelog)
- [MCP Extensions Overview](https://modelcontextprotocol.io/extensions/overview) / [MCP Apps Announcement (2026-01)](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) / [Enterprise-Managed Authorization (2026-06)](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/) / [MCP Events Extension](https://modelcontextprotocol.io/extensions/events/overview) / [Skills over MCP (`ext-skills`)](https://github.com/modelcontextprotocol/ext-skills)
- [MCP Authorization Security Considerations (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)
- [MCP Joins the Agentic AI Foundation (2025-12-09)](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)
- [A More Predictable Release Cycle for MCP (SEP-3398, 2026-11-11)](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)
- [Two Years of MCP Builders](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) / [The Official Swift SDK Reaches Tier 1 (2026-12-17)](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/) / [The MCP Registry](https://modelcontextprotocol.io/registry/about)
- [MCP TypeScript SDK Tools Docs](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/servers/tools.md) / [MCP Python SDK Tools Docs](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/servers/tools.md) / [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
- [Anthropic: Writing Effective Tools for AI Agents](https://www.anthropic.com/research/writing-tools-for-agents) / [Advanced Tool Use](https://www.anthropic.com/research/advanced-tool-use) / [Code Execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) / [OWASP MCP Tool Poisoning](https://owasp.org/www-community/attacks/MCP_Tool_Poisoning)
- 第三方實測與統計：[ComputingForGeeks: MCP vs RAG vs Agent Skills (2026-08)](https://computingforgeeks.com/mcp-vs-rag-vs-agent-skills/)；[Scalix: State of MCP Ecosystem Year-End 2026](https://scalix.world/blog/state-of-mcp-ecosystem-yearend-2026/)

### RAG 論文、系統與評測
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) / [Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system) / [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Chroma Research: Context Rot (2025-07)](https://www.trychroma.com/research/context-rot) / [Li et al., 2024: Long Context vs RAG](https://arxiv.org/abs/2407.16833) / [Sufficient Context (2024)](https://arxiv.org/abs/2411.06037)
- [ColBERT (Khattab & Zaharia, 2020)](https://arxiv.org/abs/2004.12832) / [HyDE (Gao et al., 2022)](https://arxiv.org/abs/2212.10496) / [RAGAS (Es et al., 2023)](https://arxiv.org/abs/2309.15217) / [RAPTOR (Sarthi et al., 2024)](https://arxiv.org/abs/2401.18059) / [Adaptive-RAG (Jeong et al., 2024)](https://arxiv.org/abs/2403.14403)
- [GraphRAG (Edge et al., 2024)](https://arxiv.org/abs/2404.16130) & [microsoft/graphrag](https://github.com/microsoft/graphrag) / [LightRAG (Guo et al., 2024)](https://arxiv.org/abs/2410.05779) / [LazyGraphRAG (Microsoft Research)](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/)
- [ColPali (Faysse et al., 2024)](https://arxiv.org/abs/2407.01449) / [Search-R1 (Jin et al., 2025)](https://arxiv.org/abs/2503.09516)
- [Foundry IQ / Azure AI Search Agentic Retrieval](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview) / [Amazon Bedrock Managed Knowledge Base Agentic Retrieval (2026-11)](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/)
- [LlamaIndex: Lexical vs Semantic Search for Agents](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents) / [Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/)
- [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) / [OWASP LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
