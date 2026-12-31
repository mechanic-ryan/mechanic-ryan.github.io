---
title: "MCP and RAG Technical Deep Dive (2026): Protocol Evolution, Retrieval Frontiers and Engineering Practice"
layout: default
parent: Tech Docs
nav_order: 5
sidebar_toc: true
sidebar_toc_title: On this page
lang: en
---

# MCP and RAG Technical Deep Dive (2026): Protocol Evolution, Retrieval Frontiers and Engineering Practice
{: .no_toc }

Compiled: 2026-12-31 (Asia/Taipei) ｜ Topics: MCP `2026-07-28` stateless protocol core, extensions and production best practices, 2025–2026 RAG frontiers, architectural comparison, and five worked software-engineering examples
{: .fs-5 .fw-300 }

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. Overview and Key Takeaways
{: #intro}

When building production agentic AI systems—especially agent harnesses for software development lifecycle (SDLC) automation and domain-specific engineering tools—**MCP (Model Context Protocol)** and **RAG (Retrieval-Augmented Generation)** are frequently treated as competing alternatives. In reality, they operate at different layers and complement each other:

1. **MCP is the integration and transport protocol layer; RAG is the knowledge-retrieval layer**: MCP standardizes how an agent connects to external tools, live data sources and actions. RAG solves how to retrieve high-recall, high-precision, cited evidence from corpora far larger than a model's context window. The dominant production pattern is to **expose a RAG pipeline as an MCP tool** so the agent decides when to query it.
2. **In 2026, MCP transitioned from a stateful bidirectional stream protocol to a stateless request/response core**: The [`2026-07-28` specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/) retired the mandatory `initialize` handshake and `Mcp-Session-Id`, introduced `server/discover`, header-based routing (`Mcp-Method` / `Mcp-Name`), cacheable deterministic list responses (`ttlMs` / `cacheScope`) and Multi Round-Trip Requests (`input_required`), while deprecating Roots, Sampling, Logging and legacy HTTP+SSE with a 12-month minimum window. Remote MCP servers can now scale horizontally behind ordinary stateless load balancers.
3. **Naive single-shot vector RAG is obsolete; production systems use Contextual + Hybrid + Rerank and Agentic Retrieval**: Chunking text, embedding it once and stuffing top-k hits into a prompt fails on exact symbols, multi-hop reasoning and large corpora. The 2025–2026 consensus is tiered: corpora under 200K tokens can fit directly in prompt with prompt caching; larger document stores rely on Contextual Retrieval + BM25/dense hybrid search + cross-encoder reranking; complex cross-document queries use agentic retrieval (such as Azure AI Search / Foundry IQ or Amazon Bedrock Managed Knowledge Bases); and codebases rely primarily on live `ripgrep`/AST/LSP search.
4. **Their context-window cost models are fundamentally different**: MCP tool schemas impose a fixed per-turn context tax that quickly balloons to tens of thousands of tokens without deferred loading (Tool Search) or Code Execution with MCP. RAG imposes a per-query payload cost that stays roughly constant regardless of corpus size.

---

## 2. MCP Deep Dive: Architecture, Primitives and Transports
{: #mcp-architecture}

### 2.1 Three-Role Architecture

MCP uses a JSON-RPC 2.0 client–server architecture ([MCP Architecture Specification `2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28/architecture)) with three distinct roles:

```text
+-------------------------------------------------------------------+
|  MCP Host (IDE, CLI Agent, Internal Product Agent Harness)        |
|  - Manages user turns, approval gates, LLM loop and UI rendering  |
|                                                                   |
|   +------------------+   +------------------+   +--------------+  |
|   |   MCP Client A   |   |   MCP Client B   |   | MCP Client C |  |
|   +--------+---------+   +--------+---------+   +------+-------+  |
+------------|----------------------|--------------------|----------+
             | stdio                | Streamable HTTP    | Streamable HTTP
             v                      v                    v
   +-------------------+   +------------------+   +-----------------+
   | Local MCP Server  |   | Remote MCP Server|   | Remote RAG MCP  |
   | (Build / LSP /Git)|   | (Jira / CI / DB) |   | (Hybrid/Docs KB)|
   +-------------------+   +------------------+   +-----------------+
```

- **Host**: The user-facing or harness application (IDE, terminal coding agent, or product agent) coordinating multiple clients, security policies and approval gates.
- **Client**: The protocol component inside the host bound 1:1 to a server, handling JSON-RPC requests, catalog caching, OAuth flows and Multi Round-Trip responses.
- **Server**: An independent process exposing tools, resources or prompts over local stdio or remote Streamable HTTP.

### 2.2 Primitives and Current Lifecycle Status

MCP originally defined six core primitives. Based on two years of deployment experience, the [`2026-07-28` revision](https://modelcontextprotocol.io/specification/2026-07-28/changelog) consolidated the core and formally deprecated primitives that clashed with stateless remote hosting:

| Primitive | Control / Direction | Purpose | `2026-07-28` Status |
|---|---|---|---|
| **Tools** | Server-exposed, model-controlled | Executable functions (API queries, builds, retrieval) with input schemas and `structuredContent` outputs | **Core** (cacheable, deterministic list order) |
| **Resources** | Server-exposed, app-controlled | Read-only URI-addressed context (files, logs, schemas, `ui://` views) and URI templates | **Core** (supports `ttlMs` / `cacheScope`) |
| **Prompts** | Server-exposed, user-controlled | Reusable parameterized prompt templates and workflow entry points | **Core** |
| **Elicitation** | Server-requested, user-answered | Structured user input forms or browser redirects (URL-mode, SEP-1036) mid-execution | **Core** (now via Multi Round-Trip Requests) |
| **Roots** | Client-declared filesystem bounds | Communicates allowed local directories to servers | **Deprecated** ([SEP-2577](https://blog.modelcontextprotocol.io/posts/2026-07-28/), 12-month window) |
| **Sampling** | Server-to-client LLM call | Lets servers borrow the host's LLM | **Deprecated** (SEP-2577, 12-month window) |
| **Logging** | Server-pushed log notifications | Protocol-level log streaming | **Deprecated** (SEP-2577; use `stderr` on stdio, standard observability remotely) |

### 2.3 Transports

- **stdio**: The host spawns a local subprocess and exchanges newline-delimited JSON-RPC over `stdin`/`stdout`, with `stderr` permitted for all logging levels (`2025-11-25` PR #670). Ideal for local developer tools, Git, compilers and local code search.
- **Streamable HTTP**: The standard remote transport. Clients send JSON-RPC requests to a single endpoint (e.g. `POST /mcp`), and servers respond with plain JSON or upgrade to an SSE stream for progress. From `2026-07-28`, requests must carry `Mcp-Method` and `Mcp-Name` headers and no longer require persistent bidirectional streams.
- **Legacy HTTP+SSE**: The original dual-endpoint GET SSE + POST transport is **officially deprecated** as of `2026-07-28` with a 12-month offramp.

---

## 3. MCP Spec Evolution (2024–2026) and the `2026-07-28` Stateless Core
{: #mcp-spec-evolution}

### 3.1 Specification Revision Timeline

| Revision | Key Changes & Milestones | Primary Source |
|---|---|---|
| **`2024-11-05`** | Initial release: JSON-RPC 2.0, stdio & HTTP+SSE, Tools/Resources/Prompts, Sampling, Roots, Logging. | [MCP Versioning](https://modelcontextprotocol.io/docs/2024-11-05/learn/versioning.md) |
| **`2025-03-26`** | Introduced **Streamable HTTP**, OAuth 2.1 authorization framework and Tool Annotations. | [MCP Blog](https://blog.modelcontextprotocol.io/posts/2025-11-25-first-mcp-anniversary/) |
| **`2025-06-18`** | Structured tool outputs (`outputSchema` / `structuredContent`), Elicitation, OAuth Protected Resource Metadata (RFC 9728), Resource Links; removed JSON-RPC batching. | [MCP Spec](https://modelcontextprotocol.io/specification/2025-11-25/changelog) |
| **`2025-11-25`** | OIDC Discovery 1.0; incremental scope consent via `WWW-Authenticate` (SEP-835); tool naming guidance (SEP-986); URL-mode elicitation (SEP-1036); OAuth **Client ID Metadata Documents (CIMD)** (SEP-991); experimental **Tasks** (SEP-1686); JSON Schema 2020-12 default (SEP-1613); input validation errors returned as **Tool Execution Errors** for model self-correction (SEP-1303); formalized governance and SDK tiering (SEP-932, SEP-1302, SEP-1730). | [`2025-11-25` Changelog](https://modelcontextprotocol.io/specification/2025-11-25/changelog) |
| **`2026-07-28`** | **Stateless protocol core** (retired `initialize` handshake & `Mcp-Session-Id`, added `server/discover`); **Multi Round-Trip Requests (MRTR)** (`input_required`); **header-based routing** (`Mcp-Method` / `Mcp-Name`); **cacheable list results** (`ttlMs` / `cacheScope`); authorization hardening (RFC 9207 `iss`, DCR deprecated in favor of CIMD); formal **Extensions framework** (Tasks moved to extension); deprecated Roots, Sampling, Logging and legacy HTTP+SSE (12-month window). | [`2026-07-28` Release Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/) / [Changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) |
| **`2027-03-30`** (target) | First release under the predictable six-month release cycle ([SEP-3398](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)): last Tuesday of March and September. | [MCP Release Cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/) |

### 3.2 Inside the `2026-07-28` Stateless Core

Before `2026-07-28`, remote MCP servers had to track `Mcp-Session-Id` state in memory or Redis and hold open bidirectional streams for server-initiated requests—a poor fit for serverless runtimes, autoscaled Kubernetes replicas and API gateways. The `2026-07-28` revision fixes this at the protocol layer:

1. **No handshake or sessions; self-describing requests (SEP-2575, SEP-2567)**  
   The `initialize`/`initialized` exchange and `Mcp-Session-Id` header are retired. Every RPC carries `io.modelcontextprotocol/protocolVersion`, `clientInfo` and `clientCapabilities` inside `params._meta`, allowing any request to land on any backend instance behind a plain round-robin load balancer without shared session storage.
2. **Optional `server/discover` RPC ([Discovery Spec](https://modelcontextprotocol.io/specification/2026-07-28/server/discover))**  
   Servers **must** implement `server/discover`, while clients may call it up front or invoke RPCs inline and handle `UnsupportedProtocolVersionError`. Discovery returns `supportedVersions`, `capabilities`, `serverInfo`, `instructions`, `ttlMs` and `cacheScope` in one cacheable response.
3. **Multi Round-Trip Requests (MRTR) and `input_required`**  
   When a server needs user input mid-tool (e.g. elicitation), it returns `resultType: "input_required"` with the needed prompts instead of pushing over an open stream. The client collects the answers and retries the original call with `inputResponses` attached.
4. **Header-based routing (SEP-2243)**  
   Streamable HTTP requests must set `Mcp-Method` (e.g. `tools/call`) and `Mcp-Name` (e.g. `search_engineering_docs`), enabling API gateways, WAFs and rate limiters to route, meter and authorize without parsing JSON-RPC bodies.
5. **Cacheable, deterministically ordered list responses (SEP-2549)**  
   `tools/list`, `prompts/list`, `resources/list` and `resources/read` carry `ttlMs` and `cacheScope` (`public` / `private`) with deterministic ordering. Deterministic tool ordering is critical for LLMs: shuffling tool definitions invalidates upstream prompt caches across reconnects.
6. **Twelve-month minimum deprecation policy (SEP-2596)**  
   Stable features receive at least 12 months of deprecation notice before removal, giving enterprise teams predictable upgrade windows.

---

## 4. MCP Extensions, Governance and Ecosystem
{: #mcp-extensions-governance}

### 4.1 Formal Extensions Framework and Key Official Extensions

To keep the core specification lean, MCP formalized an [Extensions Framework](https://modelcontextprotocol.io/extensions/overview) using reverse-domain identifiers (`io.modelcontextprotocol/*` for official extensions, `com.example/*` for third parties) and a three-stage lifecycle (**Experimental → Beta → Stable**, SEP-3392):

- **MCP Apps (Jan 2026, [Announcement](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/))**: First official extension, unifying MCP-UI and the OpenAI Apps SDK. Tools declare `_meta.ui.resourceUri` pointing to a `ui://` resource rendered by the host in a sandboxed `iframe` (interactive dashboards, conditional wizards, inline document reviewers). Supported by ChatGPT, Claude, Goose and VS Code.
- **Enterprise-Managed Authorization (EMA, Stable June 2026, [Announcement](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/))**: Eliminates per-server OAuth consent fatigue in enterprises. Organizations centrally provision MCP access via their identity provider (IdP) for zero-touch first-login connectivity; adopted by Anthropic, Microsoft and Okta.
- **Tasks (`io.modelcontextprotocol/tasks`, SEP-2663)**: Promoted out of experimental core into a formal extension for long-running work (CI suites, simulations, batch indexing), using poll-based `tasks/get` and `tasks/update`, while change notifications moved to a single opt-in `subscriptions/listen` stream.
- **Events (`io.modelcontextprotocol/events`, Beta, [SEP-3415](https://modelcontextprotocol.io/extensions/events/overview))**: Extends request-driven MCP with parameterized upstream event subscriptions (emails, git pushes, P1 incidents), typed payload schemas and cursor-based resumption when clients are offline.
- **Skills over MCP ([`modelcontextprotocol/ext-skills`](https://github.com/modelcontextprotocol/ext-skills))**: Maintained by the Skills Over MCP Working Group for discovering and distributing Agent Skills through MCP primitives.

### 4.2 Authorization Hardening

Remote MCP authorization builds on **OAuth 2.1** ([Authorization Security Considerations `2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)):

- **Discovery & incremental consent**: RFC 9728 Protected Resource Metadata + OIDC Discovery 1.0, plus incremental scope consent via `WWW-Authenticate` (SEP-835).
- **CIMD replaces DCR**: Client ID Metadata Documents (SEP-991) are now the standard registration mechanism, and Dynamic Client Registration (DCR) is formally deprecated.
- **Mix-up & secret protection**: Mandatory RFC 9207 `iss` validation (SEP-2468), issuer-bound client credentials preventing cross-AS reuse (SEP-2352), and **URL-mode Elicitation (SEP-1036)** so sensitive third-party credentials and auth flows stay in the browser and never touch the LLM context.

### 4.3 Governance, Cadence, Registry and SDK Tiers

- **Vendor-neutral governance**: On December 9, 2025, Anthropic donated MCP to the **Agentic AI Foundation (AAIF)**, a directed fund under the Linux Foundation ([Announcement](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)). Spec evolution runs through public **SEPs** and Working Groups (SEP-1302).
- **Six-month release cadence**: Under [SEP-3398](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/) (announced Nov 11, 2026), releases target the **last Tuesday of March and September**, starting with `2027-03-30`.
- **Registry & ecosystem scale**: The official [MCP Registry](https://modelcontextprotocol.io/registry/about) (launched Sept 2025) standardizes `server.json` discovery. The official MCP blog confirmed **over 5 billion cumulative SDK downloads**, with more than 4.5 billion in year two alone ([Two Years of MCP Builders](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/)). A third-party tracker ([Scalix Year-End 2026](https://scalix.world/blog/state-of-mcp-ecosystem-yearend-2026/), *unofficial*) reports over 100,000 servers in the registry by year-end, up from under 19,000 in July.
- **SDK Tiers (SEP-1730)**: Tier 1 SDKs must implement the latest spec with a 100% conformance pass rate. As of December 17, 2026—when Swift reached Tier 1—there are **seven Tier 1 SDKs**: **TypeScript, Python, Go, C#, Rust, Ruby and Swift** ([Swift Tier 1 Post](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/)).

---

## 5. MCP Development Techniques and Production Best Practices
{: #mcp-dev-practices}

### 5.1 Tool Design (Design for the Model, Not for REST)

Wrapping REST endpoints 1:1 into dozens of fine-grained tools is the most common anti-pattern ([Anthropic: Writing Effective Tools for AI Agents](https://www.anthropic.com/research/writing-tools-for-agents)):

- **Few, well-scoped, outcome-oriented tools**: Consolidate multi-step REST sequences (fetch issue + linked PR + latest CI failure) into a single high-signal tool like `get_issue_ci_context`.
- **Naming & schemas**: Follow [SEP-986](https://modelcontextprotocol.io/specification/2025-11-25/changelog) naming, JSON Schema 2020-12, tight enums/bounds and clear `.describe()` field docs. Use `registerTool` + `zod/v4` in TypeScript SDK v2 and `MCPServer` + Pydantic type hints in Python SDK v2 so invalid calls fail before reaching your handler.
- **Structured output**: Pair concise human/model-readable `content` with typed `structuredContent` (`outputSchema`) for host applications.
- **Actionable error messages for self-correction**: Per [SEP-1303](https://modelcontextprotocol.io/specification/2025-11-25/changelog), return input validation and business errors as **Tool Execution Errors (`isError: true`)** with concrete recovery hints so the model can fix its own arguments.

### 5.2 Controlling Context and Token Overhead

Every connected tool schema sits in context on every turn. A third-party August 2026 benchmark against `2026-07-28` ([ComputingForGeeks](https://computingforgeeks.com/mcp-vs-rag-vs-agent-skills/), *third-party measurement*) measured **4 live MCP servers (46 tools) consuming 9,722 tokens** up front (211 tokens/tool). Anthropic's own [Advanced Tool Use](https://www.anthropic.com/research/advanced-tool-use) example of five servers (GitHub 35 tools ~26K, Slack 11 tools ~21K, Sentry 5 tools ~3K, Grafana 5 tools ~3K, etc.) exceeds 50K tokens before reading the user prompt. Three mitigations work in practice:

1. **Tool Search / deferred loading (`defer_loading`)**: Load only a lightweight search tool initially and fetch full schemas on demand for the 3–5 tools relevant to the current task.
2. **Code Execution with MCP**: Expose MCP tools as importable modules in a sandboxed filesystem (`./servers/...`) so the agent discovers schemas on demand and filters bulky intermediate payloads in code. In [Anthropic's benchmark](https://www.anthropic.com/research/code-execution-with-mcp), this reduced token usage from **150,000 tokens to 2,000 tokens (98.7% reduction)** and kept 50,000-token transcripts out of model context.
3. **Pagination & truncation**: Always paginate list outputs (`cursor`/`limit`) and cap log/text excerpts.

### 5.3 Testing, Conformance, Stateless Deployment and Observability

- **Testing & conformance**: Use [MCP Inspector](https://github.com/modelcontextprotocol/inspector) during development and run the official **Conformance Suite** in CI to verify `server/discover`, `Mcp-Method`/`Mcp-Name` headers, MRTR `input_required` and `ttlMs` caching.
- **Stateless deployment**: Run `2026-07-28` servers as stateless containers or serverless functions behind standard load balancers; externalize long-running `io.modelcontextprotocol/tasks` state to a database or queue.
- **Observability**: Meter per-tool QPS, P95 latency, error rates and payload sizes directly from `Mcp-Method`/`Mcp-Name` headers at the gateway, correlated via OpenTelemetry trace context.

### 5.4 Security Defenses (OWASP MCP Top 10)

Because MCP connects LLM output directly to external actions, enforce defense-in-depth ([OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/), [MCP Authorization Security Considerations](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)):

- **Tool Poisoning**: Malicious or compromised servers can embed prompt-injection instructions inside tool descriptions ([OWASP MCP Tool Poisoning](https://owasp.org/www-community/attacks/MCP_Tool_Poisoning)). Pin trusted server versions, treat tool metadata as untrusted data and gate sensitive writes with user confirmation.
- **Confused Deputy & no Token Passthrough**: Never forward a client's access token blindly to unrelated downstream APIs, and never let low-privilege users piggyback on a high-privilege shared service account. Always validate token `audience` (RFC 8707) and per-user scopes.
- **Origin validation & least privilege**: Reject invalid `Origin` headers on Streamable HTTP with **HTTP 403 Forbidden** (preventing DNS rebinding); default to read-only tools and split destructive writes into separate scopes behind approval gates.

---

## 6. RAG Frontiers (2025–2026): Beyond the 8 Basic Architectures
{: #rag-frontiers}

Introductory visual guides typically stop at eight basic patterns (Naive, Multi-Query, Hybrid, Self-RAG, CRAG, GraphRAG, Agentic, Multi-Hop) without covering the trade-offs and 2024–2026 advances that determine production quality. This section fills those gaps:

### 6.1 Long Context vs RAG

- **When to skip RAG**: As Anthropic notes in [Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval), if your entire knowledge base is under **200,000 tokens (~500 pages)**, placing it directly in the prompt with prompt caching is often simpler and avoids retrieval misses.
- **When RAG is mandatory**: Multi-million-token corpora cannot fit in any window, and even when content fits, **Context Rot** degrades accuracy. Chroma's July 2025 [Context Rot study](https://www.trychroma.com/research/context-rot) across **18 models** showed performance declining with input length even on trivial tasks, consistent with long-context vs RAG evaluations ([Li et al., 2024](https://arxiv.org/abs/2407.16833); [2026 domain study](https://arxiv.org/abs/2606.20898)). In ComputingForGeeks' 92,072-token corpus (276 chunks), top-5 retrieval costs **1,778 tokens (1.9% of the corpus)** and stays constant as the corpus grows.

### 6.2 Chunking, Embeddings, Metadata Filtering and Access Control

- **Structure-aware & AST chunking**: Split documents on heading/section boundaries and code on AST function/class boundaries while preserving parent headings and file paths.
- **Hybrid dense + sparse retrieval**: Combine dense embeddings with BM25 lexical search via Reciprocal Rank Fusion (RRF, typically `k=60`) so exact error codes, part numbers and API names are never lost. Use Matryoshka embeddings when storage/latency budgets require truncated dimensions.
- **Pre-filtering & document-level ACLs**: Enforce user permissions **before** vector similarity ranking ([Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/)), never as post-filtering, to prevent cross-tenant leakage ([OWASP LLM08:2025](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)).

### 6.3 Contextual Retrieval, Rerankers and Late Interaction (ColBERT)

- **Contextual Retrieval + Reranking**: Prepending a short LLM-generated 50–100 token context summary to each chunk before embedding and BM25 indexing cuts top-20 retrieval failure rates by **49%**, and by **67%** when paired with cross-encoder reranking ([Anthropic](https://www.anthropic.com/news/contextual-retrieval)).
- **Late Interaction (ColBERT)**: [ColBERT](https://arxiv.org/abs/2004.12832) preserves per-token embeddings and scores via MaxSim, bridging bi-encoder speed and cross-encoder precision—especially effective for jargon-heavy technical documentation.

### 6.4 GraphRAG Evolution: LightRAG and LazyGraphRAG

Microsoft's original [GraphRAG](https://arxiv.org/abs/2404.16130) excels at global corpus-level questions via Leiden community summaries, but upfront LLM indexing is costly and the [microsoft/graphrag](https://github.com/microsoft/graphrag) repository is largely in maintenance mode. Two successors address the cost bottleneck:

- **LightRAG** ([Guo et al., 2024](https://arxiv.org/abs/2410.05779)): Uses dual-level (entity + thematic) graph retrieval with incremental updates at far lower token cost.
- **LazyGraphRAG** ([Microsoft Research](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/)): Eliminates upfront LLM summarization altogether, deferring summarization to query time. Microsoft Research reports **indexing costs identical to vector RAG—0.1% of full GraphRAG**—while outperforming vector RAG, RAPTOR and GraphRAG Local/DRIFT at comparable query cost.

### 6.5 Advanced Variants and Multimodal RAG

- **HyDE** ([Gao et al., 2022](https://arxiv.org/abs/2212.10496)): Embeds a hypothetical answer to bridge query/document phrasing gaps (ineffective for proprietary internal identifiers unknown to the LLM).
- **RAPTOR** ([Sarthi et al., 2024](https://arxiv.org/abs/2401.18059)): Builds a recursive summary tree for simultaneous detail and high-level retrieval.
- **Adaptive-RAG** ([Jeong et al., 2024](https://arxiv.org/abs/2403.14403)): Routes simple queries to no/single-shot retrieval and reserves multi-step loops for complex queries.
- **Multimodal RAG (ColPali)** ([Faysse et al., 2024](https://arxiv.org/abs/2407.01449)): Uses a vision-language model to embed full document page images directly with late interaction, bypassing brittle OCR/layout parsing on schematics, waveforms, charts and dense PDF tables.

### 6.6 Agentic Retrieval, Deep Research and Managed Cloud Offerings

- **Search-R1** ([Jin et al., 2025](https://arxiv.org/abs/2503.09516)): Trains LLMs end-to-end with reinforcement learning to interleave reasoning and search calls.
- **Multi-Agent Deep Research**: Anthropic's [Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system) fans out parallel subagents under a lead orchestrator—at roughly **15× the token usage** of standard chat, justifying it only for high-value synthesis.
- **Managed Agentic Retrieval**: Both major clouds productized agentic retrieval: **[Foundry IQ (Azure AI Search)](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview)** performs LLM query planning, parallel subqueries, semantic reranking and cited grounding; **[Amazon Bedrock Managed Knowledge Bases](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/)** (Nov 2026) supports choosing between single-shot and agentic retrieval per request.

### 6.7 Code Retrieval: Why Coding Agents Prefer Grep/AST over Embeddings

Modern coding agents largely favor live lexical/structural search over static vector indexes ([Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents); [LlamaIndex](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents)):

1. **Exact symbols & zero staleness**: `ripgrep`, `glob` and LSP always match the live working tree—even uncommitted edits—whereas vector indexes lag behind every save.
2. **Structural navigation beats semantic similarity**: AST outlines and LSP `go-to-definition`/`find-references` trace true call graphs rather than merely similar-looking code.
3. **Where embeddings still help**: On unfamiliar multi-million-line monorepos where the agent does not know symbol names yet, a lightweight AST-chunked hybrid index can narrow down candidate directories before handing off to `ripgrep`/LSP.

### 6.8 Agent Memory vs Corpus RAG

Corpus RAG is a mostly read-only, permission-scoped evidence store focused on recall and citations. Agent Memory (episodic, semantic, procedural) is a mutable read/write state store whose hardest engineering problem is the **write path**: conflict resolution, decay/eviction and preventing one-off reasoning errors from hardening into permanent memory.

### 6.9 Evaluation, Latency Budgets and Indirect Prompt Injection

- **Evaluation**: Separate retrieval from generation using [RAGAS](https://arxiv.org/abs/2309.15217) (Context Precision, Context Recall, Faithfulness, Answer Relevancy) and [Sufficient Context](https://arxiv.org/abs/2411.06037) diagnostics (inject gold chunks directly to isolate whether failure is retrieval or generation).
- **Cost & latency**: Single-shot hybrid + rerank runs in ~100–500 ms; agentic multi-hop retrieval takes 3–30 seconds with 5–15× token overhead and requires strict `max_steps` and token budgets.
- **Indirect Prompt Injection**: Retrieved documents may embed hostile instructions ([OWASP LLM01:2025](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)). Always fence retrieved text as untrusted data and isolate it from privileged write-capable MCP tools.

---

## 7. MCP vs RAG: Layers, Trade-offs and Decision Guide
{: #mcp-vs-rag}

### 7.1 Layered Architecture: Protocol Wrapping Retrieval

```text
+-------------------------------------------------------------------+
|  Agent / LLM Reasoning Loop                                       |
+---------------------------------+---------------------------------+
                                  |  MCP Protocol Layer (Unified Tools & Auth)
                                  v
        +-------------------------+-------------------------+
        |                                                   |
        v                                                   v
+-------+------------------------+          +---------------+-------+
|  Live Systems / Action MCP     |          |  Knowledge RAG MCP    |
|  - GitHub / Jira / CI / DB     |          |  - Hybrid Search      |
|  - Real-time reads + mutations |          |  - Contextual + Rerank|
+--------------------------------+          |  - ACLs + Citations   |
                                            +-----------------------+
```

### 7.2 Comparison Matrix

| Dimension | RAG | MCP |
|---|---|---|
| **Layer** | Retrieval & grounding algorithm layer | Integration, transport & authorization protocol layer |
| **Token cost model** | **Per-query**, roughly constant as corpus scales | **Fixed per-turn overhead**, scales with loaded tool schemas |
| **Freshness** | Static / near-real-time (bound to indexing pipeline) | **Real-time** (direct API/DB/CLI queries) |
| **Actions / mutations** | None (read-only evidence) | **Full support** (PRs, CI runs, tickets, gated by approvals) |
| **Typical latency** | ~100–500 ms (single-shot) to 3–30 s (agentic) | Dependent on downstream API; stateless HTTP avoids handshake overhead |
| **Primary risks** | Bad chunking, stale index, ACL leaks (LLM08), indirect prompt injection (LLM01) | Context bloat, tool poisoning, confused deputy, unintended write side effects |

### 7.3 Decision Tree

```text
What does the agent need?
  ├─ Mutate external state or read live systems (CI / DB / Issues / Metrics)?
  │     └─► Use MCP (add approval gates and Tasks extension for long-running jobs)
  │
  ├─ Search an active local codebase?
  │     └─► Use Agentic Search (ripgrep + glob + AST/LSP via local stdio MCP or native tools)
  │         └─► Add a hybrid AST index only for coarse discovery across huge unfamiliar monorepos
  │
  └─ Query large unstructured docs / specs / policies / papers?
        ├─ Total corpus < 200K tokens and rarely changes?
        │     └─► Put directly in Prompt + Prompt Caching (skip RAG)
        └─ Total corpus >= 200K tokens or needs strict ACLs & citations?
              └─► Build RAG (Hybrid + Contextual + Rerank + Pre-filter ACL)
                  └─► Expose as a stateless MCP server so every agent reuses it
```

---

## 8. Five Worked Engineering Examples (Diagrams and Code)
{: #worked-examples}

All code snippets below align with the current **Python SDK v2 (`mcp.server.MCPServer`)** and **TypeScript SDK v2 (`@modelcontextprotocol/server` + `zod/v4`)** documentation ([Python SDK Tools Docs](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/servers/tools.md), [TypeScript SDK Tools Docs](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/servers/tools.md)).

---

### Example 1: Internal Design-Doc & Coding-Guideline RAG Exposed as a Stateless MCP Server
{: #example-1-rag-mcp}

- **Scenario**: Thousands of architecture RFCs, coding guidelines and postmortems that every IDE and CLI coding agent should consult with verified citations.
- **Why RAG + MCP**: The corpus exceeds context limits and needs versioned citations (RAG), while exposing it over stateless MCP lets every agent host consume one shared retrieval service (MCP).
- **Pitfalls**: Failing to pre-filter deprecated RFCs; returning full multi-page documents that blow up the coding agent's context.

```text
[Coding Agent / IDE]
        |  MCP (Streamable HTTP, Mcp-Method: tools/call)
        v
+-----------------------------------------------------------+
|  Stateless MCP Server (design-docs-mcp, Python SDK v2)    |
|  Tool: search_engineering_docs(query, component, top_k)   |
|    1. Metadata Pre-filter (status="active", component)    |
|    2. Parallel: BM25 + Contextual Dense Vector -> RRF     |
|    3. Cross-Encoder Reranker (top 40 -> top_k)            |
|    4. Return concise excerpts + doc_id + section URI      |
+-----------------------------------------------------------+
```

```python
from typing import Literal
from pydantic import BaseModel, Field
from mcp.server import MCPServer

mcp = MCPServer("design-docs-rag")

class DocHit(BaseModel):
    doc_id: str
    title: str
    section: str
    source_url: str
    excerpt: str
    score: float

class SearchResult(BaseModel):
    hits: list[DocHit]
    note: str

@mcp.tool()
def search_engineering_docs(
    query: str = Field(description="Specific technical question, guideline name, or error code"),
    component: Literal["all", "compiler", "layout-engine", "agent-harness"] = "all",
    top_k: int = Field(default=5, ge=1, le=10, description="Reranked excerpts to return (max 10)"),
) -> SearchResult:
    """Search active internal design docs, RFCs and coding guidelines.
    Uses BM25 + dense hybrid search with cross-encoder reranking and returns source links.
    """
    filters = {"status": "active"}
    if component != "all":
        filters["component"] = component

    bm25_candidates = run_bm25(query, filters=filters, limit=40)
    dense_candidates = run_dense_vector(query, filters=filters, limit=40)
    fused = reciprocal_rank_fusion(bm25_candidates, dense_candidates, k=60)
    reranked = cross_encoder_rerank(query, fused[:40], top_k=top_k)

    hits = [
        DocHit(
            doc_id=item["doc_id"],
            title=item["title"],
            section=item["heading_path"],
            source_url=item["url"],
            excerpt=item["text"][:600],
            score=round(item["rerank_score"], 4),
        )
        for item in reranked
    ]
    return SearchResult(
        hits=hits,
        note="Active documents only; open source_url if full section context is required.",
    )
```

---

### Example 2: SDLC Agent Wrapping Bug Tracker + CI in a Stateless MCP Server
{: #example-2-sdlc-mcp}

- **Scenario**: A debugging/release agent inspects Jira/GitHub issues, pulls concise tails of failed CI logs, and triggers test reruns behind an approval gate.
- **Why pure MCP (no RAG)**: Ticket state and CI logs change every second and include write actions—indexing them in a vector store adds lag with zero benefit.
- **Pitfalls**: Dumping raw 50 MB CI logs into context; mixing read and write permissions; returning cryptic errors that trap the model in retry loops.

```text
[SDLC Agent Harness]
   |-- read-only tool --> get_issue_ci_context(issue_key)  [Auto-run]
   |-- write tool     --> trigger_ci_rerun(job_id, reason) [Host Approval Gate]
        |  Streamable HTTP (Mcp-Name header for gateway metering & ACLs)
        v
+----------------------------------------------------------------+
|  Stateless MCP Server (sdlc-ops-mcp, TypeScript SDK v2)        |
|  - Aggregates Jira + GitHub PR + last 80 lines of failed CI    |
|  - Returns SEP-1303 isError: true with recovery guidance       |
+----------------------------------------------------------------+
```

```ts
import { McpServer } from '@modelcontextprotocol/server';
import * as z from 'zod/v4';

const server = new McpServer({
  name: 'sdlc-ops-mcp',
  version: '2.0.0',
});

server.registerTool(
  'get_issue_ci_context',
  {
    description:
      'Fetch an issue summary, linked PR status and the last lines (max 80) of the latest failed CI job.',
    inputSchema: z.object({
      issueKey: z
        .string()
        .regex(/^[A-Z]+-\d+$/)
        .describe('Issue key, e.g. EDA-4821'),
      maxLogLines: z
        .number()
        .int()
        .min(10)
        .max(80)
        .default(50)
        .describe('Maximum tail lines from the failed CI log'),
    }),
  },
  async ({ issueKey, maxLogLines }) => {
    const issue = await fetchIssueFromTracker(issueKey);
    if (!issue) {
      return {
        isError: true,
        content: [
          {
            type: 'text',
            text: `Issue ${issueKey} was not found. Verify the project prefix (e.g. EDA- or AGENT-) or call search_issues with keywords.`,
          },
        ],
      };
    }

    const ciSummary = await fetchLatestFailedCiTail(issue.prNumber, maxLogLines);
    const payload = {
      issueKey: issue.key,
      title: issue.title,
      status: issue.status,
      prNumber: issue.prNumber,
      failedJob: ciSummary.jobName,
      errorTail: ciSummary.lines.join('\n'),
    };

    return {
      content: [{ type: 'text', text: JSON.stringify(payload, null, 2) }],
      structuredContent: payload,
    };
  }
);
```

---

### Example 3: Code-Search Agent Routing Between `ripgrep`/AST and Embeddings
{: #example-3-code-search}

- **Scenario**: A coding agent operating on a multi-million-line C++/Python monorepo that needs both surgical edits and orientation in unfamiliar subsystems.
- **Why Agentic Search primary + Embeddings secondary**: Live `ripgrep` + AST/LSP is instant and always reflects uncommitted edits; an AST-chunked hybrid index is invoked only when the agent does not know symbol names yet.
- **Pitfalls**: Fixed-character chunking that slices functions in half and serves stale code after local edits.

```text
User / Agent Code Query
        |
        v
  [Query Router / Agent]
        |
        +--- Known symbol, filename, error string or call chain? ──► Local stdio MCP:
        |                                                            rg_search + ast_outline + lsp_references
        |                                                            (zero index lag, live working tree)
        |
        +--- Conceptual question in unfamiliar subsystem? ─────────► Step 1: Hybrid AST/BM25 code index
                                                                             -> top-5 candidate paths
                                                                     Step 2: Switch to rg_search + file read
```

```python
import subprocess
from pathlib import Path
from mcp.server import MCPServer
from pydantic import Field

mcp = MCPServer("codebase-navigator")
REPO_ROOT = Path("/workspace/monorepo").resolve()

@mcp.tool()
def rg_symbol_search(
    pattern: str = Field(description="Exact symbol, error string, or regex to search"),
    subpath: str = Field(default=".", description="Subdirectory scope to reduce noise"),
    max_matches: int = Field(default=30, ge=1, le=100),
) -> str:
    """Search the live working tree with ripgrep so results always include uncommitted edits."""
    target = (REPO_ROOT / subpath).resolve()
    if not str(target).startswith(str(REPO_ROOT)):
        return "Error: subpath must stay inside the repository root."

    proc = subprocess.run(
        ["rg", "--line-number", "--no-heading", "--max-count", "5", pattern, str(target)],
        capture_output=True,
        text=True,
        timeout=10,
    )
    lines = proc.stdout.splitlines()[:max_matches]
    if not lines:
        return (
            f"No matches for {pattern!r} under {subpath}. "
            "If you do not know the symbol name, call semantic_locate_modules first."
        )
    return "\n".join(lines)
```

---

### Example 4: Customer-Support / Policy Knowledge Base (Contextual Hybrid + Rerank + ACL + Citations)
{: #example-4-policy-rag}

- **Scenario**: Support, legal or security policy KB with dense exception clauses, strict role-based visibility and mandatory section-level citations.
- **Why full RAG pipeline**: Contextual Retrieval preserves exception context, hybrid search captures exact policy codes, cross-encoder reranking promotes exceptions ranked 6–20, and pre-filter ACLs prevent data leakage.
- **Pitfalls**: Taking top-5 without reranking; post-filtering ACLs; skipping RAGAS Faithfulness monitoring.

```text
User Question + Verified Principal (groups / clearance)
        |
        v
+-------------------------------------------------------------+
|  1. Query Guard + ACL Pre-filter (allowed_groups ∩ user)    |
|  2. Contextual BM25 (top 50) + Contextual Dense (top 50)    |
|  3. RRF Fusion (k=60) -> Cross-Encoder Rerank -> Top 8      |
|  4. Score threshold check: top score < cutoff => abstain    |
|  5. Grounded Generation: require [doc_id#section] citations |
|  6. Offline/sampled RAGAS monitoring (Faithfulness/Recall)  |
+-------------------------------------------------------------+
```

```python
def answer_policy_question(question: str, user_groups: list[str]) -> dict:
    # Enforce ACLs before vector/BM25 ranking (pre-filtering), never after
    acl_filter = {"allowed_groups": {"any": user_groups}, "status": "effective"}

    sparse_hits = search_contextual_bm25(question, filters=acl_filter, top_k=50)
    dense_hits = search_contextual_dense(question, filters=acl_filter, top_k=50)
    fused = reciprocal_rank_fusion(sparse_hits, dense_hits, k=60)

    reranked = rerank_cross_encoder(question, fused[:50], top_k=8)
    if not reranked or reranked[0]["score"] < 0.35:
        return {
            "answer": "No sufficient evidence was found in active policies you are authorized to access.",
            "citations": [],
        }

    evidence_block = "\n".join(
        f"[{h['doc_id']}#{h['section']}] {h['text']}" for h in reranked
    )
    return generate_grounded_answer(question=question, evidence=evidence_block)
```

---

### Example 5: Combining MCP and Agentic RAG in a Bounded Technical Research Flow
{: #example-5-agentic-research}

- **Scenario**: Evaluating a complex architectural decision by cross-referencing (1) internal design docs (RAG), (2) live benchmark/bug metrics (Ops MCP), and (3) recent external papers/specs (Web/Paper MCP).
- **Why both**: No single store holds all three evidence types. A lead agent fans out parallel calls over one unified MCP interface under strict step and token budgets.
- **Pitfalls**: Unbounded loops (multi-agent runs can hit 15× normal token cost); eagerly loading all tool schemas; mixing verified internal metrics with unverified external claims.

```text
                    +-------------------------------------+
                    |  Lead Research Agent (Hard Budget)  |
                    |  - Plan subqueries & stop condition |
                    |  - Synthesize cited decision brief  |
                    +---+--------------+--------------+---+
                        |              |              |
         Parallel fan-out (max 3–5 rounds, deferred Tool Search)
                        v              v              v
           +------------+---+  +-------+--------+  +--+---------------+
           | RAG MCP Server |  | Ops MCP Server |  | Web/Paper MCP    |
           | Internal RFCs  |  | Live Perf/Bugs |  | Papers & Specs   |
           +----------------+  +----------------+  +------------------+
```

```ts
interface ResearchStepBudget {
  maxRounds: number;
  maxTokenBudget: number;
}

async function runBoundedTechnicalResearch(
  question: string,
  mcpClient: McpClientLike,
  budget: ResearchStepBudget = { maxRounds: 4, maxTokenBudget: 40_000 }
) {
  const evidence: Array<{ source: string; content: string }> = [];
  let tokensUsed = 0;

  // Round 1: parallel fan-out across internal RAG MCP, live Ops MCP and external papers MCP
  const [internalDocs, benchmarkStats, externalPapers] = await Promise.all([
    mcpClient.callTool({
      name: 'search_engineering_docs',
      arguments: { query: question, component: 'all', top_k: 5 },
    }),
    mcpClient.callTool({
      name: 'query_benchmark_metrics',
      arguments: { topic: question, window_days: 90 },
    }),
    mcpClient.callTool({
      name: 'search_arxiv_papers',
      arguments: { query: question, year_from: 2025, limit: 5 },
    }),
  ]);

  evidence.push(
    { source: 'internal-rag-mcp', content: extractText(internalDocs) },
    { source: 'ops-metrics-mcp', content: extractText(benchmarkStats) },
    { source: 'external-papers-mcp', content: extractText(externalPapers) }
  );
  tokensUsed += estimateTokens(evidence);

  // Follow-up hops only when an explicit evidence gap remains within budget
  for (let round = 2; round <= budget.maxRounds && tokensUsed < budget.maxTokenBudget; round++) {
    const gap = await identifyEvidenceGap(question, evidence);
    if (!gap) break;

    const followup = await mcpClient.callTool({
      name: gap.toolName,
      arguments: gap.arguments,
    });
    evidence.push({ source: gap.toolName, content: extractText(followup) });
    tokensUsed += estimateTokens(followup);
  }

  return synthesizeCitedReport(question, evidence);
}
```

---

## 9. References and Primary Sources
{: #references}

### MCP Specifications, Official Posts and Security
- [MCP Architecture Specification (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/architecture)
- [MCP `2026-07-28` Specification Release Blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/) / [Key Changes (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [MCP Discovery (`server/discover`)](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)
- [MCP `2025-11-25` Key Changes](https://modelcontextprotocol.io/specification/2025-11-25/changelog)
- [MCP Extensions Overview](https://modelcontextprotocol.io/extensions/overview) / [MCP Apps Announcement (2026-01)](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) / [Enterprise-Managed Authorization (2026-06)](https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/) / [MCP Events Extension](https://modelcontextprotocol.io/extensions/events/overview) / [Skills over MCP (`ext-skills`)](https://github.com/modelcontextprotocol/ext-skills)
- [MCP Authorization Security Considerations (`2026-07-28`)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations)
- [MCP Joins the Agentic AI Foundation (2025-12-09)](https://blog.modelcontextprotocol.io/posts/2025-12-09-mcp-joins-agentic-ai-foundation/)
- [A More Predictable Release Cycle for MCP (SEP-3398, 2026-11-11)](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/)
- [Two Years of MCP Builders](https://blog.modelcontextprotocol.io/posts/mcp-turns-two/) / [The Official Swift SDK Reaches Tier 1 (2026-12-17)](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/) / [The MCP Registry](https://modelcontextprotocol.io/registry/about)
- [MCP TypeScript SDK Tools Docs](https://github.com/modelcontextprotocol/typescript-sdk/blob/main/docs/servers/tools.md) / [MCP Python SDK Tools Docs](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/servers/tools.md) / [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
- [Anthropic: Writing Effective Tools for AI Agents](https://www.anthropic.com/research/writing-tools-for-agents) / [Advanced Tool Use](https://www.anthropic.com/research/advanced-tool-use) / [Code Execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)
- [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) / [OWASP MCP Tool Poisoning](https://owasp.org/www-community/attacks/MCP_Tool_Poisoning)
- Third-party benchmarks & trackers: [ComputingForGeeks: MCP vs RAG vs Agent Skills (2026-08)](https://computingforgeeks.com/mcp-vs-rag-vs-agent-skills/); [Scalix: State of MCP Ecosystem Year-End 2026](https://scalix.world/blog/state-of-mcp-ecosystem-yearend-2026/)

### RAG Papers, Systems and Evaluation
- [Anthropic: Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) / [Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system) / [Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Chroma Research: Context Rot (2025-07)](https://www.trychroma.com/research/context-rot) / [Li et al., 2024: Long Context vs RAG](https://arxiv.org/abs/2407.16833) / [Sufficient Context (2024)](https://arxiv.org/abs/2411.06037)
- [ColBERT (Khattab & Zaharia, 2020)](https://arxiv.org/abs/2004.12832) / [HyDE (Gao et al., 2022)](https://arxiv.org/abs/2212.10496) / [RAGAS (Es et al., 2023)](https://arxiv.org/abs/2309.15217) / [RAPTOR (Sarthi et al., 2024)](https://arxiv.org/abs/2401.18059) / [Adaptive-RAG (Jeong et al., 2024)](https://arxiv.org/abs/2403.14403)
- [GraphRAG (Edge et al., 2024)](https://arxiv.org/abs/2404.16130) & [microsoft/graphrag](https://github.com/microsoft/graphrag) / [LightRAG (Guo et al., 2024)](https://arxiv.org/abs/2410.05779) / [LazyGraphRAG (Microsoft Research)](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/)
- [ColPali (Faysse et al., 2024)](https://arxiv.org/abs/2407.01449) / [Search-R1 (Jin et al., 2025)](https://arxiv.org/abs/2503.09516)
- [Foundry IQ / Azure AI Search Agentic Retrieval](https://learn.microsoft.com/en-us/azure/search/agentic-retrieval-overview) / [Amazon Bedrock Managed Knowledge Base Agentic Retrieval (2026-11)](https://aws.amazon.com/blogs/machine-learning/single-shot-and-agentic-retrieval-with-amazon-bedrock-managed-knowledge-base/)
- [LlamaIndex: Lexical vs Semantic Search for Agents](https://www.llamaindex.ai/blog/is-grep-all-you-need-lexical-vs-sematic-search-for-agents) / [Qdrant Filtering](https://qdrant.tech/documentation/concepts/filtering/)
- [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) / [OWASP LLM08:2025 Vector and Embedding Weaknesses](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)
