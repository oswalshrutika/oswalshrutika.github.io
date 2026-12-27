# TradePrep  /  Client Implementation and Onboarding

Subject 35  •  8 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [35.01–05  Discovering how the client actually trades](#ch-35-01)

- [35.06–10  Managing scope and the critical path](#ch-35-06)

- [35.11–18  Building a configuration that fails safely](#ch-35-11)

- [35.19–24  Integrating counterparties, data and migrations](#ch-35-19)

- [35.25–31  Planning tests the client can sign off](#ch-35-25)

- [35.32–37  Training, readiness, cutover and backout](#ch-35-32)

- [35.38–41  Opening day, hypercare and operational handover](#ch-35-38)

- [35.42–45  Simulation · A second broker requests a last-minute change](#ch-35-42)

---

<a id="ch-35-01"></a>

## 35.01–05  Discovering how the client actually trades

A fictional institution, Alder, wants one equity desk connected to two brokers. The words “support equity orders” leave most implementation decisions unresolved.

### Which questions come before configuring a route?

**Syllabus**  35.01  Client onboarding lifecycle · 35.02  Business requirement gathering · 35.03  Technical requirement gathering

Map discovery, scope approval, build, connectivity certification, workflow testing, business acceptance, cutover, hypercare and handover. Each gate needs an owner, evidence and an exit condition. A project date is credible only after external dependencies have owners.

Business discovery starts with portfolio intent, asset universe, order types, limits, users, approvals, allocations, market sessions, cutoffs and exception handling. Ask who may alter a live order and what must remain available during an outage. Walk through one ordinary order and one partial fill during cancellation.

Technical discovery captures identifiers, protocols, venue profiles, network boundaries, identity, versions, throughput, recovery, calendars, storage, observability and support coverage. Translate “fast” into an action, measurement points, percentile, volume and deadline.

**Interview follow-up**  Why involve downstream teams before connectivity is ready?

Their account keys, allocation structure, timing and correction rules constrain the initial order model. Discovering a missing identifier after certification can require recertification.

### What makes a functional specification testable?

**Syllabus**  35.04  Functional specifications · 35.05  Workflow analysis

Record current and target flows with actor, trigger, required fields, validation, transitions, external effects, error behavior and audit trail. Separate desired behavior from an implementation proposal. Give every requirement an ID linked to design, configuration and acceptance tests.

**Alder workflow**  Portfolio instruction → Dealer approval → Account and limit checks → Selected broker → Execution processing → Allocation and reconciliation

For REQ-07, an authorized user can cancel a partially filled order. Until external confirmation the remaining quantity is potentially live. A late fill must update the position exactly once and reduce the cancellable balance.

| REQ-07 specification field | Decision to capture |
|---|---|
| Actor and prerequisite | A dealer entitled to cancel on the named account, with an accepted order that still has working quantity |
| Trigger | One cancellation carrying a unique reference linked to the current order chain |
| Expected transition | Display the pending request while retaining the previously confirmed exposure |
| Exception | If a fill wins the race, post its actual quantity and apply the broker’s final response |
| Acceptance evidence | The same order history, final position and cancel outcome observed by the desk, broker and reconciliation team |

This is a functional specification. The technical design should separately describe session mapping, persistence, retry behavior and how operations will inspect disputed state.

**Interview follow-up**  What if the client says “same as the old system”?

Observe representative workflows and collect approved examples. Explicitly resolve exceptions, undocumented defaults and differences in terminology.

### Quick revision

Turn a client request into a traceable state transition with owners and evidence.

### Solved practice

**Write acceptance criteria for a 1,000-share order filled for 300 before a cancel and another 100 before confirmation.**

Hint — State working quantity at each point.

**Solution**  Initially 700 shares remain exposed. The late fill raises cumulative quantity to 400. If the remaining 600 are cancelled, working quantity is zero, position increases by 400 and both fills appear once in reconciliation.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)

---

<a id="ch-35-06"></a>

## 35.06–10  Managing scope and the critical path

A gap is a difference between required and available behavior. It needs a disposition before it becomes an unplanned production dependency.

### How do you turn discovery into a controlled scope?

**Syllabus**  35.06  Gap analysis · 35.07  Scope definition · 35.08  Stakeholder identification

Classify each gap as existing capability, configuration, process change, development, external dependency or explicit exclusion. Record severity, operational risk, cost, design owner, acceptance test and fallback. Prefer supported configuration when it meets the requirement without hiding exceptions.

For Alder, Broker A supports the required instructions, Broker B needs a profile extension and a third market has no entitlement. Include A, make B conditional on certification and exclude the third market from launch until approved. Enforce exclusions in actual permissions.

| Stakeholder | Decision owned |
|---|---|
| Desk sponsor and operations | Workflow priority, acceptance and operational fallback |
| Risk and compliance | Permission boundaries and mandatory controls |
| Client IT and broker | Network, identity, protocol and certification readiness |
| Implementation and support | Configuration evidence, cutover and support readiness |

**Interview follow-up**  What if the sponsor accepts a gap in a mandatory control?

Route it to the authorized control owner. Commercial sign-off cannot change a mandatory policy.

### How do you estimate a realistic launch date?

**Syllabus**  35.09  Project planning · 35.10  Dependency management

Model dependencies and earliest start times. While network approval takes five days, reference mapping takes three. Broker certification needs both and takes four. UAT takes two after certification. With no resource contention, the earliest finish is eleven working days. Account for partner booking lead times, freezes, holidays and retests.

Maintain a decision log and a dated risk register. A late task on the critical path shifts the earliest finish unless a verified dependency changes. Parallel preparation of scripts may help, but executing them requires the intended environment.

**What a dependency delay actually costs.** On the five-day network and three-day mapping plan, mapping has two days of slack before certification. Adding a one-day data-quality check on that branch consumes one day of slack without moving the launch. If the broker then offers certification only on a fixed weekly slot, finishing one day late could cost a full week. Identify external calendars, test-data expiry and signatory availability before promising a date from the task durations alone.

**Interview follow-up**  When can a partial launch be credible?

When the subset is independently useful, excluded paths are technically disabled and every required control and recovery test passes for the reduced scope.

### Quick revision

Document inclusions, exclusions, accountable decisions and external lead times.

### Solved practice

**The broker slot slips three days. Can finishing mapping two days sooner save the date?**

Hint — Draw the dependencies.

**Solution**  Mapping was already shorter than network approval. Earlier completion does not advance the broker slot. Seek another certified slot or formally revise scope and date.

### Further reading

- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)

---

<a id="ch-35-11"></a>

## 35.11–18  Building a configuration that fails safely

Treat identity, accounts, instruments and routes as related versioned data. A technically valid message can still carry the wrong economic instruction.

### How do you provision a desk?

**Syllabus**  35.11  Environment setup · 35.12  User setup · 35.13  Trading permissions · 35.14  Account configuration

Separate development, certification and production credentials, endpoints, state stores and outbound permissions. Validate environment identity before any test. Set up named users through approved identity mapping. Assign read, submit, amend, cancel and administrative permissions independently. Bind accounts to the correct legal entity, portfolio, currency, settlement instructions and approved limits.

Start from a deny-by-default matrix. Test both directions of every boundary, including a permitted dealer using a prohibited account. Record approver, effective date, active configuration revision and withdrawal process.

**Interview follow-up**  Why test cancel permissions separately?

A user might submit correctly yet lack a way to control exposure. Another user may have emergency cancellation authority without new-order authority.

### How does a route become eligible?

**Syllabus**  35.15  Broker configuration · 35.16  Instrument setup · 35.17  Routing configuration · 35.18  Workflow customization

Configure the broker’s session, supported products, market identifiers, order types and service hours. Map a canonical instrument to venue-specific IDs, listing currency, tick, lot and corporate-action version. Filter eligible routes by account, product, permissions and risk before applying preferences. Reject ambiguous or unmapped combinations visibly.

| Alder profile | Configured behavior | Negative test |
|---|---|---|
| Dealer D1, account A | Buy and cancel on Broker A | D1 cannot trade B |
| Symbol ALD on venue X | Use listing X and its tick table | Same ticker on venue Y cannot silently substitute |
| Broker B under certification | Unavailable in production | An unavailable preferred route cannot become an unauthorized alternate |

Use extension points for genuine workflow customization. A custom validation or routing hook needs explicit execution order, failure behavior, version compatibility and regression coverage.

| Test using the same approved dealer | Expected outcome | Evidence |
|---|---|---|
| Enabled account, supported listing, broker A | Route to the certified session | Resolved account, route decision and outbound identifier |
| Same account, excluded venue | Reject before dispatch | Reason code and absence of any outbound request |
| Allowed instrument, missing broker mapping | Fail closed and create an actionable exception | Missing configuration key and owner |
| Only broker B is available | Keep the order held or rejected under the agreed policy | No automatic escape to the uncertified path |

Run positive and negative paths after each promotion. Matching configuration names across environments do not prove matching effective behavior.

**Interview follow-up**  How do you investigate a correct screen with wrong outbound account?

Trace the account through saved intent, normalization, route-specific overrides and the serialized message. Compare runtime configuration with the approved matrix.

### Quick revision

Require an unambiguous mapping from authorized user intent through the outbound instruction.

### Solved practice

**Two rules match account A. One is a generic desk default and the other is a broker exception. What must the spec decide?**

Hint — Do not rely on accidental row order.

**Solution**  Define eligibility first and explicit precedence second. Reject unresolved ties, record the winning rule ID and test both this exception and a neighboring normal account.

**Two dealers, three accounts and two routes yield only four approved tuples. How many negative combinations exist?**

Hint — Enumerate the Cartesian product first.

**Solution**  2 × 3 × 2 = 12 possible combinations. Four grants leave eight negative cases for this product and time. Also test inactive users and expired policies outside this bounded matrix.

### Five-stage interview · One trader, two accounts, one broker exception

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A dealer can trade account A with X and account B with Y. How many approvals are there?

Exactly two relationships have been authorized. Independent lists of two accounts and two routes generate four combinations, two of which are unapproved. Capture the dealer, account, broker, product, side, environment and effective period together.

#### 2. How do you turn discovery notes into configuration?

Write two explicit grant rows with stable requirement IDs, the appropriate account alias at each counterparty and a version. Resolve user and product reference data before selecting the outbound route. Reject missing or overlapping mappings deterministically.

#### 3. Which tests would you present to the client?

Show accepted A/X and B/Y, rejected A/Y and B/X, an inactive user, an expired grant and an unmapped product. Verify rejected requests create neither risk reservations nor outbound messages. Confirm the account echoed in execution, allocation and client reports.

#### 4. A production alias differs from the tested alias. Can you edit it in place?

Pause the affected route and record the effective revision. Validate the transformation and downstream reporting with authorized owners. Repeat positive and negative tests on the candidate revision, renew sign-off and preserve a usable rollback mapping for already open orders.

#### 5. How do you keep this maintainable at scale?

Generate a reviewable effective-grant matrix from versioned policy and compare it with the approved source on every change. Group common rules, retain explicit exceptions and track expiration. A concise configuration that cannot explain an individual decision is unsuitable for support.

### Further reading

- [OWASP — Authorization controls](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)

---

<a id="ch-35-19"></a>

## 35.19–24  Integrating counterparties, data and migrations

Define identity, timing, error semantics, ownership and reconciliation at every external boundary. The hard case is a partial success.

### What does connectivity certification prove?

**Syllabus**  35.19  FIX onboarding · 35.20  Market data integration · 35.21  Third-party integrations

Agree transport, source identity, session IDs, protocol and dictionary, schedule, heartbeat, sequence policy, order fields, rejects, replay and escalation contacts. Verify both directions with the broker using authorized test identities. Exercise partial fill, cancel, replace, rejection, disconnect and recovered execution. Retain sanitized paired transcripts and expected state.

For market data, confirm entitlements, source symbols, calendars, snapshot plus incremental recovery and stale behavior. For a third-party risk or allocation service document schema, deadlines, idempotency, retries and responsibility when a timeout follows commit.

**Interview follow-up**  What does successful FIX Logon leave unproven?

Business message support, account mapping, route eligibility, cancellation recovery, execution booking and downstream reconciliation.

### How do you migrate data without creating duplicate obligations?

**Syllabus**  35.22  Database configuration · 35.23  File interfaces · 35.24  Data migration

Define database roles, schema versions, precision, time zones, indexes, connection limits and restore plan. For files, agree encoding, delimiter, date, naming, encryption, manifest, control totals, final publication marker and duplicate handling. Keep versioned source-to-target mapping rules.

Extract a consistent baseline, transform into staging, validate keys and totals, remediate exceptions and rehearse cutover deltas. Decide which system owns writes at each point. Do not reissue existing orders as new orders. Preserve original and external identifiers and transfer only through an agreed state migration.

**Migration controls**  Freeze or capture changes → Baseline and watermark → Load staging → Apply deltas once → Reconcile → Switch authority

**Reconcile the migration by identity.** A source contains 2,000 active standing instructions. A target count of 2,000 can still hide a missing instruction and a duplicate under a newly assigned identifier. Compare a canonical business key on both sides, test uniqueness, compare material fields and retain approved exceptions. During the final delta, record the source watermark, capture changes after the baseline, apply each revision once and check that no writer can update the old copy after transfer. A matching total is the first check in the report.

**Interview follow-up**  Why is a row-count match insufficient?

Different side, price, currency, multiplier or account can leave row counts unchanged. Match economics by stable keys and inspect exceptions.

### Quick revision

Certify the business path and prove the state transfer through identity-level reconciliation.

### Solved practice

**Both systems show 100 fills and identical net quantity. One buy and one sell are missing and two other rows were duplicated. What finds this?**

Hint — Compare multisets.

**Solution**  Compare scoped execution identities and normalized economics with counts, then gross quantity by side and account. Track each break. Net totals and counts alone can offset.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

<a id="ch-35-25"></a>

## 35.25–31  Planning tests the client can sign off

Organize tests around risks and requirements. A pass needs evidence of the intended outcome and absence of prohibited side effects.

### What should a test plan and test case contain?

**Syllabus**  35.25  Test planning · 35.26  Test case preparation · 35.27  Functional testing

The plan sets scope, environments, owners, entry and exit criteria, data, risks, dependencies and defect thresholds. Each case identifies requirement, setup, action, expected messages and state, actual result, evidence and cleanup. Avoid real funds, client identifiers or live market effects.

| Case | Action | Expected evidence |
|---|---|---|
| TC07 | Cancel after partial fill | Correct cumulative and cancelled quantities in both systems |
| TC08 | Submit against prohibited account | Clear denial, audit record and no outbound order |
| TC09 | Replay identical execution | One economic posting and visible replay evidence |

**Interview follow-up**  Why capture negative evidence?

A rejection screen cannot prove no message escaped. Check the outbound journal, counterparty simulator and ledger.

### How do connectivity, regression and UAT complement each other?

**Syllabus**  35.28  Connectivity testing · 35.29  Regression testing · 35.30  UAT

Connectivity tests name resolution, secure transport, session establishment, heartbeat and reconnection. Functional tests assert the configured behavior. Regression protects unaffected desks and supported older profiles. UAT asks authorized business users to execute realistic workflows, interpret statuses and demonstrate fallback.

Use a traceability grid linking requirements to positive, negative, recovery and acceptance evidence. A failed mandatory path is a blocker even if the pass percentage is high.

**One defect, three tests.** An order report with a valid account alias was accepted during protocol certification, but the destination account stayed blank in the client blotter. Reproduce at the adapter using the agreed message, then run an integration test from inbound event to stored account and rendered row. Add a regression case for the old alias alongside the new one. For acceptance, let the intended user locate the position and export the allocation under the correct account. Capture build, configuration, expected result and sign-off separately for each stage.

**Interview follow-up**  Can implementation sign off on the client’s behalf?

Only an authorized delegate can make the business acceptance decision. Engineering should present evidence and unresolved risk.

### How do you handle a disputed defect?

**Syllabus**  35.31  Defect tracking

Record the smallest reproducible example, build and config, expected versus actual behavior, UTC timeline, scope, consequence and redacted proof. Compare the signed requirement. Classify a missed requirement, environment issue or new request explicitly. Retest the original case and related flows after repair.

**Interview follow-up**  What if a bug occurs once during failover?

Keep the risk open, collect correlated evidence and rehearse the timing boundary. Low frequency does not neutralize high consequence.

### Quick revision

Measure readiness by critical workflow evidence and named acceptance.

### Solved practice

**99 of 100 tests pass. The failed test is duplicate dispatch on reconnect. Approve?**

Hint — Evaluate consequence rather than percentage.

**Solution**  Hold the affected route. Correct or isolate the path, repeat reconnect and unknown-status tests, verify one external result and obtain fresh approval.

### Further reading

- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-35-32"></a>

## 35.32–37  Training, readiness, cutover and backout

A cutover plan names who does what, what success looks like and where switching back becomes unsafe.

### What should traders and support staff rehearse separately?

**Syllabus**  35.32  Client training · 35.33  Documentation

Traders should recognize Pending New, reject, partial fill and Pending Cancel, locate the order reference and use an approved escalation or alternative cancellation channel. Support should locate evidence, classify impact, verify active routes and apply the recovery runbook. Use teach-back with an unfamiliar scenario.

Provide a role-specific quick guide, full workflow map, configuration inventory, partner contacts, known limitations, dated runbook and escalation matrix. Keep restricted diagnostics outside client documents. Assign a version owner and review event.

**Documentation as an acceptance test**  Have an engineer outside the implementation reproduce a simulated login, rejected order and recovery using only the handover guide. Record missing prerequisites and ambiguous decision points. Link the accepted guide to the same mapping and build revision as the pilot, then rehearse the backout path separately.

**Interview follow-up**  How do you test whether training worked?

Ask a dealer to respond to a lost acknowledgement without resubmitting, then ask support to show the evidence and escalation deadline.

### What is the go-live gate?

**Syllabus**  35.34  Production readiness · 35.35  Go-live checklist

Verify approved scope, UAT and severity exceptions, final artifacts, credentials, trading calendar, network allowlists, reference data, account limits, migration totals, alerts, staffing, authority and rollback rehearsal. Assign each check an owner and timestamp. Mark it passed only with evidence from the actual target environment.

**Interview follow-up**  What if the business sponsor wants to proceed without backup verification?

Escalate the missing recovery control to its decision owner and withhold the affected step until the requirement is resolved.

### How do you sequence the actual switch?

**Syllabus**  35.36  Cutover planning · 35.37  Rollback planning

Capture the last accepted transaction, drain or fence the former owner, apply the final delta, reconcile, start the new writer, verify the approved probe and open a limited cohort. Set a latest backout decision before the window expires. Define rollback for code, configuration and state separately.

After the new system sends real instructions, restored old data may omit obligations. Backout then requires reconciliation, reverse synchronization or a forward repair. Preserve authority throughout.

**Define the last reversible step.** Before first live routing, backout may restore the prior configuration and session owner after validation. After one order is acknowledged, the old platform must learn its state before it can own that workflow again. Stop new submissions, account for all live instructions, keep cancellation coverage and decide who can reconcile differences. If the older release cannot interpret new data, an approved forward repair or restricted operation may be safer. Record who makes the decision and when each fallback becomes unavailable.

**Interview follow-up**  Which is the point of no simple return?

The first externally visible or incompatible write that the fallback system cannot safely reconstruct. Identify it in rehearsal.

### Quick revision

Train decision makers and make each cutover step conditional on a measurable gate.

### Solved practice

**Window ends at 08:30. Restore takes 12 minutes, data sync 8, validation 5 and reserve 5. Latest start?**

Hint — Assume sequential steps.

**Solution**  08:00. At 08:02 defer further exposure and use the agreed recovery decision process. Skipping validation to save time invalidates the estimate.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

---

<a id="ch-35-38"></a>

## 35.38–41  Opening day, hypercare and operational handover

An implementation becomes a supported service when the receiving team can operate and recover it with the actual information available to them.

### What do you monitor on day one?

**Syllabus**  35.38  First-day support · 35.39  Hypercare

Establish a staffed channel, baseline and decision owner before open. Verify first authorized activity for each approved route, response latency, reject reasons, market freshness, execution delivery and account-level positions. Log exceptions with deadlines and use matched comparisons to distinguish client setup from shared service faults.

Hypercare extends enhanced coverage through agreed business cycles. Watch overnight jobs, first allocation files, recoveries and client usage. Define an exit threshold, such as no unresolved launch blockers, validated reconciliation and a tested escalation path over representative sessions.

**Interview follow-up**  Why not end hypercare after a successful morning?

Late fills, close reports, rollover and next-day dependencies may not have run. Choose an observation period based on actual lifecycle coverage.

### What makes a handover acceptable?

**Syllabus**  35.40  Operational handover · 35.41  Post-implementation review

Transfer service scope, architecture, version inventory, access procedure, operating calendar, runbooks, alerts, known errors, outstanding commitments and ownership. Have support lead a rehearsal while implementation observes. Record acceptance and any retained project responsibilities.

A post-implementation review compares actual versus intended scope, schedule, defects, client outcomes and recovery performance. Record specific preventive actions with owners, evidence and review dates.

**Test the handover with a cold read.** Give the incoming support team a sanitized complaint and require them to identify the client’s approved routes, find one order across systems, name the escalation path and compose an update without help from implementation. If they rely on an undocumented spreadsheet or one person’s chat history, assign a runbook action and repeat the test. Transfer ownership after the receiving lead accepts the remaining issues, access, monitoring and coverage through the next business deadline.

**Interview follow-up**  Who owns a late report discovered after handover?

The operational owner handles service restoration. Project or development owners retain assigned remediation. The client needs one coordinating contact.

### Quick revision

Exit hypercare on demonstrated operational capability and reconciled workflows.

### Solved practice

**First-day orders reconcile but the end-of-day file is empty. Is handover complete?**

Hint — Check whether reporting is part of launch scope.

**Solution**  Hold that exit gate. Preserve the input watermark, verify filters and date, issue an approved corrected version once, reconcile with the client and rehearse the recovery with support.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-35-42"></a>

## 35.42–45  Simulation · A second broker requests a last-minute change

Alder has approved Broker A. Broker B requests a new account field the evening before launch. The Tokyo implementation team is handing off to London.

### How do you manage scope pressure across regions?

**Syllabus**  35.42  Managing scope changes · 35.43  Managing difficult clients · 35.44  Global coordination

Restate the requested outcome and classify the change against signed scope. Identify affected mappings, interface version, tests, recovery and updated timeline. Offer a supported subset, a rescheduled launch or a separately tested extension. Record the choice, approver and explicit exclusions.

Acknowledge the client’s deadline without agreeing to an untested commitment. Use UTC plus relevant market local time. At handover name the current owner, unresolved risks, evidence, next decision and backup. Ask the incoming owner to repeat the critical constraint.

> Broker A has passed the agreed workflow tests. Broker B’s account change still needs counterparty validation. We can open A alone after your approval and keep B unavailable. We will confirm the next certification slot by 16:00 UTC.

**Global coordination**  Publish one UTC cutover record with local trading windows, holiday exceptions, named coverage and a handoff acknowledgment. A late broker change that arrives after one region signs off requires renewed impact review by the affected owners. Preserve the original route unless the new evidence satisfies the agreed gates.

**Interview follow-up**  What if the client insists that it is only one field?

Show where the field affects eligibility, serialization, booking and settlement. Offer a bounded test plan and clearly state the remaining risk.

### How would you complete the institutional rollout?

**Syllabus**  35.45  Complete institutional client implementation simulation

Approve the A-only scope and enforce B’s exclusion in permissions and routing. Verify users, account and instrument mappings, deployment identity, contingency contacts and partner readiness. Reconcile the baseline, fence the former writer and activate one approved desk. Retain the rollback decision time.

In the simulator, buy 500 shares, fill 200 at 25 and 100 at 26, cancel the remaining 200 and replay the second execution. Confirm one posting per execution, a position of 300 and average 25.3333 before costs. Validate downstream allocations and reporting. Expand with approval, monitor through close, transfer the runbook and schedule B’s certification independently.

**A credible decision record for Alder.** List A as the only permitted launch route, B as disabled pending its profile test and the uncovered market as excluded. Name the desk signatory, release authority and operations owner. Attach the signed scenario list, versioned mappings, negative tests, rollback rehearsal and open-risk register. Ask the incoming region to restate what remains disabled. After first trade, compare the intent, acknowledgement, fill, account, allocation and final reconciliation before recommending wider rollout.

**Interview follow-up**  What is the strongest acceptance evidence?

Matched original intent, counterparty transcript, ledger state, user-visible result, negative route test and sign-off from business and operations.

### Quick revision

Negotiate scope explicitly and demonstrate a complete, recoverable workflow for every route actually enabled.

### Solved practice

**The client requests a fallback from A to uncertified B during a brief interruption. What do you do?**

Hint — Apply the enforced scope.

**Solution**  Keep B disabled. Invoke the approved continuity channel, report affected orders and escalate timing. A disruption cannot substitute for required authorization and certification.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
