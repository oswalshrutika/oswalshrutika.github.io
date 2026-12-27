# TradePrep  /  Incident, Problem and Change Management

Subject 23  •  10 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [23.01–07  Classifying work without losing the service outcome](#ch-23-01)

- [23.08–10  Severity, priority and the next deadline](#ch-23-08)

- [23.11–14  SLIs, objectives, agreements and error budgets](#ch-23-11)

- [23.15–17  Reconstructing detection, response and recovery time](#ch-23-15)

- [23.18–23  Running a major incident bridge](#ch-23-18)

- [23.24–30  From first update to verified closure](#ch-23-24)

- [23.31–36  Building a defensible root cause analysis](#ch-23-31)

- [23.37–39  Problem management and durable corrective actions](#ch-23-37)

- [23.40–45  Choosing a change path and assessing risk](#ch-23-40)

- [23.46–50  A simulated P1 from change approval through review](#ch-23-46)

---

<a id="ch-23-01"></a>

## 23.01–07  Classifying work without losing the service outcome

ITIL offers a vocabulary for managing services and creating value. Apply the organization’s adopted practices and decision rights. Ticket labels alone do not restore service.

### How do incidents, problems and requests differ?

**Syllabus**  23.01  ITIL fundamentals · 23.02  Incidents · 23.03  Problems · 23.04  Service requests

An incident is an unplanned interruption or degradation. Its immediate objective is safe restoration. A problem is an actual or potential cause of incidents. Its owner investigates mechanisms and reduces recurrence or impact. A major incident can warrant a problem record without waiting for repetition.

A service request is a predefined user need such as approved access to an existing report. Route through authorization and fulfillment. If previously authorized access suddenly fails for everyone, investigate degradation before treating each report as an independent request.

**ITIL fundamentals**  A desk outage triggers incident management to restore service. Recurring outages justify a linked problem investigation even if service is back. Deploying the permanent correction requires an appropriate change path. A standard access request belongs in the service request process. Define ownership and closure evidence separately for each record.

**Interview follow-up**  Can a problem be opened before any incident?

Yes. A load test showing imminent queue exhaustion can trigger proactive problem work.

### Which records would you link after a failed deployment?

**Syllabus**  23.05  Events · 23.06  Changes · 23.07  Incidents versus problems

An event is an observed state change. A deployment completion is an informational event. A rising error rate can trigger investigation and an incident when service is at risk or impaired. A change is an addition, modification or removal with potential service impact. It needs an appropriate risk and authorization path.

**Traceability**  Change C7 → Abnormal event E2 → Incident I9 → Problem P4 → Corrective change C8

One change may trigger multiple incidents. One problem may explain many symptoms. Restore the route, record the temporary mitigation and retain the problem owner until the fix is verified.

**Interview follow-up**  Must every alert create an incident?

No. Deduplicate repeated observations and use thresholds and context to decide whether a human response is required.

### Quick revision

Classify by the work required, then link the records that explain restoration and prevention.

### Solved practice

**Classify a disk warning, a stalled export and a scheduled storage expansion.**

Hint — Separate signal, service impact and intervention.

**Solution**  Record the warning as an event, the stalled service as an incident and expansion as a change. Investigate unexpected retention growth as a linked problem.

### Further reading

- [Atlassian — Incident management](https://www.atlassian.com/incident-management/handbook)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-23-08"></a>

## 23.08–10  Severity, priority and the next deadline

Severity describes consequence. Priority determines handling order under an agreed policy, incorporating urgency and alternatives.

### What would P1 through P4 look like on a trading desk?

**Syllabus**  23.08  Severity versus priority · 23.09  P1, P2, P3 and P4 examples

The following is an illustrative priority matrix. Organizations map categories differently. Check safety, client scope, exposure, deadlines, available workarounds and the time needed to recover.

| Priority | Example | Initial handling |
|---|---|---|
| P1 | Live orders cannot be cancelled across the desk near an auction | Declare major response, protect exposure and activate alternative controls |
| P2 | One broker route unavailable with a tested alternate | Assign urgent investigation and watch remaining capacity |
| P3 | Report delayed with an accurate approved alternative and ample time | Schedule prompt repair and notify consumers |
| P4 | Cosmetic formatting defect in a noncritical view | Track through routine work |

**Deadline sensitivity**  A failed overnight file with eight hours remaining can become urgent as settlement cutoff approaches. If recovery takes 40 minutes and verification 15, only five minutes of slack remain at one hour to cutoff. Escalate against the predicted completion time and communicate the decision point before all slack disappears.

**Interview follow-up**  Can a single client justify P1?

Yes. Material uncontrolled exposure or a critical deadline can outweigh breadth. State the actual harm and policy trigger.

### How would you revise priority as evidence changes?

**Syllabus**  23.10  Impact and urgency

Impact includes affected functions, volume, financial risk and downstream obligations. Urgency includes time to harm minus remediation lead time. A 15-minute cutoff with a 12-minute fallback leaves three minutes for decision and activation. Reassess when the workaround fails or scope grows.

Do not downgrade on a green dashboard alone. Confirm business control, record who authorized the change and keep the timeline of peak impact for review.

**Interview follow-up**  What if the impact is initially unknown?

Use a provisional classification based on credible downside, communicate uncertainty and set a near-term recheck.

### Quick revision

State consequence, time to harm, alternatives and the next reassessment.

### Solved practice

**A file is due in 25 minutes. Fallback needs 18 minutes and approval takes five. What is the decision window?**

Hint — Account for the entire fallback path.

**Solution**  Only two minutes remain before activation must start, with no contingency. Escalate immediately and start obtaining approval while diagnostics continue.

### Further reading

- [Atlassian — Incident management](https://www.atlassian.com/incident-management/handbook)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-23-11"></a>

## 23.11–14  SLIs, objectives, agreements and error budgets

Reliability discussions become concrete when the team defines exactly which user events count.

### How do you define a usable order acknowledgement SLI?

**Syllabus**  23.11  SLA · 23.12  SLO · 23.13  SLI

A service level indicator is a measured ratio or distribution. For example, count unique eligible submissions receiving a definitive response within 250 ms, divided by all eligible submissions. Start at gateway acceptance, end at the client-visible response and include timed-out submissions once their deadline passes. Specify retry deduplication, exclusions, clock basis and missing telemetry rules.

The service level objective (SLO) could require 99.9% good over a rolling 28-day window. A service level agreement (SLA) defines an agreed commitment, scope and consequences or remedies. Its window and exclusions may differ. Track business acceptance separately since timely policy rejects can satisfy a response-latency indicator.

**Interview follow-up**  Why measure at the client boundary?

A fast internal handler can coexist with slow queues or a failed outbound path. Use internal timings to localize the client-visible shortfall.

### What does an exhausted error budget mean for releases?

**Syllabus**  23.14  Error budgets

For an event objective the allowed bad fraction is one minus the target. With 2,000,000 eligible events and 99.9%, 2,000 bad events consume the budget. After 1,600 failures, 400 remain at this denominator. A 0.5% bad fraction burns at five times the sustainable 0.1% rate.

Agree the response in advance. Restrict discretionary risky changes, prioritize repairs and define exceptions for urgent safety work. In rolling windows both total traffic and aging failures alter the balance. A fraction of orders cannot automatically be converted to minutes.

**Interview follow-up**  What if the denominator is zero?

Report no eligible traffic or insufficient evidence. Separately monitor expected traffic and synthetic reachability.

### Quick revision

Write the measurement contract before calculating the objective, budget or burn.

### Solved practice

**500,000 requests, target 99.95%, 300 bad. Find achieved performance and excess.**

Hint — Divide bad events by all eligible requests.

**Solution**  Allowed bad events are 250. Actual bad rate is 0.06%, so performance is 99.94%. The service exceeded its budget by 50 events, consuming 120%.

### Further reading

- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

---

<a id="ch-23-15"></a>

## 23.15–17  Reconstructing detection, response and recovery time

MTTD, MTTA and MTTR become comparable only after defining clocks and event boundaries.

### Which timestamps start the detection and acknowledgement clocks?

**Syllabus**  23.15  MTTD · 23.16  MTTA

Mean time to detect averages time from actual impact onset to detection. Mean time to acknowledge often measures page creation to explicit responder acceptance. Record separate detection and page timestamps to expose routing delay. If onset is bounded only by last good and first bad, record the range.

~~~text
09:30 impact begins       09:33 monitor detects
09:34 page created        09:36 responder accepts
09:46 service restored    09:51 desk validates
10:20 incident closed
~~~

Here detection took three minutes, notification routing one and acknowledgement two. Automatic ticket creation alone does not prove an engineer accepted responsibility.

**MTTD and MTTA**  Across three incidents detected after 2, 4 and 24 minutes, mean time to detect is 10 minutes and median is 4. If acknowledgment follows the alert by 1, 2 and 3 minutes, mean time to acknowledge is 2. Keep alert creation, user impact and responder acknowledgment as separate timestamps. A fast MTTA can coexist with prolonged undetected impact.

**Interview follow-up**  How can MTTA improve while users wait longer?

A slower detector or delayed page creation can precede faster acceptance. Track end-to-end impact duration as well.

### Which MTTR are you reporting?

**Syllabus**  23.17  MTTR

Repair, recovery, restoration and resolution are used differently. Define the chosen interval explicitly. Impact to technical restoration above is 16 minutes. Impact to confirmed business recovery is 21 minutes and administrative closure takes 50. Record all three when exposure may outlast service recovery.

Use the arithmetic mean over comparable incidents and publish sample size, tail distribution and outstanding incidents. Removing long unresolved incidents can flatter the metric.

**Interview follow-up**  Why track validation separately?

The service can respond while prior orders remain in doubt. Validation delay points to a distinct improvement opportunity.

### Quick revision

Use named timestamps and a defined population before comparing incident metrics.

### Solved practice

**Two incidents affected the same service. One ran from 09:00 to 09:34 and the other from 09:24 to 09:30. What were the mean duration and unique affected time?**

Hint — Calculate each duration, then take the union of the two intervals.

**Solution**  Mean duration is 20 minutes. With the six-minute incident contained in the 34-minute one, the union is 34 minutes. Always check actual intervals and whether users overlap.

**Three outages of 12, 15 and 20 minutes occur without overlap in a 30-day continuous month. Is a 99.9% objective met?**

Hint — Compute budget from total eligible minutes.

**Solution**  47 minutes exceed the 43.2-minute allowance by 3.8. Availability is about 99.8912%. Recheck exclusions, overlap and the actual service indicator before applying contractual language.

### Five-stage interview · Four clocks in a major incident

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. Impact begins at 09:10, detection at 09:16 and acknowledgment at 09:19. Which interval belongs to whom?

Detection lag is six minutes. Acknowledgment took three minutes after detection. Define the timestamps before naming a metric because teams use different start points. Establish impact onset from business evidence and qualify an inferred time.

#### 2. Risk is contained at 09:24, service restored at 09:40 and reconciliation ends at 10:05. How long was the outage?

If the agreed service was unavailable until 09:40, impact lasted 30 minutes. Time from detection to restoration was 24 minutes. Financial verification took another 25. Report each milestone separately and record any continued partial restriction.

#### 3. What does a 99.9% time-based monthly objective permit?

For an illustrative 30-day continuous month there are 43,200 minutes. The allowance is 43.2 minutes. Thirty minutes consume about 69.4% of that budget. An eligible-request objective or trading-hours calendar requires a different denominator.

#### 4. A late execution appears after closure. What changes?

Reopen or link the incident under the local process, preserve the earlier timeline and extend the affected population. Determine whether service actually remained impaired or reconciliation missed an exception. Correct reports transparently and notify the accountable owner.

#### 5. Which preventive action would you prioritize?

Compare six minutes of missed detection with the longest controllable restoration step and the risk of undetected trades. Choose a named owner and an observable acceptance test, such as detecting missing acknowledgments within two minutes in a replay. Check effectiveness at the next drill.

### Further reading

- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-23-18"></a>

## 23.18–23  Running a major incident bridge

A bridge should shorten decisions. Ten engineers repeating the same query can delay containment and add load.

### When do you declare a major incident?

**Syllabus**  23.18  Incident lifecycle · 23.19  Incident classification · 23.20  Major incident management

Detect, register, classify, assign ownership, investigate and contain, recover, validate and close. Classification should record the service, region, symptom, business action and provisional impact. Trigger the major path when agreed impact or coordination criteria are met. Waiting for proof of the root cause can consume the recovery window.

Use one incident ID, a canonical timeline and a shared status document. Start with impact, active safeguards, known unknowns and next decision time. Keep sensitive diagnostics in restricted channels.

**Bridge roles**  Assign one incident commander, one communication owner, one recorder and named investigators for each hypothesis. When a routing change is proposed, record the evidence, approving owner, expected signal, backout and review time. Concurrent untracked changes make a recovery difficult to explain and dangerous to repeat.

**Interview follow-up**  What if three alerts describe the same disruption?

Link them to a coordinating incident and retain separate evidence. Reassess the grouping if the symptoms diverge.

### How does the commander keep parallel teams productive?

**Syllabus**  23.21  Incident commander responsibilities · 23.22  Technical investigation teams · 23.23  Incident bridges

The incident commander sets objectives, delegates, resolves competing mitigations and approves or routes decisions under policy. A technical lead coordinates experiments. A scribe records UTC facts, decisions and outcomes. A communications lead updates stakeholders. The business lead validates exposure and fallback.

Assign bounded workstreams, such as broker status, gateway health and recent changes. At each checkpoint require observation, confidence, proposed action, risk and next report time. Serialize conflicting interventions so outcomes remain interpretable.

**Interview follow-up**  What if the commander is the only person able to diagnose the fault?

Explicitly transfer command and confirm acceptance before taking the technical role. Avoid silently losing coordination.

### Quick revision

Activate on impact, split work by evidence source and retain a single record of decisions.

### Solved practice

**Two teams propose a restart and a network cutover simultaneously. What do you do?**

Hint — Consider diagnostic ambiguity and overlapping risk.

**Solution**  Compare time to benefit, reversibility and effect on live state. Authorize one bounded action with an observer and stop condition. Keep the other ready if the first fails.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

---

<a id="ch-23-24"></a>

## 23.24–30  From first update to verified closure

An effective update reduces risky decisions by clients and responders. It should still be useful when the cause is unknown.

### What should the escalation matrix specify?

**Syllabus**  23.24  Stakeholder communication · 23.25  Escalation matrices

Define triggers, primary and alternate contacts, acknowledgement timeouts, authority to pause flow and business, security or compliance escalation paths. Use functional escalation for expertise and management escalation for resource or risk decisions. Confirm receipt and record the next escalation deadline.

> 14:06 UTC. Route A confirmations are delayed for two desks. New submissions are held. Use the approved cancellation channel. Broker status checks are under way. Next update by 14:15 UTC.

Keep the same facts across audiences. Engineers need exact evidence. Clients need affected services, safe actions and timing. Avoid attributing blame during diagnosis.

**Interview follow-up**  Do you send an update when nothing changes?

Yes, at the promised time. State what was checked, the remaining uncertainty and the next decision.

### How do containment, mitigation and recovery differ?

**Syllabus**  23.26  Containment · 23.27  Mitigation · 23.28  Recovery

Containment bounds spread, for example isolating a bad route. Mitigation reduces impact, such as directing eligible new orders through a separately validated route. Recovery restores the intended service and state. One action can serve several purposes. Preserve cancel access and avoid rerouting orders that might already be live.

**Interview follow-up**  When can a workaround be riskier than waiting?

If it bypasses mandatory controls, exceeds alternate capacity or creates two independent owners of one order.

### What evidence permits closure?

**Syllabus**  23.29  Business validation · 23.30  Incident closure

Check fresh end-to-end responses, old queue age, replay state, all affected orders and downstream positions. Obtain business acceptance over a representative interval. Record total impact, observed recovery time, residual exceptions under named ownership and a final update. Link problem and review actions with deadlines.

**Interview follow-up**  Must every code fix ship before closing the incident?

Service restoration and problem removal have distinct lifecycles. Follow local closure criteria and keep tracked risk visible.

### Quick revision

Separate limiting damage, restoring function and verifying outstanding obligations.

### Solved practice

**The old queue is empty after failover but buyers see two fills. Can you close?**

Hint — Inspect execution identity before counting.

**Solution**  Compare broker execution IDs, revisions, quantities and client delivery copies with the ledger. Account for genuine fills and display duplicates separately before declaring recovery.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

---

<a id="ch-23-31"></a>

## 23.31–36  Building a defensible root cause analysis

A good review explains why the failure happened, why it spread and why recovery took as long as it did.

### When do you use Five Whys and a fishbone diagram?

**Syllabus**  23.31  Root cause analysis · 23.32  Five Whys · 23.33  Fishbone analysis

Use Five Whys to pursue a causal chain, testing each link. Acks stalled because workers waited. They waited because the pool was exhausted. Connections remained occupied during partner retries. Retries held resources because the call sat inside the checkout scope. That design escaped because tests covered fast responses only. Reproduce by injecting partner delay and changing checkout scope.

A fishbone analysis branches across code, infrastructure, load, external dependencies, process and detection. For each branch record a test and evidence for or against it. Five is a prompt, not a required depth. Avoid forcing a single chain through independent causes.

**Interview follow-up**  What would disprove the pool theory?

Evidence that checkout latency stayed low and capacity remained available throughout the same affected cohort, or reproduction with no pool involvement.

### What makes a timeline blameless and technically useful?

**Syllabus**  23.34  Incident timelines · 23.35  Contributing factors · 23.36  Blameless post-incident reviews

Normalize clocks, record source and confidence and distinguish event occurrence from ingestion. Separate trigger, latent weakness, amplifiers, detection gap and recovery barriers. A release may trigger a fault whose impact depends on unbounded retries and an absent alarm.

Describe what the operator saw and what options were available then. Ask why the system made an unsafe choice easy. Include the decisions that helped, invite affected teams to verify facts and assign concrete improvements. Blameless review remains accountable for follow-through.

**Contributing factors**  A configuration change can trigger a failure while absent validation, shared failover configuration and an insensitive alert amplify impact. Separate the initiating event from propagation and detection gaps. For each proposed cause identify a counterfactual test. Replaying the same invalid mapping against a new preflight check should stop promotion.

**Interview follow-up**  Why keep a rejected hypothesis?

It documents a discriminating observation and helps responders avoid repeating a costly test.

### Quick revision

Build causal claims from testable links, timestamped evidence and alternatives.

### Solved practice

**An incident starts two minutes after deploy. What would strengthen causality?**

Hint — Control for traffic, dependency and routing differences.

**Solution**  Compare equivalent old and new cohorts, reproduce the failure with the same inputs and isolate the changed path. A successful rollback supports the hypothesis but can coincide with reduced traffic.

### Further reading

- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)

---

<a id="ch-23-37"></a>

## 23.37–39  Problem management and durable corrective actions

A workaround becomes operational debt if nobody owns the condition under which it can be removed.

### What distinguishes a fix from prevention?

**Syllabus**  23.37  Corrective and preventive actions

A corrective action addresses the observed mechanism, such as releasing a connection before a retry wait. A preventive action limits recurrence or spread, such as a dependency fault test, a bounded retry budget and a review of similar callers. Detection work shortens future impact even if the defect recurs.

Assign each action an owner, due date, scope, verification signal and evidence link. “Improve monitoring” becomes “page the gateway on-call when oldest pending age exceeds the agreed limit in a replay test, and verify delivery before the next release.”

**Validate prevention**  A known-error record should describe conditions, symptoms, safe workaround and risks. A permanent fix can close the defect when verified. Close the associated prevention action only after representative replay or monitoring demonstrates the failure cannot recur under the tested conditions. Give residual risks a named owner.

**Interview follow-up**  Which action has priority?

Rank by material risk reduced, likelihood, time to delivery and interim protection. A small containment improvement may be urgent while the larger redesign proceeds.

### How do you manage a known error?

**Syllabus**  23.38  Known errors · 23.39  Problem management

Record an analyzed, unresolved problem with the recognized signature, affected versions, evidence, safe workaround if available, contraindications and escalation path. Link incidents so responders can reuse knowledge and owners can measure recurrence. A known error does not guarantee a safe workaround exists.

After deploying the correction, recreate the prior trigger, compare recurrence at representative volume, retire obsolete instructions and review residual risk. Reopen if the signature returns.

**Interview follow-up**  Can zero new tickets prove the repair?

Only weakly. Check exposure to the trigger, alert coverage and whether tickets were suppressed or recategorized.

### Quick revision

Track the defect, interim protection and independent verification until the risk has genuinely changed.

### Solved practice

**Rewrite “be more careful during cutover” as a verifiable action.**

Hint — Choose a control that catches the error before exposure.

**Solution**  The release owner adds a preflight check for a single active session owner before enabling routing, tests a duplicate-owner fixture and links the blocked rehearsal result to the change.

### Further reading

- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)

---

<a id="ch-23-40"></a>

## 23.40–45  Choosing a change path and assessing risk

Change control matches decision effort to expected harm, reversibility and uncertainty. Local policy defines the exact authority.

### How do standard, normal and emergency changes differ?

**Syllabus**  23.40  Standard changes · 23.41  Normal changes · 23.42  Emergency changes

A standard change follows a pre-authorized, repeatable and low-risk procedure within defined limits. A normal change receives risk-based assessment and authorization for the specific proposal. An emergency change uses an expedited path to address urgent harm, retaining essential recording, authority, validation and later review.

A routine certificate rotation within a tested scope might be standard. Adding a new authentication dependency is typically normal. Restoring an expiring critical service during an outage may need the emergency path. An implementation falling outside its standard template requires reassessment.

**Emergency change evidence**  Urgency compresses the decision window while risk remains. Record the affected service, decision authority, narrowest effective change, current backup, observable success condition and latest safe backout. After restoration compare the actual revision with the approved state, verify business outcomes and review the emergency path.

**Interview follow-up**  Does an emergency remove the need for testing?

No. Run the most relevant feasible validations, make untested risk explicit and record compensating controls and follow-up.

### How should a Change Advisory Board evaluate risk?

**Syllabus**  23.43  Change approvals · 23.44  Change Advisory Board · 23.45  Risk assessment

Identify blast radius, correlated dependencies, reversibility, data conversion, simultaneous changes, client commitments and time to recover before the next market event. A CAB can provide cross-functional advice and scheduling coordination. The authorized decision-maker depends on policy and change type.

Assess likelihood and impact with evidence, then residual risk after staged rollout, tested backout and monitoring. A nominally small probability can still be unacceptable when a duplicate trade cannot be undone.

**Interview follow-up**  What would justify deferral despite test success?

A competing dependency change, unavailable validator, untested recovery of migrated state or insufficient safe time remaining.

### Quick revision

Use the right authority for the risk and document what could still go wrong after controls.

### Solved practice

**A standard restart now includes a new sequence-store migration. Which path applies?**

Hint — Check whether the original authorization includes data conversion.

**Solution**  It exceeds the usual restart scope. Raise a new assessed change with migration, compatibility and recovery evidence. Use expedited review only if the actual urgency warrants it.

### Further reading

- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)

---

<a id="ch-23-46"></a>

## 23.46–50  A simulated P1 from change approval through review

In this fictional market, a route upgrade must finish before the local change freeze. The old and new services share a backward-compatible journal.

### What belongs in the execution and rollback plan?

**Syllabus**  23.46  Implementation plans · 23.47  Rollback plans · 23.48  Post-implementation reviews · 23.49  Trading-hours change restrictions

Record precise artifact and configuration versions, prerequisite evidence, named executor and observer, order of actions, expected outputs, abort thresholds and the last safe decision time. Backout must account for state written since deployment. Confirm old readers, ownership transfer, session continuity and downstream reconciliation. Test the plan in advance.

A trading-hours freeze protects critical intervals such as auctions. Document market calendars, time zones and exception authority. After implementation compare intended and actual results, deviations, residual risks, incidents and whether safeguards worked.

**Interview follow-up**  A window ends at 09:00 and rollback plus validation takes 18 minutes. When is the boundary?

08:42 at the very latest without contingency. Set a decision point earlier to allow for approval and variation.

### How would you command a failed release with live exposure?

**Syllabus**  23.50  Complete simulated P1 incident

| UTC | Evidence | Decision |
|---|---|---|
| 08:40 | Version B enabled after checks | Observer compares matched cohorts |
| 09:30 | Cancel acknowledgements silent, 24 live orders | Declare P1, pause new flow, invoke authorized broker cancel path |
| 09:32 | Only B affected, evidence retained | Emergency authority approves isolating B and restoring A |
| 09:35 | Broker reports 20 cancelled, 3 filled, 1 unknown | Reconcile executions and escalate remaining ID individually |
| 09:39 | Last order confirmed cancelled, single owner restored | Verify 21 cancels and 3 fills against risk and records |
| 09:44 | Controlled flow stable, desk confirms | Expand gradually, monitor, issue recovery update |

After the agreed observation period, publish final impact and timeline. Open a problem for the suspect cancel path and an action to reproduce the opening burst. Preserve evidence before concluding the deployment caused the failure.

**Interview follow-up**  Why not reopen at 09:35?

One order is unresolved and the replacement route has yet to prove safe cancellation and consistent ownership.

### Quick revision

Time-box recovery decisions, retain authority during a freeze and reconcile every live obligation before broad reopening.

### Solved practice

**The first alert fired at 09:30, command accepted at 09:31 and the desk validated at 09:44. What do you report?**

Hint — Separate timestamps from inferred start time.

**Solution**  Alert to acceptance was one minute and alert to business validation fourteen. Establish actual impact onset separately before claiming detection or total outage duration.

### Further reading

- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

### Mock interview • The opening release

At 13:31 the desk has no confirmed electronic cancellation path for Route B. The broker offers an approved voice procedure. The trading-hours change freeze is active.

#### Scenario • How do you organize the response and authorize intervention?

Apply the local major-incident matrix. I would treat lost cancellation control as critical pending confirmation, assign a commander, scribe, technical lead, communications owner and desk validator, and activate the authenticated contingency procedure. Record original order references to avoid overlapping instructions. Use the named emergency change authority for a bounded intervention with observed baseline, exit criteria, backout and an independent observer. Give stakeholders a timed update without guessing the cause.

**Follow-up**  What must the post-incident review contain?

The impact interval, decisions and evidence available then, technical trigger, contributing factors, recovery delays and corrective work with owners, deadlines and tests. Verify actual exposure and reconcile verbal instructions as well as electronic ones.
