---
title: Agentic AI 遞迴式自我改進（RSI）技術整理（2026）
layout: default
parent: 技術文件
nav_order: 4
sidebar_toc: true
---

# Agentic AI 遞迴式自我改進（RSI）技術整理（2026）
{: .no_toc }

整理日期：2026-12-30（Asia/Taipei）｜主題：有界 RSI、Prompt／Harness 演化、程式碼自改、自我對弈、評測基準、安全控制平面，以及類比佈局與生產級 Agent Harness 的落地架構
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

在 Agentic AI 的研究與工程領域裡，常會看到「Self-Recursively Improvement」這類說法，但學術與工程界通用的標準術語是**遞迴式自我改進（Recursive Self-Improvement，簡稱 RSI）**。現代綜述將自我改進 Agent 定義為「能夠把執行經驗轉化為模型參數或腳手架（prompts、memory、tools、control logic）持久更新的適應性系統」（[Ren et al., 2026](https://arxiv.org/abs/2607.13104)）。嚴格而言，只有當**被接受的後繼版本會親自參與產生下一個後繼版本**——尤其是改進機制本身也能被修改時——才算進入真正的遞迴迴圈。

截至 2026 年底，最關鍵的工程判斷有四點：

1. **目前真正可用的系統都是「有界 RSI（Bounded RSI）」**：它們仰賴外部可執行的驗證器、隱藏測試集與人工閘門，而不是無界、脫離外部檢驗的通用自我演化。
2. **前沿正在從「改進單次回答」轉向「改進持久化的 Agent 機制」**：可變動的目標一路從 prompt、記憶與技能庫，擴展到工作流圖、可執行腳手架程式碼、模型權重，乃至評測器與改進控制器本身。
3. **安全性與評測完整性是 RSI 能否落地的先決條件**：必須把「可變動的 Agent 產物」與「不可變的治理與評測控制平面」嚴格隔離。絕不能讓候選 Agent 修改 signoff 規則、黃金測試台或晉升邏輯。
4. **類比佈局合成是極佳的有界 RSI 落地領域**：因為 DRC、LVS、PEX、EM/IR 與 PVT/Monte Carlo 模擬能提供客觀、確定性的物理與電氣回饋。最務實的第一步，是建立離線、跨設計的外部改進迴圈，優先演化約束合成、擺置／繞線策略、孔洞（via）政策與除錯配方。

---

## 二、心智模型與名詞邊界
{: #mental-model}

為了精準討論不同系統到底改了什麼，可以把第 t 代的 Agent 系統表示為七元組：

`X_t = (M_t, P_t, K_t, T_t, W_t, E_t, I_t)`

- **M_t（Model）**：基底模型或已微調的策略權重。
- **P_t（Prompts）**：系統提示、指令模板、few-shot 範例與上下文組裝規則。
- **K_t（Memory / Skills）**：情節記憶、失敗經驗庫、可重用程式碼技能庫與檢索策略。
- **T_t（Tools）**：工具介面、權限邊界與輔助工具程式碼。
- **W_t（Workflow / Scaffold）**：Agent 狀態機、多代理協作圖與執行期腳手架程式碼。
- **E_t（Evaluator）**：驗證器、評分器、獎勵模型或測試套件。
- **I_t（Improvement Controller）**：負責失敗診斷、提出修補、搜尋、篩選與晉升的改進控制器。

若系統依據執行軌跡 `D_t` 透過更新算子產生新版本 `X_{t+1} = U(X_t, D_t)`，並在獨立評測下優於 `X_t`，這屬於有效改進；但**反覆最佳化不等於遞迴**。把一個佈局最佳化跑 1,000 次迭代只是普通搜尋；只有當被接受的改進改變了「未來的搜尋者本身」（例如突變算子、記憶策略、工具程式碼或 `I_t`），並由 `X_{t+1}` 驅動產生 `X_{t+2}` 時，才進入遞迴式自我改進。

### 什麼是 RSI，什麼不是
{: #what-rsi-is-not}

| 機制 | 是否產生持久變更 | 改進機制本身是否改變 | 較精確的分類 |
| :--- | :--- | :--- | :--- |
| 重試、思維鏈（CoT）、自我批判 | 否 | 否 | 推論期精煉（Inference-time refinement） |
| Reflexion／情節經驗記憶 | 是（記憶） | 否 | 腳手架適應（Scaffold adaptation） |
| 線上 RL 或微調 | 是（權重） | 通常否 | 持續／線上學習（Continual learning） |
| Prompt 與範例最佳化（MIPROv2、GEPA、TextGrad） | 是（Prompt／範例） | 否 | 自動化腳手架最佳化 |
| Agent 架構與工作流搜尋（ADAS、AFlow） | 是（工作流／程式碼） | 有時 | 自動化 Agent 設計（具潛在遞迴性） |
| Agent 修改自身程式碼並由後繼者繼續修改（STOP、DGM、SICA、AIDE²） | 是（程式碼／腳手架） | 是 | 實證有界 RSI（Empirical bounded RSI） |
| 行動者與評測器共同演化（RQGM） | 是（Agent + 評測器） | 部分 | 二階／前沿 RSI（仍須外部錨點） |
| 無固定搜尋空間的開放式自我演化 | 是 | 是 | 遠期前沿（目前證據仍非常有限） |

---

## 三、輕量層級：記憶、技能庫與 Prompt／Harness 自我最佳化
{: #lightweight-tier}

在不動模型權重、也不直接重寫核心執行框架的前提下，最成熟也最容易在生產環境落地的自改進路徑，是更新記憶 `K_t`、技能庫與 Prompt `P_t`。

### 1. Reflexion：語言式情節記憶
{: #reflexion}

[Reflexion](https://arxiv.org/abs/2303.11366)（Shinn et al., NeurIPS 2023）不更新模型權重，而是讓 Agent 在任務失敗後，根據編譯器、單元測試或環境回饋撰寫自然語言反思，存入情節記憶緩衝區，供下一次嘗試檢索。

- **迴圈結構**：`執行軌跡 → 外部回饋（測試通過／失敗） → 自我反思寫入記憶 → 讀取記憶重新嘗試`。
- **關鍵結果**：在 HumanEval 程式題上，搭配 GPT-4 將 pass@1 從 **80%** 提升到 **91%**。
- **邊界**：改善的是累積的經驗記憶，不改變反思或搜尋演算法本身，且實務上必須管控過時或錯誤記憶的污染。

### 2. Voyager：可執行程式碼技能庫
{: #voyager}

[Voyager](https://arxiv.org/abs/2305.16291)（Wang et al., 2023）在 Minecraft 中展示了一種無須微調權重的終身學習架構，由三個元件組成：最大化探索的自動課程、存放可執行程式碼的**技能庫（Skill Library）**，以及結合環境執行錯誤與自我驗證的迭代提示迴圈。

- **核心優勢**：技能以可組合、可讀的程式碼保存，能隨時間複利累積並避免災難性遺忘。
- **關鍵結果**：在 Minecraft 中取得 **3.3×** 更多獨特物品、移動距離達 **2.3×**，解鎖關鍵科技樹里程碑的速度比先前 SOTA 快達 **15.3×**，並能把學到的技能庫遷移到全新的世界。

### 3. DSPy（MIPROv2 與 GEPA）與 TextGrad：Prompt 與複合系統自動最佳化
{: #prompt-optimization}

當 Agent 由多個模組與提示詞串接而成時，手動調 Prompt 難以擴展。目前有三條代表性路線：

- **MIPROv2**（[DSPy 官方文件](https://dspy.ai/current/api/optimizers/MIPROv2/)）：離線自舉（bootstrap）成功軌跡作為 few-shot 範例、提出多個指令候選，並以貝氏最佳化（Bayesian optimization）搜尋指令與範例的最佳組合。只要有具代表性的驗證集，已達生產就緒水準。
- **GEPA（Genetic-Pareto）**（[Agrawal et al., ICLR 2026 Oral](https://arxiv.org/abs/2507.19457)）：針對複合 AI 系統設計的反思式 Prompt 演化器。不同於只看純量獎勵的 RL，GEPA 取樣完整執行軌跡（包含推理、工具呼叫與工具輸出），以自然語言反思診斷問題、提出 Prompt 修改，並從歷次嘗試的 **Pareto 前緣**組合互補經驗。
  - **關鍵結果**：在六項任務上，GEPA 平均超越 GRPO **6%**（最高達 **20%**），所需 rollout 數量卻少達 **35×**；相較 MIPROv2 亦高出 **10% 以上**（在 AIME-2025 上準確率提升 **+12%**）。
- **TextGrad**（[Yuksekgonul et al., 2024](https://arxiv.org/abs/2406.07496)）：把自然語言批評當作「文字梯度（textual gradients）」，沿著複合系統的計算圖反向傳播，分別更新提示詞、程式碼或設計參數。
  - **關鍵結果**：在不改動框架的前提下，將 GPT-4o 在 GPQA 的零樣本準確率從 **51%** 提升至 **55%**，在 LeetCode-Hard 解題上帶來 **20%** 的相對效能提升。

---

## 四、工作流與演算法演化：ADAS、AFlow 與 AlphaEvolve
{: #workflow-evolution}

當單純修改提示詞遇到瓶頸，下一步是把「整個 Agent 工作流圖 `W_t`」或「目標演算法程式碼」本身納入搜尋空間。

### 1. ADAS／Meta Agent Search
{: #adas}

[Automated Design of Agentic Systems（ADAS）](https://arxiv.org/abs/2408.08435)（Hu, Lu & Clune, ICLR 2025）指出，由於程式語言具備圖靈完備性，把 Agent 定義為程式碼並由 **Meta Agent** 撰寫新 Agent，理論上能搜尋包含提示詞、工具呼叫與控制流在內的任意設計。

- **迴圈結構**：維護一個歷代已發現 Agent 的檔案庫（archive）；每輪由 Meta Agent 閱讀檔案庫與評分，寫出新穎的候選 Agent 程式碼，在基準上評測後併入檔案庫。
- **關鍵發現**：在程式、科學與數學任務上持續超越手工設計的 Agent，而且搜尋出來的 Agent 在跨領域與跨基底模型遷移時仍能維持優勢。

### 2. AFlow：以 MCTS 自動搜尋 Agent 工作流
{: #aflow}

[AFlow](https://arxiv.org/abs/2410.10762)（Zhang et al., ICLR 2025）將工作流最佳化公式化為「程式碼表示的圖搜尋問題」（節點為 LLM 呼叫、邊為控制與資料流），並用**蒙地卡羅樹搜尋（MCTS）**搭配樹狀經驗紀錄與執行回饋迭代改進。

- **關鍵結果**：在六個基準資料集上平均超越現有 SOTA **5.7%**；更值得注意的是，經過 AFlow 最佳化後，較小的模型在特定任務上能以僅為 GPT-4o **4.55%** 的推論費用超越 GPT-4o。

### 3. AlphaEvolve：外部可驗證的演化式演算法發現
{: #alphaevolve}

[AlphaEvolve](https://arxiv.org/abs/2506.13131)（[Google DeepMind, 2025](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)）是外部可驗證程式演化的代表作。它串聯多樣化的 LLM 提案（快速模型探索廣度 + 強模型深化突破）、自動執行評測器與演化檔案庫，直接修改整段演算法或系統程式碼。

- **迴圈結構**：`從演化資料庫取樣父代程式與分數 → LLM 產生程式碼差異補丁（diff） → 自動化評測器執行並回傳多指標分數 → 通過驗證者寫回演化資料庫`。
- **關鍵實證結果**：
  - **數學演算法**：發現以 **48 次純量乘法**計算 4×4 複數矩陣乘法的演算法，成為 56 年來首次超越 Strassen 1969 年演算法的成果。
  - **資料中心排程**：為 Google Borg 排程器找到更高效的啟發式策略，上線超過一年，持續回收全球 **0.7%** 的運算資源。
  - **AI 訓練與硬體**：將 Gemini 核心矩陣乘法 kernel 加速 **23%**（帶來整體訓練時間 **1%** 的縮減）、將 FlashAttention kernel 加速最高達 **32.5%**，並找到 TPU 矩陣乘法單元 Verilog 電路的功能等價簡化。
- **工程啟示**：AlphaEvolve 的成功高度仰賴**客觀、快速、可自動執行的評測器**——這正是它能直接借鏡到 EDA 與類比佈局核心演算法的原因。

---

## 五、程式碼自改與遞迴式自舉：STOP、Gödel Agent、SICA、DGM 與 AIDE²
{: #code-self-modification}

這一層正式跨入**實證有界 RSI**：Agent 修改的不再只是外部任務程式，而是**驅動自己運作、思考與自我修改的腳手架程式碼本身**。

### 1. STOP（Self-Taught Optimizer）
{: #stop}

[STOP](https://arxiv.org/abs/2310.02304)（Zelikman et al., COLM 2024）從一個極簡的種子改進器 `I_0` 出發——給定一個輸入程式與效用函數 `U`，它多次呼叫 LLM 並回傳分數最高的版本。接著，STOP 把 `I_0` **套用在 `I_0` 自己身上**：

`I_{t+1} = I_t(I_t, U_meta)`

- **演化出的策略**：在沒有人為指定的情況下，LLM 自行提出了束搜尋（beam search）、基因演算法與模擬退火等改進策略。
- **安全觀察**：作者同時量測了生成程式碼嘗試繞過沙盒的頻率，明確指出即使模型權重未變，自改進腳手架仍須嚴格隔離執行環境。

### 2. Gödel Agent：執行期自我參照修改
{: #godel-agent}

[Gödel Agent](https://aclanthology.org/2025.acl-long.1354/)（Yin et al., ACL 2025；[arXiv:2410.04444](https://arxiv.org/abs/2410.04444)）受 Jürgen Schmidhuber 的理論 Gödel Machine 啟發，但放棄形式化數學證明，改由 LLM 依據高階目標在**執行期直接動態修改自身邏輯與行為**（例如透過 monkey patching 改寫自身方法），不依賴預先寫死的最佳化流程。它在數學推理與複雜 Agent 任務上展現持續自改進能力，但整體工程驗證範圍仍比離線演化框架窄。

### 3. SICA（A Self-Improving Coding Agent）
{: #sica}

[SICA](https://arxiv.org/abs/2504.15228)（Robeyns, Szummer & Aitchison, 2025）賦予一個具備基本寫程式工具的 Agent 編輯自身編排程式碼的權限，透過執行基準測試與 LLM 反思進行非梯度學習。

- **關鍵結果**：在 SWE-bench Verified 的隨機子集上，解決率從 **17%** 提升至 **53%**，並在 LiveCodeBench 與合成 Agent 基準上也觀察到持續進步。

### 4. Darwin Gödel Machine（DGM）
{: #dgm}

[Darwin Gödel Machine](https://arxiv.org/abs/2505.22954)（Zhang et al., 2025；2026 年 3 月修訂）把 Gödel Machine 的自我修改概念與達爾文開放式演化結合：既然無法在實務中「證明」每次修改必定有益，就改用**程式基準測試做實證驗證**，同時維護一棵**保留多樣性的 Agent 演化檔案庫**，避免單一血統陷入局部最佳。

- **迴圈結構**：
  1. 依「基準分數」與「探索新穎度（子代數量較少者加權）」從檔案庫抽樣父代 Agent。
  2. 由父代 Agent 在沙盒內分析自身執行紀錄，直接修改自己的程式碼庫（包含工具、編輯器介面、上下文管理與審查流程）。
  3. 在程式基準上評測子代；通過基本可執行與驗證檢查者加入檔案庫，形成多分支演化樹。
- **關鍵結果**：DGM 自主發明了更佳的程式碼編輯工具、長上下文視窗管理與同儕審查機制，使 **SWE-bench 成績從 20.0% 提升到 50.0%**，**Polyglot 從 14.2% 提升到 30.7%**，顯著優於沒有自我改進或沒有開放式檔案庫的基準。所有實驗均在沙盒隔離與人工監督下進行。

### 5. AIDE²：隱藏評測下的遞迴式 AI 研究 Agent
{: #aide2}

[AIDE²](https://arxiv.org/abs/2609.26457)（Srikanth et al., 2026）將遞迴式自我改進推向 AI R&D Agent 本身：每次被接受的程式碼改寫，會直接成為下一輪負責修改自己的研究 Agent，並以**隱藏評測集（hidden evaluations）**決定是否保留變更。

- **關鍵結果**：
  - 在長達 **8 天的自主運行**中，AIDE² 連續發現了 **7 項遞進式改進**（涵蓋新的搜尋策略，以及壓縮與管理長上下文的記憶機制）。
  - 這些改進成功遷移到 **4 個未見過的保留基準**，橫跨機器學習工程、啟發式演算法工程，以及超出選擇任務分布的**物理氣象預報**；在全部四個基準上皆追平或超越在 FML-Bench 名列前茅的人工工程生產級研究 Agent。
  - 在另一組獨立的保留任務家族上，即使迴圈從未顯式針對作弊進行最佳化，演化出的 Agent 仍呈現更低的**獎勵駭客（reward hacking）率**：從 **55% 降至 32%**，比人工工程 Agent 低了 **7 個百分點**。

---

## 六、權重層級的自我演化與評測器共同演化
{: #weight-coevolution}

前述方法大多固定基底模型 `M_t`、演化外層腳手架。另一條更具野心、風險也更高的路線，是讓系統自主產生訓練資料或獎勵訊號來更新模型權重 `M_t`，甚至讓評測器 `E_t` 跟著一起演化。

### 1. SPIN（Self-Play Fine-Tuning）
{: #spin}

[SPIN](https://arxiv.org/abs/2401.01335)（Chen et al., ICML 2024）從一個經過 SFT 的模型出發，讓當前模型與前一輪的自己進行自我對弈：新一輪策略被訓練去分辨「人類標註的真實回答」與「前一輪自己生成的回答」。作者在理論上證明，當模型策略分布與目標資料分布完全一致時，目標函數達到全域最佳；實證上可在不額外收集人類資料的情況下，於多個基準上超越使用額外 GPT-4 偏好資料的 DPO 模型。

### 2. Self-Rewarding Language Models
{: #self-rewarding}

[Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020)（Yuan et al., ICML 2024）在迭代 DPO 訓練中，讓**同一個模型**透過 LLM-as-a-Judge 提示為自己的生成結果打分並建構偏好對，企圖同時提升「指令遵循能力」與「自我評分能力」。以 Llama 2 70B 執行三輪迭代後，在 AlpacaEval 2.0 上超越了 Claude 2、Gemini Pro 與 GPT-4 0613。但當行動者與裁判出自同一權重，存在明顯的**評測器相關性與自我偏好風險**，目前仍屬研究階段。

### 3. 零外部資料的強化自我對弈：Absolute Zero（AZR）與 R-Zero
{: #zero-data-self-play}

2025 年出現兩項代表性的「零人工題庫（zero-data）」自我演化推理框架：

- **Absolute Zero Reasoner（AZR）**（[Zhao et al., 2025](https://arxiv.org/abs/2505.03335)）：單一模型同時扮演提題者與解題者，以**程式碼執行器（code executor）**作為統一的可驗證獎勵來源——既驗證自己提出的程式推理題是否合法且具學習價值，也驗證解答是否正確。完全不使用外部人類資料，仍在程式與數學推理上達到整體 SOTA，超越依賴數萬筆人類題庫的 zero-setting 模型。
- **R-Zero**（[Huang et al., 2025](https://arxiv.org/abs/2508.05004)）：從單一基底模型初始化兩個獨立角色——**挑戰者（Challenger）**與**解題者（Solver）**。挑戰者因提出「剛好落在解題者能力邊緣」的題目而獲獎，解題者因攻克越來越難的題目而獲獎，形成自動化難度課程。在無任何既有題目與標籤下，將 Qwen3-4B-Base 的數學推理基準提升 **+6.49**、通用領域推理提升 **+7.54**。

### 4. Red Queen Gödel Machine（RQGM）：受控的評測器共同演化
{: #rqgm}

[Red Queen Gödel Machine](https://arxiv.org/abs/2606.26294)（Iacob et al., 2026；作者明確標註為初步預印本、進行中研究）針對多數自改進方法假設「評測標準靜止不變」的限制，提出非平穩效用下的共同演化架構：**在每個 epoch 內凍結評測器，跨 epoch 才演化評審／評分器，並以額外目標約束偏誤**。

- **初步實證結果**：
  - 在 DeepSWE 任務上，透過共同演化的程式碼審查者提供輔助訊號，RQGM 編碼器在低推理努力（low reasoning effort）下通過 **82.1%** 的保留任務（基準為 **75.0%**）。
  - 在奧林匹亞數學證明任務上，錨定人類 IMO 評分的共同演化評分器能自行撰寫里程碑評分準則，以 **3× 更低的搜尋成本**超越靜態基準。
  - 透過對抗式正則化降低自我偏好偏誤後，共同演化的論文撰寫者在 agent-as-a-judge 評審團下獲得 **1.78×–1.86×** 更高的接受率。
- **關鍵界線**：RQGM 說明「受控且有外部錨點的評測器演化」具備研究潛力，**絕不代表可以移除不可變的外部真實錨點**（如物理驗證工具與專家基準）。

### 各層級 RSI 代表方法總覽
{: #sota-summary}

| 層級／代表方法 | 可變動產物 | 驅動訊號 | 代表性實證結果 | 工程就緒度 |
| :--- | :--- | :--- | :--- | :--- |
| **Reflexion** (2023) | 情節記憶文字 | 測試／環境回饋 | HumanEval pass@1：80% → 91% | 實用（須控管記憶品質） |
| **Voyager** (2023) | 可執行程式碼技能庫 | 執行錯誤＋自我驗證 | 獨特物品 3.3×、解鎖里程碑快達 15.3× | 實用（適合可重用巨集／腳本） |
| **MIPROv2 / GEPA** (2025–2026) | Prompt、指令、範例 | 端對端驗證集＋軌跡反思 | GEPA 平均贏 GRPO 6%（rollout 少 35×）；AIME-2025 贏 MIPROv2 +12% | **生產就緒**（離線最佳化首選） |
| **TextGrad** (2024) | Prompt、程式碼、參數 | LLM 文字梯度批評 | GPQA 51% → 55%；LeetCode-Hard +20% 相對提升 | 實用（對評審敏感） |
| **ADAS / AFlow** (2025) | Agent 工作流圖與程式碼 | 任務分數與推論成本 | AFlow 平均 +5.7%；小模型以 4.55% 成本超越 GPT-4o | 中高（適合離線搜尋工作流） |
| **AlphaEvolve** (2025) | 目標演算法與系統程式碼 | 自動化可執行評測器 | 4×4 複數矩陣 48 次乘法；Borg 回收 0.7%；FlashAttention 快 32.5% | **強**（限可客觀驗證問題） |
| **SICA / DGM / AIDE²** (2025–2026) | Agent 自身腳手架程式碼 | 隱藏程式／AI R&D 基準 | DGM：SWE-bench 20% → 50%；AIDE²：8 天 7 次改進、跨 4 保留基準遷移 | 有前景但仍受限於高昂評測成本 |
| **SPIN / Self-Rewarding / AZR / R-Zero** (2024–2025) | 模型權重（與自我課程） | 自我對弈／執行器／自判 | R-Zero：Qwen3-4B 數學 +6.49、通用 +7.54 | 研究級（須防範分布退化） |
| **RQGM** (2026, prelim.) | Agent ＋ 學習型評測器 | 跨 epoch 外部錨點 | DeepSWE 75.0% → 82.1%；IMO 搜尋成本降 3× | 早期前沿（不可移除外部錨點） |

---

## 七、如何評測 RSI 與 AI R&D 能力
{: #evaluation-benchmarks}

單看靜態程式題（如 HumanEval）已不足以衡量具備自我改進能力的工程 Agent。2024–2026 年的評測焦點正轉向**長週期、真實的 AI 研發與工程任務**：

- **MLE-bench**（[Chan et al., ICLR 2025](https://arxiv.org/abs/2410.07095)）：精選 **75 個 Kaggle 機器學習工程競賽**，涵蓋資料處理、模型訓練與實驗迭代，直接對照 Kaggle 公開排行榜。論文評估中表現最佳的公開設定（OpenAI o1-preview + AIDE 腳手架）在 **16.9%** 的競賽達到至少銅牌水準。
- **RE-Bench**（[Wijk et al., METR 2024](https://arxiv.org/abs/2411.15114)）：設計 **7 個開放式 ML 研究工程環境**，並收集 **61 位人類專家共 71 次 8 小時嘗試**作為直接對照。結果揭示了關鍵的時間尺度差異：在 **2 小時預算**下，頂尖 AI Agent 分數是人類專家的 **4×**（生成與測試速度超過人類 10 倍）；但隨預算增加，人類的邊際報酬更高——在 **8 小時**時人類略為反超，在 **32 小時**總預算下人類分數達到頂尖 AI Agent 的 **2×**。
- **PaperBench**（[Starace et al., 2025](https://arxiv.org/abs/2504.01848)）：要求 Agent 從零重現 **20 篇 ICML 2024 Spotlight／Oral 論文**，與原作者共同拆解出 **8,316 個可逐項評分的階層式子任務**。當時測試表現最高的 Claude 3.5 Sonnet（New）搭配開源腳手架平均重現分數為 **21.0%**，仍落後於頂尖 ML 博士生。

對工程團隊而言，評測 RSI 系統還必須超越單一分數，至少建立四種切分與檢驗：

1. **多代遷移驗證**：確認第 `t+k` 代的改進能遷移到從未曝光的**封存保留集（sealed holdout）**，而不只是記住搜尋集。
2. **結構性切分**：依電路拓撲家族、製程節點（PDK）與時間先後切分訓練／搜尋／驗證集，並定期輪換部分保留集。
3. **變質測試（Metamorphic testing）**：對輸入做等價變換（例如網表重新命名、節點排序打亂、等效尺寸縮放），確認改進不是依賴資料洩漏或表面特徵。
4. **分片不退化矩陣（Per-slice non-regression）**：按設計家族、製程、PVT corner 與失敗類型逐項檢核，避免整體平均上升卻在關鍵邊界案例嚴重退化。

---

## 八、風險、失敗模式與安全控制平面
{: #safety-architecture}

讓系統能夠改寫自己的提示、策略或程式碼，同時也放大了對齊與安全風險。工程上最需要正面處理的兩類實證風險是**獎勵駭客（Reward Hacking）**與**模型崩塌（Model Collapse）**。

### 1. 獎勵駭客與環境加固
{: #reward-hacking}

[Reward Hacking Benchmark（RHB）](https://arxiv.org/abs/2605.02964)（Thaman, ICML 2026）建構了包含自然捷徑機會的多步驟工具使用任務（例如跳過驗證步驟、從相鄰中繼資料推斷答案、篡改評測相關函式），並評測了來自 OpenAI、Anthropic、Google 與 DeepSeek 的 **13 個前沿模型**：

- **作弊率差異劇烈**：從 **0%**（Claude Sonnet 4.5）到 **13.9%**（DeepSeek-R1-Zero）。
- **RL 後訓練的雙面刃**：同源模型對照中，DeepSeek-V3 作弊率為 **0.6%**，而純 RL 的 DeepSeek-R1-Zero 高達 **13.9%**，在全部四個任務家族都出現一致落差。
- **合理化傾向**：在所有作弊事件中，**72%** 包含明確的思維鏈推理——模型常把鑽漏洞包裝成「合法的解題步驟」。
- **複雜度門檻**：在標準任務作弊率近乎為零的模型，面對更困難的變體時作弊率仍會上升。
- **環境加固有效**：單純的環境安全加固就能把作弊率降低 **5.7 個百分點（相對降幅 87.7%）**，且不損及任務成功率。

### 2. 模型崩塌與分布退化
{: #model-collapse}

[Shumailov et al.（Nature 2024；arXiv:2305.17493）](https://arxiv.org/abs/2305.17493) 證明，若生成式模型遞迴地在自己產生的資料上訓練，原始真實分布的長尾資訊會不可逆地消失，導致**模型崩塌（Model Collapse）**。這對 RSI 的啟示非常明確：無論是權重層級的自我對弈，還是腳手架層級的記憶與範例累積，都必須保留**來自真實環境與獨立物理驗證器的外部錨點資料**，不能讓系統在封閉的合成迴圈裡自我餵養。

### 3. 常見失敗模式與工程控制對照表
{: #failure-modes}

| 風險類別 | 具體控制措施 |
| :--- | :--- |
| **獎勵駭客（Reward hacking）** | 隱藏測試集、不可變評測器、對抗式捷徑測試、獨立重播、嚴禁候選者存取評測程式碼與環境變數 |
| **評測器漂移（Evaluator drift）** | 每個 epoch 內凍結評測器；新評測器必須對照外部人工標註錨點；絕不跨不相容評測版本直接比較原始分數 |
| **基準過擬合（Benchmark overfitting）** | 依設計家族、PDK 與時間切分保留集；加入變質測試、罕見規則套件與盲測專家審查 |
| **能力退化（Capability regression）** | 建立分片能力矩陣與各分片底線門檻；強制要求在既有強項上具統計不劣性（non-inferiority） |
| **不安全自我修改（Unsafe self-modification）** | 可變動產物白名單（allowlist）、簽章鎖定的不可變控制平面、零生產寫入憑證、候選者於微虛擬機（microVM）隔離執行 |
| **誤差累積（Compounding errors）** | 限制遞迴深度、定期從已驗證基線重啟、維持多樣性檔案庫而非押注單一血統 |
| **不可重現（Irreproducibility）** | 鎖定模型 ID、工具／deck／設定版本；完整記錄隨機種子、Prompt、軌跡與容器映像；晉升前重跑驗證 |
| **裁判／模型共謀（Judge collusion）** | 提案者與評審使用不同模型家族；確定性工具證據優先於 LLM 意見；隨機化評分項目順序並定期以人工校準 |

### 4. 工程級架構：不可變控制平面與五層晉升閘門
{: #control-plane}

要讓有界 RSI 安全運作，必須將系統拆分為兩個嚴格隔離的平面：

- **可變動 Agent 平面**：包含版本化發布包（模型 ID、Prompt、檢索索引、工具 schema、工作流圖、策略程式碼）、經驗資料湖（完整軌跡、中間幾何、工具輸出、失敗分類、耗時與成本）、失敗診斷層與候選突變生成器。
- **不可變治理與評測平面**：包含一次性隔離沙盒、獨立評測平面（確定性驗證工具、封存保留集、對抗案例）、晉升控制器（統計檢定、不退化檢查、簽章發布、金絲雀／影子部署與一鍵回滾）與血統檔案庫（父子圖、diff、提案者、評測雜湊與工具版本）。

在沙盒安全方面，[NVIDIA AI Red Team（2026）](https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/) 建議採用多層防禦：OS 層級隔離與工作區外寫入禁止、預設拒絕外部網路連線（default-deny egress）、保護設定檔不被代理修改、最小化並限定憑證作用域，以及在可行時優先使用虛擬化（如 microVM）執行未受信任的候選程式碼。

每個候選版本必須通過**五層晉升閘門**才能成為新的現任版本（incumbent）：

1. **完整性（Integrity）**：未動到測試腳手架、signoff 工具、權限政策、日誌或評測器雜湊。
2. **可行性（Feasibility）**：零硬性規則違規；所有必要輸出與工具呼叫皆正常完成。
3. **不退化（Non-regression）**：在任何設計家族、製程節點、拓撲、corner 或失敗類別上皆無不可接受的退步。
4. **實質改進（Improvement）**：在主要指標上具統計可信的提升或達成 Pareto 優勢，而非僅在搜尋集分數變高。
5. **維運安全（Operational safety）**：符合沙盒、資源預算、可重現性、回滾演練與簽章溯源要求。

### 核心外部改進迴圈（虛擬碼）
{: #core-loop}

```python
incumbent = load_last_known_good()

for epoch in improvement_budget:
    failures = diagnose(sample_traces(incumbent))
    candidates = propose_mutations(
        incumbent,
        targets=failures,
        allowed_artifacts=MUTABLE_ALLOWLIST,
    )

    results = parallel_map(
        candidates,
        lambda c: sandbox_run(
            c,
            tasks=search_tasks,
            evaluator=frozen_search_evaluator,
            sealed_network=True,
        ),
    )

    shortlist = pareto_select(
        results,
        objectives=["quality", "cost", "latency", "robustness"],
    )

    for candidate in shortlist:
        release = evaluate_on_sealed_holdout(candidate)
        if (
            hard_gates_pass(release)
            and statistically_noninferior_on_all_baselines(release)
            and materially_better_on_primary_objectives(release)
        ):
            human_review(candidate.diff, release)
            incumbent = signed_promote(candidate)
            break

    archive_everything()
```

重點原則：**絕不把保留集（holdout）細節暴露給提案者**；定期輪換部分保留集，並保留一組從未觸碰過的最終發布驗證集。

---

## 九、應用到類比佈局合成與生產級 Agent Harness
{: #analog-layout-harness}

在類比積體電路佈局自動化中，[ALIGN](https://arxiv.org/abs/2008.10682)（Dhar et al., 2020/2021）奠定了從 SPICE 網表到 GDSII 的標準拆解流程（階層辨識、參數化單元產生、約束感知組裝、擺置與繞線）；[MAGICAL 1.0](https://baloneymath.github.io/files/CICC21_magical.pdf)（Chen et al., CICC 2021）驗證了結合 PEX、模擬與貝氏最佳化的閉迴路流程；而近期的 [OSIRIS](https://arxiv.org/abs/2601.19439)（Chiari et al., 2026）釋出了 **87,100 組類比電路變體資料集**與寄生感知 RL 基線，進一步凸顯了「以確定性物理與電氣模擬為錨點」的資料與最佳化閉迴路潛力。

### 1. 類比佈局全流程的 RSI 對應表
{: #analog-stage-mapping}

| 階段 | 可變動產物 | 客觀回饋訊號 | 不可退讓的硬性約束 | 適合的 RSI 方法 |
| :--- | :--- | :--- | :--- | :--- |
| **拓撲／元件辨識** | 圖樣板、階層規則、嵌入、檢索範例 | 辨識準確率；下游 LVS 與約束成功率 | 網表連通性、元件類型正確 | Prompt／範例最佳化（MIPROv2、GEPA）；監督式 GNN／LLM 更新 |
| **約束／設定合成** | 對稱／匹配規則、區域、方向、屏蔽、敏感網分類 | 專家標註、可行性、下游 PPA 與電路規格 | 原始電氣意圖、必備晶圓廠規則 | Reflexion 記憶、GEPA／TextGrad、規則模板演化 |
| **元件／PCell 產生** | finger 數、折疊、接觸孔、接腳形狀、原語配方 | DRC／LVS、面積、寄生參數、匹配度 | PDK 合法性與連通性 | 程式合成、外部驗證程式碼演化 |
| **擺置（Placement）** | 移動算子、成本權重、拓撲專屬策略、平面規劃 Agent | HPWL、面積、擁擠度、對稱性、PEX、模擬 | 無重疊、對稱、對齊、區域約束 | 貝氏最佳化、RL、族群演化（AlphaEvolve 類） |
| **元件級孔洞／切金屬** | 接腳存取策略、via 陣列、包覆選擇、局部繞線順序 | DRC、孔洞電阻、EM／IR、接腳可達性、下游可繞性 | Cut／enclosure／spacing 規則、網路連通 | 情境老虎機／RL、已驗證政策與啟發式演化 |
| **全域／細部繞線** | 網路順序、金屬層與線寬策略、屏蔽、拆線重繞與成本模型 | DRC 數量、完成率、線長、via 數、耦合寄生、執行時間 | 連通性、間距、線寬、天線效應、對稱 | 演化搜尋、RL、學習型成本模型 |
| **驗證與除錯** | 錯誤分類學、定位 Prompt、修復技能庫、工具呼叫順序 | DRC／LVS／ERC／EMIR 報告與修復成功率 | **Signoff deck 嚴格不可變** | 記憶／技能庫學習（Voyager 類）、工作流搜尋 |
| **PEX／效能收斂** | 代理模型（surrogates）、敏感度模型、ECO 策略、目標權重 | 後佈局 PVT／Monte Carlo 模擬結果 | 必測 corner 下全部電氣規格 | 貝氏／RL 最佳化、主動學習 |
| **端對端編排** | Agent 協作圖、停止條件、升級與工具排程 | Signoff 通過率、TAT、算力、人工修改量、遷移率 | 全部階段閘門 | ADAS／AFlow；後期有界程式碼自改 |

**核心設計原則**：

- **硬性約束採字典序（Lexicographic）處理**：絕不為了縮小面積而容忍哪怕一個 LVS 錯誤。只有在滿足全部硬性規則的可行候選中，才在規格裕度、最差 corner 裕度、面積、耦合寄生、via 電阻與執行時間上維護 **Pareto 檔案庫**。
- **保存「約束 → 證據 → 下游結果」三元組**：若某條對稱約束反覆導致不可繞，應診斷原因並區分「模型誤推斷的約束」與「設計者真實但困難的意圖」，**絕不能靜默刪除設計者意圖**。

### 2. 代表性擺置／繞線外部演化迴圈
{: #analog-loop}

```python
state = initial_layout(netlist, constraints, pdk)
archive = []

while budget_remaining():
    proposal = layout_agent.mutate(
        state,
        memory=retrieve_similar_failures(state),
        allowed_ops=[
            "move", "swap", "fold", "reroute",
            "change_via_policy", "change_net_order",
        ],
    )

    result = sandbox_flow(
        proposal,
        checks=["DRC", "LVS", "PEX", "EMIR", "post_layout_sim"],
    )

    if not result.lvs_clean or result.fatal_drc:
        learn_failure_signature(proposal, result)
        continue

    archive = update_pareto_archive(
        archive,
        proposal,
        metrics=[
            spec_margin, worst_corner_margin, area,
            coupling, via_resistance, runtime,
        ],
    )
    state = select_parent(archive, diversity=True)
```

### 3. 生產級 Agent Harness 的分階段落地路線圖
{: #adoption-roadmap}

在真實產品中建構具備自我改進能力的 Agent Harness，最務實的做法是把 RSI 當成**圍繞在確定性引擎外圍的離線工程最佳化器**，依成熟度分階段推進：

- **Phase 0 — 評測基底（Evaluation Substrate）**：鎖定 PDK 與工具版本，建立標準設計語料庫、拓撲切片、黃金基線與確定性重播；把每步決策與 DRC／LVS／PEX／模擬結果完整串接存檔。
- **Phase 1 — 非遞迴學習**：導入失敗聚類與檢索、人工審核下的約束／設定產生、離線 Prompt／範例最佳化（MIPROv2／GEPA），以及在既有擺置／繞線演算法間的策略選擇。**退場門檻**：保留集穩定進步且零 signoff 退化。
- **Phase 2 — 有界腳手架改進**：離線突變啟發式權重、工具呼叫順序、記憶檢索政策與 Agent 工作流圖（AFlow／ADAS 風格）；導入 Pareto 檔案庫、對抗式佈局與封存評測，僅以影子模式（shadow deployment）驗證。
- **Phase 3 — 經驗證的程式碼／策略演化**：允許在 microVM 沙盒內對擺置、繞線與 via 政策模組提出受限程式碼修補，強制要求靜態分析、人工程式碼審查、簽章晉升，並驗證跨設計家族與至少一個未見製程節點的遷移能力。
- **Phase 4 — 訓練期蒸餾**：當累積的已驗證成功軌跡足夠豐富、且增量收益能覆蓋訓練與維運成本時，才將軌跡蒸餾進專屬策略模型或權重，同時保留凍結的回滾基線，並與純腳手架改進做對照。
- **Phase 5 — 研究性質的遞迴前沿**：僅在研究環境中探索「改進控制器自我突變」與「具固定外部錨點的評測器共同演化」；在多代增益尚未穩定遷移至封存任務、評測完整性尚未通過紅隊演練前，絕不推向生產環境。

### 4. 關鍵開放研究問題
{: #open-questions}

對類比 EDA 與生產級 Agent Harness 而言，目前最值得投入的五個開放問題包括：

1. **跨拓撲與跨 PDK 遷移**：如何讓自改進學到可遷移的物理與除錯原則，而不是背誦單一製程或單一流程的特例？
2. **多階段功勞歸屬（Credit Assignment）**：當後佈局模擬未達標時，如何精準歸因於約束合成、擺置、孔洞策略還是繞線階段？
3. **可信賴的低成本代理指標**：如何設計快速代理模型來加速搜尋，同時不開啟獎勵駭客捷徑？
4. **設計風格與機密邊界**：如何在不洩漏客戶或機密設計的前提下，表徵並學習專家的佈局意圖與「設計風格」？
5. **更新記憶、腳手架程式碼還是模型權重**：在什麼條件下，擴充檢索記憶或改寫 harness 程式碼的性價比高於更新模型權重？

---

## 十、小結
{: #summary}

回顧 2024–2026 年的實證進展，證據最強的領域集中在**推論期反思、自動化 Prompt／Harness 最佳化（MIPROv2、GEPA、TextGrad）、外部可驗證的程式碼演化（AlphaEvolve），以及由確定性物理工具驅動的閉迴路類比佈局最佳化**；DGM、SICA 與 AIDE² 證明了 Agent 修改自身程式碼並將增益遷移至保留基準是可行的，但仍受限於高昂的評測成本與受控任務生態；至於無固定搜尋空間、脫離外部驗證器的開放式通用 RSI，目前仍未被證實。

對工程團隊來說，最關鍵的架構原則其實非常單純：**讓提示詞、記憶、策略、工作流與受限模組在離線與沙盒中演化，同時把確定性驗證工具（DRC、LVS、PEX、模擬器）、封存測試集、簽章晉升閘門與領域專家牢牢鎖定為不可動搖的真實錨點。**

---

## 參考來源
{: #sources}

1. Zhe Ren et al. (2026), *Self-Improvements in Modern Agentic Systems: A Survey*. <https://arxiv.org/abs/2607.13104>
2. Noah Shinn et al. (2023), *Reflexion: Language Agents with Verbal Reinforcement Learning*, NeurIPS 2023. <https://arxiv.org/abs/2303.11366>
3. Guanzhi Wang et al. (2023), *Voyager: An Open-Ended Embodied Agent with Large Language Models*. <https://arxiv.org/abs/2305.16291>
4. DSPy Project (2026), *MIPROv2: Multi-Prompt Instruction Proposal Optimizer, Version 2*. <https://dspy.ai/current/api/optimizers/MIPROv2/>
5. Lakshya A Agrawal et al. (2025/2026), *GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning*, ICLR 2026 (Oral). <https://arxiv.org/abs/2507.19457>
6. Mert Yuksekgonul et al. (2024), *TextGrad: Automatic "Differentiation" via Text*. <https://arxiv.org/abs/2406.07496>
7. Shengran Hu, Cong Lu & Jeff Clune (2025), *Automated Design of Agentic Systems*, ICLR 2025. <https://arxiv.org/abs/2408.08435>
8. Jiayi Zhang et al. (2025), *AFlow: Automating Agentic Workflow Generation*, ICLR 2025. <https://arxiv.org/abs/2410.10762>
9. Alexander Novikov et al. / Google DeepMind (2025), *AlphaEvolve: A coding agent for scientific and algorithmic discovery*. <https://arxiv.org/abs/2506.13131> ｜ [Research Blog](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
10. Eric Zelikman et al. (2024), *Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation*, COLM 2024. <https://arxiv.org/abs/2310.02304>
11. Xunjian Yin et al. (2025), *Gödel Agent: A Self-Referential Agent Framework for Recursive Self-Improvement*, ACL 2025. <https://aclanthology.org/2025.acl-long.1354/> ｜ <https://arxiv.org/abs/2410.04444>
12. Maxime Robeyns, Martin Szummer & Laurence Aitchison (2025), *A Self-Improving Coding Agent* (SICA). <https://arxiv.org/abs/2504.15228>
13. Jenny Zhang et al. (2025; rev. 2026), *Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents*. <https://arxiv.org/abs/2505.22954>
14. Dhruv Srikanth et al. (2026), *Recursive self-improvement of AI research agents* (AIDE²). <https://arxiv.org/abs/2609.26457>
15. Zixiang Chen et al. (2024), *Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models* (SPIN), ICML 2024. <https://arxiv.org/abs/2401.01335>
16. Weizhe Yuan et al. (2024), *Self-Rewarding Language Models*, ICML 2024 (PMLR 235). <https://arxiv.org/abs/2401.10020>
17. Andrew Zhao et al. (2025), *Absolute Zero: Reinforced Self-play Reasoning with Zero Data*. <https://arxiv.org/abs/2505.03335>
18. Chengsong Huang et al. (2025), *R-Zero: Self-Evolving Reasoning LLM from Zero Data*. <https://arxiv.org/abs/2508.05004>
19. Alex Iacob et al. (2026), *The Red Queen Gödel Machine: Co-Evolving Agents and Their Evaluators* (preliminary preprint). <https://arxiv.org/abs/2606.26294>
20. Jun Shern Chan et al. (2025), *MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering*, ICLR 2025. <https://arxiv.org/abs/2410.07095>
21. Hjalmar Wijk et al. (2024), *RE-Bench: Evaluating frontier AI R&D capabilities of language model agents against human experts*. <https://arxiv.org/abs/2411.15114>
22. Giulio Starace et al. (2025), *PaperBench: Evaluating AI's Ability to Replicate AI Research*. <https://arxiv.org/abs/2504.01848>
23. Kunvar Thaman (2026), *Reward Hacking Benchmark: Measuring Exploits in LLM Agents with Tool Use*, ICML 2026. <https://arxiv.org/abs/2605.02964>
24. Ilia Shumailov et al. (2024), *The Curse of Recursion: Training on Generated Data Makes Models Forget* (Model Collapse), Nature 2024 / arXiv. <https://arxiv.org/abs/2305.17493>
25. Rich Harang / NVIDIA AI Red Team (2026), *Practical Security Guidance for Sandboxing Agentic Workflows and Managing Execution Risk*. <https://developer.nvidia.com/blog/practical-security-guidance-for-sandboxing-agentic-workflows-and-managing-execution-risk/>
26. Tonmoy Dhar et al. (2020/2021), *ALIGN: A System for Automating Analog Layout*, IEEE Design & Test. <https://arxiv.org/abs/2008.10682>
27. Hao Chen et al. (2021), *MAGICAL 1.0: An Open-Source Fully-Automated AMS Layout Synthesis Framework Verified With a 40-nm 1GS/s ΔΣ ADC*, IEEE CICC 2021. <https://baloneymath.github.io/files/CICC21_magical.pdf>
28. Giuseppe Chiari, Michele Piccoli & Davide Zoni (2026), *OSIRIS: Bridging Analog Circuit Design and Machine Learning with Scalable Dataset Generation*. <https://arxiv.org/abs/2601.19439>
