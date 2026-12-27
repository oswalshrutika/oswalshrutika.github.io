# TradePrep  /  Application Architecture and System Design

Subject 26  •  10 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [26.01–06  Choosing service boundaries](#ch-26-01)

- [26.07–11  Request paths, queues and subscriptions](#ch-26-07)

- [26.12–16  Kafka partitions, consumer groups and recovery](#ch-26-12)

- [26.17–22  RabbitMQ and the limits of delivery guarantees](#ch-26-17)

- [26.23–28  Idempotency, ordering and controlled retries](#ch-26-23)

- [26.29–33  Isolating dependency failure and caching safely](#ch-26-29)

- [26.34–41  Scaling state, consistency and exclusive ownership](#ch-26-34)

- [26.42–47  Event history, projections and the transactional outbox](#ch-26-42)

- [26.48–55  Latency, capacity and disaster recovery](#ch-26-48)

- [26.lab  Ten trading system design interviews](#ch-26-lab)

---

<a id="ch-26-01"></a>

## 26.01–06  Choosing service boundaries

A desk needs an order ticket, risk validation and an audit trail. Design around ownership and failure boundaries before deciding how many processes to deploy.

### How do client-server and three-tier designs relate?

**Syllabus**  26.01  Client-server architecture · 26.02  Three-tier architecture

A client requests work and a server exposes a contract. In a three-tier application the presentation layer collects intent, the application layer enforces entitlement, validation and workflow, and the data layer preserves state. Logical layers need not occupy separate machines. Keep authoritative checks server-side because clients can be stale or disconnected.

**Order submission**  Desktop or web client → Authenticated API → Risk and order workflow → Durable ledger → Acknowledgement

**Interview follow-up**  Why avoid desktop clients writing directly to the database?

It spreads credentials, duplicates business rules and couples releases to schema changes. A service can enforce invariants and consistent evidence.

### When would you keep a monolith or split services?

**Syllabus**  26.03  Monolithic applications · 26.04  Service-oriented architecture · 26.05  Microservices

A modular monolith deploys together and can enforce a transaction across internal modules cheaply. Its costs include shared fault scope and coordinated scaling. Service-oriented architecture exposes reusable business capabilities through contracts, sometimes with centralized integration and governance. Microservices emphasize independently deployable, narrowly owned capabilities with explicit data ownership.

Extract a separately scaling reporting workload before splitting an atomic risk reservation across unreliable network calls. Separate deployments add identity, schema compatibility, monitoring and partial failure costs. Shared database writes across nominal services can preserve most of the coupling.

**Monolithic applications**  An in-process order and risk module can share a transaction and one deployment. Separating them permits independent scaling but introduces timeout, retry and version-compatibility concerns. First make the boundary explicit in code. Split deployment only where measured load, ownership or isolation benefits justify remote failure handling.

**Interview follow-up**  What evidence supports extraction?

Independent scaling pressure, clear data ownership, separate release cadence and a failure boundary whose isolation justifies operational cost.

### When should a change become an event?

**Syllabus**  26.06  Event-driven architecture

Publish a durable fact such as OrderAccepted when several independent consumers need it. Carry event identity, entity version and schema version. Consumers can update positions, notifications and audit projections independently. Delayed delivery, replay and ordering become explicit obligations. Keep mandatory pre-trade checks on the decision path.

**Interview follow-up**  What is the difference between a command and an event?

A command asks an owner to perform an action that can be rejected. An event records a fact that has already occurred.

### Quick revision

Choose boundaries by invariants, ownership, change rate and failure cost.

### Solved practice

**The reporting service is slow and order admission must stay available. What can move off the path?**

Hint — Identify the minimum atomic decision.

**Solution**  Keep authorization, risk reservation and durable acceptance together. Feed a reporting projection asynchronously with replay and freshness checks. Expose report lag to users.

### Further reading

- [Microsoft — Architecture styles](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

---

<a id="ch-26-07"></a>

## 26.07–11  Request paths, queues and subscriptions

Decide what the caller is entitled to know when it receives a response. Acceptance, completion and delivery are different states.

### When should a caller wait?

**Syllabus**  26.07  Synchronous communication · 26.08  Asynchronous communication · 26.09  Request-response models

Synchronous calls keep the caller waiting for an outcome. They simplify immediate decisions but connect latency and availability across dependencies. Request-response describes the interaction and can also be asynchronous when a later reply carries a correlation ID.

For long work, persist the intent, return a tracking ID and expose a query or callback. Define deadlines, status transitions and retry identity. A transport timeout leaves the result unknown. Query status before resubmitting a command with side effects.

**A queue changes the meaning of success**  An HTTP request can return after its command is durable while execution remains pending. Give the caller a status reference and expose queued, rejected and completed states. Bound queue length and oldest age. At 200 additional messages per second a spare capacity of 12,000 items lasts just one minute.

**Interview follow-up**  Why might asynchronous processing increase end-to-end latency?

Serialization, queue delay, polling and batch boundaries add time even while the immediate request returns faster.

### Which consumers should share a queue?

**Syllabus**  26.10  Publish-subscribe models · 26.11  Message queues

Competing workers consume tasks from a queue so one worker handles each delivery attempt. Publish-subscribe distributes events to independent subscriptions. A durable subscription may itself feed competing workers. Use separate subscriptions when both positions and reconciliation must see every execution.

| Need | Model | Failure control |
|---|---|---|
| Generate one statement per account | Work queue | Lease, idempotent output and retry limit |
| Deliver fills to multiple functions | Publish-subscribe | Independent offsets or queues and replay |
| Authorize immediate exposure | Bounded request-response | Deadline and defined failure policy |

**Interview follow-up**  Does a queue solve overload?

It can absorb a burst. Sustained excess arrivals increase age and disk use. Bound admission and measure drain time.

### Quick revision

Specify reply semantics, delivery ownership and what should happen when a consumer is slow.

### Solved practice

**Two downstream services share one competing queue and each sees half the fills. Repair the topology.**

Hint — Each needs a complete stream.

**Solution**  Give each service its own durable subscription and scale workers within it. Reconstruct the historical gap from the authoritative journal with deduplication.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [RabbitMQ — Publisher confirms and consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

---

<a id="ch-26-12"></a>

## 26.12–16  Kafka partitions, consumer groups and recovery

Kafka stores events in partitioned logs. Reading a record does not immediately remove it, so several applications can replay the same stream independently.

### How does a producer choose an ordering boundary?

**Syllabus**  26.12  Kafka fundamentals · 26.13  Topics and partitions · 26.14  Producers and consumers

A topic contains partitions, each an ordered append log with offsets. Producers can use a key such as order ID so related events normally land together under a stable partitioner and partition count. Brokers replicate partitions. Producer acknowledgements, in-sync replica policy and error handling determine durability.

Within a partition, append order may differ from business causality when multiple writers race. Include entity versions and detect gaps. Changing partition count can move a key. Plan a migration barrier if per-key order matters.

**Interview follow-up**  Why avoid keying all events by market?

A dominant market can overload one partition. Choose the narrowest key that preserves the required invariant and measure skew.

### What happens when a consumer dies?

**Syllabus**  26.15  Consumer groups · 26.16  Offsets

In a conventional consumer group each assigned partition is handled by one member at a time. A membership change can cause reassignment. The current read position can be ahead of the committed recovery position. If offsets 40–42 are durably processed, commit 43 as the next record to read.

A crash after a database commit and before committing the offset replays work. Committing first can lose effects. Deduplicate durable writes and commit only through the highest contiguous completed offset. Monitor lag, oldest unprocessed age and rebalance time.

**Interview follow-up**  With six partitions and eight group members, what is the useful parallelism?

At most six active partition assignments in that group under ordinary exclusive assignment. More members cannot split a single hot partition.

### Quick revision

Scope ordering and recovery to partitions and commit the next safe offset.

### Solved practice

**Offsets 50 and 52 finished but 51 is pending. What may be committed?**

Hint — Advance only through a complete prefix.

**Solution**  Commit 51 if all prior offsets are finished. A restart may replay 52, so make its effect idempotent. Committing 53 risks skipping 51.

**Partition offsets 9 and 11 completed. Offset 10 failed. Which next offset can safely be committed if all earlier work is done?**

Hint — Only commit a contiguous prefix.

**Solution**  Commit 10 as the next record to consume. Recovery can replay 11, so its destination must tolerate duplicate delivery. Committing 12 would skip the failed 10.

### Five-stage interview · A consumer rebalance after a database write

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. A consumer commits a fill to SQL and exits before saving its Kafka offset. What is replayed?

The next owner resumes from the committed group position and may receive that record again. A Kafka offset identifies a partition position. It does not by itself establish whether the database side effect committed.

#### 2. The group commits offset 42 after processing offset 41. What happens to a failed 40?

A commit of 42 declares prior work complete for that partition. If 40 is still unresolved, ordinary restart skips it. Track a contiguous completion watermark when work runs concurrently and commit only through the last fully handled prefix.

#### 3. How do you design the database write?

In one transaction insert a uniquely scoped receipt, post the ledger movement and advance the projection version. An exact repeat becomes a no-op. A different payload for the same key is quarantined. Commit the next offset only after durable success.

#### 4. A revoked worker completes late. Can it still write?

Losing partition ownership does not automatically revoke an open database connection. Drain or cancel in-flight work on revocation and enforce a current ownership epoch at the sink where ordering matters. Reconcile stale attempts and replay from the stable prefix.

#### 5. Which partition key fits the application?

An order-chain key preserves per-order ordering but spreads one account across partitions. Account keys simplify account-state sequencing but can create hot partitions. Choose the invariant that needs serialization, then explicitly coordinate cross-key risk and rebalancing.

### Further reading

- [Apache Kafka — Introduction](https://kafka.apache.org/intro)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)

---

<a id="ch-26-17"></a>

## 26.17–22  RabbitMQ and the limits of delivery guarantees

Every guarantee needs an endpoint. Broker acceptance, consumer receipt, durable processing and an external trade are distinct effects.

### How do confirmations differ from acknowledgements?

**Syllabus**  26.17  RabbitMQ fundamentals · 26.18  Message acknowledgements

In RabbitMQ a producer publishes to an exchange. Bindings and routing keys direct messages to queues. A publisher confirm tracks broker handling under the configured queue and durability policy. Check unroutable messages separately, for example through mandatory publishing and returned-message handling.

A consumer acknowledgement tells the broker a delivery can be removed. With manual acknowledgements, commit the durable result first. Limit unacknowledged work through prefetch. A channel loss can cause unacknowledged deliveries to be redelivered. Rejecting repeatedly with requeue can create a hot loop.

**Interview follow-up**  Can the producer infer a completed trade from a confirm?

No. A confirm does not report the consumer’s business decision. Require a correlated result from the business owner.

### Which delivery guarantee fits an execution ledger?

**Syllabus**  26.19  Delivery guarantees · 26.20  At-most-once processing · 26.21  At-least-once processing · 26.22  Exactly-once processing limitations

| Contract | Failure window | Typical application |
|---|---|---|
| At most once | Remove or acknowledge before work, so a crash can lose it | Replaceable snapshots with a fresh full update |
| At least once | Complete then acknowledge, so a crash can repeat it | Durable fills with deduplicated posting |
| Exactly once within a defined transaction | Input progress and output commit together within supported scope | Transactional Kafka read-process-write with suitable isolation |

An external database or broker action outside the transaction does not inherit exactly-once semantics. Require a stable key, durable uniqueness, result lookup and reconciliation. Preserving every change generally matters more than avoiding duplicate delivery at transport level.

**Interview follow-up**  Why can a retry deliver twice even with publisher confirms?

The broker may have accepted the first publication while its confirm was lost. A retry creates another delivery unless the relevant scope deduplicates it.

### Quick revision

Identify which component acknowledges which effect and test failures on both sides of that boundary.

### Solved practice

**The ledger commits, then the worker dies before ack. Walk through recovery.**

Hint — Assume manual consumer acknowledgements.

**Solution**  The broker may redeliver. The new worker recognizes the committed event ID and matching payload, skips a second posting, returns the existing outcome and acknowledges.

### Further reading

- [RabbitMQ — Publisher confirms and consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)

---

<a id="ch-26-23"></a>

## 26.23–28  Idempotency, ordering and controlled retries

An event handler must tolerate duplicates, missing predecessors, slow consumers and messages that cannot be processed by any retry.

### How do you prevent a second economic effect?

**Syllabus**  26.23  Idempotency · 26.24  Duplicate detection · 26.25  Message ordering

Define a stable scoped identity and a deterministic representation of business fields. In one transaction record the identity, result and ledger update under a uniqueness constraint. A repeated identical request returns the recorded result. A different payload with the same key requires conflict handling. A preliminary lookup alone races under concurrency.

Partition by business key, record the last applied version and hold gaps for recovery. A late correction is a new event referencing a previous effect. Never deduplicate simply because price and quantity match. Size the retention horizon for the longest possible replay.

**Interview follow-up**  How do you handle version 9 arriving before version 8?

Buffer or park version 9 within a bound, request missing history and resume after verifying the sequence. Snapshot replacement is safe only under an explicit contract.

### How do you stop a slow dependency from growing an unbounded queue?

**Syllabus**  26.26  Backpressure · 26.27  Dead-letter queues · 26.28  Retry policies

Use bounded queues, admission limits, producer flow control and separate capacity for urgent cancels. Retry transient failures only when the operation is safe, with an overall deadline, capped exponential backoff and jitter. Assign a single layer the retry budget. Permanent schema failures need diagnosis.

After bounded attempts isolate a poison event in a dead-letter queue with reason, schema version and original identity. Alert an owner, assess blocked successors and replay after correction through the same idempotency path. Skipping an ordered event can corrupt later state.

**Interview follow-up**  Why add jitter?

Synchronized clients otherwise wake together and recreate overload. Randomized delays spread retries across the recovery interval.

### Quick revision

Deduplicate effects atomically, preserve causality and budget retries against useful time.

### Solved practice

**Three layers make up to three attempts each. What is the worst downstream amplification?**

Hint — Attempts include the initial request.

**Solution**  Up to 3 × 3 × 3 = 27 calls for one logical operation. Give one layer authority to retry and propagate a deadline.

### Further reading

- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)

---

<a id="ch-26-29"></a>

## 26.29–33  Isolating dependency failure and caching safely

Protect the trading path from a slow optional dependency while preserving authoritative controls.

### How do circuit breakers and bulkheads work together?

**Syllabus**  26.29  Circuit breakers · 26.30  Bulkheads

A circuit breaker tracks eligible failures in a window. Closed permits calls. Open fails fast during a cooldown. Half-open admits bounded probes and closes after demonstrated recovery. Exclude valid business rejects from dependency fault counts and limit concurrent recovery probes.

A bulkhead isolates resources, for example a separate executor and connection pool for noncritical reports. A failing report service then cannot consume all cancel workers. Separate pools can waste idle capacity and still share a vulnerable database. Measure both isolation and end-to-end load.

**Interview follow-up**  What should happen when the risk breaker opens?

Follow the approved safe-failure policy. Hold new risk if current authorization cannot be established. Keep permitted risk-reducing operations separately available.

### When is Redis an appropriate cache?

**Syllabus**  26.31  Caching · 26.32  Redis fundamentals · 26.33  Cache invalidation

For cache-aside reads, look up a tenant- and version-scoped key, fetch authority on miss and populate with an expiry. Redis can store strings, hashes and other structures in memory. Set a memory policy, measure evictions and hit rate and plan for cache loss. Use request coalescing and varied expiries to prevent a stampede.

A write can commit while an earlier reader repopulates stale data after invalidation. Use versioned keys or compare-and-set rules and a bounded staleness contract. Expiry limits residence time but cannot establish current truth. Do not use an evictable cache as the only deduplication ledger.

**Caching**  A hundred simultaneous misses on one expensive key can overload a recovering database. Coalesce concurrent refreshes, bound refresh time and stagger expiry. Serve older content only under an explicit staleness budget. A cached product description and an authorization decision should have different fallback policies.

**Interview follow-up**  Why can a high hit rate be dangerous?

It can describe repeated reads of stale entitlements or prices. Monitor age and compare sampled values to authority.

### Quick revision

Bound dependency time, isolate resource use and make cache freshness an explicit business decision.

### Solved practice

**The entitlement store fails and a cached grant is two hours old. Would you route?**

Hint — Check freshness and failure policy.

**Solution**  Do not assume a stale grant is valid. Apply the approved authorization policy, hold affected new activity and use the separately authorized recovery path.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Redis — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

---

<a id="ch-26-34"></a>

## 26.34–41  Scaling state, consistency and exclusive ownership

Adding instances helps only if work can be distributed without violating the state each request depends on.

### What belongs behind a load balancer?

**Syllabus**  26.34  Load balancing · 26.35  Horizontal scaling · 26.36  Vertical scaling · 26.37  Stateless and stateful services

A load balancer chooses healthy targets using a policy such as round robin, least outstanding work or key-based routing. Readiness gates new work. Draining preserves existing connections during replacement. Long-lived FIX sessions can stay concentrated on old instances.

Vertical scaling increases resources of one host, preserving local state but facing hardware ceilings. Horizontal scaling distributes requests across replicas, adding coordination cost. Stateless services externalize durable state. Stateful session owners require stable identity and recovery. Sticky routing alone does not protect state when a node dies.

**Interview follow-up**  Why might doubling API replicas reduce throughput?

All replicas may compete for one database, multiply connection pools or overwhelm a partner quota.

### How do partitioning and replication solve different problems?

**Syllabus**  26.38  Data partitioning · 26.39  Replication · 26.40  Consistency

Partitioning divides a dataset, often by account or instrument. It spreads storage and computation but creates hot keys and cross-partition transactions. Replication holds multiple copies for availability and read scale. Synchronous coordination increases write latency. Asynchronous replicas can lag and may lose recent acknowledged data on failover depending on policy.

Choose consistency per invariant. A delayed reporting projection may be acceptable with an as-of marker. A credit reservation may need an atomic conditional update at the owner. Reading an old replica and then writing a new order is unsafe under concurrent admission.

**Interview follow-up**  When is read-your-writes important?

Immediately after submission a user should see the accepted version. Route to authority or wait for the projection to reach that version within a bound.

### Why does a distributed lease need fencing?

**Syllabus**  26.41  Distributed locking

A paused owner can resume after expiry when a new owner has already acquired the lease. Issue monotonically increasing fencing tokens and make the protected resource reject earlier tokens. If the external broker cannot enforce tokens, establish exclusivity at an enforcing gateway or session boundary and verify handover.

**Interview follow-up**  Why is a longer expiry insufficient?

It increases takeover time and still cannot rule out a longer pause or a partition.

### Quick revision

Scale independent work, define the authority for each invariant and prevent stale writers at the point of effect.

### Solved practice

**Owner A has token 41 and owner B acquires 42. A resumes and submits a delayed write. What happens?**

Hint — Enforcement must occur at the protected resource.

**Solution**  Once the resource has advanced to 42, it rejects 41. Ensure activation registers the new token before B accepts work. A client-side ownership check alone can race.

### Further reading

- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

---

<a id="ch-26-42"></a>

## 26.42–47  Event history, projections and the transactional outbox

A database commit followed by a broker publish has a failure window. First decide what constitutes the durable record, then design the handoff.

### How do event sourcing and CQRS differ?

**Syllabus**  26.42  Event sourcing · 26.43  CQRS

Event sourcing stores immutable domain events as the source of truth. Rebuild state by applying them in version order, optionally starting from a verified snapshot. Reject conflicting expected versions. Record a correction as a compensating event to preserve history. Replays must not send real orders or notifications.

Command Query Responsibility Segregation separates write decisions from read models. It can use an ordinary current-state database. Event sourcing can also exist without separate query infrastructure. Projections improve read scalability at the cost of eventual consistency, checkpointing and rebuild procedures.

**Interview follow-up**  How can a client avoid seeing stale state after an accepted command?

Return the committed entity version. Let reads expose projection version and use bounded waiting or authoritative fallback.

### How do you close the database-to-message gap?

**Syllabus**  26.44  Database transactions · 26.45  Transactional outbox

Commit a state change and an outbox row in the same local transaction. A relay publishes pending rows, waits for confirmation and records progress. A crash after publication but before marking sent produces a duplicate. The consumer must atomically record receipt with its own effect.

**Practice file**  outbox.py

~~~python
"""SQLite transaction and replay exercise. In-memory only."""
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders(id TEXT PRIMARY KEY, qty INTEGER NOT NULL);
CREATE TABLE outbox(id TEXT PRIMARY KEY, qty INTEGER, sent INTEGER DEFAULT 0);
CREATE TABLE inbox(id TEXT PRIMARY KEY, qty INTEGER);
CREATE TABLE position(qty INTEGER);
INSERT INTO position VALUES (0);
""")

def accept(key, qty, fail=False):
    with db:
        db.execute("INSERT INTO orders VALUES (?,?)", (key, qty))
        if fail:
            raise RuntimeError("simulated failure before outbox insert")
        db.execute("INSERT INTO outbox(id,qty) VALUES (?,?)", (key, qty))

def consume(key, qty):
    with db:
        prior = db.execute("SELECT qty FROM inbox WHERE id=?", (key,)).fetchone()
        if prior is not None:
            if prior[0] != qty:
                raise ValueError("conflicting event")
            return "replay"
        db.execute("INSERT INTO inbox VALUES (?,?)", (key, qty))
        db.execute("UPDATE position SET qty=qty+?", (qty,))
        return "applied"

try:
    accept("X", 10, fail=True)
except RuntimeError:
    assert db.execute("SELECT COUNT(*) FROM orders").fetchone()[0] == 0
accept("Y", 40)
event = db.execute("SELECT id,qty FROM outbox WHERE sent=0").fetchone()
# In this toy model the single order is immediately filled in full.
print(consume(*event))  # Relay stops before marking the source row sent.
print(consume(*event))  # Relay reads the same row after recovery.
with db:
    db.execute("UPDATE outbox SET sent=1 WHERE id=?", (event[0],))
try:
    consume("Y", 80)
except ValueError:
    print("conflict quarantined")
else:
    raise AssertionError("conflict was accepted")
balance = db.execute("SELECT qty FROM position").fetchone()[0]
assert balance == 40
print("position", balance)
~~~

The exercise rolls back an interrupted write, processes one synthetic full fill twice and rejects changed content. One connection models serialized handlers. Production workers need safe claiming, transactional uniqueness under concurrency, ordered retries, monitoring and cleanup. A genuine order is not a fill until execution is confirmed.

**Interview follow-up**  Why not mark sent before publishing?

A crash between those operations hides an unpublished event permanently unless an independent reconciliation detects it.

### What if the remote outcome or schema is unknown?

**Syllabus**  26.46  Distributed failure handling · 26.47  Schema evolution

Use bounded status lookup and reconciliation for uncertain outcomes. A saga coordinates local steps and explicit compensations, such as releasing a reservation after confirmed rejection. Some effects, including executed trades, require a separate authorized business process instead of technical reversal.

Evolve schemas by adding optional fields with clear defaults, testing old and new readers and retaining versioned transformations for history. Changes of unit or meaning need explicit versioning. Preserve unsupported events for repair and controlled replay.

**Interview follow-up**  Can an additive field break consumers?

Yes. Strict decoders, size limits and changed business assumptions can still fail. Test actual deployed reader versions.

### Quick revision

Make state and publication intent atomic, keep consumers replay-safe and rehearse schema transitions.

### Solved practice

**The relay publishes Y, crashes and retries. What output proves the intended effect?**

Hint — Run the fixture and inspect the final position.

**Solution**  The first event is applied, the second is a replay and different content is quarantined. Position stays at 40. The initial failed transaction created no durable order.

### Further reading

- [Microsoft — Event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [Microsoft — Command and query responsibility segregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-26-48"></a>

## 26.48–55  Latency, capacity and disaster recovery

Design from the target workload and failure conditions. State assumptions so an interviewer can change one and test your reasoning.

### How would you size the hot path?

**Syllabus**  26.48  Latency budgets · 26.49  Throughput estimation · 26.50  Capacity planning

For a 100 ms deadline, allocate 10 ms to ingress, 20 to risk, 15 to commit, 35 to partner communication and 20 to queueing and contingency. Time parallel dependencies by the critical path. Adding component p99 values does not establish the end-to-end p99. Validate with complete traces under representative bursts.

At a stable 4,000 requests/s and mean residence of 50 ms, Little’s law gives 200 requests in flight on average. If a worker sustains 750/s at the latency objective, six are needed at peak plus a seventh to tolerate one loss under ideal distribution. Test skew, retries, reconnects, storage and quotas.

**Interview follow-up**  Why can sizing from daily totals fail?

A concentrated opening minute can exceed the average by orders of magnitude. Measure burst duration, drain time and the actual bottleneck.

### How do you design for partial failure?

**Syllabus**  26.51  Observability · 26.52  Fault tolerance · 26.53  Graceful degradation

Instrument outcomes and lag by dependency, bounded cohort and version. Track saturation and remaining redundancy. Use isolated pools, deadlines, idempotent retries and redundant fault domains. Drop optional enrichment first, show stale analytics with an explicit timestamp when permitted and stop unsafe admission if mandatory controls fail.

**Observability and graceful degradation**  Under overload preserve risk checks, order state and cancellations. Defer a historical chart or lower a noncritical refresh rate. Measure rejected intake, delayed reports, oldest outstanding command and time to recover after load falls. Display the degradation so users know which views may be stale.

**Interview follow-up**  How do you test graceful degradation?

Remove the optional service under load. Verify bounded latency, correct mandatory checks, clear user messaging and recovery without a retry storm.

### What changes when the whole region is lost?

**Syllabus**  26.54  Disaster recovery · 26.55  Performance trade-offs

Set RTO and RPO by workflow. Maintain recovery infrastructure, keys, data and dependency access. Fence the original site, verify replication position, recover and reconcile missing orders, establish a single session owner and validate business flow before cutover. Test failback against writes created during recovery.

Synchronous cross-region durability can narrow data loss at a latency cost. Active-active designs require explicit conflict ownership. A warm standby may be simpler when a venue permits only one session owner.

**Interview follow-up**  Why can a replicated database still require backups?

Replication can copy a bad update or deletion. Restore a known-good point and replay verified events in isolation.

### Quick revision

Budget the critical path, size for a failure and measure recovery through reconciled business service.

### Solved practice

**An outage creates 120,000 queued events. Restored throughput is 7,000/s and new demand 5,000/s. Does a 45-second recovery target hold?**

Hint — Use surplus processing capacity.

**Solution**  Only 2,000/s are available to drain. Catch-up needs 60 seconds before validation, so the target is missed. Test greater capacity or an approved admission plan.

### Further reading

- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

---

<a id="ch-26-lab"></a>

## 26.lab  Ten trading system design interviews

For each design, sketch the write path, identify the source of truth, choose the unit of ordering, then inject one failure. The examples assume institutional trading and fictional service targets.

### How would you design an OMS?

**Syllabus**  Design an OMS.

Authenticate the desk and reserve risk against an account limit. Persist a versioned parent order and routing intent atomically. Give each authorized child a stable ID. Aggregate executions, replacements and cancellations under explicit state transitions. Expose a read projection with an as-of version. Separate client acceptance from venue acceptance.

**OMS**  Client intent → Entitlement and risk → Order journal and outbox → Execution service → State projection

The parent record can use a key such as (institution, account, client request ID). Accept only if its expected version matches. Keep a risk reservation ID on the order. If the process dies after reservation but before acceptance, a recovery worker resolves the incomplete intent against both stores. Expiring the reservation while a child might still be live would free credit incorrectly.

**Interview follow-up**  What happens when two desks consume the last credit simultaneously?

Serialize or conditionally reserve at the shared limit owner. Do not use two independent stale balance reads. Release only on a confirmed lifecycle transition.

### How would you design an EMS?

**Syllabus**  Design an EMS.

Accept the parent mandate, permitted venues, limits and participation constraints. Maintain child schedules against market data and actual fills. Bound aggregate working plus executed quantity across all routes. Persist schedule decisions and child IDs before external submission. Measure slippage against the selected benchmark and monitor stale data.

**Child lifecycle**  Parent mandate → Schedule a slice → Reserve child quantity → Route and monitor → Apply fill or terminal cancel → Recompute balance

For a volume participation limit, compute permitted cumulative quantity using the agreed market volume definition. At 10% of 50,000 eligible market shares, the target is 5,000. With 4,200 filled and 600 working, additional headroom is 200 shares before lot rounding and other controls. Pause if volume timestamps become unreliable. Track schedule drift separately from price slippage.

**Interview follow-up**  A child cancel is pending. May you reallocate its full size?

It may still fill. Reserve outstanding capacity until cancellation or another confirmed state removes the exposure. Handle late executions.

### How would you design a FIX gateway?

**Syllabus**  Design a FIX gateway.

Separate transport and session handling from order translation. Validate identity, dictionary and agreed business fields. Persist per-direction sequence state and recoverable outbound messages. Use bounded queues, one fenced session owner, controlled resend handling and a durable delivery boundary into the OMS.

If sequence 121 arrives while 118 is expected, retain enough context to recover 118–120. Follow the session agreement for requesting and processing missing records, including gap fills for eligible administrative traffic. Keep higher messages from producing premature business effects. Track last persisted inbound state separately from last delivered business event. Verify both checkpoints after recovery.

**Interview follow-up**  What if the gateway crashes after a socket write?

Recover the journal, validate session state and obtain business status. Reconcile replays with stable IDs. A socket write alone leaves the business result unknown.

### How would you design an order matching engine?

**Syllabus**  Design an order matching engine.

For a price-time venue, partition by instrument and sequence commands through one deterministic owner per book. Keep ordered price levels with FIFO queues and an ID index for cancels. Match against the best eligible resting price, record partial fills and publish ordered executions and book changes. Persist enough sequenced input and decisions for deterministic recovery.

For a book with offers of 100 at 20.00, 80 at 20.00 and 90 at 20.01 in that arrival order, a marketable buy limit of 150 at 20.00 consumes the first 100 and 50 of the second. The remaining 30 retain priority at 20.00. A replay must produce the same two execution identities and quantities. Benchmark peak commands per instrument, since one hot book can limit a whole partition.

**Interview follow-up**  A cancel and a crossing order arrive together. Who wins?

The venue’s authoritative sequencing rule orders them. Replay that order and verify identical fills and remaining queue priority. Wall-clock ties cannot replace the rule.

### How would you design market data distribution?

**Syllabus**  Design a market data distribution system.

Normalize feeds while preserving source sequence, timestamps and venue semantics. Build snapshots plus incremental streams per channel. Detect gaps, buffer bounded later updates, obtain missing data or a consistent snapshot and resume after its sequence. Scale delivery with fan-out and per-client backpressure.

At 200,000 updates/s and 100 bytes per payload, raw ingress is 20 MB/s before headers. Direct unicast to 50 full-feed consumers is about 1 GB/s before overhead. Compare filtered fan-out, multicast where available and independent recovery channels. Cap client-specific buffers so one slow subscriber cannot force publisher-wide queueing.

**Interview follow-up**  May a slow consumer skip updates?

A latest-value display may coalesce complete quotes. A depth book built from deltas needs all required updates or a fresh snapshot. Advertise stale status while recovering.

### How would you design trade reconciliation?

**Syllabus**  Design a trade reconciliation platform.

Ingest immutable internal and external files with manifests and business dates. Normalize identifiers, units, currency and corrections. Match exact scoped IDs first, then explicitly approved composite keys. Separate missing, duplicate and economic mismatches. Route ambiguous candidates to a human queue with evidence and versioned decisions.

| Internal event | External event | Classification and owner |
|---|---|---|
| E1 buy 100 at 25.00 | E1 buy 100 at 25.00 | Exact economic match after unit checks |
| E2 sell 80 at 25.10 | E2 sell 60 at 25.10 | Quantity break of 20, investigate correction history |
| E3 buy 50 | No row at cutoff | Internal only, check file completeness and late arrival |
| No matching event | E4 buy 50 | External only, verify identity before linking to E3 |

**Interview follow-up**  Why avoid matching solely on amount and time?

Different legitimate fills can share both. Require unique evidence and compare quantities, side, price and fees. Reconcile signed and gross controls after matching.

### How would you design a notification service?

**Syllabus**  Design a notification system.

Consume durable events, apply authorized recipient preferences and create one delivery record per event, destination and channel. Separate time-critical operational alerts from bulk reports. Use bounded retries, provider idempotency where available and a dead-letter queue. Track provider acceptance separately from recipient acknowledgement.

At 1,200 urgent messages per minute and provider capacity of 15/s, demand exceeds capacity by 5/s. A ten-minute burst leaves 3,000 undelivered even without retries. Use a second approved provider or reduce nonessential demand. Track oldest age by urgency and escalate critical nonreceipt through another authorized channel.

**Interview follow-up**  What if the provider times out?

Look up the delivery key and provider status before retrying. When outcome cannot be resolved, record uncertainty and apply the defined duplicate-versus-loss policy.

### How would you design real-time positions?

**Syllabus**  Design a real-time position service.

Seed a verified opening position and apply signed, normalized execution deltas in a durable ledger. Key by account, instrument and relevant book. Deduplicate fills, reverse referenced effects for busts and apply corrected versions. Materialize snapshots with source watermarks and compare them periodically against an independent rebuild.

**Position rebuild**  Verified opening snapshot → Contiguous ledger events → Apply signed deltas → Publish version and watermark → Compare independent control

For simultaneous readers, publish the balance with the last applied source version in one atomic write. On recovery, start after the checkpoint and validate gap-free history. If a corrected execution changes instrument or account, reverse the original key before posting the new key and make the transfer auditable.

**Interview follow-up**  A portfolio query spans partitions with different lag. What do you return?

Use a consistent cutoff or show the individual as-of points. Never silently represent mixed freshness as an atomic risk snapshot.

### How would you design incident monitoring?

**Syllabus**  Design an incident monitoring platform.

Collect client outcomes, queue age, member health and deployment events. Evaluate time-windowed objectives and invariant checks, route by ownership, group fingerprints and retain escalation state. Provide a separate heartbeat and external path that can alert even when the primary telemetry stack fails.

A route alert fingerprint might combine service, route, region and symptom. Keep order IDs in protected evidence so one burst creates one coordinated response. Persist acknowledgment and escalation deadlines independently of the user interface. On recovery after an outage, re-evaluate whether each symptom still exists before flooding responders with expired alerts.

**Interview follow-up**  How would you test the monitoring system itself?

Send a tagged synthetic fault through collection, rule evaluation, delivery and acknowledgement. Measure each delay and test expiry of suppressions.

### How would you design a multi-asset institutional platform?

**Syllabus**  Design a multi-asset institutional trading platform.

Keep identity, entitlement, audit, portfolio and order lineage common. Use typed product models for equity lots, option contracts and multipliers, fixed-income accrued interest and FX currency legs. Version calendars, currencies, valuation inputs and risk conversions. Route through asset-specific adapters and reconcile downstream cash, positions and settlement independently.

**Institutional workflow**  Portfolio intent → Typed product and risk checks → OMS and EMS → Venue adapters → Executions and allocations → Positions and reconciliation

| Native trade | Illustrative conversion | Risk of conflation |
|---|---|---|
| 10 equity shares at $50 | $500 gross before charges | Shares differ from a contract count |
| 10 options at $2 premium per underlying unit, multiplier 100 | $2,000 premium | Premium differs from exposure to the underlying |
| $10,000 face value at clean price 98 per 100 | $9,800 before accrued interest | Clean amount differs from settlement cash |
| Buy EUR 1,000 at USD 1.08 per EUR | Receive EUR 1,000 and pay USD 1,080 | A single net number loses currency and settlement obligations |

**Interview follow-up**  Why is one quantity and one price insufficient?

A contract count, face value and currency amount have different economic dimensions. Retain native units and explicit conversion rules alongside normalized risk.

### Quick revision

Each design needs a clear invariant, authoritative state, ordering rule, bounded failure behaviour and a recovery test.

### Solved practice

**An OMS parent is 1,000 shares. Filled quantity is 300, live children are 250 and 200, and a third child of 100 awaits cancellation. What may the EMS route?**

Hint — Assume the pending cancel can still fill.

**Solution**  Committed exposure is 300 + 250 + 200 + 100 = 850. At most 150 more can be sent under this quantity constraint, subject to all other risk and venue controls.

**The matching service restores a snapshot through sequence 800. Events 802–804 are available. What is the reopening condition?**

Hint — Find the missing causal predecessor.

**Solution**  Recover 801 or a newer authoritative snapshot covering it. Replay the contiguous suffix, compare book and execution totals and verify exclusive ownership before resuming.

**An opening position is 500. Buy E1 for 80 arrives twice, sell E2 for 20 arrives once, then E1 is corrected to 60. Compute the result.**

Hint — Reverse only the original recognized effect.

**Solution**  Apply E1 once, then subtract 20 for E2, reverse 80 and apply 60. The final position is 540. Retain original and correction IDs for audit.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)
- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Microsoft — Command and query responsibility segregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)

### Mock interview • The opening release

The candidate posts the fill in one transaction, then marks its input as processed in another. A worker can exit between them. The team proposes committing the queue offset first.

#### Scenario • Where would you place the durable processing boundary?

Committing progress first could lose an execution if the worker dies before posting. Enforce a scoped event identity and commit the processed-event record, position delta and any required outbox intent together. Advance input progress only after that transaction commits. On redelivery verify payload equality and return the existing result. Quarantine conflicting versions. External effects still require idempotent consumers or explicit reconciliation.

**Follow-up**  Which failure test would establish the improvement?

Stop the worker after commit and before acknowledgement. Restart and replay the identical event. Check for one position change, a recorded replay, consistent progress and no second economic effect. Repeat with changed content to verify conflict handling.
