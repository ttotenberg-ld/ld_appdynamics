# Enriching AppDynamics Traces with LaunchDarkly Flag Data

## Goals

1. **Enrich AppDynamics transactions** with LaunchDarkly flag evaluation data (context key, flag key, variation)
2. **Filter and route telemetry** enriched with LD data to both LaunchDarkly and AppDynamics — fast and performantly

These are related but likely require **two different solutions** working in tandem.

---

## Background: What We Have to Work With

### LaunchDarkly SDK Hooks

LD SDKs (Node.js 9.3+, Java 7.4+, Go 7.4+, Python 9.4+, .NET 8.4+, Ruby 8.4+) support a **Hook interface** with lifecycle methods:

| Stage | When | Data Available |
|-------|------|----------------|
| `beforeEvaluation` | Before flag eval | flag key, context, default value |
| `afterEvaluation` | After flag eval | flag key, context, default value, **evaluation detail** (variation index, value, reason) |

Hooks are registered at client init or dynamically via `addHook()`. A **series data** mechanism lets `beforeEvaluation` pass state to `afterEvaluation`.

**Existing OTel hook:** `@launchdarkly/node-server-sdk-otel` (and equivalents for Java, Go, Python, .NET). This hook:
- Adds **span events** to the active OTel span for each flag evaluation
- Includes: `feature_flag.key`, `feature_flag.context.key`, `feature_flag.provider_name`
- Optionally includes the evaluated value
- Can create nested child spans instead of events on the active span
- v1.2+ automatically decorates spans with LD project/environment info

### LaunchDarkly Observability / Trace Ingest (the LD receiving side)

LD has two mechanisms for receiving enriched telemetry back:

**1. OTLP Trace Ingest (for Guardian / Guarded Rollouts / Experimentation):**
- LD accepts OTel traces via OTLP at `otel.observability.app.launchdarkly.com`
- LD processes two types of data from incoming OTel traces:
  - **HTTP span attributes** (latency, 5xx, errors) from spans that have or overlap with a span containing `feature_flag` span events
  - **Exception span events** that occur after a feature_flag span event on the same trace
- This is how Guardian correlates performance data with flag evaluations
- Customers can send traces via OTel Collector export or SDK direct export

**2. LD Observability SDK (for direct span capture):**
- Lightweight OTel-based SDK available for: Node.js, Python, Go, .NET, Java, iOS, Android, JS, React Native
- Creates and sends spans directly to LD (e.g., `LDObserve.startSpan(...)`)
- Useful for customers who want LD-specific instrumentation alongside their existing vendor
- **Key distinction**: This is for customers who want to send NEW spans to LD, not for routing existing vendor spans

**Implication for AppDynamics integration:** The customer's existing AppDynamics transactions (enriched with flag data via hooks) need to reach LD's OTLP ingest. The OTel Collector dual-export approach handles this naturally for OTel-based customers. For traditional AppDynamics agent customers, the problem is harder because AppDynamics owns the trace pipeline.

### AppDynamics Deployment Models

AppDynamics customers fall into several deployment categories. The customer's deployment model determines which integration path applies.

| Deployment Model | Description | Has OTel SDK? | LD Integration Path |
|---|---|---|---|
| **Traditional Agent (Classic)** | Language-specific agent (Java `-javaagent`, Node.js `require('appdynamics')`, .NET CLR profiler, Python/PHP via proxy). Proprietary trace pipeline to Controller. Most mature AppDynamics customers. | No (but can add) | Approach B (AppDynamics agent hook) or D (add OTel + Hybrid mode) |
| **Traditional Agent + OTel Hybrid Mode** | Agent configured to emit both native AppDynamics data AND OTel spans simultaneously. Available for Java (≥22.3.0), Node.js, .NET agents. Lower resource cost than Dual Signal mode. | Yes (agent-generated) | **Approach D** — recommended |
| **Traditional Agent + Dual Signal Mode** | Agent runs full OTel Java Instrumentation alongside native AppDynamics. Higher fidelity OTel data but higher resource cost. Java ≥25.6.0. Not recommended for extended production use. | Yes (OTel agent-generated) | Approach D variant — same LD integration path |
| **OTel SDK → Collector → AppDynamics OTLP** | Customer uses standard OTel SDK and Collector, exports to AppDynamics OpenTelemetry Service (`<region>-sls-agent-api.saas.appdynamics.com`). No traditional agent. | **Yes** | **Approach A** — existing LD OTel hook works. Add Collector fan-out for Goal 2. Zero new LD code. |
| **Combined Splunk AppDynamics Agent** | Newer agent containing both AppDynamics and Splunk OTel code. Three modes: AppDynamics, Splunk, Dual. Available for Java, Node.js, .NET. | **Yes** (in Splunk/Dual mode) | Approach A (Splunk/Dual mode) or same as Traditional (AppDynamics mode) |
| **Cisco Cloud Observability (CCO/CNAO)** | Separate SaaS product, OTel-native, Kubernetes-focused. Uses Cisco AppDynamics Distribution of OTel Collector. Being sunset — capabilities moving to Splunk Observability Cloud. | **Yes** | **Approach A** — OTel-native, straightforward |
| **Infrastructure/DB agents only** | Machine Agent and/or Database Agent collecting host/DB metrics. No APM traces. | No | Not applicable — no traces to enrich. Customer would need to add app agents or OTel SDK from scratch. |

**Key insight: The AppDynamics landscape is fragmented.** There are multiple agent types, a hybrid OTel mode, a combined Splunk agent, AND a separate CCO product. But the same principle holds: once the customer has OTel spans flowing, our existing tooling handles everything. The hard case is the pure traditional-agent customer who won't add OTel.

**Strategic context (2025-2026):** AppDynamics is now under Splunk/Cisco. Cisco Cloud Observability (CNAO) is being discontinued as a standalone product — its capabilities are moving to Splunk Observability Cloud. Traditional AppDynamics (Controller-based) continues for business-focused n-tier/hybrid application monitoring. The combined Splunk AppDynamics agent is the bridge. OpenTelemetry is the convergence path for both AppDynamics and Splunk Observability.

### AppDynamics Trace Capabilities

**OTLP Ingest (AppDynamics for OpenTelemetry):**
- Endpoint: `https://<region>-sls-agent-api.saas.appdynamics.com` (regional)
- **OTLP/HTTP only** (no gRPC)
- Auth: `openTelemetry-Key` header
- The AppDynamics OpenTelemetry Service consolidates spans into traces and maps them to Business Transactions on the Controller
- Metrics, BTs, and other data are **derived from traces** by the ingestion service (i.e., AppDynamics calculates higher-order telemetry from raw spans)
- Verified languages: Java, Node.js, Python, .NET OTel SDKs
- **Sampling caveat**: If trace sampling is enabled, metrics are only derived from traces that actually reach AppDynamics

**Hybrid Agent OTel Mode:**
- Traditional agents (Java ≥22.3.0, Node.js, .NET) can be configured to simultaneously generate native AppDynamics data AND OpenTelemetry spans
- Enabling hybrid mode (version-dependent):
  - Java Agent 22.3.0–25.2.0: `-Dappdynamics.opentelemetry.enabled=true`
  - Java Agent 25.3.0+: `-Dagent.deployment.mode=hybrid`
  - Java Agent 25.7.0+: above property OR env var `AGENT_DEPLOYMENT_MODE=hybrid`
  - Must also set: `-Dotel.traces.exporter=otlp`
- The agent produces only traces in OTel format — metrics and BTs are derived from those traces by the AppDynamics ingestion service
- The AppDynamics correlation header is injected inside the OTel baggage header, enabling correlation across OTel-instrumented nodes
- The Controller creates **separate application views** for native vs. OTel data sources, with selectors to filter between "All Sources," "AppDynamics," and "OpenTelemetry"
- **Important distinction:** The AppDynamics agent *generates* OTel spans rather than *capturing* externally-created OTel spans. The agent is the OTel span producer, not a consumer of external OTel data
- **Custom span attributes via OTel API:** Community documentation indicates that application code can use `Span.current()` and `span.setAttribute()` to add custom attributes to agent-generated spans in hybrid mode — suggesting the agent registers its spans with the standard OTel SDK context. **This needs validation but is a strong positive signal for the LD OTel hook approach.**
- Not supported on IBM J9-based JVMs (including OpenJ9)

**Dual Signal Mode (distinct from hybrid):**
- Available for Java ≥25.6.0. Uses the full OpenTelemetry Instrumentation for Java alongside the AppDynamics agent
- Higher fidelity OTel data but consumes more memory and CPU than hybrid mode
- **Not recommended for extended use in production** — intended to ease evaluation of or transition to Splunk Observability Cloud
- Same LD integration path as hybrid mode (OTel spans are exported via OTLP)

**Business Transactions (BTs):**
- The core concept in AppDynamics — represents a logical end-user request (e.g., "Login," "Checkout")
- BTs are detected at entry point tiers based on request characteristics (URI, HTTP method, headers, etc.)
- Distributed correlation via proprietary correlation headers injected into outbound messages
- Custom Match Rules for defining BTs based on URI patterns, class/method names, parameters

**Transaction Snapshots:**
- Detailed recordings of individual BT invocations, captured on: slow/very slow/stalled response times, errors, periodic collection (default: 1 per 10 minutes), diagnostic sessions
- Cross-tier view of the complete processing flow
- Contains: entry/exit call details, timing data, error info, HTTP data, custom data collector values, call graphs

**Custom Data APIs (per-language):**

| Language | Snapshot Data API | Analytics Data API | Custom Metrics |
|---|---|---|---|
| **Java** | `txn.collectData(key, value, DataScope.SNAPSHOTS)` | `txn.collectData(key, value, DataScope.ANALYTICS)` | `MetricPublisher.reportAverageMetric(name, value)` |
| **Node.js** | `txn.addSnapshotData(key, value)` | `txn.addAnalyticsData(key, value)` | No |
| **.NET** | No SDK — use Data Collectors (UI config) | No SDK — use Data Collectors (UI config) | No |
| **Python** | `appdynamics.add_snapshot_data(bt, key, value)` | Via config only | No |
| **Go** | `appd.AddUserDataToBT(bt, key, value)` | Not available | No |
| **PHP** | No SDK — use Data Collectors (UI config) | No SDK — use Data Collectors (UI config) | No |

**Data Collectors (UI-configured, no code changes):**
- **HTTP Data Collectors**: Capture URLs, parameters, headers, cookies
- **Method Invocation Data Collectors**: Capture method arguments, return values, getter chains
- Captured data appears in snapshot USER DATA tab and is queryable via ADQL when Transaction Analytics is enabled

**Analytics / ADQL Querying:**
- Transaction Analytics captures fields for each BT execution
- Custom data queryable via ADQL: `SELECT segments.userData.customerId, count(*) FROM transactions WHERE application = "MyApp"`
- Analytics Events API allows publishing custom events and querying them programmatically
- Events Service endpoint: `<events-service-host>:9080`

**No OTLP export capability from traditional AppDynamics** — the traditional agent is a trace consumer only. You cannot re-export traces from the AppDynamics Controller. The hybrid OTel mode is the exception: the agent generates OTel spans that can be routed via an OTel Collector.

---

## Solution Architecture

### The Two Problems Map to Two Layers

```
┌─────────────────────────────────────────────────────────────┐
│  GOAL 1: Transaction Enrichment                              │
│  LD SDK Hook → writes flag data to active trace/transaction  │
│  (runs in-process, sub-millisecond, zero network overhead)   │
└──────────────────────────┬──────────────────────────────────┘
                           │ enriched spans/transactions flow out
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  GOAL 2: Telemetry Filtering & Routing                       │
│  OTel Collector → filters, routes to AppDynamics + LD        │
│  (runs as sidecar/service, processes span stream)             │
└─────────────────────────────────────────────────────────────┘
```

---

## Goal 1: Enriching AppDynamics Transactions

### Four Approaches Compared

#### Approach A: Existing OTel Hook + OTel-to-AppDynamics Path (Recommended for OTel customers)

**How it works:**
1. Customer instruments with OTel SDK (which AppDynamics supports via OTLP ingest)
2. Add LD's existing OTel tracing hook (`@launchdarkly/node-server-sdk-otel` etc.)
3. OTel spans with `feature_flag.*` attributes are exported to AppDynamics via the OTel Collector → AppDynamics OTLP endpoint
4. AppDynamics derives BTs and metrics from the enriched OTel traces
5. Flag data is queryable via ADQL in Transaction Analytics

**Pros:** Zero new code needed. Already shipped. Works today.
**Cons:** Requires customer to use OTel SDK. Pure OTel → AppDynamics customers may have different BT mapping than traditional agent customers (AppDynamics derives BTs from OTel traces rather than auto-detecting them). Not all AppDynamics features are available for OTel-sourced data.

**Code (already exists):**
```typescript
import { TracingHook } from '@launchdarkly/node-server-sdk-otel';

const client = ld.init('sdk-key', {
  hooks: [new TracingHook()],
});
```

#### Approach B: Custom LD Hook → AppDynamics Agent SDK (For pure traditional agent customers)

**How it works:**
1. New LD hook that calls the AppDynamics Agent SDK to add custom data to the active Business Transaction
2. In `afterEvaluation`, calls the agent's custom data API (e.g., `collectData()` in Java, `addSnapshotData()` in Node.js)
3. Flag data appears in the USER DATA tab of transaction snapshots and is queryable via ADQL

**Pros:** Works for customers NOT on OTel (pure AppDynamics traditional agent shops). No infrastructure changes. Flag data appears natively in AppDynamics UI.
**Cons:** Vendor-specific hook. API surface varies significantly by language — Java has the richest API (`collectData` with `DataScope`), .NET and PHP have NO programmatic SDK (must use UI-configured Data Collectors instead). Go SDK is deprecated (EOL Dec 2024). Custom data only appears in snapshots (which are sampled, not captured for every transaction) unless Transaction Analytics is enabled.

**Prototype concepts by language:**

**Java (richest API):**
```java
// In afterEvaluation hook:
Transaction txn = AppdynamicsAgent.getTransaction();
Set<DataScope> scopes = new HashSet<>();
scopes.add(DataScope.SNAPSHOTS);
scopes.add(DataScope.ANALYTICS);

txn.collectData("launchdarkly.flag.key", flagKey, scopes);
txn.collectData("launchdarkly.flag.variation", String.valueOf(variationIndex), scopes);
txn.collectData("launchdarkly.flag.context.key", contextKey, scopes);
```

**Node.js:**
```typescript
// In afterEvaluation hook:
const txn = appd.getTransaction(req);
txn.addSnapshotData('launchdarkly.flag.key', flagKey);
txn.addSnapshotData('launchdarkly.flag.variation', String(variationIndex));
txn.addAnalyticsData('launchdarkly.flag.key', flagKey);
txn.addAnalyticsData('launchdarkly.flag.context.key', contextKey);
```

**Python:**
```python
# In afterEvaluation hook:
bt_handle = appdynamics.get_active_bt_handle(request)
appdynamics.add_snapshot_data(bt_handle, "launchdarkly.flag.key", flag_key)
appdynamics.add_snapshot_data(bt_handle, "launchdarkly.flag.variation", str(variation_index))
```

**Critical limitation:** .NET and PHP have NO programmatic custom data API. For these languages, the only option is UI-configured Data Collectors (Method Invocation Data Collectors), which require the customer to configure capture rules in the AppDynamics Controller UI pointing at the LD SDK's evaluation methods. This is fragile and hard to package as a turnkey solution.

#### Approach C: Custom LD Hook → OTel API → AppDynamics OTLP Ingest (Hybrid)

**How it works:**
1. New LD hook that writes to the OTel Span API directly (like the existing OTel hook)
2. OTel SDK configured to export via OTLP to AppDynamics' endpoint
3. No traditional agent needed — pure OTLP path

**Pros:** Works without traditional agent. Standard OTel path. Flag attributes queryable in AppDynamics Analytics.
**Cons:** Customer needs OTel SDK configured with AppDynamics OTLP exporter. BT detection may differ from agent-based detection. Slightly more setup. This is essentially the same as Approach A with the existing OTel hook.

#### Approach D: Traditional Agent + Hybrid OTel Mode (Best of Both Worlds)

**How it works:**
1. Customer enables hybrid OTel mode on their existing AppDynamics agent (Java ≥22.3.0, Node.js, .NET)
2. The agent simultaneously generates native AppDynamics data AND OTel spans
3. Add LD's existing OTel tracing hook — writes `feature_flag.*` attributes to OTel spans
4. Native AppDynamics data continues to the Controller unchanged
5. OTel spans (with flag data) can be exported via an OTel Collector → dual pipeline to both AppDynamics and LD

**How hybrid mode works:**
- The AppDynamics agent **generates** OTel spans alongside its native Business Transaction data
- The agent is the OTel span producer — it creates OTel-format spans from the same request instrumentation it uses for native data
- The AppDynamics correlation header is embedded in OTel baggage, enabling correlation between the native Controller view and OTel-based views
- Community documentation shows that `Span.current().setAttribute()` works in hybrid mode, indicating the agent registers spans with the OTel SDK context — this is what the LD OTel hook needs to write `feature_flag.*` attributes
- The result: you get standard OTel spans flowing through a standard pipeline, enrichable by the LD OTel hook

**Pros:** Traditional agent stays primary (all existing AppDynamics features preserved — BT detection, call graphs, snapshots, Health Rules). OTel is additive. Solves Goal 1 AND Goal 2 with existing tooling. No custom hooks needed.
**Cons:** Only available for Java (≥22.3.0), Node.js, and .NET — no hybrid mode for Python, PHP, or Go. Customer must configure the agent for hybrid output. May produce duplicate span data in some configurations. Customer needs to deploy a Collector. Not supported on IBM J9/OpenJ9 JVMs.

**Key question:** Do the OTel spans generated by the hybrid agent carry the `feature_flag.*` attributes written by the LD OTel hook? This needs validation — the agent generates its own OTel spans, but the LD hook writes to the *active* OTel span. If the agent's OTel span IS the active span (i.e., registered with the OTel SDK's context), then the LD hook's attributes will be captured. If the agent creates separate spans outside the OTel SDK context, the LD hook's attributes won't be on the agent's spans.

### Recommendation for Goal 1

| Customer's AppDynamics Setup | Recommended Approach | New LD Work |
|---|---|---|
| OTel SDK → Collector → AppDynamics OTLP (no agent) | **A** — add LD OTel hook + Collector fan-out | **None** |
| CCO / CNAO (Kubernetes, OTel-native) | **A** — same as above | **None** |
| Combined Splunk AppDynamics Agent (Splunk/Dual mode) | **A** — OTel spans available, add LD hook | **None** |
| Traditional agent, willing to enable hybrid OTel mode (Java ≥22.3.0/Node/.NET) | **D** — enable hybrid mode + add LD OTel hook | **None** (needs validation) |
| Traditional agent, won't add OTel (Java) | **B** — custom AppDynamics hook using `collectData()` | **New hook** (small) |
| Traditional agent, won't add OTel (Node.js) | **B** — custom AppDynamics hook using `addSnapshotData()`/`addAnalyticsData()` | **New hook** (small) |
| Traditional agent, won't add OTel (Python) | **B** — custom AppDynamics hook using `add_snapshot_data()` | **New hook** (small, limited) |
| Traditional agent, won't add OTel (.NET, PHP) | **B** — but NO programmatic SDK; must use UI Data Collectors | **Documentation only** (fragile) |
| Traditional agent, Go | Go SDK deprecated (EOL Dec 2024). Must migrate to OTel → **A** | **None** |
| Infrastructure/DB agents only | Add OTel SDK → **A** | **None** |

**Key insight:** The language coverage for Approach B (custom hook) is uneven — Java has a rich API, Node.js is decent, Python is limited, and .NET/PHP have no programmatic API at all. This makes the "custom AppDynamics hook" strategy harder to deliver as a consistent product. The stronger play is pushing customers toward Approach D (hybrid OTel mode) for Java/Node/.NET, and Approach A (full OTel) for everything else.

**The .NET and PHP gap is significant.** AppDynamics .NET and PHP customers have NO way to programmatically add custom data to transactions. The only option is UI-configured Data Collectors, which are:
- Configured per-application in the Controller UI (not packageable)
- Dependent on knowing the exact class/method signatures of the LD SDK (brittle across versions)
- Not automatable via the LD SDK hook mechanism

This gap makes Approach D (hybrid OTel mode) even more important for .NET customers, and makes the "just use OTel" message even stronger for PHP.

---

## Goal 2: Filter and Route Telemetry to Both LD and AppDynamics

This is the harder problem. The customer needs enriched spans to flow to **both** AppDynamics (for their existing observability) **and** LaunchDarkly (for Guardian/experiment analysis). The data must be filtered to avoid sending everything.

### Architecture: OTel Collector with LD-Aware Processing

The LD pipeline follows [the official LD Collector config](https://launchdarkly.com/docs/sdk/features/opentelemetry-server-side#expand-configuring-the-collector). The key is that LD doesn't need all spans — it needs **complete traces** that contain flag evaluation span events from active experiments, plus the HTTP spans those evaluations occurred on.

```
  App (with LD SDK + OTel SDK + LD Tracing Hook)
       │
       │ OTLP export (enriched spans)
       ▼
  ┌──────────────────────────────────────────────────────┐
  │         OTel Collector — Two Pipelines                │
  │                                                       │
  │  Pipeline 1: traces/appdynamics                      │
  │    [otlp] → [batch] → [otlphttp/appdynamics]        │
  │    ALL spans, full fidelity, unchanged                │
  │    Endpoint: <region>-sls-agent-api.saas.appd.com    │
  │    Auth: openTelemetry-Key header                     │
  │                                                       │
  │  Pipeline 2: traces/launchdarkly                     │
  │    [otlp]                                             │
  │      → filter/ld-spanevents                          │
  │          Drop all span events EXCEPT:                │
  │          - feature_flag where inExperiment=true      │
  │          - exception                                  │
  │      → filter/ld-spans                               │
  │          Drop spans that have NEITHER:               │
  │          - http.route attribute                       │
  │          - remaining span events                      │
  │      → groupbytrace (10s wait)                       │
  │          LD needs complete traces per request         │
  │      → batch                                          │
  │      → [otlphttp/launchdarkly]                       │
  │          otel.observability.app.launchdarkly.com     │
  └──────────────────────────────────────────────────────┘
```

**AppDynamics-specific OTLP details:**
- AppDynamics OTLP endpoint supports **HTTP only** (no gRPC)
- Auth requires `openTelemetry-Key` header
- AppDynamics derives BTs and metrics from ingested OTel traces — so the full-fidelity pipeline (Pipeline 1) preserves AppDynamics' ability to calculate all its usual metrics
- **Sampling matters**: If the OTel SDK or Collector samples traces before they reach AppDynamics, AppDynamics metrics will only reflect the sampled data. The LD pipeline already does its own filtering, so sampling should be configured carefully

### Key Design Decisions

**Why an OTel Collector (not in-SDK)?**
- Filtering/routing is infrastructure concern, not application concern
- Single point of configuration, no app redeploys needed
- Can handle multiple services sending spans
- Battle-tested backpressure, batching, retry
- AppDynamics supports OTLP ingest; this is the natural integration point

**The LD Filtering Pipeline (built-in OTel Collector processors — no custom code):**

The official LD collector config uses standard OTel Collector processors:

1. **`filter/launchdarkly-spanevents`** — Drop all span events except `feature_flag` (where `inExperiment=true`) and `exception`
2. **`filter/launchdarkly-spans`** — Drop spans that have neither `http.route` attribute nor remaining span events
3. **`groupbytrace`** — Group all spans from the same trace (LD needs complete traces for correlation)
4. **`batch`** — Standard batching for network efficiency

### But What About Traditional Agent Customers? (The Hard Case)

The dual-pipeline architecture above works perfectly when the customer has OTel spans flowing. But for traditional AppDynamics agent customers who don't have OTel, **AppDynamics owns the trace pipeline.** The agent captures transactions internally and ships them to the Controller. There's no tap to fork traces before they leave.

This is explored in depth in [GOAL2-EXPLORATION.md](GOAL2-EXPLORATION.md).

---

## Key Challenges for the AppDynamics + LD Integration

### 1. Per-Language Agent APIs Are Inconsistent

Unlike a single-agent model, AppDynamics has separate agents per language with different custom data APIs:

| Language | Custom Data API | Quality for LD Integration |
|---|---|---|
| **Java** | `collectData(key, value, DataScope)` — supports both SNAPSHOTS and ANALYTICS scopes | Excellent — richest API |
| **Node.js** | `addSnapshotData()` + `addAnalyticsData()` — separate methods | Good — covers both use cases |
| **Python** | `add_snapshot_data()` only — no analytics data API | Limited — snapshot data only |
| **.NET** | No programmatic API — must use UI-configured Data Collectors | Not viable for hooks |
| **PHP** | No programmatic API — must use UI-configured Data Collectors | Not viable for hooks |
| **Go** | `AddUserDataToBT()` — but SDK deprecated (EOL Dec 2024) | Deprecated — must migrate to OTel |

This means a "custom AppDynamics hook" can't be delivered as a consistent cross-language product. Java and Node.js are the only languages with APIs rich enough to build on.

### 2. Transaction Snapshot Sampling

**This is a critical issue for Approach B.** When using the custom hook → agent API path, flag data written via `addSnapshotData()` or `collectData(DataScope.SNAPSHOTS)` is only visible when AppDynamics captures a transaction snapshot. Snapshots are sampled — by default, only 1 per 10 minutes per BT, plus slow/error transactions. This means most flag evaluations **won't appear** in snapshot data.

**Mitigation:** Use `DataScope.ANALYTICS` (Java) or `addAnalyticsData()` (Node.js) to send flag data to Transaction Analytics, which captures data for every transaction. But Transaction Analytics requires:
- The Analytics Agent to be deployed
- A Transaction Analytics license (separate from APM licensing in some configurations)
- Analytics configuration in the Controller

This is an important caveat for the Approach B story — the customer needs Transaction Analytics enabled to get full flag evaluation visibility.

### 3. Hybrid OTel Mode Has Limited Language Coverage

The hybrid OTel mode (Approach D) — our recommended path — is only available for Java (≥22.3.0), Node.js, and .NET. Python, PHP, and Go customers cannot use it. Additionally, hybrid mode is not supported on IBM J9/OpenJ9 JVMs. This means different customer segments need different integration paths, complicating the overall story.

Note: **Dual Signal mode** (Java ≥25.6.0) is a separate, heavier option that runs the full OTel Java Instrumentation agent alongside AppDynamics. It provides higher-fidelity OTel data but is explicitly not recommended for extended production use — it's designed for evaluating or transitioning to Splunk Observability Cloud.

### 4. Product Landscape Is in Transition

AppDynamics is now under Splunk/Cisco. The product landscape is shifting:
- Cisco Cloud Observability (CNAO) is being sunset as a standalone product
- The combined Splunk AppDynamics Agent is new and bridging the two worlds
- The long-term convergence path is toward Splunk Observability Cloud (OTel-native)

This means investing heavily in AppDynamics-specific hooks may have diminishing returns as the customer base migrates. The OTel migration path should be the long-term recommendation.

---

## Open Questions (AppDynamics-Specific)

1. **Hybrid mode span ownership:** When the AppDynamics agent runs in hybrid OTel mode, does the LD OTel hook's `feature_flag.*` attributes end up on the agent-generated OTel spans? Need to validate that the agent's OTel spans are registered with the OTel SDK context so the LD hook can write to them.

2. **Transaction Analytics licensing:** Does the customer need a separate Transaction Analytics license to use `DataScope.ANALYTICS` / `addAnalyticsData()`? If so, Approach B becomes less useful for customers without it — snapshot data alone is too sparse.

3. **.NET/PHP custom data gap:** Can we provide a Data Collector configuration template that customers import into their Controller? Would need to target specific LD SDK class/method signatures, which is fragile across SDK versions.

4. **Combined Splunk AppDynamics Agent maturity:** The combined agent is new (2025). How stable is it? Are customers adopting it? Does dual mode work reliably for production workloads?

5. **AppDynamics → Splunk Observability migration:** As customers migrate from traditional AppDynamics to Splunk Observability Cloud, the OTel integration becomes trivially easy (Splunk Observability is OTel-native). Should we focus the AppDynamics story on the migration path rather than building custom hooks for the legacy platform?

6. **Go SDK deprecation:** The AppDynamics Go SDK was EOL'd December 2024. Go customers must use OTel. This actually simplifies our story for Go.

7. **Node.js/Python proxy dependency:** The Node.js and Python AppDynamics agents require a separate Proxy process for Controller communication. Does this affect how the LD hook interacts with the agent API?

---

## Recommended Path Forward

### Phase 1: Validate what works today (1-2 weeks)
- Test Approach A end-to-end: LD OTel tracing hook → OTel Collector → AppDynamics OTLP endpoint
- Confirm flag data appears in AppDynamics Transaction Analytics via ADQL
- Test Approach D: Enable hybrid OTel mode on Java agent → validate LD OTel hook writes to agent-generated OTel spans
- Document the setup for AppDynamics customers already on OTel

### Phase 2: Build the AppDynamics agent hook for Java + Node.js (2-3 weeks)
- Build Approach B hook for Java (richest API: `collectData` with both `DataScope.SNAPSHOTS` and `DataScope.ANALYTICS`)
- Build Approach B hook for Node.js (`addSnapshotData` + `addAnalyticsData`)
- Publish as `@launchdarkly/java-server-sdk-appdynamics` and `@launchdarkly/node-server-sdk-appdynamics`
- **Explicitly document** the Transaction Analytics requirement for full visibility

### Phase 3: OTel Collector dual-pipeline config for AppDynamics (1-2 weeks)
- Build OTel Collector config with dual pipelines: AppDynamics OTLP endpoint + LD OTLP endpoint
- Configure AppDynamics-specific auth (`openTelemetry-Key` header) and regional endpoint
- Publish as documented reference architecture

### Phase 4: Evaluate the .NET/PHP gap (1-2 weeks)
- Assess whether a Data Collector configuration template is viable for .NET/PHP
- If not, document that .NET/PHP customers must use Approach D (hybrid OTel mode) or Approach A (full OTel)
- Consider whether the Python hook is worth building given the limited API (`add_snapshot_data` only, no analytics data)

---

## Sources

### LaunchDarkly
- [LaunchDarkly SDK Hooks](https://launchdarkly.com/docs/sdk/features/hooks)
- [LaunchDarkly OpenTelemetry in Server-Side SDKs](https://launchdarkly.com/docs/sdk/features/opentelemetry)
- [@launchdarkly/node-server-sdk-otel on npm](https://www.npmjs.com/package/@launchdarkly/node-server-sdk-otel)

### AppDynamics — Hybrid OTel Mode (verified sources)
- [Enable Hybrid Mode | Splunk Docs (25.7.0)](https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/25.7.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent/enable-hybrid-mode) — official docs, version requirements and config flags
- [Enable OpenTelemetry in the Java Agent | Splunk Docs (25.6.0)](https://help.splunk.com/en/appdynamics-saas/application-performance-monitoring/25.6.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent) — overview of OTel modes for Java
- [Enable Dual Signal Mode | Splunk Docs (25.7.0)](https://help.splunk.com/en/appdynamics-saas/application-performance-monitoring/25.7.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent/enable-dual-signal-mode) — dual signal mode (distinct from hybrid)
- [Configuring OpenTelemetry | Splunk Docs (25.12.0)](https://help.splunk.com/en/appdynamics-saas/application-performance-monitoring/25.12.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent/configuring-opentelemetry) — OTLP exporter and resource attribute config
- [Integrating OTel and AppDynamics Hybrid Agents | Splunk Community KB](https://community.splunk.com/t5/AppDynamics-Knowledge-Base/Integrating-OTel-and-AppDynamics-Hybrid-Agents-to-correlate/ta-p/731084) — correlating hybrid agents and forwarding to third-party backends; includes `Span.current().setAttribute()` usage
- [Enhancing Observability with OTel and AppDynamics | Splunk Community KB](https://community.splunk.com/t5/AppDynamics-Knowledge-Base/Enhancing-application-Observability-with-OpenTelemetry-and/ta-p/730438)
- [AppDynamics, OpenTelemetry and Auto-instrumentation - Part 2 | Blog](https://chrlic.github.io/appd-mhw-otel-blog-2/) — hybrid agent architecture, OTel span generation details

### AppDynamics — Combined Splunk Agent
- [Introducing a Combined Splunk AppDynamics Agent | Splunk Blog](https://www.splunk.com/en_us/blog/observability/introducing-a-combined-splunk-appdynamics-agent.html) — three modes (AppDynamics, Splunk, Dual), Java/Node/.NET support

### AppDynamics — Agent APIs and Configuration
- [AppDynamics for OpenTelemetry](https://docs.appdynamics.com/appd/24.x/latest/en/application-monitoring/appdynamics-for-opentelemetry)
- [Splunk AppDynamics for OpenTelemetry](https://docs.appdynamics.com/appd/24.x/latest/en/application-monitoring/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry)
- [AppDynamics Java Agent API — Transaction.collectData()](https://sdkdocs.appdynamics.com/javadocs/java-agent-api/v4.5/com/appdynamics/agent/api/Transaction.html)
- [AppDynamics Node.js Agent API Reference](https://docs.appdynamics.com/appd/24.x/latest/en/application-monitoring/install-app-server-agents/node-js-agent/node-js-agent-api-reference)
- [AppDynamics Python Agent API Guide](https://docs.appdynamics.com/appd/23.x/latest/en/application-monitoring/install-app-server-agents/python-agent/python-agent-api/python-agent-api-guide)
- [AppDynamics Data Collectors](https://docs.appdynamics.com/appd/24.x/latest/en/application-monitoring/configure-instrumentation/data-collectors)
- [AppDynamics Analytics Events API](https://docs.appdynamics.com/appd/24.x/24.3/en/extend-cisco-appdynamics/cisco-appdynamics-apis/analytics-events-api)
- [AppDynamics Metric and Snapshot API](https://docs.appdynamics.com/appd/24.x/latest/en/extend-cisco-appdynamics/cisco-appdynamics-apis/metric-and-snapshot-api)
- [AppDynamics HTTP Request Actions and Templates](https://docs.appdynamics.com/appd/23.x/latest/en/appdynamics-essentials/alert-and-respond/actions/http-request-actions-and-templates)
- [Cisco Cloud Observability](https://docs.appdynamics.com/observability/cisco-cloud-observability/en/about-cisco-cloud-observability)
- [AppDynamics Custom Match Rules](https://docs.appdynamics.com/appd/24.x/latest/en/application-monitoring/configure-instrumentation/transaction-detection-rules/custom-match-rules)
- [AppDynamics Transaction Snapshots](https://docs.appdynamics.com/appd/24.x/latest/en/application-monitoring/business-transactions/troubleshoot-business-transaction-performance-with-transaction-snapshots)
- [Java Agent Configuration Properties](https://docs.appdynamics.com/appd/23.x/latest/en/application-monitoring/install-app-server-agents/java-agent/administer-the-java-agent/java-agent-configuration-properties)
