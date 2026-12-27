# TradePrep  /  Production and Application Support

Subject 22  •  10 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [22.01–05  Who owns production?](#ch-22-01)

- [22.06–09  Trading hours, on-call and handover](#ch-22-06)

- [22.10–13  Starting, draining and closing a trading service](#ch-22-10)

- [22.14–16  Batch dependencies and service health](#ch-22-14)

- [22.17–21  First response and impact assessment](#ch-22-17)

- [22.22–25  Tracing an order across four evidence sources](#ch-22-22)

- [22.26–31  Restart decisions, escalation and client communication](#ch-22-26)

- [22.32–36  Access, procedures and an auditable ticket](#ch-22-32)

- [22.37–41  Reducing repeat incidents and planning continuity](#ch-22-37)

- [22.42–45  Production readiness review and support scorecard](#ch-22-42)

---

<a id="ch-22-01"></a>

## 22.01–05  Who owns production?

Production is the environment whose outputs create real obligations. Even a read-only reporting service can influence risk decisions and settlement instructions.

### How should development, QA, UAT and production differ?

**Syllabus**  22.01  Production environment fundamentals · 22.02  Development, QA, UAT and production

Development favors fast iteration with isolated fixtures. Quality assurance (QA) uses repeatable, versioned integration data and negative paths. In user acceptance testing (UAT), business users validate workflows such as cancel and replace across a partial fill. Production uses approved artifacts, controlled access, monitoring and recoverable state.

Keep the artifact and configuration schema consistent across stages. Vary endpoints, credentials and datasets deliberately. A UAT pass with one session says little about a production reconnect storm. Record scale, dependency and permission differences as release risks. Use segregated identities and simulated counterparties to prevent accidental routing.

**Interview follow-up**  Why might an identical executable fail only in production?

Compare configuration resolution, identity grants, traffic mix, time zones, reference data, network policy and dependency versions before rebuilding.

### Where does support responsibility change hands?

**Syllabus**  22.03  L1, L2 and L3 support · 22.04  Application ownership · 22.05  Support responsibilities

A common model gives L1 intake, validation and documented low-risk checks. L2 reconstructs workflows, correlates telemetry and coordinates approved mitigation. L3 investigates code, data-model or infrastructure defects and owns engineering changes. These boundaries vary. Route by authority and expertise, never delay a critical escalation to satisfy a sequence.

The service owner maintains reliability objectives, support coverage, dependencies, recovery plans and lifecycle decisions. During an incident name one coordinator, one technical lead and one business validator. Assign an owner and deadline to every unresolved order even after transferring a ticket.

**Interview follow-up**  Can L2 own an issue that a broker must fix?

Yes. Keep internal coordination, exposure tracking and updates until the broker’s evidence and business validation close the loop.

### Quick revision

Identify the environment, authority to act, decision owner and evidence of a successful outcome.

### Solved practice

**UAT asks support to copy yesterday’s production session configuration. What do you deliver?**

Hint — Separate structure from identity.

**Solution**  Provide the same schema and approved feature settings with test identities, simulated destinations and synthetic records. Verify outbound isolation and document differences affecting sign-off.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-22-06"></a>

## 22.06–09  Trading hours, on-call and handover

An unresolved order does not disappear when a regional desk closes. Design the rota around market obligations and overlapping ownership.

### What changes as the market opens?

**Syllabus**  22.06  Trading hours support · 22.07  Follow-the-sun support · 22.08  On-call responsibilities

Before open, verify rosters, holiday calendars, overnight exceptions, risk files, market data and gateway state. During auctions and continuous trading protect cancel access and limit disruptive diagnostics. At close track residual orders, late fills and downstream cutoffs. Market hours depend on venue, product and daylight-saving rules.

The primary on-call engineer acknowledges pages, checks impact and invokes the response plan. A secondary covers parallel actions, escalation or an unavailable primary. Test paging and access before the shift. If repeated alerts prevent investigation, bring in relief and record the operational burden.

**Interview follow-up**  Is a quiet feed at a local holiday a fault?

Validate the instrument calendar, expected session and independent heartbeat. A closed market can still expect session traffic.

### What makes a follow-the-sun handover complete?

**Syllabus**  22.09  Shift handovers

Use an overlap call and a durable record. Include UTC with business date, impact, affected identifiers, last confirmed facts, active safeguards, pending requests and next stakeholder deadline. Ask the incoming engineer to repeat the risk and next action and explicitly accept ownership. Until then the outgoing shift retains responsibility under the coverage plan.

~~~text
13:45 UTC | Route B paused for new flow. Cancels confirmed.
K8 status unknown. Broker case V32, reply due 13:50.
Incoming owner Lin accepts 13:46. Update desk by 13:55.
Do not resend. Escalate to duty lead if broker misses deadline.
~~~

**Read back the handover**  At shift change one broker is healthy and nine orders on a second broker remain unacknowledged. Transfer the exact scope, last known sequence, decision owner, next update time and cancel route through approved records. Require the incoming owner to state the nine-order exposure and the next evidence check before the outgoing owner leaves.

**Interview follow-up**  What if the next region is offline?

Page the backup through the escalation matrix, keep named coverage and record the failed transfer. Resolve the roster gap after containment.

### Quick revision

Transfer authority, unresolved exposure and a timed next action together.

### Solved practice

**London says “all green” but one US order has an unknown status. Rewrite the handover.**

Hint — Separate service health from order state.

**Solution**  Report restored service, the unresolved ID, route safeguards, owner of the broker check, evidence deadline and next desk update. Require read-back.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-22-10"></a>

## 22.10–13  Starting, draining and closing a trading service

Use explicit gates before accepting orders and again before declaring a business date complete.

### In what order would you start and stop components?

**Syllabus**  22.10  Application startup · 22.11  Application shutdown

Start with clock, identity, configuration and storage. Recover journals and obtain exclusive writer ownership. Validate reference data and risk limits. Start downstream adapters, reconcile session state and enable ingress only after end-to-end checks. Record the run ID and the exact gate that authorized traffic.

For planned shutdown, restrict new orders while preserving approved cancellation and execution intake. Drain or explicitly transfer outstanding work, persist offsets, flush evidence, coordinate logout and release ownership. Stop dependencies last. If drain exceeds its deadline, escalate remaining exposure. Persisted good-till-cancelled orders can survive logout.

**Interview follow-up**  Why avoid starting both gateways to see which works?

They may compete for a session, diverge sequence stores or submit twice. Fence the former owner and verify exclusivity first.

### What do start-of-day and end-of-day prove?

**Syllabus**  22.12  Start-of-day checks · 22.13  End-of-day checks

| Gate | Evidence | Failure decision |
|---|---|---|
| Start of day | Correct venue calendar, prices with as-of times, positions, credit limits, sessions and open orders | Hold the affected universe if inputs are stale |
| Intraday | Accepted orders, timely acks, executions and cancels | Isolate failing routes and investigate uncertain states |
| End of day | Trades, busts, fees, quantities and allocations match agreed cutoffs | Record breaks with owners and defer dependent certification |

End-of-day processing must distinguish live overnight orders from genuinely stale ones. Compare source control totals and record late-arrival rules. The next business date may start while yesterday’s settlement exceptions remain open.

**Interview follow-up**  Does a successful login satisfy start-of-day?

It proves session establishment. Validate permitted symbols, risk state and downstream responses using the authorized readiness method.

### Quick revision

Start from recoverable state, open by evidence and close against business controls.

### Solved practice

**A risk file arrived at 08:55 but contains the previous business date. What do you do?**

Hint — Compare effective date with arrival time.

**Solution**  Hold dependent activity, verify holiday and rollover rules, request a corrected version and validate totals and effective date. Record the decision before opening.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-22-14"></a>

## 22.14–16  Batch dependencies and service health

A green scheduler entry can describe a job that processed the wrong partition successfully.

### How do you make a nightly batch restartable?

**Syllabus**  22.14  Batch processing · 22.15  Dependency validation

Represent dependencies as a directed acyclic graph. Require a completion manifest with date, source, version, row count and totals before consuming a file. Stage validated rows under a run ID, reconcile counts and publish through a single commit or version switch. Keep the previous certified version available.

**Position build**  Completed executions → Validate reference snapshot → Stage signed fills → Match control totals → Publish positions

Checkpoint only durable work. Key writes by business date, source and stable event identity. On restart, distinguish a missing partition from a valid zero-row file and an amended version from a duplicate. A successful retry must also refresh dependent outputs.

**Interview follow-up**  Why is “file exists” insufficient?

A producer may still be writing or may have left yesterday’s file. Validate atomic handoff, completion metadata, integrity and date.

### Which health check should stop traffic?

**Syllabus**  22.16  Service health checks

Separate liveness, readiness and business correctness. Liveness tests local progress. Readiness asks if this instance can safely accept its intended traffic. Business checks compare actual order flow or positions against a control. Keep frequent probes bounded and cheap. Querying every shared dependency from every instance can deepen an outage.

**Interview follow-up**  Should an unavailable reporting database remove an order gateway?

Only if safe order handling requires it. Isolate optional reporting and alarm on the delay while preserving mandatory controls.

### Quick revision

Test data completeness, durable publication and the ability to serve the intended workflow.

### Solved practice

**The job wrote 998 of 1,000 rows and exited zero. Can downstream start?**

Hint — Inspect the manifest, rejects and economic totals.

**Solution**  Hold publication. Locate both rows, reconcile accepted and rejected counts and signed value, then correct or obtain explicit exception treatment and publish a versioned result.

**A job needs 18 minutes to run, seven to validate and five to deliver. The cutoff is 17:00. What is the last theoretical start?**

Hint — Sum serial durations, then allow operational contingency.

**Solution**  The three stages require 30 minutes. Starting at 16:30 leaves zero slack. If a ten-minute retry reserve is required, the decision deadline moves to 16:20.

### Five-stage interview · A green batch has stale business data

Try each question aloud before checking the reasoning. Related practice is in Project 18.

#### 1. The end-of-day job finished with exit code zero. Can the next job start?

Check the expected business date, upstream completion, completeness controls and published version. A successful process can read yesterday’s input or publish an empty partition. The downstream contract should describe acceptable data, not just a process exit.

#### 2. The desk sent 12 files. Eleven landed and one is a duplicate. What is missing?

Only ten distinct expected files are present if the duplicate repeats one of the eleven. Compare the manifest’s identities, date and sizes with the received set. The two missing files may have different economic impact. Establish which accounts and deadlines are exposed.

#### 3. How do you make reruns safe?

Stage by business date and run ID. Validate schema, totals and uniqueness, then promote a single authorized version. Record each outbound acknowledgment under a stable delivery key. A rerun can rebuild a calculation without retransmitting an already accepted instruction.

#### 4. One downstream consumer already used the wrong version. How do you recover?

Freeze further promotion, identify every consumer and external delivery, then agree correction or cancellation with each owner. Publish a linked replacement and compare old and new account totals. Preserve both versions and record which consumers acknowledged the correction.

#### 5. What would you automate before the next close?

An expected-input manifest, freshness checks, gross and net control totals, explicit dependencies and an alert tied to remaining deadline slack. A soft delay may permit isolated reporting. Missing settlement data requires stronger blocking and early escalation.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)

---

<a id="ch-22-17"></a>

## 22.17–21  First response and impact assessment

A desk reports “the system is slow.” Convert the report into an observable boundary, a business risk and an immediate decision.

### How do you reproduce safely?

**Syllabus**  22.17  First-response investigation · 22.18  Issue reproduction

Get a UTC interval, affected action, observed and expected result, client scope and a redacted example. Identify last known good, first bad, recent changes and a comparable healthy path. Review existing telemetry first. Reconstruct the same build, configuration and input shape in an isolated simulator, varying one factor at a time.

Avoid submitting a real duplicate to reproduce a timeout. If the problem appears only at scale, replay representative concurrency, burst shape and dependency latency against synthetic accounts. Record negative findings and differences from production.

**Issue reproduction**  Recreate the smallest failing case in an isolated environment with the same mapping and product metadata. Change one dimension such as account or order type and retain a passing control. If the issue depends on market phase, replay that phase explicitly. Do not submit an extra live order to reproduce an ambiguous execution.

**Interview follow-up**  What if no ticket ID was generated?

Start with session, narrow timestamp, route and sender-side reference. Test whether the request crossed ingress and whether the logging path was healthy.

### How do you prioritize two simultaneous reports?

**Syllabus**  22.19  Impact assessment · 22.20  Prioritization · 22.21  Evidence collection

Estimate affected clients and orders, cash or position exposure, ability to cancel, time to auction or cutoff, workaround safety and rate of deterioration. One inaccessible high-risk cancellation may outrank hundreds of delayed cosmetic updates. Separate confirmed counts from the upper bound still under investigation.

Preserve time window, release identity, alert values, sample IDs, exact query and data freshness before logs rotate. Keep originals restricted and share redacted extracts. Give each investigation a next decision time.

**Prioritization**  A cosmetic issue affecting 300 viewers and a missing cancellation for one large order compete for attention. Assess plausible financial exposure, time to irreversibility, client scope and workaround quality. Protect the uncertain order first when risk warrants it. Delegate the broader communication and reassess when evidence changes.

**Interview follow-up**  What could lower priority without closing the incident?

Independent confirmation that orders and cancels work, the defect affects only a delayed view and an approved alternate view is available.

### Quick revision

Define the failed action and last proven boundary, quantify risk, then choose the least disruptive test.

### Solved practice

**12 of 200 acknowledgements are missing locally. The broker confirms 10. How do you report impact?**

Hint — Separate the client symptom from external uncertainty.

**Solution**  Report 6% missing locally. Two of 200, or 1%, remain externally unconfirmed. Check all ten confirmed statuses and repair local visibility. Hold resubmission for the two unknowns.

### Further reading

- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-22-22"></a>

## 22.22–25  Tracing an order across four evidence sources

An order can traverse the network successfully, commit at the broker and still be absent from a client screen.

### What do logs and database rows establish?

**Syllabus**  22.22  Log investigation · 22.23  Database investigation

Find the ingress ID, internal ID and outbound session mapping. Link receive, validate, persist, enqueue, send and acknowledgement. Identify whether each log is emitted before or after success. Query an authorized read-only view with a bounded key and time window. Verify replica delay, isolation and tenant filters before interpreting an absent row.

~~~sql
SELECT event_seq, state, event_utc
FROM order_events
WHERE desk_id = 'D7' AND order_id = 'O51'
ORDER BY event_seq;
~~~

A “saving” log plus no replica row is consistent with rollback, replica lag or the wrong key. Compare a commit marker and authoritative state. Avoid broad scans on peak trading tables.

**Find the first disagreement**  A client log shows submit, the gateway journal shows transmit, the broker confirms fill and the order screen shows pending. Compare the inbound session, durable execution record and projection checkpoint in that order. If the ledger is correct and the projection is behind, rebuild the view. A fresh order would create new exposure.

**Interview follow-up**  Can increasing timestamps alone order these events?

Clock skew and asynchronous log flushing can invert order. Prefer a scoped event sequence and causal references.

### How do you distinguish network and configuration failures?

**Syllabus**  22.24  Network investigation · 22.25  Configuration investigation

Compare DNS target, connection establishment, TLS identity, session logon and application replies from the affected path. A working TCP connection does not prove route entitlement. Compare effective endpoint, feature flag, certificate version, session IDs and loaded configuration fingerprint against a healthy instance without exposing secrets.

If one node fails after reload, inspect precedence of environment overrides and mounted files. A changed file does not guarantee process reload. Confirm the active value with safe diagnostics before requesting a controlled correction.

**Interview follow-up**  What if the same endpoint works from your laptop?

Recheck from the service network and identity. Source policy, name resolution and routing may differ.

### Quick revision

Correlate log intent with durable database state and effective runtime configuration.

### Solved practice

**Node A connects, node B receives a session rejection after TLS. What moved down the list?**

Hint — Locate the highest successful layer.

**Solution**  A total network outage is less likely. Compare rejection text, active session identity, permission profile and duplicate logons. Confirm destination identity and partner records before changing networking.

### Further reading

- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-22-26"></a>

## 22.26–31  Restart decisions, escalation and client communication

Restoring a process is useful only when its recovered state is safe for the desk.

### What must be known before a restart?

**Syllabus**  22.26  Application restart considerations · 22.27  Temporary workarounds · 22.28  Permanent resolutions

Determine whether the failure is local, whether a dependency will immediately recreate it, and what transient evidence will be lost. Capture safe diagnostics, in-flight IDs, unflushed journal state, writer ownership, session sequences and available failover capacity. Agree authority, attempt limit, stop criteria and a business validator.

A workaround such as disabling a nonessential calculation buys time. Record its side effects, owner, expiry and removal test. A permanent resolution addresses the causal mechanism and includes a regression test, deployment and measured recurrence check. Repeated restarts can mask leaks and create replay risk.

**Interview follow-up**  When is a restart a poor first action?

When an external dependency is failing, ownership is ambiguous, live order state is unknown or critical evidence has not been preserved.

### How do you communicate uncertainty to a client and a vendor?

**Syllabus**  22.29  Escalation · 22.30  Client communication · 22.31  Vendor coordination

Escalate by severity and the time remaining to a decision. Send engineering the evidence and exact question. Send a vendor the agreed session identifiers, UTC interval, sanitized messages, observations from each side and a response deadline through an approved channel. Keep the internal incident owner accountable.

> 09:42 UTC. New orders on Route B are paused. Three earlier orders await broker confirmation. Please use the desk’s approved cancellation channel and avoid resubmission. We will update you by 09:50 UTC.

State what is known, what users should do and when they will hear again. Avoid speculative causes, other clients’ information and unverified recovery times.

**Interview follow-up**  The vendor says “fixed.” What closes the loop?

Check fresh responses, reconcile all affected orders, confirm user-visible recovery and monitor for recurrence.

### Quick revision

Authorize recovery against explicit state checks and separate a time-limited workaround from a verified fix.

### Solved practice

**Restart succeeds but the pending queue shrinks by 40 with only 34 broker responses. What is next?**

Hint — Do not equate removal from a queue with completion.

**Solution**  Trace six residual IDs through cancellation, expiry, transfer, retry and external status. Keep them under explicit ownership and defer full recovery until accounted for.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-22-32"></a>

## 22.32–36  Access, procedures and an auditable ticket

A second operator should be able to reconstruct why a decision was made without needing the original responder’s personal notes.

### How do access controls and procedures fit together?

**Syllabus**  22.32  Production access controls · 22.33  Runbooks · 22.34  Standard operating procedures

Use named identities, least privilege, read-only defaults and time-bounded elevation. Emergency access needs logged justification, appropriate oversight, automatic expiry and retrospective review. Record identity and action while keeping secrets out of incident channels.

A standard operating procedure describes the policy, roles, approval path and control evidence for a repeated operation. A runbook turns it into environment-specific checks, expected results, failure branches, backout and escalation. Test it on a disposable environment and assign a review date.

**A controlled diagnostic**  Record the ticket, environment, approved query, read-only role, bounded time range and expected row count. If an investigation expands from one account to a full trading day, reassess permissions and resource impact. Store restricted results under the retention policy and put a sanitized finding in the ticket.

**Interview follow-up**  What if an instruction refers to a retired cluster?

Stop before making a change. Confirm the target in inventory with its owner, use a verified procedure and correct the obsolete reference.

### What belongs in the ticket versus the knowledge base?

**Syllabus**  22.35  Knowledge base management · 22.36  Ticket documentation

The ticket records this event’s timeline, scope, evidence links, queries, approvals, interventions, results, stakeholder updates and residual owners. Separate observations from hypotheses. A knowledge article extracts the reusable signature, affected versions, diagnostic decision tree, validated workaround, expiry conditions and permanent fix.

If a workaround applies only before a schema migration, put that precondition at the top. Link articles to release history and track unsuccessful uses as feedback.

**Interview follow-up**  Why retain failed diagnostic steps?

They prevent repeated disruption, preserve context for the next shift and expose assumptions that need a better test.

### Quick revision

Define who may act, how they act and what evidence shows the action worked.

### Solved practice

**An operator writes “restarted, OK.” Replace it with a usable record.**

Hint — Include authority, target, evidence and outcome.

**Solution**  Record the UTC time, approval reference, drained instance and build, pre-restart symptoms, runbook version, action result, restored checks, outstanding IDs, validation owner and monitoring deadline.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-22-37"></a>

## 22.37–41  Reducing repeat incidents and planning continuity

A weekly queue alert may indicate capacity pressure, a bad retry policy or an alert that fires during expected catch-up. Measure before automating.

### What work should support automate first?

**Syllabus**  22.37  Automation opportunities · 22.38  Recurring issue reduction

Rank recurring tasks by frequency, minutes consumed, error consequences and rule clarity. Start with read-only evidence collection and consistency checks. Add validation, limits, dry runs, structured results and a human decision for ambiguous state. Compare false positives, time saved and escaped cases after rollout.

Group tickets by mechanism and affected version. A single noisy symptom may conceal multiple causes. Assign the dominant cause to an owner and verify recurrence per unit of traffic after the fix.

**Automation opportunities**  Measure how often a check repeats, the time spent and the cost of a wrong decision. Automate an evidence-only report before enabling automatic recovery. Compare its decisions with a human-reviewed sample, including stale inputs and unknown states. Give every automated action an owner, a limit and an observable stop condition.

**Interview follow-up**  Why avoid automating all recovery?

Restart loops and repeated order replay can multiply exposure. A script needs an unambiguous safety condition and a bounded stop.

### How do you size for a failure during a peak?

**Syllabus**  22.39  Capacity planning · 22.40  Operational risk · 22.41  Business continuity

Use burst arrival rates and sustainable throughput at the required tail latency. Include replay and failover workload. At 900 requests/s per worker and 2,400 peak requests/s, three surviving workers are required. With one lost, provision at least four under the stated assumptions. Verify shared database, broker quotas and network headroom separately.

Operational risk includes failed processes, human actions, supplier outages and corrupted state. For business continuity define essential functions, recovery time objective (RTO), allowable data loss in time (RPO), alternate communications and authority to operate in degraded mode. Exercise failover and return, including fencing and reconciliation. Backups alone cannot operate the desk.

**Interview follow-up**  Does an RPO of five minutes permit ignoring recent trades?

No. It describes a recovery target. Reconstruct missing obligations from independent sources and hold affected activity until reconciled.

### Quick revision

Prioritize repeatable, measurable work and verify continuity under the failure conditions that matter.

### Solved practice

**Each survivor handles 900/s. With one of four lost and replay adding 500/s to 2,400/s, what happens?**

Hint — Calculate the net backlog rate.

**Solution**  Demand is 2,900/s against 2,700/s capacity. Backlog rises by 200/s or 12,000 per minute. Bound replay if permitted or add tested capacity while preserving urgent traffic.

### Further reading

- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-22-42"></a>

## 22.42–45  Production readiness review and support scorecard

Use a readiness review to expose risk before launching a new route. Rehearse how the support team will detect failure and recover.

### Which release evidence would you request?

**Syllabus**  22.42  Audit requirements · 22.43  Production readiness reviews

Trace approved requirement to tested build, configuration version, named approvers, deployment identity and timestamped validation. Keep access and retention under the applicable policy. Verify how evidence can be retrieved without exposing sensitive payloads.

Require a supported service owner, dependency map, on-call cover, expected peak, failure tests, alerts with runbooks, backup restoration, reconciliation and rollback rehearsal. Classify outstanding items by impact. Missing order recovery is a launch blocker in this example. A minor dashboard label can have an owner and deadline.

**Interview follow-up**  Who should accept residual risk?

The accountable authority under the organization’s policy, with explicit scope, compensating controls and expiry. Record dissent and unresolved dependencies.

### How would you evaluate support across two trading incidents?

**Syllabus**  22.44  Support metrics · 22.45  Trading application support case studies

Track detection and restoration distributions, client impact minutes, recurrence, reopen rate, escalation latency and overdue corrective actions. Segment by severity and session. A lower average closure time can hide a long high-impact tail.

At open, reject rates rise on one route after a reference update. Split rejects by code, compare instrument versions and pause unsafe names. Verify corrected mappings and outstanding submissions. At close, a report is late while fills reconcile. Preserve the cutoff snapshot, notify downstream users, rerun the affected partition idempotently and compare totals before publication.

**Interview follow-up**  Why avoid measuring only tickets closed?

Duplicate tickets, premature closure and different severities distort the count. Include business recovery and recurrence.

### Quick revision

Launch only with clear ownership, recoverable state, observable controls and evidence of business acceptance.

### Solved practice

**Nine incidents took 2 minutes each and one took 102. What does the average hide?**

Hint — Compute the mean and examine the longest incident.

**Solution**  The mean is 12 minutes and median 2. The longest accounts for 85% of total elapsed incident minutes. Examine its severity, user impact and response separately.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

### Mock interview • The opening release

At 13:30:25 the route has 24 unresolved cancellations. Stable version A still serves other routes. A colleague wants to restart all remaining B instances and resubmit the cancels.

#### Scenario • What instructions do you give the shift?

Hold new affected submissions under the runbook. Preserve a verified cancellation path and ask the desk and broker to establish external order status using the original references. Assign a named owner to the 24 cases. Avoid broad restarts or fresh cancel identities until journal durability, writer ownership, partner state and fallback capacity are understood. Announce the confirmed scope and next update time. Start an explicit handover record now.

**Follow-up**  What changes if one request remains unknown after the service recovers?

Keep that exposure tracked with an owner and escalation deadline. Service recovery does not determine the last order’s status. Obtain independent evidence before releasing the associated risk reservation.
