# TradePrep  /  Database Management Systems

Subject 15  •  8 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [15.01–06  Database models and entity relationships](#ch-15-01)

- [15.07–12  Keys, integrity and time-dependent identity](#ch-15-07)

- [15.13–19  Normalization by worked decomposition](#ch-15-13)

- [15.20–24  Transactional and analytical storage](#ch-15-20)

- [15.25–30  Concurrency, conflicts and recovery](#ch-15-25)

- [15.31–36  Replication, sharding and partition behavior](#ch-15-31)

- [15.37–42  Distributed commit, pools, caches and continuity](#ch-15-37)

- [15.43–45  Financial precision and ledger design](#ch-15-43)

---

<a id="ch-15-01"></a>

## 15.01–06  Database models and entity relationships

A blotter needs fast reads, but support also needs an auditable history. Start with the questions that must survive a crash, correction and replay.

### How do you choose a database model?

**Syllabus**  15.01  Database fundamentals · 15.02  Relational databases · 15.03  Nonrelational databases · 15.04  Database models

A database management system mediates persistent storage, access control, concurrent changes, queries and recovery. A relational model describes facts in relations with explicit domains, keys and constraints. SQL tables under ordinary queries can contain duplicate values, so declare required uniqueness. An order, its executions and settlement instructions often benefit from independent relations because they have different lifetimes.

A document model groups fields and bounded nested values around a read or write boundary. Key-value storage is efficient for direct lookups, a wide-column model can arrange events around partition access, and a graph model favors relationship traversal. Nonrelational does not imply no schema or no transactions. Validate identifiers and change rules in every model.

**Interview follow-up**  Why keep an event journal if the order row already has current status?

A projection answers what is visible now. An immutable history helps reproduce prior decisions, resolve competing reports and rebuild a damaged projection. Retain ordering and corrections.

### How would you draw the order domain?

**Syllabus**  15.05  Entities and relationships · 15.06  ER diagrams

An entity is something with persistent identity. A relationship describes participation and cardinality. Each order belongs to one account in this simplified design. It may have zero or many executions. A block execution split across funds needs a bridge entity carrying the allocated amount, account and revision.

~~~text
Client 1 ─── 1..* Account 1 ─── 0..* Order
Instrument 1 ─── 0..* Order 1 ─── 0..* Execution
Execution 1 ─── 0..* Allocation * ─── 1 Account
Allocation 1 ─── 0..* Settlement receipt
~~~

The minimums express business policy. Here a client needs an account before activation, while an accepted order can exist before a fill. An allocation may temporarily be missing while a block awaits instructions.

**Read ER diagrams from cardinality**  One parent can have zero or many children. A child references one parent and can have many executions. An account can receive portions of multiple executions, so introduce an allocation relation with execution ID, account ID, version and amount. A foreign key proves existence, while a separate control proves allocations sum to the trade.

**Interview follow-up**  Can a foreign key alone ensure a block is fully allocated?

No. It checks referenced existence. Compare the sum of effective allocations to the effective fill at the workflow transition into complete status.

### Quick revision

Choose identity, cardinality, lifecycle and atomic boundaries before picking a storage engine.

### Solved practice

**One execution is allocated 60 and 40 across two funds. The second fund receives two partial deliveries. Where should those deliveries live?**

Hint — Check which fact can repeat.

**Solution**  Create separate receipt rows under the second allocation. Sum receipts per allocation before joining to the execution so the 100-share fill is counted once.

### Further reading

- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)

---

<a id="ch-15-07"></a>

## 15.07–12  Keys, integrity and time-dependent identity

An execution ID repeats tomorrow. Distinguish accidental duplicates from legitimate reuse by writing down the identity guarantee.

### Which key should identify the trade?

**Syllabus**  15.07  Primary keys · 15.08  Foreign keys · 15.09  Candidate keys · 15.10  Composite keys

A superkey uniquely identifies rows. A candidate key is a minimal superkey. One candidate becomes the primary key and others remain alternate candidates. A composite key spans columns. If a broker guarantees IDs only within account and trade date, (broker, account, trade_date, exec_id) can be a candidate. Removing date makes legitimate reuse collide. Validate whether side, venue or session epoch actually belongs to that contract.

A compact surrogate trade_id is a practical primary key for child references. A distinct unique, non-null business constraint must still block the replay. Foreign keys from allocations to trade_id then connect to a stable parent. Delivery IDs remain independent.

**Interview follow-up**  Why can a wider key weaken deduplication?

Adding a changing receive timestamp lets the same event insert twice. Include only attributes defining the intended identity.

### What belongs in a constraint and what needs a transaction?

**Syllabus**  15.11  Constraints · 15.12  Referential integrity

NOT NULL makes required facts explicit. A CHECK can enforce positive quantity on ordinary fills, with corrections modeled as related events. A foreign key protects referential integrity. Choose restrictive parent deletion for audit history. Cascades are convenient for disposable children but can erase evidence. Index referencing keys for joins and enforcement.

An allocation sum spanning rows needs coordinated writes. Lock the relevant parent or use an atomic remaining-balance update, then commit the child and its effect together. When fills arrive before local order recovery, stage the evidence and link it after verification.

**Interview follow-up**  Why keep a payload comparison when a unique key exists?

A repeated ID with a different price could be a correction or counterparty defect. The constraint prevents double insertion but cannot decide which economics are correct.

### Quick revision

Use minimal scoped keys to protect business identity, surrogates for stable references and coordinated updates for cross-row invariants.

### Solved practice

**E7 belongs to broker B on Monday and Tuesday. Monday repeats with an altered price. How many effects are safe to infer?**

Hint — Compare date scope and payload separately.

**Solution**  Two dates permit two distinct identities. Quarantine the competing Monday versions pending authoritative correction evidence. Do not count the changed Monday delivery as a third fill.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)

---

<a id="ch-15-13"></a>

## 15.13–19  Normalization by worked decomposition

A flat export repeats desk names, broker details and order limits on every line. Use the business dependencies to decide which facts can safely be updated together.

### What is a functional dependency and why normalize?

**Syllabus**  15.13  Functional dependencies · 15.14  Normalization · 15.15  First normal form

X determines Y when any rows agreeing on X must agree on Y in every valid database state. A sample with one trade per account does not prove account determines trade. Repetition creates update anomalies, insertion constraints and loss of independent facts when the last child is removed.

For a current-state example let a line have key (order_id,line_no). order_id determines account_id and account_id determines desk_id. The pair determines allocated_qty. First normal form represents one value from its declared domain per attribute. Replace a comma-separated list of independently queried allocations with one row per line. Choose atomicity relative to the operations required.

**Interview follow-up**  When is a repeated desk identifier historically correct?

If it records assignment as of the trade. Define an effective-dated relation or immutable snapshot reference. Never silently reassign old trades after a later desk move.

### How do second and third normal forms change the design?

**Syllabus**  15.16  Second normal form · 15.17  Third normal form

Second normal form removes partial dependencies of non-prime attributes on any candidate key. Move account_id, which depends on order alone, out of the line relation. Keep Order(order_id,account_id) and Line(order_id,line_no,allocated_qty). Third normal form addresses dependencies such as order to account to desk. Store the current desk under Account(account_id,desk_id). Formally for each nontrivial dependency the determinant must be a superkey or the dependent attribute prime, meaning part of some candidate key.

Check that joining the decomposition reconstructs exactly the original facts without spurious combinations. For a binary decomposition a common attribute that determines one side is a sufficient lossless-join condition.

**Interview follow-up**  Does a single-column surrogate remove every partial dependency?

No. Alternate composite candidate keys still matter. Analyze meaning and all candidate keys before declaring a relation normalized.

### When does BCNF go further and when should you denormalize?

**Syllabus**  15.18  BCNF · 15.19  Denormalization

Boyce–Codd normal form requires every determinant of a nontrivial functional dependency to be a superkey. Suppose assignments use (desk,product) → specialist and specialist → product. Candidate keys are (desk,product) and (desk,specialist). Every attribute is prime, so the relation satisfies 3NF. Specialist alone does not determine desk, violating BCNF.

Separate SpecialistProduct and DeskSpecialist. Their join is lossless because specialist determines product. Preventing two specialists per desk-product now needs a cross-relation check. Dependency preservation can trade off against stronger normalization. A denormalized blotter should name its authoritative inputs, refresh lag, version and rebuild procedure.

**Denormalization**  Keeping client display name beside each historic trade may be an intentional as-of snapshot. Copying the current name into every open order creates update fan-out and disagreement when one write fails. Decide whether the field means then or now, define its owner and document how derived copies can be rebuilt.

**Interview follow-up**  How do you detect a drifting read model?

Compare counts, business keys, signed quantities and latest source offset at the same cutoff, then rebuild a sample from authoritative events.

### Quick revision

Infer dependencies from rules. Verify lossless reconstruction, enforceability and historical meaning after decomposition.

### Solved practice

**A table has fill_id, account_id, account_name and qty. Each fill belongs to one account. What update anomaly exists?**

Hint — Follow the transitive dependency.

**Solution**  Changing one current account name requires every associated fill to change. Move the name into an account relation unless the original text is an intentionally preserved execution-time fact.

### Further reading

- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-15-20"></a>

## 15.20–24  Transactional and analytical storage

One workload commits a single order at a time. Another examines a year of executions. Their preferred access patterns and failure boundaries differ.

### Why separate OLTP from OLAP?

**Syllabus**  15.20  OLTP · 15.21  OLAP · 15.22  Data warehouses

Online transaction processing favors short, selective operations, current state, concurrency and predictable commits. Online analytical processing favors scans, joins and aggregation across historical data. A warehouse can ingest transaction changes into an execution fact table with dimensions for time, instrument, broker and desk. Define one fact grain and handle corrections with a version or reversing effect.

Publish the warehouse’s last complete source position. A report at 16:00 might contain trades only through 15:57. Compare by watermark before raising a missing-trade incident. Use effective intervals when a dimension such as sector changes over time.

**Interview follow-up**  Why avoid running the annual report on the primary?

Large reads can evict hot pages, consume I/O and retain old versions. Even a read-only workload competes with order processing.

### How does physical layout affect work?

**Syllabus**  15.23  Indexing · 15.24  Storage structures

Row storage keeps attributes of a record together for point reads and updates. Columnar storage keeps like values together, allowing compression and selective scans. Ordered trees support point and range access. Log-structured designs accumulate writes in memory and sorted runs, then merge through compaction. This shifts work to later reads and background maintenance. Indexes speed selected searches at the cost of write amplification and memory.

**Indexing for different access paths**  A support query seeking one order can use an ordered index beginning with tenant and order ID. A report totaling almost all rows may be faster with a scan over a narrow analytical representation. Measure rows examined, storage and write amplification. Every extra index also consumes update and recovery work.

**Interview follow-up**  When is a full scan sensible?

When reading a large portion of a small table or a compressed analytical column. Thousands of random row lookups can exceed sequential scan cost.

### Quick revision

Match physical access and consistency to the workload. Label every analytical result with its grain and freshness.

### Solved practice

**An analyst sums a daily account balance snapshot across seven days. What is wrong?**

Hint — Distinguish stocks from flows.

**Solution**  Balances describe state at a point. For ending exposure select the last appropriate balance per account. For average exposure define a sampling or time-weighted average. Trade flow can be added across disjoint intervals.

### Further reading

- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)

---

<a id="ch-15-25"></a>

## 15.25–30  Concurrency, conflicts and recovery

Two transactions both see enough remaining capacity. Explain precisely what prevents a double release and how a crash changes the answer.

### When should you lock and when should you compare versions?

**Syllabus**  15.25  Transactions · 15.26  Concurrency control · 15.27  Optimistic and pessimistic locking

A transaction groups changes. Concurrency control admits safe overlap using locks, snapshots or validation. Pessimistic locking obtains an exclusive decision right before changing data, useful when conflicts are frequent and transactions short. Optimistic control reads a version and updates only if still current. A zero affected count demands investigation, not an automatic assumption of success.

~~~sql
-- Illustrative risk table with one row per account
UPDATE risk_budget
SET available=available-70, version=version+1
WHERE account_id=7 AND version=12 AND available>=70;
~~~

A competing version change, absent row or exhausted amount can all return zero. Reread and revalidate. Record the unique reservation request in the same transaction so retry after a lost confirmation cannot reserve twice.

**Interview follow-up**  Why can optimistic locking be expensive on a hot account?

Many workers compute using the same old version and all but one repeat. A single ordered owner can reduce wasted work.

### Which anomalies survive a consistent snapshot?

**Syllabus**  15.28  Isolation anomalies · 15.29  Deadlock handling · 15.30  Recovery mechanisms

Lost updates overwrite earlier work. Write skew occurs when transactions read one shared invariant but update separate rows. If two gateways each see the other on duty and both disable themselves, no gateway remains. Guard the shared decision explicitly. Deadlocks arise when waiters form cycles. Capture the resource order, roll back the victim and retry the complete bounded unit.

Recovery depends on durable logs, checkpoints and a distinction between committed and incomplete transactions. A committed intent may need redelivery after a crash. Preserve a stable outbox ID and let the receiver deduplicate, because a crash after delivery but before marking sent will cause replay.

**Interview follow-up**  How do you test recovery rather than only the happy path?

Interrupt before commit, immediately after commit and after delivery before acknowledgement. Verify one business effect, no lost intent and a terminal audit record.

### Quick revision

Choose the invariant and its serialization point. State exactly what survives a crash and what can be replayed.

### Solved practice

**Two workers read version 12 with 100 remaining. They request 70 and 50. The 70 update commits first. What should the other do?**

Hint — Check affected rows before proceeding.

**Solution**  The second update fails the version predicate. Reread 30 remaining and reject or replan under the original authorization. Never subtract 50 from the stale copy.

### Further reading

- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)

---

<a id="ch-15-31"></a>

## 15.31–36  Replication, sharding and partition behavior

A regional link fails while both desks can still reach their local database. Which operations may continue without double-spending a limit?

### Why replicate and partition for different reasons?

**Syllabus**  15.31  Replication · 15.32  Partitioning · 15.33  Sharding · 15.34  Distributed databases

Replication maintains copies of largely the same data for recovery or reads. Partitioning divides data, for example monthly ranges. Sharding distributes partitions across hosts. A distributed database must route requests, agree on ownership, handle membership changes and account for partially failed operations. Replication does not divide all writes and a shard is not automatically a backup.

Hashing account ID tends to spread independent accounts. Range sharding supports contiguous reads but a rising timestamp can concentrate new writes. One account producing half the traffic can stay hot even with uniform hashing. Consider separating expensive analytics while preserving one owner for the account limit.

**Interview follow-up**  Why can a query become slower as shards are added?

Without a targeting key it may scatter to every shard. Merge and coordination cost grow, and the slowest participant can determine response time.

### How do you explain CAP without the slogan?

**Syllabus**  15.35  CAP theorem · 15.36  Strong and eventual consistency

During a network partition, a system cannot guarantee both linearizable behavior for every operation and a successful response to every request at every nonfailed node. With one remaining reservation, disconnected writers cannot independently approve the same last unit and still present one correct real-time history. A minority may reject writes. That sacrifices availability for that operation under the theorem’s definition.

Eventual consistency describes convergence if changes cease and communication resumes under the model. It supplies no automatic maximum staleness. An activity view can tolerate visible lag, but a hard limit needs an authority, consensus or preallocated disjoint budgets. State what “strong” means, for instance linearizable reads and writes on a single key.

**Interview follow-up**  Could both regions still accept some reservations?

Yes if each was granted a non-overlapping budget beforehand. They cannot safely spend one another’s unused share during the partition without coordination.

### Quick revision

Separate data placement, replicas, consistency contract and partition policy per operation.

### Solved practice

**Regions A and B each hold 50 units of a 100-unit budget. During disconnection A receives 70 and B receives 20. Can A approve all 70?**

Hint — Check local authority.

**Solution**  Only 50 are preallocated to A. It must defer or reject the excess under this design, even with spare global capacity. B can approve its 20.

**Three partitions each issue 50 against a global limit of 120. Give an offline-safe allocation.**

Hint — Bound the sum of local budgets.

**Solution**  Three individual budgets of 40 allow at most 120. This loses flexibility when one shard is busy. Reallocate only after an old budget is fenced or returned, preventing overlap during a partition.

### Five-stage interview · The risk check reads an old replica

Try each question aloud before checking the reasoning. Related practice is in Project 02.

#### 1. A write committed on the primary and a replica says no order exists. Is the commit lost?

A replica can lag while the primary commit remains durable under its configured policy. Check the write receipt, primary history and replica replay position. Treat absence on an asynchronously updated copy as inconclusive for a risk decision.

#### 2. Why can two individually valid writes exceed the limit?

With a limit of 100 and existing usage of 60, two writers each see room for 30. Both approve and usage becomes 120. Even fresh reads race if the check and reservation are separate operations. Enforce the invariant at the write owner.

#### 3. What does an atomic reservation look like?

Use a conditional update on one account row that increments reserved by the requested amount only when used plus reserved plus request is within limit. Require one affected row. Store the idempotency key and order in the same transaction and retry the whole unit on a retryable conflict.

#### 4. How do you handle a timeout after a possible commit?

Query the authoritative owner for the original request key and compare its payload. Do not release or reissue a reservation from stale data. During failover fence the former writer, establish the recovered commit boundary and reconcile uncertain orders.

#### 5. Should orders be sharded by instrument or account?

Account placement simplifies a per-account limit. Instrument placement can favor book locality while distributing an account’s exposure. For cross-shard limits choose a central authority or conservative preallocated budgets. Specify behavior when a shard is unreachable and prove aggregate budgets never exceed the cap.

### Further reading

- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Sharded cluster components](https://www.mongodb.com/docs/manual/core/sharded-cluster-components/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)

---

<a id="ch-15-37"></a>

## 15.37–42  Distributed commit, pools, caches and continuity

A filled order changes two services and triggers a client notification. Avoid promising an atomic outcome across systems that do not participate in one protocol.

### What does two-phase commit actually guarantee?

**Syllabus**  15.37  Distributed transactions · 15.38  Two-phase commit

A coordinator asks every transactional participant to prepare. Each yes vote requires durable state sufficient to honor the later decision and may retain locks. If every participant agrees the coordinator records commit durably before announcing it. A no vote leads to abort. Participants apply the decision and can acknowledge repeated delivery safely.

A prepared participant that loses contact may be unable to determine the outcome. It must recover the decision instead of choosing locally because others may already have committed. This blocking risk matters for latency-sensitive operations. A broker or email endpoint normally lies outside such a transaction.

**Interview follow-up**  When would an outbox or compensation be preferable?

When a local commit and reliable asynchronous delivery are acceptable. A compensating action is another business event, such as a correcting booking, and may need authorization. It does not erase a completed trade.

### What usually fails first when read traffic grows?

**Syllabus**  15.39  Database scaling · 15.40  Connection pooling · 15.41  Caching

Measure service time and utilization before adding replicas, partitioning writes or scaling vertically. At 500 requests/s holding one connection for 40 ms each, mean checked-out demand is 20. A pool of 20 has no burst margin. Bound queues and total connections across instances. Avoid holding a connection while waiting on unrelated network calls.

A cache-aside read checks cache, loads on miss and stores with a lifetime. A burst of concurrent misses can overwhelm the database. Coalesce refreshes and spread expiration times. Version entries to prevent a slow old read from overwriting a newer value. Keep authorization or risk data authoritative when stale actions are unsafe.

**Caching and staleness**  A cache entry marking an account enabled may outlive a suspension. Include account, environment and entitlement version in the key. Invalidate on changes, cap lifetime and require fresh authoritative evidence for critical permissions. A high hit ratio is meaningless if a risk decision used an obsolete limit.

**Interview follow-up**  Why can a larger cache make stale decisions last longer?

Capacity eviction becomes less likely. Invalidation, freshness checks and TTL must enforce the required policy independently of memory pressure.

### How do you test a restore spanning databases?

**Syllabus**  15.42  Database backup and recovery

Record consistent recovery positions and application schema versions. Restore into isolation, replay each log to the agreed business boundary and compare upstream intent, downstream receipt and outstanding outbox state. Disable external delivery during the restore. Re-enable only after deduplication state is proven. Record measured data loss and time to first verified transaction.

**Interview follow-up**  What would you check beyond row count?

Key sets, signed amounts, per-account balances, referential checks, permission restoration and the ability to replay one known event without duplicating it.

### Quick revision

Name participants in atomic commit, bound pool and cache behavior, and recover to a shared business boundary.

### Solved practice

**A prepared participant times out after sending yes. Why not roll back immediately?**

Hint — Consider what the coordinator could already have recorded.

**Solution**  A committed decision may exist and another participant may already have applied it. Consult durable coordinator recovery state and follow the transaction protocol. Alert on held locks and elapsed time.

### Further reading

- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)
- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)

---

<a id="ch-15-43"></a>

## 15.43–45  Financial precision and ledger design

A one-cent discrepancy across a million postings can be a deterministic rounding policy error. Make every scale, conversion and rounding boundary reproducible.

### How would you store a fractional execution and its fee?

**Syllabus**  15.43  Financial data precision · 15.44  Decimal versus floating-point storage

Binary floating point approximates many decimal fractions. It works for numerical risk models with tolerances, but booked amounts need explicit decimal or scaled-integer rules. DECIMAL(p,s) reserves p total decimal digits including s fractional digits. DECIMAL(12,4) permits eight integer digits. Store currency, unit, scale and applicable instrument version. Check intermediate products and cumulative sums for overflow.

At a 0.5% fee on two $1 fills each fee is $0.005. Under half-up rounding per fill the total is $0.02. On the $2 order rounding once gives $0.01. Neither convention is implied just by the database type. Keep unrounded inputs and the contract’s rounding stage.

**Interview follow-up**  How should a rounding remainder be allocated?

Use a documented deterministic policy such as largest fractional remainders with a stable tie break. Assert the allocated minor units add back exactly.

### What makes a ledger rebuildable?

**Syllabus**  15.45  Trading database design

Keep immutable source deliveries with received time, source scope and sequence. Validate to one business event plus explicit cancellations and corrections. Record balanced postings in native units with linked revisions. Update the query projection and delivery intent at a documented transaction boundary. Use separate event time, booking time and effective date, and retain reference data versions.

Rebuild an isolated projection from a checkpoint through a chosen offset. Compare balances, individual keys, allocation completeness and unposted events before switching readers. Preserve the prior projection for controlled rollback.

**Interview follow-up**  Why store the original value if the current one is correct?

Support must explain what was known when a decision occurred. Replacing the original loses the audit chain and makes an earlier statement impossible to reproduce.

### Quick revision

Treat scale, rounding scope, effective time and event identity as parts of the data model.

### Solved practice

**Allocate 100 cents equally to three accounts with ties broken by ascending account ID.**

Hint — Work in cents and distribute the remainder.

**Solution**  Flooring gives 33 cents each, leaving one. Assign it to the first account for 34, 33 and 33. Preserve the allocation rule and verify the total.

### Further reading

- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)

### Mock interview • The missing acknowledgement

The authoritative execution ledger has 600 shares for O17. A reporting replica shows 400 and the position projection still shows zero. A projection worker checkpoint advanced before its last write committed. The starting position was zero.

#### Scenario • How do you distinguish replication lag from a lost projection update?

Align account, cutoff and source position first. Verify the primary’s commit position and the replica’s applied position. If the replica catches up to 600, that explains its earlier 400. A projector that stored a later cursor before committing its effect can permanently skip work. I would pause its owner, rebuild a shadow position from the last trusted checkpoint, validate 600 shares and $14,980, then switch under controlled ownership. Commit cursor and projection atomically where possible or use idempotent event keys before advancing the cursor.

**Follow-up**  Why would an extra 600-share adjustment be unsafe?

Delayed original events may later arrive and apply again. Reconstruct a deterministic projection from canonical events and retain any authorized adjustments as separate, linked records.
