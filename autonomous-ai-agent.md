# Building a Production-Grade Autonomous AI Agent on Consumer Hardware

> A case study in designing a zero-framework, locally-hosted AI agent that scales from a single laptop to a multi-device distributed system — without sacrificing data sovereignty.

---

## Problem

Enterprise AI agents overwhelmingly depend on cloud APIs. For organizations with strict data sovereignty requirements — defense, healthcare, legal, or simply privacy-conscious individuals — this is a non-starter. The challenge: build a **production-grade autonomous agent** that runs entirely on-premise, on consumer and prosumer hardware, with no data ever leaving the local network.

### Why Existing Frameworks Fell Short

Early iterations used **LangGraph** as the orchestration layer. Within weeks, three fundamental problems emerged:

1. **Opinionated abstractions fought local LLM realities.** Cloud-tuned frameworks assume reliable JSON output, consistent tool-call formatting, and stable generation. Local models (8B-122B parameters) produce malformed JSON, degenerate into repetitive loops, and hallucinate tool schemas. The framework's retry logic was not designed for these failure modes.

2. **Token budget blindness.** Frameworks managed context windows as an afterthought. With a 230K token budget split across RAG, history, system prompts, and output reserves, every token matters. The framework offered no granular control.

3. **Streaming and latency penalties.** Additional abstraction layers added measurable latency to every LLM call. On local hardware where inference is already the bottleneck, this overhead is unacceptable.

### The Goal

Build an agent that:
- Works with models ranging from **8B to 122B parameters**
- Runs on hardware from a single laptop to a 3-device cluster
- Handles local LLM quirks (JSON failures, degeneration, repetition) gracefully
- Maintains sub-15-second latency for simple queries
- Supports air-gapped deployment with zero cloud dependencies

---

## Architecture

### System Topology

The system distributes workloads across three physical devices, each optimized for a specific role:

```mermaid
graph TB
    subgraph ZBook["ZBook Ultra (Host)"]
        BE[FastAPI Backend :9000]
        FE[Next.js 15 Frontend :3000]
        ORCH[Agent Orchestrator]
        EMB[Embedding<br/>bge-m3]
        VLM_Z[VLM<br/>Qwen3-VL-4B]
        HUB[Hub :8090<br/>Reranker / NER / Guard / TTS / OCR]
        DB[(PostgreSQL)]
        VDB[(Qdrant :6335)]
        GRAPH[(Neo4j :7474)]
        CACHE[(Redis :6379)]
    end

    subgraph DGX["DGX Spark x2 (TP=2)"]
        LLM1[Primary LLM<br/>122B FP8 ~32 tok/s]
        VLLM[vLLM Server :30000]
    end

    subgraph D5090["Desktop 5090 (Fallback)"]
        LLM2[Secondary LLM<br/>RTX 5090 32GB]
        GEN[Image / Music Generation]
    end

    FE -->|POST /api/chat + JWT| BE
    BE -->|SSE Stream| FE
    BE --> ORCH
    ORCH --> EMB
    ORCH --> VLM_Z
    ORCH --> HUB
    ORCH -->|Primary| VLLM
    ORCH -->|Fallback| LLM2
    ORCH --> DB
    ORCH --> VDB
    ORCH --> GRAPH
    ORCH --> CACHE

    style ZBook fill:#1a1a2e,stroke:#16213e,color:#e0e0e0
    style DGX fill:#0f3460,stroke:#16213e,color:#e0e0e0
    style D5090 fill:#533483,stroke:#16213e,color:#e0e0e0
```

| Device | Role | Key Specs |
|--------|------|-----------|
| **ZBook Ultra** | Host: orchestration, databases, embedding, vision, hub services | AMD Strix Halo, Vulkan acceleration |
| **DGX Spark x2** | Primary LLM inference (tensor-parallel across 2 units) | 128GB LPDDR5X each, 122B FP8 model |
| **Desktop 5090** | Secondary LLM fallback, generative workloads | NVIDIA RTX 5090 32GB |

### ReAct Pipeline

The agent uses a **single ReAct loop** for all queries — no router, no classifier, no branching logic. The LLM itself decides whether to use tools or respond directly.

```mermaid
flowchart LR
    INPUT[User Input] --> PRE[Preprocessing]

    subgraph PRE_DETAIL["Preprocessing (Parallel)"]
        direction TB
        RAG[RAG Search<br/>Qdrant + Reranker]
        ENT[Entity Extraction<br/>NER via Hub]
        HIST[History Retrieval<br/>Session Context]
    end

    PRE --> PRE_DETAIL

    PRE_DETAIL --> REACT[ReAct Loop<br/>max 10 steps<br/>180K token budget]

    REACT --> DECIDE{LLM Decision}
    DECIDE -->|Use Tool| TOOL[Execute Tool<br/>13 available]
    TOOL --> SANITIZE[Sanitize Result]
    SANITIZE --> REACT

    DECIDE -->|Respond| STREAM[Stream Response<br/>SSE tokens]

    STREAM --> POST[Postprocessing]

    subgraph POST_DETAIL["Postprocessing"]
        direction TB
        SAVE[Session Save]
        ENTITY[Entity Extraction]
        SUMMARY[Summary Trigger]
    end

    POST --> POST_DETAIL
```

### Request Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend (Next.js)
    participant B as Backend (FastAPI)
    participant A as Agent Core
    participant L as LLM (DGX vLLM)
    participant T as Tools
    participant D as Databases

    U->>F: Send message
    F->>B: POST /api/chat (JWT)
    B->>A: Invoke orchestrator

    par Preprocessing
        A->>D: RAG search (Qdrant)
        A->>D: Fetch session history
        A->>D: Entity context (Neo4j)
    end

    loop ReAct (max 10 steps)
        A->>L: Generate (system + context + history)
        L-->>A: Token stream

        alt Tool call detected
            A->>T: Execute tool
            T-->>A: Raw result
            A->>A: Sanitize & truncate
        else Direct response
            A-->>B: Stream tokens
            B-->>F: SSE events
            F-->>U: Render incrementally
        end
    end

    par Postprocessing
        A->>D: Save session
        A->>D: Extract & store entities
        A->>A: Evaluate summary trigger
    end
```

---

## Key Technical Decisions

### 1. Zero-Framework Agent Orchestration

**Decision:** Remove LangGraph entirely (Phase 12). Replace with a custom orchestrator using direct node calls.

**Rationale:** The framework imposed abstractions that conflicted with three hard requirements:
- **Token budget precision.** Each of the 230K tokens in the context window has a cost. The orchestrator allocates budgets per-section (48K RAG, 48K history, 65K output reserve, plus system overhead) and enforces them at the byte level.
- **Local LLM error handling.** When a 35B model emits malformed JSON on tool calls, the recovery path must be immediate and specific — not a generic retry wrapped in three layers of callbacks.
- **Streaming control.** SSE events (`token`, `trace_span`, `trace_done`, `session`, `done`, `error`, `meta`, `tts`) are emitted directly from the orchestrator with zero intermediary buffering.

**Result:** Full control over every token in the pipeline. Debugging went from "which framework callback swallowed my error" to "read the stack trace."

### 2. Router Elimination

**Decision:** Delete `router.py` entirely. Route all queries through a single ReAct path.

**Before:** A classifier LLM call decided which pipeline (simple/complex/tool-use) to invoke. This added a full inference round-trip before any actual work began.

**After:** The main LLM in the ReAct loop autonomously decides on each step whether to invoke a tool or produce a final response. Simple questions get answered in step 1.

```mermaid
graph LR
    subgraph BEFORE["Before: Router Architecture"]
        I1[Input] --> R[Router LLM Call<br/>~8-15s]
        R -->|simple| S[Simple Pipeline]
        R -->|complex| C[Complex Pipeline]
        R -->|tool| T[Tool Pipeline]
    end

    subgraph AFTER["After: Single ReAct Path"]
        I2[Input] --> REACT2[ReAct Loop<br/>LLM decides per-step]
        REACT2 -->|step 1: respond| DONE[Done]
        REACT2 -->|step 1: tool| TOOL2[Tool] --> REACT2
    end

    style BEFORE fill:#2d1b1b,stroke:#4a2020,color:#e0e0e0
    style AFTER fill:#1b2d1b,stroke:#204a20,color:#e0e0e0
```

**Result:** Simple question latency dropped from **101s to 3-13s** — the single most impactful optimization in the project.

### 3. Five-Layer Identity Pollution Defense

Local RAG-augmented agents face a subtle but serious production issue: **identity pollution**. When the agent retrieves documents that contain identity statements from other AI systems (e.g., "I am ChatGPT," "As an AI assistant..."), the local LLM absorbs and echoes those identities.

This is not a theoretical concern. It was observed in production within the first week.

```mermaid
graph TB
    subgraph DEFENSE["5-Layer Identity Defense"]
        L1["Layer 1: Persona Negation<br/>persona.txt explicit negation directives"]
        L2["Layer 2: Session Sanitizer<br/>Identity sentences stripped from summaries"]
        L3["Layer 3: RAG Chunk Filter<br/>Identity-polluted documents blocked before retrieval"]
        L4["Layer 4: Tool Result Sanitizer<br/>Identity content removed before LLM injection"]
        L5["Layer 5: Hub Guard<br/>DeBERTa prompt-injection detection ~10ms"]
    end

    L1 --> L2 --> L3 --> L4 --> L5

    style DEFENSE fill:#1a1a2e,stroke:#16213e,color:#e0e0e0
```

Each layer catches what the previous one misses. The Hub Guard (Layer 5) runs a fine-tuned DeBERTa model for prompt injection detection at approximately 10ms per check — fast enough to run on every turn without perceptible latency.

### 4. Token Budget Management

The agent operates within a **230K total token budget** per turn. Exceeding this silently degrades output quality; wasteful allocation means the LLM operates with insufficient context.

| Segment | Budget | Purpose |
|---------|--------|---------|
| RAG Context | 48K | Retrieved documents from Qdrant |
| Conversation History | 48K | Recent turns + summarized older turns |
| Output Reserve | 65K | Maximum generation length |
| System + Tools | ~30K | Prompts, tool schemas, persona |
| Safety Margin | ~39K | Overhead, postprocessing |

Four dynamic priority modes shift allocation based on query type:

- **Session mode:** Prioritize conversation history over RAG
- **Knowledge mode:** Maximize RAG allocation, compress history
- **History mode:** Full history retention, minimal RAG
- **File mode:** Reserve budget for large file content injection

### 5. Storage Abstraction via 4 Protocol Interfaces

The agent must run on a single laptop (development) and on a multi-service cluster (production) without code changes. This is achieved through four protocol interfaces:

```mermaid
graph TB
    subgraph PROTOCOLS["Storage Protocol Interfaces"]
        SQL[SQLStore Protocol]
        VEC[VectorStore Protocol]
        CACHE_P[CacheStore Protocol]
        GRAPH_P[GraphStore Protocol]
    end

    subgraph LEVEL0["Level 0 — Laptop"]
        SQLITE[SQLite]
        CHROMA[ChromaDB]
        INMEM[InMemoryCache]
        NULLG[NullGraph]
    end

    subgraph LEVEL3["Level 3 — Full Stack"]
        PG[PostgreSQL]
        QD[Qdrant]
        RED[Redis]
        NEO[Neo4j]
    end

    SQL --- SQLITE
    SQL --- PG
    VEC --- CHROMA
    VEC --- QD
    CACHE_P --- INMEM
    CACHE_P --- RED
    GRAPH_P --- NULLG
    GRAPH_P --- NEO

    style PROTOCOLS fill:#16213e,stroke:#0f3460,color:#e0e0e0
    style LEVEL0 fill:#1b2d1b,stroke:#204a20,color:#e0e0e0
    style LEVEL3 fill:#2d1b2d,stroke:#4a2040,color:#e0e0e0
```

| Interface | Level 0 (Laptop) | Level 3 (Enterprise) | Conversions |
|-----------|-------------------|---------------------|-------------|
| **SQLStore** | SQLite | PostgreSQL | 8 auto-dialect conversions |
| **VectorStore** | ChromaDB | Qdrant | Transparent API mapping |
| **CacheStore** | InMemoryCache | Redis | Full Redis API emulation |
| **GraphStore** | NullGraph | Neo4j | PgRelGraph intermediate option |

The SQLStore alone handles 8 automatic dialect conversions (e.g., `AUTOINCREMENT` vs `SERIAL`, `LIKE` vs `ILIKE`, datetime formatting). Code that works on SQLite works on PostgreSQL — verified by running the full test suite against both backends.

### 6. Vulkan Unification

The host machine runs AMD Strix Halo. Benchmarking showed **Vulkan was 2.6x faster than ROCm HIP** for inference on this hardware. Rather than maintaining two acceleration backends, the project standardized on Vulkan for both LLM inference (llama.cpp) and image generation (sd.cpp).

This eliminated an entire class of driver compatibility issues and reduced the acceleration stack to a single dependency.

### 7. N-Tier LLM Fallback

LLM inference is the most failure-prone component: GPU memory pressure, thermal throttling, and vLLM process crashes are routine in long-running local deployments. The system implements a generic N-tier fallback loop:

```mermaid
flowchart LR
    REQ[Inference Request] --> T1{Tier 1: DGX Spark<br/>122B FP8}
    T1 -->|Healthy| R1[Response]
    T1 -->|Unhealthy / Error| HC1[Health Check]
    HC1 --> T2{Tier 2: Desktop 5090<br/>35B Q4}
    T2 -->|Healthy| R2[Response]
    T2 -->|Unhealthy / Error| ERR[Graceful Degradation<br/>Error to User]
```

Each tier runs independent health checks before receiving traffic. Failover is automatic and invisible to the user. The architecture supports adding tiers without code changes — only configuration.

---

## Performance Results

### Latency Improvements

| Scenario | Before | After | Improvement | Key Change |
|----------|--------|-------|-------------|------------|
| Simple question | 101s | 3-13s | **8-34x** | Router elimination |
| Complex analysis | 120s+ | 52s | **2.3x** | Output token minimization |
| Deep research (per query) | 154.6s | 111.6s | **1.4x** | Summary + reflect merge, input dedup |

### Evidence Fetch Optimization

URL rewriting rules dramatically improved evidence retrieval for common sources:

| Domain | Before | After |
|--------|--------|-------|
| blog.naver.com | 0% success | 84% success |
| medium.com | 0% success | 90%+ success |

### System Scale

| Metric | Value |
|--------|-------|
| Test coverage | **1,235 tests** (1,091 agent + 104 backend + 40 frontend) |
| Available tools | **13** (web search, memory, vision, subagent, goal management, deep think/research, and more) |
| Production services | **14 systemd units** |
| Context budget | **230K tokens** per turn |
| Model range | **8B to 122B** parameters |
| Deployment levels | **Level 0** (SQLite on laptop) to **Level 3** (full distributed stack) |

---

## Lessons Learned

### 1. Framework Removal Increased Velocity

Counterintuitively, removing the orchestration framework **accelerated development**. The time previously spent debugging framework internals, working around opinionated abstractions, and reading changelogs for breaking updates was redirected to building features. When every line of the orchestration pipeline is owned code, debugging is reading a stack trace instead of searching GitHub issues.

This does not generalize to all projects. It applies when: (a) the problem space has unusual constraints (local LLM quirks), (b) the team is small enough that framework onboarding cost is irrelevant, and (c) the abstraction layer the framework provides is exactly where most bugs occur.

### 2. Routers Add Latency Without Proportional Benefit

The initial assumption was that routing queries to specialized pipelines would improve quality. In practice, a sufficiently capable LLM (35B+) makes correct tool-use decisions within the ReAct loop itself. The router added a full inference round-trip — 8 to 15 seconds — to classify queries that the main model would handle correctly anyway.

The lesson: measure whether your preprocessing step adds value proportional to its cost. For this system, it did not.

### 3. Identity Pollution Is a Real Production Issue

No documentation or paper prepared us for the severity of identity pollution in RAG-augmented local agents. When your vector database contains thousands of web pages, many include phrases like "I'm an AI assistant" or "As ChatGPT...". The local LLM, especially smaller models, absorbs these identities.

A single defense layer is insufficient. The five-layer approach was built incrementally as each layer proved necessary to catch cases the others missed.

### 4. Storage Abstraction Pays for Itself Immediately

The protocol-based storage interfaces were one of the earliest architectural decisions and one of the highest-ROI. Development happens on SQLite and ChromaDB (zero setup, instant startup). Production runs on PostgreSQL and Qdrant (durability, performance, concurrent access). The same code, the same tests, the same behavior.

The 8 automatic SQL dialect conversions in SQLStore were built incrementally — each one discovered by a test failing on one backend but passing on the other. The test suite runs against both backends in CI.

### 5. Local LLM Quirks Need Dedicated Detection

Cloud APIs produce clean, well-formatted output. Local models do not. Three failure modes required dedicated detection systems rather than generic retry logic:

- **JSON parsing failures:** Models emit JSON with trailing commas, unquoted keys, or truncated output. A dedicated parser with progressive fallback (strict JSON, then relaxed parsing, then regex extraction) recovers most failures without re-inference.
- **Degeneration:** Models sometimes enter loops, repeating the same phrase or sentence. A sliding-window similarity detector identifies this in real-time during streaming and triggers early termination.
- **Repetition across turns:** Without detection, the agent may repeat previous responses verbatim. A cross-turn similarity check flags this before the response reaches the user.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Agent Core** | Python 3.12, custom orchestrator (zero framework) |
| **Backend** | FastAPI, JWT auth, SSE streaming |
| **Frontend** | Next.js 15, React 19, Tailwind CSS, assistant-ui |
| **LLM Inference** | vLLM (DGX Spark, dual TP=2), llama.cpp (Vulkan) |
| **Embedding** | bge-m3 via local service |
| **Vision** | Qwen3-VL-4B (local) |
| **Vector Search** | Qdrant (production), ChromaDB (development) |
| **Graph Database** | Neo4j (entity relationships) |
| **Cache** | Redis (production), InMemoryCache (development) |
| **Relational DB** | PostgreSQL (production), SQLite (development) |
| **Hub Services** | Reranker, NER, Guard (DeBERTa), TTS, OCR |
| **Acceleration** | Vulkan (llama.cpp, sd.cpp), CUDA (vLLM on DGX/5090) |
| **Process Management** | systemd (14 service units) |
| **Testing** | pytest, 1,235 tests across 3 codebases |

---

## Conclusion

This project demonstrates that production-grade AI agents do not require cloud APIs or heavyweight frameworks. With careful architecture — protocol-based storage, single-path orchestration, layered defense, and strict token budgeting — an autonomous agent can run entirely on consumer and prosumer hardware while maintaining the reliability expected of production systems.

The key insight: **the constraints of local deployment (limited compute, unreliable model output, data sovereignty) are not obstacles to work around. They are design drivers that produce a more robust system.** An agent that gracefully handles JSON parsing failures, degeneration, and identity pollution is more resilient than one that assumes perfect model output.

---

*Built with Python 3.12 and a commitment to keeping data where it belongs: on-premise.*
