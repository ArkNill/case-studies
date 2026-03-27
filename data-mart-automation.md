# Automated Data Mart Generation with Bipolarization Engine & Semantic Text2SQL

> A case study on replacing manual BI pipeline construction with automated schema classification,
> YAML-declarative mart definitions, and semantically-augmented natural language querying.

---

## Problem

Enterprise BI workflows have a well-known bottleneck: the pipeline from raw data to queryable marts
requires deep institutional knowledge and significant manual effort.

### The 4-Stage Manual Pipeline

In a traditional BI environment, creating a new data mart requires four sequential stages:

1. **Data Source registration** -- catalog tables, define connections
2. **DS View creation** -- join logic, column selection, renaming
3. **Dimension modeling** -- classify tables as dimension or fact, define hierarchies
4. **Cube construction** -- aggregate measures, configure drill paths

Each stage demands a specialized BI engineer who understands both the tooling and the business domain.
End users -- the analysts who actually need the data -- cannot self-serve.

### Cross-Database Complexity

The environment spans **5+ database engines** (PostgreSQL, Oracle, MSSQL, MariaDB, Tibero).
Each engine has its own identifier quoting rules, metadata catalog structure, and SQL dialect.
Migrating or federating across these engines was error-prone and entirely manual.

### The Text2SQL Gap

Natural language to SQL had been attempted before, but results were unreliable. The core issue was
not LLM capability -- it was **lack of context**. Without knowing what columns mean, what business
terms map to which tables, or what data quality issues exist, even the best model produces
incorrect SQL.

---

## Architecture

The system operates on two parallel analysis tracks that converge into a shared classification engine,
followed by automated mart generation and semantic Text2SQL.

### Two-Track Analysis

```mermaid
flowchart LR
    subgraph "Track A: Guided"
        A1[YAML Source Hints] --> A2[SQL Reverse Parsing]
        A2 --> A3[Confident Classification]
    end

    subgraph "Track B: Autonomous"
        B1[Schema Metadata] --> B2[Data Profiling]
        B2 --> B3[Elimination-Based Classification]
    end

    A3 --> BP[Bipolarization Engine]
    B3 --> BP
    BP --> MG[Mart Generation]
    MG --> T2S[Text2SQL]
```

**Track A (Guided)** uses YAML source hints and SQL reverse parsing to produce high-confidence
classifications. This is the path for known data warehouses where source lineage is available.

**Track B (Autonomous)** relies solely on schema metadata and statistical data profiling. It uses
an elimination-based approach -- identify what is clearly a dimension, and what remains is likely fact.
This path handles unknown or undocumented databases.

Both tracks feed into the **Bipolarization Engine**, which resolves conflicts and produces final
table classifications.

### 5-Layer Semantic Architecture

The semantic layer is what makes Text2SQL work. It is built incrementally, with each layer adding
richer context for query generation.

```mermaid
flowchart TB
    L1["Layer 1: Schema Metadata\n(automatic, information_schema)"]
    L2["Layer 2: Schema Descriptions\n(LLM-generated + template fallback, 151 entries)"]
    L3["Layer 3: Business Glossary\n(auto-generated + manual, 93 terms)"]
    L4["Layer 4: Data Caveats\n(7 auto-detection patterns, 24 warnings)"]
    L5["Layer 5: Query Patterns\n(feedback loop accumulation)"]

    L1 --> L2 --> L3 --> L4 --> L5

    L5 -->|"Assembled Context"| T2S[Text2SQL Prompt]
```

| Layer | Source | Count | Purpose |
|-------|--------|-------|---------|
| 1 - Schema Metadata | `information_schema` (automatic) | All tables/columns | Structure, types, constraints, FKs |
| 2 - Schema Descriptions | LLM-generated + template fallback | 151 entries | Human-readable column/table explanations |
| 3 - Business Glossary | Auto-generated + manual additions | 93 terms | Domain term -> table.column mapping |
| 4 - Data Caveats | 7 auto-detection patterns | 24 warnings | NULL ratios, orphan FKs, skewed distributions |
| 5 - Query Patterns | Feedback loop from successful queries | Accumulates | Proven SQL patterns for common questions |

Layers 1-4 are generated automatically on first scan. Layer 5 grows organically as users query the system.

### End-to-End Flow

```mermaid
flowchart TB
    subgraph Sources["Multi-DB Sources"]
        PG[(PostgreSQL)]
        ORA[(Oracle)]
        MS[(MSSQL)]
        MA[(MariaDB)]
    end

    subgraph Engine["Classification & Generation"]
        SCAN[Schema Scanner] --> PROFILE[Data Profiler]
        PROFILE --> BIPOLAR[Bipolarization Engine]
        BIPOLAR --> CLASSIFY{FACT / DIM / BRIDGE / LOG}
        CLASSIFY --> YAML_DEF[YAML Mart Definitions]
        YAML_DEF --> GEN[Mart Generator]
    end

    subgraph Semantic["Semantic Layer"]
        DESC[Descriptions L2]
        GLOSS[Glossary L3]
        CAVEAT[Caveats L4]
        PATTERNS[Patterns L5]
    end

    subgraph Query["Text2SQL"]
        NL[Natural Language] --> SEARCH[Semantic Search]
        SEARCH --> PROMPT[Prompt Assembly + DDL]
        PROMPT --> LLM[LLM Generation]
        LLM --> SAFE[Safety Gate]
        SAFE --> EXEC[Execute & Return]
    end

    Sources --> SCAN
    GEN --> TARGET[(PostgreSQL Target)]
    DESC & GLOSS & CAVEAT & PATTERNS --> SEARCH
    TARGET --> EXEC
```

---

## Key Decisions

### 1. Bipolarization Engine: Core Innovation

The central insight is a negative-space classification strategy:

> **"Eliminate dimensions first; what remains is fact."**

Direct classification ("is this table a fact?") is unreliable because fact tables vary enormously
in structure. Dimensions, however, share strong structural patterns. By identifying dimensions with
high confidence and treating the remainder as fact candidates, classification accuracy improves
significantly.

#### DIM Signals (7 patterns)

| Signal | Weight | Rationale |
|--------|--------|-----------|
| `id` + `name`/`label` column pattern | 3.0 | Classic surrogate key + descriptor = lookup table |
| Low row count (< median / 10) | 2.5 | Dimensions are small reference sets |
| Referenced by >= 2 foreign keys | 3.0 | Multiple tables pointing here = shared dimension |
| Low-cardinality text columns > 50% | 2.0 | Categorical data dominates dimensions |
| Self-referencing FK (hierarchy) | 2.5 | Parent-child = hierarchical dimension |
| UNIQUE VARCHAR constraint | 1.5 | Natural key constraint = code/lookup table |
| Column name patterns: `_cd`, `_code`, `_type`, `_status` | 1.5 | Naming conventions reveal intent |

#### FACT Signals (6 patterns)

| Signal | Weight | Rationale |
|--------|--------|-----------|
| FK outgoing >= 2 | 3.0 | Multiple references out = joins to dimensions |
| High row count (> median * 10) | 3.0 | Transaction/event tables are large |
| Numeric column ratio > 40% | 2.5 | Measures are numeric |
| Measure name patterns: `_amt`, `_qty`, `_count`, `_total` | 2.0 | Naming conventions reveal measures |
| Date/timestamp column exists | 1.5 | Facts are time-stamped events |
| Composite index/constraint | 1.5 | Multi-column keys = intersection of dimensions |

#### Scoring Formula

```
ratio = fact_score / (fact_score + dim_score)
```

| Ratio | Classification | Confidence |
|-------|---------------|------------|
| > 0.65 | FACT | HIGH |
| < 0.35 | DIMENSION | HIGH |
| 0.35 - 0.65 | AMBIGUOUS | Flagged for human review |

#### Special Case Detection

Beyond the binary FACT/DIM classification, two structural patterns are detected independently:

- **BRIDGE tables**: <= 3 columns AND >= 2 foreign keys. These are many-to-many junction tables
  that connect dimensions but hold no measures.
- **LOG tables**: `_log` or `_hist` suffix. These are temporal audit tables that may resemble facts
  structurally but serve a different analytical purpose.

### 2. Text2SQL with Semantic Layer

The Text2SQL pipeline follows a retrieve-then-generate pattern, where the semantic layer provides
the retrieval context.

```mermaid
sequenceDiagram
    participant User
    participant Search as Semantic Search
    participant Assembly as Prompt Assembly
    participant LLM
    participant Safety as Safety Gate
    participant DB as Database

    User->>Search: Natural language question
    Search->>Search: Match against descriptions,<br/>glossary, caveats
    Search->>Assembly: Relevant schema context
    Assembly->>Assembly: Compose DDL + semantic<br/>context + question
    Assembly->>LLM: Assembled prompt
    LLM->>Safety: Generated SQL
    Safety->>Safety: Validate against rules
    Safety->>DB: Execute (if safe)
    DB->>User: Results (max 1,000 rows)
```

#### Safety Controls

Every generated SQL statement passes through a multi-layer safety gate before execution:

| Control | Detail |
|---------|--------|
| Statement type | SELECT only; all others rejected |
| Keyword blocklist | 11 forbidden keywords (DROP, DELETE, INSERT, UPDATE, ALTER, CREATE, TRUNCATE, GRANT, REVOKE, EXECUTE, MERGE) |
| Row limit | Hard cap at 1,000 rows |
| Cost threshold | EXPLAIN plan cost must be < 100,000 |
| Dry-run validation | EXPLAIN is executed before the actual query |

#### The Semantic Layer Insight

> **"SQL generation accuracy depends on semantic layer quality, not LLM capability."**

This was the most significant finding of the project. Swapping LLM providers (local vLLM, Claude,
GPT) produced marginal differences. But enriching the semantic layer -- even by 5-10 manual glossary
entries -- moved accuracy from 90% to 100%.

| Configuration | Text2SQL Success Rate |
|--------------|----------------------|
| Raw DDL only (no semantic layer) | ~60% |
| Auto-generated glossary (bootstrap) | 90% |
| + 5-10 manual glossary entries | 100% |

The auto-generated glossary gets the system to a usable state immediately. Domain experts then
contribute the final precision through targeted manual entries -- a far smaller effort than writing
SQL themselves.

### 3. YAML-Declarative Mart Definitions

Every mart is defined in YAML. Adding a new mart requires zero code changes.

```yaml
# Example mart definition (simplified)
mart:
  name: story_daily_summary
  source_schema: hackernews
  description: "Daily aggregation of HN stories with score distributions"
  refresh:
    strategy: hash     # SHA-256 change detection
    ttl: 6h            # Also refresh if older than 6 hours
  dimensions:
    - table: hn_story_type
      join: "s.type_id = t.id"
  facts:
    - table: hn_stories
      alias: s
      measures:
        - column: score
          aggregations: [sum, avg, max, count]
        - column: descendants
          aggregations: [sum, avg]
  filters:
    - "s.dead = false"
    - "s.deleted = false"
```

Key design choices:

- **SHA-256 hash change detection**: The system hashes the source query results. If the hash matches
  the last build, the mart is not regenerated. This avoids unnecessary computation while ensuring
  freshness.
- **TTL-based refresh**: Spring Scheduler triggers periodic checks. The combination of hash + TTL
  means marts are rebuilt only when source data actually changes, but never stale beyond the TTL
  window.
- **14 marts in production**: 9 analytics marts from the primary data warehouse, plus 5 Hacker News
  demo marts for public demonstration.

### 4. Multi-Database Support

The system reads from multiple database engines but always writes to PostgreSQL as the unified
target.

```mermaid
flowchart LR
    subgraph "Read-Only Connectors"
        PG[PostgreSQL<br/>double-quote identifiers]
        ORA[Oracle<br/>double-quote identifiers]
        MS[MSSQL<br/>bracket identifiers]
        MA[MariaDB<br/>backtick identifiers]
        TB[Tibero<br/>planned]
    end

    subgraph "Engine"
        META[Metadata Adapter<br/>per-engine catalog queries]
        SCAN[Schema Scanner]
    end

    subgraph "Output"
        TARGET[(PostgreSQL 17.4<br/>Unified Target)]
    end

    PG & ORA & MS & MA --> META
    META --> SCAN
    SCAN --> TARGET
```

Each connector handles:
- **Identifier quoting**: PostgreSQL/Oracle use double quotes, MSSQL uses brackets, MariaDB uses
  backticks
- **Metadata source adaptation**: Each engine exposes schema metadata differently
  (`information_schema` vs. `ALL_TAB_COLUMNS` vs. `sys.columns`)
- **Type mapping**: Engine-specific types are normalized to PostgreSQL equivalents on output

### 5. JPA + MyBatis Hybrid

The persistence layer uses a deliberate hybrid strategy:

| Concern | Technology | Rationale |
|---------|-----------|-----------|
| Entity CRUD, relationships | JPA / Hibernate 7.2 | Type-safe, generated queries for standard operations |
| Dynamic mart SQL generation | MyBatis | Complex, runtime-constructed queries that would fight an ORM |
| Text2SQL execution | Raw JDBC | User-generated SQL cannot go through an ORM layer |

This avoids the common antipattern of forcing complex analytical queries into JPA's Criteria API
or native query strings. MyBatis handles the dynamic SQL generation where query structure itself
varies at runtime, while JPA handles the predictable CRUD operations cleanly.

---

## Results

### Quantitative Outcomes

| Metric | Value |
|--------|-------|
| Operational marts | 14 (9 analytics + 5 HN demo) |
| Total rows processed | 47.4M (6M stories + 41M comments) |
| Auto-generated descriptions | 151 entries |
| Auto-generated glossary terms | 93 terms |
| Auto-detected data caveats | 24 warnings (7 detection patterns) |
| Text2SQL accuracy (bootstrap) | 90% |
| Text2SQL accuracy (with manual glossary) | 100% |
| Test coverage | 131 tests |
| CLI commands | 16 |
| Development timeline | 8 days (Phase 0-8, design to production) |

### Timeline Breakdown

```mermaid
gantt
    title Development Phases (8 Days)
    dateFormat X
    axisFormat %s

    section Foundation
    Phase 0 - Design & Schema        :done, p0, 0, 1
    Phase 1 - Multi-DB Connectors     :done, p1, 1, 2

    section Classification
    Phase 2 - Schema Scanner           :done, p2, 2, 3
    Phase 3 - Bipolarization Engine    :done, p3, 3, 4

    section Generation
    Phase 4 - Semantic Layer (L1-L4)   :done, p4, 4, 5
    Phase 5 - YAML Mart Definitions    :done, p5, 5, 6

    section Query
    Phase 6 - Text2SQL Pipeline        :done, p6, 6, 7
    Phase 7 - Safety & Validation      :done, p7, 6, 7

    section Production
    Phase 8 - HN Demo & CLI            :done, p8, 7, 8
```

### What Changed for End Users

**Before**: Analysts submit a ticket requesting a new report. A BI engineer spends 1-3 days
modeling the mart, building the cube, and deploying it. The analyst waits.

**After**: Analysts ask questions in natural language. If the mart exists, they get answers in
seconds. If a new mart is needed, a YAML definition is added and the system generates it
automatically -- no BI engineer required for standard patterns.

---

## Lessons Learned

### 1. Eliminate First, Confirm Second

Bipolarization -- classifying by elimination rather than direct identification -- proved far more
reliable than attempting to directly classify tables as FACT or DIMENSION. Dimension tables share
strong structural invariants (small, referenced, categorical). Fact tables are diverse and
inconsistent in structure. Starting from the consistent side and working toward the inconsistent
side reduced misclassification significantly.

### 2. Semantic Layer Quality Outweighs LLM Capability

The single biggest lever for Text2SQL accuracy was not the choice of language model but the quality
of the semantic layer fed into the prompt. A smaller, cheaper model with rich context outperformed
a larger model with raw DDL. This has direct cost implications: invest in metadata, not in larger
models.

### 3. Auto-Generation Gets You to 90%

The auto-generated glossary, descriptions, and caveats bootstrap a usable system with zero human
effort. But the final 10% -- the ambiguous business terms, the domain-specific join logic, the
unstated conventions -- requires domain expertise. The system is designed so that this 10% is a
small, targeted manual effort rather than a ground-up construction.

### 4. YAML-Declarative Approach Eliminates Deployment Friction

When adding a new mart requires editing a YAML file rather than writing code, the barrier drops
dramatically. Non-engineers can propose mart definitions. Version control tracks all changes.
SHA-256 hash detection means the system self-manages refresh without manual triggers.

### 5. JPA + MyBatis Is a Practical Hybrid

Dogmatic adherence to a single persistence technology creates friction. JPA excels at typed CRUD
operations. MyBatis excels at dynamic SQL where the query structure itself is variable. Using both,
each in its strength zone, produced cleaner code than forcing either to handle the other's domain.

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Language | Kotlin | 2.2 |
| Framework | Spring Boot | 4.0.2 |
| ORM | JPA / Hibernate | 7.2 |
| Dynamic SQL | MyBatis | -- |
| Frontend | Next.js + React | 16 / 19 |
| Primary Database | PostgreSQL | 17.4 |
| Vector Search | Qdrant | (optional, for semantic search) |
| LLM Backend | vLLM | (optional, local inference) |
| Source Databases | PostgreSQL, Oracle, MSSQL, MariaDB | Multiple versions |

---

*Built as part of the QubicAI project -- an automated DM and Text2SQL solution designed to
democratize data warehouse access.*
