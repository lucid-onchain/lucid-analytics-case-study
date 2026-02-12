# Building a Production Analytics Platform as a Solo Developer with Claude Code and Supabase

*One person, no prior coding experience, five months, and a live system processing 65 million events.*

---

## Abstract

This is a case study about building a production-grade data analytics platform that processes 65M+ on-chain events from an EVM-compatible Layer-1 blockchain. The system ingests events in real time (~900/minute), reconciles 2.5 years of historical data, computes per-entity performance metrics using FIFO cost-basis accounting, and classifies behavioral patterns across 326,000+ entities.

It was built by a solo developer with no prior coding experience, a full-time job, and a family -- using Claude Code as an agentic engineering partner. Development spanned roughly five months (September 2025 through February 2026). The platform is live in production with subscription-based access control.

This document describes the architecture, the role Claude Code played in building it, what worked, what broke, and what the numbers actually look like.

**Who this is for:**
- Solo developers building data-heavy systems
- Teams evaluating agentic development workflows
- Platform engineers designing AI-first schemas

---

## How This Started

The project did not begin with Claude Code. It began with a question and a series of false starts.

The initial idea was straightforward: identify which entities on a blockchain were consistently making good decisions, and surface that as actionable data. The first attempt, in August 2025, was built entirely through ChatGPT -- a single HTML file with inline CSS and JavaScript that tried to be the entire dashboard. It worked as a proof of concept but hit a ceiling almost immediately: the frontend was underwhelming, there was no persistent storage, and the architecture was a dead end.

The second attempt used Lovable, a frontend-focused AI builder. This was a turning point in two ways. First, it showed that the frontend could be genuinely good -- not just functional, but something people would actually use. Second, it introduced Supabase as the backend, which provided PostgreSQL, Edge Functions, and authentication in a single managed platform. For the first time, the project had real infrastructure.

But Lovable could not handle the data complexity. The domain -- blockchain event processing, FIFO cost-basis accounting, multi-source data enrichment -- required reasoning about data pipelines, table relationships, and calculation logic that the tool was not designed for. The early versions produced data that looked plausible but was wrong. The initial reaction was to trust the output. That instinct was the first thing that had to change.

The critical lesson from this period was not about AI capabilities. It was about my role: I cannot delegate understanding. The numbers have to make sense to me, not just to the tool. When the system caught its first real-time event in October 2025 and the derived metrics were clearly wrong, the debugging process -- manually tracing values through the pipeline -- was more educational than any tutorial. It forced a shift from "tell the AI what I want" to "understand the system well enough to know when the AI is wrong."

As the system grew -- more tables, more Edge Functions, more interdependencies -- a new problem emerged. The codebase was managed in my head. There was no version control. Functions were edited directly in the Supabase dashboard. Multiple versions of the same logic existed in different folders. By October 2025, the complexity had outpaced the ability to track it mentally, and forward progress stalled.

That is when Claude Code entered the picture. The initial motivation was not to write more code. It was to organize what already existed. Claude Code could see the full project directory, understand how files related to each other, and help impose structure on what had become unmanageable. It suggested version control through Git -- a tool I had never used -- and helped set up the repository that the project still runs on today.

The shift from "AI that generates code in a chat window" to "AI that operates on your actual codebase" was the inflection point. Everything before it was exploration. Everything after it was engineering.

---

## The Platform: Why Supabase Was Essential

The case study focuses on Claude Code's role, but the platform it runs on deserves equal attention. Supabase was not just a database choice -- it was the architectural decision that made the entire project feasible for a solo developer on a limited budget.

**All-in-one backend.** Supabase provides PostgreSQL, Deno Edge Functions, authentication, Row-Level Security, real-time subscriptions, and cron scheduling (pg_cron) in a single managed platform. There is no separate API server. No separate auth service. No separate job scheduler. Each of these would have required its own infrastructure, deployment pipeline, and maintenance overhead. For me, eliminating that operational surface area was not a convenience -- it was a prerequisite.

**Database-native logic.** The heaviest computation in the system -- FIFO cost-basis accounting, period-only metric aggregation, behavioral classification -- runs as PostgreSQL functions inside the database, not in application code. This means the data never leaves the database for processing. The 25+ daily scheduled jobs are orchestrated through pg_cron, calling PostgreSQL functions directly. This architecture would not have been natural on a platform that treated the database as a dumb store.

**Edge Functions as the glue layer.** The Deno Edge Functions handle what PostgreSQL cannot: RPC calls to blockchain nodes, external API integrations (DexScreener for market data), and computation that exceeds PostgreSQL's statement timeout. They sit between the raw data sources and the database, decoding, validating, and pricing events before they reach storage. Deploying a new function takes one command. There is no container to manage, no CI/CD pipeline to configure.

**The Supabase MCP.** The Model Context Protocol integration allows Claude Code to interact with the Supabase database directly -- inspecting schemas, running queries, checking table statistics, reviewing function definitions -- without me copying and pasting between tools. When debugging a metrics discrepancy, Claude Code can query the actual production data, trace values through function calls, and propose fixes informed by real state rather than assumptions. This closed the loop between "understanding the system" and "changing the system" in a way that dramatically reduced the feedback cycle.

**Cost.** The entire backend -- database, Edge Functions, authentication, cron jobs, real-time subscriptions -- runs on Supabase's Pro plan. Combined with Claude Code, the total monthly infrastructure cost during development was approximately $200. For a system processing 65M+ events with 44 table partitions and 95+ functions, that cost-to-capability ratio would have been unthinkable on traditional cloud infrastructure.

---

## The Supabase MCP in Practice

The Model Context Protocol integration deserves its own section because it changed the nature of the work. The earlier section describes what Supabase provides as a platform. This section describes what happens when Claude Code can interact with that platform directly — querying live data, navigating schemas, and composing analysis in real time.

### The Closed Loop

Without MCP, the workflow for investigating a data issue was: I describe the problem → Claude Code suggests a query → I copy it to the Supabase dashboard → I run it → I paste the results back → Claude Code interprets them → we iterate. Each round trip took minutes. Complex investigations required dozens of cycles.

With MCP, Claude Code reads the schema, composes queries, executes them against the production database, interprets the results, and refines the analysis — all within a single conversation. I ask questions in plain language. Claude Code translates them into SQL, handles the iteration internally, and returns structured findings. When a query fails (wrong column name, missing join), it queries `information_schema` to self-correct and retries without my intervention.

This is not automation. I am present for every step. I ask the questions, I evaluate whether the answers make sense, I redirect when the analysis goes off track. But the mechanical overhead — the copy-paste cycle, the context switching between tools, the time spent remembering column names — is eliminated. What remains is the analytical thinking.

### What This Looks Like in Practice

A concrete example. I asked Claude Code to assess three days of activity patterns across the platform — specifically, whether any assets showed unusual behavior worth investigating. Starting from that single question, and with no pre-built queries or saved reports, the following happened in a single session:

1. **Schema navigation.** Claude Code queried `information_schema` to confirm table structures and column names. Initial queries used incorrect column names (the entity table uses `address`, not `entity_address`). When the queries failed, Claude Code inspected the schema, corrected the column references, and re-executed — three self-correction cycles with no manual copy-paste required.

2. **Parallel multi-table analysis.** Six analytical queries ran in parallel, each joining across multiple tables: the event store (65M+ records), entity profiles (326K records), behavioral classifications, and daily performance summaries.

3. **Anomaly detection.** Volume comparisons against 30-day baselines identified assets with activity spikes. The analysis then cross-referenced those assets against entity tier classifications to determine whether high-performing entities were involved — or whether the activity was driven by new, unproven addresses.

4. **Temporal clustering.** A query designed during the session (not pre-built) identified groups of addresses executing transactions on the same assets within 5-minute windows. One cluster showed 11 addresses with 138 co-occurring transactions at consistent 2-minute intervals — a coordination pattern invisible in aggregate data.

5. **Behavioral cross-referencing.** For each address involved in the anomalies, Claude Code pulled behavioral profiles (activity style, momentum patterns, historical performance) from the classification tables to assess credibility.

6. **Structured synthesis.** The raw query results were synthesized into a structured report: anomaly rankings, behavioral pattern summaries, and confidence annotations based on convergence across multiple analytical dimensions.

The entire sequence — from a one-sentence question to a multi-dimensional anomaly report — took approximately ten minutes. The analysis required no pre-built dashboards, no saved queries, and no prior familiarity with the specific tables involved. Claude Code navigated the schema, composed the queries, and synthesized the results. I asked the questions and evaluated whether the findings were plausible.

### Why This Matters for Solo Development

For a solo developer, this capability changes the economics of analysis. Traditional analytics platforms require either pre-built dashboards (which only answer anticipated questions) or a data team that can compose ad-hoc queries (which requires headcount). MCP creates a third option: an AI collaborator that can navigate your schema and compose analytical queries on demand, guided by human questions.

The same capability applies to system monitoring. During the same session, Claude Code checked pipeline health — queue depths, cron job execution times, scan cursor positions, active database processes — by querying system tables directly. When a scheduled job appeared to have timed out, Claude Code traced the issue through `pg_stat_activity` and `cron.job_run_details` to confirm the root cause, then proposed a fix. That diagnostic workflow — from symptom to root cause to proposed remediation — happened within the conversation, against live production data.

The database is not a black box that the AI writes code against. With MCP, it is an interactive system that the AI can query, understand, and reason about in real time. That distinction is the difference between code generation and system-level collaboration.

---

## The Problem Space

The core challenge was a data engineering problem with financial-grade accuracy requirements.

An EVM-compatible blockchain generates a continuous stream of exchange events -- approximately 900 per minute during normal operation, with historical archives spanning 65M+ events across 2.5 years. Each event represents a value transfer between two assets, with the raw data containing only blockchain-native denominations: token quantities, transaction hashes, block numbers, and addresses.

Turning this into useful analytics required solving several problems simultaneously:

- **Real-time ingestion** of a high-volume append-only event stream, while also reconciling the full historical archive
- **Entity-level attribution** across millions of data points (326,000+ unique entities), each with different activity profiles
- **FIFO cost-basis accounting** requiring exact chronological ordering of every transaction per entity -- partial sells must consume the oldest inventory first
- **Time-windowed aggregation** (1-day, 7-day, 30-day, 90-day, all-time) with different methodologies per window: lifetime windows use full FIFO, while period windows use proportional cost basis for positions opened and closed within the window
- **Behavioral classification** across 7 dimensions, each with multiple levels, evaluated over 3 time windows
- A budget and time envelope that ruled out multi-person teams or managed infrastructure

The core challenge was building a system that could ingest, transform, and analyze high-volume event streams while maintaining per-entity accuracy across multiple time windows -- all within the constraints of a solo developer on a limited budget.

---

## System Architecture

The system is organized into three layers: real-time ingestion, storage and processing, and analytics and classification. All three run on Supabase (PostgreSQL + Deno Edge Functions) with a React/TypeScript frontend deployed on Vercel.

```mermaid
graph TD
    subgraph "Layer 1: Real-Time Ingestion"
        A[RPC Scanner<br/>eth_getLogs + inline enrichment] -->|writes events| B[Event Queue<br/>idempotent on tx_hash + log_index]
        B -->|decode + validate + price| C[Event Processor<br/>USD pricing, LP filtering]
    end

    subgraph "Layer 2: Storage & Processing"
        C -->|insert| D[Event Store<br/>65M+ rows, 44 monthly partitions]
        D -->|DB trigger| E[Metrics Queue<br/>only entities with new activity]
        E -->|FIFO calculation| F[Entity Metrics<br/>326K entities]
        F --> G[Materialized Views<br/>security-definer access]
    end

    subgraph "Layer 3: Analytics & Classification"
        H[25+ Scheduled Jobs<br/>00:10-06:30 UTC daily] -->|aggregate| I[Period Metrics<br/>1d/7d/30d/90d windows]
        H -->|classify| J[Behavioral Patterns<br/>7 dimensions x 3 windows]
        H -->|validate| K[Forward Validation<br/>30-day outcome tracking]
        I --> G
        J --> G
    end

    G --> L[Frontend<br/>React + TypeScript<br/>20 routes, 182 components]
```

### Layer 1: Real-Time Ingestion

The scanner polls blockchain RPC nodes using `eth_getLogs`, processing blocks in adaptive chunks of 20-80 based on event density. New asset pairs are enriched inline via RPC calls (token metadata: symbol, name, decimal precision) before events enter the queue. The event queue enforces idempotency through a UNIQUE constraint on transaction hash + log index, preventing duplicates from scanner restarts or overlapping block ranges.

The event processor decodes raw log data, validates against zero-value edge cases, computes USD pricing through a priority hierarchy (primary asset pairs first, USD-denominated pairs second, cached prices as fallback), and filters out non-user automated operations that would distort entity metrics.

### Layer 2: Storage & Processing

The primary event store holds 65M+ rows across 44 monthly partitions (May 2023 through early 2026). Partitioning was critical -- queries against the full table would exceed the platform's 8-second statement timeout. Nineteen tables have Row-Level Security policies enforcing subscription-based access control.

The metrics engine uses a queue-based architecture: a database trigger fires on each new event, adding only the affected entity to the metrics queue. This means the FIFO cost-basis calculation runs only for entities with new activity -- not all 326,000. The FIFO engine itself runs as a Deno Edge Function with a PostgreSQL function fallback for entities with 3,000+ lifetime events that would exceed Edge Function timeouts.

One architectural discovery worth noting: the platform's API layer enforces a 1,000-row limit on query responses. This limit is silent -- no error, no warning, just truncated results. The workaround was returning JSONB instead of row sets. Since JSONB is a single value (not a set of rows), the row limit does not apply. This pattern is used wherever unbounded result sets are required.

### Layer 3: Analytics & Classification

Twenty-five scheduled jobs run in a sequenced daily pipeline from 00:10 to 06:30 UTC. Sequencing matters -- each job depends on the output of earlier jobs. Period-only metrics must complete before tier assignment, which must complete before behavioral classification, which must complete before trend calculation.

The period-only metric system (currently on its fifth methodology iteration) uses proportional cost basis: for positions opened and closed within a time window, returns equal proceeds minus (assets disposed / assets acquired multiplied by cost). This is distinct from the lifetime FIFO calculation and solves the "legacy position" problem -- an entity that acquired assets two years ago and disposed of them last week should not appear on a 30-day performance ranking.

Behavioral classification covers 7 dimensions (timing precision, momentum patterns, transaction style, hold duration, lifecycle patterns, risk management, consistency), each evaluated across 3 time windows (30-day, 90-day, 365-day), producing 21 classification variants per entity. A forward-validation framework links behavioral snapshots to actual outcomes 30 days later, testing whether the classifications have predictive value.

### Five Key Architectural Decisions

1. **Blockchain-native values as ground truth.** FIFO cost-basis accounting uses on-chain token quantities, not external price feeds. USD is derived secondarily (~82% coverage) and never fabricated where source data is missing.

2. **Dual metric systems.** Lifetime FIFO captures total track record. Period-only metrics capture replicable recent performance. These serve different questions and must never be mixed.

3. **Queue-based metric processing.** Only entities with new activity get recomputed. Processing all 326,000 entities on every cycle would be computationally infeasible at this scale.

4. **JSONB return types to bypass API row limits.** A silent platform constraint that caused months of incorrect calculations before discovery. The fix is architectural: change the return type, not the query.

5. **Materialized views wrapped in SECURITY DEFINER functions.** PostgreSQL does not enforce Row-Level Security on materialized views. Wrapping them in security-definer functions that check subscription status was the cleanest workaround.

Additional diagrams covering the daily pipeline sequence and behavioral classification system are available in [DIAGRAMS.md](./DIAGRAMS.md).

### Screenshots

*Screenshots are from the live system and shown as-is to illustrate data density and system behavior.*

#### Entity Ranking

The ranking system surfaces high-performing entities across configurable time windows with tier-based classification.

![Entity ranking with tier badges and period filters](./images/leaderboard-ranking.png)

#### Behavioral Discovery

The discovery interface exposes behavioral classification as a filtering system — preset patterns, multi-parameter filters, and an educational reference.

![Discovery presets](./images/discover-presets.png)

![Discovery filters](./images/discover-filters.png)

<details>
<summary>Learn tab — behavioral pattern reference</summary>

![Behavioral pattern reference](./images/discover-learn.png)

</details>

#### Entity Detail

The entity detail view combines lifetime performance, period-only metrics, behavioral classification, and position-level breakdowns.

![Entity header and lifetime metrics](./images/wallet-header.png)

![Period-only performance metrics](./images/wallet-period-metrics.png)

![Behavioral profile and classification badges](./images/wallet-behavioral.png)

<details>
<summary>Acuity and Lucidity scores</summary>

![Composite scoring — Acuity and Lucidity](./images/wallet-scores.png)

</details>

<details>
<summary>Performance charts</summary>

![Performance visualization](./images/wallet-charts.png)

</details>

<details>
<summary>Statistics and timeline</summary>

![Detailed statistics](./images/wallet-statistics.png)

</details>

<details>
<summary>Token positions table</summary>

![Position-level breakdown](./images/wallet-positions.png)

</details>

<details>
<summary>Full entity detail — end-to-end view</summary>

![Full entity detail page](./images/wallet_detail.png)

</details>

---

## Real-Time Behavioral Alert Engine

Beyond analytics dashboards, the platform includes a real-time event processing system that monitors the trade stream and evaluates incoming activity against user-defined behavioral rules. This was a distinct engineering challenge from the analytics pipeline — it required low-latency evaluation, reliability guarantees, and noise control at scale.

The architecture follows a **trigger → queue → asynchronous evaluation → delivery** model:

1. **Partition-aware triggers.** A database trigger monitors qualifying trades across 44 monthly partitions and inserts evaluation events into a dedicated queue — without coupling to the ingestion pipeline's performance.
2. **Rule evaluation.** Background workers evaluate each event against user-configured rules: watchlist membership, entity tier thresholds, minimum trade size, side filters, and liquidity floor requirements.
3. **Behavioral enrichment.** Qualifying alerts are enriched at evaluation time with composite scores (current skill rating, long-term consistency rating, behavioral verdict classification) drawn from the analytics pipeline's output.
4. **Consensus and divergence detection.** Cross-entity patterns — multiple high-performing entities acquiring the same asset within a time window, or net skilled sell volume exceeding a threshold — are detected through aggregation queries during evaluation.
5. **Delivery orchestration.** A separate delivery layer handles deduplication (keyed to prevent alert spam across overlapping rules), atomic daily rate caps, exponential retry with backoff, and stale alert expiry. Alerts that age past a configurable window are discarded rather than delivered late.

Key reliability properties:

- **Decoupled from ingestion.** The alert trigger is fire-and-forget — trade processing latency is unaffected by alert evaluation complexity.
- **Idempotent delivery.** Deduplication keys prevent duplicate alerts from scanner restarts or overlapping evaluation cycles.
- **Graceful degradation.** Rate caps, retry limits, and expiry logic ensure the system fails quietly rather than flooding users during high-activity periods.

The system also includes hooks for outcome tracking: alert payloads carry entry price data, establishing the foundation for measuring whether alerts generated by different behavioral profiles lead to different outcomes over time.

Claude Code was used extensively in designing the partition-safe trigger logic, implementing the multi-stage evaluation pipeline, hardening the retry and rate-limiting mechanics, and testing concurrency edge cases across the queue-based architecture.

---

## Why Claude Code Was Critical

This section is the reason this case study exists. The platform could not have been built by a solo developer without prior coding experience using chat-based AI assistance. Claude Code's agentic capabilities -- persistent codebase context, multi-file reasoning, and human-in-the-loop workflows -- were the differentiating factors.

### Persistent Codebase Context

The system comprises 95+ PostgreSQL functions, 44 Edge Functions, 182 frontend components, and a sequenced daily pipeline with 25+ interdependent jobs. Chat-based AI tools lose context between sessions. Claude Code maintained understanding of the full system through comprehensive documentation: a system guide (400+ lines of rules, safety constraints, and architectural decisions), architecture documentation, a complete function map, and behavioral system specifications.

This documentation served a dual purpose. It was the interface between my intent and AI capability -- but it was also the engineering artifact that made the system maintainable by a single person. I could describe a desired change in terms of business logic, and Claude Code could identify which Edge Functions, PostgreSQL functions, cron schedules, database tables, and frontend components needed to change. That identification step -- knowing what to touch across a 95-function system -- is where solo development would otherwise stall.

### Agentic Multi-File Workflows

Refactoring the metrics pipeline was not a single-file task. It meant modifying a Deno Edge Function (the FIFO calculator), updating a PostgreSQL function (the fallback path), adjusting the queue processor's routing logic, verifying the cron schedule's sequencing, and confirming the frontend's data consumption layer would still render correctly. Claude Code could trace the data flow across these layers -- from RPC scanner to event queue to processor to metrics engine to materialized view to API endpoint to React component -- and propose coordinated changes.

This cross-layer reasoning was especially important for debugging. When a metric appeared incorrect on the frontend, the root cause could be in any of six layers. Claude Code could systematically eliminate possibilities by examining the data at each stage.

### Human-in-the-Loop Safety

This is a production system with live data. Every migration on a 65M+ row database, every schema change, every Edge Function deployment required human review. Claude Code proposed; I validated. The system guide includes explicit tables specifying which operations require approval (any DELETE, UPDATE on 100+ rows, ALTER TABLE, Edge Function deployments) and which are safe without it (SELECT queries, schema inspection, adding nullable columns).

This discipline prevented data loss. It also created a natural pace: changes were deliberate, not impulsive. My role shifted from "writing code" to "reviewing proposals and validating outcomes" -- a fundamentally different skill that proved more learnable than programming itself.

### Concrete Examples

**The 65M-row migration.** The original event store was a monolithic 49M-row table (44GB). It needed to be partitioned into 44 monthly partitions for query performance. The migration had to happen with zero downtime on a live system that was ingesting ~900 events/minute. Claude Code helped design a staging table pattern: real-time writes were redirected to a buffer table during the multi-day backfill of historical data into the new partitioned structure. 641,000 records accumulated in the buffer and were merged cleanly after the backfill completed. Total actual downtime for the table swap: 2 minutes. Claude Code generated the partition DDL, the staging buffer logic, and the cutover sequence. I reviewed each step and executed them over three days.

**The silent truncation bug.** The platform's API layer enforced a 1,000-row limit on responses -- silently. No error code, no truncation warning. Entities with more than 1,000 lifetime events had their FIFO calculations silently truncated, producing plausible but incorrect performance metrics. This went undetected for months because the numbers looked reasonable. Claude Code helped trace the data flow from the API call through the FIFO calculation, identifying the exact point where result counts diverged from expected values. The fix -- JSONB return types that bypass the row limit -- was an architectural change, not a code patch.

**The behavioral classification system.** Seven behavioral dimensions, each with multiple classification levels, evaluated across three time windows. A forward-validation framework that snapshots behavioral classifications and links them to actual performance outcomes 30 days later to test predictive value. This system was designed and implemented iteratively through conversation over several weeks. Claude Code maintained the evolving data model, the cron job dependencies, and the frontend display logic simultaneously -- something that would have required a team with shared context in a traditional development environment.

Claude Code was not autocomplete. It was a collaborator that could reason across database schemas, edge function logic, cron job sequencing, and frontend state simultaneously.

---

## The Numbers

| Metric | Value |
|--------|-------|
| Historical events processed | 65M+ |
| Real-time throughput | ~900 events/minute |
| Database tables (with RLS) | 19 core + 44 partitions |
| Edge Functions (Deno runtime) | 44 |
| PostgreSQL functions | 95+ |
| Scheduled jobs | 25+ (sequenced daily pipeline) |
| Frontend components | 182 |
| Frontend routes | 19 |
| Total frontend code | ~38,000 lines TypeScript |
| Behavioral dimensions | 7 patterns x 3 time windows |
| Entity classification coverage | 12,000+ entities (90-day window) |
| Entities tracked | 326,000+ |
| Daily pipeline duration | ~3 hours (00:10-06:30 UTC) |
| Cost-basis methodology versions | 5 (over 5 months) |
| Development timeline | ~5 months |
| Team size | 1 |
| Prior coding experience | None |
| **MCP-Enabled Analysis** | |
| Tables cross-referenced in a single analytical session | 4 (events, entities, behavioral metrics, daily summaries) |
| Schema self-corrections per session (query → inspect → retry) | 2-4 (trending toward 0-1 after naming standardization) |
| Time from question to structured multi-dimensional report | ~10 minutes |

These are not vanity metrics. Each number represents a system constraint that shaped architectural decisions. The 65M row count drove the partitioning strategy. The 326K entity count made queue-based processing mandatory. The 25+ scheduled jobs required careful sequencing to avoid dependency violations. The 5 methodology versions reflect the iterative reality of getting financial calculations correct -- each version fixed an edge case the previous one missed.

---

## What Worked, What Didn't

### What Worked

**Documentation as interface.** The system guide, architecture docs, function map, and behavioral system specification served dual purpose: they gave Claude Code the context it needed to reason about changes, and they gave me a reference for a system too large to hold in memory. The documentation was not overhead -- it was the mechanism that made agentic development possible at this scale.

**Propose-review-deploy workflow.** Every database migration on the live system followed a strict pattern: Claude Code proposed the SQL, explained what it would change, provided rollback SQL, and waited for explicit approval. This discipline prevented data loss on a live production system. It also created a natural audit trail of every structural change.

**Versioning protected functions.** Critical pipeline functions were never modified in-place. The FIFO calculator went from v2 to v3. The period-only metrics went through five versions. Each version could be tested alongside the previous one before cutover. This meant no running pipeline was ever broken by an in-progress change.

**Queue-based architecture.** Decoupling ingestion from processing allowed each layer to operate independently. The scanner could fall behind without losing data (events queue). Metrics could be recalculated without re-ingesting events. This separation was essential for a solo developer who could not monitor all layers simultaneously.

### What Required Intervention

**Semantic naming debt.** A database column named "price" that actually stored total transaction value -- not per-unit price. This mislabeling represented a 400-1400x magnitude error that propagated through the entire metrics pipeline. Months of calculations were based on a wrong assumption embedded in a column name. Claude Code worked with the column as labeled; I had to develop the instinct that the numbers were implausible and trace the discrepancy back to a naming decision made early in development.

**Race conditions in distributed pipelines.** Asset metadata enrichment (symbol, name, decimal precision) takes 2+ minutes for new assets. Event processing ran on a faster cycle. Events processed before their metadata existed were assigned zero values -- and could not be corrected later because idempotency constraints prevented overwrites. The fix required a cleanup process for zero-value records, plus architectural changes to ensure enrichment preceded processing.

**Financial calculation edge cases.** Multi-step transaction routing creates intermediate transfer steps that appear as separate events. Naive processing counted these as independent transactions, creating phantom costs. Each of the 5 methodology versions fixed a class of edge cases the previous one missed. Validation required manual comparison against raw blockchain data.

**Silent platform failures.** The most dangerous class of bugs. API row limits that truncated results without errors. Statement timeouts that returned partial data. These produced plausible but incorrect results -- systems that looked healthy but were silently wrong.

The most dangerous bugs were the silent ones -- systems that returned plausible but incorrect results. Claude Code helped trace these, but I had to develop the instinct for when numbers "felt wrong."

---

## Challenges Deep-Dive

Building a production analytics system on live blockchain data produced a set of engineering challenges that were simultaneously mundane (they exist in any high-volume data pipeline) and specific (the edge cases were shaped by the domain). A brief summary:

- **Silent data truncation** -- the platform API row limit that caused months of incorrect FIFO calculations. No error, no warning, just wrong numbers.
- **Race condition causing zero-value records** -- metadata enrichment timing versus event processing speed, compounded by idempotency constraints that prevented correction.
- **Scanner lag explosion** -- HTTP/2 connection pool exhaustion under load caused exponential backlog growth. Required connection management changes and adaptive chunk sizing.
- **65M-row migration with near-zero downtime** -- staging table pattern to buffer real-time writes during a multi-day historical backfill into a partitioned table structure.
- **Cost-basis methodology evolution** -- five versions over five months. Proportional cost basis for partial sells, route consolidation for multi-step operations, period-only attribution that excludes legacy positions.
- **Semantic naming debt** -- a single misnamed column that created a system-wide magnitude error in financial calculations.
- **Schema as interface** -- when AI becomes a first-class system actor through MCP, inconsistent column naming and undocumented table relationships become an unreliable API. Schema design had to evolve from internal artifact to interface contract.

These were not theoretical problems -- they were production incidents and design insights from a live system with real data, each requiring careful diagnosis and disciplined remediation.

Read the full deep-dive: [CHALLENGES.md](./CHALLENGES.md)

---

## Closing

This project demonstrates what becomes possible when agentic development tooling meets real-world constraints. A solo developer with no prior coding experience built and maintains a production analytics platform that processes 65M+ events, runs 25+ sequenced daily jobs, and has not lost data.

The takeaway is not that AI writes code for you. It is that agentic tooling compresses the feedback loop between "I need to understand how this system works" and "I have a working change ready for review." For a solo developer, that compression is the difference between a project that stalls at complexity and one that ships.

The constraints -- time, experience, budget -- shaped every architectural decision. Queue-based processing exists because a solo developer cannot monitor all layers simultaneously. Versioned functions exist because a solo developer cannot afford to break a running pipeline. Documentation exists because a solo developer needs an external memory system. These were not best practices adopted from a textbook. They were survival mechanisms discovered through necessity.

The documentation that made Claude Code effective is not separate from the engineering. It is the engineering. The system guide, the architecture docs, the function map -- these artifacts are what allow a single person to maintain a system of this complexity. They happen to also be what allow an AI collaborator to reason about it.

The gap between "I have an idea" and "it's running in production" is smaller than it has ever been. The hard part was never the code -- it was the persistence.
