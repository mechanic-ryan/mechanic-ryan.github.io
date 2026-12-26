---
title: "Reading Notes: Agentic EDA and Analog Layout Papers (2025–2026)"
layout: default
parent: Notes
nav_order: 2
sidebar_toc: true
sidebar_toc_title: On this page
lang: en
---

# Reading Notes: Agentic EDA and Analog Layout Papers (2025–2026)
{: .no_toc }

Compiled: 2026-12-25 (Asia/Taipei) | Scope: academic papers from 2025–2026 (financial results and market commentary excluded)
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Introduction: Why Add the Analog Layout Literature
{: #intro}

In discussions and secondary write-ups of Agentic EDA, the 2025–2026 papers that get cited most often focus almost entirely on the **digital chip flow** (RTL generation, standard-cell placement and routing, timing signoff) or on device- and package-level simulation (TCAD, electromigration, thermal/electromagnetic surrogate models). They have almost no direct bearing on **analog/mixed-signal (AMS) layout software development**. Yet the second half of 2025 through the end of 2026 is precisely when analog layout automation and Agentic EDA took off. Classical analytical placement, routing and advanced-node row-based synthesis kept advancing, and a set of key papers appeared on **open-weight models that run behind the foundry firewall, intent DSLs paired with deterministic compilers, closed sizing–layout loops, cost-aware division of labor between planners and editors, and physical stress-test benchmarks that go beyond DRC/LVS**.

These notes have four parts:
1. **Part 1: Verification and close reading of commonly cited papers** (each paper was opened and checked against its reported numbers and conclusions, correcting misreadings in circulating claims).
2. **Part 2: Close reading of key 2025–2026 analog/mixed-signal layout papers** (14 core papers that those common citations do not cover).
3. **Part 3: Synthesis** (Which part of analog layout will AI reshape first? Which defenses remain hard to breach? What does this mean for EDA agent harnesses and RSI?)
4. **Part 4: Checking commonly cited claims** (compares circulating claims one by one with what the sources actually say, and explains where they diverge and why it matters).

---

## Part 1: Verification and Close Reading of Commonly Cited Papers
{: #part-1}

### 1. Agentic Electronic Design Automation: A Handoff Perspective
{: #handoff-survey}
- **Authors and venue**: Jiawei Liu, Peiyi Han, Yuntao Lu, Su Zheng, Fengyu Yan, Bei Yu (The Chinese University of Hong Kong) | arXiv:2606.19795 (v1 submitted 2026-06, revised as v2 in 2026-09)
- **Link**: <https://arxiv.org/abs/2606.19795>
- **Problem**: Research on LLM agents for EDA is growing fast but is highly fragmented. There is no unified taxonomy for analyzing what role agents actually play across multi-stage design flows, or where they get stuck.
- **Method**: Uses "primary input–primary output handoff objects (primary / supporting / intermediate handoff objects)" as the organizing axis. Based on where inputs come from and where outputs are consumed, systems are grouped into three classes: **intra-stage**, **inter-stage**, and **extra-stage (natural language to EDA artifacts)**. The literature review follows a two-round PRISMA-style search covering DAC, ICCAD, DATE, ASP-DAC, IEEE TCAD, TODAES and others.
- **Key results**: From 5,196 deduplicated conference/journal search records plus backward citation tracing, the authors identified **115 distinct Agentic EDA systems** (1 in 2023 → 25 in 2024 → 46 in 2025 → 43 in 2026 through the end of August; 2025–2026 accounts for 77.4%). Outputs have clearly spread beyond pure HDL generation (60% in 2024, down to 30% in 2026) into verification collateral (5 → 11) and layout (2 → 7). The paper argues that the real bottleneck is the **mutual consistency of handoff objects and metadata** across tool calls, such as primary artifacts, constraint files, process libraries and checkpoints, together with acceptance evidence on the consumer side.
- **Limitations**: The systems covered are still mostly digital front-end and digital physical design, with only a few analog/RF systems. As a survey, it proposes no unified empirical benchmark.
- **Implications for analog layout software development**: When agents are introduced into analog layout software, the most likely failure is not a single failed tool call but **objects drifting out of sync** (for example, the netlist has changed but the constraint file has not been updated, or the parasitic extraction version does not match). When designing an agent harness, each handoff should be defined as an explicit contract of "primary artifact + supporting constraints + acceptance evidence".

---

### 2. The Dawn of Agentic EDA: A Survey of Autonomous Digital Chip Design
{: #dawn-agentic-eda}
- **Authors and venue**: Zelin Zang, Yuhang Song, Aili Wang, Bingo Wing-Kuen Ling, Qi Sun, Zhen Lei, Fuji Yang, Cheng Zhuo, Jiebo Luo | arXiv:2512.23189 (v1 submitted 2025-12, revised as v2 in 2026-02)
- **Link**: <https://arxiv.org/abs/2512.23189>
- **Problem**: When moving from "AI-for-EDA as point prediction (L2)" to "Agentic EDA that autonomously orchestrates RTL-to-GDSII (L3)", how can probabilistic language models safely operate under zero-tolerance physical laws?
- **Method**: Defines Agentic EDA as "Constrained Neuro-Symbolic Optimization" and proposes a three-layer **Cognitive Stack**: Perception (aligning multimodal semantics), Cognition (planning under strict constraints) and Action (execution by deterministic tools). The front end is summarized as a dual-loop syntactic–semantic repair process; the back end is divided into algorithm-oriented solvers and orchestration agents that use executable code as their latent space.
- **Key results**: Clearly identifies the **Code-Reality Gap** and **Semantic Blindness** (syntactically correct output that violates Kirchhoff's laws or timing constraints). Notably, the paper does **not** use "using dice to guide a scalpel" to dismiss agents. It quotes this phrase from critics and then **rebuts** it, arguing for a **Neuro-Symbolic Handshake** in which the agent acts as a high-level look-ahead planner (Type II Planner) and zero-tolerance computation is handed back to deterministic engines.
- **Limitations**: Entirely focused on the digital chip design flow; it does not go into the continuous electrical metrics, nonlinear LDE and geometric matching of analog layout.
- **Implications for analog layout software development**: The "neuro-symbolic handshake" maps directly onto the right architecture for an analog layout agent: never let the LLM guess coordinates or draw polygons directly. Let it handle high-level topology and flow planning, and let deterministic geometry, routing and signoff engines enforce physical legality.

---

### 3. TcadGPT：A Generalizable Framework for Building Executable Domain-Specific LLMs under Data Scarcity
{: #tcadgpt}
- **Authors and venue**: Di Wang, Zhenhua Wu, Yu Liu, Kai Chang, Shaohua Wu | arXiv:2601.10128 (submitted 2026-01)
- **Link**: <https://arxiv.org/abs/2601.10128>
- **Problem**: In low-level physical simulation domains such as semiconductor TCAD, public corpora are extremely scarce (unlike the large amounts of Verilog on GitHub), and generated scripts must be strictly syntactically correct and compilable by the tool. General-purpose large models are therefore of little practical use.
- **Method**: Proposes a "schema-first" domain alignment framework: (1) generate large volumes of synthetic QA (1.5 million pairs) from expert manuals to inject foundational knowledge; (2) an **IR→DPO workflow** that converts verified tool input files into an interpretable intermediate representation (IR), augments the data through equivalence transformations, and builds preference pairs so that DPO directly optimizes instruction following and script executability; (3) a controlled evaluation of the marginal benefit of RAG.
- **Key results**: On the SDE executability test, TcadGPT reaches an **80.0% syntax pass rate** and **85.6% semantic accuracy**. On a 264-question domain QA test it far outperforms general-model baselines (GPT-4o 46.6%, DeepSeek V3 50.0%, DeepSeek R1 52.3%). The same method transfers to the open-source finite-element solver Elmer with consistent gains. The experiments also find that while RAG helps general-purpose models, it can **slightly degrade a model that has already been domain-aligned**.
- **Limitations**: Validation covers TCAD scripts and Elmer only; interactive layout tasks that need multi-step geometric feedback and long-horizon state management were not tested.
- **Implications for analog layout software development**: The proprietary Tcl/SKILL/Python APIs and PDK rules of commercial analog EDA tools are likewise "extremely scarce, zero-tolerance syntax" settings. If small local models are to be deployed on customer premises, **building IR→DPO preference data from verified scripts** is likely to be more effective than piling on RAG.

---

### 4. LLM Agents Can Beat Commercial EDA Tool from Scratch
{: #beat-commercial}
- **Authors and venue**: Ming Chen, Chengrui Gao, Rong-Xi Tan, Peng Xie, Ruo-Tong Chen, Xi Lin, Haoyuan Xu, Haopu Shang, Siyuan Xu, Mingxuan Yuan, Ke Xue, Chao Qian (12 authors in total) | arXiv:2612.35488 (submitted 2026-12-21)
- **Link**: <https://arxiv.org/abs/2612.35488>
- **Problem**: Most existing AI-for-EDA work only tunes parameters or writes scripts that call existing engines. If LLM agents write **an entire physical design tool in C++ from scratch**, without relying on existing EDA algorithm engines, can they beat OpenROAD and mainstream commercial tools?
- **Method**: A frontier model (GPT-6.3-Astra) writes a C++ physical design tool from scratch in a sandbox (covering placement, CTS, routing and timing ECO), and improves it recursively (RSI) **guided only by the PPA and verification results returned by an independent evaluator**. A shared codebase and an engineering skill playbook (scaffold) evolve across 5 public designs, then transfer to unseen designs and open-weight models.
- **Key results**: (1) Across 7 RISC-V designs × 45nm/7nm (14 cases in total), the self-written tool beats both OpenROAD and the commercial baseline on all 5 PPA metrics with zero DRC/DRV violations, and closes setup timing in **12/14** cases (commercial flow: 10/14). (2) A single cross-stage codebase enables joint placement + routing optimization. (3) On unseen designs, the shared scaffold delivers a **1.81× speedup** and beats the commercial baseline in every case, and all 5 open-weight models can take over and produce DRC-clean layouts. (4) In 8 hours it produced a post-placement timing optimizer that beat the human champions on all 12 **ISPD 2026** benchmarks; all 8 face-to-face 3D layouts passed verification, with single-die area reduced by about **40%** (5 of them matched or beat the 2D commercial baseline on timing, power and wirelength).
- **Limitations**: The most important detail is that **the independent evaluator still has to call commercial EDA tools** for signoff verification (DRC/DRV/CEC/STA, etc.) and PPA scoring. The experiments are also entirely confined to digital standard-cell flows and do not touch analog circuits.
- **Implications for analog layout software development**: For EDA software engineers, the most direct warning and lesson is that **the middle-layer implementation algorithms (placement, routing, ECO) can already be evolved autonomously by agents through RSI plus verifiable feedback**. The real moat is shifting toward "fast, accurate, independent signoff/physical evaluators" and "high-level domain skill playbooks".

---

### 5. Checking Three References on Physical Surrogate Models and PINNs
{: #surrogates}
Common write-ups often lump the following three different sources together. Opening each one shows that they differ substantially in nature.

#### 5a. IEEE ECTC 2026 Special Session: AI-Enabled EDA for Multi-Physics Advanced Packaging
{: #ectc-2026}
- **Source**: Compilation of slides from the EPS/CEDA Special Session chaired by Ian O'Connor (Ecole Centrale de Lyon) and Jose Schutt-Aine (UIUC) (2026-05-26 to 29, Orlando)
- **Link**: <https://ectc.net/wp-content/uploads/2026/08/ECTC_2026_Special_Session_AI-Enabled_EDA.pdf>
- **Problem**: Heterogeneous integration, 3DIC and co-packaged optics (CPO) face severe computational bottlenecks in multi-physics numerical simulation (thermal, mechanical, signal integrity, electromagnetic).
- **Method**: Collects leading academic and industrial explorations of surrogate models built automatically with neural operators, PINNs and LLM assistance.
- **Key results**: The slides explicitly mention replacing time-consuming Lumerical HEAT sweeps with a **neural-operator thermal surrogate model** in CPO thermal simulation, and pursuing differentiable co-optimization of optical component placement and heater geometry. But the slides also state plainly that AI/ML surrogate models are "**very fast but potentially very imprecise**" and must be combined with reduced-order models (ROM) and active learning to establish credibility.
- **Limitations**: This is a compilation of conference special-session slides, not a single peer-reviewed paper, and it lacks full ablation studies and error-distribution data.
- **Implications for analog layout software development**: In the analog layout iteration loop, neural surrogate models work well as a "**fast early-stage filter**", but they must never replace final physical extraction and signoff simulation.

#### 5b. EMaper：Cross-level Electromigration Aware Placement and Routing EDA Workflow (DATE 2026)
{: #emaper}
- **Authors and venue**: Chenglin Ye, Yuze Lu, Yizhan Liu, Ligong Zhang, Jinghan Xu, Fei Liu | IEEE Xplore (2026)
- **Link**: <https://ieeexplore.ieee.org/document/11539479/>
- **Problem**: **Electromigration (EM)** reliability of interconnects is worsening at advanced nodes. The traditional Black equation applies only to a single wire segment and relies too heavily on geometric fitting, and passive "analyze after layout, then fix" verification struggles to meet strict mission-lifetime targets.
- **Method**: Proposes EMaper, a cross-level EM-aware optimization framework that combines a **physics-informed compact EM model with a thermal simulator**, pulling EM hotspot prediction and mitigation forward into the placement and routing stages.
- **Key results**: Can proactively predict and mitigate interconnect EM hotspots early in physical design, changing the traditional passive signoff-and-repair flow.
- **Limitations**: A common claim misreads EM as electromagnetic and places the paper in the context of Maxwell-equation or silicon-photonics surrogate models, which misattributes it entirely. The paper actually focuses on **interconnect electromigration and thermal coupling**.
- **Implications for analog layout software development**: High-current analog paths (power buses, driver stages, current mirrors) are highly sensitive to EM and thermal effects. Moving lightweight physics-informed EM/thermal models into the router itself, rather than reporting errors only after layout, is closely aligned with where analog layout software is heading.

#### 5c. Physics-Informed Neural Networks for High-Fidelity Electromagnetic Field Approximation in VLSI and RF EDA Applications
{: #pinn-vlsi-rf}
- **Authors and venue**: Haijian Zhang (Southeast University) | *Journal of Computing and Electronic Information Management (JCEIM)* (2025-09-29)
- **Link**: <https://jceim.org/index.php/ojs/article/view/100>
- **Problem**: Traditional full-wave electromagnetic field solvers are too slow inside VLSI interconnect and RF passive design loops.
- **Method**: Embeds Maxwell's equations in the PINN loss function to approximate substrate coupling, crosstalk and frequency-dependent loss from DC to 300 GHz.
- **Key results**: Claims a **45–150× speedup** over the traditional method of moments, with a mean absolute error below **3.8%**.
- **Limitations**: Published in a non-mainstream open-access journal (JCEIM) and written by a single author, without public benchmarks at the level of top EDA venues (DAC/ICCAD/TCAD) or independent reproduction. Cite with caution.
- **Implications for analog layout software development**: Parasitics and electromagnetic coupling in RF/analog interconnects are indeed a potential landing spot for surrogate models, but before adopting them in commercial tools, their worst-case error on **out-of-distribution geometries** must be checked, not just the average error.

---

## Part 2: Close Reading of Key 2025–2026 Analog/Mixed-Signal Layout Papers (14 Added)
{: #part-2}

The 14 papers below were all published in 2025–2026 and are key analog/AMS layout works not covered by the common citations above. They are organized in four layers: **core algorithms → physical modeling → agent/harness architecture → evaluation and stress testing**.

### Topic A: Analog Placement, Routing and Advanced-Node Rules
{: #topic-a}

#### 6. APPlace：Co-Optimizing Device Locations and Access Points for Routing-Aware Analog Placement
{: #applace}
- **Authors and venue**: Bingyang Liu, Xiaohan Gao, Souradip Poddar, David Z. Pan (UT Austin) | arXiv:2610.39515 (submitted 2026-10; **accepted to ASP-DAC 2027**)
- **Link**: <https://arxiv.org/abs/2610.39515>
- **Problem**: Existing analytical analog placers mostly estimate wirelength from "device center points" and leave the choice of pin access points (APs) to the routing stage. But analog device pins are often extended metal strips, and the best AP depends on the relative positions of the connected neighboring devices, so the placement objective drifts away from the actual routing result.
- **Method**: **Jointly optimizes device coordinates and the access point (AP) selection of each pin** during global placement, then uses a structure-preserving legalization stage to keep the geometric topology established by global placement.
- **Key results**: On 4 real analog circuit benchmarks, achieves better overall post-layout electrical performance than representative baselines at similar area. Ablation shows that removing AP co-optimization degrades **CMRR by up to 13 dB** on the OTA benchmark and increases comparator delay by **23%**.
- **Limitations**: Only 4 benchmarks, and it remains a local optimization within the placement stage; device sizing and routing topology are not part of a bidirectional closed loop.
- **Implications for analog layout software development**: A highly valuable modeling improvement for anyone writing a classical analytical analog placer: **treat a pin as a "movable extended metal segment" rather than a single centroid**, which pays off immediately on mismatch-sensitive metrics such as OTA CMRR.

---

#### 7. CleanRoute：Reconciling DRC Compliance, Post-Layout Performance, and Routing Efficiency in Analog Routing
{: #cleanroute}
- **Authors and venue**: Bingyang Liu, Ziming Wei, Xiaohan Gao, Yang Hsu, David Z. Pan | arXiv:2611.20047 (submitted 2026-11)
- **Link**: <https://arxiv.org/abs/2611.20047>
- **Problem**: Automatic analog routing has long been stuck in a three-way trade-off: insufficient DRC coverage (especially rules at metal junctions), inability to suppress topological asymmetry and IR-drop mismatch beyond geometric symmetry, and exploding runtime from uniformly refined grids.
- **Method**: Proposes three key techniques: (1) **Hierarchical Rule Enforcement**, which assigns each type of DRC check and fix to the stage where the required geometry has taken shape; (2) an **IR-drop-isolating power tree** that builds the power delivery topology from current-mirror relationships and device currents, suppressing electrical mismatch that geometric matching cannot remove; (3) a **Flush-line grid** that adds grid lines on a coarse grid only at device metal edges, avoiding global refinement.
- **Key results**: On 10 OTA benchmarks in a **commercial 40nm process**, CleanRoute **produced usable layouts with zero DRC violations that passed LVS in every case**, preserved electrical performance best, and had a median routing time of only **8.82 seconds**. None of the baselines produced a single zero-DRC layout.
- **Limitations**: Validated mainly on OTAs in a 40nm planar process; stricter multi-patterning/FinFET advanced nodes and high-frequency RF structures are not yet covered.
- **Implications for analog layout software development**: CleanRoute's "non-uniform Flush-line grid" and "power tree built from current-mirror topology" are well suited to being absorbed directly into commercial analog routers. It also shows **why analog routing cannot rely on geometric symmetry constraints alone and must take in electrical current information**.

---

#### 8. Row-Based Layout Synthesis for Analog Circuits Using Height-Quantized Primitives
{: #row-based}
- **Authors and venue**: Endalk Y. Gebru, Ramprasath S., Ramesh Harjani, Sachin S. Sapatnekar (University of Minnesota) | arXiv:2606.21767 (submitted 2026-06)
- **Link**: <https://arxiv.org/abs/2606.21767>
- **Problem**: At advanced nodes such as FinFET, strict design rules and strong layout-dependent effects (LDE) tightly couple physical layout and electrical performance. Traditional free-form custom layout is hard to automate and prone to a "severe schematic-to-post-layout gap".
- **Method**: Proposes a **height-quantized row-based layout synthesis flow** that optimizes the row height fabric according to circuit specifications and layout constraints, and maps analog building blocks onto regular rows of quantized height, balancing structural regularity with LDE consistency.
- **Key results**: Across several test circuits, achieves post-layout performance comparable to less constrained custom baselines, while **reducing the schematic-to-post-layout performance gap by up to 68.5%**, with smaller area in most cases (up to **24.1%** reduction).
- **Limitations**: Enforcing quantized heights has limits for some highly irregular passives (large inductors, large capacitor arrays) or special high-voltage devices.
- **Implications for analog layout software development**: Making analog layout "semi-digital" or row- and grid-based at advanced nodes is not just about easier placement; it directly helps close LDE and pre-/post-layout gaps. It is also an important physical foundation for building an **AI-friendly, structured layout action space**.

---

#### 9. Breaking Symmetry：Unconventional Placement of Analog Circuits using Multi-Level Multi-Agent RL
{: #breaking-symmetry}
- **Authors and venue**: Supriyo Maji, Linran Zhao, Souradip Poddar, David Z. Pan | arXiv:2503.22958 (submitted 2025-03; **DAC 2025 Late Breaking Results**)
- **Link**: <https://arxiv.org/abs/2503.22958>
- **Problem**: Traditional analog layout relies heavily on "strict geometric symmetry" to cancel LDE variation. But because LDE at advanced nodes is highly nonlinear, forcing geometric symmetry sometimes restricts the solution space and fails to achieve the best variation suppression.
- **Method**: Proposes a goal-driven **Multi-Level Multi-Agent Q-learning (Multi-Level MARL)** framework that explores unconventional placement spaces beyond traditional hard symmetry constraints, and compares it with a non-ML method based on simulated annealing (SA).
- **Key results**: Claims to be the first to introduce multi-agent reinforcement learning into analog layout automation, outperforming existing layout methods on variation robustness.
- **Limitations**: A 2-page DAC 2025 LBR short paper with limited circuit sizes and process coverage. Breaking geometric symmetry can also raise explainability and review concerns among senior analog designers in practice.
- **Implications for analog layout software development**: A reminder that constraint engines should not encode every symmetry/common-centroid constraint as an unrelaxable hard wall. Keep a **physics-goal-driven soft-constraint/weight space** so the optimizer retains room to explore under nonlinear LDE.

---

#### 10. Advancing Routing-Awareness in Analog ICs Floorplanning
{: #routing-aware-floorplan}
- **Authors and venue**: Davide Basso, Luca Bortolussi, Mirjana Videnovic-Misic, Husni Habal (University of Trieste, Infineon Technologies) | arXiv:2510.15387 (submitted 2025-10)
- **Link**: <https://arxiv.org/abs/2510.15387>
- **Problem**: ML-based analog layout has long struggled to reach industry. A major pain point is the strong dependence between floorplanning and routing: academic models often produce floorplans that look compact but cannot actually be routed.
- **Method**: Combines **reinforcement learning (RL) with a relational graph convolutional network (R-GCN)** to build a routing-aware analog floorplanning engine. It raises grid resolution, incorporates exact pin information and dynamic routing-resource estimates, and uses a U-Net policy with an analog-compatible A* router to evaluate routability.
- **Key results**: In simulated placement and routing evaluations, reduces **dead space by 13.8%** and **wirelength by 40.6%** compared with the previous learning-based state of the art, and **improves routing success rate by 73.4%**.
- **Limitations**: Evaluation is mainly in a simulated grid with an analog-compatible A* routing environment; large-scale tape-out-level validation on a full commercial advanced-node PDK has not been done.
- **Implications for analog layout software development**: The practical signal from this Infineon academic–industry team is clear: **bringing exact pin locations and dynamic routing-resource estimates into the floorplanning stage** saves many wasted iterations compared with having the router fix things afterwards.

---

### Topic B: Physics-Informed Modeling and Data Efficiency
{: #topic-b}

#### 11. From Layout to Physics (L2P)：Physics-Grounded Modeling for Label-Efficient Analog Layout Automation
{: #l2p}
- **Authors and venue**: Minxing Chu, Xinting Jiang, Ruichen Qi, Junyi Luo, Quan Cheng, Mehdi Saligane | arXiv:2611.38565 (submitted 2026-11)
- **Link**: <https://arxiv.org/abs/2611.38565>
- **Problem**: Learning-based analog layout has long been hard to scale, fundamentally because forward learning of "netlist → layout → QoR" is inherently one-to-many (one netlist has countless legal layouts), and high-quality triplets with full post-layout QoR labels are extremely scarce and expensive.
- **Method**: Proposes the reverse, two-stage **L2P (Layout-to-Physics)** paradigm. For a fixed PDK and extraction setup, "layout → extracted implementation graph and parasitic distribution" is a **deterministic and unique** physical mapping. Stage one pretrains a "layout-to-physics" representation on large numbers of open-source layouts and extraction results; stage two needs only a very small number of golden testbench simulation labels to align physical quantities with circuit-level QoR metrics.
- **Key results**: Across 12 downstream QoR tasks, L2P **reduces the need for simulation labels by up to 96.8%** while matching or beating fully supervised forward-trained baselines, and supports transfer in both directions across different circuit sets and different PDKs.
- **Limitations**: Still depends on the parasitic information captured by the extractor (PEX). For higher-order LDE or thermal/reliability effects that the extractor model does not fully cover, representation power is limited by the underlying extraction engine.
- **Implications for analog layout software development**: For any team that wants to build ML predictors or surrogates into analog EDA software, L2P offers a very practical data flywheel: **stop waiting for scarce SPICE QoR labels; pretrain the physical representation on cheap, deterministic PEX extraction data first**.

---

### Topic C: LLM Agents, Harness Division of Labor and Closed Sizing–Layout Loops
{: #topic-c}

#### 12. TSUMIKI：Local Open-Weight LLMs for Analog IC Layout Behind the Foundry Firewall
{: #tsumiki}
- **Authors and venue**: Kentaro Yoshioka (Keio University) | arXiv:2612.03056 (submitted 2026-12)
- **Link**: <https://arxiv.org/abs/2612.03056>
- **Problem**: Foundry PDKs are highly confidential, so commercial analog layout cannot send designs to closed cloud models. But when a local 27B open-weight model writes scripts that draw mask polygons directly, its pass rate on 20 SKY130 circuits is **0/20**.
- **Method**: The core design is that **"the LLM never draws polygons directly"**. The model only writes short Python programs expressing "**layout intent**"; a **deterministic compiler and router** produce the GDS, and an independent verifier scores only that GDS for DRC, LVS, analog constraints and post-layout simulation. The team fine-tuned 9B/27B open-weight models (LoRA) on 3,428 verified SKY130 layouts and repair trajectories.
- **Key results**: Running a local 27B model on just two consumer GPUs, it solved **155/164** unseen leaf-cell modules within 4 verifier-guided rounds (66–76% in a single round), statistically indistinguishable from two closed frontier cloud models (157 and 154) and far ahead of non-LLM placers (54–55). On subsystems with 58–110 devices (flat synthesis solved at most 4/16 for any model), hierarchical composition with verified subcircuits recovered **12/16** locally (6/6 on an unseen holdout). Most striking is **cross-node migration with zero retraining**: by swapping only the compiler backend, the SKY130-trained model moves directly to confidential commercial **65nm planar CMOS (18/32 pass Calibre DRC+LVS+density; 28/32 pass LVS)** and **16nm FinFET (11/32 pass)**, all on premises.
- **Limitations**: The end-to-end full pass rate on commercial 16nm FinFET is currently 34% (11/32); the compiler backend and rule abstraction need strengthening for complex advanced-node rules.
- **Implications for analog layout software development**: **This is one of the most instructive papers of the year for analog EDA software and agent harness architecture.** It shows that "a process-agnostic layout-intent DSL + a process-specific deterministic compiler + an independent signoff verifier" not only solves the accuracy limits of open models and data confidentiality, but also lets AI capability **migrate across process nodes with zero retraining**.

---

#### 13. CASCoDe：A Closed-Loop Agentic Framework for Analog Sizing and Layout Co-Design
{: #cascode}
- **Authors and venue**: Ziming Wei, Bingyang Liu, David Z. Pan | arXiv:2611.11710 (submitted 2026-11)
- **Link**: <https://arxiv.org/abs/2611.11710>
- **Problem**: Expert analog layouts beat automatic tools by a wide margin on density and regularity because experts make a sequence of hierarchical discrete decisions (adjust sizing, set the floorplan topology, fine-tune locally, switch routing strategy) and go back to revise after seeing parasitics-extracted electrical results. Existing automatic flows mostly run one way within a fixed search space.
- **Method**: Formalizes expert decisions as a **hierarchical discrete action space** (size selection, structural floorplanning, local layout refinement, routing-attempt selection). An LLM agent writes circuit-specific floorplans and scripts and runs a **feedback-driven tree search** over the action space; a tool interface adaptation layer turns each step into actual GDS, checked by DRC, LVS and extracted-RC simulation.
- **Key results**: On 20 SKY130 amplifiers (covering single-, two- and three-stage topologies), CASCoDe is the only flow that **meets electrical specs and achieves zero DRC/LVS on every circuit**. Compared with conventional P&R using the same PCells, area is reduced by **59–85% (71% on average)**, and average device density rises from 0.39 to **0.74** (beating [APPlace](#applace), MAGICAL, ALIGN and ICPI). It takes only **11 minutes** of agent time on average to find layouts that lead on both area and legality.
- **Limitations**: Validated mainly on the SKY130 amplifier family; the scalability of the tree search to large mixed-signal systems or strict reliability constraints remains to be shown.
- **Implications for analog layout software development**: Demonstrates the power of **closed-loop sizing–layout co-design**. When designing an agent harness for design software, shaping the action space as "hierarchical discrete operations that match the expert's mental model + tree-search backtracking" gets closer to human-expert density than a simple linear bug-fixing loop.

---

#### 14. LAMP：LLM-Driven Analog Placement through Adaptive Tool Composition
{: #lamp}
- **Authors and venue**: Zecheng Xu, Guanhua Chen, Yumao Wu, Keren Zhu | arXiv:2610.39882 (submitted 2026-10)
- **Link**: <https://arxiv.org/abs/2610.39882>
- **Problem**: Different analog circuits have highly circuit-specific trade-offs among area, matching, routability and electrical performance, and a traditional fixed objective function and fixed placement flow rarely fit all of them.
- **Method**: Breaks placement tools into **composable components** (constraint management, placement and legalization, lightweight routability and electrical evaluation), and lets the LLM dynamically pick and assemble its own placement flow through **multimodal checkpoints** taken as the design evolves. The agent can also adjust the hierarchy dynamically (reopening modules, re-partitioning or regrouping devices), and an "experience skill" captures reusable design knowledge.
- **Key results**: On 2 SMIC 180nm circuits, reduces placement area and improves most measured post-layout electrical metrics.
- **Limitations**: A relatively short paper (5 pages), tested on only 2 circuits at 180nm; scale and generalization across topologies need broader validation.
- **Implications for analog layout software development**: For teams building agents into their products, LAMP's approach of "**decomposing traditional EDA algorithms into composable primitives + an experience skill library**" is an excellent software refactoring blueprint. Legacy C++ algorithms need not be scrapped and rewritten; they can be modularized and orchestrated dynamically by the agent.

---

#### 15. Who Plans, Who Edits? Verified, Cost-Aware Division of Labor for LLM-Driven Analog Layout Repair
{: #who-plans-who-edits}
- **Authors and venue**: Xilai Dai, Saeed Mohammadi | arXiv:2610.24234 (submitted 2026-10, revised 2026-11; submitted to IEEE TCAD)
- **Link**: <https://arxiv.org/abs/2610.24234>
- **Problem**: When signoff tools check every edit, LLM agents can indeed repair analog layout errors. But for real products, it is still unsettled **which model should plan, which should carry out edits, and how to control inference cost**.
- **Method**: Builds a tool-grounded repair agent: the model may only choose **bounded layout operators**, and after every edit the signoff tools rerun the task contract checks (a failing edit is never accepted). On top of this architecture, a Bayesian learning controller dynamically selects the model for each role and the escalation order starting from the first tool evaluation, updating its estimates after each attempt.
- **Key results**: Across 3 designs (a **production-grade high-voltage DAC**, a 5V oscillator and a SKY130 OTA) and 6 models from two vendors, 182 blind trials show that **the cheapest model almost always fails on its own (1/11), but its success rate jumps to 16/17 under the guidance of a flagship planner (p < 0.001)**. On 4 held-out tasks, the controller repaired 7/8 episodes (matching the OpenAI flagship model running alone), and on 3 of those tasks cut the cost per repair to **15–40%** of the flagship's. Across all 32 post-extraction DAC repairs, **INL differed from the human-guided LVS repair by no more than 0.005 LSB at every digital code**.
- **Limitations**: Total spend is slightly higher (8%) than running the flagship alone because escalation is triggered on the hardest tasks, which shows there is still room to optimize model routing.
- **Implications for analog layout software development**: **A highly practical guide to agent harness design.** "Bounded operators + a signoff contract at every step + a flagship planner paired with a lightweight editor" not only saves money, but directly shows that a demanding 0.005 LSB accuracy threshold can be held on a real production-grade analog circuit (HV DAC).

---

#### 16. LLMs for Analog Circuit Design Continuum (ACDC)
{: #acdc}
- **Authors and venue**: Yasaman Esfandiari, Jocelyn Rego, Austin Meyer, Jonathan Gallagher, Mia Levy | arXiv:2512.09199 (submitted 2025-12)
- **Link**: <https://arxiv.org/abs/2512.09199>
- **Problem**: Examines how stable and generalizable LLMs are across the full analog circuit design flow, which requires physical constraints and structured representations (an AI-assisted setting with humans still in the loop).
- **Method**: Systematically compares how different data representations affect model behavior, and compares smaller models (T5, GPT-2) with larger foundation models (Mistral-7B, GPT-oss-20B) under different training conditions.
- **Key results**: Reveals three core reliability challenges: **high sensitivity to data representation format, lack of stability in generated designs, and limited generalization to unseen circuit topologies**.
- **Limitations**: Focuses mainly on static generation analysis of earlier, small-to-medium models (up to 20B), without the latest multi-step verifier feedback loops or a tool compilation layer.
- **Implications for analog layout software development**: Confirms why we cannot expect plain text/netlist prompt engineering to produce analog designs reliably. **A unified, low-ambiguity structured data representation (schema / IR)** plus deterministic checks at the tool layer are the key to reducing model instability.

---

### Topic D: Benchmarks for Analog Layout Agents and Physical Stress Tests Beyond DRC
{: #topic-d}

#### 17. AnalogLayoutWorld：An Open Benchmark for Agentic Analog Layout Design
{: #analoglayoutworld}
- **Authors and venue**: NovaSilicon Team | arXiv:2611.16991 (submitted 2026-11)
- **Link**: <https://arxiv.org/abs/2611.16991>
- **Problem**: Coding agents have shown strong ability in software development, but there is no unified open-source end-to-end evaluation environment for long-horizon engineering tasks that are physically constrained and require geometric reasoning and multi-turn tool interaction, such as analog layout.
- **Method**: Releases the open-source agent benchmark **AnalogLayoutWorld**, with **40 expert-reviewed end-to-end tasks** (generating a complete layout from a fixed transistor-level netlist). It integrates the design environment, independent physical and post-layout electrical verification, and objective layout-quality metrics co-designed with analog experts, and systematically evaluates 13 model–harness configurations and the in-house agent system Novara.
- **Key results**: Across the 13 model–harness configurations, **91.1% of attempts produced a GDS file, but only 23.0% actually met the benchmark's acceptance criteria**. The analysis further finds that performance differences depend heavily on **test-time scaling** under a fixed budget: reasoning efficiency and the ability to use verification feedback effectively determine whether quality holds as tasks get harder.
- **Limitations**: Evaluation focuses on fixed netlists (no co-optimization of sizing) and currently uses mostly open-source PDK environments.
- **Implications for analog layout software development**: The gap between 91.1% producing a layout and 23.0% actually passing shows directly how far "can finish the flow" is from "usable in engineering". It also confirms how decisively **the way an agent harness compresses verification feedback into a high signal-to-noise signal** affects test-time scaling.

---

#### 18. AMS-LayoutBench：Graded Physical Verification and Mismatch-Aware Evaluation of LLM Agents
{: #ams-layoutbench}
- **Authors and venue**: Tianrun Gou, Qingyao Yang, Vincent Xu, Charles Chen, Kevin Li, Bei Yu, Ngai Wong, Elvis Zhang | arXiv:2612.24915 (submitted 2026-12)
- **Link**: <https://arxiv.org/abs/2612.24915>
- **Problem**: Traditional verification gives only a binary pass/fail result (fixing one broken connection while another remains earns nothing, so the agent cannot tell it is improving), and nominal post-layout simulation misses failures caused by **device mismatch**.
- **Method**: Proposes **AMS-LayoutBench**, a benchmark on 18 SKY130 analog/mixed-signal fixed netlists: (1) scores DRC compliance at the level of individual locations and grades connectivity on the extracted circuit graph; (2) runs paired simulations on layouts that pass physical verification, isolating **spatial gradient** effects independently under fixed local mismatch.
- **Key results**: In controlled tests on all 18 netlists, reconnecting one gate immediately raised the connectivity score in **98.6%** of cases (even while other breaks remained). Across 216 attempts by 4 agents, of the 77 layouts that passed without mismatch, **only 39 still passed under mismatch conditions**. Even with 3 attempts per circuit, every agent's number of solved circuits dropped by at least one third under mismatch testing.
- **Limitations**: The benchmark has 18 SKY130 circuits, a small-to-medium module-level evaluation.
- **Implications for analog layout software development**: A crucial lesson for designing the **reward/feedback interface** of an analog layout agent: **never hand the agent only the PASS/FAIL of DRC/LVS**. Provide "location-level DRC scores + graded connectivity scores on the extracted graph + mismatch/gradient sensitivity" so that search and RSI loops have a stable gradient to climb.

---

#### 19. BeyondDRC：Stress-Testing LLM Agents Against Human Experts in Analog IC Layout
{: #beyonddrc}
- **Authors and venue**: Xintian Li, Zhishuai Zhang, Lu Jie | arXiv:2612.35410 (submitted 2026-12-21)
- **Link**: <https://arxiv.org/abs/2612.35410>
- **Problem**: Almost all current LLM analog layout papers treat "passing DRC + LVS + PEX + nominal post-layout simulation" as the finish line for success. But in real tape-outs, layouts that pass these basic checks can still fail because of LDE and reliability defects.
- **Method**: Builds the open-source benchmark **BeyondDRC** with 30 SKY130A analog circuits, using **fully custom human-expert layouts that took 248 hours to create** as the reference under the same verifier. It proposes a strict Pareto win-rate metric, **Stress-Win%**, covering five deterministic first-order physical stress tests: **via redundancy, electromigration (EM), resistive substrate coupling, process gradients and well proximity effect (WPE)**.
- **Key results**: Across 270 runs by 9 LLM agents, frontier models pass basic verification at **86.7%–100%** (but all 6 non-frontier models failed completely on large circuits with more than 60 devices). Once the five hidden stress tests are applied, however, **94.5% of agent layouts that passed basic verification lose to the human expert on at least one stress test** (via redundancy is almost universally missing; even excluding vias, **45.9%** still lose on the other four physical effects), and human experts lead the strongest agent by **15.0 percentage points** on Stress-Win%. The intervention experiments matter even more: **visual screenshot feedback alone did not reduce the loss rate**; running physical stress solvers inside the loop was too slow and tended to induce local patches; instead, **concise layout guidelines** narrowed the gap substantially at zero solver cost.
- **Limitations**: The five stress tests use first-order deterministic physical models (implemented on SKY130A); real multi-physics effects at advanced FinFET nodes are more complex.
- **Implications for analog layout software development**: **This paper is a reality check for analog layout product positioning and agent harness design.** It shows that "passing DRC/LVS" will soon be commoditized by frontier models; the battleground that separates toys from industrial-grade tools is **via redundancy, EM, WPE, substrate coupling and process gradients**. For harness design, turning expert experience into "**concise hard guidelines / built-in compiler rules**" works far better than blindly adding VLM visual feedback or expensive solver loops.

---

## Part 3: Synthesis
{: #synthesis}

### 1. Which Part of the Analog Layout Flow Will AI Reshape First?
{: #synthesis-where}
Taken together, the 2025–2026 evidence shows a very clear order of impact, "**from the outside in, from discrete intent toward low-level geometry**":
1. **First to be reshaped: layout-intent orchestration, hierarchy planning and iterative DRC/LVS repair (already close to practical use).** [TSUMIKI](#tsumiki), [CASCoDe](#cascode) and [Who Plans, Who Edits?](#who-plans-who-edits) have shown that once the action space is packaged as a **layout-intent DSL or bounded layout operators**, and deterministic tools and signoff checks gate every step, LLM agents (even local 27B open-weight models) can already produce dense, DRC/LVS-clean layouts for leaf-cell modules and multi-stage amplifiers, and even hold 0.005 LSB INL on a production-grade high-voltage DAC.
2. **Next to be reshaped: closed sizing–layout loops and parasitics-aware early decisions.** Traditional software separates front-end sizing from back-end layout and relies on human engineers to pass files back and forth. [CASCoDe](#cascode) (hierarchical tree search) and [L2P](#l2p) (deterministic PEX pretraining that cuts simulation labels by 96.8%) are compressing this manual loop into an automatic closed loop of about ten minutes.
3. **Cracks are appearing, but no wholesale replacement yet: middle-layer placement and routing algorithms.** On the digital side, [arXiv:2612.35488](#beat-commercial) has shown that agents can use RSI to write C++ P&R tools from scratch that beat commercial flows. On the analog side, [APPlace](#applace) (AP co-optimization), [CleanRoute](#cleanroute) (Flush-line grid + IR-drop power tree) and [Row-Based](#row-based) synthesis are still highly refined domain algorithms. In the near term, agents that drive them through "**composable primitive orchestration**" of the [LAMP](#lamp) kind will land faster than rewriting them from scratch.

### 2. What Remains Hard and Defensible in the Short Term?
{: #synthesis-hard}
1. **Deep physics and reliability beyond DRC/LVS (LDE, WPE, mismatch, EM, substrate coupling)**: [AMS-LayoutBench](#ams-layoutbench) shows that adding mismatch testing immediately halves the agent pass rate, and [BeyondDRC](#beyonddrc) reveals that 94.5% of agent layouts that pass DRC/LVS lose to human experts on physical stress tests. These hidden physical effects are "invisible" in nominal simulation, and they are the deepest barrier held by senior analog designers and industrial-grade analog tools.
2. **Long-horizon consistency across large subsystems and advanced-node PDKs**: [BeyondDRC](#beyonddrc) shows non-frontier models failing completely on circuits with more than 60 devices. [TSUMIKI](#tsumiki) achieves zero-retraining migration to commercial 16nm FinFET through compiler abstraction, but its full pass rate is still only 34% (11/32). Hierarchical partitioning, consistency of handoff objects across levels ([2606.19795](#handoff-survey)) and compiling strict FinFET rules remain hard problems.
3. **Independent deterministic signoff evaluators (golden signoff)**: Whether it is the digital from-scratch tool of [2612.35488](#beat-commercial) or the analog [TSUMIKI](#tsumiki), [CASCoDe](#cascode) and [Who Plans, Who Edits?](#who-plans-who-edits), every successful agentic/RSI system **depends absolutely on an independent, accurate, deterministic signoff verifier that the agent cannot bypass**. The stronger agents become, the more valuable fast, high-fidelity verification and extraction engines are.

### 3. Concrete Lessons for Built-in Agents in EDA Software, Harness Design and RSI
{: #synthesis-harness}
For teams developing both analog layout software and a built-in product agent, these papers offer five architecture principles that can be applied directly:
1. **The abstraction layer sets the ceiling (intent DSL + deterministic compiler)**: Following [TSUMIKI](#tsumiki) and [Who Plans, Who Edits?](#who-plans-who-edits), never let the LLM manipulate low-level coordinates or polygons directly. Expose the analog layout software's capabilities as a **process-agnostic intent DSL, composable placement primitives ([LAMP](#lamp)) and bounded repair operators**, and let deterministic engines guarantee low-level geometric legality. Only then can you have both "usable with small local models" and "portable across PDKs".
2. **Turn binary PASS/FAIL into "graded physical feedback"**: Following [AMS-LayoutBench](#ams-layoutbench), have the harness layer translate DRC/LVS/PEX reports into **location-level violation scores, connectivity graph scores and mismatch/gradient sensitivity**. Without continuous or graded feedback, agent test-time scaling and tree search easily spin in place.
3. **Concise rules beat blind visual feedback**: The controlled experiments in [BeyondDRC](#beyonddrc) are counterintuitive but very valuable. Feeding screenshots to a VLM did not reduce physical stress-test losses; writing expert experience about via redundancy, EM, WPE and so on into **concise guidelines (or even built-in compiler default rules)** worked best, at zero solver cost.
4. **Planner/editor layering to control cost**: Following [Who Plans, Who Edits?](#who-plans-who-edits), use a strong reasoning model for high-level topology planning and escalation of anomalies (planner), hand explicit bounded-operator calls and local repairs to a cheap or local model (editor), and let the per-step signoff contract be the backstop.
5. **Start bounded RSI with "verifiable feedback + skill playbooks"**: [2612.35488](#beat-commercial) and [LAMP](#lamp) together point to a pragmatic RSI path. In analog layout software, the agent need not rewrite the C++ core from the start. It can first run "trial → graded verification → capture reusable skill playbooks / compiler rules" repeatedly on representative circuits in a sandbox, and only gradually open up automatic evolution of low-level heuristics once the verifier covers mismatch and LDE stress tests.

---

## Part 4: Checking Commonly Cited Claims
{: #claim-check}

In discussions and secondary write-ups of Agentic EDA, these papers are often paraphrased, for example "a certain survey says the bottleneck is the handoff" or "a certain paper uses some metaphor to describe the risk of AI". As claims are passed along, numbers, terms or tone sometimes change. This section takes several **common claims** back to the **original sources** one by one and explains **why the differences matter**. Each item links to its close-reading section earlier in these notes for easy cross-checking.

### 1. "Agentic Electronic Design Automation: A Handoff Perspective" ([close reading](#handoff-survey))
{: #check-handoff}
- **Common claim**: This survey from The Chinese University of Hong Kong (arXiv:2606.19795) reviewed 5,196 papers and identified 115 Agentic EDA systems; the share of HDL generation fell from 60% to 30%; and the biggest bottleneck in the field is "Handoff Validity".
- **What the source actually says**: The numbers are **all consistent with the source**: 5,196 deduplicated search records and 115 distinct systems; the number of systems grew from 1 in 2023 to 46 in 2025 and 43 by the end of August 2026; and the share with HDL as the primary output fell from 60% in 2024 to 30% in 2026. However, the source does **not** use "Handoff Validity" as a fixed term. It emphasizes that across tool calls, handoff objects and metadata must be **mutually consistent**, and that the receiving side needs acceptance evidence.
- **Why it matters**: The difference lies in how the problem is defined. "Validity" sounds like whether a single artifact has the right format; "consistency" points out that what actually tends to go wrong is **how artifacts fit together**, for example a netlist that has been updated while the constraint file is still the old version. When designing tool integrations or agent flows, checks should focus on the latter.

### 2. "The Dawn of Agentic EDA: A Survey of Autonomous Digital Chip Design" ([close reading](#dawn-agentic-eda))
{: #check-dawn}
- **Common claim**: This survey (arXiv:2512.23189) introduces the "Code-Reality Gap" and "Semantic Blindness", and uses "using dice to guide a scalpel" to describe the risk of letting probabilistic models handle zero-tolerance physical design.
- **What the source actually says**: These terms **all appear verbatim in the source**. But "using dice to guide a scalpel" is a **quoted view from critics**; the authors go on to say that this view misunderstands the role of agents, and propose the "Neuro-Symbolic Handshake": the agent handles high-level planning, and zero-tolerance computation is left to deterministic tools.
- **Why it matters**: If the metaphor is taken as the authors' conclusion, it reads as "LLMs are not fit for EDA". The source's position is actually the opposite: it explains **how to divide the work** so that agents can take part in design safely. This directly affects our judgment about which layer of the flow agents belong in.

### 3. TcadGPT ([close reading](#tcadgpt))
{: #check-tcadgpt}
- **Common claim**: In data-scarce domains such as TCAD, general-purpose models like GPT-4o and DeepSeek perform poorly; TcadGPT (arXiv:2601.10128) reaches 80% syntactic executability through a domain-specific pipeline.
- **What the source actually says**: **Consistent with the source**. TcadGPT reaches an 80.0% syntax pass rate and 85.6% semantic accuracy on the SDE executability test; on 264 domain questions, GPT-4o scores 46.6%, DeepSeek V3 50.0% and DeepSeek R1 52.3%.
- **Why it matters**: These numbers support an engineering judgment: the closer you get to low-level tool scripts, the more general-purpose models need domain alignment. But they measure whether scripts can execute, and cannot be extrapolated directly to layout tasks that need multi-step geometric feedback.

### 4. "LLM Agents Can Beat Commercial EDA Tool from Scratch" ([close reading](#beat-commercial))
{: #check-beat-commercial}
- **Common claim**: This paper (arXiv:2612.35488), released on December 21, 2026 and written by 12 authors, has LLM agents write a physical design tool in C++ from scratch; it closed setup timing in 12 of 14 cases, versus 10 for the commercial flow; single-die area shrank by about 40% in the face-to-face 3D tests; but evaluation still had to call commercial tools for signoff checks.
- **What the source actually says**: **All consistent with the source**, including the number of authors, the release date, 12/14 versus 10/14, the roughly 40% area reduction, and the independent evaluator using commercial EDA tools to verify each layout and evaluate PPA. One addition: the experiments target **digital standard-cell flows** and do not involve analog layout.
- **Why it matters**: This paper is often used to argue that "AI can already replace EDA tools", but the source also shows that **the signoff judge is still an existing tool**. When applying it to analog layout, remember the differences between digital and analog in constraints and physical effects.

### 5. Three References on Physical Surrogate Models and PINNs
{: #check-surrogates}

#### 5a. IEEE ECTC 2026 Special Session ([close reading](#ectc-2026))
{: #check-ectc-2026}
- **Common claim**: ECTC 2026 held a special session, "AI-Enabled EDA for Multi-Physics Advanced Packaging", showing that academia and the packaging community already use neural operators or PINNs to replace time-consuming numerical simulation.
- **What the source actually says**: The session and the official slides **do exist**, and they do mention replacing Lumerical HEAT sweeps with a neural-operator thermal surrogate model. But it is a **compilation of conference slides, not a single peer-reviewed paper**, and the slides themselves warn that AI/ML surrogate models are "very fast but potentially very imprecise".
- **Why it matters**: Citing slides as if they were a paper overstates how well the technology has been validated. The source's own reservations also remind us that surrogate models suit early screening and should not be used directly as a signoff basis.

#### 5b. EMaper, a DATE 2026 Paper ([close reading](#emaper))
{: #check-emaper}
- **Common claim**: EMaper is a DATE 2026 paper grouped under "physical surrogate models and PINNs" and discussed alongside AI surrogate models for electromagnetic fields, silicon photonics or thermal simulation.
- **What the source actually says**: The paper does exist, but its title is "Cross-level Electromigration Aware Placement and Routing EDA Workflow". Here **EM means electromigration**, not electromagnetic; the content brings a physics-informed compact EM model and a thermal simulator forward into placement and routing to predict and mitigate interconnect electromigration hotspots.
- **Why it matters**: The acronym is the same but the topic is different. Misreading it as an electromagnetic surrogate model misses its real value: **moving reliability (electromigration) checks earlier into the layout stage**, which is also relevant to high-current analog paths.

#### 5c. The September 2025 VLSI/RF PINN Paper ([close reading](#pinn-vlsi-rf))
{: #check-pinn-vlsi-rf}
- **Common claim**: A PINN paper from September 2025 approximates VLSI/RF electromagnetic fields with Maxwell's equations, showing that AI surrogate models are challenging traditional physics solvers.
- **What the source actually says**: The paper does exist. It is by Haijian Zhang of Southeast University, published on 2025-09-29 in the *Journal of Computing and Electronic Information Management* (JCEIM), and claims to be 45–150 times faster than the traditional method of moments with a mean absolute error below 3.8%. But it is a **single-author paper in a non-mainstream open-access journal**, lacking public benchmarks at the level of top EDA venues and independent reproduction.
- **Why it matters**: Citing sources without distinguishing how well they have been validated easily turns preliminary results into progress that is treated as widely confirmed.
