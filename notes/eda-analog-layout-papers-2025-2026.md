---
title: Agentic EDA 與類比佈局論文讀書心得（2025–2026）
layout: default
parent: 心得整理
nav_order: 2
sidebar_toc: true
---

# Agentic EDA 與類比佈局論文讀書心得（2025–2026）
{: .no_toc }

整理日期：2026-12-25（Asia/Taipei）｜收錄範圍：2025–2026 年學術論文（不含財報與市場評論）
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>目錄</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 導讀：為何要補上類比佈局文獻
{: #intro}

在 Agentic EDA 的討論與二手整理中，常被引用的 2025–2026 年論文幾乎全部聚焦在**數位晶片流程**（RTL 生成、標準元件擺置與繞線、時序簽核）或底層元件／封裝模擬（TCAD、電遷移、熱／電磁場代理模型），與**類比／混合訊號（Analog/AMS）佈局軟體開發**幾乎沒有直接交集。然而，2025 下半年至 2026 年底正是類比佈局自動化與 Agentic EDA 爆發的兩年：不僅傳統解析式擺置、繞線與先進製程列式合成持續推進，更出現一批針對**晶圓廠防火牆內的開源模型、意圖型 DSL＋確定性編譯器、Sizing–Layout 閉環、Planner／Editor 成本分工、以及超越 DRC/LVS 的物理壓力測試基準**的關鍵論文。

本心得分為四個部分：
1. **第一部：常見引用論文核實與精讀**（逐篇打開原文查核數據與結論，修正流傳說法中的誤讀）。
2. **第二部：2025–2026 類比／混合訊號佈局重點論文精讀**（補收 14 篇這些常見引用未涵蓋的核心論文）。
3. **第三部：綜合觀點**（AI 會先改寫類比佈局哪一段？哪些防線仍難以撼動？對 EDA Agent Harness 與 RSI 的啟示）。
4. **第四部：常見引用說法的查核**（逐條對照流傳的說法與原文實際內容，說明出入在哪裡、為什麼重要）。

---

## 第一部：常見引用論文核實與精讀
{: #part-1}

### 1. Agentic Electronic Design Automation: A Handoff Perspective
{: #handoff-survey}
- **作者與發表**：Jiawei Liu, Peiyi Han, Yuntao Lu, Su Zheng, Fengyu Yan, Bei Yu（香港中文大學）｜arXiv:2606.19795（2026-06 提交 v1，2026-09 修訂 v2）
- **連結**：<https://arxiv.org/abs/2606.19795>
- **問題**：LLM Agent 在 EDA 的研究急速擴張但高度碎片化，缺乏統一的分類架構來分析 Agent 在多階段設計流程中究竟扮演什麼角色、卡在什麼瓶頸。
- **方法**：以「主輸入–主輸出交接對象（primary / supporting / intermediate handoff objects）」作為分類主軸，依輸入來源與輸出消費邊界將系統分為三類：**階段內（Intra-stage）**、**跨階段（Inter-stage）**與**階段外（Extra-stage，自然語言轉 EDA 產物）**，並透過兩輪 PRISMA 式檢索回顧 DAC、ICCAD、DATE、ASP-DAC、IEEE TCAD、TODAES 等文獻。
- **關鍵結果**：從去重後的 5,196 篇會議／期刊檢索紀錄與引用回溯中，共篩選出 **115 個獨立 Agentic EDA 系統**（2023 年 1 個 → 2024 年 25 個 → 2025 年 46 個 → 2026 年截至 8 月底達 43 個；2025–2026 佔 77.4%）。輸出形態明顯從純 HDL 生成（2024 年 60% 降至 2026 年 30%）擴散至驗證素材（5 → 11）與佈局（2 → 7）。論文指出真正瓶頸在於跨工具呼叫時，主產物、約束檔、製程庫、檢查點等**交接物件與中繼資料的相互一致性**，以及消費端的驗收證據。
- **限制**：涵蓋系統仍以數位前端與數位實體設計居多，類比／RF 僅佔少數；且為綜述型研究，未提出統一實測基準。
- **對類比佈局軟體開發的啟示**：在類比佈局軟體中引入 Agent 時，最容易出事的不是單一工具呼叫失敗，而是**物件狀態不同步**（例如網表已改、約束檔未更新、寄生萃取版本對不上）。設計 Agent Harness 時應把每次交接定義成明確的「主產物＋附屬約束＋驗收證據」合約。

---

### 2. The Dawn of Agentic EDA: A Survey of Autonomous Digital Chip Design
{: #dawn-agentic-eda}
- **作者與發表**：Zelin Zang, Yuhang Song, Aili Wang, Bingo Wing-Kuen Ling, Qi Sun, Zhen Lei, Fuji Yang, Cheng Zhuo, Jiebo Luo｜arXiv:2512.23189（2025-12 提交 v1，2026-02 修訂 v2）
- **連結**：<https://arxiv.org/abs/2512.23189>
- **問題**：從「單點預測的 AI-for-EDA（L2）」跨向「自主編排 RTL-to-GDSII 的 Agentic EDA（L3）」時，機率型語言模型如何安全駕馭零容錯的物理定律？
- **方法**：將 Agentic EDA 定義為「受約束的神經符號最佳化（Constrained Neuro-Symbolic Optimization）」，提出三層**認知堆疊（Cognitive Stack）**：感知（Perception，對齊多模態語意）、認知（Cognition，在嚴格約束下規劃）、行動（Action，確定性工具執行），並將前端歸納為雙迴圈語法–語意修復、後端區分為演算法導向求解器與以可執行程式碼為潛在空間的編排代理。
- **關鍵結果**：明確點出 **Code-Reality Gap（程式碼與物理現實落差）**與 **Semantic Blindness（語意盲區）**（語法正確但違反克希荷夫定律或時序約束）。值得注意的是，論文**並非**用「拿骰子引導手術刀（using dice to guide a scalpel）」來否定 Agent，而是引用這句批評者的說法加以**反駁**，主張透過 **Neuro-Symbolic Handshake（神經符號握手）**，讓 Agent 擔任上層前瞻規劃器（Type II Planner），將零容錯計算交還給確定性引擎。
- **限制**：完全針對數位晶片設計流程，未深入探討類比佈局的連續電性指標、非線性 LDE 與幾何匹配。
- **對類比佈局軟體開發的啟示**：「神經符號握手」直接對應類比佈局 Agent 的正確架構——絕不讓 LLM 直接猜座標或畫多邊形，而是讓它做高階拓撲與流程規劃，由確定性幾何／繞線／簽核引擎把關物理合法性。

---

### 3. TcadGPT：A Generalizable Framework for Building Executable Domain-Specific LLMs under Data Scarcity
{: #tcadgpt}
- **作者與發表**：Di Wang, Zhenhua Wu, Yu Liu, Kai Chang, Shaohua Wu｜arXiv:2601.10128（2026-01 提交）
- **連結**：<https://arxiv.org/abs/2601.10128>
- **問題**：在半導體 TCAD 等底層物理模擬領域，公開語料極度稀缺（不像 GitHub 有大量 Verilog），且生成腳本必須嚴格符合語法並能被工具編譯執行，通用大模型的實用性很低。
- **方法**：提出「Schema 優先」的領域模型對齊框架：（1）從專家手冊大量生成合成 QA（150 萬組）注入基礎知識；（2）**IR→DPO 工作流**：把驗證過的工具輸入檔轉成可解釋的中介表示（IR），做等價變換擴增資料，並建構偏好對以 DPO 直接最佳化指令遵循與腳本可執行率；（3）受控評估 RAG 的邊際效益。
- **關鍵結果**：TcadGPT 在 SDE 可執行性測試達到 **80.0% 語法通過率**與 **85.6% 語意準確率**；在 264 題領域 QA 測試大幅領先通用模型基線（GPT-4o 46.6%、DeepSeek V3 50.0%、DeepSeek R1 52.3%）。同一套方法遷移到開源有限元素求解器 Elmer 也獲得一致提升；且實驗發現 RAG 雖有助通用大模型，卻可能**微幅拉低已完成領域對齊模型的表現**。
- **限制**：驗證範圍在 TCAD 腳本與 Elmer，未測試需要多步幾何回饋與長程狀態管理的互動式佈局任務。
- **對類比佈局軟體開發的啟示**：商用類比 EDA 工具的專屬 Tcl／SKILL／Python API 與 PDK 規則同樣屬於「極度稀缺、零容錯語法」的場景。若要在客戶端部署小型本地模型，**以驗證過腳本建構 IR→DPO 偏好資料**，會比盲目堆疊 RAG 更有效。

---

### 4. LLM Agents Can Beat Commercial EDA Tool from Scratch
{: #beat-commercial}
- **作者與發表**：Ming Chen, Chengrui Gao, Rong-Xi Tan, Peng Xie, Ruo-Tong Chen, Xi Lin, Haoyuan Xu, Haopu Shang, Siyuan Xu, Mingxuan Yuan, Ke Xue, Chao Qian（共 12 位作者）｜arXiv:2612.35488（2026-12-21 提交）
- **連結**：<https://arxiv.org/abs/2612.35488>
- **問題**：既有 AI-for-EDA 多半只調參或寫腳本呼叫現有引擎；如果讓 LLM Agent 不依賴現有 EDA 演算法引擎，**從零用 C++ 撰寫整套實體設計工具**，能否打敗 OpenROAD 與主流商用工具？
- **方法**：讓前沿模型（GPT-6.3-Astra）在沙盒中從零撰寫 C++ 實體設計工具（涵蓋 Placement、CTS、Routing、Timing ECO），**僅憑獨立評估器回傳的 PPA 與驗證結果**進行遞迴自我改進（RSI）；跨 5 個公開設計持續演進共享程式碼庫與工程技能 Playbook（scaffold），再遷移到未見設計與開源權重模型。
- **關鍵結果**：（1）在 7 個 RISC-V 設計 × 45nm／7nm（共 14 案例）上，自寫工具在 5 項 PPA 指標全面勝過 OpenROAD 與商用基線且零 DRC/DRV，Setup Timing 收斂 **12/14**（商用流程 10/14）；（2）跨階段單一程式碼庫實現 Placement＋Routing 聯合最佳化；（3）在未見設計上靠共享 scaffold 以 **1.81× 加速**全勝商用基線，且 5 個開源權重模型皆能接手產出零 DRC 佈局；（4）8 小時做出後擺置時序最佳化器，在 **ISPD 2026** 全數 12 個基準擊敗人類冠軍；8 個 Face-to-Face 3D 佈局全數過驗證、單晶粒面積縮減約 **40%**（5 個在時序／功耗／線長追平或勝過 2D 商用基線）。
- **限制**：最關鍵的細節是**獨立評估器仍然必須呼叫商用 EDA 工具**來執行簽核驗證（DRC/DRV/CEC/STA 等）與 PPA 評分；且實驗完全局限於數位標準元件流程，未觸及類比電路。
- **對類比佈局軟體開發的啟示**：這篇論文對 EDA 軟體工程師最直接的警訊與啟發在於——**「中間層實作演算法（擺置、繞線、ECO）」已可透過 RSI＋可驗證回饋被 Agent 自主演進**；真正的護城河正往「快速且精準的獨立簽核／物理評估器」與「高階領域技能 Playbook」集中。

---

### 5. 物理代理模型（Surrogate Models）與 PINN 三筆參考資料核實
{: #surrogates}
常見的整理常把以下三筆不同來源混在一起論述，逐一打開原文後發現性質差異甚大：

#### 5a. IEEE ECTC 2026 特別議程：AI-Enabled EDA for Multi-Physics Advanced Packaging
{: #ectc-2026}
- **來源**：Ian O'Connor（Ecole Centrale de Lyon）、Jose Schutt-Aine（UIUC）主持之 EPS/CEDA Special Session 簡報彙編（2026-05-26 至 29，Orlando）
- **連結**：<https://ectc.net/wp-content/uploads/2026/08/ECTC_2026_Special_Session_AI-Enabled_EDA.pdf>
- **問題**：異質整合、3DIC 與共同封裝光學（CPO）面臨嚴峻的多物理（熱、力、訊號完整性、電磁）數值模擬計算瓶頸。
- **方法**：彙整產學界以神經算子（Neural Operators）、PINN 與 LLM 輔助自動建立代理模型的前沿探索。
- **關鍵結果**：簡報明確提及在 CPO 熱模擬中以**神經算子熱代理模型取代耗時的 Lumerical HEAT 掃描**，並推動光學元件擺置與加熱器幾何的可微協同最佳化；但簡報同時直言 AI/ML 代理模型「**極快但可能極不精準（very fast but potentially very imprecise）**」，必須搭配降階模型（ROM）與主動學習建立可信度。
- **限制**：屬於研討會特別議程簡報，非單一同儕審查論文，缺乏完整消融實驗與誤差分佈數據。
- **對類比佈局軟體開發的啟示**：在類比佈局迭代迴圈中，神經代理模型適合作為「**早期的快速篩選器**」，但絕不能取代最終的物理萃取與簽核模擬。

#### 5b. EMaper：Cross-level Electromigration Aware Placement and Routing EDA Workflow（DATE 2026）
{: #emaper}
- **作者與發表**：Chenglin Ye, Yuze Lu, Yizhan Liu, Ligong Zhang, Jinghan Xu, Fei Liu｜IEEE Xplore（2026）
- **連結**：<https://ieeexplore.ieee.org/document/11539479/>
- **問題**：先進節點互連線的**電遷移（Electromigration, EM）**可靠度惡化，傳統 Black 方程式僅適用單一線段且過度依賴幾何擬合，而「佈局後分析再修補」的被動驗證難以因應嚴格的任務壽命目標。
- **方法**：提出跨層級電遷移感知最佳化框架 EMaper，結合**物理知情 EM 精簡模型與熱模擬器**，將電遷移熱點預測與緩解提前耦合至擺置與繞線階段。
- **關鍵結果**：能於早期實體設計階段主動預測並緩解互連電遷移熱點，改變傳統被動簽核修復流程。
- **限制**：常見說法誤把 EM 當成 Electromagnetic（電磁場），並歸入馬克士威方程／矽光子代理模型脈絡，實屬張冠李戴；該文實際聚焦的是**互連電遷移與熱耦合**。
- **對類比佈局軟體開發的啟示**：高電流類比路徑（電源匯流排、驅動級、電流鏡）對電遷移與熱效應極為敏感；將輕量物理知情 EM／熱模型前移至繞線器內部（而非等佈局後才報錯），與類比佈局軟體的演進方向高度一致。

#### 5c. Physics-Informed Neural Networks for High-Fidelity Electromagnetic Field Approximation in VLSI and RF EDA Applications
{: #pinn-vlsi-rf}
- **作者與發表**：Haijian Zhang（東南大學）｜*Journal of Computing and Electronic Information Management (JCEIM)*（2025-09-29）
- **連結**：<https://jceim.org/index.php/ojs/article/view/100>
- **問題**：傳統電磁場全波求解器在 VLSI 互連與 RF 被動元件設計迴圈中計算過於緩慢。
- **方法**：將馬克士威方程融入 PINN 損失函數，在 DC 至 300 GHz 頻段近似基板耦合、串擾與頻率相依損耗。
- **關鍵結果**：宣稱相較傳統矩量法達成 **45–150× 加速**，平均絕對誤差低於 **3.8%**。
- **限制**：發表於非主流開放取用期刊（JCEIM）且為單一作者論文，缺乏主流 EDA 頂會（DAC/ICCAD/TCAD）等級的公開基準與獨立複現驗證，引用時應保持審慎。
- **對類比佈局軟體開發的啟示**：RF／類比互連的寄生與電磁耦合確實是代理模型潛在落地點，但導入商用工具前必須檢驗其在**分布外幾何（out-of-distribution）**下的最壞誤差，而非僅看平均誤差。

---

## 第二部：2025–2026 類比／混合訊號佈局重點論文精讀（新增 14 篇）
{: #part-2}

以下 14 篇皆為 2025–2026 年發表、且上述常見引用未涵蓋的類比／AMS 佈局關鍵文獻，按**核心演算法 → 物理建模 → Agent／Harness 架構 → 評測與壓力測試**四個層次整理。

### 主題 A：類比擺置、繞線與先進製程規則
{: #topic-a}

#### 6. APPlace：Co-Optimizing Device Locations and Access Points for Routing-Aware Analog Placement
{: #applace}
- **作者與發表**：Bingyang Liu, Xiaohan Gao, Souradip Poddar, David Z. Pan（UT Austin）｜arXiv:2610.39515（2026-10 提交；**ASP-DAC 2027 錄取**）
- **連結**：<https://arxiv.org/abs/2610.39515>
- **問題**：現有類比解析式擺置器多用「元件中心點」估算線長，把腳位存取點（Access Point, AP）留給繞線階段決定；但類比元件的接腳常是一段延伸的金屬條，最佳 AP 取決於相鄰連線元件的相對位置，導致擺置最佳化的目標與實際繞線結果脫節。
- **方法**：在全域擺置階段**聯合最佳化元件座標與各接腳的存取點（AP）選擇**，再透過結構保留合法化階段（legalization）維持全域擺置建立的幾何拓撲。
- **關鍵結果**：在 4 個真實類比電路基準上，於相近面積下取得優於代表性基線的整體佈局後電性表現；消融實驗顯示，拿掉 AP 聯合最佳化會讓 OTA 基準的 **CMRR 最多惡化 13 dB**、比較器延遲增加 **23%**。
- **限制**：基準數量僅 4 個，且仍屬於擺置階段的局部最佳化，未將元件尺寸（sizing）或繞線拓撲納入雙向閉環。
- **對類比佈局軟體開發的啟示**：這是寫傳統解析式類比擺置器時極具價值的模型改進——**把 Pin 視為「可移動的延伸金屬區段」而非單一質心點**，對 OTA CMRR 等失配敏感指標有立竿見影的收益。

---

#### 7. CleanRoute：Reconciling DRC Compliance, Post-Layout Performance, and Routing Efficiency in Analog Routing
{: #cleanroute}
- **作者與發表**：Bingyang Liu, Ziming Wei, Xiaohan Gao, Yang Hsu, David Z. Pan｜arXiv:2611.20047（2026-11 提交）
- **連結**：<https://arxiv.org/abs/2611.20047>
- **問題**：自動類比繞線長期陷入三難：DRC 覆蓋率不足（特別是金屬交接處規則）、無法抑制幾何對稱之外的拓撲不對稱／IR-drop 失配，以及均勻細化格點帶來的執行時間爆炸。
- **方法**：提出三項關鍵技術：（1）**分層規則強制（Hierarchical Rule Enforcement）**，將各類 DRC 檢查與修復分配至所需幾何已成形的對應階段；（2）**IR-drop 隔離電源樹**，依電流鏡關係與元件電流建構供電拓撲，抑制幾何匹配無法消除的電氣失配；（3）**Flush-line 格點**，在粗格點上僅針對元件金屬邊緣加入特定網格線，避免全域細化。
- **關鍵結果**：在**商業 40nm 製程**的 10 個 OTA 基準上，CleanRoute **全數產出零 DRC 且過 LVS 的可用佈局**，電性保留度最佳，中位數繞線時間僅 **8.82 秒**；所有對照基線則沒有任何一個產出零 DRC 佈局。
- **限制**：目前主要在 40nm 平面製程的 OTA 上驗證，尚未涵蓋更嚴格的多重曝光／FinFET 先進製程或高頻 RF 結構。
- **對類比佈局軟體開發的啟示**：CleanRoute 的「Flush-line 非均勻格點」與「依電流鏡拓撲建構電源樹」非常適合直接吸收進商用類比繞線器，也示範了**為何類比繞線不能只靠幾何對稱約束，必須吃進電氣電流資訊**。

---

#### 8. Row-Based Layout Synthesis for Analog Circuits Using Height-Quantized Primitives
{: #row-based}
- **作者與發表**：Endalk Y. Gebru, Ramprasath S., Ramesh Harjani, Sachin S. Sapatnekar（明尼蘇達大學）｜arXiv:2606.21767（2026-06 提交）
- **連結**：<https://arxiv.org/abs/2606.21767>
- **問題**：在 FinFET 等先進節點中，嚴格設計規則與強烈佈局相依效應（LDE）使實體佈局與電氣效能高度耦合，傳統自由形狀客製佈局既難自動化又容易出現「前模擬與後模擬（schematic-to-postlayout）嚴重落差」。
- **方法**：提出**高度量化列式佈局合成流程**——根據電路規格與佈局約束最佳化列高結構（row height fabric），將類比基礎模組映射到高度量化的規則列上，兼顧結構規則性與 LDE 一致性。
- **關鍵結果**：在多組測試電路上達成與較少受限的客製基線相當的佈局後效能，同時將**前模擬到後模擬的效能落差最多縮減 68.5%**，且多數案例面積更小（最大縮減 **24.1%**）。
- **限制**：強制高度量化對部分極度不規則的被動元件（大電感、大型電容陣列）或特殊高壓元件仍有適用邊界。
- **對類比佈局軟體開發的啟示**：在先進節點把類比佈局「半數位化／格點列化」，不只是為了方便擺置，更能直接收斂 LDE 與前後模擬落差——這也是建立 **AI 友善的結構化佈局動作空間**的重要物理基礎。

---

#### 9. Breaking Symmetry：Unconventional Placement of Analog Circuits using Multi-Level Multi-Agent RL
{: #breaking-symmetry}
- **作者與發表**：Supriyo Maji, Linran Zhao, Souradip Poddar, David Z. Pan｜arXiv:2503.22958（2025-03 提交；**DAC 2025 Late Breaking Results**）
- **連結**：<https://arxiv.org/abs/2503.22958>
- **問題**：傳統類比佈局高度依賴「嚴格幾何對稱」來抵銷 LDE 變異，但由於先進製程的 LDE 具有高度非線性，強制幾何對稱有時反而限制了解空間，未能達到最佳變異抑制。
- **方法**：提出目標驅動的**多層級多代理 Q-learning（Multi-Level MARL）**框架，探索超越傳統硬性對稱約束的非傳統擺置空間，並與基於模擬退火（SA）的非 ML 方法比較。
- **關鍵結果**：宣稱為首度將多代理強化學習導入類比佈局自動化，在抗變異（variation）效能上超越現有佈局方法。
- **限制**：屬於 2 頁的 DAC 2025 LBR 短文，測試電路規模與製程涵蓋有限，且打破幾何對稱在工程實務上容易引起資深類比設計師的可解釋性與審核疑慮。
- **對類比佈局軟體開發的啟示**：提醒我們在設計約束引擎時，不應把所有對稱／共質心約束都寫成不可鬆弛的硬牆，而應保留**物理目標驅動的軟約束／權重空間**，讓最佳化器在非線性 LDE 下保有探索彈性。

---

#### 10. Advancing Routing-Awareness in Analog ICs Floorplanning
{: #routing-aware-floorplan}
- **作者與發表**：Davide Basso, Luca Bortolussi, Mirjana Videnovic-Misic, Husni Habal（的里雅斯特大學、Infineon Technologies）｜arXiv:2510.15387（2025-10 提交）
- **連結**：<https://arxiv.org/abs/2510.15387>
- **問題**：ML 類比佈局長期難以進入工業界，一大痛點是平面規劃（Floorplanning）與繞線（Routing）高度相依，學界模型常產出看似緊湊但實際繞不通的平面配置。
- **方法**：結合**強化學習（RL）與關聯圖卷積網路（R-GCN）**打造繞線感知的類比平面規劃引擎，透過提高格點解析度、納入精確腳位資訊與動態繞線資源估算，搭配 U-Net 策略與類比相容 A* 繞線器評估可繞性。
- **關鍵結果**：在模擬環境的擺置與繞線評估中，相較先前學習式 SOTA 降低 **13.8% 死空間（dead space）**、縮減 **40.6% 線長**，並使**繞線成功率提升 73.4%**。
- **限制**：評估主要在模擬網格與類比相容 A* 繞線環境中進行，尚未在完整商用先進節點 PDK 上做大規模流片級驗證。
- **對類比佈局軟體開發的啟示**：來自 Infineon 產學團隊的實務訊號非常明確——**在 Floorplanning 階段就納入精確 Pin 位置與動態繞線資源估算**，比事後靠繞線器硬修能省下大量無效迭代。

---

### 主題 B：物理知情建模與資料效率
{: #topic-b}

#### 11. From Layout to Physics (L2P)：Physics-Grounded Modeling for Label-Efficient Analog Layout Automation
{: #l2p}
- **作者與發表**：Minxing Chu, Xinting Jiang, Ruichen Qi, Junyi Luo, Quan Cheng, Mehdi Saligane｜arXiv:2611.38565（2026-11 提交）
- **連結**：<https://arxiv.org/abs/2611.38565>
- **問題**：學習式類比佈局長期難以擴展，根本原因是「網表 → 佈局 → QoR」的正向學習天生一對多（同一網表有無數合法佈局），且帶完整後模擬 QoR 標籤的高品質三元組資料極度稀缺昂貴。
- **方法**：提出反向的 **L2P（Layout-to-Physics）兩階段範式**：在固定 PDK 與萃取設定下，「佈局 → 萃取實作圖與寄生參數分佈」是**確定且唯一**的物理映射。第一階段利用大量開源佈局與萃取結果預訓練「佈局到物理」表徵；第二階段僅需極少量黃金 testbench 模擬標註，將物理量對齊至電路級 QoR 指標。
- **關鍵結果**：在 12 項下游 QoR 任務中，L2P 最多可**減少 96.8% 的模擬標註需求**並追平甚至超越全資料正向訓練基線，且支援跨不同電路集合與不同 PDK 的雙向遷移。
- **限制**：仍依賴萃取器（PEX）捕捉的寄生資訊，對於萃取器模型未完整覆蓋的高階 LDE 或熱／可靠性效應，表徵能力受限於底層萃取引擎。
- **對類比佈局軟體開發的啟示**：對所有想在類比 EDA 軟體內建 ML 預測器或 Surrogate 的團隊而言，L2P 給出了一條極具工程可行性的資料飛輪——**別再苦等稀缺的 SPICE QoR 標籤，先用廉價確定性的 PEX 萃取資料預訓練物理表徵**。

---

### 主題 C：LLM Agent、Harness 分工與 Sizing–Layout 閉環
{: #topic-c}

#### 12. TSUMIKI：Local Open-Weight LLMs for Analog IC Layout Behind the Foundry Firewall
{: #tsumiki}
- **作者與發表**：Kentaro Yoshioka（慶應義塾大學）｜arXiv:2612.03056（2026-12 提交）
- **連結**：<https://arxiv.org/abs/2612.03056>
- **問題**：晶圓廠 PDK 屬高度機密，商用類比佈局不可能把設計送往雲端閉源大模型；但本地 27B 開源模型若直接寫腳本畫光罩多邊形，在 20 個 SKY130 電路上的通過率是 **0/20**。
- **方法**：核心設計是**「LLM 永不直接畫多邊形」**——模型只負責撰寫簡短的 Python「**佈局意圖（layout intent）**」程式，交由**確定性編譯器與繞線器**輸出 GDS，再由獨立驗證器僅針對該 GDS 進行 DRC、LVS、類比約束與後模擬評分。團隊以 3,428 筆已驗證的 SKY130 佈局與修復軌跡微調 9B/27B 開源權重模型（LoRA）。
- **關鍵結果**：單靠兩張消費級 GPU 跑 27B 本地模型，在 164 個未見葉節點模組中，4 輪驗證器引導內解出 **155/164**（單輪 66–76%），與兩大雲端前沿閉源模型（157、154）在統計上無顯著差異，遠勝非 LLM 擺置器（54–55）。在 58–110 元件子系統上（扁平合成所有模型最多 4/16），採階層式組合驗證子電路可在本地恢復至 **12/16**（未見 holdout 6/6）。最震撼的是**零再訓練跨節點遷移**：僅替換編譯器後端，即可把 SKY130 訓練的模型直接搬到機密商業 **65nm 平面 CMOS（18/32 過 Calibre DRC+LVS+密度；28/32 過 LVS）** 與 **16nm FinFET（11/32 通過）**，全程地端執行。
- **限制**：商業 16nm FinFET 的端到端全過率目前為 34%（11/32），面對先進節點複雜規則仍需強化編譯器後端與規則抽象。
- **對類比佈局軟體開發的啟示**：**這篇是本年度對類比 EDA 軟體與 Agent Harness 架構最具啟發性的論文之一**。它證明「製程無關的佈局意圖 DSL＋製程相關的確定性編譯器＋獨立簽核驗證器」不僅解決了開源模型精度與資料保密問題，更讓 AI 能力可以**跨製程節點零再訓練遷移**。

---

#### 13. CASCoDe：A Closed-Loop Agentic Framework for Analog Sizing and Layout Co-Design
{: #cascode}
- **作者與發表**：Ziming Wei, Bingyang Liu, David Z. Pan｜arXiv:2611.11710（2026-11 提交）
- **連結**：<https://arxiv.org/abs/2611.11710>
- **問題**：專家類比佈局之所以在密度與規則性遠勝自動工具，是因為專家會做出一連串分層離散決策（調尺寸、定平面拓撲、局部微調、換繞線策略），並在看到寄生萃取電性後回頭修改；而現有自動流程多在固定搜尋空間裡單向執行。
- **方法**：將專家決策形式化為**分層離散動作空間**（尺寸選擇、結構平面規劃、局部佈局微調、繞線嘗試選擇），由 LLM Agent 撰寫電路專屬平面規劃與腳本，在動作空間上執行**回饋引導的樹搜尋（feedback-driven tree search）**，透過工具介面適配層把每一步落到實際 GDS 並由 DRC、LVS 與萃取 RC 模擬把關。
- **關鍵結果**：在 20 個 SKY130 放大器（涵蓋單級、兩級、三級拓撲）上，CASCoDe 是唯一能**在所有電路上同時達成電性規格且零 DRC/LVS** 的流程；相較同 PCell 傳統 P&R 面積縮減 **59–85%（平均 71%）**，平均元件密度從 0.39 提升至 **0.74**（擊敗 [APPlace](#applace)、MAGICAL、ALIGN、ICPI）；平均僅需 **11 分鐘**代理時間即可找到在面積與合法性全面領先的佈局。
- **限制**：目前主要在 SKY130 放大器家族驗證，面對大型混合訊號系統或嚴格可靠性約束時的樹搜尋擴展性仍待驗證。
- **對類比佈局軟體開發的啟示**：展現了 **Sizing–Layout 閉環協同**的威力——在設計軟體 Agent Harness 時，把動作空間設計成「符合專家心智模型的分層離散操作＋樹搜尋回溯」，比單純線性修 bug 迴圈更能逼近人類專家密度。

---

#### 14. LAMP：LLM-Driven Analog Placement through Adaptive Tool Composition
{: #lamp}
- **作者與發表**：Zecheng Xu, Guanhua Chen, Yumao Wu, Keren Zhu｜arXiv:2610.39882（2026-10 提交）
- **連結**：<https://arxiv.org/abs/2610.39882>
- **問題**：不同類比電路在面積、匹配、可繞性與電性之間有高度電路專屬的權衡，傳統固定目標函數與固定擺置流程很難一體適用。
- **方法**：將擺置工具拆解為**可組合元件**（約束管理、擺置與合法化、輕量可繞性與電性評估），讓 LLM 透過設計演進過程的**多模態檢查點**動態挑選並組裝自己的擺置流程；同時允許 Agent 動態調整階層（重開模組、重新切分或重組元件群組），並引入「經驗技能（experience skill）」沉澱可重用的設計知識。
- **關鍵結果**：在 2 個 SMIC 180nm 電路上縮小擺置面積並改善多數實測佈局後電性指標。
- **限制**：論文篇幅較短（5 頁），目前僅在 2 個 180nm 電路測試，規模與跨拓撲泛化性尚待擴大驗證。
- **對類比佈局軟體開發的啟示**：對正在打造產品內建 Agent 的團隊來說，LAMP 的「**把傳統 EDA 演算法拆成可組合原語（composable primitives）＋經驗技能庫**」是極佳的軟體重構藍圖——舊有 C++ 演算法不必全砍重寫，而是模組化後交給 Agent 動態編排。

---

#### 15. Who Plans, Who Edits? Verified, Cost-Aware Division of Labor for LLM-Driven Analog Layout Repair
{: #who-plans-who-edits}
- **作者與發表**：Xilai Dai, Saeed Mohammadi｜arXiv:2610.24234（2026-10 提交，2026-11 修訂；投稿 IEEE TCAD）
- **連結**：<https://arxiv.org/abs/2610.24234>
- **問題**：當簽核工具在每次修改後把關時，LLM Agent 確實能修復類比佈局錯誤；但在實務產品中，**該由哪個模型負責規劃（Plan）、哪個負責執行修改（Edit）、如何控管推論成本**仍無定論。
- **方法**：建立工具落地（tool-grounded）的修復代理：模型只能選擇**有界佈局算子（bounded layout operators）**，每次修改後由簽核工具重跑任務合約檢查（不合格絕不接受）。在此架構上提出貝氏學習控制器，從首次工具評估動態選擇各角色模型與升級順序，每次嘗試後更新估計。
- **關鍵結果**：跨 3 個設計（**量產級高壓 DAC**、5V 振盪器、SKY130 OTA）與兩家供應商 6 檔模型共 182 次盲測顯示：**最廉價模型獨自執行幾乎失敗（1/11），但在旗艦規劃者指導下成功率飆升至 16/17（p < 0.001）**。在 4 個封閉測試任務上，控制器修復 7/8 集（追平獨跑 OpenAI 旗艦模型），在其中 3 個任務將單次修復花費降至旗艦的 **15–40%**。所有 32 次萃取後的 DAC 修復在每個數位碼上的 **INL 與人類引導 LVS 修復差異皆在 0.005 LSB 以內**。
- **限制**：整體總花費因在最難任務上觸發升級而略高於單跑旗艦 8%，顯示模型路由策略仍有最佳化空間。
- **對類比佈局軟體開發的啟示**：**極具實戰價值的 Agent Harness 設計指南**——「有界算子＋每步簽核合約＋旗艦 Planner 配輕量 Editor」不只省錢，還直接證明在真實量產級類比電路（HV DAC）上可以守住 0.005 LSB 的嚴苛精度門檻。

---

#### 16. LLMs for Analog Circuit Design Continuum (ACDC)
{: #acdc}
- **作者與發表**：Yasaman Esfandiari, Jocelyn Rego, Austin Meyer, Jonathan Gallagher, Mia Levy｜arXiv:2512.09199（2025-12 提交）
- **連結**：<https://arxiv.org/abs/2512.09199>
- **問題**：探討 LLM 在需要物理約束與結構化表示的類比電路設計全流程（人類仍在迴圈中的 AI 輔助場景）中，其穩定性與泛化能力究竟如何。
- **方法**：系統比較不同資料表示法對模型行為的影響，並對照較小模型（T5、GPT-2）與較大基礎模型（Mistral-7B、GPT-oss-20B）在不同訓練條件下的表現。
- **關鍵結果**：揭示三大核心可靠性挑戰——**對資料表示格式高度敏感、生成設計缺乏穩定性、對未見電路拓撲泛化有限**。
- **限制**：主要聚焦於較早期與中小規模模型（至 20B）的靜態生成分析，未結合最新的多步驗證器回饋迴圈或工具編譯層。
- **對類比佈局軟體開發的啟示**：印證了為何不能期待純文字／網表提示工程就穩定產出類比設計——**統一且低歧義的結構化資料表示（schema / IR）**與工具層確定性校驗，才是壓低模型不穩定性的關鍵。

---

### 主題 D：類比佈局 Agent 評測基準與超越 DRC 的物理壓力測試
{: #topic-d}

#### 17. AnalogLayoutWorld：An Open Benchmark for Agentic Analog Layout Design
{: #analoglayoutworld}
- **作者與發表**：NovaSilicon Team｜arXiv:2611.16991（2026-11 提交）
- **連結**：<https://arxiv.org/abs/2611.16991>
- **問題**：寫程式 Agent 在軟體開發已展現強大能力，但在受物理約束、需幾何推理與多輪工具互動的長程工程任務（如類比佈局）上，缺乏統一的開源端到端評測環境。
- **方法**：推出開源 Agent 基準 **AnalogLayoutWorld**，包含 **40 個專家審核的端到端任務**（從固定電晶體級網表生成完整佈局），整合設計環境、獨立實體與佈局後電性驗證，以及與類比專家共同設計的客觀佈局品質指標，系統評估 13 組模型–Harness 配置與內部代理系統 Novara。
- **關鍵結果**：在 13 組模型–Harness 配置中，**91.1% 的嘗試能產出 GDS 檔案，但僅有 23.0% 真正滿足基準驗收標準**。分析進一步指出，效能差異高度取決於固定預算下的 **test-time scaling**——推理效率與有效利用驗證回饋的能力，決定了任務變複雜時品質能否維持。
- **限制**：評測範圍聚焦固定網表（不含 sizing 協同修改），且目前以開源 PDK 環境為主。
- **對類比佈局軟體開發的啟示**：91.1% 能出圖 vs 23.0% 真合格的落差，直接說明了「能跑完流程」距離「工程可用」還有巨大鴻溝，也驗證了 **Agent Harness 如何把驗證回饋壓縮成高訊噪比訊號**對 test-time scaling 的決定性影響。

---

#### 18. AMS-LayoutBench：Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents
{: #ams-layoutbench}
- **作者與發表**：Tianrun Gou, Qingyao Yang, Vincent Xu, Charles Chen, Kevin Li, Bei Yu, Ngai Wong, Elvis Zhang｜arXiv:2612.24915（2026-12 提交）
- **連結**：<https://arxiv.org/abs/2612.24915>
- **問題**：傳統驗證只給「通過／失敗」二元結果（修好一條斷線但還有一條斷線時完全沒分，Agent 無法知道自己正在變好），而且標稱（nominal）後模擬會漏掉**元件失配（mismatch）**下的失效。
- **方法**：提出針對 18 個 SKY130 類比／混合訊號固定網表的基準 **AMS-LayoutBench**：（1）在個別位置層級對 DRC 合規性打分，並在萃取電路圖上對連通性分級評分；（2）對通過實體驗證的佈局進行成對模擬，在固定局部失配下獨立分離**空間梯度（spatial gradient）**效應。
- **關鍵結果**：在所有 18 個網表的受控測試中，重新接回一個閘極在 **98.6%** 的情況下能即時拉高連通性分數（即使其他斷線尚存）；在 4 個 Agent 共 216 次嘗試中，無失配下通過的 77 個佈局，**只有 39 個在失配條件下依然通過**——即使每顆電路給 3 次嘗試，每個 Agent 在失配測試下的解題數至少掉三分之一。
- **限制**：基準規模為 18 個 SKY130 電路，屬於中小型模組級評估。
- **對類比佈局軟體開發的啟示**：這對設計類比佈局 Agent 的 **Reward／回饋介面**是極關鍵的啟示——**千萬別只把 DRC/LVS 的 PASS/FAIL 丟給 Agent**，必須提供「局部位置級 DRC 分數＋萃取圖連通性分級分數＋失配／梯度敏感度」，才能讓搜尋與 RSI 迴圈有穩定的梯度可爬。

---

#### 19. BeyondDRC：Stress-Testing LLM Agents Against Human Experts in Analog IC Layout
{: #beyonddrc}
- **作者與發表**：Xintian Li, Zhishuai Zhang, Lu Jie｜arXiv:2612.35410（2026-12-21 提交）
- **連結**：<https://arxiv.org/abs/2612.35410>
- **問題**：目前幾乎所有 LLM 類比佈局論文都把「過 DRC + LVS + PEX + 標稱後模擬」當作成功終點；但真實流片中，通過這些基本驗證的佈局仍可能因 LDE 與可靠度缺陷而失效。
- **方法**：建構開源基準 **BeyondDRC**，收錄 30 個 SKY130A 類比電路，並以**耗時 248 小時打造的全客製人類專家佈局**作為同驗證器基準；提出嚴格帕累托勝率指標 **Stress-Win%**，涵蓋五大確定性一階物理壓力測試：**通孔冗餘（via redundancy）、電遷移（EM）、電阻性基板耦合、製程梯度、井區鄰近效應（WPE）**。
- **關鍵結果**：橫跨 9 個 LLM Agent 共 270 次執行，前沿模型基本驗證通過率高達 **86.7%–100%**（但所有 6 個非前沿模型在超過 60 元件的大電路全軍覆沒）。然而一旦進入隱藏的五大壓力測試，**94.5% 通過基本驗證的 Agent 佈局在至少一項壓力測試輸給人類專家**（幾乎普遍漏掉通孔冗餘；即便扣除通孔，仍有 **45.9%** 在其他四項物理效應落敗），人類專家在 Stress-Win% 上領先最強 Agent 達 **15.0 個百分點**。更關鍵的是干預實驗：**只給視覺截圖回饋無助降低落敗率**；迴圈內硬跑物理壓力求解器則太慢且易誘發局部補丁；反而是**精簡明確的佈局設計準則（concise layout guidelines）**在零求解器成本下大幅縮小差距。
- **限制**：五大壓力測試採用一階確定性物理模型（在 SKY130A 上實作），先進 FinFET 節點的實際多物理效應仍更複雜。
- **對類比佈局軟體開發的啟示**：**這篇是類比佈局軟體產品定位與 Agent Harness 設計的清醒劑**。它說明「過 DRC/LVS」很快就會被前沿模型商品化，真正區分玩具與工業級工具的戰場在 **Via Redundancy、EM、WPE、基板耦合與製程梯度**；而且在 Harness 設計上，把專家經驗轉成「**精簡硬性準則／內建編譯器規則**」，比盲目塞入 VLM 視覺回饋或昂貴求解器迴圈有效得多。

---

## 第三部：綜合觀點
{: #synthesis}

### 1. AI 會先改寫類比佈局流程的哪一段？
{: #synthesis-where}
綜合 2025–2026 年的實證，衝擊會呈現非常清晰的「**由外而內、由離散意圖向底層幾何推進**」的順序：
1. **最先被改寫：佈局意圖編排、階層規劃與 DRC/LVS 迭代修復（已進入實用邊緣）**。[TSUMIKI](#tsumiki)、[CASCoDe](#cascode) 與 [Who Plans, Who Edits?](#who-plans-who-edits) 已經證明，只要把動作空間封裝成**佈局意圖 DSL 或有界佈局算子**，並讓確定性工具與簽核檢查每步把關，LLM Agent（甚至地端 27B 開源模型）已經能在葉節點模組與多級放大器上產出高密度、零 DRC/LVS 的佈局，甚至在量產級高壓 DAC 上守住 0.005 LSB INL。
2. **緊接著被改寫：Sizing–Layout 閉環與寄生感知早期決策**。傳統軟體把前端 Sizing 與後端 Layout 切開，靠人類工程師來回傳檔；[CASCoDe](#cascode)（分層樹搜尋）與 [L2P](#l2p)（用確定性 PEX 預訓練減少 96.8% 模擬標註）正在把這條人工迴圈壓縮成十幾分鐘的自動閉環。
3. **正在出現裂縫但尚未全面替換：中間層擺置與繞線演算法**。在數位端，[arXiv:2612.35488](#beat-commercial) 已展示 Agent 能靠 RSI 從零寫出打敗商用流程的 C++ P&R 工具；在類比端，[APPlace](#applace)（AP 聯合最佳化）、[CleanRoute](#cleanroute)（Flush-line 格點＋IR-drop 電源樹）與 [Row-Based](#row-based) 合成仍是高度精巧的領域演算法，短期內 Agent 透過 [LAMP](#lamp) 這類「**可組合原語編排**」來駕馭它們，會比從零重寫更快落地。

### 2. 哪些部分依然困難、短期內守得住？
{: #synthesis-hard}
1. **超越 DRC/LVS 的深層物理與可靠度（LDE、WPE、Mismatch、EM、基板耦合）**：[AMS-LayoutBench](#ams-layoutbench) 顯示一加入失配測試，Agent 通過率立刻腰斬；[BeyondDRC](#beyonddrc) 更揭露 94.5% 通過 DRC/LVS 的 Agent 佈局在物理壓力測試輸給人類專家。這些隱性物理效應在標稱模擬裡「看不到」，正是資深類比設計師與工業級類比工具最深的門檻。
2. **大型子系統與跨先進製程 PDK 的長程一致性**：[BeyondDRC](#beyonddrc) 顯示非前沿模型在超過 60 元件的電路全軍覆沒；[TSUMIKI](#tsumiki) 雖靠編譯器抽象達成零再訓練遷移到商業 16nm FinFET，全過率仍僅 34%（11/32）。如何做階層式切分、跨層交接物件一致性（[2606.19795](#handoff-survey)）與 FinFET 嚴格規則編譯，仍是硬骨頭。
3. **獨立確定性簽核評估器（Golden Signoff）**：不論是數位從零寫工具的 [2612.35488](#beat-commercial)，還是類比的 [TSUMIKI](#tsumiki)、[CASCoDe](#cascode)、[Who Plans, Who Edits?](#who-plans-who-edits)，所有成功的 Agentic／RSI 系統都**絕對依賴一個獨立、精準、不可被 Agent 繞過的確定性簽核驗證器**。Agent 越強，高速且高保真的驗證與萃取引擎就越值錢。

### 3. 對 EDA 軟體內建 Agent、Harness 設計與 RSI 的具體啟示
{: #synthesis-harness}
對正在同時開發類比佈局軟體與產品內建 Agent 的團隊，這批論文給出五條可直接落地的架構原則：
1. **抽象層決定上限（Intent DSL + Deterministic Compiler）**：效法 [TSUMIKI](#tsumiki) 與 [Who Plans, Who Edits?](#who-plans-who-edits)，絕對不要讓 LLM 直接操作底層座標或多邊形。把類比佈局軟體的能力暴露為**製程無關的意圖 DSL、可組合擺置原語（[LAMP](#lamp)）與有界修復算子**，由確定性引擎保證底層幾何合法，才能同時做到「地端小模型可用」與「跨 PDK 遷移」。
2. **把二元 PASS/FAIL 改造成「分級物理回饋」**：效法 [AMS-LayoutBench](#ams-layoutbench)，在 Harness 層把 DRC/LVS/PEX 報告轉譯成**位置級違規分數、連通性圖分數、失配／梯度敏感度**。沒有連續或分級的回饋訊號，Agent 的 test-time scaling 與樹搜尋很容易原地打轉。
3. **精簡規則勝過盲目視覺回饋**：[BeyondDRC](#beyonddrc) 的對照實驗非常反直覺卻極有價值——塞入截圖給 VLM 看並未減少物理壓力落敗，反而是把通孔冗餘、EM、WPE 等專家經驗寫成**精簡準則（甚至內建進編譯器預設規則）**，在零求解器成本下效果最好。
4. **Planner／Editor 分層控成本**：效法 [Who Plans, Who Edits?](#who-plans-who-edits)，用強推理模型做高階拓撲規劃與異常升級（Planner），把明確的有界算子呼叫與局部修復交給便宜或地端模型（Editor），並由每步簽核合約兜底。
5. **用「可驗證回饋＋技能 Playbook」啟動有界 RSI**：[2612.35488](#beat-commercial) 與 [LAMP](#lamp) 共同指向一條務實的 RSI 路線——在類比佈局軟體裡，未必一開始就讓 Agent 改寫 C++ 核心，可以先讓它在沙盒中針對代表性電路反覆跑「試作 → 分級驗證 → 沉澱可重用技能 Playbook／編譯器規則」，等驗證器覆蓋到失配與 LDE 壓力測試後，再逐步開放底層啟發式演算法的自動演進。

---

## 第四部：常見引用說法的查核
{: #claim-check}

在 Agentic EDA 的討論與二手整理中，經常出現對下列論文的轉述，例如「某篇綜述指出瓶頸在交接」、「某篇論文用某個比喻形容 AI 的風險」。這些說法在轉述過程中，數字、名詞或語氣有時會被改動。本節把幾種**常見說法**逐條拿回**原文**比對，並說明出入**為什麼重要**。每一項都附上本文前面的精讀段落連結，方便回頭對照。

### 1. 《Agentic Electronic Design Automation: A Handoff Perspective》（[精讀](#handoff-survey)）
{: #check-handoff}
- **常見說法**：這篇香港中文大學的綜述（arXiv:2606.19795）回顧了 5,196 篇文獻，篩出 115 個 Agentic EDA 系統；HDL 生成的佔比從 60% 降到 30%；整個領域最大的瓶頸是「交接合法性（Handoff Validity）」。
- **原文實際內容**：數字部分**全部與原文一致**：去重後 5,196 筆檢索紀錄、115 個獨立系統；系統數從 2023 年 1 個、2025 年 46 個，到 2026 年 8 月底的 43 個；HDL 作為主要輸出的比例從 2024 年的 60% 降到 2026 年的 30%。不過原文**沒有**把「Handoff Validity」當作固定術語，它強調的是跨工具呼叫時，交接物件與中繼資料必須**相互一致（mutually consistent）**，以及接收端要有驗收證據。
- **為什麼重要**：差別在於問題的定義。「合法性」聽起來像單一產物的格式對不對；「一致性」則指出真正容易出錯的是**產物之間的搭配**，例如網表已更新但約束檔還是舊版。設計工具串接或 Agent 流程時，檢查重點應該放在後者。

### 2. 《The Dawn of Agentic EDA: A Survey of Autonomous Digital Chip Design》（[精讀](#dawn-agentic-eda)）
{: #check-dawn}
- **常見說法**：這篇綜述（arXiv:2512.23189）提出「Code-Reality Gap」與「Semantic Blindness」，並用「拿骰子引導手術刀（using dice to guide a scalpel）」形容讓機率模型處理零容錯物理設計的風險。
- **原文實際內容**：這些名詞**都逐字出現在原文**。但「拿骰子引導手術刀」在原文中是**被引用的批評者觀點**，作者接著表示這種看法誤解了 Agent 的角色，並提出「Neuro-Symbolic Handshake（神經符號握手）」：Agent 負責上層規劃，零容錯的計算交給確定性工具。
- **為什麼重要**：如果把這句比喻當成作者的結論，就會讀成「LLM 不適合碰 EDA」；原文的立場其實相反，是在說明**如何分工**才能讓 Agent 安全地參與設計。這直接影響我們對 Agent 該放在流程哪一層的判斷。

### 3. TcadGPT（[精讀](#tcadgpt)）
{: #check-tcadgpt}
- **常見說法**：在 TCAD 這類資料稀缺的領域，GPT-4o、DeepSeek 等通用模型表現不佳；TcadGPT（arXiv:2601.10128）透過領域專用流程達到 80% 的語法可執行率。
- **原文實際內容**：**與原文一致**。TcadGPT 在 SDE 可執行性測試達到 80.0% 語法通過率與 85.6% 語意準確率；在 264 題領域問答中，GPT-4o 為 46.6%、DeepSeek V3 為 50.0%、DeepSeek R1 為 52.3%。
- **為什麼重要**：這組數字支持一個工程判斷：越靠近底層工具腳本，通用模型越需要領域對齊。不過它衡量的是腳本能否執行，不能直接推論到需要多步幾何回饋的佈局任務。

### 4. 《LLM Agents Can Beat Commercial EDA Tool from Scratch》（[精讀](#beat-commercial)）
{: #check-beat-commercial}
- **常見說法**：這篇 2026 年 12 月 21 日發布、由 12 位作者撰寫的論文（arXiv:2612.35488）讓 LLM Agent 從零用 C++ 寫出實體設計工具；在 14 個案例中有 12 個達成 Setup Timing 收斂，商用流程為 10 個；Face-to-Face 3D 測試中單晶粒面積縮小約 40%；但評估時仍須呼叫商用工具做簽核檢查。
- **原文實際內容**：**全部與原文一致**，包括作者人數、發布日期、12/14 對 10/14、約 40% 面積縮減，以及由獨立評估器使用商用 EDA 工具驗證每個佈局並評估 PPA。需要補充的是，實驗對象是**數位標準元件流程**，不涉及類比佈局。
- **為什麼重要**：這篇常被用來說明「AI 已能取代 EDA 工具」，但原文同時顯示**簽核裁判仍由既有工具擔任**。把它套用到類比佈局時，也要記得數位與類比在約束和物理效應上的差異。

### 5. 物理代理模型與 PINN 的三筆參考資料
{: #check-surrogates}

#### 5a. IEEE ECTC 2026 特別議程（[精讀](#ectc-2026)）
{: #check-ectc-2026}
- **常見說法**：ECTC 2026 有一場「AI-Enabled EDA for Multi-Physics Advanced Packaging」特別議程，顯示學界與封裝界已用神經算子或 PINN 取代耗時的數值模擬。
- **原文實際內容**：這場議程與官方簡報**確實存在**，也確實提到以神經算子熱代理模型取代 Lumerical HEAT 掃描。但它是**研討會簡報彙編，不是單篇同儕審查論文**；簡報本身也提醒 AI/ML 代理模型「very fast but potentially very imprecise（很快，但可能很不準）」。
- **為什麼重要**：把簡報當成論文引用，會高估這項技術的驗證程度；原文的保留態度也提醒我們，代理模型適合做早期篩選，不宜直接當作簽核依據。

#### 5b. DATE 2026 論文 EMaper（[精讀](#emaper)）
{: #check-emaper}
- **常見說法**：EMaper 是 DATE 2026 的一篇論文，被歸在「物理代理模型與 PINN」之下，與電磁場、矽光子或熱模擬的 AI 代理模型一起討論。
- **原文實際內容**：論文確實存在，但標題是「Cross-level Electromigration Aware Placement and Routing EDA Workflow」。這裡的 **EM 是 Electromigration（電遷移）**，不是 Electromagnetic（電磁場）；內容是把物理知情的電遷移精簡模型與熱模擬器，提前納入擺置與繞線，用來預測並緩解互連線的電遷移熱點。
- **為什麼重要**：縮寫相同但主題不同。若誤讀成電磁場代理模型，就會錯過它真正的價值：把**可靠度（電遷移）檢查前移到佈局階段**，這對高電流的類比路徑同樣有參考意義。

#### 5c. 2025 年 9 月的 VLSI/RF PINN 論文（[精讀](#pinn-vlsi-rf)）
{: #check-pinn-vlsi-rf}
- **常見說法**：2025 年 9 月有一篇 PINN 論文，用馬克士威方程近似 VLSI/RF 的電磁場，代表 AI 代理模型正在挑戰傳統物理求解器。
- **原文實際內容**：論文確實存在，作者為東南大學 Haijian Zhang，2025-09-29 發表於 *Journal of Computing and Electronic Information Management*（JCEIM），宣稱比傳統矩量法快 45–150 倍、平均絕對誤差低於 3.8%。但它是**單一作者、發表於非主流開放取用期刊**的論文，缺乏 EDA 頂會等級的公開基準與獨立複現。
- **為什麼重要**：引用時若不區分來源的驗證程度，容易把初步結果當成已被廣泛確認的進展。
