---
title: Agentic EDA 業界脈動與急迫需求（2026）
layout: default
parent: 心得整理
nav_order: 3
sidebar_toc: true
---

# Agentic EDA 業界脈動與急迫需求（2026）
{: .no_toc }

整理日期：2026-12-25（Asia/Taipei）｜聚焦：AI／Agentic EDA 新創、三大廠與區域巨頭、晶片設計廠內部流程、學界對照與急迫需求排行
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>目錄</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 導讀：2026 年從「Copilot」正式跨入「長程 Agentic EDA」
{: #intro}

如果說 2024–2025 年是 EDA 產業試水溫的「對話式助理（Copilot）」階段，2026 年則是業界全面押注**長程自主代理（Long-Horizon Agentic AI）**的分水嶺。這一年內，Cadence、Synopsys、Siemens EDA、華大九天與 Keysight 相繼把產品定位從「問答／寫腳本」推向「自主規劃、串接底層工具、執行多步驟閉環驗證」；同時，一批鎖定類比實體佈局、驗證除錯與物理知情設計的新創公司獲得大額融資，而台積電（TSMC）、NVIDIA、Samsung、Google 等代工廠與系統晶片廠也陸續揭露內部自研流程與基礎設施。

本報告銜接前一篇學術文獻整理——[《Agentic EDA 與類比佈局論文讀書心得（2025–2026）》](/notes/eda-analog-layout-papers-2025-2026/)——不再重複個別論文細節，而是以**技術路線、工程工作流與實際落地證據**為主軸，回答三個核心問題：
1. **業界現在做到哪裡了？**（新創、傳統 EDA 大廠、晶片設計廠與晶圓代工廠各自交付了什麼，哪些已上線、哪些仍在藍圖階段）
2. **業界與學界哪裡互有領先、哪裡正在匯流？**
3. **哪些領域與應用具有最急迫的真實需求？對應的可行技術方法，以及對類比佈局 EDA 產品內建 Agent Harness 的具體啟示是什麼？**

---

## 總覽對照表：新創公司與晶片廠內部流程
{: #summary-tables}

### 表 1：Agentic／AI EDA 新創公司總覽（2025–2026）
{: #table-startups}

| 公司 | 自動化範圍與設計階段 | 技術路線 | 募資背景（簡述） | 實證／客戶證據 |
| --- | --- | --- | --- | --- |
| **Astrus** | **類比 IC 實體佈局**（邏輯與意圖→可製造幾何） | 強化學習（RL）＋半導體物理基礎模型 | 2026-09 A 輪 $12M USD（$16M CAD），Caffeinated Capital 領投、Khosla Ventures 參投 | 尚未公開具名客戶量產數據（待查證）；主打類比實體設計瓶頸 |
| **ChipAgents** | 前端 **Spec-to-RTL、驗證測試平台、失敗根因分析（RCA）**，延伸至類比與 PPA | 多專職 Agent＋自研 IC-star 神經引擎（持續性設計本體、動態模型選擇、物理感知） | 累計 $24M（2025-10 A 輪 $21M，Bessemer 領投，聯發科、Micron、Ericsson 參投） | 全球 120+ 半導體公司採用；台灣**晶心科技**驗證 2–3 月→~3 週、**力旺電子**驗證耗時減 ~80%（4 天→5 小時） |
| **Ricursive Intelligence** | AI 晶片端到端設計與**遞迴自我改進（RSI）**閉環 | 深度強化學習＋大規模模型（前 AlphaChip 團隊） | 2026-01 A 輪 $300M、估值 $4B（Lightspeed 領投、NVentures 等參投） | 2025 年底創立，處於平台與基礎模型建置階段，公開客戶案例尚少（待查證） |
| **Cognichip** | 前端晶片設計與全棧設計加速（宣稱數月縮至數天） | 物理知情 AI（Artificial Chip Intelligence, ACI）深度學習模型 | 2026-04 A 輪 $60M、累計逾 $93M（Seligman Ventures 領投、Intel CEO Lip-Bu Tan 入董事會） | 處於早期商業化推廣，公開具名客戶量化數據有限（待查證） |
| **Silimate** | 前端數位晶片設計、除錯與 PPA 收斂 | AI-native 工具＋Agentic 工作流 | YC S23，前 Apple／Meta 晶片團隊創立 | 宣稱獲 Fortune 企業與晶片獨角獸授權使用，具體公開基準數據待查證 |
| **Bronco AI** | 驗證規劃、UVM 測試平台、回歸除錯、覆蓋率收斂 | 地端多代理艦隊＋Slurm／LSF 叢集排程＋驅動既有 EDA | 新創階段（公開募資細節待查證） | 宣稱已於新創與大型晶片廠地端部署；失敗 RCA 降至 15 分鐘、UVM 建置 10×、覆蓋率 80%→96% |
| **ChipNexus（原 Primis AI）** | 跨**數位、類比、實體設計**的多步驟工作流（RTL、電路圖分析、模擬、驗證除錯） | NEX 多步驟 Agentic 編排平台 | 2026-07 完成種子輪並更名轉型 | 剛自程式碼輔助轉型為工作流平台，量產客戶數據待查證 |
| **Motivo** | RTL 到幾何佈局的良率（M-OPT）、驗證（M-DVP）、時序收斂（M-TCO） | 專利 M-Graph 圖學習＋可解釋 AI 特徵抽取 | 2021 年 A 輪 $12M（早期進場之 AI EDA 新創） | 主打資料驅動分析模組，近年 Agentic 公開更新較少（待查證） |
| **InstaDeep（DeepPCB）** | **PCB 板級**擺置與繞線（非 IC 級，但屬鄰近實體佈局參考） | 環境互動型強化學習 Agent（非純 LLM）＋大規模 GPU 訓練 | 已被 BioNTech 收購之 AI 公司，持續商業化 DeepPCB | 2026-09 公開搭配 Dell AI Factory＋NVIDIA GPU，PCB 設計時間縮短 10× |

> **定位釐清——Normal Computing**：討論 AI 硬體新創時常被一併提及的 [Normal Computing](https://www.normalcomputing.com/blog/ai-inference-needs-new-hardware)，依其 2026 年 8 月官方技術文章，核心業務是打造新型物理架構的 **AI 推理硬體晶片**，並非商業 EDA 軟體或設計 Agent 供應商，因此不列入 EDA 新創清單。

### 表 2：晶片設計廠與晶圓代工廠內部 Agentic EDA 流程
{: #table-inhouse}

| 企業 | 內部自研系統／倡議 | 涵蓋階段 | 公開技術實證與量化結果 |
| --- | --- | --- | --- |
| **NVIDIA** | **Marco** 多代理框架、VerilogCoder、DRC-Coder、2nm Cell Agent、MCMM 時序 Agent、OpenShell 執行環境 | RTL、sub-3nm DRC 編碼、**2nm 標準元件佈局**、時序分析與路徑除錯、大規模動態模擬 | VerilogEval-Human v2 94.2%；sub-3nm DRC F1=1.000（數週→4 分鐘/條）；2nm 元件面積減 19.4%、LVS/DRC 乾淨率 +23.5%；MCMM 時序 60×；路徑除錯 86% vs 0% |
| **Google DeepMind** | **AlphaChip**（深度強化學習巨集擺置） | 數位晶片 Floorplanning／巨集擺置 | 連續三代 TPU 量產採用，第 6 代 Trillium TPU 負責 25 區塊擺置、線長減 6.2%，已開源與釋出預訓練權重 |
| **Samsung（DS 事業部）** | 設計—工程—製造全鏈路 Agentic AI（GTC 2026 公開） | **類比與邏輯設計（HBM4）**、電晶體 Sizing、DRC 預判與佈局回饋、電路圖—佈局多代理協同 | 類比設計週期縮短約 **50%**，支援 HBM4 達 **13 Gbps/pin**；下一階段推進電路圖 Agent 與佈局 Agent 閉環 |
| **TSMC（台積電）** | **TSMC AI Design Kit（ADK）**＋OIP AI 生態合作 | 製程知識層（PDK 之上）、N2 自動 DRC 修復、客製化 IC Agent 流程 | 2026-09 發表、11 月推廣；目標數位設計效率 **3–5×**、**類比／RF 設計效率最高 6×**；已與三巨頭驗證 N2 DRC 修復 |
| **MediaTek（聯發科）** | 採用 AlphaChip 方法於實體設計＋策略投資 ChipAgents | 5G SoC 實體設計加速、前端驗證佈局 | 公開案例顯示導入 AlphaChip 縮短 Dimensity 5G 晶片開發時程；2025-10 參投 ChipAgents A 輪 |
| **AMD** | 與 Synopsys、Microsoft Discovery 合作評估自主 EDA 工作流 | 驗證與除錯工作流 | DAC 2026 公開早期評估顯示除錯週期縮短 **25–40%**（獨立深度評測尚未公開） |
| **台灣 IC 設計廠（晶心、力旺等）** | 導入第三方 Agentic 平台（ChipAgents＋AWS Bedrock） | 客製化處理器驗證、資料表分析、功能驗證測試平台 | 2026-12 公開：晶心科技驗證 2–3 月→~3 週；力旺電子驗證作業時間減 ~80%（4 天→5 小時） |
| **Apple／Qualcomm／Intel／其他台灣設計廠** | 內部高度保密；Intel 公開過以 Siemens Solido 建置統一庫 QA 框架 | 庫品管、內部分散式 AI 輔助（細節多未公開） | 內部自研 Agentic 類比佈局流程缺乏公開論文或技術演講佐證（**待查證**） |

---

## 第一部：Agentic EDA 新創公司全景（2025–2026）
{: #part-1}

2025 下半年至 2026 年底，AI EDA 新創明顯分化為兩條賽道：**一條攻入商業回報最快的前端驗證與 RTL 除錯**，另一條則押注**物理瓶頸最深、自動化程度最低的類比佈局與端到端實體設計**。

### 1. 類比實體佈局與物理知情設計新創
{: #startups-analog-physical}

- **Astrus（加拿大 Kitchener-Waterloo／Toronto）**：目前最直接瞄準**類比 IC 實體佈局**的指標新創。2026 年 9 月完成 1,200 萬美元（1,600 萬加幣）A 輪融資，由 Caffeinated Capital 領投、Khosla Ventures 等參投（[BetaKit, 2026-09-22](https://betakit.com/with-new-funding-astrus-prepares-to-automate-one-of-the-biggest-bottlenecks-in-chip-design/)）。其核心路線並非純 LLM，而是延續 AlphaGo 脈絡的**強化學習（RL）與半導體物理基礎模型**，專為必須手動將電路意圖轉成可製造幾何的類比工程師打造（[Astrus 官網](https://www.astrus.ai/)）。執行長 Brad Moon 直指類比設計師本質上是「被迫手繪幾何資料的應用物理學家」，並宣稱透過 RL 互動探索累積自有實體設計資料集。這與學界 [L2P](/notes/eda-analog-layout-papers-2025-2026/#l2p) 試圖解決類比資料稀缺的方向形成鮮明互補。
- **Ricursive Intelligence**：由前 Google DeepMind AlphaChip 共同創辦人 Anna Goldie 與 Azalia Mirhoseini 於 2025 年底創立，2026 年 1 月即以 40 億美元估值完成 3 億美元 A 輪融資，投資人包含 Lightspeed、Sequoia、NVentures 等（[DCD, 2026-01-27](https://www.datacenterdynamics.com/en/news/ricursive-intelligence-raises-300m-against-4bn-valuation-for-ai-chip-design-platform/)）。公司願景是把晶片開發週期從兩三年壓縮到數週，建立「AI 設計晶片 → 新晶片加速訓練更強 AI → 再改進下一代晶片設計」的**遞迴自我改進（RSI）閉環**（[TechCrunch, 2026-09-25](https://techcrunch.com/2026/09/25/techcrunch-disrupt-2026-ricursive-intelligences-anna-goldie-and-azalia-mirhoseini-on-when-ai-starts-designing-its-own-hardware/)）。
- **Cognichip**：2026 年 4 月完成 6,000 萬美元 A 輪（累計逾 9,300 萬美元），由 Seligman Ventures 領投，且 Intel 執行長陳立武（Lip-Bu Tan）加入董事會（[Cognichip 新聞稿, 2026-04-01](https://cognichip.ai/news/seligman-ventures-leads-cognichips-60m-series-a-to-back-physics-informed-ai-for-chip-design-intel-ceo-lip-bu-tan-and-seligman-ventures-umesh-padval-join-the-board)）。主打**物理知情 AI（Artificial Chip Intelligence, ACI™）**，目標把動輒數年的晶片前端設計壓縮到數天，直接鎖定複雜度爆炸的 AI 加速器設計（[TechCrunch, 2026-04-01](https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/)）。

### 2. 前端驗證、除錯與跨階段多代理平台
{: #startups-frontend}

- **ChipAgents**：目前商業化腳步最快、台灣能見度最高的 Agentic EDA 新創之一。2024 年成立於加州，累計募資 2,400 萬美元，2025 年 10 月 A 輪獲 Bessemer、**聯發科（MediaTek）**、Micron Ventures 與 Ericsson 投資（[Sacra](https://sacra.com/c/chipagents/)）。其核心為自研 **IC-star 神經引擎**，結合持續性設計知識本體（design ontology）、動態模型選擇、AI 原生工具與物理感知推理；產品直接嵌入工程師編輯器，自動化 Spec-to-RTL、測試平台建置與失敗根因分析（RCA），並開始拓展類比與 PPA 工作流（[EEHerald](https://www.eeherald.com/section/future-watch/p1797327514362nwn2-agents-take-the-grind-engineers-keep-the)）。2026 年 12 月，ChipAgents 宣布透過 AWS 與 Amazon Bedrock 擴大台灣部署，公開**晶心科技**（匯流排介面單元驗證由 2–3 個月縮短至約 3 週）與**力旺電子**（資料表分析與測試平台建置耗時減約 80%，4 天縮至 5 小時）兩筆實證案例（[台灣產經新聞網, 2026-12-21](https://news.taiwannet.com.tw/news/232898/chipagents%E9%81%8B%E7%94%A8aws%E6%93%B4%E5%A4%A7%E9%83%A8%E7%BD%B2ai%E6%99%B6%E7%89%87%E8%A8%AD%E8%A8%88%E5%B9%B3%E5%8F%B0-%E5%8D%94%E5%8A%A9%E5%8F%B0%E7%81%A3ic%E8%A8%AD%E8%A8%88%E6%A5%AD%E5%8A%A0%E9%80%9F%E7%94%A2%E5%93%81%E9%87%8F%E7%94%A2.html)）。
- **Silimate**：YC S23 出身，創辦人曾任 Apple 客製晶片與 Meta 推理 ASIC 團隊。專攻前端設計與除錯的 AI-native Agent 工作流，協助客戶在數天而非數月內收斂 PPA 與功能驗證（[Y Combinator](https://www.ycombinator.com/companies/silimate)）。
- **Bronco AI**：非常務實地切中晶片廠的**地端基礎設施痛點**。Bronco 主打在客戶內部透過 **Slurm 或 LSF 叢集排程**運行一整支多代理艦隊（fleet of agents），驅動既有商用 EDA 工具並把每個除錯發現連結回原始規格書；官網公開指標包括 15 分鐘完成過去需數日的失敗根因分析、10× 加速 UVM 刺激與計分板建置、將卡在 ~80% 的功能覆蓋率推升至 96%（[Bronco 官網](https://bronco.ai/)）。
- **ChipNexus（原 Primis AI）**：2026 年 7 月正式自 Primis AI 更名為 ChipNexus 並推出 **NEX** 平台，反映市場已從單純程式碼生成轉向多步驟工程編排；NEX 橫跨**數位、類比與實體設計**，支援 RTL 重構、電路圖分析、數位與類比模擬設定與驗證除錯（[Business Wire / StreetInsider, 2026-07-23](https://www.streetinsider.com/Business+Wire/Primis+AI+Becomes+ChipNexus+and+Launches+NEX+for+Agentic+Chip-Design+Automation/26805509.html)）。

### 3. 圖學習分析與鄰近領域借鏡
{: #startups-adjacent}

- **Motivo**：較早切入 AI EDA 的圖學習新創，以專利 **M-Graph** 對 RTL 到佈局幾何進行可解釋特徵抽取，產品線分為 M-OPT（良率與 DFM）、M-DVP（設計驗證測試生成）與 M-TCO（時序收斂）（[Motivo Solutions](https://motivo.ai/solutions)）。
- **InstaDeep（DeepPCB）**：雖屬 PCB 板級而非 IC 級，但其 2026 年 9 月的量產架構值得類比佈局軟體團隊注意——執行長 Karim Beguir 明確指出 DeepPCB **不是 LLM 應用，而是環境互動型 RL Agent**，在複雜幾何約束下自主決策、觀測結果並持續學習，結合 Dell AI Factory 與 NVIDIA GPU 後將 PCB 設計時間縮短 10×（[TechRepublic, 2026-09-29](https://www.techrepublic.com/a/sponsored/how-instadeep-scales-agentic-ai-for-pcb-design-with-dell-ai-factory-with-nvidia/)）。

---

## 第二部：傳統 EDA 大廠的 Agentic 佈局（已出貨 vs 發表藍圖）
{: #part-2}

2026 年三大 EDA 巨頭與區域／專業大廠全面將戰場拉高到「自主虛擬工程師」，但 [Tom's Hardware 2026 年 9 月的獨立盤點](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers) 提醒了兩件關鍵事實：**第一，所有宣稱的提速倍率（10×、50×）皆屬供應商或早期合作客戶的自評數字，量測基準不一；第二，所有大廠的 Agent 底層依然完全仰賴既有確定性簽核與模擬引擎把關。**

| 廠商 | 代表產品與架構 | 2026 年實際狀態（已出貨／試點 vs 發表藍圖） | 與類比／AMS 佈局的直接關聯 |
| --- | --- | --- | --- |
| **Synopsys** | **AgentEngineer™**（含 Verification、Implementation、**AMS**、Manufacturing 等）＋**Autopilot™ Platform** | 2026-03 展示 L4 Spec-to-RTL；DAC 2026 發表自主驗證（宣稱最高 50×、覆蓋率 +20%），與 Microsoft Discovery／AMD 早期評估降除錯時間 25–40%；9 月正式發表長程架構，累計 50+ 客戶專案，**計畫 2026 年底 GA**（[Synopsys Blog](https://www.synopsys.com/blogs/chip-design/long-horizon-agentengineer-solutions.html)、[Futurum](https://futurumgroup.com/insights/synopsys-cadence-and-siemens-take-agentic-chip-design-autonomous-at-dac/)） | **AMS AgentEngineer** 明確覆蓋類比設計最佳化、**佈局合成、IP 製程節點遷移**、實體簽核與電晶體級時序表徵；Autopilot 提供 context intelligence、reusable skills 與 persistent memory |
| **Cadence** | **ChipStack™ AI Super Agent**、**AuraStack™**、搭配 Verisium／Cerebrus／JedAI | 2026-02 發布 ChipStack（前端設計與驗證最高 10×）；6 月 Computex 延伸至有界 L5 自主虛擬工程師（NVIDIA Nemotron＋OpenShell，已於 NVIDIA 內部跑 Xcelium 動態模擬）；DAC 2026 發表 AuraStack 補齊系統與封裝（[EMSNOW 2026-02](https://www.emsnow.com/cadence-releases-chipstack-ai-super-agent/)、[EMSNOW 2026-06](https://www.emsnow.com/cadence-unveils-industrys-first-fully-autonomous-virtual-engineer-for-chip-design-powered-by-nvidia/)） | 強項在整合已有 1,000+ tapeout 實績的 Cerebrus／JedAI 底座，且明確支援雲端與**地端開源模型（Nemotron）**；另與 TSMC 驗證 N2 自動 DRC 修復輔助（[EE Times Taiwan](https://www.eettaiwan.com/20251224nt31-ai-and-chiplets-prominent-at-tsmc-oip-2025/)） |
| **Siemens EDA** | **Fuse™ EDA AI Agent**（整合 Calibre、Aprisa、Solido） | 2026-03 發布 Fuse（原生支援 **MCP 與 Agent Skills**、RAG、多模態資料）；7 月補上自我驗證迴圈（Solido 表徵宣稱 >10×、token 降 5–10×）（[Siemens 新聞稿](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/)、[Futurum](https://futurumgroup.com/insights/synopsys-cadence-and-siemens-take-agentic-chip-design-autonomous-at-dac/)） | 與 TSMC 合作推出**數位與客製化 IC（Custom IC）自動 DRC 修復 Agent**（Calibre + Aprisa + Solido），是三大廠中最明確把 **MCP／Agent Skills** 寫進官方架構規格者（[EE Times Asia](https://www.eetasia.com/siemens-tsmc-expand-ai-driven-eda-and-advanced-node-design-enablement/)） |
| **華大九天（Empyrean）** | **「.aix」平台**（Custom.aix、Digital.aix、FPD.aix、Manufacture.aix） | 2026-10 發表，採中國開源大模型＋安全沙盒＋簽核評測系統（「Design by AI，驗證靠簽核」）（[經濟日報, 2026-10-27](https://money.udn.com/money/story/5603/9840476)） | **Custom.aix** 主打類比電路調參與版圖繪製自數週／月壓至 1 天內、迭代減 60%；**Manufacture.aix** 把長程 PCell 任務壓至半小時內、Dummy Fill 空間利用率 78%→93% |
| **Keysight** | **ADS 2027** 與 RF Circuit Simulation Professional Agentic AI | 2026-10-07 發表，透過 **MCP servers** 與可重用工作流連結自然語言 Agent 與 RF 模擬／佈局環境（[TechEdgeAI, 2026-10-07](https://techedgeai.com/keysight-brings-agentic-ai-to-rf-design-with-ads-2027/)） | 直接面對**高頻 RF／類比電路圖與佈局**對確定性模擬的嚴格要求，證明 MCP 正在成為類比／RF 工具開放給 Agent 的事實標準 |

---

## 第三部：晶片設計廠與晶圓代工廠的內部自研流程
{: #part-3}

對 EDA 軟體開發者而言，晶片設計廠與晶圓代工廠的內部專案往往比商用簡報更誠實——它們直接暴露了**現有商用 EDA 工具還沒解掉、客戶被迫自己動手寫 Agent 的痛點**。

### 1. NVIDIA：以「可配置任務圖＋確定性工具」打造全線內部 Agent
{: #inhouse-nvidia}

NVIDIA 的設計自動化研究團隊是業界公開細節最完整的內部自研典範。其 [Marco 多代理框架（2025-02 公開）](https://developer.nvidia.com/blog/configurable-graph-based-task-solving-with-the-marco-multi-ai-agent-framework-for-chip-design/) 並未仰賴單一自由發揮的 LLM，而是用**可配置任務圖（configurable task graph）**搭配專用確定性工具，在五個高痛點任務上取得突破：
- **VerilogCoder**：結合任務／電路關聯圖規劃與 AST 波形追蹤工具，在 VerilogEval-Human v2 達 **94.2%** 成功率。
- **DRC-Coder**：自動生成 sub-3nm 製程的 DRC 規則程式碼，達 **F1 = 1.000**，將規則編寫時間從數週壓縮到**平均每條規則 4 分鐘**。
- **2nm 標準元件佈局最佳化 Agent**：在工業級 2nm 時序元件（sequential cells）上，比 Transformer 基線縮小最多 **19.4% 面積**，且產出多 **23.5%** 的 LVS／DRC 乾淨佈局。
- **MCMM 時序分析與路徑除錯 Agent**：多角多模（MCMM）時序分析獲資深工程師 8.33/10 評分並提速約 **60×**；路徑除錯 Agent 靠靜態時序除錯任務圖解決 **86%** 任務（無任務圖的標準方法解決率為 **0%**）。

至 2026 年，NVIDIA 一面在內部把 Cadence ChipStack＋OpenShell 投入數千名工程師的動態模擬回歸（[EMSNOW, 2026-06](https://www.emsnow.com/cadence-unveils-industrys-first-fully-autonomous-virtual-engineer-for-chip-design-powered-by-nvidia/)），一面於 SEMICON Japan 2026 提出「GPU 計算加速 → **AI Physics（物理代理模型）** → **AI Agents（工程執行）** → Physical AI」的四層藍圖（[TECH+, 2026-12-25](https://news.mynavi.jp/techplus/article/20261225-5600614/)）。

### 2. Samsung Electronics（DS 事業部）：把 Agentic AI 直接打進 HBM4 類比設計
{: #inhouse-samsung}

Samsung 電子 DS 事業部 AI Center 負責人 Yong Ho Song 於 [NVIDIA GTC 2026（2026-03-17）](https://semiconductor.samsung.com/news-events/tech-blog/samsung-showcases-agentic-ai-driven-semiconductor-engineering-innovation-at-nvidia-gtc-2026/) 明確指出，**類比設計正是決定 HBM 等 AI 記憶體效能的關鍵瓶頸**。Samsung 內部已將強化學習與基因演算法導入電晶體 Sizing，並**提前預測潛在 DRC 違規回饋至佈局階段**，使設計週期縮短約 **50%**，支撐 HBM4 達到 **13 Gbps/pin**。更值得注意的是其下一步架構：放棄電路圖與佈局各自獨立最佳化，改建**跨階段多代理協同最佳化框架**——由電路圖 Agent 在佈局前預估 PPA，佈局 Agent 則隨電路圖更新自主微調佈局，這與學界 [CASCoDe](/notes/eda-analog-layout-papers-2025-2026/#cascode) 的 Sizing–Layout 閉環幾乎完全吻合。

### 3. TSMC（台積電）：以 AI Design Kit（ADK）重寫「PDK→Agent」介面
{: #inhouse-tsmc}

2026 年下半年對整個 EDA 產業（特別是類比佈局）最具結構性意義的發布，是台積電於 OIP 2026 推出的 **TSMC AI Design Kit（ADK）**（[EE Times, 2026-09-24](https://www.eetimes.com/inside-tsmcs-evolving-design-ecosystem-shaping-the-future-of-ai-with-ai/)、[CryptoBriefing, 2026-11-27](https://cryptobriefing.com/tsmc-unveils-ai-design-kit/)）。過去數十年，晶圓廠的先進製程規則與實務經驗散落在靜態 PDF 文件與 PDK 裡，只能由人類工程師消化；ADK 則在 PDK 之上建立一層「**製程技術知識層（technology knowledge layer）**」，直接把設計規則與歷史資料轉為 AI Agent 可讀取、可推理的結構化脈絡。台積電給出的效率目標極具訊號意義：**數位設計 3–5×，類比／RF 設計最高達 6×**——代工廠本身已經認定，類比／RF 是 Agent 吃進製程知識後槓桿最大的領域。

### 4. Google、聯發科與台灣 IC 設計廠的落地樣貌
{: #inhouse-google-taiwan}

- **Google DeepMind**：[AlphaChip](https://deepmind.google/blog/how-alphachip-transformed-computer-chip-design/) 以深度強化學習處理數位巨集擺置，已連續部署於三代 TPU（含第 6 代 Trillium TPU，25 個區塊線長縮減 6.2%），並開源權重；其方法論也外溢至外部晶片廠。
- **台灣 IC 設計生態（聯發科、晶心科技、力旺電子等）**：**聯發科**曾採用 AlphaChip 路線加速 Dimensity 5G 晶片實體設計開發，並以策略投資人身分押注 ChipAgents；中大型 IP 與設計廠如**晶心科技、力旺電子**則展現務實策略——不自建底層大模型，而是透過 AWS Bedrock 導入專職驗證 Agent（ChipAgents），立刻在最耗人力的驗證測試平台與規格分析上拿走 70–80% 的重複工時。
- **模型廠與 EDA 聯手補齊評測（MiniMax 案例）**：2026 年 12 月 22 日，[MiniMax 宣布與四家 EDA 廠商合作並發布 Analog Design Bench](https://www.minimax.io/blog/eda-chip-design)（ICLR 2027 錄取），包含 50 題涵蓋 6 大類比家族、單題最多超過 2,000 項 PVT 與 Monte Carlo 失配檢查，並採雙沙盒隔離與隱藏驗證器。其揭露一項關鍵實證：**在 DeepSWE 軟體工程基準同分的模型，類比電路設計通過率可相差近 30 個百分點**。

---

## 第四部：業界與學界進展對照（誰領先、誰落後）
{: #part-4}

將本報告的業界進展，與前篇[《2025–2026 學術論文讀書心得》](/notes/eda-analog-layout-papers-2025-2026/)的 19 篇文獻並排對照，可以清楚看出雙方在六個維度上的落差與匯流：

| 維度 | 業界現況（2026） | 學界進展（2025–2026 論文） | 誰領先與關鍵落差 |
| --- | --- | --- | --- |
| **前端驗證與除錯部署** | ChipAgents（120+ 客戶）、Cadence ChipStack、Synopsys（50+ 專案）、Bronco 地端叢集已大規模試點或商用 | [Dawn of Agentic EDA](/notes/eda-analog-layout-papers-2025-2026/#dawn-agentic-eda) 等綜述多停留在開源基準（VerilogEval） | **業界明顯領先**：真實 UVM 回歸、大量波形日誌與企業級 LSF/Slurm 排程遠超學術基準 |
| **工具協定與製程知識層** | TSMC ADK、Siemens Fuse（MCP＋Agent Skills）、Keysight ADS 2027（MCP）、Synopsys Autopilot | 多數論文仍為單一實驗室自訂腳本與封裝（如 [LAMP](/notes/eda-analog-layout-papers-2025-2026/#lamp)） | **業界領先**：標準化 MCP／Skills 與 Foundry 級知識層正快速成形 |
| **先進製程真實資料驗證** | NVIDIA Marco（2nm 元件、sub-3nm DRC）、Samsung（HBM4 13 Gbps/pin）、TSMC N2 DRC 修復 | 多數受限於 SKY130 等開源 130nm PDK，僅 [TSUMIKI](/notes/eda-analog-layout-papers-2025-2026/#tsumiki) 遷移至商業 16nm FinFET（全過率 34%） | **業界領先**：但這也是因為先進 PDK 嚴格受 NDA 保護 |
| **超越 DRC/LVS 的物理壓力測試** | 供應商宣傳多以「DRC clean」「工時縮短」為主；[SemiEngineering 年終回顧](https://semiengineering.com/2026-in-review-faster-design-harder-to-trust/) 才開始警示信任危機 | [BeyondDRC](/notes/eda-analog-layout-papers-2025-2026/#beyonddrc) 揭露 94.5% 通過 DRC/LVS 的 Agent 佈局在物理壓力測試輸給專家；[AMS-LayoutBench](/notes/eda-analog-layout-papers-2025-2026/#ams-layoutbench) 揭露失配測試讓通過率腰斬 | **學界領先揭露盲區**：業界若只驗 DRC/LVS，量產類比矽片極易踩雷 |
| **防火牆內小模型與成本分工** | 大廠主打 Nemotron 地端部署與 token 優化，但對「低成本架構拆解」細節著墨較少 | [TSUMIKI](/notes/eda-analog-layout-papers-2025-2026/#tsumiki) 證明 27B 地端模型＋意圖 DSL 編譯器可跨 PDK；[Who Plans, Who Edits?](/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits) 提出 Planner/Editor 分層控成本 | **學界架構方法領先**：為產品內建 Agent 提供清晰可抄的 Harness 藍圖 |
| **資料效率與工具自寫（RSI）** | Ricursive 募資 $300M 押注 RSI；Astrus 靠 RL 自產實體資料；商業工具仍以既有求解器為核心 | [L2P](/notes/eda-analog-layout-papers-2025-2026/#l2p) 用確定性 PEX 預訓練減 96.8% 模擬標註；[arXiv:2612.35488](/notes/eda-analog-layout-papers-2025-2026/#beat-commercial) 實證 Agent 8 小時從零寫出打敗商用數位流程的 C++ 工具 | **學界探索前沿**：類比端因隱性物理深厚，短期仍以「駕馭既有引擎」而非從零重寫為主 |

---

## 第五部：急迫需求排行與可行方法（核心分析）
{: #part-5}

綜合新創募資方向、三大廠資源傾斜、晶片廠內部自研題目與學界瓶頸，我們把 2026 年底 Agentic EDA 最具急迫性的八大領域依「**痛點嚴重度 × 商業拉動力 × 技術可切入度**」排序如下：

### 急迫需求總排行表
{: #urgency-table}

| 排名 | 急迫領域／應用 | 為什麼急迫（業界＋學界證據） | 核心可行方法 |
| --- | --- | --- | --- |
| **1** | **類比／AMS 實體佈局與 Sizing–Layout 閉環** | 自動化程度最低的人力黑洞；TSMC ADK 點名最高 6× 槓桿、Samsung HBM4 縮短 50% 週期、Astrus 專攻募 $12M、Synopsys 獨立設 AMS AgentEngineer | 意圖型 DSL＋確定性編譯器（[TSUMIKI](/notes/eda-analog-layout-papers-2025-2026/#tsumiki)）＋可組合原語（[LAMP](/notes/eda-analog-layout-papers-2025-2026/#lamp)）＋分層閉環搜尋（[CASCoDe](/notes/eda-analog-layout-papers-2025-2026/#cascode)）＋PEX 代理模型（[L2P](/notes/eda-analog-layout-papers-2025-2026/#l2p)） |
| **2** | **驗證、測試平台建置與失敗根因分析（RCA）** | 佔晶片開發逾半人力、ROI 最快兌現；ChipAgents（晶心／力旺）、Bronco（15 分鐘 RCA）、Synopsys（50×）、Cadence ChipStack 全線主攻 | 規格知識本體抽取＋任務圖編排（NVIDIA Marco）＋AST 波形／覆蓋率工具＋Slurm/LSF 平行回歸代理 |
| **3** | **先進製程 DRC／LVS 規則解讀、編碼與自動修復** | 2nm/3nm 規則爆炸且反覆卡住 tape-out；NVIDIA DRC-Coder 把數週壓至 4 分鐘、TSMC 與 Cadence/Siemens 聯手驗證 N2 自動修復 | 結構化製程知識層（ADK）＋有界修復算子＋Planner/Editor 分層（[Who Plans, Who Edits?](/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits)）＋分級位置回饋（[AMS-LayoutBench](/notes/eda-analog-layout-papers-2025-2026/#ams-layoutbench)） |
| **4** | **跨製程節點遷移（PDK / IP Node Migration）** | 類比 IP 每次轉新節點幾乎重畫，重工成本極高；Synopsys AMS AgentEngineer 列為核心能力 | 製程無關意圖 IR＋規則編譯器解耦（[TSUMIKI](/notes/eda-analog-layout-papers-2025-2026/#tsumiki)）＋列式量化原語（[Row-Based](/notes/eda-analog-layout-papers-2025-2026/#row-based)）＋ADK 規則對映 |
| **5** | **防火牆內地端部署與資料稀缺（On-Prem & Data Scarcity）** | PDK 與晶片設計屬最高機密，無法上公有雲；且類比標註資料極少 | 地端 20B–70B 開源權重模型（Nemotron 等）＋雙沙盒隔離＋確定性 PEX 合成預訓練（[L2P](/notes/eda-analog-layout-papers-2025-2026/#l2p)）＋高抽象工具介面 |
| **6** | **時序收斂與多角（MCMM）物理除錯** | 先進數位與高速介面時序路徑極度複雜；NVIDIA Marco 提速 60×、路徑除錯 86% vs 0% | 靜態時序除錯任務圖＋增量式 STA 工具呼叫＋跨階段擺置／繞線聯合最佳化（[arXiv:2612.35488](/notes/eda-analog-layout-papers-2025-2026/#beat-commercial)） |
| **7** | **超越 DRC/LVS 的深層物理與可靠度簽核** | 2026 年最大信任缺口：94.5% DRC/LVS 通過的 Agent 佈局仍輸給專家（[BeyondDRC](/notes/eda-analog-layout-papers-2025-2026/#beyonddrc)），3D-IC 熱／EM／失配愈發致命 | 專家準則硬編碼進編譯器預設規則＋多物理場代理模型（[EMaper](/notes/eda-analog-layout-papers-2025-2026/#emaper)）＋PVT／Monte Carlo 壓力測試納入回饋迴圈 |
| **8** | **Spec-to-RTL 與前端架構探索** | 縮短前期規格到原型週期；Cadence ChipStack、Synopsys L4/L5、Cognichip ACI 積極推進 | 規格歧義自動檢核＋形式驗證／模擬雙重閉環＋架構級早期 PPA 預估 |

### 關鍵領域深度拆解（聚焦類比佈局與物理驗證）
{: #urgency-deep-dive}

1. **為什麼「類比／AMS 佈局＋Sizing–Layout 閉環」排第一？**
   數位流程經過數十年自動化，Agent 的價值是「把自動化再提速」；但類比佈局至今仍高度依賴資深工程師手工繪圖，且前端電路圖 Sizing 與後端寄生萃取（PEX）脫節，導致每改一次佈局就要重跑模擬、來回耗時數週。Samsung HBM4 的 50% 週期縮減與 TSMC ADK 的 6× 類比效率目標，說明**一旦把「寄生感知＋DRC 預判＋意圖級佈局合成」串成閉環，投資報酬率居全流程之冠**。在方法上，實證已清楚指向**不要讓 LLM 吐裸座標**，而是結合「意圖型 DSL＋確定性編譯器」（[TSUMIKI](/notes/eda-analog-layout-papers-2025-2026/#tsumiki)）、「可組合擺置／繞線演算法原語」（[LAMP](/notes/eda-analog-layout-papers-2025-2026/#lamp)、[APPlace](/notes/eda-analog-layout-papers-2025-2026/#applace)、[CleanRoute](/notes/eda-analog-layout-papers-2025-2026/#cleanroute)）與「PEX 物理代理模型」（[L2P](/notes/eda-analog-layout-papers-2025-2026/#l2p)）。
2. **為什麼「DRC／LVS 自動修復與跨節點遷移」是最容易先收錢的切入點？**
   相較於從零生成整顆類比晶片，**「把既有佈局修到零 DRC/LVS」與「把舊製程類比 IP 搬到新製程」**具有極為明確的參考輸入與客觀驗收標準。NVIDIA 的 DRC-Coder 與 Siemens＋TSMC 的 Calibre Custom IC DRC Agent 都已證明此段可快速見效；搭配 [Who Plans, Who Edits?](/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits) 的 Planner/Editor 分工，能把推理成本壓在可商用範圍。
3. **為什麼「防火牆內部署」與「超越 DRC 的物理可靠度」是決定生死的分水嶺？**
   任何類比佈局 Agent 若只能呼叫公有雲 API，就進不了台積電先進製程客戶的機房；而若只把 DRC/LVS 當終點，就會落入 [BeyondDRC](/notes/eda-analog-layout-papers-2025-2026/#beyonddrc) 揭露的 94.5% 陷阱——佈局看似乾淨，量產卻因 WPE、失配、EM 或熱梯度失效。這也是為何 MiniMax 的 Analog Design Bench 寧可對單題跑超過 2,000 項 PVT 與 Monte Carlo 檢查。

---

## 第六部：對類比佈局 EDA 產品內建 Agent 的 Harness 架構與落地機會
{: #part-6}

對於正在**類比電路佈局 EDA 軟體內部打造 AI Agent** 的工程團隊，2026 年的業界與學界共識已經非常清晰：**模型本身很快會商品化，真正的護城河在於「與確定性類比引擎緊密耦合的 Agent Harness」。** 以下是五個核心架構層與三個最具切入價值的產品機會：

### 1. 類比佈局 EDA Agent Harness 的五個核心設計原則
{: #harness-principles}

1. **工具介面層（MCP＋高階意圖原語，拒絕裸座標）**：
   對齊 Siemens Fuse 與 Keysight ADS 2027 採用的 **MCP（Model Context Protocol）與 Agent Skills** 介面，讓內部與外部模型皆可插拔；但工具粒度必須是**製程無關的佈局意圖原語**（對稱群組、共質心陣列、保護環、差動對繞線、有界 DRC 修復算子），由產品既有的確定性幾何引擎負責底層合法性（呼應 [TSUMIKI](/notes/eda-analog-layout-papers-2025-2026/#tsumiki) 與 [LAMP](/notes/eda-analog-layout-papers-2025-2026/#lamp)）。
2. **驗證與分級回饋迴圈（Golden Signoff＋Graded Feedback）**：
   把 DRC、LVS、PEX 與關鍵電性檢查（失配、IR-Drop、EM）做成不可被 Agent 繞過的獨立裁判，且**務必將二元 PASS/FAIL 轉譯成結構化、分級的位置與物理回饋**（例如每條違規的精確網表／座標、連通性缺口、失配敏感度排序，見 [AMS-LayoutBench](/notes/eda-analog-layout-papers-2025-2026/#ams-layoutbench)）。沒有連續回饋，長程 Agent 就會在修東壞西的迴圈裡燒光 token。
3. **脈絡與製程知識層（內建 ADK 風格的規則與硬性準則）**：
   不要依賴塞入大張佈局截圖給 VLM 看（[BeyondDRC](/notes/eda-analog-layout-papers-2025-2026/#beyonddrc) 已證實其效果不如預期）。應效法 TSMC ADK 與 Synopsys Autopilot 的 context intelligence，把 PDK 規則摘要、通孔冗餘、WPE／LDE 避讓距離與歷史最佳實踐編碼為**精簡規則與編譯器預設約束**，讓 Agent 在正確的物理護欄內規劃。
4. **地端沙盒與叢集排程（On-Prem First）**：
   從第一天就假設客戶位於晶圓廠防火牆內：支援地端開源權重模型（20B–70B 級）、支援企業既有的 **Slurm／LSF 算力排程**（如 Bronco）平行跑多組佈局候選與模擬，並以隔離沙盒防止 Agent 竄改測試環境或外洩 PDK。
5. **領域評測與分層成本控制（Domain Eval＋Planner/Editor）**：
   絕不可依軟體工程排行榜選型（MiniMax 實證同分模型在類比任務可差近 30 個百分點）。必須建立涵蓋 **DRC/LVS＋PEX＋PVT/Monte Carlo 失配**的內部回歸評測集，並在執行層落實「強模型做階層規劃（Planner）＋輕量模型或確定性算子做局部修補（Editor）」的分工（[Who Plans, Who Edits?](/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits)）。

### 2. 對類比佈局 EDA 團隊最具切入價值的三個產品機會
{: #product-opportunities}

- **機會一：「PDK 跨節點遷移＋意圖重編譯」Agent**：把客戶既有成熟節點的類比佈局反向抽取出拓撲與對稱意圖，套用新節點 PDK／ADK 規則自動重編譯並修到零 DRC/LVS。這是客戶痛感最強、驗收標準最清晰、且能直接鎖定客戶黏著度的殺手級工作流。
- **機會二：「DRC／LVS＋隱性物理風險聯動修復」副駕→自主代理**：不只報違規座標，而是把 DRC/LVS 修復與 **WPE、EM、IR-Drop、對稱失配預警**整合在同一個修復迴圈中——當 Agent 修掉一條金屬間距違規時，同步檢查是否破壞差動對對稱或通孔冗餘，直接解決業界最擔心的「DRC 過了卻量產失效」問題。
- **機會三：「寄生感知 Sizing–Layout 快速閉環」**：在佈局軟體內嵌入輕量 PEX 物理代理模型（借鏡 [L2P](/notes/eda-analog-layout-papers-2025-2026/#l2p)）與模擬器 MCP 介面，讓類比設計師在還沒畫完完整佈局前，就能由 Agent 在十幾分鐘內完成多組候選擺置與電晶體尺寸的聯合探索，把傳統數週的跨團隊來回壓縮成單一介面內的自動閉環。

---

## 參考來源
{: #references}

1. Shane Downing, *The state of agentic AI in chip design tools in 2026 — Cadence, Synopsys, and Siemens all pitch autonomous engineers*, Tom's Hardware, 2026-09-30. <https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers>
2. Anand Thiruvengadam, *Introducing Synopsys Long-Horizon AgentEngineer™ Solutions and Autopilot™ Platform*, Synopsys Blog, 2026-09-28. <https://www.synopsys.com/blogs/chip-design/long-horizon-agentengineer-solutions.html>
3. *Cadence Releases ChipStack AI Super Agent*, EMSNow, 2026-02-11. <https://www.emsnow.com/cadence-releases-chipstack-ai-super-agent/>
4. *Cadence Unveils Industry’s First Fully Autonomous Virtual Engineer for Chip Design, powered by NVIDIA*, EMSNow, 2026-06-02. <https://www.emsnow.com/cadence-unveils-industrys-first-fully-autonomous-virtual-engineer-for-chip-design-powered-by-nvidia/>
5. *Siemens launches Fuse EDA AI Agent for automation across semiconductor, 3D IC and PCB system workflows*, Siemens News, 2026-03-16. <https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/>
6. *Siemens, TSMC Expand AI-driven EDA and Advanced-node Design Enablement*, EE Times Asia. <https://www.eetasia.com/siemens-tsmc-expand-ai-driven-eda-and-advanced-node-design-enablement/>
7. Brendan Burke, *Synopsys, Cadence, and Siemens Take Agentic Chip Design Autonomous at DAC*, Futurum, 2026-08-06. <https://futurumgroup.com/insights/synopsys-cadence-and-siemens-take-agentic-chip-design-autonomous-at-dac/>
8. 黃雅慧，《讓晶片設計24小時不間斷 陸國產EDA巨頭華大九天殺進Agent賽道》，經濟日報，2026-10-27。<https://money.udn.com/money/story/5603/9840476>
9. *Keysight Brings Agentic AI to RF Design With ADS 2027*, TechEdgeAI / Business Wire, 2026-10-07. <https://techedgeai.com/keysight-brings-agentic-ai-to-rf-design-with-ads-2027/>
10. Alex Kinsella, *With new funding, Astrus prepares to automate one of the biggest bottlenecks in chip design*, BetaKit, 2026-09-22. <https://betakit.com/with-new-funding-astrus-prepares-to-automate-one-of-the-biggest-bottlenecks-in-chip-design/>
11. Astrus 官方網站。<https://www.astrus.ai/>
12. *ChipAgents funding, news & analysis*, Sacra. <https://sacra.com/c/chipagents/>
13. *Agents Take the Grind, Engineers Keep the Judgment: Pavan Sayana of ChipAgents*, EEHerald. <https://www.eeherald.com/section/future-watch/p1797327514362nwn2-agents-take-the-grind-engineers-keep-the>
14. 《ChipAgents運用AWS擴大部署AI晶片設計平台 協助台灣IC設計業加速產品量產》，台灣產經新聞網，2026-12-21。<https://news.taiwannet.com.tw/news/232898/chipagents%E9%81%8B%E7%94%A8aws%E6%93%B4%E5%A4%A7%E9%83%A8%E7%BD%B2ai%E6%99%B6%E7%89%87%E8%A8%AD%E8%A8%88%E5%B9%B3%E5%8F%B0-%E5%8D%94%E5%8A%A9%E5%8F%B0%E7%81%A3ic%E8%A8%AD%E8%A8%88%E6%A5%AD%E5%8A%A0%E9%80%9F%E7%94%A2%E5%93%81%E9%87%8F%E7%94%A2.html>
15. Charlotte Trueman, *Ricursive Intelligence raises $300m against $4bn valuation for AI chip design platform*, Data Center Dynamics, 2026-01-27. <https://www.datacenterdynamics.com/en/news/ricursive-intelligence-raises-300m-against-4bn-valuation-for-ai-chip-design-platform/>
16. *TechCrunch Disrupt 2026: Ricursive Intelligence’s Anna Goldie and Azalia Mirhoseini*, TechCrunch, 2026-09-25. <https://techcrunch.com/2026/09/25/techcrunch-disrupt-2026-ricursive-intelligences-anna-goldie-and-azalia-mirhoseini-on-when-ai-starts-designing-its-own-hardware/>
17. *Seligman Ventures Leads Cognichip's $60M Series A to Back Physics-Informed AI for Chip Design*, Cognichip News, 2026-04-01. <https://cognichip.ai/news/seligman-ventures-leads-cognichips-60m-series-a-to-back-physics-informed-ai-for-chip-design-intel-ceo-lip-bu-tan-and-seligman-ventures-umesh-padval-join-the-board>
18. Tim Fernholz, *Cognichip wants AI to design the chips that power AI, and just raised $60M to try*, TechCrunch, 2026-04-01. <https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/>
19. Silimate — Y Combinator Company Profile. <https://www.ycombinator.com/companies/silimate>
20. Bronco AI 官方網站。<https://bronco.ai/>
21. *Primis AI Becomes ChipNexus and Launches NEX for Agentic Chip-Design Automation*, Business Wire / StreetInsider, 2026-07-23. <https://www.streetinsider.com/Business+Wire/Primis+AI+Becomes+ChipNexus+and+Launches+NEX+for+Agentic+Chip-Design+Automation/26805509.html>
22. Motivo Solutions 官方網站。<https://motivo.ai/solutions>
23. *How InstaDeep Scales Agentic AI With Dell and NVIDIA*, TechRepublic, 2026-09-29. <https://www.techrepublic.com/a/sponsored/how-instadeep-scales-agentic-ai-for-pcb-design-with-dell-ai-factory-with-nvidia/>
24. Patrick J. Coles, *AI Inference Needs New Hardware*, Normal Computing Blog, 2026-08-04. <https://www.normalcomputing.com/blog/ai-inference-needs-new-hardware>
25. Mark Ren & Mark Ho, *Configurable Graph-Based Task Solving with the Marco Multi-AI Agent Framework for Chip Design*, NVIDIA Technical Blog, 2025-02-25. <https://developer.nvidia.com/blog/configurable-graph-based-task-solving-with-the-marco-multi-ai-agent-framework-for-chip-design/>
26. 小林行雄，《NVIDIAが描く半導体設計・製造のAI変革、計算高速化から自律型エンジニアリングへ》，TECH+（マイナビニュース），2026-12-25。<https://news.mynavi.jp/techplus/article/20261225-5600614/>
27. *Samsung Showcases Agentic AI–Driven Semiconductor Engineering Innovation at NVIDIA GTC 2026*, Samsung Semiconductor Global, 2026-03. <https://semiconductor.samsung.com/news-events/tech-blog/samsung-showcases-agentic-ai-driven-semiconductor-engineering-innovation-at-nvidia-gtc-2026/>
28. Aveek Sarkar, *Inside TSMC’s Evolving Design Ecosystem: Shaping the Future of AI, with AI*, EE Times, 2026-09-24. <https://www.eetimes.com/inside-tsmcs-evolving-design-ecosystem-shaping-the-future-of-ai-with-ai/>
29. Diego Almada Lopez, *TSMC unveils AI Design Kit to speed up chip development*, CryptoBriefing, 2026-11-27. <https://cryptobriefing.com/tsmc-unveils-ai-design-kit/>
30. Majeed Ahmad，《EDA三巨頭攜手台積電 推動AI與Chiplet設計創新》，電子工程專輯（EE Times Taiwan），2025-12-24。<https://www.eettaiwan.com/20251224nt31-ai-and-chiplets-prominent-at-tsmc-oip-2025/>
31. Anna Goldie & Azalia Mirhoseini, *How AlphaChip transformed computer chip design*, Google DeepMind Blog, 2024-09-26. <https://deepmind.google/blog/how-alphachip-transformed-computer-chip-design/>
32. *MiniMax Forms Strategic Partnerships with Four Leading EDA Companies to Advance AI-Powered Chip Design*, MiniMax Research, 2026-12-22. <https://www.minimax.io/blog/eda-chip-design>
33. Liz Allan, *2026 In Review: Faster Design, Harder To Trust*, Semiconductor Engineering, 2026-12-22. <https://semiengineering.com/2026-in-review-faster-design-harder-to-trust/>
