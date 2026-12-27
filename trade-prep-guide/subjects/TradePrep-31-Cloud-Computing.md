# TradePrep  /  Cloud Computing

Subject 31  •  8 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [31.01–05  Choosing what to run and what to delegate](#ch-31-01)

- [31.06–10  Regions, zones and virtual machines](#ch-31-06)

- [31.11–16  Objects, blocks and managed databases](#ch-31-11)

- [31.17–23  Walking a packet through a VPC](#ch-31-17)

- [31.24–29  Scaling traffic, delegating access and finding evidence](#ch-31-24)

- [31.30–33  Queues, functions and managed Kubernetes](#ch-31-30)

- [31.34–38  Designing recoverable capacity and its cost](#ch-31-34)

- [31.39–41  Cloud connectivity and the trading path](#ch-31-39)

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
