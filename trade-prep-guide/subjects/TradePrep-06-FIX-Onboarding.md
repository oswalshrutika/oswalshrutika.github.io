# TradePrep  /  FIX Connectivity and Onboarding

Subject 06  •  9 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [06.01–04  Requirements and certification scope](#ch-06-01)

- [06.05–11  Network path, identity and TLS](#ch-06-05)

- [06.12–15  Session calendar and recovery agreement](#ch-06-12)

- [06.16–20  Mapping orders and accounts](#ch-06-16)

- [06.21–23  Inbound reports, rejects and drop copy](#ch-06-21)

- [06.24–27  Functional certification and exception tests](#ch-06-24)

- [06.28–31  Recovery, capacity and failover tests](#ch-06-28)

- [06.32–35  Readiness, launch and early support](#ch-06-32)

- [06.36–38  Cedar onboarding incident and handover](#ch-06-36)

---

<a id="ch-06-01"></a>

## 06.01–04  Requirements and certification scope

A fictional fund, Cedar, wants USD equity limit orders, cancels, replacements and an independent execution copy. Start with business decisions that can be tested.

### What would you ask in the first client meeting?

**Syllabus**  06.01  Client requirement gathering

Identify legal entities, environments, accounts, markets, asset classes, peak rates, time zones, order types and support windows. Ask what happens to live orders on disconnect, how fills are allocated, who can stop trading and which record resolves a dispute. Turn “low latency” into an endpoint, percentile, load and threshold. Record owner, evidence and sign-off for each requirement.

**Interview follow-up**  What if the client cannot define acceptable loss?

Separate missed delivery from duplicate economics. Agree recovery objectives and a procedure for uncertain trades with business and risk owners before approval.

### How do you review a counterparty specification?

**Syllabus**  06.02  Counterparty FIX specifications · 06.03  Supported FIX versions

Build a matrix by workflow and direction with message type, required fields, conditions, enum translations, size units, identifiers, rejects and supported states. Compare examples against normative rules. Resolve discrepancies in writing. Select FIX 4.4 for this example because both certified profiles support the needed events. A newer release alone does not add a broker feature. For FIXT record both transport and application versions.

**Interview follow-up**  What should remain versioned after certification?

The agreed profile, dictionary, test cases, examples, exceptions and the deployed mapping bundle. Reproduce the exact revision behind an incident.

### How should test and production differ?

**Syllabus**  06.04  Certification and production environments

Certification uses fictional accounts, isolated endpoints, unique CompIDs, separate credentials and stores, test symbols and controlled fills. Production uses separately approved parameters. Promote the same validated software and mapping structure with environment-specific substitutions reviewed through a diff. Confirm the production entitlement independently of successful certification.

**Interview follow-up**  Why can a positive test in certification mislead?

A simulator may always accept unsupported combinations or omit races. Record the behaviors the test venue cannot reproduce.

### Quick revision

Translate scope into testable contracts. Promote verified behavior while separating environments and identities.

### Solved practice

**The requirements say “support GTC” but the exchange accepts DAY only. Write a decision record.**

Hint — Identify who carries the overnight obligation.

**Solution**  Document whether the broker can persist and renew daily children, how cross-day IDs and cumulative fills work, and cancellation behavior overnight. If unsupported, reject GTC explicitly and obtain scope approval.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)

---

<a id="ch-06-05"></a>

## 06.05–11  Network path, identity and TLS

Use a fictional approved test endpoint and named network owners. Diagnose each layer from configuration and permitted connection evidence. No production destinations are needed.

### How do initiator, acceptor and CompIDs fit together?

**Syllabus**  06.05  Initiator and acceptor configuration · 06.06  SenderCompID and TargetCompID assignment

Cedar initiates and the broker accepts. Cedar sends 49=CEDAR_U and 56=BROKER_U. Incoming broker messages reverse them. Configure host, port, active schedule, role and store for each side. Give the independent drop copy a distinct agreed identity. Two acceptors both wait. Two initiators may attempt connections to services that are not listening.

**SenderCompID and TargetCompID assignment**  If the dealer sends 49=FUND and 56=BRKR, the peer normally sends the reverse on this bilateral link. Test the assigned pair in each direction and environment. On-behalf-of fields describe additional participants under the profile. They do not repair an incorrect session identity.

**Interview follow-up**  What does a CompID mismatch after TLS prove?

The application reached a FIX-speaking endpoint. Verify environment, case, direction and any duplicate session before altering credentials.

### What should the network diagram show?

**Syllabus**  06.07  IP addresses, ports and network routes · 06.08  Firewall allowlisting · 06.09  VPN, leased lines and connectivity providers

Document the approved source address, translated egress address observed by the peer, destination name, service port, return path, primary and contingency path. An allowlist must match the address seen at its enforcement point. Restrict scope to the named service with owner, review date and change record. A VPN provides a logical protected path. A leased circuit offers contracted connectivity. A provider can aggregate counterparties. Verify whether supposedly diverse routes share one last-mile link.

**Connection evidence**  Approved service → Routing and translation → Peer allowlist → Transport → TLS → FIX Logon

**Firewall allowlisting**  Write the rule request from the observed network path. Include direction, the post-translation source where applicable, destination host and port, environment and approval expiry. A successful primary-path test gives no evidence for a standby whose egress address differs. Confirm both paths using authorized connectivity tests with the peer.

**Interview follow-up**  Why can only the contingency path fail?

The alternate egress may have a different translated source or missing route. Compare approved path records with peer-side connection logs for one coordinated test.

### How do you verify mutual TLS and connectivity?

**Syllabus**  06.10  TLS certificates and mutual authentication · 06.11  Network connectivity verification

TCP establishment confirms a transport path at that instant. TLS verifies the service identity against the expected name, trust chain and validity period. In mutual TLS the peer also verifies a presented client certificate against its approved identity. Keep private keys in managed storage. Monitor expiry, intermediate certificates and rotation overlap. A valid certificate does not grant account trading permission.

Use an approved test connection. Correlate both ends by time, role and environment. A timeout suggests reviewing route or filtering evidence. Refusal suggests endpoint or policy. A TLS alert precedes FIX authentication. A Logon rejection shifts attention to session rules. Never disable validation to make a probe succeed.

**Interview follow-up**  How would you plan certificate rotation?

Verify both trust stores, stage the new chain, coordinate a controlled reconnect, confirm identity and application recovery, and retain an approved rollback path until cutover succeeds.

### Quick revision

Record both network identity and trading identity. Verify one layer at a time with the authorized endpoint.

### Solved practice

**The previous certificate worked. The new one is in date but the peer reports unknown issuer. What is your next step?**

Hint — Compare the complete chain supplied to the peer.

**Solution**  Inspect approved intermediate and root trust revisions, selected client identity and presented chain. Have the certificate owner correct distribution, then repeat the controlled handshake and Logon.

**The alternate network path reaches TLS, but the peer returns a FIX Logout for an unexpected sender. Which evidence rules out a basic path failure?**

Hint — Identify the highest successfully decoded layer.

**Solution**  An authenticated connection delivering a decodable application session response reached the peer. Check assignment, direction, certificate-to-session mapping and environment against the approved matrix. Preserve counters and obtain peer confirmation before retesting.

### Five-stage interview · A session works in UAT and fails in production

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. The production port opens but there is no Logon response. What is proved?

A successful TCP connection proves that something accepted a connection at that destination. It does not prove the expected TLS peer, bilateral identity, active session window or application acceptance. Record environment, direction, UTC time and translated source address.

#### 2. Which evidence separates a TLS failure from a FIX rejection?

A failed handshake with a certificate or trust error occurs before an authenticated FIX exchange. An authenticated channel carrying a FIX Logout or Reject supplies protocol evidence. Compare peer identity, certificate chain, expiry and the approved CompID pair without recording secrets.

#### 3. How would you construct the onboarding matrix?

Use one row per environment, primary or backup route and initiator. Record DNS name, address family, translated source, destination port, certificate reference, CompIDs, schedule, sequence policy, owners and acceptance evidence. Verify the observed peer at both ends against that row.

#### 4. Only standby fails after a planned switch. What is safe?

Fence the failed path from new traffic, preserve cancellation capability on the confirmed owner and reconcile sent-but-unacknowledged orders. Check standby-specific allowlisting and identity. Restore a single agreed writer and demonstrate recovery through both counterparties’ sequence records.

#### 5. When is production certification complete?

Require approved failover, recovery, duplicate, reject and cancel evidence on the promoted configuration, plus owners and backout criteria. A shorter pilot limits exposure but cannot establish peak throughput. Schedule a separate controlled capacity test with agreed limits.

### Further reading

- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-06-12"></a>

## 06.12–15  Session calendar and recovery agreement

A Monday start-of-day problem may originate in a Sunday maintenance window, a changed UTC offset or a different sequence reset policy.

### How do you configure time windows and liveness?

**Syllabus**  06.12  FIX session schedules and time zones · 06.13  Heartbeat and reconnect configuration

Write session boundaries in the venue’s named time zone, including weekday, cross-midnight behavior, holiday exceptions and maintenance. Convert each occurrence into UTC with a date-aware calendar. A 09:00 New York start occurs at 14:00 UTC at UTC−5 and 13:00 UTC at UTC−4. The operational support team must know both. Distinguish connection start from permission to send orders.

Agree HeartBtInt, idle tolerance, probe timeout and paced reconnect with backoff. Cap retries and alert on sustained failure. A busy feed can have no idle heartbeats. Monitor business lag separately.

**Interview follow-up**  What would you test around daylight saving?

Test the weeks when local markets change offsets on different dates, ambiguous fallback times, nonexistent local times and the first session after a holiday.

### What belongs in the session contract?

**Syllabus**  06.14  Sequence number agreement · 06.15  Data dictionary configuration

Specify persistent store, counter epoch, reset agreement, initiator sequence, expected inbound on both sides, supported resend range, replay exclusions and escalation when history is unavailable. Compare next outbound on one side with next inbound on the other at the same checkpoint. A fresh connection is insufficient reason to start at one.

Select transport and application dictionaries, custom groups, validation settings and release identifier. Check required header, body and trailer rules with valid and invalid fixtures. Allowing unknown fields indiscriminately can silently lose a mandate.

**Interview follow-up**  How can a session become active with the wrong trading dictionary?

Administrative messages may validate independently. A nested instrument group or a custom order type may first appear after launch.

### Quick revision

Version timezone, holiday, heartbeat, persistence and validation policies alongside the trading mapping.

### Solved practice

**Cedar expects 251. Broker next outbound is 254. Both wish to reconnect intraday. What must be explained?**

Hint — Freeze the comparison at a common point.

**Solution**  Reconcile 251–253, including session messages and any outstanding logon, using the agreed recovery procedure. Do not reset either side just to make the numbers coincide.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [QuickFIX / Release-specific data dictionaries](https://github.com/quickfix/quickfix/tree/master/spec)

---

<a id="ch-06-16"></a>

## 06.16–20  Mapping orders and accounts

A mapping table is a contract about business meaning. A structurally valid message can still name the wrong account or alter an instruction.

### How should a custom tag be specified?

**Syllabus**  06.16  Mandatory and optional tag mapping · 06.17  Custom field mapping

For each workflow define source field, destination, data type, required condition, units, allowed values, blank handling, default owner and reject behavior. For a hypothetical participation field, the UI value 15% maps to 0.15 only if the receiver expects a fraction. Version private field numbers and group positions bilaterally. Verify both wire and interpreted value.

**Mapping test**  Map synthetic account FUND-07 to venue account 0007 as a string. Converting to the integer 7 discards significant leading zeros. Test the inbound echo, an absent account and an unknown account. A default fallback to the first configured fund risks a valid trade in the wrong portfolio.

**Interview follow-up**  How do you test optionality?

Exercise omitted, empty, zero, valid boundary and invalid values separately. Optional presence does not make an invalid supplied value acceptable.

### How do you prevent a correct symbol from reaching the wrong account?

**Syllabus**  06.18  Instrument and symbology mapping · 06.19  Account and broker mapping

Resolve client security ID and source to an effective listing, venue, currency, price scale, multiplier and tradability. Reject ambiguity rather than picking the first symbol. Map client entity and fund to authorized broker and clearing accounts under the same environment. Version changes at both ends. Test two identically named symbols and one deliberately unauthorized account.

**Interview follow-up**  Why check a symbol change across a restart?

An old alias may still be valid for historical fills while new orders must use the new listing. Event date and current date can resolve differently.

### How do you test the permitted order matrix?

**Syllabus**  06.20  Order type and time-in-force support

Cross order type, side, instrument, session and time in force. A limit DAY order needs Price. A stop-limit needs trigger and limit. A supported IOC may return partial then cancel. FOK may fail without a fill. Confirm GTC persistence and opening or closing restrictions. Explicitly reject unsupported combinations rather than downgrade them silently.

**Interview follow-up**  What should the client see when conversion fails?

A correlated, actionable reason with rejected attribute, original ID and known disposition. Keep sensitive configuration out of the response.

### Quick revision

Verify the semantic outcome at the receiver for each supported combination, especially defaults and units.

### Solved practice

**A client sends 8 for a participation parameter bounded at 0 to 1. What is the correct gateway response?**

Hint — Can you prove the original unit?

**Solution**  If the contract specifies fractions, reject 8. If it specifies percentage points, convert once to 0.08. Do not infer the unit from magnitude.

### Further reading

- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [Cboe / US equities FIX specification](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-u.s.-equities-fix-specification/)

---

<a id="ch-06-21"></a>

## 06.21–23  Inbound reports, rejects and drop copy

Define the inbound contract before approving an outbound order. Otherwise the desk may be able to trade without being able to prove its exposure.

### How do you map an execution report?

**Syllabus**  06.21  Execution report mapping

Read event and order state separately. Carry broker and client IDs, execution identity, event and receipt times, LastQty, LastPx, CumQty, LeavesQty, AvgPx, currency and any original execution reference. Translate legacy corrections into explicit operations. Validate trade economics against the agreed scope and preserve the original when a check fails.

**Two copies of one execution**  The trading session carries X17 at 10 ms and an independent drop copy carries X17 at 45 ms. Where the profile promises a shared economic ID and fields agree, expect two receipts and one booking. If identifiers differ, require an agreed correlation mapping. A 35 ms delivery gap alone neither proves nor disproves duplication.

**Interview follow-up**  What if a report arrives before the internal order mapping?

Retain the event in a durable unresolved queue, alert on age and attach it once identity is verified. Avoid discarding it or fabricating a parent.

### How should the adapter handle errors and independent copies?

**Syllabus**  06.22  Rejection handling · 06.23  Drop copy configuration

Distinguish session rejects, unsupported business messages, rejected new orders and rejected cancel requests. Route technical errors to connectivity owners and business exceptions to trading support with exposure context. Preserve reject references and the effective prior order state.

Agree which accounts and venues the drop copy covers, whether it contains acknowledgments, how corrections appear, how identities correspond and how history is recovered. Use its own credentials, schedule, counters and completeness watermark. Some brokers issue distinct copy IDs. Require an explicit cross-reference or a managed exception process.

**Interview follow-up**  What if the copy arrives first?

Follow the documented primary or fallback booking rule. Compare the later original to the same economic identity and suppress only an established duplicate effect.

### Quick revision

An execution, its status and its two delivery paths require separate identities and reconciliation.

### Solved practice

**A primary feed shows 700 and a copy shows 900. The copy has three accounts while primary has two. What should you compare first?**

Hint — Equalize population and watermark.

**Solution**  Filter to the same authorized accounts, venue, trade day, event scope and as-of time. Compare execution IDs and correction chains. The 200 may be entirely attributable to the third account.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="ch-06-24"></a>

## 06.24–27  Functional certification and exception tests

Treat each certification case as a reproducible experiment. Both sides should agree on preconditions and the expected final ledger before exchanging messages.

### What makes a functional test complete?

**Syllabus**  06.24  Functional test case preparation · 06.25  Positive and negative certification testing

Use a case ID, environment, profile version, source account, starting state, exact input, expected responses, deadlines, persisted result, cleanup and evidence owner. A positive test verifies intended economics. A negative test verifies the correct rejection, absence of unauthorized routing and clean release of reservations.

| Case | Stimulus | Acceptance evidence |
|---|---|---|
| P1 | Buy 1,000 at limit 25 | Mapped instrument, accepted ID, correct working quantity |
| N1 | Required price omitted | Agreed rejection, zero tradeable child |
| N2 | Unauthorized fund | Access rejection, no leaked account details |
| N3 | Same client request twice | One authorized economic order |

**A negative test needs an observable result**  Send an unsupported time in force on the certification route. Specify expected rejection type, reference, working leaves, risk release and absence of a venue order. A screen error with an outbound order still visible fails certification. Retain the request, response and downstream query with the build ID.

**Interview follow-up**  Why test an invalid case followed by a valid one?

A failed validation may retain a lock or reservation and poison the next request even though the first response looked correct.

### How do you certify amendment and correction races?

**Syllabus**  06.26  Cancellation and replacement testing · 06.27  Partial fill and correction testing

Create A for 1,000. Fill 300. Request B for 700 total. Inject 100 more against A before B is accepted. Confirm CumQty 400 and LeavesQty 300. Reject a further price change and verify B survives. Cancel B and verify zero open. Correct the 100 fill to 80 and verify 380 effective shares, revised cash and both channels. Confirm reopening policy independently.

**Interview follow-up**  What other ordering should be tested?

Complete the full order before a pending cancel reaches the venue, then return too-late-to-cancel. Confirm that the reject cannot reopen the filled order.

### Quick revision

Test the downstream ledger, client presentation and any surviving order rights as well as wire responses.

### Solved practice

**Record the expected average for the corrected chain with 300 at $24 and 80 at $25.**

Hint — Divide corrected gross by effective quantity.

**Solution**  Gross $9,200, average $24.210526. The superseded 100 must be absent from effective totals and retained in audit history.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-06-28"></a>

## 06.28–31  Recovery, capacity and failover tests

Run fault injection only in an isolated certification environment with owner agreement. Bound the test load, define stop conditions and keep an independent expected ledger.

### How do you test reconnect and duplicate protection?

**Syllabus**  06.28  Disconnect and reconnect testing · 06.29  Resend and duplicate handling tests

Disconnect before send, after broker acceptance but before client response, and after a fill commits but before acknowledgment. At each point restore the same session epoch, recover missing traffic, compare both open-order sets and replay an already applied report. Include a deliberate gap, overlapping resend and a copy with a different sequence. Verify one business effect and preserved delivery evidence.

**Prove catch-up capacity**  A 30-second interruption at 200 reports per second accumulates 6,000 reports. Processing 500 per second while 200 new reports continue gives 300 per second spare and a 20-second minimum drain time. Include retransmission throttles and database commits in measured throughput. Verify that the peer can still process control messages.

**Interview follow-up**  What if the simulator always cancels on disconnect?

Add a working-order-survives scenario through a controlled fixture. Record what remains unverified against the actual counterparty.

### What should load and high-availability certification measure?

**Syllabus**  06.30  Performance and volume testing · 06.31  High-availability testing

Replay a representative mix of new orders, changes, bursts of fills and administrative traffic. Record offered and completed rates, queue age, high-percentile latency, error count, store throughput and time to drain. Test steady load and short bursts separately. A processing average below the arrival peak needs a queue budget.

Fail the active writer at a known event. Prove fencing, store integrity, peer reconnection, continuity of scheduled sessions and independent reconciliation. Measure time to safe service against the recovery time objective. Compare lost committed effects with the recovery point objective. Test failback as a second migration.

**Interview follow-up**  Can a standby be considered ready because it responds to health checks?

A process can be reachable with stale counters, expired certificates or missing routing permissions. Demonstrate takeover and economic continuity.

### Quick revision

Compare the final ledger to a deterministic oracle under both load and failure.

### Solved practice

**A test sends 1,200 messages/s for 15 seconds to a 1,000/s consumer. Then load falls to 700/s. Estimate headroom.**

Hint — Separate buildup and drain.

**Solution**  Backlog peaks at 3,000 messages, requiring more than that for safety under jitter. Spare throughput is 300/s, so minimum drain time is 10 seconds.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Architecture](https://quickfixj.org/docs/architecture/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="ch-06-32"></a>

## 06.32–35  Readiness, launch and early support

A launch decision should identify who can stop release, what remains live after a stop and how to establish that every trade is accounted for.

### What makes a production go-live decision defensible?

**Syllabus**  06.32  Production readiness · 06.33  Go-live checklist

Review signed scope, resolved critical defects, approved exceptions, mapping diff, credentials and certificate expiry, capacity, recovery rehearsal, monitoring, route limits, support roster and contingency procedures. Name separate technical, business and risk approvers. Predefine abort conditions such as unexplained duplicate fills or lost exposure visibility.

Before enabling authorized activity confirm environment, identity, clock, peer counters, reference data, drop copy, downstream readiness and support bridge. Keep order entry disabled until the release owner approves it. A rollback plan must cover settings, open orders, unsettled trades and communication. Reverting software cannot reverse fills.

**Interview follow-up**  How do you prove the route works without generating unauthorized live orders?

Use approved readiness checks and observe the first business-authorized activity under the launch plan. Perform synthetic order tests in certification.

### What changes after launch?

**Syllabus**  06.34  First-day monitoring · 06.35  Post-go-live support

For the first authorized orders compare client ID, broker reference, size, price and acknowledgments. Verify fills against drop copy, allocations and risk. Monitor rejects by reason, session gaps, age of unprocessed messages and open discrepancies. At day end reconcile all three ledgers and confirm next-day schedule and carryovers.

Maintain enhanced support through agreed exit criteria such as stable peak performance, completed settlement evidence, no unexplained differences and an operations handover. Document owners for unresolved low-risk exceptions and dates for follow-up.

**Interview follow-up**  When would you limit launch scope?

If a certified route is healthy but another market lacks evidence, segregate permissions and obtain explicit narrower approval. Never rely solely on a verbal instruction to avoid a route.

### Quick revision

Release only approved scope. Define safe stop, economic continuity and handover before enabling traffic.

### Solved practice

**All orders acknowledge but the independent copy is absent. The launch plan mandates this control. What happens next?**

Hint — Apply the agreed abort condition.

**Solution**  Pause expansion and further release under that policy, preserve inbound reports, reconcile live exposure with the broker, notify named owners and repeat the missing-copy test before authorized resumption.

### Further reading

- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)

---

<a id="ch-06-36"></a>

## 06.36–38  Cedar onboarding incident and handover

Cedar’s first authorized order is partly filled. After a reconnect its screen shows 1,300 shares on a 1,000-share order. This is a fictional support exercise.

### What should a runbook and client update contain?

**Syllabus**  06.36  Connectivity runbooks · 06.37  Client communication and escalation

Specify alert criteria, scope, dependency contacts, read-only evidence, maximum exposure, permitted containment authority, escalation timer, stop conditions and recovery checks. Separate technical steps from the decision to stop or resume trading. Record timestamps in UTC and link evidence by incident ID. Client messages should state known impact, unresolved risks, current actions and next update. Exclude speculative blame and sensitive raw logs.

**Handover drill**  Ask the receiving shift to reconstruct one partially filled order without the original implementer. Supply the environment, accepted mapping revision, correlation keys and incident owner. Require the analyst to identify live quantity, the next deadline and the safe cancel route. A missing link is a documentation defect even if connectivity tests pass.

**Interview follow-up**  Give a first update for Cedar.

“At 14:37 UTC the execution display for C1 exceeds its instructed quantity by 300 shares. We have paused new releases on this route and are comparing broker records with the order ledger. The final position is unconfirmed. Our next update is at 14:47 UTC.”

### How do you prove the extra 300 came from replay?

**Syllabus**  06.38  Complete fictional onboarding case study

~~~text
14:36:01  primary  34=81  17=E1  32=700  14=700
14:36:02  primary  34=82  17=E2  32=300  14=1000
14:36:07  recovery 34=82  43=Y   17=E2   32=300
14:36:09  copy     source trades E1,E2   total=1000
14:36:10  ledger   E1,E2 applied once   display=1300
~~~

Confirm IDs, account, order, price and trading day against broker evidence. A naive delivery counter explains 1,300. The economic ledger and external record show 1,000 and zero open. Contain the affected projection, check other orders since the reconnect and verify whether risk, allocations or client decisions consumed the inflated display.

Rebuild the view from unique effective events with approval. Validate reconciled quantities and cash, restore the route under authorized sign-off, communicate resolution and add a crash-and-replay regression case. Keep the replay record for audit. The desk should never sell 300 merely to make an unverified screen balance.

**Interview follow-up**  What if the broker instead confirms a distinct third execution?

Treat it as real possible over-execution. Escalate immediately to trading and risk, verify working orders and preserve the trade pending formal resolution. The projection-only repair would be inappropriate.

### Quick revision

During handover preserve a timeline, business risk, remaining uncertainty, named owners and evidence needed for closure.

### Solved practice

**Draft a closure check if all trades occurred at $25 and fees are zero.**

Hint — Verify both units and cash at each consumer.

**Solution**  The buy is 1,000 shares and $25,000 payable. Check the display, risk, booking, allocations, independent broker copy and settlement obligation. Document that the 300 replay caused no extra downstream posting or identify and repair every affected consumer.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
