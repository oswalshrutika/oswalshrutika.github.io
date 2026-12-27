# TradePrep  /  Monitoring and Observability

Subject 24  •  8 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [24.01–08  Observing a trading request from both sides](#ch-24-01)

- [24.09–18  Golden signals, RED and USE](#ch-24-09)

- [24.19–24  Percentiles and metric types under missing data](#ch-24-19)

- [24.25–32  Alerts people can act on](#ch-24-25)

- [24.33–38  Monit checks and bounded restart control](#ch-24-33)

- [24.39–45  Choosing a telemetry stack and following a trace](#ch-24-39)

- [24.46–50  Project · Design a market-open monitoring system](#ch-24-46)

- [24.lab  Trading dashboard field guide](#ch-24-lab)

---

<a id="ch-24-01"></a>

## 24.01–08  Observing a trading request from both sides

Monitoring asks whether the expected service is healthy. Observability also lets an engineer explain an unexpected failure using the evidence a system emits.

### How do you start with a user question?

**Syllabus**  24.01  Monitoring fundamentals · 24.02  Observability

Choose an outcome such as “Can the desk cancel an order before a cutoff?” Define the eligible population, expected time and what happens when a reply is missing. Instrument boundaries that distinguish validation, queuing, transport, partner processing and delivery. Design for questions such as whether one release and one route interact badly.

A fixed dashboard is fast for known failure modes. Investigating a new combination requires correlated, queryable data with consistent service identity, deployment version and time. Collecting everything can make both cost and privacy risk unmanageable.

**Observability in an unfamiliar failure**  A monitor can detect a high rejection rate. To ask why one account failed only on a particular revision, correlate bounded route metrics, a trace across the validation stages and restricted logs containing the rule version. Instrument missing decision points. Logging every customer payload adds privacy risk without necessarily making the decision explainable.

**Interview follow-up**  What if telemetry stops during an outage?

Monitor collector health and last sample age independently. Mark data unavailable and use an external probe instead of reporting zero errors.

### What does each signal contribute?

**Syllabus**  24.03  Logs · 24.04  Metrics · 24.05  Traces · 24.06  Events

| Evidence | Question answered | Limitation |
|---|---|---|
| Metric | How many and how slow across a cohort? | Aggregation can hide individual causes |
| Log | What decision or exception occurred for this ID? | Missing or delayed entries can mislead |
| Trace | Which spans formed the critical path? | Sampling may omit the failing transaction |
| Event | What changed, such as a rollout or failover? | Coincidence alone cannot prove causation |

Use bounded labels for metrics and protected identifiers in logs and traces. Link an example from an anomalous histogram bucket to a trace, then inspect the matching event journal.

**Interview follow-up**  Where should an order ID go?

Use a controlled log or trace field. An unbounded time series per order can exhaust monitoring resources.

### How do white-box and black-box checks disagree?

**Syllabus**  24.07  White-box monitoring · 24.08  Black-box monitoring

White-box checks inspect internal queue age or pool use. Black-box checks exercise the visible path from a client-like location. A healthy internal handler with a failing external synthetic suggests an edge, identity or dependency issue. A passing probe can miss an entitlement-specific fault.

**Interview follow-up**  What makes a trading synthetic safe?

Use a sanctioned test endpoint or non-routing identity, verify containment and exclude synthetic traffic from real order counts.

### Quick revision

Pair user outcomes with enough internal evidence to identify the failing boundary.

### Solved practice

**The external probe passes and one client fails repeatedly. Choose the next comparison.**

Hint — Look for dimensions absent from the probe.

**Solution**  Match region, entitlement profile, route and release against a successful client. Compare real outcome counts and trace a redacted failure through the same path.

### Further reading

- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [OpenTelemetry — Signals and context](https://opentelemetry.io/docs/concepts/signals/)

---

<a id="ch-24-09"></a>

## 24.09–18  Golden signals, RED and USE

Read dashboards from business harm down to resource constraints. A CPU chart alone cannot tell whether orders are late.

### Which three layers need coverage?

**Syllabus**  24.09  Infrastructure monitoring · 24.10  Application monitoring · 24.11  Business monitoring

Infrastructure exposes CPU scheduling, memory pressure, filesystem latency, connection drops and capacity. Application telemetry shows queue age, pool waits, exceptions, thread progress and dependency calls. Business telemetry shows acknowledgement rates, actionable rejects, stale orders, reconciliation differences and cancellation success.

For example, increasing pool wait with normal CPU and rising pending age points toward blocked work. Check downstream service time and connection checkout before proposing more cores.

**Interview follow-up**  Can infrastructure alarms precede client impact?

Yes. Forecast exhaustion or loss of redundancy can justify action before latency moves, particularly when expansion has long lead time.

### How do availability and the golden signals fit together?

**Syllabus**  24.12  Availability · 24.13  Latency · 24.14  Traffic · 24.15  Errors · 24.16  Saturation

Availability measures the fraction of eligible service outcomes that meet the agreed success definition. Latency separates successful, failed and timed-out operations. Traffic measures demand, including attempts and unique work. Errors include explicit failures and incorrect responses. Saturation measures how near a constrained resource is to exhaustion, often through queue age or wait.

A fast error path can lower aggregate latency during a serious outage. Split by outcome and expose missing completions with an overdue counter.

**Interview follow-up**  What does declining traffic mean?

It may reflect market close, upstream throttling or a broken entry path. Compare expected calendar volume, attempted submissions and independent reachability.

### When would you use RED versus USE?

**Syllabus**  24.17  RED method · 24.18  USE method

RED tracks rate, errors and duration for a request-serving component. USE examines utilization, saturation and errors for each resource. For a broker adapter, start with reply rate and duration, then examine pool occupancy, waiters and acquisition failures. Include queue processing delay for asynchronous flows.

**Interview follow-up**  Is 100% utilization always a page?

Inspect queue growth, reserve requirements and user harm. A batch worker using allocated CPU productively differs from a saturated cancel queue.

### Quick revision

Use RED to identify affected work and USE to find constrained resources.

### Solved practice

**Requests remain at 500/s, completions fall from 500 to 440/s. Estimate outstanding work after 90 seconds.**

Hint — Assume no departures through another path.

**Solution**  The shortfall is 60/s or 5,400 additional requests. Verify queue age, drops and backpressure before sizing a remedy.

### Further reading

- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

---

<a id="ch-24-19"></a>

## 24.19–24  Percentiles and metric types under missing data

A seemingly excellent p95 can coexist with unacceptable timeouts. Define both the population and the measurement method.

### How do p50, p95, p99 and p99.9 differ?

**Syllabus**  24.19  Percentiles · 24.20  p50, p95, p99 and p99.9

Sort observed latencies. Under the nearest-rank convention take rank ceiling(p × n) with one-based ranks. For 1,000 observations these are ranks 500, 950, 990 and 999. Median describes a typical observation. Higher quantiles expose rare delays, but p99.9 on 100 samples is just the maximum under this convention.

Do not average instance percentiles. Merge raw samples or compatible histogram counts before estimating a fleet quantile. Timing only completed requests excludes the slowest unfinished work. Count all elapsed deadlines separately.

**Practice file**  latency.py

~~~python
"""Fictional accepted submissions. None means overdue without a reply."""
from collections import Counter
from math import ceil

def report(rows, limit_ms=250):
    completed = sorted(t for t in rows if t is not None)
    p95 = completed[ceil(.95 * len(completed))-1] if completed else None
    good = sum(t <= limit_ms for t in completed)
    pct = round(100 * good / len(rows), 3) if rows else None
    return len(rows), p95, pct, Counter(
        'overdue' if t is None else 'late' if t > limit_ms else 'good'
        for t in rows
    )

if __name__ == '__main__':
    east = [40] * 95 + [280] * 4 + [None]
    west = [80] * 900
    for label, values in [('East', east), ('West', west), ('All', east+west)]:
        print(label, report(values))
    assert report([])[1:3] == (None, None)
    assert report([None])[1:3] == (None, 0)
    assert report(east)[1:3] == (40, 95)
    assert report(east+west)[1:3] == (80, 99.5)
~~~

The East cohort has a 40 ms completed p95 yet only 95% meet the 250 ms deadline. West dominates fleet volume and raises the combined good fraction to 99.5%. Inspect both cohort and aggregate.

**Interview follow-up**  Why can two dashboards disagree on p99?

Check interval, population, unit, bucket interpolation, client versus server measurement and whether timeouts were observed.

### How do counters, gauges and histograms behave?

**Syllabus**  24.21  Time-series data · 24.22  Counters · 24.23  Gauges · 24.24  Histograms

A time series consists of samples keyed by metric name and label set. A counter accumulates events and may reset on restart. Estimate rates per series before adding so resets are handled locally. A gauge can rise or fall, such as current pending orders. A classic histogram uses cumulative bucket counters, a count and a sum. Choose bucket boundaries around the service objective.

~~~promql
histogram_quantile(0.99,
  sum by (le, route) (rate(ack_seconds_bucket[5m])))
~~~

This estimates a quantile per route for compatible classic buckets. A bucket at 0.25 seconds provides a direct count within target. Divide by an aligned eligible population for the SLI. Buckets cannot count requests never observed by this instrument.

**Interview follow-up**  Why avoid a gauge for total errors?

A changing current value can lose intervening increments. A monotonic event counter supports rates across scrapes and restarts.

### Quick revision

State the denominator, quantile convention, reset behaviour and treatment of overdue work.

### Solved practice

**Four of 100 requests timed out and the other 96 took 20 ms. Is p99 enough?**

Hint — Calculate two measures.

**Solution**  Completed p99 is 20 ms. Only 96% of all requests met a 250 ms deadline. Alert on the latter and inspect the timeout path.

**One interval has 20 slow requests out of 100. Another has 10 out of 900. Compute the combined slow fraction.**

Hint — Weight by request counts.

**Solution**  30/1,000 = 3%. Averaging 20% and 1.11% would give about 10.56%, incorrectly weighting the intervals equally.

### Five-stage interview · A fast dashboard hides a slow route

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. Can the team average p95 values from two gateways?

Percentiles describe rank within individual distributions. They generally cannot be averaged into a combined percentile. Obtain raw observations or compatible histogram counts over the same interval, including request populations and failed or censored samples.

#### 2. A handles 990 calls at 5 ms and B handles ten at 2 seconds. What is the fleet p95?

Using nearest rank, observation 950 of 1,000 is 5 ms. Route B still gives every caller a two-second delay. Even the nearest-rank fleet p99 is 5 ms here. Measure route objectives and counts as well as the fleet distribution.

#### 3. How can you compute the fraction meeting 100 ms?

Using identical cumulative bucket boundaries, sum the interval increases in the 100 ms buckets across instances and divide by increases in total observations. The example gives 990/1,000 or 99%. Account for counter resets before aggregation and represent no traffic explicitly.

#### 4. What happens if the slow gateway stops exporting metrics?

The apparent fraction can rise to 100% while the service degrades. Compare expected targets with successful scrapes, independently check logical session health and reconcile accepted requests with terminal outcomes. Treat stale samples as unknown.

#### 5. How do you preserve route visibility without exploding metric count?

Keep a bounded set of service, route, region and result labels. Place order IDs in access-controlled logs or traces and link representative slow requests. Set low-traffic policies based on individual severe failures and backlog age alongside aggregate burn rates.

### Further reading

- [Prometheus — Metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Prometheus — Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

<a id="ch-24-25"></a>

## 24.25–32  Alerts people can act on

An alert earns a page when a named responder can prevent or reduce material harm in the time available.

### How do you set thresholds for an opening burst?

**Syllabus**  24.25  Alert thresholds · 24.26  Static and dynamic thresholds · 24.27  Alert fatigue

Use static bounds for hard safety constraints, such as a failed risk snapshot. Dynamic bounds compare equivalent periods by venue, session and weekday. Guard against holidays and a baseline that learns an ongoing incident. Combine a short confirmation window with sustained evidence and a minimum sample count for noisy ratios.

Use different enter and recovery thresholds to reduce flapping. Review repeated false positives, nonactionable pages and missed incidents together. A low-volume route may need a single aging-order rule because percentage thresholds lack power.

**Interview follow-up**  When should you skip a long persistence window?

An urgent cancellation failure or invariant breach may require immediate response even at low volume.

### How do you reduce duplicate alerts without concealing impact?

**Syllabus**  24.28  Alert deduplication · 24.29  Alert suppression · 24.30  Alert correlation · 24.31  Escalation policies

Deduplication combines repeated notifications for the same fingerprint. Grouping batches related instances. Inhibition suppresses a dependent symptom when an upstream condition is active. A silence is a scoped, expiring notification exception. Correlation proposes related events using topology, timing and change records.

Preserve underlying alerts and independent business alarms. Escalate unacknowledged pages to a secondary and then the duty lead according to policy. Test the entire delivery path, including out-of-hours routing.

**Interview follow-up**  What is a dangerous silence?

A wildcard that hides all routes through the next open. Scope by service and instance, record an owner and test automatic expiry.

### How would you lay out an incident dashboard?

**Syllabus**  24.32  Dashboard design

Put customer outcome, volume, missing-data status and business deadline first. Show route and build breakdowns next, then queue, dependency and resource evidence. Align time axes and units, annotate releases and link directly to filtered traces, logs, runbooks and the service owner.

**Interview follow-up**  Why show counts next to percentages?

One error out of two and 5,000 out of 10,000 have the same rate and different operational consequences.

### Quick revision

Page on actionable risk, preserve independent signals and build the path from symptom to evidence.

### Solved practice

**One upstream outage generates 80 pod alerts and 2 desk alerts. What is grouped?**

Hint — Use shared cause and distinct business impact.

**Solution**  Group pod alerts under the dependency while preserving instance detail. Keep desk impact visible and separately escalate if cancellations fail. Verify that inhibition ends after the dependency recovers.

### Further reading

- [Google SRE — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Prometheus — Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana — Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)

---

<a id="ch-24-33"></a>

## 24.33–38  Monit checks and bounded restart control

Monit can check local services, resources and files on a schedule. Decide which supervisor owns recovery before enabling automated actions.

### How does a Monit cycle work?

**Syllabus**  24.33  Monit architecture · 24.34  Monit configuration · 24.35  Process monitoring

The daemon reads its control file, polls configured tests, tracks state across cycles and executes configured actions or notifications. A PID file can be stale or reused. Check service behaviour as well as process existence. Restrict control-file permissions and validate syntax before a reviewed reload.

~~~text
set daemon 30
check process demo with pidfile /run/demo.pid
  if does not exist then alert
  if failed host 127.0.0.1 port 9080 protocol http
     request "/ready" for 3 cycles then alert
check file batch_marker with path /srv/demo/complete
  if timestamp > 26 hours then alert
check filesystem queue_disk with path /srv/demo
  if space usage > 85% then alert
~~~

This is an alert-only example. Configure recipients and delivery separately. Check paths and supported syntax using monit -t against the practice configuration. Three failed polls at 30-second intervals ordinarily detect a persistent failure in roughly 60–90 seconds plus probe time.

**Interview follow-up**  Can a PID check prove service health?

No. The process may be alive but deadlocked. Use bounded functional checks and independent completion metrics.

### What should prevent a restart loop?

**Syllabus**  24.36  Service restart controls · 24.37  File monitoring · 24.38  Resource monitoring

Use one supervisor, bounded attempts, an escalation and a stop condition. For an eligible stateless process with validated start and stop methods, a Monit rule such as “if 3 restarts within 5 cycles then unmonitor” stops repeated intervention. Arrange independent notification and explicit recovery of monitoring. An order-session owner needs stronger state and fencing checks.

File age detects an old marker but cannot prove its business date or totals. Resource tests should include disk space and inodes, sustained CPU or memory and remaining time to depletion. A full queue disk can make a restart more damaging.

| Monitor | Useful threshold example | Recovery test |
|---|---|---|
| Process | PID missing on a second observation | Correct executable, owner and functional response |
| File | Completion marker older than scheduled tolerance | Expected business date, version and reconciled totals |
| Resource | Free space below required replay headroom | Drain succeeds and time to exhaustion stabilizes |

**Interview follow-up**  Why might the file check page on a holiday?

It measures elapsed wall time. Add calendar-aware business validation and the expected next completion time.

### Quick revision

Combine process, task, file and capacity evidence with one bounded recovery owner.

### Solved practice

**A 30-second cycle checks for five consecutive failures. Is it suitable for a 45-second cutoff?**

Hint — Account for poll alignment.

**Solution**  Detection takes about 120–150 seconds plus probe time. Use a faster dedicated signal and test its end-to-end notification delay.

### Further reading

- [Monit — Configuration manual](https://mmonit.com/monit/documentation/monit.html)
- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

---

<a id="ch-24-39"></a>

## 24.39–45  Choosing a telemetry stack and following a trace

Start with the investigation you need to support. Storage, visualization, alert evaluation and instrumentation solve different parts of it.

### How would you divide work across monitoring products?

**Syllabus**  24.39  Datadog · 24.40  Grafana · 24.41  InfluxDB · 24.42  Splunk

| Tool | Typical use | Design check |
|---|---|---|
| Datadog | Managed infrastructure, application telemetry and monitors | Agent coverage, tags, sampling, data residency and cost |
| Grafana | Query data sources and align panels and alerts | Time range, source access and query cost |
| InfluxDB | Store time-stamped measurements with fields and tags | Schema, retention and version-specific query language |
| Splunk | Index events and investigate with SPL | Extraction quality, ingestion delay and access controls |

A small team may choose a managed platform for integrated operations. An existing metrics store plus a dashboard and log search can serve the same investigation with less migration. Estimate ingestion and retention before duplicating high-volume FIX traffic.

For one route, use a Datadog monitor scoped to service and environment and group it by a bounded route tag. Require a minimum eligible count for the ratio and configure a separate no-data response. In an InfluxDB v2 schema, a measurement such as route_health can store route and region as tags, pending_count and oldest_ms as numeric fields and the observation instant as timestamp. Do not create a tag per order. In Grafana, use a route variable to constrain panels and carry the same time interval into the linked Splunk investigation.

**Interview follow-up**  Why can a Grafana panel disagree with its source?

Check time zone, downsampling, dashboard variables, missing-value transformations and aggregation interval.

### How does Prometheus obtain a rate?

**Syllabus**  24.43  Prometheus fundamentals

In the usual pull model, Prometheus discovers and scrapes targets, stores labeled samples and evaluates rules. PromQL computes windowed rates and aggregates. Alert rules feed Alertmanager for grouping and routing. A failed scrape can remove evidence of errors, so monitor target health and absent series separately.

~~~promql
sum by (route) (rate(order_rejects_total[5m]))
~~~

**Interview follow-up**  What grows when you add a label?

Every distinct combination creates another series. Estimate route × instance × outcome × bucket counts before rollout.

### How does a distributed trace cross a queue?

**Syllabus**  24.44  OpenTelemetry fundamentals · 24.45  Distributed tracing

OpenTelemetry APIs and SDKs create spans and propagate context. A collector can receive, process, filter and export telemetry. Instrument enqueue, wait and consumption with propagated context or span links for batches. Preserve a business correlation ID independently of sampling. Do not put credentials in propagated baggage.

A trace groups related spans. Identify the critical path instead of summing overlapping child durations. A 100 ms parent with parallel 60 and 70 ms children may spend only 70 ms waiting if both start together.

**Interview follow-up**  Why can a trace break at a broker?

Headers may be stripped, sampling differ or another organization may not propagate context. Correlate approved message IDs and timestamps instead.

### Quick revision

Select a measurement pipeline with explicit boundaries, cost controls and trace continuity.

### Solved practice

**Two parallel spans take 40 and 55 ms, followed by 12 ms serial work. Estimate elapsed time.**

Hint — Assume simultaneous start and no extra delay.

**Solution**  The longer branch gates progress. Elapsed time is 55 + 12 = 67 ms. Compare with the parent duration to find uninstrumented gaps.

### Further reading

- [Datadog — Monitors](https://docs.datadoghq.com/monitors/)
- [Grafana — Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)
- [InfluxData — InfluxDB concepts](https://docs.influxdata.com/influxdb/v2/reference/key-concepts/)
- [Splunk — Stats command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/stats)
- [Prometheus — Metric types](https://prometheus.io/docs/concepts/metric_types/)
- [OpenTelemetry — Traces](https://opentelemetry.io/docs/concepts/signals/traces/)

---

<a id="ch-24-46"></a>

## 24.46–50  Project · Design a market-open monitoring system

Design for a desk that must detect a silent order path, a slow partner and exhaustion of replay capacity.

### What distinguishes endpoint checks, synthetics and capacity alarms?

**Syllabus**  24.46  Health endpoints · 24.47  Synthetic monitoring · 24.48  Capacity monitoring

A local liveness check tests progress. Readiness checks safe admission. Expose minimal responses and restrict detailed diagnostics. An independent synthetic checks a real path through authorization and a simulator without creating market exposure. Monitor the probe runner itself and separate test identities.

Forecast capacity from queue growth, oldest age and sustainable drain rate. With 30,000 waiting and service exceeding arrivals by 500/s, estimated recovery is 60 seconds under constant load. If arrivals exceed service there is no finite catch-up without intervention. Include failure and replay headroom.

**Interview follow-up**  Why avoid restarting all instances on a partner outage?

They share the failed dependency. Restarting removes warm capacity, risks synchronized retries and obscures the original evidence.

### What would you build and how would you test it?

**Syllabus**  24.49  Trading system dashboards · 24.50  Monitoring design project

**Telemetry path**  Gateway counters and spans → Local filtering → Metrics and trace stores → Rules and dashboards → On-call and desk

Start with accepted orders, time to definitive response, pending age, cancel success and reconciliation breaks by bounded route. Define a deadline and expected volume by session. Build a separate page for missing telemetry. Link each alert to a first query, named owner, fallback and recovery test.

Rehearse a disconnected gateway, an instrument-specific stale quote, a replay storm and a stopped collector. Record detection time, correct page routing, deduplication, evidence quality and time to verified recovery. Compare the dashboard with the simulator’s known truth.

**Interview follow-up**  What would make the project fail acceptance?

A silent collector appears healthy, the wrong team is paged, or the dashboard clears while the known outstanding orders remain stuck.

### Quick revision

Specify outcomes and failure tests before selecting charts or setting thresholds.

### Solved practice

**A queue falls from 45,000 to 39,000 in 30 seconds. How long to clear now?**

Hint — Assume net drain stays constant.

**Solution**  Net drain is 200/s. The remaining 39,000 need 195 seconds. If the deadline is two minutes away, escalate capacity or admission controls now.

### Further reading

- [Kubernetes — Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

---

<a id="ch-24-lab"></a>

## 24.lab  Trading dashboard field guide

Each row describes an observable contract. Calibrate thresholds against the venue agreement, session schedule, route and business risk.

### How do you detect a broken FIX session?

**Syllabus**  FIX session availability · Heartbeat activity · Sequence gaps

Session availability is time logged on and usable divided by scheduled service time. Track inbound and outbound activity separately. A quiet application can be healthy when negotiated heartbeat and test-request behaviour are correct. A sequence number above the next expected inbound value indicates a possible gap. Track unresolved ranges, resend progress and age.

**Interview follow-up**  Should any gap trigger a sequence reset?

No. Follow the negotiated recovery procedure, distinguish gap fills from missing business messages and reconcile recovered state.

### Which order-level indicators expose hidden risk?

**Syllabus**  Order acknowledgement latency · Order rejection rate · Execution delays · Pending order counts · Stale orders

Measure acceptance to correlated acknowledgement, including overdue submissions. Split rejects by business rule, technical reason and route using an eligible denominator. Separate time waiting for a market fill from the delay delivering a confirmed execution. Pending count measures work in unresolved states. Stale-order detection compares age with expected state transitions, order type and time in force.

**A denominator for acknowledgments**  In the last minute 1,000 orders were accepted, 970 have timely responses, 20 are overdue and ten are still inside the response window. For the 990 mature requests the on-time ratio is 970/990 or about 97.98%. Display the ten pending separately and include late rejects according to the declared service definition.

**Interview follow-up**  Is a resting limit order stale after five minutes?

Possibly not. An acknowledged working limit can legitimately rest. A five-minute pending cancel warrants a different response.

### How do you localize data, queue and connectivity failures?

**Syllabus**  Market data freshness · Message queue depth · Broker connectivity

Measure market data source age and receive age by active instrument class. A quiet instrument needs feed-level sequence and heartbeat context. Pair queue depth with oldest age, ingress and egress. Check broker connectivity at TCP, TLS, FIX and business layers to distinguish a reachable socket from a usable route.

**Interview follow-up**  Why show quote age and queue age together?

Fresh arrivals with old published quotes suggest local consumer lag. Both stale suggests an earlier feed failure or clock issue.

### What closes the loop after trading?

**Syllabus**  Position mismatches · Trade reconciliation breaks · Batch completion · Start-of-day readiness · End-of-day processing

Compare positions on the same as-of basis, account, instrument and unit. Reconcile trade IDs, versions, side, quantity and economics, since net quantities can mask opposing breaks. Monitor each batch against expected input, completion, totals and deadline. Start-of-day readiness requires approved limits and reference versions. End-of-day requires late-event handling, outstanding order review and explicit sign-off.

**Gate the start and end of day**  At the open, require current reference data, ready sessions, prior-day exception ownership and a successful readiness probe. At the close, compare expected files, unique executions, position totals and settlement instructions at a common watermark. Page on an unresolved material break or a missed deadline. An empty exception table is ambiguous until upstream completion is proven.

**Interview follow-up**  What if the position difference is zero but two trades are missing?

Offsetting fills can cancel in net exposure while fees and settlement remain wrong. Preserve trade-level checks.

### Quick revision

Observe session continuity, order outcomes, data freshness and business-date completion independently.

### Solved practice

**Design an alarm for a logged-on session with six orders awaiting acknowledgements and no queue growth.**

Hint — A flat queue can still be unhealthy.

**Solution**  Measure the oldest pending age and completion rate against the route deadline. Inspect heartbeat, sequence continuity and broker status. Escalate overdue IDs even if no new orders arrive.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)

### Mock interview • The opening release

At 13:32 the dashboard reports completed-response p95 of 42 ms. Of 600 eligible B submissions past their deadline, 576 have an on-time definitive reply and 24 have no recorded reply. The control has 2,388 timely replies out of 2,400.

#### Scenario • Which measure changes your decision to expand the release?

B achieves 96% timely responses, against 99.5% on the control. Its bad fraction is 4% versus 0.5%, eight times higher. The p95 omits unfinished requests and cannot certify the path. I would stop expansion, page on unresolved cancellation age and compare matched route cohorts with independent broker evidence. I would check that the metrics are fresh and the definitions align before attributing the difference to code.

**Follow-up**  How would you prevent a deceptively green percentile chart?

Display eligible traffic, overdue count, oldest unresolved age and on-time fraction next to completed percentiles. Alarm separately on missing telemetry and ensure the overdue detector still runs if the consumer stops.
