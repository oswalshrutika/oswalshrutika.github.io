# TradePrep  /  Front, Middle and Back Office

Subject 08  •  8 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [08.01–05  Front office and desk workflow](#ch-08-01)

- [08.06–10  Middle-office control, risk and P&L](#ch-08-06)

- [08.11–14  Enrichment, allocation and agreement](#ch-08-11)

- [08.15–19  Back office, clearing and netting](#ch-08-15)

- [08.20–26  Settlement, custody and linked transfers](#ch-08-20)

- [08.27–31  Fails and three-way reconciliation](#ch-08-27)

- [08.32–36  Reporting, accounting and daily controls](#ch-08-32)

- [08.37–38  Cross-asset settlement incident](#ch-08-37)

---

<a id="ch-08-01"></a>

## 08.01–05  Front office and desk workflow

One investment decision can pass through several desks. Define each role by the decision it can authorize and the record it must leave.

### What does the front office own?

**Syllabus**  08.01  Front-office responsibilities · 08.02  Portfolio management

Portfolio management translates investment objectives into positions within mandate, concentration, liquidity and cash limits. The front office takes investment and execution decisions and communicates with clients under its permissions. A PM targeting 3% of a $20m fund wants $600,000 of exposure. At $30 that is 20,000 shares. With 16,000 held and no working orders, the proposed change is 4,000. Confirm currency, available cash and risk before release.

**The front-office record**  A dealer sends 500, receives 300 and has 200 still working. The execution blotter should contain 300, while risk may reserve up to 500 including live exposure. Compare both with the parent’s mandate and broker status. The middle office needs immutable execution evidence even when the screen later displays a corrected total.

**Interview follow-up**  Why save the decision timestamp?

It anchors the intended portfolio and decision benchmark. Delays between approval and execution can materially affect cost attribution.

### How do sales, trading and execution management hand off?

**Syllabus**  08.03  Sales and trading · 08.04  Execution management · 08.05  Trading desk workflows

Sales captures the client request and handling constraints. Trading decides how to obtain liquidity or quote as principal within authority. Execution management supervises electronic routing, broker choice, live quantity, price constraints, exceptions and fills. The exact division varies between a fund and a dealer.

**Desk sequence**  Target change → Compliance and risk → Trader acceptance → Route → Fills → Recap and handover

At handover communicate residual quantity, potentially live children, pending changes, restrictions, owner and next deadline. A verbal instruction should be captured in the approved record before anyone treats it as a changed mandate.

**Interview follow-up**  Who can change a client limit?

Only an authorized decision maker under the applicable agreement. Support can establish the recorded instruction and route state without making the investment decision.

### Quick revision

Distinguish investment intent, client communication, execution discretion and ownership of outstanding risk.

### Solved practice

**Of 4,000 shares, 2,700 filled and 800 are live. What goes into handover?**

Hint — Separate residual from free capacity.

**Solution**  Residual target is 1,300. Only 500 are uncommitted. Include working IDs, price, expiry, pending actions, latest reconciled fill and named owner.

### Further reading

- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)

---

<a id="ch-08-06"></a>

## 08.06–10  Middle-office control, risk and P&L

A profitable screen can hide a missing trade, wrong currency or stale price. Independent control begins with positions and marks that can be reproduced.

### What does the middle office validate?

**Syllabus**  08.06  Middle-office responsibilities · 08.07  Trade validation · 08.08  Position management

Check security, version, side, trade date, quantity, price unit, capacity, account and settlement economics against independent evidence. Identify abandoned or duplicated trades and unresolved allocations. Carry the opening position forward using effective trades and non-trade movements. Maintain economic and settled views with clear cutoffs. Separate review from the trader’s own booking where the control design requires independence.

**Independent P&L**  An opening holding of 100 marked from 40 to 42 contributes 200. A further 20 bought at 41 contribute 20 at the same close. Less 3 fees gives 217. Break this result into opening inventory, intraday trading, fees and any FX effect so a discrepancy can be assigned to a specific feed or ledger.

**Interview follow-up**  What makes a position check independent?

A second screen reading the same projection reproduces its defects. Compare with broker, clearing, custody or independently built event evidence at a compatible level.

### How do you explain a daily P&L break?

**Syllabus**  08.09  Risk management · 08.10  Profit and loss control

For a simple long asset, use closing market value minus opening value plus sales minus purchases plus income less costs. Start 100 at $20, buy 40 at $21 and close 140 at $22. P&L = 3,080 − 2,000 − 840 = $240. The opening units contributed $200 and new units $40. With $8 fees net is $232.

Separate market factor moves, trading, financing, FX, fees and residual. Monitor concentrations, sensitivities, scenario losses and limit exceptions. Verify a surprising P&L using independent marks and trade completeness before attributing it to market risk.

**Interview follow-up**  What if the close is stale?

Flag the valuation exception, use only an approved fallback and disclose the impact. Recalculate risk and P&L after an accepted mark arrives.

### Quick revision

Reconcile positions and marks before attributing residual P&L to trading skill or risk.

### Solved practice

**Another system shows $92 after fees for the same position. What one-dollar difference explains it?**

Hint — Calculate the P&L gap per closing unit.

**Solution**  $232 − $92 = $140. With 140 units, a $1 lower closing mark explains it. Verify timestamps, currency and source before changing any marks.

### Further reading

- [Basel Committee — Market risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/10/inforce/2023-01-01/published/2020-03-27)
- [FINRA — Measuring investment returns](https://syndication.finra.org/content/how-are-your-investments-doing-returns-explained)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-08-11"></a>

## 08.11–14  Enrichment, allocation and agreement

A matched block can still fail at fund level. Each account needs its own quantity, consideration and deliverable instructions.

### How do you enrich and allocate without losing conservation?

**Syllabus**  08.11  Trade enrichment · 08.12  Allocation

Enrichment attaches effective reference information such as security identifier, settlement date, account, market, price basis, fee and standing instructions. Retain the source versions. Allocate under a predetermined method. On 1,003 shares at 50/30/20, raw quantities are 501.5, 300.9 and 200.6. Flooring gives 1,001. Assign the remaining two to the largest remainders for 501, 301 and 201 where permitted.

**Interview follow-up**  How do fees complicate this?

Rounding each account independently can add or lose a cent. Apply the approved remainder policy and reconcile total consideration, tax and fee separately.

### What is the difference between matching, confirmation and affirmation?

**Syllabus**  08.13  Trade matching · 08.14  Confirmation and affirmation

Matching compares counterparties’ records with tolerances. A confirmation records the detailed trade terms. Affirmation indicates agreement by the relevant party under the workflow. Central matching can combine steps. A matching tolerance can accept a small cash rounding difference but should not hide a wrong account or currency. Resolve breaks by deadline and do not mark settlement complete merely because both sides agree.

**Interview follow-up**  Why is same-day allocation important in shorter cycles?

Custodians need time to match, arrange currency and borrow securities. Regulatory timing and infrastructure cutoffs are distinct. Check the agreement and market scope.

### Quick revision

Conserve the block across accounts, then confirm terms and trace each instruction.

### Solved practice

**Two records match quantity and price but one names T+1 and the other T+2. What should be investigated?**

Hint — Compare trading and settlement calendars.

**Solution**  Confirm product, market link, governing cycle, special trade terms and both date calendars. Correct the responsible source and verify renewed agreement before delivery.

**Allocate 17 units in a 60/40 split under largest remainders and distribute 0.17 commission at one cent per unit.**

Hint — Start with the floor of each exact entitlement.

**Solution**  Exact entitlements are 10.2 and 6.8. Floors sum to 16. The second account has the larger remainder and gets the final unit. Final quantities are 10 and 7 with commission 0.10 and 0.07.

### Five-stage interview · A block trade balances in shares but fails allocation

Try each question aloud before checking the reasoning. Related practice is in Project 16.

#### 1. A desk buys 101 shares at 25.02 for two equal accounts. Why is allocation a separate control?

The broker execution establishes the block obligation. Allocation determines which accounts receive inventory and owe cash. Settlement instructions, account permissions and rounding rules can fail even when the block quantity and average price are correct.

#### 2. How do you divide the trade into whole shares?

Apply the approved residual policy. If A receives 51 and B receives 50, their gross amounts are 1,276.02 and 1,251.00. The sum equals 2,527.02. Document why A received the odd share and test fairness across repeated blocks.

#### 3. A commission of 1.01 applies. What must balance?

With one cent per share assign 0.51 and 0.50. Net buyer payments are 1,276.53 and 1,251.50, totaling 2,528.03. Represent minor units exactly. For a proportional remainder assign residual cents deterministically under the allocation policy.

#### 4. B has an expired settlement instruction. Do you reroute its shares to A?

Hold B’s instruction, validate the effective date and request authorized standing data through the agreed channel. Preserve the economic allocation. Establish whether A may settle independently and monitor both the matching deadline and available funding.

#### 5. Which checks should block release?

Require account eligibility, block-to-allocation conservation, independent instruction matching and sufficient settlement resources. Netting reduces transfers but can conceal incorrect individual allocations. Compare gross allocations first, then prove the net instructions and final custodian movement.

### Further reading

- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [DTCC / Continuous Net Settlement](https://www.dtcc.com/products-and-services/clearing-settlement-services/equities-clearing/cns)

---

<a id="ch-08-15"></a>

## 08.15–19  Back office, clearing and netting

Clearing determines the obligations that remain after a trade. Settlement performs the transfers. A central counterparty changes whom each member faces.

### What do the back office and clearing service each do?

**Syllabus**  08.15  Back-office responsibilities · 08.16  Clearing · 08.17  Central counterparty clearing

The back office prepares settlement instructions, arranges stock and funding, tracks confirmations, handles fails and reconciles custody and cash. A clearing service validates eligible trades, determines obligations and applies the relevant risk arrangements. A central counterparty (CCP) interposes itself between participants under its rules. Margin, default resources and membership requirements manage risk. Clearing does not eliminate liquidity needs or all counterparty exposure.

**Interview follow-up**  Does every broker trade face a CCP?

No. Product eligibility, market, clearing requirement, acceptance and clearing-member arrangements matter. Distinguish the fund’s broker relationship from a member’s CCP relationship.

### How do novation and netting change a ledger?

**Syllabus**  08.18  Novation · 08.19  Bilateral and multilateral netting

Under novation a qualifying original contract is replaced by contracts with the CCP at the specified acceptance point. Some systems use open offer instead. Under bilateral netting A owing B 100 and B owing A 60 leaves A owing B 40. Add C owing A 30 and B owing C 30. In one legally eligible multilateral set A pays 10, B receives 10 and C is flat.

Gross principal movement was 220. Bilateral net flows sum to 100 and multilateral payment is 10. Original contracts and client allocations still require traceability. Distinct settlement dates, currencies or legal sets can prohibit combining them.

**Interview follow-up**  Why can multilateral netting concentrate risk?

Participants depend on the shared infrastructure’s liquidity and default procedures. A smaller final payment does not remove intraday or replacement-cost risk.

### Quick revision

Identify the legal counterparty, acceptance point and eligible netting set. Reconcile gross contracts to net obligations.

### Solved practice

**If C’s two obligations settle tomorrow and A/B settle today, how much must A fund today?**

Hint — Do not combine value dates.

**Solution**  Today A pays B 40 after bilateral offset. Tomorrow the two separately due flows remain. A future receipt cannot fund today unless separate financing is arranged.

### Further reading

- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [DTCC / Continuous Net Settlement](https://www.dtcc.com/products-and-services/clearing-settlement-services/equities-clearing/cns)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-08-20"></a>

## 08.20–26  Settlement, custody and linked transfers

Follow both legs to legal finality. An account debit, a matched instruction and an irrevocable transfer are different observations.

### How do DvP and PvP reduce principal risk?

**Syllabus**  08.20  Settlement · 08.21  Delivery versus payment · 08.22  Payment versus payment

Delivery versus payment (DvP) links final delivery of securities to final payment. Payment versus payment (PvP) links final payment of one currency to final payment of the other. Gross or net processing can change liquidity requirements. If one participant lacks cash, the protected transfer can remain incomplete, still creating replacement-cost and liquidity exposure.

For a EUR 1m purchase against USD 1.1m, paying USD irrevocably while EUR remains uncertain creates principal risk on the paid leg. An eligible PvP arrangement makes completion conditional on the corresponding transfer.

**Interview follow-up**  Can two simultaneous outbound messages achieve PvP?

No. Independent queues can fail after one side becomes irrevocable. Conditional finality must be enforced by the settlement arrangement.

### How do custodians differ from depositories?

**Syllabus**  08.23  Custody · 08.24  Depositories

A custodian services client safekeeping, instructions, asset servicing and records. A central securities depository (CSD) maintains securities accounts and centralized infrastructure for book-entry holdings and transfers according to market arrangements. An investor may hold through a custodian, subcustodian and omnibus account. A depository total can agree while two beneficial owners are swapped.

**Interview follow-up**  How do you localize this discrepancy?

Compare each level at the same cutoff. If omnibus totals match, reconcile client subledgers, pending allocations and transfers within the custodian.

### How do you validate standing settlement instructions?

**Syllabus**  08.25  Standing settlement instructions · 08.26  Cash and securities movements

Resolve effective-dated SSIs by legal entity, currency, place of settlement, agent and security class. Verify changes through approved channels with independent review. Generate a receive-against-payment or deliver-against-payment instruction and track both security and cash statuses. Handle partial deliveries at their actual amounts, including charges and cash rounding.

**Interview follow-up**  Why keep the historical SSI version?

Rebuilding an old instruction from today’s account data can conceal the actual mismatch or misdirect a correction.

### Quick revision

Link the correct accounts, transfer conditions and final statuses on both legs.

### Solved practice

**Of 1,000 units at $15, 700 settle DvP. What remains?**

Hint — Ignore fees and assume proportionate settlement.

**Solution**  Received 700 for $10,500. Pending 300 against $4,500. Leave the confirmed leg intact and investigate only the residual.

### Further reading

- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-08-27"></a>

## 08.27–31  Fails and three-way reconciliation

Use the grain of each independent record. A broker trade, a securities position and a cash statement answer different questions.

### What causes a settlement fail and what follows?

**Syllabus**  08.27  Settlement failures · 08.28  Buy-ins and penalties

Separate unmatched terms, late instruction, missing stock, insufficient funds, local restriction and delayed status. Compare contractual due time with market calendar and actual settlement. Escalate by exposure and next cutoff. An approved borrow, corrected instruction or permitted partial may reduce the fail. A buy-in can source replacement securities under applicable rules. Penalties, eligibility, timing and cost allocation vary by market and agreement.

**Find the unmatched leg**  A trade requires 1,000 shares against 30,000 cash. If custody shows 600 and 18,000 settled, verify that partial settlement was allowed. The remaining 400 and 12,000 form the outstanding pair. Check instruction status and funding at the same cutoff. A cash debit alone cannot prove delivery of the securities.

**Interview follow-up**  Why not resubmit an unmatched instruction immediately?

The original may still match later. Establish cancel or amendment status and linked references before creating another obligation.

### How do trade, position and cash reconciliation differ?

**Syllabus**  08.29  Trade reconciliation · 08.30  Position reconciliation · 08.31  Cash reconciliation

Trade reconciliation compares effective execution IDs, economics and corrections. Position reconciliation rolls opening balances through buys, sales, transfers, corporate actions and loans. Cash reconciliation compares opening money, signed settled consideration, fees, interest, FX and distributions by currency and value date. Use a full comparison retaining unmatched records on both sides. Aggregate many-to-many relationships before joining.

| Observation | First hypothesis | Discriminating evidence |
|---|---|---|
| Same position, extra turnover | Offsetting duplicate trades | Gross trade IDs and fees |
| Trades match, stock differs | Partial delivery or transfer | Pending movements and settlement status |
| Stock agrees, cash differs | Fees, FX or timing | Value-dated statement and fee basis |

**Interview follow-up**  When is a tolerance valid?

Only for defined rounding or approved immaterial differences with reason codes, aggregate monitoring and aging. A systematic small discrepancy can reveal a wrong conversion.

### Quick revision

Resolve the earliest unexplained difference. Record the outstanding amount, age, owner, evidence and next cutoff.

### Solved practice

**Opening cash $10,000, settled buy $3,000, sale $700, fees $8 and income $12. Statement $7,692. Find the break.**

Hint — Compare with and without the expected distribution.

**Solution**  Expected $7,704. Statement is $12 lower and exactly matches the balance without income. Verify payment status and withholding before booking a correction.

### Further reading

- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [DTCC / Continuous Net Settlement](https://www.dtcc.com/products-and-services/clearing-settlement-services/equities-clearing/cns)

---

<a id="ch-08-32"></a>

## 08.32–36  Reporting, accounting and daily controls

Each downstream process needs a population, cutoff and proof of completion. A successful file transfer says little about whether all eligible trades were accepted.

### How should regulatory and accounting interfaces differ?

**Syllabus**  08.32  Regulatory reporting · 08.33  Accounting interfaces

Determine reporting scope by jurisdiction, instrument, entity, effective rule and responsible party. Record qualifying events, required fields, submission IDs, acknowledgments, rejects, amendments and deadlines. For a concrete European reference, examine MiFIR Article 26 and applicable technical rules. Do not assume one reporting obligation applies to every account.

Under a simple trade-date accounting example a $5,000 purchase debits securities and credits a payable. Settlement debits the payable and credits cash. Keep journal source references, balancing controls, reversals and accounting dates. Applicable accounting policy determines recognition and fee treatment.

**Interview follow-up**  Why reconcile balanced postings?

A debit and credit can balance while both reference the wrong currency, account or period. Compare the economic source and subledger with the general ledger.

### What do STP, end of day and start of day have in common?

**Syllabus**  08.34  Straight-Through Processing · 08.35  End-of-day processing · 08.36  Start-of-day processing

Straight-through processing automates handoffs with controlled exception queues. Measure the proportion processed without manual repair alongside rejects, aged exceptions and incorrect automatic matches. At end of day establish a watermark, ingest late trades under policy, reconcile exposures and net obligations, value positions, review submissions, checkpoint and sign off unresolved items. Keep reruns idempotent.

Start of day imports authorized opening balances, carries working orders, applies dated reference changes, checks calendars, funding and connectivity, and verifies prior exceptions. For continuous markets define an accounting boundary without stopping event intake.

**Interview follow-up**  What if a correction crosses a closed period?

Retain original effective date and arrival date. Follow controlled reopen or current-period adjustment policy. Reconcile corrected reports and preserve the prior submitted version.

### Quick revision

Record completion at every consumer, make reruns safe and reconcile the next opening to the previous close.

### Solved practice

**1,000 eligible trades, 980 automatically processed, 15 manual and five pending. Estimate STP and completeness.**

Hint — Use all eligible trades as denominator.

**Solution**  STP is 98%. Completion is 99.5% if the 15 repairs were accepted. Five still need ownership. Excluding them from the denominator overstates completion.

### Further reading

- [ESMA — MiFIR, Article 26](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifir/article-26-obligation-report-transactions)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)

---

<a id="ch-08-37"></a>

## 08.37–38  Cross-asset settlement incident

A global fund buys stock, funds the trade through FX and hedges its index exposure. The hedge succeeds, yet the stock fails to settle.

### Which obligations differ across products?

**Syllabus**  08.37  Cross-asset post-trade differences

| Product | Obligation | Evidence that matters |
|---|---|---|
| Cash equity | Units against consideration | Allocation, settlement date and custodian movement |
| Bond | Principal units and full price | Accrual, denomination, coupon rights and cash |
| Futures | Daily variation and possible expiry delivery | Clearing statement, multiplier and contract month |
| Option | Premium and possible exercise or assignment | Exercise cutoff, settlement type and deliverable |
| FX | Two value-dated currency legs | Calendar, payment status and PvP eligibility |
| Swap | Scheduled net flows and collateral | Fixings, accruals and collateral statements |

A portfolio can be economically hedged while liquidity is trapped in another currency or account. Match obligations by legal entity, amount, currency and time. A futures gain in a margin account may not be withdrawable before the custodian’s deadline.

**Interview follow-up**  Which risk is easy to omit when comparing a future with cash stock?

Daily variation can create urgent funding needs even when the hedge works over the full horizon.

### How would you reconstruct a fully matched trade that failed?

**Syllabus**  08.38  Complete post-trade failure case study

On Monday fund A buys 10,000 shares at $40 for Tuesday settlement. The allocation matches at 16:10. An FX purchase of $400,000 was booked for Wednesday. Tuesday opening available USD is $100,000 with no approved overdraft or other flows. The custodian reports insufficient funds on the full DvP instruction. There is a $300,000 Tuesday funding gap despite matched equity economics.

Verify live cash, other reservations, FX confirmation, instruction status and local cutoff. Escalate to treasury, settlements, trading and risk with the uncovered amount. Seek authorized funding or a permitted change to FX value date. Protect against double funding on Wednesday. If the deadline passes, track the fail, exposure, market-specific consequences and revised delivery status.

After settlement prove 10,000 shares received and $400,000 principal paid once. Reconcile any FX changes, financing costs and residual cash. Add a pre-release check comparing settlement calendars and available funding at each cutoff.

**Interview follow-up**  What should an interviewer hear about ownership?

Name who validated the evidence, who could authorize funding and who confirmed final settlement. Present the case as a simulation unless describing independently verified experience.

### Quick revision

Reconcile the date, currency and availability of cash to the actual obligation. Economic hedging does not guarantee settlement liquidity.

### Solved practice

**Suppose Tuesday settles 2,000 shares for $80,000 instead. What is left uncovered?**

Hint — Update cash and securities simultaneously.

**Solution**  Cash remaining $20,000. Outstanding 8,000 shares need $320,000. The uncovered amount remains $300,000. Confirm availability of partial settlement and avoid duplicating the original instruction.

### Further reading

- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)
- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
