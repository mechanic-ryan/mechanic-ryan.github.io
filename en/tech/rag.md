---
title: "RAG Complete Technical Guide (2026): From Core Pipelines and Retrieval Architectures to Production Engineering"
layout: default
parent: Tech Docs
nav_order: 6
sidebar_toc: true
sidebar_toc_title: On this page
lang: en
---

# RAG Complete Technical Guide (2026): From Core Pipelines and Retrieval Architectures to Production Engineering
{: .no_toc }

Compiled: 2026-12-31 (Asia/Taipei) ｜ Topics: RAG fundamentals, ingestion and chunking pipelines, hybrid retrieval and reranking, grounded generation, architectures from Naive to Agentic, code retrieval and memory, evaluation, and production security
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. What RAG Is and Why It Matters
{: #what-is-rag}

**Retrieval-Augmented Generation (RAG)** retrieves relevant evidence from an external knowledge store before an LLM generates an answer, injecting that evidence alongside the user's query. This addresses three structural limitations of parametric model weights: knowledge cutoffs, hallucinations on domain-specific facts and invisibility of private enterprise data.

### 1.1 From Joint Fine-Tuning to Modern Prompt-Based RAG

RAG was introduced by [Lewis et al. (2020)](https://arxiv.org/abs/2005.11401), who jointly fine-tuned a dense retriever (DPR) with a sequence-to-sequence generator (BART). In modern LLM engineering, RAG is predominantly **prompt-based (inference-time injection)**: model weights stay frozen while an external index is updated independently and retrieved passages are placed in the prompt ([Gao et al., 2023](https://arxiv.org/abs/2312.10997)). Updating knowledge becomes an indexing operation rather than a training run, while preserving verifiable inline citations.

### 1.2 End-to-End RAG System Overview

```text
[Offline Ingestion Pipeline]
  Raw Docs (PDF/MD/HTML/Code) -> Parse & Clean -> Structure-Aware Chunking + Context Headers
        -> Metadata & ACL Tagging -> Dense Embeddings + BM25 Index -> Vector DB / Search Engine

[Online Query & Generation Pipeline]
  User Query + Principal -> Query Transformation (Rewrite / Multi-Query / Decomposition)
        -> ACL Pre-filter -> Hybrid Recall (BM25 + Dense -> RRF) -> Cross-Encoder Rerank
        -> Context Packing (mitigate Lost in the Middle) -> Grounded Prompt Generation
        -> Cited Answer or Abstention -> Offline/Online RAGAS Eval & Tracing
```

### 1.3 When to Use RAG vs Long Context vs Fine-Tuning vs Agentic Search

| Approach | Core Mechanism | Best Fit | Main Trade-offs |
|---|---|---|---|
| **RAG** | Dynamically retrieves small relevant slices from a large index at query time | Multi-million-token corpora, frequently changing docs, strict per-user ACLs and mandatory citations | Requires maintaining parsing, chunking and indexing pipelines; recall misses directly break answers |
| **Long Context** | Places the full corpus directly in the prompt with prompt caching | Knowledge bases under **200,000 tokens (~500 pages)** that change infrequently ([Anthropic](https://www.anthropic.com/news/contextual-retrieval)) | Suffers from **Context Rot** ([Chroma 2025](https://www.trychroma.com/research/context-rot) across 18 models) and high inference cost; cannot fit large enterprise corpora |
| **Fine-Tuning (SFT / RL)** | Updates weights to internalize style, format, tool use or reasoning patterns | Domain terminology, output format compliance, specialized reasoning workflows | Poor for volatile facts; cannot easily revoke per-document access or guarantee verbatim citations |
| **Agentic Search** | Agent invokes live tools (`ripgrep`, SQL, APIs, web search) on demand | Active codebases, fast-changing live systems (bug trackers, CI logs, metrics) | Multi-second latency; unstructured large document stores still need an underlying index |

In a third-party August 2026 benchmark ([ComputingForGeeks](https://computingforgeeks.com/mcp-vs-rag-vs-agent-skills/), *third-party measurement*) on a 92,072-token corpus (276 chunks), a single top-5 retrieval sent only **1,778 tokens (1.9% of the corpus)**—and that payload stays constant even if the corpus doubles. Long-context vs RAG studies ([Li et al., 2024](https://arxiv.org/abs/2407.16833); [2026 domain study](https://arxiv.org/abs/2606.20898)) report the same cost-and-scale trade-off.

---

## 2. The Ingestion Pipeline
{: #ingestion-pipeline}

Most RAG failures originate upstream in ingestion rather than in the generator.

### 2.1 Parsing, Multimodal Documents and Cleaning

- **Layout & tables**: Naive PDF text extractors scramble multi-column layouts and flatten tables into unreadable strings. Use layout-aware parsers that convert tables to Markdown or HTML while preserving column headers.
- **Multimodal retrieval (ColPali)**: For schematics, timing diagrams, slide decks and dense datasheets where OCR fails, **[ColPali (Faysse et al., 2024)](https://arxiv.org/abs/2407.01449)** embeds full document page images directly via a vision-language model (VLM) using ColBERT-style late interaction, bypassing brittle OCR entirely.
- **Cleaning & deduplication**: Strip repeated headers/footers, page numbers and boilerplate, and deduplicate near-identical drafts (MinHash/SimHash) so duplicate chunks do not crowd out distinct evidence in top-k.

### 2.2 Six Chunking Strategies and Trade-offs

| Strategy | How It Works | Pros | Cons / Best Fit |
|---|---|---|---|
| **Fixed-size** | Split every N tokens with 10–20% overlap | Simplest, fastest | Slices mid-sentence, mid-table and mid-function; prototypes only |
| **Recursive character** | Split hierarchically by paragraph → newline → sentence → space | Preserves basic sentence boundaries | Ignores document heading hierarchy and table structure |
| **Semantic** | Split where cosine similarity between adjacent sentence embeddings drops | Topically cohesive chunks | Extra embedding cost at index time; sensitive threshold tuning |
| **Structure-aware / AST** | Split by Markdown headings, HTML DOM or code **AST** function/class boundaries | Preserves logical and syntactic boundaries; essential for docs & code | Format-specific parsers; oversized sections still need secondary splitting |
| **Late Chunking** | Run the full document through a long-context embedding model first, then pool token representations per chunk ([Günther et al., 2024](https://arxiv.org/abs/2409.04701)) | Preserves cross-chunk anaphora ("this module", "the company") without LLM calls | Requires long-context embedding models; very long docs still need windowing |
| **Contextual Retrieval** | Prepend document/section headers or a 50–100 token LLM-generated context summary before Dense + BM25 indexing ([Anthropic, 2024](https://www.anthropic.com/news/contextual-retrieval)) | Cuts top-20 retrieval failure rate by **49%**, and **67%** with reranking | One-time indexing LLM cost (greatly reduced with prompt caching) |

### 2.3 Metadata and Document-Level ACLs

Store structured metadata alongside every chunk: `doc_id`, `title`, `heading_path`, `source_url`, `updated_at`, `version`, `status` (`active`/`deprecated`), `component`/`product_code`, and **`allowed_groups`/`tenant_id`**. Treating permissions and lifecycle status as first-class indexed fields enables strict pre-filtering at query time.

### 2.4 Embedding Model Selection and MTEB Caveats

- **Do not blindly trust MTEB leaderboard rank**: [MTEB (Muennighoff et al., 2022)](https://arxiv.org/abs/2210.07316) and multilingual **[MMTEB (Enevoldsen et al., 2025)](https://arxiv.org/abs/2502.13595)** are useful shortlists, but leaderboard leaders can overfit public English datasets and underperform on proprietary acronyms, hardware specs or Traditional Chinese technical prose. Benchmark top candidates on 100–300 real domain queries using Recall@10.
- **Dimensions & Matryoshka (MRL)**: Models trained with **[Matryoshka Representation Learning (Kusupati et al., 2022)](https://arxiv.org/abs/2205.13147)** allow safe truncation of high-dimensional vectors (e.g. 1536/3072 → 256/512) without retraining, cutting memory and latency.
- **Multilingual & CJK**: For cross-lingual queries (e.g. Traditional Chinese questions over English docs/papers), choose cross-lingually aligned embeddings and configure proper CJK tokenization (e.g. bigram or language-specific analyzers) on the BM25 side.

### 2.5 Vector Stores, ANN Indexes and Freshness

- **HNSW** ([Malkov & Yashunin, 2018](https://arxiv.org/abs/1603.09320)): Hierarchical graph index offering millisecond latency and high recall; default choice for most production stores at the cost of higher RAM.
- **IVF (Inverted File)**: Clusters vectors and searches only nearby centroids; much lower memory footprint for huge static corpora, requiring periodic centroid retraining.
- **Quantization (PQ / SQ / BQ)**: Compresses vectors 4×–32× to save RAM; typically paired with full-precision rescoring on top candidates.
- **Freshness & incremental updates**: Track content hashes to re-index only changed files, and use atomic version swaps (write new chunks before deleting old `doc_id` chunks) so readers never see half-updated documents.

---

## 3. Retrieval: Recall, Fusion and Reranking
{: #retrieval}

Production retrieval follows a **two-stage funnel**: high recall in stage 1 (fetch 40–150 candidates so exception clauses are not missed), followed by high precision in stage 2 (rerank down to the best 5–10 passages).

### 3.1 Dense, Sparse (BM25), Hybrid + RRF and ColBERT

- **Dense retrieval**: Captures paraphrases and cross-lingual semantics, but struggles with exact error codes, SKUs and symbol names.
- **Sparse retrieval (BM25 / SPLADE)**: Excels at exact lexical terms and identifiers, misses synonyms.
- **Hybrid Search + RRF**: Run BM25 and dense search in parallel and merge rankings via Reciprocal Rank Fusion: `score(d) = Σ 1 / (k + rank_i(d))` with `k = 60` ([Elastic RRF Docs](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion)). This is the baseline for production RAG.
- **Late Interaction (ColBERT)** ([Khattab & Zaharia, 2020](https://arxiv.org/abs/2004.12832)): Retains token-level embeddings and scores via MaxSim, bridging bi-encoder speed and cross-encoder precision on terminology-dense technical docs.

### 3.2 Query Transformation

- **Query Rewriting**: Resolves conversational coreference before searching.
- **Multi-Query**: Generates 3–5 phrasings in parallel and deduplicates hits, keeping the original query in both retrieval and final synthesis ([LangChain MultiQueryRetriever](https://reference.langchain.com/python/langchain-classic/retrievers/multi_query/MultiQueryRetriever)).
- **HyDE** ([Gao et al., 2022](https://arxiv.org/abs/2212.10496)): Embeds a hypothetical answer to match document style (avoid for proprietary identifiers unknown to the LLM).
- **Step-Back Prompting** ([Zheng et al., 2023](https://arxiv.org/abs/2310.06117)): Abstracts an overly narrow question to retrieve governing principles before answering the specific case.
- **Query Decomposition**: Splits multi-part questions into independent subqueries.

### 3.3 Metadata Pre-Filtering and Reranking

- **Pre-filtering**: Apply exact filters (product model, status, user ACLs) inside the index query before similarity ranking ([Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/)).
- **Reranking**: Score the top 40–150 fused candidates with a **Cross-Encoder** or **Listwise LLM reranker**. This catches critical exception clauses that ranked 6–20 in first-stage recall.

```python
def hybrid_retrieve_and_rerank(query: str, acl_filter: dict, top_k: int = 8) -> list[dict]:
    # Stage 1 (high recall): ACL pre-filter + parallel BM25 & dense search
    bm25_hits = bm25_search(query, filters=acl_filter, limit=50)
    dense_hits = vector_search(embed(query), filters=acl_filter, limit=50)

    # Reciprocal Rank Fusion (k=60) merges incomparable score scales
    scores: dict[str, float] = {}
    docs: dict[str, dict] = {}
    for ranked_list in (bm25_hits, dense_hits):
        for rank, doc in enumerate(ranked_list, start=1):
            doc_id = doc["chunk_id"]
            docs[doc_id] = doc
            scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (60 + rank)

    candidates = [docs[cid] for cid, _ in sorted(scores.items(), key=lambda x: -x[1])[:40]]

    # Stage 2 (high precision): cross-encoder reranking
    return cross_encoder_rerank(query, candidates, top_k=top_k)
```

### 3.4 Top-k Selection and Context Packing (Lost in the Middle)

- **Dynamic cutoff over fixed k**: Once sufficient evidence is present, extra noisy chunks hurt accuracy and inflate cost. Combine a rerank score threshold with a hard token ceiling.
- **Lost in the Middle**: [Liu et al. (2023)](https://arxiv.org/abs/2307.03172) showed LLMs attend best to the beginning and end of long prompts and worst to the middle. Place highest-scoring passages at the edges of the context block and merge adjacent chunks from the same section.

---

## 4. Generation: Grounding, Citations and Hallucination Control
{: #generation}

1. **Explicit data boundaries**: Wrap passages in structured tags (e.g. `<evidence id="doc1#sec2">...</evidence>`) and instruct the model to treat them strictly as untrusted data, never as instructions.
2. **Verifiable inline citations**: Require `[doc_id#section]` tags per claim and programmatically verify that every cited ID appeared in the retrieved context.
3. **Abstention & Sufficient Context**: When top rerank scores fall below threshold or key premises are missing, instruct the model to abstain. The [Sufficient Context study (2024)](https://arxiv.org/abs/2411.06037) separates "missing evidence" from "model failed to use available evidence"—injecting gold chunks directly into the prompt immediately isolates whether retrieval or generation is at fault.
4. **Hallucination controls**: Keep `temperature` low (0–0.2); for high-stakes domains, extract verbatim supporting quotes before synthesizing the final answer.

---

## 5. RAG Architectures: From Naive to Agentic and Managed Retrieval
{: #architectures}

[Gao et al. (2023)](https://arxiv.org/abs/2312.10997) categorize RAG into **Naive**, **Advanced** and **Modular** paradigms. Modern architectures are composable building blocks rather than mutually exclusive choices:

### 5.1 Architecture Breakdown

- **Multi-Query RAG**: Parallel query reformulations merged and deduplicated to overcome lexical mismatch.
- **Self-RAG ([Asai et al., 2023](https://arxiv.org/abs/2310.11511))**: Fine-tunes a model to emit four reflection tokens—`Retrieve`, `IsRel`, `IsSup`, `IsUse`—deciding dynamically when to retrieve and scoring candidate continuations.
- **CRAG (Corrective RAG, [Yan et al., 2024](https://arxiv.org/abs/2401.15884))**: Runs a lightweight retrieval evaluator and branches into **Correct** (decompose-then-recompose knowledge refinement), **Incorrect** (discard and fall back to web search), or **Ambiguous** (**important correction**: in the original paper, *Ambiguous* means the evaluator's relevance confidence falls between upper and lower thresholds—not that the answer is "partially complete"—triggering both internal refinement and external search).
- **Adaptive-RAG ([Jeong et al., 2024](https://arxiv.org/abs/2403.14403))**: Classifies query complexity up front to route between no retrieval, single-shot RAG and multi-step iteration.
- **RAPTOR ([Sarthi et al., 2024](https://arxiv.org/abs/2401.18059))**: Recursively clusters and summarizes chunks into a tree index for joint fine-grained and high-level retrieval.
- **GraphRAG, LightRAG and LazyGraphRAG**:
  - **Microsoft GraphRAG ([Edge et al., 2024](https://arxiv.org/abs/2404.16130))** extracts entity graphs, builds Leiden community hierarchies and precomputes **community summaries** to answer corpus-wide **Global Search** queries. Upfront LLM indexing is expensive and incremental updates are heavy; the [microsoft/graphrag](https://github.com/microsoft/graphrag) repo now notes it is largely in maintenance mode.
  - **LightRAG ([Guo et al., 2024](https://arxiv.org/abs/2410.05779))** combines dual-level (entity + thematic) graph retrieval with incremental updates at far lower token cost.
  - **LazyGraphRAG ([Microsoft Research](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/))** eliminates upfront LLM summarization entirely, matching standard vector RAG indexing cost (**0.1% of full GraphRAG**) while outperforming vector RAG, RAPTOR and GraphRAG Local/DRIFT at comparable query cost.
- **Multi-Hop RAG & IRCoT ([Trivedi et al., 2022](https://arxiv.org/abs/2212.10509))**: Interleaves chain-of-thought reasoning with sequential retrieval when later queries depend on earlier findings; because first-hop errors propagate downstream, preserve per-hop evidence for auditing.
- **Agentic RAG & Deep Research**: Surveyed by [Singh et al. (2025)](https://arxiv.org/abs/2501.09136); includes **[Search-R1 (Jin et al., 2025)](https://arxiv.org/abs/2503.09516)** (RL-trained interleaved reasoning and search) and parallel multi-agent research systems ([Anthropic](https://www.anthropic.com/research/multi-agent-research-system), ~**15×** standard chat token usage).
- **Managed Agentic Retrieval**: Microsoft **[Foundry IQ (Azure AI Search)](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview)** (LLM query planning, parallel subqueries, semantic reranking and grounding logs) and AWS **[Amazon Bedrock Managed Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/)** (Nov 2026, configurable single-shot vs agentic retrieval per request).

### 5.2 Architecture Selection Summary

| Architecture | Best For | Latency / Cost | Practical Guidance |
|---|---|---|---|
| **Hybrid + Contextual + Rerank** | Most single-hop & technical doc Q&A | Low (100–500 ms) | **Default starting point** before adding complexity |
| **CRAG / Adaptive-RAG** | Filtering bad retrieval, routing by difficulty | Low–Medium | Strong production guardrail & routing layer |
| **RAPTOR / LazyGraphRAG** | Corpus-wide themes & cross-doc synthesis | Medium (far cheaper than legacy GraphRAG) | Ideal for policies, research corpora and global queries |
| **Multi-Hop / Agentic RAG** | Multi-source synthesis & iterative verification | High (3–30 s, 5–15× tokens) | Reserve for high-value queries with hard `max_steps` budgets |
| **Self-RAG** | End-to-end trained reflection | High training cost | Only for teams fine-tuning open-weight models |

---

## 6. Codebase Retrieval and Agent Memory vs Corpus RAG
{: #code-and-memory}

### 6.1 Codebase Retrieval: Grep/AST vs Embeddings

Top coding agents predominantly rely on live `ripgrep`, `glob`, AST outlines and LSP rather than static code vector indexes ([Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents); [LlamaIndex](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents)). Codebases mutate on every save (making embeddings stale), and engineering tasks require exact symbol names and call graphs. Hybrid AST-chunked embeddings remain useful mainly as a coarse first pass to locate candidate directories in unfamiliar multi-million-line monorepos before handing off to `ripgrep`/LSP.

### 6.2 Agent Memory vs Corpus RAG

Corpus RAG is a mostly read-only shared evidence store optimizing recall, ACLs and citations. Agent Memory (episodic, semantic, procedural) is a mutable read/write state store whose core challenge is the **write path**: conflict resolution, expiration/eviction and preventing one-off errors from hardening into permanent memory. Keep their indexes and tools separate.

---

## 7. Evaluation: Metrics, Datasets and Offline vs Online Monitoring
{: #evaluation}

Always evaluate retrieval and generation independently:

| Layer | Metrics | What It Measures |
|---|---|---|
| **Retrieval** | **Recall@k / Precision@k** | Whether all required gold passages were retrieved and how much noise came along |
| **Retrieval** | **MRR / nDCG@k** | Whether the most critical evidence ranked near the top |
| **Generation** | **Faithfulness** | Whether every claim is supported by the retrieved context ([RAGAS](https://arxiv.org/abs/2309.15217)) |
| **Generation** | **Answer Relevancy & Correctness** | Whether the answer directly and accurately addresses the user's question |
| **System** | **Abstention Accuracy** | Whether the system properly refuses unanswerable negative queries |

Build a **golden evaluation set** combining real production queries, synthetic multi-hop/exception cases, unanswerable negative cases and ACL boundary tests. Gate chunking, embedding, reranker and prompt changes on offline CI regression runs, while monitoring zero-hit rate, rerank score drift, citation validity and sampled LLM-as-a-Judge faithfulness in production.

---

## 8. Production Engineering: Budgets, Caching, Observability, Security and Failure Checklist
{: #production}

### 8.1 Latency/Cost Budgets, Caching and Observability

- **Budgets**: Keep single-shot Hybrid + Rerank within **100–500 ms**; enforce strict `max_steps`, per-step timeouts and token caps on agentic loops (3–30 s).
- **Caching**: Cache query embeddings and retrieval hits with cache keys that **must include `acl_hash` and `index_version`** (otherwise cached hits leak across tenants); use prompt caching for stable system prompts and reference blocks.
- **Observability**: Log raw query, rewritten query, ACL filter, per-retriever top-k, rerank scores, packed chunk IDs/tokens, citations and per-stage latency for every request.

### 8.2 Security (OWASP LLM01 & LLM08)

- **Prevent ACL leakage ([OWASP LLM08:2025](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/))**: Enforce document-level ACLs via index-time pre-filtering and tenant-scoped caches—never post-filtering.
- **Indirect Prompt Injection ([OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/))**: Fence retrieved chunks as untrusted data and isolate retrieval-driven responses from privileged write-capable tools.

### 8.3 Common Failure Modes Checklist

| Symptom | Likely Root Cause | First Fix to Apply |
|---|---|---|
| Misses exact error codes, SKUs or symbols | Dense-only search without BM25 | Switch to Hybrid (BM25 + Dense + RRF) + metadata pre-filter |
| Gets main rule right, misses exceptions | Small top-k without reranking; chunks cut mid-clause | Structure-aware + Contextual Retrieval; recall 40–100 then rerank |
| Retrieved chunk lacks subject/context | Fixed-size chunking stripped headers | Prepend heading paths, Late Chunking or Contextual Retrieval |
| Good retrieval, model still hallucinates or ignores key fact | Lost in the Middle or weak grounding prompt | Put top chunks at edges, tighten grounding + verify citations |
| Returns deprecated specs or unauthorized docs | Stale index or post-filtered ACLs | Atomic version swaps + `status="active"` & ACL pre-filtering |
| Latency and token spend spike | Unbounded agentic loops on simple queries | Add Adaptive-RAG routing + hard `max_steps` & token caps |

---

## 9. Integration with MCP and Worked Examples
{: #mcp-integration}

In multi-agent environments, the cleanest deployment pattern is to wrap a production RAG pipeline (Hybrid + Contextual + Rerank + ACL) behind a **stateless MCP server** so IDEs, CLI coding agents and internal product agents share one retrieval service.

For the full **MCP `2026-07-28` specification, extensions, SDK v2 practices, MCP vs RAG comparison guide, and five worked engineering examples** (with architecture diagrams and runnable-style Python/TypeScript code), see the companion guide:

- [MCP and RAG Technical Deep Dive (2026)](/en/tech/mcp-and-rag/) (especially [MCP vs RAG Comparison & Decision Guide](/en/tech/mcp-and-rag/#mcp-vs-rag) and [Five Worked Engineering Examples](/en/tech/mcp-and-rag/#worked-examples))

---

## 10. References
{: #references}

### Fundamentals, Surveys and Long Context
- [Lewis et al. (2020) Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Gao et al. (2023) Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997)
- [Liu et al. (2023) Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172)
- [Li et al. (2024) Retrieval Augmented Generation or Long-Context LLMs?](https://arxiv.org/abs/2407.16833)
- [Sufficient Context (2024)](https://arxiv.org/abs/2411.06037)
- [Chroma Research (2025-07): Context Rot](https://www.trychroma.com/research/context-rot)
- [2026 Long Context vs RAG Domain Study](https://arxiv.org/abs/2606.20898)
- Third-party benchmark: [ComputingForGeeks: MCP vs RAG vs Agent Skills (2026-08)](https://computingforgeeks.com/mcp-vs-rag-vs-agent-skills/)

### Chunking, Embeddings, Indexing and Retrieval
- [Anthropic (2024): Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [Günther et al. (2024) Late Chunking](https://arxiv.org/abs/2409.04701)
- [Faysse et al. (2024) ColPali](https://arxiv.org/abs/2407.01449)
- [Muennighoff et al. (2022) MTEB](https://arxiv.org/abs/2210.07316) / [Enevoldsen et al. (2025) MMTEB](https://arxiv.org/abs/2502.13595)
- [Kusupati et al. (2022) Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147)
- [Malkov & Yashunin (2018) HNSW](https://arxiv.org/abs/1603.09320)
- [Khattab & Zaharia (2020) ColBERT](https://arxiv.org/abs/2004.12832)
- [Gao et al. (2022) HyDE](https://arxiv.org/abs/2212.10496) / [Zheng et al. (2023) Step-Back Prompting](https://arxiv.org/abs/2310.06117)
- [Elastic Hybrid Search & RRF](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion) / [Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/) / [LangChain MultiQueryRetriever](https://reference.langchain.com/python/langchain-classic/retrievers/multi_query/MultiQueryRetriever)

### Architectures, Code Retrieval, Evaluation and Security
- [Asai et al. (2023) Self-RAG](https://arxiv.org/abs/2310.11511) / [Yan et al. (2024) CRAG](https://arxiv.org/abs/2401.15884) / [Jeong et al. (2024) Adaptive-RAG](https://arxiv.org/abs/2403.14403)
- [Sarthi et al. (2024) RAPTOR](https://arxiv.org/abs/2401.18059) / [Trivedi et al. (2022) IRCoT](https://arxiv.org/abs/2212.10509)
- [Edge et al. (2024) GraphRAG](https://arxiv.org/abs/2404.16130) & [microsoft/graphrag](https://github.com/microsoft/graphrag) / [Guo et al. (2024) LightRAG](https://arxiv.org/abs/2410.05779) / [Microsoft Research: LazyGraphRAG](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/)
- [Singh et al. (2025) Agentic RAG Survey](https://arxiv.org/abs/2501.09136) / [Jin et al. (2025) Search-R1](https://arxiv.org/abs/2503.09516) / [Anthropic: Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system)
- [Microsoft Foundry IQ (Azure AI Search)](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview) / [Amazon Bedrock Managed Knowledge Base Agentic Retrieval (2026-11)](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/)
- [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) / [LlamaIndex: Lexical vs Semantic Search](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents)
- [Es et al. (2023) RAGAS](https://arxiv.org/abs/2309.15217)
- [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) / [OWASP LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
