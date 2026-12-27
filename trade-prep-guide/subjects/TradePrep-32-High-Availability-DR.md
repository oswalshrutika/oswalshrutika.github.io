# TradePrep  /  High Availability and Disaster Recovery

Subject 32  •  8 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [32.01–06  Measuring availability and finding shared failure points](#ch-32-01)

- [32.07–11  Active sites and standby temperature](#ch-32-07)

- [32.12–16  Failure detection, traffic transfer and failback](#ch-32-12)

- [32.17–20  Leader election, quorum and fencing](#ch-32-17)

- [32.21–26  Replication lag and recovery objectives](#ch-32-21)

- [32.27–33  Backups, continuity planning and drills](#ch-32-27)

- [32.34–37  Restoring an order journal and a FIX session](#ch-32-34)

- [32.38–42  Simulation · Recover a trading day across sites](#ch-32-38)

---

<a id="ch-32-01"></a>

## 32.01–06  Measuring availability and finding shared failure points

A dealer can log in yet be unable to cancel. Define the outcome, eligible population and observation period before discussing uptime.

### How do availability, reliability and resilience differ?

**Syllabus**  32.01  Availability · 32.02  Reliability · 32.03  Resilience

Availability measures usable service over a defined window, by eligible time or requests. Reliability asks whether required operation continues without failure over a specified interval under stated conditions. Resilience includes absorbing disruption, degrading safely, recovering and adapting. Frequent brief interruptions can leave high aggregate availability but poor uninterrupted auction coverage.

For a time-based 99.95% objective over 30 continuous days, the allowance is 43,200 × 0.0005 = 21.6 minutes. A request-based target has a different denominator. For trading, also measure access to cancels, age of unresolved orders and recovery of positions.

**The denominator can change the decision.** A seven-minute fault consumes roughly a third of that 21.6-minute budget. If those minutes cover an auction and 18,000 of 600,000 eligible requests fail, request success is only 97%. Report both measures with their windows. Define whether a syntactically successful response delivered after the business deadline counts as a failure. Keep client errors, system errors and planned exclusions visible so an improving denominator cannot conceal deterioration.

**Interview follow-up**  Why might availability improve while reliability gets worse?

More interruptions with much faster repairs can reduce total downtime while increasing the chance of at least one interruption per session.

### Does adding a second server provide fault tolerance?

**Syllabus**  32.04  Redundancy · 32.05  Fault tolerance · 32.06  Single points of failure

Redundancy supplies spare components. Fault tolerance means a defined fault can occur while the required function continues. Trace every mandatory dependency including power, name resolution, keys, configuration, queues, operator permissions and counterparties. Two routers sharing a single sequence store can both lose service.

For two independent serial components with availability 0.999 each, joint availability is 0.998001. For independent interchangeable parallel components with perfect switchover, availability is 1 − 0.001². Shared failures and transition time invalidate that optimistic estimate.

**Interview follow-up**  How do you prove a suspected single point of failure?

Remove it in a controlled rehearsal. Measure whether business completions continue, whether failover has capacity and whether the old component can return without duplicating effects.

### Quick revision

Describe the failure the design tolerates and the outcome that must survive it.

### Solved practice

**An eight-hour desk has four one-minute outages. Compute observed availability and name a limitation.**

Hint — Use actual scheduled minutes.

**Solution**  476 ÷ 480 = 99.167% approximately. The fraction alone cannot show whether the outages blocked an opening auction or only a low-volume interval.

### Further reading

- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

<a id="ch-32-07"></a>

## 32.07–11  Active sites and standby temperature

Activity describes who serves traffic. Standby temperature describes how much recovery work remains before a secondary can serve.

### How do you choose active-active or active-passive?

**Syllabus**  32.07  Active-active architecture · 32.08  Active-passive architecture

Active-active sites serve live traffic concurrently. Partition ownership by account or route or use an appropriate coordination protocol. Budget for duplicate delivery, conflicting updates, dependency loss and capacity when one site disappears. A stateless API can be active-active while each broker session remains single-writer.

Active-passive keeps one primary and a secondary prepared to take over. It simplifies ordinary ownership but leaves promotion, configuration drift and unused capacity to test. Prevent both systems from considering themselves authoritative during a partial outage.

**Draw ownership at the smallest safe boundary.** Sites A and B may both serve reads, while A alone owns orders for broker X and B owns broker Y. This is active-active at the platform level and single-writer at the session level. A site failure now creates two obligations at the survivor. It must absorb additional work and prove exclusive control of the transferred sessions. Test one partner refusing the standby address. The correct outcome may be a restricted service on that route while independent routes stay open.

**Interview follow-up**  What makes a traffic split unsafe?

Two sites may independently reserve the same credit or issue overlapping child orders. A load balancer cannot enforce the business invariant.

### What makes a standby hot, warm or cold?

**Syllabus**  32.09  Hot standby · 32.10  Warm standby · 32.11  Cold standby

| Pattern | Existing state | Work on activation |
|---|---|---|
| Hot | Running at or near serving capacity with current state | Fence, promote, verify and switch |
| Warm | Core stack running at reduced capacity | Scale, catch up, verify dependencies and switch |
| Cold | Infrastructure definitions, backups and prerequisites | Provision, restore, configure, replay and validate |

Terminology varies across firms. Ask what is actually provisioned, how current its data is and how long the last drill took. A hot standby can share logical corruption. A cold site may incur lengthy partner enablement.

**Interview follow-up**  Can a warm standby beat a poorly tested hot one?

Yes. Automated scaling and proven recovery can outperform an apparently ready site with expired credentials or missing routes.

### Quick revision

State the live traffic model and the measured activation work separately.

### Solved practice

**The primary handles 6,000 events/s. Standby serves 2,000/s for three minutes before scaling to 8,000/s. Estimate recovery.**

Hint — Assume continuous arrivals and no drops.

**Solution**  Backlog grows by 4,000 × 180 = 720,000. At 2,000/s surplus it takes another 360 seconds to drain. Total catch-up is nine minutes before validation.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

<a id="ch-32-12"></a>

## 32.12–16  Failure detection, traffic transfer and failback

A heartbeat shows that some component could send a signal. It does not establish that a client transaction can complete.

### What makes a health check safe for routing?

**Syllabus**  32.12  Load balancing · 32.13  Health checks · 32.14  Heartbeats

Combine process progress, readiness for the assigned role and an independent business-path check. A load balancer removes unhealthy targets from new selection after its configured thresholds. Existing connections can remain. Heartbeats need an expected cadence, allowed jitter and independent evidence during network congestion.

At five-second intervals with three consecutive misses, detection typically takes roughly ten to fifteen seconds plus response timeouts. Shortening the interval can increase false positives during maintenance or stalls. Avoid simultaneous restarts when all instances share a failed dependency.

**Detection time.** A probe runs every five seconds, times out after two and declares failure after three consecutive timeouts. With fixed start times and a fault just after a successful probe, attempts start at roughly 5, 10 and 15 seconds. Failure is declared near second 17. A fault just before a probe gives a decision near second 12. Add the actual propagation and connection-draining time. A scheduler that waits five seconds after each completion gives a different bound. State this assumption before quoting a failover time.

**Interview follow-up**  Why might the sender see a heartbeat and the peer see nothing?

The sender may log before delivery. Check the two directions, transport state and peer timestamps before concluding the partner is healthy.

### How do failover and failback differ?

**Syllabus**  32.15  Failover · 32.16  Failback

During failover confirm impact and authority, restrict unsafe ingress, fence the old writer, verify secondary state, promote, redirect, reconcile and expand. Where state is uncertain, keep orders under control and use sanctioned cancellation channels.

**Return path**  Keep recovered site authoritative → Rebuild old primary from current truth → Catch up → Verify equality → Transfer ownership once → Watch both sites

Failback is a separate change. Writes accepted at the recovery site must be preserved. DNS caching and persistent sessions may keep clients on old endpoints. Validate actual serving identity and do not force a return just because the original site is reachable.

**Interview follow-up**  What if the original host rejoins with a newer local timestamp?

Timestamps alone cannot resolve conflicting histories. Isolate the copy and compare durable generations, committed records and external obligations.

### Quick revision

Detect failure through multiple signals and treat each transfer of ownership as a controlled change.

### Solved practice

**The old site is reachable with 200 fewer events than the active recovery site. Can it resume writes?**

Hint — Trace state created during recovery.

**Solution**  No. Keep it fenced, rebuild or replicate through a verified watermark, reconcile both populations and schedule a separate controlled transfer.

### Further reading

- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Kubernetes — Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-32-17"></a>

## 32.17–20  Leader election, quorum and fencing

A network partition can make a healthy peer look dead. An exclusive writer must remain exclusive even if the old process resumes.

### Why does a majority quorum matter?

**Syllabus**  32.17  Leader election · 32.18  Quorum

A consensus system such as Raft uses elections in numbered terms and a replicated log. A candidate needs votes from a majority under a stable voting configuration and must satisfy log eligibility rules. Majorities intersect. Combined with the voting, log and commit rules this protects committed history across leadership changes.

For N voters, majority is floor(N/2) + 1. Five need three, tolerating two unavailable voters for progress under suitable network conditions. Four also need three, tolerating only one. A minority may still be running but cannot safely commit through the ordinary majority protocol.

**Interview follow-up**  Does quorum guarantee uninterrupted availability?

No. Elections, latency, lack of a connected majority or an unavailable dependency may still prevent useful work.

### How do you prevent split brain outside the consensus store?

**Syllabus**  32.19  Split-brain scenarios · 32.20  Fencing

Split brain occurs when competing owners act on the same logical resource. A paused worker may resume after its lease expired. Issue increasing ownership generations and require the protected resource to reject earlier generations once the new one is registered. A local check immediately before sending can race with transfer.

Where a venue cannot enforce generations, isolate the former path through a verified control point and confirm session ownership externally. Prefer a controlled pause to two active writers.

**Trace the race.** Writer A receives ownership token 41 and pauses. Its lease expires. A majority elects B with token 42. Once the protected resource recognizes 42 it rejects any later write carrying 41, even if A resumes believing it still owns the lease. A check by A immediately before a pause would leave a race. Enforcement must occur where the effect is accepted. If the external broker cannot enforce tokens, the transfer plan must independently block the old outbound path and confirm that it cannot reconnect.

**Fencing**  A former leader can pause, lose its lease and resume with an open connection. Give a new owner a higher epoch. The resource accepting the write must reject stale epochs atomically. A token checked only by the old process cannot protect against a paused writer. For external sessions, arrange a gate the peer or gateway enforces.

**Interview follow-up**  Can a successful election alone stop an old TCP connection?

No. Consensus protects its own state. The downstream resource or an enforcing intermediary must prevent stale effects.

### Quick revision

Majority protects coordinated decisions. Fencing protects the external effect.

### Solved practice

**Five voters split 2–3. The old leader is in the pair and still reaches a broker. What is unsafe?**

Hint — Separate permission to commit from ability to send.

**Solution**  The majority may elect, but the pair may retain external connectivity. Fence that outbound path and reconcile outstanding messages before activating a new session owner.

### Further reading

- [Ongaro and Ousterhout — Raft consensus](https://raft.github.io/raft.pdf)
- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)

---

<a id="ch-32-21"></a>

## 32.21–26  Replication lag and recovery objectives

A replica can be connected, receiving bytes and still unable to serve the state that matters.

### Which replication checkpoint are you comparing?

**Syllabus**  32.21  Database replication · 32.22  Synchronous replication · 32.23  Asynchronous replication · 32.24  Replication lag

Replication copies changes from an authoritative log to another store. Distinguish generated, sent, received, durably flushed and applied positions. Synchronous acknowledgement waits for a configured replica condition, which may mean receipt, durability or application. Stronger requirements can increase write latency and reduce availability during partitions.

Asynchronous acknowledgement can precede remote durability. A failed primary can leave acknowledged transactions missing on promotion. Measure lag by position and transaction age, not a single time counter. Quiet periods and stopped replication can both produce misleading dashboards.

**Interview follow-up**  A replica received all bytes. Can it answer a time-critical balance query?

Check application or visibility position and the requested transaction watermark. Receipt alone may precede query visibility.

### How do RPO and RTO translate into tests?

**Syllabus**  32.25  Recovery Point Objective · 32.26  Recovery Time Objective

A recovery point objective bounds the target age of recoverable data at disruption. A recovery time objective bounds the target interruption to the defined recovery milestone. Define when the clock starts and whether service includes reconciliation and user validation. Actual observed results must be measured separately.

At 10:00 failure, a consistent 09:57 restore point has a three-minute gap before replay. Service at 10:08 and final order validation at 10:14 imply eight or fourteen minutes depending on the agreed scope. Even inside RPO, missing trades require independent reconstruction.

| UTC | Observed milestone | What can be claimed |
|---|---|---|
| 09:59:50 | Last recovered durable commit currently visible | Ten seconds of possible exposure at the 10:00 failure |
| 10:04 | Replica admits database reads | Data access restored, order service still restricted |
| 10:07 | Independent replay closes the missing range | Revisit the provisional loss estimate using event-level evidence |
| 10:11 | Business owner verifies the agreed order and cancel functions | Eleven-minute business recovery if those functions define the target |

Do not equate a ten-second interval with ten lost trades. Count actual affected writes and check which acknowledged effects were recovered.

**Interview follow-up**  Does zero target data loss follow from synchronous replication?

Only under defined commit guarantees and fault assumptions. Logical corruption, unreplicated external effects and clients with unknown outcomes still require controls.

### Quick revision

Specify which write boundary survives and which business milestone stops the recovery clock.

### Solved practice

**Peak input is 400/s and the replica is 15 seconds behind. Is data loss exactly 6,000?**

Hint — Lag is an exposure estimate.

**Solution**  At constant peak about 6,000 events may be un-applied. Some can already be durable or replayable. Compare source and target positions and independent confirmations before quantifying actual loss.

**Detection takes 3 minutes, fencing 4, restoration 6 and verification 5, all sequential. Evaluate a 15-minute objective.**

Hint — Specify whether verification is part of restoration.

**Solution**  Technical restoration occurs after 13 minutes. Verified service takes 18. If the agreed objective requires verification, the drill misses by three minutes. Define the acceptance milestone before testing.

### Five-stage interview · A standby is behind at the failover decision

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. The recovery objective permits 30 seconds of data loss and 15 minutes of downtime. Which clock decides promotion?

RPO limits the acceptable data gap and RTO limits restoration time. Neither grants permission to duplicate a live order. Establish the last durable replicated event, owner fencing and uncertain external effects before opening flow.

#### 2. The primary acknowledged sequence 10,050 and standby is through 10,020. Is the RPO met?

Thirty records are uncertain. Records are not seconds. Compare commit times on the same stream, verify clock bounds and distinguish received, durable and applied positions. A lag of 30 events might represent milliseconds or minutes.

#### 3. What if the 30 records contain five outbound orders?

Classify each request by stable ID, local commit, send evidence, session sequence and venue response. Recover missing reports from authoritative counterparties where available. Keep unknown orders potentially live and reserve their exposure. Do not replay the entire tail blindly.

#### 4. The former primary becomes reachable halfway through recovery. What changes?

Keep it fenced. Preserve its journal for comparison with the promoted epoch. Merge validated missing effects through controlled reconciliation. Rebuild the old site from an agreed state before testing failback. Never allow both writers to own the same session.

#### 5. Which metric proves the drill succeeded?

Record impact, detection, fencing, service, reconciliation and backlog-clear times. Show observed data loss and exceptions against requirements. A service back in eight minutes with five unresolved orders may meet a narrow uptime target while failing business recovery.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [AWS — RDS Multi-AZ options](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)

---

<a id="ch-32-27"></a>

## 32.27–33  Backups, continuity planning and drills

A successful backup job proves that a job ran. A recovery exercise must prove that an authorized team can restore a usable service under adverse conditions.

### How do backup choices affect restoration?

**Syllabus**  32.27  Backup types · 32.28  Restore testing

A full backup is a baseline. Incrementals usually contain changes since the previous backup in the chain. Differentials contain changes since the last full. Point-in-time recovery typically combines a consistent base with retained change logs. Storage snapshots need coordinated consistency across related volumes. Store independent protected copies and preserve access to required keys.

Restore in isolation. Check integrity, schema, log continuity, account balances and sample order histories. Time retrieval, provisioning, replay and validation. Test a missing incremental and an unavailable credential to expose hidden dependencies.

**Restore-chain exercise.** Start with a Sunday full backup, daily incrementals and continuous transaction logs. To recover Thursday at 11:42 from Wednesday night’s base state, restore Sunday, apply every required incremental through Wednesday in order, then apply the relevant logs up to the chosen consistent boundary. A broken Tuesday incremental can invalidate later dependent increments. A Wednesday differential based on Sunday would offer a different chain. In a drill, verify that the copies, restore credentials and recovery instructions remain available if the primary site is inaccessible.

**Interview follow-up**  Why keep historical copies beside replication?

A mistaken update or deletion can replicate quickly. Historical recovery requires a clean point preceding that error.

### What belongs in business continuity versus DR?

**Syllabus**  32.29  Business continuity planning · 32.30  Disaster recovery planning · 32.31  Secondary data centers

Business continuity identifies essential functions, alternative communications, staffing, manual limits and decisions while technology is impaired. Disaster recovery defines technical restoration, sequence, dependencies and ownership. A secondary data center needs independent power, paths, identity, time, data, licenses, partner permissions and operator access.

**Interview follow-up**  Can an alternative dealing channel replace DR?

It may preserve a constrained function. Track instructions with dual control and reconcile them when the electronic path returns.

### How do you rehearse a realistic dependency failure?

**Syllabus**  32.32  DR drills · 32.33  Dependency mapping

Map prerequisites from service outcome back through DNS, authorization, configuration, state, broker connectivity and support contacts. Mark owners, concurrency constraints and fallback paths. Start with a tabletop, then an isolated restore, then an approved controlled transfer. Include abort criteria, observation, evidence, failback and corrective actions.

**Interview follow-up**  How do you prioritize dependencies?

Compute the longest required chain and identify shared bottlenecks. Parallel work helps only where dependencies and resources allow it.

### Quick revision

Test restoration, manual continuity and the dependency graph under the same assumptions.

### Solved practice

**Identity takes 4 minutes and storage 7 in parallel. Database replay then takes 5 and validation 3. Earliest completion?**

Hint — Assume both initial steps are prerequisites.

**Solution**  max(4,7) + 5 + 3 = 15 minutes. A 12-minute target requires reducing the critical path or changing the recovery design.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-32-34"></a>

## 32.34–37  Restoring an order journal and a FIX session

Rebuilding the ledger and resynchronizing the wire are related but distinct recovery activities.

### How do you recover without applying a fill twice?

**Syllabus**  32.34  State recovery · 32.35  Message replay · 32.36  Duplicate prevention

Load a trusted snapshot with its exact source checkpoint. Reprocess a contiguous sequence after that checkpoint. Use an atomic inbox and business posting keyed by the agreed execution identity. Identical redelivery returns the prior result. Conflicting payloads and explicit corrections require different handling.

**Practice file**  recovery.py

~~~python
"""Reconcile a fictional recovery. No network calls or live sessions."""
def recover(snapshot, first, reports, broker):
    cursor, seen = first, dict(snapshot)
    for seq, ident, qty in reports:
        if seq != cursor:
            return "HOLD", f"expected {cursor}, got {seq}"
        cursor += 1
        if ident in seen and seen[ident] != qty:
            return "HOLD", f"conflict {ident}"
        seen[ident] = qty
    if seen != broker:
        return "HOLD", "event populations or values disagree"
    return "MATCH", {"next": cursor, "filled": sum(seen.values())}

snapshot = {"E1": 30}
broker = {"E1": 30, "E2": 20}
reports = [(81, "E1", 30), (82, "E2", 20)]
print(recover(snapshot, 81, reports, broker))
print(recover(snapshot, 81, reports[1:], broker))
print(recover(snapshot, 81, [(81, "E1", 40)], broker))
assert recover(snapshot, 81, reports, broker) == ("MATCH", {"next": 83, "filled": 50})
assert recover(snapshot, 81, reports[1:], broker)[0] == "HOLD"
assert recover(snapshot, 81, [(81, "E1", 40)], broker)[0] == "HOLD"
assert recover(snapshot, 81, [], broker)[0] == "HOLD"
~~~

The fixture uses one fictional session and only incremental executions. The input cursor covers every supplied event in this simplified journal. Real FIX streams also contain administrative messages and authorized gap fills. A MATCH here establishes event equality only, never authority to transmit.

**Interview follow-up**  Why compare identities as well as net quantity?

An extra 20 and a missing 20 can cancel numerically while preserving two wrong allocations.

### How do you move a FIX session between sites?

**Syllabus**  32.37  FIX session failover

Record sender and target IDs, session calendar, inbound next expected sequence, outbound next sequence, durable queues and last confirmed business events. Fence the old connection and ensure the standby uses the correct session store. Establish logon according to the agreement. Resolve gaps by the negotiated resend process, preserving replay semantics.

Do not reset sequences simply to obtain a green logon. Confirm whether application messages or only administrative positions were skipped. Compare venue status and drop copy separately before opening traffic.

| Recovered fact | Unsafe inference | Required reconciliation |
|---|---|---|
| Inbound expected 81, first received 83 | Sequences 81 and 82 were both fills | Obtain the session history and identify the message types |
| Peer expects outbound 125, local next is 123 | Set both to 125 and continue | Trace the two outbound positions and recover their business identities |
| An execution repeats with a replay indicator | Discard every repeated message | Check whether its economic effect previously committed |

Keep the session cursor and the business ledger as separate checkpoints. A valid replay may supply a previously missing effect.

**Interview follow-up**  If the peer requests an already transmitted order, do you create a fresh client ID?

No. Follow the agreed session replay semantics. A new business order can create additional exposure. Resolve uncertain economic state with the counterparty.

### Quick revision

Restore source checkpoints, apply each business effect once and establish one authorized session owner.

### Solved practice

**The checkpoint expects 81 but the first event is 82. Should the fixture accept it because its trade ID is new?**

Hint — A missing predecessor may contain a different effect.

**Solution**  The result must be HOLD. Recover or account for 81 before advancing. After both records, the known repeat E1 is ignored, E2 adds 20 and the position totals 50.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Ongaro and Ousterhout — Raft consensus](https://raft.github.io/raft.pdf)

---

<a id="ch-32-38"></a>

## 32.38–42  Simulation · Recover a trading day across sites

The primary site becomes inaccessible at 13:30 UTC. A standby has the correct reference snapshot but is missing two minutes of journal activity. The desk has an auction deadline at 13:45.

### What sources establish the correct trading state?

**Syllabus**  32.38  Trading day recovery · 32.39  Order and execution reconciliation

Freeze unsafe new flow and preserve an approved cancellation path. Inventory open parents and children, pending cancels and replaces, overnight orders and fills around the gap. Verify venue calendar, price feeds, instrument versions, limits and the latest risk snapshot. Obtain independent broker order status and execution history.

For 1,000 requested, 300 filled before disruption, 150 filled during it and a confirmed cancellation of the remainder, cumulative fills are 450. Cancelled quantity is 550 and working quantity is zero. Validate the signed position, average price, fees and downstream allocations.

**Interview follow-up**  Why can a filled parent still hide a problem?

One child may remain live after an over-allocation. Compare all child statuses and external exposure before relying on the parent display.

### What evidence supports a recovery announcement?

**Syllabus**  32.40  Recovery validation · 32.41  Recovery communication

Verify a single writer, contiguous session state, reconciled positions, responsive order and cancel paths, current prices and sustainable queue drain. Assign owners to remaining exceptions. Use a time-stamped scope and avoid claiming recovery beyond the cohort tested.

> 13:38 UTC. We have confirmed the status of 18 of 20 affected orders. Two remain under broker review. New flow on this route remains held. Please use the approved desk channel for cancellations. Next update by 13:42 UTC.

**Interview follow-up**  Who authorizes reopening?

The accountable service and business decision-makers under the recovery plan, with evidence from the technical and reconciliation owners.

### A site fails at 13:30 UTC with 20 orders in doubt and a 15-minute recovery target. How would you run the recovery drill?

**Syllabus**  32.42  Complete trading platform DR simulation

| UTC | Decision or evidence | Stop condition |
|---|---|---|
| 13:30 | Declare incident, contain and assign roles | No verified cancellation path |
| 13:32 | Fence primary and verify standby data point | Competing writer or unknown epoch |
| 13:35 | Promote in isolation and recover sessions | Unexplained gap or stale limits |
| 13:38 | Compare 20 orders and all executions | Two unresolved orders remain |
| 13:41 | Resolve both, validate authorized limited traffic | Inconsistent positions or new delay |
| 13:43 | Business sign-off for controlled flow | Insufficient capacity or auction risk |

With a 15-minute business recovery target, 13 minutes leaves two minutes of margin. Record actual milestones, hold unsafe orders independently, monitor through the auction and rehearse failback later.

**Complication for the interviewer.** At 13:41 one order is reported as cancelled locally but working at the broker. The other has an independently confirmed fill missing from the position view. Treat the first as potentially live and assign the desk to confirm or cancel it through the approved route. For the second, establish whether the ledger or only the projection is missing the fill before replay. Revisit the 13:43 decision using both outcomes. A restored connection cannot compensate for unresolved market exposure.

**Interview follow-up**  At 13:44 UTC, two orders remain unresolved. Is it safe to reopen?

Maintain restrictions on exposed work, escalate the deadline to the desk and broker and use authorized continuity procedures. Do not invent a terminal state.

### Quick revision

Time recovery through validated business service and preserve responsibility for every unknown order.

### Solved practice

**The 13:28 snapshot misses two minutes but complete logs replay through 13:30. What is the final RPO result?**

Hint — Distinguish initial restore point from final recoverability.

**Solution**  The initial gap was two minutes. If complete validated evidence recovers every committed event through failure, observed loss for that scope is zero. Measure external orders and other stores separately.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
