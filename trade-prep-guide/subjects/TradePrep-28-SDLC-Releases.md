# TradePrep  /  SDLC and Release Management

Subject 28  •  8 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [28.01–05  From business need to testable design](#ch-28-01)

- [28.06–09  Development, verification, deployment and maintenance](#ch-28-06)

- [28.10–14  Planning controlled releases and interrupt-driven work](#ch-28-10)

- [28.15–17  Stories, acceptance criteria and defect triage](#ch-28-15)

- [28.18–25  Testing a trading release at the right boundary](#ch-28-18)

- [28.26–32  Preparing artifacts, environments and compatible migrations](#ch-28-26)

- [28.33–40  Go-live, rollback and hypercare](#ch-28-33)

- [28.41–43  Case study · A release fails only at the open](#ch-28-41)

---

<a id="ch-28-01"></a>

## 28.01–05  From business need to testable design

The software development lifecycle connects a user need to an operated service. Trace one requirement through design, implementation, verification, release and maintenance.

### How do you gather requirements for a cancellation feature?

**Syllabus**  28.01  Software development lifecycle · 28.02  Requirements gathering

Interview traders, operations, risk, compliance, integration partners and on-call staff. Observe the current workflow. Define who may act, when the action becomes binding, which systems are authoritative and what happens when a fill crosses the cancel. Capture normal examples, exceptional cases, data definitions and unresolved decisions.

Agree which business clock matters. A button click, gateway acceptance and venue cancellation are different events. Record dependencies and have owners resolve conflicting terminology before estimating delivery.

**Software development lifecycle**  Trace an authorized cancel requirement through design, implementation, testing, deployment, maintenance and retirement. The acceptance condition must specify how a fill racing cancellation affects the final booked quantity. Give that rule a stable ID and carry it through the test evidence, operating guide and regression suite.

**Interview follow-up**  How do you handle a request for instant cancellation?

Separate immediate local feedback from venue confirmation. Agree a measurable response target and a visible pending state until external confirmation.

### How do functional and nonfunctional requirements shape design?

**Syllabus**  28.03  Functional requirements · 28.04  Nonfunctional requirements · 28.05  Design

Functional requirements describe behaviour such as suppressing a duplicate cancel and retaining the original result. Nonfunctional requirements constrain qualities such as latency, availability, auditability, capacity and authorized access. Make them measurable under stated conditions.

| Requirement | Design choice | Evidence |
|---|---|---|
| One effect per cancel intent | Scoped key and durable outcome | Retry after lost response |
| p99 local acceptance under 100 ms at 2,000/s | Bounded queue and indexed lookup | Representative peak test |
| Audit every decision | Versioned event and actor identity | Reconstruct a sample workflow |

Write down alternatives and rejected assumptions. A synchronous wait for final venue state may violate local latency requirements. An asynchronous state machine adds complexity but accurately describes uncertainty.

**Interview follow-up**  Which missing requirement could block the design?

Who may cancel during failover and how the service identifies outstanding orders when the primary site is inaccessible.

### Quick revision

Tie each requirement to a business decision, design mechanism and verifiable result.

### Solved practice

**Rewrite “the system should be reliable” into an acceptance target.**

Hint — Specify population, interval, outcome and evidence.

**Solution**  For example, over 28 days at least 99.95% of eligible cancel requests receive a durable receipt within 250 ms at the client boundary, with overdue requests included. Track final venue outcome separately.

### Further reading

- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-28-06"></a>

## 28.06–09  Development, verification, deployment and maintenance

A feature is operable when someone can detect failure, recover it and explain its state after the original developer has left.

### What should engineering provide before handing a change to QA?

**Syllabus**  28.06  Development · 28.07  Testing

Implement a narrow, reviewable increment. Preserve compatibility, validate inputs, log bounded decision fields and define behaviour under retry, invalid state and missing dependencies. Supply unit tests, fixtures, contracts and a reproducible build. Keep test data fictional and avoid real network effects.

Testing compares the artifact to agreed requirements. Use automated checks for deterministic behaviour and exploratory testing for unexpected interactions. Record missing coverage explicitly, especially partial fills during reconnects and time-dependent market transitions.

**Development exit criteria**  A component test may prove a valid replace updates state. Integration must also show that both adapters agree on quantity units, and user acceptance should demonstrate that the desk can identify the active version. A deployed change becomes operationally complete only after monitored verification and support handover.

**Interview follow-up**  Why involve support before deployment?

Support can identify missing correlation IDs, unsafe restart assumptions, difficult-to-observe failure states and runbook gaps while changes are inexpensive.

### How do deployment and maintenance feed the next cycle?

**Syllabus**  28.08  Deployment · 28.09  Maintenance

Deployment places an artifact in an environment. A release makes behaviour available to users and may occur later via a flag. Track both moments. Begin with a bounded cohort, verify version and health, then compare business outcomes before expanding.

Maintenance includes corrective fixes, adaptation to changed partner protocols, usability or performance improvements and preventive work such as updating dependencies. Feed incidents, user feedback and support cost back into the backlog with measured impact.

**Interview follow-up**  How do you detect unused flags becoming a liability?

Track flag owner, intended lifetime, actual exposure, both code paths and removal tests. Retire the obsolete branch after the recovery window.

### Quick revision

Build observability and recovery into the same increment as the user-facing feature.

### Solved practice

**A feature is deployed Monday and enabled Thursday. Failures begin Thursday. What should the timeline contain?**

Hint — A code rollout and a behaviour change are separate events.

**Solution**  Record both timestamps, effective flag targeting, cohorts, config changes and dependency events. Compare enabled and disabled traffic on the same build before isolating the cause.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-28-10"></a>

## 28.10–14  Planning controlled releases and interrupt-driven work

Delivery methods organize feedback and risk. They do not exempt a trading change from validation or authorization.

### When do sequential and iterative approaches fit?

**Syllabus**  28.10  Waterfall · 28.11  Agile

A waterfall-style plan sequences requirements, design, build, test and deployment with formal handoffs. Stable external certification milestones can benefit from explicit dependencies, but discovering a misunderstood workflow late is expensive. Agile delivery uses smaller increments and frequent feedback to revise priorities and assumptions.

A practical integration can keep a fixed broker certification date while rehearsing logon, orders, cancels and recovery incrementally. Demonstrate working behaviours to users and track release evidence continuously.

**Interview follow-up**  Does iterative delivery mean incomplete documentation?

No. Maintain diagrams, decisions, contracts and runbooks as working parts of each increment. The useful level depends on risk and future users.

### How do Scrum and Kanban handle competing work?

**Syllabus**  28.12  Scrum · 28.13  Kanban · 28.14  Sprints

Scrum organizes work around a Product Goal and a Sprint Goal. A Product Owner orders the backlog, Developers plan and produce a usable increment and a Scrum Master supports effectiveness. A Sprint lasts one month or less. Planning, Daily Scrum, Review and Retrospective serve different inspection and adaptation needs.

Kanban defines workflow and explicit policies, controls work in progress and improves flow. Track throughput, cycle time, work item age and queue size. An on-call team can reserve capacity and use an explicit expedite policy for severe incidents. Too many expedited items break the limit and starve prevention.

**Interview follow-up**  Can the team change scope during a Sprint?

Developers and Product Owner may renegotiate scope as learning occurs without endangering the Sprint Goal. Make unplanned support work visible.

### Quick revision

Select a feedback cadence, protect urgent incident work and measure the cost of interruptions.

### Solved practice

**An operations team completes 15 comparable tickets per week with 30 in progress on average. Estimate average flow time.**

Hint — Use a stable system with consistent start and finish boundaries.

**Solution**  Little’s law gives 30 ÷ 15 = two weeks. Examine blocked work and age before increasing intake. Averages do not guarantee a particular ticket deadline.

### Further reading

- [Schwaber and Sutherland — Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [Kanban Guides — The Kanban Guide](https://kanbanguides.org/english/)
- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)

---

<a id="ch-28-15"></a>

## 28.15–17  Stories, acceptance criteria and defect triage

A story describes value. Acceptance criteria remove ambiguity at the boundaries where production failures occur.

### How do you write a useful story for a retry?

**Syllabus**  28.15  User stories · 28.16  Acceptance criteria

“As a dealer, I want to retry a timed-out cancel without creating a second venue instruction, so I can control outstanding exposure.” Define the scope of the retry key, expiry and expected result when the original request is still pending.

| Given | When | Then |
|---|---|---|
| Accepted cancel with lost client response | Same key and payload arrive | Return existing state and emit no new command |
| Prior request exists | Same key with another order arrives | Reject the conflict and retain evidence |
| Fill arrives before cancel confirmation | Status is recomputed | Apply the fill and reconcile cancellable leaves |

Acceptance criteria apply to the specific story. The team’s Definition of Done covers common quality obligations such as review, tests and operational documentation.

**Interview follow-up**  Why include a negative criterion?

The happy path alone cannot establish safety when identity is reused or state has changed.

### How should a defect move from report to closure?

**Syllabus**  28.17  Defect lifecycle

Capture environment, exact build and config, expected and observed outcomes, minimal steps, frequency, scope and sanitized evidence. Reproduce, triage severity and priority, assign ownership, identify cause and implement a fix with a failing-then-passing regression. Retest the original case and neighboring paths. Verify deployment if closure requires live confirmation.

A nonreproducible timing issue may need more instrumentation. A duplicate report should link to its controlling defect. A deferred defect requires explicit residual risk and a review point.

**Interview follow-up**  When should QA reopen a defect?

When the agreed outcome still fails on the intended fixed build or an original condition was missed. A separate newly introduced failure may warrant a linked regression defect.

### Quick revision

Define concrete examples, preserve reproducibility and verify the original outcome after repair.

### Solved practice

**The screen displays one cancellation but the adapter sent twice. Did the story pass?**

Hint — Test the specified side effect.

**Solution**  No. The criterion requires one venue instruction. Verify the outbound journal and counterparty result, then retest timeout and concurrent retry with an assertion on actual commands.

### Further reading

- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)
- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)

---

<a id="ch-28-18"></a>

## 28.18–25  Testing a trading release at the right boundary

A test’s value depends on which defects it can expose and which dependencies it replaces.

### How do unit, integration and system tests differ?

**Syllabus**  28.18  Unit testing · 28.19  Integration testing · 28.20  System testing

A unit test verifies a small rule in isolation, such as rejecting a negative quantity. Integration tests exercise actual boundaries such as a database transaction, adapter serialization or session recovery. A system test drives the assembled product through a realistic workflow with controlled external dependencies.

A mocked venue can return the expected acknowledgement even if the actual serializer sends the wrong tag. Add contract fixtures, negative examples and partner certification where appropriate. Control test clocks, record seeds and clean state between runs.

**Interview follow-up**  Which test catches two workers posting the same fill?

A concurrent integration test against the real uniqueness and transaction semantics. Also verify the user-visible position in a system test.

### How do regression, UAT and smoke testing overlap?

**Syllabus**  28.21  Regression testing · 28.22  User acceptance testing · 28.23  Smoke testing

Regression tests protect existing behaviour after change and can run at any level. UAT asks business representatives to validate fitness for actual workflows. Smoke tests quickly check the essential path on a candidate deployment before expensive verification. A successful login is a weak smoke test for order routing.

**Interview follow-up**  Can UAT replace failure testing?

No. Business sign-off cannot establish internal crash recovery, capacity or every concurrency invariant.

### How would you design a performance test?

**Syllabus**  28.24  Performance testing · 28.25  Load and stress testing

Define peak arrival rate, burst shape, payload distribution, warm-up, observation interval and latency and error targets. Load testing exercises expected demand. Stress testing pushes beyond capacity to expose the saturation knee and recovery behaviour. A soak detects leaks and slow accumulation. Simulate partner slowdown, retries and one lost node.

Use a generator that records scheduled arrival versus actual start so a slow system does not artificially reduce demand. Report completions, outstanding work, tail latency, dropped requests and recovery time together.

**Interview follow-up**  Why does a flat throughput line with rising latency matter?

The bottleneck has likely saturated. Additional demand waits in queues. Compare arrival, service and queue age to locate the constraint.

### Quick revision

Use small tests for rules, integrated tests for boundaries and representative workloads for operational confidence.

### Solved practice

**The test sends 3,000/s for 60 seconds and completes 171,000 by the cutoff. Is that a 5% error rate?**

Hint — Distinguish incomplete from failed.

**Solution**  180,000 were offered and 9,000 remain unaccounted for, or 5%. Split rejected, queued, timed out, dropped and late-success cases before assigning an error rate.

### Further reading

- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

---

<a id="ch-28-26"></a>

## 28.26–32  Preparing artifacts, environments and compatible migrations

A release is a specific combination of code, configuration, dependencies and data shape. A version number alone is insufficient to reproduce it.

### What should stay constant across environments?

**Syllabus**  28.26  Environment management · 28.27  Configuration management · 28.28  Build management

Build from a reviewed commit with pinned inputs and record build metadata, dependency inventory and digest. Promote that same tested artifact. Track legitimate environment differences such as endpoints, scale and identities in versioned configuration. Validate schema, precedence, required values and feature flags without logging secret material.

Detect drift by comparing desired and effective configuration. A mounted value may change while the process still uses its startup copy. Exercise reload semantics and prove what is actually serving.

**Interview follow-up**  Why avoid rebuilding at the production gate?

A dependency or toolchain can change after testing. Promoting an identified artifact narrows the untested difference to its environment.

### What does a decision-ready release note include?

**Syllabus**  28.29  Release notes · 28.30  Release planning · 28.31  Dependency validation

State user impact, affected components, version and digest, prerequisites, compatibility limits, feature exposure, known issues, monitoring and recovery instructions. Plan owners, sequence, calendar, support coverage and fallback time. Validate actual partner versions, permissions, certificate availability, capacity and dependency contracts before the window.

**Interview follow-up**  Who needs a different version of the release notes?

Users need behaviour, timing and required actions. Operators need evidence, failure gates and exact recovery steps. Use consistent scope across both.

### How do you migrate a live column without breaking rollback?

**Syllabus**  28.32  Database migrations

Use expand, migrate, contract. Add a compatible field first. Deploy writers maintaining old and new representations consistently. Backfill in bounded, restartable batches with version checks so a recent edit is not overwritten. Compare counts and values, switch readers, monitor and keep the previous representation through the rollback window. Remove it in a later reviewed change.

**Interview follow-up**  Which risk remains during an additive migration?

DDL locks, extra write load, replication lag and compatibility with strict clients. Measure these with realistic data and stop thresholds.

### Quick revision

Promote one known artifact and keep old and new readers compatible until recovery no longer depends on the old representation.

### Solved practice

**A new field stores cents and the old field stores currency units. How do you verify the backfill?**

Hint — Check semantics and concurrency, beyond non-null counts.

**Solution**  Define currency precision and rounding, compare converted values by currency including negatives and boundary cases, reconcile aggregates and detect rows modified during the batch.

**A new quantity field is 12,345 hundredths. An old consumer accepts only integral shares. Is rounding an acceptable rollback?**

Hint — Test conservation of economic quantity.

**Solution**  The exact amount is 123.45. Rounding to 123 loses 0.45 and rounding up adds 0.55. Restrict incompatible flow and use a compatible reader or authorized transformation with explicit residual treatment.

### Five-stage interview · A rolling upgrade changes quantity units

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A new release stores quantities in hundredths. Why is a type-compatible schema still dangerous?

Both old and new readers may accept the same integer while interpreting it at different scales. A stored 125 can mean 125 shares or 1.25. Compatibility includes units, rounding, null behavior, downstream exports and recovery paths.

#### 2. How would you stage the migration?

Add an explicit scaled field and a version discriminator. Deploy readers that understand both forms before enabling new writes. Backfill deterministically from the old field, compare representations, then switch reads. Delay destructive cleanup until rollback and retention windows close.

#### 3. Which fixtures would reveal conversion defects?

Use zero, one whole share, 1.25, the largest supported amount, a correction and a historical record without the new field. Compare UI, risk reservation, outbound message and allocation totals. Reject fractions on routes that accept only whole shares.

#### 4. The new writer has emitted fractional trades. Can you immediately restore the old binary?

First stop incompatible writes and identify every fractional record and external effect. An old binary may truncate exposure. Use a compatible recovery version or forward correction and reconcile with the broker. Avoid overwriting committed fractional history.

#### 5. What evidence is required to retire the old column?

Inventory every reader, archival export, job and recovery image. Require a completed backfill with zero unexplained differences, observed absence of old reads and a rehearsed restore. A release note should identify who can pause the transition and the last reversible point.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-28-33"></a>

## 28.33–40  Go-live, rollback and hypercare

Write the stop conditions before the window. A healthy deployment command cannot authorize the next stage on its own.

### What is on your go-live checklist?

**Syllabus**  28.33  Deployment checklist · 28.34  Change approval · 28.35  Maintenance windows · 28.36  Go-live decisions

Confirm signed-off scope, target inventory, tested artifact, current backups and restore evidence, capacity, compatibility, change authority, named executor, business validator, communications and escalation cover. Verify baseline charts and alerts. Rehearse the commands and rollback including a data-state check.

Calculate the last safe decision from window end minus rollback, validation and contingency. Reassess after each delay. A maintenance window grants scheduled time subject to controls. A missing critical dependency is still a no-go.

**Interview follow-up**  What if the approver is unreachable?

Use the authorized alternate path. Without the required decision, defer the step and preserve remaining safe time.

### When do you roll back versus forward?

**Syllabus**  28.37  Rollback · 28.38  Roll-forward

Roll back when the old artifact remains compatible, the fault is isolated to the change and backout is tested within the remaining time. Roll forward when new state makes reversal unsafe and a bounded verified correction reduces overall risk. Either choice can require traffic isolation, fencing and reconciliation.

**Interview follow-up**  Can disabling a flag count as mitigation?

Yes when it actually bypasses the faulty path and preserves state. Verify effective exposure and track the durable fix and flag cleanup.

### What ends hypercare?

**Syllabus**  28.39  Post-deployment validation · 28.40  Hypercare

During heightened post-release support compare control and candidate by version and route. Check latency, rejections, consumer lag, errors, positions and unknown order state. Confirm actual business workflows with their owners. Maintain enhanced staffing until representative traffic and critical batch cycles pass agreed criteria.

**Interview follow-up**  Why avoid declaring success on a quiet Sunday?

Key market-open or volume-dependent paths may remain unexercised. Plan monitored exposure at the next representative session.

### Quick revision

Use an explicit go/no-go authority, compatibility-based recovery and measurable exit criteria.

### Solved practice

**The window ends at 22:00. Backout takes 12 minutes, verification 8 and contingency 5. It is 21:37. Can you begin a risky step?**

Hint — Compute the last safe decision point.

**Solution**  The boundary was 21:35. Do not initiate the step. Invoke the agreed stop, recovery or authorized extension process while accounting for the current state.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

---

<a id="ch-28-41"></a>

## 28.41–43  Case study · A release fails only at the open

An adapter upgrade passes overnight smoke tests. At open the candidate has 48 late acknowledgements in 600 submissions. The stable cohort has 12 in 2,400.

### How would you investigate and stabilize?

**Syllabus**  28.41  Release failure investigation · 28.42  Production stabilization

Candidate late rate is 8% versus 0.5% on stable, a sixteenfold difference. Check that routes, order types and load are comparable. Freeze expansion and engage the incident path. Preserve image, config and deployment timeline. Compare pool wait, downstream timings, queue age and partner rejects.

Stabilization means bounding exposure, protecting cancels, accounting for unknown orders and restoring sustainable processing. Confirm spare capacity before rerouting. Observe the backlog after admission recovers. A falling error count can merely reflect throttling.

**Reproduce the opening burst**  A steady 100 orders per second can conceal a failure at 2,000 per second for five seconds. Replay the burst against the same cold caches and session startup sequence. Measure queue ages, pool wait, acknowledgment latency and residual backlog. Compare the previous release on the identical fixture.

**Interview follow-up**  What could confound the cohort comparison?

If only the candidate handles a slow partner, the version association may reflect routing. Compare matched cohorts or reproduce against a controlled simulator.

### How would you finish the deployment case?

**Syllabus**  28.43  Trading application deployment case study

In this exercise the candidate introduced a smaller connection pool. Reproduce peak concurrency with both pool settings and confirm wait time changes. Restore the approved compatible configuration on a bounded cohort, verify loaded values and reconcile outstanding responses. Expand only after representative traffic, normal queue age and desk sign-off.

Record the exact results, rejected hypotheses and validation timeline. Add a peak-load regression, configuration-range check and cohort dashboard. Schedule removal of temporary workarounds and assign review owners.

**Interview follow-up**  Why not just double the pool everywhere?

The downstream service may have a hard connection limit. Measure total concurrency across replicas and budget the dependency before increasing it.

### Quick revision

Compare matched cohorts, stabilize the actual workflow and turn the observed failure into a release gate.

### Solved practice

**Stable traffic can absorb only 300 extra orders per minute and the candidate carries 600. What can you do?**

Hint — Distinguish route removal from available capacity.

**Solution**  A full shift would overload stable by 300 per minute. Bound new intake under the agreed policy, protect risk-reducing actions and activate tested spare capacity or a compatible repair. Track waiting orders explicitly.

### Further reading

- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

### Mock interview • The opening release

At 13:38 the broker confirms 21 cancellations and 3 completed orders among the 24 unresolved requests. The old artifact is compatible. The emergency authorization expires at 13:55. Backout needs 8 minutes, validation 5 and contingency 3.

#### Scenario • How much decision time is left and what would you verify?

The latest planned start is 13:39, leaving one minute. I would confirm authority, artifact identity, prior rehearsal, configuration compatibility, exclusive ownership and adequate capacity. Independently reconcile the 21 cancelled orders and three completions, including partial fills before cancellation, against positions and desk records. If prerequisites cannot be met in time, preserve containment and invoke the authorized extension or alternate plan.

**Follow-up**  Why are matching order counts insufficient?

Order counts do not validate side, filled quantity, correction history, price or account. Reconcile economic effects and remaining working quantity per order.
