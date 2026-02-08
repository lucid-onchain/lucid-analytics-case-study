# System Diagrams

Supporting technical diagrams for [Building a Production Analytics Platform as a Solo Developer with Claude Code](./README.md). These cover the daily pipeline orchestration and the behavioral classification system. The architecture overview is in the main case study.

All diagrams use Mermaid syntax and render natively on GitHub.

---

## Diagram 1: Architecture Overview

A three-layer architecture showing the flow from raw blockchain data through storage and processing to analytics and classification. The system ingests ~900 events/minute in real time, stores 65M+ records in a partitioned PostgreSQL database, and produces multi-dimensional behavioral classifications across 3 time windows.

```mermaid
flowchart TD
    subgraph L1["Layer 1: Real-Time Ingestion"]
        direction LR
        RPC["RPC Scanner<br/><i>eth_getLogs + inline enrichment</i>"]
        EQ["Event Queue<br/><i>Idempotent deduplication</i>"]
        EP["Event Processor<br/><i>Decode, validate, USD pricing</i>"]
        RPC --> EQ --> EP
    end

    subgraph L2["Layer 2: Storage & Processing"]
        direction LR
        PG["PostgreSQL<br/><i>44 monthly partitions · 65M+ rows</i>"]
        RLS["Row-Level Security<br/><i>19 protected tables</i>"]
        FIFO["FIFO Cost-Basis Engine<br/><i>Queue-based daily processing</i>"]
        MV["Materialized Views<br/><i>Security Definer access</i>"]
        PG --- RLS
        PG --> FIFO
        PG --> MV
    end

    subgraph L3["Layer 3: Analytics & Classification"]
        direction LR
        PM["Period-Only Metrics<br/><i>1d / 7d / 30d / 90d windows</i>"]
        BD["Behavioral Dimensions<br/><i>7 dimensions × 3 windows = 21 variants</i>"]
        ER["Entity Ranking System<br/><i>4-tier performance classification</i>"]
        FV["Forward-Validation<br/><i>30-day predictive accuracy checks</i>"]
        FE["React Frontend<br/><i>182 components · 20 routes</i>"]
        PM --> ER
        BD --> ER
        ER --> FE
        BD --> FV
    end

    EP --> PG
    FIFO --> PM
    FIFO --> BD
    MV --> FE

    style L1 fill:#1a1a2e,stroke:#4a9eff,stroke-width:2px,color:#e0e0e0
    style L2 fill:#16213e,stroke:#4a9eff,stroke-width:2px,color:#e0e0e0
    style L3 fill:#0f3460,stroke:#4a9eff,stroke-width:2px,color:#e0e0e0
```

---

## Diagram 2: Daily Pipeline Sequence

The daily analytics pipeline runs from 00:10 to 06:30 UTC, executing 20+ sequenced jobs with strict dependency ordering. Earlier stages produce the source data that later stages aggregate, classify, and validate. This Gantt chart shows the orchestration across six phases.

```mermaid
gantt
    title Daily Analytics Pipeline (UTC)
    dateFormat HH:mm
    axisFormat %H:%M

    section Source Data
    Queue entities for FIFO processing         :s1, 00:10, 10min
    Update asset daily prices                  :s2, 02:30, 20min
    Update entity-asset summary                :s3, 03:00, 25min

    section FIFO Snapshots
    Snapshot 30d FIFO tiers                    :f1, 03:30, 5min
    Snapshot 90d FIFO tiers                    :f2, 03:35, 20min

    section Behavioral Analysis
    Behavioral refresh (momentum + styles)     :b1, 04:00, 20min
    Acuity Score calculation                   :b2, 04:25, 5min
    Zero stale metrics for inactive entities   :b3, 04:30, 5min
    Copy 90d metrics to entity table           :b4, 04:35, 35min

    section Precision & Display
    Timing precision metrics refresh           :p1, 05:15, 10min
    Update entity card display metrics         :p2, 05:25, 5min

    section Period Metrics
    Period-only 30d metrics                    :pm1, 05:30, 5min
    Period-only 90d (Part 1)                   :pm2, 05:35, 2min
    Period-only 90d (Part 2)                   :pm3, 05:37, 3min
    Period-only 7d metrics                     :pm4, 05:40, 5min
    Period-only 1d metrics                     :pm5, 05:45, 5min
    Snapshot period metrics to daily table     :pm6, 05:50, 5min
    Assign period-based performance tiers      :pm7, 05:55, 5min

    section Sync & Validation
    Sync tiers to entity table                 :v1, 06:00, 10min
    Sync all-time metrics from FIFO source     :v2, 06:10, 5min
    Calculate trend signals (EWMA)             :v3, 06:15, 5min
    Snapshot behavioral metrics                :v4, 06:15, 5min
    Validate behavioral predictions (30d)      :v5, 06:30, 10min
```

---

## Diagram 3: Behavioral Classification System

The platform classifies entities across 7 behavioral dimensions, each computed over 3 time windows (30-day, 90-day, 365-day) for 21 total classification variants. Individual dimensions feed into two composite scores, and the entire system is validated by a forward-looking accuracy framework that checks whether behavioral classifications predict future performance.

```mermaid
flowchart TD
    SRC["Source Data<br/><i>65M+ events · 9M+ daily summaries</i>"]

    subgraph DIM["7 Behavioral Dimensions (× 3 time windows = 21 variants)"]
        direction TB

        subgraph ROW1[" "]
            direction LR
            D1["Timing Precision<br/><i>Entry speed relative to availability</i><br/>Elite · Expert · Skilled · Active"]
            D2["Momentum Edge<br/><i>Price movement during hold</i><br/>Expert · Skilled · Active"]
            D3["Activity Style<br/><i>Position management patterns</i><br/>Active · Scaling Out · DCA"]
            D4["Hold Duration<br/><i>Average position holding period</i><br/>Scalper · Day · Swing · Position · Long-Term"]
        end

        subgraph ROW2[" "]
            direction LR
            D5["Lifecycle Pattern<br/><i>Asset lifecycle stage targeting</i><br/>First Mover · Early Adopter · Established"]
            D6["Exit Style<br/><i>How positions are closed</i><br/>Full Runner · Aggressive · Disciplined · Loss Taker"]
            D7["Consistency<br/><i>Edge reliability across tokens</i><br/>Positive-edge asset count ÷ threshold"]
        end
    end

    subgraph COMP["Composite Scores"]
        direction LR
        AS["Acuity Score (0-100)<br/><i>Weighted sum of 6 dimensions</i><br/>Razor Sharp · Clear · Developing · Dull"]
        LS["Lucidity Score (0-100)<br/><i>12-month consistency metric</i><br/>Monthly tier stability analysis"]
    end

    subgraph VAL["Forward-Validation Framework"]
        direction LR
        SNAP["Daily Behavioral<br/>Snapshots"]
        CHECK["30-Day Forward<br/>Outcome Check"]
        REPORT["Predictive Accuracy<br/>per Category"]
        SNAP --> CHECK --> REPORT
    end

    RANK["Entity Ranking<br/><i>4-tier system per time window</i>"]

    SRC --> DIM
    D1 & D2 & D3 & D4 --> COMP
    D5 & D6 & D7 --> COMP
    DIM --> RANK
    COMP --> RANK
    DIM --> VAL

    style DIM fill:#1a1a2e,stroke:#4a9eff,stroke-width:2px,color:#e0e0e0
    style COMP fill:#16213e,stroke:#4a9eff,stroke-width:2px,color:#e0e0e0
    style VAL fill:#0f3460,stroke:#4a9eff,stroke-width:2px,color:#e0e0e0
    style ROW1 fill:transparent,stroke:none
    style ROW2 fill:transparent,stroke:none
```
