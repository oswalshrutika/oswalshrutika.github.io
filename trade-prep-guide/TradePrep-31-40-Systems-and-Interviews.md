# TradePrep  /  Systems, client implementation and interviews

Subjects 31–40  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

For a blind attempt, open Practice → Case library in the reader. The website offers a full 12-question interview, scored by you. Use Syllabus → Practice files for the five new downloads.

## Contents

### 31  Cloud Computing

- [31.01–05  Choosing what to run and what to delegate](#ch-31-01)

- [31.06–10  Regions, zones and virtual machines](#ch-31-06)

- [31.11–16  Objects, blocks and managed databases](#ch-31-11)

- [31.17–23  Walking a packet through a VPC](#ch-31-17)

- [31.24–29  Scaling traffic, delegating access and finding evidence](#ch-31-24)

- [31.30–33  Queues, functions and managed Kubernetes](#ch-31-30)

- [31.34–38  Designing recoverable capacity and its cost](#ch-31-34)

- [31.39–41  Cloud connectivity and the trading path](#ch-31-39)

### 32  High Availability and Disaster Recovery

- [32.01–06  Measuring availability and finding shared failure points](#ch-32-01)

- [32.07–11  Active sites and standby temperature](#ch-32-07)

- [32.12–16  Failure detection, traffic transfer and failback](#ch-32-12)

- [32.17–20  Leader election, quorum and fencing](#ch-32-17)

- [32.21–26  Replication lag and recovery objectives](#ch-32-21)

- [32.27–33  Backups, continuity planning and drills](#ch-32-27)

- [32.34–37  Restoring an order journal and a FIX session](#ch-32-34)

- [32.38–42  Simulation · Recover a trading day across sites](#ch-32-38)

### 33  Security and Authentication

- [33.01–08  Identity, permissions and accountable access](#ch-33-01)

- [33.09–14  Passwords, MFA and enterprise sign-on](#ch-33-09)

- [33.15–20  Federation, delegated APIs and session lifetime](#ch-33-15)

- [33.21–25  Choosing confidentiality, integrity and authenticity controls](#ch-33-21)

- [33.26–31  Certificates, TLS and mutual authentication](#ch-33-26)

- [33.32–35  Secrets, secure defaults and evidence handling](#ch-33-32)

- [33.36–38  Secure database access and scoped queries](#ch-33-36)

- [33.39–43  Patching, production access and safe file delivery](#ch-33-39)

- [33.44–46  Security escalation on a trading desk](#ch-33-44)

### 34  Data Structures and Coding Fundamentals

- [34.01–05  Reasoning about algorithms and complexity](#ch-34-01)

- [34.06–11  Choosing sequential storage](#ch-34-06)

- [34.12–19  Indexing identities, prices and dependencies](#ch-34-12)

- [34.20–24  Search boundaries and elementary sorts](#ch-34-20)

- [34.25–29  Efficient sorting, stability and recursion](#ch-34-25)

- [34.30–33  Two pointers, rolling windows and prefix queries](#ch-34-30)

- [34.34–37  Traversals, greedy choices and dynamic programming](#ch-34-34)

- [34.38–40  Presenting a correct solution under pressure](#ch-34-38)

- [34.lab  Ten trading coding problems with executable solutions](#ch-34-lab)

### 35  Client Implementation and Onboarding

- [35.01–05  Discovering how the client actually trades](#ch-35-01)

- [35.06–10  Managing scope and the critical path](#ch-35-06)

- [35.11–18  Building a configuration that fails safely](#ch-35-11)

- [35.19–24  Integrating counterparties, data and migrations](#ch-35-19)

- [35.25–31  Planning tests the client can sign off](#ch-35-25)

- [35.32–37  Training, readiness, cutover and backout](#ch-35-32)

- [35.38–41  Opening day, hypercare and operational handover](#ch-35-38)

- [35.42–45  Simulation · A second broker requests a last-minute change](#ch-35-42)

### 36  Jira, Salesforce and Support Tools

- [36.01–08  Choosing the right support record](#ch-36-01)

- [36.09–15  Priorities, ownership and workflow transitions](#ch-36-09)

- [36.16–19  Writing evidence a second engineer can reproduce](#ch-36-16)

- [36.20–23  JQL, saved filters and SLA evidence](#ch-36-20)

- [36.24–26  Backlog, sprint and release evidence](#ch-36-24)

- [36.27–32  Connecting Salesforce, engineering and service management](#ch-36-27)

- [36.33–37  Turning a ticket history into defensible examples](#ch-36-33)

### 37  Resume and Project Preparation

- [37.01–04  A résumé walkthrough that invites useful follow-ups](#ch-37-01)

- [37.05–10  Explaining daily work through a trading workflow](#ch-37-05)

- [37.11–16  Selecting achievements and difficult incidents](#ch-37-11)

- [37.17–20  Presenting a project architecture and its trade-offs](#ch-37-17)

- [37.21–23  Verifying every résumé number and technology](#ch-37-21)

- [37.24–30  Tailoring an application without overstating experience](#ch-37-24)

- [37.lab  Seven professional introductions to rehearse](#ch-37-lab)

### 38  Behavioral and Managerial Interviews

- [38.01–04  STAR answers that survive a challenge](#ch-38-01)

- [38.05–10  Leadership, competing priorities and production pressure](#ch-38-05)

- [38.11–16  Difficult conversations without false assurances](#ch-38-11)

- [38.17–21  Missed deadlines, mistakes and feedback](#ch-38-17)

- [38.22–27  Mentoring, independence and global coordination](#ch-38-22)

- [38.28–33  Improvement, ethical judgment and business impact](#ch-38-28)

- [38.34–38  Career direction, compensation and questions for the panel](#ch-38-34)

### 39  Production Troubleshooting Scenarios

- [39.01  FIX Scenarios](#ch-39-01)

  - [39.01.01  FIX session down](#case-39-01-01)
  - [39.01.02  TCP connected but FIX logon failing](#case-39-01-02)
  - [39.01.03  Missing heartbeat](#case-39-01-03)
  - [39.01.04  Incorrect CompID](#case-39-01-04)
  - [39.01.05  Sequence number too high](#case-39-01-05)
  - [39.01.06  Sequence number too low](#case-39-01-06)
  - [39.01.07  Repeated resend requests](#case-39-01-07)
  - [39.01.08  Incorrect gap fill](#case-39-01-08)
  - [39.01.09  Duplicate execution](#case-39-01-09)
  - [39.01.10  Missing execution](#case-39-01-10)
  - [39.01.11  Incorrect checksum](#case-39-01-11)
  - [39.01.12  Incorrect BodyLength](#case-39-01-12)
  - [39.01.13  Invalid FIX tag](#case-39-01-13)
  - [39.01.14  Invalid repeating group](#case-39-01-14)
  - [39.01.15  Order rejected by counterparty](#case-39-01-15)
  - [39.01.16  Session disconnect during trading](#case-39-01-16)
  - [39.01.17  Unexpected sequence reset](#case-39-01-17)
  - [39.01.18  Session recovery after failover](#case-39-01-18)

- [39.02  Order and Trading Scenarios](#ch-39-02)

  - [39.02.01  Order not reaching broker](#case-39-02-01)
  - [39.02.02  Order accepted but missing from blotter](#case-39-02-02)
  - [39.02.03  Order stuck in Pending New](#case-39-02-03)
  - [39.02.04  Order stuck in Pending Cancel](#case-39-02-04)
  - [39.02.05  Order stuck in Pending Replace](#case-39-02-05)
  - [39.02.06  Partial fill missing](#case-39-02-06)
  - [39.02.07  Incorrect average price](#case-39-02-07)
  - [39.02.08  Duplicate order](#case-39-02-08)
  - [39.02.09  Overfilled order](#case-39-02-09)
  - [39.02.10  Parent and child mismatch](#case-39-02-10)
  - [39.02.11  Broker shows Filled while OMS shows New](#case-39-02-11)
  - [39.02.12  Incorrect order routing](#case-39-02-12)
  - [39.02.13  Incorrect account](#case-39-02-13)
  - [39.02.14  Incorrect broker selection](#case-39-02-14)
  - [39.02.15  Missing allocations](#case-39-02-15)
  - [39.02.16  Incorrect position](#case-39-02-16)
  - [39.02.17  Incorrect P&L](#case-39-02-17)
  - [39.02.18  Trade reconciliation break](#case-39-02-18)

- [39.03  Market Data Scenarios](#ch-39-03)

  - [39.03.01  Stale market data](#case-39-03-01)
  - [39.03.02  Missing instrument prices](#case-39-03-02)
  - [39.03.03  Market data delay](#case-39-03-03)
  - [39.03.04  Incorrect bid or ask](#case-39-03-04)
  - [39.03.05  Crossed market](#case-39-03-05)
  - [39.03.06  Sequence gap](#case-39-03-06)
  - [39.03.07  Packet loss](#case-39-03-07)
  - [39.03.08  Feed handler failure](#case-39-03-08)
  - [39.03.09  Missing subscription](#case-39-03-09)
  - [39.03.10  Incorrect symbol mapping](#case-39-03-10)
  - [39.03.11  Market data entitlement issue](#case-39-03-11)
  - [39.03.12  Incorrect corporate action adjustment](#case-39-03-12)

- [39.04  Linux Scenarios](#ch-39-04)

  - [39.04.01  High CPU](#case-39-04-01)
  - [39.04.02  High memory](#case-39-04-02)
  - [39.04.03  Memory leak](#case-39-04-03)
  - [39.04.04  Disk full](#case-39-04-04)
  - [39.04.05  Inode exhaustion](#case-39-04-05)
  - [39.04.06  High I/O wait](#case-39-04-06)
  - [39.04.07  File descriptor exhaustion](#case-39-04-07)
  - [39.04.08  Application not starting](#case-39-04-08)
  - [39.04.09  Application crash](#case-39-04-09)
  - [39.04.10  Application hang](#case-39-04-10)
  - [39.04.11  Zombie processes](#case-39-04-11)
  - [39.04.12  Permission denied](#case-39-04-12)
  - [39.04.13  Port already in use](#case-39-04-13)
  - [39.04.14  Missing shared library](#case-39-04-14)
  - [39.04.15  OOM killer](#case-39-04-15)
  - [39.04.16  Core dump generated](#case-39-04-16)

- [39.05  Database Scenarios](#ch-39-05)

  - [39.05.01  Slow queries](#case-39-05-01)
  - [39.05.02  Deadlocks](#case-39-05-02)
  - [39.05.03  Lock wait timeout](#case-39-05-03)
  - [39.05.04  Connection exhaustion](#case-39-05-04)
  - [39.05.05  Database unavailable](#case-39-05-05)
  - [39.05.06  Replication lag](#case-39-05-06)
  - [39.05.07  Missing records](#case-39-05-07)
  - [39.05.08  Duplicate records](#case-39-05-08)
  - [39.05.09  Incorrect joins](#case-39-05-09)
  - [39.05.10  Index performance degradation](#case-39-05-10)
  - [39.05.11  Database disk full](#case-39-05-11)
  - [39.05.12  Data inconsistency](#case-39-05-12)
  - [39.05.13  MongoDB primary unavailable](#case-39-05-13)

- [39.06  Networking Scenarios](#ch-39-06)

  - [39.06.01  Connection refused](#case-39-06-01)
  - [39.06.02  Connection timeout](#case-39-06-02)
  - [39.06.03  Connection reset](#case-39-06-03)
  - [39.06.04  Broken pipe](#case-39-06-04)
  - [39.06.05  DNS resolution failure](#case-39-06-05)
  - [39.06.06  Firewall configuration issue](#case-39-06-06)
  - [39.06.07  VPN failure](#case-39-06-07)
  - [39.06.08  TLS certificate expiry](#case-39-06-08)
  - [39.06.09  Certificate chain error](#case-39-06-09)
  - [39.06.10  High latency](#case-39-06-10)
  - [39.06.11  Packet loss](#case-39-06-11)
  - [39.06.12  Intermittent connectivity](#case-39-06-12)
  - [39.06.13  Load balancer issue](#case-39-06-13)

- [39.07  API Scenarios](#ch-39-07)

  - [39.07.01  HTTP 400](#case-39-07-01)
  - [39.07.02  HTTP 401](#case-39-07-02)
  - [39.07.03  HTTP 403](#case-39-07-03)
  - [39.07.04  HTTP 404](#case-39-07-04)
  - [39.07.05  HTTP 409](#case-39-07-05)
  - [39.07.06  HTTP 429](#case-39-07-06)
  - [39.07.07  HTTP 500](#case-39-07-07)
  - [39.07.08  HTTP 502](#case-39-07-08)
  - [39.07.09  HTTP 503](#case-39-07-09)
  - [39.07.10  HTTP 504](#case-39-07-10)
  - [39.07.11  Request timeout](#case-39-07-11)
  - [39.07.12  Duplicate request](#case-39-07-12)
  - [39.07.13  Missing webhook](#case-39-07-13)
  - [39.07.14  WebSocket disconnect](#case-39-07-14)
  - [39.07.15  Authentication token expiry](#case-39-07-15)
  - [39.07.16  Incorrect request payload](#case-39-07-16)

- [39.08  Deployment Scenarios](#ch-39-08)

  - [39.08.01  Application fails after release](#case-39-08-01)
  - [39.08.02  Incorrect configuration deployed](#case-39-08-02)
  - [39.08.03  Database migration failure](#case-39-08-03)
  - [39.08.04  Missing dependency](#case-39-08-04)
  - [39.08.05  Backward compatibility issue](#case-39-08-05)
  - [39.08.06  Performance degradation after release](#case-39-08-06)
  - [39.08.07  Rollback failure](#case-39-08-07)
  - [39.08.08  Environment-specific issue](#case-39-08-08)
  - [39.08.09  UAT passed but production failed](#case-39-08-09)
  - [39.08.10  Trading session affected after deployment](#case-39-08-10)

- [39.09  Multi-Asset Scenarios](#ch-39-09)

  - [39.09.01  Incorrect futures multiplier](#case-39-09-01)
  - [39.09.02  Incorrect margin calculation](#case-39-09-02)
  - [39.09.03  Futures rollover issue](#case-39-09-03)
  - [39.09.04  Expired contract trading](#case-39-09-04)
  - [39.09.05  Incorrect option strike mapping](#case-39-09-05)
  - [39.09.06  Option expiry issue](#case-39-09-06)
  - [39.09.07  Incorrect bond accrued interest](#case-39-09-07)
  - [39.09.08  Clean and dirty price mismatch](#case-39-09-08)
  - [39.09.09  Incorrect FX value date](#case-39-09-09)
  - [39.09.10  Incorrect currency conversion](#case-39-09-10)
  - [39.09.11  Incorrect crypto funding payment](#case-39-09-11)
  - [39.09.12  Crypto liquidation dispute](#case-39-09-12)
  - [39.09.13  Delayed blockchain deposit](#case-39-09-13)
  - [39.09.14  ETF NAV discrepancy](#case-39-09-14)
  - [39.09.15  Incorrect stock borrowing fee](#case-39-09-15)

- [39.10  Major Incident Simulations](#ch-39-10)

  - [39.10.01  Complete trading platform outage](#case-39-10-01)
  - [39.10.02  Multiple clients unable to trade](#case-39-10-02)
  - [39.10.03  Exchange connectivity outage](#case-39-10-03)
  - [39.10.04  Market-wide volatility incident](#case-39-10-04)
  - [39.10.05  Market data provider outage](#case-39-10-05)
  - [39.10.06  Database primary failure](#case-39-10-06)
  - [39.10.07  Data center failover](#case-39-10-07)
  - [39.10.08  Unreconciled executions after recovery](#case-39-10-08)
  - [39.10.09  Production release failure before market open](#case-39-10-09)
  - [39.10.10  Critical incident involving multiple vendors](#case-39-10-10)

- [39.lab  How to investigate an unfamiliar incident](#ch-39-lab)

### 40  Mock Interviews and Revision

- [40.01–04  Round 1 · Markets, orders and economic exposure](#ch-40-01)

- [40.05–07  Round 2 · FIX and order ownership](#ch-40-05)

- [40.08–11  Round 3 · Linux and databases](#ch-40-08)

- [40.12–15  Round 4 · Coding, networking and APIs](#ch-40-12)

- [40.16–20  Round 5 · Operating and designing a trading service](#ch-40-16)

- [40.21–24  Round 6 · Résumé, behavioral, managerial and HR panels](#ch-40-21)

- [40.25–28  Live exercises · SQL, Python, logs and FIX](#ch-40-25)

- [40.29–31  Whiteboard and role-specific interview preparation](#ch-40-29)

- [40.32–35  Rapid revision, weak areas and a full interview](#ch-40-32)

- [Full interview • Twelve rounds](#full-interview)

# Subject 31  /  Cloud Computing

---

<a id="ch-31-01"></a>

## 31.01–05  Choosing what to run and what to delegate

Cloud computing supplies resources on demand from a shared pool with measured consumption. A trading team must still decide who owns availability, data and the ability to recover.

### When would you combine public and private infrastructure?

**Syllabus**  31.01  Cloud computing fundamentals · 31.02  Public, private and hybrid cloud

A public cloud offers provider-operated resources to many customers with logical isolation. A private cloud is dedicated to one organization and can be operated internally or by a provider. Hybrid designs integrate distinct environments, for example a colocated order path and cloud reporting. Renting a server without self-service, pooling or elasticity does not itself create a cloud.

For institutional trading, compare the latency distribution, venue proximity, support coverage, recovery obligations and permission to transfer data. A hybrid design can isolate analytics load but introduces link dependency, two identity systems and another reconciliation boundary.

**Interview follow-up**  What happens if the private link fails?

Keep mandatory trading controls local to the authorized path. Spool bounded reporting events durably, expose freshness and stop before storage exhaustion threatens order processing.

### How do IaaS, PaaS and SaaS shift responsibilities?

**Syllabus**  31.03  IaaS · 31.04  PaaS · 31.05  SaaS

| Model | What the team consumes | What the team still operates |
|---|---|---|
| Infrastructure as a service | Virtual machines, networks and disks | Guest OS, patches, process, data, recoverability |
| Platform as a service | Managed runtime or deployment platform | Application, dependencies, permissions and service objectives |
| Software as a service | Finished application such as a case manager | Users, configuration, integrations, retention and export |

Choose IaaS for a vendor binary requiring specific system libraries, a managed platform for a supported web API and SaaS for a standard support workflow. Check exit options and incident evidence before accepting reduced operational control.

**A decision you can defend.** A desk needs a configurable allocation service before a new market opens. With a vendor application, insist on evidence of export format, support hours, record retention and an orderly exit. A managed runtime gives the team control of allocation logic but leaves it responsible for duplicate messages and failed migrations. A virtual machine is justified when an approved adapter requires a particular OS or host library. Document the reason, its owner and a review date. Avoid accepting permanent patching duties just to meet a temporary installation shortcut.

**Interview follow-up**  Is every managed product interchangeable across providers?

No. Compare semantics, quotas, identity boundaries, failover and observability rather than mapping product names alone.

### Quick revision

Choose the operating boundary by required control and recovery responsibilities.

### Solved practice

**Design hosting for a proprietary gateway and a daily analytics portal.**

Hint — Separate latency-sensitive and elastic work.

**Solution**  Keep the gateway near the venue on a supported runtime with controlled upgrades. Export approved events over a recoverable interface into an elastic reporting platform. Test link loss, backlog and duplicate publication.

### Further reading

- [NIST — Cloud computing definition](https://csrc.nist.gov/pubs/sp/800/145/final)
- [AWS — Cloud services overview](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)
- [AWS — Shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)

---

<a id="ch-31-06"></a>

## 31.06–10  Regions, zones and virtual machines

A location choice determines correlated failures, network delay and what a replacement instance must recover.

### Why can two instances fail together?

**Syllabus**  31.06  Regions · 31.07  Availability zones · 31.08  Shared responsibility

An AWS Region is a geographic deployment area containing multiple Availability Zones. A zone is an isolated failure domain within that Region. Two instances in one zone still depend on that zone. Two zones can still share a single database, egress path, credential or faulty release.

Under shared responsibility the provider runs physical and managed infrastructure to its service boundary. For an EC2 workload the customer controls the guest OS, software, network exposure, identities, backups and data. With a managed database the provider takes on additional engine tasks while schema, grants and restore requirements remain customer decisions.

**Interview follow-up**  Does a second Region guarantee independence?

Check shared deployment pipelines, DNS, identities, quotas, data residency and the partner’s permitted source addresses. A bad global configuration can affect both.

### What happens when an EC2 instance is replaced?

**Syllabus**  31.09  Virtual machines · 31.10  EC2

A VM provides virtual CPU, memory, networking and devices. EC2 launches one from an image with an instance type, placement, network interfaces, volumes and an optional instance role. Bootstrap should converge on a specific build, load authorized configuration and pass readiness before accepting work.

Distinguish reboot, stop and termination. Instance-store contents are ephemeral across stop or termination. EBS survival at termination depends on volume settings. Do not make a hostname, local journal or public address the only recovery strategy. Compare Azure Virtual Machines or Google Compute Engine by equivalent resource, networking and storage behavior.

| Recovery test | Observation | What it proves |
|---|---|---|
| Reboot the original machine | Service returns on the same mounted disk | Startup works with existing state |
| Build a clean replacement | The service requests an unrecorded local file | The image and bootstrap instructions are incomplete |
| Remove access to the original zone in a drill | The replacement waits on the original volume | Compute can move, but the state recovery plan cannot |

The third test needs a permitted copy or replicated state accessible at the destination. Measure its recoverable point before promotion. Copying stale session files can turn a successful restart into a duplicate sender.

**Interview follow-up**  What if boot finishes but the gateway stays unready?

Inspect bootstrap results, image version, identity permissions, clock, mounted state and partner logon. Keep the replacement from competing with an old session owner.

### Quick revision

Spread compute across real failure domains and keep the state needed for replacement independently recoverable.

### Solved practice

**Two zones each serve 600 requests/s at peak capacity. Demand is 900/s. Is one-zone failure tolerable?**

Hint — Calculate surviving capacity.

**Solution**  Only 600/s survive. The deficit is 300/s. Pre-provision capacity or demonstrate timely scaling and safe admission control under an actual failure.

### Further reading

- [AWS — Cloud services overview](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)
- [AWS — Shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

<a id="ch-31-11"></a>

## 31.11–16  Objects, blocks and managed databases

Select storage by the operations and consistency required. A report, a filesystem journal and a transactional ledger need different contracts.

### When would you use S3 or EBS?

**Syllabus**  31.11  Object storage · 31.12  S3 · 31.13  Block storage · 31.14  EBS

S3 stores objects addressed by bucket and key, with metadata and optional versions. Use it for immutable daily extracts, archives and replay inputs. A successful object write does not make a multi-object dataset complete. Publish versioned parts and an independently validated manifest last.

EBS provides block volumes normally attached to compute in the same zone. The OS supplies the filesystem or database layout. Size throughput, IOPS and latency together. Dirty process buffers may be absent from a storage snapshot. Use coordinated application checkpoints where consistency matters.

| Access pattern | AWS example | Equivalent category elsewhere |
|---|---|---|
| Fetch whole immutable export | S3 | Azure Blob Storage or Google Cloud Storage |
| Random reads and writes to mounted disk | EBS | Azure Managed Disks or Google Persistent Disk |

**Follow a single execution.** A gateway appends an event to its journal on block storage. A database transaction records the economic effect and a pending export. An asynchronous worker creates an archival object under a stable reporting-date and batch identifier. A failed upload leaves the export pending. A timeout after upload requires checking the existing object’s identity and contents before another write. The original execution stays booked. This separates the latency of the order path from the completeness of the reporting path and gives each failure a specific recovery action.

**Interview follow-up**  Why can a snapshot restore still fail application validation?

Data and transaction logs may refer to different boundaries, the application may lack keys or the mounted filesystem may require recovery.

### What does RDS manage and what remains yours?

**Syllabus**  31.15  Managed databases · 31.16  RDS

A managed relational service provisions and operates database infrastructure with engine-dependent maintenance, backup and availability options. You still choose schema, indexes, access, pool sizing and recovery policy. Verify retention, point-in-time restore and engine compatibility in practice.

A traditional RDS Multi-AZ DB instance uses a standby for failover that does not serve read traffic. Multi-AZ DB clusters have readable standby instances. Read replicas have separate lag and promotion considerations. After failover clients must reconnect and resolve any transaction whose commit outcome is unknown.

**Interview follow-up**  Why not send immediate order-status reads to an asynchronous replica?

The replica can report absence after a successful commit. Read authority or require a version watermark when the result governs a retry.

### Quick revision

Choose a storage contract and prove recovery at the level of a complete business transaction.

### Solved practice

**An export contains 50 files but only 49 match the manifest. Can a consumer proceed?**

Hint — Treat the manifest as a publication contract.

**Solution**  Hold the version, identify the missing or mismatched part and revalidate counts, hashes and business totals. A complete previous version can remain available with its as-of date.

### Further reading

- [AWS — Object storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [AWS — Elastic Block Store](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [AWS — RDS Multi-AZ options](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

---

<a id="ch-31-17"></a>

## 31.17–23  Walking a packet through a VPC

Trace the forward and return paths from the actual service subnet. A route, an address and permission to pass traffic solve separate problems.

### How do VPCs, subnets and routes fit together?

**Syllabus**  31.17  VPC · 31.18  Subnets · 31.19  Route tables

A virtual private cloud (VPC) is a logically isolated network. Each AWS subnet occupies part of its address space in one zone. Allocate nonoverlapping ranges that leave room for peers, failover and container addresses. A subnet’s associated route table selects a destination by longest matching prefix, subject to routing rules.

~~~text
10.40.0.0/16   local
10.72.0.0/16   private connection
0.0.0.0/0      public NAT gateway
~~~

Traffic to 10.72.9.4 follows the private route. Check routes at the far side as well. A more specific incorrect route can break one partner while internet access works.

**Interview follow-up**  Why can a new subnet fail with the same security group?

Its route association, address range, network ACL or availability of the next hop can differ.

### What is the difference between an internet gateway and NAT?

**Syllabus**  31.20  Internet gateways · 31.21  NAT gateways

An internet gateway provides a VPC path to the internet. Direct IPv4 access also requires appropriate public addressing, routes and policy. For private outbound IPv4, a public NAT gateway can translate source addresses through its internet-facing path. Return traffic to an existing mapping can flow back. This does not offer unsolicited inbound service.

**Outbound example**  Private application → Subnet default route → Public NAT in public subnet → Internet gateway → Approved peer

Design egress per failure domain where justified. Budget address, throughput, per-destination connections and cross-zone transfer. A changed public egress IP may invalidate a broker allowlist.

**Interview follow-up**  When would you use a private endpoint?

For supported services reachable through private routing or endpoint policies, reducing dependence on public egress. Validate DNS and both identity and endpoint policies.

### How do security groups and network ACLs interact?

**Syllabus**  31.22  Security groups · 31.23  Network ACLs

Security groups apply to associated interfaces with stateful allow rules. Replies to allowed traffic are tracked. Network ACLs are stateless subnet filters with ordered allow and deny rules. Check both directions including the actual client ephemeral port range. Neither replaces application authentication.

**Read a connection as two flows.** In a private training VPC, the application sends from 10.0.1.8 port 51032 to 10.0.2.9 port 5432. The response travels from 5432 back to 51032. The database security group permits the application source on the service port. Stateful connection tracking normally covers the corresponding reply. Stateless subnet rules must separately permit both legs, including the return destination port. Confirm the actual client port range and approved source before proposing a change. If a handshake and query already succeeded, investigate service authorization or query time before widening network rules.

**Interview follow-up**  How would you isolate a return-path problem?

Compare authorized flow records and partner receipt with subnet rules, reverse routes and client connection state. Avoid broad temporary access.

### Quick revision

Resolve address, route, policy, return path and application handshake in order.

### Solved practice

**Only one zone fails after NAT replacement. The peer sees a new source IP. What next?**

Hint — Compare outbound identity to policy.

**Solution**  Check the approved egress inventory, route and counterpart allowlist. Restore the intended path or coordinate a scoped update, then confirm logon and business acknowledgements.

**The peer permits one source address. A standby subnet translates to a second address. Which evidence completes the test?**

Hint — Check observed egress on both paths.

**Solution**  Prove the approved primary and standby mappings with the peer, verify narrowly scoped reachability and authenticated session establishment, then test controlled handover. A local route table alone cannot establish remote acceptance.

### Five-stage interview · A private subnet loses its broker connection

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. The application can reach a database in the same VPC but not its peer outside. What does that isolate?

Local connectivity proves a limited path inside the VPC. Trace the destination prefix through the actual subnet route table, next hop, translation or private-link path, provider edge and peer return route. Record source, destination, direction, protocol and time.

#### 2. Which source should the peer allow?

Use the address the peer actually observes after the selected path’s translation, if any. A public egress address can differ by availability zone. A private routed connection may preserve the workload source. Compare approved network records with peer observations before requesting a change.

#### 3. What distinguishes a security group from a subnet ACL here?

In the AWS example, security groups track permitted connection state. A network ACL evaluates directions separately, so the return path must also be permitted. Inspect actual effective rules and the client port range for the scoped connection. Keep the approved destination and identity checks intact.

#### 4. Only instances created after a failover have trouble. Where do you look?

Compare subnet associations, resolved addresses, egress identities, route propagation and flow records for a working and failing instance. Verify resource attachment times. A network accept record cannot establish successful TLS or application logon.

#### 5. Would a second availability zone remove this failure mode?

Only if the alternate path has tested capacity, independent dependencies and approved peer routing. A shared egress device, credential or configuration can fail both zones. Test return routing and session handover along with instance replacement.

### Further reading

- [AWS — VPC networking](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS — Security groups and network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)

---

<a id="ch-31-24"></a>

## 31.24–29  Scaling traffic, delegating access and finding evidence

A new fleet can be healthy at the load balancer yet unable to read the configuration required to trade.

### How do load balancing and Auto Scaling cooperate?

**Syllabus**  31.24  Load balancing · 31.25  Auto Scaling

A load balancer selects eligible targets. An application-level balancer can route HTTP by host or path. A network balancer fits transport-level connections. Auto Scaling adjusts desired instance count between limits using health, schedules or demand signals. Include startup time, target registration, draining and slow dependency recovery.

A long-lived FIX session does not redistribute on every message. Scale independent sessions or downstream workers and preserve exclusive ownership. Pre-scale for the known opening burst, then track backlog age and completion rate. More workers can exhaust a shared connection pool.

**Capacity arithmetic.** Eight healthy workers sustain 150 requests per second each at the target latency. At 950 requests per second their nominal utilization is about 79%. If four workers share one zone, losing it leaves only 600 requests per second. The queue grows by 350 per second. A 90-second replacement delay adds about 31,500 requests before recovery begins. At the restored excess capacity of 250 per second, draining takes another 126 seconds. This lower bound ignores retry traffic. Check expiry, memory and downstream limits before trusting automatic scaling.

**Interview follow-up**  When is CPU a poor scaling signal?

When workers block on a broker or database. Queue age, work per healthy target and dependency saturation expose the real constraint.

### How do roles and policies constrain a workload?

**Syllabus**  31.26  IAM · 31.27  Roles and policies

An IAM role can be assumed by trusted identities to obtain temporary credentials. Trust policy governs who may assume it. Permission policies specify actions, resources and conditions. Evaluate effective access including resource policies, organizational controls, boundaries and explicit denies. Use separate deployment and runtime roles.

A report reader might need object reads under one prefix and access to the relevant encryption key. Listing the bucket is a separate permission. Grant the minimum for the actual API call and verify it under the workload identity.

**Interview follow-up**  Why does an administrator’s successful test prove little?

The workload may assume another role with different conditions and a separate network endpoint policy.

### Which cloud record answers a failed deployment question?

**Syllabus**  31.28  CloudWatch · 31.29  CloudTrail

CloudWatch metrics, logs and alarms show operational symptoms such as unhealthy targets or processing delay. CloudTrail records supported API activity and acting identity. Verify whether the relevant event type, including object-level data events, was enabled and retained. Correlate event time, resource and request ID with the effective configuration change.

| Observation | Next evidence | Avoid this conclusion |
|---|---|---|
| Request errors rise immediately after a change | API activity, deployment revision and first bad request with aligned timestamps | The latest change must be causal |
| Worker CPU falls while queue age rises | Consumer progress, throttling, blocked calls and outstanding connections | There is spare end-to-end capacity |
| Only one role fails after deployment | Effective identity, requested resource, policy conditions and denied action | The whole service is unavailable |

**Interview follow-up**  What if there is no matching trail event?

Check account, Region, coverage, retention and delivery latency. Application-internal changes may live only in the service’s own audit trail.

### Quick revision

Distinguish serving capacity, effective access and audit evidence.

### Solved practice

**New targets return access denied while old ones work. What comparison is most useful?**

Hint — Compare the actual principals and object versions.

**Solution**  Match role session, resource prefix, key permissions and endpoint conditions by fleet. Compare deployment history, correct the smallest verified difference and recheck readiness before shifting traffic.

### Further reading

- [AWS — IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS — CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [AWS — CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

<a id="ch-31-30"></a>

## 31.30–33  Queues, functions and managed Kubernetes

Choose an execution model by duration, ordering, state, team expertise and the acceptable cost of a cold start.

### How should managed messaging connect independent consumers?

**Syllabus**  31.30  Managed messaging

Use a queue such as SQS for competing workers and a fan-out service such as SNS for independent subscribers. A retained stream can support replay by offset. Define order by partition or message group, durability, maximum age and an idempotency key. Check the selected service and queue type for delivery semantics.

A visibility timeout hides an in-flight message during processing. Expiry before completion can expose it to another consumer. Commit the business effect with a receipt key before acknowledging. Bound retries and investigate dead-letter messages before replay.

**A delivery trace.** Worker A receives E7, persists the fill and stops before the queue acknowledgement. When the visibility period expires, B receives E7. The consumer should find the same scoped identity and payload already committed, leave the position unchanged and acknowledge the repeat. A changed quantity under the same identity requires a conflict or correction workflow. If the outer job normally runs for 120 seconds and visibility lasts 60, two workers can overlap even without a crash. Bound execution, renew an appropriate lease and retain the durable duplicate check.

**Interview follow-up**  Why might an empty visible queue hide trouble?

Messages can be in flight, delayed or moved to a dead-letter queue. Compare age, successful completions and in-flight counts.

### Where does Lambda fit a trading system?

**Syllabus**  31.31  Serverless computing · 31.32  Lambda

Serverless functions run on provider-managed execution infrastructure. Triggers, concurrency limits, initialization time, invocation duration and retry semantics affect latency and cost. A file manifest can trigger a Lambda validator that writes a versioned result. Deduplicate repeat notifications and cap concurrency to protect the database.

Avoid relying on a warm execution environment for durable state or a continuously owned broker socket. Different invocation modes retry differently. Design partial-batch handling around the event source.

**Interview follow-up**  Why can increasing concurrency worsen latency?

More functions may compete for a fixed pool or hit downstream rate limits. Measure the bottleneck and bound admission.

### When would you choose Amazon EKS over a function-based design?

**Syllabus**  31.33  Managed Kubernetes

A managed Kubernetes service such as EKS operates the control plane. The team still owns workload identity, deployment templates, resource budgets, network policy, data and the selected node operating model. Long-running adapters may benefit from explicit lifecycle controls. Compare AKS and GKE by supported features, upgrades and operating responsibility.

**Interview follow-up**  Would a deployment of three Pods provide three active FIX writers?

Only independently assigned sessions should run concurrently. Fence a single logical owner per session and test recovery.

### Quick revision

Use queues to buffer work, functions for bounded invocations and orchestrated services for sustained processes.

### Solved practice

**An export takes 90 seconds and its queue visibility is 60 seconds. What can go wrong?**

Hint — Think through a second worker at second 61.

**Solution**  Another worker may receive the same job before the first commits. Extend visibility under a bounded lease and enforce one durable publication per business version.

### Further reading

- [AWS — Cloud services overview](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)
- [AWS — Lambda best practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [AWS — SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Kubernetes — Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

---

<a id="ch-31-34"></a>

## 31.34–38  Designing recoverable capacity and its cost

Start with an outage, the maximum acceptable interruption and the amount of state that must be reconstructed.

### How do backups, zones and Regions address different failures?

**Syllabus**  31.34  Backup · 31.35  Multi-zone deployment · 31.36  Multi-region deployment · 31.37  Disaster recovery

A backup restores a prior point and protects against logical loss when retained independently. A multi-zone service can tolerate a local facility failure if all mandatory dependencies and surviving capacity are present. Multi-region recovery can address a wider outage but adds replication, network, identity and routing complexity. Replicated corruption can reach every active copy.

| Approach | What is already running | Main recovery constraint |
|---|---|---|
| Restore from backup | Stored artifacts and data | Provision, restore and replay |
| Pilot light | Core data services | Bring up missing compute and integrations |
| Warm standby | Reduced working service | Scale, fence and validate |
| Active across Regions | Live traffic capacity | State conflicts, consistency and coordinated control |

Test a clean-account restore, key availability, partner routes and the ability to fence the primary. Include reconciliation time in the recovery measure.

**Interview follow-up**  When can multi-region make service worse?

When it adds synchronous delay or competing writers without delivering a tested recovery path. Match architecture to a measured failure objective.

### What belongs in the cost model?

**Syllabus**  31.38  Cloud cost fundamentals

Separate provisioned hours, storage and snapshots, operations, database capacity, load balancing, telemetry ingestion, data transfer, NAT processing, standby resources and support. Use current provider quotes for the chosen Region and contract. Allocate shared spend by a documented basis and track cost per successful business result.

For a fictional model, two workers at 0.20 units per hour for 720 hours cost 288 units. Add 90 for storage and 122 for networking and telemetry. At one million completed jobs, 500 units means 0.50 per thousand. Include failure reserve before claiming savings.

**Illustrative monthly comparison.** A small reporting tier costs 400 units for compute, 120 for data, 80 for logs and 200 for transfer. A change cuts compute by 30% but adds 150 of inter-site transfer. The total rises from 800 to 830. Before rejecting the design, identify whether the added transfer satisfies a recovery objective worth that increase. Compare cost per reconciled report and the recovery test results. A low unit cost that excludes late or failed reports can reward a worse system.

**Interview follow-up**  Why not optimize all idle capacity away?

Spare resources may satisfy an opening burst or failover obligation. Compare savings against the measured recovery requirement.

### Quick revision

Price the full recovery design and prove the restored data is usable.

### Solved practice

**One zone is lost while backup restoration is consuming database I/O. What do you test?**

Hint — Coupled failure modes matter.

**Solution**  Measure survivor latency, catch-up rate and available I/O under concurrent restore. Isolate restore infrastructure or reserve capacity if it threatens the active service.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [AWS — Cloud services overview](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)

---

<a id="ch-31-39"></a>

## 31.39–41  Cloud connectivity and the trading path

A cloud migration is an end-to-end execution decision. Compare outcomes at the exchange boundary, including jitter and recovery behavior.

### How do you investigate an intermittent hybrid connection?

**Syllabus**  31.39  Cloud connectivity · 31.40  Cloud application troubleshooting

A site-to-site VPN provides an encrypted tunnel over an underlying network. A dedicated circuit such as Direct Connect provides private connectivity with different capacity and routing characteristics. Private transport alone does not establish the required encryption. Design independent physical paths and test routing convergence under loss.

Trace the request from the same subnet and identity. Check endpoint resolution, selected route, tunnel or circuit state, flow records, ACLs, source allowlists, TLS, application login and acknowledgement times. Compare successful and failed zones. Match circuit and application clocks. Track retransmissions and high-percentile latency before blaming the provider.

**Interview follow-up**  Why might small heartbeats pass while large reports stall?

Consider path MTU, fragmentation constraints, congestion and receiver backpressure. Compare message sizes, path changes and transport counters under approved tests.

### Which workloads belong near the exchange?

**Syllabus**  31.41  Cloud versus on-premises trading infrastructure

For a latency-sensitive execution path compare physical distance, venue connectivity, jitter, clock accuracy, market-data access and predictable recovery under load. Colocation can reduce path variance at the cost of hardware commitments and local operations. Cloud environments can simplify elastic simulation, reporting and regional recovery. Some trading paths can use cloud when measured venue requirements are satisfied.

A hybrid design keeps order ownership and protective checks together, exports replayable events and gives analytics an explicit freshness indicator. Include data-transfer cost, provider dependencies and a contingency if the link is unavailable.

| Workload | Primary constraint | A defensible placement test |
|---|---|---|
| Venue gateway | Tail delay and certification | Measure the complete acknowledgement path under peak load and during link transfer |
| Intraday risk | Freshness and reliable state | Inject a link delay and verify that stale inputs trigger agreed limits |
| Historical analytics | Throughput and governed access | Measure completion time, transfer cost and access isolation on a representative dataset |

When a workflow spans two locations, specify which one owns the order if connectivity fails after submission. Independent health dashboards cannot resolve that ambiguity.

**Interview follow-up**  What evidence could change your placement decision?

A matched-load trial showing acceptable end-to-end tail latency, recovery, controls and cost across normal and degraded periods.

### Quick revision

Decide placement from measured service outcomes and independent failure paths.

### Solved practice

**Path A averages 2 ms with p99 of 20 ms. B averages 4 ms with p99 of 6 ms. The p99 objective is 8 ms. Which passes?**

Hint — Check the target statistic.

**Solution**  Only B passes that observed target. Validate sample size, load, drop rate, failover and clock quality before selecting the architecture.

### Further reading

- [AWS — VPC networking](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [AWS — Direct Connect](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)

# Subject 32  /  High Availability and Disaster Recovery

---

<a id="ch-32-01"></a>

## 32.01–06  Measuring availability and finding shared failure points

A dealer can log in yet be unable to cancel. Define the outcome, eligible population and observation period before discussing uptime.

### How do availability, reliability and resilience differ?

**Syllabus**  32.01  Availability · 32.02  Reliability · 32.03  Resilience

Availability measures usable service over a defined window, by eligible time or requests. Reliability asks whether required operation continues without failure over a specified interval under stated conditions. Resilience includes absorbing disruption, degrading safely, recovering and adapting. Frequent brief interruptions can leave high aggregate availability but poor uninterrupted auction coverage.

For a time-based 99.95% objective over 30 continuous days, the allowance is 43,200 × 0.0005 = 21.6 minutes. A request-based target has a different denominator. For trading, also measure access to cancels, age of unresolved orders and recovery of positions.

**The denominator can change the decision.** A seven-minute fault consumes roughly a third of that 21.6-minute budget. If those minutes cover an auction and 18,000 of 600,000 eligible requests fail, request success is only 97%. Report both measures with their windows. Define whether a syntactically successful response delivered after the business deadline counts as a failure. Keep client errors, system errors and planned exclusions visible so an improving denominator cannot conceal deterioration.

**Interview follow-up**  Why might availability improve while reliability gets worse?

More interruptions with much faster repairs can reduce total downtime while increasing the chance of at least one interruption per session.

### Does adding a second server provide fault tolerance?

**Syllabus**  32.04  Redundancy · 32.05  Fault tolerance · 32.06  Single points of failure

Redundancy supplies spare components. Fault tolerance means a defined fault can occur while the required function continues. Trace every mandatory dependency including power, name resolution, keys, configuration, queues, operator permissions and counterparties. Two routers sharing a single sequence store can both lose service.

For two independent serial components with availability 0.999 each, joint availability is 0.998001. For independent interchangeable parallel components with perfect switchover, availability is 1 − 0.001². Shared failures and transition time invalidate that optimistic estimate.

**Interview follow-up**  How do you prove a suspected single point of failure?

Remove it in a controlled rehearsal. Measure whether business completions continue, whether failover has capacity and whether the old component can return without duplicating effects.

### Quick revision

Describe the failure the design tolerates and the outcome that must survive it.

### Solved practice

**An eight-hour desk has four one-minute outages. Compute observed availability and name a limitation.**

Hint — Use actual scheduled minutes.

**Solution**  476 ÷ 480 = 99.167% approximately. The fraction alone cannot show whether the outages blocked an opening auction or only a low-volume interval.

### Further reading

- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

<a id="ch-32-07"></a>

## 32.07–11  Active sites and standby temperature

Activity describes who serves traffic. Standby temperature describes how much recovery work remains before a secondary can serve.

### How do you choose active-active or active-passive?

**Syllabus**  32.07  Active-active architecture · 32.08  Active-passive architecture

Active-active sites serve live traffic concurrently. Partition ownership by account or route or use an appropriate coordination protocol. Budget for duplicate delivery, conflicting updates, dependency loss and capacity when one site disappears. A stateless API can be active-active while each broker session remains single-writer.

Active-passive keeps one primary and a secondary prepared to take over. It simplifies ordinary ownership but leaves promotion, configuration drift and unused capacity to test. Prevent both systems from considering themselves authoritative during a partial outage.

**Draw ownership at the smallest safe boundary.** Sites A and B may both serve reads, while A alone owns orders for broker X and B owns broker Y. This is active-active at the platform level and single-writer at the session level. A site failure now creates two obligations at the survivor. It must absorb additional work and prove exclusive control of the transferred sessions. Test one partner refusing the standby address. The correct outcome may be a restricted service on that route while independent routes stay open.

**Interview follow-up**  What makes a traffic split unsafe?

Two sites may independently reserve the same credit or issue overlapping child orders. A load balancer cannot enforce the business invariant.

### What makes a standby hot, warm or cold?

**Syllabus**  32.09  Hot standby · 32.10  Warm standby · 32.11  Cold standby

| Pattern | Existing state | Work on activation |
|---|---|---|
| Hot | Running at or near serving capacity with current state | Fence, promote, verify and switch |
| Warm | Core stack running at reduced capacity | Scale, catch up, verify dependencies and switch |
| Cold | Infrastructure definitions, backups and prerequisites | Provision, restore, configure, replay and validate |

Terminology varies across firms. Ask what is actually provisioned, how current its data is and how long the last drill took. A hot standby can share logical corruption. A cold site may incur lengthy partner enablement.

**Interview follow-up**  Can a warm standby beat a poorly tested hot one?

Yes. Automated scaling and proven recovery can outperform an apparently ready site with expired credentials or missing routes.

### Quick revision

State the live traffic model and the measured activation work separately.

### Solved practice

**The primary handles 6,000 events/s. Standby serves 2,000/s for three minutes before scaling to 8,000/s. Estimate recovery.**

Hint — Assume continuous arrivals and no drops.

**Solution**  Backlog grows by 4,000 × 180 = 720,000. At 2,000/s surplus it takes another 360 seconds to drain. Total catch-up is nine minutes before validation.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

---

<a id="ch-32-12"></a>

## 32.12–16  Failure detection, traffic transfer and failback

A heartbeat shows that some component could send a signal. It does not establish that a client transaction can complete.

### What makes a health check safe for routing?

**Syllabus**  32.12  Load balancing · 32.13  Health checks · 32.14  Heartbeats

Combine process progress, readiness for the assigned role and an independent business-path check. A load balancer removes unhealthy targets from new selection after its configured thresholds. Existing connections can remain. Heartbeats need an expected cadence, allowed jitter and independent evidence during network congestion.

At five-second intervals with three consecutive misses, detection typically takes roughly ten to fifteen seconds plus response timeouts. Shortening the interval can increase false positives during maintenance or stalls. Avoid simultaneous restarts when all instances share a failed dependency.

**Detection time.** A probe runs every five seconds, times out after two and declares failure after three consecutive timeouts. With fixed start times and a fault just after a successful probe, attempts start at roughly 5, 10 and 15 seconds. Failure is declared near second 17. A fault just before a probe gives a decision near second 12. Add the actual propagation and connection-draining time. A scheduler that waits five seconds after each completion gives a different bound. State this assumption before quoting a failover time.

**Interview follow-up**  Why might the sender see a heartbeat and the peer see nothing?

The sender may log before delivery. Check the two directions, transport state and peer timestamps before concluding the partner is healthy.

### How do failover and failback differ?

**Syllabus**  32.15  Failover · 32.16  Failback

During failover confirm impact and authority, restrict unsafe ingress, fence the old writer, verify secondary state, promote, redirect, reconcile and expand. Where state is uncertain, keep orders under control and use sanctioned cancellation channels.

**Return path**  Keep recovered site authoritative → Rebuild old primary from current truth → Catch up → Verify equality → Transfer ownership once → Watch both sites

Failback is a separate change. Writes accepted at the recovery site must be preserved. DNS caching and persistent sessions may keep clients on old endpoints. Validate actual serving identity and do not force a return just because the original site is reachable.

**Interview follow-up**  What if the original host rejoins with a newer local timestamp?

Timestamps alone cannot resolve conflicting histories. Isolate the copy and compare durable generations, committed records and external obligations.

### Quick revision

Detect failure through multiple signals and treat each transfer of ownership as a controlled change.

### Solved practice

**The old site is reachable with 200 fewer events than the active recovery site. Can it resume writes?**

Hint — Trace state created during recovery.

**Solution**  No. Keep it fenced, rebuild or replicate through a verified watermark, reconcile both populations and schedule a separate controlled transfer.

### Further reading

- [AWS — Reliability pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)
- [Kubernetes — Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-32-17"></a>

## 32.17–20  Leader election, quorum and fencing

A network partition can make a healthy peer look dead. An exclusive writer must remain exclusive even if the old process resumes.

### Why does a majority quorum matter?

**Syllabus**  32.17  Leader election · 32.18  Quorum

A consensus system such as Raft uses elections in numbered terms and a replicated log. A candidate needs votes from a majority under a stable voting configuration and must satisfy log eligibility rules. Majorities intersect. Combined with the voting, log and commit rules this protects committed history across leadership changes.

For N voters, majority is floor(N/2) + 1. Five need three, tolerating two unavailable voters for progress under suitable network conditions. Four also need three, tolerating only one. A minority may still be running but cannot safely commit through the ordinary majority protocol.

**Interview follow-up**  Does quorum guarantee uninterrupted availability?

No. Elections, latency, lack of a connected majority or an unavailable dependency may still prevent useful work.

### How do you prevent split brain outside the consensus store?

**Syllabus**  32.19  Split-brain scenarios · 32.20  Fencing

Split brain occurs when competing owners act on the same logical resource. A paused worker may resume after its lease expired. Issue increasing ownership generations and require the protected resource to reject earlier generations once the new one is registered. A local check immediately before sending can race with transfer.

Where a venue cannot enforce generations, isolate the former path through a verified control point and confirm session ownership externally. Prefer a controlled pause to two active writers.

**Trace the race.** Writer A receives ownership token 41 and pauses. Its lease expires. A majority elects B with token 42. Once the protected resource recognizes 42 it rejects any later write carrying 41, even if A resumes believing it still owns the lease. A check by A immediately before a pause would leave a race. Enforcement must occur where the effect is accepted. If the external broker cannot enforce tokens, the transfer plan must independently block the old outbound path and confirm that it cannot reconnect.

**Fencing**  A former leader can pause, lose its lease and resume with an open connection. Give a new owner a higher epoch. The resource accepting the write must reject stale epochs atomically. A token checked only by the old process cannot protect against a paused writer. For external sessions, arrange a gate the peer or gateway enforces.

**Interview follow-up**  Can a successful election alone stop an old TCP connection?

No. Consensus protects its own state. The downstream resource or an enforcing intermediary must prevent stale effects.

### Quick revision

Majority protects coordinated decisions. Fencing protects the external effect.

### Solved practice

**Five voters split 2–3. The old leader is in the pair and still reaches a broker. What is unsafe?**

Hint — Separate permission to commit from ability to send.

**Solution**  The majority may elect, but the pair may retain external connectivity. Fence that outbound path and reconcile outstanding messages before activating a new session owner.

### Further reading

- [Ongaro and Ousterhout — Raft consensus](https://raft.github.io/raft.pdf)
- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)

---

<a id="ch-32-21"></a>

## 32.21–26  Replication lag and recovery objectives

A replica can be connected, receiving bytes and still unable to serve the state that matters.

### Which replication checkpoint are you comparing?

**Syllabus**  32.21  Database replication · 32.22  Synchronous replication · 32.23  Asynchronous replication · 32.24  Replication lag

Replication copies changes from an authoritative log to another store. Distinguish generated, sent, received, durably flushed and applied positions. Synchronous acknowledgement waits for a configured replica condition, which may mean receipt, durability or application. Stronger requirements can increase write latency and reduce availability during partitions.

Asynchronous acknowledgement can precede remote durability. A failed primary can leave acknowledged transactions missing on promotion. Measure lag by position and transaction age, not a single time counter. Quiet periods and stopped replication can both produce misleading dashboards.

**Interview follow-up**  A replica received all bytes. Can it answer a time-critical balance query?

Check application or visibility position and the requested transaction watermark. Receipt alone may precede query visibility.

### How do RPO and RTO translate into tests?

**Syllabus**  32.25  Recovery Point Objective · 32.26  Recovery Time Objective

A recovery point objective bounds the target age of recoverable data at disruption. A recovery time objective bounds the target interruption to the defined recovery milestone. Define when the clock starts and whether service includes reconciliation and user validation. Actual observed results must be measured separately.

At 10:00 failure, a consistent 09:57 restore point has a three-minute gap before replay. Service at 10:08 and final order validation at 10:14 imply eight or fourteen minutes depending on the agreed scope. Even inside RPO, missing trades require independent reconstruction.

| UTC | Observed milestone | What can be claimed |
|---|---|---|
| 09:59:50 | Last recovered durable commit currently visible | Ten seconds of possible exposure at the 10:00 failure |
| 10:04 | Replica admits database reads | Data access restored, order service still restricted |
| 10:07 | Independent replay closes the missing range | Revisit the provisional loss estimate using event-level evidence |
| 10:11 | Business owner verifies the agreed order and cancel functions | Eleven-minute business recovery if those functions define the target |

Do not equate a ten-second interval with ten lost trades. Count actual affected writes and check which acknowledged effects were recovered.

**Interview follow-up**  Does zero target data loss follow from synchronous replication?

Only under defined commit guarantees and fault assumptions. Logical corruption, unreplicated external effects and clients with unknown outcomes still require controls.

### Quick revision

Specify which write boundary survives and which business milestone stops the recovery clock.

### Solved practice

**Peak input is 400/s and the replica is 15 seconds behind. Is data loss exactly 6,000?**

Hint — Lag is an exposure estimate.

**Solution**  At constant peak about 6,000 events may be un-applied. Some can already be durable or replayable. Compare source and target positions and independent confirmations before quantifying actual loss.

**Detection takes 3 minutes, fencing 4, restoration 6 and verification 5, all sequential. Evaluate a 15-minute objective.**

Hint — Specify whether verification is part of restoration.

**Solution**  Technical restoration occurs after 13 minutes. Verified service takes 18. If the agreed objective requires verification, the drill misses by three minutes. Define the acceptance milestone before testing.

### Five-stage interview · A standby is behind at the failover decision

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. The recovery objective permits 30 seconds of data loss and 15 minutes of downtime. Which clock decides promotion?

RPO limits the acceptable data gap and RTO limits restoration time. Neither grants permission to duplicate a live order. Establish the last durable replicated event, owner fencing and uncertain external effects before opening flow.

#### 2. The primary acknowledged sequence 10,050 and standby is through 10,020. Is the RPO met?

Thirty records are uncertain. Records are not seconds. Compare commit times on the same stream, verify clock bounds and distinguish received, durable and applied positions. A lag of 30 events might represent milliseconds or minutes.

#### 3. What if the 30 records contain five outbound orders?

Classify each request by stable ID, local commit, send evidence, session sequence and venue response. Recover missing reports from authoritative counterparties where available. Keep unknown orders potentially live and reserve their exposure. Do not replay the entire tail blindly.

#### 4. The former primary becomes reachable halfway through recovery. What changes?

Keep it fenced. Preserve its journal for comparison with the promoted epoch. Merge validated missing effects through controlled reconciliation. Rebuild the old site from an agreed state before testing failback. Never allow both writers to own the same session.

#### 5. Which metric proves the drill succeeded?

Record impact, detection, fencing, service, reconciliation and backlog-clear times. Show observed data loss and exceptions against requirements. A service back in eight minutes with five unresolved orders may meet a narrow uptime target while failing business recovery.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [AWS — RDS Multi-AZ options](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)

---

<a id="ch-32-27"></a>

## 32.27–33  Backups, continuity planning and drills

A successful backup job proves that a job ran. A recovery exercise must prove that an authorized team can restore a usable service under adverse conditions.

### How do backup choices affect restoration?

**Syllabus**  32.27  Backup types · 32.28  Restore testing

A full backup is a baseline. Incrementals usually contain changes since the previous backup in the chain. Differentials contain changes since the last full. Point-in-time recovery typically combines a consistent base with retained change logs. Storage snapshots need coordinated consistency across related volumes. Store independent protected copies and preserve access to required keys.

Restore in isolation. Check integrity, schema, log continuity, account balances and sample order histories. Time retrieval, provisioning, replay and validation. Test a missing incremental and an unavailable credential to expose hidden dependencies.

**Restore-chain exercise.** Start with a Sunday full backup, daily incrementals and continuous transaction logs. To recover Thursday at 11:42 from Wednesday night’s base state, restore Sunday, apply every required incremental through Wednesday in order, then apply the relevant logs up to the chosen consistent boundary. A broken Tuesday incremental can invalidate later dependent increments. A Wednesday differential based on Sunday would offer a different chain. In a drill, verify that the copies, restore credentials and recovery instructions remain available if the primary site is inaccessible.

**Interview follow-up**  Why keep historical copies beside replication?

A mistaken update or deletion can replicate quickly. Historical recovery requires a clean point preceding that error.

### What belongs in business continuity versus DR?

**Syllabus**  32.29  Business continuity planning · 32.30  Disaster recovery planning · 32.31  Secondary data centers

Business continuity identifies essential functions, alternative communications, staffing, manual limits and decisions while technology is impaired. Disaster recovery defines technical restoration, sequence, dependencies and ownership. A secondary data center needs independent power, paths, identity, time, data, licenses, partner permissions and operator access.

**Interview follow-up**  Can an alternative dealing channel replace DR?

It may preserve a constrained function. Track instructions with dual control and reconcile them when the electronic path returns.

### How do you rehearse a realistic dependency failure?

**Syllabus**  32.32  DR drills · 32.33  Dependency mapping

Map prerequisites from service outcome back through DNS, authorization, configuration, state, broker connectivity and support contacts. Mark owners, concurrency constraints and fallback paths. Start with a tabletop, then an isolated restore, then an approved controlled transfer. Include abort criteria, observation, evidence, failback and corrective actions.

**Interview follow-up**  How do you prioritize dependencies?

Compute the longest required chain and identify shared bottlenecks. Parallel work helps only where dependencies and resources allow it.

### Quick revision

Test restoration, manual continuity and the dependency graph under the same assumptions.

### Solved practice

**Identity takes 4 minutes and storage 7 in parallel. Database replay then takes 5 and validation 3. Earliest completion?**

Hint — Assume both initial steps are prerequisites.

**Solution**  max(4,7) + 5 + 3 = 15 minutes. A 12-minute target requires reducing the critical path or changing the recovery design.

### Further reading

- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-32-34"></a>

## 32.34–37  Restoring an order journal and a FIX session

Rebuilding the ledger and resynchronizing the wire are related but distinct recovery activities.

### How do you recover without applying a fill twice?

**Syllabus**  32.34  State recovery · 32.35  Message replay · 32.36  Duplicate prevention

Load a trusted snapshot with its exact source checkpoint. Reprocess a contiguous sequence after that checkpoint. Use an atomic inbox and business posting keyed by the agreed execution identity. Identical redelivery returns the prior result. Conflicting payloads and explicit corrections require different handling.

**Practice file**  recovery.py

~~~python
"""Reconcile a fictional recovery. No network calls or live sessions."""
def recover(snapshot, first, reports, broker):
    cursor, seen = first, dict(snapshot)
    for seq, ident, qty in reports:
        if seq != cursor:
            return "HOLD", f"expected {cursor}, got {seq}"
        cursor += 1
        if ident in seen and seen[ident] != qty:
            return "HOLD", f"conflict {ident}"
        seen[ident] = qty
    if seen != broker:
        return "HOLD", "event populations or values disagree"
    return "MATCH", {"next": cursor, "filled": sum(seen.values())}

snapshot = {"E1": 30}
broker = {"E1": 30, "E2": 20}
reports = [(81, "E1", 30), (82, "E2", 20)]
print(recover(snapshot, 81, reports, broker))
print(recover(snapshot, 81, reports[1:], broker))
print(recover(snapshot, 81, [(81, "E1", 40)], broker))
assert recover(snapshot, 81, reports, broker) == ("MATCH", {"next": 83, "filled": 50})
assert recover(snapshot, 81, reports[1:], broker)[0] == "HOLD"
assert recover(snapshot, 81, [(81, "E1", 40)], broker)[0] == "HOLD"
assert recover(snapshot, 81, [], broker)[0] == "HOLD"
~~~

The fixture uses one fictional session and only incremental executions. The input cursor covers every supplied event in this simplified journal. Real FIX streams also contain administrative messages and authorized gap fills. A MATCH here establishes event equality only, never authority to transmit.

**Interview follow-up**  Why compare identities as well as net quantity?

An extra 20 and a missing 20 can cancel numerically while preserving two wrong allocations.

### How do you move a FIX session between sites?

**Syllabus**  32.37  FIX session failover

Record sender and target IDs, session calendar, inbound next expected sequence, outbound next sequence, durable queues and last confirmed business events. Fence the old connection and ensure the standby uses the correct session store. Establish logon according to the agreement. Resolve gaps by the negotiated resend process, preserving replay semantics.

Do not reset sequences simply to obtain a green logon. Confirm whether application messages or only administrative positions were skipped. Compare venue status and drop copy separately before opening traffic.

| Recovered fact | Unsafe inference | Required reconciliation |
|---|---|---|
| Inbound expected 81, first received 83 | Sequences 81 and 82 were both fills | Obtain the session history and identify the message types |
| Peer expects outbound 125, local next is 123 | Set both to 125 and continue | Trace the two outbound positions and recover their business identities |
| An execution repeats with a replay indicator | Discard every repeated message | Check whether its economic effect previously committed |

Keep the session cursor and the business ledger as separate checkpoints. A valid replay may supply a previously missing effect.

**Interview follow-up**  If the peer requests an already transmitted order, do you create a fresh client ID?

No. Follow the agreed session replay semantics. A new business order can create additional exposure. Resolve uncertain economic state with the counterparty.

### Quick revision

Restore source checkpoints, apply each business effect once and establish one authorized session owner.

### Solved practice

**The checkpoint expects 81 but the first event is 82. Should the fixture accept it because its trade ID is new?**

Hint — A missing predecessor may contain a different effect.

**Solution**  The result must be HOLD. Recover or account for 81 before advancing. After both records, the known repeat E1 is ignored, E2 adds 20 and the position totals 50.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Ongaro and Ousterhout — Raft consensus](https://raft.github.io/raft.pdf)

---

<a id="ch-32-38"></a>

## 32.38–42  Simulation · Recover a trading day across sites

The primary site becomes inaccessible at 13:30 UTC. A standby has the correct reference snapshot but is missing two minutes of journal activity. The desk has an auction deadline at 13:45.

### What sources establish the correct trading state?

**Syllabus**  32.38  Trading day recovery · 32.39  Order and execution reconciliation

Freeze unsafe new flow and preserve an approved cancellation path. Inventory open parents and children, pending cancels and replaces, overnight orders and fills around the gap. Verify venue calendar, price feeds, instrument versions, limits and the latest risk snapshot. Obtain independent broker order status and execution history.

For 1,000 requested, 300 filled before disruption, 150 filled during it and a confirmed cancellation of the remainder, cumulative fills are 450. Cancelled quantity is 550 and working quantity is zero. Validate the signed position, average price, fees and downstream allocations.

**Interview follow-up**  Why can a filled parent still hide a problem?

One child may remain live after an over-allocation. Compare all child statuses and external exposure before relying on the parent display.

### What evidence supports a recovery announcement?

**Syllabus**  32.40  Recovery validation · 32.41  Recovery communication

Verify a single writer, contiguous session state, reconciled positions, responsive order and cancel paths, current prices and sustainable queue drain. Assign owners to remaining exceptions. Use a time-stamped scope and avoid claiming recovery beyond the cohort tested.

> 13:38 UTC. We have confirmed the status of 18 of 20 affected orders. Two remain under broker review. New flow on this route remains held. Please use the approved desk channel for cancellations. Next update by 13:42 UTC.

**Interview follow-up**  Who authorizes reopening?

The accountable service and business decision-makers under the recovery plan, with evidence from the technical and reconciliation owners.

### A site fails at 13:30 UTC with 20 orders in doubt and a 15-minute recovery target. How would you run the recovery drill?

**Syllabus**  32.42  Complete trading platform DR simulation

| UTC | Decision or evidence | Stop condition |
|---|---|---|
| 13:30 | Declare incident, contain and assign roles | No verified cancellation path |
| 13:32 | Fence primary and verify standby data point | Competing writer or unknown epoch |
| 13:35 | Promote in isolation and recover sessions | Unexplained gap or stale limits |
| 13:38 | Compare 20 orders and all executions | Two unresolved orders remain |
| 13:41 | Resolve both, validate authorized limited traffic | Inconsistent positions or new delay |
| 13:43 | Business sign-off for controlled flow | Insufficient capacity or auction risk |

With a 15-minute business recovery target, 13 minutes leaves two minutes of margin. Record actual milestones, hold unsafe orders independently, monitor through the auction and rehearse failback later.

**Complication for the interviewer.** At 13:41 one order is reported as cancelled locally but working at the broker. The other has an independently confirmed fill missing from the position view. Treat the first as potentially live and assign the desk to confirm or cancel it through the approved route. For the second, establish whether the ledger or only the projection is missing the fill before replay. Revisit the 13:43 decision using both outcomes. A restored connection cannot compensate for unresolved market exposure.

**Interview follow-up**  At 13:44 UTC, two orders remain unresolved. Is it safe to reopen?

Maintain restrictions on exposed work, escalate the deadline to the desk and broker and use authorized continuity procedures. Do not invent a terminal state.

### Quick revision

Time recovery through validated business service and preserve responsibility for every unknown order.

### Solved practice

**The 13:28 snapshot misses two minutes but complete logs replay through 13:30. What is the final RPO result?**

Hint — Distinguish initial restore point from final recoverability.

**Solution**  The initial gap was two minutes. If complete validated evidence recovers every committed event through failure, observed loss for that scope is zero. Measure external orders and other stores separately.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)

# Subject 33  /  Security and Authentication

---

<a id="ch-33-01"></a>

## 33.01–08  Identity, permissions and accountable access

A dealer with permission to view two accounts may be authorized to trade only one. Access must follow the requested action all the way to its business object.

### How do the security objectives translate into a trade?

**Syllabus**  33.01  Confidentiality, integrity and availability · 33.02  Authentication · 33.03  Authorization · 33.04  Accounting and auditing

Confidentiality limits who can see an order. Integrity protects its quantity, intent and history from unauthorized change. Availability keeps authorized functions usable, including urgent cancels. These objectives can conflict. An unrestricted fallback might improve apparent uptime while compromising client isolation.

Authentication establishes who or what presented acceptable credentials. Authorization decides whether that principal can perform a specific action now. Accounting records what happened for review. Capture actor, delegated identity, action, resource reference, UTC time, outcome and policy version without retaining raw credentials.

**Interview follow-up**  Why is an authenticated user still denied?

The account, product, venue, action, time or approval requirement may fall outside the effective grant. Verify the server-side decision and entitlement source.

### How do you design least privilege that survives staff changes?

**Syllabus**  33.05  Least privilege · 33.06  Role-based access control · 33.07  Access reviews · 33.08  User and service accounts

Map duties into roles such as viewer, dealer and approver. Role-based access control simplifies repeatable grants. Apply resource conditions for account, desk and region to avoid creating a role for every combination. Check access at the service boundary and on each protected object. Default to denial where policy is absent.

Separate named human users from noninteractive service identities. Give workloads scoped, preferably short-lived credentials. Review effective grants including nested groups, emergency rights, dormant identities and role conflicts at changes of duty and scheduled reviews. Verify revocation against active sessions.

| Identity | Approved action | Boundary case to test |
|---|---|---|
| Dealer on account A | Create an eligible order for A within limits | Submitting for B must be denied even when the instrument is shared |
| Supervisor for desk 1 | Approve another dealer’s exception under policy | Self-approval or approval for desk 2 must be denied |
| Reporting service | Read the approved end-of-day dataset | An order change must be denied even with a valid service identity |

When a dealer changes desks, reconcile the effective permissions after group changes, inspect cached sessions and confirm removal of old access. Retain the approving owner, effective date and outcome of positive and negative tests.

**Interview follow-up**  What prevents a dealer approving their own exception?

Enforce separation of duties using the original requester identity and an independently authorized approver. A separate button is insufficient.

### Quick revision

Authenticate the principal, authorize the exact action and preserve a reviewable decision.

### Solved practice

**An analyst moves desks but retains an old nested group. How do you close the gap?**

Hint — Review effective permissions, not only direct grants.

**Solution**  Identify the inheritance path, remove the obsolete membership through the owner, refresh effective sessions and test denied access to the former account alongside allowed access to the new one.

**A temporary read grant expires at 11:00. A scheduled export starts at 10:58 and runs at 11:03. Which policy is missing?**

Hint — Compare admission, ongoing access and delivery.

**Solution**  Specify whether a long-running job must reauthorize before data access and delivery. Under a strict expiry policy, hold the post-expiry export and record the denial. Include job delegation and revocation in the test.

### Five-stage interview · Read access that crosses account boundaries

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A support engineer signs in successfully. What has been established?

Authentication has established an identity to the assurance of the mechanism. Access to a particular client record still requires authorization for that resource and action. Audit evidence should identify the actor, decision, scope, time and purpose without exposing credentials.

#### 2. How would you model delegated incident access?

Combine the support role with approved account scope, environment, incident reference and a short expiry. Derive the effective principal at the service boundary. Restrict fields and exports separately. Default to denial when the entitlement service cannot establish the required grant.

#### 3. Which tests demonstrate isolation?

With fictional accounts A and B, authorize a read of A only. Verify a permitted read, a denied write, an out-of-scope B read, list filtering, export filtering and denial after expiry. Inspect decision logs for the correct reason and absence of client payloads.

#### 4. Access was revoked but an open session still returns A. What is the response?

Contain the affected access, preserve authorization decisions, check cache and token lifetimes and invalidate affected sessions under the incident procedure. Establish whether any sensitive records were viewed or exported. Retest each access path using authorized fixtures.

#### 5. How would you maintain availability during an identity outage?

Separate essential recovery access from ordinary business permissions. Use preapproved, time-limited emergency access with strong authentication, dual control where required, independent logs and retrospective review. Do not expand all users’ permissions to restore a dashboard.

### Further reading

- [OWASP — Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Authorization controls](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

---

<a id="ch-33-09"></a>

## 33.09–14  Passwords, MFA and enterprise sign-on

Start with where the identity lives and how an application obtains evidence of it. A directory lookup, login and authorization are different operations.

### What changes when an organization adds MFA and single sign-on?

**Syllabus**  33.09  Password security · 33.10  Multifactor authentication · 33.11  Single sign-on

Password verifiers should use established identity services or supported salted, costed password-verification libraries, protected recovery and controls on repeated attempts. Allow password managers, check compromised values under the applicable standard and keep credentials out of troubleshooting records.

Multifactor authentication combines distinct factors such as possession and knowledge. Two passwords remain one kind of factor. Prefer phishing-resistant options such as supported passkeys or security keys where appropriate. Protect device enrollment, reset and emergency recovery to the same standard.

Single sign-on centralizes authentication at a trusted provider. Applications still need valid assertions, local permissions and session controls. Centralization reduces repeated credential handling but concentrates dependency on the provider. Exercise an approved continuity plan.

**Interview follow-up**  The identity provider disabled an account. Is every open application session closed?

Not necessarily. Check session lifetime, revocation and logout propagation. Verify actual downstream access.

### How do LDAP, Active Directory and Kerberos relate?

**Syllabus**  33.12  LDAP · 33.13  Active Directory · 33.14  Kerberos fundamentals

LDAP is a protocol for accessing directory entries and attributes. Active Directory Domain Services maintains directory objects, groups and domain relationships and supports LDAP and Kerberos. Protect directory connections and restrict directory reads. A successful lookup alone is not evidence of authentication.

In a common Kerberos flow the client obtains a ticket-granting ticket from the authentication service. The ticket-granting service issues a ticket for the named service. The application verifies the service ticket using its provisioned identity. Name resolution, time alignment, realm trust and current service credentials matter.

**Enterprise access**  User authenticates → Ticket-granting ticket → Service ticket for target → Service validates → Application checks authorization

**Follow a legitimate sign-in.** A managed workstation authenticates to the enterprise realm and obtains a ticket-granting ticket. It requests a ticket for the named application service, which validates the service ticket. The application can then consult directory groups and its own account rules before granting an action. If sign-in works but only one application fails, compare the requested service identity, clock synchronization and service configuration. If the application opens but one account is absent, follow entitlement assignment and synchronization. Changing the user’s password would test neither of those hypotheses reliably.

**Interview follow-up**  One service fails while other domain services work. What do you compare?

Target service name, clock quality, authorized service identity, credential rotation and server-side ticket errors. Avoid collecting raw tickets in a case.

### Quick revision

Keep identity storage, proof of login and the application’s permission decision distinct.

### Solved practice

**A new desk can sign in but sees no accounts. Where do you begin?**

Hint — Identify the highest successful step.

**Solution**  Sign-on appears successful. Compare approved group mapping, synchronization interval, user-to-account linkage and application policy with an equivalent authorized account. Do not grant a broad role to test a theory.

### Further reading

- [NIST — Authentication and authenticator management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [OWASP — Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Microsoft — Kerberos authentication](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [IETF — LDAP protocol](https://www.rfc-editor.org/rfc/rfc4511)

---

<a id="ch-33-15"></a>

## 33.15–20  Federation, delegated APIs and session lifetime

A browser identity assertion, an API access token and a session cookie have different intended recipients and purposes.

### How do SAML, OAuth 2.0 and OpenID Connect differ?

**Syllabus**  33.15  SAML · 33.16  OAuth 2.0 · 33.17  OpenID Connect

SAML commonly conveys signed XML assertions from an identity provider to a service provider for enterprise sign-on. Use a maintained integration to validate trusted issuer, signature, audience, recipient, time and request correlation. Map approved attributes to local roles.

OAuth 2.0 allows a client to obtain limited access to a resource server. OpenID Connect adds authentication and an ID token for the client. In an authorization code flow with PKCE the client binds the authorization response to its request and exchanges the code with its verifier. Use exact registered redirect URIs, approved libraries and appropriate state and nonce checks.

| Artifact | Intended recipient | Decision it supports |
|---|---|---|
| SAML assertion in web sign-on | The configured service provider | Establish an application identity under the federation agreement |
| OpenID Connect ID token | The client named by its audience | Interpret an authenticated sign-in after protocol validation |
| OAuth access token | The designated resource server | Evaluate delegated API access together with local resource policy |

An employee dashboard can use an ID token to identify the signed-in person and an access token to call the orders service. That service must still verify the selected account, permitted action and any trading restrictions. Signing out of the dashboard may leave an independently issued credential valid until revoked or expired.

**Interview follow-up**  Can the browser pass its ID token as the trading API access token?

Use the access credential issued for that API. An ID token establishes identity to its client and may have a different audience and purpose.

### What do you validate before trusting a JWT or API key?

**Syllabus**  33.18  JWT · 33.19  API keys

JWT is a claims format. A signed token can be readable. Configure a maintained verifier with the expected token type, trusted issuer and keys, allowed algorithms, audience, time bounds and required claims. After successful validation check scopes and account-level authority. Do not treat decoded text as proof.

An API key often denotes a calling integration and may offer limited user context. Scope it, store it in a managed service, prevent URL and log exposure and plan rotation. Prefer short-lived delegated identities where available.

**Interview follow-up**  How do you diagnose a spike in 401 responses after rotation?

Compare trusted issuer configuration, key identifiers, approved key-set refresh, time and audience across healthy and failing instances. Record only sanitized metadata.

### How should a web session end?

**Syllabus**  33.20  Session management

Use opaque high-entropy identifiers from the framework, protected cookies, bounded idle and absolute lifetimes, renewal after privilege change and server-side invalidation. Apply appropriate cross-site request defenses. Protect refresh tokens and revoke compromised sessions. A logout in one tab may not revoke every downstream token.

**Interview follow-up**  Why can a 403 persist after refreshing an access token?

A valid token can still lack an action, resource grant or policy condition. Refreshing repeatedly cannot create approved access.

### Quick revision

Name the issuer, recipient, intended use, lifetime and permission boundary of every credential.

### Solved practice

**Service A accepts a token and B rejects it. What evidence is useful?**

Hint — Compare the services’ contracts.

**Solution**  Check whether B is an intended audience, its required scopes, trust configuration and clocks. Obtain the correct delegated credential through the normal flow. Never paste a bearer token into an incident channel.

### Further reading

- [Microsoft — SAML authentication protocol](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol)
- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Foundation / OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [IETF / JSON Web Token best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [OWASP — Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

<a id="ch-33-21"></a>

## 33.21–25  Choosing confidentiality, integrity and authenticity controls

A protected transport connection and protected stored records cover different stages of the same data journey.

### Where do you need encryption?

**Syllabus**  33.21  Encryption fundamentals · 33.22  Encryption at rest · 33.23  Encryption in transit

At rest, protect database volumes, backups, object exports, replicas and temporary files. Define key ownership, authorized use, rotation, audit and recovery. A disk-encryption policy cannot constrain an application already authorized to read clear records. Use access checks and appropriate field protection as well.

In transit, use established authenticated protocols such as TLS. Trace every termination, including proxy-to-service links and replication. Keep verification enabled. Plaintext still exists at authorized endpoints, so logs, screenshots and temporary exports need their own controls.

**Interview follow-up**  What should a recovery drill include besides the backup?

Prove the recovery identity can obtain authorized key service access to the historical data, with expected audit records and separation of duties.

### How do symmetric encryption, public keys, hashes and signatures differ?

**Syllabus**  33.24  Symmetric and asymmetric encryption concepts · 33.25  Hashing and digital signature concepts

Symmetric encryption uses shared secret key material and is efficient for bulk data. Asymmetric systems use related private and public keys for tasks including signatures and key establishment. A managed envelope scheme can protect data with a data key and wrap that key under a managed key, separating storage from key administration.

A hash gives a fixed-size digest for comparison against a trusted value. It does not hide the data or independently identify the sender. A digital signature binds signed bytes to a signing key and can be checked with the corresponding trusted public key. It does not provide secrecy. Use approved libraries and key management rather than inventing formats.

**Choose a control for a settlement file.** Transport protection helps while the file moves between authenticated endpoints. Storage encryption protects retained copies under the applicable access and key controls. A verified digital signature can support origin and integrity checks after the transport session ends. Separately validate the expected sender, business date, revision and file identifier. A genuine, correctly signed file from yesterday is still wrong for today’s processing. Record its disposition through the duplicate or stale-file procedure. Use supported library and key-management facilities for these operations.

**Interview follow-up**  An export and digest arrive through the same untrusted channel. What is missing?

An independent trust anchor for the digest or a verifiable signature from the approved sender, plus version and replay controls.

### Quick revision

Choose the required property first and identify who holds and authorizes the relevant key.

### Solved practice

**A signed trade file is readable by unintended recipients. Has signature verification solved the incident?**

Hint — Separate authenticity from confidentiality.

**Solution**  No. Restrict distribution, use the incident process to assess exposure and correct storage and transport permissions. Preserve the signature and delivery evidence for integrity review.

### Further reading

- [NIST — Key management guidance](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [OWASP — Transport Layer Security](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)
- [OWASP — Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

<a id="ch-33-26"></a>

## 33.26–31  Certificates, TLS and mutual authentication

A FIX login may never be attempted because the secure transport could not establish the peer’s identity.

### How is a certificate chain evaluated?

**Syllabus**  33.26  Certificates · 33.27  Certificate authorities · 33.28  Certificate chains

A certificate associates a public key with names and constraints under an issuing authority. A server generally supplies its leaf and required intermediate certificates. The client builds a valid path to a locally trusted anchor. Check time validity, permitted usages, issuer constraints and the applicable revocation policy. Verify the requested service identity against the appropriate subject alternative name.

One host may have cached an intermediate or use a different trust store. A browser success does not prove the service runtime can construct the same chain. Compare the deployed chain and effective runtime configuration without exporting any private key.

**Interview follow-up**  Can a chain be trusted but the connection still fail identity checks?

Yes. A valid path for one service does not authorize another hostname. Compare the requested name and certificate identity.

### What additional check does mutual TLS introduce?

**Syllabus**  33.29  TLS · 33.30  Mutual TLS

In a typical TLS 1.3 certificate handshake the peers negotiate parameters, establish key material, authenticate the server and verify handshake integrity. With mutual TLS the server also requests and validates a client certificate and proof of possession. Each direction may have a different trust store. The application maps the authenticated client to its allowed business role.

**Interview follow-up**  Why could mTLS pass but FIX Logon fail?

Transport authentication succeeded. FIX identities, credentials, session schedule, sequence expectations and entitlement are separate controls.

### How do you prevent expiry outages?

**Syllabus**  33.31  Certificate expiry monitoring

Maintain an inventory of endpoints, owners, client certificates, trust anchors, intermediates, expiry times and rollout method. Alert early enough for procurement, change approval, partner testing and rollback. Test overlapping trust where permitted and verify every serving instance and standby after reload.

~~~bash
openssl x509 -in training-leaf.pem -noout -subject -issuer -dates
~~~

This reads metadata from an authorized local public certificate. It neither validates a full path nor proves the service loaded that file.

**A rotation that works on only one node.** Renewal records show 60 days remaining, yet one group of consumers reports expiry. Compare the public certificate metadata served by each approved endpoint, the requested service name and the chain delivered at the termination layer. A renewed file on disk can coexist with an older certificate in a running process. Confirm activation across all instances and both sites. For mutual authentication, confirm both trust directions and the mapping from certificate identity to permitted application identity.

**Interview follow-up**  Why does a new file on disk not close an expiry alert?

A process may retain the previous certificate in memory, a proxy may terminate TLS elsewhere or a standby may still reference the old version.

### Quick revision

Check chain, name, time, usage and both trust directions before investigating the application session.

### Solved practice

**Only standby fails after renewal. The issuer changed and standby has an older trust bundle. What is the safe remedy?**

Hint — Compare actual chains and approved trust roots.

**Solution**  Confirm the intended issuer and intermediate chain. Deploy the verified trust configuration through change control, reload safely and test both peer identities and application logon. Never suppress verification.

### Further reading

- [IETF — Certificate and path validation](https://www.rfc-editor.org/rfc/rfc5280)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)
- [IETF — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [OWASP — Transport Layer Security](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

---

<a id="ch-33-32"></a>

## 33.32–35  Secrets, secure defaults and evidence handling

Assume a support bundle can outlive the original incident. Decide what may be recorded before enabling verbose diagnostics.

### How should secret rotation work without an outage?

**Syllabus**  33.32  Secret management · 33.33  Secure configuration

Use workload identity to retrieve a scoped secret from a managed store. Track the consumer, version and expiration. Where supported, provision the new version, update a bounded cohort, confirm fresh connections, expand, revoke the superseded value and verify revocation. On suspected exposure, involve security immediately because overlap may be inappropriate.

Secure baselines should disable unnecessary services, restrict defaults and debug endpoints, separate environments and validate configuration at startup. Compare desired and effective versions and fail safely if a mandatory policy cannot load.

**Interview follow-up**  How do you check deployment success without revealing the secret?

Compare version metadata and successful approved operations by instance. Avoid dumping environment variables or full connection strings.

### What is safe to log?

**Syllabus**  33.34  Data masking · 33.35  Sensitive log handling

Use an allowlist of event fields. Keep a pseudonymous correlation reference, event time, component, outcome and bounded reason code. Exclude tokens, passwords, unnecessary customer details and raw trading payloads. Masking hides portions for display. Pseudonyms may still be linkable. Treat them as controlled information.

Redact before collection, protect original evidence under restricted retention and test exception paths, trace baggage and diagnostic archives for leaks. Where a secret has already appeared, contain access, invoke rotation and incident review, and preserve evidence according to policy.

| Diagnostic need | Useful retained evidence | Keep out of general logs |
|---|---|---|
| Trace an order | Approved correlation ID, component, timestamp and outcome | Full payload and customer details |
| Explain an access decision | Policy version, action, scoped principal reference and reason class | Session cookies, passwords and raw tokens |
| Verify a credential rotation | Secret version identifier, activation time and health check result | Secret value or private key |

When troubleshooting requires richer evidence, use the authorized restricted store and retention policy. A redacted attachment is insufficient if the ticket title, notification or exported metadata still exposes the original value.

**Interview follow-up**  Can a client receive a raw screenshot if the subject line is anonymous?

No blanket approval follows. Inspect the whole view including neighboring accounts, URLs, hidden columns and metadata. Use an approved minimal extract.

### Quick revision

Verify configuration and identity through metadata. Keep diagnostic records useful without creating a second exposure.

### Solved practice

**A timeout log contains a bearer credential and account number. Rewrite it.**

Hint — Keep only what the incident needs.

**Solution**  Use event=partner_timeout, route=B, request=R17, elapsed_ms=250 and a UTC timestamp. Treat the existing credential as potentially exposed and follow the response process.

### Further reading

- [OWASP — Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

---

<a id="ch-33-36"></a>

## 33.36–38  Secure database access and scoped queries

A syntactically safe query can still return another client’s data. Bind inputs and enforce authorization in the same data path.

### How would you implement a read-only order lookup?

**Syllabus**  33.36  Secure database access · 33.37  Parameterized queries

Restrict network access, use a separate application identity with only required grants, validate the database server identity and enforce connection and query bounds. Bind values through the driver so they are interpreted as data. For dynamic identifiers such as sort columns choose from a closed mapping. Parameter markers are not a general substitute for SQL syntax.

**Practice file**  access_checks.py

~~~python
"""Defensive access and query exercise with a fictional local database."""
import sqlite3
from contextlib import closing

def lookup(db, principal, account, order):
    # In an application the principal comes from verified server-side identity.
    if not order.isascii() or not order.isalnum() or len(order) > 24:
        raise ValueError("invalid order reference")
    return db.execute("""
        SELECT o.status FROM orders AS o
        JOIN grants AS g ON g.account = o.account
        WHERE g.principal = ? AND g.can_read = 1
          AND o.account = ? AND o.ref = ?
    """, (principal, account, order)).fetchone()

with closing(sqlite3.connect(":memory:")) as db:
    db.executescript("""
    CREATE TABLE orders(account TEXT, ref TEXT, status TEXT, PRIMARY KEY(account, ref));
    CREATE TABLE grants(principal TEXT, account TEXT, can_read INTEGER,
                        PRIMARY KEY(principal, account));
    INSERT INTO orders VALUES ('A','K1','NEW'),('B','K1','FILLED');
    INSERT INTO grants VALUES ('reader','A',1),('reader','B',0);
    """)
    assert lookup(db, "reader", "A", "K1") == ("NEW",)
    assert lookup(db, "reader", "B", "K1") is None
    assert lookup(db, "unknown", "A", "K1") is None
    assert lookup(db, "reader", "A", "K2") is None
    try:
        lookup(db, "reader", "A", "")
    except ValueError:
        print("Invalid reference rejected")
    else:
        raise AssertionError("Expected format rejection")
    print("Four scoped lookups passed")
~~~

The two fictional accounts share K1. A join enforces account membership and read permission alongside the exact order key. Missing and denied records both return no row to this caller. An internal audit service can retain a restricted reason. The fixture supplies principal explicitly for tests. A real handler obtains it from authenticated context.

**Parameterized queries**  Use a fixed SQL statement with separately bound values for tenant, account and a bounded date range. Derive authorized scope from the verified caller. Bind parameters cannot generally substitute identifiers such as a sort column. Select those from an approved mapping. A query can be injection-safe and still expose the wrong account if authorization is omitted.

**Interview follow-up**  Why is the read-only database role insufficient by itself?

It can still expose every readable tenant. Enforce resource scope and limit accessible data through the service and database policy.

### Where should input validation occur?

**Syllabus**  33.38  Input validation

Validate type, length, encoding, range, allowed values and relationships at the server boundary. Normalize under an explicit contract, then check product rules such as tick size, positive quantity and account permissions. Repeat critical invariants in the durable write. Client validation improves feedback but cannot establish server trust.

**Review the lookup as three separate decisions.** First establish the authenticated principal from server-controlled context. Next validate the reference’s permitted format and size. Finally constrain the query by account, reference and the principal’s effective grant. Parameter binding keeps supplied values separate from query structure. It says nothing about whether the requester owns a particular account. In the practice database, test a granted account, a different principal, a missing grant and an unknown order. Return a suitably limited response while preserving the authorized audit reason.

**Interview follow-up**  How do you test the boundary?

Include valid and invalid sizes, missing grants, reused references across accounts, stale permissions and unsupported encodings. Verify both returned content and restricted audit outcomes.

### Quick revision

Bind values, validate business meaning and enforce access to the exact resource.

### Solved practice

**What if the query filters only by order reference and returns the first row?**

Hint — Use the two K1 records.

**Solution**  Results could cross accounts and depend on retrieval order. Require the approved account and principal linkage, preserve composite uniqueness and test both permitted and denied lookups.

### Further reading

- [OWASP — Database security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)
- [OWASP — Input validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-33-39"></a>

## 33.39–43  Patching, production access and safe file delivery

A production support team must be able to explain who changed what, under which authority and how service and data were protected.

### How do you prioritize vulnerability remediation?

**Syllabus**  33.39  Security patching · 33.40  Vulnerability management processes

Use the approved asset inventory and vendor advisories to identify affected deployed versions. Assign accountable owners. Prioritize according to credible threat information, exposure, business criticality, available controls and recovery risk. Follow approved timelines. Document any exception with compensating controls, an expiry and a decision owner.

Test the vendor-supported patch against integration, recovery and latency requirements. Roll out progressively, verify effective running versions including standbys and retire old deployment artifacts under policy. A successful package installation may leave a vulnerable process running until a controlled restart.

**Interview follow-up**  What evidence closes remediation work?

Affected inventory, tested fix, actual deployment and restart evidence, supported verification result, exception status and operational sign-off.

### How do you control privileged production work?

**Syllabus**  33.41  Audit trails · 33.42  Production access management

Prefer named, time-limited access with approved purpose, least privilege and reviewable logs. Capture actor, target, action, approval, before and after state and outcome. Protect audit records against alteration and restrict who can view them. For break-glass use, verify expiry, review actions and reconcile state afterward.

**Interview follow-up**  Why separate deployment and approval identities?

It makes independent review enforceable and improves attribution when a high-impact action is disputed.

### How do you transfer a sensitive allocation file?

**Syllabus**  33.43  Secure file transfers

Use an approved managed transfer service or SFTP with verified host identity and scoped keys. Restrict destination and sender, upload under a temporary name, verify integrity and signed or independently authenticated control totals, then publish atomically where supported. Track date, version, receipt and processing separately. Retain or dispose of copies under policy.

**A transfer is complete only when the downstream result is known.** For batch B17, compare the expected record count, approved control totals, delivery identifier and business date. If delivery succeeds but the recipient’s processing acknowledgement times out, obtain a status check against B17 before sending anything again. The second transmission could create a duplicate allocation. Agree how corrections are versioned, which channel is trusted for acknowledgement and when partial deliveries become visible to the importer.

**Interview follow-up**  What if the host key changes unexpectedly?

Stop the transfer, verify approved rotation through an independent trusted channel and update the managed trust record only after confirmation.

### Quick revision

Close the control loop with actual runtime evidence, attributable access and verified receipt.

### Solved practice

**The remote file exists but the recipient reports half the rows. What now?**

Hint — Separate upload, publication and ingestion.

**Solution**  Hold dependent processing, compare transfer completion, manifest, file length and parsed rows. Resolve truncation or parser rejection before a versioned, deduplicated resend.

### Further reading

- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST — Incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP — Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

<a id="ch-33-44"></a>

## 33.44–46  Security escalation on a trading desk

An unauthorized visibility report can create confidentiality and trading-integrity concerns at once. Coordinate with security and business control from the first credible signal.

### How do you respond to cross-account order visibility?

**Syllabus**  33.44  Security incident escalation · 33.45  Trading application security controls

Record the minimum facts, affected action, reporter and time. Limit further exposure under the incident plan, preserve restricted audit and policy history and alert security, service ownership and trading control. Verify whether access was display-only or permitted order submission, amendment or cancellation. Use authorized test accounts for reproduction.

Compare identity mapping, tenant filters, recent grants, approvals and deployment changes. If unauthorized instructions may have reached a broker, trace their external state through the authorized desk. Restore only after positive and negative entitlement tests, independent approval and review of outstanding effects.

**Choose the first containment step.** If a report is visible to the wrong desk, restrict that sharing path and preserve the original permissions and access history through the incident team. Avoid redistributing the report to demonstrate the problem. Distinguish eligible recipients, people who could reach the file, recorded views and confirmed exports. Each population answers a different impact question. If evidence is incomplete, report that uncertainty explicitly and identify who can authorize reopening, external communication and any required notification.

**Interview follow-up**  Would you send the reporter another account’s screenshot to confirm?

No. Use approved reference IDs and secure internal investigation. Avoid widening the exposure.

### What privacy and regulatory principles belong in the response?

**Syllabus**  33.46  Regulatory and privacy principles

Identify the data, affected people and jurisdictions through responsible teams. Apply purpose limitation, minimization, controlled access, retention schedules and applicable preservation holds. Route decisions about notices, timing and recipients to designated privacy, legal and compliance owners. Requirements depend on jurisdiction, data and contractual obligations.

Trading controls can include authorization, pre-trade limits, change approval, exception monitoring and durable evidence. State which controls your role verifies and which decisions belong to governance owners.

**Interview follow-up**  How would you communicate before the investigation is complete?

Acknowledge the report, describe approved protective action and next update time, and avoid speculating on affected parties or legal conclusions.

### Quick revision

Contain, preserve, escalate and prove both entitlement boundaries and outstanding financial state.

### Solved practice

**A user briefly saw an unassigned account after role migration. Why is removing the menu item insufficient?**

Hint — Authorization must survive alternate access paths.

**Solution**  Validate server and database enforcement, revoke obsolete sessions and verify direct workflow denial with test identities. Review activity during the window and route evidence to the incident owner.

### Further reading

- [NIST — Incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [NIST — Privacy Framework](https://www.nist.gov/privacy-framework)
- [SEC / Market access controls](https://www.sec.gov/rules-regulations/staff-guidance/trading-markets-frequently-asked-questions/divisionsmarketregfaq-0)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)

# Subject 34  /  Data Structures and Coding Fundamentals

---

<a id="ch-34-01"></a>

## 34.01–05  Reasoning about algorithms and complexity

An algorithm is a finite procedure with specified inputs, outputs and conditions for correctness. Start by defining the unit of work and the invariant that should remain true.

### How would you compare two duplicate detectors?

**Syllabus**  34.01  Algorithms · 34.02  Time complexity · 34.03  Space complexity

For n execution reports, pairwise comparison examines up to n(n−1)/2 pairs. A set of previously seen scoped identities needs one expected constant-time lookup per report. Before each step the set represents exactly the distinct identifiers in the processed prefix. This invariant explains why the next repeat is detected.

Time complexity describes growth of work. Auxiliary space measures extra memory beyond input and required output. The set uses O(u) space for u distinct keys. If input is already sorted by that key, adjacent comparison needs constant extra state. Sorting unsorted input moves cost elsewhere.

**Interview follow-up**  What happens if input is too large for memory?

Partition by a stable key into bounded external storage or use an external sort and streaming scan. Account for disk, skew, ordering and recovery.

### What does Big O actually promise?

**Syllabus**  34.04  Big O notation · 34.05  Best, average and worst cases

Big O is an asymptotic upper bound, not a measured duration or a synonym for worst case. State the case being bounded. Theta describes a tight growth rate. Linear search has constant best-case work, linear worst-case work and about half a list of comparisons on a uniformly placed successful target. Average-case claims require an input model.

Amortized cost spreads occasional expensive operations over a sequence. A dynamic array append may resize and copy O(n) entries while remaining amortized O(1). That occasional spike can still matter on a latency-sensitive path.

**Quantify the crossover.** Checking every pair among 1,000 distinct executions requires 1,000 × 999 ÷ 2 = 499,500 comparisons. A hash-based pass performs about 1,000 lookups and inserts but retains each unique key. If two identical executions occur first and the task is only to detect the existence of a repeat, both approaches can exit early. If the task is to list every conflict, early exit is incorrect. Define the output contract before comparing best-case time.

**Interview follow-up**  Which is faster for 12 entries, a scan or an index?

Measure. Contiguous scans and low setup cost can outweigh fewer comparisons. Include how often the index is rebuilt.

### Quick revision

State input size, invariant, case assumptions, total work and additional space.

### Solved practice

**For 10,000 unique fills, how many pairs does a full nested comparison inspect?**

Hint — Use n(n−1)/2.

**Solution**  49,995,000 pairs. A set version processes 10,000 input records with expected constant lookup and insertion per record, at the cost of storing 10,000 identities.

### Further reading

- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [Python / Tutorial](https://docs.python.org/3/tutorial/)

---

<a id="ch-34-06"></a>

## 34.06–11  Choosing sequential storage

The correct representation follows access patterns. A queue of pending reports and a table of fixed-position fields need different operations.

### How do arrays, strings and linked lists differ?

**Syllabus**  34.06  Arrays · 34.07  Strings · 34.08  Linked lists

Arrays support constant-time indexed access and good locality. Inserting near the front usually shifts O(n) elements. Python lists are dynamic arrays of references. Python strings are immutable Unicode sequences. Repeated concatenation can copy growing prefixes, so collect parts and join. Byte-oriented protocols require encoded byte lengths rather than character counts.

A linked list stores nodes and links. Given the correct node and required neighboring links, insertion or deletion can be constant time. Finding the node generally costs linear time. Extra references and poor cache locality matter. A doubly linked order queue plus ID-to-node index can support fast cancels while preserving FIFO.

| Operation | Array-backed list | Linked representation |
|---|---|---|
| Locate the item at index i | Direct positional access | Traverse from a known node |
| Remove the first item | Usually shifts remaining references | Move the head when available |
| Remove an arbitrary known entry | May shift a suffix | Constant time with a doubly linked node and valid neighbors |

For a cancellation by order ID, “linked-list deletion is constant time” omits the lookup. Pair an ID index with references to queue nodes for fast removal. Update both structures on every cancellation and full fill. A stale reference can silently corrupt queue priority.

**Interview follow-up**  Why can deleting a known item still be slow in a singly linked list?

To unlink a general node you also need its predecessor, which may require a traversal.

### When do you choose a stack, queue or deque?

**Syllabus**  34.09  Stacks · 34.10  Queues · 34.11  Deques

A stack is last-in first-out, useful for nested expressions, depth-first traversal and undo. A queue is first-in first-out, useful for ordered work. A deque supports efficient insertion and removal at both ends. Python list append and pop at the end suit a stack. Repeated list pop at index zero shifts survivors.

~~~python
from collections import deque
pending = deque(["K1", "K2"])
pending.append("K3")
assert pending.popleft() == "K1"
assert list(pending) == ["K2", "K3"]
~~~

A bounded deque automatically discards from the opposite end when full. That can suit recent telemetry but silently loses work in an order queue. Use explicit admission and backpressure for obligations.

**Interview follow-up**  Does FIFO guarantee completion order with multiple workers?

No. Arrival order can be preserved at dispatch while completions race. Serialize by key or use versioned results.

### Quick revision

Compare lookup, insertion, deletion, memory locality and overflow behavior.

### Solved practice

**A decoder checks frame length using decoded text. What fails with a multibyte character?**

Hint — Count bytes after the negotiated encoding.

**Solution**  A code point can occupy several bytes. Compute length on actual protocol bytes and validate field boundaries before decoding permitted text.

### Further reading

- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)

---

<a id="ch-34-12"></a>

## 34.12–19  Indexing identities, prices and dependencies

One structure rarely serves every operation. Combine an identity index with price priority or a relationship graph when requirements differ.

### When would you choose a hash table or a set?

**Syllabus**  34.12  Hash tables · 34.13  Sets

A hash table maps a key to a bucket or probe sequence and uses equality to distinguish entries. With suitable distribution and resizing, expected lookup and insertion are O(1), with O(n) pathological operations. A set records membership. A map associates a value, count or original payload with each key.

Use immutable composite keys such as (session epoch, counterparty, execution ID) under the agreed uniqueness rules. A set cannot tell whether a repeated ID contains different economics. Keep normalized values for comparison where conflicts matter.

**Interview follow-up**  How would you bound a long-running deduplication table?

Retain durable identities through the maximum supported replay and correction horizon. Archive with a defined recovery lookup rather than silently dropping old keys.

### What does a search tree provide?

**Syllabus**  34.14  Trees · 34.15  Binary trees · 34.16  Binary search trees

A rooted tree has a unique parent path for each non-root node. A binary tree limits each node to two children. A binary search tree orders keys relative to each node, with an explicit tie rule. Lookup follows one root-to-leaf path, costing O(height). Balanced trees offer logarithmic height. Ordered insertion into a plain tree can create a linear chain.

An in-order traversal emits sorted keys. A balanced price tree supports range scans and the next eligible price, while a hash map is better suited to direct ID lookup.

**Interview follow-up**  Why is any binary tree insufficient for binary search?

The child count does not establish the ordering invariant needed to discard a whole subtree.

### When would you choose a heap or a graph?

**Syllabus**  34.17  Heaps · 34.18  Priority queues · 34.19  Graphs

A binary min-heap keeps a parent no greater than either child. It exposes the smallest item in O(1), inserts and removes the minimum in O(log n) and can be built bottom-up in O(n). A priority queue is the abstract interface. A heap implements it without globally sorting all entries. Add arrival sequence as a tie-breaker.

A graph models arbitrary edges, shared dependencies and cycles. An adjacency list stores O(V+E) elements for V vertices and E edges. A dependency matrix takes O(V²) but offers direct edge checks. Use a graph for service impact, not a tree that duplicates shared providers.

**Design two queries against the same data.** For the best bid only, a heap keyed by negative price and arrival sequence returns the highest price and earliest arrival. For the total resting quantity at each price, maintain a separate price-level aggregate. A cancellation must update the aggregate and remove or invalidate the order. With lazy removal, pop invalid entries whenever they reach the root and bound accumulated stale entries. A heap’s internal array is only partially ordered. Reading its first five elements does not produce the five best valid orders.

**Interview follow-up**  How do you cancel a non-root heap item efficiently?

Maintain an index with heap updates or mark entries stale and skip them on pop. Bound stale growth and rebuild when needed.

### Quick revision

Select by required invariant. Direct lookup, ordered range, highest priority and dependency reachability are different needs.

### Solved practice

**Bids A and B both arrive at 101, then C arrives at 102. Give the min-heap keys.**

Hint — Higher bid first and FIFO within price.

**Solution**  Use (−101,1,A), (−101,2,B), (−102,3,C). Pop C, A, B. Represent prices in exact ticks.

### Further reading

- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [Python — Heap queues](https://docs.python.org/3/library/heapq.html)
- [Python — Collections](https://docs.python.org/3/library/collections.html)

---

<a id="ch-34-20"></a>

## 34.20–24  Search boundaries and elementary sorts

Ask whether input is sorted, whether ties matter and how often the collection changes before proposing binary search.

### How do you find the first sequence at least as large as a target?

**Syllabus**  34.20  Linear search · 34.21  Binary search

Linear search works without ordering and can stop at a first match. Binary search over sorted random-access input halves the remaining interval. Maintain a half-open interval [lo, hi) with eliminated left values smaller than the target and eliminated right values at least the target.

~~~python
def lower_bound(a, x):
    lo, hi = 0, len(a)
    while lo < hi:
        mid = (lo + hi) // 2
        if a[mid] < x:
            lo = mid + 1
        else:
            hi = mid
    return lo

assert lower_bound([7, 9, 9, 12], 9) == 1
assert lower_bound([], 4) == 0
assert lower_bound([7], 8) == 1
~~~

This finds an insertion point in O(log n) comparisons and O(1) auxiliary space. Check the index and equality before claiming membership. Inserting into a Python list still costs O(n) in the worst case.

**Interview follow-up**  Why use hi = mid when equal?

The midpoint could be the first eligible position. Keep it as a possible boundary while checking earlier duplicates.

### How do bubble, selection and insertion sort move work?

**Syllabus**  34.22  Bubble sort · 34.23  Selection sort · 34.24  Insertion sort

| Algorithm | Invariant after each pass | Performance and trade-off |
|---|---|---|
| Bubble | Adjacent swaps settle a largest remaining value at the end | O(n²) worst, O(n) best with early stop, stable with strict comparisons |
| Selection | Place the next smallest value at the front | O(n²) comparisons even when sorted, few swaps, usually unstable |
| Insertion | Prefix remains sorted as next item moves into place | O(n²) worst, O(n) on sorted input, stable if equals retain order |

For [3,1,2], insertion places 1 before 3 and then 2 between them. Movement tracks inversions, making nearly sorted small batches attractive. All three standard in-place variants use constant auxiliary storage.

**Trace a tied input.** Begin with A at 3, B at 3 and C at 1. Selection sort swapping the minimum into the first slot produces C, B, A. The price ordering is correct and the original order of the two 3s is lost. Insertion sort moving only strictly larger keys gives C, A, B. Adjacent swaps only on a strict inversion also preserve ties. In a trading example, establish whether the input already represents valid time priority before relying on stability.

**Interview follow-up**  Why can selection sort reorder ties?

Swapping a minimum from the end can move an earlier equal value past another equal value.

### Quick revision

Prove the discarded interval or completed prefix. Include the cost of preparing sorted input.

### Solved practice

**Find the half-open range containing 9 in [7,9,9,12].**

Hint — Use lower bounds for 9 and a strict upper bound.

**Solution**  The first value at least 9 is index 1 and the first greater is 3. The range [1,3) contains two entries. For generic keys use a true upper-bound operation.

### Further reading

- [Python — Binary search](https://docs.python.org/3/library/bisect.html)
- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)

---

<a id="ch-34-25"></a>

## 34.25–29  Efficient sorting, stability and recursion

A sort can produce the right prices and the wrong queue order. Clarify the tie rule before analyzing speed.

### How do merge sort, quicksort and heapsort compare?

**Syllabus**  34.25  Merge sort · 34.26  Quick sort · 34.27  Heap sort · 34.28  Stable sorting

Merge sort splits, recursively sorts halves and merges ordered heads. Taking the left item first on equality preserves stability. Each level processes n items over logarithmic levels. Array implementations typically need O(n) temporary storage. External sorting uses bounded sorted runs and a multiway merge.

Quicksort partitions around a pivot and recursively sorts the sides. Balanced partitions give O(n log n), repeated extreme pivots O(n²). Randomized pivot selection helps expected behavior. Three-way partitioning handles many equal keys. Ordinary in-place versions are unstable.

Heapsort builds a heap then repeatedly exchanges the extreme value with the end of the active region and restores the heap. It offers O(n log n) worst-case work and constant auxiliary array storage with iterative sift-down, but usually lacks stability. Python’s built-in sort is stable. An explicit sequence tie-breaker is safer when input arrival order is not authoritative.

**Interview follow-up**  Does stable sorting by exchange timestamp solve simultaneous events?

Only if input order already represents the intended tie rule. Use venue sequence or a documented deterministic key.

### How do you reason about recursive space?

**Syllabus**  34.29  Recursion

Identify a base case, a smaller subproblem and the maximum simultaneous call depth. Merge sort has logarithmic depth for balanced splits. A skewed quicksort or chain-shaped tree can require linear depth. Each frame consumes stack, even when overall work is modest. Use an explicit stack for deep or untrusted input.

**Trace the recurrence.** A balanced merge sort on eight values splits into two groups of four, four of two and eight singletons. Merging touches roughly eight elements at each of three levels, giving the n log n pattern. In a poor quicksort partition, the pivot repeatedly leaves one side empty. The remaining subproblem sizes are seven, six, five and so on. Their sum grows quadratically. Recursing on the smaller side and looping over the larger can bound stack growth without correcting the quadratic comparison count.

**Interview follow-up**  Why does merge sort use more than O(log n) extra memory on arrays?

Call depth counts frames only. The merge buffer can hold O(n) elements.

### Quick revision

Compare worst-case work, temporary storage, tie handling and depth under adversarial input shapes.

### Solved practice

**You have two pre-sorted 5 GB feeds and 256 MB memory. Which approach fits?**

Hint — Avoid re-sorting an already ordered stream.

**Solution**  Read bounded buffers, compare current heads and emit the smaller key with a deterministic source and sequence tie rule. Time is linear in total rows and auxiliary memory is bounded by buffers.

### Further reading

- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [Python — Sorting techniques](https://docs.python.org/3/howto/sorting.html)
- [Python — Heap queues](https://docs.python.org/3/library/heapq.html)

---

<a id="ch-34-30"></a>

## 34.30–33  Two pointers, rolling windows and prefix queries

Reuse the part of the answer that remains valid when an interval moves.

### When can a pointer advance without looking back?

**Syllabus**  34.30  Two-pointer techniques · 34.31  Sliding window

On sorted [2,4,7,10] with pair target 11, compare 2+10. The sum is too high, so even the smallest left value cannot pair with 10. Move the right pointer. Now 2+7 is too small, advance left, then 4+7 succeeds. Each pointer moves at most n times. Sorting cost must be included when input is unordered.

A sliding window maintains statistics over a contiguous segment. Add the entering value and remove the leaving value. A fixed-width mean works with signed numbers. A variable window that shrinks whenever its sum is too large needs a monotonicity argument, which negative entries can invalidate.

**Interview follow-up**  How do you implement a five-minute moving count?

Keep ordered timestamps in a deque. Evict records outside the agreed boundary at each arrival. Define late-event handling and how the count changes during periods with no arrivals.

### When are prefix sums or frequency maps better?

**Syllabus**  34.32  Prefix sums · 34.33  Frequency maps

For values [3,−2,7], store prefixes [0,3,1,8]. The sum over [1,3) is 8−3 = 5. O(n) preprocessing and storage give O(1) static range sums. Frequent edits invalidate later prefixes. A running frequency map tracks counts by key and can find a target subarray sum by counting prior prefixes equal to current sum minus target.

Initialize count of zero prefix to one, query before incrementing the current prefix and retain multiplicity. This handles negative values and repeated zeros in expected linear time.

**Signed quantities change the method.** For deltas +5, −3, +2 and +4, the prefix array including the initial zero is 0, 5, 2, 4, 8. The sum of the second through fourth events is 8 − 5 = 3. For a target sum of 4, the prefix at event three matches the initial zero plus four. At event four, the earlier prefix 4 gives another valid interval. Count occurrences of the earlier prefix before inserting the current one. Negative deltas invalidate a two-pointer rule that assumes extending a window can only increase its sum.

**Interview follow-up**  Why would a set undercount zero-sum ranges?

Equal prefixes at different positions yield distinct intervals. A set forgets how many starting points exist.

### Quick revision

Advance only when the discarded options are provably irrelevant. Use a frequency map when multiplicity matters.

### Solved practice

**How many zero-sum subarrays exist in [1,−1,1,−1]?**

Hint — Count equal-prefix pairs.

**Solution**  Prefixes are 0,1,0,1,0. Three zeros yield three pairs and two ones yield one pair. Total four.

**For a 10-unit window (t−10,t], process 1, 10, 11 and 21. Give counts and maximum storage.**

Hint — Evict every timestamp at or before the excluded boundary before appending.

**Solution**  Counts are 1, 2, 2, 1. At 11 discard 1, at 21 discard both 10 and 11. Peak live storage is two entries.

### Five-stage interview · A sliding window for order bursts

Try each question aloud before checking the reasoning. Related practice is in Project 17.

#### 1. How do you count events in the last 1,000 ms after each arrival?

For nondecreasing event times, maintain a deque of timestamps in the interval (t−1000,t]. Remove expired timestamps from the front, append the new one at the back and return the length. State the boundary convention before writing code.

#### 2. For 0, 500, 999, 1000 and 1000 ms, which counts should appear?

The counts are 1, 2, 3, 3 and 4. At the first 1000, the event at 0 is exactly on the excluded boundary and leaves. The second event at 1000 is distinct and remains. Deduplicate delivery IDs separately if required.

#### 3. Why is the total work linear when eviction uses a loop?

Every timestamp is appended once and removed at most once. Across n arrivals there are at most n removals, so total deque work is O(n). A single burst expiration can still cost O(k). Memory is O(k) for peak live events, potentially O(n).

#### 4. An event at 300 arrives after 1500. Does the deque remain correct?

Appending out of order breaks the sorted-front invariant. Specify event time versus receipt time. Buffer up to a defined lateness watermark, correct earlier results with an ordered structure or classify late events separately. An unbounded wait prevents timely alerts.

#### 5. Would per-second counters be cheaper?

They bound state and simplify aggregation but fixed buckets can split a burst at their boundary. Smaller sub-buckets trade accuracy for memory. For an enforceable hard limit, prove a conservative bound or retain the exact ordered events and test equality, duplicates and idle gaps.

### Further reading

- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)

---

<a id="ch-34-34"></a>

## 34.34–37  Traversals, greedy choices and dynamic programming

Model the problem before choosing a technique. Discovering reachable services, minimizing hops and minimizing cost are separate objectives.

### How do BFS and DFS handle a shared dependency?

**Syllabus**  34.34  Breadth-first search · 34.35  Depth-first search

Breadth-first search uses a FIFO frontier and visits vertices in increasing edge distance. Mark on discovery to avoid repeated queueing. In an unweighted graph the first discovered route gives a shortest hop count. Depth-first search follows one branch before backtracking using recursion or a stack. Mark visiting and finished states separately to detect a back edge in a directed graph.

For gateway → risk, gateway → ledger, risk → identity and ledger → identity, BFS discovers identity at distance two and processes it once. For impact of identity loss, traverse reversed dependency edges. Both traversals take O(V+E) with adjacency lists and O(V) auxiliary state.

**A shared child is not necessarily a cycle.** A depends on B and C, both of which depend on D. A breadth-first traversal from A reaches B and C one edge away and D two edges away. Mark nodes when enqueued to avoid scheduling D twice. For deployment, a postorder depth-first traversal can place D before B and C and both before A. Distinguish a node on the current recursion path from one completely explored. Adding an edge from D back to A creates a genuine cycle.

**Interview follow-up**  Would BFS find the lowest-latency route?

Only when edge costs are effectively equal. With nonnegative unequal weights use a suitable weighted shortest-path algorithm.

### When does greedy reasoning fail?

**Syllabus**  34.36  Greedy algorithms · 34.37  Dynamic programming fundamentals

A greedy algorithm commits to a locally preferred step. For the maximum count of nonoverlapping intervals, replacing an optimal first interval with an earlier-finishing one leaves at least as much room for the rest. Such an exchange argument matters more than intuition.

For quantity 6 with allowed chunks 1, 3 and 4, largest-first gives 4+1+1 while 3+3 uses fewer chunks. Dynamic programming defines dp[0]=0 and dp[x]=1+min(dp[x−c]) over feasible chunks. Fill increasing x, retaining unreachable states as infinity. Time O(target × choices), space O(target). Retain the winning choice to reconstruct the sequence.

**Walk the table aloud.** For targets 0 through 6 the minimum counts are 0, 1, 2, 1, 1, 2, 2. At target 6 the candidates come from balances 5, 3 and 2, each with one extra chunk. Their resulting counts are 3, 2 and 3. Select the middle option, then follow its predecessor to recover 3 + 3. Now remove size 1. Targets 1, 2 and 5 become unreachable. A default count of zero for those states would make invalid solutions look cheapest.

**Interview follow-up**  Why call this pseudo-polynomial?

Work grows with numeric target value. The number of digits needed to encode that value grows far more slowly.

### Quick revision

Choose a traversal by the required order and require a proof or counterexample for local decisions.

### Solved practice

**With chunk sizes 3 and 4, compute minimum chunks for 8 and identify unreachable small values.**

Hint — Build the table from zero.

**Solution**  For 0 through 8 the counts are 0,∞,∞,1,1,∞,2,2,2. Eight is 4+4. Returning zero for an unreachable amount would imply free progress.

### Further reading

- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [Python — Collections](https://docs.python.org/3/library/collections.html)

---

<a id="ch-34-38"></a>

## 34.38–40  Presenting a correct solution under pressure

Treat constraints, tests and complexity as part of the answer. An interviewer should be able to tell what would make your solution invalid.

### Which tests expose incorrect trading algorithms?

**Syllabus**  34.38  Edge cases · 34.39  Testing coding solutions

Cover empty input, one element, all equal, out-of-order, duplicate, conflicting, boundary and very large inputs. Include repeated IDs in separate sessions, an explicit correction and an old replay. Test exact deadlines and a missing terminal event. Use small hand-computable examples before randomized comparisons against a slow reference.

A useful property for a merge is that output is sorted and its multiset equals the sum of inputs. A heap must preserve price priority and arrival ties. A ledger must not change on identical replay. Check that an invalid input fails visibly without partially publishing results.

**Use a slow reference to test a fast algorithm.** For a rolling average, calculate every complete window directly on a small input, then compare the sequence with the queue-based implementation. Repeat for width one, full length, a width longer than the input, repeated values and alternating signs. The result count for positive width w is max(0, n − w + 1). A correct count with wrong values often means an outgoing element was subtracted at the wrong time. Test the invalid-width policy separately.

**Interview follow-up**  Why test malformed records in a performance exercise?

An exception path can accidentally store every failed line, leak sensitive text or stop a long-running scan. Measure memory with realistic bad-record rates.

### How would you explain your solution in two minutes?

**Syllabus**  34.40  Explaining solutions during interviews

Restate inputs, ordering, tie handling and desired output. Give the obvious baseline and name its bottleneck. Introduce the invariant and trace one example. Write the smallest correct implementation, test an edge case and state expected and worst-case resources. End with what you would change for streaming, skew or durable recovery.

> For duplicate fills I keep the first normalized payload for each scoped ID. At each step the map contains exactly the first observations of the prefix. An equal repeat is classified separately from a conflicting repeat. Expected time is linear, storage grows with distinct IDs and restart safety needs persistent state.

**Interview follow-up**  What if you discover a mistake while explaining?

Name the failing input, state which invariant it breaks, correct the smallest relevant step and retrace both the failure and the original example.

### Quick revision

Make correctness observable through an invariant, a trace, a boundary test and honest complexity.

### Solved practice

**An algorithm streams events but remembers every ID forever. Is it constant-space?**

Hint — Distinguish bounded input buffering from retained state.

**Solution**  No. State grows with distinct identities. Declare the replay horizon, spill to durable storage or partition externally without losing the required duplicate guarantees.

### Further reading

- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)

---

<a id="ch-34-lab"></a>

## 34.lab  Ten trading coding problems with executable solutions

Download trading_algorithms.py. Predict each assertion, implement the functions independently, then compare behavior and complexity. Inputs are synthetic and prices are integer ticks.

### How do you separate exact duplicates from conflicting executions?

**Syllabus**  Find duplicate executions.

The repeats function keeps the first normalized quantity for each scoped identity. E1 at 4, 4, 5 gives one duplicate and one conflict. Use the complete economic tuple in a real ledger. Expected O(n) time, O(u) key space plus output.

**Practice file**  trading_algorithms.py

~~~python
"""Ten interview exercises. Python 3.9+, standard library, synthetic input."""
from collections import Counter, deque
from heapq import heappop, heappush, merge, nlargest

def repeats(events):
    seen, duplicate, conflict = {}, [], []
    for key, qty in events:
        if key in seen:
            (duplicate if seen[key] == qty else conflict).append(key)
        else:
            seen[key] = qty
    return duplicate, conflict

def gaps(nums, start):
    for x in nums:  # sorted in one sequence epoch
        if x > start:
            yield start, x - 1
        start = max(start, x + 1)

def best_bids(rows):
    book = []
    for seq, (price_ticks, ident) in enumerate(rows):
        heappush(book, (-price_ticks, seq, ident))
    while book:
        yield heappop(book)[2]

def rolling(values, width):
    if width <= 0:
        raise ValueError("positive width required")
    window, total = deque(), 0
    for x in values:
        window.append(x)
        total += x
        if len(window) > width:
            total -= window.popleft()
        if len(window) == width:
            yield total / width

def unmatched(internal, broker):
    # Use hashable normalized tuples. Preserve multiplicity on both sides.
    left, right = Counter(internal), Counter(broker)
    return left - right, right - left

def combine(*streams):
    return merge(*streams)  # each row is (time, source, sequence)

def leaders(rows, k):
    volume = Counter()
    for symbol, qty in rows:
        volume[symbol] += qty
    return nlargest(k, volume.items(), key=lambda x: x[1])

def depth(orders):
    bids = Counter()
    for price, qty in orders:
        bids[price] += qty
    total = 0
    for price in sorted(bids, reverse=True):
        total += bids[price]
        yield price, bids[price], total

def slow(rows, deadline):
    for key, elapsed in rows:  # None means deadline already passed
        if elapsed is None or elapsed > deadline:
            yield key

def scan(lines):
    counts = Counter()
    for line in lines:
        fields = line.split()
        if len(fields) != 3 or fields[1] not in ("OK", "ERROR"):
            counts["invalid"] += 1
        else:
            counts[fields[1]] += 1
    return counts

if __name__ == "__main__":
    assert repeats([("E1",4),("E1",4),("E1",5)]) == (["E1"],["E1"])
    assert list(gaps([7,7,10,13],7)) == [(8,9),(11,12)]
    assert list(best_bids([(20,"A"),(21,"B"),(21,"C")])) == ["B","C","A"]
    assert list(rolling([2,4,9,5],3)) == [5,6]
    assert not list(rolling([1],2))
    x = ("E1","BUY",10)
    assert unmatched([x,x],[x]) == (Counter({x:1}),Counter())
    assert list(combine([(1,"A",1),(3,"A",2)],[(1,"B",1)])) == [
        (1,"A",1),(1,"B",1),(3,"A",2)]
    assert leaders([("B",4),("A",5),("B",3)],1) == [("B",7)]
    assert list(depth([(100,5),(99,2),(100,6)])) == [(100,11,11),(99,2,13)]
    assert list(slow([("A",250),("B",251),("C",None)],250)) == ["B","C"]
    assert scan(iter(["1 OK K1","2 ERROR K2","bad"])) == {
        "OK":1,"ERROR":1,"invalid":1}
    print("10 trading problems passed")
~~~

**Interview follow-up**  What if one record is a correction?

Use its explicit event identity and reference to the original. A correction is a new lifecycle operation.

### How do you find missing sequence intervals?

**Syllabus**  Find missing sequence numbers.

Maintain the next expected number within one ordered epoch. For 7,7,10,13 starting at 7, emit [8,9] and [11,12]. The maximum prevents a repeat from moving progress backward. Processing is O(n) with constant working state and lazy output, even for huge gaps.

**Interview follow-up**  What if 8 arrives later?

The fixture assumes sorted input. In a live receiver record provisional gaps and close them during bounded reorder or recovery.

### How do you maintain order priority?

**Syllabus**  Maintain a priority queue of orders.

Push negative bid ticks, unique arrival sequence and ID into a min-heap. Better bids come first and sequence breaks ties. A at 20, B and C at 21 produce B,C,A. Each insertion and removal costs O(log n). Active state is O(n).

**Interview follow-up**  How would asks differ?

Use positive price ticks so the lowest price wins. Preserve the same tie rule for a price-time venue.

### How do you compute a rolling mean?

**Syllabus**  Calculate a rolling average.

Maintain a deque and sum of the last w values. Append, subtract any evicted value and emit only when full. With width 3, [2,4,9,5] yields 5 then 6. O(n) time and O(w) storage. This is a simple mean, not volume weighted.

**Interview follow-up**  Why reject zero width?

No observation population exists and the divisor is invalid. Define warm-up behavior separately.

### How do you match trades without losing duplicates?

**Syllabus**  Match trades.

Normalize identity, side, quantity and economics into hashable tuples. Count multiplicity on each side and subtract both ways. Two internal copies and one external leave one internal-only copy. Expected O(n+m) time and space proportional to distinct keys.

**Interview follow-up**  When is this insufficient?

Partial allocations and corrections can require explicit one-to-many linkage and economic tolerance rules. Do not force ambiguous matches.

### How do you merge sorted execution streams?

**Syllabus**  Merge sorted execution streams.

Keep one next record from each sorted input. Emit the least key and advance only that source. heapq.merge does this lazily. With N total records and k streams the usual bound is O(N log k) for k at least two and O(k) frontier space. Use a deterministic tie order.

**Interview follow-up**  What if a source stalls indefinitely?

Choose a watermark and lateness policy. Strict global order can require waiting. If completeness is uncertain, mark the output provisional.

### How do you find the top traded instruments?

**Syllabus**  Find top traded instruments.

Aggregate executed quantity by symbol before choosing k leaders. B trades 4 and 3, A trades 5, so B leads on volume even though no individual B print is largest. Expected O(n) aggregation and O(u log k) bounded selection for small k greater than one. Define the tie contract.

**Interview follow-up**  What if the metric is traded value?

Normalize quantity, price multiplier and currency conversion at an agreed as-of time. Ranking raw quantities across products may mislead.

### How do you calculate cumulative book depth?

**Syllabus**  Calculate order book depth.

Group live bid quantities by tick, sort prices descending and accumulate. Bids of 5 and 6 at 100 and 2 at 99 yield depth 11 then 13. Expected O(n + p log p) for p distinct prices. This fixture consumes a snapshot. Apply cancellations and modifications before aggregating events.

**Interview follow-up**  Why can total displayed quantity overstate available liquidity?

Concurrent cancels, queue priority, access restrictions and venue rules change executable size.

### How do you detect abnormal latency including timeouts?

**Syllabus**  Detect abnormal latency.

Compare completed durations to the fictional 250 ms deadline and include requests whose deadline has elapsed without a result. For 250, 251 and overdue, only the latter two breach a strict greater-than rule. O(n) time and constant working space. The fixture represents overdue by None.

**Interview follow-up**  Why exclude still-open requests younger than 250 ms?

Their deadline has not elapsed. Track age separately so they become eligible once due.

### How do you process a large log file efficiently?

**Syllabus**  Process a large log file efficiently.

Pass an open file iterator to scan, parse one line at a time and count only a bounded set of statuses. Increment an invalid count instead of retaining malformed lines. Work is linear in input bytes. Memory includes the longest line and parser buffers. Limit record length in a hardened reader.

**Interview follow-up**  How would you verify no lines disappeared?

Compare successful, failed and malformed counts with input totals and record file identity, rotation boundary and durable checkpoints.

### Quick revision

Name input assumptions for every solution and test the cases that violate them.

### Solved practice

**Run the ten examples. Change the second B bid to a lower tick than A. Predict the ordering for A=20, B=19, C=21.**

Hint — Inspect the negated priority and update the fixture assertion.

**Solution**  C, A, B. The original tie assertion should fail until updated. Add a separate equal-price case to retain coverage of FIFO.

**For each of the ten functions, identify one invalid assumption you would test on real data.**

Hint — Use the follow-up questions as a checklist.

**Solution**  Check execution scope, epoch and reorder, cancellations, warm-up, one-to-many matching, late streams, turnover units, stale levels, pending deadlines and malformed records respectively. Document expected behavior before extending code.

### Further reading

- [MIT — Introduction to algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/)
- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [Python — Heap queues](https://docs.python.org/3/library/heapq.html)
- [Python — Sorting techniques](https://docs.python.org/3/howto/sorting.html)

# Subject 35  /  Client Implementation and Onboarding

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

# Subject 36  /  Jira, Salesforce and Support Tools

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

# Subject 37  /  Resume and Project Preparation

---

<a id="ch-37-01"></a>

## 37.01–04  A résumé walkthrough that invites useful follow-ups

Build a short account of your progression rather than reading each bullet aloud. Treat every first-person example in this subject as rehearsal language to verify before use.

### How should the first minute sound?

**Syllabus**  37.01  Resume walkthrough · 37.02  Professional introduction

Open with the role and domain you can substantiate. Explain the users you help, one recurring responsibility, one concrete contribution and why the target role follows. Select a technical example that can withstand three follow-ups. Keep an abbreviated version for an interviewer who interrupts early.

A résumé walkthrough follows the sequence of work and changes in scope. A professional introduction selects relevant evidence for this job. Both should agree on dates, responsibilities and authority. Chapter 37.lab provides seven scripts to adapt.

**Interview follow-up**  What if the interviewer says “I have read the résumé”?

Move directly to the strongest relevant decision, the constraint and your contribution. Ask whether they want the technical recovery or client coordination detail.

### What makes progression credible without a promotion?

**Syllabus**  37.03  Current role explanation · 37.04  Career progression

Compare two periods by complexity, independence, business exposure, stakeholders and decisions. For example, describe a verified move from gathering logs under guidance to independently locating a failure boundary and presenting options to the incident lead. State who still approved changes. Increased responsibility can be real without a title change.

| Prompt | Evidence to gather privately |
|---|---|
| Current role | Actual supported workflows, shift model and escalation boundary |
| Earlier responsibilities | A bounded example of what you originally handled |
| Change in scope | A decision you later made, evidence used and who reviewed it |
| Next step | A capability required by the new role and evidence of preparation |

**How to revise a vague claim.** “I handled end-to-end trading support” invites questions about everything from order validation to settlement. In a rehearsal where the analyst investigated the gateway and coordinated with post-trade, a more defensible version would be “I traced order acknowledgements from the gateway to the booking event, then worked with the allocation team to confirm the client view.” Follow with the artifact that supports each verb. If another team verified allocation, say who did so and how their evidence affected your decision.

**Interview follow-up**  What if titles differ across employers?

Give the formal title accurately and explain scope in ordinary language. Avoid translating it into an unsupported seniority level.

### Quick revision

Give a coherent progression and make one claim the interviewer can examine in detail.

### Solved practice

**Compress a long role description into three sentences.**

Hint — Keep domain, action and direction.

**Solution**  Use “I support [verified user and workflow]. In [example], I personally [action] and verified [outcome]. I’m looking to apply that experience to [specific responsibility].” Replace every bracket with evidence or omit it.

### Further reading

- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

---

<a id="ch-37-05"></a>

## 37.05–10  Explaining daily work through a trading workflow

An interviewer learns more from one connected order journey than from an inventory of technologies.

### How would you explain the stack from the user’s perspective?

**Syllabus**  37.05  Daily responsibilities · 37.06  Technology stack · 37.07  Trading domain knowledge

Start with a trader entering an equity instruction. The OMS records the order and checks account rules. Execution logic selects a permitted route. A FIX adapter manages the session and messages. Executions update a ledger, positions and the user view. The actual component boundaries vary. Draw only the architecture you can verify or label it as illustrative.

Map each technology to an action. Linux provides process and resource evidence. SQL checks durable order transitions. Logs and FIX journals connect business IDs to transport state. Python can automate a controlled comparison. For each tool, specify whether you operated, configured, developed, observed or studied it.

**Interview follow-up**  Can you explain a typical day without listing tickets?

Describe pre-open readiness, active trading support, an investigation, implementation or testing work and handover. Indicate which activities were routine and which were occasional.

### How do client, support and implementation responsibilities differ?

**Syllabus**  37.08  Client responsibilities · 37.09  Production support responsibilities · 37.10  Implementation responsibilities

Client-facing work translates business impact, constraints and safe next steps. Production support restores and validates service while protecting open orders. Implementation turns requirements into configuration, test evidence, cutover and handover. These can overlap but decision ownership differs.

For a broker change, distinguish collecting the account mapping, configuring a test profile, executing certification, coordinating the production window and approving the change. A precise answer might name the first three as personal work and the last two as contribution or dependency, only if true.

| Interviewer asks | An informative answer should distinguish |
|---|---|
| What did you check before the open? | Expected readiness, the evidence you inspected and the exception that would trigger escalation |
| Who owned a delayed confirmation? | Your investigation boundary, the trading decision-maker and the owner of the affected component |
| What changed after an incident? | The immediate restoration, the tracked engineering fix and the evidence that recurrence was tested |
| What did implementation own after launch? | Agreed hypercare, the handover test and a named exit decision |

Use the same workflow for all four answers so a panel can follow your role without learning a new system each time.

**Interview follow-up**  Did you own the entire application?

Name the components and decisions under your control, the work you coordinated and what another team owned. Give a real handoff example.

### Quick revision

Explain the user action, technical path, your intervention and the limit of your authority.

### Solved practice

**Replace “worked on FIX, SQL and Linux” with a defensible example.**

Hint — Describe a single decision each tool supported.

**Solution**  A rehearsal structure is “I checked process health, mapped the client ID to the outbound order and compared the inbound report with the ledger before escalating the missing view update.” Use it only if each step was yours.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-37-11"></a>

## 37.11–16  Selecting achievements and difficult incidents

Build a small bank of verified stories. Each should let an interviewer test judgment, personal contribution and evidence.

### How does a task become a technical or automation achievement?

**Syllabus**  37.11  Technical achievements · 37.12  Automation achievements · 37.13  Problem-solving examples

Explain the prior failure mode, why it mattered, alternatives considered, the part you changed and how you checked the outcome. For a monitoring utility, identify the signal, sampling interval, suppression rules, destination, false-positive cases and recovery message. For a script, explain input validation, permissions, failure behavior, review and how someone else could operate it.

A useful problem-solving story includes a rejected hypothesis. In a fictional investigation, an apparently missing fill turns out to be a delayed projection after the broker and database agree. The important decision is avoiding a duplicate submission and locating the stalled consumer.

**Practise a quantitative challenge.** In a fictional trial, a manual comparison took 12 minutes on each of 20 days. A replacement needed four minutes of review each day plus 30 minutes of exception handling in total. The observed difference is 240 − 80 − 30 = 130 minutes across the trial. Discuss setup cost, failed runs and whether another control was displaced. Describe a measured reduction in review time separately from any effect on incident rates. Leave the number out of a real résumé unless your own evidence supports it.

**Interview follow-up**  What if the improvement was never measured?

Describe observable evidence such as a new validation gate catching a known fixture. Do not convert an unmeasured benefit into a percentage.

### How do you show leadership without implying formal command?

**Syllabus**  37.14  Leadership examples · 37.15  Cross-functional collaboration · 37.16  Difficult incident examples

Use a case where you made ambiguity smaller. Describe how you established a shared timeline, delegated or requested parallel checks, raised a risk or arranged a handover. Name who made the final decision. A collaborative answer identifies the contribution of the broker, engineering and desk rather than using “we” for every action.

For a difficult incident rehearse three checkpoints. What did you know in the first minute? Which observation changed the proposed response? What independently established recovery? Include one decision you would improve and the concrete change it prompted.

**Interview follow-up**  If the team fixed it, what exactly did you do?

Choose a specific contribution such as correlating the first missing event, proposing a bounded mitigation or verifying all affected orders. Explain what uncertainty it removed.

### Quick revision

Make the decision, contribution and verification more memorable than the tool name.

### Solved practice

**Your team introduced an alert. You gathered requirements and tested it but did not implement it. Rewrite “built an alerting platform.”**

Hint — Use verbs that match the evidence.

**Solution**  “Defined monitoring requirements and validated alert delivery and recovery behavior for [approved scope].” Mention implementation as the engineering team’s contribution.

### Further reading

- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

---

<a id="ch-37-17"></a>

## 37.17–20  Presenting a project architecture and its trade-offs

Prepare three views of each project. The business view explains the problem, the architecture view shows boundaries and the incident view explains failure and recovery.

### How would you whiteboard an implementation?

**Syllabus**  37.17  Project architecture explanation · 37.18  Technical decision explanation

Name actors, input, required result, peak volume if known, mandatory controls and source of truth. Draw the normal path, then annotate asynchronous handoffs, persistent state, identities and observability. Circle your own part of the design. Explain a technical choice and the alternative you considered.

**Illustrative routing workflow**  Dealer intent → Account and instrument validation → Route decision → Broker adapter → Execution ledger → Desk and reconciliation

For a routing customization describe supported configuration versus custom code. Configuration can ease upgrades but may be too limited for a new state transition. Code gives flexibility with testing, maintenance and rollout costs. State who selected and approved the approach.

**Use three passes at the board.** First draw the client, routing service, broker and confirmation path. Next add the durable order reference, execution identity and state used to reconstruct the displayed position. Finally mark the place where a timeout leaves acceptance unknown. Explain how the desk confirms the result without creating a second order. Identify which box you personally configured, observed, tested or built. A support candidate can demonstrate architectural understanding by explaining a failure boundary without claiming ownership of the original design.

**Interview follow-up**  Why choose an asynchronous handoff?

It can isolate optional downstream delays. Show the added obligations of persistent delivery, ordering, idempotency, monitoring and eventual consistency.

### How do you connect a challenge to business impact?

**Syllabus**  37.19  Challenges and resolutions · 37.20  Business impact

Frame the obstacle as a specific mismatch such as a client account alias absent from broker mapping. Describe the observable symptom, competing explanation, comparison that narrowed it, correction and regression. Trace the operational result to an enabled workflow or reduced risk.

Separate measured outcome, credible mechanism and hypothetical impact. Restoring an approved route is observable. A monetary loss supposedly prevented by that restoration requires independent evidence and explicit assumptions.

**Interview follow-up**  How do you answer a request for internal architecture details?

Describe the pattern, interfaces and failure reasoning at an approved level. Replace identifiers with generic roles and decline confidential implementation specifics.

### Quick revision

Explain design, rejected alternative, failure path and user outcome at the right level of detail.

### Solved practice

**Build a 90-second project outline.**

Hint — Budget time for the decision.

**Solution**  Use 15 seconds for user need and constraint, 25 for the data path, 25 for your decision and alternative, 15 for validation and 10 for outcome and limitation.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-37-21"></a>

## 37.21–23  Verifying every résumé number and technology

An interviewer should be able to ask “How did you calculate that?” without forcing a guess.

### How do you substantiate a metric?

**Syllabus**  37.21  Quantifying achievements accurately · 37.22  Resume bullet-point verification

Define the population, source, date range, baseline, comparison period, exclusions and personal role. For a reduction use (old − new) ÷ old with comparable units. Report absolute change too. For rates distinguish percentage points from relative percent. Beware survivor bias, delayed cases, changed traffic and overlapping work.

In a fictional exercise a check falls from 12 to 8 minutes across 30 comparable runs per month. Gross difference is 120 minutes monthly. Subtract 30 minutes maintenance to estimate 90 minutes net. This is an illustration, not a personal result or guaranteed labor saving.

| Claim | Evidence needed | If missing |
|---|---|---|
| Owned the cutover | Decision log, scope and actual authority | Name steps supported |
| Resolved a volume of cases | Defined unique population and activity history | Describe verified case types |
| Reduced detection time | Comparable onset and alert timestamps | Describe new monitoring coverage |
| Claim under review | What a skeptical interviewer may ask | Evidence or correction |
| Reduced incidents by a percentage | Did traffic, client count or alert rules change? | Compare like-for-like rates with event definitions and dates |
| Resolved a large ticket volume | Were you the resolver, last assignee or contributor? | Distinguish unique resolved cases, tasks, duplicates and contributions |
| Improved p95 latency | Which requests, window, retries and timeouts were counted? | Show a comparable observation method and describe missing data |
| Led a release | Who approved production and who executed the steps? | Name the decisions you owned and the authority retained by others |

**Interview follow-up**  What if a team dashboard shows a gain after your change?

State the team result, your specific contribution and other changes that may explain it. Avoid claiming sole causality.

### How do you prepare for tool-specific cross-questioning?

**Syllabus**  37.23  Technology-specific cross-questioning

For each tool rehearse a concrete input, command or API, output, interpretation, failure mode and safe alternative. For SQL, explain why a join multiplied rows. For MongoDB, distinguish a document query from operating a replica set. For GDB, explain matching symbols, the relevant frame and what the core cannot show. For FIX, separate session recovery from business duplication.

**Interview follow-up**  Have you administered that technology in production?

State your actual level. “I queried operational data and reviewed query plans. The database team managed replication.” Adapt only when accurate.

### Quick revision

Trace each verb to an action and each number to a reproducible calculation.

### Solved practice

**A rate falls from 4% to 3%. Describe both changes.**

Hint — Use the original rate for relative change.

**Solution**  It fell by one percentage point and by 25% relative to 4%. Verify comparable volumes and time periods before attributing it.

**A mean falls from 80 minutes to 60. A draft calls this a 20% reduction. Correct it and state one caveat.**

Hint — Measure relative change from the original baseline.

**Solution**  The absolute change is 20 minutes. Relative reduction is 20/80 = 25%. Use the figure only with verified comparable populations and make personal attribution explicit.

### Five-stage interview · Defend a résumé metric without exaggeration

Try each question aloud before checking the reasoning. Related practice is in Project 17.

#### 1. A draft says “I cut incident resolution time by 40%.” What must be true before using it?

Treat this as a fictional claim until evidence exists. Define start and end events, the statistic, comparison windows, incident population and your contribution. If only the team outcome is known, identify your work separately and avoid implying sole causation.

#### 2. The medians are 50 and 30 minutes. Is 40% mathematically correct?

The difference is 20 minutes and the relative reduction is 20/50 or 40%. This says nothing about the mean, slowest cases or comparability. Check sample counts, severity mix, working hours and changes to timing rules before repeating it.

#### 3. How would you build a private evidence sheet?

Use one row per claim with a sanitized source reference, role, task, decision, collaborator, verifiable result, limitations and likely follow-up. Keep employer evidence in its approved location. A public study site should contain only fictional examples.

#### 4. The interviewer asks exactly what you implemented. How should you respond?

Name the step you can demonstrate, such as writing a parser or coordinating verification, only if true. Explain its inputs, decision rule, failure behavior and who reviewed it. Describe any separate practice implementation explicitly as a simulation.

#### 5. What if the historical baseline is unavailable?

Remove the percentage. State the verified change, a reproducible check and the limit of the evidence. A defensible answer might describe how missing acknowledgments were identified and escalated, then explain the metric you would collect next time.

### Further reading

- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

<a id="ch-37-24"></a>

## 37.24–30  Tailoring an application without overstating experience

Start with the work the employer needs performed. Choose the most relevant evidence and identify where your experience stops.

### How do you answer change, aspirations, strengths and weaknesses?

**Syllabus**  37.24  Reasons for job change · 37.25  Career aspirations · 37.26  Strengths and weaknesses

Connect a verified strength to one example and a specific next responsibility. “I enjoy tracing order behavior across teams. I want a role with deeper responsibility for recovery design and client readiness.” Use motivations you genuinely hold. Explain a career goal as a capability you want to demonstrate over time.

Choose a genuine development area, its effect, an improvement habit and evidence of progress. For example, a person who over-explained technical updates might lead with business impact and ask a colleague to review clarity. Avoid presenting a rehearsed strength as a weakness.

**Interview follow-up**  Why now rather than after another year?

Identify an actual milestone, learning direction and role fit. Acknowledge current opportunities honestly without criticizing colleagues.

### How do you analyze a job description?

**Syllabus**  37.27  Role-specific resume tailoring · 37.28  Job description analysis · 37.29  Skill-gap identification

Extract required outcomes, technology depth, domain, decision authority, shift model and mandatory constraints. Separate required from preferred qualifications. Map each to direct evidence, adjacent experience, a simulation or a gap. Reorder the résumé so the strongest relevant evidence appears early.

| Role emphasis | Lead with | Follow-up to prepare |
|---|---|---|
| Production support | A verified restoration and handover | Why was that mitigation safe? |
| Implementation | A scoped requirement and acceptance test | Who authorized cutover? |
| Connectivity | A session and order-state comparison | How did you resolve replay uncertainty? |

**A sample requirement match.** A fictional role asks for FIX certification, SQL reconciliation and independent release management. If the candidate has assisted with certification, owned reconciliation and observed release approvals, those are three different levels of experience. Prepare an example of a failed certification test, a query whose result changed an investigation and an honest explanation of the release checklist. Identify the decision authority still to be learned. A technically precise partial match remains defensible through follow-up questions.

**Interview follow-up**  What if the employer requires Kubernetes ownership and you have only a lab?

Disclose the gap. Explain what you tested, which production decisions you have not made and how adjacent operational experience transfers.

### How do you present a simulated project?

**Syllabus**  37.30  Honest representation of simulated projects

Label it as a personal lab or simulation and use fictional inputs. State the environment, fault injected, expected result and limitations. Keep it separate from employment achievements. Demonstrating a replay-safe SQLite fixture is different from operating a distributed execution service.

**Interview follow-up**  Could a simulation still demonstrate senior reasoning?

Yes. Explain the failure boundary, counterexample, invariant, test and what would need independent validation in a real deployment.

### Quick revision

Tailor the order of truthful evidence. Preserve the distinction between direct work, adjacent exposure and practice.

### Solved practice

**Rewrite “managed Kubernetes production incidents” if you studied only the offline Pod fixture.**

Hint — Name the actual environment.

**Solution**  “Personal lab — classified restart, memory, scheduling and image-pull failures from fictional Kubernetes status records and identified the remaining ready backend.” Avoid production ownership claims.

### Further reading

- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

---

<a id="ch-37-lab"></a>

## 37.lab  Seven professional introductions to rehearse

These are editable rehearsal scripts for an experienced trading-application candidate. Replace bracketed text with facts you can substantiate and remove any unsupported sentence. Time yourself aloud. Pause naturally and adapt to the interviewer.

### What would you say in about 30 seconds?

**Syllabus**  30 seconds

“I’m a [role] focused on [verified domain]. My work connects the trading desk with technical teams. I help establish where an order stopped, what the client can safely do and how we verify recovery. One example was [specific action and result]. I’m interested in this role because it combines [relevant responsibility] with [next skill].”

**Interview follow-up**  What should you remove if interrupted?

Keep the verified role, one contribution and the connection to this job. Offer detail on the example instead of finishing the script.

### Introduce yourself in one minute. Which part of your experience best fits this role?

**Syllabus**  60 seconds

“I work in [domain] as a [role]. The part of the job I enjoy most is translating a trading problem into a technical investigation the desk can act on. For example, in [verified situation], the immediate question was [business risk]. I was responsible for [exact scope]. I compared [two evidence sources], found [observation] and worked with [team] on [decision]. We confirmed [observed outcome].”

“I’ve also worked on [second verified responsibility], which taught me to plan for exceptions before go-live. This position interests me because [specific requirement]. I can bring [demonstrated strength] while developing [honest next step].”

**Interview follow-up**  What if they ask for the toughest part?

Explain the uncertainty that influenced your next action. Give the evidence that changed your decision.

### How do you structure a two-minute introduction?

**Syllabus**  2 minutes

“I started in [first role], where I learned how [user] depends on [workflow]. My early responsibility was [bounded task]. Over time I moved toward [verified change in responsibility]. Today I spend most of my time on [two priorities], working with [teams] across [scope].”

“One example shows how I approach production problems. During [anonymized incident], users observed [symptom]. The risk was [consequence], and I needed to establish [decision]. I first [action] because [reason]. I then compared [evidence] with [independent source]. That ruled out [alternative]. I recommended [next step], [owner] approved it, and I checked [recovery evidence]. The result we could verify was [outcome].”

“A second example comes from [implementation or improvement]. The original requirement was [need]. We had to choose between [options]. My contribution was [specific design, configuration or test]. The constraint that mattered most was [trade-off]. We checked the change using [case], including [failure path]. One lesson I carried forward was [changed practice].”

“I now want a role where I can combine that operational judgment with [target responsibility]. Your description emphasizes [specific outcome]. I’d be happy to go deeper into the incident or draw the implementation workflow.”

**Interview follow-up**  How do you keep this within time?

Rehearse with real details and trim to a comfortable speaking rate. Cut secondary background first. Keep the decision, evidence and role boundaries.

### How would you open a detailed technical interview?

**Syllabus**  Detailed technical introduction

“My strongest technical area is [verified system]. A request enters through [interface], becomes durable at [boundary] and reaches [downstream service]. I worked directly on [component or support task]. When [specific failure] occurred, I used [tool] to inspect [signal] and [second source] to verify [state]. The difficult part was [ambiguity]. I chose [response] over [alternative] because [risk]. I validated the result through [independent check]. I can draw the data path and explain the recovery test.”

**Interview follow-up**  What if you did not design the system?

Say you supported or configured it. Identify which design decisions you understand and which you made.

### How would you introduce yourself to an implementation lead?

**Syllabus**  Client implementation introduction

“I help translate [client workflow] into [verified deliverables]. On [approved example] my part covered [requirements, mapping or test scope]. The main gap was [specific exception]. I worked with [stakeholders] to agree [behavior], tested [normal and failure paths] and handed over [evidence]. The outcome was [verified acceptance]. I’m interested in owning more of [target responsibility].”

**Interview follow-up**  Who signed off?

Name the responsible role and the evidence you supplied. Distinguish preparing a decision from making it.

### What would you say to a production support manager?

**Syllabus**  Production support introduction

“I support [service and users]. During an incident I establish which actions are affected, which orders are uncertain and who can authorize the next step. In [verified example] I [personal action], coordinated with [team] and confirmed recovery using [evidence]. My contribution after restoration was [actual follow-up]. I want to bring that combination of investigation and communication to [target service].”

**Interview follow-up**  Why should we trust your judgment under pressure?

Describe one risky action you deliberately delayed or declined, the evidence you required and the safer alternative.

### How would you introduce a FIX connectivity background?

**Syllabus**  FIX connectivity introduction

“My experience with FIX covers [actual activities]. I separate transport reachability, session state and the business outcome. In [verified example], [symptom] led me to compare [scoped identifiers and evidence] across [permitted systems]. I established [finding] and worked with [counterparty or internal owner] to [action]. We confirmed [order or session result]. I can explain where my responsibility ended and which parts were handled by the engine or network team.”

**Rehearsal check.** Record the introduction once and transcribe only the claims of ownership, product scope, scale and impact. For each claim, ask a second question that requires a concrete artifact or decision. Replace any unsupported claim with a smaller true statement. Deliver the introduction again without reading. If it runs long, cut the list of tools first and preserve the example that best establishes your role.

**Interview follow-up**  Which connection issue would you demonstrate first?

Choose an incident you can reconstruct from evidence. If using a lab, say so before explaining the message sequence.

### Quick revision

Prepare a short core introduction, expand with verified examples and change the emphasis for each role.

### Solved practice

**Record the 30-second and two-minute versions. How do you evaluate them?**

Hint — Check claim consistency, timing and ability to answer interruptions.

**Solution**  Keep dates, titles and decision authority identical. Confirm each version contains a real action and verifiable outcome. Replace unsupported metrics, remove client details and repeat until the shorter answer can stand alone.

### Further reading

- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

# Subject 38  /  Behavioral and Managerial Interviews

---

<a id="ch-38-01"></a>

## 38.01–04  STAR answers that survive a challenge

Use these fictional rehearsals to identify the evidence an interviewer will ask for. Replace the facts with a confirmed experience before speaking in the first person.

### What does a convincing STAR answer contain?

**Syllabus**  38.01  STAR method · 38.02  Situation, Task, Action and Result

Situation establishes business context and a real constraint. Task identifies your responsibility and decision authority. Action explains what you personally checked, chose and communicated. Result names the verified outcome, remaining uncertainty and lesson. In a 90-second answer try 15 seconds of context, 10 of task, 45 of actions and 20 of evidence and reflection.

> Practice case. A desk reported an order as missing near the close. My task was to establish its status before anyone repeated it. I linked the client reference to the broker confirmation, checked the durable state and asked the display owner to inspect delayed updates. The desk confirmed the restored view against the same order. I added a check for view freshness to the handover proposal.

The result is bounded. No unsupported revenue saving or causal claim is required. Verify the actual disposition of any proposed improvement before describing it as implemented.

**Interview follow-up**  That sounds rehearsed. What did you do first?

Give a narrow observable action, such as obtaining the original reference and the last confirmed external event. Explain why that action protected the next decision.

### How do ownership and accountability differ?

**Syllabus**  38.03  Ownership · 38.04  Accountability

Ownership means driving an issue to a defined outcome across handoffs. Accountability means answering for the decisions within your remit, including mistakes and missed follow-up. You can own communication and evidence while a manager authorizes the change. Make those boundaries explicit.

**When the panel asks who actually fixed it.** A defensible practice answer is “I identified that confirmations were reaching the gateway, checked the downstream delay and kept the desk informed. The service owner restored the consumer. I reconciled the affected references with operations before recommending closure.” That answer distinguishes investigation, intervention and validation. If the recommendation was overridden, explain which additional evidence changed the decision and who held the authority. This is often a stronger ownership example than claiming to have performed every step.

**Interview follow-up**  You did not implement the fix. Why should this count?

Identify the uncertainty you removed, how it changed the technical decision and how you independently checked the outcome. Credit the implementing team.

### Quick revision

Spend most of the answer on actions, alternatives and evidence that another person could verify.

### Solved practice

**Rewrite “we worked hard and fixed the issue.”**

Hint — Put the decision in the foreground.

**Solution**  “I linked the affected order to its broker response, identified a delayed internal stage and coordinated with its owner. The desk verified the restored status.” Use this structure with a genuine example.

### Further reading

- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)

---

<a id="ch-38-05"></a>

## 38.05–10  Leadership, competing priorities and production pressure

Leadership can appear in the quality of decisions a team makes when information is incomplete.

### How would you resolve conflict between two technical teams?

**Syllabus**  38.05  Leadership · 38.06  Team collaboration · 38.07  Conflict resolution

Start with the shared outcome and the point of agreement. If networking sees a healthy connection and the application team sees missing orders, both may be correct. Ask for matched timestamps and a single reference. Divide the investigation at the last proven handoff and agree a test that could rule out either explanation.

Give a decision deadline and state who can authorize mitigation. Summarize the result and credit both teams. If you lack authority to assign work, explain how you requested ownership and confirmed acceptance.

**Leadership under pressure**  State the decision, accountable owner, supporting evidence and time of the next review. In a fictional outage, one engineer can verify order state while another confirms the network path. Prevent both from making overlapping recovery changes. In a personal answer, distinguish what you authorized from what you recommended.

**Interview follow-up**  What if the other team refuses to engage?

Share the bounded question, business consequence and evidence already collected. Use the agreed escalation path with a deadline and keep an alternative investigation active.

### How do you prioritize under pressure?

**Syllabus**  38.08  Managing pressure · 38.09  Managing multiple priorities · 38.10  Handling critical production incidents

Compare potential harm, time to harm, reversibility, remaining controls and staffing. In a fictional overlap, a single pending cancel with live exposure requires immediate attention while a delayed report has a verified fallback. Delegate the report to a named owner with a check-in. Reassess when the report deadline approaches.

During a major incident use a commander, technical workstreams, communications and a decision log. State uncertainty plainly. Protect recovery capacity by avoiding simultaneous uncoordinated actions. Request relief when attention or fatigue becomes a risk.

**Forced choice.** A single dealer cannot cancel an order near the close. At the same time, 40 users cannot download a report due tomorrow. Explain why the one-user incident can deserve immediate action. There is a short decision window and possible live exposure. Establish an approved cancellation channel, assign someone to verify the order and delegate the reporting investigation with an update time. If the report instead gates a mandatory settlement cutoff in five minutes, escalate for concurrent coverage. State which changed fact altered your decision.

**Managing multiple priorities**  Rank tasks by irreversible harm, time remaining and quality of workaround. A disputed live order may outrank a larger reporting audience. Delegate the report update with a deadline, protect cancellation capability and return to the original priorities when the order status is confirmed.

**Interview follow-up**  A senior executive wants the report first. What do you say?

State both deadlines and exposure, propose parallel ownership and ask for an authorized priority decision if the risks conflict. Keep mandatory safety controls intact.

### Quick revision

Lead by turning disagreement into a test and urgency into named, time-bounded work.

### Solved practice

**One route has 20 delayed views with verified broker status. Another has one unconfirmed cancel near auction. Choose a first action.**

Hint — Compare unresolved financial exposure.

**Solution**  Escalate the cancel through the approved desk channel and preserve its reference. Assign the view issue in parallel, set update times and recheck if the scope changes.

### Further reading

- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)

---

<a id="ch-38-11"></a>

## 38.11–16  Difficult conversations without false assurances

A client, developer and manager may need different levels of detail. They should receive the same factual account of risk and timing.

### A client is angry after connectivity returns but an order is still missing. What would you tell them?

**Syllabus**  38.11  Handling difficult clients · 38.12  Communicating bad news · 38.13  Explaining technical problems to nontechnical users

Acknowledge the impact, state what has been verified, explain the immediate safe option and promise a specific update under your control. Avoid speculative root causes and deadlines. Give a business explanation before technical evidence.

> We cannot confirm the outcome of two earlier instructions yet. The broker has the references and our desk is checking them individually. Please avoid sending them again. I will update you by 14:10 UTC, even if confirmation is still pending.

“Messages reached our entry service but the final status has not returned” explains the boundary without protocol vocabulary. Ask the client to repeat the safe next action if misunderstanding could cause a duplicate.

**Rehearsal dialogue**

> Client • You told me the system was fixed. Why is this order still missing?

> Candidate • I understand you need to know whether the order is active. We have restored the connection, but I have not yet verified this order. Please keep the original reference and hold any repeat. I’m asking the desk to confirm the broker’s status and will update you at 14:10 UTC even if that check is still open.

If the client asks for compensation, record the request and involve the appropriate relationship owner. Keep the outstanding order investigation moving independently.

**Interview follow-up**  The client insists on a guaranteed recovery time. What then?

Give the next decision and update time, the dependency preventing an ETA and the approved fallback. Do not turn an uncertain estimate into a promise.

### How do you disagree with a developer or a manager?

**Syllabus**  38.14  Disagreement with developers · 38.15  Disagreement with managers · 38.16  Managing expectations

With a developer, show the reproducible input and expected state. Invite a counterexample and agree on a test. With a manager, explain user risk, options, decision deadline and who has authority. Distinguish a legitimate preference from an action that would violate a control.

For example, a manager wants a restart while one session owner may still send orders. Explain the overlap risk, ask for the approved fencing check and offer a time-bounded alternative. Document the decision without personal criticism and follow the escalation path for unresolved safety concerns.

**Interview follow-up**  Are you saying you would ignore your manager?

I would raise the risk with evidence, seek an authorized decision and follow the controlled procedure. If a required safeguard is absent, I would escalate through the designated channel.

### Quick revision

Make commitments about actions and updates you control. Explain disagreement through evidence and consequences.

### Solved practice

**Explain replication lag to a nontechnical trader in two sentences.**

Hint — Describe which view is behind and what action is safe.

**Solution**  “The reporting screen is behind the order system, so recent updates may be missing. We are checking the original order record and will confirm its status before you act again.”

### Further reading

- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-38-17"></a>

## 38.17–21  Missed deadlines, mistakes and feedback

Choose a genuine example with a decision you could have improved. Avoid trivial weaknesses that hide the actual lesson.

### How do you discuss a failure you contributed to?

**Syllabus**  38.17  Missed deadlines · 38.18  Mistakes and lessons learned · 38.19  Failure and recovery

Name the original commitment, the signal you missed, the choice you made, whom it affected and when you raised it. Explain how you limited harm, revised the plan and verified recovery. End with a concrete behavior change and evidence that it worked on a later occasion, if available.

In a fictional onboarding case a coordinator assumed a broker test slot was reserved. At the first missing confirmation they contacted the broker, alerted the sponsor, preserved completed tests and proposed a narrower rehearsal. The missed slot remained a real delay. A later milestone required written confirmation and an escalation date.

**A failure answer with consequences.** In a fictional implementation, the analyst reported readiness after a positive test and overlooked a negative permission case. An excluded route appeared in the rehearsal. The analyst withdrew the sign-off, identified other affected profiles and asked the owner to disable the route. The launch moved by a day. A second reviewer then verified both permitted and denied paths. In a real answer, distinguish the cost of the delay from any impact that actually reached a client. Be ready to explain when you first recognized the gap.

**Interview follow-up**  Why did you not identify that risk earlier?

Acknowledge the specific assumption. Explain which evidence you should have requested and at what checkpoint. Avoid attributing the entire failure to the vendor.

### How should you receive and give critical feedback?

**Syllabus**  38.20  Receiving feedback · 38.21  Giving feedback

When receiving feedback, ask for a concrete example, restate the requested behavior, test a small change and arrange a follow-up. For verbose incident updates, try leading with impact and next action, then ask the audience whether decisions became easier.

When giving feedback, use a private setting. Describe the specific behavior and observable consequence, hear the other person’s context, agree on a replacement behavior and offer support. Distinguish performance coaching from safety or conduct issues that require formal reporting.

**Interview follow-up**  What if you believe the feedback is inaccurate?

Clarify the evidence and expectations. Explain your reasoning respectfully, check one real example and change what the evidence supports.

### Quick revision

Own the decision, describe the repair and show how a later behavior changed.

### Solved practice

**An interviewer says “That sounds like the broker’s mistake.” How do you answer?**

Hint — Name the commitment you controlled.

**Solution**  In the rehearsal, the broker controlled availability. The coordinator owned checking confirmation and escalating uncertainty before promising a date. Explain the revised checkpoint and its owner.

### Further reading

- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-38-22"></a>

## 38.22–27  Mentoring, independence and global coordination

Good independent work makes decisions visible and identifies when another person’s authority or expertise is needed.

### How would you help a new analyst investigate safely?

**Syllabus**  38.22  Mentoring · 38.23  Knowledge sharing

Demonstrate one redacted example while explaining your choices. Let the learner work a second example, then ask them to teach back the diagnostic order, unsafe actions and escalation triggers. Progress from observation to supervised read-only checks and then to approved independent responsibilities.

Turn repeated questions into a searchable runbook with scope, symptoms, evidence, decision branches, rollback limits and review dates. Measure learning through independent case accuracy and safe escalation, not attendance.

**Mentoring through a technical decision**  Have a learner predict the next session sequence, identify evidence that could invalidate the prediction and name the safest escalation. Give feedback on one observable reasoning gap. Repeat with a different message history and evaluate independent performance. Successfully shadowing an expert is weaker evidence than solving the new case.

**Interview follow-up**  A mentee repeats the same error. What do you change?

Observe their reasoning and identify whether the issue is unclear instructions, missing prerequisites or a habit. Rehearse the exact boundary and verify it on a different case.

### How do you approach unfamiliar technology alone?

**Syllabus**  38.24  Working independently · 38.25  Learning unfamiliar technologies

Define the immediate business risk and a bounded question. Consult authoritative documentation for the deployed version, compare a known-good example, reproduce safely and record evidence. Decide in advance when uncertainty, time or privilege requires specialist help. Independent ownership includes knowing when to stop.

**Interview follow-up**  Why ask for help if you are senior?

Specialist review may be the fastest way to protect live state. Bring a clear timeline, eliminated hypotheses and a specific request instead of transferring an unexplained problem.

### How do you prevent ambiguity across time zones?

**Syllabus**  38.26  Working across time zones · 38.27  Handling ambiguity

Convert “tomorrow morning” into a date, market timezone, UTC instant and named decision. Record confirmed facts, assumptions, open IDs, current authority, pending external replies and next action. Use overlap for high-risk handoffs and obtain explicit acceptance. When requirements conflict, provide a worked example and ask the accountable role to decide.

**A handover that tests understanding.** At 06:50 UTC the outgoing analyst hands over a pending cancel, the original order reference, latest known fill, approved desk contact and the broker response deadline of 07:00. The incoming analyst repeats back the live quantity assumption, the first check and the escalation time. Acknowledge receipt explicitly in the incident record. If the incoming team has no access to broker evidence, the transfer is incomplete. Keep an accountable owner until an authorized replacement accepts it.

**Interview follow-up**  What if the receiving shift has not acknowledged?

Retain coverage under the rota, page the alternate and document the gap. Posting a message alone does not transfer operational authority.

### Quick revision

Make uncertainty explicit, time-box independent investigation and verify that knowledge or responsibility transferred.

### Solved practice

**Write a three-line handover for a pending broker response.**

Hint — Preserve the safe decision boundary.

**Solution**  “13:50 UTC, Q8 external status unknown, new submission held. Broker reference V7, reply due 13:55, escalate to duty lead if absent. Incoming owner confirms acceptance and updates desk at 14:00.” Use only authorized channels.

**A shift ends with seven unsettled items. Five have broker evidence and four have ledger evidence. Can you claim two unresolved?**

Hint — The intersection of the two sets is unknown.

**Solution**  Between two and four items have both forms of evidence. If both are required, three to five remain unresolved. Match the item IDs and transfer the actual unresolved list, owner and next deadline.

### Five-stage interview · A senior engineer takes over a difficult handoff

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. What does ownership look like when a teammate needs help?

In this fictional exercise, a new analyst has found a mismatch near a deadline. Protect the client outcome, agree decision authority and give the analyst one bounded investigation. Preserve a clear escalation point instead of quietly taking all the work away.

#### 2. How do you separate coaching from incident command?

During the incident, assign the analyst a read-only comparison of order IDs while an authorized owner controls routing. Set a check-in time and define what requires immediate escalation. Save the longer teaching discussion for a stable period.

#### 3. How would you hand off a 12-order discrepancy?

State the cutoff, system of record, twelve scoped IDs in the restricted record, eight confirmed matches, four unknowns and the current hold. Name the next owner, action, deadline and fallback. Ask the receiving analyst to repeat the four outstanding decisions.

#### 4. The colleague says all twelve are safe. How do you challenge that constructively?

Ask which evidence proves each of the remaining four and compare it with the agreed completion criterion. If evidence remains incomplete, maintain the hold and involve the decision owner. Discuss the reasoning privately after containment and update the handover example.

#### 5. How would you demonstrate that mentoring worked?

Observe a later supervised drill where the analyst identifies a missing event, explains exposure and escalates within the agreed time. Compare against a prior rubric and ask for feedback. Use this scenario for rehearsal and substitute only verified personal experience in an interview.

### Further reading

- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)

---

<a id="ch-38-28"></a>

## 38.28–33  Improvement, ethical judgment and business impact

An improvement story should explain which decision became safer or faster and which new risks the change introduced.

### How do you defend an automation initiative?

**Syllabus**  38.28  Process improvement · 38.29  Automation initiatives

Identify repeated work using comparable observations. Estimate time and error cost, identify deterministic steps and separate actions requiring judgment. Start read-only with synthetic fixtures and a shadow run. Bound permissions, time and retries. Test incomplete input, duplicate events and unavailable dependencies. Record decisions and offer a manual fallback.

Compare missed cases, false positives, operating time and maintenance before and after. A script that saves time on ordinary days but obscures exceptional trades can increase total risk.

**Challenge the claimed improvement.** A script automatically closes reconciliation exceptions whenever the two totals agree. Ask whether an omitted trade and an extra trade could cancel each other out. Introduce a shadow run against manually reviewed cases, compare instrument, account, date, identity and signed quantities, and route ambiguous differences for review. Measure false clearance separately from time saved. A useful answer identifies the exact condition that disables automation and restores manual review, even if the original efficiency target is missed.

**Interview follow-up**  Why not automate recovery completely?

Unknown external status or conflicting ownership requires a controlled decision. Automate evidence and well-defined reversible steps first.

### What if a client asks you to bypass an access check?

**Syllabus**  38.30  Ethical decision-making · 38.31  Production risk decisions · 38.32  Client confidentiality

Acknowledge urgency and identify the underlying need. Decline the unauthorized action, preserve evidence and use approved emergency access or a verified alternate channel. Escalate to the responsible authority. Do not share credentials, unredacted logs, account-specific data or another client’s case during an interview.

If someone suggests concealing a failed check to meet a deadline, explain the downstream risk and request a recorded decision. Follow the designated reporting process if pressure persists.

**Interview follow-up**  Would you let a deadline pass rather than use someone else’s account?

I would immediately pursue authorized emergency access and notify the decision owner of the deadline. Shared credentials remove accountability and may expose another client.

### How do you communicate impact without inventing losses?

**Syllabus**  38.33  Business impact

Separate verified effects, unresolved exposure and hypothetical downside. Report affected actions, time interval, number of unique instructions and known recovery state. Distinguish notional value from realized loss. State the method and uncertainty behind any estimate.

**Interview follow-up**  What if the interviewer insists on a dollar figure?

Use only an approved and substantiated measure. Explain why a visible notional cannot establish financial loss and offer an operational measure instead.

### Quick revision

Show measurable improvement while preserving authorization, privacy and honest attribution.

### Solved practice

**A $2 million order was delayed ten minutes. Can you claim a $2 million loss avoided?**

Hint — Identify which economic facts are missing.

**Solution**  No. Notional is the instruction value. Loss requires a defensible benchmark, actual fills, market movement, opportunity assumptions and attribution. Report the verified duration and status.

### Further reading

- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [NIST — Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-38-34"></a>

## 38.34–38  Career direction, compensation and questions for the panel

Prepare a few direct statements that fit the role while leaving room for a genuine conversation.

### How do you connect motivation to career goals?

**Syllabus**  38.34  Motivation for job change · 38.35  Career goals

Explain what you learned, the next responsibility you want and the evidence that this role offers it. A support candidate might want to turn recurring incidents into design and observability improvements. An implementation candidate might want more ownership of discovery through stabilization. Use the direction that is true for you.

Describe a first-year capability, such as independently supporting a new asset workflow under agreed controls, and a longer-term direction. Avoid implying a title or promotion is guaranteed.

**Interview follow-up**  Why should we believe you will stay?

Name the recurring work you genuinely enjoy, the learning path you see here and a question that would establish whether those conditions exist.

### How do you handle salary and notice-period questions?

**Syllabus**  38.36  Salary discussion preparation · 38.37  Notice period questions

Prepare a privately researched range for the role, location and currency. Separate fixed pay, variable compensation, equity, benefits, on-call terms and one-time awards. Ask about level and budget before anchoring a comparison. A concise response is “Could you share the budgeted range and the split between fixed and variable compensation? I would like to compare the whole package against the responsibilities.”

Use the actual applicable notice terms. Distinguish contractual period, confirmed release date and possible early release. Do not promise an unapproved start date. Check obligations through the appropriate employment channel.

**Interview follow-up**  The interviewer asks whether you can start next week. How do you respond?

State the earliest date you can confirm and what you can investigate. Give a date for the next update instead of guessing at a waiver.

### What questions reveal whether this role is a good fit?

**Syllabus**  38.38  Questions to ask interviewers

Ask the hiring manager which decisions the team owns at market open and how success is evaluated after 90 days. Ask a peer how incidents are handed over and which recurring problem the team wants to remove. Ask engineering how support evidence enters release tests. Ask the recruiter about shift expectations, on-call coverage and the remaining process.

| Question for the panel | What the reply helps you understand | A useful follow-up |
|---|---|---|
| Who owns uncertain order status during an incident? | Authority and collaboration with the desk | How is cancellation access preserved during recovery? |
| How do you certify a new route? | Quality of acceptance and partner testing | Which negative scenario has most often delayed launch? |
| How do you divide on-call work and engineering improvements? | Whether remediation gets time after restoration | Can you describe a recent change made after an incident? |
| What would a strong first three months look like? | Real expectations for independence and scope | Which decisions still require a second reviewer? |

Choose two that the conversation has not already answered. Ask for a concrete example and listen for how the team handles trade-offs.

**Interview follow-up**  What if the interviewer has already covered your list?

Follow one answer with a concrete request, such as “Could you walk me through how a recent escalation moved from the desk to engineering?” Respect confidential boundaries.

### Quick revision

Link motivation to actual work and distinguish confirmed commitments from negotiable terms.

### Solved practice

**Choose two questions for a final technical panel and explain why.**

Hint — Seek evidence rather than a yes-or-no answer.

**Solution**  Ask for an example of a risk decision owned by support and a change made after the last major review. The answers show authority, learning culture and whether prevention work receives time.

### Further reading

- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

# Subject 39  /  Production Troubleshooting Scenarios

---

<a id="ch-39-01"></a>

## 39.01  FIX Scenarios

Protect live instructions while establishing the last agreed session state. Compare directions and epochs before acting on a sequence number. Compare receipt and dispatch journals by sender, target, session epoch and sequence. A wire event and its economic result need separate proof. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-01-01"></a>

### 39.01.01 · FIX session down — what would you check and do next?

**Syllabus**  FIX session down

**Initial report**  The desk cannot route through session S1 at the open.

**First question**  Did the process start, the scheduled connection open or the peer reject Logon?

~~~text
grep -F '39.01.01' evidence.tsv
schedule=08:00Z now=07:05Z expected_open=07:00Z attempts=0
~~~

> Interview opening • I would separate a scheduling error from a refused connection. A missing attempt at the intended open puts the local calendar first.

**Diagnosis in this case**  The configured UTC window missed the venue’s seasonal shift. No connection was attempted.

**Immediate response**  Use an approved alternative for eligible new work. Avoid a second unscheduled session.

**Correction and validation**  Version calendars by venue timezone. Test both seasonal boundaries and verify one Logon plus a business response.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The route missed its scheduled start. We’re verifying the correct opening time and available alternatives. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Why not start with a firewall change?

There is no attempted connection to filter. Confirm scheduling and process ownership first.

<a id="case-39-01-02"></a>

### 39.01.02 · TCP connected but FIX logon failing — what would you check and do next?

**Syllabus**  TCP connected but FIX logon failing

**Initial report**  The socket connects and immediately closes during onboarding.

**First question**  Was a valid Logon sent, and what did the peer return?

~~~text
grep -F '39.01.02' evidence.tsv
TCP established → 35=A → 35=5 58=Unsupported application version
~~~

> Interview opening • I would distinguish a transport failure from a profile mismatch. A version-specific Logout proves we reached a responding FIX peer.

**Diagnosis in this case**  The peer rejected the negotiated application profile after transport succeeded.

**Immediate response**  Keep flow disabled. Compare the agreed FIXT application version and both dictionaries before reconnecting.

**Correction and validation**  Certify the correct profile and test Logon plus a representative application message.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The link opened, but the two systems did not agree on the message version. Certification remains on hold. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does a successful heartbeat certify the version?

It exercises session traffic. Business messages require independent dictionary and workflow validation.

<a id="case-39-01-03"></a>

### 39.01.03 · Missing heartbeat — what would you check and do next?

**Syllabus**  Missing heartbeat

**Initial report**  A quiet session receives a missed-heartbeat alarm.

**First question**  Was the connection idle or carrying other inbound traffic? Did a TestRequest get a matching response?

~~~text
grep -F '39.01.03' evidence.tsv
108=30 last_rx_age=2s 35=8 count=19 heartbeat_count=0
~~~

> Interview opening • I would check the last valid message before calling this a dead session. Recent fills contradict a sustained loss of inbound traffic.

**Diagnosis in this case**  The monitor counted only explicit heartbeats despite continuous traffic. The fictional profile allows ordinary messages to satisfy activity.

**Immediate response**  Confirm inbound progress and negotiated behavior before suppressing the false alarm. Avoid disconnecting an active order path.

**Correction and validation**  Track last received activity, outstanding TestReqID and timeout policy. Test quiet and busy intervals.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’re receiving activity and checking whether the alert reflects a genuine interruption. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  What if an actual TestRequest is outstanding?

Check for the matching heartbeat carrying its identifier under the session rules. Ordinary traffic alone may not satisfy that request.

<a id="case-39-01-04"></a>

### 39.01.04 · Incorrect CompID — what would you check and do next?

**Syllabus**  Incorrect CompID

**Initial report**  An approved new gateway receives a CompID rejection.

**First question**  Which sender and target did the peer provision for this direction?

~~~text
grep -F '39.01.04' evidence.tsv
out 49=ALDER_TEST 56=BRK expected_sender=ALDER_LIVE
~~~

> Interview opening • I would compare the identity actually sent with the approved pair. A test sender on a live profile is stronger evidence than a generic access error.

**Diagnosis in this case**  A certification override supplied the wrong sender identity in the live profile.

**Immediate response**  Keep the route isolated. Confirm counterpart assignment and no competing login before correcting configuration.

**Correction and validation**  Validate environment-specific identity pairs at startup and confirm both directions with the peer.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The new connection used an unexpected session identity. We’re keeping it isolated until both sides verify the change. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Could you simply swap 49 and 56?

They are direction-specific registered identities. A blind swap can address the wrong session.

<a id="case-39-01-05"></a>

### 39.01.05 · Sequence number too high — what would you check and do next?

**Syllabus**  Sequence number too high

**Initial report**  An inbound report jumps several sequence positions.

**First question**  Is this a missing inbound range or a new agreed session epoch?

~~~text
grep -F '39.01.05' evidence.tsv
next_in=101 received=105 same_epoch=true peer_journal=101..105
~~~

> Interview opening • I would check for a new session epoch before declaring messages lost. In this epoch the journal shows four earlier records we still need.

**Diagnosis in this case**  Four earlier inbound messages are unaccounted for. The peer journal has them.

**Immediate response**  Hold dependent processing and request the missing range under the profile. Avoid applying 105 ahead of its predecessors.

**Correction and validation**  Restore contiguous replay, record the checkpoint durably and compare fills through 105. Alarm on unresolved gap age.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • Four messages need reconciliation. We’re checking which instructions they affect. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  What range is missing?

101 through 104 inclusive. The observed 105 is already present but may require ordered release.

<a id="case-39-01-06"></a>

### 39.01.06 · Sequence number too low — what would you check and do next?

**Syllabus**  Sequence number too low

**Initial report**  After restart the peer disconnects on the first application message.

**First question**  Is the lower number a legitimate replay or an outbound store regression?

~~~text
grep -F '39.01.06' evidence.tsv
peer_next=412 outbound_34=390 43=absent restored_store=old
~~~

> Interview opening • I would distinguish an intentional replay from an old checkpoint. The peer has already accepted later sequences and this send lacks replay context.

**Diagnosis in this case**  The restored sender store predates the peer’s accepted history. This is not a flagged resend.

**Immediate response**  Stop new flow and establish the epoch and authoritative history with the peer. Do not force either sequence counter.

**Correction and validation**  Restore the matched store, reconcile 390–411 and test restart persistence before one controlled Logon.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’re reconciling the last accepted message before reconnecting the route. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Can you add PossDupFlag to make the message acceptable?

No. Replay flags describe actual resend semantics. They cannot repair an inconsistent original journal.

<a id="case-39-01-07"></a>

### 39.01.07 · Repeated resend requests — what would you check and do next?

**Syllabus**  Repeated resend requests

**Initial report**  Both gateways keep requesting the same missing sequence range.

**First question**  Is recovery traffic absent, rejected or accepted but never checkpointed?

~~~text
grep -F '39.01.07' evidence.tsv
request=71..73 replay_received=3 next_in=71 journal_write=failed
~~~

> Interview opening • I would trace a single resend through receipt and commit. Seeing the replies arrive shifts attention from the peer to local persistence.

**Diagnosis in this case**  Replay arrives but the receiver cannot persist the new checkpoint, so every cycle rediscovers the gap.

**Immediate response**  Contain the loop and preserve session evidence. Check whether executions were already posted before restarting.

**Correction and validation**  Restore durable journal writes and atomic receipt tracking. Verify next expected 74 and no duplicate economic effects.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We received the requested records, but recovery has not yet saved its progress. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Would increasing the heartbeat interval help?

It changes liveness timing, not the failed checkpoint.

<a id="case-39-01-08"></a>

### 39.01.08 · Incorrect gap fill — what would you check and do next?

**Syllabus**  Incorrect gap fill

**Initial report**  A counterparty proposes a gap fill across an execution.

**First question**  Which missing positions are administrative and which carried business effects?

~~~text
grep -F '39.01.08' evidence.tsv
35=4 123=Y 34=80 36=84 peer_record_82=Trade local_E82=absent
~~~

> Interview opening • I would ask whether these are only administrative messages. A known trade inside the proposed skip range rules out advancing without recovery.

**Diagnosis in this case**  Advancing to 84 would skip positions 80–83 including an unrecovered trade in this exercise.

**Immediate response**  Escalate to the session owners. Recover the business event through an approved path before certifying state.

**Correction and validation**  Compare skipped ranges with the external ledger and add a recovery test containing mixed message types.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The proposed recovery would skip a trade. We’re holding it until the trade is accounted for. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does tag 36 mean the last skipped number?

It identifies the new next sequence. Here 83 is the last skipped position.

<a id="case-39-01-09"></a>

### 39.01.09 · Duplicate execution — what would you check and do next?

**Syllabus**  Duplicate execution

**Initial report**  A trader sees two fills after a reconnect.

**First question**  Are there two broker execution identities, two observations or two durable effects?

~~~text
grep -F '39.01.09' evidence.tsv
17=E7 32=40 seen_twice second_43=Y broker_fills=1 ledger_postings=2
~~~

> Interview opening • I would compare broker fills with postings. One external execution and two durable effects distinguish a booking defect from a duplicate screen row.

**Diagnosis in this case**  The receiver reapplied one execution during replay. The duplicate changed the ledger.

**Immediate response**  Hold further inconsistent downstream publication. Verify the broker result and correct the extra posting through an approved adjustment.

**Correction and validation**  Persist the scoped execution identity atomically with the effect. Replay twice and verify one 40-share position increase.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’ve identified an extra internal posting and are reconciling it against the broker’s single fill. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Should every report with 43=Y be discarded?

No. The original may never have reached this receiver. Check durable identity and correction semantics.

<a id="case-39-01-10"></a>

### 39.01.10 · Missing execution — what would you check and do next?

**Syllabus**  Missing execution

**Initial report**  A broker confirms a trade absent from positions.

**First question**  Was the report missed on the wire or rejected after receipt?

~~~text
grep -F '39.01.10' evidence.tsv
inbound 35=8 17=E9 150=F parser=OK account_lookup=unmapped queue=quarantine
~~~

> Interview opening • I would distinguish non-receipt from booking failure. The gateway has the fill, so I would follow its account conversion and rejection path.

**Diagnosis in this case**  The gateway received the execution but an unknown account alias prevented booking.

**Immediate response**  Treat exposure as real. Protect risk decisions, verify the account with operations and retain the original event.

**Correction and validation**  Correct the approved mapping and reprocess once. Match E9, cash, position and quarantine depth.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’ve located the execution and are checking the account mapping before updating positions. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Why not ask for a new order?

The existing order already traded. Another order adds exposure and does not repair booking.

<a id="case-39-01-11"></a>

### 39.01.11 · Incorrect checksum — what would you check and do next?

**Syllabus**  Incorrect checksum

**Initial report**  Only messages with a free-text field fail checksum validation.

**First question**  Do raw bytes match the bytes used to compute the trailer?

~~~text
grep -F '39.01.11' evidence.tsv
sender_before_rewrite=pass archived_wire=fail text_changed_after_encode=true
~~~

> Interview opening • I would check bytes at successive boundaries. A difference already present after local formatting points away from transport damage.

**Diagnosis in this case**  An outbound formatting hook changed the encoded payload after the checksum was produced.

**Immediate response**  Isolate the affected build. Preserve a sanitized byte-level fixture and establish which messages the peer accepted.

**Correction and validation**  Finalize encoding before framing. Recheck modulo-256 byte sum through the delimiter before tag 10 and verify parser acceptance.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • A formatting error is preventing acceptance of affected messages. We’re checking each outstanding reference. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Can the pretty-printed log reproduce the result?

Only if exact original bytes and delimiters are restored. Display characters and redaction may change the sum.

<a id="case-39-01-12"></a>

### 39.01.12 · Incorrect BodyLength — what would you check and do next?

**Syllabus**  Incorrect BodyLength

**Initial report**  A decoder rejects certain messages before reading their fields.

**First question**  Does the declared body count match transmitted bytes rather than displayed characters?

~~~text
grep -F '39.01.12' evidence.tsv
9=74 measured_body_bytes=75 text_characters=74
~~~

> Interview opening • I would compare wire bytes with character count before suspecting truncation. The discrepancy follows the multibyte field.

**Diagnosis in this case**  The encoder counted characters under a permitted multibyte text profile. BodyLength was short by one byte.

**Immediate response**  Hold that payload type. Compare the negotiated encoding and exact boundaries. Avoid ad hoc live frame edits.

**Correction and validation**  Use encoded bytes from after the tag 9 delimiter through the delimiter before tag 10. Add multibyte and empty-field tests.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’ve isolated a message-length issue affecting certain text fields. We’re validating a correction. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does BodyLength include the checksum field?

No. It excludes the tag 10 field while including the preceding delimiter.

<a id="case-39-01-13"></a>

### 39.01.13 · Invalid FIX tag — what would you check and do next?

**Syllabus**  Invalid FIX tag

**Initial report**  A new venue attribute generates a session reject.

**First question**  Is the field forbidden for this message or missing in the selected dictionary?

~~~text
grep -F '39.01.13' evidence.tsv
35=3 371=9001 profile=base agreed_extension=9001
~~~

> Interview opening • I would distinguish a genuinely unsupported field from a missing dictionary extension. The agreed profile decides which side to correct.

**Diagnosis in this case**  The receiver loaded the base dictionary instead of the certified extension.

**Immediate response**  Hold affected requests and confirm original order state. Compare tag meaning, type and message placement with the peer.

**Correction and validation**  Deploy matched versioned dictionaries and test valid and invalid contexts without disabling validation.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • A certified field is being rejected. We’re comparing the active configuration with the agreed specification. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does a numeric custom tag guarantee agreement?

No. Both parties must agree on its semantics, type, allowed message and version.

<a id="case-39-01-14"></a>

### 39.01.14 · Invalid repeating group — what would you check and do next?

**Syllabus**  Invalid repeating group

**Initial report**  Only orders with two parties fail parsing.

**First question**  Is the declared count correct and does each group entry start with the expected delimiter field?

~~~text
grep -F '39.01.14' evidence.tsv
453=2 group1=448,447,452 group2=447,452
~~~

> Interview opening • I would check both the declared count and the first field of each entry. A correct count still cannot identify an entry with a missing delimiter field.

**Diagnosis in this case**  The second party lacks its leading PartyID in this FIX profile, so the parser cannot establish the second boundary.

**Immediate response**  Hold malformed submissions. Reconstruct the intended two parties from the approved source. Do not drop an identity to pass validation.

**Correction and validation**  Generate groups from typed entries and test zero, one and multiple parties with the actual dictionary.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The receiving system cannot read one party entry. We’re validating the affected instructions. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Would changing 453 to 1 fix it?

It would misstate the intended parties and leave extra fields. Repair the source mapping.

<a id="case-39-01-15"></a>

### 39.01.15 · Order rejected by counterparty — what would you check and do next?

**Syllabus**  Order rejected by counterparty

**Initial report**  A new order is rejected while other traffic remains healthy.

**First question**  Did the session reject the message or did the broker reject the business instruction?

~~~text
grep -F '39.01.15' evidence.tsv
35=8 150=8 39=8 58=Quantity not round lot qty=125 lot=100
~~~

> Interview opening • I would first establish whether the session or the business request failed. The rejection identifies the route’s permitted quantity increment.

**Diagnosis in this case**  The counterparty processed the request and rejected its quantity under the fictional route’s lot rule.

**Immediate response**  Report the rejection. Obtain client instructions before changing economic terms. Avoid resending unchanged.

**Correction and validation**  Synchronize the eligible lot table and verify both allowed and prohibited quantities in certification.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • The broker declined the requested quantity. We’re confirming the permitted increment with the desk. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Is the FIX session down?

The correlated business rejection indicates a working response path for this request.

<a id="case-39-01-16"></a>

### 39.01.16 · Session disconnect during trading — what would you check and do next?

**Syllabus**  Session disconnect during trading

**Initial report**  The session drops after sending three orders during trading.

**First question**  Which orders crossed the external boundary and how can the desk manage cancels?

~~~text
grep -F '39.01.16' evidence.tsv
out=Q1,Q2,Q3 peer=Q1 working,Q2 filled,Q3 unknown link=down
~~~

> Interview opening • I would separate loss of confirmations from order rejection. Without independent status, Q3 may already be working at the broker.

**Diagnosis in this case**  A transport interruption severed confirmations. The outcome of Q3 remains uncertain even though the other two are known.

**Immediate response**  Use the approved contingency desk for exposure and status. Hold blind retries and record each order separately.

**Correction and validation**  Recover session continuity, reconcile all three including Q3 and test disconnect-after-send handling.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • Confirmations were interrupted. Q3 may remain active and we’re requesting broker confirmation. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Does logout cancel Q1?

Only a confirmed venue-specific cancellation mechanism could establish that. Verify the live order directly.

<a id="case-39-01-17"></a>

### 39.01.17 · Unexpected sequence reset — what would you check and do next?

**Syllabus**  Unexpected sequence reset

**Initial report**  Sequence numbers unexpectedly return to one at midday.

**First question**  Was a bilateral reset agreed for this epoch or did a deployment change startup behavior?

~~~text
grep -F '39.01.17' evidence.tsv
logon 141=Y outbound=1 approved_reset=false new_profile=reset_on_logon
~~~

> Interview opening • I would ask whether both sides agreed to start a new sequence. A local startup flag alone cannot establish a safe reset boundary.

**Diagnosis in this case**  An unintended startup option requested a new sequence epoch during the trading day.

**Immediate response**  Stop automated reconnects. Preserve both journals and agree on the recovery boundary with the counterparty.

**Correction and validation**  Remove the unapproved setting, test the schedule and reconcile old and new business references without merging epochs.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • An unexpected session restart interrupted continuity. We’re comparing both message histories. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Can low numbers alone identify duplicates?

No. Sequence identities are scoped to direction and epoch. Compare business event identities independently.

<a id="case-39-01-18"></a>

### 39.01.18 · Session recovery after failover — what would you check and do next?

**Syllabus**  Session recovery after failover

**Initial report**  The recovery site logs on, but the old site also reconnects.

**First question**  Which instance owns the session and where are the latest checkpoints?

~~~text
grep -F '39.01.18' evidence.tsv
site_A=connected site_B=disconnect duplicate_sender=true A_store=901 B_store=895
~~~

> Interview opening • I would check for two active writers before treating this as ordinary replay lag. The unfenced site makes reconnecting the standby unsafe.

**Diagnosis in this case**  The old site was never fenced and the standby had an older journal. A successful Logon did not prove safe ownership.

**Immediate response**  Suspend duplicate ownership through the approved failover control. Preserve both stores before reconciling.

**Correction and validation**  Enforce a single outbound owner, restore the authoritative checkpoint and validate replay plus broker order state.

**Escalation**  Involve FIX operations and the counterparty session owner.

> Client update • We’re confirming that only one route can send and reconciling activity across both sites. Please check with the dealing desk before any resubmission. We’ll update you within ten minutes.

**Interview follow-up**  Why not pick the higher number automatically?

A higher cursor can include unsent or divergent history. Verify peer acceptance and durable message contents.

### Quick revision

Compare receipt and dispatch journals by sender, target, session epoch and sequence. A wire event and its economic result need separate proof.

### Solved practice

**The desk cannot route through session S1 at the open. Did the process start, the scheduled connection open or the peer reject Logon?**

Hint — schedule=08:00Z now=07:05Z expected_open=07:00Z attempts=0

**Solution**  The configured UTC window missed the venue’s seasonal shift. No connection was attempted. Use an approved alternative for eligible new work. Avoid a second unscheduled session. Version calendars by venue timezone. Test both seasonal boundaries and verify one Logon plus a business response.

**The recovery site logs on, but the old site also reconnects. Which instance owns the session and where are the latest checkpoints?**

Hint — site_A=connected site_B=disconnect duplicate_sender=true A_store=901 B_store=895

**Solution**  The old site was never fenced and the standby had an older journal. A successful Logon did not prove safe ownership. Suspend duplicate ownership through the approved failover control. Preserve both stores before reconciling. Enforce a single outbound owner, restore the authoritative checkpoint and validate replay plus broker order state.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)

---

<a id="ch-39-02"></a>

## 39.02  Order and Trading Scenarios

Follow one instruction from original intent through execution, allocation and the user view. Confirm working quantity independently of local presentation. Join the intent, accepted amendments, executions and broker state. Compare the authoritative journal with the component serving the reported value. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-02-01"></a>

### 39.02.01 · Order not reaching broker — what would you check and do next?

**Syllabus**  Order not reaching broker

**Initial report**  The user has a receipt but the broker sees no order.

**First question**  Did the instruction leave the OMS or only enter its journal?

~~~text
grep -F '39.02.01' evidence.tsv
Q1 state=ACCEPTED outbox=READY consumer=paused outbound_count=0
~~~

> Interview opening • I would separate broker silence from an unsent request. An unclaimed relay record and no outbound event point to dispatch.

**Diagnosis in this case**  A paused relay left the command durable but unsent.

**Immediate response**  Verify all outbound paths and any expiry before resuming. Do not submit a fresh order for the same intent.

**Correction and validation**  Monitor oldest unpublished intent and restore the relay with idempotent dispatch. Verify broker receipt once.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The instruction is queued internally. We’re confirming whether it is still valid for release. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if the price is now stale?

Ask the desk to revalidate intent and time in force before releasing delayed work.

<a id="case-39-02-02"></a>

### 39.02.02 · Order accepted but missing from blotter — what would you check and do next?

**Syllabus**  Order accepted but missing from blotter

**Initial report**  A broker acknowledgement exists but the dealer’s blotter is empty.

**First question**  Is the durable state missing or has the display projection fallen behind?

~~~text
grep -F '39.02.02' evidence.tsv
order=Q2 ledger_version=9 view_version=6 view_worker=stopped
~~~

> Interview opening • I would compare the accepted version with the screen’s last applied version. That tests a stale view without creating another order.

**Diagnosis in this case**  The read model stopped consuming at version 6. The accepted order still exists.

**Immediate response**  Provide the verified state through the approved desk channel. Prevent resubmission while visibility is impaired.

**Correction and validation**  Resume from the durable checkpoint. Compare view and ledger at version 9 and add a projection-age alarm.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We found the accepted instruction. The order screen is behind and we’re confirming its current status. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid deleting the order cache first?

A cache refill from the same stale projection cannot restore missing events.

<a id="case-39-02-03"></a>

### 39.02.03 · Order stuck in Pending New — what would you check and do next?

**Syllabus**  Order stuck in Pending New

**Initial report**  Pending New persists beyond the route deadline.

**First question**  Is the broker undecided or is a valid reply waiting for correlation?

~~~text
grep -F '39.02.03' evidence.tsv
out 11=00073 peer 11=00073 local_lookup=73 unmatched_ack=1
~~~

> Interview opening • I would compare raw identifiers before assuming the broker missed the order. Removing zeros can orphan a valid reply.

**Diagnosis in this case**  Numeric conversion removed leading zeros from a string identifier.

**Immediate response**  Treat the broker-confirmed order as live. Hold resubmission and link the original records under review.

**Correction and validation**  Keep identifier strings exact and replay the unmatched acknowledgement once. Test padded and case-sensitive IDs.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • A response could not be matched automatically. We’re checking it against the original order reference. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Could 73 and 00073 refer to different orders?

Yes. Follow the agreed identifier scope and never merge them on appearance.

<a id="case-39-02-04"></a>

### 39.02.04 · Order stuck in Pending Cancel — what would you check and do next?

**Syllabus**  Order stuck in Pending Cancel

**Initial report**  A cancellation has been pending for 40 seconds.

**First question**  Was cancel acceptance final or did the venue reject it after a fill?

~~~text
grep -F '39.02.04' evidence.tsv
35=9 original=Q4 reason=too_late external_status=Filled local_cancel=PENDING
~~~

> Interview opening • I would verify both the order and the cancel. A rejected cancel can coexist with a fully executed order, making another cancel ineffective.

**Diagnosis in this case**  The cancel-reject handler failed to update the local pending state. The original order completed.

**Immediate response**  Confirm executions and stop repeat cancels. Preserve the original order and rejection chain.

**Correction and validation**  Apply the authoritative terminal state and test fill-before-cancel-reject ordering. Verify zero working quantity.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The original order completed. We’re correcting the outstanding cancel display and checking the trade details. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Does a cancel reject imply the original order was rejected?

No. It describes the cancellation request. Determine the original order’s state separately.

<a id="case-39-02-05"></a>

### 39.02.05 · Order stuck in Pending Replace — what would you check and do next?

**Syllabus**  Order stuck in Pending Replace

**Initial report**  A price change remains Pending Replace after a broker reply.

**First question**  Does the replacement link to the most recent accepted identifier?

~~~text
grep -F '39.02.05' evidence.tsv
accepted=K2 replace=K3 41=K1 peer=unknown_original
~~~

> Interview opening • I would test delayed acceptance against rejection of an obsolete reference. The accepted chain head determines which terms remain live.

**Diagnosis in this case**  The adapter referenced the old chain head. The broker did not accept the requested amendment.

**Immediate response**  Show the verified working terms for K2. Prevent trading as if K3 were active.

**Correction and validation**  Build references from the accepted chain under the bilateral profile. Test consecutive replaces and rejection recovery.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The requested change was not accepted. We’re confirming the terms still in force. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if a fill arrived against K2?

Apply it to the live order lineage before assessing remaining replaceable quantity.

<a id="case-39-02-06"></a>

### 39.02.06 · Partial fill missing — what would you check and do next?

**Syllabus**  Partial fill missing

**Initial report**  The first of two partial fills is absent from the execution list.

**First question**  Did a later cumulative report overwrite the earlier execution?

~~~text
grep -F '39.02.06' evidence.tsv
broker=E1:30,E2:20 ledger=E2:20 key=order_id
~~~

> Interview opening • I would match individual fills before blaming a feed gap. Two distinct receipts collapsing onto one order key points to storage.

**Diagnosis in this case**  The writer keyed a fill row only by order, so the second fill replaced the first.

**Immediate response**  Verify both broker executions and account for 50 shares. Hold dependent allocations until repaired.

**Correction and validation**  Store immutable execution identities and rebuild the derived order totals. Reconcile both rows and late corrections.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’re reconstructing the fill breakdown from broker records and checking the resulting position. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why not insert 50 as another fill?

The existing 20 would be double counted. Preserve distinct economic events.

<a id="case-39-02-07"></a>

### 39.02.07 · Incorrect average price — what would you check and do next?

**Syllabus**  Incorrect average price

**Initial report**  The displayed average price is 11 for unequal fills.

**First question**  Was the average weighted by quantity and were costs included?

~~~text
grep -F '39.02.07' evidence.tsv
100@10 300@12 ui=11 fees=excluded
~~~

> Interview opening • I would recalculate from quantities and prices before testing fees. An equal-weight mean explains the difference in this gross display.

**Diagnosis in this case**  The display averaged two prices equally. Gross consideration 4,600 divided by 400 gives 11.50.

**Immediate response**  Communicate the verified weighted price and isolate incorrect reporting. Do not alter actual fills.

**Correction and validation**  Compute sums of quantity times price over valid fills divided by net applicable quantity. Test busts and zero quantity.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The quantity-weighted price is 11.50. We’re checking other affected averages before correcting the display. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Should a commission change this average?

Only if the displayed metric explicitly includes costs. Label gross fill price separately from net cost.

<a id="case-39-02-08"></a>

### 39.02.08 · Duplicate order — what would you check and do next?

**Syllabus**  Duplicate order

**Initial report**  A timeout is followed by two broker orders.

**First question**  Are these duplicate displays or two independent live instructions?

~~~text
grep -F '39.02.08' evidence.tsv
intent=I8 attempts=2 client_ids=A8,B8 broker_ids=71,72
~~~

> Interview opening • I would distinguish one displayed twice from two accepted instructions. Independent broker order IDs increase real exposure.

**Diagnosis in this case**  The retry allocated a fresh business identity after an uncertain outcome. Both orders were accepted.

**Immediate response**  Escalate the combined exposure and obtain authority for any cancellation. Check fills on both before acting.

**Correction and validation**  Reuse a durable intent key and look up status after timeout. Simulate response loss and verify one broker order.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • Two orders were accepted. The desk is reviewing live exposure and any required cancellations. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why not remove the second row locally?

The external order can remain live. A local deletion also destroys recovery evidence.

<a id="case-39-02-09"></a>

### 39.02.09 · Overfilled order — what would you check and do next?

**Syllabus**  Overfilled order

**Initial report**  A parent of 1,000 shows 1,050 executed.

**First question**  Is this a repeated execution or real overfill across routes?

~~~text
grep -F '39.02.09' evidence.tsv
distinct_fills=A:600,B:450 previous_cancel_A=pending
~~~

> Interview opening • I would compare late executions with child cancellation times. A second valid fill during reallocation differs from a duplicated report.

**Diagnosis in this case**  Quantity was reallocated before cancellation was final. A late A fill pushed total execution 50 above the parent.

**Immediate response**  Stop further children, confirm all live exposure and escalate the 50-share excess to trading control. Do not place an offset without authority.

**Correction and validation**  Reserve pending-cancel quantities until terminal confirmation. Test simultaneous cross-route fills.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • Confirmed executions exceed the target by 50 units. The desk is managing the excess exposure. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Can the parent total simply be capped at 1,000?

No. Report actual executions and resolve any excess through authorized processes.

<a id="case-39-02-10"></a>

### 39.02.10 · Parent and child mismatch — what would you check and do next?

**Syllabus**  Parent and child mismatch

**Initial report**  The parent shows 200 filled while children show 350.

**First question**  Are all children linked to the active parent version?

~~~text
grep -F '39.02.10' evidence.tsv
A=200 B=150 B.parent=prior_version rollup=current_only
~~~

> Interview opening • I would rebuild all child links across amendments. A missing predecessor can make a correct broker total appear too large.

**Diagnosis in this case**  The aggregation excluded a valid child created before amendment.

**Immediate response**  Verify the stable parent lineage and prevent additional slicing on the understated total.

**Correction and validation**  Aggregate by durable lineage across versions. Test amendment with live children and confirm 350 counted once.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’re checking the parent total against all child activity, including earlier versions. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Do cancelled children contribute fills?

Their confirmed historical executions still contribute even when no leaves remain.

<a id="case-39-02-11"></a>

### 39.02.11 · Broker shows Filled while OMS shows New — what would you check and do next?

**Syllabus**  Broker shows Filled while OMS shows New

**Initial report**  The broker reports Filled but the OMS still shows New.

**First question**  Did a stale status arrive after the fill or is the execution absent?

~~~text
grep -F '39.02.11' evidence.tsv
event_21=Filled event_20=New arrival_order=21,20 ledger_fill=100
~~~

> Interview opening • I would check for an absent fill and then a state regression. A recorded fill followed by an older version points to the display update order.

**Diagnosis in this case**  A late lower-version update regressed the local display after a complete fill.

**Immediate response**  Protect against rerouting and confirm final quantity and position independently.

**Correction and validation**  Apply version-aware transitions with explicit correction events. Replay both arrival orders and compare final state.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The broker reports a fill. We’re reconciling it and correcting the outdated order view. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Should all terminal states be immutable?

A legitimate bust or correction can change economics. Handle that through an authorized explicit transition.

<a id="case-39-02-12"></a>

### 39.02.12 · Incorrect order routing — what would you check and do next?

**Syllabus**  Incorrect order routing

**Initial report**  A limit order reaches venue Y instead of restricted venue X.

**First question**  Was the constraint lost before route evaluation or ignored by the rule?

~~~text
grep -F '39.02.12' evidence.tsv
intent.allowed=X normalized.allowed=empty rule=default_Y
~~~

> Interview opening • I would compare the original venue restriction with the final serialized order. A missing restriction changes the investigation from venue choice to control failure.

**Diagnosis in this case**  The adapter dropped the venue restriction and treated missing eligibility as unrestricted.

**Immediate response**  Isolate the mapping and obtain broker status for affected live orders. Alert trading and control owners.

**Correction and validation**  Require explicit eligible venues and fail closed on missing constraints. Verify both route selection and outbound destination.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’ve paused the affected routing rule while we verify venue compliance and outstanding orders. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Can a better execution price justify the route?

Price alone cannot override a client instruction or mandatory eligibility rule.

<a id="case-39-02-13"></a>

### 39.02.13 · Incorrect account — what would you check and do next?

**Syllabus**  Incorrect account

**Initial report**  The confirmation references the wrong client account.

**First question**  Where did the account first differ from approved intent?

~~~text
grep -F '39.02.13' evidence.tsv
intent=A9 mapper=A9 outbound_tag1=B9 broker=B9
~~~

> Interview opening • I would compare the account before and after broker mapping. A correct original followed by an override rules out an entry mistake.

**Diagnosis in this case**  A broker-specific override replaced the correct account during serialization.

**Immediate response**  Stop affected activity and escalate to operations and compliance. Preserve both original and external records without manual relabeling.

**Correction and validation**  Correct scoped mapping and test cross-account denials. Validate any approved correction through settlement records.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The transmitted account differed from the original instruction. We’ve escalated for a controlled review. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Why is editing the blotter inadequate?

Broker books, custody, reporting and entitlement history could still refer to the wrong account.

<a id="case-39-02-14"></a>

### 39.02.14 · Incorrect broker selection — what would you check and do next?

**Syllabus**  Incorrect broker selection

**Initial report**  The venue is correct but the selected broker violates the mandate.

**First question**  Was the broker allowed before scoring began?

~~~text
grep -F '39.02.14' evidence.tsv
allowed=B1 candidates=B1,B2 winner=B2 sort=lowest_cost
~~~

> Interview opening • I would reproduce eligibility independently of price ranking. A cheaper broker can still be ineligible for this mandate.

**Diagnosis in this case**  Cost ranking ran over every broker before the eligibility filter.

**Immediate response**  Hold the affected policy and confirm any executed instructions with the desk. Avoid automatic reroute of live orders.

**Correction and validation**  Filter eligibility first, then rank. Test a cheaper ineligible broker and an empty eligible set.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • Broker selection is under review. We’re confirming eligibility before this route is used again. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if no eligible broker remains?

Reject or hold under policy and seek authorized instruction. Never silently widen the mandate.

<a id="case-39-02-15"></a>

### 39.02.15 · Missing allocations — what would you check and do next?

**Syllabus**  Missing allocations

**Initial report**  Executed quantity is 1,000 but allocations total 900.

**First question**  Is the remainder unallocated or did a downstream account reject it?

~~~text
grep -F '39.02.15' evidence.tsv
A=600 B=300 C=100 rejected reason=inactive
~~~

> Interview opening • I would distinguish an unexecuted trade from an incomplete distribution. Accepted quantity by destination identifies the outstanding balance.

**Diagnosis in this case**  The inactive destination left a 100-share allocation break.

**Immediate response**  Hold final certification, locate the approved allocation instruction and escalate before the cutoff.

**Correction and validation**  Validate eligible destination accounts before publication. Correct under approval and match all 1,000 to confirmations.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The trade has a 100-share allocation difference. We’re checking the permitted destination. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Can the remainder be assigned pro rata?

Only under authorized allocation instructions. Convenience cannot determine beneficial ownership.

<a id="case-39-02-16"></a>

### 39.02.16 · Incorrect position — what would you check and do next?

**Syllabus**  Incorrect position

**Initial report**  A position is 80 shares too high after a trade bust.

**First question**  Was the original posting reversed on the correct account and date?

~~~text
grep -F '39.02.16' evidence.tsv
opening=500 buy_E1=80 bust_ref=E1 projection=580 ledger=500
~~~

> Interview opening • I would compare the signed event stream with the position view. A reversal in the ledger alone shows why replaying another trade would be wrong.

**Diagnosis in this case**  The position projection ignored the reversal while the ledger applied it.

**Immediate response**  Use the verified 500 for controlled risk decisions and isolate the stale view. Avoid reversing the ledger twice.

**Correction and validation**  Implement referenced reversals in the projection and test duplicate busts. Verify projection and ledger agree.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • The position display is missing a reversal. We’re reconciling the affected balance. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  What if the reversal arrives before E1?

Park it under the original reference and reconcile the missing predecessor before publishing.

<a id="case-39-02-17"></a>

### 39.02.17 · Incorrect P&L — what would you check and do next?

**Syllabus**  Incorrect P&L

**Initial report**  The desk sees positive P&L on a losing short position.

**First question**  Are quantity sign, currency, mark and valuation time aligned?

~~~text
grep -F '39.02.17' evidence.tsv
short=100 entry=50 mark=52 ui=+200 costs=0
~~~

> Interview opening • I would hold the mark and currency constant and recompute with the signed position. That isolates direction from price-feed error.

**Diagnosis in this case**  The view used absolute quantity. Signed quantity −100 times a price increase of 2 gives −200.

**Immediate response**  Flag affected valuations and verify positions and marks before users rely on the report.

**Correction and validation**  Preserve side in signed exposure and test long, short, partial close and currency conversion cases.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • A short position was displayed with the wrong profit direction. We’re checking related totals. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Do borrow charges improve short P&L?

A payable borrow charge reduces net performance. Keep gross market movement separate from financing.

<a id="case-39-02-18"></a>

### 39.02.18 · Trade reconciliation break — what would you check and do next?

**Syllabus**  Trade reconciliation break

**Initial report**  Reconciliation finds equal quantities but a cash difference of 25.

**First question**  Do both sources use gross or net proceeds for the same execution?

~~~text
grep -F '39.02.18' evidence.tsv
sell=100@20 internal=2000 broker=1975 fee=25
~~~

> Interview opening • I would align currency, fees and settlement basis before alleging a missing trade. A difference equal to documented costs supports a basis mismatch.

**Diagnosis in this case**  A gross internal trade amount was compared with net broker proceeds.

**Immediate response**  Document the break and verify the fee schedule. Avoid creating an artificial trade adjustment.

**Correction and validation**  Reconcile gross, fee and net legs separately. Test 2,000 minus 25 equals 1,975 and check the posting account.

**Escalation**  Involve trading control, the broker and the ledger owner.

> Client update • We’re reconciling the gross trade amount with the broker’s proceeds after charges. Please hold any repeat instruction until the desk confirms the outcome. We’ll update you within ten minutes.

**Interview follow-up**  Does equal net cash prove all trades matched?

No. Offsetting misbookings can net to the same amount. Compare scoped execution populations too.

### Quick revision

Join the intent, accepted amendments, executions and broker state. Compare the authoritative journal with the component serving the reported value.

### Solved practice

**The user has a receipt but the broker sees no order. Did the instruction leave the OMS or only enter its journal?**

Hint — Q1 state=ACCEPTED outbox=READY consumer=paused outbound_count=0

**Solution**  A paused relay left the command durable but unsent. Verify all outbound paths and any expiry before resuming. Do not submit a fresh order for the same intent. Monitor oldest unpublished intent and restore the relay with idempotent dispatch. Verify broker receipt once.

**Reconciliation finds equal quantities but a cash difference of 25. Do both sources use gross or net proceeds for the same execution?**

Hint — sell=100@20 internal=2000 broker=1975 fee=25

**Solution**  A gross internal trade amount was compared with net broker proceeds. Document the break and verify the fee schedule. Avoid creating an artificial trade adjustment. Reconcile gross, fee and net legs separately. Test 2,000 minus 25 equals 1,975 and check the posting account.

### Further reading

- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [DTCC — The lifecycle of a trade](https://www.dtcc.com/-/media/Files/pdfs/white-paper/26564_LifeCycleTrade_Infographic-v2.pdf)

---

<a id="ch-39-03"></a>

## 39.03  Market Data Scenarios

An apparently plausible quote can be more dangerous than a blank screen. Establish source, listing, age, entitlement and sequence continuity before relying on it. Compare source, receiver and client timestamps for one instrument. Check venue state and sequence continuity against a healthy receiver. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-03-01"></a>

### 39.03.01 · Stale market data — what would you check and do next?

**Syllabus**  Stale market data

**Initial report**  Quotes look unchanged despite an active market.

**First question**  Are source events missing or is a downstream publisher frozen?

~~~text
grep -F '39.03.01' evidence.tsv
feed_age=12ms cache_age=64s publisher_offset=stalled
~~~

> Interview opening • I would compare exchange age with the last published update. Fresh inputs and an old cache isolate the distribution path.

**Diagnosis in this case**  A stuck publisher left the cache stale while the input remained current.

**Immediate response**  Mark prices stale and hold dependent automated decisions under policy. Use only an approved alternate.

**Correction and validation**  Recover the publisher from a consistent snapshot and monitor source-to-display age. Verify fresh quotes at the client.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The displayed price is stale. We’re restoring publication and checking quote age. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why not refresh the browser?

It reloads the same stale cache.

<a id="case-39-03-02"></a>

### 39.03.02 · Missing instrument prices — what would you check and do next?

**Syllabus**  Missing instrument prices

**Initial report**  Only a newly listed instrument has no price.

**First question**  Is the source silent or is the subscription absent from the active set?

~~~text
grep -F '39.03.02' evidence.tsv
reference_added=08:59 snapshot_cutoff=08:45 subscribed=false
~~~

> Interview opening • I would compare listing time against the subscription snapshot. An instrument never requested differs from an inactive market.

**Diagnosis in this case**  The daily subscription build excluded a late listing.

**Immediate response**  Alert the desk and request an authorized incremental subscription. Avoid substituting a similar ticker.

**Correction and validation**  Refresh on reference changes and validate initial snapshot plus subsequent updates for new listings.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The new listing was missing from the subscription set. We’re validating coverage. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  What if the venue has no trades yet?

Check book quotes, listing status and feed control messages. No trade alone does not establish failure.

<a id="case-39-03-03"></a>

### 39.03.03 · Market data delay — what would you check and do next?

**Syllabus**  Market data delay

**Initial report**  Quotes arrive three seconds late every opening minute.

**First question**  Is latency already present at receipt or introduced locally?

~~~text
grep -F '39.03.03' evidence.tsv
source_to_receive=4ms receive_to_publish=3010ms backlog=42000
~~~

> Interview opening • I would compare incoming age with normalization queue age. Local growth under a timely source points to processing capacity.

**Diagnosis in this case**  Local normalization fell behind the opening burst.

**Immediate response**  Protect critical subscriptions and mark delayed values. Avoid pretending queued old quotes are current.

**Correction and validation**  Profile the slow stage and capacity-test peak bursts. Verify queue drain and tail age against the display objective.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Opening volumes delayed local price processing. We’re checking how far the feed is behind. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Can you drop old messages?

Only where a complete replacement is valid. A delta-based book requires continuity or a fresh snapshot.

<a id="case-39-03-04"></a>

### 39.03.04 · Incorrect bid or ask — what would you check and do next?

**Syllabus**  Incorrect bid or ask

**Initial report**  The best offer is displayed as the best bid.

**First question**  Was the wire side correct and which side changed on normalization?

~~~text
grep -F '39.03.04' evidence.tsv
source_side=offer decoded_side=bid price=101.25
~~~

> Interview opening • I would compare one raw side with its normalized value. Consistent inversion across instruments points away from an isolated bad quote.

**Diagnosis in this case**  A new feed adapter inverted its side enumeration.

**Immediate response**  Suspend the affected book and switch to an independently verified source where permitted.

**Correction and validation**  Correct the versioned field map, rebuild the book and test asymmetric bid and ask fixtures.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Bid and offer labels may be reversed on this feed. We’ve flagged affected quotes for review. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why use asymmetric prices?

Equal values could conceal a swapped side during testing.

<a id="case-39-03-05"></a>

### 39.03.05 · Crossed market — what would you check and do next?

**Syllabus**  Crossed market

**Initial report**  The screen shows a bid of 101 and an ask of 100.

**First question**  Are both quotes current and from comparable venues and phases?

~~~text
grep -F '39.03.05' evidence.tsv
bid=X@13:30:04 ask=Y@13:29:54 Y_feed=stale
~~~

> Interview opening • I would compare the age of each side before calling a real cross. One expired quote makes the combined spread unreliable.

**Diagnosis in this case**  The consolidator combined a current bid with an expired ask.

**Immediate response**  Flag the composite invalid under the freshness rule. Do not infer an executable opportunity.

**Correction and validation**  Apply per-source freshness and phase checks. Validate against synchronized source books before restoring.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The displayed cross combines quotes from different times. We’re refreshing both sides. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Could a cross ever be genuine?

Yes. Separate venues and timing can create a transient cross. Investigate source eligibility and clocks before classifying it.

<a id="case-39-03-06"></a>

### 39.03.06 · Sequence gap — what would you check and do next?

**Syllabus**  Sequence gap

**Initial report**  The book handler receives sequence 504 after 501.

**First question**  Was the gap local or already present upstream?

~~~text
grep -F '39.03.06' evidence.tsv
channel=7 last=501 next=504 recovery=502,503 available
~~~

> Interview opening • I would exclude a sequence reset first. Two missing updates inside one epoch invalidate a book built only from later increments.

**Diagnosis in this case**  Two increments were missing on the primary path. The current book is incomplete.

**Immediate response**  Pause publication for the affected channel and buffer later updates within limits.

**Correction and validation**  Replay 502 and 503 then apply 504 once. Compare against an independent snapshot and monitor gap age.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Two updates are missing. We’re rebuilding the book and verifying continuity. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  What if recovery history expired?

Load a consistent snapshot with known sequence and apply only the contiguous suffix.

<a id="case-39-03-07"></a>

### 39.03.07 · Packet loss — what would you check and do next?

**Syllabus**  Packet loss

**Initial report**  A feed loses packets on one host during bursts.

**First question**  Do other receivers miss the same sequence numbers?

~~~text
grep -F '39.03.07' evidence.tsv
receiver_A drops=800 receiver_B=0 switch_mirror=complete A_rx_overrun=800
~~~

> Interview opening • I would compare upstream and host counters over the same burst. A rising local drop counter narrows the loss to the receiver.

**Diagnosis in this case**  The host receive ring overflowed before processing consumed the burst.

**Immediate response**  Use the verified redundant path and recover missing updates. Avoid blanket buffer changes during the incident.

**Correction and validation**  Tune receive capacity and processing affinity in rehearsal. Test burst loss, sequence continuity and latency.

**Escalation**  Involve the market data owner and affected desk.

> Client update • One receiver dropped price updates. We’re checking independent coverage and rebuilding affected books. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why can a larger buffer be misleading?

It can reduce drops while increasing residence time and stale pricing.

<a id="case-39-03-08"></a>

### 39.03.08 · Feed handler failure — what would you check and do next?

**Syllabus**  Feed handler failure

**Initial report**  The feed process is alive but no subscriptions update.

**First question**  Is the decoder progressing or stuck on one input?

~~~text
grep -F '39.03.08' evidence.tsv
socket_bytes=rising decoded_count=flat repeated_schema_error=v5
~~~

> Interview opening • I would separate absent packets from unreadable packets. Consistent decoding errors beginning at a format change favor incompatibility.

**Diagnosis in this case**  A schema change left the decoder repeatedly rejecting incoming messages.

**Immediate response**  Isolate the affected channel. Use a compatible certified handler and discard invalid derived state.

**Correction and validation**  Add schema compatibility gates, parse-failure alerts and a snapshot rebuild test. Verify decoded sequence and prices.

**Escalation**  Involve the market data owner and affected desk.

> Client update • Messages are arriving in a format the current reader cannot process. We’re validating compatibility. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why does process monitoring miss this?

The process remains alive while useful work has stopped.

<a id="case-39-03-09"></a>

### 39.03.09 · Missing subscription — what would you check and do next?

**Syllabus**  Missing subscription

**Initial report**  Market data disappears only after reconnect.

**First question**  Did the new session restore the desired subscription set?

~~~text
grep -F '39.03.09' evidence.tsv
desired=240 active=0 login=OK restore_callback=skipped
~~~

> Interview opening • I would check subscription acknowledgements after reconnect. A healthy transport alone cannot confirm that instruments were requested again.

**Diagnosis in this case**  Session recovery restored transport but failed to reissue subscriptions.

**Immediate response**  Hold stale-dependent functions and request the approved subscription set once.

**Correction and validation**  Reconcile desired with acknowledged subscriptions after each reconnect. Require snapshots for all 240 before full readiness.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The feed reconnected, but some subscriptions did not resume. We’re checking the full instrument list. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  What if only 239 return?

Identify the missing instrument and its criticality. Keep its state unavailable and check denial or source status.

<a id="case-39-03-10"></a>

### 39.03.10 · Incorrect symbol mapping — what would you check and do next?

**Syllabus**  Incorrect symbol mapping

**Initial report**  Two listings share a ticker and users see the wrong currency.

**First question**  Which identifier and market select the actual listing?

~~~text
grep -F '39.03.10' evidence.tsv
input=ALD venue=Y expected=EUR lookup_key=ALD returned=X/USD
~~~

> Interview opening • I would join venue and listing identifiers before price comparison. A shared ticker can identify different securities.

**Diagnosis in this case**  A ticker-only cache key collapsed distinct listings.

**Immediate response**  Quarantine affected prices and orders. Confirm the correct listing independently.

**Correction and validation**  Include venue, instrument identity and effective version in cache keys. Invalidate old mappings and test both listings.

**Escalation**  Involve the market data owner and affected desk.

> Client update • The displayed quote may belong to another listing. We’re verifying venue and instrument identity. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Would adding currency alone solve it?

Multiple listings can share currency. Use the agreed unique listing key.

<a id="case-39-03-11"></a>

### 39.03.11 · Market data entitlement issue — what would you check and do next?

**Syllabus**  Market data entitlement issue

**Initial report**  One team receives delayed prices while another receives live data.

**First question**  Is this an entitlement decision or transport lag?

~~~text
grep -F '39.03.11' evidence.tsv
profile=DELAYED_15M source_age=15m live_grant=absent
~~~

> Interview opening • I would compare rights before diagnosing a slow feed. A contractual delay should follow the user group across healthy devices.

**Diagnosis in this case**  The selected user group has only delayed rights.

**Immediate response**  Identify the approved entitlement and explain the delay. Avoid sharing another user’s real-time stream.

**Correction and validation**  Route valid changes through the permission owner and verify both permitted and restricted profiles after sync.

**Escalation**  Involve the market data owner and affected desk.

> Client update • This profile currently permits delayed prices. We’re verifying the approved data access. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Why not grant temporary live data?

Market-data rights can be contractually constrained. An authorized approval is required.

<a id="case-39-03-12"></a>

### 39.03.12 · Incorrect corporate action adjustment — what would you check and do next?

**Syllabus**  Incorrect corporate action adjustment

**Initial report**  A two-for-one split leaves historical prices a quarter of their old value.

**First question**  Were vendor prices already adjusted before local processing?

~~~text
grep -F '39.03.12' evidence.tsv
raw_close=100 vendor_adjusted=50 display=25 local_factor=0.5
~~~

> Interview opening • I would compare raw, vendor-adjusted and locally adjusted series on the effective date. Two applications of one factor explain the discontinuity.

**Diagnosis in this case**  Both vendor and local systems applied the split factor.

**Immediate response**  Isolate affected history and derived analytics. Preserve original and adjusted series separately.

**Correction and validation**  Record adjustment basis and effective date. Apply once and verify historical price 50 with consistent quantity treatment.

**Escalation**  Involve the market data owner and affected desk.

> Client update • We identified a repeated split adjustment and are reconciling the historical series. Use only the approved price source until we confirm coverage. We’ll update you within ten minutes.

**Interview follow-up**  Should today’s raw trade prints be divided again?

No. Apply the selected historical basis only where required by the series contract.

### Quick revision

Compare source, receiver and client timestamps for one instrument. Check venue state and sequence continuity against a healthy receiver.

### Solved practice

**Quotes look unchanged despite an active market. Are source events missing or is a downstream publisher frozen?**

Hint — feed_age=12ms cache_age=64s publisher_offset=stalled

**Solution**  A stuck publisher left the cache stale while the input remained current. Mark prices stale and hold dependent automated decisions under policy. Use only an approved alternate. Recover the publisher from a consistent snapshot and monitor source-to-display age. Verify fresh quotes at the client.

**A two-for-one split leaves historical prices a quarter of their old value. Were vendor prices already adjusted before local processing?**

Hint — raw_close=100 vendor_adjusted=50 display=25 local_factor=0.5

**Solution**  Both vendor and local systems applied the split factor. Isolate affected history and derived analytics. Preserve original and adjusted series separately. Record adjustment basis and effective date. Apply once and verify historical price 50 with consistent quantity treatment.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [FINRA / Corporate actions](https://syndication.finra.org/content/corporate-actions-public-companies-what-you-should-know)

---

<a id="ch-39-04"></a>

## 39.04  Linux Scenarios

Investigate a process without losing the only healthy route or overwriting the evidence. Commands in the sample output describe authorized read-only observations. Identify host, process start time and workload. Compare the last good interval with thread, filesystem or supervisor evidence and the application completion rate. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-04-01"></a>

### 39.04.01 · High CPU — what would you check and do next?

**Syllabus**  High CPU

**Initial report**  One gateway core stays busy while throughput falls.

**First question**  Which thread is runnable and does its work advance?

~~~text
grep -F '39.04.01' evidence.tsv
top -H -p 4201 → tid 4242 99% CPU, repeated empty polls, completed=0
~~~

> Interview opening • I would compare CPU with completed work. A hot thread repeatedly polling an empty queue suggests spinning rather than useful throughput.

**Diagnosis in this case**  A retry loop spins on an empty queue rather than blocking.

**Immediate response**  Preserve a short authorized profile and isolate the affected worker if redundancy is verified. Avoid stopping the only session owner.

**Correction and validation**  Use a blocking wait or bounded backoff. Verify idle CPU falls and wake-up latency passes burst tests.

**Escalation**  Involve the service owner and platform on-call.

> Client update • One process is using capacity without progressing. We’re protecting order processing while we isolate it. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Does 100% always mean the whole machine is saturated?

A single thread can consume one logical CPU while other cores are idle.

<a id="case-39-04-02"></a>

### 39.04.02 · High memory — what would you check and do next?

**Syllabus**  High memory

**Initial report**  Memory usage rises as the opening queue grows.

**First question**  Are bytes retained after the queue drains?

~~~text
grep -F '39.04.02' evidence.tsv
/proc/4201/status VmRSS=4GiB queue=900k drained_RSS=720MiB
~~~

> Interview opening • I would plot memory against retained work and remeasure after drain. A falling baseline weakens the leak hypothesis.

**Diagnosis in this case**  Queued payloads explain the transient growth in this run. A permanent leak is not established.

**Immediate response**  Bound admission and protect cancel capacity. Do not drop acknowledged orders to free memory.

**Correction and validation**  Budget bytes per queue item and monitor age and resident memory together. Repeat equal load and drain cycles.

**Escalation**  Involve the service owner and platform on-call.

> Client update • Queued work increased memory use. We’re monitoring the backlog and checking processing times as it clears. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why might RSS stay above baseline?

Allocator arenas, shared mappings and caches can retain pages even after logical objects are freed.

<a id="case-39-04-03"></a>

### 39.04.03 · Memory leak — what would you check and do next?

**Syllabus**  Memory leak

**Initial report**  Each completed batch raises the idle memory floor.

**First question**  Does retained live memory grow after equal work and cleanup?

~~~text
grep -F '39.04.03' evidence.tsv
heap profile live_after_drain=80,120,160MiB retained_owner=completed_jobs
~~~

> Interview opening • I would compare retained references after equal completed batches. Growth in a registry of finished jobs outlasting the queue supports a leak.

**Diagnosis in this case**  The completed-job registry retained references after processing ended.

**Immediate response**  Collect bounded evidence. Rotate a drained replica under approval before exhaustion, preserving checkpoints.

**Correction and validation**  Expire entries under a tested retention policy. Run a soak and compare live objects after multiple drains.

**Escalation**  Involve the service owner and platform on-call.

> Client update • Completed jobs are still consuming memory. We’re controlling load while the cleanup issue is corrected. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Can a leak be reachable?

Yes. A container can retain objects indefinitely even when a tool classifies them as reachable.

<a id="case-39-04-04"></a>

### 39.04.04 · Disk full — what would you check and do next?

**Syllabus**  Disk full

**Initial report**  The order journal reports no space left.

**First question**  Is the filesystem out of blocks, inodes or a quota?

~~~text
grep -F '39.04.04' evidence.tsv
df -h /srv/journal → 100% used; df -i → 16% used
~~~

> Interview opening • I would check the actual journal mount for free blocks and file entries. The failed writes coincide with diagnostic growth on that mount.

**Diagnosis in this case**  Journal storage exhausted its data blocks during unbounded diagnostic logging.

**Immediate response**  Protect persistence and hold unsafe intake. Use approved capacity or retention procedures without deleting business evidence.

**Correction and validation**  Separate diagnostic quotas, rotate logs and forecast time to full. Validate a durable order write and replay checkpoint.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service cannot safely record further activity on this path. We’re restoring storage headroom and checking accepted work. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why might deleting one file fail to free space?

An open descriptor can retain an unlinked file. Identify the owner and arrange controlled reopening.

<a id="case-39-04-05"></a>

### 39.04.05 · Inode exhaustion — what would you check and do next?

**Syllabus**  Inode exhaustion

**Initial report**  A batch cannot create files despite 30 GB free.

**First question**  Are file metadata slots exhausted?

~~~text
grep -F '39.04.05' evidence.tsv
df -i /srv/batch → IUse%=100%; df -h → 54% used
~~~

> Interview opening • I would look beyond free bytes. File creation can fail when every file entry is occupied even though existing files can still grow.

**Diagnosis in this case**  Millions of small temporary files consumed the available inodes.

**Immediate response**  Stop the faulty producer and inventory ownership and retention before approved cleanup.

**Correction and validation**  Bound temporary file creation and monitor free inodes. Confirm new files can be created and output totals match.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service has run out of capacity for new files. We’re clearing eligible temporary data and checking affected tasks. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Will adding free bytes always help?

No. Filesystem format and inode allocation policy determine whether new inodes become available.

<a id="case-39-04-06"></a>

### 39.04.06 · High I/O wait — what would you check and do next?

**Syllabus**  High I/O wait

**Initial report**  Acknowledgement latency rises while CPU reports high I/O wait.

**First question**  Which device shows queueing and which business operation blocks?

~~~text
grep -F '39.04.06' evidence.tsv
iostat -xz 1 3 → await=85ms aqu-sz=48; fsync p99=190ms
~~~

> Interview opening • I would compare journal flush times with the archive job’s start and stop. A busy shared device can delay commits even with idle CPU.

**Diagnosis in this case**  A simultaneous archive scan contended with synchronous journal flushes on a shared volume.

**Immediate response**  Reschedule noncritical I/O with approval. Keep durability guarantees intact.

**Correction and validation**  Isolate archive traffic and capacity-test concurrent I/O. Verify flush latency and pending order age fall.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A competing storage task is delaying confirmations. We’re checking the outstanding queue and commit times. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Does iowait identify the failing disk?

No. It is a CPU accounting signal. Correlate device, process and application evidence.

<a id="case-39-04-07"></a>

### 39.04.07 · File descriptor exhaustion — what would you check and do next?

**Syllabus**  File descriptor exhaustion

**Initial report**  New client connections fail after repeated reconnects.

**First question**  Is the failure process-local or system-wide?

~~~text
grep -F '39.04.07' evidence.tsv
/proc/4201/limits Max open files=4096; open=4095; accept=EMFILE
~~~

> Interview opening • I would compare live connections with open socket handles across reconnects. Handles growing faster than active peers indicate failed cleanup.

**Diagnosis in this case**  A reconnect path retained socket descriptors until the process limit was reached.

**Immediate response**  Protect existing traffic, capture descriptor classes and drain an affected instance if authorized.

**Correction and validation**  Close sockets on all completion paths. Test repeated reconnects and verify descriptor count returns to baseline.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service cannot open further connections on one instance. We’re checking remaining capacity and existing sessions. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why not just raise the limit?

It can buy time but leaves unbounded growth and may move failure to a shared system resource.

<a id="case-39-04-08"></a>

### 39.04.08 · Application not starting — what would you check and do next?

**Syllabus**  Application not starting

**Initial report**  The unit exits immediately after an environment refresh.

**First question**  Did the binary launch or fail a configuration precondition?

~~~text
grep -F '39.04.08' evidence.tsv
systemctl status adapter → exit=2; journalctl -u adapter -n 20 → missing ROUTE_PROFILE
~~~

> Interview opening • I would find the first startup failure. A missing setting before initialization is more relevant than later failed readiness checks.

**Diagnosis in this case**  The new unit omitted a required nonsecret setting before service initialization.

**Immediate response**  Pause restart churn. Restore the approved configuration version after checking the target environment.

**Correction and validation**  Validate required keys before deployment and test startup with the real service identity. Confirm readiness and role.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The new instance failed a startup check. We’re verifying the required configuration before admitting traffic. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why does launching from a shell work?

Interactive shells may provide different variables, paths, permissions and working directories.

<a id="case-39-04-09"></a>

### 39.04.09 · Application crash — what would you check and do next?

**Syllabus**  Application crash

**Initial report**  A parser exits on one incoming message shape.

**First question**  Is the event a supervisor stop, signal or explicit validation exit?

~~~text
grep -F '39.04.09' evidence.tsv
coredumpctl info 4201 → SIGABRT; invariant=field_count; build=B9
~~~

> Interview opening • I would compare the same approved fixture across builds. Failure in the candidate at a specific parsing step separates a regression from general overload.

**Diagnosis in this case**  An unsupported optional group triggered an assertion in the candidate parser.

**Immediate response**  Isolate the incompatible build and preserve a redacted fixture and matching artifacts. Resolve external message state.

**Correction and validation**  Handle the agreed group explicitly and reject unsupported input safely. Replay the fixture and normal controls under tests.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The new version stopped on a particular message format. We’re isolating that version and verifying affected work. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Does the top abort frame identify the bad field?

No. Inspect the application caller, validation context and original agreed input.

<a id="case-39-04-10"></a>

### 39.04.10 · Application hang — what would you check and do next?

**Syllabus**  Application hang

**Initial report**  All order handlers appear alive but completion is flat.

**First question**  Are workers waiting on a dependency or on each other?

~~~text
grep -F '39.04.10' evidence.tsv
thread samples → A owns L1 waits L2; B owns L2 waits L1; no timeouts
~~~

> Interview opening • I would sample thread ownership twice. A stable circular wait differs from slow progress behind one long operation.

**Diagnosis in this case**  The repeated ownership cycle shows a two-lock deadlock.

**Immediate response**  Contain new work, preserve evidence and transfer service only after fencing. A blind restart loses the lock evidence.

**Correction and validation**  Enforce one lock order and remove nested callbacks. Force the two-thread interleaving in a regression test.

**Escalation**  Involve the service owner and platform on-call.

> Client update • Two processing tasks are blocking each other. We’re assessing outstanding instructions before recovery. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Do two futex waits establish deadlock?

No. Identify the awaited objects, owners, lack of progress and actual cycle.

<a id="case-39-04-11"></a>

### 39.04.11 · Zombie processes — what would you check and do next?

**Syllabus**  Zombie processes

**Initial report**  Defunct worker entries accumulate every minute.

**First question**  Are the children executing or waiting to be reaped?

~~~text
grep -F '39.04.11' evidence.tsv
ps -eo pid,ppid,stat,comm → 702 401 Z worker; parent 401 active
~~~

> Interview opening • I would check whether these processes can still run. Exited children awaiting collection consume process entries without doing new work.

**Diagnosis in this case**  Exited children remain because the supervisor did not collect their status.

**Immediate response**  Assess PID headroom and protect the running parent. Sending a signal to a dead child cannot reap it.

**Correction and validation**  Correct parent wait handling or use a suitable init. Verify repeated worker exits no longer grow the zombie count.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A background supervisor is retaining completed tasks. We’re checking capacity for new jobs. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  What resource remains in use?

Kernel process metadata and a PID remain until collection, even though ordinary execution has ended.

<a id="case-39-04-12"></a>

### 39.04.12 · Permission denied — what would you check and do next?

**Syllabus**  Permission denied

**Initial report**  A service can read its config manually but not under the unit.

**First question**  Which identity and path component denies access?

~~~text
grep -F '39.04.12' evidence.tsv
namei -l /srv/app/profile → parent mode 0700 owner deploy; unit user adapter
~~~

> Interview opening • I would inspect each parent directory as the service identity. Readable file permissions alone do not guarantee the process can reach the file.

**Diagnosis in this case**  The service user lacks search permission on an ancestor directory.

**Immediate response**  Request the narrow approved group or path correction. Keep sensitive config protected.

**Correction and validation**  Validate effective access and confinement policy during deployment. Verify startup as the intended identity.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The service cannot access a required file. We’re restoring the approved access for that service only. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Would file read permission alone suffice?

Every directory in the path also requires traversal permission and other policy can still deny access.

<a id="case-39-04-13"></a>

### 39.04.13 · Port already in use — what would you check and do next?

**Syllabus**  Port already in use

**Initial report**  A restart fails with address already in use.

**First question**  Which process owns the target listener and is it still serving?

~~~text
grep -F '39.04.13' evidence.tsv
ss -ltnp → 127.0.0.1:9100 pid=405 old-adapter; new pid=507
~~~

> Interview opening • I would establish who owns the listener before changing anything. The previous instance may still serve active sessions.

**Diagnosis in this case**  The old instance never completed its drain and still owns the port.

**Immediate response**  Confirm writer identity and active sessions before changing anything. Avoid terminating an unknown listener.

**Correction and validation**  Serialize shutdown and startup, verify port release and check one healthy listener after transfer.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The previous instance still owns the connection. We’re checking outstanding traffic before transfer. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Can a different local bind address matter?

Yes. Wildcard and specific address bindings can overlap. Check family, address and socket options.

<a id="case-39-04-14"></a>

### 39.04.14 · Missing shared library — what would you check and do next?

**Syllabus**  Missing shared library

**Initial report**  One new node fails before main with a loader error.

**First question**  Which runtime dependency does the exact binary require?

~~~text
grep -F '39.04.14' evidence.tsv
readelf -d ./adapter → NEEDED libroute.so.3; image manifest contains .2 only
~~~

> Interview opening • I would compare the version requested by the binary with the packaged runtime. A similarly named file does not guarantee compatibility.

**Diagnosis in this case**  The release image omitted the required ABI version.

**Immediate response**  Withdraw the broken image and restore an approved compatible artifact. Avoid arbitrary symlinks between versions.

**Correction and validation**  Package runtime dependencies together and add clean-image startup checks. Verify actual loaded identities.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A required software component is missing from the release. We’re verifying a corrected package. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Why can a successful compile miss this?

The build host had the library. The runtime filesystem was built separately.

<a id="case-39-04-15"></a>

### 39.04.15 · OOM killer — what would you check and do next?

**Syllabus**  OOM killer

**Initial report**  A container exits 137 during replay.

**First question**  Was it killed by memory enforcement or by a shutdown timeout?

~~~text
grep -F '39.04.15' evidence.tsv
memory.events oom_kill=3→4; supervisor reason=OOMKilled; snapshot buffer doubled
~~~

> Interview opening • I would correlate the exit with memory-controller events. A forced termination alone cannot distinguish a memory limit from an operator stop.

**Diagnosis in this case**  The cgroup terminated the process after a replay memory burst.

**Immediate response**  Keep the last healthy capacity and bound replay concurrency. Verify outstanding acknowledgements before restarting.

**Correction and validation**  Stream the snapshot in bounded chunks and test peak memory with headroom. Check the kill counter stays stable.

**Escalation**  Involve the service owner and platform on-call.

> Client update • The recovery workload exceeded one instance’s memory limit. We’re checking its last confirmed processing point. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  Is 137 sufficient proof?

No. Other SIGKILL sources produce the same conventional status.

<a id="case-39-04-16"></a>

### 39.04.16 · Core dump generated — what would you check and do next?

**Syllabus**  Core dump generated

**Initial report**  A core appears after the adapter terminated and a replacement is ready.

**First question**  Is this dump complete and tied to the process that actually failed?

~~~text
grep -F '39.04.16' evidence.tsv
coredumpctl info → boot=B1 pid=808 signal=SIGSEGV; matching stack=lookup; record absent
~~~

> Interview opening • I would match the snapshot to the exact build and trace the first invalid access. The dump tells us where to investigate, while the missing reference explains this failure.

**Diagnosis in this case**  The matched fixture dereferenced a missing instrument record. Core creation is a diagnostic consequence.

**Immediate response**  Restrict the dump, preserve matching symbols and route affected instruments through approved controls. Avoid broad attachment sharing.

**Correction and validation**  Validate absent mappings before use. Reproduce with sanitized data and verify explicit rejection instead of termination.

**Escalation**  Involve the service owner and platform on-call.

> Client update • A missing instrument record interrupted processing. We’re verifying the affected instruments and any unfinished work. Use the agreed contingency channel for urgent requests. We’ll update you within ten minutes.

**Interview follow-up**  What if the symbols are from a newer build?

Do not report an exact source line. Recover the matching binaries and symbols or qualify the conclusion.

### Quick revision

Identify host, process start time and workload. Compare the last good interval with thread, filesystem or supervisor evidence and the application completion rate.

### Solved practice

**One gateway core stays busy while throughput falls. Which thread is runnable and does its work advance?**

Hint — top -H -p 4201 → tid 4242 99% CPU, repeated empty polls, completed=0

**Solution**  A retry loop spins on an empty queue rather than blocking. Preserve a short authorized profile and isolate the affected worker if redundancy is verified. Avoid stopping the only session owner. Use a blocking wait or bounded backoff. Verify idle CPU falls and wake-up latency passes burst tests.

**A core appears after the adapter terminated and a replacement is ready. Is this dump complete and tied to the process that actually failed?**

Hint — coredumpctl info → boot=B1 pid=808 signal=SIGSEGV; matching stack=lookup; record absent

**Solution**  The matched fixture dereferenced a missing instrument record. Core creation is a diagnostic consequence. Restrict the dump, preserve matching symbols and route affected instruments through approved controls. Avoid broad attachment sharing. Validate absent mappings before use. Reproduce with sanitized data and verify explicit rejection instead of termination.

### Further reading

- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux / CPU counters and I/O wait limits](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)
- [Linux man-pages — Core dump policy](https://man7.org/linux/man-pages/man5/core.5.html)
- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

---

<a id="ch-39-05"></a>

## 39.05  Database Scenarios

Decide whether data was committed, whether a reader can see it and whether a query changed its meaning. Query fragments illustrate bounded investigations on a training schema. Confirm the writer, transaction boundary and read source. Compare a scoped example with independent records before proposing any repair. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-05-01"></a>

### 39.05.01 · Slow queries — what would you check and do next?

**Syllabus**  Slow queries

**Initial report**  Order-history search slows after a new filter.

**First question**  Did rows examined or lock wait grow first?

~~~text
grep -F '39.05.01' evidence.tsv
EXPLAIN SELECT id FROM orders WHERE desk=7 ORDER BY created DESC LIMIT 20 → scan 2M rows, filesort
~~~

> Interview opening • I would compare time waiting for locks with rows actually examined. Scanning and sorting a large set for a small result points to the access path.

**Diagnosis in this case**  The chosen path scans and sorts a large population to return 20 rows.

**Immediate response**  Limit expensive reports and protect transactional capacity. Avoid unbounded profiling on the primary.

**Correction and validation**  Evaluate an index on desk and created against realistic data. Compare examined rows, latency and write overhead.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The lookup is processing far more records than it returns. We’re checking a narrower query and monitoring response times. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Does filesort necessarily mean disk I/O?

No. It identifies an extra sorting operation that can remain in memory.

<a id="case-39-05-02"></a>

### 39.05.02 · Deadlocks — what would you check and do next?

**Syllabus**  Deadlocks

**Initial report**  Two position updates intermittently fail together.

**First question**  Do the transactions form a cycle or a one-way wait?

~~~text
grep -F '39.05.02' evidence.tsv
SHOW ENGINE INNODB STATUS → T1 holds A waits B, T2 holds B waits A, victim T2
~~~

> Interview opening • I would draw the wait graph. Two transactions holding and requesting each other’s rows explain an abort that simple contention cannot.

**Diagnosis in this case**  Transactions acquired account rows in opposite order. The engine aborted a victim to break the cycle.

**Immediate response**  Confirm the rollback boundary and retry only the complete safe transaction with a bounded policy.

**Correction and validation**  Acquire rows in deterministic order, keep transactions short and test concurrent opposite transfers.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Conflicting updates caused one transaction to stop. We’re verifying the committed outcome before any retry. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Should you repeat just the failed statement?

For an InnoDB deadlock victim the transaction rolls back. Reconstruct the complete intended transaction with idempotent effects.

<a id="case-39-05-03"></a>

### 39.05.03 · Lock wait timeout — what would you check and do next?

**Syllabus**  Lock wait timeout

**Initial report**  A settlement update returns a lock wait timeout.

**First question**  Is a long transaction holding the row without a cycle?

~~~text
grep -F '39.05.03' evidence.tsv
SELECT * FROM performance_schema.data_lock_waits LIMIT 5 → blocker=71 age=480s idle_in_tx=true
~~~

> Interview opening • I would find the lock owner and transaction age. One idle holder with a chain of waiters differs from a circular dependency.

**Diagnosis in this case**  An idle transaction kept a lock beyond the waiting statement’s deadline.

**Immediate response**  Contact the owner and review transaction scope before approved intervention. Check what remains open in the waiting session.

**Correction and validation**  Bound transaction lifetimes and guarantee cleanup on exception. Confirm lock release and one correct update.

**Escalation**  Involve the database owner and the affected business service.

> Client update • A pending update is blocked by an earlier transaction. We’re coordinating with its owner and checking affected records. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Does a timeout always roll back the entire InnoDB transaction?

No. By default a lock wait timeout usually rolls back the waiting statement. Check settings and explicitly manage the transaction.

<a id="case-39-05-04"></a>

### 39.05.04 · Connection exhaustion — what would you check and do next?

**Syllabus**  Connection exhaustion

**Initial report**  The API waits for database connections while the database appears healthy.

**First question**  Is the server at capacity or are local clients holding the pool?

~~~text
grep -F '39.05.04' evidence.tsv
pool=40/40 waiters=62 server_connections=115/500 oldest_checkout=900s
~~~

> Interview opening • I would compare the application’s free slots with database session headroom. Connections held during external calls exhaust the application first.

**Diagnosis in this case**  A handler kept connections through external waits, exhausting the application pool.

**Immediate response**  Bound intake and free resources through approved application recovery. Avoid multiplying pools blindly.

**Correction and validation**  Scope checkout to database work, add checkout deadlines and test dependency stalls. Verify waiters fall.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Requests are waiting for an application connection. We’re limiting new demand and checking earlier requests. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why can more database connections hurt?

They can increase memory and lock contention while the original holding pattern persists.

<a id="case-39-05-05"></a>

### 39.05.05 · Database unavailable — what would you check and do next?

**Syllabus**  Database unavailable

**Initial report**  Every write fails immediately after a planned role switch.

**First question**  Does the endpoint still lead to an old or read-only instance?

~~~text
grep -F '39.05.05' evidence.tsv
SELECT @@hostname, @@read_only → previous-primary,1; writer endpoint changed
~~~

> Interview opening • I would compare the endpoint used by existing sessions with the current writer. A healthy new connection would not clear a stale pool.

**Diagnosis in this case**  Persistent connections remained pinned to a demoted node.

**Immediate response**  Verify current leadership and contain retries. Resolve ambiguous commits before reconnecting clients.

**Correction and validation**  Refresh writer discovery and pool lifecycle on failover. Verify one controlled write and readback under authorization.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Some requests were still directed at the former database server. We’re checking write outcomes as connections move. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why not disable read-only on the old node?

It could create competing writers and divergent histories.

<a id="case-39-05-06"></a>

### 39.05.06 · Replication lag — what would you check and do next?

**Syllabus**  Replication lag

**Initial report**  A just-accepted order looks absent in the reporting API.

**First question**  Has the read replica applied the transaction?

~~~text
grep -F '39.05.06' evidence.tsv
writer_watermark=1209 replica_applied=1191 Q6 commit=1207
~~~

> Interview opening • I would compare the commit position with the reader’s applied point. A record ahead of that point is temporarily invisible on the reader.

**Diagnosis in this case**  The report reads a lagging replica. The committed order is ahead of its applied position.

**Immediate response**  Use an authoritative status lookup for decisions. Prevent a duplicate submission.

**Correction and validation**  Route critical read-after-write requests by version or wait within a budget. Recheck after application reaches 1207.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The order is recorded on the primary system. Reporting is behind and we’re checking when it catches up. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  What if replica lag in seconds shows zero?

Check the actual transaction position, replication state and measurement freshness.

<a id="case-39-05-07"></a>

### 39.05.07 · Missing records — what would you check and do next?

**Syllabus**  Missing records

**Initial report**  The application log records saving Q7 but the order never appears.

**First question**  Was there a commit after that log message?

~~~text
grep -F '39.05.07' evidence.tsv
transaction trace → INSERT Q7, downstream validation error, ROLLBACK
~~~

> Interview opening • I would compare the application log with the transaction outcome. An attempt recorded before rollback provides no proof of persistence.

**Diagnosis in this case**  A pre-commit log was mistaken for a durable order.

**Immediate response**  Confirm no external effect occurred and preserve failed intent. Avoid manually adding a row.

**Correction and validation**  Log successful commit distinctly and bind dispatch to committed outbox intent. Test forced rollback.

**Escalation**  Involve the database owner and the affected business service.

> Client update • We found an attempted save without a confirmed record. We’re checking external order status before advising on next steps. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Could an external order still exist?

Yes if a side effect happened before rollback. Independently verify the broker boundary.

<a id="case-39-05-08"></a>

### 39.05.08 · Duplicate records — what would you check and do next?

**Syllabus**  Duplicate records

**Initial report**  The same execution appears twice in a ledger report.

**First question**  Are duplicates in base rows or only in the query result?

~~~text
grep -F '39.05.08' evidence.tsv
SELECT exec_id,COUNT(*) FROM fills WHERE batch_id=9 GROUP BY exec_id HAVING COUNT(*)>1 → E8,2
~~~

> Interview opening • I would count base rows and compare worker timelines. Separate inserts for one identity imply a race, even when each worker checked first.

**Diagnosis in this case**  Two workers inserted the same scoped fill after a non-atomic existence check.

**Immediate response**  Reconcile with broker and suspend incorrect publication. Avoid deleting an arbitrary occurrence.

**Correction and validation**  Enforce scoped uniqueness with atomic effect application. Correct excess via audited workflow and rerun concurrent replay.

**Escalation**  Involve the database owner and the affected business service.

> Client update • One execution produced duplicate internal records. We’re reconciling postings before a controlled correction. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why include more than ExecID in the key?

Uniqueness can depend on counterparty and trading domain. Corrections also need distinct treatment.

<a id="case-39-05-09"></a>

### 39.05.09 · Incorrect joins — what would you check and do next?

**Syllabus**  Incorrect joins

**Initial report**  An order with two fills and three allocations reports six fills.

**First question**  Which join changed the row grain?

~~~text
grep -F '39.05.09' evidence.tsv
fills=2 allocations=3 join_on_order_id=6 rows
~~~

> Interview opening • I would compare each child table separately. A row count equal to fills times allocations exposes a report error without implicating stored trades.

**Diagnosis in this case**  Two one-to-many relationships created a Cartesian multiplication within each order.

**Immediate response**  Hold overstated reporting and compare base totals before changing data.

**Correction and validation**  Preaggregate each child at the intended order grain or join via the actual mapping. Validate a two-by-three test.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The report repeated valid trades when combining records. We’re correcting the calculation and checking distributed totals. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Will SUM(DISTINCT qty) fix it?

It can remove legitimate equal quantities. Correct the grain instead.

<a id="case-39-05-10"></a>

### 39.05.10 · Index performance degradation — what would you check and do next?

**Syllabus**  Index performance degradation

**Initial report**  A previously fast symbol lookup slows after a schema change.

**First question**  Is the index absent or is the predicate incompatible with its ordering?

~~~text
grep -F '39.05.10' evidence.tsv
EXPLAIN → key=NULL; predicate=LOWER(symbol); ordinary index on symbol
~~~

> Interview opening • I would compare plans with and without the new expression using equivalent bounds. The change in access path can explain the slowdown without index damage.

**Diagnosis in this case**  The transformed predicate no longer uses the intended plain-key lookup in this plan.

**Immediate response**  Restrict broad scans and compare plans using representative parameters in a safe environment.

**Correction and validation**  Use a compatible normalized field or supported expression index. Verify case semantics, workload latency and write cost.

**Escalation**  Involve the database owner and the affected business service.

> Client update • A recent filter change slowed record retrieval. We’re testing an equivalent lookup against the same results. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Could a scan sometimes be cheaper?

Yes. Low selectivity, small tables or statistics can favor it. Check actual workload and plan.

<a id="case-39-05-11"></a>

### 39.05.11 · Database disk full — what would you check and do next?

**Syllabus**  Database disk full

**Initial report**  The database refuses new transactions while the host still has free space elsewhere.

**First question**  Which filesystem and database component exhausted capacity?

~~~text
grep -F '39.05.11' evidence.tsv
df -h /db/log → 100%; data volume=52%; archived logs stalled
~~~

> Interview opening • I would check log growth separately from table growth. A stopped archive can exhaust space even with normal order rates.

**Diagnosis in this case**  The database log volume filled when archival stopped.

**Immediate response**  Control writes, notify the database owner and preserve recovery logs. Never remove engine files ad hoc.

**Correction and validation**  Restore archival and approved capacity. Verify log progression, transaction durability and recovery chain.

**Escalation**  Involve the database owner and the affected business service.

> Client update • Database logging is constrained. We’re restoring archival and verifying that affected transactions completed safely. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why not just delete the oldest log?

It may be required for replicas, restoration or crash recovery. Use engine-supported retention procedures.

<a id="case-39-05-12"></a>

### 39.05.12 · Data inconsistency — what would you check and do next?

**Syllabus**  Data inconsistency

**Initial report**  An order is Filled but the position remains unchanged on authority.

**First question**  Is the projection merely late or is there a missing durable event?

~~~text
grep -F '39.05.12' evidence.tsv
fill_committed=E12 outbox_row=absent consumer_lag=0
~~~

> Interview opening • I would trace commit, publication and consumption independently. A missing outbound event leaves no work for a healthy subscriber.

**Diagnosis in this case**  A split write committed the fill before its outbound event. The consumer has nothing to read.

**Immediate response**  Flag affected positions and reconcile against the immutable fill journal before repair.

**Correction and validation**  Persist fill and outbox atomically. Publish the missing effect once with identity checks and compare rebuilt positions.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The fill is recorded, but a downstream update is missing. We’re reconciling affected views. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Why is zero consumer lag misleading?

It only measures existing stream records. Events never published are invisible.

<a id="case-39-05-13"></a>

### 39.05.13 · MongoDB primary unavailable — what would you check and do next?

**Syllabus**  MongoDB primary unavailable

**Initial report**  MongoDB reads continue but writes time out after a network split.

**First question**  Is there a writable primary visible to a voting majority?

~~~text
grep -F '39.05.13' evidence.tsv
rs.status() → reachable voting members 1 of 3, state SECONDARY
~~~

> Interview opening • I would compare member reachability and votes. An isolated server can answer a read while lacking authority to accept a write.

**Diagnosis in this case**  The isolated member lacks a majority for primary election. Some permitted reads can still be stale.

**Immediate response**  Locate the majority side and confirm authoritative topology. Avoid unsafe forced reconfiguration or automatic repeats of unknown writes.

**Correction and validation**  Repair connectivity and driver discovery. Confirm a stable primary and reconcile ambiguous writes using durable keys.

**Escalation**  Involve the database owner and the affected business service.

> Client update • The affected database group cannot currently confirm writes. We’re verifying recovery and outstanding requests. Please check uncertain records with operations before repeating any action. We’ll update you within ten minutes.

**Interview follow-up**  Does a successful secondary read establish write availability?

No. Read preference, read concern, primary eligibility and write concern are separate contracts.

### Quick revision

Confirm the writer, transaction boundary and read source. Compare a scoped example with independent records before proposing any repair.

### Solved practice

**Order-history search slows after a new filter. Did rows examined or lock wait grow first?**

Hint — EXPLAIN SELECT id FROM orders WHERE desk=7 ORDER BY created DESC LIMIT 20 → scan 2M rows, filesort

**Solution**  The chosen path scans and sorts a large population to return 20 rows. Limit expensive reports and protect transactional capacity. Avoid unbounded profiling on the primary. Evaluate an index on desk and created against realistic data. Compare examined rows, latency and write overhead.

**MongoDB reads continue but writes time out after a network split. Is there a writable primary visible to a voting majority?**

Hint — rs.status() → reachable voting members 1 of 3, state SECONDARY

**Solution**  The isolated member lacks a majority for primary election. Some permitted reads can still be stale. Locate the majority side and confirm authoritative topology. Avoid unsafe forced reconfiguration or automatic repeats of unknown writes. Repair connectivity and driver discovery. Confirm a stable primary and reconcile ambiguous writes using durable keys.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)

---

<a id="ch-39-06"></a>

## 39.06  Networking Scenarios

Localize the last successful network boundary in each direction. A transport outcome does not establish whether a business request committed. Compare the failing endpoint with a known-good path at the same time. Check name, route, transport, security and application evidence in that order. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-06-01"></a>

### 39.06.01 · Connection refused — what would you check and do next?

**Syllabus**  Connection refused

**Initial report**  The client gets an immediate refusal after maintenance.

**First question**  Is the expected service listening on the interface reached by the client?

~~~text
grep -F '39.06.01' evidence.tsv
service host ss -ltn → 127.0.0.1:9001 only; client destination=private_IP:9001
~~~

> Interview opening • I would distinguish a local-only listener from a stopped service. The local connection works while no socket serves the expected interface.

**Diagnosis in this case**  The process bound loopback instead of the approved service interface.

**Immediate response**  Use the healthy endpoint where authorized. Avoid opening unrelated interfaces or ports.

**Correction and validation**  Restore the intended bind address and network policy. Verify the exact client path and application response.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The service is running but cannot accept connections on the expected address. We’re validating the approved endpoint. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does every refusal prove the process is down?

No. A rejecting device or incorrect destination can also return an immediate refusal.

<a id="case-39-06-02"></a>

### 39.06.02 · Connection timeout — what would you check and do next?

**Syllabus**  Connection timeout

**Initial report**  Connections from one subnet wait until timeout.

**First question**  Did the server receive the request and could its reply return?

~~~text
grep -F '39.06.02' evidence.tsv
server receives SYN and emits SYN-ACK; return route points to retired tunnel
~~~

> Interview opening • I would compare arrival and reply paths. A request reaching the listener with replies sent down an old tunnel indicates asymmetric routing.

**Diagnosis in this case**  The reverse path still uses an obsolete tunnel. The server is listening.

**Immediate response**  Use the approved known-good path and confirm which outstanding sessions were affected.

**Correction and validation**  Correct the return route under change control. Verify bidirectional handshake and message completion from that subnet.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The return path is interrupted. We’re checking the network route in both directions. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why might a local server check succeed?

It bypasses the affected network path.

<a id="case-39-06-03"></a>

### 39.06.03 · Connection reset — what would you check and do next?

**Syllabus**  Connection reset

**Initial report**  Persistent connections reset after exactly one minute of inactivity.

**First question**  Which intermediary times out before the application expects it?

~~~text
grep -F '39.06.03' evidence.tsv
proxy idle=60s client reuse=120s reset at 61s
~~~

> Interview opening • I would compare newly opened connections with idle pooled ones. Failures tied to the same idle age implicate lifetime mismatch.

**Diagnosis in this case**  The connection pool reused sessions beyond the intermediary’s idle lifetime.

**Immediate response**  Retire stale connections and reconcile requests with uncertain outcomes before retrying.

**Correction and validation**  Align connection lifetime and approved keepalives with path limits. Test idle reuse across the threshold.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Some idle connections closed before reuse. We’re checking requests that may have lost their responses. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does reset reveal whether the last request committed?

No. Obtain application status through a stable reference.

<a id="case-39-06-04"></a>

### 39.06.04 · Broken pipe — what would you check and do next?

**Syllabus**  Broken pipe

**Initial report**  The sender logs Broken pipe during an export.

**First question**  Did the receiver close before the next write?

~~~text
grep -F '39.06.04' evidence.tsv
peer close=14:02:05 sender_write=14:02:07 errno=EPIPE receiver_reason=quota
~~~

> Interview opening • I would inspect the receiver’s last successful write. A quota error followed by closure explains the sender’s later broken pipe.

**Diagnosis in this case**  The receiver stopped after a quota error. The sender attempted to write to a closed stream.

**Immediate response**  Stop automatic retransfers and confirm how much the receiver persisted. Keep partial output unpublished.

**Correction and validation**  Repair quota and detect disconnects. Use versioned staging and verify full manifest before publication.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The receiver stopped partway through the transfer. We’re checking the last complete record before resuming. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid using a successful earlier write as delivery proof?

A write can complete into a local buffer before remote processing.

<a id="case-39-06-05"></a>

### 39.06.05 · DNS resolution failure — what would you check and do next?

**Syllabus**  DNS resolution failure

**Initial report**  Only new application instances fail to resolve the broker name.

**First question**  Do they use the same resolver and private zone association?

~~~text
grep -F '39.06.05' evidence.tsv
getent hosts broker.training.invalid → no entry on new subnet; internal alias present on old subnet
~~~

> Interview opening • I would compare the same internal name from two approved networks. A failure confined to the new network suggests a missing internal view.

**Diagnosis in this case**  The newly provisioned network lacks the required internal DNS view in this simulated environment.

**Immediate response**  Keep the healthy pool active. Avoid hard-coding an unverified address that bypasses failover.

**Correction and validation**  Restore the intended zone association and resolver policy. Verify from the actual process namespace after cache expiry.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The new network cannot resolve the internal service name. We’re checking its approved name service. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  What is the difference between NXDOMAIN and timeout?

The first is a negative name response. A timeout indicates no usable reply by the deadline.

<a id="case-39-06-06"></a>

### 39.06.06 · Firewall configuration issue — what would you check and do next?

**Syllabus**  Firewall configuration issue

**Initial report**  One direction of a partner connection fails after policy review.

**First question**  Which flow decision differs between working and failed sessions?

~~~text
grep -F '39.06.06' evidence.tsv
approved flow log outbound=ALLOW return_ephemeral=DENY acl=17
~~~

> Interview opening • I would trace one permitted flow in both directions. A passed request and filtered return packet point to the return rule.

**Diagnosis in this case**  The stateless return filter omitted the approved client port range.

**Immediate response**  Use documented fallback and ask the network owner for a scoped policy correction. Keep unrelated restrictions.

**Correction and validation**  Model both directions and test representative client return ports. Verify application exchange and negative access tests.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Reply traffic is being blocked. We’re verifying the authorized network rule and both directions of the connection. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why can a stateful rule still coexist with this failure?

A separate stateless subnet filter can deny return traffic before it reaches the tracked interface.

<a id="case-39-06-07"></a>

### 39.06.07 · VPN failure — what would you check and do next?

**Syllabus**  VPN failure

**Initial report**  The VPN dashboard says up but the desk subnet is unreachable.

**First question**  Is the tunnel established while the business prefix is missing?

~~~text
grep -F '39.06.07' evidence.tsv
tunnel=UP routing_peer=UP expected_prefix=10.44.0.0/16 advertised=false
~~~

> Interview opening • I would compare advertised routes before and after the change. Tunnel health does not prove reachability of the application network.

**Diagnosis in this case**  A routing policy change withdrew the application prefix without dropping the tunnel.

**Immediate response**  Coordinate approved backup connectivity and verify route ownership to avoid loops.

**Correction and validation**  Restore the intended advertisement and add a synthetic check to the business endpoint. Rehearse path withdrawal.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The private link is up, but the required service route is missing. We’re coordinating restoration. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why not rely on tunnel uptime?

It shows tunnel establishment, not route reachability or application health.

<a id="case-39-06-08"></a>

### 39.06.08 · TLS certificate expiry — what would you check and do next?

**Syllabus**  TLS certificate expiry

**Initial report**  New TLS connections fail at midnight while older ones persist.

**First question**  Did certificate time validity end or did the host clock move?

~~~text
grep -F '39.06.08' evidence.tsv
peer notAfter=00:00Z trusted_clock=00:03Z current_leaf=old
~~~

> Interview opening • I would compare the certificate actually served with the renewed file. An expired leaf still in use points to incomplete activation.

**Diagnosis in this case**  The serving proxy retained an expired leaf after an incomplete reload.

**Immediate response**  Shift to a verified valid endpoint or hold new connections. Never disable validation.

**Correction and validation**  Deploy the approved renewal across all terminators. Verify fresh handshakes and monitor the actually served certificate.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • One endpoint is presenting an expired certificate. We’re validating the replacement before restoring access. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why might existing traffic continue?

An established connection can persist without a new full certificate exchange.

<a id="case-39-06-09"></a>

### 39.06.09 · Certificate chain error — what would you check and do next?

**Syllabus**  Certificate chain error

**Initial report**  One client runtime reports an unknown issuer after renewal.

**First question**  Does the service supply the required intermediates and is the intended root trusted?

~~~text
grep -F '39.06.09' evidence.tsv
leaf=valid intermediate_sent=false client_A=cached client_B=missing
~~~

> Interview opening • I would compare the presented chain on a clean approved client. A previously cached intermediate can make a partial chain look healthy.

**Diagnosis in this case**  The server omitted an intermediate. One client’s cached certificate concealed the issue.

**Immediate response**  Use a validated endpoint and preserve failing runtime details. Avoid trusting arbitrary certificates.

**Correction and validation**  Serve the correct chain and test with a clean supported trust store, hostname and time checks.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Some clients cannot verify the server’s identity. We’re checking the certificate chain across endpoints. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Should the server normally send the root too?

Clients normally rely on a locally trusted anchor. Providing an untrusted root does not create trust.

<a id="case-39-06-10"></a>

### 39.06.10 · High latency — what would you check and do next?

**Syllabus**  High latency

**Initial report**  Client latency grows after a site transfer.

**First question**  Is the extra delay in transit or server work?

~~~text
grep -F '39.06.10' evidence.tsv
matched request RTT=82ms previous=8ms handler=3ms path=backup_region
~~~

> Interview opening • I would compare network round trips with server processing time. A longer route after transfer can add delay even when the service is fast.

**Diagnosis in this case**  A backup path hairpinned through another region after the transfer.

**Immediate response**  Assess desk deadlines and use approved local routing if available. Preserve active order state across changes.

**Correction and validation**  Correct route preference and test normal and failover path percentiles using matched requests.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • The alternate path adds travel time. We’re checking response delays against the agreed limits. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Can subtracting two host timestamps prove one-way latency?

Only with sufficient clock alignment and known measurement boundaries. Prefer reliable local durations where possible.

<a id="case-39-06-11"></a>

### 39.06.11 · Packet loss — what would you check and do next?

**Syllabus**  Packet loss

**Initial report**  Orders slow during high utilization and retransmissions rise.

**First question**  Is there actual endpoint loss or only a monitoring artifact?

~~~text
grep -F '39.06.11' evidence.tsv
interface tx_drops rising, retransmits=4%, switch queue discards align
~~~

> Interview opening • I would correlate drops with queue occupancy during bulk transfers. Discards at the crowded output link explain the retransmissions.

**Diagnosis in this case**  Congested egress queues discarded traffic during concurrent bulk transfers.

**Immediate response**  Defer optional bulk work with approval and protect critical flows. Check queue and application progress.

**Correction and validation**  Separate traffic classes and capacity-test concurrent workloads. Confirm lower retransmissions and restored acknowledgement tails.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • Competing transfers are delaying traffic. We’re prioritizing affected flows and checking recovery. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does a dropped diagnostic probe prove trading loss?

No. Devices can treat probes differently. Corroborate with actual transport counters and business results.

<a id="case-39-06-12"></a>

### 39.06.12 · Intermittent connectivity — what would you check and do next?

**Syllabus**  Intermittent connectivity

**Initial report**  Approximately one quarter of sessions fail without a time pattern.

**First question**  Do failures group by address, path, zone or target?

~~~text
grep -F '39.06.12' evidence.tsv
successful targets=A,B,C failed_target=D D_config=old_port
~~~

> Interview opening • I would group failures by selected target. A consistent minority tied to one target fits a bad backend better than random client failure.

**Diagnosis in this case**  One stale backend received roughly a quarter of assignments.

**Immediate response**  Drain D under policy after checking remaining capacity and persistent sessions.

**Correction and validation**  Reconcile backend inventories and validate each target through the real listener. Monitor by target identity.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • We’ve isolated intermittent failures to one service instance and are verifying the remaining capacity. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why might retries appear to fix it?

A later attempt may select another backend. That masks a persistent cohort defect.

<a id="case-39-06-13"></a>

### 39.06.13 · Load balancer issue — what would you check and do next?

**Syllabus**  Load balancer issue

**Initial report**  All targets appear healthy but client requests return gateway errors.

**First question**  Does the health path test the same port and dependency as requests?

~~~text
grep -F '39.06.13' evidence.tsv
health=200 port=8080 traffic_port=8443 listener=9443
~~~

> Interview opening • I would compare the health probe destination with the forwarded destination. A successful check on a different port can conceal broken service routing.

**Diagnosis in this case**  The health check bypassed the incorrectly mapped forwarding port.

**Immediate response**  Revert the listener mapping or use the approved healthy pool. Check uncertain requests before replay.

**Correction and validation**  Validate forwarding rules alongside readiness and a client-like probe. Confirm response at the actual endpoint.

**Escalation**  Involve network operations and the affected endpoint owner.

> Client update • A routing mismatch is preventing service access despite healthy checks. We’re validating the complete request path. Use the approved alternative channel for time-sensitive instructions. We’ll update you within ten minutes.

**Interview follow-up**  Should deep dependency checks become liveness checks?

No. That can cause widespread restarts during a shared outage. Separate routing readiness from process progress.

### Quick revision

Compare the failing endpoint with a known-good path at the same time. Check name, route, transport, security and application evidence in that order.

### Solved practice

**The client gets an immediate refusal after maintenance. Is the expected service listening on the interface reached by the client?**

Hint — service host ss -ltn → 127.0.0.1:9001 only; client destination=private_IP:9001

**Solution**  The process bound loopback instead of the approved service interface. Use the healthy endpoint where authorized. Avoid opening unrelated interfaces or ports. Restore the intended bind address and network policy. Verify the exact client path and application response.

**All targets appear healthy but client requests return gateway errors. Does the health path test the same port and dependency as requests?**

Hint — health=200 port=8080 traffic_port=8443 listener=9443

**Solution**  The health check bypassed the incorrectly mapped forwarding port. Revert the listener mapping or use the approved healthy pool. Check uncertain requests before replay. Validate forwarding rules alongside readiness and a client-like probe. Confirm response at the actual endpoint.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / DNS concepts](https://www.rfc-editor.org/rfc/rfc1034.html)
- [IETF — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)
- [AWS — VPC networking](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

---

<a id="ch-39-07"></a>

## 39.07  API Scenarios

Locate the component that generated the response and determine the business outcome. A status code is only part of the evidence. Match request and intent IDs at client, proxy, service and durable result. Establish whether any side effect occurred before allowing another attempt. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-07-01"></a>

### 39.07.01 · HTTP 400 — what would you check and do next?

**Syllabus**  HTTP 400

**Initial report**  A new client release receives 400 before getting an order reference.

**First question**  Was the body malformed or rejected by a business rule?

~~~text
grep -F '39.07.01' evidence.tsv
gateway=400 invalid_json line=1 downstream_calls=0
~~~

> Interview opening • I would distinguish an unreadable body from a valid order that violates a business rule. A parsing failure before dispatch explains this response.

**Diagnosis in this case**  The serializer emitted malformed JSON. The gateway stopped before dispatch.

**Immediate response**  Preserve sanitized request metadata and correct serialization rather than repeatedly sending the same input.

**Correction and validation**  Validate generated JSON against the API contract. Verify one accepted test and no dispatch for invalid input.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The request could not be read and stopped at the gateway. We’re confirming the corrected format. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Does every 400 guarantee no side effect?

No. Check implementation and downstream evidence. Here the gateway recorded zero calls.

<a id="case-39-07-02"></a>

### 39.07.02 · HTTP 401 — what would you check and do next?

**Syllabus**  HTTP 401

**Initial report**  Every call from a refreshed integration receives 401.

**First question**  Is the bearer credential missing, unacceptable or expired?

~~~text
grep -F '39.07.02' evidence.tsv
WWW-Authenticate=Bearer invalid_token audience=reporting expected=orders
~~~

> Interview opening • I would check the intended audience as well as token age. A valid credential issued for another service cannot establish identity here.

**Diagnosis in this case**  The client requested a credential for another API.

**Immediate response**  Stop repeated failures and obtain the correct credential through the approved identity flow. Keep tokens out of tickets.

**Correction and validation**  Test issuer and audience configuration for each environment. Confirm authorized calls and denial for unintended recipients.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The credential presented was intended for a different service. We’re checking the approved sign-in configuration. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Should you grant a wider trading role?

A role cannot correct the wrong credential audience. Resolve authentication first.

<a id="case-39-07-03"></a>

### 39.07.03 · HTTP 403 — what would you check and do next?

**Syllabus**  HTTP 403

**Initial report**  A signed-in analyst can view orders but receives 403 on cancel.

**First question**  Is authentication valid and which action is denied?

~~~text
grep -F '39.07.03' evidence.tsv
principal=verified scope=orders.read action=cancel decision=deny
~~~

> Interview opening • I would compare the authenticated account with the requested action. Read access combined with a denied change can be the intended control.

**Diagnosis in this case**  The account is intentionally read-only. The denial protects a restricted action.

**Immediate response**  Redirect urgent action to an authorized dealer. Do not bypass the control.

**Correction and validation**  Clarify role expectations and align UI actions to policy. Validate both read success and cancel denial.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • This account has read-only access. Any change requires approval from the access owner. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What if the user says they were approved?

Verify the authorization record and propagation. Change only through the entitlement owner.

<a id="case-39-07-04"></a>

### 39.07.04 · HTTP 404 — what would you check and do next?

**Syllabus**  HTTP 404

**Initial report**  An order lookup returns 404 just after acceptance.

**First question**  Is the path incorrect, disclosure restricted or the resource not yet projected?

~~~text
grep -F '39.07.04' evidence.tsv
POST=202 id=Q4 writer=exists GET_view_version=before_create
~~~

> Interview opening • I would check the system of record and the read checkpoint before treating a missing result as a failed submission.

**Diagnosis in this case**  The read endpoint uses an asynchronous projection that has not caught up.

**Immediate response**  Retain the original tracking key. Use the documented status endpoint instead of submitting again.

**Correction and validation**  Provide consistent status lookup or an explicit pending representation. Test delayed projection and confirm eventual visibility.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The request is recorded, but the lookup view has not caught up. Please hold any repeat submission. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Can 404 mean an intentionally hidden resource?

Yes. Some services conceal unauthorized resources. Check scoped authorization without exposing them.

<a id="case-39-07-05"></a>

### 39.07.05 · HTTP 409 — what would you check and do next?

**Syllabus**  HTTP 409

**Initial report**  Two dealers edit one working order and one receives 409.

**First question**  Is the conflict an old version or a mismatched repeat intent?

~~~text
grep -F '39.07.05' evidence.tsv
expected_version=7 current_version=8 state=partial_fill
~~~

> Interview opening • I would compare versions and fills before retrying. New executions can make an otherwise valid amendment stale.

**Diagnosis in this case**  A fill changed the order before the second amendment. Applying stale terms could exceed the remainder.

**Immediate response**  Refresh the authoritative order and ask the dealer to reassess intent. Avoid an automatic overwrite.

**Correction and validation**  Use version checks and return safe conflict details. Test a fill racing an amendment and verify correct leaves.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • A fill changed the remaining quantity. The requested amendment needs review against the current order. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Is 412 also possible?

Yes. An HTTP conditional request with a failed precondition may use 412. Follow the documented API.

<a id="case-39-07-06"></a>

### 39.07.06 · HTTP 429 — what would you check and do next?

**Syllabus**  HTTP 429

**Initial report**  A dashboard receives 429 and refresh attempts multiply.

**First question**  Is a user quota, shared quota or dependency limit being enforced?

~~~text
grep -F '39.07.06' evidence.tsv
limit=100/min observed=240/min Retry-After=30 polling_clients=4
~~~

> Interview opening • I would total traffic by the shared quota key. Individually modest pollers can exceed a combined allowance, especially during retries.

**Diagnosis in this case**  Four pollers collectively exceeded a shared limit and immediate retries amplified traffic.

**Immediate response**  Honor the documented retry guidance and coordinate one bounded backoff. Preserve capacity for critical calls.

**Correction and validation**  Coalesce repeated reads and budget retries across clients. Check sustainable rate and recovery without a second burst.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • Combined polling exceeded the agreed limit. We’re spacing requests and checking for delayed updates. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Can you retry every rejected order after 30 seconds?

Only with verified business safety, deadline and idempotency. A delayed intent may no longer be valid.

<a id="case-39-07-07"></a>

### 39.07.07 · HTTP 500 — what would you check and do next?

**Syllabus**  HTTP 500

**Initial report**  A create call returns 500 but the client later sees the order.

**First question**  Did the exception occur before commit or during response construction?

~~~text
grep -F '39.07.07' evidence.tsv
tx_commit=Q7 response_encoder=exception status=500
~~~

> Interview opening • I would locate the commit relative to the exception. A failed response after a successful write makes a new submission dangerous.

**Diagnosis in this case**  The order committed and serialization failed afterward.

**Immediate response**  Query by original intent and report the existing outcome. A blind retry can duplicate the order.

**Correction and validation**  Make status recovery durable and test failure immediately after commit. Verify one effect under identical retry.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The order was recorded despite the error response. We’re retrieving the original confirmation. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Does 500 always mean the request failed economically?

No. It signals a server error and leaves side effects uncertain without additional evidence.

<a id="case-39-07-08"></a>

### 39.07.08 · HTTP 502 — what would you check and do next?

**Syllabus**  HTTP 502

**Initial report**  The edge produces 502 for one upstream pool.

**First question**  Was the upstream response invalid or merely late?

~~~text
grep -F '39.07.08' evidence.tsv
proxy=502 upstream_handshake=protocol_mismatch backend=plaintext
~~~

> Interview opening • I would distinguish an application error from a proxy connection failure. A failed handshake before dispatch points to the upstream configuration.

**Diagnosis in this case**  The proxy attempted a secure upstream handshake against the wrong port.

**Immediate response**  Drain the faulty pool and preserve request correlation. Keep required transport protection enabled.

**Correction and validation**  Restore the approved secure target listener and test protocol, identity and full response from the proxy.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The gateway could not establish the expected service connection. We’re verifying routing and request status. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What distinguishes this from 504?

The proxy encountered an invalid upstream exchange. A 504 typically describes waiting too long for an upstream response.

<a id="case-39-07-09"></a>

### 39.07.09 · HTTP 503 — what would you check and do next?

**Syllabus**  HTTP 503

**Initial report**  New orders receive 503 during a deployment.

**First question**  Is the service overloaded or are no endpoints eligible?

~~~text
grep -F '39.07.09' evidence.tsv
available_targets=0 readiness=failed common_config=missing
~~~

> Interview opening • I would compare ready instance counts with demand. All replacements failing the same dependency check suggests missing configuration rather than a transient traffic peak.

**Diagnosis in this case**  A required configuration was absent from all replacement instances, removing serving capacity.

**Immediate response**  Stop expansion and restore the last compatible ready pool. Avoid a retry storm and protect cancellation access.

**Correction and validation**  Gate rollout on actual ready endpoints and critical configuration. Confirm fresh end-to-end responses before opening flow.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The replacement instances are unavailable. We’re checking the previous service path and queued requests. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  When should a client retry?

Only under the contract with bounded delay, valid intent and duplicate protection. Respect Retry-After where supplied.

<a id="case-39-07-10"></a>

### 39.07.10 · HTTP 504 — what would you check and do next?

**Syllabus**  HTTP 504

**Initial report**  The proxy times out on order creation.

**First question**  Did upstream finish after the gateway deadline?

~~~text
grep -F '39.07.10' evidence.tsv
edge=504 at 2.0s upstream_commit=2.3s order=Q10
~~~

> Interview opening • I would reconcile the upstream result after the gateway stopped waiting. A recorded completion rules out simply creating another order.

**Diagnosis in this case**  The upstream operation outlived the proxy deadline and completed successfully.

**Immediate response**  Resolve Q10 through its original key and warn the client against duplicate creation.

**Correction and validation**  Align deadlines and offer durable asynchronous receipt or result lookup. Test completion just beyond timeout.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The operation completed after the response deadline. We’re confirming the result under the original reference. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Would raising every timeout solve it?

It may increase occupied resources and move failure elsewhere. Measure service time and queueing first.

<a id="case-39-07-11"></a>

### 39.07.11 · Request timeout — what would you check and do next?

**Syllabus**  Request timeout

**Initial report**  A client times out without any HTTP response.

**First question**  Did the request leave the client, reach ingress or commit?

~~~text
grep -F '39.07.11' evidence.tsv
client_deadline=500ms server=201 at 420ms response_link_reset=true
~~~

> Interview opening • I would look for the original business identity at the server. A lost response can produce the same client symptom as an unsent request.

**Diagnosis in this case**  The response was lost after a successful server operation.

**Immediate response**  Hold additional attempts until the original intent is checked. Use the approved result lookup.

**Correction and validation**  Persist request-result mappings and exercise lost responses. Verify the client recovers the existing ID.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The server recorded the operation. We’re confirming its result before any further request. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  How does this differ from a 504?

Here the client received no gateway status. Its own timer expired. Both outcomes still require side-effect checks.

<a id="case-39-07-12"></a>

### 39.07.12 · Duplicate request — what would you check and do next?

**Syllabus**  Duplicate request

**Initial report**  Two identical requests run concurrently and both create rows.

**First question**  Is the idempotency check atomic with creation?

~~~text
grep -F '39.07.12' evidence.tsv
key=R12 lookup1=absent lookup2=absent outcomes=Q12a,Q12b
~~~

> Interview opening • I would compare the two workers’ read and commit times. Both seeing an absent key before either inserts explains a duplicate under concurrency.

**Diagnosis in this case**  A separate read followed by insert introduced a race.

**Immediate response**  Contain both potential obligations and verify external effects before corrective action.

**Correction and validation**  Enforce a scoped unique key and transactional result record. Run concurrent tests and check one definitive result.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • Two requests passed the duplicate check. We’re confirming the actual business effects and containing further repeats. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What if the repeated key has a different body?

Return a visible conflict under the contract. Never silently substitute an unrelated stored result.

<a id="case-39-07-13"></a>

### 39.07.13 · Missing webhook — what would you check and do next?

**Syllabus**  Missing webhook

**Initial report**  The provider marks a webhook delivered but no fill appears.

**First question**  Was the callback persisted before the successful response?

~~~text
grep -F '39.07.13' evidence.tsv
callback=200 enqueue=failed event=E13 provider_retries=0
~~~

> Interview opening • I would compare the provider’s acknowledgement with the receiver’s durable inbox. A success reply before storage can lose the event on restart.

**Diagnosis in this case**  The receiver acknowledged before durable ingestion. The provider had no reason to resend.

**Immediate response**  Obtain the event through authorized history and recover it once after checking prior postings.

**Correction and validation**  Acknowledge only after durable acceptance. Test broker delivery failure and reconcile event IDs periodically.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The update was acknowledged before it was safely saved. We’re reconciling the missing event. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Why verify the provider signature on replay too?

Recovery must preserve sender authenticity and authorized replay controls. Use the provider-supported verifier.

<a id="case-39-07-14"></a>

### 39.07.14 · WebSocket disconnect — what would you check and do next?

**Syllabus**  WebSocket disconnect

**Initial report**  A live order screen reconnects but misses two updates.

**First question**  Did the client resume from its last contiguous event?

~~~text
grep -F '39.07.14' evidence.tsv
last_seen=80 first_after_reconnect=83 resume_cursor=absent
~~~

> Interview opening • I would compare the last saved sequence before reconnect with the first one after it. Fresh events can conceal an earlier gap.

**Diagnosis in this case**  The client reconnected to live traffic without recovering events 81–82.

**Immediate response**  Flag the view incomplete. Use the authoritative status source while resynchronizing.

**Correction and validation**  Resume from a durable cursor or reload a consistent snapshot plus deltas. Verify final state through 83.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The live feed resumed with two updates missing. We’re restoring continuity and checking the displayed state. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Does reconnecting a WebSocket guarantee replay?

No. Resumption is an application-level contract.

<a id="case-39-07-15"></a>

### 39.07.15 · Authentication token expiry — what would you check and do next?

**Syllabus**  Authentication token expiry

**Initial report**  Requests start failing on every worker at the same minute.

**First question**  Are credentials expired, clocks inconsistent or refreshes failing?

~~~text
grep -F '39.07.15' evidence.tsv
expiry=14:00Z requests=14:01Z refresh_job=failed clock=aligned
~~~

> Interview opening • I would inspect the distribution of failures across workers. One expiry boundary across many clients implicates shared renewal rather than individual permissions.

**Diagnosis in this case**  A shared renewal job failed and all workers reused expired tokens.

**Immediate response**  Restore the approved renewal path and coordinate refresh to avoid synchronized load. Do not prolong validity locally.

**Correction and validation**  Monitor refresh failures, use bounded early renewal and test expiry under concurrency. Check new authenticated calls.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • A shared sign-in renewal failed. We’re validating restored access and outstanding requests. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  What should logs contain?

Reason code, issuer alias, timing and correlation metadata. Exclude credential contents.

<a id="case-39-07-16"></a>

### 39.07.16 · Incorrect request payload — what would you check and do next?

**Syllabus**  Incorrect request payload

**Initial report**  The API accepts a price ten times the intended value.

**First question**  Are units, scale and serialization agreed for this product?

~~~text
grep -F '39.07.16' evidence.tsv
user=12.30 sent_integer=1230 divisor_expected=10 interpreted=123.0
~~~

> Interview opening • I would calculate the business units from the contract and one raw value. A valid integer can still be economically wrong by a factor of ten.

**Diagnosis in this case**  The client sent hundredths where the contract used tenths. Type validation alone passed.

**Immediate response**  Stop the affected product mapping and establish live order state before any correction.

**Correction and validation**  Use a versioned unit contract, exact decimal conversion and price tolerance controls. Test 12.30 round-trip and boundary prices.

**Escalation**  Involve the API owner and the responsible integration team.

> Client update • The request used an unexpected unit scale. We’re checking affected values against the agreed format. Keep your original tracking reference and avoid an unverified repeat. We’ll update you within ten minutes.

**Interview follow-up**  Could schema validation miss the problem?

Yes. An integer can be valid while representing the wrong economic unit.

### Quick revision

Match request and intent IDs at client, proxy, service and durable result. Establish whether any side effect occurred before allowing another attempt.

### Solved practice

**A new client release receives 400 before getting an order reference. Was the body malformed or rejected by a business rule?**

Hint — gateway=400 invalid_json line=1 downstream_calls=0

**Solution**  The serializer emitted malformed JSON. The gateway stopped before dispatch. Preserve sanitized request metadata and correct serialization rather than repeatedly sending the same input. Validate generated JSON against the API contract. Verify one accepted test and no dispatch for invalid input.

**The API accepts a price ten times the intended value. Are units, scale and serialization agreed for this product?**

Hint — user=12.30 sent_integer=1230 divisor_expected=10 interpreted=123.0

**Solution**  The client sent hundredths where the contract used tenths. Type validation alone passed. Stop the affected product mapping and establish live order state before any correction. Use a versioned unit contract, exact decimal conversion and price tolerance controls. Test 12.30 round-trip and boundary prices.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)
- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [IETF / JSON Web Token best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)

---

<a id="ch-39-08"></a>

## 39.08  Deployment Scenarios

Separate artifact identity, effective configuration and durable state. Protect healthy capacity and define a backout boundary before increasing exposure. Freeze expansion, identify the actual serving version and compare matched control traffic. Check compatibility with state already written before reversing a change. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-08-01"></a>

### 39.08.01 · Application fails after release — what would you check and do next?

**Syllabus**  Application fails after release

**Initial report**  A new build repeatedly exits before readiness.

**First question**  Is the application code failing or did its startup contract change?

~~~text
grep -F '39.08.01' evidence.tsv
build=B4 exit=2 required_config=country_map file=absent
~~~

> Interview opening • I would compare the signed package manifest with the startup requirement. A file absent from the package cannot be fixed by retrying startup.

**Diagnosis in this case**  The release introduced a required file that packaging omitted.

**Immediate response**  Freeze rollout and retain compatible healthy instances. Verify migrations before any reversal.

**Correction and validation**  Bundle required assets and add a clean-runtime boot test. Confirm readiness and representative business calls.

**Escalation**  Involve the release manager and service owner.

> Client update • A required file was missing from the release. We’re validating a complete package before activation. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why did unit tests pass?

They loaded fixtures from a developer tree that the packaged runtime did not contain.

<a id="case-39-08-02"></a>

### 39.08.02 · Incorrect configuration deployed — what would you check and do next?

**Syllabus**  Incorrect configuration deployed

**Initial report**  One region uses a certification endpoint after a change.

**First question**  Which configuration source won at runtime?

~~~text
grep -F '39.08.02' evidence.tsv
approved=prod endpoint_effective=cert override=old_environment
~~~

> Interview opening • I would compare effective values with the intended configuration. A higher-priority override explains how the approved file can be correct while behavior changes.

**Diagnosis in this case**  An environment override took precedence over the approved file.

**Immediate response**  Stop affected dispatch and account for every attempted instruction. Do not replay uncertain traffic automatically.

**Correction and validation**  Validate effective environment and destination identity before release. Check endpoint fingerprint and negative route guard.

**Escalation**  Involve the release manager and service owner.

> Client update • One setting took precedence over the approved value. We’re checking every affected instance. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why did file comparison look correct?

It missed the later override in configuration resolution.

<a id="case-39-08-03"></a>

### 39.08.03 · Database migration failure — what would you check and do next?

**Syllabus**  Database migration failure

**Initial report**  A schema rollout stops halfway through a data conversion.

**First question**  Which schema steps committed and where did row processing stop?

~~~text
grep -F '39.08.03' evidence.tsv
schema=v8 added_column=true backfill=62% error=unmapped_currency
~~~

> Interview opening • I would identify the last durable step before deciding to rerun. Unsupported values after a partial commit can make a blind restart repeat work.

**Diagnosis in this case**  The conversion encountered unsupported reference data after earlier steps became durable.

**Immediate response**  Keep compatible readers, stop dependent deployment and preserve the checkpoint. Avoid blindly rerunning all DDL.

**Correction and validation**  Validate source values before migration and make backfill resumable. Check all rows, currencies and aggregates before switching.

**Escalation**  Involve the release manager and service owner.

> Client update • The conversion stopped after some changes were saved. We’re verifying the completed records before continuing. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Can you assume one transaction rolled back every step?

No. DDL behavior depends on engine and statement. Inspect actual schema and durable checkpoints.

<a id="case-39-08-04"></a>

### 39.08.04 · Missing dependency — what would you check and do next?

**Syllabus**  Missing dependency

**Initial report**  A scheduled job works in staging but fails in the runtime image.

**First question**  Which module or native library is absent from the final stage?

~~~text
grep -F '39.08.04' evidence.tsv
job import=calendar_ext missing final_manifest=runtime_only
~~~

> Interview opening • I would compare the final runtime with the build environment. A passing build can depend on a library absent when the service starts.

**Diagnosis in this case**  A required runtime dependency was classified as build-only.

**Immediate response**  Use the approved previous image if compatible and protect the batch cutoff. Avoid untracked live installations.

**Correction and validation**  Lock dependencies and test the final image with a representative job. Verify reconciled output for the affected date.

**Escalation**  Involve the release manager and service owner.

> Client update • The service requires a component missing from the deployed package. We’re testing the corrected runtime. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid copying a package manually?

It creates drift, loses provenance and disappears on replacement.

<a id="case-39-08-05"></a>

### 39.08.05 · Backward compatibility issue — what would you check and do next?

**Syllabus**  Backward compatibility issue

**Initial report**  Older consumers fail as soon as the new producer starts.

**First question**  Was a field added, removed or reinterpreted?

~~~text
grep -F '39.08.05' evidence.tsv
producer=v3 qty_text removed consumer=v2 requires qty_text
~~~

> Interview opening • I would compare the active reader versions against the new message shape. Failures confined to older readers point to a broken compatibility promise.

**Diagnosis in this case**  The publisher removed a field while active readers still required it.

**Immediate response**  Stop incompatible publication and retain events. Use the compatible writer or versioned route.

**Correction and validation**  Expand first, migrate consumers and retire the old field after verified adoption. Replay a mixed-version fixture.

**Escalation**  Involve the release manager and service owner.

> Client update • Some consumers cannot read the updated message. We’re restoring compatibility and checking missed updates. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Will a producer-only rollback undo published records?

No. Already written incompatible events need a reader or a controlled translation.

<a id="case-39-08-06"></a>

### 39.08.06 · Performance degradation after release — what would you check and do next?

**Syllabus**  Performance degradation after release

**Initial report**  Candidate requests have higher p99 under matched traffic.

**First question**  Is extra latency in code, database, network or queueing?

~~~text
grep -F '39.08.06' evidence.tsv
control_queries=1 per request candidate=51 db_wait=180ms
~~~

> Interview opening • I would compare queries per order at equal child counts. Growth proportional to child count identifies extra application work rather than simply a busier market.

**Diagnosis in this case**  A loop introduced a per-child lookup and multiplied database work.

**Immediate response**  Halt expansion and drain the candidate if safe. Avoid exhausting shared database capacity.

**Correction and validation**  Batch the lookup and add query-count and tail-latency regression checks. Compare matched item counts.

**Escalation**  Involve the release manager and service owner.

> Client update • The new version performs additional lookups and is delaying responses. We’re checking the safer release path. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why compare item counts?

Large orders naturally cost more. Unmatched cohort sizes can mimic a release regression.

<a id="case-39-08-07"></a>

### 39.08.07 · Rollback failure — what would you check and do next?

**Syllabus**  Rollback failure

**Initial report**  Restoring the previous build creates new parse failures.

**First question**  What state did the newer version already write?

~~~text
grep -F '39.08.07' evidence.tsv
new_format=v6 persisted old_reader=max_v5
~~~

> Interview opening • I would test the former reader against the current stored format before redeploying it. An incompatible format makes the old build unsafe on its own.

**Diagnosis in this case**  A storage change made the prior binary incompatible. Rolling back code alone cannot restore service.

**Immediate response**  Hold expansion, preserve new writes and use an approved compatible reader or forward repair. Avoid restoring over live data.

**Correction and validation**  Rehearse rollback after new writes and maintain compatibility through the backout window. Verify both representations.

**Escalation**  Involve the release manager and service owner.

> Client update • The previous version cannot read the updated records safely. We’re validating a compatible recovery. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  When would restoring a backup be unsafe?

When later accepted obligations cannot be reconstructed or the restore would overwrite authoritative history.

<a id="case-39-08-08"></a>

### 39.08.08 · Environment-specific issue — what would you check and do next?

**Syllabus**  Environment-specific issue

**Initial report**  One production zone fails while other instances use the same digest.

**First question**  Which external dependency differs by zone?

~~~text
grep -F '39.08.08' evidence.tsv
artifact=same certificate_bundle=previous only_in_zone_C
~~~

> Interview opening • I would compare mounted configuration across zones with the same application image. A failure isolated to one trust configuration points away from the shared binary.

**Diagnosis in this case**  The zone-specific mounted trust configuration drifted from the approved release.

**Immediate response**  Preserve healthy capacity and exclude the faulty cohort. Keep certificate checks enabled.

**Correction and validation**  Version and verify mounted configuration across zones. Require a fresh partner handshake before rejoining.

**Escalation**  Involve the release manager and service owner.

> Client update • One location has a different trust configuration. We’re checking its connections before returning it to service. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why is image identity insufficient?

The runtime also depends on mounted data, policy, network and workload identity.

<a id="case-39-08-09"></a>

### 39.08.09 · UAT passed but production failed — what would you check and do next?

**Syllabus**  UAT passed but production failed

**Initial report**  UAT passed but the open overwhelms production.

**First question**  Which production behavior was absent from acceptance testing?

~~~text
grep -F '39.08.09' evidence.tsv
UAT=50/s sequential production=2200/s concurrent pool_wait=6s
~~~

> Interview opening • I would reproduce the opening burst and compare queue time with connection occupancy. Sequential success in acceptance testing leaves concurrency untested.

**Diagnosis in this case**  The acceptance fixture missed burst concurrency and exhausted the shared pool at open.

**Immediate response**  Limit optional work and protect urgent actions. Shift traffic only within verified capacity.

**Correction and validation**  Add realistic burst and reconnect tests using safe fixtures. Prove throughput, latency and post-burst drain with one failure.

**Escalation**  Involve the release manager and service owner.

> Client update • Opening demand exhausted shared capacity. We’re protecting existing work and testing recovery under representative load. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Was UAT therefore worthless?

It validated user behavior within scope. Separate load and resilience tests were missing.

<a id="case-39-08-10"></a>

### 39.08.10 · Trading session affected after deployment — what would you check and do next?

**Syllabus**  Trading session affected after deployment

**Initial report**  Both old and new adapters attempt the same FIX login during rollout.

**First question**  Did the controller enforce exclusive session ownership?

~~~text
grep -F '39.08.10' evidence.tsv
rolling_update surge=1 two_pods_same_sender peer=duplicate_logon
~~~

> Interview opening • I would reconstruct writer ownership during the rollout. Simultaneous outbound activity is different from a harmless reconnect on a replacement instance.

**Diagnosis in this case**  A generic stateless rollout briefly created two session writers.

**Immediate response**  Stop overlapping activation and verify the authoritative connection, session counters and live orders with the peer.

**Correction and validation**  Require fenced transfer and readiness by ownership. Rehearse roll-forward and rollback while preserving one session.

**Escalation**  Involve the release manager and service owner.

> Client update • Two instances briefly controlled one session. We’re verifying a single owner and reconciling messages across the change. Please use the agreed support path for urgent exceptions. We’ll update you within ten minutes.

**Interview follow-up**  Why not rely on the broker rejecting one connection?

Rejection can disrupt the healthy owner and does not reconcile divergent local state.

### Quick revision

Freeze expansion, identify the actual serving version and compare matched control traffic. Check compatibility with state already written before reversing a change.

### Solved practice

**A new build repeatedly exits before readiness. Is the application code failing or did its startup contract change?**

Hint — build=B4 exit=2 required_config=country_map file=absent

**Solution**  The release introduced a required file that packaging omitted. Freeze rollout and retain compatible healthy instances. Verify migrations before any reversal. Bundle required assets and add a clean-runtime boot test. Confirm readiness and representative business calls.

**Both old and new adapters attempt the same FIX login during rollout. Did the controller enforce exclusive session ownership?**

Hint — rolling_update surge=1 two_pods_same_sender peer=duplicate_logon

**Solution**  A generic stateless rollout briefly created two session writers. Stop overlapping activation and verify the authoritative connection, session counters and live orders with the peer. Require fenced transfer and readiness by ownership. Rehearse roll-forward and rollback while preserving one session.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

<a id="ch-39-09"></a>

## 39.09  Multi-Asset Scenarios

Reconstruct the economics from an independently verified product specification and the correct effective time. The numbers and policies are fictional. A real dispute needs the contract, venue methodology and statement applicable to that event. Match the exact instrument, effective date and account. Align units, conventions, side, currency and timestamps, then independently recompute the disputed result. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-09-01"></a>

### 39.09.01 · Incorrect futures multiplier — what would you check and do next?

**Syllabus**  Incorrect futures multiplier

**Initial report**  A futures P&L estimate is exactly half the clearing statement.

**First question**  Which multiplier and quote units apply to this exact contract?

~~~text
grep -F '39.09.01' evidence.tsv
long=3 move=4 points configured=25 official_fixture=50 per point
~~~

> Interview opening • I would hold contract count and price change constant. A twofold difference matching the contract-size ratio points to the selected instrument.

**Diagnosis in this case**  The mapping selected a smaller contract. The correct gain is 3 × 4 × 50 = 600 versus 300 displayed.

**Immediate response**  Flag valuations and hold dependent risk increases until the contract is verified. Preserve original trades.

**Correction and validation**  Key contract specifications by product and effective date. Test one-tick value and clearing reconciliation.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The displayed gain used the smaller contract size. We’re checking positions and recalculating affected amounts. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Can you reuse this multiplier for other futures?

No. Use each contract’s current point value and quote convention.

<a id="case-39-09-02"></a>

### 39.09.02 · Incorrect margin calculation — what would you check and do next?

**Syllabus**  Incorrect margin calculation

**Initial report**  The risk screen shows less collateral required than clearing.

**First question**  Are both figures for the same portfolio, model version and valuation instant?

~~~text
grep -F '39.09.02' evidence.tsv
base_requirement=12000 approved_addon=3000 screen=12000
~~~

> Interview opening • I would reconcile base margin and additions separately. A difference equal to the concentration charge can remain even when the price inputs agree.

**Diagnosis in this case**  The local calculation omitted a fictional concentration add-on. Expected total is 15,000.

**Immediate response**  Use the approved authoritative margin result and escalate the shortfall. Do not infer margin from notional alone.

**Correction and validation**  Version parameters, offsets and add-ons together. Reconcile component totals for the same portfolio snapshot.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The local estimate omitted an additional margin charge. We’re checking the corrected requirement with the clearing source. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Could two legitimate models differ?

Yes. Initial versus maintenance, house versus clearing and offset eligibility can all differ.

<a id="case-39-09-03"></a>

### 39.09.03 · Futures rollover issue — what would you check and do next?

**Syllabus**  Futures rollover issue

**Initial report**  A roll dashboard reports completion but the front contract still has exposure.

**First question**  Which legs actually filled and in what ratio?

~~~text
grep -F '39.09.03' evidence.tsv
old_long=10 sold_old=7 bought_new=10
~~~

> Interview opening • I would reconcile old and new expiries separately. A complete new leg cannot offset an unclosed position in the old contract by assumption.

**Diagnosis in this case**  The workflow treated completion of the new leg as completion of both. Three old contracts remain long.

**Immediate response**  Escalate residual and combined exposure to the desk. Never automatically repeat the full spread.

**Correction and validation**  Track each leg and ratio with independent fills and reconcile both expiries. Test a partial first leg.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • Three contracts remain in the old expiry. The desk is checking exposure and the time left to act. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Is the new position simply ten contracts?

It includes ten new and three old with distinct maturities and potentially different risk.

<a id="case-39-09-04"></a>

### 39.09.04 · Expired contract trading — what would you check and do next?

**Syllabus**  Expired contract trading

**Initial report**  The router offers a contract after its last permitted trading time.

**First question**  Did validation use maturity or the actual venue cutoff?

~~~text
grep -F '39.09.04' evidence.tsv
last_trade=14:00Z accepted_locally=14:03Z delivery_date=later
~~~

> Interview opening • I would compare the last trading instant with the delivery date. An instrument can still exist for settlement after order entry closes.

**Diagnosis in this case**  The eligibility rule used delivery date instead of the last trading instant.

**Immediate response**  Disable affected new routing and verify any broker responses. Escalate open exposure ahead of settlement.

**Correction and validation**  Load venue calendars and product-specific last-trade rules. Test before, at and after cutoff with the correct time zone.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The contract is past its trading cutoff. We’re checking outstanding instructions and delivery obligations. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Why not roll the order automatically?

A new expiry is a different economic instruction requiring authority.

<a id="case-39-09-05"></a>

### 39.09.05 · Incorrect option strike mapping — what would you check and do next?

**Syllabus**  Incorrect option strike mapping

**Initial report**  An option request for strike 125 selects 12.5.

**First question**  Did the adapter apply the correct decimal scale and series identifier?

~~~text
grep -F '39.09.05' evidence.tsv
wire_strike=125000 source_scale=1000 local_scale=10000
~~~

> Interview opening • I would compare the canonical series with the encoded strike before examining option valuation. A constant tenfold difference suggests scaling.

**Diagnosis in this case**  The adapter divided by an extra factor of ten. The intended strike is 125.

**Immediate response**  Stop affected series and verify the actual counterpart instrument before further action.

**Correction and validation**  Match underlying, strike, right, expiry, deliverable and multiplier. Test adjusted and ordinary series against reference data.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The strike mapping points to the wrong series. We’re verifying the affected contracts and orders. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Is the symbol alone sufficient?

Display symbols can abbreviate adjusted terms. Use the authoritative series identity and deliverable.

<a id="case-39-09-06"></a>

### 39.09.06 · Option expiry issue — what would you check and do next?

**Syllabus**  Option expiry issue

**Initial report**  A client disputes an option expiry processing result.

**First question**  Which cutoffs, exercise policy and underlying reference applied?

~~~text
grep -F '39.09.06' evidence.tsv
broker_instruction_cutoff=15:30 local_time receipt=15:37 market_close=16:00
~~~

> Interview opening • I would reconstruct the receipt time in the broker’s timezone. Market close and the operative instruction cutoff can differ.

**Diagnosis in this case**  The instruction missed the agreed broker deadline despite preceding the market close.

**Immediate response**  Escalate immediately to the authorized options desk. Confirm recorded instruction and actual outcome without promising exercise.

**Correction and validation**  Version expiry calendars, broker deadlines and exception handling. Reconcile resulting cash or underlying positions.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The instruction reached the broker after its agreed cutoff. We’re confirming the final exercise status. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Does in-the-money status guarantee a specific outcome?

No. Verify product style, broker and clearing rules, instructions and applicable exceptions.

<a id="case-39-09-07"></a>

### 39.09.07 · Incorrect bond accrued interest — what would you check and do next?

**Syllabus**  Incorrect bond accrued interest

**Initial report**  Accrued interest differs on a fixed-rate bond.

**First question**  What coupon period, day-count basis and settlement date were used?

~~~text
grep -F '39.09.07' evidence.tsv
face=100000 annual_coupon=6% semiannual elapsed=60 period=180 system=500
~~~

> Interview opening • I would calculate the period coupon first, then apply the agreed accrued fraction. A different day-count convention can change the invoice without a price error.

**Diagnosis in this case**  For the stated simple period fraction, coupon is 3,000 and accrued amount is 3,000 × 60/180 = 1,000. The system halved the coupon twice.

**Immediate response**  Hold the disputed cash confirmation and check schedule, ex-coupon terms and basis with operations.

**Correction and validation**  Apply frequency once and validate accrual around coupon dates against an independent source.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • We’re recalculating accrued interest using the agreed coupon dates and convention. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Would this formula apply unchanged to every bond?

No. Irregular periods, day counts, floating coupons and market conventions can change it.

<a id="case-39-09-08"></a>

### 39.09.08 · Clean and dirty price mismatch — what would you check and do next?

**Syllabus**  Clean and dirty price mismatch

**Initial report**  A bond confirmation differs from the quote by exactly 1.25 per 100.

**First question**  Was the quote clean and was interest already included in settlement?

~~~text
grep -F '39.09.08' evidence.tsv
clean=98.50 accrued=1.25 face=200000 invoiced=199500
~~~

> Interview opening • I would align quotation basis and face amount before alleging a price difference. Adding accrued interest reconciles this invoice.

**Diagnosis in this case**  Dirty price is 99.75 per 100. At 2,000 units of 100 the invoice is 199,500 before other charges. The comparison mixed price bases.

**Immediate response**  Explain the conversion and withhold any duplicate interest adjustment.

**Correction and validation**  Label clean, accrued and dirty separately. Test the invoice against principal and accrued legs once.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The two prices use different interest conventions. We’re verifying the invoice, including accrued interest. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  What is the clean amount?

98.50 × 2,000 = 197,000. Accrued interest contributes 2,500.

<a id="case-39-09-09"></a>

### 39.09.09 · Incorrect FX value date — what would you check and do next?

**Syllabus**  Incorrect FX value date

**Initial report**  The FX confirmation settles one business day later than expected.

**First question**  Do both currency calendars permit the proposed value date?

~~~text
grep -F '39.09.09' evidence.tsv
illustrative T+2 trade=Mon Tue=valid Wed=currency_B_holiday Thu=valid
~~~

> Interview opening • I would mark eligible days on both currency calendars. One local holiday can move the joint settlement date even when the pair’s standard lag is correct.

**Diagnosis in this case**  The local calendar counted Wednesday for both currencies. The agreed fixture requires two jointly eligible days, yielding Thursday.

**Immediate response**  Confirm instructions with settlement operations and counterparties before changing either cash leg.

**Correction and validation**  Maintain pair-specific settlement rules and holiday versions. Recheck both currency legs and cutoff cases.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The calendars differ for one currency. We’re confirming the valid settlement date with both sides. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Are all spot pairs T+2?

No. Follow the applicable pair and market convention including exceptions.

<a id="case-39-09-10"></a>

### 39.09.10 · Incorrect currency conversion — what would you check and do next?

**Syllabus**  Incorrect currency conversion

**Initial report**  A EUR cash amount translated to USD is too low.

**First question**  Which currency is the base and what are the quote units?

~~~text
grep -F '39.09.10' evidence.tsv
EUR=10000 EURUSD=1.10 system_USD=9090.91
~~~

> Interview opening • I would write the units beside the rate and cancel them explicitly. This distinguishes an inverted operation from a stale market price.

**Diagnosis in this case**  The system divided where it should multiply. USD per EUR times EUR gives 11,000 USD.

**Immediate response**  Flag affected valuations and verify rate source, side and timestamp. Avoid altering original trade cash flows.

**Correction and validation**  Store explicit units and direction. Test direct and reciprocal conversions with rounding policy.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The conversion applied the rate in the wrong direction. We’re verifying both currency amounts. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  What changes for a USD-to-EUR conversion at the same illustrative rate?

Divide the USD amount by USD per EUR. Executable bid and ask can differ.

<a id="case-39-09-11"></a>

### 39.09.11 · Incorrect crypto funding payment — what would you check and do next?

**Syllabus**  Incorrect crypto funding payment

**Initial report**  A perpetual position shows a funding credit instead of a debit.

**First question**  What position, sign convention, instrument and funding instant apply?

~~~text
grep -F '39.09.11' evidence.tsv
linear_long_notional=20000 interval_rate=0.01% positive_rate_longs_pay ledger=+2
~~~

> Interview opening • I would verify side and sign at the funding timestamp before disputing the rate. Correct magnitude with reversed cash direction is a posting issue.

**Diagnosis in this case**  Under this fictional convention a long pays 20,000 × 0.0001 = 2. The ledger inverted the sign.

**Immediate response**  Reconcile the eligible position and interval with the venue statement. Avoid another adjustment until existing postings are traced.

**Correction and validation**  Version sign and instrument formulas. Test both sides and repeated settlements using a unique interval key.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The funding payment appears with the opposite sign. We’re checking the position and ledger entry. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Should an annual rate be multiplied directly by notional?

No. Apply the contract’s precise interval and conversion conventions.

<a id="case-39-09-12"></a>

### 39.09.12 · Crypto liquidation dispute — what would you check and do next?

**Syllabus**  Crypto liquidation dispute

**Initial report**  A client claims liquidation occurred above the last traded trigger.

**First question**  Which mark, collateral mode and threshold governed the event?

~~~text
grep -F '39.09.12' evidence.tsv
fixture equity_at_mark=940 maintenance=1000 last_trade_based_equity=1130
~~~

> Interview opening • I would reconstruct the contractual trigger from the event-time mark and margin state. A last-trade chart alone cannot disprove a mark-based trigger.

**Diagnosis in this case**  Under the stated venue model mark-based equity fell below maintenance even though the last-trade estimate did not.

**Immediate response**  Preserve margin snapshots, funding, fills and timestamps. Escalate to authorized risk review without promising reversal.

**Correction and validation**  Expose mark and maintenance inputs and replay the venue-specific calculation including fees and collateral. Reconcile execution separately.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • We’re reviewing the event-time reference price, account equity and applicable liquidation rule. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Does crossing a threshold prove the final fill price was correct?

No. Trigger eligibility and subsequent liquidation execution are separate investigations.

<a id="case-39-09-13"></a>

### 39.09.13 · Delayed blockchain deposit — what would you check and do next?

**Syllabus**  Delayed blockchain deposit

**Initial report**  A transfer appears on-chain but is not credited to the account.

**First question**  Is the network correct and has the platform’s finality threshold been met?

~~~text
grep -F '39.09.13' evidence.tsv
network=expected confirmations=3 fictional_policy=6 credit=held
~~~

> Interview opening • I would compare confirmed depth with the platform’s credit rule. A visible transfer below that threshold differs from a failed credit after eligibility.

**Diagnosis in this case**  The deposit has not reached the example platform’s confirmation threshold. Visibility alone is insufficient.

**Immediate response**  Provide the observed status and next check. Avoid duplicate transfer instructions and never request private keys.

**Correction and validation**  Reconcile network, transaction, destination and memo where applicable. Verify a single credit after eligibility and screening.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The transfer is visible and still awaiting the required confirmation depth. We’re monitoring its status. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  What if confirmations drop?

A chain reorganization or indexer inconsistency may affect status. Follow the supported network’s finality and escalation policy.

<a id="case-39-09-14"></a>

### 39.09.14 · ETF NAV discrepancy — what would you check and do next?

**Syllabus**  ETF NAV discrepancy

**Initial report**  An ETF trades at 101 while the displayed NAV is 100.

**First question**  Are price and NAV in the same currency and as of the same time?

~~~text
grep -F '39.09.14' evidence.tsv
market=101 at 14:00 NAV=100 prior_close underlying_market=closed
~~~

> Interview opening • I would align valuation times before measuring a premium. A price compared with an earlier valuation can imply a misleading difference.

**Diagnosis in this case**  The apparent 1% premium uses a stale comparison. It does not establish that the fund is mispriced.

**Immediate response**  Label valuation time and verify official NAV, market spread and underlying sessions before raising a booking correction.

**Correction and validation**  Align valuation timestamps and sources. Distinguish an indicative estimate from official NAV in the display.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The comparison used an older valuation. We’re aligning timestamps before assessing the difference. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Can a real premium persist?

Yes. Liquidity, transaction costs and limits on creation or redemption can affect convergence.

<a id="case-39-09-15"></a>

### 39.09.15 · Incorrect stock borrowing fee — what would you check and do next?

**Syllabus**  Incorrect stock borrowing fee

**Initial report**  Stock borrow accrual exceeds a trader’s one-day estimate.

**First question**  Are principal basis, rate, day count and accrual days identical?

~~~text
grep -F '39.09.15' evidence.tsv
fictional_basis=120000 annual_rate=3% days=3 denominator=360 fee=30
~~~

> Interview opening • I would separate the annualized rate from the number of chargeable days. A threefold amount over a weekend fits the stated accrual convention.

**Diagnosis in this case**  A weekend interval accrued three days. 120,000 × 0.03 × 3/360 = 30, versus 10 for one day.

**Immediate response**  Reconcile agreed collateral basis, rate changes and dates with the lending statement before adjusting.

**Correction and validation**  Store effective rates and calendar-day accruals. Test weekends, partial returns and repricing.

**Escalation**  Involve the product specialist, risk and operations.

> Client update • The fee covers three calendar days. We’re checking the accrual interval and agreed rate. Please retain the statement reference while the review is open. We’ll update you within ten minutes.

**Interview follow-up**  Is market value always the fee basis?

No. The agreement may specify collateral value, rounding or another basis. Use the actual contract.

### Quick revision

Match the exact instrument, effective date and account. Align units, conventions, side, currency and timestamps, then independently recompute the disputed result.

### Solved practice

**A futures P&L estimate is exactly half the clearing statement. Which multiplier and quote units apply to this exact contract?**

Hint — long=3 move=4 points configured=25 official_fixture=50 per point

**Solution**  The mapping selected a smaller contract. The correct gain is 3 × 4 × 50 = 600 versus 300 displayed. Flag valuations and hold dependent risk increases until the contract is verified. Preserve original trades. Key contract specifications by product and effective date. Test one-tick value and clearing reconciliation.

**Stock borrow accrual exceeds a trader’s one-day estimate. Are principal basis, rate, day count and accrual days identical?**

Hint — fictional_basis=120000 annual_rate=3% days=3 denominator=360 fee=30

**Solution**  A weekend interval accrued three days. 120,000 × 0.03 × 3/360 = 30, versus 10 for one day. Reconcile agreed collateral basis, rate changes and dates with the lending statement before adjusting. Store effective rates and calendar-day accruals. Test weekends, partial returns and repricing.

### Further reading

- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)
- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [Bitcoin / Confirmations](https://developer.bitcoin.org/devguide/block_chain.html)
- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [SEC / ETF mechanics](https://www.investor.gov/introduction-investing/investing-basics/glossary/authorized-participants)
- [ISLA / Securities lending](https://www.islaemea.org/assets/smart-pdfs/isla-securities-lending-market-report-march-2021/files/downloads/ISLA_SLReport_Feb2021_final.pdf)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)

---

<a id="ch-39-10"></a>

## 39.10  Major Incident Simulations

Run each simulation independently. Name a commander, technical leads, scribe, business validator and update owner. Track outstanding orders separately from infrastructure status. Declare on credible impact, identify the exposed population and protect urgent controls. Assign parallel evidence checks, choose one intervention and set an explicit stop condition. Use the case number to query the fictional evidence table. The line below each command shows the observation field.

<a id="case-39-10-01"></a>

### 39.10.01 · Complete trading platform outage — what would you check and do next?

**Syllabus**  Complete trading platform outage

**Initial report**  13:30 UTC. All desks lose order entry and status during the opening burst.

**First question**  Can the desk still control live exposure through any independent channel, and what failed across both sites?

~~~text
grep -F '39.10.01' evidence.tsv
13:31 edge=up both sites auth_dependency=timeout broker_live_orders=64
~~~

> Interview opening • I would test the dependency shared by both sites before ordering another site transfer. Independent healthy applications cannot offset a common identity outage.

**Diagnosis in this case**  Both sites depend on one inaccessible identity endpoint. Application replicas alone cannot restore admission.

**Immediate response**  Declare a major incident, protect approved cancellation channels, assign all 64 orders to reconciliation and contain retries. Never disable authentication.

**Correction and validation**  Restore the authorized identity path, validate existing and fresh identities, reconcile all orders and reopen in cohorts. Exercise independent identity recovery.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Trading access is disrupted across both sites. We’re coordinating continuity procedures and checking outstanding orders. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  How do you sequence updates?

Name a commander and communications owner immediately. State confirmed scope, fallback, unknown exposures and a timed update. Confirm business recovery before closure.

<a id="case-39-10-02"></a>

### 39.10.02 · Multiple clients unable to trade — what would you check and do next?

**Syllabus**  Multiple clients unable to trade

**Initial report**  13:32 UTC. Four institutions cannot trade while another eight continue normally.

**First question**  Which configuration, entitlement service or gateway shard do the four share?

~~~text
grep -F '39.10.02' evidence.tsv
affected=4/12 profile_revision=R9 on shard S2; unchanged R8 passes same workflow
~~~

> Interview opening • I would compare affected accounts with an unaffected shard. A shared mapping change explains a sharp client boundary better than a platform-wide outage.

**Diagnosis in this case**  A shared permission mapping in R9 removed the required account associations for one shard.

**Immediate response**  Freeze propagation, isolate the affected cohort and verify that permissions were removed without exposing another tenant. Keep client communications separate.

**Correction and validation**  Restore the approved mapping and run allowed and denied tests per tenant. Expand only after desk validation and add staged policy comparison.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Several accounts cannot trade. We’re checking the affected permission mapping and protecting existing order access. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why avoid a global restart?

Healthy clients still have active exposure and restart does not repair the mapping. Bound the intervention to the failing cohort.

<a id="case-39-10-03"></a>

### 39.10.03 · Exchange connectivity outage — what would you check and do next?

**Syllabus**  Exchange connectivity outage

**Initial report**  13:35 UTC. Both links to one exchange are down with orders resting.

**First question**  Is the outage local, venue-wide or an isolated participant problem? What are the venue’s order-handling rules?

~~~text
grep -F '39.10.03' evidence.tsv
independent paths fail; venue bulletin=matching suspended; last confirmed working=32
~~~

> Interview opening • I would confirm market status independently of our gateway. A venue suspension leaves a separate question about orders already accepted.

**Diagnosis in this case**  The simulated venue has suspended matching. Transport loss does not establish cancellation of the 32 orders.

**Immediate response**  Engage exchange operations and the desk, hold new instructions and obtain authoritative open-order state. Do not route replacements while prior exposure is unknown.

**Correction and validation**  Follow the venue restart process, verify open orders and sequence recovery, then test approved flow. Rehearse venue-halt controls.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • The venue has suspended matching. We’re confirming the status of resting orders and available cancellation channels. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  What if another venue remains open?

Only eligible new intent may use approved routes. Confirm restrictions, prior exposure and client instructions first.

<a id="case-39-10-04"></a>

### 39.10.04 · Market-wide volatility incident — what would you check and do next?

**Syllabus**  Market-wide volatility incident

**Initial report**  13:37 UTC. Market volatility triggers a tenfold burst and pending cancels accumulate.

**First question**  Is a venue halt, local processing limit or retry feedback driving the delay?

~~~text
grep -F '39.10.04' evidence.tsv
new_orders=9000/s capacity=6000/s cancel_queue_age=9s shared_workers=true
~~~

> Interview opening • I would separate legitimate halt responses from delayed cancellation traffic. A starved shared queue can create risk even where trading continues.

**Diagnosis in this case**  The burst saturated a shared worker pool and starved risk-reducing activity. Halted names generated additional rejects.

**Immediate response**  Activate approved admission controls for new flow, preserve execution intake and cancel capacity, coordinate halt status and monitor oldest age.

**Correction and validation**  Separate urgent queues, enforce bounded retries and load-test burst and restart phases. Require queue recovery and desk validation.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Heavy activity is delaying some requests. We’re prioritizing cancellation access and confirming market status by instrument. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  How fast is backlog growing before mitigation?

At least 3,000 new orders per second under these simplified rates, before cancels and retries. State assumptions and time to exhaustion.

<a id="case-39-10-05"></a>

### 39.10.05 · Market data provider outage — what would you check and do next?

**Syllabus**  Market data provider outage

**Initial report**  13:40 UTC. All desks receive frozen prices from their primary vendor.

**First question**  Which instruments, venues and dependent algorithms consume the stale feed? Is the alternate equivalent?

~~~text
grep -F '39.10.05' evidence.tsv
primary_age=48s all receivers; vendor_notice=distribution outage; secondary lacks venue Y
~~~

> Interview opening • I would compare independent provider status and the backup entitlement list. A healthy alternate with partial coverage cannot support every affected symbol.

**Diagnosis in this case**  The primary distribution outage is confirmed. The alternate cannot cover all entitled markets.

**Immediate response**  Mark data stale, pause unsafe automation and use the validated alternate only for supported names. Keep venue Y restricted and protect cancels.

**Correction and validation**  Obtain consistent snapshots, reconcile sequences and compare independent prices before release. Maintain a tested entitlement and coverage matrix.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • The main price source is interrupted. We’re confirming which markets have verified alternate coverage. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why not switch the entire universe?

Coverage, symbology, depth and licensing differ. An apparently fresh substitute may represent another instrument.

<a id="case-39-10-06"></a>

### 39.10.06 · Database primary failure — what would you check and do next?

**Syllabus**  Database primary failure

**Initial report**  13:42 UTC. The order database primary fails with several ambiguous commits.

**First question**  Which replica is eligible and can the former writer still accept traffic?

~~~text
grep -F '39.10.06' evidence.tsv
primary=isolated quorum=healthy replica_applied=980 last_known_ack=983
~~~

> Interview opening • I would compare the primary’s last acknowledged position with the replica’s durable log. Three positions in doubt do not necessarily mean three lost trades.

**Diagnosis in this case**  Storage loss isolated the primary. Three acknowledged log positions are beyond the visible replica checkpoint.

**Immediate response**  Gate writes, fence the old owner and involve the database lead. Determine durable log recovery and external effects before accepting retries.

**Correction and validation**  Promote only an eligible consistent replica, reconcile through the last known obligations and test ambiguous-commit recovery. Monitor replication after promotion.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • We’re reconciling recent database activity before reopening writes. Some outcomes remain unconfirmed. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Are three positions necessarily three lost orders?

No. They are log positions. Inspect durable replay and the actual business transactions before declaring loss.

<a id="case-39-10-07"></a>

### 39.10.07 · Data center failover — what would you check and do next?

**Syllabus**  Data center failover

**Initial report**  13:44 UTC. The active data center is unreachable. Warm standby has capacity but cannot log on to one broker.

**First question**  Is the primary fenced, and are all secondary network identities authorized?

~~~text
grep -F '39.10.07' evidence.tsv
primary_fence=confirmed standby_source=DR2 broker_allowlist=DR1 only
~~~

> Interview opening • I would validate each recovery route independently. A site can be available while one counterparty still rejects its secondary address.

**Diagnosis in this case**  A facility outage triggered failover. An outdated contingency allowlist blocks one secondary route.

**Immediate response**  Activate validated services independently and hold that broker’s new flow. Request the approved network update and external order status through the contingency desk.

**Correction and validation**  Verify both paths, recover session and ledger state, reopen per route and plan failback separately. Certify secondary egress during regular drills.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Most recovery connections are being checked. One trading route remains unavailable pending counterparty validation. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Does RTO stop when servers start?

Only if that was the explicit milestone. Report time to usable business service and any still-restricted broker separately.

<a id="case-39-10-08"></a>

### 39.10.08 · Unreconciled executions after recovery — what would you check and do next?

**Syllabus**  Unreconciled executions after recovery

**Initial report**  13:47 UTC. Service is green after recovery but seven executions do not reconcile.

**First question**  Are these new obligations, repeated reports, reversals or late files?

~~~text
grep -F '39.10.08' evidence.tsv
seven breaks → four missing on local ledger, two replay copies, one bust pending
~~~

> Interview opening • I would reconcile by event identity and revision before netting totals. A missing range, replays and a reversal can conceal one another in a balance.

**Diagnosis in this case**  The recovery checkpoint skipped a range and the reconciliation import counted two replays. A bust still requires separate verification.

**Immediate response**  Hold affected downstream certification, recognize potential exposure and verify each identity and correction with the broker. Avoid netting differences away.

**Correction and validation**  Recover four confirmed fills once, classify two repeats and apply the validated reversal. Reconcile positions, gross cash and allocations before sign-off.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Some execution records remain unreconciled after recovery. We’re confirming each disputed event with the broker. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  What do you tell management before the bust is resolved?

Six discrepancies have a verified disposition. One correction is outstanding with a named owner and deadline. State remaining risk and next update.

<a id="case-39-10-09"></a>

### 39.10.09 · Production release failure before market open — what would you check and do next?

**Syllabus**  Production release failure before market open

**Initial report**  13:20 UTC. A release fails ten minutes before open. Backout takes six minutes and validation three.

**First question**  Is the prior artifact compatible with state already written, and when is the last safe decision?

~~~text
grep -F '39.10.09' evidence.tsv
new_schema=additive old_reader_test=pass candidates_ready=0/4 baseline_healthy=true
~~~

> Interview opening • I would compare time to opening with verified recovery and validation time. A nominally compatible backout still leaves just one minute for complications.

**Diagnosis in this case**  The candidate lacks required startup configuration. Backout is compatible in this exercise, but margin is only one minute without contingency.

**Immediate response**  Freeze the deployment, engage emergency authority immediately and retain the known-good path. Announce contingency if validation cannot finish safely.

**Correction and validation**  Verify active digest, limits, sessions, prices and cancellation before opening. Add preflight validation and an earlier change freeze.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • The new release failed readiness checks. We’re validating the prior version and will confirm opening readiness separately. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  What if the old reader fails the compatibility test?

Do not revert blindly. Preserve state and use an approved compatible repair or delayed opening with the business continuity plan.

<a id="case-39-10-10"></a>

### 39.10.10 · Critical incident involving multiple vendors — what would you check and do next?

**Syllabus**  Critical incident involving multiple vendors

**Initial report**  13:50 UTC. Network, broker and application vendors each report green while acknowledgements are delayed.

**First question**  Can all parties trace the same request across agreed UTC boundaries with known clock accuracy?

~~~text
grep -F '39.10.10' evidence.tsv
gateway_send=13:50:00.010 peer_receive=.018 peer_reply=.024 local_ingress=.032 blotter=13:50:05.032
~~~

> Interview opening • I would align a common request across vendor boundaries. Milliseconds on the wire followed by five seconds inside the local display path narrow the investigation.

**Diagnosis in this case**  The first large interval is local ingress to display. A delayed consumer checkpoint confirms an internal projection bottleneck.

**Immediate response**  Assign one coordinator, obtain authoritative status for live orders and keep users from resubmitting. Give each vendor only its authorized evidence.

**Correction and validation**  Recover the consumer from its safe checkpoint, verify complete order visibility and establish shared boundary timestamps for future cases.

**Escalation**  Involve the incident commander, business control and relevant external owners.

> Client update • Responses are reaching us, but the order view is delayed. We’re reconciling the backlog and checking current order status. Use the agreed contingency channel for urgent instructions. We’ll update you within ten minutes.

**Interview follow-up**  Why keep the vendor bridge open after locating the interval?

Verify the comparison on several requests and confirm counterparty state. Release teams when their evidence and follow-up owners are recorded.

### Quick revision

Declare on credible impact, identify the exposed population and protect urgent controls. Assign parallel evidence checks, choose one intervention and set an explicit stop condition.

### Solved practice

**13:30 UTC. All desks lose order entry and status during the opening burst. Can the desk still control live exposure through any independent channel, and what failed across both sites?**

Hint — 13:31 edge=up both sites auth_dependency=timeout broker_live_orders=64

**Solution**  Both sites depend on one inaccessible identity endpoint. Application replicas alone cannot restore admission. Declare a major incident, protect approved cancellation channels, assign all 64 orders to reconciliation and contain retries. Never disable authentication. Restore the authorized identity path, validate existing and fresh identities, reconcile all orders and reopen in cohorts. Exercise independent identity recovery.

**13:50 UTC. Network, broker and application vendors each report green while acknowledgements are delayed. Can all parties trace the same request across agreed UTC boundaries with known clock accuracy?**

Hint — gateway_send=13:50:00.010 peer_receive=.018 peer_reply=.024 local_ingress=.032 blotter=13:50:05.032

**Solution**  The first large interval is local ingress to display. A delayed consumer checkpoint confirms an internal projection bottleneck. Assign one coordinator, obtain authoritative status for live orders and keep users from resubmitting. Give each vendor only its authorized evidence. Recover the consumer from its safe checkpoint, verify complete order visibility and establish shared boundary timestamps for future cases.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [AWS Well-Architected — Recovery strategies](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html)

---

<a id="ch-39-lab"></a>

## 39.lab  How to investigate an unfamiliar incident

The ten categories contain 141 independent fictional situations. Each case has a reference such as 39.01.09. Use the scenario library for an unrevealed question, the notes for a worked response and the evidence file for an independent investigation. The ten-minute update interval is an example, not a universal SLA.

### What do you record from the initial complaint?

**Syllabus**  Initial alert or client complaint · Business context · Available evidence

Capture the reported action, business deadline, affected scope, first bad time, last good event and one safe identifier. Establish who controls outstanding risk and which alternatives are approved. Preserve original data under access controls and work from a sanitized timeline. Distinguish the reporter’s experience from what the system has proven.

**Interview follow-up**  What if the ticket says simply “orders down”?

Ask whether the problem affects submit, cancel, visibility or all activity. Establish account and route scope, representative IDs, external exposure and time to harm.

### How do you avoid guessing from the symptom?

**Syllabus**  Questions to ask · Initial hypotheses · Investigation order

State at least two plausible explanations and one observation that separates them. For a duplicate execution compare separate trades, a replay, two log copies and a repeated posting. Start with safety and the last independently confirmed boundary. Move forward through the workflow and compare a healthy peer. Choose the least disruptive check that can change your next action.

**Interview follow-up**  Why not restart before taking evidence?

A restart can discard transient state, disturb a healthy writer, trigger replay and temporarily conceal the cause.

### How do you query the fictional evidence?

**Syllabus**  Commands and queries · Sample outputs

Download evidence.tsv from this chapter or Syllabus → Practice files. Each tab-separated record contains case ID, category, report and observation. The file deliberately omits the model answer. Use fixed-string search for a case ID or the Python standard library for portable lookup in the training folder.

~~~bash
grep -F '39.01.09' evidence.tsv
~~~

~~~python
import csv
with open("evidence.tsv", encoding="utf-8", newline="") as f:
    rows = {row["case_id"]: row for row in csv.DictReader(f, delimiter="\t")}
assert len(rows) == 141
print(rows["39.01.09"]["observation"])
~~~

~~~text
17=E7 32=40 seen_twice second_43=Y broker_fills=1 ledger_postings=2
~~~

These are compact observations, not complete wire messages or live system records. For Linux and database cases, the command before the arrow illustrates a potential source of evidence. Never execute arbitrary text from a log.

**Interview follow-up**  How do you check whether apparent duplication is economic?

Count independent broker executions and compare actual durable ledger effects for the same scoped ID, event type and revision.

### What evidence supports the diagnosis?

**Syllabus**  Reasoning · Root cause

The example shows one broker fill, two observations and two postings. A duplicate ingestion effect is supported. A replay flag alone would not establish it. Inspect transactional receipt handling before claiming the exact code defect. Keep the observation, inference, confirmed cause and unresolved questions distinct.

**Reasoning from competing hypotheses**  A delayed UI and a missing ledger entry both look like “no fill” to the dealer. A committed execution at the expected version weakens the missing-ledger hypothesis. A healthy projection through that same version weakens the backlog hypothesis. State which observation would falsify your preferred explanation before taking corrective action.

**Interview follow-up**  What would overturn that answer?

Two legitimate scoped broker trades, an explicit correction or a report that duplicated rows only through its query would change the conclusion.

### How do you combine mitigation, recovery and permanent repair?

**Syllabus**  Immediate mitigation · Recovery risks · Permanent resolution · Validation

Contain new harm while preserving the ability to cancel and receive fills. Identify what can go wrong during the intervention, who may approve it and the exact condition for stopping. Compare against a known-good path before and after. Reconcile the original affected population and downstream state, then observe new activity under representative load.

For E7, retain the valid 40-share execution and reverse only the verified extra effect through the approved ledger process. Record identity and effect atomically, then simulate failure between commit and acknowledgement. Confirm one economic posting, a visible replay and correct position.

**Interview follow-up**  What if the original posting was already reversed?

Reconstruct the complete correction chain. A second reversal could create the opposite error.

### What do the client and escalation owner need?

**Syllabus**  Client communication · Escalation · Prevention

Give the client a scoped fact, a safe action and the next update time. Provide the technical owner a sanitized timeline, artifact identity, hypothesis, evidence and decision deadline. Escalate immediately if exposure, time or access exceeds your authority. Replace a generic lesson such as “monitor closely” with a named prevention action, owner and reproducible test.

**Interview follow-up**  How do you avoid overpromising?

Promise the next update and action within your control. Do not guarantee a recovery time the evidence cannot support.

### How do you turn an investigation into a spoken interview answer?

**Syllabus**  Interview answer · Interviewer follow-up questions

Give the first report, the risk, one competing explanation, the deciding evidence, your safe response and the proof of restoration. Treat the diagnosis as the outcome of this fictional fixture rather than a universal explanation. Finish with prevention and invite the follow-up.

> In this simulation, the same execution appeared twice after reconnect. I checked the broker’s fill history against the posting ledger because two log entries alone would not prove a financial error. There was one broker execution and two postings. I would contain downstream publication, arrange an approved correction and test replay after commit. I would close only after the position and external statement agreed.

**Interview follow-up**  You only had a minute. What would you do first?

Preserve the original reference, prevent an unverified repeat and get an independent external status check in motion. Assign ownership and a timed update before deeper investigation.

### Quick revision

Treat every case as a decision under uncertainty. Say what observation would change your mind and how you would verify the outcome.

### Solved practice

**Pick 39.01.09 and 39.05.09. Both look like duplicates. Why do the repairs differ?**

Hint — Compare base records with rendered rows.

**Solution**  The first has two durable postings for one execution and requires a controlled correction. The second multiplies rows in a join. Correct the query grain without modifying legitimate fills.

**Run a two-minute drill for a random case, then grade it out of five.**

Hint — Use one point per criterion.

**Solution**  Award one each for risk and scope, a competing explanation, a discriminating check, safe mitigation with escalation, and independent recovery validation. Repeat with new evidence if any element was missing.

**The venue has 50 distinct keys, the desk has 48 and the intersection is 46. Reconstruct both exception populations.**

Hint — Think in sets rather than net totals.

**Solution**  Four venue-only and two desk-only keys require investigation. The net count difference of two conceals six mismatches. Reconcile price, quantity and allocations on the 46 shared keys as well.

### Five-stage interview · A broker confirms fills during a database incident

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. The venue shows 120 executions, the gateway 120 receipts and the ledger 117 rows. Are exactly three trades missing?

Counts alone cannot prove it. Preserve the common cutoff and compare distinct economic keys, corrections and quantities. Hold affected downstream release. State the potential exposure and when the desk will hear the next verified update.

#### 2. Two of the 117 rows are repeats of existing IDs. How many keys may be absent?

Assuming 120 unique venue keys, 115 unique internal keys and no extras, five are missing. If one internal key is outside the venue set, the intersection falls to 114 and six are missing. Use both directions of the set difference.

#### 3. How do you decide where the break occurred?

Trace one absent key from venue evidence through raw gateway journal, message acknowledgment, consumer receipt, transaction outcome and position version. Compare with a neighboring successful key. A committed offset with no database receipt points to a different recovery path from a committed but invisible projection.

#### 4. The database recovers and the queue begins draining. Should you manually replay the missing five?

Establish current ownership, committed offsets and what is still queued. Avoid concurrent automatic and manual recovery. Recompute the break set at a fresh watermark and replay only verified outstanding events through the normal idempotent writer under authorization.

#### 5. What is your exit criterion and client update?

Require matched identities, quantities, cash, allocations and positions plus healthy processing lag over a defined interval. A defensible update is “Order entry is stable. We are verifying five execution records before releasing reports. The next update is due in 15 minutes.” Use the actual verified count.

### Further reading

- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

# Subject 40  /  Mock Interviews and Revision

---

<a id="ch-40-01"></a>

## 40.01–04  Round 1 · Markets, orders and economic exposure

Answer each prompt in 60–90 seconds, then work the challenge without looking at the answer. State currency, sign, units and the contract assumption behind every number.

### Explain an order, a trade, a position and settlement to a new support analyst.

**Syllabus**  40.01  Fundamentals mock interviews

An order is an instruction subject to eligibility and execution. A trade is a matched economic event. A position is the accumulated exposure after applicable events. Settlement discharges obligations through delivery of assets and payment. A pending order represents potential exposure before it becomes a trade.

Start flat. Submit a buy for 100, fill 40, then cancel the balance. An accepted final cancellation leaves 40 acquired and zero working. Cash settlement may occur later according to the relevant market and instrument. A working order count cannot replace position reconciliation.

**Interview follow-up**  What if the cancel was only requested?

The unfilled 60 can still execute. Keep the remaining exposure until a definitive status is known.

### How does a rise in market yield affect an existing fixed-rate bond and its holder?

**Syllabus**  40.02  Financial markets interviews

Discounting the same future cash flows at higher yields reduces present value, all else equal. For small parallel shifts, approximate proportional price change as minus modified duration times yield change in decimal form. At duration four and a 50-basis-point rise, the estimate is −2%. A position worth 100,000 loses roughly 2,000 in mark value.

**Interview follow-up**  Why might observed price differ?

Convexity, spread changes, optionality, nonparallel curve moves, liquidity and accrued interest conventions can all affect the observed change.

### A buy limit of 10.05 faces 100 at 10.00 and 200 at 10.05. What happens to 250 shares?

**Syllabus**  40.03  Equity trading interviews

Assume a continuous price-time book, displayed liquidity still available and execution at resting prices. Buy 100 at 10 and 150 at 10.05. Gross cost is 1,000 + 1,507.50 = 2,507.50. Weighted price is 10.03. Fifty shares remain offered at 10.05. The price limit controls the worst permitted buy price, not a guaranteed fill.

**Interview follow-up**  What if the order were immediate-or-cancel for 400?

With the same initial book, 300 execute and 100 cancel. A fill-or-kill instruction would require all 400 under the venue’s rules.

### Compare a futures position and a purchased call on the same reference asset.

**Syllabus**  40.04  Multi-asset interviews

A long future has approximately linear exposure to the contract price and typically requires margin and variation settlement. A purchased call gives an exercise right under its terms and has nonlinear exposure. At expiry, long call gross payoff per unit is max(spot − strike, 0). Subtract premium and apply the multiplier for net result before other costs.

For a call strike 100, premium 3, expiry spot 108 and multiplier 100, net is (8−3) × 100 = 500. For one long future entered at 100 with the same illustrative multiplier and final contract value 108, gross is 800. The capital and risk paths differ.

**Interview follow-up**  Is posted futures margin the maximum possible loss?

No. It supports performance and can change. Actual loss can exceed the initial posted amount.

### Quick revision

Name the lifecycle event, state assumptions and reconcile quantity, notional and economic outcome separately.

### Solved practice

**Reverse the call example to expiry at 96. Compare both results.**

Hint — A purchased call need not be exercised when out of the money.

**Solution**  Call net is −300, the premium paid. The illustrative long future loses 400. Ignore fees, financing and other contract differences in this exercise.

### Further reading

- [SEC Investor.gov — Stocks](https://www.investor.gov/introduction-investing/investing-basics/investment-products/stocks)
- [SEC / Settlement cycle and institutional processing](https://www.sec.gov/investment/settlement-cycle-small-entity-compliance-guide-15c6-1-15c6-2-204-2)
- [SEC Investor.gov — Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)

---

<a id="ch-40-05"></a>

## 40.05–07  Round 2 · FIX and order ownership

Sketch two lines on paper. One tracks session continuity. The other tracks economic state. Say which line each piece of evidence updates.

### Which fields establish whether an execution report changes exposure?

**Syllabus**  40.05  FIX protocol interviews

Identify the protocol profile, parties, direction and epoch. MsgSeqNum 34 is a session position. ClOrdID 11 and OrderID 37 link business instructions and counterpart order identity. ExecID 17 identifies an execution report within its agreed scope. ExecType 150 describes the event and OrdStatus 39 describes order state. Interpret LastQty 32, CumQty 14 and LeavesQty 151 according to event type.

In a FIX 4.4 trade report, 150=F, 32=20, 14=50 and 151=50 can represent a new 20-share fill after 30 already filled on a 100-share order. Validate corrections, duplicates and instrument units before posting.

**Interview follow-up**  Does a higher sequence number guarantee a new fill?

No. An administrative message advances session history too. Conversely an old sequence can be a needed recovery of a previously unprocessed trade.

### TCP is established but a FIX session never becomes usable. What do you check?

**Syllabus**  40.06  FIX connectivity interviews

Confirm the actual endpoint and transport security state, then compare the first outbound Logon and peer response under the negotiated profile. Check session schedule, sender and target, login identity, supported application version, heartbeat and expected sequence. Determine whether the peer saw the message before changing configuration.

A Logout with a reason is stronger evidence than a generic disconnect. Preserve the reason without sensitive material. If two writers compete, resolve ownership before more reconnects.

**Interview follow-up**  Why avoid a blanket sequence reset?

It can hide unrecovered messages and create an inconsistent epoch. Agree recovery with the peer, reconcile active orders and preserve original journals.

### How would you divide a parent order between OMS, EMS and FIX gateway?

**Syllabus**  40.07  OMS and EMS interviews

The OMS owns client or portfolio intent, approval and parent history. The EMS may plan and monitor child execution. The gateway manages counterparty protocol and transport. Actual boundaries vary. Name the authority for remaining quantity and the durable link among parent, children, route and execution IDs.

For 2,000 requested, 900 filled, 600 working and 200 still awaiting cancel confirmation, at most 300 are uncommitted under the quantity limit, assuming distinct quantities. Avoid allocating the uncertain 200 twice.

**Interview follow-up**  What would you investigate after a parent overfill?

Compare distinct external executions, amendment lineage, outstanding children and the reservation history around cancellation and reslicing.

### Quick revision

Explain the protocol and the business invariant independently, then show how identifiers connect them.

### Solved practice

**The broker reports 1,200 filled while the parent shows 900. What is your first safe action?**

Hint — Protect remaining exposure before reslicing.

**Solution**  Pause new child allocation, verify every live child and obtain scoped broker execution history. Resolve the 300 difference against the ledger, corrections and drop copy. Do not manufacture a fill from the net difference.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

---

<a id="ch-40-08"></a>

## 40.08–11  Round 3 · Linux and databases

Use commands only in an approved training or support context. Tell the interviewer what each result would change before asking to run it.

### Linux shows low CPU but the service is slow. How would you investigate?

**Syllabus**  40.08  Linux interviews

Compare request rate, completion rate and oldest age with healthy intervals. Inspect thread states and wait channels, storage latency, memory pressure, pool wait and downstream calls. A low host average can also hide one saturated thread or a throttled cgroup. Match the process identity to the correct workload before interpreting counters.

~~~bash
ps -L -p 4201 -o pid,tid,stat,pcpu,wchan,comm
iostat -xz 1 3
~~~

Repeated blocked workers and rising device latency suggest a storage hypothesis. Verify the affected write path and competing load. A wait channel alone cannot prove causality.

**Interview follow-up**  Would you restart immediately?

Preserve evidence, assess in-flight transactions and dependencies, and obtain authority with a safe recovery plan. A restart may worsen an external bottleneck.

### A SQL report doubles every fill. What is wrong?

**Syllabus**  40.09  SQL interviews

State the row grain. A join from one order to multiple fills and several allocations can multiply rows. Check counts and gross amounts at each stage, then aggregate each child relation to the desired grain or join through the true fill-allocation mapping. Preserve unmatched orders with a left join where required.

**Interview follow-up**  Why is SELECT DISTINCT unsafe as a universal fix?

Two legitimate trades can have equal projected values. Removing duplicate-looking output can hide an incorrect join or discard real events.

### MySQL selects a full scan despite an index. Is that a defect?

**Syllabus**  40.10  MySQL interviews

Read EXPLAIN for candidate indexes, selected access path, estimated rows, filters and sorting. Compare parameter selectivity, leading index columns, types, collations, expressions and statistics. A low-selectivity result can make a scan appropriate. Validate using representative data and a safe measured run. EXPLAIN ANALYZE actually executes supported statements, so use a controlled environment.

**Interview follow-up**  What if a single-row update is still slow?

Check lock waits, transaction lifetime, foreign-key checks, log flush and connection acquisition before adding another index.

### MongoDB reads work but writes fail after a network change. Explain.

**Syllabus**  40.11  MongoDB interviews

A replica set needs a writable primary and suitable write concern satisfaction. Reads may succeed on eligible secondaries depending on preference and concern. Check the driver’s discovered topology, primary availability, reachability to advertised member addresses, election state and majority. Establish the result of any timed-out write before retrying.

**Interview follow-up**  Would lowering write concern be a safe default?

No. It changes the durability contract and cannot create a writable primary. Restore the intended topology and required guarantees.

### Quick revision

Separate resource contention, query semantics, execution plans and replication authority.

### Solved practice

**An order has two fills, three allocation records and four notes. How many rows in a naive join on order ID?**

Hint — Each independent one-to-many relation multiplies the result.

**Solution**  2 × 3 × 4 = 24. Each fill repeats twelve times. Aggregate at the right grain and verify counts against the source.

### Further reading

- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [MySQL 8.0 / JOIN](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

---

<a id="ch-40-12"></a>

## 40.12–15  Round 4 · Coding, networking and APIs

A strong answer includes the input contract, failure behavior and the reason an apparently obvious retry might be wrong.

### How would you process a 50 GB execution log in Python?

**Syllabus**  40.12  Python interviews

Iterate records from a file handle, validate format and typed fields, normalize dates and update bounded aggregates. Stream invalid records to controlled storage with a count and reason. Keep a checkpoint tied to file identity and publication state. Scanning is linear in bytes but a map of all execution IDs can still exceed memory.

For exact global duplicate detection use a persistent uniqueness store or external partitioning and sorting. Handle rotation, truncated final records, skew and replay after the last successful checkpoint.

**Interview follow-up**  Would a generator alone solve the memory problem?

It limits eager input materialization. Retained dictionaries, exceptionally long records and output buffers still require explicit bounds.

### How do you make a Bash report trustworthy?

**Syllabus**  40.13  Bash interviews

Quote expansions, validate inputs, check tool outcomes, separate data from diagnostics and publish completed output only after verifying success. A command returning no matches can differ from a real read failure. In Bash inspect pipeline status promptly or use an appropriate pipefail policy. A strict-mode flag alone does not define business correctness.

~~~bash
if grep -F 'ERROR' training.log; then
  printf '%s\n' 'Matches found' >&2
else
  rc=$?
  if [ "$rc" -eq 1 ]; then
    printf '%s\n' 'No matches' >&2
  else
    printf '%s\n' 'Input or search failure' >&2
    exit "$rc"
  fi
fi
~~~

**Interview follow-up**  Can “No matches” prove service health?

Only after checking expected input, date, rotation, format and traffic. A silent source is another failure mode.

### What changes between a connection refusal, a timeout and a reset?

**Syllabus**  40.14  Networking interviews

A refusal is an active rejection such as a closed listener. A timeout means an expected response was absent by a deadline, with routing, filtering or overload among possible explanations. A reset actively terminates a connection and can come from an endpoint or intermediary. Identify the phase and compare both endpoints and a healthy path.

**Interview follow-up**  A TCP acknowledgement exists. Has the order been booked?

It establishes transport progress, not application acceptance or durable booking. Check business records.

### How should an order API handle uncertain retries?

**Syllabus**  40.15  API interviews

Accept a scoped stable intent key and compare normalized payloads. Commit the recorded result and state change atomically within the service. Return the existing result for identical retries and an explicit conflict for changed content. Use a durable outbox and downstream deduplication where external effects remain outside the transaction.

**Interview follow-up**  What if a caller receives 504?

Resolve the original operation through a status lookup. The upstream may have committed after the gateway stopped waiting.

### Quick revision

Bound memory, interpret command outcomes and distinguish transport completion from business completion.

### Solved practice

**Design two tests for an API retry policy.**

Hint — One test should interrupt the response. Another should change the payload.

**Solution**  Force failure after commit and verify one effect with the original result on retry. Reuse the key with altered quantity and verify a visible conflict with no new dispatch.

### Further reading

- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [GNU — Bash manual](https://www.gnu.org/software/bash/manual/bash.pdf)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)

---

<a id="ch-40-16"></a>

## 40.16–20  Round 5 · Operating and designing a trading service

Respond as the person accountable for the next safe decision. The interviewer can switch from engineering to client impact at any time.

### What would you do in the first five minutes of an order-routing issue?

**Syllabus**  40.16  Production support interviews

Identify affected actions, route, scope, first observed time, urgent deadlines and cancellation access. Preserve representative references and last confirmed external outcomes. Prevent unverified repeats. Compare a healthy path and recent changes. Assign technical and desk owners and agree a timed update.

**Interview follow-up**  The client demands an immediate restart. How do you respond?

Explain that restarting before checking ownership could duplicate activity. Give the safe interim channel and a concrete checkpoint for the restart decision.

### When do you declare an incident recovered?

**Syllabus**  40.17  Incident management interviews

Distinguish technical recovery from business recovery. Confirm sustained completions, normal queue age, stable sessions, state reconciliation and user acceptance. Record residual exceptions and their owners under the applicable closure policy. Keep root-cause work and prevention separately tracked.

**Interview follow-up**  What if a workaround is carrying the service?

State its capacity, exposure, owner, expiry and failure plan. Describe service as mitigated or restored under that constraint according to policy.

### Design a reliable execution ingestion path.

**Syllabus**  40.18  System design interviews

Validate counterparty and schema, map stable execution identity and append a durable receipt. Apply the business effect and publication intent atomically, then advance progress. Partition by the ordering invariant, recover gaps and represent corrections explicitly. Serve positions through a versioned projection and reconcile with external history.

**Execution path**  Session journal → Validation and identity → Transactional ledger and outbox → Replay-safe consumers → Position and audit checks

**Interview follow-up**  What if the publisher dies after sending?

Publish again from durable state and have the consumer recognize a previously applied identity. An external endpoint without this guarantee needs a status or reconciliation procedure.

### A queue is growing. Would you add consumers?

**Syllabus**  40.19  Troubleshooting interviews

Measure arrival, completion, oldest age, partition distribution, dependency wait and utilization. More consumers help when parallel work exists and the downstream system has capacity. They cannot split a strictly serialized hot key or repair an unavailable database. Protect critical work, bound admission and track net drain.

**Interview follow-up**  How long to clear 30,000 items when service is 2,300/s and arrival 2,000/s?

At a stable 300/s surplus it takes about 100 seconds. Include recovery and variability in a real estimate.

### How do you onboard a client whose acceptance window is shrinking?

**Syllabus**  40.20  Client implementation interviews

Identify mandatory workflows, external dependencies and latest rollback time. Prepare an explicitly approved independent subset if it can be isolated. Preserve risk, permission, recovery and negative tests. State what will remain unavailable and who accepts the reduced scope. Document first-day ownership and next certification.

**Interview follow-up**  What if one broker cannot confirm cancel behavior?

Keep that route disabled. Another route can open only after independent readiness and approval. Do not use a real client order as a test.

### Quick revision

Make each operational answer end with an owner, a decision condition and independent validation.

### Solved practice

**Give a 30-second incident update with 15 affected orders, 12 confirmed and 3 unknown.**

Hint — Separate progress from resolution.

**Solution**  “At 13:40 UTC, we have confirmed 12 of 15 affected instructions. Three still await broker status. New activity on the route is held. Please use the approved desk cancellation channel and avoid repeats. The next update is at 13:45 UTC.”

**A backlog of 60,000 must clear within two minutes while 900 messages/s continue arriving. State the minimum service rate.**

Hint — Add incoming rate to required net drain.

**Solution**  The required net drain is 500/s. Minimum sustained completion is 1,400/s with no safety margin. Specify effective downstream capacity, event mix and what to do if arrivals exceed the estimate.

### Five-stage interview · A senior panel challenges the recovery plan

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. The order queue grows by 500 messages per second. What would you say in the first minute?

I would establish the affected routes, oldest message age and whether cancellations or fills share the queue. I would protect cancellation and risk processing, identify uncertain orders and agree a decision owner. Depth alone cannot tell us which clients are blocked.

#### 2. Arrivals are 2,500/s and completion is 2,000/s. What happens after four minutes?

The excess is 500/s, so backlog grows by 120,000 from an empty queue. Under a steady first-in-first-out fluid model, 120,000 waiting messages represent about 60 seconds of work at current service capacity. Actual oldest age also depends on arrival history.

#### 3. Capacity rises to 3,000/s. How long to drain?

Net drain is 500/s if arrivals remain 2,500/s. The existing 120,000 take another 240 seconds. Dividing by 3,000 would assume arrivals stopped. Check durable commits and downstream rate limits before promising the four-minute estimate.

#### 4. An interviewer suggests doubling consumers immediately. What do you challenge?

Check partition count, hot keys, database contention and downstream limits. Extra consumers can trigger rebalances and replay while adding no capacity to a serial bottleneck. Test one bounded change and watch duplicate effects, completion rate and age.

#### 5. How should the panel score the answer?

Award credit for exposure and cancellation safety, explicit units and arithmetic, an implementable control, a recovery check and a stated trade-off. If one element is weak, rehearse it with arrivals changed to 3,100/s. At 3,000/s capacity the backlog grows by 100/s and never drains.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-40-21"></a>

## 40.21–24  Round 6 · Résumé, behavioral, managerial and HR panels

Use an actual verified experience for a past-tense question. If the example is fictional, say you are walking through a simulation.

### Which résumé claim would you be most comfortable defending for ten minutes?

**Syllabus**  40.21  Resume-based interviews

Choose a claim you can reconstruct from first principles. Give the setting, inputs, precise role, technical decision, alternative, evidence and observed outcome. Be prepared to draw the interface and name the failure path. If someone else built the system, explain how your configuration, analysis or testing affected the result.

**Interview follow-up**  What is the source of that improvement percentage?

Give numerator, denominator, comparable period and source. If you cannot verify it, withdraw the number and explain the confirmed outcome.

### Tell me about a time a colleague challenged your diagnosis.

**Syllabus**  40.22  Behavioral interviews

Use a real disagreement, identify the observation each person had and explain the experiment that separated the explanations. A strong response includes what you learned or changed. In a rehearsal, a healthy TCP connection and failed Logon can both be true. The shared test is paired session evidence.

**Interview follow-up**  Who was right?

Name the supported conclusion, acknowledge what the other person observed correctly and state how the result changed the response.

### How would you lead a shift when two specialists disagree on rollback?

**Syllabus**  40.23  Managerial interviews

Confirm the business deadline, compatibility, unresolved external effects and remaining safe window. Ask each specialist for a bounded proposal, evidence, downside and stop condition. Assign one decision owner under policy and prevent conflicting parallel interventions. Record the decision and obtain independent validation.

**Interview follow-up**  What if the decision proves wrong?

Activate the agreed stop condition, contain, communicate the corrected facts and review why the available evidence or procedure led to that decision.

### Why this role, what are your expectations and when can you start?

**Syllabus**  40.24  HR interviews

Connect one verified strength and one desired responsibility to the job description. Ask for role level, scope, shift pattern and complete compensation structure. State the notice requirement you can substantiate and distinguish earliest possible from confirmed availability. Avoid promising an unapproved release.

**Interview follow-up**  What is one useful closing question?

“Which production decisions can this role make independently, and what evidence do you expect before escalating?” This reveals practical authority and support culture.

### Quick revision

Keep role boundaries, verified facts and commitments consistent across panels.

### Solved practice

**The interviewer challenges a project you completed only as a lab. Give a direct reply.**

Hint — Label the environment before discussing technical merit.

**Solution**  “That was an isolated simulation. I tested a crash after commit and verified replay did not double the effect. I have not operated that design in production. I can explain what additional concurrency and recovery tests I would require.”

### Further reading

- [National Careers Service — Writing a CV](https://nationalcareers.service.gov.uk/careers-advice/cv-sections)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)

---

<a id="ch-40-25"></a>

## 40.25–28  Live exercises · SQL, Python, logs and FIX

Download mock_round.py and run it without arguments to print the problems. Work independently. Run python3 mock_round.py --check only after committing to an answer. The file uses an in-memory database and fictional messages.

### Write SQL for every order, including unfilled orders, with quantity, remaining size and weighted price.

> Return all orders, including those without fills. Orders Q1, Q2 and Q3 request 100, 50 and 60. Q1 fills 30 at 1,000 cents and 20 at 1,100. Q3 fills 60 at 900. Tables are orders(oid, requested) and fills(eid, oid, qty, price_cents).

**Syllabus**  40.25  Live SQL exercises

Start at order grain and left join valid executions. Sum quantity times integer cents, divide by filled quantity and protect against a zero denominator. Return a missing price for no executions. This fixture has unique incremental fills and no cancels or corrections. In a real OMS requested minus filled may include cancelled quantity, so it is not necessarily working quantity.

~~~sql
SELECT o.oid, COALESCE(SUM(f.qty),0) AS filled,
       o.requested - COALESCE(SUM(f.qty),0) AS remaining,
       1.0*SUM(f.qty*f.price_cents)/NULLIF(SUM(f.qty),0) AS avg_cents
FROM orders o LEFT JOIN fills f ON o.oid=f.oid
GROUP BY o.oid, o.requested
ORDER BY o.oid;
~~~

Q1 has 30 at 1,000 cents and 20 at 1,100. Weighted price is 52,000 ÷ 50 = 1,040 cents. Q2 has no fills, so price is NULL and 50 remain. Q3 has 60 at 900 and zero remain.

**Interview follow-up**  Where should a filter for eligible fills go?

Use an appropriate filtered child relation or join condition. An unconditional child predicate in WHERE can remove the unfilled orders.

### Classify reports as new, repeated or conflicting in one Python pass.

> The input tuples are (S1,E1,30), (S1,E1,30), (S2,E1,20), (S1,E1,31). Identity is scoped to session and execution ID. Preserve the first quantity and flag later differences.

**Syllabus**  40.26  Live Python exercises

Key the map by the session and execution ID under this fixture’s contract. Store the first quantity. A matching repeat is harmless for classification and changed content is a conflict. Preserve the original on conflict. Expected O(n) time and O(u) map space plus returned classifications. A persistent inbox is needed across restarts.

**Practice file**  mock_round.py

~~~python
"""Four offline exercises. Run with no arguments for prompts, --check for solutions."""
import sqlite3
import sys
from contextlib import closing

SEED = """
CREATE TABLE orders(oid TEXT PRIMARY KEY, requested INTEGER);
CREATE TABLE fills(eid TEXT PRIMARY KEY, oid TEXT, qty INTEGER, price_cents INTEGER);
INSERT INTO orders VALUES ('Q1',100),('Q2',50),('Q3',60);
INSERT INTO fills VALUES ('E1','Q1',30,1000),('E2','Q1',20,1100),('E3','Q3',60,900);
"""
STREAM = [("S1","E1",30),("S1","E1",30),("S2","E1",20),("S1","E1",31)]
LOG = """13:30:00.000 ingress Q1 accepted
13:30:00.008 gateway Q1 sent
13:30:00.035 gateway Q1 received
13:30:00.040 db Q1 committed
13:30:01.040 view Q1 visible"""
FIX = """13:31:00.000 OUT 35=D|11=C1|38=100|
13:31:00.040 IN 35=8|34=81|11=C1|17=X1|150=F|32=30|14=30|151=70|
13:31:00.080 IN 35=8|34=81|43=Y|11=C1|17=X1|150=F|32=30|14=30|151=70|
13:31:00.120 IN 35=8|34=83|11=C1|17=X3|150=F|32=20|14=70|151=30|"""

SQL = """
SELECT o.oid, COALESCE(SUM(f.qty),0) AS filled,
       o.requested-COALESCE(SUM(f.qty),0) AS remaining,
       1.0*SUM(f.qty*f.price_cents)/NULLIF(SUM(f.qty),0) AS avg_cents
FROM orders o LEFT JOIN fills f ON f.oid=o.oid
GROUP BY o.oid, o.requested ORDER BY o.oid
"""

def classify(stream):
    seen, out = {}, []
    for session, ident, qty in stream:
        key = (session, ident)
        if key not in seen:
            seen[key] = qty
            out.append("new")
        else:
            out.append("repeat" if seen[key] == qty else "conflict")
    return out

if __name__ == "__main__":
    print("1. Return every order, fills, remaining quantity and weighted cents.", SEED)
    print("2. Classify each event by session and execution ID.", STREAM)
    print("3. Find the longest adjacent interval in this single-clock trace.\n"+LOG)
    print("4. Diagnose replay and gap. Selected FIX fields only.\n"+FIX)
    if "--check" in sys.argv:
        with closing(sqlite3.connect(":memory:")) as db:
            db.executescript(SEED)
            answer = db.execute(SQL).fetchall()
            assert answer == [("Q1",50,50,1040.0),("Q2",0,50,None),("Q3",60,0,900.0)]
        assert classify(STREAM) == ["new","repeat","new","conflict"]
        print("SQL", answer)
        print("Python", classify(STREAM))
        times = [round(float(r.split()[0].split(":")[-1])*1000) for r in LOG.splitlines()]
        intervals = [b-a for a,b in zip(times,times[1:])]
        assert intervals == [8,27,5,1000]
        print("Adjacent milliseconds", intervals)
        messages = [dict(x.split("=",1) for x in r.split()[-1].strip("|").split("|"))
                    for r in FIX.splitlines()[1:]]
        assert [m["34"] for m in messages] == ["81","81","83"]
        assert messages[1]["43"]=="Y" and messages[0]["17"]==messages[1]["17"]
        print("Repeated X1, missing inbound 82. Reconcile before posting a difference.")
~~~

**Interview follow-up**  Why is the third item new even though E1 has appeared?

It belongs to S2, a distinct identity scope in the exercise. Confirm the real counterparty’s uniqueness contract before selecting a key.

### Locate the longest delay in the supplied log and state what remains unknown.

> On a single clock Q1 is accepted at 0 ms, sent at 8 ms, acknowledged at 35 ms, committed at 40 ms and visible at 1,040 ms. What can you infer and which check would narrow the cause?

**Syllabus**  40.27  Live log investigation

The normalized events progress at 0, 8, 35, 40 and 1,040 ms. Adjacent intervals are 8, 27, 5 and 1,000 ms. The visible delay is between database commit and user view. This localizes the boundary but cannot distinguish queueing, consumer work, cache delay or client rendering.

**Interview follow-up**  Which evidence do you collect next?

Compare publish timestamp, consumer checkpoint, projection version and client receipt for Q1 with a healthy order. Check clock consistency before interpreting a cross-host delta.

### The FIX excerpt repeats 81 and jumps to 83. What do you post?

> Order C1 has quantity 100. First report 34=81, 17=X1, 32=30, 14=30. The same report repeats with 43=Y. The next report is 34=83, 17=X3, 32=20, 14=70, 151=30. Assume the same session epoch.

**Syllabus**  40.28  Live FIX message analysis

The second 81 is flagged as a possible duplicate with the same execution identity and quantity. If X1 was durably applied, recognize the repeat without another 30. Inbound 82 is missing. The final report shows 20 last and 70 cumulative. The two visible distinct quantities total 50. Another 20 is unexplained, but arithmetic alone cannot identify the missing event.

Follow the negotiated session recovery process and reconcile the external history before certifying the ledger. The fixture uses selected fields and assumes a continuous application sequence for the example. Real gaps can contain administrative traffic or corrections.

**Interview follow-up**  Can you book a synthetic 20-share fill immediately?

No. Obtain the actual execution identity, price, side and event lineage. The difference is an investigation lead.

### Quick revision

Write the assumptions beside the solution. Distinguish a proven result, the first divergence and what evidence is still missing.

### Solved practice

**Change Q2 to a partially filled order of 10 at 950 cents. Predict the query row.**

Hint — The order requested 50.

**Solution**  Q2 now shows 10 filled, 40 remaining and a 950-cent weighted price. Update the expected result in a practice copy and retain a separate unfilled order test.

**In the trace, move visibility to 13:30:00.050. Which interval now dominates?**

Hint — Recompute all adjacent differences.

**Solution**  The intervals become 8, 27, 5 and 10 ms. The largest observed segment is send to receive at 27 ms. It includes both transport and peer processing.

### Further reading

- [MySQL 8.0 / Aggregate functions](https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html)
- [Python — Collections](https://docs.python.org/3/library/collections.html)
- [FIX Trading Community — FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-40-29"></a>

## 40.29–31  Whiteboard and role-specific interview preparation

Build one answer that can change when the interviewer changes scale, product, operational responsibility or the business deadline.

### Whiteboard a real-time position service with a recoverable read model.

**Syllabus**  40.29  Whiteboard architecture interviews

Clarify whether positions include only trades or also reservations, the grouping key, freshness target, event rate, error budget and recovery horizon. Seed a reconciled opening snapshot. Normalize signed units, deduplicate by agreed source identity and apply corrections as linked changes. Persist event and posting, then update a projection with its watermark. Provide a query with an as-of time and a reconciliation path.

**Design**  Execution sources → Validated event journal → Atomic posting → Partitioned balances → Versioned query → Independent reconciliation

At 2,000 events/s and 500 bytes per event, raw ingress is 1 MB/s or 3.6 GB per hour before replication, indexes and compression. Identify skew by account. Exercise a crash after commit, reordering and a missing snapshot. Show where the user sees stale state.

**Interview follow-up**  What if one account dominates throughput?

Measure its serialized work, isolate that partition and consider independently aggregatable subkeys only if cross-key invariants survive. Avoid weakening a credit constraint for speed.

### How would you prepare for a particular company without guessing its interview bank?

**Syllabus**  40.30  Company-specific interviews

Read the actual posting, engineering or product documentation, published interview guidance and the recruiter’s instructions. Record what is explicitly stated and which questions you inferred. For a named practice example, Amazon publishes interview preparation material. Use the relevant role’s current instructions to select evidence and rehearse a decision under challenge. Do not claim that an invented question was asked there.

For a fictional institutional platform vendor, emphasize implementation and FIX recovery. For a fictional digital-asset venue, emphasize continuous operations, account permissions, funding and deposit state. In both cases prepare one example that transfers from your verified background and one explicit knowledge gap.

**Interview follow-up**  What if you know only equities and the company trades other assets?

Start with transferable controls such as order identity and reconciliation. Then explain a product-specific difference, for example futures multipliers or network settlement finality, and label the source of your knowledge.

### How would you turn a job description into a mock panel?

**Syllabus**  40.31  Job-description-specific interviews

Underline action verbs and required outcomes. Convert “support low-latency production workflows” into a latency localization case and an escalation question. Convert “client integration” into a mapping, acceptance and cutover exercise. Map each to a verified story, a technical drill and one challenge. Allocate more rehearsal time to required skills with weak evidence.

**Interview follow-up**  What if the job description lists ten unfamiliar tools?

Group them by purpose, distinguish mandatory operating experience from familiarity, identify transferable concepts and state the gaps accurately.

### Quick revision

Ask for constraints, draw the state boundary and adapt the next question to evidence from the actual role.

### Solved practice

**Prepare a three-question panel for a broker connectivity role.**

Hint — Include one technical, one client and one recovery decision.

**Solution**  Ask how to diagnose TCP-up but Logon-down, how to agree replay and acceptance criteria, and how to resume a session when the original writer may still be active. Score evidence, authority and validation for each.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [National Careers Service — Interview preparation](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/interview-advice)
- [Amazon Jobs — Behavioral interview preparation](https://www.amazon.jobs/content/en/how-we-hire/interviewing-at-amazon)

---

<a id="ch-40-32"></a>

## 40.32–35  Rapid revision, weak areas and a full interview

Use retrieval before rereading. A complete syllabus is a resource for practice. Your readiness depends on what you can explain and demonstrate unaided.

### Can you answer these six rapid-fire distinctions in 90 seconds?

**Syllabus**  40.32  Rapid-fire revision

| Prompt | Speak this distinction | Challenge |
|---|---|---|
| Receipt versus fill | A receipt confirms a defined stage. A fill changes economic exposure. | Which message proves it? |
| LastQty versus CumQty | Increment of a report versus aggregate filled so far under its profile. | What happens on replay? |
| Pending cancel versus cancelled | Potentially live versus confirmed terminal remainder. | Could a late fill still appear? |
| RTO versus RPO | Time to recover versus recoverable point in data history. | Which clock includes reconciliation? |
| Authentication versus authorization | Who the caller is versus what the caller may do. | Why could a valid caller receive 403? |
| Average versus p99 | Mean across the population versus a high quantile. | Are timeouts included? |

Choose one pair at random, state the distinction, give a counterexample and name the evidence you would check. Restart the clock with a different pair if your answer becomes a list of definitions.

**Interview follow-up**  What earns full credit?

A correct distinction plus a relevant operational consequence and a precise response to the challenge.

### The interviewer says your diagnosis is wrong. How do you respond?

**Syllabus**  40.33  Difficult cross-questioning

Restate the observation without defending an unsupported conclusion. Offer a competing explanation, the least disruptive distinguishing test and the threshold for changing your recommendation. For example, a missing local acknowledgement might be lost in transit, rejected on parsing or committed but hidden in the projection. An external acceptance plus a durable local event moves the investigation downstream.

**Interview follow-up**  What if you genuinely do not know?

State the boundary of your knowledge, immediate safety measure, authoritative source or specialist and the exact fact you would establish next.

### How do you turn a weak score into a better interview?

**Syllabus**  40.34  Weak-area interviews

Use Review to open weak questions. Classify the error as concept, arithmetic, investigation sequence, communication or overclaim. Rework one example from scratch. Change a condition such as a missing reply, stale replica or opposite position sign. Answer without notes before revealing the model. Record the corrected reasoning in My notes and repeat later using the due list.

**Interview follow-up**  Why avoid memorizing the model answer?

A memorized answer can fail when one premise changes. Retest with a counterexample and explain why your decision changes.

### How do you run a full-length panel?

**Syllabus**  40.35  Full-length simulated interviews

Choose Practice → Start full interview for twelve questions, one at a time. Use a separate clock and allow 60 minutes. Give each first answer before revealing its worked response, then take the follow-up and rate yourself. This is a self-assessment. It does not automatically judge spoken or typed answers.

| Rounds | Time | Evidence expected |
|---|---|---|
| 1–2 | 6 minutes | Introduction and honest project scope |
| 3–5 | 12 minutes | Market mechanics, order state and FIX |
| 6–8 | 18 minutes | SQL, coding and incident localization |
| 9–10 | 14 minutes | Design and business recovery |
| 11–12 | 10 minutes | Client communication and professional judgment |

Give one point each for accurate core facts, explicit assumptions, a worked example, a meaningful risk or trade-off and a verifiable next step. Record unsafe recommendations separately even when the score is high. Repeat failed questions after revisiting the relevant lesson.

**Interview follow-up**  What should happen after the recap?

Write the strongest point, biggest risk and a corrected short answer for each weak area. Rerun with new inputs. A self-score is a rehearsal record, not certification.

### Quick revision

Use the full panel to expose weak reasoning, then rehearse a changed version of each missed question.

### Solved practice

**You score 48 out of 60 but proposed resending an order with unknown status. Are you ready on that topic?**

Hint — Averages can hide a critical error.

**Solution**  The aggregate is 80%, but the unsafe resubmission requires targeted practice. Rehearse status lookup, independent confirmation, stable identity and escalation until you can handle a changed timeout case safely.

### Further reading

- [US Department of Education — Organizing instruction and study](https://ies.ed.gov/ncee/wwc/PracticeGuide/1)
- [National Careers Service — STAR method](https://nationalcareers.service.gov.uk/careers-advice/interview-advice/the-star-method)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="full-interview"></a>

## Full interview • Twelve rounds

Allow 60 minutes. Give each answer before referring to the worked section. Score each round out of five using the criteria in 40.35. This interview is for personal practice.

### Round 1  /  Professional introduction

Introduce yourself in one minute. Which part of your experience best fits this role?

**Challenge**  What if they ask for the toughest part?

[Compare with the worked section](#ch-37-lab)

### Round 2  /  Defending a résumé claim

Which résumé claim would you be most comfortable defending for ten minutes?

**Challenge**  What is the source of that improvement percentage?

[Compare with the worked section](#ch-40-21)

### Round 3  /  Equity order matching

A buy limit of 10.05 faces 100 at 10.00 and 200 at 10.05. What happens to 250 shares?

**Challenge**  What if the order were immediate-or-cancel for 400?

[Compare with the worked section](#ch-40-01)

### Round 4  /  Order ownership

How would you divide a parent order between OMS, EMS and FIX gateway?

**Challenge**  What would you investigate after a parent overfill?

[Compare with the worked section](#ch-40-05)

### Round 5  /  FIX replay and missing events

The FIX excerpt repeats 81 and jumps to 83. What do you post?

Order C1 has quantity 100. First report 34=81, 17=X1, 32=30, 14=30. The same report repeats with 43=Y. The next report is 34=83, 17=X3, 32=20, 14=70, 151=30. Assume the same session epoch.

**Challenge**  Can you book a synthetic 20-share fill immediately?

[Compare with the worked section](#ch-40-25)

### Round 6  /  SQL aggregation

Write SQL for every order, including unfilled orders, with quantity, remaining size and weighted price.

Return all orders, including those without fills. Orders Q1, Q2 and Q3 request 100, 50 and 60. Q1 fills 30 at 1,000 cents and 20 at 1,100. Q3 fills 60 at 900. Tables are orders(oid, requested) and fills(eid, oid, qty, price_cents).

**Challenge**  Where should a filter for eligible fills go?

[Compare with the worked section](#ch-40-25)

### Round 7  /  Python execution processing

Classify reports as new, repeated or conflicting in one Python pass.

The input tuples are (S1,E1,30), (S1,E1,30), (S2,E1,20), (S1,E1,31). Identity is scoped to session and execution ID. Preserve the first quantity and flag later differences.

**Challenge**  Why is the third item new even though E1 has appeared?

[Compare with the worked section](#ch-40-25)

### Round 8  /  Latency investigation

Locate the longest delay in the supplied log and state what remains unknown.

On a single clock Q1 is accepted at 0 ms, sent at 8 ms, acknowledged at 35 ms, committed at 40 ms and visible at 1,040 ms. What can you infer and which check would narrow the cause?

**Challenge**  Which evidence do you collect next?

[Compare with the worked section](#ch-40-25)

### Round 9  /  Position service design

Whiteboard a real-time position service with a recoverable read model.

**Challenge**  What if one account dominates throughput?

[Compare with the worked section](#ch-40-29)

### Round 10  /  Trading day recovery

A site fails at 13:30 UTC with 20 orders in doubt and a 15-minute recovery target. How would you run the recovery drill?

**Challenge**  At 13:44 UTC, two orders remain unresolved. Is it safe to reopen?

[Compare with the worked section](#ch-32-38)

### Round 11  /  Client communication

A client is angry after connectivity returns but an order is still missing. What would you tell them?

**Challenge**  The client insists on a guaranteed recovery time. What then?

[Compare with the worked section](#ch-38-11)

### Round 12  /  Professional judgment

What if a client asks you to bypass an access check?

**Challenge**  Would you let a deadline pass rather than use someone else’s account?

[Compare with the worked section](#ch-38-28)
