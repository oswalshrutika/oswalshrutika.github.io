# TradePrep  /  Market Data

Subject 09  •  11 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [09.01–05  Market data, history and reference data](#ch-09-01)

- [09.06–10  Top of book, depth and prints](#ch-09-06)

- [09.11–13  Ticks, candles and executable depth](#ch-09-11)

- [09.14–18  Feed handlers and normalization](#ch-09-14)

- [09.19–21  Security identity and symbol changes](#ch-09-19)

- [09.22–25  Distribution and snapshots](#ch-09-22)

- [09.26–31  Gap recovery and book reconstruction](#ch-09-26)

- [09.32–34  Stale, crossed and implausible prices](#ch-09-32)

- [09.35–37  Event clocks, latency and jitter](#ch-09-35)

- [09.38–42  Permission, storage and market state](#ch-09-38)

- [09.43–45  Feed incident and local reconstruction project](#ch-09-43)

---

<a id="ch-09-01"></a>

## 09.01–05  Market data, history and reference data

A price is meaningful only with its instrument, source, time, currency, unit, status and permitted use. Start by asking what the consumer is trying to decide.

### Why would three users see different valid prices?

**Syllabus**  09.01  Market data fundamentals · 09.02  Real-time and delayed data · 09.03  Historical data

Real-time feeds distribute events with finite processing delay. Delayed services deliberately hold updates under defined terms. Historical datasets can incorporate later corrections, cancellations and corporate-action adjustments. A trader, public website and research notebook may be looking at distinct time bases. Compare exchange event time, provider publication and local receipt, then source and price type.

For backtesting, distinguish when a fact applied from when it became known. A corrected close published next morning can be appropriate for final accounting and inappropriate for reproducing yesterday’s execution decision. Keep point-in-time versions and avoid selecting today’s surviving symbols for a historical universe.

**Three clocks for one price**  A tick happened at 09:30:00, reached the gateway 5 ms later and entered history at 09:30:02. An analysis at 09:30:01 can use the captured gateway value only if that was the decision system’s actual input. Using a later corrected historical close introduces information unavailable at decision time.

**Interview follow-up**  Can the last price be fresh while the quote is stale?

Yes. Trades and quotes may use separate streams. Measure the freshness and validity of each dependency independently.

### Which fields belong in the security master?

**Syllabus**  09.04  Reference data · 09.05  Static and dynamic data

Reference data identifies and describes a tradable contract, including listing, currency, lot, tick schedule, multiplier and lifecycle dates. Dynamic data contains observations such as price, size and status. Static is relative. Even a contract multiplier can change after an adjustment. Keep effective times, source authority and correction history. Enrich a market event using the mapping that applied to it.

**Interview follow-up**  Why keep raw values alongside normalized ones?

A wrong decimal factor can look like a market crash. The raw feed and dated scale distinguish source errors from adapter conversion errors.

### Quick revision

Distinguish event time, knowledge time and delivery time. Attach reference data as of the relevant instant.

### Solved practice

**A trade occurs at 10:00. A correction arrives at 10:12. Which price belongs in a simulation of a 10:05 decision?**

Hint — Separate hindsight from available information.

**Solution**  Use the version known to that system at 10:05, with real delivery delay. Use the corrected version for a later restated tape and preserve both lineages.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)

---

<a id="ch-09-06"></a>

## 09.06–10  Top of book, depth and prints

A displayed quote describes available interest under feed rules. A print describes a transaction. Neither promises that a new order can trade the same size.

### What information is lost going from order detail to level one?

**Syllabus**  09.06  Level 1 market data · 09.07  Level 2 market data · 09.08  Market-by-price and market-by-order

Level 1 generally supplies top quotes and selected trade statistics. Level 2 commonly provides depth at multiple prices, with product-specific coverage. Market by price aggregates displayed volume at each level. Market by order identifies individual visible orders and changes, allowing queue reconstruction when the rules and feed support it. It can still omit hidden interest and off-book activity.

Orders A 200 and B 300 at $50 appear as one 500 level in a price feed. Cancel A and only B’s 300 remain. From the aggregate decrease alone you cannot prove whether an order canceled, executed or changed size.

**Interview follow-up**  Can public order IDs establish your exact priority?

Only within the visible scope and correct priority rules. Hidden interest, replenishment, pro rata and feed transformation can prevent an exact inference.

### Can the last trade be outside the current spread?

**Syllabus**  09.09  Bid, ask, last, open, high, low and close · 09.10  Trade prints and quote updates

The bid is the highest displayed purchase price and ask the lowest offered price in the chosen scope. Last is an eligible reported trade, possibly before a quote change. Opening and closing prices can come from auctions or designated methods. High and low depend on session and sale conditions. A late report, corrected trade or new quote can put last outside the current spread without an actionable cross.

**Interview follow-up**  How should a fill and a public print affect a private position?

Only the account’s authoritative execution evidence changes its ledger. A public print can help corroborate market activity but does not identify account ownership.

### Quick revision

State scope and update semantics before inferring depth, queue position or trading activity.

### Solved practice

**Quotes are 99.98 by 100.02. A last trade at 100.05 appears. Calculate spread and midpoint and propose a check.**

Hint — Compare quote and trade times separately.

**Solution**  Spread is 0.04 and midpoint 100.00. Inspect event time, reporting delay, venue, conditions and later corrections. Do not reset the best ask to the last print.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)

---

<a id="ch-09-11"></a>

## 09.11–13  Ticks, candles and executable depth

A time bar compresses event history. Correct compression requires explicit policies for eligible events, boundaries, corrections and missing intervals.

### How do you build a one-minute candle?

**Syllabus**  09.11  Tick data · 09.12  OHLC and candlestick data

A tick record may represent a trade or a quote change. Choose eligible trades for a trade candle. Bucket by exchange event time into half-open intervals such as [10:00, 10:01). Order ties using the authoritative sequence. Trades of 100 at 20, 50 at 21, 200 at 19 and 50 at 20.50 give open 20, high 21, low 19, close 20.50 and volume 400. The candle body connects open and close, wicks extend to the extrema.

A cancellation of the 21 high requires recomputing the maximum from remaining eligible trades. For an empty minute, represent absence or explicitly mark an imputed carry. Do not invent traded volume.

**Bar construction**  Trades at 10.00, 10.20 and 9.90 for 5, 10 and 5 units give open 10, high 10.20, low 9.90, close 9.90 and volume 20. VWAP is 10.075. Add a trade exactly at the next minute boundary to the next half-open interval. Distinguish a no-trade minute from an observed zero price.

**Interview follow-up**  Can OHLC establish whether a stop or profit target hit first?

When both prices lie within the bar, intrabar ordering is lost. Use eligible ticks and the actual trigger policy.

### Why can rising depth make execution harder to interpret?

**Syllabus**  09.13  Market depth

Displayed depth is size available by level at an instant. A 500-share buy facing 100 at 20 and 400 at 20.05 would spend $10,020 at a $20.04 average on a frozen book. A size cancellation before arrival raises uncertainty. New hidden interest could improve the result. Depth behind your limit contributes no executable quantity.

**Interview follow-up**  How would you compare two feeds?

Align venue, subscription depth, event sequence, display flags, unit and time. An aggregated five-level product and a single-venue full-depth product measure different populations.

### Quick revision

Preserve event order for triggers. Derive bars and depth with explicit eligibility and correction policies.

### Solved practice

**Remove the 50 at 21 print. Recompute the candle.**

Hint — Only eligible prints contribute.

**Solution**  Open 20, high 20.50, low 19, close 20.50 and volume 350. Republish a revised bar with provenance.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)

---

<a id="ch-09-14"></a>

## 09.14–18  Feed handlers and normalization

A feed handler is the boundary between a source-specific event stream and the market model consumed by trading systems.

### How do direct, consolidated and vendor feeds differ?

**Syllabus**  09.14  Direct exchange feeds · 09.15  Consolidated feeds · 09.16  Market data vendors

A direct exchange product can supply venue-specific order detail and timestamps. A consolidated product combines selected data across venues under defined rules. A vendor may redistribute direct or consolidated data, normalize schemas and offer history, support and symbology. Compare source coverage, message loss recovery, timestamp origin, latency, cost and license. Two products with a similar name may differ in auction data or odd-lot treatment.

**Normalize before comparing latency**  A direct feed may publish venue-specific price levels. A consolidated source combines eligible observations under its own rules. A vendor may also conflate updates. Compare like instruments, event types, source coverage and receive-clock locations. A missing intermediate price on a sampled feed is different from a lost incremental message.

**Interview follow-up**  Which is the correct source for a best-quote dispute?

The one mandated for that calculation at that time. Reproduce the selected venue set and conditions and compare an independent source without treating different populations as equivalent.

### What belongs in a normalized event?

**Syllabus**  09.17  Feed handlers · 09.18  Data normalization

Preserve feed, channel, epoch, sequence, instrument ID, event kind, side, price integer and scale, quantity and unit, order or entry ID, event time, receipt time and status flags. Decode under a pinned protocol revision. Check continuity, resolve instrument metadata and apply the source’s add, change and delete semantics. Preserve unknown types for review rather than mapping them to trades.

**Data path**  Receive and timestamp → Sequence and decode → Resolve and normalize → Apply book event → Publish with quality flag

A raw integer 123450 at scale 4 means 12.3450. At scale 2 it becomes 1,234.50. Validate scale against the listing, not the apparent magnitude.

**Interview follow-up**  When should a handler stop publication?

If the affected book cannot be trusted after a gap, incompatible schema or missing mapping, invalidate its dependent state and recover. Keep healthy independent partitions operating when isolation is proven.

### Quick revision

Normalize units and identifiers without destroying source-specific order, flags or timing.

### Solved practice

**A client receives 50 when the raw quantity is 5. One feed is in ten-unit lots. What must you compare?**

Hint — Find who converts raw lots to shares.

**Solution**  Check the provider contract, effective lot size, adapter conversion and consumer expectation. Five lots already normalized to 50 units must not be multiplied again.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)

---

<a id="ch-09-19"></a>

## 09.19–21  Security identity and symbol changes

Separate the issuer, financial instrument, listing and vendor symbol. A single string rarely identifies all four.

### How do common identifiers differ?

**Syllabus**  09.19  Instrument master · 09.20  Ticker, ISIN, CUSIP, SEDOL, FIGI and MIC

An instrument master links a durable internal security key to identifiers with source, scope and validity dates. A ticker is a trading label and can be reused. ISIN is a 12-character securities identifier. CUSIP commonly identifies North American securities. SEDOL is a seven-character identifier used in global market data. FIGI identifies financial instruments at defined levels such as venue or composite. MIC identifies a market or segment. Confirm vendor definitions and licensing before storing or redistributing mappings.

**A ticker is a dated alias**  When symbol ABC changes to XYZ, preserve a stable instrument key and effective-dated mappings. Resolve old executions with their historical trading date. A later issuer can reuse ABC. A join against today’s symbol table could silently move prior fills into an unrelated security.

**Interview follow-up**  Why can two valid quotes share an ISIN and differ by 100 times?

The same security may trade in distinct currencies or quotation scales on different lines. Resolve MIC, trading currency, unit and timestamp before comparison.

### How do you process a symbol change safely?

**Syllabus**  09.21  Symbol mapping

Keep old and new aliases with nonoverlapping effective intervals in each namespace. If ALD becomes ALR on Monday, Friday’s historical execution still resolves as ALD. Open subscriptions must switch at the correct session boundary, and the order system may need separate venue confirmation for resting orders. Reject an ambiguous join instead of selecting an arbitrary row.

**Interview follow-up**  How do you recover a wrong historical mapping?

Locate the first incorrect revision, rebuild in isolation using dated records, compare affected positions and valuations and publish controlled corrections with lineage.

### Quick revision

Use the correct identifier for exposure, a tradable line and a market. Preserve dated aliases.

### Solved practice

**A vendor reuses ALD for another issuer next year. How do you look up a past trade?**

Hint — Avoid latest-record matching.

**Solution**  Use the original event date, vendor namespace, market, currency and stable security key. Keep the historical alias even after it is no longer active.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)

---

<a id="ch-09-22"></a>

## 09.22–25  Distribution and snapshots

A consumer needs an initial state, ordered changes and a way to know when that state no longer represents the source.

### How does publish-subscribe distribution scale?

**Syllabus**  09.22  Market data distribution · 09.23  Publish-subscribe architecture

A producer publishes events by venue, channel or instrument. A distribution tier fans out to subscribed consumers with authorization at the delivery boundary. Partition to keep one book in order. Slow screens may use conflated quotes that retain only the latest value. Reconstruction consumers need an ordered loss-aware stream. Bound queues and signal when a lagging consumer must resnapshot.

**Snapshot consistency**  A snapshot assembled one row at a time can include a bid before an update and an ask after it. Capture an immutable version or verify the same generation before and after copying. Attach the last included sequence so subscribers know which queued events to discard and which to replay.

**Interview follow-up**  Why can a quote coalescer corrupt an order book?

An order add and delete can disappear or lose context for intervening changes. A full current quote can replace an old quote, but incremental actions must respect dependencies.

### Why would a feed use multicast and a separate recovery channel?

**Syllabus**  09.24  TCP, UDP and multicast · 09.25  Snapshot and incremental feeds

TCP supplies ordered reliable bytes per connection but loss can delay subsequent data. UDP sends datagrams without delivery or ordering guarantees. Multicast lets many receivers consume a distribution stream efficiently. The feed protocol must provide sequencing and a recovery path. A snapshot gives current state for a defined scope. Incremental messages are cheaper but depend on prior state.

Subscribe and buffer updates, obtain the snapshot and its last included sequence S, discard covered events and apply the contiguous stream from S+1. If the buffer overflows, invalidate and start from a new consistent snapshot. Align sequence domains before comparing numbers.

**Interview follow-up**  What if the snapshot has no watermark?

Use the provider’s defined synchronization procedure, such as a coordinated refresh boundary. Local arrival time alone cannot prove which updates were included.

### Quick revision

Choose the delivery guarantee by consumer. Require explicit continuity between snapshot and updates.

### Solved practice

**Buffered events 100–107 surround snapshot 103. What must be applied?**

Hint — Snapshot includes through its stated sequence.

**Solution**  Apply 104, 105, 106 and 107 in order. If 105 is absent, keep the state invalid until repaired. Applying 103 again could duplicate an additive update.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)

---

<a id="ch-09-26"></a>

## 09.26–31  Gap recovery and book reconstruction

The dangerous feed failure is a plausible-looking book with a missing event. Publish validity explicitly.

### What can a sequence jump prove?

**Syllabus**  09.26  Sequence numbers · 09.27  Packet loss · 09.28  Gap detection

A number is meaningful only within its source, session epoch, channel and packet or message scope. If a packet starts at 500 and contains five sequenced messages, the next start may be 505. Receiving 507 instead suggests two missing messages. Check packet counts, reorder buffer, reset markers, filtering and redundant feed before attributing loss. A hole may originate at the publisher, network, receive queue or decoder.

**Interview follow-up**  Why can a symbol-only extract have gaps on a healthy channel?

The sequence may cover many instruments. Validate the complete channel before filtering or use an explicitly per-symbol counter.

### How do you repair a gap and restore a valid book?

**Syllabus**  09.29  Retransmission and recovery · 09.30  Order book reconstruction · 09.31  Redundant feeds

Merge redundant A and B copies using the specified common sequence domain, rejecting conflicting duplicate payloads. For a bounded gap, request retransmission under provider limits while buffering newer data. Otherwise install a fresh snapshot and replay a contiguous tail. For market-by-order keep order ID to side, price and leaves, and aggregate levels. A delete removes remaining size. A trade reduces the referenced visible quantity only when the protocol specifies it. Avoid double counting a separate public print.

Build in isolation, verify nonnegative sizes, known references, level totals and a synchronized checkpoint. Swap the recovered book into publication atomically. A recovery snapshot can restore current state without reconstructing every missed historical tick. Mark the historical gap separately.

**Interview follow-up**  What if A and B sequence numbers differ by design?

Use the documented correlation method. Combining unrelated counters by taking the larger value can lose events.

### Quick revision

Detect on the right stream, repair before publishing and distinguish current-state recovery from historical completeness.

### Solved practice

**At 501 order A has 300. Message 503 deletes A. Late 502 reduces it by 100. What history is correct?**

Hint — Restore causal order before judging the end state.

**Solution**  At 502 A has 200. At 503 remove the remaining 200. Applying 503 first might leave an apparently empty but unauditable book and an unknown reference at 502.

**Updates 41, 42 and 44 wait in a buffer. A snapshot includes 42. Can 44 be applied?**

Hint — Identify the first event strictly after the snapshot watermark.

**Solution**  Discard 41 and 42. Require 43 before 44 or a replacement baseline covering at least 43. Keep dependent routing blocked while the gap is unresolved.

### Five-stage interview · A snapshot races the live feed

Try each question aloud before checking the reasoning. Related practice is in Project 07.

#### 1. The book is valid through 105 and receives 108. What goes to the trader?

Mark the affected book unavailable or explicitly stale and prevent dependent routing. Buffer 108 within a limit. The transport being connected provides no evidence about missing increments 106 and 107. Record the channel, epoch and last applied sequence.

#### 2. A snapshot covering 107 arrives while 109 is buffered. How do you rebuild?

Build a shadow copy at 107. Drop buffered updates through 107, then apply 108 and 109 exactly once in order. Check both sides, quantities, market phase and age before an atomic swap. Never splice levels from inconsistent snapshots.

#### 3. At 107 the best ask is 20 for 40, then 108 sets size to 15 and 109 deletes it. What should appear?

In an absolute-size, price-level protocol the size becomes 15 and then the level disappears. Promote the next valid ask or flag one-sided depth. A delta feed or order-level feed has different update semantics. Identify the contract before replay.

#### 4. What if the buffer contains 111 but 110 is absent?

Stop at 109 and keep the publication gate closed while a known gap remains. Request the missing range or a newer snapshot. If the buffer bound expires, discard the attempt, record lost coverage and restart with a fresh overlap.

#### 5. How would you prove the standby is a safe substitute?

Compare common-epoch sequence coverage, normalized top levels and age at the same watermark. Confirm instrument mapping and usage rights. A second receiver sharing the same damaged upstream feed gives limited protection. Measure time to a trustworthy book, not socket reconnect time.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)

---

<a id="ch-09-32"></a>

## 09.32–34  Stale, crossed and implausible prices

An alert says the bid exceeds the ask. Decide whether the condition is actionable, a permitted market phase or a reconstructed-data defect.

### What distinguishes stale data from a quiet instrument?

**Syllabus**  09.32  Stale market data · 09.33  Crossed and locked markets

Check channel progress, source heartbeats, last event time, expected activity, session phase, instrument status and independent quotes. A quiet symbol can retain a valid resting quote all morning. A channel can also update other symbols while one subscription is broken. Use instrument and channel checks together. A locked market has equal best bid and ask. A cross has bid above ask. Different venue times, auctions and gaps can all explain an apparent cross.

**A crossed price is a symptom**  A bid of 101 and ask of 100 in a continuous single-venue fixture warrants investigation. Compare source timestamps, side mapping, stale levels, auction state and tick scaling. A synthetic cross from two venues may reflect asynchronous updates. Preserve raw input and mark the affected view unreliable until resolved.

**Interview follow-up**  How do you distinguish aggregation error from a venue problem?

Inspect each local book at its own sequence, then rebuild the consolidated comparison with aligned eligibility, timestamps and currency. An auction can intentionally collect crossing orders.

### How do you investigate a 100-fold price move?

**Syllabus**  09.34  Incorrect prices

Compare raw mantissa and exponent, quote currency, instrument mapping, corporate-action factor and decoder release. Check another permitted source for the same line. Quarantine affected valuations, identify risk and algorithms that consumed the price and communicate confidence. Correct the responsible conversion and replay in isolation before republishing.

**Interview follow-up**  Why not clip values to the previous price?

It can suppress genuine moves, stale the mark and conceal source defects. Preserve provenance and use only approved fallback rules.

### Quick revision

Price sanity depends on phase, scale, source and sequence. Keep invalid data visible as invalid.

### Solved practice

**A feed shows 2500 versus another at 25.00. Give two tests before declaring a scale error.**

Hint — Verify identity and units independently.

**Solution**  Check whether both refer to the exact listing and event time. Then compare the documented integer exponent and currency minor unit, including whether normalization ran twice.

### Further reading

- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)

---

<a id="ch-09-35"></a>

## 09.35–37  Event clocks, latency and jitter

A timestamp with nine fractional digits can still be milliseconds wrong. Distinguish representation precision, clock resolution and alignment.

### How do you measure a market data path?

**Syllabus**  09.35  Timestamp precision · 09.36  Latency and jitter

Capture exchange event time, network receipt, decode completion, normalized publication and consumer processing. Use a monotonic clock for local intervals. Cross-host subtraction needs a common timescale and an error budget. A 3 ms median with a 45 ms p99 indicates occasional severe lag. Jitter describes variation in delay. State the statistic, sample size and traffic conditions.

If 50,000 updates/s arrive and the consumer is stalled for 200 ms, roughly 10,000 updates accumulate. Check age of oldest queued event and recovery rate. Averaging over a minute can hide this burst.

**Latency versus clock error**  A feed timestamp at 100 ms and a receiver stamp at 104 suggest 4 ms. If the receiver clock is 3 ms ahead, the implied transit is 1 ms. Record offset uncertainty, use monotonic clocks for local stages and report the distribution of delay. A negative sample often signals a clock or timestamp-definition problem.

**Interview follow-up**  Can two services’ p99 values be summed for the end-to-end p99?

No. The slow observations may occur on different events. Trace common IDs and measure the distribution of actual end-to-end durations.

### When do NTP and PTP matter?

**Syllabus**  09.37  NTP and PTP

Network Time Protocol estimates offset and delay over network exchanges. Precision Time Protocol can achieve tighter alignment in engineered networks with hardware timestamping and an appropriate grandmaster. Path asymmetry, holdover, clock steps and timestamp location still matter. Monitor offset, uncertainty, time-source change and synchronization state. Preserve sequence ordering if clocks temporarily disagree.

**Interview follow-up**  Why would two feeds appear to reverse speed after a clock change?

A source or receiver shifted its clock. Compare a common local capture point, synchronization logs and stable monotonic intervals before blaming the network.

### Quick revision

State the clock, timestamp location, uncertainty and measurement distribution with every latency claim.

### Solved practice

**Receiver reads 10:00:00.006, sender 10:00:00.004. Each clock is accurate within 1.5 ms. Bound the measurement.**

Hint — Use the sum of absolute errors.

**Solution**  Observed latency 2 ms with worst relative error ±3 ms. The nominal interval is −1 to 5 ms. With causal delivery the physical lower bound is zero, and a precise 2 ms claim is unwarranted.

### Further reading

- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)
- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)

---

<a id="ch-09-38"></a>

## 09.38–42  Permission, storage and market state

Data can be correct and still unsuitable for a particular application. Validate its permitted use, adjustment policy and trading status.

### What is the difference between entitlement and license?

**Syllabus**  09.38  Market data entitlements · 09.39  Data licensing fundamentals

A license grants defined rights under contract, potentially distinguishing display, automated non-display use, redistribution, storage and derived data. An entitlement system enforces approved access for users, applications and environments. Track source, product, permitted use, expiry, changes, downstream distribution and periodic evidence. Revalidate rights when a display feed becomes an algorithm input.

**Interview follow-up**  Can a user export prices because the screen permits viewing?

Check contractual redistribution and retention rights and the recipient’s entitlements. Technical access alone cannot establish permission.

### How do you store and adjust historical prices?

**Syllabus**  09.40  Market data storage · 09.41  Corporate action adjustments

Where permitted, retain immutable raw data with source, sequence, receive time and schema version. Use partitioned normalized records for replay and columnar bars for research. Record corrections and effective corporate-action factors separately. For a two-for-one split, a $60 historical quote becomes $30 on the new basis, and 500 historical units become 1,000 comparable units. Reconcile turnover and distinguish price return from dividend-adjusted total return.

**Interview follow-up**  Why can a corrected series invalidate a backtest?

Using the latest adjustment or survivor list as though available historically can introduce knowledge that the strategy lacked at the decision.

### How should a halt change the book?

**Syllabus**  09.42  Trading halts and session status

Follow the declared market-status source. Retain the last observed quote with a clear status and block inappropriate execution decisions. Check whether the venue purges, retains or restates orders. A reopening auction can publish indicative prices unrelated to immediately executable continuous quotes. Confirm sequence continuity and phase before re-enabling continuous trading logic.

**Interview follow-up**  What if status and prices arrive on different feeds?

Use explicit phase precedence and freshness requirements. A fresh price alone cannot override an unresolved halt.

### Quick revision

Govern the consumer, history version and session phase alongside every price.

### Solved practice

**A split-adjusted series already includes reinvested dividends. A performance job adds cash dividends again. What changes?**

Hint — Separate price return from total return.

**Solution**  Performance is overstated by duplicated distributions and their compounding. Recompute from one coherent basis and reconcile sampled ex-dates and payments.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [DTCC / Distribution processing](https://www.dtcc.com/products-and-services/asset-services/corporate-actions-processing/distributions)
- [FINRA / Adjustments to orders, Rule 5330](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5330)

---

<a id="ch-09-43"></a>

## 09.43–45  Feed incident and local reconstruction project

An execution strategy accelerated when trading slowed. Its participation denominator may have included a replayed burst of volume.

### How does market data corrupt both execution and risk?

**Syllabus**  09.43  Market data impact on algorithms and risk · 09.44  Market data troubleshooting

A duplicated 50,000-share print adds 5,000 units of apparent room at 10% participation. A stale quote can simultaneously make the order appear inside a price collar. Stop affected releases under policy. Preserve the raw stream, decoder revision, book checkpoint, eligibility rules, risk marks and decision time. Trace one event through handler, distribution, algorithm and child acknowledgments.

Compare received traffic with an independent source or redundant leg, session phase and queue age. Correct the earliest divergence. Rebuild the affected window and compare trades actually sent with counterfactual decisions. Restoring quotes cannot undo fills.

**Acceptance test for a rebuild**  Record a clean baseline of ordered updates and final depth. Remove one deletion, require the consumer to stop publishing on the resulting gap and recover from a covering snapshot. Compare every price level and final sequence with the clean run. Checking just the best price can miss stale deeper liquidity.

**Interview follow-up**  How do you restart safely?

Verify source continuity, current state, cumulative volume, outstanding children and risk. Obtain authorized resumption and monitor the first new decisions.

### What should an offline handler demonstrate?

**Syllabus**  09.45  Simulated feed handler and order book project

The program uses one sequenced channel, exact integer ticks, two redundant deliveries and a small order-by-order book. It buffers an out-of-order deletion, deduplicates identical events, isolates a conflicting copy and refuses to publish while a gap remains. An installation snapshot uses an explicit inclusive watermark. Real feeds require protocol-specific decoding, reset handling and bounded recovery.

~~~python
"""Tiny in-memory feed. ADD and DELETE use order identity, REDUCE uses a delta."""
from collections import Counter
class Book:
    def __init__(self):
        self.pending, self.seen, self.orders = {}, {}, {}
        self.water = 0
        self.bad = False

    def accept(self, n, action, key, side, px, qty):
        event = (action,key,side,px,qty)
        if self.bad:
            raise ValueError('snapshot required')
        if n in self.seen:
            if self.seen[n] != event:
                self.bad = True
                raise ValueError('conflicting duplicate')
            return
        if n <= self.water:
            return  # covered by installed snapshot
        self.pending[n] = self.seen[n] = event
        while self.water + 1 in self.pending:
            op,k,s,p,q = self.pending.pop(self.water + 1)
            old = self.orders.get(k)
            if op == 'add' and not old and q > 0 and s in ('B','S'):
                self.orders[k] = (s,p,q)
            elif old and op == 'del':
                del self.orders[k]
            elif old and op == 'reduce' and 0 < q < old[2]:
                self.orders[k] = (old[0], old[1], old[2]-q)
            else:
                self.bad = True
                raise ValueError('unknown or invalid order change')
            self.water += 1

    def snapshot(self, n, orders):
        if n < self.water or any(q <= 0 for s,p,q in orders.values()):
            raise ValueError('invalid snapshot')
        # Caller supplies a trusted snapshot covering discarded conflicts.
        tail = sorted((i,v) for i,v in self.pending.items() if i > n)
        self.__init__()
        self.water, self.orders = n, orders.copy()
        for i,e in tail:
            self.accept(i,*e)

    def levels(self):
        if self.pending or self.bad:
            return None
        out = Counter()
        for side, px, qty in self.orders.values():
            out[side,px] += qty
        return dict(out)

b = Book()
b.accept(1,'add','A','B',2500,300)
b.accept(3,'del','A','B',2500,0)
assert b.levels() is None
b.accept(2,'add','B','B',2500,200)
b.accept(2,'add','B','B',2500,200)
assert b.levels() == {('B',2500):200}
try:
    b.accept(2,'add','B','B',2500,201)
except ValueError as e:
    print(e)
assert b.levels() is None
b.snapshot(3, {'B':('B',2500,200)})
b.accept(5,'reduce','B','B',2500,50)
b.snapshot(4, {'B':('B',2500,200)})
assert b.levels() == {('B',2500):150}
print(b.water, b.levels())
~~~

**Interview follow-up**  Which property would you test beyond the final bid?

Every visible level must equal the sum of its live orders. A replay with duplicates and reordering must converge to the same checkpoint and never publish an incomplete interval as valid.

### Quick revision

Reconcile the input stream, reconstructed book and downstream decisions separately.

### Solved practice

**One sequence is lost only on leg A. Leg B carries it at the same shared epoch and sequence. Should you request a new snapshot?**

Hint — Distinguish recoverable duplication from an unresolved gap.

**Solution**  If B supplies the verified missing event within the permitted buffer, process the contiguous sequence and monitor A degradation. Request recovery if continuity or payload equivalence cannot be established.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
