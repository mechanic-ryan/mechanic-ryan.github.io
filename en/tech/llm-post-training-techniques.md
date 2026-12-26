---
title: "LLM Post-Training Techniques (2026)"
layout: default
parent: Tech Docs
nav_order: 3
sidebar_toc: true
sidebar_toc_title: On this page
lang: en
---

# LLM Post-Training Techniques (2026)
{: .no_toc }

Compiled: 2026-12-26 (Asia/Taipei) ｜ Topics: SFT, LoRA, RLHF, DPO, RLVR, GRPO and agent RL, with analog layout as the running example
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Overview
{: #intro}

Post-training is the stage after pretraining in which a model learns specific capabilities and behaviors. Using **analog layout** as the running example, this article walks through SFT, LoRA, RLHF, DPO, RLVR, GRPO and multi-step agent RL, and adds the form of each loss, DPO variants, 2025 improvements to GRPO, reward models, data curation and evaluation.

The most important distinction for understanding these techniques is:

> SFT teaches a model what an expert would do. Preference optimization teaches it which alternative is better. Reinforcement learning teaches it which decisions lead to successful outcomes.

These techniques complement each other, and modern reasoning models usually combine them rather than picking only one ([DeepSeek-R1](https://arxiv.org/abs/2501.12948), [Qwen3](https://arxiv.org/abs/2505.09388)).

Related reading: [The Business Model of LLM Post-Training](/en/notes/llm-post-training-business-model/), [Reading Notes: Agentic EDA and Analog Layout Papers](/en/notes/eda-analog-layout-papers-2025-2026/), [Agentic EDA Industry Landscape and Urgent Needs](/en/notes/agentic-eda-industry-landscape-2026/).

## 1. Basic concepts
{: #basics}

- **Weights θ**: the model's numerical parameters, which determine the probability distribution over outputs.
- **Policy π<sub>θ</sub>(a\|s)**: the probability distribution over actions a that the model takes in state s. Post-training adjusts θ so that useful behavior becomes more likely.
- **Loss vs. reward**: a loss is what optimization reduces; a reward scores how good an outcome is, and RL algorithms turn rewards into weight updates.
- **Training time vs. inference time**: SKILL.md, RAG and tool calls change **what the model sees at inference**, not its weights. Post-training changes the weights. The two are complementary.
- **Alignment vs. domain adaptation**: alignment shapes behavior toward desired objectives; domain adaptation improves competence in a specialized field. Both can use SFT, preferences or RL, so they are not two mutually exclusive definitions of post-training.

This can be compared to training a junior analog layout engineer: reading principles (pretraining), imitating senior designers (SFT), comparing which placement is better (preference learning), trying layouts and reading verification results (RL), and building experience across circuits (agent RL).

## 2. SFT: supervised fine-tuning
{: #sft}

SFT is imitation learning. The model gets demonstrations of "input → expert output", for example circuit topology, device sizes and matching constraints as input, and a recommended placement pattern, explanation and tool-action sequence as output. The loss is the negative log-likelihood of the expert output:

`L_SFT = − Σ_t log P_θ(y_t | x, y_<t)`

The loss is usually computed only on the response (expert output) tokens; prompt (input) tokens are usually masked out.

**What SFT can do**: recognize common structures such as common-centroid, produce valid structured layout instructions, and reproduce demonstrated debugging sequences.
**Limitation**: it does not directly teach the model whether an unseen layout meets electrical requirements. A model can become good at imitating expert-looking layouts without being a good optimizer.

SFT is still a foundational step in building reasoning models. For example, the post-training pipeline of [Qwen3](https://arxiv.org/abs/2505.09388) includes a long chain-of-thought cold-start SFT stage, and [DeepSeekMath](https://arxiv.org/abs/2402.03300) instruction-tunes on math corpora before running GRPO.

## 3. LoRA and QLoRA: making fine-tuning affordable
{: #lora}

LoRA and QLoRA are **not** new learning objectives. They are ways of parameterizing the update to cut training cost.

- **LoRA** ([Hu et al., 2021](https://arxiv.org/abs/2106.09685)): freeze the original weight W and learn only a low-rank correction `W' = W + (α/r)·BA`, where the rank r of B and A is far smaller than the dimensions of W. α/r is a scaling factor.
- **QLoRA** ([Dettmers et al., 2023](https://arxiv.org/abs/2305.14314)): quantize the frozen base model to 4-bit (NF4), add double quantization and paged optimizers, and fine-tune a 65B model on a single 48GB GPU.
- LoRA can also be used for preference-optimization or RL updates, not only SFT.

In short: SFT decides what the model learns; LoRA decides which parameters are trained; QLoRA further reduces memory requirements.

## 4. RLHF, RLAIF and DPO: learning from preferences
{: #preference}

Sometimes several layouts are valid but differ in quality; for example, common-centroid matches better but routes less easily. Preference data is written **A ≻ B** (A is preferred to B).

### RLHF
{: #rlhf}

The classic pipeline ([InstructGPT](https://arxiv.org/abs/2203.02155)) has three steps:
1. SFT.
2. Collect human rankings of several responses and train a **reward model**, usually with the Bradley–Terry model: `L_RM = − log σ(r(x, y_w) − r(x, y_l))`.
3. Optimize the policy with PPO, with a KL penalty that keeps it from drifting too far from a reference model: `max E[r(x, y)] − β·KL(π_θ ‖ π_ref)`.

Note that human preference is not the same as objective physical correctness. An expert may prefer a symmetric-looking placement whose extracted electrical performance is worse. Preference data should complement engineering verification, not replace it.

### RLAIF
{: #rlaif}

AI judgments replace some human labels. [Constitutional AI](https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback) has a model produce comparisons according to a set of principles, trains a preference model, and then runs RL. For layout, AI feedback can help with annotation, but it should not independently certify DRC, LVS or electrical correctness.

### DPO
{: #dpo}

[DPO](https://arxiv.org/abs/2305.18290) shows that the KL-regularized RL objective above has a closed-form solution, so the policy can be optimized directly on preference pairs, without a separate reward model or PPO:

`L_DPO = − log σ( β·log[π_θ(y_w|x)/π_ref(y_w|x)] − β·log[π_θ(y_l|x)/π_ref(y_l|x)] )`

DPO fits cases where reliable preference pairs already exist. But it mainly learns from the distribution of existing comparisons and does not actively explore new physical solutions. See [Further reading](#dpo-variants) for variants.

## 5. RLVR: learning from verifiable outcomes
{: #rlvr}

In 2025–2026, reasoning models increasingly ask: "Can the environment tell whether the model actually solved the problem?" This is called **reinforcement learning with verifiable rewards (RLVR)**. [DeepSeek-R1](https://arxiv.org/abs/2501.12948) showed large reasoning gains from RL; the name "RLVR" was popularized by [Tülu 3](https://arxiv.org/abs/2411.15124).

A layout example (the scores are hypothetical, for illustration):

| Candidate | DRC | LVS | Electrical checks | Illustrative reward |
| :--- | :--- | :--- | :--- | :--- |
| A | Fail | Not reached | Not reached | 0.0 |
| B | Pass | Pass | Marginal | 0.6 |
| C | Pass | Pass | Good | 0.9 |

Unlike SFT, RLVR does not necessarily need the ideal solution in advance; the model can sample candidates, observe evaluations, and shift its policy toward successful decisions. Key point: **RLVR describes where the feedback comes from, not a particular algorithm.** PPO, GRPO and others can all use verifiable rewards.

## 6. GRPO: why compare several attempts
{: #grpo}

GRPO (Group Relative Policy Optimization) comes from [DeepSeekMath](https://arxiv.org/abs/2402.03300). For one problem, sample a group of G responses and use the reward standardized within the group as the advantage:

`A_i = (R_i − mean(R)) / std(R)`

The policy is then updated with a PPO-style clipped probability ratio, optionally with a KL penalty against a reference policy. Because the baseline comes from the other samples in the group, **no PPO value (critic) model is needed**, which saves a lot of memory.

Limitation: if every response in a group gets the same reward, every advantage is 0 and the group gives no learning signal. Training benefits from problems where outcomes differ and the consequences of different choices can be observed.

## 7. Agent RL: learning multi-step design decisions
{: #agent-rl}

Real analog layout is a chain of dependent decisions: group devices, place matched devices, set routing constraints, route, run DRC/LVS, inspect failures, revise, and evaluate extracted electrical behavior. A trajectory records the states, actions, observations and results along the way.

Research in 2026 increasingly uses executable environments and verified trajectories to train tool use. For example, [From Agent Skills to Executable Environments](https://aclanthology.org/2026.emnlp-main.305/) (EMNLP 2026) synthesizes executable environments from agent skills. Its first run produced 500 environments and about 12K verified multi-turn trajectories, and it trained a 4B model with iterative GRPO (Fathoming).

A simplified training loop:

```
For each training circuit:
    Restore its initial state
    Generate several agent trajectories
    For each trajectory:
        Execute allowed placement/routing actions
        Record observations
        Run independent verification
        Assign a reward
    Compare trajectory rewards
    Update the model using policy optimization
```

A model trained this way learns not only what solution to suggest, but potentially which engineering action to take next. Training succeeds only with **restorable states, reproducible tool execution and accurate verification feedback**.

## 8. Outcome rewards vs. process rewards
{: #prm}

One challenge in RL is knowing which intermediate decision caused success or failure.

| Property | Outcome reward (ORM) | Process reward (PRM) |
| :--- | :--- | :--- |
| Evaluates | Final solution | Intermediate steps |
| Annotation cost | Often lower | Potentially high |
| Diagnosing failures | Limited | More informative |
| Main risk | Sparse feedback | Wrong intermediate judgments |

In layout, an outcome reward answers "did the final layout pass verification and meet electrical constraints?", while a process reward checks intermediate steps: was the matching constraint identified correctly, is the placement legal, did routing preserve connectivity, did the repair actually remove the violation?

For how process reward models are built, trained and used, see the [2026 ACL survey](https://aclanthology.org/2026.acl-long.163/). A practical distinction: verified tool-state transitions carry more authority than an AI's subjective judgment of the model's reasoning.

## 9. Synthetic data and distillation
{: #distill}

- **Synthetic data**: generate circuit variations or candidate layouts, run verification tools, drop invalid ones, and keep diverse, verified examples.
- **Rejection-sampling fine-tuning**: sample several responses per problem, keep only those that pass verification, and train with SFT. Unlike RL, the SFT loss does not reinforce or penalize outputs according to a continuous reward ([DeepSeekMath](https://arxiv.org/abs/2402.03300)).
- **Distillation**: a smaller student learns from a stronger teacher's outputs or probability distribution. DeepSeek-R1 and [Qwen3](https://arxiv.org/abs/2505.09388) both report transferring reasoning ability to smaller models. Distillation does not guarantee that the student reproduces all of the teacher's ability on new problems.

## 10. One layout problem, three ways to learn
{: #three-ways}

Task: place two matched pairs of identical unit transistors while preserving connectivity and optimizing matching and parasitics.

| Method | Training data | Learning signal | Result |
| :--- | :--- | :--- | :--- |
| SFT | Circuit constraints → expert common-centroid procedure | Imitation loss | More likely to reproduce the demonstrated procedure |
| DPO | Preferred and rejected solutions | Pairwise preference loss | More likely to favor one class of solutions |
| Agent RL + verifiable rewards | Initial layout state and constraints | Verified outcomes and intermediate rewards | More likely to choose action sequences with better outcomes |

For physical optimization, the third approach is especially interesting because the learning signal can incorporate real engineering results; it is also clearly harder to implement reliably.

## 11. Technique comparison
{: #map}

| Technique | Training input | Learning signal | Complexity | Best use |
| :--- | :--- | :--- | :--- | :--- |
| Continued pretraining | Domain text/code | Next-token loss | High | Broad domain adaptation |
| SFT | Expert demonstrations | Imitation loss | Low–medium | Known procedures |
| LoRA/QLoRA | Same as underlying task | Same as underlying task | Lower memory | Efficient adaptation |
| RLHF | Human comparisons | Learned reward + RL | High | Expert preferences |
| RLAIF | AI comparisons | Learned reward + RL | High | Scalable feedback |
| DPO | Preference pairs | Direct preference loss | Medium | Choosing among alternatives |
| RLVR | Verifiable tasks | External reward | High | Verifiable correctness |
| GRPO | Groups of rollouts | Relative reward advantages | High | Reasoning RL |
| Process supervision | Stepwise evaluations | Intermediate rewards | High | Long-horizon diagnosis |
| Distillation | Teacher outputs | Imitation/distribution loss | Medium | Smaller specialized models |
| Agent RL | Stateful tool trajectories | Environment feedback | Very high | Multi-step optimization |

Complexity ratings are qualitative and depend on model size and infrastructure. One plausible sequence: SFT → verified candidate generation → preference optimization → environment RL → distillation. At inference, SKILL.md, retrieval and deterministic tools stay as independent components.

## 12. Three engineering pitfalls
{: #pitfalls}

1. **Reward hacking**: if the reward only penalizes DRC violations, the model may drift toward trivial or electrically unsuitable solutions. Hard constraints should gate acceptance, and improvement metrics should reflect real electrical and layout objectives.
2. **Data leakage**: training and testing on variations of the same circuit overstates generalization. Hold out separate circuit families and, where possible, different processes.
3. **Overfitting to one PDK**: patterns specific to one technology may not transfer to another.

Results from [AnalogLayoutWorld](https://arxiv.org/abs/2611.16991) show why these matter: producing a GDS file is much easier than passing full physical and electrical acceptance. The benchmark has 40 expert-reviewed tasks; across 13 model–harness configurations, 91.1% of attempts produced GDS, but only 21.3% met the acceptance criteria.

## 13. Further reading: developments in 2025–2026
{: #deep-dive}

### DPO variants
{: #dpo-variants}

| Method | Data needed | Key idea |
| :--- | :--- | :--- |
| [KTO](https://arxiv.org/abs/2402.01306) | Single "good/bad" labels | No paired preferences needed; loss inspired by prospect theory |
| [ORPO](https://arxiv.org/abs/2403.07691) | Preference pairs | Combines SFT and preference optimization in one step; no reference model |
| [SimPO](https://arxiv.org/abs/2405.14734) | Preference pairs | Uses length-normalized average log-probability as an implicit reward; no reference model; adds a target margin |

In practice, offline preference methods (the DPO family) are cheap and stable but limited by the distribution of the preference data; online RL is more expensive but can explore new behavior.

### Known GRPO issues and improvements
{: #grpo-variants}

- **Length and difficulty bias**: [Dr. GRPO](https://arxiv.org/abs/2503.20783) shows that dividing by response length and by the group's standard deviation introduces bias, for example making wrong answers grow longer, and proposes dropping both normalizations.
- **Entropy collapse and sampling efficiency**: [DAPO](https://arxiv.org/abs/2503.14476) introduces Clip-Higher (a looser upper clip to keep exploration), Dynamic Sampling (filtering groups that are all correct or all wrong and carry no signal), a token-level loss, and a soft penalty for overlong responses.
- **Sequence-level importance ratios**: [GSPO](https://arxiv.org/abs/2507.18071) defines the importance ratio from the likelihood of the whole sequence and clips at sequence level, improving RL stability for MoE models.

### Does RL actually add reasoning ability?
{: #rl-capacity}

[Yue et al., 2025](https://arxiv.org/abs/2504.13837) found that RLVR models beat their base models at pass@1, but when each problem allows many samples (pass@k with large k), the base models solve more problems. This suggests RLVR mainly raises the sampling probability of solutions the base model **already knows**, rather than necessarily expanding its capability boundary. For tasks like layout that need exploration of new solutions, the starting point (base or SFT model) itself needs a sufficiently diverse set of workable strategies.

### On-policy distillation
{: #on-policy-distill}

Classic distillation trains the student on data generated by the teacher, so errors accumulate once the student reaches its own state distribution at inference. [On-policy distillation from Thinking Machines Lab](https://thinkingmachines.ai/blog/on-policy-distillation/) lets the student sample on its own and uses the per-token log-probability difference between teacher and student on the states the student visits as the reward. It combines the dense feedback of distillation with the stability of on-policy RL.

### Data curation and evaluation
{: #data-evals}

- **Data curation**: deduplicate, remove problems that overlap evaluation sets, control the difficulty mix, and keep diverse circuit families and processes. For RLVR, problems of moderate difficulty, where outcomes differ within a group, are the most valuable.
- **Reward design**: treat hard constraints (DRC, LVS, connectivity) as gates, and score quality (matching, parasitics, area) only after they pass. Avoid relying only on easy-to-measure proxy metrics.
- **Evaluation**: report "produces valid output" separately from "passes full acceptance"; test on held-out circuit families and processes; look at both pass@1 and pass@k to tell "more reliable" from "more capable".

## 14. Implications for agent harnesses and RSI
{: #harness-rsi}

- **The harness decides feedback quality**: agent RL needs restorable states, reproducible tools and an independent verifier. These are harness responsibilities, and what the model learns depends on whether the harness's feedback is trustworthy. The large gap in AnalogLayoutWorld between "produces GDS" and "passes acceptance" also shows that an evaluation harness must check full physical and electrical conditions.
- **Limits of RSI**: letting a model keep improving from its own verification results assumes the verifier is more reliable than the model. If the reward can be hacked, self-improvement amplifies errors. Deterministic physical verification should therefore take priority over AI judges.

## 15. Summary
{: #summary}

Don't think of RLHF, DPO and GRPO as successive generations where the newest makes the others obsolete. Think of them as different ways to obtain and use learning signals:

- **SFT**: here is a good solution.
- **DPO**: this solution is better than that one.
- **RLVR**: here is what the independent verifier measured.
- **Agent RL**: here is how your sequence of engineering decisions affected the final result.

For advanced analog layout, that last point—learning from verified engineering outcomes rather than merely plausible outputs—is the most important idea.

## Sources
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
