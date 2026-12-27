# TradePrep  /  Equity Trading Fundamentals

Subject 02  •  14 lessons  •  26 December 2026

Each lesson contains study notes, worked examples, interview practice and references.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [02.01  Equity Instrument Fundamentals](#ch-02-01)

- [02.02  Equity Issuance](#ch-02-02)

- [02.03  Corporate Actions](#ch-02-03)

- [02.04  Global Equity Instruments](#ch-02-04)

- [02.05  Equity Market Structure](#ch-02-05)

- [02.06  Order Book Mechanics](#ch-02-06)

- [02.07  Order Types](#ch-02-07)

- [02.08  Time in Force and Trading Instructions](#ch-02-08)

- [02.09  Trading Sessions](#ch-02-09)

- [02.10  Long and Short Selling](#ch-02-10)

- [02.11  Institutional Equity Trading](#ch-02-11)

- [02.12  Execution Quality](#ch-02-12)

- [02.13  Equity Settlement](#ch-02-13)

- [02.14  Equity Trading Simulation](#ch-02-14)

---

<a id="ch-02-01"></a>

## 02.01  Equity Instrument Fundamentals

A fund owns 1% of Alder’s common shares. Does it control 1% of the votes? Could it sell its entire stake without moving the price? Those questions use different information, even though the position is the same.

### What one share buys

**Syllabus**  Shares and stocks · Ownership and voting rights · Common shares · Preferred shares

**Stock** usually describes an equity interest or class. A **share** is a unit of that class. The company owns the factories and cash. A shareholder has the rights specified by the class and applicable law, including a residual economic claim. If the business is wound up, creditors and claims with priority over common equity must be addressed before common holders receive the residual. A quoted price above zero is no assurance of a recovery in liquidation.

Common shares usually participate in growth and may carry votes on directors and important proposals. Dividends depend on declaration and legal capacity. A nominee may be the registered holder while a fund is the beneficial owner. Voting instructions then travel through the custody chain. Establish the voting record date, eligible position, share class and any lending arrangements before computing voting power.

Assume 80 million Class A shares with one vote each and 10 million Class B shares with ten votes each. A holder of 900,000 A shares owns 900,000 / 90 million = 1% of the common units. It controls 900,000 / 180 million = 0.5% of votes if all are eligible. The calculation says nothing about turnout or a separate class vote. Equal cash rights and unequal control can coexist.

| Feature | Common | Preferred |
|---|---|---|
| Distribution | Residual, often discretionary | Usually specified preference ahead of common dividends |
| Liquidation | Residual after senior claims | Preference determined by terms, generally behind creditors |
| Control | Can range from no votes to multiple votes | Often limited, sometimes triggered by arrears |
| Sensitivity | Business growth and required return | Credit, interest rates, call terms and conversion rights |

A $100-par cumulative preferred with a 6% annual dividend accumulates $12 per unit across two completely missed annual periods under simple terms. Read the terms for arrears, participation and any restrictions on common distributions. A noncumulative issue ordinarily loses skipped distributions. A callable preference can be redeemed under agreed terms, limiting upside when yields fall. A convertible adds an equity option. None of these labels by itself makes a distribution an unconditional bond coupon.

### Rebuild the share count

**Syllabus**  Issued and outstanding shares · Authorized shares · Treasury shares · Free float

Use a corporation that holds repurchased stock in treasury. **Authorized** shares represent the permitted ceiling under its charter. **Issued** shares have been issued and remain issued, including treasury shares in this convention. **Outstanding** shares are held outside the issuer. Shares formally retired have different legal treatment from shares kept in treasury. Reconcile against the issuer’s reporting convention at a specific date.

**Alder, single-class example**  150m authorized → 100m issued → 10m in treasury → 90m outstanding

Unissued capacity is 150m − 100m = 50m, before considering reserved commitments. Outstanding shares are 100m − 10m = 90m. If 30m are strategic holdings excluded by a particular index provider, free float is 60m, or 66.67% of outstanding shares. A different provider may classify restricted, government or founder stakes differently. Float estimates investable supply. They cannot establish how many holders will sell today.

A 3m-share repurchase retained in treasury increases treasury to 13m and reduces outstanding to 87m. Issued stays 100m. Retiring those 3m afterward leaves issued at 97m, treasury at 10m and outstanding still 87m. Reducing outstanding again at retirement would double-count the repurchase. An earnings-per-share calculation may use a weighted-average and potentially diluted count over a period. A market-cap snapshot uses the relevant point-in-time count.

### From par to enterprise value

**Syllabus**  Face value · Book value · Market value · Market capitalization · Enterprise value fundamentals

In the original 90m-share example, $0.01 face or par value is a nominal amount used for legal or accounting purposes where applicable. Some shares have no par. Common book equity of $540m gives $6 book value per outstanding common share. Use equity attributable to common after accounting for other claims. Book measures can omit internally developed value and depend on accounting policies. They can even be negative.

At $14 per share, a 2,000-share holding has $28,000 of market value. The outstanding common equity is priced at 90m × $14 = $1,260m. Float-adjusted capitalization using the 60m count is $840m. Use separate prices for economically distinct classes. A second listing of the same underlying shares does not create a second company. Summing a depositary receipt and its backing shares can double the result.

A simplified **enterprise value (EV)** bridge starts with common market capitalization, adds debt, preferred claims and noncontrolling interests, then subtracts available excess cash. Assume compatible valuations in millions of dollars. EV = 1,260 + 300 + 40 + 20 − 120 = $1,500m. The bridge aligns the claimholders with consolidated operating results. Adding noncontrolling interests matters if the earnings measure includes 100% of a subsidiary. Avoid subtracting restricted operating funds mechanically. Compare lease treatment across the numerator and earnings measure. For a bank, debt is deeply tied to operations and this simple industrial-company comparison can mislead.

### Investigate a sudden limit breach

A portfolio holds 900,000 shares. One system reports 1% and another 1.5%. Compute the implied denominators before changing anything. The first uses 90m outstanding, the second 60m float. For a mandate capped at 1.2% of outstanding, a float-based check can block a permissible purchase. A separate liquidity rule might deliberately use float. Get the exact policy and effective share class from risk.

~~~text
09:12:08  holding=900000  security=A-A  rule=ownership
09:12:08  field=float     asof=prior_close  count=60000000
09:12:09  reject          measured=0.015   threshold=0.012
~~~

Reproduce the decision with its frozen inputs. Trace the security master, effective date and vendor mapping into the order management system (OMS). Keep the control active while the owner validates the mapping. Test a date straddling a buyback, a second class and a missing count. A missing denominator should produce an explicit exception. Recalculate affected accounts and recheck any open orders after an approved correction.

### Explain your evidence

If asked which share count you used at work, name the field and policy you actually inspected. If your role ended at the reject log, explain how you would confirm the rule with risk. Rehearse the 1%, 0.5% and 1.5% results without notes and identify the relevant assumption for each.

### Quick revision

Count units for ownership, weighted rights for control and eligible float for investability. Price the outstanding classes once, then reconcile other claims to move from common equity to enterprise value.

### Solved practice

**An issuer has 200m authorized, 120m issued, 20m treasury and 25m other excluded shares. Price is $8. Find total and float market capitalization. It reissues 5m treasury shares to the public. What changes at unchanged price?**

Hint — Write issued minus treasury before and after. Keep exclusions unchanged.

**Solution**  Initially 100m outstanding and 75m float imply $800m and $600m. After reissue, issued remains 120m, treasury falls to 15m and outstanding rises to 105m. Float becomes 80m. Capitalizations become $840m and $640m. The constant price is an assumption.

**Common market value is $900m. Debt is $240m, preferred $30m, minority interests $10m and cash $100m, of which $35m is restricted. Estimate EV using only unrestricted cash. What is the error if all cash is deducted?**

Hint — Identify usable cash before evaluating the bridge.

**Solution**  Usable cash is $65m. EV = 900 + 240 + 30 + 10 − 65 = $1,115m. Subtracting all cash gives $1,080m, an understatement of $35m under this convention. Explain the cash policy when comparing providers.

### Interview practice

#### Foundation • Does a common shareholder own part of each machine in the factory?

The company owns the machines. The shareholder owns a residual interest with economic and governance rights specified by the class. Lenders and other senior claimants may absorb all available value in liquidation.

**Follow-up**  Why can the shares rise while book value is unchanged?

Expectations for future cash flows or required returns can change before accounting values do. Market value reflects the marginal price investors agree on.

#### Applied • Can a buyback increase earnings per share without improving operations?

Yes. With unchanged earnings of $90m and a full-year reduction from 90m to 81m shares, basic earnings per share rises from $1 to about $1.11. This isolates the denominator effect.

**Follow-up**  Why might the reported change be smaller?

A midyear transaction changes the weighted-average denominator for only part of the period. Funding costs or lost interest on cash can also change earnings.

#### Applied • Why can a company have a large market cap and poor trading liquidity?

Insiders may control most outstanding shares. Even the remaining float can sit with long-term holders. Market cap values all outstanding units using marginal prices.

**Follow-up**  How would you size a trade?

Compare intended size with current depth, typical volume by time of day and recent impact at comparable participation. Use float as context rather than an executable quote.

#### Senior • What would go wrong if I added an ADR’s full market capitalization to the home share class?

The depositary receipt represents an interest in shares already in the count. I would reconcile the underlying class and ratio first and count the claim once.

**Follow-up**  What if two classes trade at different prices?

Value each distinct outstanding class at its own appropriate mark and translate to the same currency and cutoff. Document any estimate for an unlisted class.

#### Scenario • A stock shows zero capitalization after a reference-data release. Would you set yesterday’s value manually?

I would distinguish a missing count, missing price and actual security termination. A zero fallback may silently suppress exposure. Flag the value as unavailable and check the approved fallback hierarchy.

**Follow-up**  How would you verify recovery?

Reprice a known account using the restored count and timestamp, compare downstream limits and reporting, and confirm no real delistings were accidentally reactivated.

### Further reading

- [SEC Investor.gov — Stocks](https://www.investor.gov/introduction-investing/investing-basics/investment-products/stocks)
- [OpenStax / Share issuance, treasury stock and dividends](https://openstax.org/books/principles-financial-accounting/pages/14-summary)
- [NYU Stern / Valuation definitions](https://pages.stern.nyu.edu/adamodar/New_Home_Page/definitions.html)

---

<a id="ch-02-02"></a>

## 02.02  Equity Issuance

A company announces a $200 million offering. The treasury team expects less than $120 million. Reconcile the offer, the seller and the cost of distribution before deciding whether cash is missing.

### Separate the event from the seller

**Syllabus**  Initial Public Offering · Follow-on Public Offering · Secondary offering · Private placement

An **initial public offering (IPO)** is the first public sale of a company’s shares in the conventional offering route. A **follow-on public offering (FPO)** occurs after the company is already public. Those terms describe timing. Primary shares are sold by the issuer to raise capital. A secondary sale transfers an existing holder’s interest. Some desks use “secondary offering” loosely for any follow-on. Ask for the new-share and selling-holder split in the offering document.

In a **private placement**, securities go to selected investors under the applicable exemption or local framework. Negotiated terms, investor eligibility and resale restrictions can affect transferability and valuation. A new private issuance can dilute existing holders even without an exchange listing. A private sale between holders can change control without bringing new capital into the company.

| Route | Who receives cash? | What to inspect in operations |
|---|---|---|
| New public shares | Issuer after expenses | New count, issue price, cash and first trading date |
| Selling-holder tranche | Existing seller after costs | Share availability, lockups, settlement instructions |
| Private placement | Depends on the seller | Eligibility, transfer restrictions, valuation source |
| Rights offer | Issuer for subscribed new stock | Eligible holdings, election deadline, subscription funds |

### How the offering book becomes a trade

**Syllabus**  Book building · Underwriting · Subscription · Allocation · Listing

**Offering workflow**  Mandate and due diligence → Demand book → Price and allocation → Cash and delivery → Trading admission

An underwriter helps structure and distribute the issue. In a firm commitment, underwriters agree to purchase securities on specified terms and bear distribution risk subject to the agreement. In a best-efforts arrangement the intermediary seeks buyers without the same commitment to take the unsold balance. Compare the risk of unsold shares, the underwriting discount and any conditions to closing.

During **book building**, investors indicate demand at possible prices. A fund willing to buy up to $20 is eligible at $19 but may reduce demand if the proposed price rises. The bookrunner aggregates eligible quantities at each price and assesses demand quality, concentration and likely aftermarket behavior. An indication can be revised or withdrawn under the applicable process. This is a primary issuance book with allocation decisions, distinct from continuous price-time matching.

Suppose a 10m-share deal has 5m indications up to $22, another 7m up to $20 and 6m up to $19. Eligible demand at $22 is 5m. At $20 it is 12m and at $19 it is 18m. Pricing at $20 would show 1.2 times coverage. That does not entitle every fund to 10/12 of its requested quantity. The terms might require a formula, separate investor buckets, a lottery or discretionary allocation.

**Subscription** records the requested participation and, where required, reserved funds. **Allocation** fixes the accepted quantity for a particular investor. The final confirmation and settlement instruction follow. **Listing** admits the security to trading under the venue’s conditions. The first secondary market price can exceed or fall below the offer price. A first-day premium belongs economically to holders who can sell there, subject to applicable constraints. It is absent from the issuer’s already agreed proceeds.

### Dilution has several meanings

**Syllabus**  Share dilution

Alder has 30m common shares outstanding. Of a 10m-share offering at $20, 6m are newly issued and 4m are sold by founders. Total subscription cash is $200m. The issuer receives $120m gross, the founders $80m gross. Assume the issuer alone pays a 3% discount on its tranche plus $1m in other expenses. Net issuer cash = 120 − 3.6 − 1 = $115.4m.

Outstanding shares rise to 36m. A holder with 300,000 unchanged shares falls from 1% to 0.8333%. The change is 0.1667 percentage point, or a 16.67% relative reduction in ownership. If stable annual earnings were $36m and the new shares outstanding all year, earnings per share would fall from $1.20 to $1.00. Whether wealth falls depends on the issue price relative to economic value and the use of proceeds. Selling existing shares alone changes neither the denominator nor company cash.

### Price a rights issue

**Syllabus**  Rights issue

A one-for-four rights issue lets an eligible holder buy one new share at $12 for every four old shares. At a $20 cum-rights price, four shares are worth $80. Inject $12 and divide $92 over five shares. The theoretical ex-rights price (TERP) is $18.40. The value detached per old share is $20 − $18.40 = $1.60. The complete entitlement to buy one new share is worth $18.40 − $12 = $6.40. State which unit the trading line quotes.

For 400 old shares, exercising 100 entitlements costs $1,200. The resulting 500 shares at $18.40 are worth $9,200. Deduct the new cash and the original $8,000 is preserved. Selling transferable rights for $640 and retaining 400 × $18.40 also gives $8,000. Letting valuable rights lapse can transfer value away from the holder. Actual terms can restrict transfer, compensate lapsed rights, prorate excess applications or impose earlier custodian deadlines. Ignore friction and new information only for this theoretical calculation.

### An allocation file arrives twice

A desk subscribed for 80,000, received 24,000 and now sees 48,000. Identify whether two records are independent allocations, a full replacement snapshot or a resend. Match deal, tranche, account, allocation ID and revision. Acknowledging a file transfer establishes delivery only. It does not establish how many units reached holdings.

For an identical re-delivery, the posting should have one economic effect. A revised allocation of 26,000 replacing 24,000 produces a 2,000 delta, not another 26,000. Compare cash reserved with cash actually due and release only verified excess under the applicable process. Keep the original and amended evidence, confirm the broker allocation and reconcile custody delivery. Restrict access to bookbuilding and client data.

> In an interview, explain which event your system consumed. A subscription request, a final allotment and a listed trade are different facts. Use a simulation if you have never supported an IPO.

### Quick revision

Ask when the deal occurs, who sells, how many new shares exist, which allocations are final and what cash goes to each party. Identify the unit of a right before quoting its value.

### Solved practice

**A 5m-share follow-on at $16 is 40% new stock. Existing shares total 18m. An investor holds 180,000 shares and buys none. Find issuer cash, seller cash and the new ownership percentage before costs.**

Hint — Separate the 2m new shares from the 3m existing ones.

**Solution**  Issuer receives $32m. Sellers receive $48m. Shares outstanding become 20m. The holder moves from 1% to 0.9%, a fall of 0.1 percentage point or 10% relative. The deal’s $80m headline is not all issuer financing.

**A company offers two new shares at $15 for every three held at $25. A fund owns 300. Compute TERP and the value of the full entitlement.**

Hint — Combine three old shares and two subscription payments, then divide by five.

**Solution**  TERP = ($75 + $30)/5 = $21. The 300 old shares lose $4 each mechanically, or $1,200. The entitlement to 200 new shares has theoretical value 200 × ($21 − $15) = $1,200. Exercising requires $3,000. Check transferability before assuming sale.

### Interview practice

#### Foundation • Does going public always raise new money for the issuer?

An offering can consist of existing holders selling shares. I would reconcile proceeds by seller and inspect the new share count. Listing and raising cash are separable decisions.

**Follow-up**  Which document resolves it?

Use the offering document’s selling-holder, proceeds and capitalization disclosures, then the final priced terms and settlement records.

#### Applied • Why might an issuer price below the highest indicated price?

The highest price may attract too little size. An issuer may also value completion certainty and a diversified shareholder base. I would draw cumulative demand at each candidate price.

**Follow-up**  Is a covered book guaranteed to settle?

No. Indications, final allocations and funded delivery are distinct. Check withdrawals, conditions and concentration in a few buyers.

#### Senior • Does issuing below the market always destroy an existing holder’s wealth?

For a transferable pro-rata rights issue the value detached from the share can reappear in the entitlement. Compare the full package after allowing for subscription cash.

**Follow-up**  What breaks the theoretical equivalence?

Trading restrictions, expiry, taxes, fees, unavailable financing, changed information and actual market prices can all change the result.

#### Scenario • Would you book the full subscription as a position to avoid missing first-day exposure?

I would track it separately as potential exposure and reserved cash under policy. A confirmed allocation determines the committed quantity. Treating the request as filled can prompt an unintended sale.

**Follow-up**  What about late revisions?

Keep revision history and recalculate the delta under controlled posting. Confirm effects on hedges, available inventory, cash and settlement instructions.

#### Senior • How would you distinguish ownership dilution from earnings dilution?

Ownership uses the holder’s units divided by the new outstanding count. Earnings per share uses earnings attributable to common and a time-weighted denominator. More capital can eventually raise the numerator.

**Follow-up**  What test would you show an interviewer?

Hold earnings constant to isolate the share effect, then compute incremental earnings needed to preserve prior EPS. Six million extra shares at $1.20 require $7.2m additional annual earnings on a full-year basis.

### Further reading

- [SEC Investor.gov / Investing in an IPO](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-17)
- [SEC / Private placements under Rule 506(b)](https://www.sec.gov/resources-small-businesses/exempt-offerings/private-placements-rule-506b)
- [SEC Investor.gov — Primary market](https://www.investor.gov/introduction-investing/investing-basics/glossary/primary-market)
- [SEC Investor.gov — Secondary market](https://www.investor.gov/introduction-investing/investing-basics/glossary/secondary-market)
- [HKEX / Rights offers and other capital events](https://www.hkex.com.hk/-/media/HKEX-Market/Listing/Rules-and-Guidance/Other-Resources/Listed-Issuers/Practices-and-Procedures-for-Handling-Listing-related-Matters/2019_pv_guidance_e.pdf)

---

<a id="ch-02-03"></a>

## 02.03  Corporate Actions

A reverse split turns 1,003 old shares into 100 whole shares and a fraction. Yesterday’s buy order is still on the screen. The first job is to establish what changed in custody, at the broker and in the price history.

### Build the event timeline

**Syllabus**  Ex-date · Record date · Payment date

An issuer decision can change the holder’s cash, units, rights or security identity without a market execution. A mandatory event applies under the stated terms. A voluntary event needs a decision to participate. A mandatory event with options has alternative consideration and a default election. Record the issuer’s announcement, official market notice, depository notice and any amendments separately. Use an event identifier and revision, not a ticker and a date alone.

**Distribution lifecycle**  Announcement → Eligibility and trading cutoff → Record snapshot → Allocation or payment → Reconciliation

The **record date** determines whose names or intermediary balances the registrar or depository uses for its snapshot. The **ex-date** is the trading convention from which a regular purchase generally ceases to carry the entitlement. The **payment date** is when the distribution is due to be paid. Cash can reach an ultimate holder later through intermediaries. The diagram is a common sequence. Special distributions can put the ex-date after payment.

For eligible US distributions under FINRA Rule 11140 with timely information, distributions below 25% of the security’s value generally go ex on a business-day record date under T+1. If the committee designates the record date as a non-delivery day, the normal ex-date for those distributions moves to the preceding business day. At 25% or above, the normal rule specifies the first business day after the payable date. Exceptions and designated dates matter. A due bill can pass an entitlement from the recipient on record to the economically entitled buyer. Use the official notice for the security and event, including foreign or late announcements. Transferable rights subscriptions have separate ex-rights provisions in the same rule. Do not apply the dividend percentage test to them.

Take an ordinary $0.50 dividend with Wednesday as both announced ex-date and record date. Assume normal T+1 settlement, no holidays, no special terms and no fails. A Tuesday purchase of 400 shares settles Wednesday and carries $200 gross. A Wednesday purchase settles Thursday and comes without that dividend. The seller on Wednesday generally keeps it. If an internal report simply takes the buyer’s Wednesday closing trade-date position, it can grant the entitlement to the wrong side.

### Distribute cash or additional units

**Syllabus**  Cash dividends · Stock dividends · Stock splits · Reverse splits · Bonus issues

With 800 eligible shares and a $0.75 dividend, the gross receivable is $600. Assume a hypothetical 15% withholding and no fees. Withholding is $90 and expected cash is $510. On ex-date, recognize the entitlement under the portfolio’s accounting policy. On payment, clear the receivable against cash. Crediting income again when cash arrives overstates performance. A theoretical $30 price would become $29.25 ignoring everything else. Real bids and offers can move independently.

A **stock dividend** distributes additional shares. A 10% stock dividend gives 80 extra units on 800. A **bonus issue** often capitalizes reserves and distributes fully paid shares without a new subscription payment. One bonus share per ten held also gives 80. The mechanical unit effect may coincide while legal, accounting and tax treatment differ. Under constant aggregate value the reference price after either event is $30/1.10 ≈ $27.2727.

A two-for-one **split** doubles units and halves the comparable price. Cost of an unchanged holding is spread over twice the units before special adjustments. A one-for-ten **reverse split** consolidates 1,003 into a theoretical 100.3. If the agent delivers whole shares and pays cash in lieu of 0.3 at $48, the holder expects 100 new shares plus $14.40. Check whether fractions are aggregated at nominee or underlying account level. Rounding each account before aggregation can change totals.

### Elections, tenders and reorganizations

**Syllabus**  Rights issues · Buybacks · Mergers · Acquisitions · Spin-offs · Symbol changes · Delisting

A rights issue creates a time-limited choice. Compute rights from eligible holdings, determine tradability, reserve subscription cash and confirm the custodian’s cutoff, which can precede the issuer’s. A one-for-five right on 600 shares allows 120 new shares. At $8, reserving $960 records a funding need. It does not prove the election was accepted or new shares delivered.

A buyback can occur through open-market purchases or a tender. An ordinary holder does not automatically sell a pro-rata amount in an open-market program. If a fund tenders 1,000 and the issuer accepts 60% at $25, 600 shares leave for $15,000 and 400 are released from reservation. Reconcile proration before increasing saleable inventory.

| Event | Economic transformation | Operational check |
|---|---|---|
| Acquisition for cash | Target shares extinguished for specified cash | Final terms, effective date, withheld consideration and residual liabilities |
| Share merger | Old units exchange into successor shares, sometimes plus cash | Ratio, election, fractions and predecessor-to-successor mapping |
| Spin-off | Holder generally retains the parent and receives a separate company | Child eligibility, separate mark, basis allocation and first trading date |
| Symbol change | The displayed trading code changes | Continuity of issuer and instrument identifiers, aliases and effective session |
| Delisting | The instrument leaves a venue | Outstanding orders, alternate trading eligibility, custody and valuation policy |

For 350 target shares exchanging into 0.4 acquirer shares plus $3 each, expect 140 successor shares and $1,050 cash. At a $50 acquirer mark, implied consideration is $8,050. A deal announcement is still conditional. Premature conversion removes target exposure while completion risk remains. Delisting similarly need not extinguish ownership. A missing quote must not be silently converted into a zero valuation.

### Adjust the right records, once

**Syllabus**  Position and order adjustments · Market data adjustments

Maintain original transaction quantities and prices as executed. Produce effective positions and adjusted history with dated event factors. In a two-for-one split, a pre-split close of $60 becomes $30 on a post-split basis. An earlier volume of 8,000 translates to 16,000 comparable units under a split-adjusted series. Dollar turnover stays $480,000. A total-return series may additionally reinvest dividends. Mixing that series with another cash dividend entry counts the distribution twice.

A working buy for 200 at $58 has an economically equivalent 400 at $29, but equivalence gives no authority to replace it. Some orders are canceled, some adjusted, others require reconfirmation. FINRA Rule 5330 defines covered orders, exceptions, rounding and instructions such as Do Not Reduce. Its reverse-split provision calls for cancellation of pending orders. Check applicable exchange rules and broker handling. Reconcile external status before allowing an OMS to recreate an order.

### Incident drill, the position doubled twice

**Syllabus**  Corporate action processing failures

~~~text
event SP91 revision 1   ratio 2:1    effective Monday
custodian Monday        units 1600   old units 800
portfolio Monday        units 3200   mark 15.00
prior close             units 800    raw price 30.00
~~~

The old $24,000 position is now displayed as $48,000. Both the expected 1,600 units and raw $15 price are plausible. Compare the opening file’s basis with event postings. Loading a post-split balance and applying the factor again would produce exactly 3,200. Also test for a repeated event, duplicate account join and unresolved trade. Freeze dependent automated sizing for the affected instrument through the authorized process.

Reconstruct the balance from the last consistent checkpoint. Apply the event once to pre-event units or accept the authoritative post-event snapshot with its covered-event watermark. Preserve all original records. Validate quantities, average unit cost, outstanding orders, cash in lieu, profit and loss (P&L), exposure and downstream files. Test an amended ratio, a late file and a repeated delivery. Describe which checks you performed yourself when using a real example.

### Quick revision

Align trading entitlement, ownership records and payment. Treat position transformation, order treatment and historical adjustments as distinct processes. Reconcile by event, account and revision.

### Solved practice

**A holder owns 253 shares in a one-for-four consolidation. The agent pays the fraction at $39.20. A system shows 64 shares. Reconcile the result.**

Hint — Divide before rounding, then apply the documented fraction policy.

**Solution**  253/4 = 63.25. Under cash-in-lieu terms expect 63 shares and $9.80. At $39.20 the theoretical holding is $2,479.40. Booking 64 shares gives $2,508.80, overstating by $29.40 if no cash was posted. Check whether nominee-level aggregation changes the allocation.

**A split doubles an 800-share position, then a $0.30 post-split dividend applies. A custodian pays $408 net. Reconcile under hypothetical 15% withholding.**

Hint — Determine which quantity the dividend rate references.

**Solution**  Eligible units are 1,600. Gross is $480 and withholding is $72, leaving $408. Applying the rate to 800 would produce $204 net. Verify the order of event factors and ex-dates before correcting.

### Interview practice

#### Foundation • Why might the holder on record have to forward a dividend?

During a due-bill period a record holder can receive the distribution while a buyer owns the economic right. The market’s ex-date and claim mechanism allocate the benefit.

**Follow-up**  What evidence would you gather?

Obtain the event terms, trade and contractual settlement dates, actual settlement status and interim accounting entries. Compare the claim and the original payment separately.

#### Applied • Does a stock split create value?

In the mechanical model the unit count and unit price move inversely. Liquidity and investor demand may later change the traded price, but the split itself creates no additional operating assets.

**Follow-up**  What happens to historical volume?

For a comparable split-adjusted share series multiply prior units by the new-to-old ratio. Preserve native prints and flag the basis so a feed consumer cannot apply the factor again.

#### Scenario • A company changed its ticker and the old symbol now rejects. Should all historical records be relabeled?

Use an effective-dated symbol mapping. Confirm the underlying security and venue, then route current instructions using the current code. Retain original execution identifiers for audit and replay.

**Follow-up**  What if the identifier also changed?

Inspect whether the event exchanged or extinguished shares. An alias cannot represent a merger entitlement or cash consideration.

#### Senior • How do you process a corrected merger ratio after payment?

Compare the superseding official notice with the event revision already applied. Calculate each account’s corrected entitlement and the difference in stock, fractional cash and other consideration. Route the adjustment through controlled accounting.

**Follow-up**  What makes this safe to replay?

Persist the version transition and its ledger effects together. A duplicate correction should find the same applied revision and produce no second economic movement.

#### Scenario • A customer says an old limit should still work after a reverse split. What would you say?

I would confirm the applicable order rule and obtain the broker’s cancellation or status evidence. A mathematically equivalent price is useful for discussion, but the original order can have been canceled.

**Follow-up**  Can support recreate the order?

Only under documented authority with renewed instructions if required. Check current live exposure, price grid, quantity and corporate-action basis before any replacement.

### Further reading

- [FINRA / Corporate actions](https://syndication.finra.org/content/corporate-actions-public-companies-what-you-should-know)
- [DTCC / Distribution processing](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions)
- [DTCC / Reorganizations](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/reorganizations)
- [FINRA / Adjustments to orders, Rule 5330](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5330)
- [FINRA / Ex-dates, Rule 11140](https://www.finra.org/rules-guidance/rulebooks/finra-rules/11140)
- [HKEX / Rights offers and other capital events](https://www.hkex.com.hk/-/media/HKEX-Market/Listing/Rules-and-Guidance/Other-Resources/Listed-Issuers/Practices-and-Procedures-for-Handling-Listing-related-Matters/2019_pv_guidance_e.pdf)
- [DTCC / Distributions service guide](https://files.dtcc.com/download/assets/Service-Guide-Distributions.pdf/88f65266369511f0b7631282bb7fa251)

---

<a id="ch-02-04"></a>

## 02.04  Global Equity Instruments

A London line is marked at 750 pence while a US receipt trades at $19.20. To compare them you need the receipt ratio, currency direction, price scale and two executable quotes taken at compatible times.

### Identify the economic exposure and trading line

**Syllabus**  Domestic equities · International equities · Dual listings · Cross-listed securities

“Domestic” and “international” depend on the investor’s home market and mandate. Issuer incorporation, headquarters, revenue exposure, listing country and settlement location can all differ. A US fund buying a dollar-denominated receipt may still bear foreign business, currency, political and custody risks. Establish the classification the policy actually uses.

A cross-listing admits a security or linked claim to more than one market. “Dual listing” can mean two trading venues for the same company, but a dual-listed company structure can also link separate legal companies through economic equalization agreements. Check which security was issued and whether moving units between lines is permitted. Common branding or similar dividends cannot prove fungibility.

**Identity chain**  Issuer → Economic share class → Local security or receipt → Venue and quote line → Custody location

Use an internal identifier for the economic exposure and a separate tradable-line key. Retain the security identifier, venue, settlement currency and depository account. An International Securities Identification Number (ISIN) can identify a security without specifying its trading venue. A Market Identifier Code (MIC) helps identify the market. For an order, carry the permitted line. For concentration risk, aggregate equivalent economic exposure with dated ratios. For settlement, preserve the precise deliverable.

### What backs a depositary receipt?

**Syllabus**  ADRs · GDRs · Depositary receipts

A depositary bank arranges custody of underlying shares and issues tradable receipts or interests against them. An American Depositary Receipt (ADR) evidences American Depositary Shares (ADSs) under a US program. Market participants often say ADR for the trading line. One ADS might represent two ordinary shares, or a fraction of one. A Global Depositary Receipt (GDR) is used for international offerings or trading under a particular program. Its currency, investor eligibility and transfer regime come from that program. A domestic share, ADR and GDR on one issuer need not be mutually deliverable.

In a simplified creation, an intermediary delivers eligible local shares to the custodian. Once confirmed, the depositary issues corresponding receipt units. Cancellation reverses the process subject to local restrictions, market hours, fees, processing time and program status. A dividend travels from the issuer through the custody chain, then may be converted, taxed and reduced by depositary charges. Voting may require an instruction by an earlier program deadline. Inspect the deposit agreement before assuming the rights and timetable are identical.

For a ratio of two underlying shares per receipt, a fund with 3,000 receipts has 6,000 ordinary-share equivalents. Adding a separate 4,000 ordinary shares produces 10,000 equivalents of exposure. Do not add the depositary’s 6,000 backing shares a second time. A cancellation of 500 receipts for 1,000 ordinary shares changes the deliverable, while the economic unit total stays unchanged before fees.

### Compare currencies without reversing the rate

**Syllabus**  Trading currencies

Suppose the underlying ask is 750 GBp, meaning 750 pence or £7.50. One receipt represents two local shares. Sterling costs $1.26 per pound. A frictionless acquisition reference is £7.50 × 2 × $1.26/£ = $18.90 per receipt. If the receipt bid is $19.20, gross difference is $0.30, about 1.5873% of $18.90. For a fair executable comparison use the underlying ask, the FX rate at which sterling can actually be bought and the receipt bid.

With creation fees, taxes, borrowing and price movement totaling $0.34 per receipt, that $0.30 becomes a $0.04 loss. The underlying may be closed, a conversion book may be suspended or the security may be unavailable for borrowing. Where prices are asynchronous, a live receipt can reflect information the local closing price never saw. A premium is a hypothesis to investigate, not proof of a riskless trade.

If the feed supplies pounds per dollar, divide the sterling amount by that rate. If a receipt ratio changes, preserve old and new factors with effective dates. Multiplying pence directly by dollars per pound would give $1,890, precisely 100 times the reference. A ratio inverted from 2 to 0.5 would give $4.725, one quarter of the correct result.

### Fractional units and trading lots

**Syllabus**  Fractional shares · Odd lots · Round lots

A **fractional share** is a quantity below a whole unit, for example 0.25. Depending on the broker, customer fractions can be aggregated into whole market orders with fractional interests represented on an internal ledger. Trading windows, rounding, voting, transferability and treatment on account closure can differ. A fractional interest in one share is different from one whole receipt representing a fraction of an underlying share.

A **round lot** is the applicable market unit. An **odd lot** is a smaller quantity, commonly still a whole number of shares. A mixed lot combines complete lots and a remainder. Under a 100-share convention, 237 shares contain two round lots and an odd 37. On a 40-share convention the same quantity contains five full lots and an odd 37. Do not reject a valid whole-share order just because it is odd.

The SEC’s 2026 research on US National Market System stocks describes price-based sizes of 100, 40, 10 and 1 share for applicable average closing price bands up to $250, above $250 through $1,000, above $1,000 through $10,000 and above $10,000 respectively. This is an assigned classification for a period, not a value to recompute whenever the live price crosses a boundary. Other markets can use instrument-specific board lots, separate odd-lot trading and different tick grids.

### Incident drill, a false currency loss

An international desk sees a sudden 99% loss on the ordinary line while receipts are steady. Compare raw and normalized quotes, currency labels, contract units, conversion timestamps and the security-master revision. If the source switched from pence to pounds and the normalizer still divides by 100, £7.50 becomes £0.075. Verify with another authorized source on the same listing. Never infer a price scale solely from the observed discrepancy.

Flag the mark for risk review. Identify the first bad event, replay corrected prices into an isolated valuation and check any orders generated by the wrong mark. Restore the feed under control and reconcile limits, P&L and affected reports. In a technical interview, draw where the price unit changes and explain how you would test a simultaneous FX move and ratio revision.

### Quick revision

Separate issuer exposure from tradable line and deliverable. Convert the quotation unit first, apply underlying shares per receipt, then apply FX in the required direction. Check lot and fraction policies by market.

### Solved practice

**An ADS represents half an ordinary share. The stock is ¥3,600 and USD/JPY is 150 yen per dollar. Calculate a receipt reference and the equivalent exposure of 700 ADSs.**

Hint — Cancel yen units by dividing by yen per dollar.

**Solution**  Each ADS represents ¥1,800, or $12. The 700 ADSs represent 350 underlying shares worth ¥1,260,000, or $8,400. A ratio of two ordinary shares per ADS would give a fourfold error.

**An account owns 245.6 units. The broker routes whole units only and the lot is 40 shares. Decompose the position and identify what must be verified before transfer.**

Hint — Separate the fractional component before dividing whole units into lots.

**Solution**  There are six lots of 40, five whole odd-lot units and 0.6 fractional unit. Verify the broker’s fractional transfer, sale and cash-in-lieu policy, any rounding fees and whether the destination supports the line.

### Interview practice

#### Foundation • Why can an ADR payout differ from the local dividend multiplied by the ratio?

The depositary converts an eligible distribution through the program. Exchange rate, withholding, fees and rounding affect net cash. A trading-day spot quote may differ from the applied conversion rate.

**Follow-up**  How would you reconcile the payment?

Start from eligible receipt units and the effective ratio. Compare gross local cash, actual FX, deductions, distribution currency and payment date to the depositary notice.

#### Applied • Two lines have the same ISIN. Can one always settle a short sale in the other?

The identifier is useful, but the receiving account, depository links, transfer deadlines and settlement eligibility determine whether units can be delivered in time.

**Follow-up**  What should an OMS reserve?

Reserve inventory by deliverable location and date, allowing an eligible transfer only when its status and timing satisfy the approved availability rule.

#### Senior • How would you model local, ADR and GDR exposure without losing detail?

Aggregate into a common economic unit using effective ratios while keeping native positions and settlement instructions intact. Keep translation at a stated currency cutoff.

**Follow-up**  When does this aggregation mislead?

When classes have materially different cash rights or receipts cannot convert, hedge ratios and liquidity can diverge. Report those basis and transfer risks separately.

#### Scenario • Why does my odd-lot order fill at a price I cannot find on the displayed board?

Identify the venue, lot rules, feed coverage and time of execution. The board may omit interest or trades that the route can access. Compare the raw execution with an appropriately scoped feed.

**Follow-up**  What would you avoid concluding?

An absent displayed price alone proves neither a bad fill nor a data defect. Look for the precise quote or trade type and market phase.

#### Applied • A receipt trades higher after the home exchange closes. Is it overpriced?

The two prices refer to different information sets. The receipt may be incorporating news and currency movement while the home-market last price is stale.

**Follow-up**  What would make the comparison stronger?

Use simultaneous executable quotes with available size during overlapping hours, verify the conversion path and subtract all expected frictions.

### Further reading

- [SEC / American depositary receipts](https://www.sec.gov/investor/alerts/adr-bulletin.pdf)
- [London Stock Exchange / Guide to listing](https://docs.londonstockexchange.com/sites/default/files/documents/gudetolisting.pdf)
- [SEC DERA / Price-based round lots](https://www.sec.gov/files/dera-srk-mkt-red-rnd-lot-2610.pdf)
- [FINRA / Fractional shares](https://syndication.finra.org/content/investing-fractional-shares)
- [HKEX / Rights offers and other capital events](https://www.hkex.com.hk/-/media/HKEX-Market/Listing/Rules-and-Guidance/Other-Resources/Listed-Issuers/Practices-and-Procedures-for-Handling-Listing-related-Matters/2019_pv_guidance_e.pdf)
- [HKEX / Securities trading mechanism](https://www.hkex.com.hk/Services/Trading/Securities/Overview/Trading-Mechanism?sc_lang=en)

---

<a id="ch-02-05"></a>

## 02.05  Equity Market Structure

The fund routes to a broker in one country, the trade executes somewhere else and the print appears on a consolidated feed. Which organization actually matched it? Separate access, execution, reporting and settlement.

### Compare venues by function and legal role

**Syllabus**  Exchanges · Electronic communication networks · Alternative trading systems · Multilateral trading facilities

An exchange admits participants under its rulebook and operates markets with defined priority, trading phases, supervision and data dissemination. The listing exchange can run the primary auction, yet much continuous trading in the security may take place elsewhere. A listing code identifies where the issuer was admitted. It does not establish the destination of a particular execution.

A US **electronic communication network (ECN)** automatically brings compatible buying and selling interest together. It describes a mechanism with a regulatory definition. An **alternative trading system (ATS)** is a system operating under an alternative regulatory framework, typically through a registered broker-dealer under Regulation ATS in the US. Many ECNs operate as ATSs. Some ATSs match without publishing the full book. “Electronic,” “alternative” and “dark” describe different attributes.

In the EU a **multilateral trading facility (MTF)** brings together third-party buying and selling interests under nondiscretionary rules so that trades result. An MTF and a regulated market can both run electronic order books, but their legal classifications differ. A US ATS is not automatically an EU MTF. When discussing a cross-border deployment, identify the regulated operator and service before mapping fields or permissions.

### Who supplies the other side?

**Syllabus**  Dark pools · Internalization · Systematic internalisers · Crossing networks

A dark pool generally withholds pre-trade order details. A midpoint match can reduce spread cost and limit displayed information leakage. It needs compatible opposing size and a valid reference. An unfilled order may wait while the market moves away. Pre-trade nondisplay does not remove applicable post-trade publication or regulatory reporting duties.

A crossing network can match participants’ interests at scheduled intervals or continuously, sometimes using an external price such as a midpoint. If a fund offers 50,000 shares with a 20,000 minimum and a buyer seeks only 15,000, a crossing opportunity can fail even at a mutually acceptable price. Rules for conditional indications, confirmation and firm-up deadlines determine which interest is actually executable.

**Internalization** describes handling execution within the intermediary’s arrangements, often by the broker trading as principal against client flow. An EU **systematic internaliser (SI)** is a defined status for an investment firm dealing on own account against client equity orders outside the specified venues without operating a multilateral system, including the relevant statutory criteria or opt-in. A single internal fill is insufficient to infer SI status. Confirm the legal entity and applicable rule version.

| Execution model | Counterparty or matching source | Useful evidence |
|---|---|---|
| Displayed continuous book | Eligible resting interest | Venue acknowledgment, price level, priority and fills |
| Midpoint crossing system | Compatible subscribers | Reference price, size condition, invitation and response |
| Dealer principal fill | Dealer’s own balance sheet | Capacity, quote, agreed price and time |
| Opening or closing auction | Interest pooled for the uncross | Eligibility, final auction price and allocation |

### One market view, several books

**Syllabus**  Consolidated markets · Fragmented liquidity

Consolidation can mean one centralized execution book or an aggregate information feed covering multiple venues. Those are different architectures. A consolidated best bid and offer is a view over eligible quotations. It does not create a common queue or make every displayed quantity accessible to a particular broker. A direct feed may provide richer depth or a different timing path. Compare sequence integrity and timestamps before ranking either source as faster.

**Execution path**  Client order → Broker risk checks → Smart order router → Venue-specific child orders → Fill aggregation

**Evidence path**  Native venue feeds → Normalized market view → Decision snapshot → Independent trade reconciliation

Liquidity fragmentation creates separate queue positions, order types, access arrangements and cancellation delays. Suppose A displays 300 at $50.01 and B 700 at $50.02. A quote aggregator can show both levels. Simultaneous requests may reduce delay but require atomic reservation of the parent quantity. A sequential router can use earlier fill knowledge but risks losing the second quote. A dark probe followed by a displayed route adds another timing decision.

### Choose a route with a measurable objective

**Syllabus**  Venue selection

A buyer needs 1,000 urgently. Compare two simplified paths. Taking the displayed A and B sizes costs 300 × $50.01 + 700 × $50.02 = $50,017. Add $2 in fees for $50,019. Route C can commit the full 1,000 at $50.018 and charges $0.50, producing $50,018.50. Assume this execution price is permissible, the same currency and delivery terms apply and both paths meet all routing and order-protection obligations. The headline best ask alone misses the 700 shares and explicit costs.

Now try a midpoint probe for all 1,000 at $50.00 with probability 0.4 of a full fill and otherwise a delayed fallback at $50.04. With zero fees and exactly these two outcomes, the expected price is 0.4 × 50 + 0.6 × 50.04 = $50.024, or $50,024. An attractive conditional price loses on this expected-cost model. Change the urgency, fill probability or adverse selection and the ranking can reverse. A desk must satisfy client constraints and applicable execution duties before optimizing such a model.

### Prove the route actually taken

A client claims its “lit only” instruction was ignored. Obtain the original instruction, accepted normalized value, routing policy version, destination eligibility list and child history. An execution report might identify a reporting facility or a broker code in a field the dashboard labels as venue. Cross-check actual market identifiers and broker capacity with the counterparty, distinguishing a non-displayed order on an exchange from an execution in an ATS.

If the policy mapping is uncertain, suspend the disputed route within authority, preserve live children and notify the desk and compliance. Validate a negative test that an excluded destination cannot receive an order, plus a positive allowed route and a reject when none qualify. Reconcile historical scope by policy version. A better execution price alone cannot cure a violated instruction.

> Practice explaining why your system had access to a venue. Identify whether you personally configured permissions, observed a route decision, or only investigated an execution report.

### Quick revision

Separate listing venue, execution venue, broker capacity and reporting path. Enforce hard instructions first. Compare accessible size, price, fees, fill probability, adverse movement and settlement reliability.

### Solved practice

**A 2,000-share order can fill immediately at $10.03. Alternatively, a probe fills all at $10.01 with 60% probability and otherwise costs $10.07. Ignore fees. Which has lower expected cash cost?**

Hint — Use all outcomes, including the failed probe’s fallback.

**Solution**  Immediate cash is $20,060. Expected probe price is 0.6 × 10.01 + 0.4 × 10.07 = $10.034. Expected cash is $20,068. Immediate execution is cheaper by $8. At exactly two-thirds probability the two prices tie.

**A 5,000-share parent has 1,700 executed, 1,800 still live and a separate 900-share child pending cancellation. How much can a new venue receive under conservative reservation?**

Hint — Treat the pending cancel as exposed until resolved.

**Solution**  5,000 − 1,700 − 1,800 − 900 = 600. If another 200 execute on the pending child and the remaining 700 are confirmed canceled, capacity rises to 1,300. Reserve any newly submitted child immediately.

### Interview practice

#### Foundation • Is every dark execution an off-exchange trade?

An exchange can offer nondisplayed interest, and an alternative system can operate with different transparency arrangements. I would identify the matching venue and display attribute separately.

**Follow-up**  Why would the distinction matter?

A client may restrict venues, transparency or both. Mapping both requests into one boolean can violate the instruction.

#### Applied • Why can two brokers see the same best offer but achieve different results?

They can have different access, network timing, available size, fee schedules and child-order logic. One may reach the queue before the other. A consolidated quote is an observation rather than a reservation.

**Follow-up**  How would you compare them fairly?

Match decision-time opportunity, size, urgency, market state and available destinations. Include unfilled quantity and direct costs.

#### Senior • What conflict can arise when a broker internalizes an order?

The broker may benefit from retaining the spread or avoiding external charges. That can differ from the customer’s objective. I would compare price, completion, speed and accessible alternatives under the relevant policy.

**Follow-up**  What would you retain?

Keep the incoming instruction, quote snapshot, internal execution terms, capacity, timing and evidence of periodic execution review.

#### Scenario • A midpoint venue reports no match despite a stable spread. Is the integration broken?

A price reference alone does not supply a counterparty. Check valid reference sides, opposing size, subscriber eligibility, minimum size and any firm-up response.

**Follow-up**  What indicates a technical problem?

A valid invitation present in the inbound journal with no timely strategy response, or a mapping reject on every compatible order, narrows the problem to processing.

#### Senior • Would you route to every venue in parallel to minimize latency?

Only if each child has capacity reserved and the destinations are eligible. Parallel access improves immediacy but increases information exposure, cancellation traffic and coordination risk.

**Follow-up**  What if the venue replies late?

Retain its reservation until the outstanding state is reconciled. A timeout supplies no proof that a child is dead.

### Further reading

- [SEC / ECNs and alternative trading systems](https://www.sec.gov/divisions/marketreg/mrecn.shtml)
- [SEC / Internalization](https://www.sec.gov/answers/internalization.htm)
- [ESMA / MiFID II Article 4 definitions](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-4-definitions)
- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [ESMA — MiFID II, Article 27](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-27-obligation-execute-orders)
- [NYSE / Opening and closing auctions](https://www.nyse.com/trade/auctions)
- [Cboe / US equities FIX specification](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-u.s.-equities-fix-specification/)

---

<a id="ch-02-06"></a>

## 02.06  Order Book Mechanics

A buy for 1,000 at a $28.05 limit reaches the book. Predict the fills, the unexecuted quantity, the new best bid and how much the buyer paid above the midpoint. Chapter 02.14 lets you replay this example.

### Read both sides at one instant

**Syllabus**  Bid and ask · Best bid and offer · Bid-ask spread · Mid-price · Market depth · Order book levels

A bid is willingness to buy. An ask or offer is willingness to sell. Sort bids from high to low and offers from low to high. A price level aggregates eligible orders at a price. A market-by-price feed reports aggregate depth. A market-by-order feed can expose individual visible orders and changes. Neither necessarily reveals hidden quantity or every queue rule.

| Bid quantity | Bid price | Ask price | Ask quantity |
|---|---|---|---|
| 900 | $27.98 | $28.02 | 300 |
| 1,400 | $27.96 | $28.05 | 500 |
| 2,100 | $27.90 | $28.10 | 900 |

The venue best bid and offer (BBO) is $27.98 by $28.02. The spread is ask minus bid = $0.04 per share. Midpoint = (bid + ask)/2 = $28.00. Relative spread = 0.04/28 × 10,000 = 14.29 basis points (bp). A national or consolidated BBO comes from a defined set of eligible quotes across venues. An individual buyer typically consumes the offer. Marking at the midpoint does not imply a willing seller there.

Define depth by side and distance. At prices up to $28.05 there are 800 displayed shares to buy. Within five cents below the midpoint there are 2,300 shares bid. A depth total without a price band or number of levels is hard to reproduce. With one side absent, a two-sided midpoint is undefined. A stale carried-forward quote should have an explicit age and status.

### Determine who trades first

**Syllabus**  Price priority · Time priority · Price-time matching · Pro-rata matching · Queue position

Assume a continuous price-time book and all interest displayed. Better-priced eligible orders go first. Among equals, the earlier venue sequence wins. Let two sellers at $28.05 have 200 shares in order S2 and 300 shares in later order S3. Once better offers are gone, an incoming buy for 250 fills S2 for 200 and S3 for 50. The seller arriving later still has 250.

Under a pure size-proportional or **pro-rata** example, the same 250 would allocate 250 × 200/500 = 100 to S2 and 150 to S3. With indivisible units, the venue needs a residual allocation rule. Hybrid rules can include priority tranches or minimum allocations. Pro-rata is a comparison model, not a universal cash-equity rule. A displayed queue can also outrank nondisplayed interest at the same price.

If 1,000 displayed shares are ahead of you, then 300 trade and another 250 disappear, the exact queue can remain uncertain. If those cancellations were ahead, 450 remain ahead. If they were behind, 700 remain ahead. A market-by-price decrement often cannot distinguish the cases. A price change or size increase can assign a fresh priority time. A simple reduction may retain priority under the venue’s rules. Use exchange sequence information, not workstation wall time, for exact order reconstruction.

### Sweep the offers

**Syllabus**  Marketable orders · Liquidity consumption · Slippage

An incoming buy limit is marketable when it reaches eligible asks at or below its limit. A sell limit is marketable against bids at or above its limit. Under resting-price execution, a buy limit of $28.05 does not require paying $28.05 for all units.

**Buy 1,000 at $28.05**  300 at $28.02 → 200 at $28.05 → 300 at $28.05 → 200 remain

Gross cash = 300 × 28.02 + 200 × 28.05 + 300 × 28.05 = $22,431. Divide by 800 filled shares to get $28.03875. For a DAY order that can post, 200 become the new best bid at $28.05. The new ask is $28.10. For immediate-or-cancel, 200 cancel and the old best bid remains. With no further liquidity arriving, a market order for 1,000 could instead take another 200 at $28.10 for a total of $28,051, an average of $28.051.

Adverse slippage on the filled 800 relative to the initial midpoint is 800 × (28.03875 − 28) = $31, equal to 13.84 bp on $22,400. Relative to the initial best offer, walking deeper cost $15. The extra $16 versus midpoint is the cost of crossing the original half-spread on 800. Name the reference before giving a slippage number.

### Interpret imbalance and apparent crosses

**Syllabus**  Order book imbalance · Locked and crossed markets

For displayed bid size B and ask size A, define normalized imbalance I = (B − A)/(B + A). At the first level, (900 − 300)/1,200 = 0.50. Across three levels, (4,400 − 1,700)/6,100 ≈ 0.443. Changing the depth window changes the signal. It has no value if both totals are zero. A positive number describes current displayed asymmetry. It cannot promise a future price increase because orders can execute, cancel or replenish.

A locked view has bid equal to ask. A crossed view has bid above ask. Opposite executable interests should normally interact in a single unrestricted continuous book. Crosses can be legitimate during auction collection or arise between separate venues, asynchronous quote updates, special conditions or a missing delete. Check the same security, currency, phase, price units and sequence before declaring a malfunction. US quotation regulation has changed over time. Check the effective rules for the trading date rather than diagnosing legality from a screenshot.

### Measure impact and rebuild safely

**Syllabus**  Market impact

Market impact concerns price movement attributable to the trade. Immediate depth consumption is observable under the snapshot. Subsequent movement can reflect news or common buying as well. If the midpoint becomes $28.075, its $0.075 rise is an observed change. A causal estimate requires a counterfactual such as comparable windows or a market-adjusted model. Temporary impact can unwind as liquidity returns. A persistent move may include information. Avoid adding an impact estimate again to a shortfall measure that already embeds it.

For an implausible book after packet loss, stop publishing it as current, retain the last good sequence and request prescribed recovery. Install a snapshot with a known boundary, discard earlier covered increments and apply only contiguous successors. Validate order counts, aggregate sizes, market phase and top quotes against an independent source before resuming. An implementation can use ordered price levels, a first-in-first-out queue at each price and an order-ID index for cancellations. One owner per ordering domain avoids racing two consumers against the same size.

### Quick revision

State the book, eligibility, sequence and matching rule. Distinguish spread crossing, depth cost, total slippage and subsequent price movement. Rebuild after a gap before trusting the view.

### Solved practice

**Sell 1,200 at a $27.96 limit into the original book. Compute fills, average and cost against $28. Ignore fees.**

Hint — Consume bids in descending price order. Reverse the buy-side cost sign.

**Solution**  900 at $27.98 return $25,182. Another 300 at $27.96 return $8,388. Total is $33,570 and average $27.975. Decision proceeds were $33,600, so adverse cost is $30 or 8.93 bp. The best bid now has 1,100 at $27.96.

**Three orders at one price have sizes 150, 350 and 500 in that order. Allocate an incoming 400 by price-time and by pure pro-rata.**

Hint — Allocate once in queue order and again by each order’s fraction of 1,000.

**Solution**  Price-time gives 150, 250 and 0. Pro-rata gives 60, 140 and 200. Both conserve 400 shares. Under price-time the first order leaves the queue. Under this pro-rata example all three remain.

### Interview practice

#### Foundation • Why can a buy limit behave like a market order?

If it crosses the eligible offer it can trade immediately. Its limit still caps the price, so a book that runs out of eligible offers can leave a residual.

**Follow-up**  Where does the residual go?

Time in force and routing rules decide whether it rests, seeks another permitted venue or cancels. The price instruction alone is insufficient.

#### Applied • How can the midpoint rise when no new transaction is reported?

A new higher bid or cancellation of the best ask changes quoted prices without a trade. The midpoint follows those quotes while the last print stays fixed.

**Follow-up**  How do you distinguish this from a missing trade?

Compare native quote events and the relevant trade stream with sequence and condition codes. A quote update need not have a matching print.

#### Applied • A buy walks three levels. Is all slippage market impact?

Relative to midpoint, part is the pre-existing half-spread. Part comes from taking deeper liquidity. Any additional delay or market movement depends on the chosen benchmark. I would show the components separately.

**Follow-up**  Can I add them to implementation shortfall?

Only as a decomposition of nonoverlapping terms. Adding observed slippage on top of the same execution-price difference would double-count it.

#### Scenario • An order at the touch waits through 5,000 shares of prints. Was priority violated?

I need the eligible venue, aggressor side, queue ahead, time, display tier and order restrictions. The prints can come from other venues or interest ahead of the order.

**Follow-up**  What data is decisive?

The venue’s own sequenced audit trail and applicable allocation rule are stronger than a consolidated print total. Check whether a replacement reset priority.

#### Senior • How do you avoid a plausible but wrong book after reconnect?

Use a defined snapshot boundary and channel sequence, validate contiguous successors and keep the book marked invalid during gaps. A noncrossed top alone does not establish completeness.

**Follow-up**  How would you test it?

Replay duplicate, out-of-order, missing and stale increments around a snapshot. Compare the complete rebuilt book with a known final state and verify no downstream decisions consumed invalid depth.

### Further reading

- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [BIS — Market liquidity and stress](https://www.bis.org/publ/r_qt0011e.pdf)
- [NYSE / Opening and closing auctions](https://www.nyse.com/trade/auctions)
- [CME / Allocation methods as a comparison](https://www.cmegroup.com/education/articles-and-reports/overview-what-makes-ags-markets-work)
- [SEC — Rule 611 and 610(e) amendments, 18 December 2026](https://www.sec.gov/newsroom/press-releases/2026-136-sec-rescinds-regulation-nms-rules-611-610e)

---

<a id="ch-02-07"></a>

## 02.07  Order Types

“Buy 5,000 without showing the whole order, never pay above $40.10 and finish today.” That instruction combines price, visibility and duration. A senior answer should explain which requirement may prevent completion.

### Immediate execution or price control

**Syllabus**  Market orders · Limit orders

A **market order** seeks execution against eligible interest without a customer-specified limit. Its cost depends on size, depth and prices when the order reaches the matching system. A venue may apply protection bands, reject it in a particular phase or handle a remainder under special rules. A halt or empty book can prevent immediate execution. The last trade is no guarantee of price.

A **limit order** sets a maximum buy price or minimum sell price. It can be passive, immediately aggressive or partially both. If 300 shares are offered at $40.05 and another 700 at $40.12, a 1,000-share buy limited to $40.10 can trade the first 300. With permission to post, the other 700 rest subject to the book state. A market buy consuming both levels costs 300 × 40.05 + 700 × 40.12 = $40,099, averaging $40.099. That average is below $40.10, yet 700 shares traded above the intended per-share limit. An average-price test cannot enforce a hard per-fill bound.

### Triggers are separate from execution

**Syllabus**  Stop orders · Stop-limit orders · Trailing stops

A stop waits for an eligible trigger. A sell stop commonly sits below the market to protect a long position. After election a standard stop becomes a market order. A buy stop above the market can close a short or initiate a purchase. The triggering event may be a qualifying trade or quote, with different session and condition filters by broker or venue. Identify who holds and monitors the stop before interpreting a missing exchange order.

**Stop lifecycle**  Accepted by holder → Dormant → Qualifying trigger → Market or limit child → Fill or live remainder

A stock closes at $52. A sell stop at $50 encounters its first eligible trade at $47.90 after adverse news. If the best bid is $47.80, a resulting market sale may receive $47.80 or lower. A sell **stop-limit** with stop $50 and limit $49.50 instead becomes a limit sell. At $47.80 it cannot execute. Price protection leaves the investor exposed to further decline. An elected stop and a completed sale are distinct states.

A **trailing stop** updates a reference in the favorable direction. With a $2 sell trail starting at $50, the initial stop is $48. If the eligible high becomes $56, the stop rises to $54. A retreat to $55 leaves the stop at $54. A 5% trail at $56 would set $53.20 before rounding. Verify the high-water mark source, rounding, session reset, corporate actions and whether the post-trigger order is market or limit. A restart that forgets the high can materially loosen protection.

### Conceal size or follow a reference

**Syllabus**  Iceberg orders · Hidden orders · Reserve orders · Pegged orders · Discretionary orders

An iceberg exposes only a peak and holds remaining size in reserve. In a simplified 5,000-share order with 500 displayed, the first 500 can trade and a fresh 500 appear with 4,000 still undisplayed. After a further 200 trade, total leaves are 4,300, of which 300 are displayed in this model. “Reserve” describes the replenishment feature. “Iceberg” is a common name for the resulting order. Venues can randomize peaks, assign new priority on refresh or apply other rules. A broker-sliced strategy instead sends separate children, adding network delay and broker-side failure modes.

A fully **hidden order** does not publish a displayed peak on that book. It can still execute and generate reports. It may have lower priority than displayed orders at the same price. In either design, risk must reserve the full live amount, not the visible peak. Repeated replenishment can also reveal the presence of larger interest to observers.

A **pegged order** derives its working price from a moving reference such as the same-side best quote, opposite quote or midpoint, possibly with an offset and hard limit. At $40.00 by $40.08, the midpoint is $40.04. If the midpoint moves to $40.12 and a buy cap is $40.10, the execution must still respect the cap. The venue may suspend, cap, reprice or decline to match under its specific rules. Check behavior on missing references, locked markets and sub-tick midpoints.

A **discretionary order** may advertise a passive price while authorizing a more aggressive price in defined circumstances. A buy displayed at $40.00 with three cents of permitted discretion may interact with eligible interest at $40.02. The maximum discretionary price, activation test and treatment of displayed size matter. A peg continuously references a benchmark under its rules. Discretion defines when the order can depart from a displayed or base price.

### Auction instructions

**Syllabus**  Market-on-open · Market-on-close · Limit-on-open · Limit-on-close

| Instruction | Eligible event | Price condition |
|---|---|---|
| Market-on-open (MOO) | Opening auction | Accepts the applicable auction price, subject to venue controls |
| Limit-on-open (LOO) | Opening auction | Buy at or below limit, sell at or above |
| Market-on-close (MOC) | Closing auction | Seeks the closing uncross price |
| Limit-on-close (LOC) | Closing auction | Participates only if the auction price respects the limit |

At a $40.11 closing auction a buy LOC at $40.10 is ineligible. A buy LOC at $40.11 is price eligible but may receive less than requested due to allocation priority. An MOC can still face venue constraints and admission deadlines. A final continuous print at $40.09 is not the auction price. Confirm the specific primary or alternative auction and any freeze period before promising a cancellation.

### Additional execution conditions

**Syllabus**  Minimum quantity · Post-only instructions · Conditional orders · Venue-specific order behavior

Minimum quantity can apply to the first execution, each execution, an aggregate match or a residual depending on the implementation. An order for 1,000 with a 400 minimum can behave differently against two 250-share offers if aggregation is permitted. A fill-or-kill instruction instead requires the full 1,000 immediately. Always test how a residual below the minimum is handled.

Post-only typically seeks liquidity provision. A marketable post-only order may be rejected, canceled, repriced or treated under a documented exception. Never implement a universal one-tick slide without the venue specification. A conditional block indication expresses willingness to trade under conditions. A matching invitation may require a firm response within a deadline. Reserve eligible quantity during firm-up so the same parent cannot be committed twice. Broker-managed linked conditions can race when separate venues fill concurrently.

### Diagnose a stop that “failed”

Collect the original side, stop, limit, trail, time in force, trigger venue and holder identity. Compare the actual eligible event stream with the chart. A chart may include an after-hours print excluded by the trigger policy. Find the election record, outgoing child, acknowledgment and fills. A valid election with a resting limit is very different from an unelected stop or a rejected child.

Confirm exposure with the broker before any manual instruction. Preserve the original high-water mark and session history. A controlled replay should test a boundary touch, gap, stale quote, restart and duplicate trigger. Ensure there is only one resulting economic instruction. If using this case in an interview, distinguish observing a trigger from designing the order engine.

### Quick revision

Describe side, hard price bound, trigger, visibility, time in force and routing conditions. Execution certainty, price control and information leakage trade off against one another.

### Solved practice

**A 2,400-share iceberg displays 300 at a time. Exactly 1,050 shares execute. Under full peak replenishment after exhaustion, what remains?**

Hint — Count complete peaks, then the partially consumed peak.

**Solution**  Three full peaks consume 900. The fourth has executed 150, leaving 150 displayed. Total leaves are 1,350, so 1,200 are hidden. Risk should reserve 1,350. Venue-specific early refresh can alter the visible split.

**A sell trail of 4% observes eligible prices $80, $84, $83 and $79. The next executable bid is $78.70. What triggers, and is $80.64 guaranteed?**

Hint — Apply the percentage to the highest eligible observation. Separate election from execution.

**Solution**  The initial trigger is $76.80. The high of $84 raises it to $80.64. It remains there at $83. The $79 observation crosses the trigger. A resulting market sell might trade at $78.70 or worse. A limit version could remain open instead.

### Interview practice

#### Foundation • A buy limit is above the best offer. Why did the buyer get a better price than the limit?

The limit sets the maximum. Under resting-price priority an eligible lower offer is taken first. Later fills can reach the cap but cannot exceed it.

**Follow-up**  Could a router validate only the final average?

No. A cheap first fill can conceal an individual execution over the bound. Check each fill and the instruction actually agreed.

#### Applied • Should a trader use a stop or stop-limit to control overnight loss?

A stop prioritizes exit after election and leaves price risk. A stop-limit constrains execution price and leaves nonexecution risk. Neither guarantees the loss amount across a gap.

**Follow-up**  What if the stock is halted?

Find out whether the holder can elect during the halt and how it handles the reopening auction. A queued order may not be immediately executable.

#### Senior • How would you recover a trailing stop after service failure?

Persist the reference high or low, last applied event sequence, current trigger and election identity. Reconcile any child already transmitted before resuming updates.

**Follow-up**  Why not rebuild from the latest quote?

It loses the path-dependent high-water mark. Replay eligible observations from a verified checkpoint under the original trigger policy.

#### Scenario • Why was a post-only order rejected even though the local price was passive?

The book may have changed in transit, the venue can use a different reference, or the session and order combination may be unsupported. Compare receipt-time conditions and the venue reject code.

**Follow-up**  Would you automatically resend it one tick away?

Only if the approved strategy authorizes that behavior. A new price can alter priority, mandate compliance and execution likelihood.

#### Senior • An invited conditional order overlaps a live child elsewhere. Can the desk firm the entire quantity?

Check uncommitted capacity, reservations and any enforceable contingent rules first. A pending cancellation elsewhere can still trade. Firming the full amount may overcommit the parent.

**Follow-up**  What happens when the invitation expires?

Release only a confirmed expired reservation with no uncertain live response. Preserve late replies and reconcile remote state if transmission crossed the deadline.

### Further reading

- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [SEC Investor.gov / Understanding order types](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-14)
- [Cboe / US equities FIX specification](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-u.s.-equities-fix-specification/)
- [NYSE / Opening and closing auctions](https://www.nyse.com/trade/auctions)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)

---

<a id="ch-02-08"></a>

## 02.08  Time in Force and Trading Instructions

A DAY limit and an immediate-or-cancel limit can have identical prices and fills but leave different exposure. Time in force controls when the order is eligible and what happens to the rest.

### Choose an effective lifetime

**Syllabus**  DAY · Good Till Cancelled · Good Till Date

A **DAY** order normally expires at the end of the applicable trading day or eligible session under the broker and venue profile. It might cover regular hours only, several sessions or an explicitly selected extended window. A DAY order accepted after the current session may be rejected, held for the next session or processed under another documented policy. Record the assigned business date and trading window.

A **Good Till Cancelled (GTC)** instruction asks the holder to retain an order until execution or cancellation, subject to maximum age and event policies. A broker may expire it after a defined period, cancel it on a corporate action or represent it daily through short-lived venue orders. Yesterday’s venue expiry does not necessarily terminate the investor’s parent. Conversely, a local GTC label cannot prove the broker still recognizes the instruction.

A **Good Till Date (GTD)** instruction specifies an expiry date or timestamp. A broker might permit several days while the destination accepts only an intraday expiry. For example, the cited Cboe US equities FIX profile specifies same-day UTC ExpireTime constraints for its GTD handling. This implementation detail illustrates why a generic protocol code does not define every permitted duration.

### Immediate instructions and auctions

**Syllabus**  Immediate Or Cancel · Fill Or Kill · At the Opening · At the Close

| Instruction | Available now, 650 of 1,000 at acceptable prices | Remaining exposure |
|---|---|---|
| Immediate Or Cancel (IOC) | Can execute 650 immediately | 350 cancel under the assumed native instruction |
| Fill Or Kill (FOK) | Executes nothing when the full 1,000 cannot be secured | Zero after terminal confirmation |
| DAY limit | May execute 650 | 350 can remain live |
| At the Opening | Waits for the specified opening event if accepted | Use the auction’s unexecuted balance policy |
| At the Close | Waits for the specified closing event if accepted | Use the closing auction response and residual rule |

A native FOK tests full immediate executability under a single matching rule. An all-or-none instruction can sometimes wait for its full size rather than requiring immediate action. Sending several independent IOC children does not implement an atomic cross-venue FOK. One destination might fill 600 while the second loses the other 400. A cancellation cannot undo the first execution.

“At the Opening” and “At the Close” select events. Market and limit conditions decide price eligibility at that event. A broker scheduling an ordinary market order at 15:59:59 is not equivalent to an exchange-accepted MOC. A halt can delay an opening, trigger a separate reopening or remove the expected event. Follow the actual auction and terminal reports.

### Map the contract through the gateway

**Syllabus**  Session-specific instructions · Venue and broker support differences

**Instruction mapping**  Client intent and clock → Broker parent policy → Venue child capability → Acknowledgment → Expiry or execution evidence

In a common Financial Information eXchange (FIX) 4.4 representation, tag 59 carries TimeInForce. Familiar values include 0 for Day, 1 for GTC, 2 for At the Opening, 3 for IOC, 4 for FOK, 6 for GTD and 7 for At the Close. GTD can involve ExpireDate (432) or ExpireTime (126) according to the profile. Tag 432 is a local market date, while 126 is a UTC timestamp. Treat the fields as different datatypes. Some venues use extra session codes. Validate against the negotiated dictionary, supported order types and broker contract.

~~~text
35=D|11=T8|55=ALDR|54=1|38=1000|40=2|44=28.05|59=3
35=8|11=T8|37=Z8|17=R1|150=F|39=1|32=650|31=28.02|14=650|151=350
35=8|11=T8|37=Z8|17=R2|150=4|39=4|14=650|151=0
~~~

These are selected FIX 4.4 application fields with pipes in place of SOH. Standard headers, sequence numbers and checksums are omitted. T8 requests a buy IOC. The intermediate trade reports 650 cumulative and 350 leaves. The profile in this example reports a final cancellation of the unfilled quantity. Some flows report expiration or consolidate results differently. Event type 150 describes what happened and order status 39 describes the reported state. The final 650 shares still belong in positions. Tag 151 falling to zero does not mean 1,000 filled.

### Expiry is a distributed event

**Syllabus**  Expiry handling

Suppose a broker holds P9 for three days. On day one a child fills 400 of 1,000 and expires with 600 unfilled. A day-two child can be submitted only after reconciling the first child and any late reports. If a delayed valid 100-share execution changes cumulative fills to 500, available parent capacity is 500. Reissuing 600 without reconciling creates a possible 100-share overfill. A new venue order normally establishes new queue priority.

Store the investor’s original instruction, venue-local calendar, normalized UTC deadline, component responsible for expiry and an auditable link across daily child IDs. Distinguish time to stop submitting from evidence all live children have ended. A broker timer might send a cancellation at the deadline. A network outage can prevent it arriving. Mark such orders uncertain, retain the risk reservation and query approved status sources.

### Diagnose an unexpected overnight order

Check if the business date rolled while the session remained connected, whether the order was broker-held, whether a cancel was rejected during an auction freeze and whether the view missed a terminal report. Compare local intent, outbound fields, broker acknowledgment and venue status. Ask separately whether yesterday’s child is dead and whether its parent can create another.

For certification, test both sides of the cutoff, early close, an unsupported GTC combination, a partial IOC, zero-fill FOK and a disconnect at expiry. Do not silently downgrade FOK to IOC or GTD to DAY. Reject unsupported semantics with a clear explanation or use an explicitly agreed implementation.

### Quick revision

Price controls acceptable terms. Time in force controls eligibility and residual behavior. Resolve investor parent, broker timer and venue child state separately before releasing reserved exposure.

### Solved practice

**An IOC for 2,000 buys 300 at $12.00 and 900 at $12.02. The terminal message says canceled. Compute cash, average, cumulative and leaves.**

Hint — Use only executed units as the average-price denominator.

**Solution**  Cash = $3,600 + $10,818 = $14,418. Average is $12.015 on 1,200. Cumulative is 1,200, leaves zero and 800 canceled. A native FOK on an unchanged book with only this size eligible would execute zero.

**A three-day parent is for 5,000 shares. Day one fills 1,200. Day two fills 1,600. A delayed correction reduces the day-one fill by 100. What may be submitted on day three if all children are dead?**

Hint — Recompute effective executions, including the signed correction.

**Solution**  Effective cumulative is 1,100 + 1,600 = 2,700. Remaining capacity is 2,300. Reconfirm parent validity, corporate actions and the corrected broker state before using it. If a 500-share child were still live, only 1,800 would be free.

**A closing buy limit of 20 receives 200 of 500 at 19.98. The rest expires and is acquired next day at 20.10. Compute the shortfall against the close.**

Hint — Only the carried shares missed the closing price.

**Solution**  The delayed purchase costs 300 × (20.10 − 19.98) = 36 extra before charges. Confirm terminal expiry before the new order. Neither a crossing indicative price nor a cancel request confirms expiry.

### Interview practice

#### Foundation • Can a canceled order still create settlement obligations?

Yes. Cancellation normally terminates the remaining working quantity. Prior executions remain trades until separately corrected or busted.

**Follow-up**  Which quantities matter?

Reconcile original or amended size, effective cumulative fills, open leaves and canceled residual. A terminal status alone cannot reconstruct cash.

#### Applied • What does Good Till Cancelled really promise?

The broker maintains the instruction under its agreed maximum lifetime, event and session policies. It may submit separate daily children if the venue lacks native persistence.

**Follow-up**  How would you discover that implementation?

Trace the stable parent identity and overnight records to each venue order ID. Check how daily expiry and re-entry are reported to the client.

#### Senior • Why is a cross-venue FOK difficult to emulate?

Independent books cannot ordinarily guarantee simultaneous conditional commitment. If one child executes and another fails, the first fill is real.

**Follow-up**  Could a broker offer an equivalent economic outcome?

Potentially through a separately agreed commitment or principal arrangement. Establish who assumes the residual risk, capacity, pricing and reporting before calling it equivalent.

#### Scenario • The client’s GTD expired an hour early. What do you check?

Compare the input local time, actual exchange zone on that date, UTC conversion, venue calendar, early close and the broker’s timer. Determine whether a date-only field was treated as a timestamp.

**Follow-up**  How do you prevent recurrence?

Store both original intent and resolved instant. Test daylight-saving transitions, ambiguous times, holidays and the venue’s maximum accepted duration.

#### Scenario • A cancel sent at the deadline has no response. Can I free buying power?

The order may still trade. Keep uncertain quantity reserved and reconcile broker status and executions. Tell the desk how many shares are potentially exposed.

**Follow-up**  What if a duplicate terminal report arrives?

Apply the state transition once using stable identity and version checks. Confirm no second release of buying power or change to booked fills.

### Five-stage interview · An auction order at the cut-off

Try each question aloud before checking the reasoning. Related practice is in Project 01.

#### 1. A dealer wants 1,000 shares at the close with a maximum price of 50. What instruction fits?

If the venue supports it, a buy limit-on-close makes the order eligible for the closing auction while protecting the upper price. A market-on-close surrenders price protection. A regular day limit can execute earlier and may have different auction eligibility.

#### 2. The indicative match is 49.97. Why can the fill still be zero?

Indicative imbalance and match price change as eligible orders arrive or leave. If the final uncross is 50.01 the buy limit is outside the match. At exactly 50 the order can still be rationed by the venue’s allocation rule.

#### 3. The auction prints 50 and only 300 execute. What should the OMS store?

Link the auction execution ID to the 1,000 parent, record 300 shares and 15,000 gross consideration. Keep 700 unresolved until the terminal report. On confirmed expiry, show zero live leaves and 700 unfilled. These numbers answer different questions.

#### 4. The broker rejects a cancellation near the freeze. Can the dealer try another route?

A cancel rejection can leave the original order eligible. Confirm venue time, instruction, accepted version, cumulative quantity and auction result with the broker. Reserve possible fills during the uncertainty window. A replacement elsewhere could double exposure.

#### 5. How do you compare this outcome with continuous execution?

Report participation at the official close separately from completion, opportunity cost and pre-close market impact. If the 700 are later acquired at 50.20, the extra cash relative to the close is 140 before fees. Attribution depends on the client’s actual benchmark and permission to carry.

### Further reading

- [SEC Investor.gov / Understanding order types](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-14)
- [Cboe / US equities FIX specification](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-u.s.-equities-fix-specification/)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FINRA / Adjustments to orders, Rule 5330](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5330)

---

<a id="ch-02-09"></a>

## 02.09  Trading Sessions

At 09:30 a broker acknowledges an order, the chart shows an indicative price and the execution blotter is empty. Is the order late? Begin with the market state for this security, not the wall clock.

### A trading day is a sequence of permissions

**Syllabus**  Pre-market · Opening auction · Continuous trading · Intraday auctions · Closing auction · Post-market

Before the core session, a venue can accept orders into a pre-open queue, run a separate pre-market session with actual matching, or do both in different books. Prices can be thinner, spreads wider and order choices narrower. A quote from extended hours may be outside a regular-hours stop’s trigger policy. Identify whether the instrument was trading or merely collecting interest.

**Illustrative phases**  Pre-open collection → Opening uncross → Continuous book → Closing uncross → Eligible late trading

An **opening auction** pools eligible interest and forms a single opening price. It can absorb overnight information without forcing the first tiny trade to set a reference. The core session can start while a particular stock awaits its opening. A security-specific delay is especially important for new listings, news and order imbalances.

In **continuous trading** incoming eligible interest can match resting orders immediately. In an **intraday auction** a venue temporarily collects interest again, either on a schedule or after an interruption. Existing orders can carry forward, be excluded or require re-entry under the relevant rules. A reopening auction needs its own phase and message identifiers. Do not assume an opening-only instruction survives until any later auction.

Closing auctions concentrate benchmark-linked demand, including fund rebalances. Admission, modification and cancellation can have different deadlines. For example, NYSE’s published normal-day timetable specifies a 3:50 p.m. Eastern cutoff for ordinary MOC and LOC entry, with conditions for offsetting significant imbalances and restrictions on cancellation. A broker can impose an earlier deadline. Other NYSE Group markets have different schedules. A post-market execution on an eligible extended-hours venue can occur after the official close without changing that closing auction print.

### Calculate the indicative auction price

**Syllabus**  Auction imbalance · Indicative auction price

At candidate price p, demand B(p) includes eligible buys with limits at least p. Supply S(p) includes sells with limits at most p. Under our simplified auction, executable shares equal min(B,S). Signed imbalance B − S is positive for excess demand. Market orders, reserve, price collars and special interest can change a real calculation.

Enter buys of 100 at $51 and 200 at $50, and sells of 120 at $49 and 160 at $50. Use the submitted prices as candidates. This is also the opening fixture in the simulation.

| Price | Buy demand | Sell supply | Matched shares | Buy minus sell |
|---|---|---|---|---|
| $49 | 300 | 120 | 120 | +180 |
| $50 | 300 | 280 | 280 | +20 |
| $51 | 100 | 280 | 100 | −180 |

At $50 the maximum 280 shares trade. Count each share once, despite two sides participating. A more aggressive 100-share buy at $51 receives the common $50 price. Under our priority model the buy at $50 receives 180 and has 20 remaining. Imbalance is a quantity at a candidate price, not an instruction to buy 20 more.

Cancel the 160-share offer before the freeze. Both $49 and $50 now match 120, each with 180 excess demand. A tie-break is necessary. The lab first minimizes absolute imbalance, then distance from a $50 reference, then uses the lower tied price. It chooses $50 here. Real venues specify their own candidate set, tie-breaks, price collars and publication conventions. An indicative match can move as new orders arrive. Only the final uncross and allocation establish a trade.

### Distinguish interrupted states

**Syllabus**  Trading halts · Suspensions · Circuit breakers · Volatility interruptions

A security-specific **halt** can permit news dissemination or address regulatory concerns. A **suspension** can involve a different authority and process. The US Securities and Exchange Commission (SEC) can suspend trading in a stock for up to ten trading days under its statutory authority. Do not infer automatic normal liquidity, quote eligibility or reopening from the end of that interval.

The US Limit Up-Limit Down plan uses security-specific bands around a reference. Under the plan’s standard limit-state sequence, failure to exit the limit state within 15 seconds can lead to a five-minute trading pause declared by the primary listing exchange. Resumption may take longer and depends on the reopening process. A quote touching a boundary is insufficient evidence of the exact exchange state. Consult the status messages.

A US **market-wide circuit breaker** uses declines in the S&P 500 from its previous close. On a normal full session, the published levels are 7%, 13% and 20%. The first two levels can cause a 15-minute halt when reached before 3:25 p.m. Eastern, once per level that day. A Level 3 event ends trading for the day. Early-close rules differ. An individual share falling 7% cannot by itself trigger this mechanism.

A volatility interruption in another market might instead extend an auction or apply a cooling-off period with trading inside limits. For a cross-market application, model allowable actions such as new, modify and cancel for each phase. A single open/closed flag loses essential information.

### Convert local schedules into reliable timers

**Syllabus**  Market holidays · Time zones and daylight saving

Use the venue’s local calendar and an actual zone such as America/New_York. A 09:30 Eastern core open is 14:30 UTC under standard time and 13:30 UTC under daylight time. London and New York can switch on different Sundays, temporarily changing their overlap. Fixed offsets cannot handle that reliably. Persist UTC instants for comparison plus the business date, calendar version and local event name for audit.

A holiday can close one venue while a linked receipt still trades abroad. An early close moves routine cutoffs and affects scheduled benchmark windows. Trading calendars and cash or securities settlement calendars serve different purposes. A service that started correctly yesterday can still be wrong if its cached calendar omits an emergency closure.

### Incident drill, rejected closing cancels

A client sends a cancel at 15:51 Eastern on a normal NYSE session. Capture the venue, order category, broker receipt, outbound time, market phase and reject. In the cited MOC example the restriction is a plausible explanation. Obtain live status, preserve the existing auction exposure and avoid sending a second order as compensation. Monitor the final auction, any delayed fill reports and residual handling.

If the client’s screen still allowed cancellation, check the schedule it displayed and whether it distinguished “request sent” from “confirmed canceled.” Verify fixtures for normal close, shortened session, late imbalance exception and a symbol-specific halt. When describing a desk incident, separate what you observed at the broker from any conclusion about exchange behavior.

### Quick revision

Use security state, venue phase, calendar and event eligibility. Indicative price is provisional. Compute executable volume and imbalance before applying tie-breaks. A freeze, a pause and a suspension require different responses.

### Solved practice

**An auction adds 60 shares to sell at $50 to the original fixture. What changes if all else is fixed?**

Hint — Recompute eligible supply at each price, including the new order at $51.

**Solution**  At $49 supply remains 120. At $50 and $51 it becomes 340. Matched volumes are 120, 300 and 100. The clearing price remains $50 but imbalance changes from +20 to −40. Under price-time priority the newest $50 seller fills 20 and retains 40.

**A scheduler uses 14:30 UTC throughout the year for a 09:30 New York open. What failure appears in summer? How would you test an early close?**

Hint — Resolve both a winter date and a summer date through the venue time zone.

**Solution**  During daylight time 14:30 UTC is 10:30 local, one hour late. Derive the correct 13:30 UTC start from the calendar. Test the published early-close date separately and verify order cutoffs, strategy duration and end-of-day tasks, not just the clock display.

### Interview practice

#### Foundation • Can there be a changing opening price with no executions?

Yes. The venue may disseminate a hypothetical uncross price while collecting orders. Changes to eligible quantities move that indication without committing any trade.

**Follow-up**  What tells you the opening happened?

Look for the official uncross or opening trade, market-state transition and the specific order’s execution report. A valid market opening need not fill every order.

#### Applied • Why can an at-price closing limit receive only a partial fill?

The opposite side can be smaller. Better prices or higher-priority categories can use some available quantity before pro-rata or time allocation at the clearing price.

**Follow-up**  Which data would you ask for?

Final auction price and volume, order timestamp, limit, participation category and the venue allocation rule. A public imbalance alone cannot reconstruct one client’s result.

#### Scenario • The whole market is trading except one symbol. Do you fail over the gateway?

First check the symbol’s official phase, recent notices and activity on comparable routes. A legitimate instrument halt will survive a network failover and may require no infrastructure change.

**Follow-up**  When would you suspect your system?

A valid external resume with continuing stale status on just one internal consumer suggests a missed event, cached state or mapping problem.

#### Senior • How would you prevent a strategy from trading on a stale open status?

Consume sequenced status events, enforce freshness and combine the live state with scheduled permissions. An unknown state should follow a documented conservative policy.

**Follow-up**  What is the recovery test?

Recover the current authoritative phase and sequence, reconcile live orders, then confirm authorized child actions work without releasing duplicate queued submissions.

#### Scenario • Can a price-band pause and market-wide halt overlap?

Yes. They refer to different scopes and triggers. Store both status reasons and recompute eligibility from all active restrictions.

**Follow-up**  What if only the market-wide event ends?

A symbol-specific restriction can remain in force. Require the appropriate instrument state before resuming orders in that security.

### Further reading

- [NYSE / Opening and closing auctions](https://www.nyse.com/trade/auctions)
- [NYSE / Trading hours and calendars](https://www.nyse.com/trade/hours-calendars)
- [NYSE / Market-wide circuit breakers](https://www.nyse.com/publicdocs/nyse/NYSE_MWCB_FAQ.pdf)
- [US exchanges and FINRA / Limit Up-Limit Down Plan](https://www.luldplan.com/)
- [SEC / Trading suspensions](https://www.sec.gov/enforcement-litigation/trading-suspensions)
- [HKEX / Securities trading mechanism](https://www.hkex.com.hk/Services/Trading/Securities/Overview/Trading-Mechanism?sc_lang=en)

---

<a id="ch-02-10"></a>

## 02.10  Long and Short Selling

A trader sells 1,000 shares at $50 and buys them back at $47. The price move earns $3,000. How much survives borrowing fees, distributions and execution costs, and could the trade have been closed earlier against the trader’s wishes?

### Translate order side into exposure

**Syllabus**  Buying and selling · Long positions · Covered short selling · Naked short selling concepts

A purchase adds shares and a sale removes them. A long position benefits from a rise, before costs. A purchase can also cover an existing short. Selling 700 while long 500 takes the economic position through zero to short 200. Whether and how that instruction can be entered or marked depends on ownership, delivery expectation, account aggregation, trading permissions and local rules. A simple net arithmetic result does not establish the permitted regulatory marking.

For a conventional covered short, the seller sells stock they do not own and uses a stock loan or other appropriate delivery arrangement to deliver it. A later purchase can supply equivalent shares for return to the lender. Price gains are bounded by a fall toward zero in an ordinary stock. Losses have no comparable theoretical upper bound. Sale proceeds may be restricted and collateral can be required in addition.

A naked short sale generally describes selling short without borrowing or arranging to borrow in time for delivery. It can contribute to a failure to deliver. Delivery failures can also occur after long sales or operational errors. Neither a short-sale print nor a settlement fail alone establishes misconduct. Determine the applicable rule, exception and facts. Some markets impose stricter pre-borrow or other conditions.

### From locate to return

**Syllabus**  Locate requirements · Stock borrowing · Borrow availability

**Short lifecycle**  Check permissions and locate → Sell with correct marking → Borrow and deliver → Monitor loan and collateral → Buy to cover → Return equivalent securities

A **locate** is a documented basis for expecting borrow availability under the applicable process. A **borrow** is the actual loan of securities under agreed terms. A locate reference is neither a guarantee of supply forever nor proof of delivery. US Regulation SHO Rule 203 generally requires the broker-dealer to obtain and document the required basis before effecting a short sale, subject to exceptions. Requirements can depend on security and participant status. An easy-to-borrow designation from the wrong date is unreliable evidence.

A lender supplies securities through a lending arrangement. The borrower posts eligible collateral, which may be marked and adjusted. Inventory can disappear as lenders sell, withdraw supply or allocate it elsewhere. Hard-to-borrow securities can attract higher and changing fees. Track available supply, reserved demand, executed quantity, actual loan balance, expiry and recalls separately. Avoid two routes consuming one available allocation. Use an authorization-scoped reservation and reconcile unused amounts without assuming a rejected request had no effect.

US Rule 200 addresses sale marking. Rule 201’s short-sale price test is generally triggered by a decline of at least 10% from the previous close for a covered security. During the applicable restriction, executions or displays at or below the current national best bid are generally restricted unless an exception applies. The restriction normally covers the rest of that day and the following trading day. This is not a blanket ban. Rule 204 addresses close-out of failures at the clearing-participant level. Timing and exceptions depend on the facts. Consult compliance before applying a specific exemption or deadline.

### Price restrictions, recalls and forced trades

**Syllabus**  Short-sale restrictions · Short squeeze · Buy-ins · Recall risk

With a previous close of $50, a decline to $45 meets the 10% threshold in the simplified example. If the restriction is active and the current national best bid is $44.98, an ordinary covered short-sale order priced to execute at $44.98 faces the price test. A documented eligible exception is a separate decision. A buy to close a short is a purchase. Confirm the official restriction state instead of independently treating every price move as a trigger.

A recall means the lender wants stock returned under the agreement. The borrower can seek replacement supply where permitted, or may need to cover and return stock by the contractual deadline. A **buy-in** is a purchase arranged to obtain securities needed to satisfy a delivery or return obligation under applicable procedures. It is distinct from a customer voluntarily taking profit and from a broker liquidating positions for margin deficiency.

In a **short squeeze**, price increases create losses and increase collateral pressure. Borrow can get scarcer or more expensive. Covering purchases can push prices higher, especially in thin books. A $50,000 short marked up 40% loses $20,000 before charges. The collateral requirement can increase at the same time. A good thesis for the eventual price is no guarantee of funding until that price arrives.

### Reconcile the complete economics

**Syllabus**  Borrow fees · Short-position P&L

Let Q be positive shares sold short. Price P&L = Q × (sale price − cover price). In this illustration the loan charges an annualized simple fee on daily marked value using actual calendar days over 360. Assume no collateral rebate, interest, taxes or FX, full size throughout and the stated accrual dates. Other loans may use collateral values, minimums or a changing rate.

| Accrual interval | Marked loan value | Annual rate | Fee |
|---|---|---|---|
| First 5 days | 1,000 × $50 = $50,000 | 12% | 50,000 × 0.12 × 5/360 = $83.33 |
| Next 5 days | 1,000 × $48 = $48,000 | 18% | 48,000 × 0.18 × 5/360 = $120.00 |

Gross price gain is 1,000 × ($50 − $47) = $3,000. The borrower owes an illustrative $0.40 equivalent distribution for each share on loan, or $400. Commissions and charges total $36. Net = 3,000 − 83.3333 − 120 − 400 − 36 = $2,360.67. Using the last borrow rate for all ten days changes the result. A cover trade can occur before the stock loan actually closes. Use the agreed loan accrual convention and actual return confirmation.

### Incident drill, the book is flat and borrow continues

At day-end the trading ledger shows zero shares after a 1,000-share purchase, but the lending report still bills 1,000. Check whether the purchase has settled, whether the return was instructed, whether the lender accepted it and whether a second account or loan remains. Align the holding location, settlement date, collateral statement and fee cutoff. Check for prior partial covers and a distribution owed across the ex-date.

Alert stock-loan operations if a recall deadline is near. Avoid submitting another purchase simply because the loan remains open. Validate delivery, loan closure and collateral release separately. For an interview, describe whether you personally checked order marking, trading status or the financing records. Do not imply authority to grant an exception.

### Quick revision

Order side changes the position. Marking, locate, borrow, settlement and stock return answer separate questions. Deduct time-varying loan charges, equivalent distributions and fees from the signed price result.

### Solved practice

**Short 500 shares at $80 and cover at $84. Borrow is 9% for eight calendar days on constant $40,000 under ACT/360. Costs are $20. Find net P&L before any income.**

Hint — A price increase hurts the borrower. Fees increase the loss.

**Solution**  Gross loss = 500 × ($80 − $84) = −$2,000. Borrow = $40,000 × 0.09 × 8/360 = $80. Net is −$2,100. Restricted proceeds do not provide an appropriate standalone return denominator.

**Two desks each request 700 against 1,000 available shares. The first reserves 700, executes 500 and has 200 still live. What can the second desk use? What changes on a confirmed cancel?**

Hint — Separate executed demand from still-reserved demand under the fictional shared pool.

**Solution**  Only 300 remain free. On confirmed cancellation of the 200 and release under the supply policy, capacity can rise to 500. Executed demand still needs delivery. Revalidate the source availability and any locate-specific restrictions before allocation.

### Interview practice

#### Foundation • Is a short profitable as soon as its sale proceeds arrive?

The proceeds are paired with an obligation to return equivalent securities. The short gains only as the price to cover falls relative to sale proceeds after costs.

**Follow-up**  Why can the marked result differ from cash?

Collateral restrictions, pending settlement, accruals and unrealized price movement can affect different ledgers at different times.

#### Applied • Can a valid locate coexist with a delivery failure?

Yes. A locate documents an expectation under the rules. The loan may become unavailable, instructions may mismatch or deliveries may fail operationally. Investigate the actual settlement chain.

**Follow-up**  Does that prove a prohibited sale?

No. Preserve marking, locate evidence, timing, actual borrowing and fail records for an authorized compliance determination.

#### Scenario • A profitable short is recalled. Why can the client lose money from here?

Replacement borrow may be expensive or unavailable and covering a large position can move the price. The client may be forced to buy earlier than intended.

**Follow-up**  Which deadline matters?

Check the contractual recall and delivery deadlines, settlement calendar and the broker’s operational cutoff. A trade today may deliver too late.

#### Senior • Why would a downstream short-sale control reject only one route?

The routes may use different legal entities, data feeds, restricted-state timestamps, account permissions or marking translations. Compare the original side, position basis and restriction snapshot at the same event time.

**Follow-up**  Should support change it to a long sale?

Only a properly authorized determination based on actual ownership and applicable rules can change marking. A reject does not authorize reclassification.

#### Applied • How can a short lose money while the price falls?

Borrow, distributions and trading costs can exceed the gross gain. A $100 price gain with $140 combined costs is a $40 loss.

**Follow-up**  How would you isolate the cause?

Rebuild daily marked borrow value, annualized fee changes, accrual days and dividend obligations. Reconcile cover date separately from stock return.

### Further reading

- [SEC — Regulation SHO](https://www.sec.gov/investor/pubs/regsho.htm)
- [SEC / Regulation SHO staff guidance](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions-8)
- [SEC Investor.gov / Short sales](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-51)
- [SEC Investor.gov — Understanding margin accounts](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/understanding-margin-accounts-investor-bulletin)

---

<a id="ch-02-11"></a>

## 02.11  Institutional Equity Trading

A portfolio manager sends 60 equities to one broker and receives a single completion update. What must still balance on each line? Trace the mandate, broker capacity, execution, allocation, charges and delivery.

### Establish whose capital is at risk

**Syllabus**  Agency trading · Principal trading · Riskless principal trading

An **agency** broker arranges or executes a customer’s order as agent. The customer generally bears the market movement during execution and pays an agreed charge. A **principal** dealer trades against its own account. For a block, the dealer may quote an immediate price and assume the inventory risk of subsequent hedging or distribution. The spread or quoted concession can compensate it for that risk.

In an illustrative US **riskless principal** transaction, a broker-dealer receives the customer order, trades as principal to satisfy that order and offsets with the customer at the same underlying price, excluding the separately relevant remuneration. It acts in principal capacity even though the linked executions remove most directional inventory exposure. Conditions for reporting depend on the market and facility. FINRA Rule 6380A gives one concrete US reporting framework. Do not classify an unrelated inventory sale as riskless principal merely because the book ends flat.

| Evidence | Agency | Committed principal | Riskless principal example |
|---|---|---|---|
| Customer relationship | Broker acts for client | Dealer supplies its own quote | Dealer fills a prior client order through linked trades |
| Key economic check | Executed prices and charges | Agreed client price and capacity | Linked sides, quantity, timing and underlying price |
| Frequent reconciliation error | Counting broker copies twice | Applying agency fees to an all-in quote | Treating both economic legs as two customer purchases |

For 50,000 shares filled at $20.02 on agency terms with $0.004 per share, total cash is $1,001,000 + $200 = $1,001,200. A principal quote of $20.025 all-in costs $1,001,250. The $50 difference is small relative to a one-cent move on the block, which is $500. Compare firm size, timing, completion risk and policy before declaring one route better.

### Decide what the broker is solving

**Syllabus**  High-touch trading · Low-touch trading · Program trading · Basket orders · Block trading · Portfolio trading

**High-touch** execution uses human judgment and communication, often useful for finding natural counterparties in a thin stock, negotiating a block or managing information leakage. **Low-touch** execution uses electronic routing or an algorithm with standardized parameters. It scales across many names and produces structured evidence. A trader still needs exception controls. A high-touch broker can use an algorithm, and a low-touch route can be principal. Handling style and legal capacity are independent.

A **basket** is the group of lines and associated quantities or weights. **Program trading** coordinates a group of trades under shared instructions, often electronically. Formal exchange definitions can add specific thresholds. **Portfolio trading** treats the combined risk and cost as the objective. A broker can work individual lines as agent or commit capital to a list under a negotiated arrangement. **Block trading** emphasizes unusually large size relative to normal liquidity, sometimes a single name. A regulatory threshold and the desk’s economic assessment need not match.

Suppose the basket buys $2m of A with beta 1.2 and sells $2m of B with beta 0.8. Net dollar change is zero. Intended beta-adjusted change is +$2.4m − $1.6m = +$0.8m. If all buys complete but only half the sells do, the executed change is +$2.4m − $0.8m = +$1.6m. The desk has $0.8m excess factor exposure relative to its target. Tracking completion by line count alone misses this. A temporary hedge introduces basis, cost and authority questions.

### Encode the mandate and commission

**Syllabus**  Execution instructions · Broker selection · Commission structures

**Mandate to delivery**  Portfolio targets → OMS and controls → Execution management system → Broker and venues → Allocations and confirmations → Custody

Specify instrument and venue permissions, side, units, hard limit, urgency, start and stop time with zone, benchmark, participation cap, auction eligibility and residual policy. Clarify whether the benchmark is a goal or guarantee. If the client says “finish by close, never exceed 10% participation,” the constraints may conflict when trading volume collapses. Obtain a documented precedence or escalation rule before releasing orders.

Select brokers on execution capability for the actual names, liquidity access, reliability, handling of restricted instruments, operational quality, cost and conflicts. Keep a decision record. Measure rejects, response latency and settlement breaks alongside execution quality. Confidential basket information should be available only to authorized recipients. Distributing the entire list to many desks may disclose more intent than necessary.

Commissions can be per share, a percentage of consideration, fixed per ticket, minimum-based or tiered. For 10,000 shares at $25, $0.004 per share costs $40. Two basis points of $250,000 cost $50. A $60 minimum makes either $60 under that agreement. If two separate 5,000-share tickets each incur the minimum, charges can become $120. Verify whether the minimum applies per order, execution, aggregation or account. Reconcile exchange charges, taxes and FX independently from broker commission.

### Allocate and settle at account level

**Syllabus**  Settlement instructions

The order management system (OMS) stores portfolio intent, restrictions and intended allocation. An execution management system (EMS) manages routes and fills. After a composite fill, allocation creates fund-level trades according to the approved method. If 60% belongs to A and 40% to B, a 12,500-share partial execution gives 7,500 and 5,000 under a simple pro-rata policy. Fractional outcomes require an established fair rounding policy. Repeatedly assigning the best fills to one fund is a governance concern.

Standing settlement instructions (SSIs) identify the approved custody account, place of settlement, agent and related cash details for the market and entity. Resolve them by account, instrument class, currency, date and applicable relationship. A change communicated through an unverified message must follow authenticated verification and approval. A valid broker trade can fail because the receiving instruction picked an obsolete account.

### Incident drill, one rejected leg in a rebalance

A basket header says accepted. One sell line failed a borrow check and the corresponding buys continue filling. Rebuild each line’s requested, filled, live and rejected quantity. Compare risk-weighted completion against the target and identify what can still trade. Tell the portfolio trader the excess exposure, the exact constraint and which decisions need authorization.

Avoid retrying the entire list. Confirm whether the rejected line can be fixed under the original mandate, then use a scoped amendment with a stable basket version and line identity. Reconcile all outstanding children, updated allocations and confirmations before closing. When describing personal experience, distinguish preparing the file, validating a mapping, managing the incident and making the investment decision.

### Quick revision

Capacity defines the broker’s role. Handling style defines how the order is worked. Basket completion requires line-level, portfolio-risk, fee, allocation and settlement checks.

### Solved practice

**A $4m buy with beta 1.1 is complete. A $4m sale with beta 0.9 is 75% complete. Compute the target, achieved beta-adjusted change and gap.**

Hint — Use signed executed dollars for each leg.

**Solution**  Target = $4.4m − $3.6m = +$0.8m. Achieved = $4.4m − $2.7m = +$1.7m. Excess is +$0.9m. One million dollars of unfinished sales explains the gap. Check still-live orders before proposing a hedge.

**A 10,001-share fill must be allocated 60/40. Assume the policy floors both exact allocations then gives residual units to the largest fractional remainder. The price is $21. Verify quantity and cash.**

Hint — Compute fractional claims before choosing where the last share goes.

**Solution**  The exact claims are 6,000.6 and 4,000.4. After flooring, one share remains, awarded to A. A gets 6,001 worth $126,021 and B gets 4,000 worth $84,000. Total $210,021. Use this rule only when specified by the allocation policy.

### Interview practice

#### Foundation • Are agency and low-touch the same thing?

Agency describes legal capacity. Low-touch describes a largely automated handling process. A high-touch desk can also execute as agent.

**Follow-up**  Which record confirms capacity?

Check the agreed execution terms, trade confirmation and validated capacity field, rather than inferring it from the channel.

#### Applied • Why pay a principal concession when agency commissions look cheaper?

A firm quote may transfer immediate inventory risk and provide certainty for a large block. An agency order can remain incomplete as the market moves.

**Follow-up**  How do you compare the two?

Use the same decision point, executable size and time horizon. Include opportunity cost, direct charges, restrictions and any firm commitment.

#### Scenario • The broker accepted a basket. Can the portfolio manager assume every line is live?

A header acknowledgment can mean only that the submission passed initial checks. Individual lines can reject, route later or already be partially filled.

**Follow-up**  What status would you report?

Show accepted, live, filled, rejected and uncertain quantities by line, plus dollar and factor exposure of residuals. Identify the decision required for exceptions.

#### Senior • How do you keep a basket retry from duplicating exposure?

Use a stable basket identity, explicit version and per-line IDs. Persist acknowledgments and reconcile uncertain child states before sending only eligible deltas.

**Follow-up**  What if the new file reuses old IDs with changed quantities?

Detect conflicting content. Route it through an explicit amendment process with a delta calculation and approval. Do not treat it as either a harmless duplicate or a new basket.

#### Scenario • A custodian rejects one fund’s settlement instruction after a block fill. Is the broker fill invalid?

The block economics and that allocation’s delivery are different layers. Reconcile executed and allocated quantities, then examine the account’s effective SSI and the custodian reject.

**Follow-up**  What should stay unchanged?

The verified execution and unaffected allocations remain intact unless a genuine correction is required. Repair the failed instruction through the authorized process and confirm matching.

### Further reading

- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [ESMA — MiFID II, Article 27](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-27-obligation-execute-orders)
- [FINRA / Reporting riskless principal transactions, Rule 6380A](https://www.finra.org/rules-guidance/rulebooks/finra-rules/6380a)
- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)

---

<a id="ch-02-12"></a>

## 02.12  Execution Quality

A broker beat market VWAP by 1.25 cents per share, yet the client lost $124 against the investment decision. Both claims can be true. Reconstruct the benchmark, time window and unfilled shares before judging the broker.

### Choose the question before the benchmark

**Syllabus**  Best execution · Arrival price · Decision price

**Best execution** is an applicable legal and supervisory duty. A transaction cost analysis (TCA) report is one form of evidence. US FINRA Rule 5310 and EU MiFID II Article 27 have distinct scope and language. Price, available size, costs, client instructions, speed and execution or settlement likelihood can matter. A favorable value on one benchmark cannot establish compliance.

The **decision price** represents what the portfolio manager could use as a reference when deciding to trade. The **arrival price** represents the reference when the order reaches a defined execution boundary. Desk arrival, broker receipt and first market release can be different timestamps. Document whether the reference is a midpoint, side-specific quote or other price. Include source, quote condition and clock alignment.

**Decision to evaluation**  Decision $50.00 → Arrival $50.04 → 800 executed → 200 unfilled → Evaluation $50.20

A buy for 1,000 shares is decided at $50.00. At broker arrival the midpoint is $50.04. The broker fills 300 at $50.06 and 500 at $50.12. The final 200 are canceled and valued at an agreed $50.20 horizon. Fees are $6. Assume USD, no FX, taxes or additional financing. Gross cash = $15,018 + $25,060 = $40,078. The actual average is $40,078/800 = $50.0975.

### Separate market VWAP, TWAP and own average

**Syllabus**  VWAP benchmark · TWAP benchmark

Market volume-weighted average price (VWAP) is Σ(price × eligible market volume) / Σ(eligible market volume). Suppose eligible trades in the agreed interval comprise 1,000 at $50.05, 3,000 at $50.10 and 1,000 at $50.20. Gross market value = $50,050 + $150,300 + $50,200 = $250,550. VWAP = $50.11. The buy fills average $0.0125 below that price, a $10 benefit on 800 before fees. This is 1.25 cents per share.

Time-weighted average price (TWAP) gives weight to elapsed time. Suppose eligible midpoint observations are constant at $50.04 for 10 minutes, $50.12 for 20 and $50.18 for 10. TWAP = (500.4 + 1,002.4 + 501.8)/40 = $50.115. A simple average of the three changes would give $50.1133 because it ignores duration. Equal-interval sampling approximates a time average when the sampling and missing-data rules are specified.

The execution average weights only this order’s effective fills. Market VWAP may include many other participants and, under some policies, our own prints. Specify auctions, corrections, off-exchange trades, currencies, eligible venues and start and end times. Missing market volume makes VWAP unavailable. Carrying a price through a halt or overnight gap can distort TWAP. Fix the benchmark window before observing the result to avoid favorable endpoint selection.

### Account for the entire decision

**Syllabus**  Implementation shortfall · Opportunity cost

Let s = +1 for a buy and −1 for a sell. Let Q be intended positive quantity, F filled quantity, qᵢ and pᵢ each effective fill, D the decision price, A arrival and H the evaluation mark. Define positive as adverse cost. A one-period implementation shortfall in dollars is s × [Σ qᵢ(pᵢ − D) + (Q − F)(H − D)] + direct costs. This uses the specified paper portfolio and assumes the unfilled remainder represents missed exposure over that horizon.

| Component | Calculation | Cost |
|---|---|---|
| Delay on executed shares | 800 × ($50.04 − $50.00) | $32 |
| Execution relative to arrival | 800 × ($50.0975 − $50.04) | $46 |
| Missed opportunity | 200 × ($50.20 − $50.00) | $40 |
| Explicit charges | Commission and fees | $6 |
| Total | 32 + 46 + 40 + 6 | $124 |

Divide by $50,000 intended decision value and multiply by 10,000 to get 24.8 bp. Check with a second method. A paper purchase of all 1,000 gains $200 by the horizon. The real 800 are worth $40,160 and cost $40,078 plus $6, so gain $76. The difference is $124. Beating interval VWAP and incurring decision shortfall answer different questions.

An alternative decomposition charges arrival delay on all 1,000, giving $40, then $46 of executed cost, $32 missed since arrival and $6 fees. Total remains $124. Using all-order delay and missed cost since decision together would double-count $8. An unfilled buy when the price falls can have negative opportunity cost. Preserve the sign. If the manager deliberately reduced Q, establish the effective target history instead of treating all withdrawn quantity as an execution miss.

### Decompose the spread

**Syllabus**  Effective spread · Realized spread

For a separate buy fill at $50.06, take a prevailing reference midpoint M₀ of $50.04 and a later midpoint Mₕ of $50.09. In the standard doubled convention, effective spread = 2s(P − M₀) = $0.04. Realized spread = 2s(P − Mₕ) = −$0.06. The signed midpoint change component is 2s(Mₕ − M₀) = $0.10. Thus $0.04 = −$0.06 + $0.10. These are per-share spread measures, not three fees.

The negative realized spread indicates the price moved beyond the execution in the buyer’s direction over the chosen horizon. It is a proxy for the liquidity supplier’s gross result against a later mark. Actual inventory hedging, fees and trading change realized economics. The midpoint change includes public news. For regulatory reporting follow the prescribed timestamps, eligibility rules and horizons. An analyst’s custom five-minute study cannot simply be substituted.

### Compare venues and brokers fairly

**Syllabus**  Transaction cost analysis · Execution venue analysis · Broker performance comparison

Build one parent decision record, normalized child events, corrected fills, synchronized quotes and benchmark windows. Resolve busts and currency before aggregation. Weight parent costs by comparable decision notional for a portfolio result. An unweighted mean answers how the typical order performed and can give an entirely different ranking. Show median and tail results, sample counts and coverage.

A passive venue might fill only when quotes are about to move adversely. Evaluate fill probability, time to fill, price improvement, spread paid, markouts after fills, explicit charges and subsequent cost of completing missed shares. Avoid crediting every missed fill to every venue visited. For broker comparisons stratify by size relative to average daily volume, volatility, spread, urgency, side, session and client limits. If difficult names always go to one broker, pooled differences confound selection with skill.

### Investigate an apparent tenfold improvement

Compare row counts at each join, raw currency and price multipliers, and whether a reported percentage was already expressed in bp. Inspect one raw parent with a known result. A query joining two fee rows to three fills produces six rows. Summarize valid fills and charges separately by the correct key before joining. Compare included orders with all decisions so a filter cannot silently remove every zero-fill parent. Rerun across unchanged and affected cohorts. Document excluded data and the direction of potential bias.

### Quick revision

Use a signed cost convention, named timestamp and explicit denominator. VWAP weights market volume, TWAP weights time and implementation shortfall includes missed execution. Double spreads only when the metric requires it.

### Solved practice

**Sell 500 shares with decision $80 and arrival $79.90. Sell 300 at $79.80 and mark the remaining 200 at $79.50. Fees are $5. Compute decision shortfall in dollars and bp.**

Hint — Use s = −1. Lower sale proceeds are adverse.

**Solution**  Delay is 300 × $0.10 = $30. Execution cost is 300 × $0.10 = $30. Missed cost is 200 × $0.50 = $100. Total with fees is $165. Divide by $40,000 and multiply by 10,000 to get 41.25 bp.

**A sell executes at $29.98. Initial midpoint is $30.00 and the one-minute midpoint is $29.97. Find effective spread, realized spread and signed midpoint change using doubled measures.**

Hint — Use a negative side sign for the sell. Check that the last two measures sum to the first.

**Solution**  Effective spread = −2 × (29.98 − 30) = $0.04. Realized spread = −2 × (29.98 − 29.97) = −$0.02. Signed midpoint change = −2 × (29.97 − 30) = $0.06. Their sum is $0.04. The seller avoided the subsequent fall.

### Interview practice

#### Foundation • What is the difference between VWAP as a benchmark and a VWAP algorithm?

The benchmark is calculated from eligible trades. An algorithm schedules actual child orders using an expected or observed volume profile, subject to constraints. Tracking a profile cannot guarantee the benchmark.

**Follow-up**  Why might it miss despite following the schedule?

Spread crossing, prediction error, price limits, impact and incomplete fills separate the achieved price from the market calculation.

#### Applied • How can a broker beat VWAP while the client incurs a positive shortfall?

The market may rise between the decision and execution, and unfilled shares can miss a further rise. A relatively good fill price inside the later window does not recover all earlier delay.

**Follow-up**  Which result would you show?

Show decision shortfall with decomposition and the agreed execution benchmark side by side. Attribute only controllable intervals after confirming their timestamps.

#### Senior • How would you analyze a broker with excellent fills but weak completion?

Include every eligible parent, including no-fill orders. Measure residual opportunity cost at a pre-agreed horizon and compare market conditions. Filled-only statistics select successful outcomes.

**Follow-up**  What sensitivity test would you run?

Repeat across plausible horizons, compare like-for-like urgency and report the effect of missing or stale marks. A ranking that flips easily deserves qualification.

#### Scenario • A report says every sell improved during a market decline. What is your first test?

Recompute a small sell with known economics. If execution is below the initial midpoint, a sell normally has adverse price cost under this sign convention. Look for a buy-only sign formula or a later benchmark.

**Follow-up**  What is a robust unit test?

Mirror a buy above and a sell below the same midpoint by equal amounts. Both should show equal positive adverse cost. Fees should increase both.

#### Senior • Does negative realized spread prove wrongdoing or bad routing?

No. It describes price movement relative to a later midpoint at a chosen horizon. Information, inventory management and market trends affect that result.

**Follow-up**  How would you use it responsibly?

Compare consistent horizons and cohorts across venues, control for market direction and consider fill rates, fees and completion costs before changing routing policy.

### Further reading

- [FINRA — Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [ESMA — MiFID II, Article 27](https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/mifid-ii/article-27-obligation-execute-orders)
- [SEC / Order execution quality measures](https://www.sec.gov/files/rules/final/2024/34-99679.pdf)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)

---

<a id="ch-02-13"></a>

## 02.13  Equity Settlement

The order is filled, both parties agree the price and the custodian still shows no shares. Find out whether delivery is pending, blocked, partially completed or genuinely failed before reporting the trade as missing.

### Keep three dates and two positions

**Syllabus**  Trade date · Settlement date · T+0, T+1 and T+2 conventions

The **trade date (T)** is the applicable business date on which the transaction is agreed. The **contractual settlement date** is when delivery and payment are due under the governing convention. The **actual settlement date** is when the transfers complete. Preserve all three, including any revised terms. Moving the contractual date forward every night would hide aged fails.

Suppose a fund starts with 200 settled shares and buys 800 on Monday. Under a trade-date exposure view it holds 1,000 units after the fill, excluding other movements. Its settled inventory remains 200, with 800 pending receipt. If 500 subsequently settle, it has 700 settled and 300 still pending. The original purchase is still 800. Available-to-sell or available-to-lend quantities can use different rules involving pending deliveries, loans and restrictions.

T+0 means scheduled settlement that business day, sometimes in a batch. It does not necessarily mean immediate atomic transfer at execution. T+1 and T+2 count eligible business days following T. For a Friday trade, if Monday is a full settlement holiday and Tuesday and Wednesday are eligible, T+1 is Tuesday and T+2 Wednesday. Distinguish securities calendars, currency payment calendars and custodian deadlines. Never add a fixed number of clock hours.

**Separate trade, due and actual dates**  An executed buy adds 100 to economic exposure on trade date in this example. If 60 settle on the due date, settled inventory rises by 60 while 40 remain receivable. Use matched instructions, partial-settlement records and cash debits to explain the split. A settlement fail leaves an obligation to resolve. Deleting the original execution would distort risk.

### State the market and the effective date

**Syllabus**  Market-specific settlement cycles

The following examples are a 26 December 2026 study snapshot for ordinary eligible cash equities. Derivatives, special settlement terms, other products, market links and exceptions can differ. Check the latest venue, clearing and regulatory notices before a real transaction or interview.

| Market example | Convention or transition | Operational question |
|---|---|---|
| United States | Standard T+1 for most covered broker-dealer securities transactions since May 2024 | Were allocation, confirmation and affirmation completed on trade date as applicable? |
| India | Regular T+1 cash-equity framework with an optional T+0 segment for eligible activity | Which series, participants and cutoffs applied to this trade? |
| Hong Kong | HKEX describes ordinary Exchange Trades under the cited clearing arrangement on T+2 | Was it a local exchange trade, a different link or another settlement arrangement? |
| European Union | T+2 baseline for relevant trades with the T+1 transition scheduled for 11 October 2027 | Which transaction is in scope and which effective-date calendar applies? |
| United Kingdom | T+2 baseline with the move to T+1 scheduled for 11 October 2027 | Can overseas clients fund, allocate and match within the shortened window? |

Shortening the interval reduces the time during which a trade remains unsettled, but compresses time for confirming allocations, obtaining FX, recalling loans and correcting errors. Same-day settlement can require earlier prefunding and leave fewer opportunities to net. Moving from two days to one does not mechanically halve exposure or margin. Netting, volatility, settlement certainty and clearing methods matter.

### From execution to net obligations

**Syllabus**  Clearing and netting

**Post-trade sequence**  Capture economic fills → Allocate and confirm → Match or affirm → Clear obligations → Deliver securities and cash → Reconcile

The exact sequence can overlap. A clearing system may receive exchange trades before a manager’s fund allocations are final. Allocation assigns a block to accounts. Confirmation records agreed terms. Affirmation verifies agreement through the applicable institutional workflow. Matching compares the two parties’ settlement details. Each is evidence about preparation for settlement. None alone proves final delivery.

US Rule 15c6-2 provides agreement or policies-and-procedures routes for covered broker-dealer allocation, confirmation and affirmation processes, aiming at completion as soon as technologically practicable and by the end of trade date. Distinguish that obligation from a provider’s operational cutoff and from the actual T+1 settlement. Verify the specific rule, scope and agreement before quoting a deadline.

A central counterparty (CCP) can interpose itself under its rules and net eligible obligations. In the US, NSCC’s Continuous Net Settlement service consolidates eligible positions by member and security under its arrangements. The Depository Trust Company supports book-entry movements. Investors’ fund-level books still retain underlying trades. A member-level net figure cannot replace those records.

Example with one eligible netting set, same security, date and USD currency, no fees. Buy 1,000 at $24 and sell 700 at $25. Gross cash paid is $24,000 and received is $17,500. Net cash outflow is $6,500 and net shares receivable are 300. Multiplying 300 by the last $25 gives $7,500 and loses the price difference. This is an economic reconciliation. A clearing statement can separate settlement valuation, daily marks and other adjustments into different entries.

### Delivery, payment and failure

**Syllabus**  Delivery versus payment · Settlement failures

Delivery versus payment (DvP) conditions final transfer of securities on final payment and vice versa in the relevant settlement arrangement. This mitigates principal risk, the risk of giving up full value without receiving the countervalue. It does not guarantee the seller has shares or the buyer has funds. A failed exchange can leave replacement-price risk, funding pressure and downstream delivery problems.

| Observed state | Question | Next evidence |
|---|---|---|
| Unmatched | Do both sides agree on terms and destination? | Account, instrument, quantity, currency, value date, counterparty and settlement location |
| Matched, held | Has a party or agent withheld release? | Hold code and authorization record |
| Matched, short securities | Are shares at the right location and free to deliver? | Settled inventory, loan return and pending transfers |
| Matched, short funds | Is the right currency available by the cutoff? | Cash forecast, funding, FX value date and credit availability |
| Partly settled | What exact balance remains? | Partial delivery confirmations, residual instruction and cash entries |

Before the due cutoff a pending instruction may still settle normally. Once a delivery is due and unfulfilled, follow the market’s fail-management process. Borrowing, partial settlement, penalty exposure or a buy-in may be relevant under specified conditions. Never assume a universal penalty or automatic reversal of the underlying trade.

### Corporate actions during a fail

**Syllabus**  Corporate action impact

A buyer contracts for 1,000 shares cum-dividend and delivery fails across the record date. At $0.40 per eligible unit the gross economic claim may be $400 even if the depository pays the party still recorded. Check the designated ex-date, due-bill period, failed-trade claim rules and tax treatment. Reconcile direct distribution and compensating claim to avoid both missing and double-paying income.

If a split or merger intervenes, the outstanding settlement instruction may need transformation into new units, securities or cash under the relevant infrastructure rules. Keep links to the original trade. Booking a second trade in the successor security can duplicate exposure. Compare the original terms, official transformed claim, custody confirmations and any fractional cash.

### Reconcile multiple confirmations

**Syllabus**  Reconciliation

At account level compare effective trade-date quantity with allocated quantity, total instructed, total settled and the true open remainder. Use signed units within the same account, instrument, settlement date and location. Track net clearing obligations separately. A receive instruction for 1,000 can generate several settlement confirmations. Summing the instruction size after joining to both confirmations will double the denominator.

~~~sql
WITH delivered AS (
  SELECT instruction_id, SUM(settled_qty) AS done
  FROM effective_receipts
  GROUP BY instruction_id
)
SELECT i.instruction_id, i.qty,
       COALESCE(d.done, 0) AS delivered,
       i.qty - COALESCE(d.done, 0) AS pending
FROM receive_instructions AS i
LEFT JOIN delivered AS d ON d.instruction_id = i.instruction_id
WHERE i.account_id = ? AND i.due_date = ?
~~~

The example assumes unique instruction IDs and already reconciled active receipt deltas at a common as-of time. A left join keeps instructions with no receipt. Bind the account and contractual date. For a 1,000 receipt instruction and confirmations of 600 and 250, expect 850 delivered and 150 pending. A negative pending value flags an overposting or scope error. A missing feed can masquerade as zero delivery, so validate its watermark first.

If an aged break is real, communicate the account scope, outstanding units, expected cash, reason, owner and next deadline. Repair only the broken leg under approval, check the original cannot settle twice and verify independent final records. In an experience answer name the last status you could personally observe.

### Quick revision

Separate execution, affirmation and settlement finality. Count eligible business days, reconcile gross trades to eligible net obligations and track outstanding cash, securities and corporate-action claims independently.

### Solved practice

**A Thursday trade settles T+2. Friday is an eligible settlement day, Monday is a local settlement holiday and the weekend is closed. An FX purchase settles Wednesday. Is there a funding gap?**

Hint — Compute securities value date independently of the FX value date.

**Solution**  Friday is day one and Tuesday day two. The equity is due Tuesday. Wednesday FX arrives one business day later. Check prefunding or authorized funding arrangements before the Tuesday deadline. A booked FX trade is not available cash.

**Account A buys 1,200 shares and sells 500. Account B sells 700 of the same instrument. A report shows zero net securities. Can operations close both accounts?**

Hint — Separate member-level netting from client-level delivery.

**Solution**  A has +700 and B −700. A zero aggregate can coexist with two open client obligations. Confirm netting eligibility and separate allocations, instructions, custody balances and cash legs. Quantities alone cannot establish settlement or equal cash.

### Interview practice

#### Foundation • Does a confirmed settlement instruction mean the securities have moved?

It depends on which status was confirmed. Accepted and matched prove receipt or agreement. Settlement requires evidence of transfer and finality under the applicable system.

**Follow-up**  What evidence do you request?

The depository or custodian settlement confirmation, relevant cash posting and reconciled positions. Check for partial settlement and outstanding balances.

#### Applied • Why can T+1 create a problem for an overseas manager?

Less time separates execution from delivery. End-of-day allocations may land outside the client’s normal hours, while currency funding, loan returns or local-agent cutoffs can occur earlier.

**Follow-up**  How would you prepare?

Map actual deadlines in UTC and local time, automate validated matching and rehearse late allocations, currency holidays and manual exceptions with the relevant owners.

#### Senior • If DvP protects principal, what risk remains?

A party can still fail to deliver, forcing replacement at a worse price or delaying incoming cash needed elsewhere. Liquidity, operational and replacement-cost risks remain.

**Follow-up**  How would you estimate the immediate impact?

Measure overdue units, price movement versus contract, gross funding gap and connected downstream obligations. Do not equate gross settlement value with an actual loss.

#### Scenario • A trade is marked settled twice. How do you distinguish a duplicate from legitimate partial deliveries?

Compare settlement identifiers, whether quantities are incremental or cumulative, linked reversals, account and actual cash transfers. Two messages can describe one settlement or different parts of it.

**Follow-up**  What would you correct first?

Locate the earliest inconsistent ledger. A duplicate projection can be rebuilt under control. A genuine duplicate cash movement requires the custodian and finance process.

#### Scenario • A dividend is missing on stock purchased before the ex-date. What does the failed delivery change?

Check market entitlement, record position and any due-bill or claim mechanism. The party holding record title may have received the cash while the economic buyer awaits a compensating payment.

**Follow-up**  How do you prevent double credit?

Tie direct distributions and claims to the same event, eligible quantity and account. Clear the receivable only against verified cash or an authorized adjustment.

### Further reading

- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
- [HM Treasury / UK T+1 policy](https://www.gov.uk/government/publications/accelerated-settlement-t1/policy-note-mandating-t1-settlement-in-the-uk)
- [ESMA / EU settlement transition](https://www.esma.europa.eu/press-news/esma-news/one-year-go-t1-settlement-regulatory-framework-complete-now-lets-make-it)
- [HKEX / Clearing services](https://www.hkex.com.hk/Services/Clearing/Securities/Overview/Clearing-Services?sc_lang=en)
- [SEBI / Optional T+0 alongside T+1](https://nsearchives.nseindia.com/web/sites/default/files/inline-files/T0_SEBI_Circluar.pdf)
- [DTCC / Continuous Net Settlement](https://www.dtcc.com/products-and-services/clearing-settlement-services/equities-clearing/cns)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [DTCC / Distributions service guide](https://files.dtcc.com/download/assets/Service-Guide-Distributions.pdf/88f65266369511f0b7631282bb7fa251)
- [FINRA / Ex-dates, Rule 11140](https://www.finra.org/rules-guidance/rulebooks/finra-rules/11140)

---

<a id="ch-02-14"></a>

## 02.14  Equity Trading Simulation

Build a small market, predict its next event and explain every change in the ledger. The interactive lab uses one fictional equity in US dollars, whole shares and one-cent ticks. You can run it offline without an account.

Open the **Equity lab** in TradePrep to reproduce the exercises.

### Set up the book

**Syllabus**  Build an order book.

Open the Equity lab from this chapter. Start with the continuous example. The exchange holds individual orders, while the depth table sums remaining quantity at each price. Bids sort highest first, offers lowest first. At equal prices earlier sequence numbers have priority. All incoming and resting orders represent independent fictional participants. In the lab, Focus identifies an order chain for analysis, not a single account that owns both sides.

| Resting ID | Side | Shares | Limit |
|---|---|---|---|
| B1 | Buy | 900 | $27.98 |
| B2 | Buy | 1,400 | $27.96 |
| B3 | Buy | 2,100 | $27.90 |
| S1 | Sell | 300 | $28.02 |
| S2 | Sell | 200 | $28.05 |
| S3 | Sell | 500 | $28.10 |
| S4 | Sell | 300 | $28.05 |
| S5 | Sell | 400 | $28.10 |

S2 precedes S4 even though S3 arrived in between. S3 is at a worse selling price and cannot jump S4. Initial total bids are 4,400, offers 1,700. The initial midpoint is $28.00. On reset, the lab discards sandbox orders and reports. Reading progress and personal notes are independent.

### Submit, match and stop at the limit

**Syllabus**  Submit buy and sell orders. · Match orders according to priority. · Simulate partial fills.

Enter a buy for 1,000 at $28.05. Before matching, capture the midpoint and validate side, whole quantity and cents. Compare the best opposing price with the limit. Match the smaller remaining quantity. Reduce both orders, create one economic execution and advance when a resting order is exhausted. An unmatched DAY remainder rests at its own limit. Repeat until one side is exhausted or price prevents another fill.

~~~text
while remaining > 0 and an eligible opposite order exists
    select best price, then earliest arrival at that price
    executed = minimum(incoming remaining, resting remaining)
    record one execution at the resting price
    reduce both remaining amounts by executed
    remove exhausted orders from the active queues
rest any eligible remainder
~~~

Expected fills are 300 at $28.02, 200 at $28.05 and 300 at $28.05. The buy has 800 cumulative and 200 resting. The best bid moves to $28.05. There should be no residual offer at $28.05. Conservation check for this chain is original quantity = filled + working + withdrawn, here 1,000 = 800 + 200 + 0.

Next submit a sell for 120 at $28.04. It crosses the resting $28.05 buy and receives $28.05. Its own lower limit is the minimum acceptable price. Select the earlier buy in Focus. It now has 920 filled and 80 live. A real venue may have more order types and priority layers. The model has no invisible supply, latency or competing venue.

### Amend an order without rewriting trades

**Syllabus**  Cancel and replace orders.

Use the working-orders table to cancel the residual 80. The buy’s cumulative 920 survives. The withdrawn balance is 80 and live balance zero. A repeat cancellation must have no new economic effect. To test replacement instead, reset, submit the initial buy again and replace its remaining 200 with 200 at $28.10.

In this lab the replacement input is the desired **new open quantity**, not a revised total including past fills. Every replacement withdraws the old open balance and creates a fresh order ID and priority with the same chain. The new 200 execute against S3 at $28.10. Chain fills are 1,000 across four trades. The original 200 withdrawn and the new 200 submitted are both in the audit trail. To check conservation across versions use total admitted quantities = executions + withdrawn quantities + current leaves. That is 1,200 = 1,000 + 200 + 0.

Production interfaces often specify revised total order quantity instead. In that convention, after 800 fills a revised total of 1,000 targets 200 open. Sending 200 as the revised total could be invalid. Preserve original and replacement identifiers, pending state and fill history. The lab processes one accepted action at a time. In production, reconcile fills racing the request and wait for positive evidence before treating replacement capacity as available.

### Run the opening auction

**Syllabus**  Simulate an opening auction.

Switch to the opening example. Entries accumulate without continuous matching, so bid and offer can cross. The opening reference is $50. For each submitted limit price, calculate demand at or above it and supply at or below it. Maximize matched volume, then minimize absolute imbalance, then minimize distance to the reference and finally choose the lower price. These are teaching rules. An actual exchange may use different candidates, collars, market interest and tie resolution.

The initial buys are 100 at $51 and 200 at $50. Sells are 120 at $49 and 160 at $50. At $49, $50 and $51 the matched volumes are 120, 280 and 100. Run the uncross. All executions use $50. Match the best bids against the best offers with price-time priority within each side. The first buy takes 100 from the $49 seller. The next buy takes the remaining 20 from that seller and 160 from the other. The residual buy of 20 rests at $50 when continuous trading begins.

For a tie test, reset the auction and remove the 160-share offer. Both $49 and $50 match 120 with the same imbalance. The reference resolves the tie to $50. For a no-cross test, remove both sellers. The simulator should show no executable price. Do not create a fictional zero-price execution. The exercise omits real opening-only expiry and special allocation classes.

### Verify price, slippage and fees

**Syllabus**  Calculate average execution price. · Calculate slippage and transaction costs.

For the initial 800-share execution, gross = 300 × 28.02 + 500 × 28.05 = $22,431. Average = $28.03875. With a fee of $0.005 per executed share, fees are $4. Initial midpoint slippage is +$31 for the buy. Total adverse cost on filled shares is $35. Net cash movement is −$22,435. This excludes the 200 not yet executed. Do not charge them execution fees.

If the remaining 200 are replaced and execute at $28.10, total cash before fees becomes $28,051. Average = $28.051. Slippage versus the original $28 reference is $51 and fees are $5. Total adverse cost is $56. The chain keeps its original reference across replacement. A fresh child-only benchmark would answer a different question.

For a sell, multiply the price difference by −1 so a sale above reference produces negative cost, or improvement. The initial resting examples use a fixed $28 teaching reference. New continuous orders use the pre-entry midpoint when available. If a side is empty there is no midpoint. The lab reports the missing reference instead of using zero. Auction orders use the $50 auction reference.

### Diagnose duplicate reports and incorrect positions

**Syllabus**  Investigate incorrect positions and duplicate executions.

Reset and repeat the 1,000-share buy. In Focus select that buy and replay the last execution report. The last trade is 300 at $28.05. A naive sum now shows 1,100 shares and $30,846 gross. The exchange still executed 800. Signed excess is +300 shares and $8,415 of gross consideration. The execution ledger must still report $22,431 and 200 open.

**Evidence path**  Order and chain IDs → Unique exchange executions → Report deliveries → Position projection → Independent reconciliation

Delivery identity and business identity serve different purposes. Store each arrival for forensics. Use the counterparty’s documented execution identity scope for duplicate protection. A repeat with identical content is an additional delivery. A reused key with changed content requires investigation. A genuine bust or correction has its own semantics and reference to a previous event. Deduplicating by price and size would erase legitimate trades.

Select Rebuild position to derive the displayed position from the unique ledger in this isolated lab. It should restore 800 while the delivery history retains the replay. In a real service, reconcile against an independent broker or venue record, investigate the failed boundary, preserve queued events and obtain approval before rebuilding a view. A reporting discrepancy does not authorize a compensating market order.

### Defend the design

The lab stores prices as integer cents, calculates in one deterministic sequence and scans active orders for simplicity. A production engine could use ordered price levels, linked queues, direct ID lookup and a durable event journal. Partition independent symbols carefully. A shared credit limit still needs coordinated reservations. A linear scan is easy to audit at classroom size but scales poorly with thousands of orders and many auction candidates.

Test three invariants after every action. No active order has negative leaves. Each execution transfers the same quantity from seller to buyer at a price satisfying both limits. A continuous book has no mutually executable residual pair. Then run a duplicate delivery test to prove the position can be reconstructed even when the naive display is wrong. Describe the result as a simulation and identify the venue behaviors you intentionally left out.

### Quick revision

Separate order versions, trades and report deliveries. Use integer ticks, deterministic priority and explicit tie-breaks. Check conservation, price bounds and signed cash before repairing any view.

### Solved practice

**Reset continuous trading. Buy 400 at $28.05. Predict the fills and add a second buy for 250 at $28.05. Which seller remains?**

Hint — Keep the original sequence within the $28.05 level.

**Solution**  First buy takes S1’s 300 at $28.02 and 100 of S2 at $28.05. Gross $11,211, average $28.0275. Next buy takes the remaining 100 of S2 and 150 of S4. S4 retains 150 at $28.05. Equal aggregate depth alone could not identify the residual order.

**Reset continuous trading. Sell 1,200 at $27.96 and replay the last report. Compute true position, corrupt position, fees and cost before and after repair.**

Hint — The sell has a negative position sign. The second fill is 300 at $27.96.

**Solution**  True position change is −1,200. Duplicate delivery makes the naive view −1,500. Gross $33,570, fees $6, net cash +$33,564. Adverse price cost is $30 and total cost $36. Repair returns the projection to −1,200 without changing any execution or fee.

**Reset the auction, add a sell of 60 at $50 and run it. Can the new order be fully executed?**

Hint — Compare total demand with the earlier sell interest at or below the clearing price.

**Solution**  At $50 demand is 300 and supply 340. Earlier sellers receive 280, leaving 20 for the new seller. The remaining 40 rest at $50. Total matched volume is 300. Gross consideration is $15,000 counted once per trade.

### Interview practice

#### Foundation • Why can a buy limited at $51 pay $50 in this auction?

The limit is the maximum acceptable price. The uncross selects one clearing price for all eligible allocations, so a more aggressive limit can receive improvement.

**Follow-up**  How would the same order behave in continuous trading?

It would access eligible resting prices in priority order. Several fills could therefore occur at different prices.

#### Applied • Why do you use integer cents instead of floating-point prices in the engine?

Exact price comparisons determine tick validity and queue ordering. Integer ticks avoid binary representation artifacts at a price boundary. A weighted average can still be displayed with more decimals.

**Follow-up**  What if a venue accepts smaller increments?

Choose an exact scale that represents the valid grid, apply the instrument’s current tick table and keep presentation rounding separate from matching.

#### Scenario • Two fills have the same time, price and size. Can you drop one?

No. Those fields can describe two valid trades. Compare execution identity and its scope, the order chain and payload, including correction references.

**Follow-up**  What if the key matches but the quantity differs?

Quarantine the conflict and reconcile with the authoritative source. Suppressing it automatically may hide a real change or identifier collision.

#### Senior • How would you recover after a crash between posting a position and acknowledging a report?

Persist the economic effect and duplicate guard atomically or rebuild from a durable canonical log with checkpoints. A redelivery must find its existing effect. Reconcile any uncertain downstream state.

**Follow-up**  How do you test that promise?

Inject a crash before commit, after commit and after publication but before acknowledgment. Replay the same events and assert identical positions, cash, cumulative fills and order leaves.

#### Senior • Is this simulator evidence that you have operated a production matching engine?

It is evidence of a controlled implementation exercise. I can explain the matching rule, predict fills and demonstrate how a duplicate report corrupts an unprotected projection. I would describe employment responsibilities separately.

**Follow-up**  What is the biggest missing production constraint?

The single-threaded exercise avoids network uncertainty and real venue semantics. I would add durable sequencing, recovery, risk controls, capacity tests, access control and independently verified reconciliation before treating it as an operational design.

### Further reading

- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [NYSE / Opening and closing auctions](https://www.nyse.com/trade/auctions)
- [BIS — Market liquidity and stress](https://www.bis.org/publ/r_qt0011e.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [SEC / Order execution quality measures](https://www.sec.gov/files/rules/final/2024/34-99679.pdf)
