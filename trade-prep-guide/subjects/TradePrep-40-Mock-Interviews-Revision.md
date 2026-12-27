# TradePrep  /  Mock Interviews and Revision

Subject 40  •  9 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [Full interview • Twelve rounds](#full-interview)

- [40.01–04  Round 1 · Markets, orders and economic exposure](#ch-40-01)

- [40.05–07  Round 2 · FIX and order ownership](#ch-40-05)

- [40.08–11  Round 3 · Linux and databases](#ch-40-08)

- [40.12–15  Round 4 · Coding, networking and APIs](#ch-40-12)

- [40.16–20  Round 5 · Operating and designing a trading service](#ch-40-16)

- [40.21–24  Round 6 · Résumé, behavioral, managerial and HR panels](#ch-40-21)

- [40.25–28  Live exercises · SQL, Python, logs and FIX](#ch-40-25)

- [40.29–31  Whiteboard and role-specific interview preparation](#ch-40-29)

- [40.32–35  Rapid revision, weak areas and a full interview](#ch-40-32)

---

<a id="ch-40-01"></a>

## 40.01–04  Round 1 · Markets, orders and economic exposure

Answer each prompt in 60–90 seconds, then work the challenge without looking at the answer. State currency, sign, units and the contract assumption behind every number.

### Explain an order, a trade, a position and settlement to a new support analyst.

**Syllabus**  40.01  Fundamentals mock interviews

An order is an instruction subject to eligibility and execution. A trade is a matched economic event. A position is the accumulated exposure after applicable events. Settlement discharges obligations through delivery of assets and payment. A pending order represents potential exposure before it becomes a trade.

Start flat. Submit a buy for 100, fill 40, then cancel the balance. An accepted final cancellation leaves 40 acquired and zero working. Cash settlement may occur later according to the relevant market and instrument. A working order count cannot replace position reconciliation.

**Interview follow-up**  What if the cancel was only requested?

The unfilled 60 can still execute. Keep the remaining exposure until a definitive status is known.

### How does a rise in market yield affect an existing fixed-rate bond and its holder?

**Syllabus**  40.02  Financial markets interviews

Discounting the same future cash flows at higher yields reduces present value, all else equal. For small parallel shifts, approximate proportional price change as minus modified duration times yield change in decimal form. At duration four and a 50-basis-point rise, the estimate is −2%. A position worth 100,000 loses roughly 2,000 in mark value.

**Interview follow-up**  Why might observed price differ?

Convexity, spread changes, optionality, nonparallel curve moves, liquidity and accrued interest conventions can all affect the observed change.

### A buy limit of 10.05 faces 100 at 10.00 and 200 at 10.05. What happens to 250 shares?

**Syllabus**  40.03  Equity trading interviews

Assume a continuous price-time book, displayed liquidity still available and execution at resting prices. Buy 100 at 10 and 150 at 10.05. Gross cost is 1,000 + 1,507.50 = 2,507.50. Weighted price is 10.03. Fifty shares remain offered at 10.05. The price limit controls the worst permitted buy price, not a guaranteed fill.

**Interview follow-up**  What if the order were immediate-or-cancel for 400?

With the same initial book, 300 execute and 100 cancel. A fill-or-kill instruction would require all 400 under the venue’s rules.

### Compare a futures position and a purchased call on the same reference asset.

**Syllabus**  40.04  Multi-asset interviews

A long future has approximately linear exposure to the contract price and typically requires margin and variation settlement. A purchased call gives an exercise right under its terms and has nonlinear exposure. At expiry, long call gross payoff per unit is max(spot − strike, 0). Subtract premium and apply the multiplier for net result before other costs.

For a call strike 100, premium 3, expiry spot 108 and multiplier 100, net is (8−3) × 100 = 500. For one long future entered at 100 with the same illustrative multiplier and final contract value 108, gross is 800. The capital and risk paths differ.

**Interview follow-up**  Is posted futures margin the maximum possible loss?

No. It supports performance and can change. Actual loss can exceed the initial posted amount.

### Quick revision

Name the lifecycle event, state assumptions and reconcile quantity, notional and economic outcome separately.

### Solved practice

**Reverse the call example to expiry at 96. Compare both results.**

Hint — A purchased call need not be exercised when out of the money.

**Solution**  Call net is −300, the premium paid. The illustrative long future loses 400. Ignore fees, financing and other contract differences in this exercise.

### Further reading

- [SEC Investor.gov — Stocks](https://www.investor.gov/introduction-investing/investing-basics/investment-products/stocks)
- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)

---

<a id="ch-40-05"></a>

## 40.05–07  Round 2 · FIX and order ownership

Sketch two lines on paper. One tracks session continuity. The other tracks economic state. Say which line each piece of evidence updates.

### Which fields establish whether an execution report changes exposure?

**Syllabus**  40.05  FIX protocol interviews

Identify the protocol profile, parties, direction and epoch. MsgSeqNum 34 is a session position. ClOrdID 11 and OrderID 37 link business instructions and counterpart order identity. ExecID 17 identifies an execution report within its agreed scope. ExecType 150 describes the event and OrdStatus 39 describes order state. Interpret LastQty 32, CumQty 14 and LeavesQty 151 according to event type.

In a FIX 4.4 trade report, 150=F, 32=20, 14=50 and 151=50 can represent a new 20-share fill after 30 already filled on a 100-share order. Validate corrections, duplicates and instrument units before posting.

**Interview follow-up**  Does a higher sequence number guarantee a new fill?

No. An administrative message advances session history too. Conversely an old sequence can be a needed recovery of a previously unprocessed trade.

### TCP is established but a FIX session never becomes usable. What do you check?

**Syllabus**  40.06  FIX connectivity interviews

Confirm the actual endpoint and transport security state, then compare the first outbound Logon and peer response under the negotiated profile. Check session schedule, sender and target, login identity, supported application version, heartbeat and expected sequence. Determine whether the peer saw the message before changing configuration.

A Logout with a reason is stronger evidence than a generic disconnect. Preserve the reason without sensitive material. If two writers compete, resolve ownership before more reconnects.

**Interview follow-up**  Why avoid a blanket sequence reset?

It can hide unrecovered messages and create an inconsistent epoch. Agree recovery with the peer, reconcile active orders and preserve original journals.

### How would you divide a parent order between OMS, EMS and FIX gateway?

**Syllabus**  40.07  OMS and EMS interviews

The OMS owns client or portfolio intent, approval and parent history. The EMS may plan and monitor child execution. The gateway manages counterparty protocol and transport. Actual boundaries vary. Name the authority for remaining quantity and the durable link among parent, children, route and execution IDs.

For 2,000 requested, 900 filled, 600 working and 200 still awaiting cancel confirmation, at most 300 are uncommitted under the quantity limit, assuming distinct quantities. Avoid allocating the uncertain 200 twice.

**Interview follow-up**  What would you investigate after a parent overfill?

Compare distinct external executions, amendment lineage, outstanding children and the reservation history around cancellation and reslicing.

### Quick revision

Explain the protocol and the business invariant independently, then show how identifiers connect them.

### Solved practice

**The broker reports 1,200 filled while the parent shows 900. What is your first safe action?**

Hint — Protect remaining exposure before reslicing.

**Solution**  Pause new child allocation, verify every live child and obtain scoped broker execution history. Resolve the 300 difference against the ledger, corrections and drop copy. Do not manufacture a fill from the net difference.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

---

<a id="ch-40-08"></a>

## 40.08–11  Round 3 · Linux and databases

Use commands only in an approved training or support context. Tell the interviewer what each result would change before asking to run it.

### Linux shows low CPU but the service is slow. How would you investigate?

**Syllabus**  40.08  Linux interviews

Compare request rate, completion rate and oldest age with healthy intervals. Inspect thread states and wait channels, storage latency, memory pressure, pool wait and downstream calls. A low host average can also hide one saturated thread or a throttled cgroup. Match the process identity to the correct workload before interpreting counters.

~~~bash
ps -L -p 4201 -o pid,tid,stat,pcpu,wchan,comm
iostat -xz 1 3
~~~

Repeated blocked workers and rising device latency suggest a storage hypothesis. Verify the affected write path and competing load. A wait channel alone cannot prove causality.

**Interview follow-up**  Would you restart immediately?

Preserve evidence, assess in-flight transactions and dependencies, and obtain authority with a safe recovery plan. A restart may worsen an external bottleneck.

### A SQL report doubles every fill. What is wrong?

**Syllabus**  40.09  SQL interviews

State the row grain. A join from one order to multiple fills and several allocations can multiply rows. Check counts and gross amounts at each stage, then aggregate each child relation to the desired grain or join through the true fill-allocation mapping. Preserve unmatched orders with a left join where required.

**Interview follow-up**  Why is SELECT DISTINCT unsafe as a universal fix?

Two legitimate trades can have equal projected values. Removing duplicate-looking output can hide an incorrect join or discard real events.

### MySQL selects a full scan despite an index. Is that a defect?

**Syllabus**  40.10  MySQL interviews

Read EXPLAIN for candidate indexes, selected access path, estimated rows, filters and sorting. Compare parameter selectivity, leading index columns, types, collations, expressions and statistics. A low-selectivity result can make a scan appropriate. Validate using representative data and a safe measured run. EXPLAIN ANALYZE actually executes supported statements, so use a controlled environment.

**Interview follow-up**  What if a single-row update is still slow?

Check lock waits, transaction lifetime, foreign-key checks, log flush and connection acquisition before adding another index.

### MongoDB reads work but writes fail after a network change. Explain.

**Syllabus**  40.11  MongoDB interviews

A replica set needs a writable primary and suitable write concern satisfaction. Reads may succeed on eligible secondaries depending on preference and concern. Check the driver’s discovered topology, primary availability, reachability to advertised member addresses, election state and majority. Establish the result of any timed-out write before retrying.

**Interview follow-up**  Would lowering write concern be a safe default?

No. It changes the durability contract and cannot create a writable primary. Restore the intended topology and required guarantees.

### Quick revision

Separate resource contention, query semantics, execution plans and replication authority.

### Solved practice

**An order has two fills, three allocation records and four notes. How many rows in a naive join on order ID?**

Hint — Each independent one-to-many relation multiplies the result.

**Solution**  2 × 3 × 4 = 24. Each fill repeats twelve times. Aggregate at the right grain and verify counts against the source.

### Further reading

- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [MySQL 8.0 / JOIN](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

---

<a id="ch-40-12"></a>

## 40.12–15  Round 4 · Coding, networking and APIs

A strong answer includes the input contract, failure behavior and the reason an apparently obvious retry might be wrong.

### How would you process a 50 GB execution log in Python?

**Syllabus**  40.12  Python interviews

Iterate records from a file handle, validate format and typed fields, normalize dates and update bounded aggregates. Stream invalid records to controlled storage with a count and reason. Keep a checkpoint tied to file identity and publication state. Scanning is linear in bytes but a map of all execution IDs can still exceed memory.

For exact global duplicate detection use a persistent uniqueness store or external partitioning and sorting. Handle rotation, truncated final records, skew and replay after the last successful checkpoint.

**Interview follow-up**  Would a generator alone solve the memory problem?

It limits eager input materialization. Retained dictionaries, exceptionally long records and output buffers still require explicit bounds.

### How do you make a Bash report trustworthy?

**Syllabus**  40.13  Bash interviews

Quote expansions, validate inputs, check tool outcomes, separate data from diagnostics and publish completed output only after verifying success. A command returning no matches can differ from a real read failure. In Bash inspect pipeline status promptly or use an appropriate pipefail policy. A strict-mode flag alone does not define business correctness.

~~~bash
if grep -F 'ERROR' training.log; then
  printf '%s\n' 'Matches found' >&2
else
  rc=$?
  if [ "$rc" -eq 1 ]; then
    printf '%s\n' 'No matches' >&2
  else
    printf '%s\n' 'Input or search failure' >&2
    exit "$rc"
  fi
fi
~~~

**Interview follow-up**  Can “No matches” prove service health?

Only after checking expected input, date, rotation, format and traffic. A silent source is another failure mode.

### What changes between a connection refusal, a timeout and a reset?

**Syllabus**  40.14  Networking interviews

A refusal is an active rejection such as a closed listener. A timeout means an expected response was absent by a deadline, with routing, filtering or overload among possible explanations. A reset actively terminates a connection and can come from an endpoint or intermediary. Identify the phase and compare both endpoints and a healthy path.

**Interview follow-up**  A TCP acknowledgement exists. Has the order been booked?

It establishes transport progress, not application acceptance or durable booking. Check business records.

### How should an order API handle uncertain retries?

**Syllabus**  40.15  API interviews

Accept a scoped stable intent key and compare normalized payloads. Commit the recorded result and state change atomically within the service. Return the existing result for identical retries and an explicit conflict for changed content. Use a durable outbox and downstream deduplication where external effects remain outside the transaction.

**Interview follow-up**  What if a caller receives 504?

Resolve the original operation through a status lookup. The upstream may have committed after the gateway stopped waiting.

### Quick revision

Bound memory, interpret command outcomes and distinguish transport completion from business completion.

### Solved practice

**Design two tests for an API retry policy.**

Hint — One test should interrupt the response. Another should change the payload.

**Solution**  Force failure after commit and verify one effect with the original result on retry. Reuse the key with altered quantity and verify a visible conflict with no new dispatch.

### Further reading

- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [GNU — Bash manual](https://www.gnu.org/software/bash/manual/bash.pdf)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)

---

<a id="ch-40-16"></a>

## 40.16–20  Round 5 · Operating and designing a trading service

Respond as the person accountable for the next safe decision. The interviewer can switch from engineering to client impact at any time.

### What would you do in the first five minutes of an order-routing issue?

**Syllabus**  40.16  Production support interviews

Identify affected actions, route, scope, first observed time, urgent deadlines and cancellation access. Preserve representative references and last confirmed external outcomes. Prevent unverified repeats. Compare a healthy path and recent changes. Assign technical and desk owners and agree a timed update.

**Interview follow-up**  The client demands an immediate restart. How do you respond?

Explain that restarting before checking ownership could duplicate activity. Give the safe interim channel and a concrete checkpoint for the restart decision.

### When do you declare an incident recovered?

**Syllabus**  40.17  Incident management interviews

Distinguish technical recovery from business recovery. Confirm sustained completions, normal queue age, stable sessions, state reconciliation and user acceptance. Record residual exceptions and their owners under the applicable closure policy. Keep root-cause work and prevention separately tracked.

**Interview follow-up**  What if a workaround is carrying the service?

State its capacity, exposure, owner, expiry and failure plan. Describe service as mitigated or restored under that constraint according to policy.

### Design a reliable execution ingestion path.

**Syllabus**  40.18  System design interviews

Validate counterparty and schema, map stable execution identity and append a durable receipt. Apply the business effect and publication intent atomically, then advance progress. Partition by the ordering invariant, recover gaps and represent corrections explicitly. Serve positions through a versioned projection and reconcile with external history.

**Execution path**  Session journal → Validation and identity → Transactional ledger and outbox → Replay-safe consumers → Position and audit checks

**Interview follow-up**  What if the publisher dies after sending?

Publish again from durable state and have the consumer recognize a previously applied identity. An external endpoint without this guarantee needs a status or reconciliation procedure.

### A queue is growing. Would you add consumers?

**Syllabus**  40.19  Troubleshooting interviews

Measure arrival, completion, oldest age, partition distribution, dependency wait and utilization. More consumers help when parallel work exists and the downstream system has capacity. They cannot split a strictly serialized hot key or repair an unavailable database. Protect critical work, bound admission and track net drain.

**Interview follow-up**  How long to clear 30,000 items when service is 2,300/s and arrival 2,000/s?

At a stable 300/s surplus it takes about 100 seconds. Include recovery and variability in a real estimate.

### How do you onboard a client whose acceptance window is shrinking?

**Syllabus**  40.20  Client implementation interviews

Identify mandatory workflows, external dependencies and latest rollback time. Prepare an explicitly approved independent subset if it can be isolated. Preserve risk, permission, recovery and negative tests. State what will remain unavailable and who accepts the reduced scope. Document first-day ownership and next certification.

**Interview follow-up**  What if one broker cannot confirm cancel behavior?

Keep that route disabled. Another route can open only after independent readiness and approval. Do not use a real client order as a test.

### Quick revision

Make each operational answer end with an owner, a decision condition and independent validation.

### Solved practice

**Give a 30-second incident update with 15 affected orders, 12 confirmed and 3 unknown.**

Hint — Separate progress from resolution.

**Solution**  “At 13:40 UTC, we have confirmed 12 of 15 affected instructions. Three still await broker status. New activity on the route is held. Please use the approved desk cancellation channel and avoid repeats. The next update is at 13:45 UTC.”

**A backlog of 60,000 must clear within two minutes while 900 messages/s continue arriving. State the minimum service rate.**

Hint — Add incoming rate to required net drain.

**Solution**  The required net drain is 500/s. Minimum sustained completion is 1,400/s with no safety margin. Specify effective downstream capacity, event mix and what to do if arrivals exceed the estimate.

### Five-stage interview · A senior panel challenges the recovery plan

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. The order queue grows by 500 messages per second. What would you say in the first minute?

I would establish the affected routes, oldest message age and whether cancellations or fills share the queue. I would protect cancellation and risk processing, identify uncertain orders and agree a decision owner. Depth alone cannot tell us which clients are blocked.

#### 2. Arrivals are 2,500/s and completion is 2,000/s. What happens after four minutes?

The excess is 500/s, so backlog grows by 120,000 from an empty queue. Under a steady first-in-first-out fluid model, 120,000 waiting messages represent about 60 seconds of work at current service capacity. Actual oldest age also depends on arrival history.

#### 3. Capacity rises to 3,000/s. How long to drain?

Net drain is 500/s if arrivals remain 2,500/s. The existing 120,000 take another 240 seconds. Dividing by 3,000 would assume arrivals stopped. Check durable commits and downstream rate limits before promising the four-minute estimate.

#### 4. An interviewer suggests doubling consumers immediately. What do you challenge?

Check partition count, hot keys, database contention and downstream limits. Extra consumers can trigger rebalances and replay while adding no capacity to a serial bottleneck. Test one bounded change and watch duplicate effects, completion rate and age.

#### 5. How should the panel score the answer?

Award credit for exposure and cancellation safety, explicit units and arithmetic, an implementable control, a recovery check and a stated trade-off. If one element is weak, rehearse it with arrivals changed to 3,100/s. At 3,000/s capacity the backlog grows by 100/s and never drains.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-40-21"></a>

## 40.21–24  Round 6 · Résumé, behavioral, managerial and HR panels

Use an actual verified experience for a past-tense question. If the example is fictional, say you are walking through a simulation.

### Which résumé claim would you be most comfortable defending for ten minutes?

**Syllabus**  40.21  Resume-based interviews

Choose a claim you can reconstruct from first principles. Give the setting, inputs, precise role, technical decision, alternative, evidence and observed outcome. Be prepared to draw the interface and name the failure path. If someone else built the system, explain how your configuration, analysis or testing affected the result.

**Interview follow-up**  What is the source of that improvement percentage?

Give numerator, denominator, comparable period and source. If you cannot verify it, withdraw the number and explain the confirmed outcome.

### Tell me about a time a colleague challenged your diagnosis.

**Syllabus**  40.22  Behavioral interviews

Use a real disagreement, identify the observation each person had and explain the experiment that separated the explanations. A strong response includes what you learned or changed. In a rehearsal, a healthy TCP connection and failed Logon can both be true. The shared test is paired session evidence.

**Interview follow-up**  Who was right?

Name the supported conclusion, acknowledge what the other person observed correctly and state how the result changed the response.

### How would you lead a shift when two specialists disagree on rollback?

**Syllabus**  40.23  Managerial interviews

Confirm the business deadline, compatibility, unresolved external effects and remaining safe window. Ask each specialist for a bounded proposal, evidence, downside and stop condition. Assign one decision owner under policy and prevent conflicting parallel interventions. Record the decision and obtain independent validation.

**Interview follow-up**  What if the decision proves wrong?

Activate the agreed stop condition, contain, communicate the corrected facts and review why the available evidence or procedure led to that decision.

### Why this role, what are your expectations and when can you start?

**Syllabus**  40.24  HR interviews

Connect one verified strength and one desired responsibility to the job description. Ask for role level, scope, shift pattern and complete compensation structure. State the notice requirement you can substantiate and distinguish earliest possible from confirmed availability. Avoid promising an unapproved release.

**Interview follow-up**  What is one useful closing question?

“Which production decisions can this role make independently, and what evidence do you expect before escalating?” This reveals practical authority and support culture.

### Quick revision

Keep role boundaries, verified facts and commitments consistent across panels.

### Solved practice

**The interviewer challenges a project you completed only as a lab. Give a direct reply.**

Hint — Label the environment before discussing technical merit.

**Solution**  “That was an isolated simulation. I tested a crash after commit and verified replay did not double the effect. I have not operated that design in production. I can explain what additional concurrency and recovery tests I would require.”

### Further reading

- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

---

<a id="ch-40-25"></a>

## 40.25–28  Live exercises · SQL, Python, logs and FIX

Download mock_round.py and run it without arguments to print the problems. Work independently. Run python3 mock_round.py --check only after committing to an answer. The file uses an in-memory database and fictional messages.

### Write SQL for every order, including unfilled orders, with quantity, remaining size and weighted price.

> Return all orders, including those without fills. Orders Q1, Q2 and Q3 request 100, 50 and 60. Q1 fills 30 at 1,000 cents and 20 at 1,100. Q3 fills 60 at 900. Tables are orders(oid, requested) and fills(eid, oid, qty, price_cents).

**Syllabus**  40.25  Live SQL exercises

Start at order grain and left join valid executions. Sum quantity times integer cents, divide by filled quantity and protect against a zero denominator. Return a missing price for no executions. This fixture has unique incremental fills and no cancels or corrections. In a real OMS requested minus filled may include cancelled quantity, so it is not necessarily working quantity.

~~~sql
SELECT o.oid, COALESCE(SUM(f.qty),0) AS filled,
       o.requested - COALESCE(SUM(f.qty),0) AS remaining,
       1.0*SUM(f.qty*f.price_cents)/NULLIF(SUM(f.qty),0) AS avg_cents
FROM orders o LEFT JOIN fills f ON o.oid=f.oid
GROUP BY o.oid, o.requested
ORDER BY o.oid;
~~~

Q1 has 30 at 1,000 cents and 20 at 1,100. Weighted price is 52,000 ÷ 50 = 1,040 cents. Q2 has no fills, so price is NULL and 50 remain. Q3 has 60 at 900 and zero remain.

**Interview follow-up**  Where should a filter for eligible fills go?

Use an appropriate filtered child relation or join condition. An unconditional child predicate in WHERE can remove the unfilled orders.

### Classify reports as new, repeated or conflicting in one Python pass.

> The input tuples are (S1,E1,30), (S1,E1,30), (S2,E1,20), (S1,E1,31). Identity is scoped to session and execution ID. Preserve the first quantity and flag later differences.

**Syllabus**  40.26  Live Python exercises

Key the map by the session and execution ID under this fixture’s contract. Store the first quantity. A matching repeat is harmless for classification and changed content is a conflict. Preserve the original on conflict. Expected O(n) time and O(u) map space plus returned classifications. A persistent inbox is needed across restarts.

**Practice file**  mock_round.py

~~~python
"""Four offline exercises. Run with no arguments for prompts, --check for solutions."""
import sqlite3
import sys
from contextlib import closing

SEED = """
CREATE TABLE orders(oid TEXT PRIMARY KEY, requested INTEGER);
CREATE TABLE fills(eid TEXT PRIMARY KEY, oid TEXT, qty INTEGER, price_cents INTEGER);
INSERT INTO orders VALUES ('Q1',100),('Q2',50),('Q3',60);
INSERT INTO fills VALUES ('E1','Q1',30,1000),('E2','Q1',20,1100),('E3','Q3',60,900);
"""
STREAM = [("S1","E1",30),("S1","E1",30),("S2","E1",20),("S1","E1",31)]
LOG = """13:30:00.000 ingress Q1 accepted
13:30:00.008 gateway Q1 sent
13:30:00.035 gateway Q1 received
13:30:00.040 db Q1 committed
13:30:01.040 view Q1 visible"""
FIX = """13:31:00.000 OUT 35=D|11=C1|38=100|
13:31:00.040 IN 35=8|34=81|11=C1|17=X1|150=F|32=30|14=30|151=70|
13:31:00.080 IN 35=8|34=81|43=Y|11=C1|17=X1|150=F|32=30|14=30|151=70|
13:31:00.120 IN 35=8|34=83|11=C1|17=X3|150=F|32=20|14=70|151=30|"""

SQL = """
SELECT o.oid, COALESCE(SUM(f.qty),0) AS filled,
       o.requested-COALESCE(SUM(f.qty),0) AS remaining,
       1.0*SUM(f.qty*f.price_cents)/NULLIF(SUM(f.qty),0) AS avg_cents
FROM orders o LEFT JOIN fills f ON f.oid=o.oid
GROUP BY o.oid, o.requested ORDER BY o.oid
"""

def classify(stream):
    seen, out = {}, []
    for session, ident, qty in stream:
        key = (session, ident)
        if key not in seen:
            seen[key] = qty
            out.append("new")
        else:
            out.append("repeat" if seen[key] == qty else "conflict")
    return out

if __name__ == "__main__":
    print("1. Return every order, fills, remaining quantity and weighted cents.", SEED)
    print("2. Classify each event by session and execution ID.", STREAM)
    print("3. Find the longest adjacent interval in this single-clock trace.\n"+LOG)
    print("4. Diagnose replay and gap. Selected FIX fields only.\n"+FIX)
    if "--check" in sys.argv:
        with closing(sqlite3.connect(":memory:")) as db:
            db.executescript(SEED)
            answer = db.execute(SQL).fetchall()
            assert answer == [("Q1",50,50,1040.0),("Q2",0,50,None),("Q3",60,0,900.0)]
        assert classify(STREAM) == ["new","repeat","new","conflict"]
        print("SQL", answer)
        print("Python", classify(STREAM))
        times = [round(float(r.split()[0].split(":")[-1])*1000) for r in LOG.splitlines()]
        intervals = [b-a for a,b in zip(times,times[1:])]
        assert intervals == [8,27,5,1000]
        print("Adjacent milliseconds", intervals)
        messages = [dict(x.split("=",1) for x in r.split()[-1].strip("|").split("|"))
                    for r in FIX.splitlines()[1:]]
        assert [m["34"] for m in messages] == ["81","81","83"]
        assert messages[1]["43"]=="Y" and messages[0]["17"]==messages[1]["17"]
        print("Repeated X1, missing inbound 82. Reconcile before posting a difference.")
~~~

**Interview follow-up**  Why is the third item new even though E1 has appeared?

It belongs to S2, a distinct identity scope in the exercise. Confirm the real counterparty’s uniqueness contract before selecting a key.

### Locate the longest delay in the supplied log and state what remains unknown.

> On a single clock Q1 is accepted at 0 ms, sent at 8 ms, acknowledged at 35 ms, committed at 40 ms and visible at 1,040 ms. What can you infer and which check would narrow the cause?

**Syllabus**  40.27  Live log investigation

The normalized events progress at 0, 8, 35, 40 and 1,040 ms. Adjacent intervals are 8, 27, 5 and 1,000 ms. The visible delay is between database commit and user view. This localizes the boundary but cannot distinguish queueing, consumer work, cache delay or client rendering.

**Interview follow-up**  Which evidence do you collect next?

Compare publish timestamp, consumer checkpoint, projection version and client receipt for Q1 with a healthy order. Check clock consistency before interpreting a cross-host delta.

### The FIX excerpt repeats 81 and jumps to 83. What do you post?

> Order C1 has quantity 100. First report 34=81, 17=X1, 32=30, 14=30. The same report repeats with 43=Y. The next report is 34=83, 17=X3, 32=20, 14=70, 151=30. Assume the same session epoch.

**Syllabus**  40.28  Live FIX message analysis

The second 81 is flagged as a possible duplicate with the same execution identity and quantity. If X1 was durably applied, recognize the repeat without another 30. Inbound 82 is missing. The final report shows 20 last and 70 cumulative. The two visible distinct quantities total 50. Another 20 is unexplained, but arithmetic alone cannot identify the missing event.

Follow the negotiated session recovery process and reconcile the external history before certifying the ledger. The fixture uses selected fields and assumes a continuous application sequence for the example. Real gaps can contain administrative traffic or corrections.

**Interview follow-up**  Can you book a synthetic 20-share fill immediately?

No. Obtain the actual execution identity, price, side and event lineage. The difference is an investigation lead.

### Quick revision

Write the assumptions beside the solution. Distinguish a proven result, the first divergence and what evidence is still missing.

### Solved practice

**Change Q2 to a partially filled order of 10 at 950 cents. Predict the query row.**

Hint — The order requested 50.

**Solution**  Q2 now shows 10 filled, 40 remaining and a 950-cent weighted price. Update the expected result in a practice copy and retain a separate unfilled order test.

**In the trace, move visibility to 13:30:00.050. Which interval now dominates?**

Hint — Recompute all adjacent differences.

**Solution**  The intervals become 8, 27, 5 and 10 ms. The largest observed segment is send to receive at 27 ms. It includes both transport and peer processing.

### Further reading

- [MySQL 8.0 / Aggregate functions](https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html)
- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-40-29"></a>

## 40.29–31  Whiteboard and role-specific interview preparation

Build one answer that can change when the interviewer changes scale, product, operational responsibility or the business deadline.

### Whiteboard a real-time position service with a recoverable read model.

**Syllabus**  40.29  Whiteboard architecture interviews

Clarify whether positions include only trades or also reservations, the grouping key, freshness target, event rate, error budget and recovery horizon. Seed a reconciled opening snapshot. Normalize signed units, deduplicate by agreed source identity and apply corrections as linked changes. Persist event and posting, then update a projection with its watermark. Provide a query with an as-of time and a reconciliation path.

**Design**  Execution sources → Validated event journal → Atomic posting → Partitioned balances → Versioned query → Independent reconciliation

At 2,000 events/s and 500 bytes per event, raw ingress is 1 MB/s or 3.6 GB per hour before replication, indexes and compression. Identify skew by account. Exercise a crash after commit, reordering and a missing snapshot. Show where the user sees stale state.

**Interview follow-up**  What if one account dominates throughput?

Measure its serialized work, isolate that partition and consider independently aggregatable subkeys only if cross-key invariants survive. Avoid weakening a credit constraint for speed.

### How would you prepare for a particular company without guessing its interview bank?

**Syllabus**  40.30  Company-specific interviews

Read the actual posting, engineering or product documentation, published interview guidance and the recruiter’s instructions. Record what is explicitly stated and which questions you inferred. For a named practice example, Amazon publishes interview preparation material. Use the relevant role’s current instructions to select evidence and rehearse a decision under challenge. Do not claim that an invented question was asked there.

For a fictional institutional platform vendor, emphasize implementation and FIX recovery. For a fictional digital-asset venue, emphasize continuous operations, account permissions, funding and deposit state. In both cases prepare one example that transfers from your verified background and one explicit knowledge gap.

**Interview follow-up**  What if you know only equities and the company trades other assets?

Start with transferable controls such as order identity and reconciliation. Then explain a product-specific difference, for example futures multipliers or network settlement finality, and label the source of your knowledge.

### How would you turn a job description into a mock panel?

**Syllabus**  40.31  Job-description-specific interviews

Underline action verbs and required outcomes. Convert “support low-latency production workflows” into a latency localization case and an escalation question. Convert “client integration” into a mapping, acceptance and cutover exercise. Map each to a verified story, a technical drill and one challenge. Allocate more rehearsal time to required skills with weak evidence.

**Interview follow-up**  What if the job description lists ten unfamiliar tools?

Group them by purpose, distinguish mandatory operating experience from familiarity, identify transferable concepts and state the gaps accurately.

### Quick revision

Ask for constraints, draw the state boundary and adapt the next question to evidence from the actual role.

### Solved practice

**Prepare a three-question panel for a broker connectivity role.**

Hint — Include one technical, one client and one recovery decision.

**Solution**  Ask how to diagnose TCP-up but Logon-down, how to agree replay and acceptance criteria, and how to resume a session when the original writer may still be active. Score evidence, authority and validation for each.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [Amazon Jobs — Behavioral interview preparation](https://www.amazon.jobs/content/en/how-we-hire/interviewing-at-amazon)

---

<a id="ch-40-32"></a>

## 40.32–35  Rapid revision, weak areas and a full interview

Use retrieval before rereading. A complete syllabus is a resource for practice. Your readiness depends on what you can explain and demonstrate unaided.

### Can you answer these six rapid-fire distinctions in 90 seconds?

**Syllabus**  40.32  Rapid-fire revision

| Prompt | Speak this distinction | Challenge |
|---|---|---|
| Receipt versus fill | A receipt confirms a defined stage. A fill changes economic exposure. | Which message proves it? |
| LastQty versus CumQty | Increment of a report versus aggregate filled so far under its profile. | What happens on replay? |
| Pending cancel versus cancelled | Potentially live versus confirmed terminal remainder. | Could a late fill still appear? |
| RTO versus RPO | Time to recover versus recoverable point in data history. | Which clock includes reconciliation? |
| Authentication versus authorization | Who the caller is versus what the caller may do. | Why could a valid caller receive 403? |
| Average versus p99 | Mean across the population versus a high quantile. | Are timeouts included? |

Choose one pair at random, state the distinction, give a counterexample and name the evidence you would check. Restart the clock with a different pair if your answer becomes a list of definitions.

**Interview follow-up**  What earns full credit?

A correct distinction plus a relevant operational consequence and a precise response to the challenge.

### The interviewer says your diagnosis is wrong. How do you respond?

**Syllabus**  40.33  Difficult cross-questioning

Restate the observation without defending an unsupported conclusion. Offer a competing explanation, the least disruptive distinguishing test and the threshold for changing your recommendation. For example, a missing local acknowledgement might be lost in transit, rejected on parsing or committed but hidden in the projection. An external acceptance plus a durable local event moves the investigation downstream.

**Interview follow-up**  What if you genuinely do not know?

State the boundary of your knowledge, immediate safety measure, authoritative source or specialist and the exact fact you would establish next.

### How do you turn a weak score into a better interview?

**Syllabus**  40.34  Weak-area interviews

Use Review to open weak questions. Classify the error as concept, arithmetic, investigation sequence, communication or overclaim. Rework one example from scratch. Change a condition such as a missing reply, stale replica or opposite position sign. Answer without notes before revealing the model. Record the corrected reasoning in My notes and repeat later using the due list.

**Interview follow-up**  Why avoid memorizing the model answer?

A memorized answer can fail when one premise changes. Retest with a counterexample and explain why your decision changes.

### How do you run a full-length panel?

**Syllabus**  40.35  Full-length simulated interviews

Choose Practice → Start full interview for twelve questions, one at a time. Use a separate clock and allow 60 minutes. Give each first answer before revealing its worked response, then take the follow-up and rate yourself. This is a self-assessment. It does not automatically judge spoken or typed answers.

| Rounds | Time | Evidence expected |
|---|---|---|
| 1–2 | 6 minutes | Introduction and honest project scope |
| 3–5 | 12 minutes | Market mechanics, order state and FIX |
| 6–8 | 18 minutes | SQL, coding and incident localization |
| 9–10 | 14 minutes | Design and business recovery |
| 11–12 | 10 minutes | Client communication and professional judgment |

Give one point each for accurate core facts, explicit assumptions, a worked example, a meaningful risk or trade-off and a verifiable next step. Record unsafe recommendations separately even when the score is high. Repeat failed questions after revisiting the relevant lesson.

**Interview follow-up**  What should happen after the recap?

Write the strongest point, biggest risk and a corrected short answer for each weak area. Rerun with new inputs. A self-score is a rehearsal record, not certification.

### Quick revision

Use the full panel to expose weak reasoning, then rehearse a changed version of each missed question.

### Solved practice

**You score 48 out of 60 but proposed resending an order with unknown status. Are you ready on that topic?**

Hint — Averages can hide a critical error.

**Solution**  The aggregate is 80%, but the unsafe resubmission requires targeted practice. Rehearse status lookup, independent confirmation, stable identity and escalation until you can handle a changed timeout case safely.

### Further reading

- [US Department of Education — Organizing instruction and study](https://ies.ed.gov/ncee/wwc/PracticeGuide/1)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="full-interview"></a>

## Full interview • Twelve rounds

Allow 60 minutes. Answer the prompts before reading the key. The timing plan and scoring criteria are in the final lesson.

### Round 1  /  Professional introduction

Introduce yourself in one minute. Which part of your experience best fits this role?

**Challenge**  What if they ask for the toughest part?

### Round 2  /  Defending a résumé claim

Which résumé claim would you be most comfortable defending for ten minutes?

**Challenge**  What is the source of that improvement percentage?

### Round 3  /  Equity order matching

A buy limit of 10.05 faces 100 at 10.00 and 200 at 10.05. What happens to 250 shares?

**Challenge**  What if the order were immediate-or-cancel for 400?

### Round 4  /  Order ownership

How would you divide a parent order between OMS, EMS and FIX gateway?

**Challenge**  What would you investigate after a parent overfill?

### Round 5  /  FIX replay and missing events

The FIX excerpt repeats 81 and jumps to 83. What do you post?

Order C1 has quantity 100. First report 34=81, 17=X1, 32=30, 14=30. The same report repeats with 43=Y. The next report is 34=83, 17=X3, 32=20, 14=70, 151=30. Assume the same session epoch.

**Challenge**  Can you book a synthetic 20-share fill immediately?

### Round 6  /  SQL aggregation

Write SQL for every order, including unfilled orders, with quantity, remaining size and weighted price.

Return all orders, including those without fills. Orders Q1, Q2 and Q3 request 100, 50 and 60. Q1 fills 30 at 1,000 cents and 20 at 1,100. Q3 fills 60 at 900. Tables are orders(oid, requested) and fills(eid, oid, qty, price_cents).

**Challenge**  Where should a filter for eligible fills go?

### Round 7  /  Python execution processing

Classify reports as new, repeated or conflicting in one Python pass.

The input tuples are (S1,E1,30), (S1,E1,30), (S2,E1,20), (S1,E1,31). Identity is scoped to session and execution ID. Preserve the first quantity and flag later differences.

**Challenge**  Why is the third item new even though E1 has appeared?

### Round 8  /  Latency investigation

Locate the longest delay in the supplied log and state what remains unknown.

On a single clock Q1 is accepted at 0 ms, sent at 8 ms, acknowledged at 35 ms, committed at 40 ms and visible at 1,040 ms. What can you infer and which check would narrow the cause?

**Challenge**  Which evidence do you collect next?

### Round 9  /  Position service design

Whiteboard a real-time position service with a recoverable read model.

**Challenge**  What if one account dominates throughput?

### Round 10  /  Trading day recovery

A site fails at 13:30 UTC with 20 orders in doubt and a 15-minute recovery target. How would you run the recovery drill?

**Challenge**  At 13:44 UTC, two orders remain unresolved. Is it safe to reopen?

### Round 11  /  Client communication

A client is angry after connectivity returns but an order is still missing. What would you tell them?

**Challenge**  The client insists on a guaranteed recovery time. What then?

### Round 12  /  Professional judgment

What if a client asks you to bypass an access check?

**Challenge**  Would you let a deadline pass rather than use someone else’s account?

## Interview answer key

### Round 1

“I work in [domain] as a [role]. The part of the job I enjoy most is translating a trading problem into a technical investigation the desk can act on. For example, in [verified situation], the immediate question was [business risk]. I was responsible for [exact scope]. I compared [two evidence sources], found [observation] and worked with [team] on [decision]. We confirmed [observed outcome].” “I’ve also worked on [second verified responsibility], which taught me to plan for exceptions before go-live. This position interests me because [specific requirement]. I can bring [demonstrated strength] while developing [honest next step].”

**Challenge answer**  Explain the uncertainty that influenced your next action. Give the evidence that changed your decision.

### Round 2

[Read the full worked explanation](#ch-40-21)

**Challenge answer**  Give numerator, denominator, comparable period and source. If you cannot verify it, withdraw the number and explain the confirmed outcome.

### Round 3

[Read the full worked explanation](#ch-40-01)

**Challenge answer**  With the same initial book, 300 execute and 100 cancel. A fill-or-kill instruction would require all 400 under the venue’s rules.

### Round 4

[Read the full worked explanation](#ch-40-05)

**Challenge answer**  Compare distinct external executions, amendment lineage, outstanding children and the reservation history around cancellation and reslicing.

### Round 5

[Read the full worked explanation](#ch-40-25)

**Challenge answer**  No. Obtain the actual execution identity, price, side and event lineage. The difference is an investigation lead.

### Round 6

[Read the full worked explanation](#ch-40-25)

**Challenge answer**  Use an appropriate filtered child relation or join condition. An unconditional child predicate in WHERE can remove the unfilled orders.

### Round 7

[Read the full worked explanation](#ch-40-25)

**Challenge answer**  It belongs to S2, a distinct identity scope in the exercise. Confirm the real counterparty’s uniqueness contract before selecting a key.

### Round 8

[Read the full worked explanation](#ch-40-25)

**Challenge answer**  Compare publish timestamp, consumer checkpoint, projection version and client receipt for Q1 with a healthy order. Check clock consistency before interpreting a cross-host delta.

### Round 9

[Read the full worked explanation](#ch-40-29)

**Challenge answer**  Measure its serialized work, isolate that partition and consider independently aggregatable subkeys only if cross-key invariants survive. Avoid weakening a credit constraint for speed.

### Round 10

With a 15-minute business recovery target, 13 minutes leaves two minutes of margin. Record actual milestones, hold unsafe orders independently, monitor through the auction and rehearse failback later. Complication for the interviewer. At 13:41 one order is reported as cancelled locally but working at the broker. The other has an independently confirmed fill missing from the position view. Treat the first as potentially live and assign the desk to confirm or cancel it through the approved route. For the second, establish whether the ledger or only the projection is missing the fill before replay. Revisit the 13:43 decision using both outcomes. A restored connection cannot compensate for unresolved market exposure.

**Challenge answer**  Maintain restrictions on exposed work, escalate the deadline to the desk and broker and use authorized continuity procedures. Do not invent a terminal state.

### Round 11

Acknowledge the impact, state what has been verified, explain the immediate safe option and promise a specific update under your control. Avoid speculative root causes and deadlines. Give a business explanation before technical evidence. “Messages reached our entry service but the final status has not returned” explains the boundary without protocol vocabulary. Ask the client to repeat the safe next action if misunderstanding could cause a duplicate. Rehearsal dialogue If the client asks for compensation, record the request and involve the appropriate relationship owner. Keep the outstanding order investigation moving independently.

**Challenge answer**  Give the next decision and update time, the dependency preventing an ETA and the approved fallback. Do not turn an uncertain estimate into a promise.

### Round 12

Acknowledge urgency and identify the underlying need. Decline the unauthorized action, preserve evidence and use approved emergency access or a verified alternate channel. Escalate to the responsible authority. Do not share credentials, unredacted logs, account-specific data or another client’s case during an interview. If someone suggests concealing a failed check to meet a deadline, explain the downstream risk and request a recorded decision. Follow the designated reporting process if pressure persists.

**Challenge answer**  I would immediately pursue authorized emergency access and notify the decision owner of the deadline. Shared credentials remove accountability and may expose another client.
