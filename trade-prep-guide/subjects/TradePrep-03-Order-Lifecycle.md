# TradePrep  /  Order and Trade Lifecycle

Subject 03  •  10 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [03.01  Order Creation](#ch-03-01)

- [03.02  Order Validation](#ch-03-02)

- [03.03  Order Routing](#ch-03-03)

- [03.04  Order States](#ch-03-04)

- [03.05  Execution Processing](#ch-03-05)

- [03.06  Cancellation and Replacement](#ch-03-06)

- [03.07  Post-Trade Lifecycle](#ch-03-07)

- [03.08  Complex Lifecycle Scenarios](#ch-03-08)

- [03.09  Lifecycle Calculations](#ch-03-09)

- [03.10  End-to-End Simulation](#ch-03-10)

---

<a id="ch-03-01"></a>

## 03.01  Order Creation

A portfolio manager wants 2% in Alder by the close. Before transmitting an order, turn that target into an authorized change to a specific portfolio.

### How do you turn a portfolio decision into shares?

**Syllabus**  Portfolio manager instructions · Investment decisions · Order generation

At $10m net assets the target is $200,000. At a planning price of $25 this is 8,000 shares. With 5,000 already held and 1,200 remaining on an existing buy intended for this rebalance, incremental demand is 1,800. Record the decision time and price for later cost analysis. A target weight changes with prices and capital flows. A released share instruction remains fixed until legitimately amended.

**Interview follow-up**  What if a 300-share fill has just arrived?

With a consistent snapshot, holdings rise by 300 and live demand falls by 300. Incremental demand stays 1,800. Reading only one update generates a spurious trade.

### How should a desk accept a basket twice safely?

**Syllabus**  Manual and electronic entry · Basket creation · Order import

Manual tickets need a preview with units and explicit account. An electronic portfolio export needs file identity, version, row count, control totals and stable line IDs. Stage the file, verify schema and account access, resolve every instrument, then commit accepted lines under the agreed atomic or partial acceptance policy. Return a manifest linking each source line to its internal ID.

A basket can be dollar neutral and still expose the fund if only buys import. For paired mandates, block release of the entire set on failure. For independent funds, quarantine bad lines and report accepted ones so the operator can submit only corrections.

**Interview follow-up**  Can identical economics detect a duplicate?

Two funds can intentionally buy identical lots. Use a scoped request key and payload comparison. A reused key with changed economics needs review.

### Which identifiers travel with the ticket?

**Syllabus**  Security identification · Order attributes · Client and account information · Settlement instructions

Resolve ticker, venue, currency, class and dated instrument ID. Store buy/sell, quantity basis, price unit, limit, duration, strategy, restrictions, client, legal entity and account. A custody account can differ from a trading account. Reference an approved settlement instruction version by market and currency. Sending raw bank details from an imported free-text field bypasses those controls.

**Decision chain**  Mandate → Target difference → Staged basket → Authorized ticket → Release

**Interview follow-up**  Why keep the raw input?

It separates upstream intent from defaults and transformations. Restrict access, redact secrets and retain the mapping version so a historical release can be explained.

### Quick revision

Convert intent into an incremental change on a consistent snapshot. Preserve the input, the decision and the authorization separately.

### Solved practice

**Target 6,000 shares. Held 4,800, open buy 500, open sell 200. How much to add if both belong to the strategy?**

Hint — Compute the projected position and verify the two orders really are intended.

**Solution**  Projected position is 5,100, so add 900 buys. If the sell belongs to a different mandate, resolve ownership before netting. If canceled first, confirmed cancellation leaves 700 to add.

### Further reading

- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [SEC Investor.gov — Rebalancing](https://www.investor.gov/introduction-investing/investing-basics/glossary/rebalancing)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-03-02"></a>

## 03.02  Order Validation

A valid number can still be an invalid order. Separate malformed input, an unauthorized instruction and a request that would breach exposure.

### What should fail before reserving risk?

**Syllabus**  Mandatory field validation · Instrument validation · Account validation · Trading permissions · Price and quantity validation

Check message shape, mandatory fields conditional on order type, finite positive quantity and price where required. Resolve the listing as of trade date, open account and entitled user, product, venue and permitted strategy. Validate price scale and currency before looking at a collar. Reject unknowns with stable reason codes. A default account can turn a harmless import error into an unintended trade.

**Interview follow-up**  Why repeat checks after staging?

A security may be restricted or an account disabled before release. Re-evaluate volatile controls using current versions and preserve both evaluations.

### How do tick, lot and restriction checks differ?

**Syllabus**  Tick size · Lot size · Restricted securities

A $0.05 tick admits $10.15 and excludes $10.13. Use integer units after exact decimal parsing and the price band in force. With a strict 100-unit board lot, 250 needs an approved odd-lot path. Silent rounding alters the mandate. A restricted-list rule may forbid increasing risk while permitting an approved reduction. Verify direction at the applicable entity and aggregation level.

**Interview follow-up**  What if rounding a buy up would pass the grid?

It may violate the limit. Return the nearest valid alternatives for authorized selection, recording the original request unchanged.

### How can two passing checks breach a credit limit?

**Syllabus**  Credit limits · Position limits · Notional limits · Fat-finger checks

Use controlled worst-case price × quantity × multiplier × conversion rate. Under a $100,000 cap with $70,000 consumed, two simultaneous $20,000 requests each see $30,000 free. Serialize the compare-and-reserve at the shared risk key or use bounded allocations across workers. Only one fits. Convert reserved exposure to executed exposure on fill without a release gap.

Single-order size and notional guard against magnitude mistakes. A position cap guards aggregate inventory including live claims. A fat-finger collar compares with a reliable, recent reference. An apparently cheap order can reflect a stale pre-split mark. Stop and inspect it.

**Interview follow-up**  Can you release credit on timeout?

A remote order can still trade. Maintain a disputed reservation until reconciliation or an authorized risk decision.

### Which controls depend on business context?

**Syllabus**  Duplicate detection · Short-sale validation · Market session validation

Distinguish a replay from a deliberate second order. Check projected ownership, short-sale marking and applicable borrowing or locate evidence. Apply venue phase, holidays, time zones and instruction eligibility at arrival. A queued pre-open order can be accepted for later release. A closing-only order may miss the auction cutoff while the exchange is open.

**Interview follow-up**  What belongs in the audit record?

Record input, principal, rule revision, market timestamp, limits before and after, result and any approved override. Limit access to sensitive lists.

### Quick revision

Validate units and authority first. Reserve aggregate risk atomically and reconcile uncertain releases.

### Solved practice

**Available credit $12,000. Buy 450 at €24 using $1.10 per euro with a 2% buffer. Is it eligible?**

Hint — Apply FX before comparing with the USD cap.

**Solution**  450 × 24 × 1.10 = $11,880. Buffered risk is $12,117.60, exceeding capacity by $117.60. A lower price or smaller quantity requires authority.

### Further reading

- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [SEC — Regulation SHO](https://www.sec.gov/investor/pubs/regsho.htm)
- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)

---

<a id="ch-03-03"></a>

## 03.03  Order Routing

Routing moves control across systems. A local success can mean that a gateway accepted work while no exchange has yet seen it.

### How does a broker route differ from an internal assignment?

**Syllabus**  Internal routing · Broker selection · Direct market access · Exchange routing

An order management system (OMS) can assign an approved ticket to an internal trader. The execution management system (EMS) chooses an eligible broker or direct market access route. Compare instrument support, available capital, handling style, urgency and total execution cost. A broker may exercise discretion over venues. In direct access, the client controls more of the execution decision while applicable broker risk controls remain.

**Routing authority**  Portfolio instruction → Internal desk → Selected broker → Venue gateway → Matching engine

**Interview follow-up**  Why store the original destination and actual venue?

The broker can route onward. Fees, best execution review and outage scope depend on where each fill actually occurred.

### Where do slicing and venue selection meet?

**Syllabus**  Algorithmic routing · Smart order routing · Parent and child orders

A time algorithm controls when and how much to release. A smart order router compares executable liquidity after price, fees, minimums, latency and fill likelihood. The two can nest. A 20,000-share parent might release 2,000 this minute, divided 1,200 and 800 across venues. Track both child IDs against one release budget. Two acknowledgements do not double available capacity.

**Interview follow-up**  Can two venues show the same economic liquidity?

Yes, related quotes can disappear together. Apply size limits and measure actual fills against the decision snapshot.

### What if the connection drops after a write?

**Syllabus**  Route acknowledgements · Routing failures · Retry considerations

Identify the last proven boundary. A database commit proves intent, a socket write proves local handoff, a broker acceptance proves broker state and a venue acknowledgement identifies the remote order where supplied. Inspect durable outbound records, sequence continuity, rejects, drop copy and supported status inquiry before deciding to retry.

A definitive rejection leaves a different recovery path from an unknown send. Preserve identity on transport replay. A fresh business ID can create another live order. Keep the unresolved slice charged and notify the desk of maximum possible exposure.

**Interview follow-up**  What if the broker has no record?

Verify environment, session, business date, alternate paths, identifier mapping and processing watermark. An incomplete query is weak evidence for resubmission.

### Quick revision

Record ownership, release budgets and the last independently confirmed boundary.

### Solved practice

**A 5,000-share parent has 1,800 filled, 900 confirmed working and 1,200 sent without reply. What is the maximum uncommitted amount?**

Hint — Reserve every child that may still fill.

**Solution**  5,000 − 1,800 − 900 − 1,200 = 1,100. This is an upper bound. Risk policy can freeze the parent until the disputed child is reconciled.

### Further reading

- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-03-04"></a>

## 03.04  Order States

A single status column cannot explain a fill received while a cancellation is pending. Model current execution rights, outstanding requests and effective trades separately.

### When is an order live?

**Syllabus**  Pending New · New · Partially Filled · Filled

Pending New represents acceptance still being decided at a boundary. New communicates acceptance. Partially Filled means an execution occurred with quantity outstanding. Filled means the effective quantity has executed. An aggressive order can receive a trade as its first useful report. Avoid requiring an observed New before recording the economics.

**Interview follow-up**  Why can the UI show pending while the broker shows live?

Its acknowledgement might be in transit or queued. Compare timestamps and store offsets before assigning responsibility.

### Which status wins during a race?

**Syllabus**  Pending Cancel · Cancelled · Pending Replace · Replaced

Pending Cancel and Pending Replace describe unconfirmed requests. A 1,000-share live order can fill 250 during either. A report may communicate a trade event with a pending status under the applicable precedence matrix. Book the 250 and retain the pending action. Canceled confirms withdrawal of remaining quantity. A replace acceptance updates the working version and terms. In modern FIX, Replaced can describe the event while OrdStatus reflects New or Partially Filled.

| Event | Cumulative | Working or potentially working | Request |
|---|---|---|---|
| Accepted | 0 | 1,000 | None |
| Cancel sent | 0 | 1,000 | Open |
| Trade 250 | 250 | 750 | Open |
| Cancel accepted | 250 | 0 | Closed |

**Cancelled versus filled**  A terminal cancellation can show 35 executed and zero working on an order for 50. The other 15 are cancelled. Reconstruct requested = executed + working + removed for this simple chain. Inferring zero executions from zero leaves would discard the booked 35. After a replace, apply the identity to the latest accepted total and preserve the prior versions.

**Interview follow-up**  Does a cancel reject imply a live order?

Check the returned status. A fill may have completed before the cancellation arrived.

### Which resting orders survive overnight?

**Syllabus**  Rejected · Expired · Suspended · Done for Day

Rejected new orders never gain execution authority at the rejecting boundary. Expired indicates the permitted lifetime ended. Suspended indicates a pause governed by the venue. Done for Day can end activity for one session while a multi-day instruction survives. Persist lifetime and business date separately and confirm whether the broker carries or restates orders.

**Interview follow-up**  What if a day order still looks open next morning?

Check session qualification, terminal report delivery and authoritative open orders. Do not blindly create a replacement.

### How should a state machine handle an impossible transition?

**Syllabus**  State transitions · Terminal and nonterminal states · Internal versus external order states

Check actor, order version, event identity and transport continuity. A stale acknowledgement cannot reopen an already filled chain. A genuine correction can amend historical economics even after termination. Keep an append-only exception and quarantine contradictory transitions until independently explained. Terminal describes ordinary execution authority at a given boundary.

**Interview follow-up**  How do you test this?

Replay permutations of pending cancel, partial execution, final cancellation and duplicate delivery. Assert identical economics when causal ordering is restored.

### Quick revision

Record what happened separately from what can still happen. Check status precedence against the agreed FIX version.

### Solved practice

**An order for 600 fills 100. A replacement is requested for 400 total. A further 150 fill before acceptance. Compute the leaves.**

Hint — Replacement quantity here is a total across the chain.

**Solution**  Cumulative is 250. Before acceptance as many as 350 can still execute. After acceptance 400 − 250 = 150 remain. A reject leaves the old terms subject to further fills.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-03-05"></a>

## 03.05  Execution Processing

Three delivery records may contain two economic fills. A good execution pipeline can explain exactly which events changed a position and why.

### What uniquely identifies a trade?

**Syllabus**  Execution acknowledgement · Partial execution · Multiple executions · Execution identifiers · Execution timestamps

An execution report may acknowledge an order without executing anything. For trades, keep venue or broker execution ID within its documented scope, order chain, side, account, instrument, quantity and price. Keep exchange event time, gateway receipt and commit time distinct. Order identifiers may span many partial executions. A matching timestamp and price do not establish identity.

**Interview follow-up**  How do you handle two reports carrying one ID and different payloads?

Inspect declared corrections, identity scope and transport duplicates. Preserve both raw records and quarantine the conflict pending authoritative comparison.

### How do incremental and cumulative fields reconcile?

**Syllabus**  Last quantity · Last price · Cumulative quantity · Leaves quantity · Average price · Execution fees

LastQty and LastPx describe the latest fill. CumQty describes the running effective total. LeavesQty expresses remaining executable quantity under the reported state. AvgPx is usually quantity-weighted across the agreed scope. For 200 at $18 and 300 at $18.10, gross is $9,030 and average $18.06. A 700-share working order leaves 200. A $0.003 fee per share adds $1.50 to purchase cash without changing the reported fill price.

**Interview follow-up**  Can CumQty replace individual trades?

A jump can flag missing fills but cannot reproduce their IDs, timestamps, allocations, fees or later corrections. Recover the details.

### What survives a correction or bust?

**Syllabus**  Out-of-order events · Duplicate executions · Trade corrections · Trade cancellations and busts

Keep an immutable delivery journal and a ledger of effective executions. Apply an event and its duplicate guard in one transaction. Buffer an unresolved reference when a correction arrives before its trade. A correction supersedes the prior economics. A cancellation of a trade reverses those economics, unlike cancellation of an open order.

If the second fill becomes 250 at $18.08, reverse $5,430 and add $4,520. Gross becomes $8,120, quantity 450 and average $18.04444. Recompute fees, account allocations, clearing and risk. Whether 50 shares reopen is a separate order-state decision.

**Interview follow-up**  How would you find a lost publication after commit?

Compare event ID and committed outbox record with downstream checkpoint. Replay idempotently from the first missing event and reconcile against an independent total.

### Quick revision

Apply effective fills exactly once, retain every delivery and propagate corrections to all economic consumers.

### Solved practice

**Following the correction above, bust the first fill. Compute the new economic total and identify the downstream risk.**

Hint — Remove its original quantity and price together.

**Solution**  Only 250 at $18.08 remain, worth $4,520. A consumer still showing 450 is overstated by 200. Check settlement instructions and reallocate before assuming the order can trade again.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-03-06"></a>

## 03.06  Cancellation and Replacement

A trader says “cut it to 400.” Confirm whether 400 is the new total or the desired open amount. The difference is the cumulative fill.

### How does an amendment identify the correct order?

**Syllabus**  Cancellation requests · Replace requests · Original order identifiers · Order version chains

A cancel requests withdrawal. A replace proposes revised terms. In a conventional FIX chain D with ClOrdID A is followed by G with ClOrdID B and OrigClOrdID A. If accepted, a later F uses its own C and ordinarily references B. Retain original chain root, current accepted ID, pending request and broker OrderID separately.

**Interview follow-up**  What if B was rejected?

A ordinarily remains the accepted link. Some profiles permit optimistic chaining or use a different lookup rule. Resolve broker state before referencing B.

### What can still execute while an amendment travels?

**Syllabus**  Pending states · Cancellation rejection · Replacement rejection · Partial fill during cancellation · Fill during replacement

Pending requests preserve uncertainty. Suppose A for 1,000 filled 300 and a new total of 600 is requested. A further 200 at the old price arrives. Accepted replacement leaves 100. Rejection can leave 500 under A. A cancel rejection may report too late to cancel, unknown order or another request pending. It resolves the request only to the extent stated.

**Interview follow-up**  What if cumulative fills reach 650 first?

Do not record negative leaves. The profile may reject the reduction or treat it as removing outstanding interest. Confirm disposition and report the already executed excess over the requested target.

### Why can a price change cost queue priority?

**Syllabus**  Quantity reduction · Replacement price changes · Race conditions · Late acknowledgements

More aggressive pricing changes the level. Size increases can move behind existing interest. A pure reduction may retain priority under some rules. Model the venue-specific acceptance timestamp. A cancel followed by a new order has exposure to both overlapping execution and missed liquidity depending on when it is released. An atomic venue replacement can avoid the gap if supported.

A late acknowledgement carries information about a particular version. Compare its sequence, effective version and executions with the latest accepted transition. Do not roll the entire chain back to the message that happened to arrive last.

**Interview follow-up**  What is a safe default for two rapid edits?

Serialize edits per chain when overlapping requests are unsupported. Revalidate queued intent against the new cumulative quantity and the trader’s original meaning.

### Quick revision

Separate proposed changes from accepted terms. Pending orders retain execution risk and completed trades survive cancellation.

### Solved practice

**An order has 320 executed and the trader wants 180 still open. Encode a total-quantity replace. Another 40 trade in transit. What remains?**

Hint — Fix the original intent at submission.

**Solution**  Request 500 total. After the intervening trade CumQty is 360, leaving 140 if accepted. Automatically increasing total to 540 would require new authority.

**The original total is 800, cumulative fills 350 and a replacement to 500 is rejected. A further 100 trade. Find remaining exposure.**

Hint — Use the last accepted total.

**Solution**  Executed quantity is 450. The original total is still 800, so up to 350 can trade. Treating 500 as accepted would understate outstanding exposure by 300.

### Five-stage interview · A fill crosses a replace request

Try each question aloud before checking the reasoning. Related practice is in Project 06.

#### 1. A buy for 1,000 has filled 300. A replace asks for 600 total. What remains executable?

Until acceptance, the working version can still execute 700. Store 600 as a requested total on a pending version. The desired future leaves are 300 only if the booked cumulative quantity stays at 300.

#### 2. A further 250 trades under the original ID. What changes?

The chain now contains 550 executed. The old version has up to 450 available. Acceptance of a total of 600 would leave 50. Subtract the latest cumulative fill once, regardless of whether the report references the earlier client ID.

#### 3. How do you model the two versions?

Keep a stable parent key, the accepted client ID, a pending request ID, its original-ID link and an immutable execution ledger. Update the accepted version only on authoritative acceptance. Distinguish request rejection from rejection of the original order.

#### 4. What if another 100 trades before acknowledgment?

650 already executed exceeds the requested 600. Hold further routing and resolve the replace response under the agreed venue behavior. Preserve 650 economically. Clamping executions to 600 would manufacture a position break. Reconcile the working total and terminal status.

#### 5. How much risk capacity can be released when the request is sent?

None solely on transmission. Reserve the maximum still executable under the accepted version, include any concurrently live children and release only on verified reductions. This can temporarily restrict trading but bounds the cost of an acknowledgment race.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [Cboe / US equities FIX specification](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-u.s.-equities-fix-specification/)

---

<a id="ch-03-07"></a>

## 03.07  Post-Trade Lifecycle

Execution establishes economics. Post-trade processing decides who owes what, when and through which agent.

### How do you book a block across funds?

**Syllabus**  Trade capture · Booking · Allocation

Capture the broker trade once with its effective execution ID, venue, price, side and currency. Booking records its economic effect. Allocation divides it among approved accounts under a documented rule. A 1,001-share block allocated 60/40 yields 600.6 and 400.4. Largest remainder gives 601 and 400 if the mandate permits it. Reconcile quantity, consideration and separately rounded fees.

**Interview follow-up**  Should you add the block and both allocations to positions?

They are two views of one trade. Post either the block pending allocation or the allocated children at the selected accounting grain. Reverse the suspense balance when transferring.

### What can matching, confirmation and affirmation prove?

**Syllabus**  Confirmation · Affirmation · Matching

Matching compares records such as security, units, money, account, date and place of settlement. Confirmation communicates details. Affirmation indicates agreement under the workflow. Processing can overlap or occur centrally. Two parties agreeing on price can still disagree on settlement date. Prioritize breaks by market deadlines and funding consequences.

**Interview follow-up**  What if one allocation is rejected?

Identify accepted account legs and isolate the exception. A full-file replay can duplicate unchallenged instructions.

### How do gross trades become delivery obligations?

**Syllabus**  Clearing · Netting · Settlement · Custody

Clearing determines obligations and may involve a central counterparty. Netting only combines eligible transactions within a defined set. Buying 1,000 and selling 700 in the same eligible security and settlement set leaves a net receipt of 300. Cash is the difference of actual considerations. A custodian administers assets and settlement instructions. Delivery and payment complete under the relevant system.

**Interview follow-up**  Can the desk net across two funds?

Clearing-member netting does not erase beneficial-owner records. Each fund retains its own allocation, consideration and entitlement.

### How do you close a processing break?

**Syllabus**  Reconciliation · Reporting · Accounting

Reconcile trades, positions and cash separately to independent records at the same cutoff. Identify timing, missing records, duplicated effects and static-data differences. Correct the source and trace the correction through reports and accounting journals. A balanced journal can still reference the wrong fund. Obtain downstream acceptance and preserve the original trail.

**Reconciliation before reporting**  Compare independent execution sets by agreed identity, then quantity, price, account, currency and settlement date. Two equal net totals can hide a missing buy and sell. Match each report to its submission receipt, acceptance or rejection, and any correction version. A successful file transfer alone does not establish acceptance.

**Interview follow-up**  Why review reporting separately?

A submission may have been generated before the correction. Check acceptance, required amendments, deadlines and accountability with the reporting owner.

### Quick revision

Group by the correct legal and operational unit. Acceptance, agreement, clearing and final delivery provide different evidence.

### Solved practice

**Buy 1,000 at $20 and sell 700 at $20.30 in one eligible set. Ignore charges. What settles?**

Hint — Net quantities and cash independently.

**Solution**  Receive 300 shares and pay $20,000 − $14,210 = $5,790. Multiplying the net 300 by either transaction price gives the wrong cash obligation.

### Further reading

- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [DTCC / Continuous Net Settlement](https://www.dtcc.com/products-and-services/clearing-settlement-services/equities-clearing/cns)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)

---

<a id="ch-03-08"></a>

## 03.08  Complex Lifecycle Scenarios

Start an incident with the largest exposure still possible. A silent connection says little about the economic state of a trade.

### What would you do with an unacknowledged order and a disconnected client?

**Syllabus**  Order sent without acknowledgement · Client disconnect during execution · Duplicate client order identifier

Stop automatic rerouting for the disputed quantity. Inspect durable intent, gateway send record, session continuity and broker state. A client disconnect may leave a broker order alive. Even cancel-on-disconnect can be scope-limited and race with trades. Ask for working and executed quantities as of a stated time. Reconcile duplicate client IDs by environment, date, session scope and original payload.

**Interview follow-up**  What can you tell the desk immediately?

State confirmed fills, maximum still live, affected accounts, action restriction and next update time. Never call an order canceled solely because it disappeared locally.

### Can a rejected order already have fills?

**Syllabus**  Partial fill followed by cancellation · Execution received after cancellation request · Order rejected after internal acceptance

Separate internal validation, broker acceptance and venue status. A child can reject after its parent was accepted and a sibling filled. For one accepted 900-share child, a 300 fill followed by cancel request and a late 100 fill means at least 400 executed. Confirm whether the terminal report canceled 500. A new-order rejection on that same executed identity requires investigation of scope and message type.

**Interview follow-up**  What if a terminal cancel appears before the trade locally?

Reconstruct exchange event order, session sequence and terminal CumQty. A delayed delivery can represent a pre-cancel match. Escalate contradictory totals.

### How do you separate a replay from a missing child?

**Syllabus**  Trade correction after end of day · Execution replay after reconnect · Missing child order · Parent and child quantity mismatch

List parent releases and match every child ID to gateway journal, broker responses and effective trades. A reconnect can replay an execution already booked. A stale parent display may have missed an aggregation event. A trade correction after the business cutoff must reference its original date and trigger controlled ledger, allocation and report adjustments. Keep original and processing dates.

**Interview follow-up**  The parent says 600 filled, broker says 850 and the queue is clear. What next?

Join unique external executions to local events, then local events to parent contributions. A message can be committed but mapped to the wrong parent. Queue depth alone cannot locate the 250 difference.

### What should block a restart from releasing fresh orders?

**Syllabus**  Stale order after restart · Unknown final order status · Multi-day orders

Restore durable state and replay the tail. Compare open orders, recent terminal statuses and trades against the remote source at an explicit watermark. A multi-day order may be restated under a new daily ID with cumulative economics spanning days. Resolve carry-forward scope and suspended orders before interpreting absence from a live snapshot. Keep unknowns reserved.

**Interview follow-up**  Why can a new day make a prior replay dangerous?

Some IDs are reused after a session boundary. A calendar-date dedup key built from receipt time can admit yesterday’s trade a second time.

### Quick revision

Bound exposure, reconstruct cause and recover the missing effect at its own boundary. Leave unknown orders explicitly unresolved.

### Solved practice

**A 2,000 parent has 900 confirmed fills and 600 working. A 500 child is missing locally. A broker later reports it filled 200 and canceled 300. Compute the change.**

Hint — Treat the entire missing child as committed until evidence arrives.

**Solution**  Before confirmation there is no free budget. Afterwards 1,100 have filled, 600 work and 300 are uncommitted. The parent’s residual target is 900, of which only 300 could be newly released.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-03-09"></a>

## 03.09  Lifecycle Calculations

Rebuild a lifecycle with signed cash and unsigned order quantities. State whether costs are measured on executed shares or the original investment decision.

### How do you account for a canceled remainder?

**Syllabus**  Weighted average execution price · Filled quantity · Remaining quantity · Cancelled quantity · Gross consideration

Buy 1,200 shares. Execute 300 at $24.90, 500 at $25.10, then cancel the rest. Gross = $7,470 + $12,550 = $20,020. Effective quantity is 800 and average $25.025. Before cancellation 400 can trade. Afterwards leaves are zero and 400 are withdrawn. For this unchanged total, 1,200 = 800 + 400 + 0.

**Interview follow-up**  Why preserve high precision?

Rounding average to $25.03 and multiplying by 800 gives $20,024. Sum exact legs first and apply the contractual rounding policy.

### How do net cash and execution cost differ?

**Syllabus**  Net consideration · Commission · Execution cost

Assume $0.005 per share commission and $2 other charges. Commission is $4 and total fees $6. A buy uses $20,026 cash. An equivalent sale credits $20,014. Against a $25 arrival benchmark the executed buy costs $20 in price plus $6 explicit, or 13 basis points of $20,000 executed reference value.

If the unfilled shares still mattered at $25.20, missed appreciation adds 400 × $0.20 = $80. Full decision shortfall is $106 or 35.33 basis points on $30,000. This assumes decision equals arrival and a specified evaluation mark.

**Interview follow-up**  What reverses on a sell?

Price and opportunity components reverse direction. Positive fees still reduce wealth. A lower sale price is adverse.

### Which independent equations should balance?

**Syllabus**  Position updates · Reconciliation equations

Ending economic position equals starting position plus buys minus sells plus signed transfers and adjustments. Settled position uses completed movements. For each currency, ending cash equals opening cash plus receipts less payments and charges, including relevant income and funding. Compare trade-date receivables with pending instructions before treating a custody difference as a fail.

**Interview follow-up**  Can zero net position prove there are no duplicates?

An extra buy and sell of equal quantity preserve net position and alter turnover, fees and cash. Check gross counts and effective IDs.

### Quick revision

Gross consideration comes from effective legs. Separate residual target, live leaves, canceled quantity and missed opportunity.

### Solved practice

**Start short 200, buy 400 at $9 and 100 at $10. Pay $3 fees. Mark at $9.50. Find ending shares, cash change and P&L on these new fills.**

Hint — Exclude opening inventory P&L from the final calculation.

**Solution**  Ending holdings are +300. Gross purchases are $4,600 and cash decreases by $4,603. The 500 new units are worth $4,750, giving $147 after fees. Total book P&L needs the opening mark.

### Further reading

- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)
- [FINRA — Cost basis](https://syndication.finra.org/content/tax-time-topics-cost-basis-what-you-need-know)
- [FINRA — Measuring investment returns](https://syndication.finra.org/content/how-are-your-investments-doing-returns-explained)

---

<a id="ch-03-10"></a>

## 03.10  End-to-End Simulation

Follow order P72 through a fictional USD equity purchase. Times are UTC on one trading day unless labeled T+1. Pipe-separated FIX fragments omit transport fields and use a readable delimiter.

### Where can you prove intent became a venue order?

**Syllabus**  Portfolio manager instruction · Buy-side OMS · EMS · Broker · Algorithm or execution gateway · Exchange

At 14:30:00.000 the portfolio manager authorizes 1,000 Alder shares limited at $25 for funds A and B. The buy-side OMS commits P72 with a 60/40 allocation. EMS strategy S7 creates child C1. Broker BR links it to B90. Its gateway creates venue reference V18. Each change of namespace needs a durable link.

~~~text
14:30:00.004 OMS  P72  risk=reserved  qty=1000  revision=1
14:30:00.010 EMS  S7   parent=P72     child=C1
14:30:00.014 OUT  35=D|34=78|11=C1|55=ALD|54=1|38=1000|40=2|44=25|59=0|
14:30:00.018 BR   C1 -> B90 -> V18  venue=SIM
14:30:00.021 IN   35=8|34=401|11=C1|37=B90|17=A0|150=0|39=0|14=0|151=1000|
~~~

**Interview follow-up**  Why do the sequence numbers differ?

Outbound and inbound counters advance independently. Broker-to-venue messages belong to another session. Join on business references across boundaries.

### A 400-share fill is followed by a 600-share fill and a replay of the latter. What should each system book?

**Syllabus**  Execution report · OMS and EMS updates

Three deliveries below represent two distinct trades. For this exercise the broker guarantees execution IDs per trading day and order. Record the replay as a delivery with no second economic posting. The EMS and OMS consume the accepted effects independently.

~~~text
14:30:00.024 35=8|34=402|37=B90|17=E1|150=F|39=1|32=400|31=24.95|14=400|151=600|
14:30:00.027 35=8|34=403|37=B90|17=E2|150=F|39=2|32=600|31=25|14=1000|151=0|
14:31:02.100 35=8|34=403|43=Y|37=B90|17=E2|150=F|32=600|31=25|
~~~

| Database record | Business key | Committed content |
|---|---|---|
| order_chain | P72 / C1 / B90 | Filled, 1,000 total, zero open |
| effective_fill | B90 / E1 | 400 × 2,495 cents |
| effective_fill | B90 / E2 | 600 × 2,500 cents |
| position_event | P72 / version 2 | +1,000 cumulative, $24,980 gross |

**Interview follow-up**  What if one system shows 1,600?

Compare applied event IDs and projections. A duplicated final delivery fits the discrepancy but needs proof. Rebuild the affected view under control, without reversing a valid execution.

### How do you close a $24,980 purchase of 1,000 shares split 60/40 on T+1?

**Syllabus**  Allocation · Clearing · Settlement · Reconciliation · Include timestamps, identifiers, FIX messages, logs and database records.

At 14:35 allocate 600 and 400 shares at $24.98. At 15:00 match both instructions. Assume no fees or other trades, one eligible clearing obligation and normal next-business-day settlement. Clearing establishes a net receipt of 1,000 against $24,980. At T+1 15:10 compare custody credits and cash debits with those obligations. Fund A pays $14,988 and B $9,992.

~~~sql
SELECT broker_order, SUM(qty) AS units,
       SUM(qty * price_cents) AS gross_cents
FROM effective_fill
WHERE trade_day = ? AND broker_order = ?
GROUP BY broker_order
~~~

The query assumes a view containing only current effective fills. With this data it returns B90, 1000 and 2498000. Compare the result to an independent broker record at the same cutoff. Joining each fill directly to both allocations would double gross.

**A reconciliation checkpoint**  Build three separate totals from the same event file. The route log measures requests, the execution ledger measures effective fills and clearing measures attributed obligations. With 80 requested, 50 executed and 45 allocated, locate the 5-share break in allocation. Keep the remaining 30 potentially live until terminal status.

**Interview follow-up**  What if fund B has no receipt?

Trace its allocation acceptance, account mapping, instruction status and custody update independently. A fully settled clearing-member obligation can coexist with a fund-level booking break.

### Quick revision

Keep the identity chain from decision to custody. Reconcile every economic effect once at each reporting level.

### Solved practice

**Change E2 to 500 at $25 via a confirmed correction. Reallocate pro rata. What is still unknown?**

Hint — Preserve E1 and remove only 100 units at the price of E2.

**Solution**  Gross $22,480, total 900 and average $24.9777778. A receives 540 for $13,488 and B 360 for $8,992. Check order reopening, funding, settlement and prior reports separately. A correction alone gives no authority to release another 100.

### Further reading

- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
