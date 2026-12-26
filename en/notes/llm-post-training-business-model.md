---
title: "The Business Model of LLM Post-Training (2026)"
layout: default
parent: Notes
nav_order: 5
sidebar_toc: true
sidebar_toc_title: On this page
lang: en
---

# The Business Model of LLM Post-Training (2026)
{: .no_toc }

Compiled: 2026-12-26 (Asia/Taipei) ｜ Topics: provider-managed post-training of closed models — architecture, pricing, distillation limits, vendor lock-in and enterprise cases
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

**Provider-managed post-training of closed models** means an enterprise hands its own data to OpenAI, Google, Anthropic or a cloud provider, which runs the fine-tuning on its own infrastructure and serves a dedicated endpoint. This article covers the architecture, pricing, distillation limits and vendor lock-in of this model, billing for third-party models on cloud platforms, and several enterprise cases. Every figure is backed by a public primary source (official docs, pricing pages, terms of service, case studies).

For the technical side, see [LLM Post-Training Techniques](/en/tech/llm-post-training-techniques/).

## 1. Architecture and workflow
{: #architecture}

**Definition**: a closed foundation model (such as the GPT, Gemini or Claude families) where the vendor or cloud provider hosts and manages the whole customization pipeline on its own infrastructure, and the base model weights stay private.

1. **Data preparation and upload**: the enterprise curates training examples, usually prompt–completion pairs in JSONL, and uploads them to cloud storage or an API.
2. **Managed post-training**: the provider runs parameter-efficient tuning (such as LoRA), full SFT or reinforcement fine-tuning on its own GPUs/TPUs. The customer sets only high-level hyperparameters such as epochs, batch size and the learning-rate multiplier.
3. **Dedicated endpoint**: the provider serves a dedicated model endpoint. The customer's data and adapted weights are isolated from other customers.

Platforms differ in which post-training methods they offer. The [Vertex AI pricing page](https://cloud.google.com/vertex-ai/generative-ai/pricing) lists supervised, preference and reinforcement-learning fine-tuning for Gemini. The [Amazon Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/) lists model customization and reinforcement fine-tuning (RFT), where the platform generates responses, scores them with the customer's reward function, and trains iteratively.

## 2. Business model and money flow
{: #business-model}

An enterprise can build B2B SaaS or a paid API on top of its dedicated fine-tuned endpoint, acting as the application layer between end users and the cloud provider.

- **End user → enterprise (revenue)**: SaaS subscriptions, software licenses or usage-based API fees. End users interact only with the enterprise's application.
- **Enterprise → provider (cost)**:
  - **Post-training fee**: compute or per-token charges during training.
  - **Inference/hosting fee**: per input/output token, or a flat hourly rate for **Provisioned Throughput**.

Billing items on public pricing pages:
- **Training volume**: Vertex AI prices Gemini supervised fine-tuning per training token, for example $0.01 per 1,000 training tokens for Gemini 3.8 Flash and $0.025 for Gemini 2.5 Pro ([Vertex AI pricing](https://cloud.google.com/vertex-ai/generative-ai/pricing)).
- **Bedrock custom models**: the pricing page lists the training price per million tokens, a monthly storage price per custom model, and a Provisioned Throughput price per model unit per hour for custom-model inference ([Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)).
- **Bedrock RFT**: the whole training workflow is billed hourly; afterwards the model can be used with on-demand, token-based inference (same source).

Unit economics therefore depend on the one-time training cost, the inference price or Provisioned Throughput utilization, and the revenue from end users.

## 3. Distillation and vendor lock-in
{: #lock-in}

| Dimension | Situation | Details |
| :--- | :--- | :--- |
| Provider-offered distillation | Supported | [Amazon Bedrock Model Distillation](https://aws.amazon.com/about-aws/whats-new/2025/05/amazon-bedrock-model-distillation-generally-available/) became generally available in May 2025 and transfers knowledge from teacher models (such as Nova Premier and Claude 3.5 Sonnet v2) to smaller student models. |
| Customer-initiated extraction | Developing competing models is prohibited | Major providers prohibit using outputs to develop models **that compete with them**, not every external model. See the terms below. |
| Cross-cloud weight migration | Not possible for closed models | Weights of provider-managed fine-tuned closed models cannot be downloaded. Open-weight models differ; for example, Bedrock supports importing custom open models. |
| Dataset and pipeline portability | Supported | JSONL training data and evaluation benchmarks belong to the customer and can be used to retrain on another platform's base model. |

**Terms in detail**:
- [OpenAI Services Agreement](https://openai.com/policies/services-agreement/), section 3.3(e): except for a permitted exception, customers may not use Output to develop AI models **that compete with OpenAI's products and services**.
- [Anthropic's explanation](https://support.claude.com/en/articles/12326764-can-i-use-my-outputs-to-train-an-ai-model): training or developing AI models with its services without written permission is prohibited, but Claude's outputs may be used to train models **that don't compete with Anthropic's own models**, such as specialized classifiers.
- [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms): you may not use the services to develop models **that compete with the services**, or attempt to reverse engineer, extract or replicate the underlying models, including parameter weights.

The precise reading is therefore: **competitive distillation and model extraction are prohibited**, not every use of outputs to train other models. Check the contract in force before relying on this.

## 4. Billing and revenue sharing for third-party frontier models on cloud platforms
{: #billing}

When a third-party frontier model is post-trained and hosted on a cloud platform (for example Anthropic Claude on AWS Bedrock), the customer has a single billing relationship with the cloud provider.

- **Consolidated cloud billing**: the customer receives only the cloud provider's invoice.
- **Licensing costs built into the price**: third-party model prices include licensing costs.
- **Backend revenue share**: the cloud provider settles with the model owner.
- **Enterprise private offers**: custom engagements negotiated between large enterprises and AI labs are often paid through cloud marketplace private offers, so the spend counts toward existing cloud commitments.

Licensing markups and backend revenue-share ratios are contractual terms between providers and cannot be verified item by item from public data, so this article gives no ratios or figures.

## 5. Enterprise cases
{: #cases}

| Company | Platform and model | Approach and results reported by public sources |
| :--- | :--- | :--- |
| **Harvey AI** | Custom-trained model built with OpenAI | [OpenAI case study](https://openai.com/index/harvey/): Harvey worked with OpenAI on a custom-trained case law model and added "the equivalent of 10 billion tokens" of data. [Harvey's customers page](https://www.harvey.ai/customers) now says "more than 200,000 lawyers across 3,500+ organizations in 85+ countries". |
| **Indeed** | Smaller GPT model fine-tuned with OpenAI | [OpenAI case study](https://openai.com/index/indeed/): to cut token consumption at scale, a smaller GPT model was fine-tuned to deliver similar results with **60% fewer tokens**; personalized job invitations grew from 1M to about 20M messages a day. In A/B tests, started applications rose by 20% or more, and downstream interviews and hires by 13% or more. |
| **SK Telecom** | Claude on Amazon Bedrock; fine-tuned Korean models in Microsoft Foundry | [AWS blog (2024-10-10)](https://aws.amazon.com/blogs/machine-learning/sk-telecom-improves-telco-specific-qa-by-fine-tuning-anthropics-claude-models-in-amazon-bedrock/): in a proof of concept on telco-document Q&A, prompt optimization plus fine-tuning raised citation accuracy by **70.59%** relative to baseline. [Microsoft case study (2025-11-18)](https://www.microsoft.com/en/customers/story/25680-sk-telecom-azure-ai-foundry): the consumer AI assistant A. uses multi-agent orchestration in Microsoft Foundry and fine-tuned Korean models. [Businesskorea (2025-10-21)](https://www.businesskorea.co.kr/news/articleView.html?idxno=254528): A. passed 10M MAU in September 2025. |
| **Wayfair** | Gemini on Google Cloud | [Google Cloud press release (2025-01-12)](https://www.prnewswire.com/news-releases/wayfair-and-google-cloud-announce-expanded-partnership-to-transform-online-retail-with-gemini-302348276.html): across a 30 million product portfolio, Gemini automatically categorizes products, reducing the time to curate new and update existing listings by 67%. The release does not say whether fine-tuning was used, so this is a case of enterprise Gemini use, not necessarily of post-training. |

## 6. Market changes: the end of self-serve fine-tuning and open-weight models
{: #market}

- **OpenAI shuts down self-serve fine-tuning**: [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations) says the self-serve fine-tuning API and the dashboard's Fine-tuning tab shut down on **December 15, 2026**, earlier than the original January 6, 2027 date. Existing fine-tuned models can still serve inference until their base model shuts down.
- **Open-weight models**: enterprises can choose to post-train open-weight models themselves, such as [Llama 4](https://techcrunch.com/2025/04/05/meta-releases-llama-4-a-new-crop-of-flagship-ai-models/) (April 2025), [Qwen3.8](https://github.com/QwenLM/Qwen3.8) and [DeepSeek-V4](https://api-docs.deepseek.com/news/news260424/) (described by DeepSeek as open-sourced), to gain control of the weights and change the cost structure.

## 7. Closed managed vs. self-hosted open weights
{: #tradeoffs}

| Dimension | Closed model, provider-managed post-training | Open-weight model, self-run post-training |
| :--- | :--- | :--- |
| Infrastructure | Provider handles it | You handle training and deployment |
| Weight control | Cannot export; tied to the platform | You hold and can move the weights |
| Data location | Uploaded to the provider's environment | Can stay on-premises |
| Cost structure | Training fee + inference tokens or Provisioned Throughput | Hardware, staff and operations |
| Model capability | Access to the latest closed frontier models | Depends on the capability of open models |

Pairing closed fine-tuned endpoints with post-trained open-weight models is a sensible hybrid strategy for optimizing unit economics, though there is currently no public data that quantifies this trend.

## 8. Implications for EDA product agents
{: #eda}

- **Data location**: EDA customers' design data (PDKs, circuits, layouts) is usually under NDA, so on-premises deployment and keeping data in-house matter. This affects the choice between closed managed services and self-hosted open weights. See [Agentic EDA Industry Landscape](/en/notes/agentic-eda-industry-landscape-2026/).
- **Lock-in risk**: if post-training is tied to one platform, migrating means retraining from the data. Keeping a reproducible data-curation and evaluation pipeline is key to reducing lock-in.
- **The verifier matters more than the model**: in domains like layout that have deterministic verification tools, DRC/LVS and similar tools can themselves supply the rewards RLVR needs. See the [techniques article](/en/tech/llm-post-training-techniques/#rlvr).

## Sources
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
