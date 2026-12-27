# TradePrep  /  DevOps and CI/CD

Subject 29  •  8 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [29.01–04  DevOps and the two meanings of CD](#ch-29-01)

- [29.05–10  Building once and promoting by identity](#ch-29-05)

- [29.11–14  Jenkins, GitHub Actions and secret boundaries](#ch-29-11)

- [29.15–18  Infrastructure as code and configuration convergence](#ch-29-15)

- [29.19–25  Deployment patterns and observable rollback](#ch-29-19)

- [29.26–30  Troubleshooting pipelines and scheduled dependencies](#ch-29-26)

- [29.31–36  Airflow task instances, intervals and backfills](#ch-29-31)

- [29.37  Lab · Simulate a trading release gate](#ch-29-37)

---

<a id="ch-29-01"></a>

## 29.01–04  DevOps and the two meanings of CD

DevOps joins engineering and operations around the outcome of running a service. A pipeline is one mechanism for making that responsibility repeatable.

### What does continuous integration change?

**Syllabus**  29.01  DevOps principles · 29.02  Continuous Integration

Integrate small changes frequently into a shared line. Trigger a clean build and fast, meaningful tests on each proposed integration. Keep the shared build healthy and make failures visible to the author. Version application code, deployment definitions and operational tests together where practical.

Shared ownership includes runbooks, alert quality, production feedback and incident learning. A separate automation team cannot compensate for a service with no recovery contract. Track change lead time and failed rollouts alongside reliability and operational burden.

**DevOps principles**  Shared ownership means the people changing a service also design how to detect and recover its failures. For an order adapter, pair automated protocol checks with a release metric for rejected messages and a documented backout. Use incident findings to improve the same tests that guard future delivery.

**Interview follow-up**  Why can a successful nightly build still leave integration risk?

Several divergent changes may accumulate before feedback. Test the actual merge candidate and keep integration batches small.

### How do continuous delivery and continuous deployment differ?

**Syllabus**  29.03  Continuous Delivery · 29.04  Continuous Deployment

Continuous delivery maintains a production-ready candidate that can be released on demand, potentially after business approval. Continuous deployment automatically promotes qualifying changes to production. Both require repeatable tests, traceable artifacts and evidence of safe rollback or repair.

A trading gateway may automatically build, test and deploy to certification while a human checks market windows and live exposure before production. A low-risk internal view might automatically progress through monitored stages. A feature flag can separate deployment time from customer availability.

**Interview follow-up**  Does a manual approval make a pipeline safer?

Only when the reviewer has evidence, authority and a real decision. A routine click without context adds delay and little protection.

### Quick revision

Integrate early, keep a releasable artifact and choose production promotion controls by risk.

### Solved practice

**Every merge automatically reaches staging and a release manager approves live promotion. Which CD applies?**

Hint — Identify the last automatic step.

**Solution**  This is continuous delivery if the candidate stays ready to release. Continuous deployment would automate the qualifying production promotion as well.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)

---

<a id="ch-29-05"></a>

## 29.05–10  Building once and promoting by identity

A pipeline should tell an operator which source was tested, which artifact reached an environment and which evidence authorized the transition.

### How do you wire source control to meaningful tests?

**Syllabus**  29.05  Build pipelines · 29.06  Source control integration · 29.07  Automated testing

Trigger work from explicit events such as a pull request, merge or protected release tag. Record the exact commit and target. Run inexpensive checks first, then unit, integration, contract and migration tests. Exercise retries, duplicate messages and degraded dependencies. Test the actual integrated candidate when merge order matters.

Isolate untrusted changes from deployment credentials. Keep logs and reports for failed as well as successful runs. A flaky test needs an owner, diagnostic evidence and a repair deadline. Unlimited reruns conceal intermittent defects.

**Automated testing**  Fail fast on syntax and unit tests, then validate interfaces, database migrations and a bounded end-to-end replay. Attach test evidence to the exact artifact identity. Promote the tested package rather than rebuilding per environment. A flaky retry should preserve the first failure and receive an investigation owner.

**Interview follow-up**  Why test against a clean checkout?

Local generated files, cached dependencies and developer-specific settings can hide missing build inputs.

### What separates an artifact repository from a build cache?

**Syllabus**  29.08  Build artifacts · 29.09  Artifact repositories · 29.10  Pipeline stages

An artifact is a consumable output such as an image, package or archive. Store immutable versions, content digest, provenance and retention policy in a controlled repository. A cache accelerates work and should be replaceable. Never treat a mutable cache key as release identity.

**Promotion**  Reviewed commit → Build and fast tests → Publish identified candidate → Integration and policy gates → Staged rollout → Business validation

Run independent checks in parallel, then require all mandatory results before promotion. Separate publishing an unapproved candidate from approving its use. Retain a known compatible prior artifact and record the environment-specific configuration separately.

**Interview follow-up**  What can go wrong with a latest tag?

Two nodes can resolve it at different times and run different content. Pin the reviewed digest and verify the runtime image identity.

### Quick revision

Bind evidence to an immutable candidate and promote that candidate through explicit gates.

### Solved practice

**Staging tests artifact X. Production rebuilds the commit and gets Y. Can X’s results certify Y?**

Hint — Compare content identity and inputs.

**Solution**  No. Investigate toolchain, dependency and generation differences. Promote X if approved or repeat validation on Y and retain its provenance.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub — Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

---

<a id="ch-29-11"></a>

## 29.11–14  Jenkins, GitHub Actions and secret boundaries

A pipeline executes code with access to infrastructure. Treat workflow changes, build agents and credentials as part of the service’s security boundary.

### How would you express the same validation in both systems?

**Syllabus**  29.11  Jenkins · 29.12  GitHub Actions

Jenkins typically coordinates jobs on a controller and executes on agents. A Jenkinsfile declares stages and steps. GitHub Actions uses event-triggered workflows containing jobs on runners. Steps within a job share its environment. Separate jobs need declared dependencies and explicit output or artifact transfer.

~~~groovy
pipeline {
  agent { label 'training-python' }
  stages {
    stage('Check release rules') {
      steps { sh 'python3 rollout.py' }
    }
  }
}
~~~

~~~yaml
name: Release rule tests
on: [pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - run: python3 rollout.py
~~~

Both illustrative snippets assume the lab file is in the checkout root and Python is available. For production verify and pin approved action revisions, restrict runner access and review workflow changes. Neither snippet deploys.

**Trust boundaries in a pipeline**  Separate untrusted change validation from deployment. A proposed change can run isolated tests without access to production credentials. Restrict promotion to reviewed revisions and short-lived environment-specific permissions. Record the artifact, approver, initiating identity and effective environment in the deployment history.

**Interview follow-up**  What if a later job cannot see the built file?

Check runner boundaries and working directory. Publish and retrieve the intended artifact explicitly and verify its digest.

### How do environment variables differ from secret storage?

**Syllabus**  29.13  Environment variables · 29.14  Secrets management

Environment variables supply runtime inputs such as route or region and have scope and precedence. A credential injected through an environment variable can leak through process diagnostics, inherited children or logs. Use short-lived scoped identity where available, a managed secret store, protected environments and narrowly targeted injection.

Avoid echoing values, dumping environments, embedding tokens in images or passing secrets through untrusted pull requests. Redaction may fail after transformation. Rotate exposed material and review access history.

**Interview follow-up**  How do you diagnose a missing credential safely?

Check presence, reference name, authorized environment, identity, expiry and secret version metadata. Use a minimal approved access check without printing the credential.

### Quick revision

Separate runner trust, code review, artifact transfer and the authority to retrieve secrets.

### Solved practice

**An external pull request passes unit tests but has no production token. Is that a defect?**

Hint — Check what the validation job actually needs.

**Solution**  Usually this is correct isolation. Use synthetic fixtures and run privileged deployment only from a trusted, reviewed context with explicit authorization.

### Further reading

- [Jenkins — Pipeline concepts](https://www.jenkins.io/doc/book/pipeline/)
- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub — Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

---

<a id="ch-29-15"></a>

## 29.15–18  Infrastructure as code and configuration convergence

Make the intended environment reviewable. Compare what should exist with what the provider and hosts actually report.

### What does Terraform state do?

**Syllabus**  29.15  Infrastructure as Code · 29.16  Terraform fundamentals

Infrastructure as Code represents resources and relationships in versioned definitions. Terraform providers communicate with APIs. State binds resource addresses to managed real objects. Planning compares configuration, state and refreshed observations to propose creates, updates, replacements and removals.

**Controlled change**  Validate configuration → Initialize providers → Review plan → Approve specific changes → Apply through authorized runner → Verify actual service

Store sensitive state and saved plans under access controls. Use supported locking and isolate environments. Review replacements, data retention and dependency order. A manual repair can produce drift. Reconcile the intended configuration and actual object through review before the next apply.

**Desired versus observed state**  Two identical applications of an unchanged configuration should converge without a second service restart. Test the second run and inspect unexpected differences for timestamps, generated identifiers or manual drift. Review replacements of persistent resources separately from in-place metadata changes.

**Interview follow-up**  Why not edit state to make the plan look clean?

Removing a binding can leave real infrastructure unmanaged or lead to unintended creation. Determine the desired ownership and use supported, reviewed migration procedures.

### When is Ansible a better fit for a task?

**Syllabus**  29.17  Configuration management · 29.18  Ansible fundamentals

Configuration management applies operating-system packages, templates and service settings consistently. Ansible targets an inventory using plays, tasks and modules. A handler can respond to a changed file by reloading a service at an appropriate point. Prefer modules expressing desired state over shell commands that always report a change.

~~~yaml
- name: Verify a sandbox directory
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Ensure a private practice directory
      ansible.builtin.file:
        path: "{{ playbook_dir }}/demo-state"
        state: directory
        mode: "0700"
~~~

Terraform can provision a compute resource while Ansible configures its guest. Define one owner per setting. Check mode predicts supported tasks but cannot prove every external side effect.

**Interview follow-up**  How do you test idempotence?

Run against an isolated target twice. The second run should make no unnecessary changes or restarts. Deliberately introduce drift and verify convergence.

### Quick revision

Review resource identity, state security and repeatability. Avoid two tools competing over one setting.

### Solved practice

**A plan replaces a database after a resource rename. What is your response?**

Hint — Determine whether the physical resource should change.

**Solution**  Pause the change. Compare old and new addresses, confirm the actual object and plan a reviewed move of the binding if appropriate. Verify preservation, restore capability and a revised plan.

### Further reading

- [HashiCorp — Terraform workflow](https://developer.hashicorp.com/terraform/intro/core-workflow)
- [Ansible — Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)

---

<a id="ch-29-19"></a>

## 29.19–25  Deployment patterns and observable rollback

Automated deployment needs explicit preconditions and a stopping policy. The release strategy determines who is exposed while evidence accumulates.

### When do blue-green, canary and rolling deployments fit?

**Syllabus**  29.19  Automated deployment · 29.20  Blue-green deployment · 29.21  Canary deployment · 29.22  Rolling deployment

| Strategy | Mechanism | Cost or failure mode |
|---|---|---|
| Blue-green | Prepare a parallel environment and switch traffic | Duplicate capacity, stale state and persistent connections on the old side |
| Canary | Expose a representative subset and compare to control | Small or biased samples and cross-cohort contamination |
| Rolling | Replace instances incrementally while keeping capacity | Mixed protocol versions, temporary surge and reduced headroom |

Verify image identity, config, schema, access, capacity and health before admission. A blue-green cutover of a session owner needs explicit fencing. A stateless API can usually support concurrent versions more easily. A rollout percentage describes routing or replica selection, not guaranteed business exposure.

**Interview follow-up**  Can a rolling release also be a canary?

Yes if initial exposure is deliberately bounded, compared with a control and gated on evidence before further replacement.

### How do flags, monitoring and rollback interact?

**Syllabus**  29.23  Feature flags · 29.24  Rollback strategies · 29.25  Deployment monitoring

Use a flag to control behaviour by a stable cohort. Verify defaults, cache propagation, both branches and removal time. A flag cannot undo already-written data. Track eligible volume, failure rate, latency, unresolved orders, resource use and dependency health by actual version and exposure.

Stop expansion on predefined harm, stale evidence or a failed invariant. Restore a compatible configuration, route or artifact, then verify business state. If rollback cannot read new data, use the tested compatibility path or an authorized forward fix.

**Interview follow-up**  What should happen if the metric collector is down?

Hold automatic promotion. Use independent evidence and an approved decision path. Missing evidence is not a pass.

### Quick revision

Choose an exposure unit, validate comparability, and specify how to stop safely before starting.

### Solved practice

**A 5% replica canary owns one broker carrying 40% of orders. How much exposure do you report?**

Hint — Measure actual routed business volume.

**Solution**  Report 40% of orders and check exposure by value, client and cancellation risk. Reduce traffic or redesign the canary cohort before relying on a 5% label.

**With independent 1% failure probability, how likely is a clean 100-request canary?**

Hint — Compute the probability all requests succeed.

**Solution**  0.99 to the power 100 is approximately 36.6%. A green sample leaves material uncertainty. Add deterministic edge cases, a longer representative window and risk-sensitive stop criteria.

### Five-stage interview · A canary deployment on a stateful gateway

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. Why is sending 5% of packets to a canary unsafe for a trading session?

A session has a single ordered stream, durable counters and a designated writer. Splitting arbitrary packets across processes can corrupt protocol state. Define a whole isolated session or authorized account cohort as the unit of rollout.

#### 2. How would you select the pilot?

Choose eligible low-exposure flow with representative order types and a tested cancel path. Record the promoted artifact and configuration versions. Compare with a similar control cohort over the same market interval. Never duplicate real submissions into a shadow destination.

#### 3. The pilot has zero errors in ten requests. Is the release proven?

Even a system with a true independent 5% failure probability passes ten requests about 0.95 to the tenth power, roughly 60% of the time. Predefine minimum evidence, duration and business checks. Rare critical failures still require deterministic tests and immediate stop rules.

#### 4. Acknowledgment time doubles after cutover. How do you back out?

Restrict new flow, preserve cancellation handling, record outstanding IDs and fence the new writer. Transfer the verified sequence and order boundary to the compatible owner. Restore traffic only after reconciling uncertain messages and proving session continuity.

#### 5. When would blue-green be preferable?

Parallel environments reduce binary switch time and make preflight checks easier. They cost extra capacity and still share state migration risk. Choose based on isolation, recovery time, data compatibility and the ability to demonstrate exclusive writer ownership.

### Further reading

- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

<a id="ch-29-26"></a>

## 29.26–30  Troubleshooting pipelines and scheduled dependencies

Find the first missing or failed transition. A downstream task marked skipped can be behaving exactly as configured.

### What do you inspect when a job did not run?

**Syllabus**  29.26  Pipeline troubleshooting · 29.27  Scheduled jobs · 29.28  Batch dependencies

First distinguish missing trigger, queued work, startup failure, failed task and downstream block. Check event filters, schedule timezone, branch, concurrency policy, available runners, permissions, quota and prerequisites. Compare the first failed stage with a known good run using the same inputs. Keep logs and exit codes before retrying.

A batch dependency needs more than a successful predecessor exit. Validate business date, manifest, row counts, accepted exceptions and a durable readiness marker. Calendar holidays and daylight-saving transitions may change expected inputs. Prevent overlapping runs from publishing the same partition.

**Interview follow-up**  What if the job succeeded in one second instead of ten minutes?

Check for skipped branches, empty inputs, stale success markers and incorrect partitions. Verify output control totals before celebrating faster runtime.

### What does Airflow coordinate?

**Syllabus**  29.29  Apache Airflow · 29.30  DAGs

Apache Airflow represents a workflow as a directed acyclic graph (DAG) of tasks and dependencies. A scheduler determines eligible task instances using run metadata and dependencies. The configured executor arranges execution. A metadata store tracks run and task state. Keep bulk trading data in controlled external storage.

**Daily reconciliation DAG**  Check manifest → Ingest and normalize → Match trades → Validate totals → Publish approved result

Independent branches such as internal and broker ingestion can run in parallel and converge at matching. Acyclic structure makes prerequisites explicit. Retries belong to task execution, not a dependency cycle.

**Interview follow-up**  Why might a task be waiting with no worker log?

It may lack an upstream success, available pool slot or eligible run. Check scheduler and task state before debugging the worker.

### Quick revision

Locate the first broken transition and verify both orchestration state and data readiness.

### Solved practice

**Broker ingest succeeded for Monday and internal ingest for Tuesday. Both tasks show green. Can matching start?**

Hint — Check the data interval used by both.

**Solution**  No. Validate matching business dates and versions, recover the missing partition and require explicit manifest checks at the join.

### Further reading

- [Apache Airflow — Core concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html)
- [Apache Airflow — DAG runs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)

---

<a id="ch-29-31"></a>

## 29.31–36  Airflow task instances, intervals and backfills

A task describes work. A task instance ties that work to a specific run and execution state. Recovery must target the intended business interval.

### How do operators and scheduling relate?

**Syllabus**  29.31  Tasks · 29.32  Operators · 29.33  Scheduling

An operator defines a kind of work such as calling a Python function. Instantiating it within a DAG creates a task. A sensor waits for a condition such as a completed file. Long waits can use rescheduling or deferral where supported to avoid occupying scarce workers.

For an interval-based daily timetable a scheduled run commonly becomes eligible after its data interval ends. The logical date identifies the interval under the timetable and can differ from wall-clock start. Use explicit interval boundaries and a trading calendar. Other schedules, including asset triggers, need their own event semantics.

**Interview follow-up**  Why avoid deriving the partition from today’s date?

A delayed retry or historical run would read the wrong data. Pass the intended interval and input version explicitly.

### How do you recover a failed period without creating duplicate outputs?

**Syllabus**  29.34  Retries · 29.35  Backfills · 29.36  Failed job investigation

Check run identity, upstream readiness, task logs, retry history, worker resources and whether any side effect already committed. Retry transient errors with a bounded delay. Quarantine invalid input. For a backfill choose exact intervals, reprocessing policy, concurrency and downstream publication controls. Catchup concerns scheduler-created missed intervals. Backfill deliberately requests historical processing.

Stage outputs by partition and version, compare with previous reports and authorize replacement explicitly. Review downstream consumers and suppress duplicate notifications by an idempotent publication key. Check final validation tasks and trigger rules, since a permissive leaf can obscure upstream trouble.

For a concrete rehearsal, label three partitions D1, D2 and D3. D1 is certified, D2 failed matching and D3 has not run. A failed-only backfill policy would not necessarily create the missing D3 run. Inspect the proposed run list before execution. Protect D1, process D2 with corrected inputs and explicitly schedule or include D3 as needed. Run one at a time if the match database is shared with live settlement.

**Interview follow-up**  Why cap concurrent backfill runs?

Historical queries can exhaust the same storage, worker pool or broker budget needed for current settlement. Reserve current-day capacity.

### Quick revision

Diagnose the correct task instance, verify committed effects and replay only the intended intervals.

### Solved practice

**Friday’s matching failed after publishing, and Monday’s job is due. What would you rerun?**

Hint — First inspect the publication ledger.

**Solution**  Confirm Friday’s output digest, row totals and consumer receipt. If publication succeeded, recover the missing status without reissuing it. Otherwise replay the exact partition with controls while reserving Monday’s capacity.

### Further reading

- [Apache Airflow — Core concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html)
- [Apache Airflow — DAG runs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html)
- [Apache Airflow — Backfill](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html)

---

<a id="ch-29-37"></a>

## 29.37  Lab · Simulate a trading release gate

Continue the release case from Subject 28. This offline exercise makes no deployments. It checks whether the next bounded stage is eligible for consideration.

### How should a deployment gate respond to bad or missing evidence?

**Syllabus**  29.37  Trading application release pipeline simulation

The fictional policy requires approval and compatibility, zero unresolved orders, fresh matched cohorts and at least 500 submissions per group. Stable late rate must be at most 1%. The candidate must stay at or below 1% and no more than 0.3 percentage points above stable. These thresholds illustrate policy, not statistical proof.

**Practice file**  rollout.py

~~~python
"""Offline go/no-go exercise. No deployment, API calls or credentials."""
from dataclasses import dataclass

@dataclass(frozen=True)
class Sample:
    sent: int
    late: int
    unknown: int = 0
    matched: bool = True
    fresh: bool = True

def gate(control, candidate, compatible=True, approved=True):
    for row in (control, candidate):
        if not 0 <= row.late <= row.sent or not 0 <= row.unknown <= row.sent:
            raise ValueError("invalid count")
    if not compatible or not approved:
        return "BLOCK: prerequisite missing"
    if any(row.unknown for row in (control, candidate)):
        return "HOLD: reconcile outstanding orders"
    if not all(row.fresh and row.matched for row in (control, candidate)):
        return "HOLD: incomplete comparison"
    if min(control.sent, candidate.sent) < 500:
        return "HOLD: collect more evidence"
    base = control.late / control.sent
    rate = candidate.late / candidate.sent
    if base > .01:
        return "HOLD: baseline degraded"
    if rate > .01 or rate > base + .003:
        return "STOP: investigate candidate"
    return "PASS: next bounded stage only"

base = Sample(2400, 12)
cases = [
    (Sample(40, 0), "HOLD"),
    (Sample(600, 48), "STOP"),
    (Sample(600, 3, unknown=1), "HOLD"),
    (Sample(600, 3, fresh=False), "HOLD"),
    (Sample(600, 3), "PASS"),
]
for sample, expected in cases:
    decision = gate(base, sample)
    print(sample, decision)
    assert decision.startswith(expected)
assert gate(base, base, compatible=False).startswith("BLOCK")
assert gate(base, base, approved=False).startswith("BLOCK")
assert gate(Sample(600, 20), base).startswith("HOLD")
assert gate(base, Sample(1000, 9)).startswith("STOP")
~~~

Read the decisions in order. A tiny sample is held. The 8% candidate stops. Unknown orders and stale evidence each hold promotion. A comparable 0.5% candidate passes only the current gate. A real pipeline must also evaluate sustained windows, correlated failures, tail latency, rollback availability, clock quality and business sign-off.

**A failure-injection matrix**  Start with a passing candidate. Independently alter the artifact identity, remove approval, fail a smoke test and breach a business threshold. Each change should block its intended gate and report the cause. Retest multiple simultaneous failures. A successful rerun must still identify the exact approved artifact.

**Interview follow-up**  Why check the control itself?

Both versions can fail together during a dependency outage. A small relative difference cannot justify increasing exposure when the baseline is already unsafe.

### Quick revision

Evaluate prerequisites, invariant breaches, evidence quality and relative and absolute performance before expanding.

### Solved practice

**Stable has 12 late in 2,400. Candidate has 9 in 1,000. Decide.**

Hint — Compare both thresholds.

**Solution**  Stable is 0.5%. Candidate is 0.9%, below 1% but 0.4 percentage points worse. The difference exceeds 0.3 points. Stop and investigate.

**Candidate has no late responses in 40 orders. What do you do?**

Hint — A zero numerator says little without coverage.

**Solution**  Hold for more observations and representative market conditions. An independent serious safety breach would warrant immediate containment even before the volume threshold.

### Further reading

- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

### Mock interview • The opening release

After controlled recovery the pipeline team tests a proposed repair. The control has 12 late replies in 2,400. The candidate has 0 late in 40. Policy requires 500 observations per cohort, fresh matched traffic and no unresolved orders.

#### Scenario • What result should the next promotion gate return?

Hold for more evidence. Forty observations cannot satisfy the specified minimum. Verify that the cohort includes replay, reconnect, partial fills and peak concurrency. Bind the result to the immutable artifact, keep approval separate and block automatic promotion if the metrics stream goes stale. A severe invariant violation can stop the trial before the minimum sample.

**Follow-up**  Later the candidate has 9 late out of 1,000. Policy allows at most 1% and at most 0.3 percentage points above control. What now?

Stop expansion. The candidate is at 0.9% versus 0.5%. The 0.4 percentage point increase exceeds the relative-to-control allowance even though the absolute ceiling is met.
