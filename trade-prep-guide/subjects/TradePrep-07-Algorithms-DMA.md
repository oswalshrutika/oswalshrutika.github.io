# TradePrep  /  Algorithmic Trading and DMA

Subject 07  •  8 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [07.01  Algorithmic Trading Fundamentals](#ch-07-01)

- [07.02  Execution Algorithms](#ch-07-02)

- [07.03  Algorithm Internals](#ch-07-03)

- [07.04  DMA and Sponsored Access](#ch-07-04)

- [07.05  Smart Order Routing](#ch-07-05)

- [07.06  Algo Wheel](#ch-07-06)

- [07.07  Algorithm Troubleshooting](#ch-07-07)

- [07.08  Practical Projects](#ch-07-08)

---

<a id="ch-07-01"></a>

## 07.01  Algorithmic Trading Fundamentals

The investment decision is to buy 100,000 shares. The execution problem is how to obtain them within constraints while controlling the cost of waiting and the cost of taking liquidity.

### How does an execution algorithm differ from an alpha model?

**Syllabus**  Purpose of execution algorithms · Alpha generation versus execution algorithms · Market impact · Opportunity cost

An alpha model estimates a return signal and can influence the desired holding. An execution algorithm implements an authorized order by choosing timing, size and aggressiveness. It can use short-term predictions without permission to change the economic target. Immediate execution consumes depth and can move prices. Waiting risks missing a favorable price or never finishing.

For a buy, a four-cent adverse move on 60,000 unfilled shares creates $2,400 of missed opportunity relative to the original decision if measured at that horizon. Paying an extra cent now on 40,000 costs $400. Compare scenarios over the same target, horizon and probability of completion.

**Interview follow-up**  Is all price movement after a trade impact?

No. Market and sector news, signal and selection effects also move prices. A causal impact claim needs a defensible comparison.

### Which inputs determine execution urgency?

**Syllabus**  Participation · Liquidity · Execution benchmarks

Assess spread, accessible depth, turnover, volatility, time remaining and signal decay. Define participation as own executed volume divided by a specified eligible tape volume. With a 10% inclusive cap and projected 500,000 shares, capacity is roughly 50,000. A 100,000 target is infeasible unless volume increases or constraints change. Raise the conflict early.

Choose arrival, interval VWAP or auction close according to the mandate. Record the benchmark before execution. Include fees, unfilled shares and restrictions in the evaluation.

**Interview follow-up**  Why can a passive strategy look excellent on completed trades?

It may fill only easy orders. Missing the rest creates selection bias. Include intended quantity and terminal marks.

### Quick revision

Execution controls how a mandate is implemented. A low measured spread can coexist with high noncompletion cost.

### Solved practice

**You buy 20,000 at $30.02. Another 10,000 remain at a $30.10 horizon. Decision price $30 and fees $60. Calculate shortfall.**

Hint — Keep filled and missed units separate.

**Solution**  Execution cost $400 plus missed $1,000 and fees $60 gives $1,460. Divide by $900,000 intended notional for 16.22 bp.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)

---

<a id="ch-07-02"></a>

## 07.02  Execution Algorithms

A benchmark defines how a result is judged. A schedule defines when an algorithm tries to trade. The same benchmark can support several schedules.

### How do TWAP, VWAP and POV schedules differ?

**Syllabus**  TWAP · VWAP · Percentage of Volume

Time-weighted execution distributes releases over eligible time. For 12,000 units over four equal windows, TWAP targets 3,000 each. A forecast VWAP schedule with volume weights 10%, 20%, 30%, 40% targets 1,200, 2,400, 3,600 and 4,800. Percentage of volume (POV) adapts to observed eligible turnover. A 10% inclusive target on realized buckets 8k, 40k, 12k and 60k implies 800, 4,000, 1,200 and 6,000 before limits.

**Interview follow-up**  Which finishes when market volume collapses?

A fixed time schedule can continue attempting releases but may have high impact. POV deliberately slows. Neither guarantees fills within a hard price limit.

### What changes under an arrival-price objective or iceberg?

**Syllabus**  Implementation Shortfall · Arrival Price · Iceberg

Implementation-shortfall strategies balance expected impact with exposure to delay, often trading sooner when volatility or urgency rises. An arrival-price objective measures against the observed decision boundary at arrival, excluding earlier decision delay unless added separately. An iceberg is a display technique. It replenishes visible size from reserve under venue rules and can be combined with a scheduling algorithm.

**Interview follow-up**  Why might a repeated visible peak leak information?

Consistent replenishment and timing reveal persistence. Varying sizes can reduce predictability but does not remove execution constraints or queue costs.

### When do you switch between passive, aggressive and auction execution?

**Syllabus**  Liquidity seeking · Passive execution · Aggressive execution · Close and auction algorithms · Adaptive execution

A passive order rests and may save spread but can be adversely selected. An aggressive order crosses for available liquidity. Liquidity-seeking logic checks firm block opportunities while preventing simultaneous overcommitment. A close strategy plans around auction eligibility, order deadlines, imbalance and residual risk. An adaptive strategy changes mode based on lag, spreads, data quality and time remaining within the approved envelope.

**Interview follow-up**  What if the auction is canceled?

Use the documented fallback and escalate unmet exposure. An instruction specifically requiring the close does not imply discretion to trade after hours.

### Quick revision

Match the scheduling rule to the objective. Distinguish displayed size, participation, urgency and price constraints.

### Solved practice

**Volume forecast is 20/30/50 for 10,000 shares. After two windows 4,000 have executed and 600 are live. What is the uncommitted catch-up?**

Hint — Use cumulative target through window two.

**Solution**  Target 5,000 less 4,000 filled and 600 working leaves 400 additional scheduled units. Verify participation, lot and risk limits before release.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)
- [Cboe / US equities FIX specification](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-u.s.-equities-fix-specification/)

---

<a id="ch-07-03"></a>

## 07.03  Algorithm Internals

A scheduler is a feedback loop. Each decision needs the current target, completed quantity, outstanding claims, clock and market quality.

### How do you calculate a release from a cumulative profile?

**Syllabus**  Parent orders · Child orders · Slicing · Scheduling · Volume profiles

For each eligible bucket calculate parent size times cumulative forecast fraction. Subtract effective fills and all live or uncertain child claims. Use a monotone time schedule with explicit auction weights and exclusions. A profile from ordinary days can overstate liquidity on half days or after a halt. Compare forecasts to actual eligible prints without using future volume.

**Execution loop**  Read market and clock → Compute target → Subtract claims → Apply caps → Reserve and submit → Process events

**Slicing without rounding drift**  For seven units over three equal intervals, cumulative integer targets of 2, 4 and 7 imply children of 2, 2 and 3. Rounding each slice to two would lose a unit. Compare target with fills and executable open size before each release. If only lots of five are valid, agree a residual policy before scheduling.

**Interview follow-up**  Why use a cumulative target?

Small rounded slices accumulate tracking error. A cumulative target carries deficits forward while still bounding the parent.

### In which order should constraints apply?

**Syllabus**  Participation limits · Start and end times · Price constraints · Urgency · Minimum and maximum slice sizes · Randomization

Treat the mandate as hard boundaries. Check session, start and end times, data validity, limit and permitted routes. Bound the candidate by parent capacity, participation room and maximum slice. Round down to an allowed lot. If below minimum, defer or use a specifically permitted terminal exception. Urgency can change price aggressiveness inside these bounds. Constrained randomization can vary issue time and size. Keep the decision inputs and random draw for replay.

**Interview follow-up**  What if the scheduled slice is 250, minimum 300 and only 250 remain?

Do not round up into overfill. Apply the approved residual policy or return an exception.

### What happens at cancellation or rescheduling?

**Syllabus**  Residual handling · Cancellation and rescheduling

Freeze future releases first. Track every outstanding child until canceled, filled or reconciled. A replacement schedule starts with the latest confirmed target and existing claims. Recompute the remaining profile over the actual remaining intervals. A pending cancellation still competes for capacity. At expiry report unexecuted quantity explicitly.

**Interview follow-up**  Can a late fill cause a negative catch-up?

Yes. A negative deficit means ahead of schedule or overcommitted. Stop additional release, then distinguish the two using the total parent budget.

### Quick revision

Calculate demand cumulatively and constrain release by every live claim, participation allowance and hard instruction.

### Solved practice

**At 40% of a 20,000 target, 6,400 have filled and 900 work. There is 550 participation room, lot 100 and max slice 600. What can be sent?**

Hint — Take the smallest bound, then floor to the grid.

**Solution**  Schedule deficit is 700. Minimum of 700, 550 and 600 is 550. Release at most 500 assuming price, parent and minimum conditions permit it.

**A parent needs 800 filled by now. It has 500 fills and 120 live. A bucket allows 200 including working quantity. What is safe to add?**

Hint — Take the smaller of schedule headroom and interval headroom.

**Solution**  Schedule headroom is 180. With no other bucket fills, the interval allows 80 more. Send at most 80 after price and risk checks. If any of the 500 fills occurred in the current bucket, recompute the interval budget.

### Five-stage interview · A volume schedule falls behind

Try each question aloud before checking the reasoning. Related practice is in Project 08.

#### 1. How does a forecast VWAP schedule differ from participation?

A forecast allocates a parent across expected volume buckets before trading. Participation responds to observed eligible volume. The forecast can miss an unusual opening surge. Participation can finish short on a quiet day and needs a definition of whether our prints count.

#### 2. Split 1,000 shares using weights 20%, 50%, 30%. The first interval trades only 100 of our shares. What is due next?

Cumulative targets are 200, 700 and 1,000. At the second checkpoint 600 are due, comprising 500 new and 100 behind. Subtract confirmed and still-live quantities separately before routing or the algorithm may resend working shares.

#### 3. A hard cap permits 15% of 2,000 eligible shares and 80 are still working. How much can you send?

The interval budget is 300. Assuming no fills yet in this interval and all 80 live shares count against it, allow at most another 220. Apply price protection and remaining parent risk after this cap. A target deficit grants no override.

#### 4. What if the feed repeats the last volume bucket?

Deduplicate by feed epoch and event identity before accumulating volume. Freeze new participation on a gap. Preserve cancel handling, obtain a consistent snapshot and replay the missing range. Check any excess released quantity against the corrected budget.

#### 5. Should the desk force completion at the close?

Only under an agreed urgency and auction policy. Compare residual opportunity cost with impact and explicit constraints. Report fill rate, implementation shortfall and market-relative VWAP over the same eligible interval. A better average on half the order can conceal poor completion.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-07-04"></a>

## 07.04  DMA and Sponsored Access

A client wants lower latency by sending instructions electronically. First draw which party controls each risk decision before exchange access.

### How do direct market access and sponsored access differ?

**Syllabus**  Direct Market Access · Broker infrastructure · Exchange connectivity · Sponsored access concepts

In a common DMA arrangement the client generates electronic orders through a broker’s infrastructure using the broker’s access. Sponsored arrangements may provide a more direct technical path under a sponsoring member’s access. Legal definitions depend on jurisdiction. Trace session ownership, connectivity, pre-trade enforcement, exchange membership and post-trade responsibility. Physical proximity to the matching engine does not resolve these questions.

**Control before speed**  A sponsored client submits 900 shares with a per-order cap of 1,000 but only 600 of remaining account capacity. The route cannot admit all 900. Authenticate the client, enforce cumulative and order-level controls, and send the decision to the audit stream. A lower-latency path must preserve the same risk invariants.

**Interview follow-up**  How does broker algorithmic execution differ?

The broker’s algorithm can own slicing or venue selection. Under direct access the customer can exert more detailed control over individual orders, subject to all required safeguards.

### What must survive a latency optimization?

**Syllabus**  Risk controls · Pre-trade checks · Latency considerations · Market access regulations

For covered US broker-dealers, review Rule 15c3-5 and the specific control arrangements. Illustrative controls include financial thresholds, erroneous order checks, permission checks, restricted instruments and timely execution reporting. Enforce the approved checks before transmission and document authorization, ownership, monitoring and periodic review. Other jurisdictions have distinct requirements.

Use local validated reference caches, bounded stale-data policies and partitioned processing to reduce overhead. Protect a global credit limit with coordinated reservations. Measure time to reject as well as time to accept under bursts and failover.

**Interview follow-up**  Can you route if a risk dependency times out?

Hold or reject under the approved failure policy. Treat an unavailable mandatory check as unresolved. A latency objective cannot authorize an uncontrolled route.

### Quick revision

Explain access by control ownership and enforced boundaries. Quantify latency without dropping controls.

### Solved practice

**Two gateways each assume the same $1m of spare credit. Each admits $700k. Explain the breach and one solution.**

Hint — The available balance is shared.

**Solution**  Total possible exposure is $1.4m, $400k above the cap. Use serialized reservation or preallocated budgets totaling at most $1m, with safe rebalancing and reconciliation.

### Further reading

- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)

---

<a id="ch-07-05"></a>

## 07.05  Smart Order Routing

The cheapest displayed offer may lose after fees, delays and failed attempts. A router needs both price comparison and a plan for incomplete execution.

### How do you rank executable liquidity?

**Syllabus**  Liquidity aggregation · Venue selection · Price comparison · Fee and rebate considerations · Routing priorities

Normalize symbol, units, currency, timestamp and quantity. Remove inaccessible, stale or ineligible quotes. For a buy compare ask plus taker fees and expected costs under applicable price protections. For a sell compare proceeds net of costs. Passive rebates have a different fill probability. Keep legal and customer constraints ahead of score optimization.

Venue A offers 400 at $20.00 with $0.003 fee. B offers 600 at $20.01 with $0.001 fee. A costs $20.003 per unit and B $20.011. Buying 700 using 400 then 300 costs $14,004.50 all-in. Exclude taxes and fixed charges in this example.

**Sweep or rest**  A buy limit of 10.02 sees 200 offered at 10 and 100 at 10.03. Only 200 are currently eligible. For a 500-share parent, choose whether to rest, reprice within mandate or hold 300 based on urgency and permissions. Never count the same displayed liquidity in both a direct and a consolidated view.

**Interview follow-up**  Can a rebate justify a prohibited route?

No. Eligibility and obligations constrain the decision first. Review fee conflicts and compare realized outcomes for the intended order class.

### How should fragmented execution be recovered?

**Syllabus**  Liquidity fragmentation · Partial execution · Routing failures · Best execution considerations

Parallel sweeps reduce waiting but create competing claims on the parent. Sequential routing reduces overlap and can miss displayed depth. Record child reservations, routing snapshot, decision order and every response. If B fills 100 of its 300 then disconnects, the last 200 may still execute. Reconcile before routing elsewhere. Measure opportunity costs and completion alongside price to support best-execution review.

**Interview follow-up**  How do you diagnose a persistent first-choice venue bias?

Compare eligible candidate sets, tie-break priority, stale feed rates, fees, realized fill probability and selection by size. A fast feed can win a timestamp tie even if later fills disappoint.

### Quick revision

Compare economically executable size under mandatory constraints. Reserve uncertain children and retain decision evidence.

### Solved practice

**For the 700-share example, set a hard $20.00 execution-price cap excluding fees. What is executable?**

Hint — Apply the bound before ranking by all-in cost.

**Solution**  Only A’s 400 are eligible. Gross $8,000 and fee $1.20. The remaining 300 require a permitted passive order or other eligible liquidity.

### Further reading

- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)

---

<a id="ch-07-06"></a>

## 07.06  Algo Wheel

An algo wheel selects an approved broker and strategy for eligible orders. It gives the desk a repeatable way to allocate flow and compare performance.

### What does a 50/30/20 allocation actually guarantee?

**Syllabus**  Purpose · Broker selection · Allocation weights · Eligibility rules · Randomized allocation

Define the measurement unit first, such as eligible parent count, shares or notional. Filter by account, venue, instrument, size, strategy capability and live route status. For a weighted random draw over A, B, C use normalized cumulative weights and log the eligible set and draw. If B is excluded, A has probability 50/70 and C 20/70. A uniform draw of 0.74 therefore selects C. Some mandates require unused weight to remain unallocated instead.

**Interview follow-up**  Will ten eligible orders split exactly five, three and two?

Random draws vary. A deterministic deficit-balancing approach can more tightly target counts but creates predictability and ordering effects. Neither guarantees notional balance.

### How do you tell whether broker A performs better?

**Syllabus**  Strategy selection · Performance evaluation · Transaction cost analysis · Fairness and governance

Compare the same benchmark, horizon, fees and opportunity costs across similar size, spread, liquidity, volatility, urgency and strategy groups. Preserve assignment and override records. Analyze both assigned and completed orders. A broker receiving only liquid names can look better on raw average. Use uncertainty intervals and enough observations before reallocating.

**Fairness and governance**  A 60/40 allocation target applies to the defined eligible population. If B is ineligible for 20 of 100 orders, report both the exclusion count and assignments on the 80 common opportunities. Log policy version, random seed or rotation slot, overrides and outcomes. Compare like-for-like order size and urgency before calling a broker superior.

**Interview follow-up**  How can a trader override distort the comparison?

If hard orders are manually redirected, the completed broker population is selected. Report override rates and compare original assignment with actual routing.

### How do you investigate a wheel that always picks one broker?

**Syllabus**  Configuration · Failure investigation

Read the versioned configuration actually loaded by the decision worker. Compare filter reasons before weights, effective date, health flags and fallback rules. Check unit normalization, cumulative intervals, random initialization and handling of missing configuration. Replay recorded decisions using the stored inputs. If no brokers qualify, return a visible exception rather than invent a route.

**Interview follow-up**  How do you govern changes?

Require documented approval, effective dates, a test population, conflict review and monitoring. Avoid retroactively rewriting assignments.

### Quick revision

Measure selection conditional on eligibility and keep comparable performance cohorts.

### Solved practice

**In 100 orders, B is ineligible for 60. It receives 12 of the other 40 at 30% target. Is it underallocated?**

Hint — Use eligible population and verify weights after filtering.

**Solution**  Twelve is 30% of 40. Comparing with 30% of 100 ignores eligibility. Check other exclusions, overrides and whether the target unit is count or notional.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)

---

<a id="ch-07-07"></a>

## 07.07  Algorithm Troubleshooting

A client expects 10% participation and sees a stopped parent. Reconstruct the inputs the algorithm actually consumed before changing a parameter.

### Why can a parent be accepted with no children?

**Syllabus**  Parent accepted but child orders missing · Incorrect participation rate · Unexpected aggressive execution · Algorithm stopped before completion

Acceptance validates the mandate. Scheduling may wait for start, eligible volume, minimum slice, limit compliance, broker readiness or market reopening. Capture time zone, next timer, profile bucket, observed volume, fills, reservations and reason for zero release. Inspect changes in urgency or catch-up logic if the algorithm suddenly crosses spreads. A stop may result from end time, a loss limit, completion tolerance or a rejected route.

**Interview follow-up**  What makes a participation calculation misleading?

Comparing volume including auctions with a strategy excluding auctions, measuring child submissions instead of fills, or using exchange-local tape for a consolidated target.

### How do you separate a data fault from a broker rejection?

**Syllabus**  Market data dependency failure · Incorrect volume profile · Broker rejection

Trace the last good price and volume sequence, session phase and profile version. A feed gap should invalidate dependent scheduling inputs. A wrong half-day profile can suppress or accelerate trades even with live quotes. If a child was actually sent, correlate broker reject, unsupported parameter or throttle with the original payload. Stop repeated invalid submissions and decide on approved fallback.

**Interview follow-up**  Can you backfill missed volume and immediately catch up?

Reconcile the feed and work out current constraints first. A historical backlog could otherwise create a burst exceeding the real-time cap.

### What if aggregate execution exceeds target?

**Syllabus**  Over-execution · Unfilled residuals · Time-zone configuration errors

Freeze release, reconcile each child’s executions with the broker and separate replay effects from distinct trades. Check overlapping cancels, failover ownership and parent reservations. Escalate actual excess to the desk and risk. For a positive residual inspect expiry, lot minimum, hard price limits and accepted end time in the correct local zone. Do not reclassify residuals as completed fills.

**Interview follow-up**  Which UTC scheduling bug is easy to miss?

A fixed UTC start copied across a daylight-saving transition can release one hour early or late. Use named-zone calendars and record the resolved instant.

### Quick revision

Reconstruct the last decision cycle from schedule, market health, constraints, broker responses and reservations.

### Solved practice

**An algorithm reports 10% on 8,000 fills while the desk sees 100,000 shares of volume. Reconcile the denominator.**

Hint — Infer eligible volume.

**Solution**  8,000 / 0.10 = 80,000. Check whether 20,000 auction, off-session or ineligible prints were excluded. On the full tape the same fills represent 8%.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-07-08"></a>

## 07.08  Practical Projects

Compare schedules on one deterministic tape. Keep target quantity, simulated fills and the execution benchmark in separate columns.

### What should three execution schedules produce?

**Syllabus**  TWAP simulator · VWAP calculator · POV execution simulator

Buy 1,000 shares over four windows at prices 10, 11, 10, 12. Volumes are 1,000, 2,000, 3,000 and 4,000. TWAP targets 250 per window. A prior forecast of 20/30/30/20 targets 200, 300, 300, 200. A 10% inclusive participation rule targets 100, 200, 300, 400 after observing each bucket. Model instantaneous end-of-window fills only for this comparison. Real fills would face latency and depth.

**A control experiment**  Replay one immutable tape through each policy with equal size, start time, limit and fee model. Freeze the forecast before the first decision. Change only volume for the next run and explain any difference in fill rate. A static tape does not respond to your own impact. Test sensitivity to a worse execution price separately.

**Interview follow-up**  What is the benchmark?

Observed VWAP = (10,000 + 22,000 + 30,000 + 48,000) / 10,000 = $11. The time average of the four equal-length prices is $10.75. Do not give the forecast algorithm future volume.

### How can one simulation test both the wheel and the router?

**Syllabus**  Broker allocation simulator · Smart order router · Algo-Wheel configuration case study · Execution quality report

Select a broker once per parent from eligible normalized weights. Send each scheduled slice to a price-constrained router using simulated depth. Record offered, attempted, executed, withdrawn and uncertain quantities. Aggregate gross, fees, participation, completion and costs versus arrival and VWAP. The program below keeps allocation, scheduling and routing independent so each can be changed and retested.

~~~python
"""Deterministic execution examples. Equity prices below are in cents."""
from random import Random

def allocate(total, weights):
    if total < 0 or any(x < 0 for x in weights) or not sum(weights):
        raise ValueError('invalid schedule')
    before = cumulative = 0
    for w in weights:
        cumulative += w
        target = total * cumulative // sum(weights)
        yield target - before
        before = target

prices, tape = [1000,1100,1000,1200], [1000,2000,3000,4000]
for label, size in [('TWAP', list(allocate(1000,[1]*4))),
                    ('Forecast', list(allocate(1000,[2,3,3,2]))),
                    ('POV', [v//10 for v in tape])]:
    assert sum(size) == 1000
    print(label, size, sum(p*q for p,q in zip(prices,size))/sum(size)/100)
rng = Random(7)
eligible = {'A':50, 'C':20}
assigned = rng.choices(list(eligible), weights=list(eligible.values()), k=1000)
print('Assignments', {k:assigned.count(k) for k in eligible})
assert 'B' not in assigned

def route(qty, limit, offers):
    # One buy, fees in tenths of a cent, no hidden size or partial failures.
    gross = fees = 0
    for px, fee, available in sorted(offers, key=lambda x:10*x[0]+x[1]):
        if px > limit or qty == 0:
            continue
        fill = min(available, qty)
        gross += fill*px
        fees += fill*fee
        qty -= fill
    return gross*10 + fees, qty
offers = [(2000,3,400),(2001,1,600)]
assert route(700,2001,offers) == (14004500,0)
assert route(700,2000,offers) == (8001200,300)
print('Cost in USD, unfilled', route(700,2001,offers)[0]/1000, 0)
~~~

**Interview follow-up**  What would make this experiment unsuitable as performance evidence?

It assumes known bucket prices, no endogenous impact and simple fills. A credible backtest needs chronological data, queue and latency assumptions, realistic volume eligibility and out-of-sample testing.

### Quick revision

Test constraints and accounting before comparing performance. A deterministic exercise is a correctness check.

### Solved practice

**Compute the forecast schedule’s average and compare to market VWAP before fees.**

Hint — Weight prices by planned executed amounts.

**Solution**  Gross = 2,000 + 3,300 + 3,000 + 2,400 = $10,700, average $10.70. The buy beats $11 by $300 on 1,000 shares under the stated assumptions.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
