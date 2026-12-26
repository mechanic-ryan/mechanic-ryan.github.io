---
title: Agentic EDA Industry Landscape and Urgent Needs (2026)
layout: default
parent: Notes
nav_order: 3
sidebar_toc: true
sidebar_toc_title: On this page
lang: en
---

# Agentic EDA Industry Landscape and Urgent Needs (2026)
{: .no_toc }

Compiled: 2026-12-25 (Asia/Taipei) | Focus: AI/Agentic EDA startups, the big three and regional leaders, in-house flows at chip design companies, comparison with academia, and a ranking of urgent needs
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Introduction: In 2026 the Industry Moved from "Copilot" to "Long-Horizon Agentic EDA"
{: #intro}

If 2024–2025 was the industry's tentative "conversational assistant (Copilot)" phase, 2026 is the turning point when the industry fully bet on **long-horizon autonomous agents (Long-Horizon Agentic AI)**. Within this year, Cadence, Synopsys, Siemens EDA, Empyrean (華大九天) and Keysight all shifted their product positioning from "answering questions / writing scripts" to "planning autonomously, connecting underlying tools, and running multi-step closed-loop verification". At the same time, a group of startups focused on analog physical layout, verification debugging and physics-informed design raised large rounds, and foundries and SoC companies such as TSMC, NVIDIA, Samsung and Google began disclosing in-house flows and infrastructure.

This report follows on from the earlier academic literature review, [*Reading Notes: Agentic EDA and Analog Layout Papers (2025–2026)*](/en/notes/eda-analog-layout-papers-2025-2026/). It does not repeat the details of individual papers; instead, organized around **technical approaches, engineering workflows and evidence of real deployment**, it answers three core questions:
1. **How far has the industry got?** (What startups, traditional EDA vendors, chip design companies and foundries have each delivered, and what is shipping versus still a roadmap)
2. **Where do industry and academia lead each other, and where are they converging?**
3. **Which areas and applications have the most urgent real needs? What technical methods could meet them, and what does this specifically imply for an agent harness built into an analog layout EDA product?**

---

## Overview Tables: Startups and In-House Chip-Company Flows
{: #summary-tables}

### Table 1: Overview of Agentic/AI EDA Startups (2025–2026)
{: #table-startups}

| Company | Automation scope and design stage | Technical approach | Funding background (brief) | Evidence / customer proof |
| --- | --- | --- | --- | --- |
| **Astrus** | **Analog IC physical layout** (logic and intent → manufacturable geometry) | Reinforcement learning (RL) + semiconductor physics foundation models | 2026-09 Series A of $12M USD ($16M CAD), led by Caffeinated Capital with Khosla Ventures participating | No named customer production data published yet (unverified); targets the analog physical design bottleneck |
| **ChipAgents** | Front-end **spec-to-RTL, verification testbenches, failure root-cause analysis (RCA)**, extending to analog and PPA | Multiple specialized agents + in-house IC-star neural engine (persistent design ontology, dynamic model selection, physics awareness) | $24M total (2025-10 Series A of $21M, led by Bessemer, with MediaTek, Micron and Ericsson participating) | Adopted by 120+ semiconductor companies worldwide; in Taiwan, **Andes Technology** cut verification from 2–3 months to ~3 weeks, and **eMemory** cut verification time by ~80% (4 days → 5 hours) |
| **Ricursive Intelligence** | End-to-end AI chip design and a **recursive self-improvement (RSI)** loop | Deep reinforcement learning + large-scale models (former AlphaChip team) | 2026-01 Series A of $300M at a $4B valuation (led by Lightspeed, with NVentures and others participating) | Founded in late 2025; building its platform and foundation models, with few public customer cases so far (unverified) |
| **Cognichip** | Front-end chip design and full-stack design acceleration (claims months reduced to days) | Physics-informed AI (Artificial Chip Intelligence, ACI) deep learning models | 2026-04 Series A of $60M, over $93M total (led by Seligman Ventures; Intel CEO Lip-Bu Tan joined the board) | In early commercial rollout; limited public quantitative data from named customers (unverified) |
| **Silimate** | Front-end digital chip design, debugging and PPA closure | AI-native tools + agentic workflows | YC S23, founded by former Apple/Meta chip teams | Claims licenses from Fortune companies and chip unicorns; specific public benchmark data unverified |
| **Bronco AI** | Verification planning, UVM testbenches, regression debugging, coverage closure | On-premises multi-agent fleet + Slurm/LSF cluster scheduling + driving existing EDA tools | Startup stage (public funding details unverified) | Claims on-premises deployment at startups and large chip companies; failure RCA down to 15 minutes, UVM setup 10× faster, coverage 80% → 96% |
| **ChipNexus (formerly Primis AI)** | Multi-step workflows across **digital, analog and physical design** (RTL, schematic analysis, simulation, verification debugging) | NEX multi-step agentic orchestration platform | Completed seed round in 2026-07 and renamed/pivoted | Just pivoted from code assistance to a workflow platform; production customer data unverified |
| **Motivo** | Yield from RTL to layout geometry (M-OPT), verification (M-DVP), timing closure (M-TCO) | Patented M-Graph graph learning + explainable AI feature extraction | Series A of $12M in 2021 (an early AI EDA startup) | Focuses on data-driven analysis modules; fewer public agentic updates in recent years (unverified) |
| **InstaDeep (DeepPCB)** | **Board-level PCB** placement and routing (not IC-level, but a reference from adjacent physical layout) | Environment-interacting reinforcement learning agents (not pure LLMs) + large-scale GPU training | AI company acquired by BioNTech; continues to commercialize DeepPCB | 2026-09 announcement with Dell AI Factory + NVIDIA GPUs: PCB design time cut 10× |

> **Clarifying positioning — Normal Computing**: [Normal Computing](https://www.normalcomputing.com/blog/ai-inference-needs-new-hardware), often mentioned alongside AI hardware startups, focuses, according to its official technical article of August 2026, on building **AI inference hardware chips** with novel physical architectures. It is not a commercial EDA software or design-agent vendor, so it is not included in the EDA startup list.

### Table 2: In-House Agentic EDA Flows at Chip Design Companies and Foundries
{: #table-inhouse}

| Company | In-house system / initiative | Stages covered | Public technical evidence and quantitative results |
| --- | --- | --- | --- |
| **NVIDIA** | **Marco** multi-agent framework, VerilogCoder, DRC-Coder, 2nm cell agent, MCMM timing agent, OpenShell runtime | RTL, sub-3nm DRC coding, **2nm standard-cell layout**, timing analysis and path debugging, large-scale dynamic simulation | VerilogEval-Human v2 94.2%; sub-3nm DRC F1=1.000 (weeks → 4 minutes per rule); 2nm cell area down 19.4%, LVS/DRC-clean rate +23.5%; MCMM timing 60×; path debugging 86% vs 0% |
| **Google DeepMind** | **AlphaChip** (deep reinforcement learning for macro placement) | Digital chip floorplanning / macro placement | Used in production for three consecutive TPU generations; on the 6th-generation Trillium TPU it placed 25 blocks with 6.2% less wirelength; open-sourced with pretrained weights released |
| **Samsung (DS Division)** | Agentic AI across the design–engineering–manufacturing chain (disclosed at GTC 2026) | **Analog and logic design (HBM4)**, transistor sizing, DRC prediction and layout feedback, multi-agent schematic–layout collaboration | Analog design cycle shortened by about **50%**, supporting HBM4 at **13 Gbps/pin**; next stage pushes a closed loop between schematic agents and layout agents |
| **TSMC** | **TSMC AI Design Kit (ADK)** + OIP AI ecosystem partnerships | Process knowledge layer (above the PDK), automated N2 DRC repair, custom IC agent flows | Announced 2026-09, promoted in November; targets **3–5×** digital design efficiency and **up to 6×** analog/RF design efficiency; validated N2 DRC repair with the big three |
| **MediaTek** | Adopted AlphaChip methods in physical design + strategic investment in ChipAgents | Accelerating 5G SoC physical design, front-end verification setup | Public cases show adopting AlphaChip shortened Dimensity 5G chip development time; participated in ChipAgents' Series A in 2025-10 |
| **AMD** | Evaluating autonomous EDA workflows with Synopsys and Microsoft Discovery | Verification and debugging workflows | Early evaluation disclosed at DAC 2026 shows debug cycles shortened by **25–40%** (no independent in-depth evaluation published yet) |
| **Taiwanese IC design companies (Andes, eMemory, etc.)** | Adopted a third-party agentic platform (ChipAgents + AWS Bedrock) | Custom processor verification, datasheet analysis, functional verification testbenches | Disclosed 2026-12: Andes Technology verification 2–3 months → ~3 weeks; eMemory verification work time down ~80% (4 days → 5 hours) |
| **Apple / Qualcomm / Intel / other Taiwanese design companies** | Highly confidential internally; Intel has publicly described a unified library QA framework built with Siemens Solido | Library QA, internal distributed AI assistance (details mostly undisclosed) | No public papers or technical talks substantiate in-house agentic analog layout flows (**unverified**) |

---

## Part 1: The Agentic EDA Startup Landscape (2025–2026)
{: #part-1}

From the second half of 2025 to the end of 2026, AI EDA startups clearly split into two tracks: **one attacking front-end verification and RTL debugging, where commercial returns come fastest**, and the other betting on **analog layout and end-to-end physical design, where the physical bottlenecks are deepest and automation is lowest**.

### 1. Startups in Analog Physical Layout and Physics-Informed Design
{: #startups-analog-physical}

- **Astrus (Kitchener-Waterloo / Toronto, Canada)**: Currently the startup most directly targeting **analog IC physical layout**. In September 2026 it closed a US$12 million (C$16 million) Series A led by Caffeinated Capital, with Khosla Ventures and others participating ([BetaKit, 2026-09-22](https://betakit.com/with-new-funding-astrus-prepares-to-automate-one-of-the-biggest-bottlenecks-in-chip-design/)). Its core approach is not pure LLMs but **reinforcement learning (RL) and semiconductor physics foundation models** in the AlphaGo tradition, built for analog engineers who must manually turn circuit intent into manufacturable geometry ([Astrus website](https://www.astrus.ai/)). CEO Brad Moon describes analog designers as essentially "applied physicists forced to hand-draw geometric data", and says the company builds its own physical design dataset through interactive RL exploration. This neatly complements the academic effort in [L2P](/en/notes/eda-analog-layout-papers-2025-2026/#l2p) to address analog data scarcity.
- **Ricursive Intelligence**: Founded in late 2025 by Anna Goldie and Azalia Mirhoseini, co-creators of Google DeepMind's AlphaChip. In January 2026 it raised a $300 million Series A at a $4 billion valuation, with investors including Lightspeed, Sequoia and NVentures ([DCD, 2026-01-27](https://www.datacenterdynamics.com/en/news/ricursive-intelligence-raises-300m-against-4bn-valuation-for-ai-chip-design-platform/)). The company's vision is to compress chip development cycles from two or three years to a few weeks, building a **recursive self-improvement (RSI) loop**: "AI designs chips → new chips accelerate training of stronger AI → which improves the next generation of chip design" ([TechCrunch, 2026-09-25](https://techcrunch.com/2026/09/25/techcrunch-disrupt-2026-ricursive-intelligences-anna-goldie-and-azalia-mirhoseini-on-when-ai-starts-designing-its-own-hardware/)).
- **Cognichip**: In April 2026 it closed a $60 million Series A (over $93 million total) led by Seligman Ventures, and Intel CEO Lip-Bu Tan joined the board ([Cognichip press release, 2026-04-01](https://cognichip.ai/news/seligman-ventures-leads-cognichips-60m-series-a-to-back-physics-informed-ai-for-chip-design-intel-ceo-lip-bu-tan-and-seligman-ventures-umesh-padval-join-the-board)). It promotes **physics-informed AI (Artificial Chip Intelligence, ACI™)**, aiming to compress front-end chip design that takes years into days, and targets the exploding complexity of AI accelerator design directly ([TechCrunch, 2026-04-01](https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/)).

### 2. Front-End Verification, Debugging and Cross-Stage Multi-Agent Platforms
{: #startups-frontend}

- **ChipAgents**: One of the Agentic EDA startups commercializing fastest and with the highest visibility in Taiwan. Founded in California in 2024, it has raised $24 million in total; its October 2025 Series A was backed by Bessemer, **MediaTek**, Micron Ventures and Ericsson ([Sacra](https://sacra.com/c/chipagents/)). Its core is the in-house **IC-star neural engine**, combining a persistent design knowledge ontology, dynamic model selection, AI-native tools and physics-aware reasoning. The product is embedded directly in engineers' editors and automates spec-to-RTL, testbench setup and failure root-cause analysis (RCA), and it is starting to expand into analog and PPA workflows ([EEHerald](https://www.eeherald.com/section/future-watch/p1797327514362nwn2-agents-take-the-grind-engineers-keep-the)). In December 2026, ChipAgents announced an expansion of its Taiwan deployment through AWS and Amazon Bedrock, publishing two case studies: **Andes Technology** (bus interface unit verification shortened from 2–3 months to about 3 weeks) and **eMemory** (datasheet analysis and testbench setup time cut by about 80%, from 4 days to 5 hours) ([Taiwan industry news, 2026-12-21](https://news.taiwannet.com.tw/news/232898/chipagents%E9%81%8B%E7%94%A8aws%E6%93%B4%E5%A4%A7%E9%83%A8%E7%BD%B2ai%E6%99%B6%E7%89%87%E8%A8%AD%E8%A8%88%E5%B9%B3%E5%8F%B0-%E5%8D%94%E5%8A%A9%E5%8F%B0%E7%81%A3ic%E8%A8%AD%E8%A8%88%E6%A5%AD%E5%8A%A0%E9%80%9F%E7%94%A2%E5%93%81%E9%87%8F%E7%94%A2.html)).
- **Silimate**: From YC S23; its founders previously worked on Apple custom silicon and Meta inference ASICs. It focuses on AI-native agent workflows for front-end design and debugging, helping customers close PPA and functional verification in days rather than months ([Y Combinator](https://www.ycombinator.com/companies/silimate)).
- **Bronco AI**: Very pragmatically targets chip companies' **on-premises infrastructure pain points**. Bronco runs a fleet of agents inside the customer's environment, scheduled through **Slurm or LSF clusters**, driving existing commercial EDA tools and linking every debug finding back to the original specification. Metrics published on its website include failure root-cause analysis that used to take days completed in 15 minutes, 10× faster UVM stimulus and scoreboard setup, and functional coverage stuck at ~80% raised to 96% ([Bronco website](https://bronco.ai/)).
- **ChipNexus (formerly Primis AI)**: In July 2026 it officially renamed itself from Primis AI to ChipNexus and launched the **NEX** platform, reflecting the market's shift from plain code generation to multi-step engineering orchestration. NEX spans **digital, analog and physical design**, supporting RTL refactoring, schematic analysis, digital and analog simulation setup, and verification debugging ([Business Wire / StreetInsider, 2026-07-23](https://www.streetinsider.com/Business+Wire/Primis+AI+Becomes+ChipNexus+and+Launches+NEX+for+Agentic+Chip-Design+Automation/26805509.html)).

### 3. Graph-Learning Analytics and Lessons from Adjacent Fields
{: #startups-adjacent}

- **Motivo**: An earlier graph-learning entrant in AI EDA. Its patented **M-Graph** performs explainable feature extraction from RTL to layout geometry, and its product line is split into M-OPT (yield and DFM), M-DVP (design verification test generation) and M-TCO (timing closure) ([Motivo Solutions](https://motivo.ai/solutions)).
- **InstaDeep (DeepPCB)**: Board-level PCB rather than IC, but its September 2026 production architecture is worth noting for analog layout software teams. CEO Karim Beguir stated explicitly that DeepPCB is **not an LLM application but an environment-interacting RL agent** that makes decisions autonomously under complex geometric constraints, observes results and keeps learning. Combined with Dell AI Factory and NVIDIA GPUs, it cut PCB design time by 10× ([TechRepublic, 2026-09-29](https://www.techrepublic.com/a/sponsored/how-instadeep-scales-agentic-ai-for-pcb-design-with-dell-ai-factory-with-nvidia/)).

---

## Part 2: Agentic Offerings from Traditional EDA Vendors (Shipping vs. Announced Roadmaps)
{: #part-2}

In 2026 the three EDA giants and regional/specialist vendors all raised the contest to "autonomous virtual engineers", but [Tom's Hardware's independent review in September 2026](https://www.tomshardware.com/tech-industry/semiconductors/the-state-of-agentic-ai-in-chip-design-tools-in-2026-cadence-synopsys-and-siemens-all-pitch-autonomous-engineers) pointed out two key facts: **first, every claimed speedup (10×, 50×) is a self-reported figure from the vendor or early partner customers, measured against inconsistent baselines; second, every vendor's agents still rely entirely on existing deterministic signoff and simulation engines as the gatekeeper.**

| Vendor | Representative products and architecture | Actual status in 2026 (shipping / pilots vs. announced roadmap) | Direct relevance to analog/AMS layout |
| --- | --- | --- | --- |
| **Synopsys** | **AgentEngineer™** (including Verification, Implementation, **AMS**, Manufacturing, etc.) + **Autopilot™ Platform** | Demonstrated L4 spec-to-RTL in 2026-03; announced autonomous verification at DAC 2026 (claims up to 50×, coverage +20%), with early evaluation alongside Microsoft Discovery / AMD cutting debug time 25–40%; formally announced its long-horizon architecture in September, 50+ customer projects to date, **GA planned for the end of 2026** ([Synopsys Blog](https://www.synopsys.com/blogs/chip-design/long-horizon-agentengineer-solutions.html), [Futurum](https://futurumgroup.com/insights/synopsys-cadence-and-siemens-take-agentic-chip-design-autonomous-at-dac/)) | **AMS AgentEngineer** explicitly covers analog design optimization, **layout synthesis, IP process-node migration**, physical signoff and transistor-level timing characterization; Autopilot provides context intelligence, reusable skills and persistent memory |
| **Cadence** | **ChipStack™ AI Super Agent**, **AuraStack™**, alongside Verisium / Cerebrus / JedAI | Released ChipStack in 2026-02 (up to 10× for front-end design and verification); extended to bounded L5 autonomous virtual engineers at Computex in June (NVIDIA Nemotron + OpenShell, already running Xcelium dynamic simulation inside NVIDIA); announced AuraStack at DAC 2026 to cover systems and packaging ([EMSNOW 2026-02](https://www.emsnow.com/cadence-releases-chipstack-ai-super-agent/), [EMSNOW 2026-06](https://www.emsnow.com/cadence-unveils-industrys-first-fully-autonomous-virtual-engineer-for-chip-design-powered-by-nvidia/)) | Strength lies in integrating the Cerebrus / JedAI foundation with 1,000+ tape-outs behind it, and it explicitly supports cloud and **on-premises open models (Nemotron)**; also validated N2 automated DRC repair assistance with TSMC ([EE Times Taiwan](https://www.eettaiwan.com/20251224nt31-ai-and-chiplets-prominent-at-tsmc-oip-2025/)) |
| **Siemens EDA** | **Fuse™ EDA AI Agent** (integrating Calibre, Aprisa, Solido) | Released Fuse in 2026-03 (native support for **MCP and Agent Skills**, RAG, multimodal data); added self-verification loops in July (Solido characterization claims >10×, tokens down 5–10×) ([Siemens press release](https://news.siemens.com/en-us/siemens-fuse-eda-ai-agent/), [Futurum](https://futurumgroup.com/insights/synopsys-cadence-and-siemens-take-agentic-chip-design-autonomous-at-dac/)) | Partnered with TSMC on an **automated DRC repair agent for digital and custom IC** (Calibre + Aprisa + Solido); the most explicit of the big three in writing **MCP / Agent Skills** into its official architecture specification ([EE Times Asia](https://www.eetasia.com/siemens-tsmc-expand-ai-driven-eda-and-advanced-node-design-enablement/)) |
| **Empyrean (華大九天)** | **".aix" platform** (Custom.aix, Digital.aix, FPD.aix, Manufacture.aix) | Announced 2026-10, using Chinese open-source large models + secure sandbox + signoff evaluation system ("Design by AI, verification by signoff") ([Economic Daily News, 2026-10-27](https://money.udn.com/money/story/5603/9840476)) | **Custom.aix** targets cutting analog circuit tuning and layout drawing from weeks/months to within 1 day, with 60% fewer iterations; **Manufacture.aix** cuts long-horizon PCell tasks to under half an hour, and raises dummy fill space utilization from 78% to 93% |
| **Keysight** | **ADS 2027** and RF Circuit Simulation Professional Agentic AI | Announced 2026-10-07, connecting natural-language agents with RF simulation/layout environments through **MCP servers** and reusable workflows ([TechEdgeAI, 2026-10-07](https://techedgeai.com/keysight-brings-agentic-ai-to-rf-design-with-ads-2027/)) | Directly addresses the strict deterministic-simulation requirements of **high-frequency RF/analog schematics and layout**, showing that MCP is becoming the de facto standard for opening analog/RF tools to agents |

---

## Part 3: In-House Flows at Chip Design Companies and Foundries
{: #part-3}

For EDA software developers, in-house projects at chip design companies and foundries are often more candid than commercial presentations: they directly expose **the pain points that existing commercial EDA tools have not solved, forcing customers to write agents themselves**.

### 1. NVIDIA: Full-Line In-House Agents Built on "Configurable Task Graphs + Deterministic Tools"
{: #inhouse-nvidia}

NVIDIA's design automation research team is the industry's most thoroughly documented example of in-house development. Its [Marco multi-agent framework (published 2025-02)](https://developer.nvidia.com/blog/configurable-graph-based-task-solving-with-the-marco-multi-ai-agent-framework-for-chip-design/) does not rely on a single free-roaming LLM; instead it uses a **configurable task graph** together with specialized deterministic tools, and achieved breakthroughs on five high-pain tasks:
- **VerilogCoder**: Combines task/circuit graph planning with an AST-based waveform tracing tool, reaching a **94.2%** success rate on VerilogEval-Human v2.
- **DRC-Coder**: Automatically generates DRC rule code for sub-3nm processes, reaching **F1 = 1.000** and cutting rule-writing time from weeks to **4 minutes per rule on average**.
- **2nm standard-cell layout optimization agent**: On industrial 2nm sequential cells, reduces area by up to **19.4%** compared with a Transformer baseline, and produces **23.5%** more LVS/DRC-clean layouts.
- **MCMM timing analysis and path debugging agents**: Multi-corner multi-mode (MCMM) timing analysis scored 8.33/10 from senior engineers and ran about **60×** faster; the path debugging agent solved **86%** of tasks using a static timing debug task graph (the standard method without a task graph solved **0%**).

By 2026, NVIDIA was putting Cadence ChipStack + OpenShell into dynamic simulation regressions for thousands of its engineers internally ([EMSNOW, 2026-06](https://www.emsnow.com/cadence-unveils-industrys-first-fully-autonomous-virtual-engineer-for-chip-design-powered-by-nvidia/)), while at SEMICON Japan 2026 it presented a four-layer roadmap: "GPU compute acceleration → **AI Physics (physics surrogate models)** → **AI Agents (engineering execution)** → Physical AI" ([TECH+, 2026-12-25](https://news.mynavi.jp/techplus/article/20261225-5600614/)).

### 2. Samsung Electronics (DS Division): Bringing Agentic AI Straight into HBM4 Analog Design
{: #inhouse-samsung}

Yong Ho Song, head of the AI Center in Samsung Electronics' DS Division, stated clearly at [NVIDIA GTC 2026 (2026-03-17)](https://semiconductor.samsung.com/news-events/tech-blog/samsung-showcases-agentic-ai-driven-semiconductor-engineering-innovation-at-nvidia-gtc-2026/) that **analog design is the key bottleneck determining the performance of AI memory such as HBM**. Inside Samsung, reinforcement learning and genetic algorithms have been applied to transistor sizing, and **potential DRC violations are predicted early and fed back to the layout stage**, shortening the design cycle by about **50%** and supporting HBM4 at **13 Gbps/pin**. Even more notable is its next architecture: instead of optimizing schematics and layout independently, it is building a **cross-stage multi-agent co-optimization framework**, in which a schematic agent estimates PPA before layout and a layout agent autonomously adjusts the layout as the schematic changes. This matches the closed sizing–layout loop of the academic [CASCoDe](/en/notes/eda-analog-layout-papers-2025-2026/#cascode) almost exactly.

### 3. TSMC: Rewriting the "PDK → Agent" Interface with the AI Design Kit (ADK)
{: #inhouse-tsmc}

The announcement of greatest structural significance for the whole EDA industry (especially analog layout) in the second half of 2026 was TSMC's **TSMC AI Design Kit (ADK)**, introduced at OIP 2026 ([EE Times, 2026-09-24](https://www.eetimes.com/inside-tsmcs-evolving-design-ecosystem-shaping-the-future-of-ai-with-ai/), [CryptoBriefing, 2026-11-27](https://cryptobriefing.com/tsmc-unveils-ai-design-kit/)). For decades, foundries' advanced-process rules and practical know-how were scattered across static PDF documents and PDKs, digestible only by human engineers. ADK builds a "**technology knowledge layer**" on top of the PDK, turning design rules and historical data directly into structured context that AI agents can read and reason over. TSMC's efficiency targets are highly telling: **3–5× for digital design, and up to 6× for analog/RF design**. The foundry itself has concluded that analog/RF is where agents gain the most leverage once they can absorb process knowledge.

### 4. How Google, MediaTek and Taiwanese IC Design Companies Are Deploying
{: #inhouse-google-taiwan}

- **Google DeepMind**: [AlphaChip](https://deepmind.google/blog/how-alphachip-transformed-computer-chip-design/) uses deep reinforcement learning for digital macro placement. It has been deployed across three consecutive TPU generations (including the 6th-generation Trillium TPU, with 6.2% less wirelength across 25 blocks), and its weights are open-sourced; its methodology has also spread to external chip companies.
- **The Taiwanese IC design ecosystem (MediaTek, Andes Technology, eMemory, etc.)**: **MediaTek** has used the AlphaChip approach to accelerate physical design of Dimensity 5G chips, and backed ChipAgents as a strategic investor. Mid-to-large IP and design companies such as **Andes Technology and eMemory** show a pragmatic strategy: rather than building their own foundation models, they adopt a specialized verification agent (ChipAgents) through AWS Bedrock, immediately removing 70–80% of the repetitive hours in the most labor-intensive verification testbench and specification analysis work.
- **Model vendors teaming up with EDA companies to fill the evaluation gap (the MiniMax case)**: On December 22, 2026, [MiniMax announced partnerships with four EDA vendors and released Analog Design Bench](https://www.minimax.io/blog/eda-chip-design) (accepted to ICLR 2027). It contains 50 problems across 6 major analog families, with up to more than 2,000 PVT and Monte Carlo mismatch checks per problem, and uses dual-sandbox isolation and a hidden verifier. It disclosed one key finding: **models with the same score on the DeepSWE software engineering benchmark can differ by nearly 30 percentage points in analog circuit design pass rate**.

---

## Part 4: Industry vs. Academia (Who Leads, Who Lags)
{: #part-4}

Placing the industry developments in this report side by side with the 19 papers in the earlier [*reading notes on 2025–2026 academic papers*](/en/notes/eda-analog-layout-papers-2025-2026/) clearly shows the gaps and convergence between the two sides along six dimensions:

| Dimension | Industry status (2026) | Academic progress (2025–2026 papers) | Who leads and the key gap |
| --- | --- | --- | --- |
| **Front-end verification and debug deployment** | ChipAgents (120+ customers), Cadence ChipStack, Synopsys (50+ projects) and Bronco's on-premises clusters are in large-scale pilots or commercial use | Surveys such as [Dawn of Agentic EDA](/en/notes/eda-analog-layout-papers-2025-2026/#dawn-agentic-eda) mostly stay on open-source benchmarks (VerilogEval) | **Industry clearly leads**: real UVM regressions, large waveform logs and enterprise LSF/Slurm scheduling far exceed academic benchmarks |
| **Tool protocols and process knowledge layers** | TSMC ADK, Siemens Fuse (MCP + Agent Skills), Keysight ADS 2027 (MCP), Synopsys Autopilot | Most papers still use custom scripts and wrappers from a single lab (e.g. [LAMP](/en/notes/eda-analog-layout-papers-2025-2026/#lamp)) | **Industry leads**: standardized MCP / Skills and foundry-grade knowledge layers are taking shape quickly |
| **Validation on real advanced-node data** | NVIDIA Marco (2nm cells, sub-3nm DRC), Samsung (HBM4 13 Gbps/pin), TSMC N2 DRC repair | Mostly limited to open 130nm PDKs such as SKY130; only [TSUMIKI](/en/notes/eda-analog-layout-papers-2025-2026/#tsumiki) migrated to commercial 16nm FinFET (34% full pass rate) | **Industry leads**: but largely because advanced PDKs are strictly protected by NDAs |
| **Physical stress tests beyond DRC/LVS** | Vendor messaging mostly centers on "DRC clean" and "hours saved"; only the [SemiEngineering year-end review](https://semiengineering.com/2026-in-review-faster-design-harder-to-trust/) has begun warning of a trust crisis | [BeyondDRC](/en/notes/eda-analog-layout-papers-2025-2026/#beyonddrc) reveals that 94.5% of agent layouts passing DRC/LVS lose to experts on physical stress tests; [AMS-LayoutBench](/en/notes/eda-analog-layout-papers-2025-2026/#ams-layoutbench) reveals that mismatch testing halves the pass rate | **Academia leads in exposing blind spots**: if industry checks only DRC/LVS, production analog silicon is very likely to run into trouble |
| **Small models behind the firewall and cost division of labor** | Vendors promote on-premises Nemotron deployment and token optimization, but say less about low-cost architecture decomposition | [TSUMIKI](/en/notes/eda-analog-layout-papers-2025-2026/#tsumiki) shows a local 27B model + intent DSL compiler can work across PDKs; [Who Plans, Who Edits?](/en/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits) proposes planner/editor layering to control cost | **Academia leads on architecture methods**: provides a clear, copyable harness blueprint for built-in product agents |
| **Data efficiency and self-written tools (RSI)** | Ricursive raised $300M betting on RSI; Astrus generates its own physical data with RL; commercial tools still center on existing solvers | [L2P](/en/notes/eda-analog-layout-papers-2025-2026/#l2p) uses deterministic PEX pretraining to cut simulation labels by 96.8%; [arXiv:2612.35488](/en/notes/eda-analog-layout-papers-2025-2026/#beat-commercial) shows an agent writing a C++ tool from scratch in 8 hours that beats commercial digital flows | **Academia explores the frontier**: because analog has deep hidden physics, the near term is still mainly about "driving existing engines" rather than rewriting from scratch |

---

## Part 5: Ranking of Urgent Needs and Possible Methods (Core Analysis)
{: #part-5}

Combining startup funding directions, where the big three are putting resources, in-house topics at chip companies and academic bottlenecks, we rank the eight most urgent areas of Agentic EDA at the end of 2026 by "**severity of pain × commercial pull × technical tractability**" as follows:

### Overall Ranking of Urgent Needs
{: #urgency-table}

| Rank | Urgent area / application | Why it is urgent (industry + academic evidence) | Core possible methods |
| --- | --- | --- | --- |
| **1** | **Analog/AMS physical layout and closed sizing–layout loops** | The least automated labor sink; TSMC ADK names up to 6× leverage, Samsung HBM4 cut cycles by 50%, Astrus specializes in it and raised $12M, Synopsys set up a separate AMS AgentEngineer | Intent DSL + deterministic compiler ([TSUMIKI](/en/notes/eda-analog-layout-papers-2025-2026/#tsumiki)) + composable primitives ([LAMP](/en/notes/eda-analog-layout-papers-2025-2026/#lamp)) + hierarchical closed-loop search ([CASCoDe](/en/notes/eda-analog-layout-papers-2025-2026/#cascode)) + PEX surrogate models ([L2P](/en/notes/eda-analog-layout-papers-2025-2026/#l2p)) |
| **2** | **Verification, testbench setup and failure root-cause analysis (RCA)** | Takes more than half of chip development labor, with the fastest ROI; ChipAgents (Andes / eMemory), Bronco (15-minute RCA), Synopsys (50×) and Cadence ChipStack all target it | Specification knowledge ontology extraction + task-graph orchestration (NVIDIA Marco) + AST waveform / coverage tools + Slurm/LSF parallel regression agents |
| **3** | **Interpreting, coding and automatically fixing advanced-node DRC/LVS rules** | Rule explosion at 2nm/3nm repeatedly stalls tape-out; NVIDIA DRC-Coder cut weeks to 4 minutes, and TSMC worked with Cadence/Siemens to validate automated N2 repair | Structured process knowledge layer (ADK) + bounded repair operators + planner/editor layering ([Who Plans, Who Edits?](/en/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits)) + graded location feedback ([AMS-LayoutBench](/en/notes/eda-analog-layout-papers-2025-2026/#ams-layoutbench)) |
| **4** | **Cross-node migration (PDK / IP node migration)** | Analog IP is almost redrawn for every new node, with very high rework cost; Synopsys AMS AgentEngineer lists it as a core capability | Process-agnostic intent IR + decoupled rule compiler ([TSUMIKI](/en/notes/eda-analog-layout-papers-2025-2026/#tsumiki)) + row-based quantized primitives ([Row-Based](/en/notes/eda-analog-layout-papers-2025-2026/#row-based)) + ADK rule mapping |
| **5** | **On-premises deployment behind the firewall and data scarcity** | PDKs and chip designs are top secret and cannot go to public clouds; and labeled analog data is extremely scarce | Local 20B–70B open-weight models (Nemotron, etc.) + dual-sandbox isolation + deterministic PEX synthetic pretraining ([L2P](/en/notes/eda-analog-layout-papers-2025-2026/#l2p)) + high-abstraction tool interfaces |
| **6** | **Timing closure and multi-corner (MCMM) physical debugging** | Timing paths in advanced digital and high-speed interfaces are extremely complex; NVIDIA Marco 60× speedup, path debugging 86% vs 0% | Static timing debug task graphs + incremental STA tool calls + cross-stage joint placement/routing optimization ([arXiv:2612.35488](/en/notes/eda-analog-layout-papers-2025-2026/#beat-commercial)) |
| **7** | **Deep physics and reliability signoff beyond DRC/LVS** | The biggest trust gap of 2026: 94.5% of agent layouts that pass DRC/LVS still lose to experts ([BeyondDRC](/en/notes/eda-analog-layout-papers-2025-2026/#beyonddrc)), and thermal / EM / mismatch issues grow more fatal in 3D-IC | Hard-coding expert guidelines into compiler default rules + multi-physics surrogate models ([EMaper](/en/notes/eda-analog-layout-papers-2025-2026/#emaper)) + bringing PVT / Monte Carlo stress tests into the feedback loop |
| **8** | **Spec-to-RTL and front-end architecture exploration** | Shortens the cycle from early specification to prototype; Cadence ChipStack, Synopsys L4/L5 and Cognichip ACI are pushing hard | Automatic specification ambiguity checks + dual closed loops of formal verification / simulation + early architecture-level PPA estimation |

### Deep Dive into Key Areas (Focusing on Analog Layout and Physical Verification)
{: #urgency-deep-dive}

1. **Why does "analog/AMS layout + closed sizing–layout loops" rank first?**
   Digital flows have been automated for decades, so the value of agents is "making automation even faster". Analog layout, however, still relies heavily on senior engineers drawing by hand, and front-end schematic sizing is disconnected from back-end parasitic extraction (PEX), so every layout change means rerunning simulation, with weeks of back-and-forth. Samsung's 50% cycle reduction on HBM4 and TSMC ADK's 6× analog efficiency target show that **once "parasitics awareness + DRC prediction + intent-level layout synthesis" are connected into a closed loop, the return on investment is the highest in the whole flow**. On methods, the evidence clearly points to **not letting the LLM emit raw coordinates**, but combining an "intent DSL + deterministic compiler" ([TSUMIKI](/en/notes/eda-analog-layout-papers-2025-2026/#tsumiki)), "composable placement/routing algorithm primitives" ([LAMP](/en/notes/eda-analog-layout-papers-2025-2026/#lamp), [APPlace](/en/notes/eda-analog-layout-papers-2025-2026/#applace), [CleanRoute](/en/notes/eda-analog-layout-papers-2025-2026/#cleanroute)) and "PEX physics surrogate models" ([L2P](/en/notes/eda-analog-layout-papers-2025-2026/#l2p)).
2. **Why are "automated DRC/LVS repair and cross-node migration" the easiest entry points to monetize first?**
   Compared with generating an entire analog chip from scratch, **"repairing an existing layout to zero DRC/LVS" and "moving analog IP from an old process to a new one"** have very clear reference inputs and objective acceptance criteria. NVIDIA's DRC-Coder and the Siemens + TSMC Calibre custom IC DRC agent have both shown that this segment can deliver results quickly; combined with the planner/editor division of labor in [Who Plans, Who Edits?](/en/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits), inference cost can be kept within a commercially viable range.
3. **Why are "deployment behind the firewall" and "physical reliability beyond DRC" the dividing lines between success and failure?**
   Any analog layout agent that can only call public cloud APIs will never enter the data centers of TSMC advanced-node customers. And if it treats DRC/LVS as the finish line, it falls into the 94.5% trap revealed by [BeyondDRC](/en/notes/eda-analog-layout-papers-2025-2026/#beyonddrc): the layout looks clean, but production fails because of WPE, mismatch, EM or thermal gradients. This is also why MiniMax's Analog Design Bench chooses to run more than 2,000 PVT and Monte Carlo checks on a single problem.

---

## Part 6: Harness Architecture and Opportunities for a Built-in Agent in an Analog Layout EDA Product
{: #part-6}

For engineering teams **building an AI agent inside analog circuit layout EDA software**, the industry and academic consensus in 2026 is very clear: **models themselves will soon be commoditized; the real moat is "an agent harness tightly coupled to deterministic analog engines".** Below are five core architecture layers and the three most valuable product opportunities:

### 1. Five Core Design Principles for an Analog Layout EDA Agent Harness
{: #harness-principles}

1. **Tool interface layer (MCP + high-level intent primitives, no raw coordinates)**:
   Align with the **MCP (Model Context Protocol) and Agent Skills** interfaces adopted by Siemens Fuse and Keysight ADS 2027, so internal and external models can be plugged in; but tool granularity must be **process-agnostic layout-intent primitives** (symmetry groups, common-centroid arrays, guard rings, differential-pair routing, bounded DRC repair operators), with the product's existing deterministic geometry engine responsible for low-level legality (echoing [TSUMIKI](/en/notes/eda-analog-layout-papers-2025-2026/#tsumiki) and [LAMP](/en/notes/eda-analog-layout-papers-2025-2026/#lamp)).
2. **Verification and graded feedback loop (golden signoff + graded feedback)**:
   Make DRC, LVS, PEX and key electrical checks (mismatch, IR drop, EM) an independent judge that the agent cannot bypass, and **always translate binary PASS/FAIL into structured, graded location and physical feedback** (for example, the exact net/coordinates of each violation, connectivity gaps, mismatch sensitivity ranking; see [AMS-LayoutBench](/en/notes/eda-analog-layout-papers-2025-2026/#ams-layoutbench)). Without continuous feedback, a long-horizon agent burns through tokens in a loop of fixing one thing and breaking another.
3. **Context and process knowledge layer (built-in ADK-style rules and hard guidelines)**:
   Do not rely on feeding large layout screenshots to a VLM ([BeyondDRC](/en/notes/eda-analog-layout-papers-2025-2026/#beyonddrc) has shown this works less well than expected). Following the context intelligence of TSMC ADK and Synopsys Autopilot, encode PDK rule summaries, via redundancy, WPE/LDE keep-out distances and historical best practices as **concise rules and compiler default constraints**, so the agent plans within the right physical guardrails.
4. **On-premises sandbox and cluster scheduling (on-prem first)**:
   Assume from day one that customers sit behind the foundry firewall: support local open-weight models (20B–70B class), support the enterprise's existing **Slurm / LSF compute scheduling** (as Bronco does) to run multiple layout candidates and simulations in parallel, and use isolated sandboxes to prevent the agent from tampering with the test environment or leaking the PDK.
5. **Domain evaluation and tiered cost control (domain eval + planner/editor)**:
   Never select models by software engineering leaderboards (MiniMax showed models with the same score can differ by nearly 30 percentage points on analog tasks). Build an internal regression evaluation set covering **DRC/LVS + PEX + PVT/Monte Carlo mismatch**, and enforce at the execution layer a division of labor where "a strong model does hierarchical planning (planner) + a lightweight model or deterministic operators do local fixes (editor)" ([Who Plans, Who Edits?](/en/notes/eda-analog-layout-papers-2025-2026/#who-plans-who-edits)).

### 2. The Three Most Valuable Product Opportunities for Analog Layout EDA Teams
{: #product-opportunities}

- **Opportunity 1: A "PDK cross-node migration + intent recompilation" agent**: Reverse-extract topology and symmetry intent from a customer's existing layout on a mature node, automatically recompile it against the new node's PDK/ADK rules, and repair it to zero DRC/LVS. This is the workflow customers feel most painfully, has the clearest acceptance criteria, and can directly lock in customer stickiness.
- **Opportunity 2: A "DRC/LVS + hidden physical risk joint repair" copilot that grows into an autonomous agent**: Instead of only reporting violation coordinates, integrate DRC/LVS repair with **WPE, EM, IR-drop and symmetry mismatch warnings** in the same repair loop. When the agent fixes a metal spacing violation, it simultaneously checks whether differential-pair symmetry or via redundancy has been broken, directly addressing the industry's biggest worry: "DRC passes, but production fails".
- **Opportunity 3: A "parasitics-aware fast sizing–layout closed loop"**: Embed a lightweight PEX physics surrogate model (drawing on [L2P](/en/notes/eda-analog-layout-papers-2025-2026/#l2p)) and a simulator MCP interface in the layout software, so that before the full layout is drawn, the agent can jointly explore multiple candidate placements and transistor sizes within about ten minutes, compressing weeks of traditional cross-team back-and-forth into an automatic closed loop in a single interface.

---

## References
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
11. Astrus official website. <https://www.astrus.ai/>
12. *ChipAgents funding, news & analysis*, Sacra. <https://sacra.com/c/chipagents/>
13. *Agents Take the Grind, Engineers Keep the Judgment: Pavan Sayana of ChipAgents*, EEHerald. <https://www.eeherald.com/section/future-watch/p1797327514362nwn2-agents-take-the-grind-engineers-keep-the>
14. 《ChipAgents運用AWS擴大部署AI晶片設計平台 協助台灣IC設計業加速產品量產》，台灣產經新聞網，2026-12-21。<https://news.taiwannet.com.tw/news/232898/chipagents%E9%81%8B%E7%94%A8aws%E6%93%B4%E5%A4%A7%E9%83%A8%E7%BD%B2ai%E6%99%B6%E7%89%87%E8%A8%AD%E8%A8%88%E5%B9%B3%E5%8F%B0-%E5%8D%94%E5%8A%A9%E5%8F%B0%E7%81%A3ic%E8%A8%AD%E8%A8%88%E6%A5%AD%E5%8A%A0%E9%80%9F%E7%94%A2%E5%93%81%E9%87%8F%E7%94%A2.html>
15. Charlotte Trueman, *Ricursive Intelligence raises $300m against $4bn valuation for AI chip design platform*, Data Center Dynamics, 2026-01-27. <https://www.datacenterdynamics.com/en/news/ricursive-intelligence-raises-300m-against-4bn-valuation-for-ai-chip-design-platform/>
16. *TechCrunch Disrupt 2026: Ricursive Intelligence’s Anna Goldie and Azalia Mirhoseini*, TechCrunch, 2026-09-25. <https://techcrunch.com/2026/09/25/techcrunch-disrupt-2026-ricursive-intelligences-anna-goldie-and-azalia-mirhoseini-on-when-ai-starts-designing-its-own-hardware/>
17. *Seligman Ventures Leads Cognichip's $60M Series A to Back Physics-Informed AI for Chip Design*, Cognichip News, 2026-04-01. <https://cognichip.ai/news/seligman-ventures-leads-cognichips-60m-series-a-to-back-physics-informed-ai-for-chip-design-intel-ceo-lip-bu-tan-and-seligman-ventures-umesh-padval-join-the-board>
18. Tim Fernholz, *Cognichip wants AI to design the chips that power AI, and just raised $60M to try*, TechCrunch, 2026-04-01. <https://techcrunch.com/2026/04/01/cognichip-wants-ai-to-design-the-chips-that-power-ai-and-just-raised-60m-to-try/>
19. Silimate — Y Combinator Company Profile. <https://www.ycombinator.com/companies/silimate>
20. Bronco AI official website. <https://bronco.ai/>
21. *Primis AI Becomes ChipNexus and Launches NEX for Agentic Chip-Design Automation*, Business Wire / StreetInsider, 2026-07-23. <https://www.streetinsider.com/Business+Wire/Primis+AI+Becomes+ChipNexus+and+Launches+NEX+for+Agentic+Chip-Design+Automation/26805509.html>
22. Motivo Solutions official website. <https://motivo.ai/solutions>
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
