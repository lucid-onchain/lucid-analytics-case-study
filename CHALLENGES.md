# Production Challenges: A Deep-Dive

**Seven real incidents from building and operating a high-volume analytics platform**

These are post-mortems from a live system that processes 65M+ on-chain events from an EVM-compatible blockchain. The platform ingests ~900 events per minute, computes entity-level performance metrics using FIFO cost-basis accounting, and ranks addresses by historical returns. It was built and operated by a solo developer, running on Supabase (PostgreSQL + Edge Functions) with a React frontend deployed on Vercel.

Every incident described here happened in production. Some persisted for months before discovery.

---

### Challenge 1: Silent Data Truncation

**Symptom:** High-activity entities — addresses with thousands of lifetime transactions — showed suspiciously low performance metrics. The numbers weren't obviously wrong. They were plausible, just consistently underwhelming for entities that manual inspection revealed to be highly active.

**Investigation:** Comparing raw transaction counts against the data reaching the FIFO engine exposed the discrepancy. Entities with 3,000+ transactions were having their cost-basis calculations run against exactly 1,000 records. Every time.

**Root Cause:** The platform enforces a project-level `max-rows` configuration of 1,000 on all API responses. This constraint is applied by PostgREST at the infrastructure layer, and it overrides the client-side `.limit()` parameter entirely. A call to the Supabase JS client with `.limit(150000)` returns 1,000 rows with a 200 OK status. No error. No warning. No header indicating truncation.

The constraint applies not only to direct table queries but also to RPC functions returning `SETOF <table>` — PostgREST treats the returned rows identically to a table query and enforces the same ceiling. Compounding the issue, the transaction table uses UUID primary keys, which do not sort chronologically. The 1,000 rows returned were not the most recent — they were an arbitrary subset. The FIFO engine processed them as if they were complete, producing calculations that were internally consistent but based on a fraction of the actual data.

This went undetected for months. The system was confidently wrong.

**Fix:** RPC functions returning `JSONB` instead of `SETOF` bypass the row limit entirely. A JSONB return value is a single datum, not a result set, so PostgREST's row limit does not apply. A new function was created that aggregates all transaction records into a JSONB array server-side and returns the complete dataset in one response. This resolved the issue for approximately 2,000 entities whose lifetime transaction counts exceeded the platform ceiling.

**Lesson:** Platform constraints that produce no errors are the most dangerous class of bug. The API returned a well-formed response. The calculations ran to completion. The output looked reasonable. Silent truncation transforms a data platform into a fiction generator.

---

### Challenge 2: Race Condition — Zero-Value Records

**Symptom:** Newly added assets on the exchange consistently showed transactions with zero-value amounts — zero token quantities, zero USD values. The records existed, but contained no usable data.

**Investigation:** The zero-value records correlated perfectly with assets whose data pairs had been registered within the previous few minutes. Established assets were unaffected.

**Root Cause:** The pipeline had two asynchronous processes: pair metadata enrichment (which fetched token decimals and pricing data via RPC calls, taking 2+ minutes per batch) and event processing (which decoded and priced transactions). These ran independently. When a new exchange pair appeared, enrichment was queued but had not yet completed. Events referencing that pair entered the processing stage before metadata existed. Without token decimals, the processor could not calculate quantities. Without pricing data, it could not calculate USD values. Records were written with zeros across the board.

An idempotency constraint — a UNIQUE index on transaction hash plus log index — meant these zero-value records could not be corrected by reprocessing. The INSERT would hit a conflict. The corrupted records had to be explicitly identified and deleted before the events could be reprocessed with the now-available metadata.

**Fix:** The pipeline was restructured so that pair enrichment occurs inline during the scanning phase, before events enter the processing queue. New pairs are enriched via RPC during the scan itself. Failures are queued for asynchronous retry, but the common case — a new pair appearing for the first time — is handled synchronously before any associated events are queued for processing. This eliminated the race condition at the source rather than attempting detection and recovery after the fact.

**Lesson:** Fix race conditions by enforcing ordering, not by building recovery mechanisms. Recovery implies the damage has already been written. A staging buffer that holds events until their dependencies are satisfied is simpler and more reliable than a system that writes bad data and tries to repair it later.

---

### Challenge 3: Scanner Lag Explosion

**Symptom:** The real-time scanner fell 2,059 blocks behind the chain head — approximately 5.7 hours of data at 10-second block times. The gap was widening, not closing.

**Investigation:** RPC node logs showed connection pool exhaustion. The scanner was configured for 60 concurrent HTTP/2 connections, which exceeded what the node could sustain under load. But the concurrency setting alone did not explain the cascading failure.

**Root Cause:** Two bugs interacted to create a feedback loop. First, when any single batch within a scan execution failed due to a connection error, the entire execution was marked as failed. Zero blocks were recorded as processed, even if 90% of batches succeeded. This meant the scanner kept re-requesting the same block range, falling further behind with each cycle.

Second, a bug in the event processor was discovered during investigation: events that failed processing due to transient errors (missing metadata, timeout, connection reset) were being marked as `processed=true`. The processor's assumption was that if it could not process an event, the event itself was invalid. In reality, the events were valid — the processing infrastructure was temporarily unavailable. Those events were permanently lost.

**Fix:** The resolution required four changes. RPC concurrency was reduced from 60 to 12 connections. Per-batch error isolation was added so that one failed batch does not abort the entire execution — successfully processed batches are recorded regardless. The event processor was modified to track attempt counts instead of marking failures as processed, with an async retry queue for events that fail transiently. Block gap detection was added to alert when expected blocks are missing from the sequence.

**Lesson:** Reduce concurrency before optimizing throughput. A system that reliably processes 12 requests per cycle outperforms one that attempts 60 and fails half. The failure mode matters more than the success rate — a system that loses data on failure will eventually lose data.

---

### Challenge 4: 65M-Row Migration with Zero Downtime

**Symptom:** Database CPU was spiking to 96% during routine queries against the main transaction table — 49M rows, 44GB, stored as a single unpartitioned heap.

**Investigation:** Query plans confirmed sequential scans on time-range queries that should have been index-efficient. The table had grown past the point where B-tree indexes on timestamp columns were effective. The solution was partitioning by month, which would create 44 partitions spanning May 2023 through early 2026.

**Root Cause:** This was not a bug — it was an architectural constraint that had been deferred. The original table was created without partitioning because the initial dataset was small. By the time performance degraded, the table was too large to partition in place without extended downtime, and the system was processing ~900 events per minute with paying subscribers.

**The approach:** A new partitioned table structure was created alongside the existing table. Historical data was re-ingested from the original blockchain source rather than copied row-by-row from the old table. This was a deliberate choice: re-ingestion allowed applying improved processing logic (including the route consolidation fixes from V2) to historical data, ensuring consistency.

The complication was concurrency. Real-time writes and backfill writes targeting the same partitioned table produced deadlocks. The solution was a staging table pattern: the real-time pipeline was redirected to write to a temporary buffer table during the backfill. Historical data was processed into the new partitioned table over approximately four days. After the backfill completed, 641K buffered records from the staging table were merged into the partitioned table. The final step — renaming the old table to an archive name and the new table to the production name — required 2 minutes of actual downtime.

65M transactions processed over four days. 641K real-time records buffered and merged. Zero data loss, confirmed by record count reconciliation across all partitions.

**Lesson:** Plan for lock contention when running bulk operations alongside real-time writes. The staging table pattern adds architectural complexity, but it eliminates the "stop the world" problem. For a live system, 2 minutes of downtime after 4 days of migration is an acceptable tradeoff.

---

### Challenge 5: Cost-Basis Methodology Evolution — Five Versions

**Symptom:** Performance metrics for the same entity would change depending on which code path calculated them. Batch processing and real-time processing produced different results for identical inputs. The numbers were close enough that the divergence was not immediately obvious.

**Investigation:** Tracing the calculation logic across five months of iteration revealed that the methodology itself had evolved through five distinct versions, with two of those versions sharing the same name.

**Root Cause:** The FIFO cost-basis calculation — "what was the realized outcome of each position" — sounds straightforward. It required five methodology iterations to get right.

V1 implemented simple FIFO on raw transaction records. Multi-leg transactions (where an entity converts Asset A through an intermediate asset to reach Asset B) created multiple records. FIFO treated the intermediate steps as separate positions, inflating both costs and proceeds.

V2 introduced route consolidation, merging multi-leg transactions into single logical operations. This improved accuracy significantly but was too aggressive in some cases, merging unrelated transactions that happened to occur in the same block.

V3 was implemented twice — once in the Edge Function (Deno runtime) with proper fallback logic for ambiguous consolidation cases, and once in PostgreSQL for batch processing without that fallback. Both were called "V3." For weeks, the two implementations produced different results for the same inputs, and the naming collision made the divergence invisible to debugging efforts.

V5 introduced an entirely new methodology for time-windowed metrics. Previous versions used total capital deployed as the cost denominator. V5 used proportional cost basis: proceeds minus the fraction of cost attributable to the tokens actually sold. This was not a bug fix — it was a conceptual correction that changed what the metrics meant. A partial sale of a position now attributed only the proportional cost, not the full acquisition cost.

**Lesson:** Financial calculations require exhaustive edge-case testing against known-correct reference data. "It looks right" is never sufficient validation. And naming two different implementations with the same version identifier is a reliable way to create invisible divergence that persists until someone manually compares outputs side by side.

---

### Challenge 6: Semantic Naming Debt

**Symptom:** A recently registered asset with very high supply showed a "per-unit price" of $50,000. The token was worth $0.00005.

**Investigation:** The displayed value was off by a factor of approximately 1,000,000,000x. This was not a decimal precision issue. The column being read was `price_usd`.

**Root Cause:** The column `price_usd` in the transaction table did not store the per-unit price. It stored the total USD value of the transaction. For a transaction involving 1,000,000 tokens at $0.001 each, the column contained $1,000 — the total notional value — not $0.001. Every downstream calculation that consumed this column assumed it was per-unit price.

For common tokens where transaction sizes were modest, the total value and the per-unit price were within a few orders of magnitude of each other. The errors were present but not visually obvious. The misinterpretation produced 400x to 1400x errors in derived metrics depending on the token's supply characteristics. These errors propagated through the FIFO engine, the metrics pipeline, the ranking system, and the frontend display. The system ran with this defect for months.

**Fix:** The column was renamed to accurately reflect its contents. Every reference — 47 across Edge Functions, PostgreSQL functions, and frontend code — was audited and corrected. Explicit comments were added to all price-related columns documenting what each one stores: total value, per-unit price, or native-token-denominated amount.

**Lesson:** Column naming is load-bearing infrastructure. An ambiguous name does not merely confuse the next developer who reads the schema. It generates system-wide errors that remain invisible until an extreme input exposes the assumption. Name columns for what they contain, not for what you intend to derive from them.

---

### Challenge 7: Schema as Interface — When AI Becomes a First-Class System Actor

**Symptom:** Claude Code, operating through the Supabase MCP, consistently composed queries with incorrect column names, wrong join conditions, and misunderstood table relationships. Queries that should have worked on the first attempt required multiple correction cycles. The AI had access to the full database but could not navigate it reliably.

**Investigation:** The errors were not random. They clustered around tables with inconsistent naming conventions: one table used `address` as the primary identifier, another used `entity_address` for the same concept. One table stored USD values in `txn_usd`, another in `price_usd` (which, per Challenge 6, did not actually contain a price). Join columns between related tables had different names. Column purposes were undocumented — you had to know the system's history to know what `amount_native` meant versus `volume_acquired` versus `total_returns_native`.

For a human developer who built the system incrementally, these inconsistencies were manageable — the naming history lived in memory. For an AI navigating the schema through metadata queries, every inconsistency was a potential wrong turn. Claude Code would query `information_schema`, find a column called `price_usd`, and reasonably assume it contained a per-unit price. It did not. That assumption produced silently incorrect analysis.

**Root Cause:** The schema was designed for a single developer working through a dashboard. It was never designed as an interface that an external actor would navigate programmatically. Column names reflected the moment they were created, not a consistent system-wide convention. Table relationships were implicit (enforced in application logic) rather than explicit (enforced in foreign keys or documented in comments). The schema was a historical artifact, not an API contract.

When Claude Code began interacting with the database through MCP — running analytical queries, checking pipeline health, debugging production issues — the schema became the primary interface between human intent and AI capability. Every ambiguous column name, every inconsistent naming pattern, every undocumented relationship became a source of friction that slowed analysis and introduced errors.

**Fix:** The remediation was incremental but systematic. Column names were standardized across related tables so that the same concept used the same name everywhere. Ambiguous columns were renamed to describe their contents, not their intended use (Challenge 6 was the forcing function for this). Column comments were added to all price-related, volume-related, and identifier columns documenting exactly what each one stores. The documentation that Claude Code used for context (the system guide, the function map) was updated to include explicit column-level definitions.

The result was measurable: analytical sessions that previously required 3-4 self-correction cycles (query → schema inspection → corrected query) dropped to 0-1 corrections after the naming standardization. The schema became navigable.

**Lesson:** When AI is a first-class actor in your system — not just generating code but querying, analyzing, and reasoning about live data — schema design becomes an interface contract. Inconsistent naming is not just technical debt. It is an API that returns misleading responses. Column names, table relationships, and data semantics must be explicit enough that an actor with no institutional memory can navigate the system correctly on the first attempt. If a human would need tribal knowledge to understand what a column contains, an AI will get it wrong — silently, confidently, and at scale.

---

### Closing

These seven incidents share a common thread: the hardest problems in a production data system are not the ones that throw errors. They are the ones that silently produce wrong results — plausible numbers, clean API responses, calculations that run to completion on incomplete or misinterpreted data.

Each required a combination of systematic debugging (tracing data flow across multiple system layers, comparing outputs at each stage) and domain intuition (recognizing when a number "feels wrong" for reasons that are difficult to formalize). Claude Code was instrumental in the systematic work — tracing column references across 47 call sites, understanding cross-layer dependencies between Edge Functions and PostgreSQL, proposing fixes that accounted for downstream ripple effects. The domain intuition — knowing that a high-activity entity should not have mediocre metrics, or that a $50,000 per-unit price for an obscure asset is implausible — had to be developed the hard way.

Challenge 7 represents a different category from the first six. It is not a bug or an incident — it is a design insight that emerged from operating the system with an AI collaborator. When AI moves from generating code to querying and reasoning about live systems, the schema stops being an internal implementation detail and becomes a public interface. That realization changed how I think about database design.
