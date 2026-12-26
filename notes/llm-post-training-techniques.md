---
title: LLM 後訓練技術讀書筆記（2026）
layout: default
parent: 心得整理
nav_order: 4
sidebar_toc: true
---

# LLM 後訓練技術讀書筆記（2026）
{: .no_toc }

整理日期：2026-12-26（Asia/Taipei）｜來源：我從公司信箱寄給自己的〈A Practical Tutorial on Modern LLM Post-Training〉（2026 Edition）｜搭配原文查核與技術補充
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>目錄</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 導讀
{: #intro}

原文是一份以**類比佈局**為貫穿範例的後訓練（post-training）教學：從 SFT、LoRA，到 RLHF、DPO、RLVR、GRPO，再到多步驟的 Agent RL。它的核心觀點很清楚：

> SFT 教模型「專家會怎麼做」；偏好最佳化教模型「哪個方案比較好」；強化學習教模型「哪些決策會帶來成功的結果」。

本筆記做三件事：
1. 依原文順序整理各技術的原理與適用情境。
2. 把原文引用的 12 個來源逐一打開核對（見[原文查核](#fact-check)）。
3. 補上原文較薄的部分：各種損失函數的形式、DPO 的變體、GRPO 的 2025 年改良、獎勵模型、資料整理與評測（見[技術補充](#deep-dive)）。

相關閱讀：[LLM 後訓練的商業模式讀書筆記](/notes/llm-post-training-business-model/)、[Agentic EDA 與類比佈局論文讀書心得](/notes/eda-analog-layout-papers-2025-2026/)、[Agentic EDA 業界脈動與急迫需求](/notes/agentic-eda-industry-landscape-2026/)。

## 一、基本概念
{: #basics}

- **權重 θ**：模型的數值參數，決定輸出的機率分布。
- **策略 π<sub>θ</sub>(a\|s)**：在狀態 s 下，模型選擇動作 a 的機率分布。後訓練就是調整 θ，讓有用的行為機率變高。
- **損失（loss）與獎勵（reward）**：損失是最佳化時要降低的量；獎勵評估結果好不好，RL 演算法再把獎勵轉成權重更新。
- **訓練時與推論時**：SKILL.md、RAG、工具呼叫改變的是模型**推論時看到的內容**，不改權重；後訓練則改權重。兩者互補。
- **對齊與領域適應**：對齊是讓行為符合期望目標，領域適應是提升特定領域的能力。兩者都可以用 SFT、偏好或 RL，並不是後訓練的兩種互斥定義。

原文用培養一位初階類比佈局工程師來類比：閱讀原理（預訓練）、模仿資深工程師（SFT）、比較哪個擺置較好（偏好學習）、動手嘗試並看驗證結果（RL）、累積跨電路經驗（Agent RL）。

## 二、SFT：監督式微調
{: #sft}

SFT 是模仿學習。給模型「輸入 → 專家輸出」的示範，例如輸入電路拓撲、元件尺寸、匹配限制，輸出建議的擺置樣式、說明與工具操作序列。損失是專家輸出的負對數似然：

`L_SFT = − Σ_t log P_θ(y_t | x, y_<t)`

只對回答（專家輸出）的 token 計算損失，提示（輸入）的 token 通常不計入。

**SFT 能做到**：辨識 common-centroid 等常見結構、產生合法的結構化佈局指令、重現示範過的除錯流程。
**限制**：它不會直接教模型判斷一個沒見過的佈局是否滿足電氣需求。模型可能很會模仿「看起來像專家」的佈局，卻不是好的最佳化器。

## 三、LoRA 與 QLoRA：讓微調變得負擔得起
{: #lora}

LoRA 與 QLoRA **不是**新的學習目標，而是減少訓練成本的參數化方式。

- **LoRA**（[Hu et al., 2021](https://arxiv.org/abs/2106.09685)）：凍結原權重 W，只學一個低秩修正 `W' = W + (α/r)·BA`，其中 B、A 的秩 r 遠小於 W 的維度。α/r 是縮放係數。
- **QLoRA**（[Dettmers et al., 2023](https://arxiv.org/abs/2305.14314)）：把凍結的基底模型量化成 4-bit（NF4），搭配 double quantization 與 paged optimizer，在單張 48GB GPU 上微調 65B 模型。
- LoRA 也能用在偏好最佳化或 RL 的更新上，不只限於 SFT。

## 四、RLHF、RLAIF 與 DPO：從偏好學習
{: #preference}

有時多個佈局都合法，但有優劣之分，例如 common-centroid 匹配較好但繞線較複雜。偏好資料寫成 **A ≻ B**（A 優於 B）。

### RLHF
{: #rlhf}

經典流程（[InstructGPT](https://arxiv.org/abs/2203.02155)）分三步：
1. SFT。
2. 收集人類對多個回答的排序，訓練**獎勵模型**。常用 Bradley–Terry 模型：`L_RM = − log σ(r(x, y_w) − r(x, y_l))`。
3. 用 PPO 最佳化策略，同時以 KL 懲罰限制它不要偏離參考模型太遠：`max E[r(x, y)] − β·KL(π_θ ‖ π_ref)`。

原文提醒：人類偏好不等於客觀的物理正確性。專家可能偏好看起來對稱的佈局，但萃取後的電氣表現較差。偏好資料應補足、而不是取代工程驗證。

### RLAIF
{: #rlaif}

用 AI 的判斷取代部分人類標註。[Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback) 讓模型依一組原則產生比較，訓練偏好模型，再做 RL。在佈局情境中，AI 回饋可以協助標註，但不應獨立判定 DRC、LVS 或電氣正確性。

### DPO
{: #dpo}

[DPO](https://arxiv.org/abs/2305.18290) 證明上述 KL 正則化 RL 目標有閉式解，因此可以直接用偏好對最佳化策略，不必另外訓練獎勵模型，也不用 PPO：

`L_DPO = − log σ( β·log[π_θ(y_w|x)/π_ref(y_w|x)] − β·log[π_θ(y_l|x)/π_ref(y_l|x)] )`

DPO 適合已經有可靠偏好對的情況；但它主要從既有比較的分布中學習，不會主動探索新的物理方案。變體見[技術補充](#dpo-variants)。

## 五、RLVR：從可驗證的結果學習
{: #rlvr}

2025–2026 年的推理模型，愈來愈多改問：「環境能不能判斷模型是否真的解出問題？」這類做法稱為**可驗證獎勵的強化學習（RLVR）**。[DeepSeek-R1](https://arxiv.org/abs/2501.12948) 展示了以 RL 大幅提升推理能力；「RLVR」這個名稱則由 [Tülu 3](https://arxiv.org/abs/2411.15124) 推廣。

佈局例子（原文的分數是教學用的假設值）：

| 候選 | DRC | LVS | 電氣檢查 | 示意獎勵 |
| :--- | :--- | :--- | :--- | :--- |
| A | 失敗 | 未執行 | 未執行 | 0.0 |
| B | 通過 | 通過 | 勉強 | 0.6 |
| C | 通過 | 通過 | 良好 | 0.9 |

重點：**RLVR 描述的是回饋的來源，不是特定演算法**。PPO、GRPO 等都可以搭配可驗證獎勵。

## 六、GRPO：為什麼要比較多次嘗試
{: #grpo}

GRPO（Group Relative Policy Optimization）出自 [DeepSeekMath](https://arxiv.org/abs/2402.03300)。對同一題抽樣一組 G 個回答，用組內標準化的獎勵當作優勢：

`A_i = (R_i − mean(R)) / std(R)`

再用類似 PPO 的裁剪機率比更新策略，並可加上對參考策略的 KL 懲罰。因為基準線來自同組其他樣本，**不需要 PPO 的價值（critic）模型**，省下大量記憶體。

限制：如果一組內所有回答的獎勵都相同，優勢全為 0，這一組就沒有學習訊號。

## 七、Agent RL：學習多步驟的設計決策
{: #agent-rl}

真實的類比佈局是一連串相依的決策：分組、擺置匹配元件、設定繞線限制、繞線、跑 DRC/LVS、檢查失敗、修改、評估萃取後的電氣行為。一條軌跡記錄整個過程的狀態、動作、觀察與結果。

原文引用的 EMNLP 2026 研究（[From Agent Skills to Executable Environments](https://aclanthology.org/2026.emnlp-main.305/)）從 agent skills 合成可執行環境，第一輪產出 500 個環境與約 12K 條已驗證的多輪軌跡，再用迭代式 GRPO（Fathoming）訓練 4B 模型。

訓練要成功，需要**可還原的狀態、可重現的工具執行，以及準確的驗證回饋**。原文特別註明，圖中的訓練環境是概念示意，並非已存在的產品整合。

## 八、結果獎勵與過程獎勵
{: #prm}

| 特性 | 結果獎勵（ORM） | 過程獎勵（PRM） |
| :--- | :--- | :--- |
| 評估對象 | 最終解 | 中間步驟 |
| 標註成本 | 通常較低 | 可能很高 |
| 診斷失敗 | 有限 | 較有資訊 |
| 主要風險 | 回饋稀疏 | 中間判斷錯誤 |

過程獎勵模型的資料生成、建模與用法，可參考 [2026 年 ACL 綜述](https://aclanthology.org/2026.acl-long.163/)。原文的區分很實用：工具狀態轉換的驗證結果，比 AI 對模型推理過程的主觀判斷更有權威。

## 九、合成資料與蒸餾
{: #distill}

- **合成資料**：產生電路變化或候選佈局，跑驗證工具，剔除不合法的，保留多樣且已驗證的樣本。
- **拒絕採樣微調（RFT）**：對每題抽樣多個回答，只留下通過驗證的，再用 SFT 訓練。它和 RL 不同：SFT 損失不會依連續的獎勵值去強化或懲罰輸出。
- **蒸餾**：讓較小的學生模型學習較強教師模型的輸出或機率分布。DeepSeek-R1 與 [Qwen3](https://arxiv.org/abs/2505.09388) 都報告把推理能力轉移到較小模型。蒸餾不保證學生能重現教師在新問題上的全部能力。

## 十、同一個佈局問題的三種學法
{: #three-ways}

任務：擺置兩組匹配的相同單位電晶體，保持連通並最佳化匹配與寄生效應。

| 方法 | 訓練資料 | 學習訊號 | 結果 |
| :--- | :--- | :--- | :--- |
| SFT | 電路限制 → 專家的 common-centroid 流程 | 模仿損失 | 更可能重現示範流程 |
| DPO | 偏好與被拒的方案 | 成對偏好損失 | 更偏好某類方案 |
| Agent RL + 可驗證獎勵 | 初始佈局狀態與限制 | 驗證結果與中間獎勵 | 更可能選擇結果較好的動作序列 |

## 十一、技術對照表
{: #map}

| 技術 | 訓練輸入 | 學習訊號 | 複雜度 | 最適合 |
| :--- | :--- | :--- | :--- | :--- |
| 持續預訓練 | 領域文本／程式碼 | 下一個 token 損失 | 高 | 廣泛的領域適應 |
| SFT | 專家示範 | 模仿損失 | 低–中 | 已知流程 |
| LoRA／QLoRA | 同底層任務 | 同底層任務 | 記憶體較低 | 高效率適應 |
| RLHF | 人類比較 | 學到的獎勵 + RL | 高 | 專家偏好 |
| RLAIF | AI 比較 | 學到的獎勵 + RL | 高 | 可擴展的回饋 |
| DPO | 偏好對 | 直接偏好損失 | 中 | 在方案間選擇 |
| RLVR | 可驗證任務 | 外部獎勵 | 高 | 可驗證的正確性 |
| GRPO | 成組的 rollout | 相對獎勵優勢 | 高 | 推理 RL |
| 過程監督 | 逐步評估 | 中間獎勵 | 高 | 長程任務診斷 |
| 蒸餾 | 教師輸出 | 模仿／分布損失 | 中 | 較小的專用模型 |
| Agent RL | 有狀態的工具軌跡 | 環境回饋 | 很高 | 多步驟最佳化 |

一種合理的組合順序：SFT → 已驗證候選生成 → 偏好最佳化 → 環境 RL → 蒸餾。推論時仍保留 SKILL.md、檢索與確定性工具作為獨立元件。

## 十二、三個工程陷阱
{: #pitfalls}

1. **獎勵破解（reward hacking）**：如果獎勵只懲罰 DRC 違規，模型可能走向平凡或電氣上不合用的解。硬性限制應作為驗收門檻，改善指標則要反映真正的電氣與佈局目標。
2. **資料洩漏**：用同一電路的變化同時訓練與測試，會高估泛化能力。應保留獨立的電路家族，可能的話也保留不同製程。
3. **過度擬合單一 PDK**：模型學到的特定模式可能無法轉移到其他製程。

原文引用 [AnalogLayoutWorld](https://arxiv.org/abs/2611.16991) 說明：產生 GDS 檔比通過完整的物理與電氣驗收容易得多。該基準有 40 個經專家審查的任務；在 13 種模型–harness 組合中，91.1% 的嘗試產生了 GDS，但只有 21.3% 通過驗收標準。

## 十三、原文查核
{: #fact-check}

| 原文引用 | 連結指向 | 核對結果 |
| :--- | :--- | :--- |
| 1 | [DeepSeek-R1（arXiv 2501.12948）](https://arxiv.org/abs/2501.12948) | 正確 |
| 2 | [Qwen3 Technical Report（arXiv 2505.09388）](https://arxiv.org/abs/2505.09388) | 正確 |
| 3 | [DeepSeek-R1 的 Nature 版本](https://www.nature.com/articles/s41586-025-09422-z) | 正確，是同一研究的期刊版 |
| 4 | [DeepSeekMath（arXiv 2402.03300）](https://arxiv.org/abs/2402.03300) | 正確，GRPO 出自此文 |
| 5 | LoRA（Microsoft Research 頁面） | 正確 |
| 6 | [QLoRA（arXiv 2305.14314）](https://arxiv.org/abs/2305.14314) | 正確；「單張 48GB GPU 微調 65B」與原文相符 |
| 7 | [InstructGPT（arXiv 2203.02155）](https://arxiv.org/abs/2203.02155) | 正確 |
| 8 | [Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback) | 正確 |
| 9 | [DPO（arXiv 2305.18290）](https://arxiv.org/abs/2305.18290) | 正確 |
| 10 | [EMNLP 2026: From Agent Skills to Executable Environments](https://aclanthology.org/2026.emnlp-main.305/) | 正確；摘要確認 500 個環境、約 12K 條已驗證軌跡、迭代式 GRPO |
| 11 | [ACL 2026: Process Reward Models 綜述](https://aclanthology.org/2026.acl-long.163/) | 正確 |
| 12 | [AnalogLayoutWorld（arXiv 2611.16991）](https://arxiv.org/abs/2611.16991) | 正確 |

**結論**：原文的技術描述與引用都經得起核對，沒有發現事實錯誤。以下是兩點小補充，不是錯誤：
- 原文提到一份附件〈post_training_vs_skill_md_full.html〉，但它只以內部連結形式出現，並不在這兩封信的附件中，因此本筆記無法核對該文件。
- 原文說「SFT 機制在推理模型開發中仍然重要，包括 Qwen3 與 DeepSeekMath」。DeepSeekMath 的主要貢獻是 GRPO，但它的流程同樣包含指令微調，所以這個說法可以成立。

## 十四、技術補充
{: #deep-dive}

### DPO 的變體
{: #dpo-variants}

| 方法 | 需要什麼資料 | 特點 |
| :--- | :--- | :--- |
| [KTO](https://arxiv.org/abs/2402.01306) | 單筆「好／不好」標籤 | 不需要成對偏好，依前景理論設計損失 |
| [ORPO](https://arxiv.org/abs/2403.07691) | 偏好對 | 把 SFT 與偏好最佳化合為一步，不需要參考模型 |
| [SimPO](https://arxiv.org/abs/2405.14734) | 偏好對 | 以長度正規化的平均對數機率作為隱含獎勵，不需要參考模型，並加入目標間隔 |

實務上，離線偏好方法（DPO 類）便宜穩定，但受限於偏好資料的分布；線上 RL 較貴，但能探索新行為。

### GRPO 的已知問題與改良
{: #grpo-variants}

- **長度與難度偏差**：[Dr. GRPO](https://arxiv.org/abs/2503.20783) 指出，GRPO 除以回答長度與組內標準差，會引入偏差，例如讓錯誤回答愈寫愈長；它提出去掉這兩項正規化。
- **熵崩塌與取樣效率**：[DAPO](https://arxiv.org/abs/2503.14476) 提出 Clip-Higher（放寬上界裁剪以維持探索）、Dynamic Sampling（濾掉全對或全錯、沒有學習訊號的組）、token 層級的損失，以及過長回答的柔性懲罰。
- **序列層級的重要性比**：[GSPO](https://arxiv.org/abs/2507.18071) 以整個序列的似然定義重要性比，並在序列層級裁剪，改善 MoE 模型 RL 訓練的穩定性。

### RL 到底有沒有增加推理能力？
{: #rl-capacity}

[Yue et al., 2025](https://arxiv.org/abs/2504.13837) 發現：在 pass@1 上，RLVR 模型優於基底模型；但當每個問題允許大量取樣（pass@k，k 很大）時，基底模型反而能解出更多題。這表示 RLVR 主要是把基底模型**已經會的解法**的取樣機率提高，而不一定擴展能力邊界。對佈局這類需要探索新方案的任務，這提醒我們：RL 的起點（基底模型或 SFT 後的模型）本身要具備足夠多樣的可行策略。

### On-policy 蒸餾
{: #on-policy-distill}

傳統蒸餾在教師產生的資料上訓練學生，學生推論時走到自己的狀態分布，會累積誤差。[Thinking Machines Lab 的 on-policy distillation](https://thinkingmachines.ai/blog/on-policy-distillation/) 讓學生自己取樣，再以教師在學生所走狀態上的逐 token 對數機率差作為獎勵，兼具蒸餾的密集回饋與 on-policy RL 的穩定性。

### 資料整理與評測
{: #data-evals}

- **資料整理**：去重、去除與評測集重疊的題目、控制難度分布、保留多樣的電路家族與製程。對 RLVR 而言，難度適中、同一組內結果有差異的題目最有價值。
- **獎勵設計**：把硬性限制（DRC、LVS、連通性）當作門檻，通過後才計算品質分數（匹配、寄生、面積）。避免只用容易量測的代理指標。
- **評測**：分開報告「產生合法輸出」與「通過完整驗收」；用保留的電路家族與製程測試；同時看 pass@1 與 pass@k，以區分「更穩定」與「更有能力」。

## 十五、對 Agent Harness 與 RSI 的啟示
{: #harness-rsi}

- **Harness 決定回饋品質**：Agent RL 需要可還原狀態、可重現工具與獨立驗證器。這些正是 harness 的責任；模型學到什麼，取決於 harness 提供的回饋是否可信。AnalogLayoutWorld 中「產生 GDS」與「通過驗收」的巨大差距，也說明評測 harness 必須檢查完整的物理與電氣條件。
- **RSI 的邊界**：讓模型從自己的驗證結果持續改進，前提是驗證器比模型更可靠。若獎勵可被破解，自我改進會放大錯誤。因此確定性的物理驗證應優先於 AI 評審。

## 參考來源
{: #sources}

1. DeepSeek-AI, *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning*. <https://arxiv.org/abs/2501.12948>
2. Qwen Team, *Qwen3 Technical Report*. <https://arxiv.org/abs/2505.09388>
3. DeepSeek-AI, *DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning*, Nature. <https://www.nature.com/articles/s41586-025-09422-z>
4. DeepSeek-AI, *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models*. <https://arxiv.org/abs/2402.03300>
5. Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models*. <https://arxiv.org/abs/2106.09685>
6. Dettmers et al., *QLoRA: Efficient Finetuning of Quantized LLMs*. <https://arxiv.org/abs/2305.14314>
7. Ouyang et al., *Training language models to follow instructions with human feedback*. <https://arxiv.org/abs/2203.02155>
8. Anthropic, *Constitutional AI: Harmlessness from AI Feedback*. <https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback>
9. Rafailov et al., *Direct Preference Optimization*. <https://arxiv.org/abs/2305.18290>
10. Zhang et al., *From Agent Skills to Executable Environments*, EMNLP 2026. <https://aclanthology.org/2026.emnlp-main.305/>
11. Zheng et al., *A Comprehensive Survey of Process Reward Models*, ACL 2026. <https://aclanthology.org/2026.acl-long.163/>
12. Nova-Silicon Team, *AnalogLayoutWorld: An Open Benchmark for Agentic Analog Layout Design*. <https://arxiv.org/abs/2611.16991>
13. Lambert et al., *Tülu 3: Pushing Frontiers in Open Language Model Post-Training*. <https://arxiv.org/abs/2411.15124>
14. Ethayarajh et al., *KTO: Model Alignment as Prospect Theoretic Optimization*. <https://arxiv.org/abs/2402.01306>
15. Hong et al., *ORPO: Monolithic Preference Optimization without Reference Model*. <https://arxiv.org/abs/2403.07691>
16. Meng et al., *SimPO: Simple Preference Optimization with a Reference-Free Reward*. <https://arxiv.org/abs/2405.14734>
17. Liu et al., *Understanding R1-Zero-Like Training: A Critical Perspective* (Dr. GRPO). <https://arxiv.org/abs/2503.20783>
18. Yu et al., *DAPO: An Open-Source LLM Reinforcement Learning System at Scale*. <https://arxiv.org/abs/2503.14476>
19. Zheng et al., *Group Sequence Policy Optimization*. <https://arxiv.org/abs/2507.18071>
20. Yue et al., *Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?* <https://arxiv.org/abs/2504.13837>
21. Thinking Machines Lab, *On-Policy Distillation*. <https://thinkingmachines.ai/blog/on-policy-distillation/>
