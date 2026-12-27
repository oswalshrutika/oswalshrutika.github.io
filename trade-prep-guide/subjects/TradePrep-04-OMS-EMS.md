# TradePrep  /  OMS and EMS

Subject 04  •  11 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [04.01  Trading System Fundamentals](#ch-04-01)

- [04.02  OMS Architecture](#ch-04-02)

- [04.03  EMS Architecture](#ch-04-03)

- [04.04  Parent and Child Orders](#ch-04-04)

- [04.05  Order Management Internals](#ch-04-05)

- [04.06  Trading Business Rules](#ch-04-06)

- [04.07  Risk and Compliance](#ch-04-07)

- [04.08  Position and Portfolio Management](#ch-04-08)

- [04.09  System Integration](#ch-04-09)

- [04.10  Production Troubleshooting](#ch-04-10)

- [04.11  Practical Project](#ch-04-11)

---

<a id="ch-04-01"></a>

## 04.01  Trading System Fundamentals

A manager sees 1,000 shares filled, a trader sees two child orders and a broker sees one customer order. All three views can be correct.

### How do the PMS, OMS and EMS divide responsibility?

**Syllabus**  OMS · EMS · OEMS · Portfolio Management System

A portfolio management system (PMS) turns holdings, cash and mandate constraints into target changes. An order management system (OMS) records authorized intent, positions, compliance evidence and allocations. An execution management system (EMS) handles live prices, broker selection, slices, executions and trader intervention. An integrated OEMS can share data and a user interface. Separate ownership of each field still matters when the blotter, risk service and portfolio view update at different speeds.

**Where a trading system begins and ends**  A portfolio target of 5% in a 2 million fund implies 100,000 of exposure. At 50 per share this is 2,000 shares. Subtract 1,200 held and 300 still working to obtain a candidate buy of 500. Revalidate cash, restrictions, lot size and the pending 300 immediately before release. A stale holdings snapshot can turn a valid target into a duplicate order.

**Interview follow-up**  Who owns average price?

The execution ledger supplies effective fills. The EMS can display a fast estimate while accounting applies allocation and rounding policy. Name the scope and timestamp before comparing.

### How does the sell side see the same workflow?

**Syllabus**  Order routing systems · Broker management systems · Exchange gateways · Buy-side and sell-side architectures

The buy side manages fund eligibility and fair allocation. The sell side accepts a customer order, applies client credit and can generate several venue orders. A broker management service holds approved brokers, capabilities, accounts and connection profiles. A router chooses a path. An exchange gateway implements the venue dialect, pacing and session recovery.

**Identity boundaries**  PMS decision → Buy-side P72 → EMS C1 → Broker B90 → Venue V18 → Trade E1

**Interview follow-up**  Why avoid joining on symbol, time and quantity?

Multiple funds can trade the same size simultaneously. Persist explicit mappings including business date and source. A child-to-parent lookup must survive process restart.

### Quick revision

Specify who owns intent, working state, economic executions and allocation before drawing application boundaries.

### Solved practice

**The PMS shows +600 and the EMS shows +1,000 on P72. Is 400 missing?**

Hint — Check the grouping key.

**Solution**  If PMS is filtered to fund A at 60%, +600 is correct. Compare fund B, unallocated quantity and processing watermark before opening a missing-fill incident.

### Further reading

- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-04-02"></a>

## 04.02  OMS Architecture

The OMS must answer two questions after a crash. What did the desk authorize, and what might have reached the market?

### What belongs on the synchronous acceptance path?

**Syllabus**  Order capture · Order database · Order state management · Validation engine · Compliance engine · Risk engine

Capture the immutable input and identity, validate its structure and mapping, evaluate compliance restrictions and reserve risk. Validate format separately from policy. A policy failure can require an approval workflow, while a malformed quantity needs correction. Commit the order version, reservation, decision record and outbound intent together when they share a transactional store. With separate services, use durable reservation IDs and explicit provisional states.

**Acceptance**  Authenticated command → Shape and reference data → Compliance → Risk reservation → Order and outbound journal

**Interview follow-up**  What if a slow remote rule service times out?

Keep the order explicitly held under the applicable policy. Cache only rules with approved validity and version checks. An absence of response cannot be transformed into a positive approval.

### How do you publish a committed order safely?

**Syllabus**  Position management · Allocation engine · Routing engine

An outbox is a durable record of what must be published. A worker claims it, routes using the recorded configuration and stores each attempt. A crash after the send and before updating its status is ambiguous. Reconcile using the stable business ID. An execution updates positions once and supplies effective quantity to allocation. Rejected allocations must remain visible in a suspense balance.

**Interview follow-up**  Can an outbox guarantee one external execution?

Only with compatible downstream identity and recovery semantics. It closes the gap between local data and local intent. The remote system still needs its own duplicate controls.

### How can reporting scale without delaying orders?

**Syllabus**  Audit trail · User interfaces · Reporting · External integrations

Record actor, command, previous revision, rule versions and resulting event in an audit trail. Derive user views and reports asynchronously with checkpoints. Separate reporting workloads from hot order writes and expose visible lag. An external integration consumes a versioned event schema, acknowledges after durable processing and can replay from a known offset.

**Interview follow-up**  Can command validation use the reporting replica?

Replica lag can omit working exposure. Use the authoritative reservation owner for admission and expose the replica watermark for diagnosis.

### Quick revision

Keep commitment and publication recoverable. Make asynchronous views expose how far they have caught up.

### Solved practice

**Commit succeeds, publication fails, and the user retries. What records should exist?**

Hint — Distinguish request identity from attempts.

**Solution**  One order and one reservation for the original idempotency key, an outstanding outbox record and multiple attempt records. Return existing status to the retry and check remote acceptance before resending.

### Further reading

- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)

---

<a id="ch-04-03"></a>

## 04.03  EMS Architecture

A responsive EMS must protect the trader from acting on a stale view even if order connectivity is healthy.

### How do quotes become a controlled routing decision?

**Syllabus**  Market data integration · Execution blotter · Broker connectivity · Algorithm selection · Smart order routing

Normalize prices, units, venue and timestamp, then attach freshness and book-quality flags. The execution blotter joins this market state to orders and broker health. Select an algorithm using objective, urgency and permitted strategies. A smart router evaluates specific venues against the resulting child budget. Persist the decision inputs so a later quote change cannot rewrite history.

**Choose the route on executable cost**  A offers 400 at 20.00 plus 0.02 per share. B offers 250 at 20.01 with no fee. With price protection allowing both and a 400-share target, B then A costs 250 × 20.01 + 150 × 20.02 = 8,005.50. A alone costs 8,008. The 2.50 improvement disappears if a second ticket incurs a higher fixed fee or B is stale.

**Interview follow-up**  Why might a healthy broker still be unavailable?

The desk may lack the account mapping, instrument permission, required order feature or fresh price input. Surface the precise eligibility reason.

### How do you separate a slow display from slow execution?

**Syllabus**  Execution tracking · Venue interaction · Real-time analytics · Execution quality · Trader permissions

Record decision, release, gateway send, venue response, fill capture and screen publication. Match fill IDs across the stages. If the venue replied at +4 ms, the ledger committed at +6 ms and the screen updated at +830 ms, investigate the projection and UI path. Compare synchronized clocks or durations on a common monotonic clock.

Real-time analytics track completion, participation and price relative to arrival. A trader can change urgency only with permission. Enforce entitlements at the command boundary and journal interventions. Coalesce superseded display quotes under load while preserving ordered trade events.

**Interview follow-up**  Can the last displayed price judge routing quality?

Use the executable quote set available at the decision with size, fees and timestamps. Last trade may be stale or inaccessible.

### Quick revision

Separate market quality, transport health and display latency. Retain evidence of what was actionable.

### Solved practice

**A desk quotes 830 ms order latency using the screen time above. Reconstruct the components.**

Hint — Work from cumulative offsets.

**Solution**  Up to venue response 4 ms, another 2 ms to ledger and 824 ms to display. Prioritize the read side while independently verifying the clock basis and fill completeness.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)

---

<a id="ch-04-04"></a>

## 04.04  Parent and Child Orders

Treat a parent as a quantity budget. Every child is a claim on it, including a request whose remote status remains uncertain.

### How do multiple routes share one budget?

**Syllabus**  Parent creation · Child generation · Order slicing · Multiple broker routes · Quantity distribution

Create the parent from an authorized total, restrictions and deadline. Split into children within lot, price and participation constraints. Reserve the slice before dispatch under a single parent version. If two workers read the last 400 available and each tries to route 300, compare-and-swap admits one and forces the other to recalculate. Track the broker, child and route attempt separately.

**Interview follow-up**  Does balanced distribution mean equal shares per broker?

Eligibility, liquidity, risk and mandates determine allocation. A 60/40 target over many parents does not imply a 60/40 split of every single order.

### How should a parent aggregate partial fills and cancels?

**Syllabus**  Parent aggregation · Child cancellation · Overfill prevention · Residual quantity · Parent and child state synchronization

For parent quantity Q, define F as unique effective child fills and W as unfilled quantity still live, reserved or of unknown status. New capacity is Q − F − W. Count each claim once. At Q=5,000, child A fills 1,200 of 2,000 and B fills 500 of 1,500. F=1,700, W=1,800 and free=1,500. A cancel request on A releases nothing. If 300 more fill and 500 are confirmed canceled, F=2,000, W=1,000 and free=2,000.

Parent cancellation blocks new slicing and fans out to all working children. A completed child cancellation does not automatically cancel the parent. Aggregate final state only after every possible fill is accounted for. Negative free capacity is an exception requiring containment.

**Interview follow-up**  Why can summing child original sizes exaggerate exposure?

Withdrawn and replaced versions can represent the same remaining intent. Aggregate effective fills and current claims by chain.

### Quick revision

Remaining target includes working shares. New release capacity excludes them.

### Solved practice

**After the second snapshot the desk lowers Q to 2,500. Is a new slice possible?**

Hint — Compare filled plus working with revised target.

**Solution**  Committed quantity is 3,000. The lower target would be exceeded by 500 if all trade. Freeze slicing and coordinate an authorized reduction. A race may leave an irreversible excess.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)

---

<a id="ch-04-05"></a>

## 04.05  Order Management Internals

Fast in-memory state is useful only if it can be reproduced from durable records after an uncertain failure.

### What is the transaction boundary for a fill?

**Syllabus**  In-memory order state · Persistent order state · Event processing · Transaction boundaries · State machines

Validate the event against the current state machine. Within one commit, insert its scoped identity and normalized payload, update the versioned aggregate and record downstream intent. Publish after commit. An in-memory map accelerates access but needs a recoverable sequence. If persistence trails acknowledgement, a crash can lose an acknowledged fill.

**Interview follow-up**  Why retain a rejected transition?

It can reveal an ordering gap or bad mapping. Preserve the delivery and diagnostic separately without mutating the economic ledger.

### How do ordering and idempotency interact?

**Syllabus**  Event ordering · Order identifiers · Idempotency

Sequence the authoritative events for one order chain. A correction may reference an earlier execution from another session, so transport sequence alone cannot determine economic order. Use separate client request, broker order, execution and internal event IDs. A repeated ID with the same normalized effect returns the prior result. A conflicting payload goes to investigation.

~~~sql
UPDATE order_state SET revision = revision + 1, phase = ?
WHERE order_id = ? AND revision = ?
~~~

A zero-row update means the expected revision was absent. Reload and re-evaluate the business operation. Retrying stale arithmetic can overwrite a fill.

**Interview follow-up**  Can separate orders be processed in parallel?

Yes, if independent. A common account credit limit needs additional coordination even across different symbols.

### How do you prove recovery was complete?

**Syllabus**  Recovery after restart · Audit history · Concurrent modifications

Load a consistent snapshot at sequence N. Apply committed events after N, restore outstanding publications and reconcile the broker’s open and recently closed orders. Compare event counts, cumulative quantities, active claims and cash. Fence the old writer before a new writer routes. Record recovery epoch, source offsets and operator decisions.

**Concurrent modifications**  Two threads read version 9 with 20 filled. One books another 10 while the other changes the limit. A blind save can restore the old 20. Use an update conditioned on version 9, increment the version and require one affected row. A losing writer reloads and revalidates its command against the newly accepted state.

**Interview follow-up**  Why avoid relying on timestamps for replay order?

Clocks drift and equal timestamps occur. Persist ordering assigned by the authoritative source and explicit dependencies for cross-stream operations.

### Quick revision

Preserve identity, causal order and transactional effects. Reconstruct state before granting routing authority.

### Solved practice

**Snapshot offset 120 holds 300 fills. Events 121 to 123 contain +100 E7, a second delivery of E7 and −50 correction to an earlier fill. Compute the restored total.**

Hint — Count effective changes only.

**Solution**  300 + 100 − 50 = 350. Keep three delivery records and two new economic changes. Confirm that the original corrected trade exists.

**A consumer holds version 20, then receives 22, 21 and 22. Design the behavior for a contiguous delta stream.**

Hint — A later delta can depend on earlier changes.

**Solution**  Hold 22 and request the gap. Apply 21, then 22. Recognize the identical final 22 as a repeat. Compare payloads for collisions and persist each watermark with its state change.

### Five-stage interview · A crash between commit and publication

Try each question aloud before checking the reasoning. Related practice is in Project 02.

#### 1. An OMS has committed a fill. The portfolio screen still shows zero. Where is the boundary?

The authoritative write and the screen’s projection have different completion times. I would identify the execution key and compare the committed order version, fill ledger, publication record and consumer watermark before labeling the fill missing.

#### 2. Which writes belong together?

In one local transaction claim the scoped execution ID, apply quantity and cash deltas, advance the order version and store an outbox event. If a uniqueness conflict occurs, compare the immutable payload. Identical economic facts are a replay. A conflicting price requires investigation.

#### 3. How do you prove the consumer is independent of delivery count?

Deliver a buy of 20 twice and a sell of 5 once. In the same transaction as its projection update, the consumer records each processed event key. Three receipts should produce two effective entries and a net position of 15 from flat.

#### 4. What happens if publication succeeds but marking the outbox sent fails?

The publisher retries and the consumer can see a second copy. Inspect broker acknowledgment, outbox ID and consumer receipt. Keep the duplicate visible in delivery telemetry while suppressing its economic effect. Compare ledger and projection at the same version.

#### 5. Could you move every service into one database instead?

For one team with tight invariants, a shared transaction may simplify recovery. It also couples deployments, access and contention. With independent consumers, choose explicit ownership, bounded projection lag, replay retention and a rebuild test. Never infer venue acceptance from a local commit.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)

---

<a id="ch-04-06"></a>

## 04.06  Trading Business Rules

Configuration is executable business policy. A stale broker map can misroute every new order even when the application binary has not changed.

### Which rule wins when settings disagree?

**Syllabus**  Client-specific configuration · Account restrictions · Broker eligibility · Routing rules · Instrument mapping

Separate mandatory restrictions from overridable defaults. Intersect client, account, instrument, market and broker permissions first. Resolve the exact symbol and route profile effective at release. Apply permitted overrides only inside the resulting set. For example, a client preference for broker X cannot restore it when the account agreement excludes X.

**Rule precedence**  A one-million desk limit and a 200,000 client cap are simultaneous constraints. With usage 600,000 and 185,000 respectively, a 25,000 order fits the desk but breaches the client by 10,000. Evaluate every applicable constraint in its own currency, reserve atomically and record the binding rule ID and version.

**Interview follow-up**  How do you debug one failing account?

Compare a successful order on the same release with the failed order’s resolved rule trace, mapping version and effective dates. A global configuration diff misses account-specific inheritance.

### How should defaults, custom fields and charges be deployed?

**Syllabus**  Custom order fields · Default values · Validation rules · Commission rules · Trading permissions · Configuration precedence

Define type, units, enumerations and conditional presence for custom attributes. A participation input of 10 may mean 10% or a factor of ten. Normalize once. Validate the final message and record whether a value came from the client, a strategy default or a venue override. Apply commissions at the agreed grain, including minimums.

Version rules as a coherent bundle. Test allowed and prohibited combinations, review a sample of resolved routes, release to a controlled subset and retain a rollback version. Reverting settings cannot retract orders already sent.

**Interview follow-up**  What happens to a working order during rollback?

Preserve its resolved mapping for audit. Reassess current safety controls and decide explicitly whether to amend or cancel under the applicable mandate.

### Quick revision

Restrictions bound choices. Defaults fill omissions only after authority and units are established.

### Solved practice

**A 5% cap is stored as 0.05. A bridge divides by 100 again. Explain low execution.**

Hint — Compute the wire value in percentage terms.

**Solution**  0.0005 as a fraction equals 0.05%, one hundredth of target. Compare UI, canonical object and broker echo. Correct one conversion and retest boundary values.

### Further reading

- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)

---

<a id="ch-04-07"></a>

## 04.07  Risk and Compliance

A kill switch can stop further release while outstanding venue orders continue to fill. Build independent evidence for admission, intervention and recovery.

### Which risks belong at each stage?

**Syllabus**  Pre-trade checks · Intraday risk · Post-trade checks · Credit limits · Price collars

Pre-trade controls check authorized client, aggregate credit, size and price reasonableness. For a $50 reference and a symmetric 4% teaching collar, prices from $48 through $52 qualify if endpoints are inclusive. Stop on a stale or invalid reference under the agreed fail-safe policy. Intraday monitoring includes new fills, pending releases, concentration and changing marks. Post-trade checks independently review actual executions and exception handling.

**Test a risk race**  Headroom of 40,000 cannot fund two parallel 30,000 orders. Synchronize the test so both requests reach validation together. Require one durable reservation and one rejection, then retry the first identity. An identical retry must return its earlier decision without consuming another 30,000. Include an unavailable-limit-store test with an explicit hold policy.

**Interview follow-up**  Does an order within the collar satisfy a customer limit?

Both must hold. A $51 buy can pass this collar and violate a $50.50 customer maximum.

### How do you use a kill switch without losing visibility?

**Syllabus**  Order size limits · Restricted lists · Position limits · Kill switches · Override controls · Compliance audit records

Apply restricted lists and directional position limits before routing. Define kill scope by firm, client, strategy or gateway. Block new risk, send authorized cancel requests, keep order reports and reconciliation running, and track confirmed, rejected and unknown cancellations. Risk-reducing actions may require their own protected path.

An override must be permitted by policy, authorized, bounded in time and amount and linked to evidence. Hard legal prohibitions cannot be converted to soft warnings. Preserve initiator, approver, rule, limit, input snapshot and expiry. Verify no alternate route escaped the restriction before controlled reactivation.

**Interview follow-up**  How do US market access rules inform the design?

For covered broker-dealers check SEC Rule 15c3-5, the responsible party and applicable exceptions. Document the control ownership and review process. A client-side warning alone cannot demonstrate broker controls.

### Quick revision

Test that intervention stops new risk and preserves visibility into risk already released.

### Solved practice

**Kill 12 children. Nine cancellations return, two fill completely and one is silent for 200 shares. Is recovery complete?**

Hint — Account for every executed and potentially executable share.

**Solution**  Book the two fills, verify cumulative totals on the nine cancellations and retain up to 200 unknown. Obtain remote confirmation and reconcile before declaring zero working exposure.

### Further reading

- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [SEC — Regulation SHO](https://www.sec.gov/investor/pubs/regsho.htm)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)

---

<a id="ch-04-08"></a>

## 04.08  Position and Portfolio Management

A desk can have enough economic inventory to sell and insufficient settled units to deliver. Name the inventory view before giving a position.

### How do you bridge settled and trade-date positions?

**Syllabus**  Start-of-day positions · Intraday positions · Available positions · Pending transactions · Settled positions

Start with 1,000 settled, a pending purchase of 300 and a pending sale of 100. Trade-date exposure is 1,200. If the firm excludes pending receipts and reserves the sale and an additional live sell of 250, available quantity is 650 before other restrictions. When the 300 settles, settled inventory rises and the pending receipt disappears. Trade-date inventory stays unchanged.

**Project availability separately**  Opening settled stock 100, an unsettled buy 30 and a working sell 20 produce different views. Economic inventory is 130 before the sale fills. A policy reserving only settled stock shows 80 available. On a 12-share fill, reduce the outstanding reservation to eight and recognize the pending delivery. Avoid subtracting the executed 12 twice.

**Interview follow-up**  What causes double counting at start of day?

A carried snapshot may already include yesterday’s trade-date events. Replaying them again without a cutoff adds the same trades twice.

### How do cost, cash and mark reconcile?

**Syllabus**  Average cost · Cash balances · Exposure · Real-time P&L · Position reconciliation

Under simple moving-average accounting, start long 100 at $20 and buy 50 at $23. Total cost $3,150 gives $21 average. Sell 60 at $24, realizing $180. Mark the remaining 90 at $22 for $90 unrealized. Total $270 before fees. Independent check is ending value $1,980 plus sales $1,440 less purchases $1,150 and opening cost $2,000.

Use signed quantities, a reliable mark, multiplier and currency conversion for exposure. Reconcile cash separately by currency and date. Compare positions to custody after adjusting for pending trades, stock loans, transfers and corporate actions. FIFO can change the realized split while leaving total economics unchanged.

**Interview follow-up**  What happens when a sale crosses zero?

Close the existing long first under the accounting method and open a separate short lot for the excess. Avoid averaging positive and negative positions through zero.

### Quick revision

Separate economic, settled, available and reserved inventory. Verify total P&L independently of its accounting split.

### Solved practice

**Mark the remaining 90 at $19 and pay $12 total fees. What changes?**

Hint — Realized gains remain fixed under the assumptions.

**Solution**  Unrealized loss is 90 × $2 = $180. It offsets the realized $180. Net result is −$12. Exposure is $1,710 long.

### Further reading

- [FINRA — Cost basis](https://syndication.finra.org/content/tax-time-topics-cost-basis-what-you-need-know)
- [FINRA — Measuring investment returns](https://syndication.finra.org/content/how-are-your-investments-doing-returns-explained)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-04-09"></a>

## 04.09  System Integration

Different interfaces provide different guarantees. Reconcile each handoff at its real commit point.

### Which interface suits each dependency?

**Syllabus**  FIX gateways · APIs · Database integrations · Message queues · Market data adapters

FIX gateways carry stateful order workflows. An API can accept a command with an idempotency key and return a status resource. A database view supports bounded reads when schema and ownership are explicit. Queues decouple producer and consumer outages but introduce lag, replay and ordering questions. A market data adapter must normalize and sequence updates before a strategy sees them.

**Contract evolution**  An older adapter interprets quantity 250 as shares. A new route accepts it as lots of 100. Type checks still pass and risk is wrong by a factor of 100. Version the unit, multiplier and rounding convention in the interface. A contract test should compare source intent with the actual outbound message and the returning execution.

**Interview follow-up**  Why avoid a reporting job updating order tables directly?

It can bypass business transitions, audit events and reservations. Use an authorized correction workflow and verify projections.

### How do files, drop copies and clearing feeds coexist?

**Syllabus**  File-based interfaces · Drop copies · Clearing interfaces · Reference data services · Downstream reporting systems

Stage file deliveries using completion markers, checksum, schema version and control totals. A drop copy is a separate record of trading activity. Map it to the same economic event as the primary report when the counterparty defines them as copies. Clearing interfaces may net transactions. Match at the declared grain. Version reference data by effective time and pass lineage through downstream reporting.

| Interface | Evidence of progress | Recovery unit |
|---|---|---|
| API | Request key and accepted resource | Original command |
| Queue | Committed consumer offset | Event or partition |
| File | Manifest and accepted rows | File version or failed rows |
| Clearing | Obligation ID and status | Eligible settlement set |

**Interview follow-up**  How should delayed dependencies behave?

Expose age and completeness. Block decisions needing current data while allowing safe read-only functions with a stale label. Preserve queue headroom for fills and cancels.

### Quick revision

Define identity, order, acknowledgment, replay scope and independent reconciliation for every interface.

### Solved practice

**Primary and drop copy each show E8 for 300. Clearing shows a net 200 receipt. Explain one consistent ledger.**

Hint — Look for an offsetting delivery.

**Solution**  One 300 buy copied twice and a separate 100 sale in the same set explain 200 net. Confirm source ID equivalence, the sale and settlement scope before accepting it.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)

---

<a id="ch-04-10"></a>

## 04.10  Production Troubleshooting

Incident triage starts by stating whether additional orders can execute. An apparently stuck order can be safely held, actively working or already complete.

### How do you find the last proven state?

**Syllabus**  Missing orders · Stuck orders · Incorrect order states · Broker connectivity failures

Pick an affected ID and a control on the same route. Trace request authentication, validation, risk hold, dispatch, transport, business response, ledger and UI. A missing outbound record suggests a local boundary. A sent message with sequence gaps requires recovery. A responsive FIX session with business rejects points to permissions or mapping. Confirm whether all brokers, one route or one account is affected.

**Interview follow-up**  When can you tell a trader to retry?

Only after resolving possible remote acceptance and obtaining the authorized retry path. A user-facing timeout is insufficient.

### How do you isolate bad fills or slow processing?

**Syllabus**  Incorrect fills · Position mismatches · Configuration failures · Slow order processing

Compare original execution against parser output, effective ledger, allocation and position delta. For size errors inspect units and corporate-action factors. For a release-specific failure compare configuration revisions. For latency separate queue age, application service time, database wait, remote response and projection delay. Use tail percentiles and comparable traffic classes. A healthy median can hide a hot account.

**Interview follow-up**  What should you preserve before intervention?

Record timestamps with clock basis, IDs, scoped redacted logs, metrics, deployment versions and impact. Avoid losing volatile evidence during a restart.

### When is rebuilding a projection justified?

**Syllabus**  Blotter display discrepancies · Restart recovery · Database and application inconsistencies

If broker and effective ledger agree but one user sees a stale order, compare filters, entitlements, subscription sequence and projection checkpoint. A database replica can lag the primary. A process can advance its in-memory view before commit fails. Recreate the affected view in isolation, compare totals and checkpoints and switch only after approved validation. A ledger error requires upstream correction instead.

**Interview follow-up**  What proves resolution?

Confirm open exposure, order histories, positions, downstream messages and the affected user view. Monitor a subsequent clean interval and document prevention.

### Quick revision

Trace one affected order and one control through each boundary. Fix the earliest divergent state.

### Solved practice

**Broker and primary ledger show 1,000. Two screens show 1,000 and 800. What is the next read-only check?**

Hint — Keep account scope and cutoff constant.

**Solution**  Compare user filters, snapshot sequence and last event consumed. If the second screen is missing only the last 200 event, resynchronize that projection. Replaying the broker trade globally risks duplication.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)

---

<a id="ch-04-11"></a>

## 04.11  Practical Project

Build a single-account teaching OMS for P72 with a separate execution adapter. The smallest useful project must recover from a crash without submitting a second order.

### How do the components fit together?

**Syllabus**  Simulate validation, routing, execution, positions, history, reconciliation and failure recovery.

Expose create, release, cancel, execution and query commands. Store a unique request key, immutable order versions, child reservations, outbox, effective executions and position movements. Route only approved symbol ALD with a whole-share quantity and integer-cent limit. The EMS simulator matches the first 400 at 2,495 cents and the next 600 at 2,500 against parent 1,000. A limit below a resting ask must leave that level untouched.

**Write and replay**  Validate command → Reserve parent → Commit outbox → Simulated EMS → Deduplicate fills → Rebuild positions

~~~text
on_execution(event)
  begin transaction
  verify identity, payload, side, price bound and remaining quantity
  if previously applied with identical economics, return prior result and close transaction
  record unique execution and parent contribution
  append signed position change and notification
  commit before acknowledging delivery
~~~

~~~python
"""Local OMS and execution adapter. In-memory fixture, integer prices in cents."""
import sqlite3
db = sqlite3.connect(':memory:')
db.executescript("""
CREATE TABLE orders (id TEXT PRIMARY KEY, quantity INTEGER, limit_px INTEGER);
CREATE TABLE trades (event TEXT PRIMARY KEY, parent TEXT, qty INTEGER, px INTEGER);
CREATE TABLE outbox (id TEXT PRIMARY KEY, parent TEXT, units INTEGER);
""")

def send(parent, quantity, limit):
    if not all(type(x) is int and x > 0 for x in (quantity,limit)) or limit % 5:
        raise ValueError('whole shares and five-cent ticks required')
    with db:
        db.execute('INSERT INTO orders VALUES (?,?,?)',(parent,quantity,limit))
        db.execute('INSERT INTO outbox VALUES (?,?,?)',('C1',parent,quantity))

def view(parent):
    return db.execute("""SELECT COALESCE(SUM(qty),0),COALESCE(SUM(qty*px),0)
        FROM trades WHERE parent=?""",(parent,)).fetchone()

def capture(event,parent,q,p):
    with db:
        old = db.execute('SELECT parent,qty,px FROM trades WHERE event=?',(event,)).fetchone()
        if old:
            if old != (parent,q,p):
                raise ValueError('conflicting event')
            return 'repeat'
        target,limit = db.execute('SELECT quantity,limit_px FROM orders WHERE id=?',(parent,)).fetchone()
        if q <= 0 or not 0 < p <= limit or view(parent)[0]+q > target:
            raise ValueError('simulated fill outside mandate')
        db.execute('INSERT INTO trades VALUES (?,?,?,?)',(event,parent,q,p))
    return 'applied'

try:
    send('P72',1000,2499)
except ValueError:
    print('Invalid tick rejected')
send('P72',1000,2500)
# The local EMS receives the only outbound slice. No live connection.
child,parent,remaining = db.execute('SELECT * FROM outbox').fetchone()
limit = db.execute('SELECT limit_px FROM orders').fetchone()[0]
for i,(ask,size) in enumerate([(2495,400),(2500,600)],1):
    if ask <= limit and remaining:
        fill = min(remaining,size)
        report = ('E'+str(i),parent,fill,ask)
        print(capture(*report),view(parent))
        remaining -= fill
        if i == 1:
            print('Simulated lost acknowledgment',capture(*report),view(parent))
assert view(parent) == (1000,2498000) and remaining == 0
try:
    capture('E2',parent,601,2500)
except ValueError:
    print('Conflicting payload quarantined')
assert view(parent) == (1000,2498000)
~~~

For an actual unexpected overfill, preserve the external fact, halt further release and reconcile. Rejecting an internal simulation command is different from discarding a confirmed venue trade.

**Interview follow-up**  What should a demonstration include?

Show rejection of a bad tick, a partial execution, a duplicate, a crash after commit and before acknowledgement, then a rebuild from durable history. Compare cash, shares, active reservations and broker totals at each checkpoint.

### Which failure tests distinguish a safe design?

Run two release attempts against the same available parent balance. Only one conflicting reservation can succeed. Interrupt after writing outbound intent, then again after the simulated broker accepts. The first permits dispatch if unsent is proven. The second requires remote lookup. Simulate a lost view update and show that reconstruction repairs it without touching the broker.

| Acceptance test | Expected observable result |
|---|---|
| Second delivery of E2 | Two economic fills and three receipts |
| E2 reused with different amount | Conflict isolated for review |
| Both fills committed | 1,000 shares, 2,498,000 cents and zero live |
| Projection lost | Rebuilt totals match the ledger |

**Interview follow-up**  How would you scale it?

Partition order ownership while coordinating shared credit separately. Measure queue age and recovery time. Use one fenced writer per state partition and preserve durable audit events under failover.

### Quick revision

Demonstrate correctness through fault injection, explicit accounting invariants and an independent external record.

### Solved practice

**Inject a crash after E1 commits. E1 is replayed before E2. State the expected intermediate and final balances.**

Hint — Acknowledge repeats without applying them twice.

**Solution**  After replay there are 400 shares and 998,000 cents gross. After E2 there are 1,000 and 2,498,000 cents. Three deliveries correspond to two executions. Compare the supplied local simulation with these values.

### Further reading

- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
