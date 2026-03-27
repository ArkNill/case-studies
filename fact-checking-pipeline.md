# Building a Production Fact-Checking Pipeline: From 56% to 84% Accuracy

**Domain**: LLM output verification, information integrity
**Timeline**: 2 weeks of iterative development (v4 through v14)
**Scale**: 127,152 claims extracted from 4,481 article summaries
**Stack**: Python 3.12, vLLM, PostgreSQL, asyncio, SearXNG, Serper.dev

---

## Problem

Large Language Models hallucinate. Not occasionally -- routinely, confidently, and in ways that are difficult to detect without external verification. When you use an LLM to summarize thousands of news articles, every summary becomes a potential source of misinformation.

The challenge: build an automated fact-checking pipeline that can verify LLM-generated claims at scale -- 7,500+ articles across multiple domains and languages -- without relying on the same LLM to confirm its own outputs.

### The Self-Reference Trap

The initial prototype (v1) demonstrated the core danger. When asked to verify its own summaries, the model drew 74% of its "evidence" from the source article itself or closely paraphrased versions. It was confirming itself. The system reported near-perfect accuracy while catching almost nothing.

This is the fundamental problem with naive LLM fact-checking: circular reasoning masquerading as verification.

### The "98% vs 56.3%" Wake-Up Call

Version 2 introduced search-based evidence collection and reported **98% accuracy** from a 100-sample manual review. The number looked excellent. It was wrong.

When we developed a proper Ground Truth methodology -- comparing verdicts against human-annotated labels on a statistically representative sample -- actual accuracy was **56.3%**. The gap came from a subtle architectural flaw: the pipeline included the LLM's own `ai_summary` field as context during judging, creating a circular confirmation loop. The model was still, in effect, grading its own homework.

This discovery triggered a complete redesign starting at v3. Every subsequent version was evaluated strictly against Ground Truth, never self-reported metrics.

---

## Architecture

### Pipeline Overview

```mermaid
flowchart LR
    A[Article Summary] --> B[Claim Extraction]
    B --> C{Claim Classification}
    C -->|Verifiable| D[3-Tier Evidence Search]
    C -->|Primary| V1[Auto-Verdict: SUPPORTED]
    C -->|Speculative| V2[Auto-Verdict: NOT_CHECKABLE]
    D --> E[Evidence Fetch]
    E --> F[LLM Judge]
    F --> G[Verdict + Confidence]

    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#bbf,stroke:#333,stroke-width:2px
```

Each article summary enters the pipeline and is decomposed into individual claims. Claims are classified into three categories before any evidence search occurs -- this structural pre-filtering was the single most impactful design decision in the entire project.

### 3-Tier Evidence Architecture

```mermaid
flowchart TD
    Q[Search Query per Claim] --> T1[Tier 1: Site-Scoped Search]
    Q --> T2[Tier 2: Serper.dev Google]
    Q --> T3[Tier 3: SearXNG Self-Hosted]

    T1 -->|Weight 1.0| AGG[Evidence Aggregator]
    T2 -->|Weight 0.8| AGG
    T3 -->|Weight 0.6| AGG

    AGG --> DEDUP[Dedup + Domain Filter]
    DEDUP --> FETCH[Full-Text Fetch via MarkGrab]
    FETCH --> JUDGE[LLM Judge]

    subgraph "Tier 1 - Free, High Precision"
        T1A[site:reuters.com]
        T1B[site:apnews.com]
        T1C[site:domain-specific sources]
    end
    T1 --- T1A & T1B & T1C

    subgraph "Tier 2 - $0.001/query"
        T2A[Google Search API]
    end
    T2 --- T2A

    subgraph "Tier 3 - Free, Self-Hosted"
        T3A[Bing]
        T3B[DuckDuckGo]
        T3C[Brave]
    end
    T3 --- T3A & T3B & T3C

    style T1 fill:#4CAF50,color:#fff
    style T2 fill:#2196F3,color:#fff
    style T3 fill:#FF9800,color:#fff
```

The three tiers run in parallel. Each tier's results carry a trust weight reflecting source reliability:

| Tier | Source | Cost | Trust Weight | Role |
|------|--------|------|-------------|------|
| 1 | Domain-specific site-scoped queries | Free | 1.0 | High-precision results from known authoritative sources |
| 2 | Serper.dev (Google Search API) | $0.001/query | 0.8 | Broad coverage, high relevance |
| 3 | SearXNG (self-hosted) | Free | 0.6 | Bing + DuckDuckGo + Brave aggregation, fallback coverage |

This architecture optimizes for both cost and quality. Tier 1 catches claims that match known authoritative domains at zero cost. Tier 3 provides free broad coverage. Tier 2 fills gaps with paid Google results only when needed. The $50 Serper budget proved sufficient for the entire pipeline run, with 545K credits remaining.

### Per-Claim Parallel Judging

```mermaid
flowchart TD
    A[Article with N Claims] --> S[Claim Splitter]
    S --> C1[Claim 1]
    S --> C2[Claim 2]
    S --> C3[Claim 3]
    S --> CN[Claim N]

    C1 --> J1[Judge Task 1]
    C2 --> J2[Judge Task 2]
    C3 --> J3[Judge Task 3]
    CN --> JN[Judge Task N]

    J1 & J2 & J3 & JN --> |asyncio.gather| AGG[Aggregate Verdicts]
    AGG --> R[Article-Level Result]

    subgraph "vLLM Continuous Batching"
        J1
        J2
        J3
        JN
    end

    style AGG fill:#e1bee7,stroke:#333
```

Each claim is judged independently as a separate LLM inference request. Using `asyncio.gather`, all claims from an article (and across articles) are submitted concurrently. vLLM's continuous batching engine schedules these efficiently on GPU, yielding a **10-20x throughput improvement**: from 108 seconds per article (sequential) down to 5-10 seconds.

---

## Key Technical Decisions

### 1. Claim 3-Classification (The Breakthrough)

The single most impactful decision was classifying claims before judging them. Every claim extracted from a summary falls into one of three categories:

| Category | Definition | Pipeline Action | Example |
|----------|-----------|-----------------|---------|
| **Verifiable** | Factual claims that can be checked against external evidence | Full evidence search + LLM judge | "Revenue grew 23% year-over-year" |
| **Primary** | First-party announcements, direct quotes, product launches | Auto-verdict: SUPPORTED | "The company announced a new API" |
| **Speculative** | Predictions, opinions, forward-looking statements | Auto-verdict: NOT_CHECKABLE | "This could reshape the industry" |

Before this classification existed (v4-v9), the judge attempted to verify every claim equally. Speculative claims would fail verification (no evidence exists for predictions), dragging down accuracy. Primary announcements would trigger expensive searches for information already present in the source.

The classification was introduced in v10 and immediately pushed accuracy from the mid-60s to **86.4%**. The gain came not from better prompts or more evidence, but from recognizing that different types of claims require fundamentally different handling.

### 2. Self-Reference Elimination

The v1 self-reference problem (74% circular evidence) required multi-layered filtering:

- **URL filtering**: Exclude the source article's URL and domain from all search results
- **Search query modification**: Append `-site:{source_domain}` to every query
- **Content deduplication**: Fuzzy matching to catch paraphrased versions of the source

Result: self-referential evidence dropped from **74% to 0.1%**.

### 3. Evidence Text Length: The Largest Single Variable

This was discovered through painful iteration. The impact of evidence truncation on accuracy:

| Evidence Length | Accuracy | Notes |
|----------------|----------|-------|
| 300 characters | 63.4% | v4 -- fatal truncation, insufficient context |
| 800 characters | 65.0% | Marginal improvement |
| Full text | 83.6% | v14 production -- no truncation |

The temptation to truncate evidence is strong: shorter text means faster inference, lower cost, and simpler processing. But the LLM judge needs full context to make accurate verdicts. A 300-character snippet often strips away the qualifying clauses, dates, and numerical context that distinguish a supported claim from a refuted one.

**Rule established**: never truncate evidence text. The cost savings are not worth the accuracy loss.

### 4. Majority Voting: A Cautionary Tale

Version 7 introduced 3x majority voting -- running each judgment three times and taking the majority verdict. In theory, this should reduce noise and improve accuracy.

In practice, it **reduced accuracy from 69.9% to 63.9%**.

The mechanism: when evidence quality is imperfect (ambiguous, partial, or slightly mismatched), the LLM judge tends toward conservative verdicts (NOT_SUPPORTED). Running three copies amplifies this conservative bias -- two out of three judges default to "not enough evidence" even when one judge correctly identified supporting evidence.

Majority voting works when errors are random and independent. When errors are systematically biased in one direction, voting amplifies the bias.

---

## Iterative Improvement Journey

### Version Trajectory

| Version | Accuracy | Key Change | Outcome |
|---------|----------|------------|---------|
| v2 | 56.3% (reported 98%) | Manual review vs Ground Truth | Exposed circular confirmation bias |
| v4 | 63.4% | Evidence truncated to 300 chars | Baseline; truncation identified as fatal flaw |
| v6 | 69.9% / 81.4% same-lang | HeadlessChrome UA fix | Unblocked 48+ domains that rejected bot requests |
| v7 | 63.9% | 3x majority voting | **Regression** -- amplified conservative bias |
| v10 | 86.4% | Claim 3-classification | **Breakthrough** -- structural redesign |
| v12 | 88.0% | Entity 3x matching | Peak accuracy; entity extraction improved evidence relevance |
| v13 | 82.4% | Sentence-level matching | **Regression** -- changed too many variables simultaneously |
| v14 | 83.6% | v12 base + selective v13 features | **Production** -- stability over peak performance |

```mermaid
xychart-beta
    title "Accuracy Trajectory Across Versions"
    x-axis ["v4", "v6", "v7", "v10", "v12", "v13", "v14"]
    y-axis "Accuracy %" 55 --> 95
    line [63.4, 69.9, 63.9, 86.4, 88.0, 82.4, 83.6]
```

### Key Transitions

**v4 to v6 (+6.5%)**: A User-Agent string change. Many news sites block requests from `python-requests` or headless browsers. Switching to a realistic HeadlessChrome User-Agent unblocked 48+ domains, dramatically improving evidence fetch success rates. A trivial code change with outsized impact.

**v6 to v7 (-6.0%)**: The majority voting regression. Detailed above. Reverted immediately.

**v7 to v10 (+22.5%)**: The claim 3-classification breakthrough. The single largest accuracy jump in the project. Structural redesign, not prompt engineering.

**v12 to v13 (-5.6%)**: Changed sentence-level matching, evidence weighting, and prompt structure simultaneously. Impossible to determine which change caused the regression. Led to the "one variable at a time" rule.

**v13 to v14 (+1.2%)**: Rolled back to v12 architecture and selectively re-introduced only the v13 features that could be individually validated. Chose production stability (83.6%) over peak performance (88.0%) because v12's entity matching had edge cases that were not fully characterized.

---

## Results

### Scale

| Metric | Value |
|--------|-------|
| Articles processed | 4,481 summaries |
| Claims extracted | 127,152 total claims |
| Claims per article | ~28 average |
| Evidence searches executed | Tens of thousands across 3 tiers |
| Processing time | 5-10 seconds per article (parallel) |

### Accuracy

| Metric | Value |
|--------|-------|
| Production accuracy (v14) | **83.6%** |
| Peak accuracy (v12) | 88.0% |
| False positive rate | 0.5% (incorrectly marking valid claims as false) |
| Evidence fetch success | 89.7% (up from 62.9% in early versions) |

### Cost

| Resource | Cost | Notes |
|----------|------|-------|
| Serper.dev budget | $50 total | 545K credits remaining after full pipeline run |
| SearXNG | $0 | Self-hosted, free |
| Site-scoped searches (Tier 1) | $0 | Free |
| vLLM inference | $0 marginal | Self-hosted on DGX Spark |
| **Total external cost** | **~$50** | For 127K+ claims verified |

The 3-tier evidence architecture kept costs minimal. Tier 1 (free, high-precision) and Tier 3 (free, broad coverage) handled the majority of queries. Tier 2 (paid Google search) filled gaps selectively.

---

## Lessons Learned

### 1. S% Is Not Accuracy

The percentage of claims marked SUPPORTED (S%) is a distribution metric, not an accuracy metric. A system that marks everything as SUPPORTED has 100% S% and near-zero usefulness. Only comparison against human-annotated Ground Truth labels reveals true accuracy. This seems obvious in retrospect; it was not obvious when v2 reported 98%.

### 2. Structural Redesign Beats Prompt Tuning

The largest accuracy gains came from architectural changes -- claim 3-classification (+22.5%), evidence truncation removal (+20%), User-Agent fixes (+6.5%). Prompt tuning contributed incremental improvements measured in single-digit percentages. When accuracy plateaus, the bottleneck is usually structural, not linguistic.

### 3. Evidence Quality Is the Dominant Variable

The LLM judge is only as good as the evidence it receives. Across all versions, improvements to evidence collection, fetching, and presentation consistently outweighed improvements to the judging prompt itself. Invest in evidence quality before investing in judge sophistication.

### 4. Change One Variable at a Time

The v13 regression (-5.6%) resulted from changing sentence matching, evidence weighting, and prompt structure in a single version. When accuracy dropped, there was no way to isolate the cause. The fix required reverting to v12 and re-introducing changes individually. Experimental discipline matters even in applied engineering.

### 5. Choose Stability Over Peak Performance

Version 12 achieved 88.0% accuracy -- the project peak. Version 14 shipped at 83.6%. The 4.4% gap was a deliberate choice: v12's entity matching had edge cases in cross-language scenarios that were not fully characterized. A production system that performs reliably at 83.6% is more valuable than one that hits 88% on known test data but has unquantified failure modes.

### 6. Majority Voting Has Prerequisites

Ensemble methods like majority voting assume independent, unbiased errors. When the underlying model has a systematic bias (conservative verdicts under ambiguous evidence), voting amplifies the bias rather than correcting it. Validate the independence assumption before adopting ensemble approaches.

### 7. The Biggest Risk Is Believing Your Own Numbers

The v2 "98% accuracy" was internally consistent, reproducible, and wrong. The system was measuring its ability to confirm its own outputs, not its ability to verify facts. Every evaluation metric should include a mechanism for detecting this kind of circular validation. If your fact-checker's first customer is itself, you have a mirror, not a verification system.

---

## Technical Stack

| Component | Technology | Role |
|-----------|-----------|------|
| Language | Python 3.12 | Pipeline orchestration, async I/O |
| LLM Inference | vLLM on DGX Spark | Claim extraction, classification, judging |
| Database | PostgreSQL | Article storage, claim tracking, verdict history |
| Async Execution | asyncio + aiohttp | Parallel evidence fetch and LLM calls |
| Content Extraction | MarkGrab | HTML/PDF to clean markdown for evidence |
| Paid Search | Serper.dev | Google Search API (Tier 2) |
| Free Search | SearXNG (self-hosted) | Bing + DDG + Brave aggregation (Tier 3) |
| Evidence Package | evidence-collector | 3-tier search orchestration, domain classification |

---

## Architecture Decision Records

### ADR-1: Per-Claim vs Per-Article Judging

**Decision**: Judge each claim independently rather than evaluating the article summary as a whole.

**Context**: Per-article judging is simpler and faster (one LLM call per article). Per-claim judging requires claim extraction, individual evidence search, and separate judgment -- significantly more complex.

**Rationale**: Per-article judging masks individual claim failures. An article with 9 correct claims and 1 fabricated statistic would receive a "mostly accurate" verdict, hiding the fabrication. Per-claim granularity catches individual errors and enables precise accuracy measurement.

**Tradeoff**: Higher computational cost and complexity, offset by vLLM continuous batching which makes the marginal cost of additional claims near-zero.

### ADR-2: 3-Tier Evidence vs Single Search Provider

**Decision**: Use three evidence tiers with trust weighting instead of a single search API.

**Context**: A single provider (e.g., Google via Serper) would be simpler to implement and maintain.

**Rationale**: Single-provider dependency creates both cost risk and coverage risk. Tier 1 (site-scoped) provides free, high-precision results for domains where authoritative sources are known. Tier 3 (SearXNG) provides free broad coverage. Tier 2 (Serper) fills gaps. The combination reduced per-query cost while maintaining evidence quality, and the total Serper spend for 127K+ claims was under $50.

**Tradeoff**: More complex orchestration and deduplication logic. Justified by 80%+ cost reduction versus Serper-only approach.

### ADR-3: Production at v14 (83.6%) vs Peak at v12 (88.0%)

**Decision**: Ship v14 at 83.6% accuracy rather than v12 at 88.0%.

**Context**: v12 achieved peak accuracy using entity 3x matching. v14 uses v12 as base with selective v13 improvements, trading peak accuracy for broader robustness.

**Rationale**: v12's entity matching showed uncharacterized edge cases in cross-language evaluation (Korean articles with English evidence). v14's selective feature integration was validated across both language scenarios. In production, predictable behavior across all inputs matters more than peak performance on favorable inputs.

---

*This case study documents an ongoing production system. Accuracy figures are based on Ground Truth evaluation against human-annotated samples. All cost figures reflect actual spend, not estimates.*
