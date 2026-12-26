---
title: LLM 後訓練的商業模式（2026）
layout: default
parent: 心得整理
nav_order: 5
sidebar_toc: true
---

# LLM 後訓練的商業模式（2026）
{: .no_toc }

整理日期：2026-12-26（Asia/Taipei）｜主題：閉源模型的供應商代管後訓練——架構、收費、蒸餾限制、供應商鎖定與企業案例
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

**閉源模型的供應商代管後訓練**，是指企業把自有資料交給 OpenAI、Google、Anthropic 或雲端業者，由對方在自己的基礎設施上完成微調並提供專屬端點。本文整理這種模式的架構、收費方式、蒸餾限制與供應商鎖定、第三方模型在雲端平台上的計費，以及幾個企業案例，所有數字都附上公開的一手來源（官方文件、定價頁、服務條款、案例文章）。

技術原理請參考[LLM 後訓練技術整理](/tech/llm-post-training-techniques/)。

## 一、架構與流程
{: #architecture}

**定義**：閉源基礎模型（如 GPT、Gemini、Claude 系列），由供應商或雲端業者在自己的基礎設施上代管整個客製化流程，基底模型權重不公開。

1. **資料準備與上傳**：企業整理訓練樣本，通常是 JSONL 格式的提示–回答對，上傳到雲端儲存或 API。
2. **代管後訓練**：業者在自己的 GPU/TPU 上執行參數高效微調（如 LoRA）、完整 SFT 或強化微調。客戶只設定 epoch、batch size、學習率倍率等高層超參數。
3. **專屬端點部署**：業者提供專屬模型端點。客戶的資料與調整後的權重與其他客戶隔離。

各平台目前提供的後訓練方式不完全相同。例如 [Vertex AI 定價頁](https://cloud.google.com/vertex-ai/generative-ai/pricing)列出 Gemini 的監督式微調、偏好微調與強化微調；[Amazon Bedrock 定價頁](https://aws.amazon.com/bedrock/pricing/)列出模型客製化與強化微調（RFT），RFT 由平台自動產生回答、用客戶的獎勵函數評分，再迭代訓練。

## 二、商業模式與金流
{: #business-model}

企業可以在自己的專屬微調端點上，打造 B2B SaaS 或付費 API，成為終端使用者與雲端業者之間的應用層。

- **終端使用者 → 企業（收入）**：以 SaaS 訂閱、軟體授權或按用量計費的 API 收費。終端使用者只接觸企業的應用。
- **企業 → 業者（成本）**：
  - **後訓練費用**：訓練時的運算或按 token 計費。
  - **推論／託管費用**：按輸入／輸出 token 計費，或為**預留吞吐量（Provisioned Throughput）**支付固定的每小時費用。

公開定價頁上的計費項目：
- **訓練量**：Vertex AI 的 Gemini 監督式微調按訓練 token 計價，例如 Gemini 3.8 Flash 為每 1,000 個訓練 token 0.01 美元，Gemini 2.5 Pro 為 0.025 美元（[Vertex AI 定價](https://cloud.google.com/vertex-ai/generative-ai/pricing)）。
- **Bedrock 客製模型**：定價頁列出「每百萬訓練 token 的訓練價格」、「每個客製模型每月的儲存費」，以及客製模型推論時「每個 model unit 每小時」的預留吞吐量價格（[Bedrock 定價](https://aws.amazon.com/bedrock/pricing/)）。
- **Bedrock RFT**：整個訓練流程按小時計費，完成後可用按 token 計費的隨需推論（同上）。

因此，單位經濟取決於：訓練一次的成本、推論單價或預留吞吐量的使用率，以及終端使用者帶來的收入。

## 三、蒸餾與供應商鎖定
{: #lock-in}

| 面向 | 情況 | 說明 |
| :--- | :--- | :--- |
| 供應商提供的蒸餾 | 支援 | [Amazon Bedrock Model Distillation](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-bedrock-model-distillation-generally-available/) 於 2025 年 5 月正式可用，把教師模型（如 Nova Premier、Claude 3.5 Sonnet v2）的知識轉移到較小的學生模型。 |
| 客戶自行萃取 | 禁止開發競爭性模型 | 主要業者禁止的是用輸出開發**與其競爭**的模型，而不是所有外部模型。見下方條款。 |
| 跨雲端搬移權重 | 閉源模型不可能 | 代管微調的閉源模型權重不提供下載。開放權重模型則不同，例如 Bedrock 支援匯入自行客製的開放模型。 |
| 資料與流程可攜 | 支援 | JSONL 訓練資料與評測基準屬於客戶，可在其他平台的基底模型上重新訓練。 |

**條款細節**：
- [OpenAI 服務協議](https://openai.com/policies/services-agreement/)第 3.3(e) 條：除了允許的例外，客戶不得使用輸出開發**與 OpenAI 產品和服務競爭**的 AI 模型。
- [Anthropic 說明](https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model)：禁止未經書面許可使用其服務訓練或開發 AI 模型；但可以用 Claude 的輸出訓練**不與 Anthropic 模型競爭**的模型，例如專門的分類器。
- [Gemini API 附加條款](https://ai.google.dev/gemini-api/terms)：不得使用服務開發**與服務競爭**的模型，也不得嘗試逆向工程、萃取或重製模型的參數權重。

因此，較精確的理解是：**禁止競爭性蒸餾與模型萃取**，而不是禁止一切把輸出用於訓練其他模型的行為。實際使用前仍應以當時的合約為準。

## 四、第三方前沿模型在雲端平台上的計費與分潤
{: #billing}

在雲端平台上後訓練並託管第三方前沿模型（例如在 AWS Bedrock 上使用 Anthropic Claude）時，客戶只需和雲端業者建立一個帳務關係。

- **統一由雲端業者收費**：客戶只收到雲端業者的帳單。
- **模型授權成本內含在價格中**：第三方模型的價格包含授權成本。
- **後台分潤**：雲端業者再和模型擁有者結算。
- **企業私有報價（Private Offers）**：大型企業與 AI 實驗室談定的客製合作，常透過雲市集的私有報價付款，讓支出計入既有的雲端承諾用量。

授權加成與後台分潤比例屬於業者之間的合約內容，公開資料無法逐項驗證，因此本文不列出任何比例或數字。

## 五、企業案例
{: #cases}

| 公司 | 平台與模型 | 公開來源記載的做法與成果 |
| :--- | :--- | :--- |
| **Harvey AI** | 與 OpenAI 合作的客製訓練模型 | [OpenAI 案例](https://openai.com/index/harvey/)：Harvey 與 OpenAI 合作打造客製訓練的判例模型，加入「相當於 100 億 token」的資料。[Harvey 客戶頁](https://www.harvey.ai/customers)目前寫的是「超過 20 萬名律師，分布於 3,500+ 個組織、85+ 個國家」。 |
| **Indeed** | OpenAI 微調的較小 GPT 模型 | [OpenAI 案例](https://openai.com/index/indeed/)：為了降低大規模使用時的 token 消耗，微調一個較小的 GPT 模型，達到相近效果但**少用 60% token**；個人化職缺邀請從每天 100 萬則成長到約 2,000 萬則。A/B 測試中，開始申請的比例增加 20% 以上，後續面試與錄取提升 13% 以上。 |
| **SK Telecom** | Amazon Bedrock 上的 Claude；Microsoft Foundry 上的微調韓語模型 | [AWS 部落格（2024-10-10）](https://aws.amazon.com/blogs/machine-learning/sk-telecom-improves-telco-specific-qa-by-fine-tuning-anthropics-claude-models-in-amazon-bedrock/)：在電信文件問答的概念驗證中，提示優化加微調後，引用準確率相對基準提升 **70.59%**。[Microsoft 案例（2025-11-18）](https://www.microsoft.com/en/customers/story/25680-sk-telecom-azure-ai-foundry)：消費級 AI 助理 A. 使用 Microsoft Foundry 的多代理編排與微調的韓語模型。[Businesskorea（2025-10-21）](https://www.businesskorea.co.kr/news/articleView.html?idxno=254528)：A. 在 2025 年 9 月 MAU 突破 1,000 萬。 |
| **Wayfair** | Google Cloud 上的 Gemini | [Google Cloud 新聞稿（2025-01-12）](https://www.prnewswire.com/news-releases/wayfair-and-google-cloud-announce-expanded-partnership-to-transform-online-retail-with-gemini-302348276.html)：在 3,000 萬商品的組合中，用 Gemini 自動分類商品，整理新品與更新商品資訊的時間減少 67%。新聞稿沒有說明是否使用微調，因此這是企業使用 Gemini 的案例，不一定是後訓練案例。 |

## 六、市場變化：自助式微調的收斂與開放權重模型
{: #market}

- **OpenAI 關閉自助式微調**：[OpenAI 的棄用公告](https://developers.openai.com/api/docs/deprecations)指出，自助式微調 API 與控制台的 Fine-tuning 分頁已於 **2026 年 12 月 15 日**關閉，比原訂的 2027 年 1 月 6 日提前。既有微調模型仍可推論，直到其基底模型下線。
- **開放權重模型**：企業可以選擇自行後訓練開放權重模型，例如 [Llama 4](https://techcrunch.com/2025/04/05/meta-releases-llama-4-a-new-crop-of-flagship-ai-models/)（2025 年 4 月）、[Qwen3.8](https://github.com/QwenLM/Qwen3.8) 與 [DeepSeek-V4](https://api-docs.deepseek.com/news/news260424/)（官方稱為開源），以取得權重控制權並調整成本結構。

## 七、閉源代管與開放權重自架的取捨
{: #tradeoffs}

| 面向 | 閉源模型、供應商代管後訓練 | 開放權重模型、自行後訓練 |
| :--- | :--- | :--- |
| 基礎設施 | 業者負責 | 自己負責訓練與部署 |
| 權重控制 | 無法匯出，綁定平台 | 可持有、可搬移 |
| 資料位置 | 上傳到業者環境 | 可留在地端 |
| 成本結構 | 訓練費 + 推論 token 或預留吞吐量 | 硬體、人力與維運 |
| 模型能力 | 可使用最新的閉源前沿模型 | 取決於開放模型的能力 |

把閉源微調端點與後訓練過的開放權重模型搭配使用，是最佳化單位成本的合理混合策略；不過目前沒有可以量化這個趨勢的公開數據。

## 八、對 EDA 產品 Agent 的啟示
{: #eda}

- **資料位置**：EDA 客戶的設計資料（PDK、電路、佈局）通常受保密協議限制，地端部署與資料不出廠是重要考量，這會影響閉源代管與開放權重自架的選擇。相關討論見[Agentic EDA 業界脈動](/notes/agentic-eda-industry-landscape-2026/)。
- **鎖定風險**：若後訓練綁定單一平台，遷移時只能帶著資料重新訓練。保留可重現的資料整理與評測流程，是降低鎖定的關鍵。
- **驗證器比模型更重要**：在佈局這類有確定性驗證工具的領域，DRC/LVS 等工具本身就能提供 RLVR 所需的獎勵，詳見[技術整理](/tech/llm-post-training-techniques/#rlvr)。

## 參考來源
{: #sources}

1. Google Cloud, *Vertex AI generative AI pricing*. <https://cloud.google.com/vertex-ai/generative-ai/pricing>
2. AWS, *Amazon Bedrock pricing*. <https://aws.amazon.com/bedrock/pricing/>
3. AWS, *Amazon Bedrock Model Distillation is now generally available*, 2025-05-01. <https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-bedrock-model-distillation-generally-available/>
4. OpenAI, *Services agreement*. <https://openai.com/policies/services-agreement/>
5. Anthropic, *Can I use my Outputs to train an AI model?* <https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model>
6. Google, *Gemini API Additional Terms of Service*. <https://ai.google.dev/gemini-api/terms>
7. OpenAI, *Customizing models for legal professionals* (Harvey). <https://openai.com/index/harvey/>
8. Harvey, *Customers*. <https://www.harvey.ai/customers>
9. OpenAI, *Indeed uses OpenAI to deliver contextual job matching to millions of job seekers*. <https://openai.com/index/indeed/>
10. AWS Machine Learning Blog, *SK Telecom improves telco-specific Q&A by fine-tuning Anthropic's Claude models in Amazon Bedrock*, 2024-10-10. <https://aws.amazon.com/blogs/machine-learning/sk-telecom-improves-telco-specific-qa-by-fine-tuning-anthropics-claude-models-in-amazon-bedrock/>
11. Microsoft Customer Stories, *SK Telecom deepens customer connections with agentic workflows in Microsoft Foundry*, 2025-11-18. <https://www.microsoft.com/en/customers/story/25680-sk-telecom-azure-ai-foundry>
12. Businesskorea, *SK Telecom's AI Service 'A.' Surpasses 10 Million Monthly Users*, 2025-10-21. <https://www.businesskorea.co.kr/news/articleView.html?idxno=254528>
13. Google Cloud, *Wayfair and Google Cloud Announce Expanded Partnership to Transform Online Retail with Gemini*, 2025-01-12. <https://www.prnewswire.com/news-releases/wayfair-and-google-cloud-announce-expanded-partnership-to-transform-online-retail-with-gemini-302348276.html>
14. OpenAI, *Deprecations*. <https://developers.openai.com/api/docs/deprecations>
15. DeepSeek, *DeepSeek V4 Preview Release*. <https://api-docs.deepseek.com/news/news260424/>
16. QwenLM, *Qwen3.8*. <https://github.com/QwenLM/Qwen3.8>
17. TechCrunch, *Meta releases Llama 4, a new crop of flagship AI models*, 2025-04-05. <https://techcrunch.com/2025/04/05/meta-releases-llama-4-a-new-crop-of-flagship-ai-models/>
