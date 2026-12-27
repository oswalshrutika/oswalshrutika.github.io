# TradePrep  /  Python Automation

Subject 18  •  10 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [18.01–05  Designing an operational command-line tool](#ch-18-01)

- [18.06–09  Streaming logs, CSV and JSON](#ch-18-06)

- [18.10–13  FIX parsing, sequence and lifecycle reconstruction](#ch-18-10)

- [18.14–15  Timestamp normalization and incident ordering](#ch-18-14)

- [18.16–19  Database adapters, parameters and resource ownership](#ch-18-16)

- [18.20–27  REST clients, streams and safe retries](#ch-18-20)

- [18.28–36  pandas reconciliation and Excel reporting](#ch-18-28)

- [18.37–41  Operational monitoring and bounded processing](#ch-18-37)

- [18.42–45  Secure deployment and failure recovery](#ch-18-42)

- [18.lab  Ten Python automation projects](#ch-18-lab)

---

<a id="ch-18-01"></a>

## 18.01–05  Designing an operational command-line tool

An automated check must express what it observed, the freshness of its inputs and whether another process can safely use the output.

### How do you turn a manual check into a repeatable utility?

**Syllabus**  18.01  Production automation principles · 18.02  Command-line utilities · 18.03  Argument parsing

Write down input owner, schema, cutoff, success invariant, permitted side effects, deadlines and escalation. Begin with read-only reporting. Separate pure transformations from files, database adapters and alert delivery. A scheduler should pass an explicit business date and input revision, capture stdout as data and stderr as diagnostics and distinguish a business exception from an unavailable check.

~~~python
import argparse
from datetime import date
def options(argv):
    p = argparse.ArgumentParser()
    p.add_argument("--day",type=date.fromisoformat,required=True)
    p.add_argument("--mode",choices=["check","preview"],default="check")
    return p.parse_args(argv)
print(options(["--day","2026-06-15"]))
~~~

argparse handles missing options and converts dates before the job starts. Document exit codes, for example 0 complete, 1 completed with breaks and 2 invalid input. If the scheduler interprets every nonzero as retryable, add a wrapper that understands the contract.

**A command-line contract**  Define an input location, business date, destination, run identity and dry-run behavior. Distinguish a clean result, business exceptions and a failure to finish through documented exit codes. Send diagnostics to stderr. A scheduler should never mark a report complete merely because an output file exists.

**Interview follow-up**  Why not default to the machine’s current date?

A retry after midnight can read a different batch. Determine the business date from an explicit calendar and retain the original run parameters.

### What does a useful structured log contain?

**Syllabus**  18.04  Configuration management · 18.05  Structured logging

Define configuration precedence, for example explicit nonsecret arguments, approved environment values, versioned file and safe defaults. Reject unknown keys, invalid ranges and contradictory modes. Include the resolved configuration revision without its secrets. A log event should have UTC time, stable run ID, step, outcome, duration, bounded error class, rows in and out and a safe correlation key.

~~~json
{"run":"R17","step":"compare","input":4,"distinct":3,"breaks":2,"status":"HOLD"}
~~~

**Interview follow-up**  What if the tool stops before it initializes logging?

The supervisor must observe launch errors, exit status and missing completion independently. Monitor the expected artifact as well as the process.

### Quick revision

Define one observable run contract with validated inputs, bounded work and explicit outcome semantics.

### Solved practice

**A command exits zero, emits a HOLD record and sends no alert. What contract is broken?**

Hint — Look beyond process completion.

**Solution**  The scheduler assumed exit zero means business readiness. Parse the result or map HOLD to a distinct policy outcome, retain the report and test that publication remains disabled.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-18-06"></a>

## 18.06–09  Streaming logs, CSV and JSON

A 30 GB log is rotated while an exception report is running. Counting lines twice can generate a false incident while skipping a partial record can hide a real one.

### How do you keep memory and checkpoints bounded?

**Syllabus**  18.06  File handling · 18.07  Large log processing

Identify a sealed input by manifest revision, source and length. Process streams record by record, enforce maximum sizes and store summaries by bounded categories. For live tailing, track file identity and offset, finish the old descriptor across rename and handle truncation explicitly. Keep a partial record for the next read. Detect rotation gaps with independent sequence or source totals.

Durably commit output and cursor together where possible. Otherwise write idempotent rows keyed by source revision and record identity before advancing the checkpoint. Repeating a completed row after failure is then harmless. Checkpointing first can lose it permanently.

**Interview follow-up**  How do you scale a high-cardinality count?

Partition stable keys into bounded runs or use a keyed store and merge summaries. A Counter of millions of unique order IDs is still a memory commitment.

### How do you turn unstructured lines into reliable records?

**Syllabus**  18.08  CSV and JSON processing · 18.09  Regular expressions

Use the correct parser for CSV quoting or JSON syntax, then validate fields. A newline-delimited JSON contract supports bounded independent objects. Ordinary multi-line JSON cannot be split that way. Use anchored regular expressions for simple known line formats. Parse dates and numbers separately. Reject overlong or malformed data and report how much was excluded.

~~~python
import re
pattern = re.compile(r"(?P<kind>ACK|REJECT) id=(?P<id>[0-9]{1,12})")
line = "ACK id=101"
match = pattern.fullmatch(line)
if match is None:
    raise ValueError("unsupported log format")
print(match.groupdict())
~~~

**Interview follow-up**  Why keep records rejected instead of merely logging a warning?

A report over incomplete input can look accurate. Count quarantined records, retain authorized references and prevent a complete status until policy allows it.

### Quick revision

Make source identity and accepted, rejected and pending counts reconcile to observed input.

### Solved practice

**After restart a file at the same path is smaller than the last checkpoint. Should the tool seek to the old offset?**

Hint — Path identity and stream identity differ.

**Solution**  No. Check inode or source revision, length and rotation manifest. Resolve the unprocessed tail of the prior stream, then start the new stream at a verified boundary.

**A one-million-row import reports 999,970 accepted and 20 rejected. What should happen?**

Hint — Prove conservation before publishing.

**Solution**  The known populations sum to 999,990, leaving ten unexplained. Check the header convention, skipped blank records, retries and the input version. Block publication until every source record has an explained disposition.

### Five-stage interview · A streaming import stops after 800,000 rows

Try each question aloud before checking the reasoning. Related practice is in Project 17.

#### 1. What does streaming solve and what can still exhaust memory?

Reading a row at a time bounds raw input buffering. A dictionary of every observed ID, an unbounded error list or a final global sort can still grow with the file. Estimate memory at peak distinct keys and cap diagnostic samples.

#### 2. How do you resume without double counting?

Bind the job to an immutable input version and parser configuration. Persist a stable row identity and commit staged output with the last completed logical record. For general CSV, a physical newline can occur inside a quoted field, so blindly seeking to the next line can corrupt parsing.

#### 3. With 10,000-row transactions and a crash at 805,200, what is durable?

Assuming the first 80 batches committed and batch 81 did not, resume after logical record 800,000. Replay 5,200 processed but uncommitted rows. If commit acknowledgment was lost, inspect the saved checkpoint and keys before choosing the boundary.

#### 4. How do you handle a malformed timestamp at record 805,201?

Record input version, logical row number and rejection reason in a restricted quarantine. Keep valid and rejected counts separate. A critical event missing its time can block latency reporting even if other extracts can proceed. Never assign the ingestion clock silently.

#### 5. How would you prove a faster implementation is equivalent?

Compare accepted identities, reject reasons, time normalization, totals and ordering against a small trusted reference. Then vary batch size while measuring peak resident memory, temporary disk, commit latency and restart work. A faster partial report is a failed run.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-18-10"></a>

## 18.10–13  FIX parsing, sequence and lifecycle reconstruction

A log contains an out-of-order heartbeat and two deliveries of one fill. FIX session continuity and economic identity require separate state machines.

### How do you validate a FIX frame before using fields?

**Syllabus**  18.10  FIX message parsing · 18.11  FIX message validation

Buffer raw bytes per connection. Read BeginString and the decimal BodyLength field in their required positions. Count from immediately after the SOH ending tag 9 through the SOH before tag 10. Read precisely that body and the seven-byte checksum trailer. The checksum sums all preceding bytes modulo 256 and uses three decimal digits. Bound the claimed length before reserving memory. Wait for an incomplete frame rather than treating a partial socket read as corruption.

Only after framing should the selected dictionary validate required fields, message type, data types, repeating groups and length-delimited data. Splitting a log on display pipes loses original byte evidence. A simple dictionary also overwrites repeated group fields. The lab deliberately supports only a narrow heartbeat subset.

**Interview follow-up**  What if two complete frames arrive in one read?

Extract and validate the first by its exact boundaries, then continue with the remaining bytes. Keep any incomplete suffix for the next read.

### What should an automated gap detector track?

**Syllabus**  18.12  Session sequence analysis

Maintain an expected sequence for each directional session and reset epoch. For 40,42,41,42 starting at 40, advance to 41, flag the hole while holding 42, apply 41 then buffered 42 and classify the last 42 as an earlier delivery. Expected becomes 43. Store observation time, message identity and unresolved ranges separately. Bound out-of-order storage.

A compliant recovery implementation must interpret resend flags, sequence resets, gap fills and log completeness under the profile. A diagnostic detector should report evidence and avoid transmitting recovery traffic on its own.

**Interview follow-up**  Why is 42 after 40 not conclusive evidence of wire loss?

The log may filter administrative messages, arrive out of order or combine streams. Verify complete session data and known resets.

### How do you rebuild an order across a replace and a replay?

**Syllabus**  18.13  Order lifecycle reconstruction

Link client IDs through original-client references and broker order IDs. Separate pending requests from accepted changes. Classify each ExecutionReport event, maintain valid fill effects by scoped execution ID and follow correction or cancellation references. Use cumulative quantities as cross-checks. Do not sum successive cumulative values.

**Reconstruction**  Raw deliveries → Validated frames → Session ordering → Order chain → Effective fill ledger → State and position comparison

For 400 filled followed by cumulative 1,000, the increment is 600 when no other changes occurred. If the latter is delivered again, the position remains 1,000. Compare against an independent source at the same cutoff.

**Interview follow-up**  Can status alone establish settlement?

No. Order state, allocation, clearing and custody are different workflows. Trace each downstream identity.

### Quick revision

Validate bytes before fields, session order before application and trade identity before posting.

### Solved practice

**A replay arrives under a new transport sequence with the same execution ID and altered price. Should it count?**

Hint — Check economics separately from transport acceptance.

**Solution**  The sequence can be valid while economic content conflicts. Preserve both deliveries, hold the position change and verify correction references and broker records.

### Further reading

- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-18-14"></a>

## 18.14–15  Timestamp normalization and incident ordering

A New York log and a UTC log show apparently negative latency. Determine whether the clocks describe the same instant before comparing them.

### How do you normalize timestamps without inventing precision?

**Syllabus**  18.14  Timestamp normalization

Preserve original text, source, offset, timezone rule, precision and receive sequence. Parse into an aware datetime and convert to UTC. Keep integer submicrosecond fields separately when needed. Reject naive values unless a documented source convention resolves them. A wall-clock timestamp establishes a civil time. Use a monotonic clock for elapsed durations within one clock domain.

~~~python
from datetime import datetime, timezone
for s in ["2026-06-15T10:30:00.004-04:00","2026-06-15T14:30:00+00:00"]:
    print(datetime.fromisoformat(s).astimezone(timezone.utc))
~~~

The first instant is four milliseconds after the second. If each host has an independent ±3 ms error bound, the difference may be off by up to 6 ms. The observed order is then not conclusive.

**Interview follow-up**  How do you order events that remain tied?

Use authoritative sequence and causal references within their scope. Use a documented deterministic display tie-breaker and label uncertain chronology.

### What makes a regional wall time ambiguous?

**Syllabus**  18.15  Time-zone handling

A fall-back hour repeats. A spring-forward interval may not exist. ZoneInfo applies regional rules. The fold attribute distinguishes repeated times when evidence identifies which occurrence was intended. A naive replacement of tzinfo is an assertion about interpretation and cannot convert an already known instant.

~~~python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo
zone = ZoneInfo("America/New_York")
for fold in (0,1):
    t = datetime(2026,11,1,1,30,tzinfo=zone,fold=fold)
    print(t.astimezone(timezone.utc))
~~~

The two outputs are 05:30 and 06:30 UTC. If the original log lacks an offset, use corroborating sequence and source metadata or mark it ambiguous. For planned local appointments validate a local-to-UTC-to-local round trip to detect nonexistent times.

**Interview follow-up**  Why can the UTC date differ from the trade date?

An overnight session can be assigned to a later local business day. Apply the venue calendar separately from timestamp normalization.

### Quick revision

Keep the source representation and uncertainty. Never force uncertain cross-host events into fictional causal order.

### Solved practice

**An ACK appears 2 ms before send. Each host can be 5 ms off. What latency can you claim?**

Hint — Bound the error of the difference.

**Solution**  The clock-derived interval spans −12 to +8 ms. A causal ACK cannot precede its send, so a nonnegative latency up to 8 ms fits the data. Seek same-clock measurements before stating a precise number.

### Further reading

- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)
- [Python / Library reference](https://docs.python.org/3/library/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="ch-18-16"></a>

## 18.16–19  Database adapters, parameters and resource ownership

A reconciliation job needs a reproducible SQL cutoff and a matching configuration revision. Make the read boundaries explicit in each store.

### How do you read SQL safely from a scheduled program?

**Syllabus**  18.16  SQL database connectivity · 18.17  Parameterized database queries · 18.18  Connection management

Use the driver’s parameter binding for values. SQLite uses question marks here and MySQL drivers often use percent-style placeholders. Syntax depends on the driver. Table names and sort directions require allowlisted mappings. Set read-only permissions, connection and statement deadlines, and limit concurrency. Record the source snapshot or watermark before comparing data.

~~~python
from contextlib import closing
import sqlite3
with closing(sqlite3.connect(":memory:")) as db:
    with db:
        db.execute("CREATE TABLE fills (account INTEGER, qty INTEGER)")
        db.executemany("INSERT INTO fills VALUES (?,?)",[(7,400),(7,600),(8,90)])
    with closing(db.execute("SELECT SUM(qty) FROM fills WHERE account=?", (7,))) as cur:
        print(cur.fetchone()[0])
~~~

The output is 1,000. The SQLite transaction context manages commit or rollback where a transaction is active and does not itself close the connection. closing handles resource lifetime. In a pool, reset transaction state before returning a connection and discard broken ones.

**Interview follow-up**  Why might fetchmany still consume significant memory?

Some drivers buffer the entire result before exposing batches. Verify streaming cursor mode and measure resident memory with representative input.

### How do you join MongoDB configuration to SQL decisions?

**Syllabus**  18.19  MongoDB integration

Use a managed PyMongo client per appropriate process with bounded server selection and operation deadlines. Pass a validated identifier and the actual revision recorded on the SQL event. Project only necessary fields. Require an exact revision or an explicit missing outcome. A current document with a higher revision cannot explain the original decision by itself.

~~~python
def lookup_revision(collection, desk, rev):
    row = collection.find_one({"desk":desk,"rev":rev},
                              {"_id":0,"venues":1,"rev":1})
    if row is None:
        raise LookupError("unresolved revision")
    return row
~~~

Enforce uniqueness on desk and revision. Deduplicate requested keys, batch appropriately and retain a run-local cache by both fields. Independent reads across stores do not automatically share a snapshot.

**Interview follow-up**  What if the revision appears only minutes later?

Keep the affected decisions pending and retry lookup at a bounded freshness deadline. Never substitute the newest config silently.

### Quick revision

Bind values, own the connection lifecycle and carry explicit versions across stores.

### Solved practice

**Thirty parallel partitions each request four connections. The database permits 60 for this job. What is the first control?**

Hint — Budget simultaneous checkouts.

**Solution**  Worst case is 120. Use a bounded shared pool and restructure work so no partition holds scarce connections while waiting for others. With four simultaneous slots per partition the theoretical ceiling is 15 before reserves.

### Further reading

- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [MongoDB / PyMongo driver](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)

---

<a id="ch-18-20"></a>

## 18.20–27  REST clients, streams and safe retries

An automation client combines a REST snapshot, a live WebSocket stream and occasional state-changing requests. Each needs a separate recovery rule.

### How can a client connect snapshot and stream without a gap?

**Syllabus**  18.20  REST API integration · 18.21  WebSocket integration

Subscribe and buffer a bounded sequence of updates, then fetch a snapshot with a documented source boundary. Discard updates covered by the snapshot, apply the first bridging event and continue in order. On a missing range, stale heartbeat or buffer overflow, mark the cache stale and recover from replay or a fresh snapshot. This procedure requires a compatible sequence contract across both interfaces.

**Interview follow-up**  What if the snapshot carries no comparable sequence?

Use a documented server cursor, transactional handover or periodic reconciliation. Do not advertise gap-free continuity based on local receipt times.

### What belongs in a robust paginated fetch?

**Syllabus**  18.22  HTTP error handling · 18.23  Pagination · 18.24  Rate limits

Check HTTP status and content type before decoding. Validate response schema, record identities and usable next cursor. Follow documented pagination until the terminal condition. Preserve filter and sort scope, detect repeated cursor loops and limit total pages. If following links constrain origins so authorization headers never follow an arbitrary destination.

Respect shared rate budgets. On 429 use the server’s Retry-After when supplied, bounded by the remaining deadline, and avoid a stampede from multiple workers. A malformed response or denied permission normally needs investigation instead of repeated identical requests.

**Interview follow-up**  Can a short page indicate completion?

Only if the API contract says so. Some services return sparse or empty pages with a valid next cursor.

### What is safe to retry after a timeout?

**Syllabus**  18.25  Timeout handling · 18.26  Retry strategies · 18.27  Idempotency

Separate pool, connect, read and end-to-end budgets. Many client read timeouts limit inactivity rather than total duration. Retry suitable transient reads with capped exponential backoff and jitter. Reserve enough deadline for the next attempt. Never create a fresh order identity to resolve an ambiguous submission. Persist the canonical request, key and outcome and query by that key. Reuse it only under a documented idempotency guarantee.

~~~python
def next_delay(attempt, remaining, rng):
    cap = min(2.0,0.1*2**min(attempt,6))
    delay = rng.uniform(0,cap)
    return delay if remaining-delay>=0.5 else None
~~~

**Interview follow-up**  What if the receiver’s deduplication window has expired?

A retry can create another effect. Stop automatic submission and resolve against durable order history and independent reports.

### Quick revision

Recover a stream by position, a read by cursor and a write by durable business identity.

### Solved practice

**Snapshot covers 100. Buffer contains 99, 101, 103. What should appear on the display?**

Hint — Find the last contiguous sequence.

**Solution**  Discard 99, apply 101 and hold 103 pending 102. Mark the state stale, request recovery or a new snapshot and avoid presenting 103 as a complete book.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)
- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)

---

<a id="ch-18-28"></a>

## 18.28–36  pandas reconciliation and Excel reporting

Two feeds agree on total shares while individual executions differ. Build an auditable table of exceptions before exporting a workbook.

### What does a DataFrame represent and how should you aggregate it?

**Syllabus**  18.28  Pandas fundamentals · 18.29  DataFrames · 18.30  Filtering and sorting · 18.31  Grouping and aggregation

A DataFrame is a labeled two-dimensional collection of typed columns. A Series is one labeled column. Inspect shape, dtypes, distinct keys and missing values before analysis. Read identifiers as strings to preserve leading zeros and use nullable integer units where necessary. Boolean filters combine parenthesized comparisons with elementwise operators. Sort using complete tie-breakers.

~~~python
import pandas as pd
df = pd.DataFrame({"desk":["A","A","B"],"qty":[400,600,100],"px":[2495,2500,1000]})
a = df.loc[df["desk"].eq("A") & df["qty"].gt(0)].copy()
a["cash"] = a.qty*a.px
print(a.groupby("desk",dropna=False).agg(shares=("qty","sum"),cents=("cash","sum")))
~~~

Desk A yields 1,000 and 2,498,000 cents. Divide the aggregated cash by size for weighted price. Check overflow bounds for fixed-width integers and define how all-missing groups are treated.

**Interview follow-up**  Why can row arithmetic create unexpected missing values?

Many pandas operations align by index labels. After independent filtering or sorting, join on explicit business keys before comparing columns.

### Which merge detects every kind of break?

**Syllabus**  18.32  Merging and joining · 18.33  Missing values · 18.34  Duplicate detection · 18.35  Data reconciliation

Reject missing keys. Unlike ordinary SQL equality, pandas merge can match null keys on both sides. Classify identical replays versus contradictory duplicates before removing exact copies. Validate one-to-one cardinality and outer-merge with an indicator. Keep left-only and right-only keys, plus both-present rows whose economic fields disagree. A zero quantity is not a missing source.

For large inputs use projected columns, bounded partitions and chunked aggregation. A duplicate spanning two chunks escapes per-chunk validation unless the key is partitioned consistently or checked in a persistent index.

**Merging and joining**  In pandas, join on the scoped execution key with how='outer', indicator=True and validate='one_to_one' after separately reporting repeats. Inspect left_only and right_only before comparing matched amounts. Reject null keys before joining since pandas can pair missing keys across inputs. Use exact integer minor units for equality checks.

**Interview follow-up**  Why might a merge create four rows for one ID?

Two rows on each side create a Cartesian product. validate="one_to_one" should reject it. Resolve the identity violation rather than silently deduplicating the merged output.

### What should an Excel handoff contain?

**Syllabus**  18.36  Excel reporting

The optional reports.py uses pandas and openpyxl with fictional data. It creates a temporary workbook, verifies the exception and presence sheets and removes it on exit. It shows E2 present on both sides with unequal quantity and E3 missing locally. The presence count alone cannot identify all economic mismatches.

For delivery include cutoff, source revision, signed differences, exclusions, controls and owner. Write IDs as text and suppress spreadsheet formula interpretation for untrusted fields using writer-appropriate safe string handling. Reopen the completed artifact, compare totals and publish through an approved restricted destination. A temporary file alone is not a delivery workflow.

**Practice file**  reports.py

~~~python
"""Optional local pandas + openpyxl practice. Uses only synthetic, validated columns."""
from pathlib import Path
from tempfile import TemporaryDirectory
import pandas as pd
from openpyxl import load_workbook

def canonical(frame):
    if frame[["exec","qty","cents"]].isna().any().any():
        raise ValueError("incomplete input")
    distinct = frame.drop_duplicates()
    if distinct["exec"].duplicated().any():
        raise ValueError("conflicting payloads")
    return distinct.copy()

def report(left,right):
    a,b=canonical(left),canonical(right)
    joined=a.merge(b,on="exec",how="outer",indicator=True,validate="one_to_one",
                   suffixes=("_oms","_broker"))
    different=(joined["_merge"]!="both") | (joined.qty_oms!=joined.qty_broker) | (
                joined.cents_oms!=joined.cents_broker)
    detail=joined[different].sort_values("exec")
    counts=joined.groupby("_merge",observed=True).size().rename("keys").reset_index()
    return detail,counts

if __name__=="__main__":
    cols=["exec","qty","cents"]
    left=pd.DataFrame([["E1",400,2495],["E2",600,2500],["E2",600,2500]],columns=cols)
    right=pd.DataFrame([["E1",400,2495],["E2",500,2500],["E3",100,2500]],columns=cols)
    bad,counts=report(left,right)
    assert bad["exec"].tolist()==["E2","E3"]
    print(bad.to_string(index=False))
    with TemporaryDirectory() as tmp:
        path=Path(tmp)/"practice.xlsx"
        with pd.ExcelWriter(path,engine="openpyxl") as out:
            bad.to_excel(out,sheet_name="Exceptions",index=False)
            counts.to_excel(out,sheet_name="Presence",index=False)
        book=load_workbook(path,read_only=True)
        try:
            assert book["Exceptions"].max_row==3
            print("Verified sheets",book.sheetnames)
        finally:
            book.close()
~~~

**Interview follow-up**  Why keep a machine-readable exception file too?

It preserves unambiguous types and is easier to compare, replay and audit than a user-edited spreadsheet. Version both outputs against the same run.

### Quick revision

Check data types, key validity and cardinality before joining. Separate presence exceptions from value exceptions.

### Solved practice

**E2 is 600 on the left and 500 on the right. E3 is absent on the left and 100 on the right. What do net and gross breaks show?**

Hint — Compute signed and absolute differences.

**Solution**  Signed net is zero. Gross absolute quantity discrepancy is 200 shares across two keys. Both exceptions must stay visible.

### Further reading

- [pandas / User guide](https://pandas.pydata.org/docs/user_guide/)
- [pandas / Merge and validation](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-18-37"></a>

## 18.37–41  Operational monitoring and bounded processing

A checker polls 80 services every minute. A slow dependency must not prevent healthy targets from being observed or an old result from expiring.

### How do you turn raw checks into reliable alerts?

**Syllabus**  18.37  Operational health checks · 18.38  Alert generation · 18.39  Scheduling

Separate liveness, readiness, freshness and business correctness. A process can respond while its newest market update is minutes old. Give each observation a timestamp, source, deadline and result including unknown. Use sustained thresholds for noisy capacity signals, immediate escalation for selected integrity breaks and recovery hysteresis to prevent flapping.

Group alerts by service, environment and failure mode. Keep first seen, last seen and repeat count. Assign a clear owner and link to the runbook. A scheduler needs an overlap policy, a business calendar, a run ID and an external missed-run alarm.

**Scheduling**  A run nominally due at 01:30 local time can be skipped or repeated around a clock change. Derive an unambiguous business interval from the trading calendar and store UTC boundaries. Lock by job and interval, not actual start time. Run a late backfill with the original interval and an auditable attempt ID.

**Interview follow-up**  Why monitor the monitor?

A crashed worker produces no failing results. Independent last-success checks prevent silence from being treated as health.

### How do you size concurrent workers?

**Syllabus**  18.40  Concurrent processing · 18.41  Memory optimization

Eighty two-second checks require 160 worker-seconds. Eight workers could finish in about 20 seconds under ideal balance. Bound individual request time and queue depth, spread starts and budget per downstream service. Use threads or cooperative tasks for compatible I/O and isolate CPU-heavy transformations. A timeout waiting on a future may leave the worker running, so impose deadlines in the underlying client too.

Retain compact summaries, stream large responses, bound submitted tasks as well as active workers and expire completed state. If throughput falls, record overdue checks and prioritize critical services. Avoid submitting another unbounded round.

**Interview follow-up**  What if all checks hit a shared outage?

Use a capped retry budget, backoff and a dependency-level alert while preserving per-service impact. Probe recovery gradually.

### Quick revision

Budget concurrency, queue depth, timeout and freshness together. Never equate missing data with success.

### Solved practice

**All checks now take eight seconds and there are eight workers. Can they meet a one-minute schedule?**

Hint — Compute the best-case makespan.

**Solution**  Ten waves take 80 seconds before overhead. Lower per-check deadlines, adjust cadence or raise capacity only if the dependency can support it. Alert on overdue checks.

### Further reading

- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python / Asynchronous I/O](https://docs.python.org/3/library/asyncio.html)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

---

<a id="ch-18-42"></a>

## 18.42–45  Secure deployment and failure recovery

A report was published but the process crashed before writing its success marker. The next run must recover the true outcome without sending a second report.

### What should a production test plan cover?

**Syllabus**  18.42  Secure configuration handling · 18.43  Unit and integration testing

Validate configuration types, allowed destinations and permissions at startup. Retrieve credentials through an approved secret mechanism, grant only necessary read or delivery access and keep private values out of logs, tracebacks and test data. Exercise rotation and permission loss without widening access.

Unit-test transformations with deterministic clocks and synthetic fixtures. Integration-test driver parameters, constraints, duplicate deliveries, output permissions and alert contracts. Add failure injection at every durable boundary. Compare report content by business key rather than a volatile generation timestamp.

**Interview follow-up**  What is the most revealing timeout test?

Make the receiver persist a delivery and drop its response. The caller must query the original key and avoid a second send.

### How should release and restart work?

**Syllabus**  18.44  Automation deployment · 18.45  Failure recovery

Version artifact, dependency set, configuration and input schema. First compare a shadow run against known output without sending. Promote a bounded group, track duration and exception counts and preserve a tested rollback artifact. Backward-compatible state changes matter because rolling back executable code may leave newer checkpoint formats.

Use a unique run key, durable states such as prepared and delivered, immutable output digest and receiver receipt. Reconcile the receiver’s recorded key after a crash. Resume only incomplete work. For an unverifiable delivery, hold and escalate instead of guessing.

**Automation deployment**  Promote one reviewed package and separate environment configuration. Establish a least-privilege identity, a bounded runtime and a preflight input check. Run against a historical partition first, compare counts and output schema and verify that a repeat does not publish twice. Keep the earlier compatible package available for recovery.

**Interview follow-up**  Why is a filesystem lock insufficient?

It can stop overlapping jobs but cannot tell a later process whether the receiver accepted a prior report before a crash.

### Quick revision

Deploy code and state together. Prove whether the side effect happened before repeating it.

### Solved practice

**The destination reports the run key exists with different content. Is the run complete?**

Hint — Compare the approved revision and digest.

**Solution**  Treat it as a conflict. Preserve both references, stop automatic overwrite, compare input revision and generation settings and obtain a controlled correction decision.

### Further reading

- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [pytest / Fixtures and test practice](https://docs.pytest.org/en/stable/)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-18-lab"></a>

## 18.lab  Ten Python automation projects

Download operations.py. Run python3 operations.py for all projects or append a task name. All inputs are embedded and fictional. Optional --output writes a new JSON file without replacing an existing path.

### How do you verify the parser, gap detector and log analyzer?

**Syllabus**  FIX parser · FIX sequence gap detector · Trading log analyzer

The fix task builds an ASCII heartbeat and verifies byte length, checksum, field uniqueness and a restricted header. Negative examples alter length or contents. gaps uses one direction and epoch. The waiting list records a historical hole and the final held set shows whether it remains. logs counts event classes independently of transport messages.

**Interview follow-up**  Why is a clean final buffer insufficient evidence of no incident?

A gap may have delayed processing before recovery. Save first observation, peak backlog, duration and the identity of the recovered range.

### What do the reconciliation, database, latency and CSV checks reveal?

**Syllabus**  Trade reconciliation tool · Database health report · Order latency analyzer · CSV comparison utility

compare outer-compares canonical CSV records and keeps both payloads. reconcile computes signed quantity differences for those exceptions. database runs SQLite quick_check plus a parameterized missing-ACK query against an in-memory fixture. latency pairs send with first ACK and preserves None when the response is absent. Small fixed samples use one scoped request ID and millisecond timestamps.

**Interview follow-up**  Could a price-only discrepancy show a quantity difference of zero?

Yes. It remains an exception in compare. A quantity-only aggregate is insufficient to classify a successful reconciliation.

### How do market data quality, closing controls and a timeline connect?

**Syllabus**  Market data quality checker · End-of-day report generator · Production incident timeline generator

quotes flags a crossed and old BRK sample. A real check would account for phase, quote source and sequence continuity. close totals canonical local trades and holds publication on any difference. timeline merges source offsets into UTC, retaining the input row for ties. The toy program processes bounded fixtures and writes only a requested new file. Add durable checkpoints, authenticated adapters and atomic publication before operational use.

**Practice file**  operations.py

~~~python
"""Ten offline operational checks. Python 3.9+. Run python3 operations.py or pass a named task."""
import argparse
import csv
import io
import json
import sqlite3
from collections import Counter
from contextlib import closing
from datetime import datetime,timezone,timedelta
from decimal import Decimal
from pathlib import Path

SOH = b"\x01"
def frame(seq,kind):
    fields = [f"35={kind}","49=FUND","56=BRKR",f"34={seq}","52=20260615-14:30:00"]
    body = SOH.join(f.encode("ascii") for f in fields)+SOH
    prefix = b"8=FIX.4.4"+SOH+b"9="+str(len(body)).encode()+SOH+body
    return prefix + b"10=%03d" % (sum(prefix)%256) + SOH

def parse(raw):
    # Teaching subset: one flat ASCII FIX 4.4 heartbeat. No groups or binary data.
    if not 24 <= len(raw) <= 4096 or not raw.endswith(SOH):
        raise ValueError("frame size or delimiter")
    begin,length,rest = raw.split(SOH,2)
    if begin!=b"8=FIX.4.4" or length!=b"9="+str(len(rest)-7).encode():
        raise ValueError("version or length")
    if rest[-7:] != b"10=%03d" % (sum(raw[:-7])%256) + SOH:
        raise ValueError("checksum")
    body = rest[:-7]
    if not body.startswith(b"35=0"+SOH) or not body.endswith(SOH):
        raise ValueError("expected heartbeat")
    fields = {}
    for item in body[:-1].split(SOH):
        key,value=item.decode("ascii").split("=",1)
        if key in fields or not value or key not in ("35","49","56","34","52"):
            raise ValueError("unsupported field")
        fields[key]=value
    if len(fields)!=5 or not fields["34"].isdigit() or int(fields["34"])<1:
        raise ValueError("missing or invalid header")
    datetime.strptime(fields["52"],"%Y%m%d-%H:%M:%S")
    return fields

def fix():
    raw=frame(40,"0")
    for bad in (raw.replace(b"40",b"41",1),raw.replace(b"FUND",b"FUNDS")):
        try: parse(bad)
        except ValueError: pass
        else: raise AssertionError("corruption admitted")
    return parse(raw)

def gaps():
    # Single epoch and direction. Report observed holes, never release live messages.
    expected,pending,report=40,set(),[]
    for n in (40,42,41,42):
        seq=int(parse(frame(n,"0"))["34"])
        if seq<expected or seq in pending:
            report.append(["repeat",seq])
            continue
        if seq>expected: report.append(["waiting",expected,seq-1])
        pending.add(seq)
        while expected in pending:
            pending.remove(expected)
            expected+=1
    return {"observed":report,"next":expected,"held":sorted(pending)}

LOG="""2026-06-15T14:30:00.000+00:00,101,SENT
2026-06-15T10:30:00.004-04:00,101,ACK
2026-06-15T14:30:00.100+00:00,102,SENT
2026-06-15T14:30:00.200+00:00,103,SENT
2026-06-15T14:30:00.250+00:00,102,ACK
2026-06-15T14:30:00.260+00:00,102,PARTIAL"""
def events(text=LOG):
    for index,(stamp,order,kind) in enumerate(csv.reader(io.StringIO(text)),1):
        t=datetime.fromisoformat(stamp)
        if t.tzinfo is None: raise ValueError("timezone")
        yield t.astimezone(timezone.utc),index,order,kind

def logs():
    return dict(Counter(kind for t,i,o,kind in events()))

def timeline():
    return [[t.isoformat(timespec="milliseconds"),i,o,k] for t,i,o,k in sorted(events())]

def latency():
    sent,first={},{}
    for t,i,o,k in sorted(events()):
        if k=="SENT":
            if o in sent: raise ValueError("ambiguous request")
            sent[o]=t
        if k=="ACK" and o not in first:
            if o not in sent: raise ValueError("unmatched ACK")
            first[o]=(t-sent[o])//timedelta(milliseconds=1)
    return {o:first.get(o) for o in sent}

LOCAL="exec,qty,px\nE1,400,2495\nE2,600,2500\nE2,600,2500\n"
BROKER="exec,qty,px\nE1,400,2495\nE2,500,2500\nE3,100,2500\n"
def load(text):
    book={}
    rows=csv.DictReader(io.StringIO(text))
    if rows.fieldnames!=["exec","qty","px"]: raise ValueError("schema")
    for r in rows:
        key=r["exec"]
        if not key or None in r: raise ValueError("invalid row")
        pair=int(r["qty"]),int(r["px"])
        if min(pair)<=0: raise ValueError("units")
        if key in book and pair!=book[key]: raise ValueError("conflict")
        book[key]=pair
    return book

def compare(a=LOCAL,b=BROKER):
    x,y=load(a),load(b)
    return [[k,x.get(k),y.get(k)] for k in sorted(x.keys()|y.keys()) if x.get(k)!=y.get(k)]

def reconcile():
    return {k:(left or (0,))[0]-(right or (0,))[0] for k,left,right in compare()}

def database():
    with closing(sqlite3.connect(":memory:")) as con:
        con.execute("CREATE TABLE events (ticket TEXT, kind TEXT)")
        con.executemany("INSERT INTO events VALUES (?,?)",[(o,k) for t,i,o,k in events()])
        con.commit()
        integrity=con.execute("PRAGMA quick_check").fetchone()[0]
        missing=con.execute("""SELECT COUNT(*) FROM events s WHERE s.kind=?
          AND NOT EXISTS(SELECT 1 FROM events a WHERE a.ticket=s.ticket AND a.kind=?)""",
          ("SENT","ACK")).fetchone()[0]
        return {"sqlite":integrity,"no_ack":missing}

def quotes():
    issues=[]
    for symbol,bid,ask,age in [("ALD",2499,2500,5),("BRK",1020,1010,2300)]:
        if bid>ask: issues.append([symbol,"crossed"])
        if age>1000: issues.append([symbol,"stale"])
    return issues

def close_report():
    pairs=load(LOCAL).values()
    shares=sum(q for q,p in pairs)
    cents=sum(q*p for q,p in pairs)
    return {"shares":shares,"usd":str(Decimal(cents)/100),
            "breaks":len(compare()),"publication":"HOLD" if compare() else "READY"}

TASKS=dict(fix=fix,gaps=gaps,logs=logs,reconcile=reconcile,database=database,
           latency=latency,compare=compare,quotes=quotes,close=close_report,timeline=timeline)

def main():
    ap=argparse.ArgumentParser(description=__doc__)
    ap.add_argument("task",nargs="?",choices=["all",*TASKS],default="all")
    ap.add_argument("--output",type=Path,help="new local JSON file, never overwrites")
    args=ap.parse_args()
    result={k:fn() for k,fn in TASKS.items() if args.task in ("all",k)}
    data=json.dumps(result,indent=2,sort_keys=True)
    if args.output:
        with args.output.open("x",encoding="utf-8") as output:
            output.write(data+"\n")
    else: print(data)

if __name__=="__main__":
    main()
~~~

**Interview follow-up**  Why is one script useful for all ten projects?

The same identities and data make cross-checks reproducible. In deployment isolate permissions and failure boundaries so a reporting issue cannot block critical collection.

### Quick revision

Run each task independently, predict its output and explain which incident it can detect and which evidence is still missing.

### Solved practice

**Run fix and gaps separately. Which number should follow recovery?**

Hint — Trace 40, 42, 41 and repeated 42.

**Solution**  Expected becomes 43 and held becomes empty. The detector retains the observed 41 gap and the replay of 42. It does not send a resend request.

**Run latency and database. Why do the checks agree even though one reports an error condition?**

Hint — Inspect missing response handling.

**Solution**  101 took 4 ms and 102 took 150 ms. Order 103 has no ACK. SQLite integrity is OK and the business query still finds one missing response.

**Run compare, reconcile and close. Can the report be approved?**

Hint — Check the identity exceptions alongside cash.

**Solution**  E2 differs by +100 and E3 by −100. Local value is $24,980 for 1,000 shares but two breaks remain, so the report returns HOLD.

**Run logs, quotes and timeline. Identify the final recorded event and the quality exceptions.**

Hint — Normalize offsets before sorting.

**Solution**  Three sends, two ACKs and one partial appear. The partial for 102 occurs at 14:30:00.260 UTC. BRK is crossed and 2,300 ms old against a 1,000 ms threshold.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)

### Mock interview • The missing acknowledgement

A scheduled reconciliation used a 09:29 snapshot because the 09:30 upload was incomplete. Its status says success. A newer extract has 600 confirmed O17 shares. The downstream report recipient has not confirmed delivery.

#### Scenario • How would you make the rerun both current and safe?

I would withhold a clean status, label the stale artifact and check whether it was delivered. Require the intended business date, cutoff, immutable source revision, completion marker and control totals. Rebuild from validated inputs under a new revision linked to the original run. Check exception rows and balances, stage and atomically publish only after validation. Resolve any prior external receipt by delivery key before resending or issuing a clearly identified correction. Monitor last valid business result independently of process exit.

**Follow-up**  What would your failure-injection test do?

Crash after the receiver records the artifact but before the local completion marker. The next run must discover the existing receipt, verify the same content and avoid duplicate delivery.
