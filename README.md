# LaunchDarkly + AppDynamics Integration Exploration

## What This Solves

Two goals for customers using both LaunchDarkly and AppDynamics:

1. **Enrich AppDynamics transactions with flag data** — so customers can see which flag variations were served during any Business Transaction, queryable via ADQL
2. **Route enriched telemetry to LaunchDarkly** — so Guardian / Guarded Rollouts can correlate flag evaluations with performance metrics (latency, error rates) and automatically detect regressions

---

## Architecture at a Glance

```
┌─────────────────────────────────────────────────────────────────────┐
│  Customer Application                                                │
│                                                                      │
│   LD SDK ──→ LD Hook ──→ writes flag data to active span/txn        │
│                                                                      │
│   Instrumentation (OTel SDK or AppDynamics Agent or both)           │
└────────────────────────┬────────────────────────────────────────────┘
                         │
            ┌────────────┴────────────┐
            ▼                         ▼
   ┌────────────────┐      ┌──────────────────────┐
   │  AppDynamics    │      │  OTel Collector       │
   │  Controller     │      │  (dual pipeline)      │
   │  (native path)  │      │                       │
   └────────────────┘      │  Pipeline 1 → AppD    │
                            │  Pipeline 2 → LD      │
                            └──────────────────────┘
```

---

## Decision Tree: Which Approach?

```
Customer uses AppDynamics. How?

├── OTel SDK → Collector → AppDynamics OTLP (no agent)
│   └── Approach A: Add LD OTel hook + Collector fan-out to LD
│       └── NEW LD WORK: None. Existing tooling handles it.
│
├── CCO / CNAO (Kubernetes, OTel-native)
│   └── Approach A (same as above)
│
├── Combined Splunk AppDynamics Agent (Splunk/Dual mode)
│   └── Approach A (OTel spans available)
│
├── Traditional agent — willing to enable hybrid OTel mode?
│   ├── Yes (Java ≥22.3.0, Node.js, .NET)
│   │   └── Approach D: Enable hybrid mode + LD OTel hook + Collector
│   │       └── NEW LD WORK: Validation only. Existing tooling may work.
│   │
│   └── No
│       ├── Java → Approach B: Custom LD hook using collectData()
│       ├── Node.js → Approach B: Custom LD hook using addSnapshotData()
│       ├── Python → Approach B: Limited (add_snapshot_data only)
│       ├── .NET → No programmatic API. Must use Data Collectors (UI) or OTel.
│       ├── PHP → No programmatic API. Must use Data Collectors (UI) or OTel.
│       └── Go → SDK deprecated. Must migrate to OTel.
│
└── Infrastructure/DB agents only (no APM)
    └── Add OTel SDK → Approach A
```

---

## Key Findings

### What works today (zero new LD code)
- **Any AppDynamics customer with OTel SDK** → existing LD OTel hook + Collector dual-pipeline
- This covers: pure OTel customers, CCO/CNAO customers, combined agent (Splunk/Dual mode)

### What likely works with validation (minimal new LD code)
- **Traditional agent + hybrid OTel mode** (Java/Node/.NET) → existing LD OTel hook should write to agent-generated OTel spans → Collector dual-pipeline
- **Critical to validate:** Does the LD OTel hook successfully write to the agent's OTel spans?

### What requires new LD code
- **Java hook** → `collectData()` with `DataScope.SNAPSHOTS` + `DataScope.ANALYTICS` — richest API, best coverage
- **Node.js hook** → `addSnapshotData()` + `addAnalyticsData()` — good coverage
- **Python hook** → `add_snapshot_data()` only — limited, no analytics API

### What can't be solved with a hook
- **.NET** → no programmatic custom data API (must use UI-configured Data Collectors or migrate to OTel/hybrid)
- **PHP** → no programmatic custom data API (same situation)
- **Go** → SDK deprecated Dec 2024 (must migrate to OTel)

### Important caveat: Transaction snapshot sampling
AppDynamics transaction snapshots are **sampled** (default: 1 per 10 min per BT). Custom data written via `addSnapshotData()` is only visible when a snapshot is captured. To see flag data on every transaction, customers need:
- **Transaction Analytics** enabled (captures every transaction)
- **Analytics Agent** deployed
- Potentially separate Transaction Analytics licensing

This must be clearly documented for any customer using the Approach B (custom hook) path.

---

## Recommendations

### Invest in (high ROI)
1. **Validate hybrid OTel mode** with LD OTel hook (1-2 weeks). If it works, this is the answer for Java/Node/.NET customers.
2. **Java + Node.js custom hooks** for traditional agent customers (2-3 weeks). These languages have the best APIs.
3. **OTel Collector dual-pipeline config** for AppDynamics OTLP endpoint (1-2 weeks). AppDynamics-specific auth and regional endpoint configuration.
4. **Documentation** of the full OTel migration path as the long-term recommendation.

### Defer or skip (low ROI)
- **Python hook** — limited API, low AppDynamics Python market share
- **.NET/PHP hooks** — no programmatic API; can't be solved with a hook
- **Deep AppDynamics-specific infrastructure** — customer base is migrating toward Splunk Observability (OTel-native)

---

## Project Structure

```
ld_appdynamics/
├── README.md                  ← This file. Overview and recommendations.
├── EXPLORATION.md             ← Goal 1 deep dive: enriching AppDynamics
│                                transactions with flag data. Four approaches
│                                compared. Per-language API details.
├── GOAL2-EXPLORATION.md       ← Goal 2 deep dive: getting enriched telemetry
│                                from AppDynamics into LD for Guardian.
│                                Seven options evaluated. Comparison matrix.
└── HYBRID-MODE-SETUP.md       ← Setup guide for hybrid OTel mode in a Java
                                 environment with both LD and AppDynamics/Splunk.
```

---

## Sources

See detailed source lists in [EXPLORATION.md](EXPLORATION.md#sources) and [GOAL2-EXPLORATION.md](GOAL2-EXPLORATION.md).
