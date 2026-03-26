# Goal 2: Getting AppDynamics Telemetry into LaunchDarkly

How do we get LD-enriched performance data from AppDynamics customers (who don't use OTel) into LaunchDarkly for Guardian?

---

## Does This Document Apply to You?

This exploration is specifically about the hard case: **AppDynamics customers on traditional agents who don't have an OTel SDK in their app.** If the customer is on any of the following setups, Goal 2 is already solved by the standard OTel Collector dual-pipeline — no special work needed:

| AppDynamics Setup | Goal 2 Solution | This Doc Applies? |
|---|---|---|
| **OTel SDK → Collector → AppDynamics OTLP** (no agent) | Add second Collector pipeline to LD. Done. | **No** — already solved |
| **CCO / CNAO (Kubernetes, OTel-native)** | Same as above | **No** |
| **Combined Splunk AppDynamics Agent (Splunk/Dual mode)** | OTel spans available, route via Collector | **No** |
| **Traditional agent + Hybrid OTel mode (Java/Node/.NET)** | Agent generates OTel spans → Collector → LD. See Option 6. | **Partially** — Option 6 covers it |
| **Traditional agent only, no OTel** | This is the hard case. Read on. | **Yes** |

---

## The Core Challenge

With OTel, you own the trace pipeline — you can fan out spans to multiple backends via the Collector. With traditional AppDynamics agents, **AppDynamics owns the pipeline**. The agent captures Business Transactions internally and ships them to the Controller. There's no "tap" you can hook into to fork traces before they leave.

AppDynamics has several characteristics that shape the available options:

- **Transaction snapshots are sampled** — AppDynamics only captures detailed snapshots periodically (default: 1 per 10 min per BT) or on slow/error conditions. This means an API-pull approach would only get sampled data.
- **Transaction Analytics captures every transaction** — but requires the Analytics Agent + potentially separate licensing. Analytics data is queryable via ADQL and accessible via the Analytics Events API.
- **HTTP Request Actions (webhooks)** — AppDynamics can push event data to external endpoints via policy-based actions, which opens up some push-based options.
- **The hybrid OTel mode** — the agent itself can become an OTel span producer, giving you a full OTel pipeline to work with alongside native AppDynamics data.

---

## Option 1: Hook Dual-Write (In-Process, Flag Data Only)

The LD hook writes to the AppDynamics agent (for AppDynamics) AND constructs a lightweight OTel span that gets sent to LD's OTLP endpoint. The hook becomes the fan-out point.

```
  App
   │
   ├── LD Hook ──→ AppDynamics Agent SDK (collectData / addSnapshotData)
   │                   │
   │                   └──→ AppDynamics Controller (their normal path)
   │
   └── LD Hook ──→ Lightweight OTel Span (constructed in-process)
                       │
                       └──→ LD OTLP endpoint (via HTTP POST)
```

**What this means practically:**
- The hook fires `afterEvaluation` and does two things: writes to the AppDynamics agent AND builds a minimal OTLP span payload with flag data + whatever request context is available
- The span sent to LD doesn't need to be a "real" OTel span — just a valid OTLP protobuf payload with the right attributes
- Could use a tiny embedded OTLP exporter (just HTTP POST with protobuf) — no full OTel SDK needed

**Pros:**
- No infrastructure changes. Pure code-level solution
- Customer controls exactly what data goes to LD
- Works anywhere a traditional AppDynamics agent works (with a programmatic API — Java, Node.js, Python)

**Cons:**
- The hook only has flag evaluation data, not the full request trace. It doesn't know latency, HTTP status code, error state — those are things the AppDynamics agent captures automatically but doesn't expose back to your code during the request
- You'd need the app to manually pass performance data into the span — getting closer to "just use OTel"
- Two network paths from the app (AppDynamics agent + LD endpoint)
- Doesn't work for .NET/PHP (no programmatic SDK for the AppDynamics side)

**Verdict:** Solves the "send flag data to LD" problem but doesn't solve the "send *correlated performance data* to LD" problem. If Guardian only needs the flag evaluation event (context key + flag key + variation + timestamp), this works. If Guardian needs the HTTP span (latency, status code, errors), this falls short.

---

## Option 2: Request Wrapper Bridge (In-Process, Flag + Perf Data)

A middleware layer wraps each request, captures performance data (timing, status, errors), and the LD hook enriches it with flag data. The combined payload gets sent to LD.

```
  Request ──→ Middleware (start timer)
                 │
                 ├── App logic + LD flag evals
                 │      │
                 │      └── LD Hook → AppDynamics Agent (for AppDynamics)
                 │
                 └── Middleware (end timer, capture status)
                        │
                        └── Build OTLP span: timing + status + flag data
                               │
                               └── POST to LD OTLP endpoint
```

**What this means practically:**
- Express/Koa/Fastify/Spring/ASP.NET middleware captures: start time, end time, HTTP method, route, status code, any exceptions
- The LD hook stashes flag evaluations somewhere request-scoped (e.g., AsyncLocalStorage in Node.js, ThreadLocal/RequestContext in Java)
- On response finish, the middleware collects everything, builds an OTLP span, and sends it to LD
- This is essentially "build a mini OTel SDK" that only does the one thing LD needs

**Pros:**
- Gets Guardian the full picture: flag evaluation + performance data
- No infrastructure changes
- Can be packaged as a single `@launchdarkly/appdynamics-bridge` package
- Can cover any language/framework since the LD-bound data path is independent of the AppDynamics agent API

**Cons:**
- You're reinventing OTel instrumentation, just scoped down
- Doesn't capture downstream spans (DB queries, external calls) — only the top-level HTTP span
- Maintenance burden: different middleware for each web framework
- Customers might reasonably ask "why not just add OTel at this point?"

**Verdict:** The most complete code-level solution. Viable but has an uncomfortable amount of overlap with "just use OTel." The value prop is: "you don't need to deploy a Collector or change your AppDynamics setup." Could be packaged as `@launchdarkly/appdynamics-guardian-bridge`.

---

## Option 3: AppDynamics API Pull (Infrastructure-Level)

A service queries the AppDynamics Controller APIs for transaction data that contains LD flag data, converts it to OTLP, and forwards to LD.

```
  App ──→ AppDynamics Agent ──→ AppDynamics Controller
                                        │
                                        │ REST API / Analytics Events API
                                        ▼
                                 ┌──────────────┐
                                 │  LD Bridge   │  (pull transactions with LD flag data)
                                 │  Service     │  (convert to OTLP)
                                 └──────┬───────┘
                                        │
                                        ▼
                                  LD OTLP Endpoint
```

**Two sub-options for the pull:**

**3a. Transaction Snapshot API:**
- Pull snapshots matching LD custom data via the Metric and Snapshot REST API
- Contains full call graphs, exit calls, timing data
- **Problem:** Snapshots are sampled (default 1 per 10 min per BT). Most transactions won't have snapshots. This means most flag evaluations won't be captured.

**3b. Transaction Analytics / Events API:**
- Query ADQL: `SELECT segments.userData.launchdarkly.flag.key, responseTime, statusCode FROM transactions WHERE segments.userData.launchdarkly.flag.key IS NOT NULL`
- Analytics captures every transaction (not sampled) when enabled
- Returns structured data including timing and custom fields
- **Problem:** Requires Transaction Analytics to be enabled + Analytics Agent deployed + analytics license

**Pros:**
- Zero code changes in the customer app (if flag data is already being written via Approach B hook)
- Gets real performance data from AppDynamics
- Clean separation of concerns

**Cons:**
- **Latency.** AppDynamics data has ingestion delay. Guardian needs near-real-time data for regression detection. Polling adds significant latency
- **API rate limits.** AppDynamics Controller REST API has quotas. Analytics Events API returns max 10,000 results per query
- **Cost.** AppDynamics licensing for API access and analytics features
- **Complexity.** Customer needs Controller API credentials, deploy bridge service
- **Snapshot sampling (3a):** Only captures a fraction of transactions — insufficient for Guardian
- **Analytics dependency (3b):** Requires Transaction Analytics licensing and setup

**Verdict:** Transaction Analytics (3b) is more promising than the Snapshot API (3a) because it captures every transaction rather than sampled snapshots. But the latency and complexity issues remain for both sub-options. Not recommended for Guardian's near-real-time use case.

---

## Option 4: AppDynamics HTTP Request Actions / Webhooks (Push-Based)

AppDynamics has a **webhook/HTTP request action** capability. Policies can trigger HTTP requests to external endpoints when specific events occur.

```
  App ──→ AppDynamics Agent ──→ AppDynamics Controller
                                        │
                                        │ Policy: Health Rule Violation
                                        │ Action: HTTP Request to LD endpoint
                                        ▼
                                  ┌──────────────────┐
                                  │  HTTP Request     │
                                  │  Template          │
                                  │  → LD Endpoint    │
                                  └──────────────────┘
```

**What this means practically:**
- Configure an HTTP Request Template with the LD OTLP endpoint URL and auth headers
- Create a Policy that fires on: health rule violations, error events, slow transaction events
- The template payload includes templating variables for event details, application context, etc.
- AppDynamics pushes event data to LD when conditions are met

**Pros:**
- Push-based (no polling, lower latency than Option 3)
- No code changes or infrastructure to deploy
- Pre-built templates exist for many integrations (PagerDuty, Slack, ServiceNow, etc.)
- AppDynamics-native — customers already understand policies and actions

**Cons:**
- **Event-driven, not trace-driven.** HTTP Request Actions fire on events (health rule violations, errors, etc.), NOT on every transaction. This is fundamentally different from what Guardian needs — Guardian wants performance data correlated with flag evaluations for EVERY request, not just degraded ones
- **No trace data in the payload.** The webhook payload contains event metadata (application, tier, node, BT name, health rule details), NOT trace/span data (latency, status code, call graph). The templating variables are for alerting context, not observability data
- **Can't send OTLP.** The payload format is free-form JSON/XML defined in the template, NOT OTLP protobuf. LD would need a custom receiver to parse AppDynamics webhook payloads
- **One-directional for anomalies only.** This is an alerting mechanism, not a telemetry pipeline

**Verdict:** Not viable for Guardian's use case. HTTP Request Actions are designed for alerting workflows (e.g., "page someone when the error rate spikes"), not for streaming telemetry data. The payload doesn't contain the trace-level data LD needs, and it only fires on exceptional conditions, not on every transaction. However, this could be useful as a **supplementary signal** for LD — e.g., AppDynamics detects a health rule violation during a rollout and notifies LD to trigger an automated rollback. That's a different use case from Guardian's metric correlation, though.

---

## Option 5: Lightweight OTel Sidecar (Hybrid)

Instead of asking the customer to adopt OTel in their app, deploy a thin OTel Collector as a sidecar that receives only LD-relevant data from the hook via a local HTTP endpoint.

```
  App
   │
   ├── LD Hook ──→ AppDynamics Agent (unchanged)
   │
   └── LD Hook ──→ HTTP POST to localhost:4318
                       │
                  ┌────▼─────────────┐
                  │  OTel Collector   │  (minimal config, local only)
                  │  - OTLP receiver  │
                  │  - OTLP exporter  │
                  │    → LD endpoint  │
                  └──────────────────┘
```

**What this means practically:**
- The hook does dual-write: AppDynamics agent + a local OTLP POST
- A minimal OTel Collector sidecar handles batching, retry, backpressure
- Customer deploys one container alongside their app

**Pros:**
- Leverages existing OTel Collector infrastructure (well-tested)
- Hook stays simple — just POST a span payload to localhost
- Collector handles LD auth, batching, retry
- Could be packaged as a Docker image or Helm chart

**Cons:**
- Still requires the request wrapper (Option 2) to get performance data
- "Deploy a sidecar" is infrastructure work, even if minimal
- Customers may see this as "you're making me use OTel with extra steps"

**Verdict:** Good middle ground if the customer absolutely won't add OTel SDK to their app but will deploy a sidecar. Trades code complexity for infrastructure complexity.

---

## Option 6: Traditional Agent + Hybrid OTel Mode (Recommended)

Enable the AppDynamics agent's hybrid OTel mode, which makes the agent simultaneously generate native AppDynamics data AND OTel spans. Add the LD OTel hook to write flag data to the OTel spans. Use the OTel Collector for dual-pipeline routing.

```
  App (LD SDK + AppDynamics Agent [hybrid mode] + LD OTel Hook)
   │
   │  Agent generates BOTH native AppDynamics data AND OTel spans
   │
   ├── Native AppDynamics data (automatic, in-process)
   │      │
   │      └──→ AppDynamics Controller (full BTs, snapshots, all features)
   │
   └── OTel spans (generated by agent in hybrid mode)
          │
          │  LD OTel Hook writes feature_flag.* to active OTel spans
          │
          └──→ OTel Collector ──→ LD OTLP endpoint (filtered)
```

**What this means practically:**
- Customer configures their existing AppDynamics agent for hybrid OTel mode (a configuration change, not a code change — involves agent config properties)
- The agent begins generating OTel spans alongside its native Business Transaction data
- The LD OTel tracing hook (`@launchdarkly/node-server-sdk-otel`) writes `feature_flag.*` attributes to active OTel spans via the standard Span API
- Native AppDynamics data flows to the Controller as before — all existing dashboards, BTs, Health Rules, and alerting work unchanged
- OTel spans are exported via OTLP to a Collector, which filters (only flag-enriched spans) and forwards to LD

**What the customer keeps from the traditional agent:**
- Full Business Transaction detection and correlation
- All existing AppDynamics dashboards, Health Rules, Policies, Actions
- Automatic discovery and instrumentation of frameworks, databases, messaging
- Transaction snapshots with full call graphs
- Application flow maps, tier/node topology

**What the hybrid OTel mode adds:**
- A standard OTel Span API that the LD hook can write to
- An OTLP export path that can fan out via a Collector → LD
- OTel-format spans with HTTP attributes (latency, status codes, errors) that LD needs for Guardian

**How hybrid mode produces OTel spans:**
- The AppDynamics agent **generates** OTel spans from the same request instrumentation it uses for native data — the agent is the OTel span source
- The agent creates OTel-format spans alongside its proprietary Business Transaction data
- Community documentation (Splunk Community KB) shows that application code can use `Span.current().setAttribute()` to add custom attributes to agent-generated spans in hybrid mode — this strongly suggests the agent registers its spans with the standard OTel SDK context
- **Implication for LD:** If `Span.current()` works, the LD OTel hook (which writes to the active span via the same API) should be able to write `feature_flag.*` attributes to the agent-generated spans. **This still needs end-to-end validation but the signal is positive.**

**Pros:**
- **Uses existing LD tooling.** The LD OTel tracing hook already exists. The Collector config already exists. LD's OTLP ingest already exists. Minimal or no new LD code needed.
- **Uses existing AppDynamics capability.** Hybrid OTel mode is a supported feature.
- **Traditional agent stays primary.** Customer's AppDynamics experience is unchanged.
- **Full Guardian data.** LD gets flag evaluations AND correlated HTTP performance data.
- **Standard OTel dual-export pattern.** Well-understood, battle-tested.

**Cons:**
- **Language coverage:** Hybrid OTel mode is only available for Java (≥22.3.0), Node.js, and .NET. Python, PHP, and Go (deprecated) customers cannot use this approach.
- Not supported on IBM J9/OpenJ9 JVMs.
- Customer must configure the agent for hybrid output and deploy an OTel Collector.
- The AppDynamics correlation header is injected into OTel baggage — potential overhead.
- The Controller creates separate views for native vs. OTel data, which may confuse some users.
- **End-to-end validation still needed:** Community evidence suggests `Span.current()` works in hybrid mode (positive signal), but LD hook integration hasn't been tested yet.

**Setup cost:**
1. Configure AppDynamics agent for hybrid OTel mode (JVM flags — see [HYBRID-MODE-SETUP.md](HYBRID-MODE-SETUP.md) for Java details)
2. The OTel SDK may already be bootstrapped by the agent in hybrid mode — or may need manual setup (~20 lines)
3. Add LD OTel hook: `hooks: [new TracingHook()]` (one line)
4. Deploy OTel Collector with dual-pipeline config (see `EXPLORATION.md` → Goal 2 architecture)

**Verdict:** This is the best option for AppDynamics customers on Java, Node.js, or .NET who are willing to enable hybrid mode. It solves both Goal 1 (enrichment) and Goal 2 (dual-export to LD) using largely existing tooling. The biggest risk is the span context validation question — if the agent's OTel spans aren't in the OTel SDK context, the LD hook can't write to them, and this approach falls apart.

---

## Option 7: Analytics Events API Bridge (AppDynamics-Specific)

AppDynamics' Analytics Events API allows publishing custom events to the Events Service, which can be queried via ADQL. This leverages a unique AppDynamics capability.

```
  App
   │
   ├── LD Hook ──→ AppDynamics Agent (collectData with DataScope.ANALYTICS)
   │                   │
   │                   └──→ Controller ──→ Events Service (Transaction Analytics)
   │
   └── LD Hook ──→ Analytics Events API (custom event schema)
                       │
                       └──→ Events Service (custom "launchdarkly_evaluations" schema)
```

**Wait — but how does this get data to LD?**

It doesn't directly. This option addresses a different angle: rather than trying to export AppDynamics data to LD, you write LD flag evaluation data into AppDynamics Analytics as custom events, enabling rich querying and dashboarding within AppDynamics. For getting data TO LD, you'd still need one of the other options.

**However,** the Analytics Events API is bidirectional — you can both publish and query. A bridge service could:
1. Query the Events Service for flag evaluation events with correlated performance data
2. Convert to OTLP and forward to LD

This is essentially Option 3b (API Pull) but using the Analytics Events API instead of the Transaction Snapshot API, with the advantage that analytics data is not sampled.

**Verdict:** Not a standalone solution for Goal 2, but could complement Approach B (hook → agent API) by ensuring flag data is in Transaction Analytics and queryable. The bridge service version has the same latency problems as Option 3.

---

## Comparison Matrix

| Option | Sends flag data to LD | Sends perf data to LD | Infra changes | Code changes | Latency | Language support | Viable? |
|--------|----------------------|----------------------|---------------|-------------|---------|-----------------|---------|
| **1: Hook dual-write** | Yes | No | None | Small | Real-time | Java, Node.js, Python | Partial — no perf data |
| **2: Request wrapper** | Yes | Yes (HTTP span only) | None | Medium | Real-time | Any (framework-specific) | Yes — best code-only option |
| **3a: Snapshot API pull** | Yes (sampled) | Yes (sampled) | Bridge service | None | Minutes | Any | No — too slow, sampled data |
| **3b: Analytics API pull** | Yes | Yes | Bridge service | None | Minutes | Java, Node.js (analytics API) | Marginal — latency issue |
| **4: HTTP Request Actions** | No (event-level, not trace) | No | None | None | Event-driven | Any | No — wrong abstraction |
| **5: OTel sidecar** | Yes | Yes (HTTP span only) | Sidecar container | Medium | Real-time | Java, Node.js, Python | Yes — if infra changes OK |
| **6: Hybrid OTel mode** | Yes | Yes (HTTP span + more) | Collector | Small (config) | Real-time | **Java, Node.js, .NET only** | **Yes — recommended** |
| **7: Analytics Events bridge** | Yes (if analytics enabled) | Yes (if analytics enabled) | Bridge service | Small | Minutes | Java, Node.js | No — latency, same as 3b |

---

## Assessment

For Guardian specifically, LD needs: context key, flag key, variation, AND correlated performance data (latency, errors). Options 1, 4, and 7 don't fully get there. Options 3a/3b are too slow. Option 4 is the wrong abstraction entirely.

**Option 6 (Hybrid OTel Mode) is the clear winner** for Java, Node.js, and .NET customers willing to enable it. It uses existing tooling on both sides, solves both goals, and has the smallest custom code surface area. The critical validation question is whether the LD OTel hook can write to agent-generated OTel spans.

**For Python, PHP, and Go customers,** Option 6 is not available:
- **Go:** AppDynamics Go SDK is deprecated (EOL Dec 2024). Customer must migrate to OTel SDK → Approach A. This is actually the simplest case.
- **Python:** Option 2 (Request Wrapper Bridge) is the fallback. Python's AppDynamics agent API is limited (`add_snapshot_data` only, no analytics data API).
- **PHP:** Option 2 (Request Wrapper Bridge) is the only viable path. PHP has no programmatic custom data API in the AppDynamics agent.

**For customers who absolutely refuse any changes,** Option 4 (HTTP Request Actions) could serve as a lightweight alerting integration — "AppDynamics detects degradation, notifies LD to pause a rollout" — but this is a different use case from Guardian's metric correlation.

### Recommendation

**Primary path:** Option 6 (Hybrid OTel Mode) for Java, Node.js, and .NET. Enable hybrid mode on the existing agent, add the LD OTel hook, deploy a Collector with dual-pipeline config. Validate the span context question first.

**Fallback for hybrid-mode-resistant customers (Java/Node.js):** Option 2 (Request Wrapper Bridge). Package as `@launchdarkly/appdynamics-guardian-bridge`. More custom code to build and maintain, but zero OTel dependency.

**For Python/PHP customers:** Option 2 (Request Wrapper Bridge) is the primary path since Option 6 isn't available. Alternatively, advocate for full OTel migration (Approach A from EXPLORATION.md).

**For Go customers:** Advocate for OTel migration (the Go SDK is deprecated anyway).

**Supplementary integration (different use case):** Option 4 (HTTP Request Actions) for automated rollback triggers — AppDynamics health rule violation → webhook to LD → pause/rollback a flag change. This complements Guardian but doesn't replace it.

### Key Challenges Shaping the Recommendation

The AppDynamics integration has several structural challenges:
1. **Per-language agents with different API surfaces** — .NET/PHP have no programmatic custom data API at all
2. **Hybrid OTel mode is limited to Java/Node/.NET** — Python, PHP, and Go customers can't use the recommended path
3. **Transaction snapshots are sampled** — custom data visibility depends on snapshot capture or Transaction Analytics licensing
4. **The product landscape is in transition** — AppDynamics → Splunk convergence, CNAO sunset, combined agent

**The strategic recommendation leans strongly toward OTel adoption** because:
- The hybrid mode already gets customers most of the way to OTel
- The Go SDK is deprecated
- The Splunk/Cisco convergence is pushing toward OTel anyway
- The .NET/PHP custom data gap makes vendor-specific hooks unreliable

### Long-Term View

AppDynamics customers are on a migration path toward Splunk Observability Cloud, which is OTel-native. As customers migrate:
- The OTel integration becomes trivially easy (Approach A — existing LD tooling)
- No custom AppDynamics-specific hooks needed
- Standard OTel Collector dual-pipeline handles everything

Investing heavily in AppDynamics-specific hooks may have diminishing returns as the customer base migrates. The recommended investment is:
1. **Validate** hybrid OTel mode works with the LD OTel hook (low effort, high signal)
2. **Build** lightweight Java + Node.js hooks for traditional agent customers (moderate effort)
3. **Document** the OTel migration path as the long-term recommendation
4. **Skip** deep investment in .NET/PHP/Python AppDynamics-specific hooks (the ROI isn't there given the migration trajectory)
