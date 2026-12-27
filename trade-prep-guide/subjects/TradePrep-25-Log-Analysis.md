# TradePrep  /  Log Analysis and Troubleshooting

Subject 25  •  7 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [25.01–08  Choosing the right log for the question](#ch-25-01)

- [25.09–14  Designing a log line that survives an incident](#ch-25-09)

- [25.15–19  Joining IDs and interpreting stack traces](#ch-25-15)

- [25.20–26  Searching large files and quantifying a burst](#ch-25-20)

- [25.27–32  Rotation, retention and centralized search](#ch-25-27)

- [25.33–38  Reconstructing missing and duplicate events](#ch-25-33)

- [25.39–40  Lab · Five sources, one delayed acknowledgement](#ch-25-39)

---

<a id="ch-25-01"></a>

## 25.01–08  Choosing the right log for the question

Every record has a producer, a write point and a blind spot. Locate the system that can actually establish the fact in dispute.

### What does each trading application record prove?

**Syllabus**  25.01  Application logs · 25.02  System logs · 25.03  Audit logs · 25.04  FIX logs

Application logs describe decisions, retries and local context. A log emitted before a send proves intent only. System logs show process exits, kernel pressure and supervisor actions. Audit logs establish who performed an action under which identity and authorization. Protect them against tampering and limit access.

A FIX journal exposes message direction, session identity, sequence and business tags. Distinguish a local serialized message from a peer acknowledgement. In a replay, the same business event may be observed again. Compare the session epoch, sender, target, sequence, execution ID and event type.

**Interview follow-up**  What proves a client saw an acknowledgement?

An outbound log alone is insufficient. Look for agreed delivery confirmation or the client-side receipt and processing trail.

### How do database, network, access and error logs change your diagnosis?

**Syllabus**  25.05  Database logs · 25.06  Network logs · 25.07  Access logs · 25.08  Error logs

| Record | Useful evidence | Blind spot |
|---|---|---|
| Database | Commit, rollback, lock waits and slow statements where recorded | A slow-query entry alone does not prove commit |
| Network | Connection attempts, resets, path and retransmissions | Encrypted packets rarely expose the business result |
| Access | Request path, caller identity, status and duration at the edge | A 202 response can precede asynchronous failure |
| Error | Exception chain and failing component | The visible error may be a consequence of earlier saturation |

Build the minimal timeline that joins these sources. Confirm zone, scope, retention and whether each producer samples or buffers. Avoid centralizing entire sensitive payloads for convenience.

**Interview follow-up**  Why can an HTTP 200 coexist with a failed order?

The request may return a valid application-level rejection or an earlier accepted status. Check the documented payload and terminal business event.

### Quick revision

Match the assertion to the producer capable of proving it.

### Solved practice

**The gateway reports sent, access logs show acceptance and the desk reports no order. What do you request?**

Hint — Trace beyond the local boundary.

**Solution**  Obtain broker status using the scoped order ID, inbound session history, committed ledger events and downstream delivery. Preserve unknown status until the external obligation is resolved.

### Further reading

- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-25-09"></a>

## 25.09–14  Designing a log line that survives an incident

A useful event can be filtered by machines and interpreted by a person without the host’s local settings.

### What belongs in structured logs?

**Syllabus**  25.09  Structured logging · 25.10  Unstructured logging · 25.11  Logging levels

Use a stable event name, schema version, timestamp with offset, service, build, host, severity, scoped correlation ID, outcome and typed duration with units. A JSON record supports direct filtering. Free text can preserve human context, but changing word order breaks positional parsing. Retain original text for exceptions under appropriate controls.

~~~json
{"v":1,"ts":"2026-06-15T13:30:01.250Z","event":"ack_timeout","level":"WARN","order":"K17","route":"B","elapsed_ms":250}
~~~

Debug records provide bounded diagnostics, info records state transitions, warnings indicate degradation, errors identify failed operations and fatal records describe termination. Reserve paging for actionable impact. Rate-limit repeated noise while preserving counts and audit evidence.

**Unstructured logging**  A message such as “late reply for O7 after 200” leaves both units and event meaning implicit. Emit event=ack_received, correlation=O7, elapsed_ms=200 and clock_source=monotonic under a versioned schema. Preserve the original timezone where relevant. A parser should count unknown formats and retain safe evidence for investigation.

**Interview follow-up**  Why store elapsed_ms as a number?

String sorting can rank 100 before 20. A typed measure with explicit units supports accurate aggregation.

### How do you compare clocks across machines?

**Syllabus**  25.12  Timestamp formats · 25.13  UTC and local time · 25.14  Time synchronization

Keep the original timestamp and convert offset-aware instants to UTC. Local time can repeat during daylight-saving transitions. A time zone region and business date are useful for calendars. A numeric offset disambiguates an instant. Store event and observed time separately to detect ingestion lag.

Time synchronization reduces drift but leaves uncertainty. Record clock quality and steps. For local elapsed durations use a monotonic clock. For cross-host ordering use sequence, causal links and skew bounds. Nanosecond formatting does not guarantee nanosecond accuracy.

**Interview follow-up**  Can an apparent negative latency be real?

The physical duration is nonnegative. Check time zone conversion, clock skew, mixed event definitions and buffered logs.

### Quick revision

Capture typed fields, two relevant clocks and enough context to distinguish time from ordering.

### Solved practice

**Host A sends at .100 and B receives at .097. Both may be off by 4 ms. What can you infer?**

Hint — Combine the two uncertainty bounds.

**Solution**  Observed difference is −3 ms with up to ±8 ms clock error. The possible physical interval includes 0–5 ms. The timestamps alone cannot measure a precise transit time.

### Further reading

- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

<a id="ch-25-15"></a>

## 25.15–19  Joining IDs and interpreting stack traces

Business identity usually outlives an individual request, process or connection. Choose the join key for the question you are asking.

### How do correlation IDs and trace IDs differ?

**Syllabus**  25.15  Correlation identifiers · 25.16  Trace identifiers

An application correlation ID follows a logical workflow across retries and asynchronous steps if deliberately propagated. A trace ID identifies a particular tracing context and span IDs distinguish operations within it. A retry can create a new trace and retain a stable workflow ID. Store a mapping at trust boundaries and validate inbound identifiers.

**Trace the causal chain**  An outer exception says order publication failed. The inner exception reports a connection timeout while acquiring a database connection. Inspect pool wait and transaction state before classifying it as a broker problem. Join one failed trace with a successful neighbor and determine the last completed durable step.

**Interview follow-up**  Why keep a workflow ID if every service emits spans?

Sampling, cross-company gaps and delayed processing can break trace continuity. Durable records need an independent lookup key.

### Which IDs link a replacement and its executions?

**Syllabus**  25.17  Order identifiers · 25.18  Session identifiers

Join the original client order ID to its replacement chain, broker OrderID and execution reports. Preserve OrigClOrdID references and distinguish parent and child orders. Scope by relevant counterparty, trading date or agreed uniqueness domain. MsgSeqNum belongs to a session and direction, not a global trade.

~~~text
workflow W9   client K17 -> replace K18 (original K17)
session S1    inbound 92    broker order B7    execution A2
trace T8      ingress span S4    persistence span S5
~~~

**Interview follow-up**  Can the same sequence number appear twice legitimately?

Yes, across directions or session epochs and on replay. Compare the full context and business effect.

### How do you read a nested exception?

**Syllabus**  25.19  Stack traces

Identify the exception type, message, first relevant application frame and chained causes. In a Java-style wrapper a top-level submission failure may contain a pool timeout caused by unavailable connections. Inspect pool metrics and prior checkout durations before claiming a database outage. A stack describes one execution path and may end at an asynchronous boundary.

**Interview follow-up**  What does an identical stack across 500 errors suggest?

A common failure location. Group by normalized type and frame, then split by upstream cause, version and affected input.

### Quick revision

Use correlation for workflow, trace for execution, scoped IDs for business identity and frames for code context.

### Solved practice

**K17 and K18 appear with the same broker ID. Is this a duplicate?**

Hint — Look for state transitions.

**Solution**  A replacement can preserve broker identity while changing client ID. Verify the original reference, accepted replacement and execution history before treating either record as duplicate.

### Further reading

- [OpenTelemetry — Traces](https://opentelemetry.io/docs/concepts/signals/traces/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)

---

<a id="ch-25-20"></a>

## 25.20–26  Searching large files and quantifying a burst

Narrow by time, host and stream before scanning. Preserve the original files and run expensive searches against approved copies.

### How do you search rotated and multiline logs?

**Syllabus**  25.20  Searching large files · 25.21  Compressed logs · 25.22  Regular expressions · 25.23  Multiline event processing

Use a fixed string for a known ID and a bounded regular expression when token boundaries matter. Search active and rotated windows. Stream decompression to avoid a large temporary copy. Limit context and treat a nonmatch differently from a missing or unreadable source.

~~~bash
LC_ALL=C grep -nF 'order=K17 ' gateway.log
gzip -cd gateway.log.1.gz | grep -E '(^|[[:space:]])order=K17([[:space:]]|$)'
awk '/^[0-9][0-9][0-9][0-9]-/ {keep=($0 ~ /order=K17( |$)/)} keep' service.log
~~~

The awk example assumes each event begins with an ISO date and continuation lines never do. It retains following stack lines for a matching header. For interleaved writers use structured event boundaries at the source. Avoid applying an untested pattern across a full fleet during peak load.

**Interview follow-up**  Why might the fixed search miss a real match?

It assumes a trailing space and a particular field format. Check line endings, JSON encoding, compression and whether the ID appears only in a continuation.

### How do you compare frequency and latency across releases?

**Syllabus**  25.24  Error aggregation · 25.25  Frequency analysis · 25.26  Latency analysis

Normalize variable IDs out of error signatures, preserve type and first relevant frame, then count unique affected operations per interval. Separate logged attempts from business failures. Normalize by eligible volume and compare equivalent market phases, versions and routes.

Compute latency by pairing the right start and terminal events per attempt or logical order. Report p50, p95 and tail counts with sample size and open timeouts. Match units and clock domains. Late-arriving records can revise the last interval.

**Interview follow-up**  Why avoid counting stack lines as errors?

One exception may span dozens of lines and be logged by multiple layers. Use a normalized event and scoped identity.

### Quick revision

Bound the scan, reconstruct complete events and normalize by eligible traffic.

### Solved practice

**Version A has 60 errors in 30,000 attempts. Version B has 20 in 2,000. Which deserves attention?**

Hint — Normalize by exposure.

**Solution**  A has 0.2% and B has 1%. B’s rate is five times higher. Check retry amplification and comparable traffic before attributing it to the release.

### Further reading

- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU / awk programming](https://www.gnu.org/software/gawk/manual/gawk.html)
- [Splunk — Stats command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/stats)

---

<a id="ch-25-27"></a>

## 25.27–32  Rotation, retention and centralized search

A search system is another distributed application. A silent index can indicate ingestion failure rather than a quiet service.

### How do you avoid losing evidence during rotation?

**Syllabus**  25.27  Log rotation · 25.28  Log retention · 25.29  Sensitive data handling

Renaming an active file and creating another requires the writer to reopen its handle. Otherwise the process continues writing the old inode. Copy-and-truncate helps legacy writers but can lose records during the copy boundary. Track offsets with file identity and test collector behaviour on restart and rotation.

Define separate retention and access for operational, audit and regulated records using approved schedules and holds. Protect in transit and at rest, restrict export, redact before ingestion and exclude credentials, tokens and unnecessary personal data. Encode untrusted fields to prevent forged lines.

**Interview follow-up**  Why can disk use stay high after deletion?

A process may still hold the deleted file open. Identify its descriptor and arrange an approved reopen. Preserve needed evidence first.

### How do you validate a Splunk query?

**Syllabus**  25.30  Centralized logging · 25.31  Splunk searches · 25.32  Querying structured logs

Collectors buffer and forward, an indexer stores events and search extracts fields. Check source heartbeat, timestamp parsing, index lag, access scope and dropped records before interpreting a zero. On a fictional JSON index, constrain time and source before extracting and aggregating fields.

~~~spl
index=training sourcetype=router_json earliest=-30m latest=now
| spath
| search event=ack_result
| stats count AS attempts count(eval(outcome="timeout")) AS missed
    perc95(elapsed_ms) AS p95 BY route
| eval miss_pct=round(100*missed/attempts,2)
~~~

This assumes one result per attempt, including timed-out results. It excludes submissions that never emitted a result. Reconcile against ingress and investigate null durations. Confirm field extraction and sample events before saving the query.

**Centralized logging**  A producer, file tailer, transport buffer and search index can each introduce delay or duplication. Measure event, collection and index times separately. Rotate a fixture under load and compare source record IDs with searchable records. Retention must cover the required investigation horizon while honoring access and deletion obligations.

**Interview follow-up**  Can p95 from result records prove the gateway SLO?

Only if its population and measurement boundaries match the SLI. Otherwise compare submitted IDs with definitive results at the deadline.

### Quick revision

Protect the source trail and validate ingestion, field meaning and denominator before trusting an aggregate.

### Solved practice

**An index shows zero errors and zero events for a normally busy route. Is it healthy?**

Hint — Check evidence availability first.

**Solution**  Compare source files, collector checkpoints, last ingest time, routing and independent demand. Mark the panel unknown until the missing evidence is explained.

### Further reading

- [logrotate — Rotation and file handling](https://github.com/logrotate/logrotate/blob/main/logrotate.8.in)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk — Stats command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/stats)
- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

---

<a id="ch-25-33"></a>

## 25.33–38  Reconstructing missing and duplicate events

Model a successful workflow as a series of expected transitions, each with a correlation key, source and deadline. Then compare a failed one.

### How do you prove a transition is missing?

**Syllabus**  25.33  Cross-system correlation · 25.34  Distributed event timelines · 25.35  Identifying missing events

Join by scoped order and attempt, normalize event time and retain source sequence and ingestion time. Establish which stages are mandatory, including valid rejection branches. Compare expected sends with receipts using an anti-join after the allowed lateness interval. Check coverage of rotated logs, alternate hosts and unsampled business records.

~~~sql
SELECT s.session_id, s.client_id
FROM submitted s
WHERE s.deadline_utc <= '2026-06-15 13:31:00'
  AND NOT EXISTS (
    SELECT 1 FROM responses r
    WHERE r.session_id=s.session_id AND r.client_id=s.client_id
      AND r.business_date=s.business_date
      AND r.received_utc <= s.deadline_utc);
~~~

This assumes one submission per scoped key. It finds missing on-time responses, including late successes. Use another lookup without the deadline to separate late from never observed.

**Interview follow-up**  When should you avoid a session-only join?

A recovery feed or drop copy can deliver the same business event through another session. Use the documented mapping.

### How do you distinguish duplicate observation from duplicate effect?

**Syllabus**  25.36  Duplicate event detection · 25.37  Comparing successful and failed workflows · 25.38  Root cause versus downstream symptoms

Compare direction, replay markers, event identity and economic payload. One execution logged by two collectors, a replay of that execution and two distinct fills require different responses. Confirm the number of durable postings and resulting position before modifying any state.

Align a healthy and failed timeline at submit. Locate the first meaningful divergence, then test candidate causes against independent evidence. A later client timeout is a symptom if the acknowledgement worker stopped earlier. A nearby network event alone cannot establish why the worker stopped.

**Interview follow-up**  What if an execution ID is reused with changed economics?

Quarantine the conflict. Check correction references and uniqueness scope. Never silently discard changed content as a repeat.

### Quick revision

Test missing events against a complete expected population and count economic effects independently of log lines.

### Solved practice

**K17 receives two identical reports and one database commit. What should you inspect next?**

Hint — Determine event type and effect.

**Solution**  Check whether the reports acknowledge order acceptance or a fill, compare scoped identity, inspect the ledger uniqueness rule and verify external state. One commit line may include more than one change.

**Two machines record send at 10 ms and receive at 8 ms. The receiver clock is five milliseconds behind. Estimate transit.**

Hint — Convert to a common clock.

**Solution**  Receive becomes 13 on the sender clock, giving 3 ms. Document uncertainty and measurement location. If the offset is only known within ±4 ms, the comparison cannot establish a precise one-way latency.

### Five-stage interview · A duplicate fill appears only in the logs

Try each question aloud before checking the reasoning. Related practice is in Project 17.

#### 1. Two matching lines appear 300 ms apart. Has the desk bought twice?

First establish where the duplication happened. A collector can reread a rotated file, a session can resend a report, or an application can commit twice. Correlate source file identity and offset, session epoch and sequence, execution key and committed ledger.

#### 2. Which timeline supports a collector replay?

Two indexed records with the same host, file identity, byte offset and event body but different ingestion times suggest recollection. Confirm a single native entry, one gateway receipt and one posting. Preserve the source before rotation removes it.

#### 3. A 40-share report repeats and another 60 arrives. What totals should you compare?

Raw logged quantity may be 140. For a confirmed repeat with identical business payload, effective fills total 100. Compare order cumulative quantity, signed position movement and broker confirmation. Equal totals can still hide a price discrepancy.

#### 4. The repeated execution ID carries a new price. How should the report classify it?

Keep both versions and label a conflict. Look for a correction event, a reference to the original trade or a mapping error. An arbitrary first-row or last-row rule would hide the disagreement. Isolate affected settlements until authorized resolution.

#### 5. Where would you deduplicate?

At ingestion, preserve raw evidence and mark collector duplicates. At the business writer, atomically enforce the agreed economic key and idempotent effects. Each layer needs its own retention and collision tests. Deleting apparent duplicates from source logs sacrifices diagnostic evidence.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)

---

<a id="ch-25-39"></a>

## 25.39–40  Lab · Five sources, one delayed acknowledgement

The fixture joins application, FIX, database, system and network records. It uses selected tags and a single fictional session. It is intentionally small enough to reconstruct by hand.

### How do you preserve a reproducible investigation?

**Syllabus**  25.39  Evidence preservation

Capture original time range plus context, system identity, timezone, version, query, extraction time and known gaps. Store approved originals with integrity checks and access history. Work on redacted copies and keep the mapping restricted. Record each transformation so another investigator can reproduce the timeline.

**A falsifiable timeline**  A gateway records a receipt 25 ms after send, the database commits 10 ms later and the screen changes after a further 900 ms. If clocks align, most delay follows persistence. Check the projection watermark and client refresh interval. If clocks differ by up to a second, obtain local duration measurements before assigning blame.

**Interview follow-up**  Why preserve both event and ingest order?

Event order supports causality, while ingestion order can explain why the on-call view initially lacked the recovery event.

### What can the automated timeline conclude?

**Syllabus**  25.40  Automated log analysis

Run the script and compare K16 with K17. It normalizes offsets, sorts records, calculates submit-to-visible duration and flags repeated inbound business observations. Inspect the raw events before reading the solution. The fixture assumes a single submit and visibility event per order. Production processing must preserve retries, session epochs, malformed records and corrections.

**Practice file**  timeline.py

~~~python
"""Fictional cross-system evidence. FIX rows show selected tags only."""
from datetime import datetime, timezone
from collections import Counter

records = """2026-06-15T09:30:00.000-04:00 app K16 submit
2026-06-15T13:30:00.004Z fix K16 OUT 35=D 34=7 11=K16
2026-06-15T13:30:00.020Z fix K16 IN 35=8 34=91 11=K16 17=A1 150=0
2026-06-15T13:30:00.022Z db K16 COMMIT state=NEW seq=1
2026-06-15T13:30:00.023Z app K16 visible
2026-06-15T13:30:01.000Z app K17 submit
2026-06-15T13:30:01.003Z fix K17 OUT 35=D 34=8 11=K17
2026-06-15T13:30:01.050Z system - rx_worker_stalled host=g1
2026-06-15T13:30:01.060Z network - tcp_reset peer=demo session=S1
2026-06-15T13:30:01.250Z app K17 timeout
2026-06-15T13:30:02.100Z fix K17 IN 35=8 34=92 11=K17 17=A2 150=0 43=Y
2026-06-15T13:30:02.105Z db K17 COMMIT state=NEW seq=1
2026-06-15T13:30:02.110Z fix K17 IN 35=8 34=92 11=K17 17=A2 150=0 43=Y
2026-06-15T13:30:02.120Z app K17 visible"""

events = []
for line in records.splitlines():
    stamp, source, key, detail = line.split(' ', 3)
    when = datetime.fromisoformat(stamp.replace('Z', '+00:00'))
    events.append((when.astimezone(timezone.utc), source, key, detail))
seen = Counter()
start, elapsed = {}, {}
for when, source, key, detail in sorted(events, key=lambda e: e[0]):
    print(when.isoformat(), source, key, detail)
    if source == 'app' and detail == 'submit':
        start[key] = when
    if source == 'app' and detail == 'visible':
        elapsed[key] = round((when-start[key]).total_seconds()*1000)
    if source == 'fix' and detail.startswith('IN '):
        fields = dict(x.split('=', 1) for x in detail.split()[1:])
        seen[(key, fields['17'], fields['150'])] += 1
print('submit to visible (ms)', elapsed)
print('repeated observations', [k for k, n in seen.items() if n > 1])
print('no visible event', sorted(set(start)-set(elapsed)))
assert elapsed == {'K16': 23, 'K17': 1120}
assert seen[('K17', 'A2', '0')] == 2
~~~

K16 becomes visible in 23 ms. K17 times out at 250 ms and becomes visible at 1,120 ms. Two replay-marked observations carry the same acceptance ID. One committed NEW transition is shown. The worker stall and TCP reset are investigation leads. Establish cause with thread evidence, peer logs and clock quality.

**Interview follow-up**  Why is the repeated report not evidence of two trades?

ExecType 0 conveys a new-order acknowledgement in this example. Neither row represents a trade. Check fill records separately.

### Quick revision

Automate normalization and candidate detection while preserving uncertainty and source records.

### Solved practice

**Remove K17’s visible event in a working copy. Predict the diagnostic and test outcome.**

Hint — Compare the set of submits with visible IDs.

**Solution**  K17 is listed as missing visibility and the expected-duration assertion fails. The broker acknowledgement and database commit remain. Investigate downstream delivery before considering a resend.

### Further reading

- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

### Mock interview • The opening release

For order Q8 the broker confirms one 60-share partial execution on an original 100-share order. Two local records show the same scoped ExecID and cumulative quantity 60, one marked as replay. A later line reports remaining quantity −20. The broker confirms the other 40 were cancelled.

#### Scenario • What explains the negative value and how would you test it?

Subtracting 60 twice from 100 gives −20. That supports a double-application hypothesis but duplicate log lines alone do not prove a duplicate posting. I would compare sequence, replay metadata, correction references, normalized payloads and the committed execution journal. Reproduce the pair against versions A and B, checking whether one execution contributes exactly 60 and the cancelled remainder leaves no working quantity. Reconcile any persisted side effects independently.

**Follow-up**  Why is simply taking the largest cumulative quantity insufficient?

A legitimate bust or correction can reduce cumulative filled quantity. Use documented event identity, version ordering and explicit correction semantics.
