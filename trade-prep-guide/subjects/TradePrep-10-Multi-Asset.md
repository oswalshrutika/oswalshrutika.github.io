# TradePrep  /  Derivatives and Other Asset Classes

Subject 10  •  61 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [10.00  Derivatives Fundamentals](#ch-10-00)

#### 10.01  Fixed Income and Bonds

- [10.01.01  Bond Fundamentals](#ch-10-01-01)

- [10.01.02  Bond Types](#ch-10-01-02)

- [10.01.03  Bond Cash Flows](#ch-10-01-03)

- [10.01.04  Bond Pricing](#ch-10-01-04)

- [10.01.05  Yield Measures](#ch-10-01-05)

- [10.01.06  Interest Rates and Yield Curves](#ch-10-01-06)

- [10.01.07  Bond Risk Measures](#ch-10-01-07)

- [10.01.08  Credit Markets](#ch-10-01-08)

- [10.01.09  Market Conventions](#ch-10-01-09)

- [10.01.10  Fixed Income Trading Technology](#ch-10-01-10)

- [10.01.11  Production Scenarios](#ch-10-01-11)

- [10.01.12  Practical Projects](#ch-10-01-12)

#### 10.02  Futures

- [10.02.01–09  Futures contracts and underlying markets](#ch-10-02-01)

- [10.02.10–15  Ticks, multipliers and signed P&L](#ch-10-02-10)

- [10.02.16–22  Daily settlement, leverage and margin calls](#ch-10-02-16)

- [10.02.23–29  Fair value, basis and the term structure](#ch-10-02-23)

- [10.02.30–36  Open interest, limits and hedge construction](#ch-10-02-30)

- [10.02.37–42  Rollover, expiry and delivery](#ch-10-02-37)

- [10.02.43–49  Futures gateway and settlement simulator](#ch-10-02-43)

#### 10.03  Options

- [10.03.01  Options Fundamentals](#ch-10-03-01)

- [10.03.02  Exercise and Settlement](#ch-10-03-02)

- [10.03.03  Moneyness and Value](#ch-10-03-03)

- [10.03.04  Option Payoffs](#ch-10-03-04)

- [10.03.05  Pricing Fundamentals](#ch-10-03-05)

- [10.03.06  Pricing Models](#ch-10-03-06)

- [10.03.07  Volatility](#ch-10-03-07)

- [10.03.08  Option Greeks](#ch-10-03-08)

- [10.03.09  Options Strategies](#ch-10-03-09)

- [10.03.10  Options Trading Infrastructure](#ch-10-03-10)

- [10.03.11  Production Scenarios](#ch-10-03-11)

- [10.03.12  Practical Projects](#ch-10-03-12)

#### 10.04  Cryptocurrency and Digital Assets

- [10.04.01  Digital Asset Fundamentals](#ch-10-04-01)

- [10.04.02  Blockchain Fundamentals](#ch-10-04-02)

- [10.04.03  Wallets and Custody](#ch-10-04-03)

- [10.04.04  Transfers](#ch-10-04-04)

- [10.04.05  Cryptocurrency Exchanges](#ch-10-04-05)

- [10.04.06  Spot Trading](#ch-10-04-06)

- [10.04.07  Decentralized Finance](#ch-10-04-07)

- [10.04.08  Crypto Derivatives](#ch-10-04-08)

- [10.04.09  Perpetual Futures](#ch-10-04-09)

- [10.04.10  Margin and Liquidation](#ch-10-04-10)

- [10.04.11  Cryptocurrency Connectivity](#ch-10-04-11)

- [10.04.12  Cryptocurrency Production Support](#ch-10-04-12)

- [10.04.13  Practical Projects](#ch-10-04-13)

#### 10.05  Foreign Exchange

- [10.05.01–06  FX market structure and quotation](#ch-10-05-01)

- [10.05.07–13  Spreads, pips, conversions and cross rates](#ch-10-05-07)

- [10.05.14–19  Spot, forwards, swaps and optionality](#ch-10-05-14)

- [10.05.20–27  Forward points, calendars and rollover](#ch-10-05-20)

- [10.05.28–36  Liquidity, electronic execution and precision](#ch-10-05-28)

- [10.05.37–40  FX principal risk and PvP](#ch-10-05-37)

- [10.05.41–46  Currency balances, P&L and practical simulation](#ch-10-05-41)

#### Other products and integration

- [10.06  Swaps](#ch-10-06)

- [10.07  Forwards](#ch-10-07)

- [10.08  Commodities](#ch-10-08)

- [10.09  Exchange-Traded Funds](#ch-10-09)

- [10.10  Mutual Funds](#ch-10-10)

- [10.11  Structured Products](#ch-10-11)

- [10.12  Money Markets](#ch-10-12)

- [10.13  Securities Financing](#ch-10-13)

- [10.14  Cross-Asset Comparison and Integration](#ch-10-14)

---

<a id="ch-10-00"></a>

## 10.00  Derivatives Fundamentals

A derivative creates rights or obligations whose value depends on a specified reference. The central interview skill is turning a contract description into cash flows, collateral needs and operational dates.

### What do notional, market value and exposure measure?

**Syllabus**  Derivative definition · Underlying assets · Contract specifications · Notional amount · Contract multiplier · Long and short contracts · Linear and nonlinear payoffs

The underlying can be a share, commodity, rate, currency, index or defined event. Read the contract for unit, currency, multiplier, observation source, expiry and settlement. Three long index contracts at 4,000 points and $50 per point have $600,000 reference notional. A ten-point rise produces 3 × 50 × 10 = $1,500 gain under linear terms. A short has the opposite sign. The original cash deposit and current replacement value can each be much smaller than notional.

A call struck at 4,000 has expiry payoff max(index − 4,000, 0) times its multiplier. A fall below strike cannot make this gross payoff negative for the buyer. The slope changes at strike, so one constant underlying hedge cannot reproduce it at every price.

**Interview follow-up**  Why can equal notionals have unequal risks?

Index volatility, maturity, optionality, leverage, currency, collateral and basis differ. Compare sensitivities and stressed cash flows as well as size.

### How do the four main contract families differ?

**Syllabus**  Exchange-traded derivatives · OTC derivatives · Futures · Options · Forwards · Swaps

| Contract | Economic commitment | Typical operational focus |
|---|---|---|
| Forward | Future purchase or sale at an agreed price | Bilateral terms and maturity amount |
| Future | Standardized price exposure with clearing | Daily variation and expiry |
| Option | Buyer chooses exercise within specified terms | Premium, assignment and nonlinear risk |
| Swap | Exchange of defined payment streams | Fixings, accruals and net payments |

Exchange-listed contracts standardize terms and matching. Over-the-counter contracts allow tailored dates, references or payoff structures. Some OTC contracts are centrally cleared. Venue, standardization and clearing are separate dimensions.

**Interview follow-up**  Can an option be a forward in disguise?

A long European call and short European put with matching strike, maturity and deliverable produce Sₜ − K at expiry. Include the net premium and funding when comparing values.

### What changes between a hedge, speculation and arbitrage?

**Syllabus**  Hedging · Speculation · Arbitrage · Counterparty risk · Clearing · Collateral · Margin

Hedging offsets an existing risk, accepting basis and transaction costs. Speculation seeks a directional or volatility exposure. Arbitrage compares economically equivalent claims and their funding costs. A price gap alone is insufficient if borrowing, conversion, shorting or delivery is restricted.

Counterparty exposure arises when replacement value is positive and the other party may default. Central clearing changes the counterparty and imposes eligibility and risk arrangements. Initial margin covers potential future losses over the closeout horizon. Variation margin addresses current marked movements. Collateral eligibility, haircut and timing determine usable protection. A hedge can create liquidity stress through margin calls.

**Interview follow-up**  Can a zero-value new swap require funding?

Yes. Initial margin or independent collateral and transaction costs may be required even if the discounted legs balance.

### What happens at expiry?

**Syllabus**  Settlement · Expiry · Physical delivery · Cash settlement

The last trading time, final observation, exercise decision, notice and actual settlement can be separate. A physically delivered contract creates an obligation in the specified units, location and quality. Cash settlement uses the contract’s reference fixing and formula. Check exchange calendars, time zones, inventory, funding, exercise and any broker cutoffs before considering an expired position closed.

**Interview follow-up**  Why can an expired derivative remain on an operations report?

The trading instrument can be closed while a payment, assignment, securities movement or disputed fixing remains outstanding.

### How does replication explain fair price and profit?

**Syllabus**  Cost of carry · Discounting · No-arbitrage pricing intuition · Payoff versus profit

For a non-income asset at $100 and one-year simple funding of 5%, buying today with borrowed cash costs $105 at maturity. A one-year forward delivery price near $105 equates the alternatives under frictionless assumptions. At maturity spot $112, long forward payoff is $7. The present value of a certain future $105 discounted at 5% is $100. Storage and income change carry.

A purchased call with strike $105 and premium $4 also pays $7 at $112 but gains only $3 ignoring premium funding. A buyer can exercise profitably relative to abandonment while losing overall.

**Interview follow-up**  If the traded forward is $109, what makes the apparent $4 uncertain?

Check funding actually available, bid and ask, borrow, storage, settlement specification, credit and execution timing. Replication must be feasible.

### What information must survive the lifecycle?

**Syllabus**  Derivative position management · Derivative trading lifecycle · Derivative-specific reference data

Store underlying ID, contract class, signed units, multiplier, quote scale, currency, calendar, strike, expiry, settlement type, clearing account and reference version. Route the correct series, capture effective fills, revalue with independent market data, reconcile collateral and book all exercise or delivery events. Never sum unlike contracts merely by ticker.

**Interview follow-up**  How do you diagnose exactly ten times the expected P&L?

Compare raw move, number of contracts, multiplier and quote denominator at order capture, risk and clearing. Rebuild one contract against its dated specification.

### Quick revision

Read the contract as a schedule of contingent transfers. Separate reference size, replacement value, sensitivity and cash demands.

### Solved practice

**Two calls cost 3 points each, multiplier 50, strike 100. The index settles at 102. Compute payoff and profit.**

Hint — First compute the exercise value, then subtract premium.

**Solution**  Payoff 2 contracts × 2 points × 50 = $200. Premium $300. Loss $100 before costs. At 103 the position breaks even ignoring funding.

### Further reading

- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)

---

<a id="ch-10-01-01"></a>

## 10.01.01  Bond Fundamentals

A $100,000 bond position quoted at 97 usually represents a debt claim with $100,000 face and $97,000 clean market value. Confirm the quotation convention first.

### What cash flows does a bondholder own?

**Syllabus**  Debt instruments · Issuer · Investor · Principal · Face value · Par value · Coupon · Coupon rate · Maturity · Redemption

The issuer borrows from investors. Principal, face and par typically refer to the nominal amount used to calculate contractual payments. A 6% fixed coupon on $100,000 pays $6,000 per year, often $3,000 twice annually. Maturity identifies the scheduled end. Redemption describes what is repaid and can differ from par under the terms. A callable issue can end earlier.

**Read the instrument before pricing**  The issuer borrows 1,000 face and promises a 4% annual coupon. With two equal payments each year the investor receives 20 per period and, for a plain bullet bond, 1,000 at maturity if the issuer performs. Buying at 950 changes the investor’s return, not the contractual coupon. A zero-coupon issue concentrates promised cash at redemption.

**Interview follow-up**  Does a buyer at 97 earn exactly 6%?

The coupon rate applies to face. Annual coupon divided by clean cost is about 6.186%. Yield to maturity also includes redemption and timing.

### Why can two bonds of the same issuer yield differently?

**Syllabus**  Yield · Creditworthiness · Seniority · Secured and unsecured debt

Creditworthiness concerns ability and willingness to pay. Seniority determines the claim’s ranking. Security grants specified collateral rights subject to valuation, enforceability and competing claims. An unsecured senior bond can rank above subordinated unsecured debt. Maturity, options, currency and liquidity also alter yield. Inspect covenants and the exact issuing entity before projecting recovery.

**Separate the promised return from loss severity**  Two bonds of the same issuer may promise identical coupons yet trade at different yields. In an illustrative default with 70 available to pay a secured senior claim of 50 and a junior claim of 50, the simplified waterfall pays 50 and 20 respectively. Actual rights depend on collateral, priority and documentation. A higher promised yield does not guarantee a higher realized return.

**Interview follow-up**  Does collateral guarantee par recovery?

No. Realizable value can fall below the claim and enforcement can incur delays and costs.

### Quick revision

Separate face, purchase price, coupon, redemption and credit ranking.

### Solved practice

**Pay 98 for $20,000 face paying 5% annually. Find clean cost and current yield.**

Hint — Use annual coupon over clean price.

**Solution**  Cost $19,600, coupon $1,000, current yield 5.102%. The $400 potential pull to par is excluded.

### Further reading

- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)

---

<a id="ch-10-01-02"></a>

## 10.01.02  Bond Types

Classify debt by issuer, cash-flow design, credit quality and embedded choices. One bond can occupy several categories.

### Which risks differ by issuer?

**Syllabus**  Government bonds · Treasury bills · Treasury notes · Treasury bonds · Corporate bonds · Municipal bonds · Sovereign bonds

Sovereign bonds are national government obligations and can carry material currency and default risk. In US Treasury terminology, bills are short discount instruments, notes pay coupons at intermediate original maturities and bonds are longer-term coupon issues. Corporate bonds depend on the issuer and capital structure. Municipal obligations can rely on general resources or project revenues. Agency structures differ in support. Verify the specific guarantee instead of inferring it from the issuer label.

**Classify independently**  Issuer category and payment structure are independent. A corporate bond can have a fixed coupon or a floating reset. A sovereign issue can be a short discount instrument or a long coupon instrument. An agency label alone does not establish a guarantee. Verify issuer, guarantor, rank, currency, tax assumptions and payment terms before assigning a comparable yield curve.

**Interview follow-up**  Does a government security have no risk?

Even if repayment in its own currency is viewed as highly reliable, rate moves, inflation, FX and liquidity can change the investor’s realized return.

### How do structure and embedded options change cash flows?

**Syllabus**  Agency bonds · Zero-coupon bonds · Floating-rate notes · Inflation-linked bonds · Callable bonds · Putable bonds · Convertible bonds · Perpetual bonds

A zero pays no periodic coupon. A floating-rate note resets off an index plus spread, subject to floors or caps. Inflation-linked terms may adjust principal or payments. The issuer of a callable bond can redeem under stated conditions, often limiting price gains when rates fall. A putable gives the holder a redemption choice. A convertible grants defined equity conversion rights. A perpetual has no fixed final maturity, even if it has a first call date.

**Embedded rights change rate exposure**  A borrower’s call lets it refinance when rates fall, which can cap the investor’s price appreciation. An investor put can limit downside on specified dates. A convertible also depends on equity value and conversion terms. A floating coupon resetting to a benchmark plus 120 bp still carries credit-spread and reset-lag risk. A perpetual may have no contractual principal maturity. Model its call terms separately.

**Interview follow-up**  Which system field should a perpetual avoid inheriting?

A mandatory fictitious maturity or treating the next optional call as certain redemption can distort valuation and cash forecasts.

### How does securitized credit differ from ordinary issuer debt?

**Syllabus**  Investment-grade bonds · High-yield bonds · Mortgage-backed securities · Asset-backed securities

Investment-grade and high-yield classifications follow specified rating thresholds and policies. A downgrade can force mandate sales without default. Mortgage-backed securities channel mortgage cash flows and expose investors to prepayment and extension. Other asset-backed securities pool receivables such as auto loans. Tranches redirect losses, interest and principal in a contractual waterfall. Analyze collateral behavior and priority as well as the rating.

**Prepayment and extension**  A mortgage-backed pool can repay faster as borrowers refinance when rates fall. Investors must reinvest earlier at lower rates. When rates rise, slower repayments can lengthen duration just as prices fall. For an asset-backed security also inspect collateral defaults, recovery timing and payment priority. A credit label does not describe these timing risks.

**Interview follow-up**  Why can mortgage duration rise when yields rise?

Refinancing may slow and extend expected principal repayment, increasing sensitivity when prices are already under pressure.

### Quick revision

Map issuer risk, payment rule, embedded rights and collateral waterfall independently.

### Solved practice

**A callable floating note resets quarterly and can be called next June. Which two forecasts matter?**

Hint — Separate a rate reset from a redemption option.

**Solution**  Project coupons using the specified index, spread and floors. Compare called and surviving paths. A reset changes income, while an exercised call ends the principal exposure.

### Further reading

- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)

---

<a id="ch-10-01-03"></a>

## 10.01.03  Bond Cash Flows

Start valuation from dated cash flows actually owed to the purchaser. Settlement date and coupon entitlement affect the answer.

### How do you generate a coupon and principal schedule?

**Syllabus**  Coupon schedules · Annual and semiannual coupons · Principal repayment · Amortizing bonds · Bullet repayment

Use issue, first coupon, final maturity, frequency, stub periods, roll day and calendar. A two-year $1,000 bullet paying 6% semiannually has four coupon amounts of $30, with $1,000 principal at the last date. An annual 6% issue pays $60 per full year. If $250 amortizes after the first half year, the next regular coupon on $750 is $22.50. Track remaining principal after each payment.

**Check the last row**  For two remaining annual coupons of 5 on face 100, expected cash flows are 5 and 105. Settlement exactly on a paid coupon date excludes that coupon in this example. Work backward from maturity, keep payment-date adjustments separate from accrual rules and check that the principal appears exactly once.

**Interview follow-up**  What changes with an irregular first coupon?

Apply the contract’s accrual rule to the actual stub. Blindly dividing the annual rate by frequency assumes a regular period.

### Who receives the next coupon?

**Syllabus**  Discounting cash flows · Accrued interest · Ex-coupon periods · Settlement date calculations

Discount only eligible future cash flows from settlement using consistent discount factors. Between normal coupons, accrued interest compensates the seller for the elapsed coupon portion. For a $30 coupon and 60 of 180 days, accrued is $10 under the simple fraction assumption. During an ex-coupon period the buyer may not receive the upcoming coupon and quoted accrued can become negative. Project settlement using the market’s eligible business days and apply actual entitlement rules.

**Interview follow-up**  Why can a one-day settlement change matter disproportionately?

It can cross an ex-coupon boundary, changing ownership of the entire next payment rather than just one day of accrual.

### Quick revision

Generate the actual schedule, remaining principal and entitlement set before discounting.

### Solved practice

**On $50,000 face at 4% semiannual, 45 of 180 coupon days have elapsed. Compute accrued interest under this convention.**

Hint — Find the period coupon first.

**Solution**  Period coupon $1,000. One quarter has accrued, giving $250. Check the exact day count and ex-coupon rules before applying it to a real security.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [OpenStax — Time value of money](https://openstax.org/books/principles-finance/pages/7-2-time-value-of-money-tvm-basics)

---

<a id="ch-10-01-04"></a>

## 10.01.04  Bond Pricing

A clean price allows comparisons across coupon dates. The amount exchanged normally reflects accrued interest as well.

### How does discounting explain premium and discount bonds?

**Syllabus**  Present value of coupons · Present value of principal · Premium bonds · Discount bonds · Par bonds

A two-year annual 5% bond pays $5 and then $105 per $100. At 4% effective annual yield immediately after coupon, value = 5/1.04 + 105/1.04² = 101.8861. Coupon cash flows contribute about 9.4305 and principal 92.4556. With yield equal to coupon and regular par redemption it prices at 100. At 6% it is worth 98.1666. Higher discount rates reduce fixed positive cash-flow values.

**Price and yield move in opposite directions**  Discount 5 and 105 at 4% annually to obtain 5/1.04 + 105/1.04² = 101.89. At 6% the same flows cost 98.17. Higher discount rates reduce the value of every positive cash flow. With optional redemption, the assumed cash flows may change as well, so re-evaluate the exercise decision.

**Interview follow-up**  Why can a premium bond still lose money?

The price can fall as rates or credit spreads rise. Even if held, premium amortization means the coupon rate exceeds the yield under these assumptions.

### How do you turn a clean quotation into cash?

**Syllabus**  Clean price · Dirty price · Price quotations · Accrued interest calculations · Price and yield relationship · Bond valuation using Python

For a conventional coupon bond, dirty price = clean plus accrued per 100. At clean 101.25 and accrued 1.10, $250,000 face costs 102.35 × 2,500 = $255,875 before charges. A portfolio system already showing dirty 102.35 must not add 1.10 again. Compare at identical settlement dates, coupon entitlement and price scale.

~~~python
def regular_price(y, annual_coupon, periods, frequency=2):
    if periods < 1 or frequency < 1 or 1 + y / frequency <= 0:
        raise ValueError("invalid timing or discount factor")
    return sum((annual_coupon / frequency + (100 if t == periods else 0))
               / (1 + y / frequency)**t for t in range(1, periods + 1))
print(round(regular_price(0.04, 5, 2, 1), 4))
~~~

The function takes coupon dollars per 100 and a decimal nominal yield. It assumes settlement on a coupon date and regular periods. An actual off-cycle trade needs fractional periods and the real schedule.

**Interview follow-up**  What should the code print?

101.8861. If it returns a tiny value, check whether the caller passed 4 instead of 0.04.

### Quick revision

Match clean with clean and dirty with dirty. Scale per-100 values by face divided by 100.

### Solved practice

**Clean 99.50, semiannual coupon 3 per 100, 40 of 120 assumed accrual days. What is paid for $80,000?**

Hint — Compute accrued per 100 first.

**Solution**  Accrued 1.00, dirty 100.50 and consideration $80,400 before fees. The assumed fraction is illustrative.

### Further reading

- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [OpenStax — Time value of money](https://openstax.org/books/principles-finance/pages/7-2-time-value-of-money-tvm-basics)

---

<a id="ch-10-01-05"></a>

## 10.01.05  Yield Measures

Yield calculations can disagree even when the cash flows match. Compare redemption assumption, compounding basis and price input.

### Which yield answers the investor’s question?

**Syllabus**  Current yield · Yield to maturity · Yield to call · Yield to put · Yield to worst

Current yield is annual coupon divided by price. Yield to maturity solves for the rate equating eligible cash flows through final maturity with dirty price. Yield to call or put substitutes a permitted exercise date and redemption price. Yield to worst conventionally evaluates specified adverse issuer redemption outcomes including maturity, excluding default. A holder-controlled put is not automatically an adverse issuer option.

For a bond priced 102 paying 5 annually and callable at 100 after one year, yield to first call is 105/102 − 1 = 2.9412%. Current yield is 5/102 = 4.902%. The premium loss explains the difference.

**Interview follow-up**  Does YTM guarantee realized return?

No. Default, early sale or exercise and reinvestment rates can change realized compounded wealth.

### How do you solve and compare yields numerically?

**Syllabus**  Bond equivalent yield · Effective yield · Yield calculation using numerical methods

For regular positive cash flows bracket a yield where calculated price crosses observed full price. Bisect the interval, moving the lower yield up if modeled price is too high. Check price residual and fail if no bracket exists. Negative yields can be valid within the discount domain. A nominal semiannual bond yield of 6% compounds 3% twice for an effective 6.09%. Bill bond-equivalent conventions also vary with tenor and jurisdiction.

**Interview follow-up**  When is a single root unsafe?

Cash flows with multiple changes of sign need not give a monotonic price function. Validate root choice and instrument assumptions.

### Quick revision

State redemption date, full price, day count and compounding before comparing quoted yields.

### Solved practice

**A one-year zero redeems 100 and costs 96. Find its effective annual yield and dollar gain per 100.**

Hint — Use redemption over cash invested.

**Solution**  100/96 − 1 = 4.1667%. Gain is 4. A discount computed on face would instead give 4%.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)

---

<a id="ch-10-01-06"></a>

## 10.01.06  Interest Rates and Yield Curves

A coupon bond depends on rates across several dates. One quoted yield compresses that information.

### How are spot, par and forward curves related?

**Syllabus**  Spot rates · Forward rates · Discount factors · Zero curves · Par curves · Bootstrapping fundamentals

A discount factor D(t) is today’s value of one certain currency unit paid at t under the chosen curve. An annual spot rate z(t) gives D(t)=(1+z(t))^−t. A zero curve lists these maturity-specific rates. A par curve gives coupon rates making hypothetical securities price at par. Bootstrapping solves the next unknown discount factor using earlier ones.

Assume D(1)=0.96. A two-year annual 5% par bond satisfies 100=5×0.96+105×D(2). Thus D(2)=95.2/105=0.906667. The one-year forward starting in one year is D(1)/D(2)−1=5.8824%. It is an implied rate under those assumptions.

**A one-year forward starting in one year**  If one-year and two-year annual effective spot rates are 4% and 5%, no-arbitrage accumulation gives (1.05)²/1.04 − 1 = 6.0096%. It is a rate implied by today’s curve under these conventions. Interpreting it as a certain forecast ignores uncertainty and risk premia.

**Interview follow-up**  Why can’t you discount every coupon at the two-year spot rate?

The first-year payment has its own maturity. A flat curve is a special case. Misdiscounting early flows changes hedge sensitivities.

### How do you describe a curve move precisely?

**Syllabus**  Normal yield curve · Flat yield curve · Inverted yield curve · Curve steepening and flattening · Parallel and nonparallel shifts

Normal often means longer yields above shorter ones. Flat indicates similar levels. Inversion means a negative chosen long-minus-short spread. Steepening increases that spread, flattening reduces it. A parallel shift moves all selected tenors equally. A twist or butterfly changes relative levels, so matching one total duration can still leave material key-rate exposure.

**Interview follow-up**  Is a forward rate a forecast?

It follows from current relative prices and carries risk and term premia. Future realized short rates can differ.

### Quick revision

Bootstrap discounts from quoted instruments and compare curves on the same tenor, date and compounding basis.

### Solved practice

**Two-year yield falls from 5% to 4.5%. Ten-year falls from 4.8% to 4.6%. Describe the move.**

Hint — Use ten minus two.

**Solution**  Spread rises from −20 bp to +10 bp. This is a 30 bp steepening during a rally, with the short end falling faster.

### Further reading

- [US Treasury / Curve methodology](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics/treasury-yield-curve-methodology/)
- [OpenStax — Time value of money](https://openstax.org/books/principles-finance/pages/7-2-time-value-of-money-tvm-basics)
- [Bank of England — Monetary transmission](https://www.bankofengland.co.uk/quarterly-bulletin/1999/q2/the-transmission-mechanism-of-monetary-policy)

---

<a id="ch-10-01-07"></a>

## 10.01.07  Bond Risk Measures

Two portfolios of equal market value can respond very differently to one basis point. Specify yield convention, shock and units.

### How do duration, convexity and DV01 fit together?

**Syllabus**  Macaulay duration · Modified duration · Effective duration · Convexity · DV01 · PV01 · Interest rate sensitivity

Macaulay duration is the present-value-weighted average payment time in years. Modified duration divides it by 1+y/m for nominal yield y compounded m times yearly. For small changes, ΔP/P ≈ −Dmod Δy + ½ C(Δy)², with convexity C measuring normalized second sensitivity. Effective duration reprices with modeled cash-flow changes as (Pdown − Pup)/(2P₀ Δy) and suits embedded options when the model is appropriate.

A $2m market value with modified duration 4.5 has DV01 magnitude about $900 per basis point. A +20 bp shock produces about −$18,000 first order. If convexity is 30, add 0.5 × 30 × 0.002² × $2m = $120. PV01 can refer to signed curve sensitivity or the present value of one basis point of scheduled coupons. State the desk definition.

**Interview follow-up**  Can a 20 bp twist use this one number?

Aggregate duration assumes a specified common shift. Shock individual curve nodes and compare key-rate measures for nonparallel moves.

### Which risks are missing from duration?

**Syllabus**  Reinvestment risk · Credit risk · Liquidity risk · Call risk · Prepayment risk

Coupon reinvestment can occur at lower rates. Issuer credit deterioration raises required spread. Liquidity weakens executable exit prices. Calls limit appreciation by returning principal early. Mortgage prepayments accelerate when refinancing becomes attractive and can slow when rates rise. The cash-flow model and volatility assumptions then materially change sensitivity.

**Interview follow-up**  Why can price and reinvestment exposure offset?

Rising yields reduce today’s fixed payment value but improve future coupon reinvestment. The balance depends on horizon and cash flows.

### Quick revision

Specify sign, shock, currency and curve for DV01. Use full repricing for large moves or changing cash flows.

### Solved practice

**P₀=100, price after a 10 bp decline is 100.42 and after a rise is 99.60. Compute effective duration.**

Hint — Use 0.001 for the one-sided shock.

**Solution**  (100.42 − 99.60)/(2 × 100 × 0.001) = 4.1 years. Approximate DV01 per 100 is 0.041.

### Further reading

- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [Basel Committee — Market risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/10/inforce/2023-01-01/published/2020-03-27)

---

<a id="ch-10-01-08"></a>

## 10.01.08  Credit Markets

Extra yield on a corporate bond compensates for more than expected default loss. Compare like-for-like valuation assumptions.

### What does a credit spread measure?

**Syllabus**  Credit ratings · Default risk · Recovery rate · Credit spreads · Government benchmark spread

Ratings summarize an agency’s credit opinion and can lag markets. A 6.2% corporate yield against a comparable 4.5% government benchmark gives 170 bp spread. Match maturity, currency and compounding. For a simplified one-period 2% default probability and 40% recovery, expected principal loss is 2% × 60% = 1.2% of exposure. This 120 bp loss estimate is not a fair-spread calculation. Timing, risk premia and liquidity matter.

**Interview follow-up**  Why could spread widen without a downgrade?

Liquidity, sector news, risk aversion or benchmark richness can move yields before a rating action.

### Why distinguish Z-spread and option-adjusted spread?

**Syllabus**  Z-spread · Option-adjusted spread · Credit events · Downgrades and upgrades

A Z-spread is a constant spread added to a selected spot curve to match the price of assumed cash flows under a stated compounding convention. Option-adjusted spread uses a model of interest-rate or other paths and exercise-dependent cash flows. For an issuer-callable bond, an apparent large spread can partly compensate for the call. OAS depends on volatility, exercise and model choices.

A downgrade can breach portfolio constraints without a contractual credit event. A default, restructuring or other event must satisfy the instrument or protection contract. Check effective date, recovery convention and downstream reporting before changing cash-flow assumptions.

**Interview follow-up**  How do you compare two OAS vendors?

Align curve date, option schedule, volatility calibration, price basis and model. First reproduce an option-free instrument.

### Quick revision

Separate model assumptions, expected loss, rating changes and legally defined credit events.

### Solved practice

**Exposure $3m, default probability 1.5%, assumed recovery 35%. Estimate one-period expected loss.**

Hint — Multiply exposure by probability and loss given default.

**Solution**  $3m × 0.015 × 0.65 = $29,250. Stress recovery separately and do not treat one expected value as the worst case.

### Further reading

- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)
- [Basel Committee — Market risk terminology](https://www.bis.org/committees/bcbs/basel-framework/standard/mar/10/inforce/2023-01-01/published/2020-03-27)

---

<a id="ch-10-01-09"></a>

## 10.01.09  Market Conventions

A small accrual discrepancy often comes from a convention, while a large one can come from the meaning of the quoted price.

### How do day-count conventions change a cash flow?

**Syllabus**  Actual/Actual · Actual/360 · Actual/365 · 30/360

Actual/360 and Actual/365 Fixed divide actual days by 360 or 365. On $1m at 6% for 31 days they give $5,166.67 and $5,095.89. Actual/Actual has variants using coupon-reference periods or calendar-year fractions. A 30/360 convention replaces months with standardized counts and has variant rules for February and month end. Record the full convention name and signed accrual interval.

**Day counts change the invoice**  On 1 million at 3.6% for 30 actual days, ACT/360 gives 3,000 and ACT/365 Fixed gives 2,958.90. Both can be correct under different contracts. For a 30/360 convention, derive the numerator using its particular month-end rules. Store the named convention with the dates.

**Interview follow-up**  Why does a leap year test matter?

An Actual/Actual calculation may split by year or reference period while Actual/365 Fixed retains 365. A coincidental match on one ordinary period proves little.

### What else must agree before booking a bond?

**Syllabus**  Business day conventions · Holiday calendars · Settlement conventions · Fractional price quotations · Minimum denominations

Following moves a nonbusiness date forward. Modified following rolls backward if going forward crosses the month. Preceding moves backward. Payment dates and accrual boundaries may adjust differently. Apply the correct securities and cash calendars to settlement. For an explicitly 32nds quotation, 99-16 is 99 + 16/32 = 99.50 per 100. Verify further fractions, minimum denomination and incremental tradable size.

**Interview follow-up**  Is a minimum of $100,000 equivalent to $100,000 increments?

No. A bond can require $100,000 minimum then $1,000 increments. $101,000 can be valid while $100,500 is invalid.

### Quick revision

Persist the market convention and exact unit, with date tests at month ends and holidays.

### Solved practice

**Quote 101-08 in 32nds, face $500,000, accrued 0.75 per 100. Find full cash.**

Hint — Convert fraction first.

**Solution**  Clean 101.25, dirty 102.00 and settlement consideration $510,000, excluding charges.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [US Treasury / Curve methodology](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics/treasury-yield-curve-methodology/)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)

---

<a id="ch-10-01-10"></a>

## 10.01.10  Fixed Income Trading Technology

A bond quote can be a price, yield or spread. A technically valid order is unsafe if the receiving party interprets its numerical basis differently.

### When would a desk choose RFQ over streaming?

**Syllabus**  Dealer markets · Request for Quote · Request for Stream · Streaming prices · All-to-all trading · Electronic bond platforms

A dealer can quote from inventory or source a bond. Request for quote (RFQ) asks selected providers for particular terms. Request for stream (RFS) seeks updates over an agreed window. Streaming prices can be executable for stated size or merely indicative. An all-to-all platform can connect additional participant types. Compare firm size, leakage, response time, pricing basis and ability to settle.

**Interview follow-up**  Why not send every block to every dealer?

More competition may improve price, but revealing size and direction can change subsequent liquidity. Apply the documented protocol and counterparty eligibility.

### What must the gateway preserve?

**Syllabus**  Quote negotiation · Bond inventory · FIX bond representation · Price versus yield orders · Settlement amount calculation

Keep quote ID, firmness, validity, issue ID and source, side, face amount, settlement date, price type, yield convention and accrued interest treatment. A dealer may negotiate size or time before confirming. For a FIX profile review SecurityID 48 and source 22, PriceType 423, Price 44 and applicable yield fields such as 236. A yield input can use a percentage convention while an internal valuation routine expects a decimal. Test the transformation end to end.

For $1m face, clean 98.75 and accrued 0.80, payment is $995,500. Check any taxes, fees, inflation factor and effective principal. Verify dealer inventory and final execution evidence before booking an expired quote.

**Interview follow-up**  How can a yield limit change the direction of a comparison?

For ordinary positive fixed flows a higher yield means a lower price. A buyer’s minimum acceptable yield can correspond to a maximum price at a given settlement date.

### Quick revision

Carry quotation basis, firm validity, instrument and settlement terms together from RFQ to cash.

### Solved practice

**Dealer A offers 99.10 plus 0.40 accrued. Dealer B offers 99.45 dirty. Which costs less on $2m face?**

Hint — Compare full prices on the same terms.

**Solution**  A is 99.50 full, B 99.45. B is cheaper by 0.05 per 100, or $1,000, assuming equal fees, size, settlement and firmness.

### Further reading

- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)

---

<a id="ch-10-01-11"></a>

## 10.01.11  Production Scenarios

A dealer confirms $995,500 while the booking service expects $987,500 for $1m face. Use the size of the difference to narrow the investigation.

### How do you reconcile a settlement amount and yield?

**Syllabus**  Incorrect accrued interest · Clean and dirty price discrepancy · Incorrect coupon schedule · Incorrect yield · Wrong settlement amount

Divide the $8,000 difference by 10,000 units of 100 face. The gap of 0.80 per 100 is consistent with omitted accrued interest. Compare clean and full prices, coupon schedule, settlement date, last coupon, residual principal, day count, ex-period, currency and charges. Revalue both sides on the same dated cash flows. If price agrees but yield differs, align compounding, redemption date and call assumptions.

**Interview follow-up**  What if the discrepancy appears only in the first coupon?

Check stub dates, issue date versus interest commencement and whether the first coupon is long or short.

### When should automated pricing be stopped?

**Syllabus**  Missing reference data · Stale dealer quotes · Incorrect day-count convention · Bond position mismatch

A missing schedule or day-count mapping can invalidate accrual and yield. A stale dealer price can distort risk even if mathematics is correct. Compare price timestamp with quote expiry, source type and permitted fallback. For position differences compare original face, current amortization factor, recent repayments and settled versus trade-date units. Preserve disputed records and prevent silent defaults.

**A suspicious jump**  A clean mark moves from 99 to 102 with no new trade. Check the quote timestamp, executable side, lot size, source priority and whether accrued interest of 3 was suddenly included. Reprice both observations on the same settlement basis. Quarantine an inconsistent input and disclose any approved fallback mark and its age.

**Interview follow-up**  How do you validate the repair?

Rebuild several affected and unaffected securities, including stub and ex-coupon examples. Reconcile trade money, interest, yield, risk and custody before publishing the corrected version.

### Quick revision

Express breaks per 100, align dated terms and separate input, model and settlement defects.

### Solved practice

**The desk holds $2m original face. The current principal factor is 0.72. Custody shows $1.44m. Is anything missing?**

Hint — Check the unit of custody reporting.

**Solution**  $2m × 0.72 = $1.44m. Original and outstanding face reconcile. Verify that accrued and price scaling do not apply the factor twice.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)

---

<a id="ch-10-01-12"></a>

## 10.01.12  Practical Projects

Use a small, transparent model before investigating a vendor difference. This example assumes positive annual payments, one currency, par redemption and settlement exactly on a coupon date.

### How do you verify a price, a yield and a DV01 calculation independently?

**Syllabus**  Bond pricing calculator · Yield to maturity calculator · Duration and DV01 calculator · Yield curve visualization

Price the scheduled payments at a flat yield, solve back from observed full price using bisection, then reprice one basis point up and down. Compare central-difference DV01 with modified duration times market value times 0.0001. A small difference is expected from numerical approximation. Plot tenor against rate and identify whether the input is par or zero yield.

~~~python
"""Annual coupons per 100 face. Yield inputs are decimals."""
def price(y, coupon=5, n=2):
    if n < 1 or y <= -1 or coupon < 0:
        raise ValueError('invalid bond inputs')
    return sum(coupon/(1+y)**i for i in range(1,n+1)) + 100/(1+y)**n

def solve(full):
    lo, hi = -.5, 1
    if not price(hi) <= full <= price(lo):
        raise ValueError('price outside bracket')
    for _ in range(80):
        mid = (lo+hi)/2
        if price(mid) > full:
            lo = mid
        else:
            hi = mid
    return (lo+hi)/2

y = solve(price(.04))
p = price(y)
dv01 = (price(y-.0001)-price(y+.0001))/2
mac = (5/(1+y)+2*105/(1+y)**2)/p
mod = mac/(1+y)
assert abs(dv01 - mod*p*.0001) < 1e-7
print('Price, yield, Macaulay, modified, DV01', p,y,mac,mod,dv01)
for term, rate in [(1,4.0),(2,4.3),(5,4.7),(10,4.6)]:
    print('%2dy %3.1f%% '%(term,rate), '#' * round(10*(rate-3)))
print('Example zero curve. Each mark is 10 bp above a 3% baseline.')

# Dealer, full price in hundredths per 100, face capacity, quote expiry.
offers = [('A',9950,2000000,6), ('B',9945,2000000,8), ('C',9920,2500000,4)]
face, now = 2000000, 5
valid = [r for r in offers if r[2] >= face and r[3] > now]
if not valid:
    raise ValueError('no firm quote')
best = min(valid,key=lambda r:r[1])
cash = best[1]*face/10000
assert best[0] == 'B' and cash == 1989000
print('Quote, cash, difference vs confirmation',best[0],cash,cash-1989000)
~~~

**Interview follow-up**  What is a useful failure test?

Pass a price outside the solver bracket or a nonpositive maturity and require a clear error. A returned boundary value can masquerade as a valid yield.

### How should a small RFQ simulator reconcile?

**Syllabus**  Bond RFQ simulator · Bond settlement reconciliation

Reject expired and undersized quotes, normalize full price and rank eligible offers. Save all candidates and exclusion reasons. For an accepted quote multiply dirty price by face/100 and compare with the independently supplied confirmation. The example deliberately gives a cheaper expired offer so that a lowest-price-only implementation fails.

**Interview follow-up**  What is missing from this simulator?

Counterparty credit, partial sizes, calendars, off-cycle accrual, permissions and latency. Add each as a separately tested constraint before comparing more realistic workflows.

### Quick revision

Test the valuation round trip, finite-difference sensitivity and a full-money reconciliation on the same inputs.

### Solved practice

**Reprice the model’s two-year 5% annual bond at 5% and then increase yield by 1 bp. Predict the sign and approximate size per 100.**

Hint — At par, duration is a little below two years.

**Solution**  At 5% price is 100. Modified duration is about 1.8594 and DV01 about 0.01859 per 100. Raising yield by one bp lowers price by roughly that amount.

**A 100,000 face bond has a clean quote of 101.20, accrued 0.80 per 100 and modified duration 3.5. Estimate a ten-basis-point gain or loss on a yield fall.**

Hint — Use dirty value and reverse the yield sign.

**Solution**  Full value is 102,000. DV01 is 35.70, so a 10 bp fall gives approximately +357. Check full repricing for curvature and any nonparallel movement.

### Five-stage interview · A bond quote fails the cash check

Try each question aloud before checking the reasoning. Related practice is in Project 09.

#### 1. A bond is quoted at 98.40. What cash amount does that imply?

Establish quote scale, face amount, settlement date, coupon entitlement and accrued interest. For a clean quote per 100 and face 250,000, clean consideration is 246,000. Settlement normally requires the full price under the agreed convention.

#### 2. The coupon is 6% semiannual and 60 of 180 days have elapsed. What is owed?

The period coupon is 3 per 100. Straight-line accrual on this assumed fraction gives 1 per 100, or 2,500. Dirty price is 99.40 and the buyer pays 248,500 before fees. Recompute with the security’s actual day-count and ex-coupon rules.

#### 3. How would you verify the quoted yield?

Generate remaining payment dates from maturity, include redemption once and express the next payment as the remaining fraction of a coupon period. Discount every flow at the same trial yield convention. Solve against 99.40, then independently reprice with the result. Missing maturity means the numerical yield is underdetermined.

#### 4. Why does a one-day date error sometimes look like a large break?

Ordinary accrual changes by 7,500/180 or about 41.67 per day in this fixture. Crossing an entitlement date can change the recipient of an entire coupon. Compare record dates, settlement calendars, schedule versions and whether the invoice already includes accrued interest.

#### 5. How do you explain risk to the desk without overstating accuracy?

If modified duration is 4.2, first-order DV01 is 248,500 × 4.2 × 0.0001 or 104.37 in currency. A 20 bp rise implies roughly 2,087.40 loss. Reprice for large, nonparallel or credit moves and for embedded optionality.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)
- [US Treasury / Curve methodology](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics/treasury-yield-curve-methodology/)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-10-02-01"></a>

## 10.02.01–09  Futures contracts and underlying markets

A futures position creates exposure to a specified contract month. The performance bond posted at entry is only one part of the cash-flow profile.

### How do futures differ from forwards?

**Syllabus**  10.02.01  Futures fundamentals · 10.02.02  Futures versus forwards · 10.02.03  Exchange and clearing house roles

A future follows standardized exchange terms and centralized clearing arrangements. Positions are normally marked with daily variation and can require intraday funding. A forward can customize date, quantity and delivery. It can be bilateral and collateralized. Even with identical final exposure, the timing and reinvestment of interim cash flows can make economic outcomes differ.

The exchange establishes contract terms, trading rules and matching. The clearing house manages accepted obligations, margin and default procedures through members. A customer faces its intermediary under the customer agreement.

**Interview follow-up**  Are futures always cash settled?

No. Some require delivery. The deliverable, last trade and notice schedule matter more than the fact the instrument is exchange traded.

### Why do different underlyings need different risk units?

**Syllabus**  10.02.04  Equity index futures · 10.02.05  Single-stock futures · 10.02.06  Commodity futures · 10.02.07  Interest rate futures · 10.02.08  FX futures · 10.02.09  Cryptocurrency futures

| Underlying | Primary exposure | Important contract check |
|---|---|---|
| Equity index | Broad market movement | Cash multiplier, dividends and final index calculation |
| Single stock | Issuer price and corporate events | Adjusted deliverable and availability by market |
| Commodity | Grade, location and maturity | Physical units, storage and delivery windows |
| Interest rate | Rate or bond movement | Quote direction, tick and DV01 |
| FX | One currency against another | Base amount, quote direction and delivery |
| Cryptocurrency | Referenced digital asset | Index constituents, currency, hours and settlement method |

A rate contract quoted as 100 minus the rate falls in price when that rate rises. A bond future can depend on a deliverable basket and conversion factors. A point of movement therefore needs the specification before it becomes money.

**Interview follow-up**  Why can an equity index hedge fail on one stock?

Idiosyncratic news and a changing beta can dominate the market factor. The index future only addresses the correlated component.

### Quick revision

Identify underlying, contract convention, clearing relationship and settlement mechanism before calculating exposure.

### Solved practice

**A short rate moves from 4.10% to 4.25% on a 100-minus-rate quote. What happens to a long?**

Hint — Convert both rates into quoted prices.

**Solution**  Price falls from 95.90 to 95.75. The long loses 15 basis points of price movement times the contract’s dollar value per basis point.

### Further reading

- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)
- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)

---

<a id="ch-10-02-10"></a>

## 10.02.10–15  Ticks, multipliers and signed P&L

A contract specification converts a quoted move into a transfer. Use a fictional index at 4,200, $50 per point and a 0.25-point tick.

### How do you identify the correct series?

**Syllabus**  10.02.10  Contract specifications · 10.02.11  Contract size and multiplier · 10.02.12  Tick size and tick value · 10.02.13  Contract months and symbol conventions

Store root, exchange, expiry month and year, currency, price unit, tick schedule, multiplier and deliverable. Common month codes run F, G, H, J, K, M, N, Q, U, V, X, Z from January to December. H represents March and M June. Provider conventions for year digits and roots differ. Never resolve a single year digit without listing context.

One tick is 0.25 × $50 = $12.50. If the quote currency is cents, convert to dollars exactly once. Separate the unit count from a multiplier already including the full contract size.

**Interview follow-up**  What if the price changes by 0.10?

It is off the assumed outright tick grid. Investigate spread pricing, settlement precision, decimal scaling and the specific contract before concluding the market is corrupt.

### What are the signed exposure and daily move?

**Syllabus**  10.02.14  Notional value calculations · 10.02.15  Long and short futures

For a linear index future, notional magnitude = contracts × price × multiplier. Three contracts represent $630,000. A rise to 4,202.50 equals ten ticks. A long gains 3 × 10 × $12.50 = $375. A short loses the same. Money posted as margin is not the denominator for notional. Rates and inverse contracts can require different risk formulas.

**Check dollars per tick**  A short of three contracts, multiplier 50 and tick 0.25, gains when the price falls from 101 to 100.25. Three ticks × 12.50 per tick × three contracts gives 112.50. A parallel calculation using −3 × 50 × −0.75 gives the same amount. Applying the multiplier twice would inflate the result.

**Interview follow-up**  Why might a broker show a different daily P&L from the trade blotter?

Compare prior official settlement with entry price, intraday position changes, fees, currency and timing of realized variation.

### Quick revision

Specify quantity in contracts, price in points and multiplier in cash per point. Verify by counting ticks.

### Solved practice

**Short four contracts. Price falls from 4,200 to 4,198.25. Compute ticks and P&L.**

Hint — Use a negative signed position.

**Solution**  Seven ticks down. Short gains 4 × 7 × $12.50 = $350 before charges.

### Further reading

- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)

---

<a id="ch-10-02-16"></a>

## 10.02.16–22  Daily settlement, leverage and margin calls

Consider two long contracts, $50 per point, entry 4,000. Assume initial margin $10,000 and maintenance $8,000 per contract, with replenishment to initial after a breach.

### Which margin amounts are stocks and which are flows?

**Syllabus**  10.02.16  Initial margin · 10.02.17  Maintenance margin · 10.02.18  Variation margin

Initial margin is collateral required to open or maintain the position under the applicable model. Maintenance is the lower threshold in this example. Variation is the cash effect of marked price changes. Requirements can change with volatility, concentrations and broker overlays. Cash collateral movements change liquidity. A deposit itself is not trading profit.

**Interview follow-up**  Can a call occur with no adverse price movement?

A requirement can rise or collateral eligibility can fall. Compare both marked equity and the effective margin parameters.

### How does a daily ledger work?

**Syllabus**  10.02.19  Daily settlement · 10.02.20  Mark-to-market calculations · 10.02.21  Margin calls · 10.02.22  Leverage

Day one settles at 3,970. Variation = 2 × 50 × (3,970 − 4,000) = −$3,000. Equity is $17,000, above $16,000 maintenance. Day two settles at 3,950, producing −$2,000 from the prior settlement and equity of $15,000. The assumed call is $5,000 to restore $20,000. At entry, $400,000 notional divided by $20,000 collateral equals 20 times. A 1% underlying move therefore corresponds to 20% of starting collateral before other effects.

**Margin cycle**  Prior settlement → New mark → Variation → Collateral valuation → Threshold check → Funding or action

**A two-day margin ledger**  With one long, 50 per point, initial 1,200 and maintenance 900, an eight-point fall costs 400. Equity is 800. Under a restore-to-initial convention deposit 400. A two-point rebound adds 100, leaving 1,300. Subtract both starting collateral and deposits to recover economic P&L of −300.

**Interview follow-up**  Why can a position close before a scheduled call?

Intraday risk limits and broker liquidation rights can apply independently of this end-of-day teaching rule. Verify the contract rather than assuming a grace period.

### Quick revision

Rebase each daily calculation to the prior settlement. Keep deposits, fees and market P&L separate.

### Solved practice

**After posting $5,000, day three settles at 3,980. Calculate equity and cumulative trading P&L.**

Hint — Use the day-two settlement as the base.

**Solution**  Gain $3,000. Equity is $23,000. Total deposited $25,000, so cumulative trading result is −$2,000, consistent with a 20-point decline from entry.

### Further reading

- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)

---

<a id="ch-10-02-23"></a>

## 10.02.23–29  Fair value, basis and the term structure

Define basis explicitly. This chapter uses futures minus spot. Many physical hedging desks instead quote local cash minus futures.

### How do financing and income set theoretical fair value?

**Syllabus**  10.02.23  Futures fair value · 10.02.24  Cost of carry · 10.02.25  Dividend and interest rate impact · 10.02.26  Basis and basis risk

For a non-stochastic continuous financing rate r, dividend yield q and term T, an idealized equity index future is S exp((r−q)T). With S=4,000, r=5%, q=2% and T=0.25, this is about 4,030.11. Higher finance cost raises carry and greater dividend income reduces it. Known discrete dividends require their actual amounts and dates. Financing spreads, taxes and tracking costs create a practical trading band.

A spot hedge’s result depends on how basis changes. Long cash and short futures earn ΔS−ΔF, equal to minus the change in this chapter’s basis. A mismatch in expiry, location or underlying can leave material risk.

**Interview follow-up**  What if the futures price looks too high?

Compare executable replication cost including funding, dividend assumptions, transaction costs and delivery constraints. A model difference does not establish executable arbitrage.

### How does contango differ from backwardation?

**Syllabus**  10.02.27  Contango · 10.02.28  Backwardation · 10.02.29  Convergence

For a given pair of maturities, a higher deferred price describes an upward curve or contango, and a lower deferred price describes backwardation. The curve can change direction across tenors. Storage, financing and the value of immediately available inventory influence commodity curves. Convergence links expiring futures to the specified final settlement reference through delivery or cash-settlement rules. A local cash price can still differ due to grade, place or time.

**Interview follow-up**  Does an upward curve predict that spot will rise?

No. Carry and risk premia can generate the shape without that outcome. State which contracts and timestamps define the spread.

### Quick revision

State the sign convention. Forecasting spot and replicating carry answer different questions.

### Solved practice

**Spot rises from 100 to 103 while futures rise from 102 to 104. What does a one-for-one short hedge earn?**

Hint — Calculate the two legs.

**Solution**  Cash gains 3, short future loses 2, net +1. Basis narrows from +2 to +1, consistent with minus the basis change.

### Further reading

- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)

---

<a id="ch-10-02-30"></a>

## 10.02.30–36  Open interest, limits and hedge construction

An executed contract represents two counterparties but counts once in matched volume. Open interest depends on whether the parties open or extinguish positions.

### Can volume rise while open interest falls?

**Syllabus**  10.02.30  Open interest · 10.02.31  Trading volume · 10.02.32  Position limits

Yes. Ten contracts traded between two closing parties add ten to volume and reduce open interest by ten. Two opening parties increase open interest. One opening and one closing transfer exposure without changing it. Reconcile official publication timing, give-ups and corrections before comparing feeds. Position limits may aggregate related accounts or months. Check the applicable contract rules, exemptions and reporting obligations before release.

**Open interest is a stock**  Five contracts trade. If both sides open, open interest rises by five. If one opens and one closes, ownership moves and the total is unchanged. If both close, it falls by five. The tape shows five traded in all cases. Direction and open interest alone do not identify the motive of either side.

**Interview follow-up**  Does high open interest ensure a tight spread at this instant?

No. It measures outstanding contracts. Current displayed depth, market making and session conditions determine immediate execution quality.

### How do you size a hedge or calendar spread?

**Syllabus**  10.02.33  Hedging using futures · 10.02.34  Hedge ratio · 10.02.35  Cross hedging · 10.02.36  Calendar spreads

For market value V, portfolio beta β and desired beta β*, approximate contracts to sell as (β−β*)V/(F×multiplier). For $5m at beta 1.2 targeting 0.2 with futures 4,000 × $50, sell 25. For a cross hedge, the minimum-variance ratio on compatible changes is covariance of cash and futures moves divided by variance of futures moves. Align units and sampling horizon and round to tradable contracts.

Long deferred and short nearby creates a calendar spread that gains when deferred minus nearby widens. It removes some common directional exposure while retaining curve, roll, liquidity and legging risk.

**Interview follow-up**  Why re-estimate the hedge?

Portfolio weights, beta, volatility, correlation, price and contract month change. Compare residual risk with rebalancing costs.

### Quick revision

Hedge a measured risk in compatible units. Volume, outstanding positions and accessible liquidity are different measures.

### Solved practice

**The hedge above can execute only 20 contracts. Estimate remaining beta.**

Hint — One contract offsets $200,000 of market exposure.

**Solution**  Twenty offset $4m. Initial beta-adjusted exposure is $6m, leaving $2m, or beta 0.4 on $5m. Residual above target is 0.2.

### Further reading

- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)
- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)

---

<a id="ch-10-02-37"></a>

## 10.02.37–42  Rollover, expiry and delivery

A position can be economically continuous while its legal contract changes. Track both series through the roll.

### What does a roll actually realize?

**Syllabus**  10.02.37  Expiry · 10.02.38  Contract rollover · 10.02.39  Roll yield

Close the old contract and establish the intended exposure in a later month. A long entered at 99 that closes at 101 has earned 2 points. Opening the next month at 104 establishes a new price base. The three-point calendar gap is not an immediate three-point trading loss on top of the old leg. If the new contract later converges from 104 to 101 with unchanged spot, that subsequent decline is adverse to the long. Define the roll-return attribution convention.

**A spread is not instantaneous P&L**  Close a long June contract at 99 after a prior mark of 100, then open September at 101. With a 50 multiplier the June move loses 50. The two-point spread is the difference between separate deliveries. Record a new basis of 101 and accrue the September leg from there. Include slippage on each execution.

**Interview follow-up**  Why can a continuous chart conceal real trading costs?

Back adjustments can remove contract gaps for research. They need not represent executable old and new prices, spreads, fees or partial fills.

### When must a physical position be reviewed?

**Syllabus**  10.02.40  Physical delivery · 10.02.41  Cash settlement · 10.02.42  First notice day and last trading day

Read first notice day, last trading day, broker closeout deadline, tender or assignment procedure and delivery window. First notice can precede last trading. A long can acquire delivery obligations before the final trading session. Review grade, approved location, warehouse or shipping documentation and funding. For cash settlement confirm final observation and multiplier. The last screen trade can differ from the official settlement value.

**Interview follow-up**  How can a partial roll create risk?

Closing eight of ten old contracts and buying ten new leaves two extra old contracts exposed. Reconcile by series, multiplier and delivery eligibility.

### Quick revision

Plan around the earliest applicable deadline. Treat the old and new contracts as separate ledgers.

### Solved practice

**Long six old contracts. Four old sell and three new buy. Describe exposure assuming equal multipliers.**

Hint — Track each expiry separately.

**Solution**  Two old and three new remain, five contracts total. One equivalent is missing versus target and two old still have potential delivery exposure.

### Further reading

- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)
- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)

---

<a id="ch-10-02-43"></a>

## 10.02.43–49  Futures gateway and settlement simulator

A desk sees exactly one tenth of clearing P&L after a contract roll. Reproduce one signed move using the effective contract terms.

### How do you locate a series or margin mismatch?

**Syllabus**  10.02.43  Futures FIX workflows · 10.02.44  Futures reference data · 10.02.45  Incorrect multiplier investigations · 10.02.46  Margin discrepancy investigations

Capture instrument ID and source, exchange, maturity, security type, quantity in contracts and quotation units. In FIX check the agreed 48/22 pair, 167, 200 or exact maturity date, 207 and any multiplier mapping. A standard versus micro contract can share an underlying while differing materially in money per tick. Compare original order, execution, dated master, risk store and clearing line.

For a margin discrepancy reconcile positions by series, settlement marks, intraday trades, collateral haircuts, spread credits, concentration and broker add-ons. Agreement on P&L does not imply agreement on initial margin.

**Interview follow-up**  How can the gateway show correct traded quantity while risk is tenfold wrong?

Routing uses contracts, while risk multiplies by cash per point. A bad reference multiplier can affect downstream exposure without changing the wire quantity.

### How do you simulate variation, calls and rolls?

**Syllabus**  10.02.47  Futures P&L simulator · 10.02.48  Margin call simulator · 10.02.49  Contract rollover simulation

Initialize collateral, apply signed daily variation to prior settlement and replenish according to the explicit rule. Track deposits independently. For a roll settle the old position to its exit, create the new one at its entry and check both series. Compare realized plus marked effects against an independent cash ledger.

~~~python
contracts, multiplier, previous = 2, 50, 4000
initial, maintenance = 20000, 16000
balance = deposits = initial
for settlement in [3970, 3950, 3980]:
    change = contracts * multiplier * (settlement-previous)
    balance += change
    call = initial-balance if balance < maintenance else 0
    balance += call
    deposits += call
    print(settlement, 'variation', change, 'call', call, 'equity', balance)
    previous = settlement
assert balance-deposits == -2000
old_close, new_entry, new_mark = 3982, 3988, 3990
old_final = (old_close-previous)*contracts*multiplier
new_change = (new_mark-new_entry)*contracts*multiplier
print('Old last move, new move', old_final, new_change)
assert old_final + new_change == 400
~~~

**Reconcile a series change**  Give the near contract a multiplier of 50 and the far one 25. Rolling one for one halves point exposure. Reject an implicit size-preserving roll or require an explicit hedge decision. A simulator should retain separate expiries, verify tick grids and test failed collateral checks before mutating the ledger.

**Interview follow-up**  What simplifications matter?

The example has no intraday margin changes, collateral interest, cross-margin offsets, FX or fees. It assumes equal multipliers on the roll.

### Quick revision

Trace a one-tick move through the precise series and keep collateral flows separate from performance.

### Solved practice

**Clearing shows $750 for three contracts moving five points. Local risk shows $75. Infer the two multipliers.**

Hint — Divide by signed contracts and points.

**Solution**  Clearing implies $50 per point and local risk $5. Verify series identity and quote denomination before modifying the master. Revalue affected orders and historical marks under change control.

### Further reading

- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)

---

<a id="ch-10-03-01"></a>

## 10.03.01  Options Fundamentals

Before valuing an option, state which party controls exercise, what is delivered and how a quote converts into money.

### What rights do a call and put transfer?

**Syllabus**  Call options · Put options · Option buyer · Option seller · Rights and obligations · Strike price

A call buyer has the right under the contract to buy the underlying or receive the corresponding cash amount. A put buyer has the right to sell or receive the corresponding amount. The writer receives premium and owes performance if assigned. Strike K is the contractual reference price. A short call can require delivering an asset far above the strike in market value. A short put can require buying an asset whose market value has collapsed.

**Exercise obligations**  One physically settled call covering 100 shares at strike 50 gives the holder the right to buy with 5,000 on exercise. The assigned writer must deliver 100 shares. At spot 54 the intrinsic value is 400 before premium. A cash-settled contract instead uses its specified settlement reference. Do not infer a stock movement from intrinsic value alone.

**Interview follow-up**  Does buying a put require owning the underlying?

The option itself can generally be bought separately. Physical exercise may create a delivery requirement or short position subject to account permissions and broker rules.

### How do you identify and cost one series?

**Syllabus**  Premium · Expiration · Contract multiplier · Underlying instrument

Resolve the underlying, expiry and last trade time, put or call, strike, exercise style, settlement method, currency, deliverable and premium multiplier. Two visually similar expiries may use morning and afternoon settlement. Three contracts quoted $2.40 with multiplier 100 cost $720 in a conventional premium-paid model. The $100 strike implies $30,000 exercise money for three ordinary calls, a different quantity.

**Interview follow-up**  Why inspect adjusted contracts?

Corporate actions can replace a simple share deliverable with stock and cash or another basket. Displayed root and a presumed 100 can misstate exposure.

### Quick revision

Separate right from obligation and premium from the potential exercise cash requirement.

### Solved practice

**Buy four 50-strike puts at 1.25 with multiplier 100. What is the initial premium and the potential gross sale amount on physical exercise?**

Hint — Keep option and underlying flows separate.

**Solution**  Pay $500 premium. Deliver 400 shares for $20,000 on valid full exercise under standard terms, subject to actual delivery ability.

### Further reading

- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)

---

<a id="ch-10-03-02"></a>

## 10.03.02  Exercise and Settlement

Exercise is a holder decision or contract process. Assignment identifies which short position must perform. Expiration can create a new underlying position.

### When does early exercise make economic sense?

**Syllabus**  American options · European options · Bermudan options · Exercise · Assignment · Early exercise

American exercise is permitted during the contractual exercise window before or at expiry. European exercise occurs at expiry. Bermudan exercise is restricted to specified dates. A holder can often sell an option instead of exercising and retain remaining time value. In an ideal positive-rate model without dividends, early exercise of an ordinary American call on non-dividend stock is generally suboptimal. A dividend, financing constraint or deep-in-the-money put can change the result.

**Interview follow-up**  How do you assess a call before an ex-dividend date?

Compare the benefit of stock ownership for the dividend against lost optionality and early funding of strike. Check actual exercise and entitlement deadlines. A dividend alone does not settle the decision.

### Why can expiry leave unexpected exposure?

**Syllabus**  Automatic exercise · Cash settlement · Physical settlement · Expiration processing · Pin risk

Exercise-by-exception and contrary instructions follow applicable clearing and broker rules. Confirm cutoff, eligibility, exceptions and the official settlement value. Cash-settled contracts transfer the computed amount. Physically settled calls or puts create cash and underlying movements. Assignment of a short leg need not coincide with exercise of its protective long leg.

Pin risk arises when the underlying is near strike and a writer cannot know final assignment with certainty at the hedge decision. Late information or after-hours moves can affect exercise instructions. Reconcile notices, underlying positions, cash and restricted accounts before treating the position as closed.

**Interview follow-up**  What if one leg expires unexercised?

The remaining assignment can leave an unhedged underlying position. Bound possible exposure before cutoff and confirm actual statements afterward.

### Quick revision

Check exercise style, official fixing, instruction window and final assignment separately.

### Solved practice

**Short five physically settled 100 calls, multiplier 100. Three are assigned. What is the movement?**

Hint — Count assigned contracts only.

**Solution**  Deliver 300 shares and receive $30,000 before fees. Without existing inventory the account may face a 300-share short exposure under applicable arrangements.

### Further reading

- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)

---

<a id="ch-10-03-03"></a>

## 10.03.03  Moneyness and Value

An option can be in the money and still show a loss to its buyer. Moneyness ignores the original premium.

### How do intrinsic value and time value differ?

**Syllabus**  In the money · At the money · Out of the money · Intrinsic value · Extrinsic value · Time value

At spot S, immediate-exercise intrinsic is max(S−K,0) for a call and max(K−S,0) for a put. In the money means positive intrinsic, out of the money zero with strike on the unfavorable side, and at the money means near the chosen spot or forward reference. Extrinsic value is quoted premium less this intrinsic measure. Time, volatility, financing, dividends and exercise restrictions affect it.

At S=103 a 100 call quoted 5 has intrinsic 3 and extrinsic 2. For European options on assets with distributions or meaningful financing, price can be below immediate-exercise intrinsic because immediate exercise is unavailable. Use discounted bounds.

**Interview follow-up**  Is time value the same as time remaining?

No. It is a price component. Equal time can support different extrinsic values because volatility, moneyness and carry differ.

### What do maximum profit, maximum loss and break-even assume?

**Syllabus**  Break-even price · Maximum profit · Maximum loss

For a premium-paid long call at premium c, expiry break-even is K+c, maximum loss c and upside unbounded in the usual nonnegative stock model. A long put at p breaks even at K−p and can gain at most K−p if stock reaches zero. Both exclude fees and financing. A writer reverses these results. Before expiry market value can move above purchase price without reaching the expiry break-even spot.

**Interview follow-up**  Can a call be worth exercising when the trade loses?

Yes. If K=100, c=5 and final spot is 103, exercise recovers 3 and the trade loses 2. Abandonment would lose all 5.

### Quick revision

Distinguish exercise value today, fair premium today and profit at expiry.

### Solved practice

**A 90 put costs 6. At expiry the stock is 87. Assess moneyness and return per unit.**

Hint — Compute intrinsic before subtracting the premium.

**Solution**  In the money by 3, net P&L −3 and premium return −50%. Expiry break-even is 84.

### Further reading

- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)

---

<a id="ch-10-03-04"></a>

## 10.03.04  Option Payoffs

Build each expiry diagram from the same four ingredients. Use the signed position, intrinsic payoff, initial premium and multiplier.

Use **Calculators → Options payoff** in TradePrep to compare strategies at expiry.

### How do the four outright positions compare?

**Syllabus**  Long call · Short call · Long put · Short put · Profit and loss tables

Assume strike 100, call premium 6, put premium 4 and ignore fees. Long call profit is max(S−100,0)−6 and long put profit is max(100−S,0)−4. Short positions reverse these signs under identical entry terms.

| Final spot | Long call | Short call | Long put | Short put |
|---|---|---|---|---|
| 80 | −6 | 6 | 16 | −16 |
| 95 | −6 | 6 | 1 | −1 |
| 100 | −6 | 6 | −4 | 4 |
| 105 | −1 | 1 | −4 | 4 |
| 120 | 14 | −14 | −4 | 4 |

**Payoff versus profit**  At expiry with spot 94, strike 100 and a put premium of 4, the long put pays 6 and earns 2 per unit before costs. The short put earns −2. A long call at strike 100 expires worthless, losing its own premium. Use the actual contract multiplier only after computing per-unit outcomes.

**Interview follow-up**  How do you verify the table?

Every matched buyer and seller pair sums to zero before charges. The put slope below 100 is −1 for the buyer and the call slope above 100 is +1.

### Why does an expiry line differ from today’s mark?

**Syllabus**  Payoff diagrams · Expiry P&L · Pre-expiry valuation · Assignment risk

Plot terminal spot on the horizontal axis and profit per unit vertically. A long call stays flat at minus premium until strike and rises one-for-one beyond it. A long put falls one-for-one until strike and then stays flat. Multiply every value by signed quantity and contract scale. Before expiry use a tradable premium or consistent model mark. Time, volatility, rates and dividends matter. Short positions also face margin and assignment before the line’s horizon.

**Interview follow-up**  Can a winning expiry projection remove current liquidity risk?

No. Current variation in option value or margin can force funding even if a terminal scenario is favorable.

### Quick revision

Build a payoff from signed legs and subtract net cost exactly once. Check slopes and endpoints.

### Solved practice

**Buy two calls and sell one put at the table’s prices. Multiplier 100. Compute P&L at 80 and 120.**

Hint — Combine signed per-unit profits before scaling.

**Solution**  At 80, two times −6 plus −16 gives −28, or −$2,800. At 120, two times 14 plus 4 gives 32, or +$3,200.

### Further reading

- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Strategy guide](https://www.optionseducation.org/strategies/all-strategies/short-condor)

---

<a id="ch-10-03-05"></a>

## 10.03.05  Pricing Fundamentals

Put-call parity is a useful consistency check because two portfolios with the same terminal cash flows must agree under the same financing assumptions.

### Which inputs move a vanilla premium?

**Syllabus**  Underlying price · Strike price · Time to expiration · Risk-free interest rate · Volatility · Dividends

Holding others fixed, higher underlying price favors calls and hurts puts. Higher strike generally reverses that. More volatility expands both tails and generally raises plain European call and put values. More time often increases optionality but dividends, carry and exercise style matter. In the standard continuous-yield model higher interest rates generally support calls and reduce puts, while higher dividend yield reduces calls and supports puts.

**Interview follow-up**  What is wrong with holding the forward fixed while describing a spot shock?

Spot and carry determine the model forward. A forward-based risk measure answers a different question unless the changed assumptions are stated.

### How do you derive parity with a replicating portfolio?

**Syllabus**  Put-call parity · No-arbitrage relationships · Replicating portfolio intuition

At expiry long call plus cash K produces max(Sₜ,K). Long put plus one underlying unit produces the same. With European matched terms, continuous rates r and dividend yield q, C−P=S exp(−qT)−K exp(−rT). For no dividends, S=100, present value of K=96 and call 9, the put is 5. Replace stock with the appropriate prepaid forward when income is material.

**Parity as a data check**  With no dividends, spot 100 and present value of strike 97, European call minus put must equal 3 in the frictionless model. Call 8 and put 5 pass. Put 6 creates a one-unit discrepancy. Check quote sides, exercise style, timestamp, discounting and borrow before claiming a realizable arbitrage.

**Interview follow-up**  What explains an apparent parity violation?

Check simultaneous executable bid and ask, borrowing, funding, discrete dividends, expiry, exercise style and adjusted deliverable before inferring a tradable inconsistency.

### Quick revision

Replicate both terminal states. State exercise style, financing and dividend conventions before using parity.

### Solved practice

**Spot 105, discounted strike 100 and put 8, no dividends. Compute the European call and a lower bound.**

Hint — Rearrange call minus put.

**Solution**  Call is 13. Its discounted lower bound is max(105−100,0)=5. A stale $4 call quote merits investigation.

### Further reading

- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)

---

<a id="ch-10-03-06"></a>

## 10.03.06  Pricing Models

Pricing models translate a payoff and a set of assumptions into a present value. The model output is conditional on those assumptions.

### How does a one-step tree price a call?

**Syllabus**  Binomial model · Single-step and multi-step trees · Risk-neutral probabilities

A stock at 100 rises to 120 or falls to 90. Strike 100 gives payoffs 20 and zero. With risk-free gross growth 1.05 and no dividends, the pricing probability is (1.05−0.90)/(1.20−0.90)=0.5. Price = (0.5×20)/1.05 = 9.5238. A hedge holding 20/(120−90)=2/3 share and borrowing 60/1.05 replicates the two payoffs. That probability is for pricing, not a statistical forecast.

**Interview follow-up**  How do multiple steps support American exercise?

At each eligible node compare discounted continuation with immediate exercise. Keep the larger value. Test convergence as steps increase, especially near exercise boundaries.

### What does Black–Scholes–Merton assume?

**Syllabus**  Black-Scholes model · Black-Scholes-Merton model · Model assumptions · Model limitations · European versus American pricing

For a European call with continuous dividend yield q, C=S exp(−qT)N(d₁)−K exp(−rT)N(d₂), where d₁=[ln(S/K)+(r−q+σ²/2)T]/(σ√T) and d₂=d₁−σ√T. N is the standard normal cumulative distribution. The familiar no-dividend Black–Scholes expression sets q=0. Use decimal annual rates, volatility and time in years.

Ideal assumptions include continuous lognormal price dynamics, constant inputs and frictionless rebalancing. Jumps, discrete dividends, skew, funding differences and early exercise can require richer methods.

**Interview follow-up**  Why can a single fitted volatility fail across strikes?

Market prices imply a surface. A single constant diffusion volatility cannot generally match tail prices and near-money prices simultaneously.

### When might you choose simulation over a tree?

**Syllabus**  Numerical pricing overview · Monte Carlo simulation fundamentals

Monte Carlo samples risk-neutral paths, applies the payoff to each and discounts the average. It can handle many risk factors or path observations. Sampling error typically falls as one over the square root of path count. Straightforward forward simulation alone does not solve optimal American exercise. A tree or another continuation-value method can be preferable there.

**Interview follow-up**  How would you validate a numerical engine?

Compare simple European cases with an analytic formula, verify parity and bounds, refine grids or path counts and report confidence intervals and sensitivity to inputs.

### Quick revision

Use replication to explain the pricing measure. Select a method that supports the payoff’s exercise and path rules.

### Solved practice

**With the same tree but a 110 strike, calculate the call. How would you halve Monte Carlo standard error?**

Hint — Recompute terminal cash flows and use square-root scaling.

**Solution**  Payoffs 10 and zero give 5/1.05 = 4.7619. Approximately four times as many independent paths halve standard error at unchanged variance.

### Further reading

- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OpenStax — Time value of money](https://openstax.org/books/principles-finance/pages/7-2-time-value-of-money-tvm-basics)

---

<a id="ch-10-03-07"></a>

## 10.03.07  Volatility

Realized and implied volatility measure different things. Compare horizon, sampling, market conditions and annualization before drawing a conclusion.

### How do you estimate historical volatility?

**Syllabus**  Historical volatility · Realized volatility · Implied volatility · Annualization

Compute consistently adjusted log returns ln(Pₜ/Pₜ₋₁). A common historical estimate is their sample standard deviation multiplied by √252 for daily observations under a 252-trading-day assumption. A 1.2% daily deviation becomes about 19.05% annually. Realized variance can also refer to a sum of intraday squared returns over an actual interval. Microstructure noise, overnight jumps and missing prints affect the estimate. The square-root rule assumes appropriate variance scaling.

**Interview follow-up**  Can a continuously traded asset use the same convention?

Only with an explicit reason. A 365-day sampling calendar changes annualization. Align observation and option time bases before comparison.

### How do you construct implied volatility and a surface?

**Syllabus**  Volatility smile · Volatility skew · Volatility surface · Volatility term structure · Implied volatility calculation

Find σ such that modeled price equals the observed premium using a bracketed solver. Check price bounds first and verify the repriced residual. Low vega makes inferred volatility unstable. A smile has higher implied levels toward both wings. Skew describes asymmetry across moneyness. Term structure compares expiry horizons. Together they form a surface, often indexed by forward moneyness or delta. Check for stale crossings, inconsistent calendars and implausible strikes.

**Interview follow-up**  Why quote an implied volatility range?

Bid and ask imply different volatilities. A wide premium spread or low vega creates a wide range, making a single midpoint misleading.

### Why can a call lose after favorable earnings?

**Syllabus**  Impact of earnings and market events · Volatility crush

Before a scheduled event the option price can include substantial jump uncertainty. Once the event passes, implied volatility may fall sharply. A +$1 spot move at delta 0.50 contributes about $0.50. A 10-point volatility decline at vega $0.08 per point contributes −$0.80. Approximate change is −$0.30 before gamma, time decay and interactions.

**Interview follow-up**  When is that approximation unreliable?

A large jump changes delta, vega and the whole surface. Reprice with actual post-event inputs and compare executable quotes.

### Quick revision

Volatility is a rate with a time basis. Distinguish historical variation, implied model input and event risk.

### Solved practice

**A price is below the European model’s discounted intrinsic lower bound. What implied volatility should the screen show?**

Hint — A numerical solver cannot repair inconsistent inputs.

**Solution**  Show unavailable with a diagnostic. Check synchronized spot, carry, exercise style, units and quote quality. Returning zero can turn a bad input into a false signal.

### Further reading

- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)
- [OIC / Greeks](https://www.optionseducation.org/advancedconcepts/understanding-options-greeks)

---

<a id="ch-10-03-08"></a>

## 10.03.08  Option Greeks

A Greek is a local derivative with a unit. A reported vega of 20 can differ by a factor of 100 solely because one system means a whole volatility unit.

### How do the first sensitivities fit together?

**Syllabus**  Delta · Gamma · Theta · Vega · Rho · Greek signs · Greek units

| Measure | Local change | Typical long vanilla sign under standard assumptions |
|---|---|---|
| Delta | Price per unit of spot | Call positive, put negative |
| Gamma | Delta per unit of spot | Positive for either |
| Theta | Price change as time passes | Often negative, with exceptions |
| Vega | Price per specified volatility change | Positive |
| Rho | Price per specified rate change | European call positive, put negative |

Check whether theta is per calendar day, business day or year and whether vega and rho are per 1.00 or 0.01. Shorts reverse position signs. For small moves use ΔV ≈ delta × ΔS + 0.5 × gamma × ΔS² + vega × Δσ + theta × elapsed days + rho × Δr with compatible scales.

**Interview follow-up**  Why is gamma multiplied by one half in price P&L?

It is the second-order Taylor coefficient. Delta itself changes by roughly gamma times the spot move.

### How do you hedge a portfolio and explain the residual?

**Syllabus**  Portfolio Greeks · Delta hedging · Gamma risk · Time decay · Volatility sensitivity · Higher-order Greeks overview

Ten long calls with multiplier 100 and delta 0.55 give +550 equivalent shares. A short 550-share hedge neutralizes initial spot sensitivity. With gamma 0.03, a $2 rise adds roughly 60 equivalent shares. The original hedge is now short of neutrality. Gamma contributes about $60 before theta, volatility, financing and hedge costs. Aggregate only after converting units and separating unrelated underlyings, expiries and currencies.

Vanna describes sensitivity of delta to volatility. Volga describes sensitivity of vega to volatility. These and changing skew help explain why short-horizon estimates leave residuals after a large move.

**Interview follow-up**  Should you rebalance continuously?

Real hedges trade off transaction costs, jump risk, funding and limits against delta drift. Define triggers and test discrete scenarios.

### Quick revision

Multiply per-unit Greeks by signed contracts and multiplier exactly once. State the shock unit and time basis.

### Solved practice

**Vega 0.12 per volatility point, theta −0.04 per day, five long contracts of 100. Volatility rises three points over two days. Estimate the effect at unchanged spot.**

Hint — Work per unit first.

**Solution**  0.36 − 0.08 = 0.28 per unit. Multiply by 500 for +$140 before interaction effects.

### Further reading

- [OIC / Greeks](https://www.optionseducation.org/advancedconcepts/understanding-options-greeks)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)

---

<a id="ch-10-03-09"></a>

## 10.03.09  Options Strategies

Write every strategy as a signed list of legs. Compute net premium, slopes between strikes and terminal extremes before attaching a strategy name.

Use **Calculators → Options payoff** in TradePrep to compare strategies at expiry.

### How do covered positions change stock exposure?

**Syllabus**  Covered call · Protective put · Cash-secured put

A covered call owns stock and writes a call. Premium cushions a small decline and upside is capped beyond strike, but substantial downside remains. A protective put pays premium to establish an expiry floor while retaining upside. A cash-secured put sets aside strike funding for possible assignment. Its maximum gain is premium and its worst stock-to-zero loss is strike less premium. Cash security addresses funding, not economic loss.

**Interview follow-up**  How does a collar differ?

Buy a protective put and sell a higher-strike call against stock. The written call can finance part of protection while capping upside. Include the actual net premium.

### What bounds a vertical spread?

**Syllabus**  Bull call spread · Bear put spread · Bull put spread · Bear call spread

A bull call buys the lower call and sells the higher. A bear put buys the higher put and sells the lower. For standard debit versions maximum loss is net debit and maximum profit is strike width minus debit. A bull put sells the higher put and buys the lower. A bear call sells the lower call and buys the higher. For credit versions maximum gain is credit and maximum loss width minus credit, assuming matched expiry, ratio and deliverable.

**Interview follow-up**  Give the 100/110 bull call example.

Pay 7 and receive 3. Debit 4. Below 100 lose 4, between strikes earn S−104 and at or above 110 gain 6 per unit. Break-even is 104.

### How do volatility and range structures differ?

**Syllabus**  Straddle · Strangle · Butterfly · Iron butterfly · Condor · Iron condor

A long straddle buys a call and put at the same strike. A long strangle uses a lower put and higher call, often costing less but needing a larger move. A long symmetric call butterfly buys one low and one high call and sells two middle calls. A long call condor uses four strikes in a +1, −1, −1, +1 pattern, replacing the single peak with a plateau.

A short iron butterfly sells a central straddle and buys protective wings. A short iron condor sells an inner strangle and buys further wings. For equal wings, credit is maximum gain, wing width minus credit maximum loss. Assignment, slippage and broken ratios can disrupt the textbook result.

**Interview follow-up**  Where are break-evens on a 100 straddle costing 9?

At 91 and 109 on expiry, ignoring costs. Before expiry the volatility surface and remaining time affect value.

### Why can’t a calendar be valued by one expiry payoff?

**Syllabus**  Calendar spread · Diagonal spread · Collar · Synthetic positions · Risk and payoff comparison

A conventional long calendar sells a near option and buys a later one at the same strike. A diagonal changes both strike and maturity. When the first expires the later option retains time value. Reprice it under explicit volatility and time assumptions. A stock collar has an explicit floor and cap at common expiration. A synthetic long forward combines a long call and short put at equal strike and expiry. Compare financing, dividends, assignment and margin with stock ownership.

**Interview follow-up**  How do you verify strategy risk computationally?

Evaluate signed payoffs at zero, every strike, intervals and the high-price slope. For mixed expiries simulate each exercise date and remaining-leg value. Check the result against net cash and assignment scenarios.

### Quick revision

Identify leg signs, ratios, strike order, expiry, deliverable and credit or debit before naming maximum loss.

### Solved practice

**Short an iron condor with strikes 90, 95, 105, 110 for a 1.80 credit. Find the profit zone and worst loss.**

Hint — The short strikes are the inner pair.

**Solution**  Full credit between 95 and 105. Break-evens 93.20 and 106.80. Maximum loss 5 − 1.80 = 3.20 per unit outside the wings under matched settlement.

### Further reading

- [OIC / Strategy guide](https://www.optionseducation.org/strategies/all-strategies/short-condor)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)

---

<a id="ch-10-03-10"></a>

## 10.03.10  Options Trading Infrastructure

A strategy order needs two coordinate systems. A package has a price and size, while each leg has an independent identity, ratio and deliverable.

### How do you resolve the right option chain?

**Syllabus**  Option chain · Expiry series · Strike selection · Option symbols · Contract specifications

Filter the chain by underlying, exchange, call or put, exercise style and exact expiry series. Use strike in canonical decimal units and the provider’s symbol conventions. Confirm settlement time and multiplier, then resolve an authoritative series ID. A missing strike can reflect listing policy, stale definition data, a filter or restricted access. The nearest available strike is a different contract.

**Interview follow-up**  Why can two visually identical contracts coexist?

An adjusted deliverable, different settlement method or distinct expiry time can produce different economics despite the same abbreviated label.

### How do you manage a complex order?

**Syllabus**  Multi-leg orders · Complex order books · Leg ratios · Net debit and net credit · Legging risk · Options FIX messages · Option margin concepts · Corporate action adjustments

A multi-leg order has signed ratios and an agreed net price convention. A one-by-two spread trading three packages requires three of one leg and six of the other. A net debit pays cash and a net credit receives it. A complex book can enforce package conditions. Separately routed legs expose the desk to price moves and incomplete ratios. Confirm whether broker reports represent packages, individual legs or both.

For FIX inspect the profile for AB, NoLegs 555, leg identifiers, ratios and side, and report type 442. A margin system may grant offsets only when it recognizes an eligible spread in the correct account. Corporate actions can change deliverables and invalidate assumed offsets.

**Interview follow-up**  How can double counting occur?

Adding strategy-level totals to the leg reports can post the same economics twice. Choose a booking grain and maintain references between representations.

### Quick revision

Validate package terms and each underlying series. A completed package requires the correct signed leg ratios.

### Solved practice

**Two 1:2 packages are reported, with two long first legs and three short second legs. What should be escalated?**

Hint — Compare expected signed quantities at the same watermark.

**Solution**  Expected +2 and −4. One short is missing from the observed reports. Check delayed or aggregate reports, actual venue fills and leg risk before authorizing any repair order.

### Further reading

- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-10-03-11"></a>

## 10.03.11  Production Scenarios

A desk reports negative gamma on a long vanilla call and an expired series still accepting orders. Diagnose the definition, feed, valuation and lifecycle independently.

### Where do series-selection errors originate?

**Syllabus**  Incorrect strike price · Wrong expiration · Incorrect contract multiplier · Incorrect put or call mapping · Missing option chain

Compare raw and canonical strike including scale, exact expiration timestamp, contract multiplier, call/put enum, symbol mapping and adjustment notice. A wrong flag can flip delta sign, while an incorrect multiplier scales all money values. For missing chain rows compare instrument-definition completeness, subscription permissions and filters. Preserve the original contracts while repairing the master.

**Interview follow-up**  Why test a known unadjusted series?

If both fail, suspect a shared mapping or model release. If only the adjusted series fails, inspect deliverables and effective dates.

### What does a valuation or expiry incident require?

**Syllabus**  Incorrect implied volatility · Greeks mismatch · Partial multi-leg execution · Expired option still tradable · Incorrect exercise processing

Reproduce implied volatility from synchronized inputs and model assumptions. Compare sign, contract count, annualization, day count, dividend and rate curves and per-unit versus portfolio Greeks. Negative position gamma may reflect a short position or netted spread. A plain long standard vanilla model should have nonnegative gamma under normal parameters.

For a leg break compare package and leg reports and unsettled exposures. For expired trading check venue phase and last trading instant, which may precede exercise cutoff. For unexpected assignment reconcile holder instructions, clearing notices, stock deliveries and cash. Preserve external outcomes while containing further releases.

**Why implied volatility may be missing**  A European no-dividend call at spot 105 with discounted strike 95 has a theoretical lower bound of 10. A premium of 8 cannot be fitted by changing volatility in this model. Check units, timestamps and dividend assumptions. Reject an unbracketed solve and display the input error instead of storing zero volatility.

**Interview follow-up**  What would a prevention test cover?

Use a near-expiry contract across a clock change, an adjusted series, an incomplete chain, a corrected multi-leg report and a below-bound premium. Require explicit diagnostics and no fabricated prices.

### Quick revision

Localize instrument, valuation and lifecycle faults separately. Reconcile economic effects even after trading has ended.

### Solved practice

**Vendor vega 18, local vega 0.18. Identify a consistent interpretation.**

Hint — Compare the volatility shock sizes.

**Solution**  18 per change of 1.00 equals 0.18 per change of 0.01. Then verify multiplier, signed quantity and currency before closing.

### Further reading

- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)
- [OIC / Greeks](https://www.optionseducation.org/advancedconcepts/understanding-options-greeks)

---

<a id="ch-10-03-12"></a>

## 10.03.12  Practical Projects

Combine two different tools. The expiry diagram evaluates intrinsic payoffs. A European pricing model estimates the remaining option value before expiry.

Use **Calculators → Options payoff** in TradePrep to compare strategies at expiry.

### How do you test the payoff and volatility calculators?

**Syllabus**  Options payoff calculator · Interactive payoff diagrams · Black-Scholes calculator · Implied volatility calculator

In the reader choose a strategy and vary strike, premium and terminal spot. Check zero, both sides of each strike and the high-spot slope. The Python exercise prices a no-dividend European call, recovers volatility by bisection and tests the residual. Volatility is annualized and expressed as a decimal. It deliberately rejects prices at or outside its finite solution bracket.

~~~python
"""European call, continuous rate, no dividends, per-share prices."""
from math import erf, exp, log, sqrt
def N(x):
    return .5*(1+erf(x/sqrt(2)))
def call(s, v=.2, t=1, r=.05, k=100):
    if min(s,v,t,k) <= 0:
        raise ValueError('use positive inputs and unexpired option')
    a = v*sqrt(t)
    d = (log(s/k)+(r+.5*v*v)*t)/a
    return s*N(d)-k*exp(-r*t)*N(d-a)
def iv(p):
    a, b = .00001, 5
    if not call(100,a) < p < call(100,b):
        raise ValueError('price outside finite volatility bracket')
    for _ in range(70):
        m = (a+b)/2
        if call(100,m) < p:
            a = m
        else:
            b = m
    return (a+b)/2
def delta(s,h=.01):
    return (call(s+h)-call(s-h))/(2*h)

p = call(100)
assert abs(iv(p)-.2) < 1e-8 and abs(p-10.4506) < .0001
gamma = (call(100.01)-2*p+call(99.99))/.01**2
print('Call, IV, delta, gamma',p,iv(p),delta(100),gamma)
print('Vega per point, theta per day, rho per point',
      (call(100,.201)-call(100,.199))*5, call(100,t=364/365)-p,
      (call(100,r=.051)-call(100,r=.049))*5)
shares = -100*delta(100)
for old,new in [(100,102),(102,101)]:
    pnl = 100*(call(new)-call(old)) + shares*(new-old)
    print('Spot, hedged change, new shares',new,pnl,-100*delta(new))
    shares = -100*delta(new)
for s in [95,100,104,110,120]:
    outright = max(s-100,0)-7
    print(s, 'call', outright, 'spread', outright-max(s-110,0)+3)
for first, second in [(3,-3),(3,-2)]:
    print('Complete verticals', min(first,-second), 'unpaired',first+second)
~~~

**Independent tests for sensitivities**  Estimate delta as [V(S+h) − V(S−h)]/(2h). Compare with the analytic result, then halve h and inspect convergence. Very small steps lose precision by subtracting nearly equal values. Near expiry at the strike, curvature is high. Use multiple bumps and specify whether theta is per day and vega per percentage point.

**Interview follow-up**  Why does the implied-volatility function check the input price?

A missing price, invalid bound or inconsistent market snapshot can leave no finite solution. A failure should expose the reason instead of silently returning a plausible volatility.

### What should an integrated strategy test demonstrate?

**Syllabus**  Greeks calculator · Strategy comparison tool · Delta hedging simulation · Multi-leg order simulator

Compare a single call with a debit spread at the same terminal spots. Verify net delta and gamma by finite differences, shift spot, revalue the hedge and compute residual exposure before rebalancing. For two-leg fills compare signed actual quantities against package ratios. Record average debit and flag an unmatched leg. A matched expiry graph cannot reveal the interim exposure produced by asynchronous execution.

**Interview follow-up**  What should the standard model fixture return?

At spot and strike 100, one year, 5% continuous rate and 20% volatility, the no-dividend call is approximately 10.4506. Delta is about 0.6368 per unit. The solver should recover 0.20.

### Quick revision

Validate endpoints, parity, Greek units and price-to-volatility round trips before trusting a chart.

### Solved practice

**Buy a 100 call for 7 and sell a 110 call for 3. Compare the outright and spread at spot 95 and 120.**

Hint — Subtract each net premium once.

**Solution**  At 95 the call loses 7 and the spread loses 4. At 120 the call gains 13 and the spread gains 6. Lower premium was exchanged for capped upside.

### Further reading

- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)
- [OIC / Greeks](https://www.optionseducation.org/advancedconcepts/understanding-options-greeks)
- [OIC / Strategy guide](https://www.optionseducation.org/strategies/all-strategies/short-condor)

---

<a id="ch-10-04-01"></a>

## 10.04.01  Digital Asset Fundamentals

Start with the asset’s rights, issuance rules and unit of account. A tradable ticker alone says little about redemption value or supply.

### What distinguishes a native coin from a token?

**Syllabus**  Cryptocurrency · Digital assets · Bitcoin · Ethereum · Coins · Tokens · Stablecoins

Digital assets include transferable ledger units and tokenized claims with very different legal and economic rights. A cryptocurrency can be a network’s native asset. Bitcoin’s native unit is BTC. Ethereum uses ETH for economic transfers and network fees. A token commonly uses a contract on a host chain, with its own transfer and issuance rules. Assets sharing a symbol across networks may represent distinct contracts or bridged claims.

**Interview follow-up**  What identifier belongs in an instrument master?

Use chain or network, native asset or contract identity, decimals, listing and any issuer or bridge provenance. Never merge balances by ticker alone.

### Why can a stablecoin deviate from its target?

**Syllabus**  Fiat-backed stablecoins · Crypto-backed stablecoins · Algorithmic stablecoin risks · Token standards · Token issuance · Supply and market capitalization

Fiat-backed designs rely on reserves, operational access and redemption rights. Crypto-backed structures can rely on collateral buffers, oracle valuations and liquidation. Algorithmic designs may depend on incentives and related token demand that weaken together during stress. Determine who can redeem, at what cost and when. A market price near one dollar is evidence of current trading conditions, not a guarantee.

Token standards define interfaces, not creditworthiness. Verify supply changes from minting, burning and vesting and distinguish circulating from maximum supply. With 20m circulating at $2, market capitalization is $40m. A 100m eventual supply at unchanged price implies $200m fully diluted value. Neither figure measures immediately realizable proceeds.

**Interview follow-up**  What if an integration hardcodes 18 decimals?

An asset using six decimals would be understated by a factor of one trillion. Read trusted metadata and test an exact small-unit round trip.

### Quick revision

Identify network, rights, backing and quantity scale before calculating supply or exposure.

### Solved practice

**A reserve report lists $98m assets against 100m redeemable units. The market shows $1. What can you establish?**

Hint — Distinguish book backing and executable market price.

**Solution**  Stated backing is $0.98 per unit before liquidation costs and other claims. Verify report scope, date, eligibility and redemption conditions. The market quote alone cannot resolve the difference.

### Further reading

- [BIS / Stablecoins](https://www.bis.org/publications/project-pyxtrial-monitoring-backing-stablecoins.pdf)
- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)
- [Bitcoin / Confirmations](https://developer.bitcoin.org/devguide/block_chain.html)

---

<a id="ch-10-04-02"></a>

## 10.04.02  Blockchain Fundamentals

A transaction can be broadcast, included and later reorganized. A custodian must define which point permits a customer credit.

### How do a transaction, block, node and validator relate?

**Syllabus**  Distributed ledgers · Blocks · Transactions · Validators · Nodes · Consensus · Proof of Work

A distributed ledger replicates state across nodes. A user authorizes a transaction under network rules. Nodes independently validate it. A block groups accepted operations and references prior history. Consensus resolves which valid history is canonical. In proof of work, miners compete to produce eligible blocks by expending computation. In proof of stake, assigned validators propose and attest under protocol incentives and penalties. A full node need not propose blocks.

**Who decides what is accepted?**  A full node independently checks candidate history against protocol rules. In a proof-of-work design miners propose blocks through the network’s work process. A proof-of-stake network selects validators under its stake and consensus rules. The venue sets a separate credit policy. A successful submission, inclusion in a block and irrevocable account credit are distinct milestones.

**Interview follow-up**  Does seeing a transaction in one node’s pending pool prove payment?

No. Local acceptance is different from canonical inclusion. It can remain pending, be replaced under network rules or never be included.

### Why do confirmation and finality policies differ?

**Syllabus**  Proof of Stake · Mining · Staking · Block confirmations · Transaction finality · Network congestion · Forks · Chain reorganizations

Mining and staking secure different consensus designs. Some networks offer increasing probabilistic confidence with block depth. Others expose protocol finality checkpoints under stated assumptions. A temporary fork can replace recent history in a reorganization. Network congestion can extend pending times or change the fee needed for timely inclusion. Track chain ID, transaction identifier, block identity, height, success and canonical status. Block depth alone may not prove successful token transfer.

**A deposit can change status**  A user sees a transfer in a block while the venue credits only after its chain-specific finality policy. Keep observed, pending and spendable amounts separate. If a chain reorganization removes the observation, preserve the original event and attach its reversal. Recheck the canonical history before any credit becomes usable.

**Interview follow-up**  How do you handle a credited event removed by a reorganization?

Preserve the original credit trail, flag the exposure, restrict further use under policy and process an approved reversal or replacement after independent verification. Do not delete the historical record.

### Quick revision

Separate observed, included, successful, sufficiently confirmed and credited states.

### Solved practice

**An event is included at height 500. Tip is 505. Count confirmations if inclusion counts as one. What else matters?**

Hint — Include both endpoints.

**Solution**  Six. Verify canonical block identity, success, asset, destination and required finality. The same height can later refer to a different block.

### Further reading

- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)
- [Bitcoin / Confirmations](https://developer.bitcoin.org/devguide/block_chain.html)

---

<a id="ch-10-04-03"></a>

## 10.04.03  Wallets and Custody

A wallet manages the ability to authorize transfers. The economic asset is represented by ledger state and, in custody arrangements, an associated client claim.

### How do control and connectivity differ?

**Syllabus**  Public and private key concepts · Wallet addresses · Hot wallets · Cold wallets · Custodial wallets · Noncustodial wallets

A private key authorizes signatures and must remain protected. Public information supports verification. Addresses identify destinations under network-specific formats and can also represent contracts. A hot signing environment is online for operational speed. A cold environment limits online exposure, typically adding delay. Custodial services control authorization on clients’ behalf. Noncustodial users bear responsibility for secure recovery and authorization. Connectivity and custody model are independent dimensions.

**Interview follow-up**  Does knowing a deposit address prove who beneficially owns the funds?

No. A shared deposit address or omnibus wallet may serve several clients. Reconcile the custodian’s internal records and assignment evidence.

### What institutional controls would you expect?

**Syllabus**  Institutional custody · Multisignature wallets · Secure key management principles · Custody controls · Asset segregation

Separate request, independent approval, signing and reconciliation roles. Protect signing material with approved managed hardware or custody services, control backup access and test authorized recovery. Multisignature policies can require multiple independent approvals at the protocol level. Distinguish this from an internal approval workflow or a threshold signing service. Use destination controls, value limits, restricted privileges and auditable changes.

Segregate customer and house records, reconcile assets against liabilities and verify the legal arrangement. Separate addresses alone cannot establish protection in insolvency.

**Control the withdrawal lifecycle**  Reserve the requested amount and fee allowance, check network and address policy and collect independent approvals under the custody procedure. Record broadcast identity and final status. If a submit call times out, reconcile the existing withdrawal with the custodian before a retry. Keep signing material entirely outside logs and support tooling.

**Interview follow-up**  Why can a two-of-three setup still have one failure domain?

If one administrator controls every approval or backup path, nominal separation is weak. Assess independence of people, systems and recovery governance.

### Quick revision

Separate signing authority, beneficial ownership, asset segregation and access to recovery.

### Solved practice

**An operator asks for a seed phrase to investigate a missing credit. What evidence is appropriate?**

Hint — A reconciliation investigation does not require signing authority.

**Solution**  Use a redacted transaction reference, chain, expected asset, destination assignment, event index and processing status through approved channels. Never collect private keys or recovery phrases.

### Further reading

- [SEC / Custody](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/crypto-asset-custody-basics-retail-investors-investor-bulletin-0)
- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)

---

<a id="ch-10-04-04"></a>

## 10.04.04  Transfers

A transfer crosses two records. The blockchain records network state, while the venue decides whether and where to credit its internal ledger.

### How do you investigate an uncredited deposit?

**Syllabus**  Deposits · Withdrawals · Transaction identifiers · Blockchain explorers · Network selection · Confirmation requirements

Confirm supported network and exact asset contract, amount in base units, destination and any required memo. Check the approved network explorer or authoritative node for transaction ID, successful outcome, block identity, event index and confirmations. One transaction can contain multiple transfers. Record a unique event reference such as chain, transaction and log index for the relevant token protocol. Match it to the assigned account and custody sweep.

**Interview follow-up**  Why can a successful transaction show no eligible deposit?

The transfer can be on a different network, involve another contract or deliver to an unassigned destination. A successful call may not contain the expected asset event.

### How do network costs and approval affect withdrawals?

**Syllabus**  Gas fees · Network fees · Destination tags and memos · Deposit reconciliation · Withdrawal approval workflows · Delayed transfers

Track request, balance hold, policy checks, approvals, authorized signing, broadcast, inclusion and final confirmation. Gas is a resource measure in applicable networks. A fee can depend on gas consumed and effective unit price. For 21,000 units at 20 gwei, cost is 420,000 gwei or 0.00042 ETH. Exchange withdrawal charges can differ from the actual network fee.

Some destinations need a tag or memo to route a shared address. A missing memo can require manual ownership verification. Separate queue delay before broadcast from network congestion after broadcast. Never initiate a second transfer merely because a confirmation screen timed out.

**Interview follow-up**  How can you distinguish delay from duplicate customer credit?

Compare one effective credit per network event with every delivery attempt and account posting. Review reorganization history and previously reversed credits.

### Quick revision

Follow the approved withdrawal or deposit state machine, and reconcile each transfer at event granularity.

### Solved practice

**A transaction includes two valid transfers to one omnibus address. Only one is credited. What design error fits?**

Hint — Inspect the unique key.

**Solution**  Deduplication using transaction ID alone may suppress the second distinct event. Verify both event indexes, token amounts and account assignments before controlled correction.

### Further reading

- [SEC / Custody](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/crypto-asset-custody-basics-retail-investors-investor-bulletin-0)
- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)
- [Bitcoin / Confirmations](https://developer.bitcoin.org/devguide/block_chain.html)

---

<a id="ch-10-04-05"></a>

## 10.04.05  Cryptocurrency Exchanges

A centralized spot trade can complete in an internal ledger without an immediate blockchain transaction. A decentralized swap can settle through a contract instead.

### What changes between centralized and decentralized trading?

**Syllabus**  Centralized exchanges · Decentralized exchanges · Exchange architecture · Trading pairs · Fiat-to-crypto trading · Crypto-to-crypto trading

A centralized exchange generally manages account access, reserves balances, runs a matching system, books fills and handles custody interfaces. A decentralized exchange can use a pool or order mechanism with settlement on a blockchain. Users face transaction inclusion, contract and liquidity risks. A fiat-to-asset pair adds banking and currency settlement dependencies. An asset-to-asset trade changes two digital balances and can incur fees in a third.

**When the ledger changes**  On a custodial spot exchange, a match can move balances on an internal ledger while withdrawals settle separately. A decentralized swap may depend on transaction inclusion and a minimum received amount. Compare quoted output, fees, actual balance deltas and finality. A submitted transaction can still fail to produce the intended swap.

**Interview follow-up**  What if an exchange processes orders while withdrawals are paused?

Trading availability, custody and redemption access are separate services. Assess counterparty and liquidity exposure before assuming internal balances are freely transferable.

### How does a trading API reach the ledger?

**Syllabus**  Order books · Matching engines · Maker and taker fees · Minimum order size · Price precision · Quantity precision · Market data · Exchange APIs

Resolve the pair and base/quote units. Apply minimum base size, minimum quote notional, price increment and quantity step independently. Reserve required funds. The matching engine consumes compatible resting orders under its priority rules. A resting maker and incoming taker can pay different fees. One limit order can first take and then make. Consume public market data separately from authenticated order and fill events.

**Spot order**  API validation → Balance hold → Match → Fee and ledger entries → Private report → Reconciliation

**Interview follow-up**  Why can a displayed price be valid while an order rejects?

Screen precision can differ from the accepted tick. A valid tick can still fail minimum notional, step size, authorization or available balance.

### Quick revision

Separate venue execution, internal settlement and withdrawal availability. Validate both quantity and notional grids.

### Solved practice

**Minimum quote notional 10, size step 0.001 and price 12.50. Is 0.799 permitted?**

Hint — Multiply size by price.

**Solution**  0.799 is on the grid but worth only 9.9875. The smallest size meeting both assumptions is 0.800. Changing a submitted amount needs authority.

### Further reading

- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)
- [Uniswap / Constant product](https://app.uniswap.org/whitepaper.pdf)
- [SEC / Custody](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/crypto-asset-custody-basics-retail-investors-investor-bulletin-0)

---

<a id="ch-10-04-06"></a>

## 10.04.06  Spot Trading

Use a balance equation for each asset. Fees charged in a third currency make a single net cash number incomplete.

### How do reservations change after a partial fill?

**Syllabus**  Spot balances · Available balances · Locked balances · Order reservation · Partial fills

Assume 1,000 USD available and a buy of two units limited at 300 with a 0.1% quote-currency fee. Reserve 600.60 and leave 399.40 available. One unit fills at 290. Debit 290.29, credit one base unit and reserve 300.30 for the remaining order. The USD balance is 709.71, of which 409.41 is available. Price improvement releases 10.01. If canceled, only the remaining hold is released.

**Interview follow-up**  What if you receive the same fill twice?

The second delivery should preserve the same ledger and hold under an atomic duplicate check. Compare effective fills, signed movements and reservations before attempting repair.

### How does fee currency change the resulting inventory?

**Syllabus**  Trading fees · Base and quote currency · Fee currency · Settlement within exchange ledgers · On-chain versus internal transfers

In BASE/QUOTE the price expresses quote units per base. For a one-unit buy at 290, a 0.1% fee in base credits only 0.999 units while debiting 290 quote. A fee paid in a separate discount token needs an independent debit and valuation. An internal transfer changes account ledgers. An external withdrawal additionally requires network delivery, confirmation and custody reconciliation.

**Fee currency changes inventory**  A purchase of 2 units at 100 with a 0.1% fee costs 200.20 if the fee is paid in quote currency. If the fee is deducted in the asset, gross spend is 200 but only 1.998 units arrive. A sell of 2 would then exceed the available balance. Store gross size, fee amount and fee asset separately.

**Interview follow-up**  Can the order be filled with funds still unavailable?

Yes. A withdrawal hold, unresolved transfer or platform restriction can coexist with a fully executed spot trade.

### Quick revision

Reconcile total, locked and available funds in each currency after every economic event.

### Solved practice

**Sell 0.4 base at 500, taker fee 0.2% in quote. Compute changes.**

Hint — Fee is on gross quote consideration.

**Solution**  Base −0.4, gross quote +200, fee −0.40 and net quote +199.60 before other charges.

### Further reading

- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)
- [SEC / Custody](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins/crypto-asset-custody-basics-retail-investors-investor-bulletin-0)

---

<a id="ch-10-04-07"></a>

## 10.04.07  Decentralized Finance

In a simple automated market maker the next execution price depends on the reserves remaining after earlier trades.

### How does constant-product pricing create price impact?

**Syllabus**  Smart contracts · Automated market makers · Liquidity pools · Constant-product pricing · Slippage · Price impact · Liquidity provider fees

A smart contract can manage pooled assets contributed by liquidity providers. In the elementary model x×y=k. With 100 base and 10,000 quote, initial marginal price is 100 quote per base. Paying 1,000 quote changes y to 11,000 and x to 1,000,000/11,000=90.9091. The buyer receives 9.0909 base at average 110 before fees. The final marginal price is 121. Larger trades relative to reserves move prices more.

In a fee model only the fee-adjusted input determines output. If 0.3% is retained, use 997 in the pricing step and track the fee separately. Price impact arises from the trade itself. Additional slippage can occur if reserve state changes before inclusion. A minimum output protects a bound but can cause failure.

**Interview follow-up**  Why can an unchanged formula still deliver less than the quote preview?

Earlier included trades can change reserves. The preview may use a different block, fee tier or path.

### What risk does a liquidity provider take?

**Syllabus**  Impermanent loss · Decentralized exchange settlement · Oracle concepts · Smart contract operational risks

For a fee-free 50/50 constant-product pool kept aligned to the external price, relative value versus simply holding after a price ratio r is 2√r/(1+r)−1. At r=4 this equals −20%. This divergence is often called impermanent loss. Fees, withdrawals and changing exposure affect realized performance.

A decentralized swap’s success depends on contract execution and network finality. An oracle supplies external reference data for dependent contracts. Stale, inconsistent or unavailable references can distort valuations. Monitor data age, fallback behavior, contract version and reconciliation against final event records.

**Interview follow-up**  Does a failed swap always cost nothing?

Some networks still charge execution fees for a failed transaction. Check receipt status and fees separately from the asset movement.

### Quick revision

Compute the reserve path, average execution and final marginal price separately. Compare liquidity returns with a defined hold benchmark.

### Solved practice

**Ignoring fees, the 100 by 10,000 pool receives 10 base units. How much quote leaves?**

Hint — Keep the product at 1,000,000.

**Solution**  New base 110, quote 9,090.9091. Output 909.0909 quote, average 90.9091 per base. The average is below the initial marginal price.

### Further reading

- [Uniswap / Constant product](https://app.uniswap.org/whitepaper.pdf)
- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)
- [BIS / Stablecoins](https://www.bis.org/publications/project-pyxtrial-monitoring-backing-stablecoins.pdf)

---

<a id="ch-10-04-08"></a>

## 10.04.08  Crypto Derivatives

A contract’s payoff currency and margin currency need not coincide. Write the payout in settlement units before evaluating leverage.

### How do dated, perpetual, linear and inverse contracts differ?

**Syllabus**  Dated futures · Perpetual futures · Options · Linear contracts · Inverse contracts

Dated futures have a specified maturity and final settlement. Perpetuals usually use recurring funding instead. Options add strike-dependent rights and obligations. For a simple linear long with base quantity Q, quote P&L = Q × (exit − entry). On 0.5 units from $40,000 to $44,000 this is $2,000. For an inverse USD-face long, base P&L = face × (1/entry − 1/exit). A $20,000 face gives 0.0454545 base, worth $2,000 at exit in this example.

**Inverse settlement changes the unit**  For an illustrative inverse long with USD face 1,000, entry 20,000 and exit 25,000 USD per coin, coin P&L is 1,000 × (1/20,000 − 1/25,000) = 0.01 coin. A linear contract pays signed units × price change in quote currency. Confirm face, multiplier and collateral before comparing leverage.

**Interview follow-up**  Why not compare raw output values?

One is quoted in dollars and one in base units. Translation requires a defined price and time. Inverse exposure in coin terms changes nonlinearly.

### What does collateral choice add to leverage risk?

**Syllabus**  Coin-margined contracts · Stablecoin-margined contracts · Contract multipliers · Leverage · Initial margin · Maintenance margin

Coin-margined positions post digital collateral whose dollar value may fall at the same time as a long loses. Stablecoin collateral still carries valuation, redemption and haircut risk. Identify contract face or base multiplier and number of contracts before computing notional. Initial margin sets admission requirements. Maintenance determines ongoing support under the venue model. Gross $20,000 exposure against $2,000 usable equity gives 10× before offsets.

**Interview follow-up**  Can a trader infer liquidation from 10× alone?

No. Maintenance tiers, funding, index price, fees, collateral shocks, other positions and liquidation rules matter.

### Quick revision

Write quantity, payoff and collateral in their own units. Convert at a declared mark.

### Solved practice

**Long $10,000 inverse face from $50,000 to $40,000. Compute base and exit-dollar loss.**

Hint — Use reciprocal prices.

**Solution**  10,000 × (1/50,000 − 1/40,000) = −0.05 base, worth −$2,000 at exit. Changes in collateral value are additional.

### Further reading

- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)

---

<a id="ch-10-04-09"></a>

## 10.04.09  Perpetual Futures

Perpetual futures seek continuing price exposure without a conventional expiry. Funding helps link trading incentives to a defined index.

### When does funding create a debit?

**Syllabus**  Purpose of perpetual contracts · Absence of conventional expiry · Funding rate · Funding intervals · Funding payments · Premium and discount

A positive premium means the perpetual is above the stated reference. Under a common convention a positive funding rate transfers value from longs to shorts. Use the venue’s effective interval, smoothing, caps, interest component, payment currency and position observation rule. For $60,000 eligible long notional and +0.01% for one interval, debit is $6. A displayed forecast rate need not equal the final charged value.

**A funding ledger**  A long two-unit linear perpetual at a 1,500 mark has 3,000 quote notional. Under an illustrative positive 0.01% interval where longs pay, debit 0.30. The short receives 0.30 in the symmetric example. Use the venue’s eligibility timestamp, averaging rule and caps. A quoted interval rate is not an annual percentage.

**Interview follow-up**  Can you multiply one eight-hour rate by three to predict the day?

Only as an explicit constant-rate and constant-notional scenario. Real intervals, accrual policy, rates and positions can change.

### How do index, mark and last differ?

**Syllabus**  Index price · Mark price · Last traded price · Price divergence · Exchange-specific methodologies

The index aggregates specified spot references with venue-specific outlier handling. The mark is a derived valuation used for functions such as unrealized P&L and liquidation under the venue’s rules. Last is the latest actual trade. A thin market can print far from the index. Compare source timestamps, constituents, premium smoothing, fallback and the stored mark used at the exact decision.

**Interview follow-up**  Why might a positive premium coincide with negative funding?

The rate may reflect a previous or averaged observation window, an interest component or a different reference. Reproduce the venue formula with the effective version.

### Quick revision

State position sign, mark, funding window and currency. Distinguish forecast from final charge.

### Solved practice

**A short of $80,000 faces −0.015% funding for one interval under the usual convention. What happens?**

Hint — Negative funding reverses the payer.

**Solution**  Shorts pay longs. The debit is $12. Confirm the observed position and actual interval before comparing a statement.

### Further reading

- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)

---

<a id="ch-10-04-10"></a>

## 10.04.10  Margin and Liquidation

A liquidation threshold is a venue-specific comparison of account resources and requirements. A simplified calculation helps identify which inputs explain a discrepancy.

### What is shared under cross margin?

**Syllabus**  Cross margin · Isolated margin · Portfolio margin overview · Margin balance · Available margin · Maintenance requirements

Isolated margin assigns a limited support balance to a position under the venue rules. Cross margin draws on eligible equity shared across positions, allowing profitable positions to support losses while exposing a wider balance. Portfolio margin evaluates joint scenarios and eligible offsets. Margin balance may include marked P&L and collateral adjustments. Available margin deducts reservations and initial requirements under the actual model. Maintenance often rises by risk tier.

**Interview follow-up**  Why can two identical positions liquidate at different marks?

Different collateral, existing orders, funding debits, mode, offsets and tiers change equity and maintenance.

### How do you derive a toy liquidation level?

**Syllabus**  Liquidation price · Bankruptcy price · Partial liquidation

One long base unit opens at 100 with $20 isolated cash. Assume zero fees or funding, no extra balances and maintenance 5% of current notional. Equity at mark M is 20 + M − 100. Set equal to 0.05M. Threshold M=80/0.95≈84.21. Simplified zero-equity or bankruptcy level is 80. A liquidation engine can act before bankruptcy and may reduce size in stages.

**Solve and then test the trigger**  For a linear isolated long of 2 at 100 with 20 collateral and 5% maintenance, neglect fees and funding. Solve 20 + 2(P − 100) = 0.05 × 2P to obtain P = 94.7368. At 95 equity 10 exceeds required 9.50. At 94 equity 8 falls below 9.40. A venue may use tiered maintenance, mark pricing, partial liquidation or additional buffers.

**Interview follow-up**  What if $2 funding is deducted?

Cash becomes $18. The threshold rises to 82/0.95≈86.32. The original price is no longer a valid comparison.

### Who absorbs an execution shortfall?

**Syllabus**  Liquidation engines · Insurance funds · Auto-deleveraging · Socialized loss concepts · Exchange-specific liquidation rules

A venue can cancel risk-increasing orders, reduce positions and attempt closeout. Loss beyond available equity may be handled by an insurance fund, auto-deleveraging of eligible opposing positions or other loss-sharing mechanisms under the specific rulebook. These mechanisms are not universal guarantees. Preserve mark, collateral values, requirements, engine actions, fills and fees to explain any liquidation.

**Interview follow-up**  Why might the chart never touch the reported trigger?

A chart can display last trades while the control uses a mark, or sample different timestamps. Retrieve the actual risk input.

### Quick revision

Derive the comparison from equity and maintenance. Distinguish trigger, execution and zero-equity prices.

### Solved practice

**In the example at M=85, find the equity cushion before and after a $2 debit.**

Hint — Subtract maintenance from equity.

**Solution**  Equity $5 and maintenance $4.25 leave $0.75. After debit equity $3, below maintenance by $1.25. The toy rule would intervene.

### Further reading

- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [BIS / Stablecoins](https://www.bis.org/publications/project-pyxtrial-monitoring-backing-stablecoins.pdf)

---

<a id="ch-10-04-11"></a>

## 10.04.11  Cryptocurrency Connectivity

A working market stream does not prove that private order and execution reports are current. Design recovery around the information each interface guarantees.

### How do REST, WebSocket and FIX fit together?

**Syllabus**  REST APIs · WebSocket APIs · FIX connectivity · Authentication concepts · Request signing using established libraries · Timestamp synchronization

A REST resource can query balances, order state or historical trades. A WebSocket connection can stream public books and private account events. A venue may support FIX for selected institutional workflows. Check identifier mapping and feature coverage rather than assuming equal semantics. Authenticate through the provider’s supported client or established signing library. Keep credentials outside source code, use least privilege, redact headers and test only with approved fixtures.

Request timestamps and nonces may enforce freshness. Monitor clock offset and rate-limit budgets by account and endpoint. Honor documented retry timing with bounded backoff. A timeout on a submission needs identity-based reconciliation before any retry.

**Authentication and continuity**  An authenticated trading request must still pass product, account and action permissions. Use the venue’s documented client, restricted credentials and approved clock synchronization. After a private-stream disconnect, first reconcile open orders, fills and balances at a known boundary. A successful reconnect alone cannot establish that no fills occurred during the gap.

**Interview follow-up**  Why is repeated successful authentication insufficient?

Authorization can differ by product, account, endpoint and channel. A market-data token may not permit private fills.

### How should a client recover a private stream?

**Syllabus**  Rate limits · Subscription management · Order acknowledgements · Private execution feeds · Snapshot and sequence recovery

Track the desired subscription set and require acknowledgments. On disconnect classify state as uncertain. Reauthenticate, restore subscriptions, obtain authoritative open orders, balances and trade history covering the gap, then reconcile buffered events by the documented cursor and stable IDs. A REST success may only acknowledge receipt. A separate execution may precede the response. If there is no common watermark, reconcile overlapping history and retain unresolved uncertainty.

**Interview follow-up**  What if public quotes are still current?

Keep public and private health signals independent. Quote freshness cannot prove a position or sufficient balance.

### Quick revision

Separate authorization, order status and delivery continuity. Recover private and public feeds independently.

### Solved practice

**An order request times out. A private fill appears before the retry timer. What should happen?**

Hint — Match the business key before taking action.

**Solution**  Hold the retry. Correlate the client ID and venue ID, inspect fills and remaining quantity and reconcile the ledger. A second new order can duplicate the exposure.

### Further reading

- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)

---

<a id="ch-10-04-12"></a>

## 10.04.12  Cryptocurrency Production Support

In a continuous market an incident can cross regional handovers, accounting cutoffs and exchange maintenance. Record both event times and the current owner.

### How do you classify a venue incident?

**Syllabus**  24/7 markets · Continuous availability · Trading engine outages · Matching engine delays · Stale prices

Separate public data, private stream, order admission, matching, risk valuation and transfers. Acknowledgments without executions may reflect an unmarketable price, queue delay or a matching pause. Compare eligible orders, exchange status, sequence continuity and gateway latency. A stale market feed requires constraints on price-dependent strategies. Maintain a handover log of open orders, risk bounds and next review time.

**Interview follow-up**  What does a green exchange status page establish?

It gives provider context, not proof of account-level readiness. Compare actual acknowledgments, trade history, data quality and backlog.

### How do you resolve missing reports, balance breaks and liquidation disputes?

**Syllabus**  Missing WebSocket messages · Duplicate executions · Balance mismatches · Incorrect funding payments · Incorrect liquidation complaints

Reconcile overlapping private history with applied economic IDs. Separate missing events from duplicates and later corrections. Rebuild per-asset opening balance plus trades, fees, funding, transfers and adjustments. Compare total and locked balances separately. For disputed funding reconstruct eligible size, interval and rate. For liquidation use timestamped risk equity, mark and maintenance tier, including prior debits.

**Rebuild the account before disputing liquidation**  Begin with 200 collateral and add 50 deposited. Deduct 12 fees, 8 funding paid and a 170 mark loss. Equity is 60. With a maintenance requirement of 65 the account breaches the illustrative threshold. Check the historical mark, price source, risk tier and cross-margin balances at that instant. A later recovery in the last trade cannot invalidate the earlier trigger by itself.

**Interview follow-up**  How should an apparent overfill be communicated?

Report confirmed quantity, unverified discrepancy, possible live orders and next update. Avoid claiming a duplicate until independent records prove it.

### How do you isolate a custody outage?

**Syllabus**  Delayed deposits · Withdrawal delays · Blockchain congestion · Exchange maintenance · Reconciliation across trading and custody systems

Track request approval, signing queue, broadcast ID, network inclusion, success, canonical confirmation and credit. Check for chain congestion or venue wallet maintenance. Compare internal customer liabilities, omnibus assets, in-flight transfers and house balances at one cutoff. Scheduled maintenance may stop withdrawals while spot matching continues. Keep unresolved transfers under review after service resumes.

**Interview follow-up**  How do you close a continuous-market incident?

Reconcile the affected interval across all regions and consumers, verify post-recovery activity and transfer outstanding cases to named owners with timestamps.

### Quick revision

Scope by service, reconstruct economic events and report each unresolved balance with a cutoff.

### Solved practice

**Wallet shows 50 units. Customer liabilities total 48, house balance 1 and one included deposit of 1 awaits internal credit. Reconcile.**

Hint — Match all balances at one block height.

**Solution**  48 + 1 + 1 pending = 50. Record a controlled pending credit. Verify ownership and confirmation threshold before increasing spendable balances.

### Further reading

- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)
- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)

---

<a id="ch-10-04-13"></a>

## 10.04.13  Practical Projects

Build a closed local simulation. No real accounts, wallet access, network calls or credentials are needed.

### How should the spot matching experiment work?

**Syllabus**  Spot trading simulator · Crypto order book · Maker and taker fee calculator

Use integer unit quantities and explicit decimal prices. Place two asks at 100 and 101. A buy limited at 101 can consume both. Record the signed base movement, gross quote, maker and taker charges under explicit assumptions and a unique fill identity. Simulate a second delivery and verify that effective cash and inventory are unchanged.

**Interview follow-up**  How do you extend this to resting liquidity?

Assign arrival priority to each price level, retain unmatched quantity and charge the applicable fee when an order actually executes. A submitted order can have both taker and maker portions.

### How do you test derivative accounting separately?

**Syllabus**  Linear futures P&L calculator · Inverse futures P&L calculator · Funding payment calculator · Margin calculator · Liquidation simulator

The example below checks one linear and one inverse P&L, one positive funding debit and a maintenance threshold. Vary the mark while keeping the initial balance fixed. Confirm that funding can push equity through maintenance even without a new trade. It is intentionally a simplified model with one collateral currency.

~~~python
from decimal import Decimal as D
asks = [(D(100),1),(D(101),2)]
qty, limit, fills = 3, D(101), {}
for i,(px,size) in enumerate(asks):
    if px <= limit and qty:
        used = min(qty,size)
        fills[i] = (px,used)
        qty -= used
gross = sum(p*q for p,q in fills.values())
taker = gross*D('.002')
maker = gross*D('.001')
print('Gross, taker pays, sellers receive',gross,gross+taker,gross-maker)
assert gross == 302 and qty == 0
linear = D('.5')*(44000-40000)
inverse = D(20000)*(D(1)/40000-D(1)/44000)
assert abs(inverse*44000-linear) < D('1e-12')
print('Linear USD, inverse base',linear,inverse)
print('Long funding debit',D(60000)*D('.0001'))
for debit in [0,2]:
    threshold = (D(100)-20+debit)/D('.95')
    print('Threshold, breached at 85',threshold,85 <= threshold)
applied, buffer, cursor = [], set(), 39
for n in [40,42,41,42]:
    if n > cursor:
        buffer.add(n)
    while cursor+1 in buffer:
        cursor += 1
        buffer.remove(cursor)
        applied.append(cursor)
    print('Stream',cursor,'current' if not buffer else 'gap')
assert applied == [40,41,42]
def eligible(tip, block, canonical, succeeded):
    return canonical and succeeded and tip-block+1 >= 6
assert eligible(505,500,True,True) and not eligible(505,500,False,True)
~~~

**Interview follow-up**  Why keep a separate ledger for collateral?

Changing base collateral value can create additional reporting-currency profit or loss. Mixing it with contract P&L can hide the source of a discrepancy.

### How do you simulate an outage without connecting to a venue?

**Syllabus**  WebSocket feed simulator · Deposit confirmation tracker · Exchange outage investigation

Deliver stream events 40, 42 and 41 to a local fixture. Stop publication on the gap, recover the missing entry and deduplicate the next overlap. For a transfer store its chain event identity and canonical block reference. Advance confirmation depth, then remove the block in a test fork. Verify that an unsupported state cannot release funds. The local book example in Subject 09 demonstrates the recovery buffer.

**Recover a wallet and a trading stream together**  Start with 500 quote currency and reserve 200.40 for a two-unit bid at 100. One maker unit fills at 98 with a 0.098 fee, then connectivity drops. Reconcile the trade, residual order and 100.20 outstanding reserve before trading. A confirmed cancel releases the remaining reserve to reach 401.902 free plus one asset. Replaying the fill must leave these balances unchanged.

**Interview follow-up**  What must an outage report contain?

Affected services, known and uncertain exposure, custody backlog, evidence windows, containment authority, reconciliation and conditions for safe restart.

### Quick revision

Keep trade, collateral and custody records independent. Use deterministic changes in one variable to expose incorrect coupling.

### Solved practice

**The price stream recovers at sequence 45 while the last private fill cursor is 40. Can withdrawals unlock?**

Hint — Compare independent evidence domains.

**Solution**  A public price sequence cannot establish the private ledger or custody state. Verify missed private events, account restrictions, chain finality and operational approval independently.

### Further reading

- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)
- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [Ethereum / Transfers and consensus](https://ethereum.org/developers/docs/transactions/)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-10-05-01"></a>

## 10.05.01–06  FX market structure and quotation

An FX quote is a ratio with direction. Before calculating a gain or asking for a price, state which currency is being purchased and which is being delivered.

### Who makes an FX market?

**Syllabus**  10.05.01  FX market structure · 10.05.02  Interbank markets

FX trading is distributed across dealers, interdealer matching systems, single-dealer streams, multi-dealer platforms, brokers and exchange-traded contracts. Banks and nonbank liquidity providers can quote different prices to eligible counterparties according to size, credit and risk. Interbank trading allows dealers to transfer inventory or offset client flows. A client screenshot need not represent an executable global best price.

**Interview follow-up**  Why do two clients receive different streams?

Counterparty credit, location, size tier, relationship, market conditions and permitted uses can differ. Compare like-for-like time, direction, size and firmness.

### How do you interpret direct and indirect quotations?

**Syllabus**  10.05.03  Currency pairs · 10.05.04  Base and quote currency · 10.05.05  Direct and indirect quotations · 10.05.06  Major, minor and exotic currency pairs

EUR/USD 1.1000 means one euro, the base, costs 1.10 US dollars, the quote currency. Buying EUR/USD increases EUR and reduces USD. A direct quote expresses domestic currency per foreign unit for the chosen observer. For a USD-based observer EUR/USD is direct. Its reciprocal expresses foreign per domestic. Always specify home currency.

Major, minor and exotic are market conventions about participation and liquidity, not universal technical rules. Common USD crosses can have deep liquidity while less traded pairs can face wider spreads, holidays, controls or restricted settlement. Store the explicit pair and allowed delivery terms.

**Read the quote aloud**  At EUR/USD 1.1000 bid and 1.1002 ask, selling EUR 100,000 receives USD 110,000. Buying it costs USD 110,020. The round trip loses USD 20 before fees. Inverting the quote requires exchanging the sides as well as taking reciprocals. Otherwise the implied bid exceeds the ask.

**Interview follow-up**  What happens to percentage moves after inversion?

A rise from 1 to 1.25 is +25%. The reciprocal falls from 1 to 0.8, or −20%. Do not simply negate the return.

### Quick revision

Label the numerator and denominator and state who buys the base before calculating either cash leg.

### Solved practice

**Sell 250,000 EUR/USD at 1.0830. State signed balances and the counterparty’s view.**

Hint — Multiply the base amount by the price.

**Solution**  Client −€250,000 and +$270,750. Counterparty has opposite movements before charges. A USD reporting currency does not change those balances.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)
- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)

---

<a id="ch-10-05-07"></a>

## 10.05.07–13  Spreads, pips, conversions and cross rates

Use executable bid and ask in dimensional arithmetic. Midpoints help value a position but understate the cost of two conversions.

### Which side of a two-way quote applies?

**Syllabus**  10.05.07  Bid and ask prices · 10.05.08  Spreads · 10.05.09  Pips and pipettes · 10.05.10  Standard, mini and micro lots

At EUR/USD 1.1000 / 1.1002 the dealer buys euros at 1.1000 and sells at 1.1002. A customer buying 100,000 EUR pays $110,020 and immediately selling receives $110,000. The $20 difference equals two pips under a 0.0001 pip convention. A pipette is often one tenth of a pip. Many yen pairs use 0.01 per pip. Use the actual instrument metadata.

A common retail convention calls 100,000 base a standard lot, 10,000 mini and 1,000 micro. Institutional orders often use direct currency amounts. One pip on 250,000 base at 0.0001 equals 25 quote units. Translate that amount separately into the reporting currency.

**Interview follow-up**  How do you invert a two-sided quote?

The reciprocal bid is one divided by the original ask and the reciprocal ask is one divided by the original bid. This preserves the spread direction.

### How do you calculate an executable cross?

**Syllabus**  10.05.11  Currency conversion · 10.05.12  Cross rates · 10.05.13  Triangular relationships

With EUR/USD 1.1000/1.1002 and USD/JPY 150.00/150.03, EUR/JPY bid is 1.1000 × 150.00 = 165.0000. Ask is 1.1002 × 150.03 = 165.063006. USD cancels in the units. When the common currency lies on the same side of both pairs, invert the appropriate quote first. For EUR/USD and GBP/USD, EUR/GBP bid is EUR/USD bid divided by GBP/USD ask.

Triangular consistency compares an executable direct quote with the synthetic cross in the opposite direction. A difference between midpoints is insufficient. Apply fees, credit, settlement dates, latency and size limits to all legs.

**Interview follow-up**  Why can a crossed synthetic quote disappear before completion?

Independent legs can reprice or reject. One accepted leg can leave inventory in the intermediate currency.

### Quick revision

Invert by swapping sides, multiply matching units and compute pip value in the quote currency.

### Solved practice

**Buy €50,000 with yen using the stated dollar cross. What are the intermediate and final payments?**

Hint — Use both asks.

**Solution**  Need $55,010 and then 55,010 × 150.03 = ¥8,253,150.30 before currency rounding and fees.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)

---

<a id="ch-10-05-14"></a>

## 10.05.14–19  Spot, forwards, swaps and optionality

Identify the number of legs, whether delivery is required and who can choose exercise. Similar currency exposures can produce different cash dates.

### Which FX instrument matches a known versus uncertain obligation?

**Syllabus**  10.05.14  FX spot · 10.05.15  FX forwards · 10.05.16  FX futures · 10.05.17  FX options

Spot exchanges currencies on the agreed near value date. An outright forward fixes a future exchange rate. A currency future standardizes exposure and variation settlement. An FX option requires premium or equivalent consideration and gives a right under stated terms. A known EUR payable can be matched with a forward. An uncertain tender may justify paying for optionality to avoid an unconditional exchange if the tender is lost.

**Hedge a future payable**  A USD-based importer must pay EUR 100,000 in three months. Buying EUR forward at 1.11 fixes USD 111,000 on the agreed date. A purchased option can protect a ceiling while allowing favorable spot participation for a premium. If the invoice disappears, the forward obligation remains and must be managed.

**Interview follow-up**  What risk remains with a matched forward?

The business cash flow can change amount or date. Counterparty, collateral, settlement, cancellation and liquidity risks remain.

### How do an FX swap and NDF differ?

**Syllabus**  10.05.18  FX swaps · 10.05.19  Non-deliverable forwards

An FX swap combines a near exchange and an opposite far exchange at rates agreed together. Borrowing dollars against euros temporarily changes currency liquidity while fixing the reversal. A non-deliverable forward compares a contracted rate with a later fixing and pays a specified difference in a settlement currency. It does not exchange both full notionals. Confirm rate direction, fixing source, fixing date and settlement formula.

**Interview follow-up**  Why do NDF users still have basis risk?

The published fixing and the price available to exchange local business cash flows may differ. Market access and timing also matter.

### Quick revision

Choose a product using cash-flow certainty, maturity, settlement access, optionality and funding.

### Solved practice

**Near leg buys €1m at 1.10. Far leg sells €1m at 1.1050. Write all cash flows.**

Hint — Keep distinct value dates.

**Solution**  Near +€1m and −$1.1m. Far −€1m and +$1.105m. The $5,000 nominal difference reflects time and rates, not a free immediate gain.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [BIS / FX settlement](https://www.bis.org/publications/settlement-risk-foreign-exchange-transactions.pdf)

---

<a id="ch-10-05-20"></a>

## 10.05.20–27  Forward points, calendars and rollover

Funding currencies for different periods changes the fair exchange rate. A valid rate paired with the wrong delivery date can create a real cash shortage.

### Why do forward points have a sign?

**Syllabus**  10.05.20  Interest rate differentials · 10.05.21  Covered interest parity · 10.05.22  Forward points · 10.05.23  Carry trades

For spot S quote per base and aligned simple rates, F = S × (1+r_quote T)/(1+r_base T). Borrow quote currency, buy base and invest it for the period. The forward must equate the funded alternatives under frictionless assumptions. With EUR/USD 1.10, USD 5%, EUR 3% and T=0.5, F=1.11083744. Difference 0.01083744 is about +108.37 pips at 0.0001. Confirm point scaling before adding dealer points.

A carry trade funds a higher-yielding asset in a cheaper currency while bearing exchange risk. Fully hedging through forwards can offset much of the apparent interest advantage. Real quotes can reflect cross-currency basis, collateral and balance-sheet costs.

**Interview follow-up**  Does a higher USD rate mean EUR/USD forward is lower?

In this quote orientation USD is the numerator currency. The higher quote rate raises the simple forward ratio, other inputs unchanged. Inverting the pair reverses direction.

### How do you establish a value date?

**Syllabus**  10.05.24  Value dates · 10.05.25  Currency-specific settlement conventions · 10.05.26  Holiday calendars · 10.05.27  Tom-next and rollover

Use the currency-pair convention and both relevant settlement calendars, including any required intermediary centers. Many normal spot pairs use T+2 and some use T+1. Market cutoffs, holidays and exceptions matter. A Friday trade under a two-eligible-day assumption with Monday unavailable and Tuesday and Wednesday eligible settles Wednesday. Determine forward maturity from the correct spot base date and apply the specified roll convention.

A tomorrow-next swap exchanges tomorrow against the next applicable business date. It can move a position across a value-date boundary. Weekend and holiday gaps change days financed. Track the sign on both legs and reconcile rollover points separately from mark P&L.

**Interview follow-up**  Why might a one-day rollover charge span several calendar days?

Friday and Monday can be consecutive eligible settlement dates separated by three accrual days. Confirm the precise instrument’s charging policy.

### Quick revision

Compute points using rates in matching units, then validate calendars, cutoff and actual accrual days.

### Solved practice

**Spot 1.2500. A dealer quotes −35 points with point size 0.0001. What is the outright and effect on a 2m base purchase?**

Hint — Apply the point sign once.

**Solution**  Outright 1.2465. Forward payment 2,493,000 quote versus 2,500,000 at spot. The 7,000 difference compares different dates.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)

---

<a id="ch-10-05-28"></a>

## 10.05.28–36  Liquidity, electronic execution and precision

An aggregated top price may be indicative, stale, too small or unavailable to the particular account.

### How does a desk choose a liquidity protocol?

**Syllabus**  10.05.28  Liquidity providers · 10.05.29  FX aggregation · 10.05.30  Streaming quotes · 10.05.31  RFQ and RFS

A liquidity provider streams bid, ask, available size, validity and applicable conditions. An aggregator filters by credit, freshness, account and product, then normalizes units and compares executable sides. A continuous stream supports repeatable execution. RFQ requests particular terms for a transaction. RFS requests a stream for a specific pair, amount or window. Consider information leakage, response time and the need for a firm price.

**FX aggregation and firm size**  Dealer A offers EUR 50,000 at 1.1001 and B offers 100,000 at 1.1003. Splitting a EUR 100,000 buy equally costs USD 110,020, a blended 1.1002. Check minimum sizes, credit, quote expiry and acceptance. If A rejects, the blend is hypothetical until the residual is executed.

**Interview follow-up**  Can you sum identical size from two aggregators?

The same dealer can supply both streams from one risk budget. Confirm independence before assuming combined available depth.

### What is last look and why does it matter?

**Syllabus**  10.05.32  Last look · 10.05.33  Firm and indicative quotes · 10.05.34  Electronic FX execution

In a disclosed last-look arrangement the provider can perform defined checks after receiving a trade request before accepting or rejecting it. An indicative quote is informational. A firm quote is subject to its declared validity and terms. Measure response time, rejection pattern and subsequent execution cost together. Review the applicable FX Global Code guidance and the provider’s disclosures. Do not record a request as a completed trade before authoritative acceptance.

**Interview follow-up**  How can a seemingly better price produce a worse result?

A rejected request can force the desk to replace at a worse market. Include missed size and delay in comparisons.

### What should a FIX adapter carry for FX?

**Syllabus**  10.05.35  FX FIX messages · 10.05.36  Currency precision and rounding

Check pair identification, amount currency, side, product, spot or forward date, quote reference, rate precision and settlement terms. A profile can use QuoteRequest R, Quote S and NewOrderSingle D with agreed instrument and currency fields. In a swap verify both dates, directions and near and far amounts. Preserve exact decimals through calculation and apply rounding only at the specified cash or wire boundary.

**Interview follow-up**  Why does a tiny price truncation matter?

A 0.00001 change on 50m base changes quote consideration by 500. Compare raw quote, normalized price, client execution and confirmation.

### Quick revision

Judge usable liquidity by eligibility, firmness, size and acceptance. Preserve direction and precision at every hop.

### Solved practice

**LP A quotes 1.1001 for a maximum 200k and LP B 1.1003 for 500k. A customer buys 400k with independent firm liquidity. Find blended cost.**

Hint — Split across the lowest asks first.

**Solution**  Buy 200k each for 220,020 and 220,060 quote. Total 440,080, average 1.1002. A partial rejection changes the amount still at risk.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-10-05-37"></a>

## 10.05.37–40  FX principal risk and PvP

A completed FX trade creates two legal payment obligations. Irrevocably sending one currency before receiving the other exposes more than the current replacement value.

### What is Herstatt risk?

**Syllabus**  10.05.37  Settlement risk · 10.05.38  Herstatt risk

FX principal risk arises when one currency has been irrevocably paid while receipt of the other remains uncertain. The historical Herstatt episode illustrates the effect of different payment-system hours and failed counterparties. Exposure can begin at the unilateral cancellation deadline and persist until final receipt is known. Distinguish it from pre-settlement replacement cost and from the liquidity needed to fund payments.

**Interview follow-up**  Why can net market exposure near zero still leave a large settlement risk?

Offsetting trades may face different counterparties, netting sets, currencies and times. The contractual principal payments remain until legally and operationally reduced.

### How does a PvP service such as CLS help?

**Syllabus**  10.05.39  CLS fundamentals · 10.05.40  Payment versus payment

For eligible currencies, participants and accepted instructions, payment versus payment conditions final transfer of one currency on final transfer of the other. CLSSettlement is a major example. Multilateral funding arrangements can reduce cash needs. Verify submission, matching, eligibility, pay-in schedule and final status. Remaining risks include liquidity, operational interruptions and transactions outside the service.

**Principal versus replacement cost**  One party releases USD 1.1 million before receiving EUR 1 million. Default in that interval can expose the full released principal. A 0.005 exchange-rate move on an otherwise unperformed contract implies about USD 5,000 replacement cost. Payment-versus-payment links principal exchange but still needs funding, eligibility and operational readiness.

**Interview follow-up**  Why is bilateral netting alone insufficient?

Netting reduces amounts but does not ensure conditional finality of the two net payments. The net leg can still be paid without reciprocal receipt.

### Quick revision

Measure principal at risk over the irrevocability window. Verify eligible PvP coverage trade by trade.

### Solved practice

**An institution sends $5m irrevocably at 08:00. Final EUR receipt is confirmed at 13:00. Mark-to-market gain was $20,000. What is the exposure of concern?**

Hint — Separate full principal from replacement cost.

**Solution**  A five-hour observed interval involves the $5m paid principal, subject to effective offsets and precise cancellation timing. The $20,000 mark is a separate pre-settlement measure.

### Further reading

- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)
- [BIS / FX settlement](https://www.bis.org/publications/settlement-risk-foreign-exchange-transactions.pdf)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)

---

<a id="ch-10-05-41"></a>

## 10.05.41–46  Currency balances, P&L and practical simulation

Keep a vector of currency balances by account and value date. Translate to a reporting currency only after reconstructing the original legs.

### How do you isolate FX P&L and date errors?

**Syllabus**  10.05.41  FX position management · 10.05.42  FX P&L calculations · 10.05.43  Incorrect conversion investigation · 10.05.44  Incorrect value date investigation

Buy €100,000 at 1.1002 and sell €40,000 at 1.1010. Balances are +€60,000 and −$65,980. Mark remaining euros at executable bid 1.1020 for $66,120. Net gain $140 before charges. It splits into $32 realized on 40,000 and $108 on 60,000 remaining. If held across dates include financing and the correct dated revaluation method.

A reciprocal rate or quote-side error changes converted value. Trace raw pair, executed side, amount currency, conversion chain and price timestamp. A date mismatch can leave aggregate currency flat while creating a daily shortage. Compare cutoff, pair calendar, holiday center and both settlement confirmations.

**Reconcile both currencies**  Buying EUR 100,000 at 1.1002 records +100,000 EUR and −110,020 USD. Selling EUR 40,000 at 1.1020 adds 44,080 USD. Remaining balances are +60,000 EUR and −65,940 USD. At a 1.1010 liquidation bid the euros are worth 66,060 USD, leaving 120 USD before charges.

**Interview follow-up**  Why does settlement not erase an economic currency position?

It converts pending claims into cash balances. The foreign cash still bears exchange exposure until spent, converted or hedged.

### What should a multi-currency simulator verify?

**Syllabus**  10.05.45  FX rate and pip-value calculator · 10.05.46  Multi-currency trading simulator

Book opposite signed currency legs, derive cash value per pip and convert via a declared reporting quote. Keep the trade IDs and value dates so that a repeated delivery cannot create another position. Test reciprocal quotes, partial reversal and a value-date mismatch separately.

~~~python
from decimal import Decimal as D
from collections import defaultdict
events = {}
def trade(key,day,base,quote,amount,rate):
    row = (day,base,quote,D(amount),D(rate))
    if key in events and row != events[key]:
        raise ValueError('conflicting trade')
    events[key] = row
trade('A','Tue','EUR','USD',100000,'1.1002')
trade('B','Wed','EUR','USD',-40000,'1.1010')
trade('A','Tue','EUR','USD',100000,'1.1002')
bal, due = defaultdict(D), defaultdict(D)
for d,b,q,size,px in events.values():
    bal[b] += size
    bal[q] -= size*px
    due[d,b] += size
    due[d,q] -= size*px
print(dict(due))
assert bal['EUR'] == 60000 and bal['USD'] == -65980
print('USD per pip',bal['EUR']*D('.0001'))
assert bal['USD']+bal['EUR']*D('1.1020') == 140
bid, ask = D('1.1000'),D('1.1002')
print('Inverse bid and ask',1/ask,1/bid)
print('EUR/JPY',bid*150,ask*D('150.03'))
print('USD value of 1 pip on USD/JPY 100k at 150',
      D(100000)*D('.01')/D(150))
~~~

**Interview follow-up**  What does a portfolio marked at midpoint omit?

The spread cost of liquidating positive and negative balances, market depth, timing, financing and any transfer constraints.

### Quick revision

Reconstruct native-currency amounts first. Separate realized, remaining and funding effects and reconcile each date.

### Solved practice

**The purchase settles Tuesday and the sale Wednesday. How much USD must be available Tuesday with no offsets?**

Hint — Do not net across dates.

**Solution**  Tuesday needs $110,020. Wednesday receives $44,040. Net over both dates is an outflow of $65,980, which understates Tuesday’s funding need.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [BIS / Delivery risk](https://www.bis.org/publications/qr-202212/fx-settlement-risk-unsettled-issue)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-10-06"></a>

## 10.06  Swaps

A swap exchanges specified cash flows. Model each leg as a schedule with its own dates, rate source, currency and payment rules before calculating a net amount.

### Which dates and quantities drive each payment?

**Syllabus**  Swap fundamentals · Counterparties · Notional principal · Fixed and floating legs · Payment frequencies · Effective date · Maturity date · Reset dates · Fixing dates · Payment dates · Accrual periods · Day-count conventions

The counterparties agree effective date, maturity, notional schedule, payer direction and fixed or floating formula. A single-currency interest rate swap usually references principal without exchanging it. Fixed payments can be semiannual and floating payments quarterly. Generate each accrual start and end, observation or fixing date, rate reset and cash payment separately. A reset establishes the rate applying under the contract. The fixing supplies the observed index value. An in-arrears overnight leg can be known only near period end.

For a simple fixed period, cash = N × K × α. N is outstanding notional, K the annual fixed rate and α the contractual year fraction. On $10m at 4% for 90/360, pay $100,000. A payment holiday may move the payment date without changing the accrual boundary. Confirm stub periods, calendar conventions and exact day-count variant.

**Interview follow-up**  Why can equal annual rates produce unequal payments?

The two legs can have different day counts, frequencies, amortization, rounding or payment lags. Align intervals before comparing.

### How does an overnight-index swap differ from a term reset?

**Syllabus**  Interest rate swaps · Plain vanilla swaps · Overnight index swaps · SOFR · Compounded overnight rates · Legacy LIBOR concepts and transition

A plain vanilla interest rate swap commonly exchanges fixed versus floating in one currency. An overnight-index swap (OIS) uses an overnight reference compounded or otherwise aggregated according to its terms. SOFR measures broad overnight financing secured by US Treasury securities. For compounded observations the period growth is the product of (1+rᵢ dᵢ/B) minus one, with annualized rate rᵢ, calendar-day weight dᵢ and basis B. Multiply growth by notional. A Friday fixing may span multiple accrual days. Lookbacks, observation shifts, lockouts and spreads change implementation.

Legacy LIBOR reflected a different bank funding basis. For a historical position identify the applicable transition, contractual fallback, spread adjustment and effective date. Substituting today’s overnight rate for a historical term fixing changes economics.

**Check a weekend accrual**  Consider two already observed overnight fixings, 5% for one day and 6% for three calendar days. Under a simplified ACT/360 compounded leg, interest on 1 million is 1,000,000 × [(1 + 0.05/360)(1 + 0.06 × 3/360) − 1] = 638.96. The Friday fixing spans the weekend in this example. Check lookback, observation shift, holidays, rounding and whether a spread is compounded.

**Interview follow-up**  How do you verify a compounded coupon?

Rebuild the dated observation list, day weights, missing-day policy and rounding. An index ratio can validate the period when its methodology matches the contract.

### Which risk does each swap transfer?

**Syllabus**  Basis swaps · Currency swaps · Cross-currency swaps · FX swaps versus currency swaps · Equity swaps · Total return swaps · Credit default swaps · Commodity swaps

Identify what the receiver obtains and what it pays in exchange. A basis swap exchanges index risk, a cross-currency swap combines rate and currency cash flows, a total return swap passes specified asset returns against financing, a CDS transfers defined credit-event risk and a commodity swap replaces a variable physical price reference with an agreed fixed one. A single label cannot tell you which principal amounts actually move.

| Structure | Legs or reference | Main operational distinction |
|---|---|---|
| Basis swap | One floating index against another plus spread | Two projections, calendars and fixing sets |
| Currency or cross-currency swap | Flows in two currencies, often principal exchanges | FX resets, currency collateral and funding |
| FX swap | Near and opposite far exchange | Two value dates rather than a long coupon schedule |
| Equity price swap | Price performance against financing | Corporate-action and price-return terms |
| Total return swap | Price change plus specified distributions against financing | Reconcile income, funding and reference quantity |
| Credit default swap | Protection premiums against defined credit-event settlement | Reference obligation, event determination and recovery |
| Commodity swap | Fixed versus floating price on specified units | Grade, location and averaging window |

**Interview follow-up**  Can an equity total return receiver vote the shares?

Economic exposure alone does not transfer legal ownership or voting rights. A dealer hedge is a separate position.

### How do you calculate a par rate and an existing swap’s value?

**Syllabus**  Swap cash-flow calculation · Discounting · Present value · Par swap rate · Swap valuation · Payment netting

For a fixed payer, PV = discounted floating receipts minus discounted fixed payments. Forecast floating coupons from the appropriate projection curve and discount using the applicable collateral and valuation framework. Fixed-leg annuity A = Σ αᵢDᵢ. Par fixed rate equals floating PV divided by N×A for constant notional and no other exchanges. In the simple single-curve case starting now, floating PV = N[1−D(T)].

With annual periods and D₁=0.96, D₂=0.91, A=1.87 and par rate 0.09/1.87=4.8128%. Paying 4% on $1m has fixed PV $74,800 versus floating PV $90,000, giving +$15,200. Payment netting combines eligible flows due on a date. A positive PV is not cash payable today.

**Interview follow-up**  How do you check the sign?

A fixed payer generally benefits when comparable fixed rates rise. If a higher market rate lowers the calculated payer value, check leg orientation, projection and discount assumptions.

### How are exposure and contractual changes controlled?

**Syllabus**  Counterparty exposure · ISDA Master Agreement fundamentals · Credit Support Annex · Collateral management · Central clearing · Swap lifecycle events · Amendments and termination

Positive replacement value creates exposure subject to enforceable netting and collateral. The ISDA Master Agreement provides an overarching legal framework with negotiated terms and trade confirmations. A Credit Support Annex addresses collateral arrangements such as eligible assets, thresholds, minimum transfer amounts and valuation. Track disputes and actual collateral movements. Central clearing can replace bilateral exposure with clearing arrangements and separate margin requirements.

Capture inception, fixing, coupon, reset, amendment, partial unwind, termination and maturity as dated events. An early termination requires agreed closeout economics, outstanding payments, collateral return and cancellation of superseded future events. Preserve the original schedule for audit.

**Interview follow-up**  Is closeout netting identical to payment netting?

No. Payment netting concerns eligible due obligations in ordinary performance. Closeout netting concerns valuation and offset on termination under an enforceable agreement.

### How do you investigate one wrong coupon?

**Syllabus**  Incorrect fixing scenarios · Cash-flow reconciliation · Interest rate swap cash-flow generator

Compare trade revision, leg sign, notional, fixing source, publication time, accrual days and payment calendar. A 10 bp difference on $10m over 90/360 is $2,500. Isolate rate from date errors, check whether a correction was applied and reconcile projections, statements and actual cash. The generator uses four simplified fixed periods with given observed annual rates.

~~~python
from decimal import Decimal as D
N, fixed = D(10000000), D('.04')
net = D(0)
for period,rate in enumerate(['.046','.039','.04','.041'],1):
    if rate is None:
        raise ValueError('fixing missing')
    factor = D(90)/360
    pay, receive = N*fixed*factor, N*D(rate)*factor
    net += receive-pay
    print(period,pay,receive,receive-pay)
assert net == 15000
growth = (1+D('.05')*3/360)*(1+D('.049')/360)-1
print('Four calendar days compounded', N*growth)
~~~

**Find a cash-flow break from its size**  For an unadjusted quarter with notional 20 million and floating reset 4%, one extra ACT/360 day adds roughly 2,222.22 to that leg. A 1 bp error over 90 days instead adds 500. Compare the observed difference to both sensitivities, then verify the schedule and fixing source. Equal net flows can conceal offsetting leg errors.

**Interview follow-up**  Why should the generator reject a missing rate?

Assuming zero silently creates a valid-looking cash flow. Use the documented fallback only with an audit record.

### Quick revision

Build dates first, project and discount each leg, then apply contractual netting. Reconcile actual transfers separately.

### Solved practice

**Pay 4% fixed and receive 4.6% on $10m for 90/360 with matching dates. Calculate both legs and net.**

Hint — Use a positive sign for receipts.

**Solution**  Fixed $100,000 payable, floating $115,000 receivable. Eligible net receipt $15,000. Different payment dates would require two separate funding entries.

### Further reading

- [NY Fed / SOFR methodology](https://www.newyorkfed.org/markets/reference-rates/sofr-averages-and-index)
- [New York Fed / Reference rates](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates)
- [FCA / LIBOR transition](https://www.fca.org.uk/markets/libor-transition)
- [ISDA / Collateral operations](https://www.isda.org/collateral-management-sop)
- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)

---

<a id="ch-10-07"></a>

## 10.07  Forwards

Forward price is the delivery price that makes a new contract fair today. Contract value is what an existing agreement at its original price is worth now.

### How do you interpret an existing forward?

**Syllabus**  Forward contract fundamentals · Customized contracts · OTC trading · Long and short forwards · Delivery price · Forward price · Contract value · Spot and forward relationship

An OTC forward sets the asset, quantity, quality or listing, delivery date, currency and contractual price K. A long buys at K, a short sells at K. At maturity a linear cash-settled long receives Q(Sₜ−K). With a physical contract it pays QK and receives the asset. A new fair forward can often be entered near zero initial value. Later, for matched terms and simple collateral assumptions, long value is QD(t,T)[F(t,T)−K].

A long on 1,000 units at 52 with current matching forward 55 and discount factor 0.98 is worth $2,940 before credit and other adjustments. Using current spot instead of the same-date forward ignores remaining carry.

**Revalue an existing delivery**  A contract buys EUR 100,000 at 1.10 USD per euro in three months. The current forward for the same delivery is 1.12. The long can lock a 2,000 USD maturity difference by selling the same euros forward. At a USD discount factor of 0.99 the simplified value is 1,980 today. Use a forward with matching dates, cash flows and collateral terms.

**Interview follow-up**  Why customize instead of taking a standard future?

A precise amount, maturity or grade can reduce basis risk. The trade-off is bilateral documentation, liquidity, credit and potentially expensive early termination.

### How do carry and income enter the delivery price?

**Syllabus**  Cost of carry · Income-producing assets · Dividend-paying assets · Commodity forwards · Equity forwards · FX forwards · Forward points · Interest rate parity

With known cash income of present value I, prepaid asset cost is S−I. Finance to delivery using F=(S−I)/D. With continuous dividend yield q, F=S exp((r−q)T). A commodity can add storage and insurance and subtract convenience yield in a stylized continuous carry model. Equity forward pricing needs dividend dates, withholding assumptions, stock borrow and corporate actions.

For FX use the ratio of discount factors F = S × D_base / D_quote under aligned currency curves. Forward points are F−S converted into the dealer’s point units. The relationship compares borrowing and investing in the two currencies. Interest parity does not imply the future spot will equal F.

**Interview follow-up**  Why can a corporate dividend announcement revalue an equity forward?

The equity holder receives the dividend while a conventional forward buyer waits for delivery. Higher expected pre-delivery income generally lowers fair delivery price under unchanged other inputs.

### What exactly settles on an NDF?

**Syllabus**  Deliverable forwards · Non-deliverable forwards · Fixing rate · Settlement currency

A deliverable FX forward exchanges both amounts. A non-deliverable contract uses a specified fixing and pays one net amount. Suppose K and fixing X are local currency units per USD and N is USD notional. A long USD contract with difference converted at fixing pays N(X−K)/X in USD. For N=$100,000, K=80 and X=82, receipt is $2,439.02. Another confirmation may use a different notional, sign, fixing or settlement currency.

**Check settlement currency**  An illustrative NDF buys USD 100,000 at 83 local units per USD. The agreed fixing is 85. The buyer gains 200,000 local units, equivalent to 200,000/85 = 2,352.94 USD when the contract settles the difference in USD at that fixing. Record fixing source, direction and disruption fallback. Inverting the quote without changing the formula reverses the result.

**Interview follow-up**  Why does the division by X matter?

N×(X−K) is a local currency difference. Dividing by local units per USD produces USD. Check the dimensions before applying any memorized formula.

### How do you close an existing forward?

**Syllabus**  Forward valuation after inception · Counterparty risk · Collateral · Netting · Early termination · Forward versus futures

Calculate remaining value from the current delivery curve, scheduled exchanges and discounting. Compare enforceable net exposure with collateral after haircuts and thresholds. An offsetting trade can neutralize market exposure while leaving two separate credit and settlement obligations. A formal early termination settles the agreed closeout and ends future obligations. Futures typically realize variation regularly, changing funding timing and sometimes fair pricing.

**Interview follow-up**  How can two dealers quote different unwind values?

Funding curves, bid and ask, collateral, credit, liquidity and actual delivery terms can differ. Reprice the same cash-flow set before comparing add-ons.

### How would you demonstrate an FX hedge?

**Syllabus**  Forward pricing calculator · FX hedge simulation · NDF settlement calculation

A USD company owes €100,000. Buying EUR forward at 1.10 fixes $110,000 before fees. If spot becomes 1.20, the $10,000 favorable forward effect offsets a more expensive EUR payment. At 1.00 the $10,000 adverse difference offsets a cheaper payment. If the invoice shrinks, part of the forward is now a separate exposure.

~~~python
from math import exp
def delivery(spot,r,q,t):
    return spot*exp((r-q)*t)
def ndf(usd,k,fix):
    if fix <= 0:
        raise ValueError('invalid fixing')
    return usd*(fix-k)/fix
print('Forward',delivery(4000,.05,.02,.25))
for spot in [1.0,1.1,1.2]:
    cash = 100000*spot
    hedge = 100000*(spot-1.1)
    assert abs(cash-hedge-110000) < 1e-7
    print('Invoice, hedge, net',cash,hedge,cash-hedge)
print('NDF in USD', round(ndf(100000,80,82),2))
~~~

**Interview follow-up**  What breaks the demonstration?

Different invoice dates, amount, currency settlement or fixing basis. A hedge can still require interim collateral funding.

### Quick revision

Distinguish K, current F and discounted contract value. Write both currency amounts and identify the fixing convention.

### Solved practice

**Long $250,000 USD NDF at 75 local per USD. Fixing 73. Find the signed USD result under the stated convention.**

Hint — A falling local-per-USD fixing hurts the long USD.

**Solution**  250,000 × (73−75)/73 = −$6,849.32. This is one net payment, not exchange of the full notional.

### Further reading

- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [CME / Carry and basis](https://www.cmegroup.com/trading/equity-index/fairvalue.html)
- [ISDA / Collateral operations](https://www.isda.org/collateral-management-sop)

---

<a id="ch-10-08"></a>

## 10.08  Commodities

A commodity hedge links a financial contract to a physical business. Grade, quantity, location and date can matter as much as outright price.

### What makes a commodity exposure specific?

**Syllabus**  Energy commodities · Crude oil · Natural gas · Precious metals · Industrial metals · Agricultural commodities · Physical commodity markets · Commodity exchanges · Commodity futures

Crude oil varies by grade and delivery hub. Natural gas depends on pipeline capacity, location, weather and storage. Precious metals depend on purity, custody and financing. Industrial metals depend on warehouse availability and manufacturing demand. Agricultural output depends on crop cycles, grade and transport. Physical transactions move actual goods. Exchanges standardize a deliverable or settlement index. Futures lock price exposure and options create asymmetric protection in return for premium.

**Read the delivery specification**  A refinery needs a particular crude grade at one port. A liquid crude future for another location may hedge the broad price move while leaving a grade differential, freight and timing risk. A gas contract may use energy units while operations records volume. Obtain a valid heat-content conversion and unit convention before translating physical demand into lots.

**Interview follow-up**  Why can a refinery hedge still lose margin when crude prices are hedged?

Its input grade, output prices, refining yield, regional differentials, freight and operating costs can move independently. An outright crude hedge covers only one factor.

### How do storage and seasonality affect the curve?

**Syllabus**  Commodity options · Contract grades · Delivery locations · Contract units · Storage costs · Transportation costs · Insurance costs · Convenience yield · Seasonality · Supply and demand · Inventory reports

Confirm quantity in barrels, tonnes, bushels or energy units, grade tolerances, location, transport and insurance. A stylized storable-commodity price is F=S exp((r+u−y)T), where u is proportional storage and related carry and y is convenience yield from holding usable inventory. Scarce storage can make carrying expensive. Scarce immediately available goods can make holding valuable. Transport bottlenecks can separate local prices.

Seasonal demand, harvests, weather and supply disruptions affect nearby and deferred contracts differently. Compare inventory data with expected changes, revisions, location and release timestamp. A nationwide inventory build may coexist with a shortage at a delivery hub.

**Carry and scarcity**  Assume spot 80, annual financing 5%, proportional storage and insurance 4% and convenience yield 2%. A simple six-month carry estimate is 80 × [1 + (0.05 + 0.04 − 0.02) × 0.5] = 82.80. Immediate access can be valuable during a shortage. Inventory constraints, seasonality and non-storable goods can make this approximation unreliable.

**Interview follow-up**  Does the formula always constrain real prices tightly?

No. Perishability, inaccessible storage, financing constraints and limits on shorting physical stock can prevent replication.

### How does delivery affect calendar spreads and negative prices?

**Syllabus**  Contango · Backwardation · Calendar spreads · Physical delivery · Cash settlement · Delivery notices · Negative commodity prices

Contango has a higher deferred price for the selected pair, backwardation a lower one. A long nearby and short deferred spread benefits if nearby rises relative to deferred. Review first notice, delivery assignment, approved facilities and last trade. Physical settlement requires ability to receive or supply goods. Cash settlement uses the agreed price index and observation window.

When accepting delivery is costly and storage constrained, a holder may pay to transfer the obligation. Negative prices can be economically meaningful for eligible contracts. Price controls, databases, chart axes and P&L models must handle permitted negative values. Log-return calculations become invalid across zero.

**A calendar spread is a position in two deliveries**  A long near contract at 78 and short far contract at 81 opens a near-minus-far spread of −3. Near rises to 80 and far to 82. The spread reaches −2 and gains one point before multipliers and costs. Verify both legs, notices, holiday cutoffs and any unfilled hedge. A positive-price validation rule must be instrument-specific.

**Interview follow-up**  Why can a generic positive-price validation break trading?

It excludes legitimate contracts or blocks risk-reducing actions. Use instrument-specific price domains and tested stress cases, with appropriate risk controls.

### How do you reconcile a producer or consumer hedge?

**Syllabus**  Producer hedging · Consumer hedging · Commodity position risk · Commodity trading system requirements · Contract unit mismatch · Delivery date investigation · Commodity hedge simulation

A producer expecting inventory to sell can short futures. A consumer planning a purchase can buy futures. If a producer hedges 50,000 units using ten 5,000-unit futures sold at 6.00 and bought back at 5.50, gain is $25,000. Local sale at 5.30 realizes $265,000. Effective proceeds $290,000 or $5.80 per unit before costs. Using local spot minus futures, the residual basis is −$0.20.

Reconcile position in physical units, delivery month, location, hedge ratio and permissible limits. A cents-versus-dollars error changes P&L a hundredfold. For unwanted notice exposure, establish the actual eligible delivery position, latest exchange calendar, broker deadlines and closeout evidence. Escalate to physical operations before the earliest cutoff.

**A producer’s residual basis**  A producer sells futures at 75 and later buys them back at 69 while selling the physical commodity at 68. For a matched quantity this nets 74 per unit before costs. The difference from 75 is the final spot-minus-futures basis of −1. Quality and delivery location can move that basis even if both headline prices fall together.

**Interview follow-up**  What if only 40,000 units are produced?

Ten contracts hedge 50,000. The extra 10,000 short creates directional exposure. Re-estimate physical supply and seek authorized adjustment.

### Quick revision

Hedge in physical units, measure remaining basis and plan around the earliest notice or delivery obligation.

### Solved practice

**A consumer buys six 1,000-unit futures at 70 and closes at 75. It pays 77 locally for 6,000 units. Find effective unit cost.**

Hint — Subtract long futures gains from procurement cost.

**Solution**  Physical $462,000 minus $30,000 hedge gain = $432,000 or $72 per unit. The two-unit premium to initial futures is the final local differential before fees.

### Further reading

- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)

---

<a id="ch-10-09"></a>

## 10.09  Exchange-Traded Funds

An ETF trades as a share while its value depends on a portfolio or contractual exposure. Keep the secondary-market quote, fund NAV and institutional creation basket distinct.

### What does an ETF actually hold?

**Syllabus**  ETF structure · Underlying assets · Index tracking · Equity ETFs · Bond ETFs · Commodity ETFs · Currency ETFs · Sector ETFs · Actively managed ETFs · Physical replication · Synthetic replication · ETF shares

An exchange-traded fund issues shares representing interests in a pooled portfolio. A passive equity ETF may replicate an index fully or sample representative constituents. A bond ETF may optimize duration and credit exposures while holding only a subset. A sector mandate concentrates risk. An active ETF gives the manager discretion within its objective. Currency and commodity products can hold deposits, physical assets or derivatives. Verify the legal wrapper. Some exchange-traded products are notes or pools with different protections.

Physical replication holds the relevant assets or a sample. Synthetic replication obtains a return through derivatives and adds counterparty, collateral and reset dependencies. Neither construction guarantees perfect tracking. Compare the return index, currency treatment, expenses and distribution policy.

**Interview follow-up**  Does trading in USD remove foreign equity currency exposure?

The quotation currency determines trading cash. The underlying assets and any hedge program determine economic currency exposure.

### How do NAV, iNAV, AUM and tradable price differ?

**Syllabus**  Net Asset Value · Indicative NAV · Assets Under Management · Authorized participants · Market makers · Creation units

NAV per share = (valued assets including receivables − liabilities)/shares outstanding. Net assets of $200m with 10m shares imply $20 NAV. Assets under management (AUM) commonly refers to total managed assets on the provider’s stated basis. An indicative intraday value may estimate portfolio value using partial or delayed inputs. It can be stale when underlying markets are closed. A bid or ask is an executable secondary-market opportunity for the available size.

Authorized participants (APs) can transact with the fund under participation agreements in specified creation units. Market makers quote to secondary investors and manage inventory. A firm may perform both functions, but ordinary investors trading shares generally do not create or redeem directly.

**Interview follow-up**  Why might the ETF quote lead its published NAV?

Underlying foreign markets may have closed or bond marks may be indicative. The ETF can incorporate later information. Compare aligned timestamps before alleging mispricing.

### How does creation or redemption respond to a premium?

**Syllabus**  Creation process · Redemption process · In-kind creation and redemption · Cash creation and redemption · Primary and secondary ETF markets · Premium and discount to NAV · ETF arbitrage mechanism

In an in-kind creation the AP delivers the prescribed basket and cash balancing amount and receives a creation unit of ETF shares. Redemption reverses it. A cash process transfers money and leaves the fund or its agent to source or liquidate assets. Primary activity changes shares outstanding. A secondary sale between investors usually does not.

At estimated basket value $20 per share and ETF bid $20.12, the apparent premium is 0.6%. A 50,000-share creation has a $6,000 gross difference. If basket acquisition, risk, fees and funding cost $4,500, modeled net is $1,500. At a discount an eligible AP might buy shares and redeem. Neither action is certain. Creation restrictions, stale marks, settlement mismatches or inventory costs can sustain gaps.

**Primary creation**  Verify current basket → Acquire assets and cash component → Deliver to fund → Receive creation unit → Reconcile shares and cash

**Check creation economics**  One creation unit yields 50,000 ETF shares for a basket worth 250,500, or 5.01 per share. A sale at 5.10 produces 255,000, implying 4,500 gross spread. Subtract 250 estimated costs to obtain 4,250. Confirm all legs can trade in size and at aligned times. When constituent markets are closed, displayed basket values can be stale.

**Interview follow-up**  What prevents an apparent premium from being a guaranteed profit?

Use executable constituent asks and ETF bid simultaneously, including FX, borrow, inventory, settlement and authorized creation capacity. Published NAV can be untradeable.

### How do you investigate tracking and trading costs?

**Syllabus**  Tracking difference · Tracking error · Expense ratio · Liquidity · Basket trading · Portfolio composition files · Rebalancing

Tracking difference is fund return minus benchmark return over a stated period. Tracking error is the standard deviation of a series of active returns, with frequency and annualization specified. Expenses create a persistent drag, while cash balances, sampling, dividends, taxes and rebalances can create variable differences. A constant −0.10% difference per interval has zero variation and consistently negative performance.

Inspect the effective portfolio composition file, creation basket, quantities, corporate actions, cash component and index rebalance dates. A basket can differ from reported holdings. Execution liquidity depends on quote depth, underlying capacity, hedge cost and creation access. An ETF’s historical screen volume alone is an incomplete capacity measure.

**Tracking difference versus tracking error**  If the fund underperforms its benchmark by 2 bp every day, the daily active return averages −2 bp while its sample standard deviation is zero. The repeated drag compounds even though daily tracking error is zero. Align distributions, valuation times and currency before assigning differences to fees, sampling or trading costs.

**Interview follow-up**  What is the risk of using yesterday’s basket?

An index change or adjustment may alter shares and cash. A stale basket can create failed delivery, residual exposure or a misleading NAV comparison.

### Why can a daily leveraged ETF lose on a flat underlying path?

**Syllabus**  Leveraged ETFs · Inverse ETFs · Daily reset · Compounding and path dependency · ETF versus mutual fund · ETF execution considerations · NAV discrepancy investigation · ETF creation and redemption simulator

An index moving from 100 to 110 then back to 100 gains 10% and loses 9.0909%. A daily 2× model moves 100 → 120 → 98.1818 before costs. A daily −1× model moves 100 → 90 → 98.1818. Each daily objective can be met while the multi-day result differs from a simple multiple. Daily rebalancing and compounding drive path dependence.

Unlike the ordinary open-end mutual fund’s next applicable NAV process, an ETF investor can trade at intraday bid and ask. Compare the spread, underlying session overlap and available size. For a suspected NAV break reproduce assets, FX, liabilities, shares outstanding, pricing time and pending creation units. In a toy creation at exact NAV, adding $1m assets and 50,000 shares to $200m and 10m shares keeps NAV $20. A one-sided posting changes it falsely.

**Interview follow-up**  How do you test a creation reversal?

Apply the exact redemption basket and cash, then compare restored assets and shares under unchanged marks. Real fees and market moves require separate attribution.

### Quick revision

Reconcile primary basket economics to NAV and secondary trading to executable quotes. Measure tracking and path dependence separately.

### Solved practice

**A creation adds $1m of assets before its 50,000 shares post. What false NAV appears?**

Hint — Hold the old denominator constant.

**Solution**  $201m / 10m = $20.10, a spurious 0.5% rise. Once shares reach 10.05m, NAV returns to $20 under unchanged marks.

### Further reading

- [SEC / ETFs](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-24)
- [SEC / ETF mechanics](https://www.investor.gov/introduction-investing/investing-basics/glossary/authorized-participants)
- [SEC / Daily reset funds](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-alerts/sec)
- [FINRA — Measuring investment returns](https://syndication.finra.org/content/how-are-your-investments-doing-returns-explained)

---

<a id="ch-10-10"></a>

## 10.10  Mutual Funds

A mutual fund order specifies a subscription or redemption under a dealing and valuation policy. At receipt the final unit price can be unknown.

### Who performs which function?

**Syllabus**  Mutual fund structure · Asset management companies · Fund managers · Unit holders · Open-ended funds · Closed-ended funds · Equity funds

The asset management company organizes investment operations. Portfolio managers make decisions within the mandate. Investors own units or shares of the fund. Administrators calculate valuations and transfer agents maintain ownership records under the relevant arrangements. Custody is a separate responsibility. An open-ended fund issues and redeems units under its terms. A closed-end fund typically has a more fixed capital base with shares changing hands at market prices, potentially away from NAV.

Equity funds primarily hold shares. Debt funds expose investors to rates and credit as well as liquidity. The label alone does not define geographic, leverage or concentration constraints. Read the actual prospectus.

**Interview follow-up**  Why can two share classes of the same portfolio have different returns?

Charges, currency hedging, distribution policy and launch dates can differ. Compare the same class on the same basis.

### How do strategy and valuation interact?

**Syllabus**  Debt funds · Hybrid funds · Index funds · Money market funds · Active management · Passive management · NAV calculation

Hybrid funds combine asset classes. Index funds track a specified benchmark, often through sampling or replication. Money market funds invest in short-term instruments under the applicable rules. They retain liquidity and credit risks. Active management exercises discretion. Passive management still requires trading, handling distributions and responding to index changes.

A fund with $10m of securities, $200,000 cash, $50,000 receivables and $250,000 liabilities has $10m net assets. With 500,000 units NAV is $20. AUM growth can arise from subscriptions without positive performance. Record whether flow recognition precedes or follows the valuation point.

**Interview follow-up**  What is the simplest NAV invariant?

A fair-price subscription changes total assets and shares proportionally under unchanged marks and no fees. An unexplained NAV jump suggests asymmetric recording.

### Which price does an investor receive?

**Syllabus**  Assets Under Management · Subscription · Redemption · Cut-off times · Forward pricing · Expense ratio · Entry and exit charges where applicable · Portfolio turnover

Capture time at the authorized receiving point, valid order status, business calendar, share class and applicable dealing cutoff. Forward pricing applies the next applicable computed NAV under the fund’s rules. A displayed prior NAV is illustrative. A cash subscription divided by applicable NAV creates units after charges. A redemption extinguishes units for cash net of applicable fees. Reconcile fractional rounding and residual amounts.

An expense ratio represents ongoing fund costs reflected through accruals. Entry and exit charges depend on the product and jurisdiction. Portfolio turnover can create trading costs and taxable distributions. Avoid deducting a fee again from a historical NAV return already net of it.

**Forward pricing and a late order**  An accepted subscription of 1,000 earns 40 units at the applicable next NAV of 25 before charges. If the valid receipt falls past the cutoff and the next NAV is 25.50, the same cash buys about 39.2157 units subject to fund rounding. Check the legally relevant receipt point, calendar, share class and pricing status before correcting the allocation.

**Interview follow-up**  What if an intermediary sends the file after cutoff?

Check contractual receipt authority, original valid order timestamp, local time and allowed workflow. A late file alone does not prove the investor submitted late.

### How do you track distributions and recurring subscriptions?

**Syllabus**  Dividend and distribution options · Systematic investment plans · Fund accounting · Benchmark performance · Tracking error · Mutual fund versus ETF · Mutual fund processing lifecycle · NAV calculation simulator

A cash distribution reduces assets and generally NAV by the distributed amount absent other changes. Reinvestment uses the applicable price to issue units. A systematic investment plan invests fixed amounts periodically, buying more units at lower prices. Two $100 contributions at $10 and $20 buy 15 units at average cost $13.3333, distinct from the simple price average.

Fund accounting reconciles holdings, cash, income accruals, liabilities and units before valuation approval. Compare total returns with a comparable benchmark and calculate tracking error on periodic differences. For ETF comparison include secondary-market spread and commissions. For mutual funds verify the sequence from valid receipt to pricing, unit posting, cash settlement and confirmation.

**A distribution changes units or cash**  An investor holds 100 units at 12 before a 0.30 distribution per unit. With no market move, theoretical ex-distribution NAV is 11.70. Total wealth is 1,170 in units plus 30 cash. Reinvesting at 11.70 adds about 2.5641 units. Comparing unadjusted NAVs alone would show a fictitious loss.

**Interview follow-up**  How can a fund distribute income and still show no economic gain?

A move from NAV 20 to 19 plus a $1 cash distribution leaves wealth unchanged before tax. Price-only performance would show a misleading loss.

### Quick revision

Use the applicable dealing point, the correct share class and balanced asset and unit changes. Compare total returns.

### Solved practice

**Subscribe $50,000 at NAV $20 with a 1% charge taken from the subscription. Simulate new fund totals using the earlier example.**

Hint — Only invested cash enters this simplified fund.

**Solution**  Charge $500, invested $49,500 and new units 2,475. Net assets become $10,049,500 and units 502,475. NAV remains $20, excluding other changes.

### Further reading

- [SEC / Mutual funds](https://www.investor.gov/introduction-investing/investing-basics/glossary/mutual-funds)
- [SEC / ETFs](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-24)
- [FINRA — Measuring investment returns](https://syndication.finra.org/content/how-are-your-investments-doing-returns-explained)

---

<a id="ch-10-11"></a>

## 10.11  Structured Products

A structured note is an issuer obligation whose cash flows depend on a formula. Always draw the timeline and test what happens just above and below each threshold.

### How do debt and derivative components interact?

**Syllabus**  Structured product fundamentals · Debt and derivative components · Principal-protected notes · Capital-at-risk notes · Equity-linked notes · Reverse convertibles · Barrier products · Autocallables

A conceptual principal-protected note combines an issuer debt claim with option exposure. Repayment may apply only at maturity and depends on issuer solvency. Capital-at-risk notes can pass underlying losses to the holder. An equity-linked note ties payments to a share or index. A reverse convertible can economically resemble lending to the issuer while writing downside protection, receiving an enhanced coupon in exchange for potential stock delivery or loss.

A barrier product changes behavior when an observation crosses a threshold. An autocallable can redeem early automatically on specified observation dates, ending future exposure and coupons. The label alone does not define the payoff. Read the term sheet.

**Interview follow-up**  Is a protected amount a guaranteed secondary sale value?

No. Before maturity rates, issuer spread, embedded option value, liquidity and dealer charges affect the exit. Protection is conditional on the promise being honored.

### How do participation, caps and observation rules change returns?

**Syllabus**  Participation rates · Caps · Floors · Barriers · Observation dates · Coupon conditions · Knock-in and knock-out features

A 100-principal note pays principal plus 80% of positive index return capped at a 12% bonus. At +10% the bonus is 8. At +30% it is capped at 12. At −20% the stated protected example pays 100 assuming issuer performance. A floor limits a specified payoff component. A barrier can instead switch the entire payoff regime.

Record each observation date, time, source, business-day adjustment, inclusive comparator, coupon threshold and any memory rule. A knock-in activates a feature, while a knock-out removes one. Continuous monitoring and maturity-only monitoring can produce different outcomes on the same ending spot.

**Interview follow-up**  Why test exactly on the barrier?

Using greater-than where the contract specifies at least changes an entire coupon or principal outcome. Use the contract’s rounding before comparison.

### What matters in a worst-of autocallable?

**Syllabus**  Underlying baskets · Worst-of products · Issuer credit risk · Liquidity risk · Early redemption · Product valuation intuition

A weighted basket combines component returns. A worst-of note can depend on the lowest normalized performance, so averaging components is invalid. Correlation affects the probability of one poor performer. The investor bears issuer credit and secondary liquidity risk alongside the embedded derivative. A strong market can cause early redemption and reinvestment at less favorable rates.

Value by projecting permitted paths and discounting contract cash flows with appropriate credit and funding assumptions. Account for volatility, correlation, dividends and exercise timing. A single terminal forecast cannot value path-dependent coupons.

**Two paths with the same terminal level**  Assume an autocall pays 105 on the first scheduled observation at or above 100. Otherwise at expiry it repays 100 if the final level is at least 70 and pays the final level below 70. Path A observes 102 then 65. Path B observes 98 then 65. A already paid 105, while B pays 65. An implementation reading only final prices cannot value this contract.

**Interview follow-up**  If A finishes at 130% and B at 65%, can their average trigger a 90% worst-of coupon?

No. The relevant worst ratio is 65%. A weighted-average structure would require a different test.

### How do you simulate a path-dependent note?

**Syllabus**  Scenario-based payoff calculations · Lifecycle management · Reference data complexity · Structured product payoff simulator

Assume principal 100. On each annual observation pay 5 if the worst asset is at least 80% of initial. No memory. Autocall at or above 100% while outstanding. If never called, redeem 100 at final ratios of at least 70%, otherwise pay 100 times the final ratio. Test coupon, call and maturity in the stated order and never pay principal twice.

| Worst ratios | Cash by observation | Reason |
|---|---|---|
| 105%, then irrelevant | 105 only | First coupon and immediate redemption |
| 90%, 75%, 85% | 5, 0, 105 | Two coupons, protected maturity |
| 82%, 65%, 60% | 5, 0, 60 | First coupon and downside participation |

Store initial fixings, observation history, holiday conventions, adjusted underlyings, coupon state and redemption flag. Replay corrected observations under an authorized process and reconcile all previously paid amounts.

**Interview follow-up**  What lifecycle defect is most dangerous after a call?

Continuing future observations or paying principal again. Close the contract and reconcile canceled future schedule entries.

### Quick revision

Draw the timeline. Apply observation, coupon, termination and maturity rules in contract order, including equality and missed coupons.

### Solved practice

**Run the sample note at 79%, 100%, 50%. What cash flows occur?**

Hint — Stop at the first qualifying call.

**Solution**  First coupon is zero. Second observation pays 5 plus principal 100 and closes the note. Third ratio has no effect. This assumes the stated issuer pays in full.

### Further reading

- [SEC / Structured notes](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-76)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)

---

<a id="ch-10-12"></a>

## 10.12  Money Markets

A cash desk can be solvent overall and still miss a same-day payment. Project available funds by currency, account, settlement time and maturity before comparing yields.

### Which instruments serve a short-term funding need?

**Syllabus**  Short-term funding · Liquidity management · Treasury bills · Commercial paper · Certificates of deposit · Repurchase agreements · Reverse repurchase agreements · Interbank lending · Overnight lending · Money market funds

Treasury bills commonly issue at discount and redeem at face. Commercial paper is short-term corporate funding, often unsecured, though asset-backed structures exist. Certificates of deposit are bank obligations with stated maturity and rates. A repo raises cash against a security with an agreed repurchase. The same trade is a reverse repo to the cash provider. Interbank funds may be unsecured or secured. Overnight describes tenor rather than collateral quality.

A money market fund pools short-term holdings. Its shares are not identical to a direct bill or bank deposit. Compare dealing cutoff, redemption timing, portfolio liquidity, fees and credit risk. A higher-yield instrument that matures after payroll cannot meet that payment without financing.

**A liquidity ladder**  A treasury desk needs 2 million tomorrow. A bill maturing next week and a one-week certificate of deposit do not automatically provide next-day cash. Compare available cash, maturing placements, repo capacity and realizable sale proceeds after haircuts. Track settlement timing as well as yield. Commercial paper adds issuer credit risk and rollover dependence.

**Interview follow-up**  What does a liquidity ladder show?

Group expected available balances, inflows, outflows and committed funding by date and time. Stress delayed receipts and collateral calls. Report the worst cumulative gap rather than only end-of-day cash.

### Why does the same bill have multiple yields?

**Syllabus**  Discount instruments · Interest-bearing instruments · Discount yield · Money market yield · Bond equivalent yield · Day-count conventions · Maturity calculations

For face F, price P and actual days d, a US-style bank discount yield is (F−P)/F × 360/d. An investment or money-market yield can use (F−P)/P × 360/d. A simple short-bill bond-equivalent example uses invested cash and 365 days. Longer maturities and conventions can require another calculation. Interest-bearing placements instead accrue on invested principal under the agreed basis.

A 90-day bill costing 98,750 and paying 100,000 earns 1,250. Discount yield is 5.00%. Simple investment yield on 360 is 5.0633%, and on 365 is about 5.1336%. The payment is unchanged. Validate the actual settlement-to-maturity interval, leap years and market adjustment convention.

**Quote the denominator**  A 90-day bill costs 98.5 and redeems at 100. Bank discount yield is 1.5/100 × 360/90 = 6%. Simple ACT/360 investment yield is 1.5/98.5 × 4 = 6.0914%. A simple ACT/365 alternative is 6.1760%. Specify the actual instrument’s conversion convention before labeling a measure bond-equivalent.

**Interview follow-up**  How do you compare a deposit quoted Actual/365 with this bill?

Convert both into cash growth over the same dates and invested amount, then compare liquidity, settlement, fees and credit. Do not compare two headline rates using different bases.

### How do policy and market funding interact?

**Syllabus**  Central bank operations · Policy rates · Secured overnight rates · Credit risk · Liquidity risk · Settlement conventions

Central banks can add or absorb liquidity through market operations and administered facilities. Policy settings influence but do not fix every private funding rate. Secured overnight rates such as SOFR reflect a defined financing market and methodology. Unsecured rates also incorporate counterparty credit. Collateral scarcity can materially change a specific repo rate.

Check settlement instructions, cutoff, same-day availability, rollover risk and concentration. If an issuer cannot refinance maturing paper, a short maturity can transmit rather than eliminate liquidity stress.

**Floating funding risk**  Borrow 10 million overnight at 5% using ACT/360. One day costs 1,388.89. A 25 bp rise adds 69.44 for the next day on unchanged principal. A secured overnight reference reflects its own transaction population. An unsecured issuer may pay a materially different rate. Model weekends and the actual calendar-day accrual explicitly.

**Interview follow-up**  Is overnight always low risk?

Short duration reduces sensitivity to rate moves, but a failed rollover, missing cash leg or credit event can still create a substantial funding shortfall.

### How do you value a discount instrument?

**Syllabus**  Short-term instrument pricing · Treasury bill pricing calculator · Money market yield comparison

Under the stated bank-discount convention P=F(1−yd/360), with y the annual decimal discount rate. Under a simple investment yield use P=F/(1+yd/B), B denoting the agreed basis. Check positive price, day count and whether displayed yield is a percent. Compare the two prices before calculating the trade amount.

**Interview follow-up**  What if the system values a bill using coupon logic?

It can invent interim interest and distort price, yield and cash projection. Use the correct zero-coupon instrument type and verify the redemption date.

### Quick revision

Convert funding choices into dated cash amounts on a common basis, then evaluate liquidity and credit.

### Solved practice

**Face $1m, 60 days, 4.8% discount yield on 360. Calculate price and the simple investment yield on 360.**

Hint — Use face for the discount and invested amount for the investment rate.

**Solution**  Discount $8,000. Price $992,000. Investment yield 8,000/992,000 × 6 = 4.8387%. Check settlement proceeds against $992,000.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [New York Fed / Repo](https://www.newyorkfed.org/markets/domestic-market-operations/monetary-policy-implementation/repo-reverse-repo-agreements)
- [New York Fed / Reference rates](https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates)
- [SEC / Mutual funds](https://www.investor.gov/introduction-investing/investing-basics/glossary/mutual-funds)

---

<a id="ch-10-13"></a>

## 10.13  Securities Financing

A desk can have a confirmed equity sale and still lack securities available for delivery. Trace the loan, collateral and cash obligations independently of the trade.

### What is the difference between a locate and a stock loan?

**Syllabus**  Securities lending · Securities borrowing · Lenders and borrowers · Prime brokerage · Stock loan desks · Borrow availability · Locate process · Easy-to-borrow securities

A beneficial owner can lend securities through an agent. A borrower, often supported by a prime broker or stock loan desk, obtains securities and owes equivalent securities back. The desk sources inventory, negotiates fee and collateral and monitors availability. A locate documents applicable evidence of borrowability under the relevant short-sale framework. It does not by itself deliver securities. Confirm actual borrowing, allocation, timing and settlement.

Easy-to-borrow and hard-to-borrow classifications reflect supply, demand and applicable rules. Availability can disappear or be reserved elsewhere. Check quantity, account, market, timestamp, reuse limits and expiry of evidence. Never infer guaranteed availability from yesterday’s rate.

**Interview follow-up**  What role does the prime broker play?

Depending on the agreement it can finance positions, arrange borrow, manage margin and provide clearing or custody interfaces. Identify the actual lender, agent and obligor.

### How do you value the loan and collateral?

**Syllabus**  Hard-to-borrow securities · Borrow fees · Rebate rates · Collateral · Cash collateral · Noncash collateral · Haircuts · Collateral valuation · Margin maintenance

A simple fee estimate is marked loan value × annual fee × days/basis. Borrow 10,000 shares at $40 for three days at 6% Actual/360. Gross fee is $200. With cash collateral a rebate arrangement can return part of earned interest to the borrower, sometimes at a negative rate. Read the agreement before combining fees and rebates. Noncash collateral introduces eligibility, haircut and currency effects.

At 102% collateralization, $400,000 of stock requires $408,000. If stock rises to $42, required collateral becomes $428,400, a $20,400 shortfall if unchanged. A 2% haircut on collateral instead gives eligible value 98% of the collateral market value. To cover $400,000 under that definition requires $408,163.27. Specify the denominator.

**A stock-loan margin call**  Borrow 1,000 shares at 40 with collateral required at 105% of current marked value. Initially post 42,000. At 43, the requirement rises to 45,150. Absent thresholds or other changes, deliver another 3,150. A daily borrow fee quoted on market value uses its own rate base and is distinct from this collateral movement.

**Interview follow-up**  Why can exposure rise even when the share price is flat?

Posted collateral can fall in price, change haircut, lose eligibility or depreciate in currency terms. Compare both sides of the margin equation.

### What happens when a lender recalls before a dividend?

**Syllabus**  Manufactured dividends · Recall · Return · Buy-ins · Failure to deliver

A manufactured dividend is a contractual substitute payment when the lender would otherwise have received a distribution, subject to loan terms and tax treatment. A recall requests return of equivalent units. Confirm deadline, custody delivery, substitute borrow if permitted and the economic entitlement. A borrower buying back stock has not necessarily returned it. Fees may run until actual return under the agreement.

A failed delivery can trigger closeout or buy-in procedures under market and contract rules. Review notification times, delivery status, costs and authority. Reconcile old and new loans separately during a replacement.

**Interview follow-up**  Can selling the shares held by an investor automatically end its outstanding loan?

No. The agent must manage recall or other permitted settlement arrangements and verify the actual return.

### How does repo differ from a securities loan?

**Syllabus**  Repurchase agreements · Reverse repos · Repo rates · General collateral · Special collateral · Bilateral repo · Triparty repo · Title transfer concepts · Counterparty exposure · Settlement

A repo exchanges securities for cash and reverses on agreed terms. The cash borrower describes a repo, the lender a reverse repo. A securities loan is often driven by the need for a particular security. Repo can be funding-driven or security-driven. General collateral accepts a class of eligible securities. A special is a particular sought-after issue that can command a lower repo rate.

A bilateral repo uses the parties’ agreed operations. A triparty agent can handle eligibility, valuation, allocation and substitutions. The agent need not guarantee the counterparties. Many arrangements transfer title with an obligation to return equivalent securities. Confirm the actual legal structure, enforceable netting, margin and default terms. Track opening delivery, daily marks, income, substitutions and closing settlement.

**Repo margin versus interest**  Securities worth 100,000 at a 2% haircut support 98,000 cash. At 5% simple ACT/360 for three days, interest is 40.83. If collateral falls to 97,000, the same haircut supports only 95,060. The resulting 2,940 cash-equivalent shortfall is a mark adjustment under this simplified rule, separate from repurchase interest.

**Interview follow-up**  What remains after adequate initial collateral?

Potential price jumps, liquidation costs, wrong-way risk, failed delivery and legal or operational uncertainty. Test collateral liquidity under stress.

### How do you reconcile financing charges and shortfalls?

**Syllabus**  Securities financing lifecycle · Stock borrow cost calculator · Repo interest calculator · Collateral shortfall investigation

On $5m cash borrowed for seven days at 4.5% Actual/360, simple repo interest is $4,375. Closing repurchase money is $5,004,375 before adjustments. Reconcile opening principal, date interval, signed rate, margin movements, substituted collateral and any coupon compensation. A margin deposit is not an additional interest expense.

For a shortfall compare both valuations at the same mark and FX cutoff, loan quantities, unsettled returns, eligible collateral after haircuts and thresholds. Compare previous call, posted cash and actual receipt before issuing another instruction.

**Interview follow-up**  Why can a one-day mismatch be material?

On a large or hard-to-borrow position, weekends, delayed return and the contractual inclusion of start or end dates materially affect accrual. Reconstruct daily balances.

### Quick revision

Distinguish availability evidence, delivered loan, collateral, manufactured income and actual return. Define the haircut denominator.

### Solved practice

**Loan value $750,000 with a 105% collateral target. Existing eligible collateral $760,000. Calculate shortfall and two days of 8% borrow on Actual/360.**

Hint — Keep collateral and expense separate.

**Solution**  Requirement $787,500 leaves $27,500 collateral due. Borrow fee is 750,000 × 0.08 × 2/360 = $333.33. Neither amount substitutes for the other.

### Further reading

- [SEC — Regulation SHO](https://www.sec.gov/investor/pubs/regsho.htm)
- [New York Fed / Repo](https://www.newyorkfed.org/markets/domestic-market-operations/monetary-policy-implementation/repo-reverse-repo-agreements)
- [ISLA / Securities lending](https://www.islaemea.org/assets/smart-pdfs/isla-securities-lending-market-report-march-2021/files/downloads/ISLA_SLReport_Feb2021_final.pdf)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)

---

<a id="ch-10-14"></a>

## 10.14  Cross-Asset Comparison and Integration

Build one portfolio record from several unlike claims. The goal is to preserve the legal and operational units of every leg while producing comparable economic risk.

### What must a multi-asset order model preserve?

**Syllabus**  Instrument structure · Ownership or contractual obligation · Trading venues · Trading hours · Order types · Price quotations · Quantity conventions · Contract multiplier · Tick size

| Product | Trading unit and quote | Contract or ownership | Execution and calendar |
|---|---|---|---|
| Equity or ETF | Shares × currency per share | Ownership or fund interest | Listed sessions, auctions, market or limit |
| Bond | Face × full price / 100 | Issuer debt claim | Dealer or platform, RFQ validity |
| Future | Contracts × points × multiplier | Cleared contractual exposure | Contract session and delivery month |
| Option | Contracts × premium scale | Right or obligation | Single or complex book, exercise cutoff |
| FX | Base amount × quote per base | Two currency legs | Streams or requests, pair calendars |
| Swap | Notional × rate × accrual | Scheduled exchanges | Bilateral or platform terms and fixings |

Store tick size, quotation denominator, base and settlement units, signed side, trading hours, market phase and order features in versioned instrument-specific rules. A stock tick is a price increment. A futures cash tick includes its multiplier. A bond quotation can be fractional. A generic decimal places field cannot enforce all three.

**Interview follow-up**  Why not store everything as shares and price?

Face, contracts and base currency have different settlement and exposure semantics. A shared envelope can hold order identity and permissions while a typed payload owns the unit conversions.

### How do you combine exposures and risk?

**Syllabus**  Notional amount · Leverage · Margin · Collateral · Profit and loss · Market data · Reference data · FIX representation

Calculate signed position, gross reference notional, market value, collateral and dated cash separately. A future can create leverage with small posted margin and large sensitivity. Option premium is neither underlying notional nor maximum writer loss. Compute linear P&L as signed units times the relevant price change and scale, with separate income, financing and FX. Reprice nonlinear exposures using suitable models. Avoid counting variation payments again as independent P&L.

Preserve raw market data, source times, reference revisions and instrument mappings. In FIX an equity symbol may suffice under a narrow profile. A dated contract needs maturity, an option needs strike and put/call, FX needs amount currency and settlement terms, and a swap requires schedules beyond an ordinary equity ticket. Confirm the actual message profile before translating.

**Interview follow-up**  What can you aggregate across assets?

Convert cash and scenario P&L into one reporting currency at an explicit cutoff. Aggregate like sensitivities such as DV01 by curve or equity delta by underlying. Adding contract counts or raw Greeks across incompatible units is meaningless.

### Which lifecycle risks survive a zero net market exposure?

**Syllabus**  Settlement · Expiry · Corporate actions or lifecycle events · Risk measures · Clearing · Counterparty exposure · Production failures · OMS and EMS implementation requirements

A stock split changes comparable units. A future expires or rolls. An option may create underlying delivery. FX has two payment legs. A swap fixes and pays repeatedly. A bond redeems or amortizes. Each requires separate event processing, clearing eligibility and counterparty attribution. Monitor beta, DV01, volatility sensitivity, FX delta, credit exposure, funding and margin. A zero beta estimate can still leave basis, liquidity, expiry and settlement risks.

An OMS should preserve typed intent, order history, allocations, due movements and permissions. An EMS needs live market-specific rules, executable quotes, routing and recovery. Protect against stale mappings, wrong multipliers, missing adjustments and double postings. A common event envelope should carry source, scoped identity, effective date, receipt time and correction link.

**Interview follow-up**  What is the highest-value cross-asset regression test?

Replay a dated instrument change alongside a late historical fill. Verify old and new units, cash and exposure against independent records and ensure no current reference map silently rewrites the past.

### Can you walk through a complete multi-asset incident?

**Syllabus**  Build an integrated multi-asset case study.

A USD fund buys 10,000 EUR shares at €40, locks €400,000 funding at $1.10 per EUR for the share settlement date and sells two USD index futures at 4,400 with $50 multiplier. Assume beta one and an aligned index. The stock costs $440,000 at the locked conversion. Two shorts give −$440,000 initial market notional. The FX trade funds the purchase. After spending the euros, the foreign asset itself still has currency exposure.

If the stock rises 2% to €40.80 and index rises 88 points, stock gains €8,000 or $8,800 at unchanged FX. Futures lose 2 × 88 × 50 = $8,800. Net market result is zero before costs. Futures variation still needs $8,800 cash on its own deadline. If the OMS used multiplier 5 it would book only −$880 and show a false $7,920 gain.

**Investigation**  Freeze affected sizing → Compare series and raw fills → Recreate one tick → Revalue portfolio → Verify collateral and settlement → Approve recovery

Compare contract ID and dated multiplier with clearing, recover the affected interval, reconcile variation, update risk and client reports, then test both standard and small-size contracts. Check the equity and FX value dates and actual custody credits separately. No new hedge follows from a display error alone.

~~~python
"""Independent deterministic checks for chapters 10.08–10.14."""
from math import isclose
def producer(q, sale, contracts, size, start, end):
    return (q*sale+contracts*size*(start-end))/q
assert isclose(producer(50000,5.30,10,5000,6,5.5),5.80)

def nav(assets, units):
    if units <= 0:
        raise ValueError('undefined NAV')
    return assets / units
assets, units = 200000000, 10000000
for direction in [1,-1]:
    assets += direction*1000000
    units += direction*50000
    assert nav(assets,units) == 20
assert nav(10000000+49500,500000+2475) == 20

def note(ratios):
    cash = []
    for i, level in enumerate(ratios):
        payment = 5 if level >= .8 else 0
        if level >= 1:
            return cash+[payment+100]
        if i == len(ratios)-1:
            payment += 100 if level >= .7 else 100*level
        cash.append(payment)
    return cash
assert note([.79,1,.5]) == [0,105]
assert note([.82,.65,.60]) == [5,0,60]
assert note([.8,.7]) == [5,100]

def bill(face,days,discount):
    p = face*(1-discount*days/360)
    if p <= 0 or days <= 0:
        raise ValueError('invalid bill')
    return p, (face-p)/p*360/days
print('Price and annual investment yield',bill(1000000,60,.048))
def interest(amount,rate,days):
    return amount*rate*days/360
print('Loan fee, repo interest, collateral call',
      interest(400000,.06,3), interest(5000000,.045,7),420000*1.02-408000)
for fx in [1.10,1.08]:
    stock = 10000*40.8*fx-440000
    futures = -2*88*50
    print('FX, equity, variation, net',fx,stock,futures,stock+futures)
    assert isclose(stock+futures, 408000*(fx-1.10), abs_tol=1e-7)
~~~

**Interview follow-up**  How would you stress the simplified hedge?

Move FX while holding local shares fixed, vary beta and correlation, shift settlement dates and raise margin. Report market P&L and the peak cash deficit as separate outcomes.

### Compare all 14 product areas

Each column follows one representative contract. Compare how a unit of size becomes a cash obligation, then identify the event most likely to break reconciliation. Confirm trading hours, tick rules, FIX fields, margin and settlement against the actual contract and venue.

#### Equities and Fixed income

| Dimension | Equities | Fixed income |
|---|---|---|
| Instrument structure | Listed ordinary share | Plain fixed-rate bond |
| Ownership or contractual obligation | Residual ownership with class-specific rights | Creditor claim on coupons and principal |
| Trading venues | Exchange or off-exchange dealer | Dealer request for quote (RFQ) or electronic book |
| Trading hours | Local sessions, auctions and possible extensions | Dealer hours and settlement cutoffs |
| Order types | Market, limit, auction | Firm quote response or limit |
| Price quotations | Currency per share | Often clean price per 100 or yield |
| Quantity conventions | Shares subject to lot rules | Face value in allowed denominations |
| Contract multiplier | One per ordinary share | Face divided by quote basis for cash |
| Tick size | Instrument and price band determine increment | Fractional or decimal increments per issue |
| Notional amount | Shares × price | Outstanding face |
| Leverage | Borrowing can magnify exposure | Repo may finance inventory |
| Margin | Cash purchase or broker credit rules | Outright cash or financing terms |
| Collateral | Financed shares may secure the loan | Eligible bonds can secure funding after haircut |
| Profit and loss | Price change × shares plus dividends less costs | Full-price move × face / 100 plus paid coupons |
| Market data | Quotes, trades, depth and imbalances | Executable quotes, yield curves and spreads |
| Reference data | Share class, venue, currency and split factors | Coupon schedule, day count and redemption |
| FIX representation | Instrument ID, side, shares, order type and price | Security ID, face, price type and settlement date |
| Settlement | Securities against cash on local cycle | Full price including applicable accrued interest against delivery |
| Expiry | Open-ended while outstanding | Stated maturity |
| Corporate actions or lifecycle events | Splits, dividends, rights and mergers | Coupon, redemption or default |
| Risk measures | Delta, beta and liquidity | DV01, duration and spread sensitivity |
| Clearing | Often a central counterparty (CCP) for eligible trades | Bilateral or eligible CCP service |
| Counterparty exposure | Broker and unsettled delivery risk | Issuer default and settlement exposure |
| Production failures | Split-adjusted quantity with old price | Accrued interest added twice |
| OMS and EMS implementation requirements | Apply dated corporate actions and check lot and session | Normalize dealer quotes and compute dirty cash by value date |

#### Futures and Options

| Dimension | Futures | Options |
|---|---|---|
| Instrument structure | Cash-settled index future | Listed equity call, premium paid up front |
| Ownership or contractual obligation | Both sides owe marked differences | Holder can buy, assigned writer must deliver |
| Trading venues | Listed derivatives exchange | Options exchange |
| Trading hours | Defined sessions with breaks | Series session and exercise cutoff differ |
| Order types | Limit, market or calendar spread | Single-leg limit or complex spread |
| Price quotations | Index points | Premium per underlying unit |
| Quantity conventions | Whole contracts | Contracts |
| Contract multiplier | Currency per point by series | Series premium multiplier and deliverable may differ after adjustment |
| Tick size | Point tick × multiplier gives cash tick | Premium and class dependent |
| Notional amount | Price × multiplier × count | Reference size often spot × deliverable shares × count |
| Leverage | Exposure exceeds posted performance bond | Small premium can create high sensitivity |
| Margin | Initial margin, maintenance and variation payments | Buyer pays premium, writer may post margin |
| Collateral | Clearing-eligible cash or securities under applicable rules | Covered shares or eligible margin assets |
| Profit and loss | Signed point movement × multiplier × contracts | Long expiry intrinsic value less premium, scaled by contract terms |
| Market data | Book, settlement prices and calendar spreads | Option quotes, underlying and volatility surface |
| Reference data | Contract month, multiplier and final fixing | Strike, style, expiry and adjusted deliverable |
| FIX representation | Maturity and instrument ID plus contract quantity | Series ID or expiry, strike and put/call plus quantity |
| Settlement | Variation cash flows and final cash difference | Premium, then possible underlying exchange at strike |
| Expiry | Last trade and final settlement schedule | Exercise deadline per series |
| Corporate actions or lifecycle events | Roll or final fixing | Assignment, exercise and contract adjustments |
| Risk measures | Delta, basis and liquidity stress | Delta, gamma, vega and theta |
| Clearing | CCP via clearing member | Listed clearinghouse |
| Counterparty exposure | Clearing member risk and funding demands | Broker exposure and assignment obligations |
| Production failures | Small contract mapped to full multiplier | Stale deliverable after merger |
| OMS and EMS implementation requirements | Enforce series expiry and reconcile settlement variation | Support complex legs, exercise decisions and resulting shares |

#### Cryptocurrency and Foreign exchange

| Dimension | Cryptocurrency | Foreign exchange |
|---|---|---|
| Instrument structure | Spot digital token | Deliverable spot currency pair |
| Ownership or contractual obligation | Balance claim at venue or direct control in self-custody | Exchange two amounts on agreed value date |
| Trading venues | Centralized venue or on-chain pool | Dealer streams, RFQ or electronic book |
| Trading hours | Often continuous, subject to maintenance | Overlapping weekday sessions and holiday cutoffs |
| Order types | Book limit or swap with minimum output | Stream acceptance, RFQ or limit |
| Price quotations | Quote asset per base token | Quote currency per unit of base |
| Quantity conventions | Fractional base units or spend amount | Amount in specified dealt currency |
| Contract multiplier | One per whole token, convert raw units by decimals | One per base unit when amount is in base |
| Tick size | Venue price step or pool pricing rules | Pair and venue increment, sometimes fractional pip |
| Notional amount | Token amount × price | Base and matching quote principal |
| Leverage | No borrowing assumed for funded spot | Credit lines may permit leveraged positions |
| Margin | Prefunding in this example | Credit terms or broker margin |
| Collateral | Balances at custodian, no separate margin assumed | Agreement-specific credit support |
| Profit and loss | Token change in value less trading and network fees | Signed base amount × rate change in quote currency before financing |
| Market data | Venue books, trades and pool states | Bid, offer, timestamps and executable size |
| Reference data | Network, token address, decimals and pair | Pair priority, calendars and settlement instructions |
| FIX representation | Venue-specific symbol and size if FIX supported, otherwise native interface | Pair, side, amount currency and value date |
| Settlement | Internal credit and independent blockchain withdrawal | Two payments, payment versus payment where eligible |
| Expiry | No contractual maturity for this token | Value date, no option lapse |
| Corporate actions or lifecycle events | Forks, migrations and network pauses | Holiday adjustment or separately traded roll |
| Risk measures | Volatility, liquidity and custody concentration | Currency delta and principal risk |
| Clearing | Internal ledger or protocol settlement | Often bilateral, settlement service may coordinate payments |
| Counterparty exposure | Venue insolvency, custodian or protocol failure | One currency paid while other remains due |
| Production failures | Right ticker on the wrong network | Base and quote inverted |
| OMS and EMS implementation requirements | Check precision, network and withdrawal finality independently | Model both legs and verify currency cutoffs |

#### Swaps and Forwards

| Dimension | Swaps | Forwards |
|---|---|---|
| Instrument structure | Fixed versus floating interest rate swap | Deliverable OTC currency forward |
| Ownership or contractual obligation | Exchange periodic interest differences on a reference amount | Both sides commit to future currency exchange |
| Trading venues | Dealer RFQ or execution platform | Dealer or electronic RFQ |
| Trading hours | Dealer windows and fixing schedules | Dealer sessions and quote validity window |
| Order types | Quote request with direction and tenor | Outright quotation or dated RFQ |
| Price quotations | Fixed rate in percent or basis points as specified | Outright rate or points with agreed scale |
| Quantity conventions | Reference principal in one currency | Principal in named currency |
| Contract multiplier | Accrual fraction scales each coupon | One per base unit for an outright rate |
| Tick size | Agreed rate precision or platform increment | Outright precision and point scale differ |
| Notional amount | Rate calculation principal, normally retained | Base amount and locked quote amount |
| Leverage | Small initial value can conceal large rate sensitivity | Usually limited initial cash versus principal |
| Margin | Clearing or bilateral margin where required | Depends on product and agreement |
| Collateral | Eligible collateral per clearing or credit agreement | Credit support if agreed or required |
| Profit and loss | Change in discounted net cash flows plus payments received net of payments made | Long base at maturity gains base amount × (spot − strike) in quote currency |
| Market data | Discount and projection curves, published fixings | Spot, forward points and discount factors |
| Reference data | Index, resets, compounding, day count and calendars | Value date, calendars, pair and quotation scale |
| FIX representation | Agreed leg components and trade ID with complete confirmation | Tenor or date, currency, rate and point convention |
| Settlement | Periodic net cash when netting applies | Exchange both capitals at agreed rate |
| Expiry | Scheduled termination date | Contractual delivery date |
| Corporate actions or lifecycle events | Fixing, reset, novation or early termination | Amendment, offset, roll or settlement |
| Risk measures | Curve DV01, basis and future exposure | FX delta, carry and counterparty exposure |
| Clearing | Eligible CCP or bilateral | Usually bilateral for this example |
| Counterparty exposure | Positive replacement value after eligible netting and collateral | Replacement and principal settlement risk |
| Production failures | Missing fixing silently treated as zero | Points treated as outright rate |
| OMS and EMS implementation requirements | Generate both schedules and reconcile each reset and cash flow | Validate broken dates and lock both payment instructions |

#### Commodities and ETFs

| Dimension | Commodities | ETFs |
|---|---|---|
| Instrument structure | Physically delivered commodity future | Physical basket exchange-traded fund |
| Ownership or contractual obligation | Long can receive and short must supply eligible inventory on delivery | Ownership of a fund share, indirect exposure to holdings |
| Trading venues | Commodity futures exchange | Secondary exchange and authorized participant primary channel |
| Trading hours | Session hours and delivery notice windows | Exchange session plus separate creation cutoff |
| Order types | Outright limit or calendar spread | Share limit order or creation unit request |
| Price quotations | Currency or cents per physical unit | Market price per share, compare with net asset value (NAV) |
| Quantity conventions | Contracts representing specified physical units | Shares or baskets of creation units |
| Contract multiplier | Units per contract with quote conversion | One in secondary trading, defined shares per creation unit |
| Tick size | Quoted tick × physical units × currency scale | Exchange rule on ETF share |
| Notional amount | Count × units × unit cash price | Shares × market price |
| Leverage | Margin funds a fraction of gross size | Ordinary unleveraged fund in this example |
| Margin | Initial margin and daily variation | Broker margin if financed |
| Collateral | Eligible margin assets, delivery needs separate funding | Financing collateral or creation basket delivery terms |
| Profit and loss | Scaled futures move plus any physical basis and carrying costs | Share return plus distributions less investor costs |
| Market data | Term structure, settlement and location differentials | Quotes, basket prices and NAV with timestamps |
| Reference data | Grade, location, unit, month and notice schedule | Holdings, basket version, creation size and cash component |
| FIX representation | Contract ID, delivery month and count under venue profile | Share order plus separate primary basket workflow |
| Settlement | Daily variation followed by physical delivery if held into delivery | Shares versus cash or primary basket plus cash component |
| Expiry | Notice and last trade dates may differ | Usually indefinite until liquidation |
| Corporate actions or lifecycle events | Roll, tender, assignment and warehouse receipt | Rebalance, distribution, creation and redemption |
| Risk measures | Basis, inventory and curve spread | Tracking error, premium or discount and spread |
| Clearing | CCP with contract-specific delivery arrangements | Exchange clearing and separate primary settlement |
| Counterparty exposure | Clearing and physical delivery performance | Broker, custodian and basket delivery exposure |
| Production failures | Position left open into first notice | Yesterday’s basket prices today’s creation |
| OMS and EMS implementation requirements | Set earlier internal close limits and verify inventory eligibility | Distinguish exchange fills from basket instructions |

#### Mutual funds and Structured products

| Dimension | Mutual funds | Structured products |
|---|---|---|
| Instrument structure | Open-end pooled fund | Issuer note with contingent coupon and barrier |
| Ownership or contractual obligation | Redeemable fund units | Unsecured issuer claim with formula-driven payments |
| Trading venues | Fund, transfer agent or intermediary | Distributor and possible issuer secondary market |
| Trading hours | Dealing cutoff and scheduled valuation | Offer period and dealer liquidity windows |
| Order types | Subscription, redemption or switch | Subscription or dealer RFQ |
| Price quotations | Applicable forward NAV with class-specific charges | Percent of principal or amount per note |
| Quantity conventions | Cash amount or fund units | Notes or accepted denominations |
| Contract multiplier | One per unit with fractional rounding | Denomination and contractual participation factor |
| Tick size | NAV precision and rounding replace a trading tick | Dealer precision per terms |
| Notional amount | Units × applicable NAV | Count × denomination |
| Leverage | No investor borrowing assumed | Embedded derivative may magnify downside |
| Margin | Subscription funding under dealing terms | Cash-funded note in this example |
| Collateral | Usually no investor margin for cash purchase | Unsecured claim in this example |
| Profit and loss | NAV movement plus distributions less applicable investor charges | Redemption plus coupons less purchase price, subject to issuer payment |
| Market data | Published class NAV and valuation timestamp | Underlyings, volatility, correlation and credit spreads |
| Reference data | Share class, cutoff, holidays and fee schedule | Barrier, observation calendar, call rules and payoff terms |
| FIX representation | Cash or unit quantity under fund dealing profile | Note ID and price with separately controlled term sheet |
| Settlement | Cash and unit register updated on fund schedule | Issue cash, conditional payments and redemption |
| Expiry | Generally open-ended | Maturity unless called earlier |
| Corporate actions or lifecycle events | Distribution, reinvestment, suspension or merger | Barrier observation, coupon decision and autocall |
| Risk measures | Portfolio volatility and redemption liquidity | Gap risk, issuer spread, delta and vega |
| Clearing | Transfer agent or fund processing service | Securities settlement, separate issuer hedge arrangements |
| Counterparty exposure | Custody, fund liquidity and intermediary risk | Investor bears issuer credit risk |
| Production failures | Late order receives prior NAV | Missed barrier during observation window |
| OMS and EMS implementation requirements | Record receipt time, hold pending price and reconcile units | Version the payoff and retain evidence for each observation |

#### Money markets and Securities financing

| Dimension | Money markets | Securities financing |
|---|---|---|
| Instrument structure | Short-dated discount Treasury bill | Bilateral fixed-term repo |
| Ownership or contractual obligation | Claim on sovereign for face at maturity | Seller transfers securities and commits to repurchase |
| Trading venues | Auction, dealer or secondary book | Dealer or secured funding platform |
| Trading hours | Auction deadline or dealer session | Funding session and collateral cutoffs |
| Order types | Competitive bid or dealer quote | Negotiate cash, term, collateral and rate |
| Price quotations | Discount rate or price per 100 under applicable convention | Annualized repo rate with day count |
| Quantity conventions | Face denomination | Cash principal and collateral face |
| Contract multiplier | Face / 100 for price quoted per 100 | Cash × day fraction scales interest |
| Tick size | Auction rate precision or secondary price increment | Rate increment or negotiated precision |
| Notional amount | Face due at maturity | Cash advanced, track collateral value separately |
| Leverage | Cash purchase, repo financing possible | Haircut affects financing capacity |
| Margin | No separate margin assumed for paid-up bill | Revalue collateral and meet calls under terms |
| Collateral | May be pledged subject to haircuts | Eligible securities after agreed haircut |
| Profit and loss | Face less purchase cash if held and paid, less financing | Cash lender earns interest less funding and default costs |
| Market data | Bill prices and short-term curves | Repo rates and independent collateral marks |
| Reference data | Issue, maturity, days and yield basis | Eligibility, haircut, day count and payment calendar |
| FIX representation | Issue ID, face and explicit price or yield type | Agreed financing terms, securities and start and end dates |
| Settlement | Securities against discounted cash, face at redemption | Opening exchange and reversing exchange at repurchase price |
| Expiry | Specified short maturity | Fixed end date |
| Corporate actions or lifecycle events | Auction, reopening and maturity | Margin, substitution and income compensation |
| Risk measures | Short rate DV01 and rollover risk | Haircut shortfall, liquidity and wrong-way risk |
| Clearing | Service depends on market and participant | Bilateral here, some trades clear centrally |
| Counterparty exposure | Sovereign and unsettled trade exposure | Closeout loss if collateral liquidation falls short |
| Production failures | Discount basis confused with investment yield | Coupon compensation omitted or margin called twice |
| OMS and EMS implementation requirements | Convert rate on correct denominator and reconcile maturity cash | Link both exchanges and reconcile collateral daily |

### Quick revision

Normalize only at the reporting boundary. Keep native quantities, lifecycle events and settlement evidence intact.

### Solved practice

**Keep the end stock price €40.80 but change the end FX mark to $1.08. The initial share purchase was already funded at $1.10. What is end wealth change including futures?**

Hint — Translate the entire foreign position at today’s rate and compare to initial USD cost.

**Solution**  End stock value €408,000 × 1.08 = $440,640. Equity gains $640 in USD. Futures lose $8,800, leaving −$8,160. The €408,000 exposure times the two-cent FX decline explains the result.

### Further reading

- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [CPMI and IOSCO — Principles for financial market infrastructures](https://www.bis.org/cpmi/publ/d101a.htm)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [CME Group — Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [SEC Investor.gov — Corporate bonds](https://www.investor.gov/introduction-investing/investing-basics/glossary/bonds-corporate)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [BIS / Stablecoins](https://www.bis.org/publications/project-pyxtrial-monitoring-backing-stablecoins.pdf)
- [ISDA / Collateral operations](https://www.isda.org/collateral-management-sop)
- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)
- [SEC / ETF mechanics](https://www.investor.gov/introduction-investing/investing-basics/glossary/authorized-participants)
- [SEC / Mutual funds](https://www.investor.gov/introduction-investing/investing-basics/glossary/mutual-funds)
- [SEC / Structured notes](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-76)
- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [New York Fed / Repo](https://www.newyorkfed.org/markets/domestic-market-operations/monetary-policy-implementation/repo-reverse-repo-agreements)
- [ISLA / Securities lending](https://www.islaemea.org/assets/smart-pdfs/isla-securities-lending-market-report-march-2021/files/downloads/ISLA_SLReport_Feb2021_final.pdf)
