# TradePrep  /  Jira, Salesforce and Support Tools

Subject 36  •  7 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [36.01–08  Choosing the right support record](#ch-36-01)

- [36.09–15  Priorities, ownership and workflow transitions](#ch-36-09)

- [36.16–19  Writing evidence a second engineer can reproduce](#ch-36-16)

- [36.20–23  JQL, saved filters and SLA evidence](#ch-36-20)

- [36.24–26  Backlog, sprint and release evidence](#ch-36-24)

- [36.27–32  Connecting Salesforce, engineering and service management](#ch-36-27)

- [36.33–37  Turning a ticket history into defensible examples](#ch-36-33)

---

<a id="ch-36-01"></a>

## 36.01–08  Choosing the right support record

A client report, a production incident and a software defect may describe one chain of events. Separate the work and link the evidence.

### How do you triage a new ticket?

**Syllabus**  36.01  Ticket lifecycle · 36.02  Incident tickets · 36.03  Service requests · 36.04  Defects

Capture reporter, channel, UTC time, service, affected action, scope, example, expected result and urgency. Confirm receipt and assign an accountable owner. Investigate, document decisions, resolve, obtain validation and close under the local workflow. Reopen when original criteria fail or link a distinct recurrence.

An incident coordinates service restoration. A request fulfills an approved need such as new access. A defect tracks incorrect behavior against an agreed requirement. A previously working account that suddenly loses access may require incident handling even if the initial category says request.

**Count the work correctly.** Three users report missing fills. A single downstream consumer has stopped. Keep three client contacts for their separate communication obligations, link them to one incident while that hypothesis holds and open an engineering defect only once the behavior is reproducible. A request to add a freshness indicator is a separate change in capability. If one user later proves to have an unrelated permission issue, split that case with its own resolution criteria. This prevents both inflated outage counts and lost customer follow-up.

**Interview follow-up**  The outage ends after rollback. Should the defect close too?

No. Preserve the link and keep engineering work open until a verified correction or authorized disposition exists.

### How do enhancements, stories, epics and subtasks relate?

**Syllabus**  36.05  Enhancements · 36.06  User stories · 36.07  Epics · 36.08  Subtasks

An enhancement requests new or changed capability. A user story frames the desired outcome and acceptance criteria. An epic groups related delivery outcomes over a larger scope. Subtasks divide a parent’s work into owned steps. Actual work types and hierarchy depend on project configuration.

**Example**  Epic for broker onboarding → Story for cancel recovery → Subtasks for mapping, certification and support rehearsal

Keep operational incident identifiers linked separately. Completing a coding subtask cannot establish user acceptance or restoration.

**Interview follow-up**  Why not record all client reports as defects?

Multiple reports can have the same cause, involve configuration rather than code or request unsupported behavior. Separate demand volume from confirmed defects.

### Quick revision

Identify the work, owner and completion evidence before choosing a record type.

### Solved practice

**A client asks for a new notification because yesterday’s outage was hard to detect. What records do you create?**

Hint — Separate past service impact from future capability.

**Solution**  Link the original incident and review to an enhancement or story with delivery, notification and escalation criteria. Add implementation and test subtasks. Do not count the request as a second outage.

### Further reading

- [Atlassian — Linking work items](https://support.atlassian.com/jira-software-cloud/docs/link-issues/)
- [Atlassian — Incident management](https://www.atlassian.com/incident-management/handbook)
- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)

---

<a id="ch-36-09"></a>

## 36.09–15  Priorities, ownership and workflow transitions

Ticket systems make commitments visible only when status changes correspond to actual decisions.

### How do you assign and escalate an urgent report?

**Syllabus**  36.09  Priority · 36.10  Severity · 36.11  Assignment · 36.12  Escalation

Severity expresses consequence and priority expresses handling order under policy. Assess exposure, time to harm, client scope and available alternatives. A single blocked cancellation can outrank a large number of cosmetic issues. Record the basis and reassess when the workaround fails.

Use a named owner or monitored queue, explicit acceptance and next update. Escalate functionally for specialist help and through management for resources or authority. A vendor assignment does not remove the internal communication obligation. Verify that the receiving person actually acknowledged.

**Interview follow-up**  What if a ticket changes teams three times?

Appoint a coordinating owner, summarize evidence and hold a joint triage. Measure handoff delay separately from active engineering time.

### What makes a status transition meaningful?

**Syllabus**  36.13  Workflow transitions · 36.14  Ticket dependencies · 36.15  Acceptance criteria

Use explicit criteria for triaged, investigating, awaiting external action, ready for validation and closed. A workflow can restrict who transitions, validate required fields or trigger automation. Verify the actual configuration. A waiting status should identify the dependency, owner and chase date.

Link “blocks” in the correct direction. In Alder’s case broker certification blocks B’s launch. Define acceptance as a verifiable result, such as one outbound cancel and matching accepted confirmation after a retransmitted report. State the evidence needed for closure.

| Transition | Evidence the owner should enter | Next commitment |
|---|---|---|
| New to investigating | Validated scope, consequence and a sample reference | Named resolver and update deadline |
| Investigating to waiting for partner | Exact unanswered question and partner reference | Internal owner and fallback time |
| Waiting to monitoring | Intervention, version and initial validation | Monitoring window and exit criteria |
| Monitoring to resolved | Outcome for the original population and client impact | Known issues and linked prevention work |

A workflow transition can affect automatic notices or SLA clocks. Verify the actual configuration. Waiting on an external party does not transfer the client relationship.

**Interview follow-up**  Is closing a blocker enough to close every dependent item?

No. Verify that the dependency was satisfied and each downstream workflow has met its own acceptance criteria.

### Quick revision

Represent consequence, responsibility, dependency and completed evidence separately.

### Solved practice

**An incident waits on a broker at 09:50 with a 10:00 cutoff. The normal vendor response is 30 minutes. What changes?**

Hint — Use business urgency.

**Solution**  Escalate through the urgent path immediately and engage the desk fallback. Keep a named owner and earlier checkpoint. Do not wait for the default ticket timer.

### Further reading

- [Atlassian — Linking work items](https://support.atlassian.com/jira-software-cloud/docs/link-issues/)
- [Atlassian — Service management SLAs](https://support.atlassian.com/jira-service-management-cloud/docs/what-are-slas/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-36-16"></a>

## 36.16–19  Writing evidence a second engineer can reproduce

A useful ticket separates observation from inference and private investigation from the client’s next action.

### What belongs in a reproduction record?

**Syllabus**  36.16  Reproduction steps · 36.17  Evidence attachment

Use a controlled fixture, environment, build, configuration fingerprint, prerequisites, exact actions, expected behavior, actual behavior, frequency and cleanup. Preserve UTC timestamps, scoped references, source names and small redacted extracts. Link protected originals in controlled storage. Verify that attachments inherit the intended visibility.

~~~text
CERT / build B7 / route simulator / 13:42:00 UTC
Submit 100, receive E1 for 30, replay E1 with unchanged content.
Expected filled 30 and leaves 70. Observed filled 60 and leaves 40.
Reproduced 3 of 3 times. Comparison build B6 shows 30 and 70.
~~~

**A reproducible entry.** In the certification environment, use build B7 and a synthetic order for 100. Record one fill E1 for 40, reconnect and receive E1 again with replay context. Expect one posting, cumulative quantity 40 and 60 working. Observed two durable postings and a position increase of 80. A B6 comparison using the same account configuration produced one posting. Include the test timestamp, input version and a redacted ledger comparison. Keep the defect open until the duplicate case and an ordinary second fill with a distinct ID both pass.

**Interview follow-up**  Does three of three prove the production cause?

It establishes reproducibility under the stated fixture. Match production build, input and effect before asserting causation.

### How do internal comments differ from client updates?

**Syllabus**  36.18  Internal comments · 36.19  Client-facing updates

An internal comment can include restricted evidence links, competing hypotheses, rejected tests, owners and pending decisions. Use authorized channels even internally. A public reply states observed impact, safe action, current status and next update without revealing implementation secrets, other clients or unconfirmed causes.

> We are checking a discrepancy in displayed fill quantities on the affected route. Please confirm uncertain orders through the desk before resubmitting. We will update you by 14:00 UTC.

Check notification targets and attachments before publishing. A private comment in one tool may have different synchronization rules in another.

**Interview follow-up**  Why avoid saying “display only” yet?

The ledger and counterparty must agree first. Premature assurance can cause incorrect position decisions.

### Quick revision

Write enough to reproduce privately and enough to act safely externally.

### Solved practice

**Rewrite “FIX broken again. Dev looking.” for internal use.**

Hint — Include the exact symptom and next decision.

**Solution**  At 13:42 UTC the certification adapter on B7 applied replayed E1 twice. The B6 comparison posted once. The gateway owner is checking persistence order by 13:55. Hold B7 release. Attach the redacted fixture and link the defect.

### Further reading

- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-36-20"></a>

## 36.20–23  JQL, saved filters and SLA evidence

Jira Query Language selects work items using fields, operators and values. It does not execute arbitrary SQL or automatically expose every project.

### How do you build a JQL filter and check its scope?

**Syllabus**  36.20  JQL · 36.21  Filters

Start from a known project and one known issue. Add predicates one at a time. Use parentheses around alternatives, account for empty fields explicitly and name a timezone for date interpretation. The examples use fictional projects and conventional field names. Verify names, priority values and permissions in the target site.

~~~jql
project = OPS AND statusCategory != Done
AND (priority in (Highest, High) OR assignee is EMPTY)
ORDER BY priority DESC, created ASC
~~~

~~~jql
project = OPS AND assignee = currentUser()
AND updated <= "-2d" AND statusCategory != Done
ORDER BY updated ASC
~~~

The first returns high-priority or unassigned open work, including lower-priority unassigned items. The second finds stale assigned work under the site’s time interpretation. Save with a meaningful owner and description. Sharing a filter does not grant access to its underlying issues.

| Fixture in project OPS | First query result | Reason |
|---|---|---|
| High, assigned, in progress | Included | Priority matches |
| Low, unassigned, open | Included | The empty-assignee branch matches |
| Highest, unassigned, done | Excluded | The status category condition still applies |
| Low, assigned, open | Excluded | Neither alternative matches |

If the parentheses are omitted, the unassigned branch can include items outside the intended project or status. Add a known unassigned ticket from a different project to the test set. Compare the result against an explicit expected list before using it for escalation.

**Interview follow-up**  Why might two users opening the same filter see different counts?

Permissions, issue security, relative time and currentUser() change the effective population.

### What should a support dashboard show?

**Syllabus**  36.22  Dashboards · 36.23  SLA tracking

Separate queue stock, inflow, completed work, aging, unassigned critical work, imminent SLA breaches and recurring mechanisms. Use consistent filters and a refresh timestamp. Validate a sample against source tickets before relying on a dashboard during an incident.

An SLA timer has a target, calendar and configured start, pause and stop conditions. Distinguish first response, periodic update and resolution. A waiting status does not universally pause time. Track customer elapsed time alongside contractual measures.

**Calendar arithmetic.** A fictional support clock runs weekdays from 09:00 to 17:00. A Friday 16:40 report with a 60-working-minute target consumes 20 minutes that day and would be due Monday at 09:40, assuming no holiday or pause. A configured ten-minute pause during that Monday period moves the deadline to 09:50. If the market opens at 09:30, operational escalation may be required before the SLA is threatened. State both deadlines.

**Interview follow-up**  Why is updated time a weak proxy for progress?

Automation can refresh a timestamp without improving the service. Include accountable next action, age and breached commitments.

### Quick revision

Read a saved query as a population definition and an SLA as a configured clock.

### Solved practice

**The requirement is only high-priority unassigned open work. Correct the first query.**

Hint — Decide whether both conditions must be true.

**Solution**  Use project = OPS AND statusCategory != Done AND priority in (Highest, High) AND assignee is EMPTY. Check one high assigned, one low unassigned and one high unassigned example.

**A single customer incident creates three engineering defects and five update messages. How many incidents enter the customer incident rate?**

Hint — Define the metric’s grain.

**Solution**  One customer incident. Report three linked defects and five communications separately. Joining both child sets can produce 15 rows, so aggregate each relation independently before counting.

### Five-stage interview · The support dashboard undercounts reopened work

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. Why might a query for unresolved incidents miss a serious failure?

A ticket’s current status describes a snapshot. An incident can reopen and close within the same reporting period or carry an incorrect resolution field after reopening. Define whether the metric counts open inventory, arrivals, transitions or distinct incidents.

#### 2. What would you use for a first investigation?

Start with the authorized project and incident type, then inspect status history and resolution alongside linked incident, problem and change records. In a configured Jira project, a history filter such as status CHANGED FROM "Resolved" TO "Open" depends on the actual workflow names and permissions.

#### 3. One ticket reopens twice and another once. What is the count?

There are three reopen transitions and two affected tickets. A search returning matching issues normally produces two issue rows. Use the authorized transition history with stable event IDs to count three events. Specify timezone and half-open reporting boundaries.

#### 4. The service report shows fewer breaches than the engineering report. How do you reconcile?

Compare calendars, paused states, first-response versus resolution clocks, reopen behavior and ticket links. Reconstruct one timeline from immutable transitions. A customer-facing record may map to several engineering defects. Count the correct business object and disclose exclusions.

#### 5. What evidence belongs in each system?

Keep customer impact and approved updates in the service record. Put reproduction steps, component, fix version and validation in the engineering record. Link controlled artifacts with access checks. Avoid copying private logs or internal speculation into client-visible fields.

### Further reading

- [Atlassian — JQL fields](https://support.atlassian.com/jira-software-cloud/docs/jql-fields/)
- [Atlassian — JQL operators](https://support.atlassian.com/jira-software-cloud/docs/jql-operators/)
- [Atlassian — Service management SLAs](https://support.atlassian.com/jira-service-management-cloud/docs/what-are-slas/)

---

<a id="ch-36-24"></a>

## 36.24–26  Backlog, sprint and release evidence

Work can be complete in a sprint while remaining unavailable to customers. Keep planning, build and production state distinct.

### How should a support team manage a backlog during heavy on-call demand?

**Syllabus**  36.24  Backlog management · 36.25  Sprint tracking

Classify defects, improvements, operational risk and requests. Refine the high-value items with scope, dependencies, acceptance and size. Compare expected risk reduction and time sensitivity against effort. Use an explicit policy for critical interruptions and keep aging work visible.

During a sprint record the original commitment, added urgent work, completed items and reason for carryover. A burn chart reflects remaining work under a chosen estimate. Investigate scope changes and blocked items before interpreting velocity. Avoid ranking individual engineers by ticket count.

**Interview follow-up**  Why include recurring incidents in planning?

Repeated mitigation consumes engineering capacity and leaves customer risk. A small preventive fix may free more capacity than closing another occurrence.

### How do you connect a fix version to actual release status?

**Syllabus**  36.26  Release tracking

Link the defect to affected versions, target fix version, reviewed change, candidate artifact, verification record and deployment. Check which customer cohort received the release. A populated fix field is planning metadata. Confirm the running build and actual result, then update release notes and client cases.

**Trace the release claim.** The ticket lists fix version R12, the merge is in commit C9, but the deployed artifact manifest points to C8. R12 in the ticket is planning evidence. Compare the build provenance and deployment record with the active version on the affected instance. Then repeat the reproduction and confirm the business result. Closing the case solely because the release date passed would conceal a packaging omission.

**Interview follow-up**  What happens to the ticket after a rollback?

Record the failed rollout, restore accurate availability status, preserve the version trail and track the revised fix and client communication.

### Quick revision

Distinguish work selected, work accepted and behavior now in production.

### Solved practice

**Eight planned stories start a sprint. Two incidents enter and six planned stories plus both incidents finish. Report the result.**

Hint — Show scope changes explicitly.

**Solution**  Six of eight original items finished, two unplanned incidents were handled and two planned items remain. Eight total completions do not mean the original eight were delivered.

### Further reading

- [Atlassian — Scrum reports](https://support.atlassian.com/jira-software-cloud/docs/view-and-understand-the-sprint-report/)
- [Schwaber and Sutherland — Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)

---

<a id="ch-36-27"></a>

## 36.27–32  Connecting Salesforce, engineering and service management

The same client concern can have several valid records. Decide which system owns the customer conversation, technical change and service restoration.

### How do you handle a Salesforce case tied to one institution?

**Syllabus**  36.27  Salesforce cases · 36.28  Account and contact concepts · 36.29  Case escalation

An account represents an organization or customer relationship in this example. A contact represents a person associated through a relationship. A case records an issue, channel, status, ownership and interactions. Verify that the reporter may receive the information for that account and product. A contact match alone is insufficient.

Use configured assignment rules or queues for initial routing. Escalation rules can act when criteria and elapsed time are met. Check business hours, ownership, entitlement milestones and notifications in that organization. Maintain a case owner and link internal work through approved references.

| Record | Question it answers | Boundary |
|---|---|---|
| Account | Which organization and support agreement apply? | Avoid unrelated contacts or tickets in external updates |
| Contact | Who reported the problem and may receive the response? | Verify identity, role and channel under policy |
| Case | What outcome is owed to that customer? | Keep correspondence, owner and promised update time current |
| Linked engineering item | What shared defect or delivery task remains? | Use a restricted reference and a sanitized reproduction |

Two institutions may depend on one repair and still need different testing windows, updates and permission to close. Synchronize by identifiers and approved fields. Prevent an automated edit from triggering an endless update loop between systems.

**Interview follow-up**  What if multiple contacts report the same route failure?

Link separate authorized client communications to one coordinating incident where appropriate. Avoid exposing other accounts through shared comments or attachments.

### What makes a knowledge article useful in Confluence?

**Syllabus**  36.30  Knowledge base management · 36.31  Confluence documentation

Start with the recognizable symptom and scope. Add affected versions, prerequisites, low-risk checks, expected results, stop conditions, escalation, recovery validation and last verified date. Keep change history and an owner. Test search terms the service desk actually uses.

Separate client-facing guidance from restricted runbooks. Check space, page, linked source and attachment permissions with a representative authorized viewer. A link does not make the destination suitable for a wider audience.

**Interview follow-up**  How do you keep a workaround from becoming permanent?

Attach an expiry condition, link the corrective release and assign review when the underlying configuration changes.

### How might ServiceNow fit alongside Jira and Salesforce?

**Syllabus**  36.32  ServiceNow overview

A firm may use ServiceNow for incidents, requests, problem and change records, Jira for engineering delivery and Salesforce for client cases. Define a canonical ID in each, status mappings, one-way ownership per field, idempotent updates and a visible synchronization failure queue. Actual products and configurations vary.

**Interview follow-up**  Should Jira Done automatically close a client case?

Only if all contractual and validation criteria are independently satisfied. Usually production verification and confirmation are separate steps.

### Quick revision

Link records through scoped identifiers and make one owner authoritative for each decision.

### Solved practice

**The case says resolved but the fix is only in UAT. Correct the record.**

Hint — Check the actual customer outcome.

**Solution**  Verify whether an approved workaround restored service. Report that separately from the permanent fix. Correct the case status and next update under policy and link release validation.

### Further reading

- [Salesforce Trailhead — Case management automation](https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_case_manage)
- [Salesforce Trailhead — Account and contact relationships](https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning)
- [Atlassian — Linking a Confluence knowledge base](https://support.atlassian.com/jira-service-management-cloud/docs/link-confluence-spaces-to-your-service-project/)
- [ServiceNow — IT service management](https://www.servicenow.com/products/itsm.html)

---

<a id="ch-36-33"></a>

## 36.33–37  Turning a ticket history into defensible examples

Hundreds of work items can support a few excellent interview stories. The challenge is distinguishing contribution from volume and service impact from administrative status.

### How would you audit support quality and recurrence?

**Syllabus**  36.33  Support reporting · 36.34  Ticket quality · 36.35  Recurring issue analysis

Define source, date range, permission scope, inclusion rules, duplicate handling and business calendar. Report inflow, resolved work, reopen fraction, age percentiles, time to acknowledge and customer recovery. Distinguish unique incidents from related client contacts. Sample tickets for clear impact, timeline, ownership, evidence, safe resolution and closure proof.

Normalize recurring symptoms into candidate groups using service, version, reason and first divergence. Validate groups manually against actual causes. Normalize by traffic. A rising count can follow higher volume. A falling count can follow monitoring failure.

**A queue balance is an audit test.** Begin with 42 open cases, receive 18 new ones, close 15 and reopen three. With no moves or merges the expected closing queue is 48. If the dashboard shows 45, reconcile changed assignment groups, duplicate merges, archived items and the order of snapshot timestamps. Do not calculate average resolution time from only the easy cases closed that day. Report the age of open cases and examine the oldest high-impact exceptions separately.

**Interview follow-up**  How do you calculate reopen rate fairly?

Choose a resolved cohort and observation interval. Count distinct items reopened in that interval divided by eligible resolved items. Allow equal follow-up time.

### How do you prepare a story from a large verified ticket set?

**Syllabus**  36.36  Automation opportunities · 36.37  Preparing interview examples from verified tickets

Use only authorized internal reporting. Distinguish items assigned, touched, investigated, coordinated and personally resolved. Deduplicate subtasks, clones and repeat contacts before making a count claim. Select examples covering incident recovery, implementation, automation, cross-team work and a mistake. Retain private pointers to evidence, never ticket exports in public notes.

Automate low-risk categorization or overdue reminders first. Test false matches, record the prior state, avoid notification loops and keep manual overrides. For each story identify the symptom, personal action, decision authority, validation, measurable result and limit of attribution.

**Interview follow-up**  What if asked for your exact volume and you cannot verify it?

State the scope you can support and omit the number. Offer a concrete, anonymized example and explain how you would reconstruct the count.

### Quick revision

Use ticket evidence to explain decisions and outcomes without overstating personal ownership.

### Solved practice

**A sample has 480 rows including 35 subtasks and 25 distinct duplicate records. You were assignee on 300 rows. How many cases did you resolve?**

Hint — Assume the excluded row sets do not overlap.

**Solution**  420 candidate primary records remain. Neither this total nor snapshots of assignment prove personal resolution. Check activity history, case relationships and the defined contribution before claiming a result.

### Further reading

- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Atlassian — Service management SLAs](https://support.atlassian.com/jira-service-management-cloud/docs/what-are-slas/)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
