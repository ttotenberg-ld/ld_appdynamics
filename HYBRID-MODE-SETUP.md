# Hybrid OTel Mode Setup: Java + AppDynamics/Splunk + LaunchDarkly

A setup guide for enabling AppDynamics hybrid OTel mode in a Java environment and integrating it with LaunchDarkly's OTel tracing hook for guarded releases.

---

## What This Achieves

After setup, the customer's Java services will:
1. Continue sending native AppDynamics data to the Controller (BTs, snapshots, Health Rules — unchanged)
2. Simultaneously emit OTel spans via OTLP, enriched with LaunchDarkly flag evaluation data (`feature_flag.key`, `feature_flag.context.key`, `feature_flag.provider_name`, variation value)
3. Route those enriched OTel spans to both AppDynamics (via OTLP ingest) and LaunchDarkly (for Guardian) through an OTel Collector

---

## Prerequisites

- AppDynamics Java Agent **≥22.3.0** (for hybrid mode support)
- LaunchDarkly Java Server SDK **≥7.4.0** (for Hook interface support)
- An OTel Collector deployed (sidecar, DaemonSet, or standalone)
- JVM must NOT be IBM J9/OpenJ9 (hybrid mode is not supported on these)

---

## Part 1: AppDynamics / Splunk Side

### Step 1: Enable Hybrid OTel Mode on the Java Agent

Add the following JVM flags to the application's startup command, alongside the existing `-javaagent` flag for AppDynamics:

**Java Agent 22.3.0–25.2.0:**
```bash
java \
  -javaagent:/path/to/appd/javaagent.jar \
  -Dappdynamics.opentelemetry.enabled=true \
  -Dotel.traces.exporter=otlp \
  -Dotel.exporter.otlp.traces.endpoint=http://<collector-host>:4317 \
  # ... existing AppDynamics agent config flags ...
  -jar myapp.jar
```

**Java Agent 25.3.0+:**
```bash
java \
  -javaagent:/path/to/appd/javaagent.jar \
  -Dagent.deployment.mode=hybrid \
  -Dotel.traces.exporter=otlp \
  -Dotel.exporter.otlp.traces.endpoint=http://<collector-host>:4317 \
  # ... existing AppDynamics agent config flags ...
  -jar myapp.jar
```

**Java Agent 25.7.0+ (env var option):**
```bash
export AGENT_DEPLOYMENT_MODE=hybrid
export OTEL_TRACES_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://<collector-host>:4317

java \
  -javaagent:/path/to/appd/javaagent.jar \
  -jar myapp.jar
```

### Step 2: Configure Service Name and Resource Attributes

If `service.name` is not explicitly set, it defaults to the AppDynamics tier name. To set it explicitly:

```bash
-Dotel.resource.attributes="service.name=my-service,service.namespace=my-namespace"
```

Or via `otel-config.yml` in the agent directory (if the agent version supports it).

### Step 3: Verify Hybrid Mode Is Working

After restarting the application:
1. Check the AppDynamics Controller — native BT data should continue flowing as before
2. Check the Controller's source selector — you should see "All Sources," "AppDynamics," and "OpenTelemetry" filter options
3. Verify the OTel Collector is receiving spans from the agent on the configured endpoint

### Note on Dual Signal Mode (Not Recommended for Production)

Dual Signal mode (`-Dagent.deployment.mode=dual`, Java ≥25.6.0) runs the full OTel Java Instrumentation agent alongside AppDynamics. It produces higher-fidelity OTel data but consumes more resources. It is explicitly **not recommended for extended production use** — it's designed for evaluating or transitioning to Splunk Observability Cloud. For a stable production setup, use **hybrid mode**.

---

## Part 2: LaunchDarkly Side

### Step 1: Add the LD OTel Tracing Hook Dependency

**Maven:**
```xml
<dependency>
  <groupId>com.launchdarkly</groupId>
  <artifactId>launchdarkly-java-server-sdk-otel</artifactId>
  <version>1.2.0</version> <!-- check for latest -->
</dependency>
```

**Gradle:**
```groovy
implementation 'com.launchdarkly:launchdarkly-java-server-sdk-otel:1.2.0'
```

### Step 2: Register the Hook with the LD Client

```java
import com.launchdarkly.sdk.server.*;
import com.launchdarkly.sdk.server.integrations.OpenTelemetryTracingHook;

LDConfig config = new LDConfig.Builder()
    .hooks(
        Components.hooks()
            .add(new OpenTelemetryTracingHook())
    )
    .build();

LDClient client = new LDClient("sdk-key", config);
```

### What the Hook Does

On every `client.variation()` / `client.variationDetail()` call, the hook:
1. Gets the **currently active OTel span** (via `Span.current()`)
2. Adds a **span event** named `feature_flag` with attributes:
   - `feature_flag.key` — the flag key
   - `feature_flag.context.key` — the evaluation context key
   - `feature_flag.provider_name` — `"LaunchDarkly"`
   - The evaluated value (optionally)
3. v1.2+ also decorates spans with LD project/environment info

**Why this works with hybrid mode:** In hybrid mode, the AppDynamics agent generates OTel spans and registers them with the OTel SDK context. When the LD hook calls `Span.current()`, it finds the agent-generated span and writes the `feature_flag` event to it. The enriched span then flows out via OTLP to the Collector.

> **Validation needed:** While community documentation shows `Span.current().setAttribute()` works in hybrid mode, the LD hook's specific use of span *events* (not just attributes) should be tested end-to-end. The mechanism is the same (`Span.current()` → write to span), but it's worth confirming events appear on the exported spans.

---

## Part 3: OTel Collector Dual-Pipeline Configuration

The Collector receives OTel spans from the hybrid agent (enriched with LD flag data) and routes them to two destinations:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:

  # LD-specific filtering: only send flag-relevant traces to LD
  filter/launchdarkly-spanevents:
    # Drop all span events EXCEPT feature_flag (where inExperiment=true) and exception
    # See: https://launchdarkly.com/docs/sdk/features/opentelemetry-server-side#expand-configuring-the-collector

  filter/launchdarkly-spans:
    # Drop spans that have neither http.route attribute nor remaining span events

  groupbytrace:
    wait_duration: 10s

exporters:
  # Pipeline 1: Full-fidelity export to AppDynamics
  otlphttp/appdynamics:
    endpoint: https://<region>-sls-agent-api.saas.appdynamics.com
    headers:
      openTelemetry-Key: "<your-appd-otel-key>"

  # Pipeline 2: Filtered export to LaunchDarkly
  otlphttp/launchdarkly:
    endpoint: https://otel.observability.app.launchdarkly.com
    headers:
      Authorization: "<your-ld-sdk-key>"

service:
  pipelines:
    # Everything goes to AppDynamics (full fidelity)
    traces/appdynamics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/appdynamics]

    # Only flag-enriched traces go to LD (filtered)
    traces/launchdarkly:
      receivers: [otlp]
      processors:
        - filter/launchdarkly-spanevents
        - filter/launchdarkly-spans
        - groupbytrace
        - batch
      exporters: [otlphttp/launchdarkly]
```

**Notes:**
- Replace `<region>` with your AppDynamics SaaS region (e.g., `pdx`, `syd`, `fra`)
- The AppDynamics OTLP endpoint supports **HTTP only** (no gRPC) — use `otlphttp`, not `otlp`
- The LD filtering processors are documented in full at the [LD OTel Collector config docs](https://launchdarkly.com/docs/sdk/features/opentelemetry-server-side#expand-configuring-the-collector) — the filter rules above are simplified placeholders. Refer to the official LD docs for the exact processor configuration.
- The AppDynamics pipeline (Pipeline 1) should send **all spans unfiltered** — AppDynamics derives metrics and BTs from traces, so filtering would affect their data
- If you already have an OTel Collector in your infrastructure, add these pipelines to the existing config rather than deploying a new Collector

---

## End-to-End Data Flow

```
  Java Service
   │
   │  AppDynamics Agent (hybrid mode)
   │  ├── Native AppDynamics data ──→ AppDynamics Controller
   │  │     (BTs, snapshots, Health Rules — unchanged)
   │  │
   │  └── OTel spans (OTLP) ──→ OTel Collector
   │        │
   │        │  LD OTel Hook has written feature_flag.* events
   │        │  to these spans in-process via Span.current()
   │        │
   │        ├── Pipeline 1 (all spans) ──→ AppDynamics OTLP endpoint
   │        │     (AppDynamics derives metrics from OTel traces too)
   │        │
   │        └── Pipeline 2 (filtered) ──→ LaunchDarkly OTLP endpoint
   │              (Guardian correlates flag evals with perf data)
   │
   │  LaunchDarkly SDK
   │  └── Flag evaluations ──→ LD (via SDK streaming connection, as usual)
```

---

## What to Validate

Before rolling this out to production, confirm these in a staging/dev environment:

1. **`Span.current()` returns the agent-generated span.** In your app code (not in LD hook — just for testing), add:
   ```java
   import io.opentelemetry.api.trace.Span;
   Span span = Span.current();
   System.out.println("Span valid: " + span.getSpanContext().isValid());
   System.out.println("Span ID: " + span.getSpanContext().getSpanId());
   ```
   If this prints a valid span ID during a request, the agent is registering spans with the OTel context.

2. **LD flag data appears on exported spans.** After enabling the LD OTel hook, check the Collector's debug output or a span viewer — the exported spans should contain `feature_flag` span events with `feature_flag.key`, `feature_flag.context.key`, etc.

3. **Flag data reaches LD.** In the LaunchDarkly UI, check that Guardian / Guarded Rollouts can see flag evaluations correlated with performance metrics for the instrumented service.

4. **Native AppDynamics data is unaffected.** Verify that BTs, snapshots, and Health Rules in the AppDynamics Controller continue working as before.

---

## Sources

- [Enable Hybrid Mode | Splunk Docs (25.7.0)](https://help.splunk.com/en/appdynamics-on-premises/virtual-appliance-self-hosted/25.7.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent/enable-hybrid-mode)
- [Enable OpenTelemetry in the Java Agent | Splunk Docs (25.6.0)](https://help.splunk.com/en/appdynamics-saas/application-performance-monitoring/25.6.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent)
- [Configuring OpenTelemetry | Splunk Docs (25.12.0)](https://help.splunk.com/en/appdynamics-saas/application-performance-monitoring/25.12.0/splunk-appdynamics-for-opentelemetry/instrument-applications-with-splunk-appdynamics-for-opentelemetry/enable-opentelemetry-in-the-java-agent/configuring-opentelemetry)
- [Integrating OTel and AppDynamics Hybrid Agents | Splunk Community KB](https://community.splunk.com/t5/AppDynamics-Knowledge-Base/Integrating-OTel-and-AppDynamics-Hybrid-Agents-to-correlate/ta-p/731084)
- [LaunchDarkly OTel Collector Configuration](https://launchdarkly.com/docs/sdk/features/opentelemetry-server-side#expand-configuring-the-collector)
- [LaunchDarkly Java Server SDK OTel Integration](https://launchdarkly.com/docs/sdk/features/opentelemetry)
