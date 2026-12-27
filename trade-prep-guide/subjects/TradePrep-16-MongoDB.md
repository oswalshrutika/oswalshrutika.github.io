# TradePrep  /  MongoDB

Subject 16  •  10 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [16.01–06  Documents, BSON and event identity](#ch-16-01)

- [16.07–10  Embedding, references and document versioning](#ch-16-07)

- [16.11–17  Queries, array matching and pagination](#ch-16-11)

- [16.18–20  Updates, upserts and bulk recovery](#ch-16-18)

- [16.21–26  Aggregation and enrichment](#ch-16-21)

- [16.27–30  Arrays, facets and running balances](#ch-16-27)

- [16.31–37  Indexes, expiry and explain plans](#ch-16-31)

- [16.38–45  Replica elections and read guarantees](#ch-16-38)

- [16.46–50  Transactions and sharded routing](#ch-16-46)

- [16.51–56  Recovery, diagnosis and a versioned routing lab](#ch-16-51)

---

<a id="ch-16-01"></a>

## 16.01–06  Documents, BSON and event identity

An order gateway reads one desk configuration per session and appends thousands of events. MongoDB can represent both, but they have different update patterns.

### What does a MongoDB deployment store?

**Syllabus**  16.01  NoSQL fundamentals · 16.02  MongoDB architecture · 16.03  Databases and collections

NoSQL covers several nonrelational models. MongoDB organizes named databases into collections of BSON documents. A mongod process stores data and indexes and may be part of a replica set. A driver discovers eligible servers, pools connections and encodes commands. In a sharded cluster a mongos router targets shards. A database name is a namespace and authorization boundary, not proof of physical isolation.

A collection can contain differently shaped documents. Use validation for required fields, types and allowed ranges, and version the schema. Otherwise a new writer can store quantity as text and change comparison or aggregation semantics without a migration error.

**Interview follow-up**  Which access patterns would you define first?

Read current configuration by desk and revision, list a day’s ordered events and look up one execution by scoped identity. Each has a different index and retention requirement.

### Why does a document ID make a poor event clock?

**Syllabus**  16.04  Documents · 16.05  BSON · 16.06  ObjectId

BSON is a binary document representation with types beyond JSON, including Date, ObjectId, binary data, integer widths and Decimal128. Use UTC Date values for millisecond instants. Keep higher precision or source sequence separately. A string of hex characters and an ObjectId with the same display text differ in type. Index queries must use the stored type.

A standard ObjectId has 12 bytes including a seconds-level timestamp, process-random component and counter. Different generators and clock skew prevent strict business ordering. Use an explicit sequence per stream and epoch. The _id value identifies a document and does not automatically deduplicate two separately generated copies of one fill.

**Interview follow-up**  Why preserve the original timestamp next to a BSON Date?

A feed may have microseconds, offsets or an exchange day needed for audit. Converting to millisecond precision can create ties.

### Quick revision

Give identity, chronology and type separate fields. Design around actual reads and writes.

### Solved practice

**Two replicas of an incoming event receive different ObjectIds. Which index protects economic uniqueness?**

Hint — Identify the scope guaranteed by the source.

**Solution**  Use a unique compound key such as issuer, epoch and execution ID if that is the agreed scope. Compare the repeated economic fields and preserve delivery evidence independently.

### Further reading

- [MongoDB / BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)
- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)

---

<a id="ch-16-07"></a>

## 16.07–10  Embedding, references and document versioning

A desk needs one coherent set of routing limits. A continuously growing execution history has very different size and retention constraints.

### What belongs inside one document?

**Syllabus**  16.07  Embedded documents · 16.08  Arrays

Embed data read together, bounded in size and updated under the same invariant. An approved venue array with name, enabled flag and limit can change in one document update. MongoDB writes are atomic at the single-document level. Concurrent writers can still overwrite intentions if their filters check only the desk ID. Include the expected revision and increment it on change.

~~~javascript
db.config.updateOne(
  {_id:"desk7", rev:1},
  {$set:{limitQty:1200}, $inc:{rev:1}}
)
~~~

Inspect matchedCount. Zero can mean missing desk or stale revision. A match with no modification has a different meaning. Compare the loaded version before attempting another change.

**Interview follow-up**  How do you prevent an audit from using today’s limits for yesterday’s order?

Store the immutable approved revision and bind each decision to it. A mutable pointer can identify the active version without deleting history.

### When should you reference another collection?

**Syllabus**  16.09  Schema design · 16.10  Embedding versus referencing

Reference shared or independently changing entities and unbounded histories. Embedding all fills on an order can approach the 16 MiB BSON document limit and create a hot document. Store events separately with an ordered lookup index. Keep only a bounded projection on the order. Document the source offset used to build it.

Embedding duplicates some data but avoids extra reads. References avoid copying a frequently changing object but require a join, a second request or a maintained view. For rollout, let readers accept old and new versions, backfill in controlled batches, measure remaining legacy documents and then enforce validation.

**Interview follow-up**  What does a partial configuration rollout look like?

Two gateway instances report different revision IDs. Identify which requests used each, validate entitlements and restore a consistent accepted revision before releasing affected flows.

### Quick revision

Embed bounded facts sharing an atomic boundary. Reference unbounded history and independently owned data.

### Solved practice

**A profile embeds 100,000 events averaging 250 bytes each. Is it viable?**

Hint — Estimate payload before overhead.

**Solution**  About 25 million bytes already exceeds 16 MiB. Store append-only events separately and retain a bounded summary with a rebuild cursor.

### Further reading

- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)

---

<a id="ch-16-11"></a>

## 16.11–17  Queries, array matching and pagination

A venue exists in a configuration and another venue is enabled. A poorly scoped search can join those independent facts and route incorrectly.

### How do CRUD and comparison operators select records?

**Syllabus**  16.11  CRUD operations · 16.12  Query operators · 16.13  Comparison operators · 16.14  Logical operators

Create with insertOne or insertMany, read with find or findOne, change with updateOne or an intentional replacement, and remove only precisely scoped disposable records with deleteOne. A replacement can discard omitted fields. Use immutable event history and explicit correction records for trading facts.

Filters combine different fields by implicit AND. Use $or for alternatives, $and for explicit compound conditions, $in for a set, and $gt, $gte, $lt and $lte for bounds. A query for a null value can match missing fields too. Distinguish existence, type and explicit null when validating a configuration.

~~~javascript
db.events.find({session:"A",seq:{$gte:40,$lt:43},
  $or:[{qty:{$gte:500}},{exec:"E1"}]}, {_id:0,exec:1,seq:1})
~~~

**Interview follow-up**  Why validate numeric types before relying on a range query?

A text quantity and numeric quantity do not generally match the same numeric comparison. Count schema exceptions separately.

### How do you require two conditions on the same array element?

**Syllabus**  16.15  Array operators

For venues [{name:"X",enabled:false},{name:"Y",enabled:true}], independent dotted predicates on venues.name and venues.enabled can match different elements. Use $elemMatch for one element meeting both. Use $all to require multiple values in an array and $size for an exact length.

~~~javascript
db.config.find({venues:{$elemMatch:{name:"X",enabled:true}}})
~~~

**Interview follow-up**  What does this query return for the sample?

Nothing. X exists but is disabled. A separate enabled element cannot satisfy both conditions.

### How do you paginate a changing collection?

**Syllabus**  16.16  Projection · 16.17  Sorting and pagination

A projection selects returned fields. Inclusion and exclusion normally cannot mix except for _id suppression. Project identifiers and timestamps needed for the next cursor. Sort by an indexed compound key ending in a unique tie-breaker. Deep skip still discards work. Continue from the last tuple instead.

~~~javascript
db.events.find({order:101,$or:[
  {seq:{$gt:40}},{seq:40,exec:{$gt:"E1"}}
]}, {_id:0,seq:1,exec:1}).sort({seq:1,exec:1}).limit(50)
~~~

Use the sequence order only in the correct session and epoch. For a reproducible export define a fixed source boundary. A cursor alone cannot prevent a historical correction from changing already read pages.

**Sorting and pagination**  Sort on eventAt and a unique _id, then request later timestamps or equal timestamps with a larger _id. Include the same tenant scope in every request. A range index matching the scope and order can avoid deep skip costs. An ObjectId tie-break provides deterministic presentation without proving the true order of external events.

**Interview follow-up**  What breaks if two events share a timestamp and you page by timestamp alone?

A strict greater-than condition skips the rest of the tied group. Greater-than-or-equal can repeat it forever. Include a unique continuation key.

### Quick revision

Test types, missing fields, array element scope and tied sort keys. Validate both membership and order.

### Solved practice

**Enabled X and disabled Y are stored. A query asks for Y and enabled with separate dotted predicates. What is the danger?**

Hint — Each predicate can choose its own array element.

**Solution**  The document can be returned even though Y is disabled. Require both values in one $elemMatch and test negative examples.

### Further reading

- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [MongoDB / BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)

---

<a id="ch-16-18"></a>

## 16.18–20  Updates, upserts and bulk recovery

An acknowledgement is lost after a write. Choose an update that can recover without applying a fill twice.

### Which update operators are replay-safe?

**Syllabus**  16.18  Update operators

$set assigns a specified value and $unset removes a field. Repeating the same assignment can be idempotent, but an old retry can overwrite a newer version without a revision guard. $inc changes a numeric field atomically within one document, so parallel increments can both count, including an unintended replay. $push appends even duplicate elements. $addToSet avoids an equal element and does not enforce uniqueness by one business attribute of an embedded object.

**Interview follow-up**  How can you apply a transition once?

Match order ID and expected prior state or revision, update state and increment revision together. If the match fails, read the current state and determine whether this transition already committed.

### What does an upsert guarantee?

**Syllabus**  16.19  Upserts

With upsert enabled, a match is updated and a miss can insert. Enforce uniqueness on the stable business key. $setOnInsert initializes only a new record. A replay must compare the stored payload. A duplicate-key error during a race is evidence to re-read the existing record under an appropriate consistency policy, not proof of equality.

~~~javascript
db.events.updateOne(
 {session:"A",epoch:1,exec:"E2"},
 {$setOnInsert:{order:101,qty:600,px:2500,seq:42}},
 {upsert:true}
)
~~~

**Interview follow-up**  Why exclude price from the identity filter?

Price can be the conflicting field. Using it as identity can make a changed message look like a second trade unless the true scoped unique key prevents it.

### What happens when a bulk write partially fails?

**Syllabus**  16.20  Bulk operations

An ordered batch normally stops at the first write error and preserves earlier successes outside a transaction. An unordered batch can continue other operations without preserving dependency order. Neither is automatically one atomic commit. Record input index, business ID, operation result, write-concern errors and any unknown outcomes. Retry only after classifying which operations can safely be repeated.

**Interview follow-up**  Can you use unordered writes for successive states of one order?

Only with independent commutative changes or explicit sequence guards and a recovery path. For an ordered state machine serialize by order.

### Quick revision

Distinguish atomic mutation from replay safety. Upsert needs scoped uniqueness and conflict handling.

### Solved practice

**An ordered batch of five operations fails on item 3 with a validation error. Which items should be retried?**

Hint — Separate confirmed successes from unattempted operations.

**Solution**  Verify 1 and 2 committed, correct 3, then address 3 through 5 in dependency order. A network interruption instead of a definite item error would require additional reconciliation.

### Further reading

- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)
- [MongoDB / Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

---

<a id="ch-16-21"></a>

## 16.21–26  Aggregation and enrichment

An execution dashboard should show one weighted price per order, together with the correct instrument. Start with the grain of each pipeline stage.

### Why filter early and project deliberately?

**Syllabus**  16.21  Aggregation pipelines · 16.22  $match · 16.23  $project

An aggregation pipeline passes documents between stages. $match reduces the population and can use a suitable index when placed early. $project defines output shape, expressions and allowed fields. Retain all join and identity fields until their final use. Pipeline optimizers can move some filters or prune fields, so measure stage cardinality rather than assuming an extra projection is faster.

**Interview follow-up**  How do you prevent aggregating transport duplicates?

Build from a validated economic event collection or explicitly classify duplicate keys first. Summing all raw deliveries reintroduces repeats.

### How do you calculate weighted price without averaging averages?

**Syllabus**  16.24  $group · 16.25  $sort

~~~javascript
db.events.aggregate([
 {$match:{session:"A",epoch:1,order:101}},
 {$group:{_id:"$order",shares:{$sum:"$qty"},
          cents:{$sum:{$multiply:["$qty","$px"]}}}},
 {$project:{shares:1,cents:1,avgCents:{$cond:[
   {$gt:["$shares",0]},{$divide:["$cents","$shares"]},null]}}},
 {$sort:{shares:-1,_id:1}}
])
~~~

$group collapses rows to one per key and does not guarantee output order. $sort reorders and can consume significant memory. For 400 at 2,495 cents and 600 at 2,500, the sums are 1,000 and 2,498,000. The result is 2,498 cents per share. Validate missing and nonnumeric fields before summing. Use exact types for booked monetary values.

**Interview follow-up**  Why include the secondary sort field?

Equal sizes otherwise have no guaranteed ordering. A unique secondary key makes pages and tests stable.

### What does $lookup return?

**Syllabus**  16.26  $lookup

A simple $lookup attaches an array of matching foreign documents. An order may have no match, one reference or many revisions. Joining current profile by desk alone can attach every version. Match both ID and recorded revision using an appropriate pipeline and index, and check match count before unwinding. Avoid repeating a large lookup for every raw tick when a small validated summary suffices.

**Interview follow-up**  Why can an empty result after enrichment be a serious fault?

An unmatched array dropped by a later unwind can erase trades from a report. Count unresolved references and show exceptions explicitly.

### Quick revision

Write down the input and output grain at every stage and retain the numerator and denominator.

### Solved practice

**Order A has 100 shares at 10 and B has 900 at 20. What should a combined pipeline return?**

Hint — Sum cash before dividing.

**Solution**  Total cash is 19,000 and total size 1,000. The weighted price is 19. An average of the two order averages gives 15.

**One execution has allocations of 30 and 70. Another has no allocations. Both executions have quantity 100. Explain how a naive unwind can hide the break.**

Hint — Check both multiplicity and disappearing documents.

**Solution**  Unwind repeats the first execution twice and drops the second, leaving an apparently correct total of 200. Summing by original identity reveals a missing allocation of 100 on the second execution.

### Five-stage interview · A MongoDB pipeline multiplies turnover

Try each question aloud before checking the reasoning. Related practice is in Project 16.

#### 1. One 100-share execution has three allocation documents. What should turnover count?

The execution contributes 100 shares once. An allocation report may have three rows summing to 100. Define the grain first and match the account, trading interval and event status on the correct collection.

#### 2. Why does a lookup followed by unwind produce 300?

The lookup attaches an array of matches. Unwinding repeats the parent once per element. Summing the parent quantity then counts three copies. An empty array can also remove an unallocated trade unless explicitly preserved, biasing the population in both directions.

#### 3. How would you expose allocation differences?

Match a bounded day, join by the full scoped execution ID and project both execution quantity and the sum of allocation quantities. Compute the difference before any unwind. For allocations 50, 30 and 15 the residual is 5. Distinguish a missing array from a valid zero.

#### 4. The code works on samples but scans a whole collection. What evidence matters?

Inspect execution statistics for the initial match and foreign access path, including keys and documents examined per result. Check type mismatches between string IDs and object identifiers. A selective initial index cannot make an unindexed foreign join cheap.

#### 5. Would you embed allocations instead?

Embedding can keep a small bounded allocation set with its execution and simplify atomic changes. Independently revised or unbounded histories favor separate versioned records. Capture the as-of version for reconciliation so a concurrent correction cannot masquerade as a missing account.

### Further reading

- [MongoDB / Aggregation](https://www.mongodb.com/docs/manual/aggregation/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

---

<a id="ch-16-27"></a>

## 16.27–30  Arrays, facets and running balances

A single report must show allocations, aggregate totals and event progression without multiplying the parent quantity.

### Where can an aggregation inflate totals?

**Syllabus**  16.27  $unwind · 16.28  $addFields · 16.29  $facet

$unwind emits one document per array element. With two allocations a parent quantity of 100 appears twice. Sum allocation quantities after unwinding or compute parent totals on the original stream. preserveNullAndEmptyArrays retains parents without elements for exception reporting. $addFields computes or replaces values while retaining other fields, so avoid overwriting raw measurements.

$facet passes one input population into parallel logical subpipelines. One branch can count parents while another unwinds allocations. Match before the facet and keep arrays bounded. Facet processing and final documents have size limits. It is unsuitable for packaging every raw message into one result.

~~~javascript
db.orders.aggregate([
 {$match:{desk:7}},
 {$facet:{
   parents:[{$count:"n"}],
   allocations:[{$unwind:"$allocations"},
    {$group:{_id:"$allocations.account",qty:{$sum:"$allocations.qty"}}}]
 }}
])
~~~

**Interview follow-up**  Why might a count branch produce an empty array?

A count stage with no input may yield no document. Distinguish an empty successful population from an incomplete source.

### What does a window preserve?

**Syllabus**  16.30  Window functions

$setWindowFields, available starting in MongoDB 5.0, adds a calculation to each document instead of reducing to one group. Partition by the business key, sort in a deterministic sequence and choose a documents frame or a value range. For the fixture a cumulative quantity of 400 then 1,000 does not establish session continuity because another sequence number may belong to a heartbeat or different order. Apply a final sort to guarantee display order.

**Interview follow-up**  When is a documents frame misleading?

A moving average of ten events covers different elapsed times during quiet and busy periods. Define the intended interval and missing-data policy.

### Quick revision

Unwind changes row multiplicity, facets isolate calculations and windows preserve event rows.

### Solved practice

**Two orders contain two allocations and no allocations respectively. How many output rows after unwind?**

Hint — Check the empty-array setting.

**Solution**  The default yields two rows for the first parent and none for the second. Preserving empty arrays yields three. Count distinct parent identities or use the parent branch for order totals.

### Further reading

- [MongoDB / Aggregation](https://www.mongodb.com/docs/manual/aggregation/)
- [MongoDB / Window stage](https://www.mongodb.com/docs/manual/reference/operator/aggregation/setWindowFields/)

---

<a id="ch-16-31"></a>

## 16.31–37  Indexes, expiry and explain plans

An order lookup takes seconds even though an index exists. Compare the query’s equality, ordering and range fields to the actual index definition.

### Which index serves each invariant?

**Syllabus**  16.31  Indexes · 16.32  Compound indexes · 16.33  Multikey indexes · 16.34  Unique indexes

A compound index such as {order:1,seq:1} can support equality on order and ordered sequence scans for that order. A sequence-only query may still examine many keys. A unique compound index on session, epoch and execution ID enforces the stated deduplication scope. Decide how missing keys are handled and require the necessary fields. In a sharded collection observe shard-key restrictions on unique indexes.

Indexing array values creates a multikey index. One document can contribute many keys, increasing write and memory cost. A compound multikey index cannot index two separate array-valued fields in the same indexed document. Use $elemMatch for constraints intended to apply to one element.

**Interview follow-up**  Can a unique multikey index enforce that an array has no duplicate elements inside one document?

No. Uniqueness primarily restricts duplicate index keys across documents. Enforce the intra-document rule separately.

### When is TTL appropriate?

**Syllabus**  16.35  TTL indexes

A single-field time-to-live index can expire temporary diagnostic documents using a BSON date and duration or an absolute expiry date with expireAfterSeconds zero. A background process removes eligible documents asynchronously. Expired data may still be readable until removal. Enforce access expiry in the application and avoid TTL on records subject to retention or on deduplication keys still needed for replay.

**Interview follow-up**  What if ten million records become eligible together?

Deletion work can consume substantial I/O and replication capacity. Plan staged retention and monitor lag and backlog before enabling a shorter lifetime.

### How do you interpret executionStats?

**Syllabus**  16.36  Explain plans · 16.37  Query optimization

~~~javascript
db.events.find({order:101}).sort({seq:1}).explain("executionStats")
~~~

Inspect the winning plan for collection scan, index scan, fetch and blocking sort. Compare nReturned, totalKeysExamined and totalDocsExamined. Reading 200,000 documents for 20 rows is about 10,000 documents per result. Check filters, types, collation, multikey fan-out and sort compatibility. A covered query may examine keys without fetching documents. Execution statistics run the query work, so reproduce with limits in a safe environment.

**Interview follow-up**  Why might a fast index scan still be expensive?

It can visit much of a large index, fetch many rows, sort or send a huge response. Compare total work and end-to-end latency under realistic concurrency.

### Quick revision

Choose indexes for an access path or invariant, then measure read benefit, write cost and retention effects.

### Solved practice

**The query returns 10 documents, examines 20 keys and 10 documents, but takes 1.5 seconds in the client. What else do you measure?**

Hint — The server plan only covers part of the request.

**Solution**  Instrument pool checkout, server selection, network, result sizes, decoding and application queuing. Compare server duration with the same request ID.

### Further reading

- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [MongoDB / TTL indexes](https://www.mongodb.com/docs/manual/core/index-ttl/)
- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)

---

<a id="ch-16-38"></a>

## 16.38–45  Replica elections and read guarantees

A successful update is followed by a stale configuration read. Identify write acknowledgement, eligible reader and visibility requirement separately.

### What happens during an election?

**Syllabus**  16.38  Replica sets · 16.39  Primary and secondary nodes · 16.40  Elections · 16.41  Oplog

A replica set elects a primary to accept ordinary writes. Secondaries replicate operations using the oplog and apply them locally. A primary that loses the required voting majority cannot remain a writable authority indefinitely. An election and driver topology refresh can interrupt writes. A three-voting-data-member example requires two votes. A candidate must satisfy eligibility and freshness requirements.

The oplog is a rolling history. A secondary offline beyond available history may require initial synchronization. A formerly primary node may roll back writes that never reached majority commitment. Record the uncertain write interval and inspect durable keys before application retries.

**Interview follow-up**  Why are three replicas in one failure domain insufficient?

The same outage can remove a voting majority together. Place voting data-bearing members across the failure domains the service must tolerate and measure cross-site acknowledgement latency.

### Is the nearest secondary a current source?

**Syllabus**  16.42  Replication lag · 16.43  Read preference

Replication lag is the distance between source progress and the secondary’s fetched or applied position. Inspect optimes, observed lag and oplog window. Read preference determines which members are eligible, for example primary, secondary or nearest subject to driver rules. Network proximity cannot guarantee recency. A stale-tolerant dashboard can use a secondary with a displayed watermark. A trading enablement decision needs stricter verification.

**Interview follow-up**  What if the writer is healthy but one region sees older limits?

Compare selected host, reader preference, applied position, configuration revision and any cache versions by region.

### What do read concern and write concern each control?

**Syllabus**  16.44  Read concern · 16.45  Write concern

Write concern governs requested acknowledgement, such as w:1 or majority, with journaling and topology settings affecting durability. A write-concern timeout does not undo the operation. Read concern governs permitted visibility, such as local or majority-committed data. A majority read on a lagging member may still be older than a recent write. Causally consistent sessions with appropriate majority reads and writes can provide read-your-writes under the documented conditions.

**Interview follow-up**  Does majority mean every replica has applied the write?

No. A majority acknowledgement is not an all-member visibility guarantee. Track the required revision explicitly when enabling a route.

### Quick revision

Write acknowledgement, read visibility and member selection answer three separate questions.

### Solved practice

**An update times out waiting for majority. A second lookup on a secondary shows revision 8 instead of 9. Should the client apply the increment again?**

Hint — Both observations can coexist with a successful write.

**Solution**  Treat the result as uncertain. Query the expected request identity and revision through the appropriate authority. Use the original version predicate and avoid a second unguarded increment.

### Further reading

- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)
- [MongoDB — Majority read concern](https://www.mongodb.com/docs/manual/reference/read-concern-majority/)

---

<a id="ch-16-46"></a>

## 16.46–50  Transactions and sharded routing

An order event and position may live on different shards. Check whether the invariant truly requires a synchronous distributed commit.

### When do you need a transaction?

**Syllabus**  16.46  Transactions

A single-document conditional update is atomic. A multi-document transaction can bind an event insert and a related position change when both must be visible together. Use a supported replica set or sharded deployment, one session, a short lifetime and compatible concerns. Avoid user interaction, large analytics and external delivery inside the callback. Some drivers retry transient transaction errors and handle uncertain commit outcomes separately.

**Interview follow-up**  Why can a notification inside a transaction callback repeat?

The callback may be retried after a transient failure. Persist an outbox item in the transaction and deliver separately by stable ID.

### How do the shard key, config servers and mongos interact?

**Syllabus**  16.47  Sharding · 16.48  Shard keys · 16.49  Config servers · 16.50  mongos

The shard key maps documents to distributed key ranges. Config servers maintain routing metadata. A mongos uses that metadata to target shards, combines results and refreshes stale routing information. Each shard typically runs as a replica set. A key equality can target a shard while an unrelated lookup may scatter. Migrations and skew can change latency without a query change.

A monotonically increasing timestamp can focus new writes in one range. A hashed key can distribute independent writes while making contiguous range queries more distributed. Evaluate cardinality, frequency, query targeting and the largest tenant. A single overactive account can remain hot under hashing.

**Sharding**  A monotonically rising time key may funnel new inserts into one range. A hashed key can distribute writes while making time-only investigations touch many shards. Compare targeted query count, observed skew and migration cost using tenant and date workloads. An index and a good shard distribution solve separate problems.

**Interview follow-up**  How can sharding affect deduplication?

A unique index incompatible with the shard key may not be supported for global uniqueness. Co-locate the business key under an enforceable unique constraint or use a designated identity authority.

### Quick revision

Co-locate facts with one invariant where practical. Model how reads, uniqueness and failures cross shards.

### Solved practice

**An account-based shard scheme sends 70% of writes to one customer. Will doubling shard count halve peak load?**

Hint — Consider whether one account can split.

**Solution**  No. That account remains targeted together. Consider a bounded subpartition for independent events while retaining coordinated account risk, then test read fan-out and migration cost.

### Further reading

- [MongoDB / Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [MongoDB / Sharded cluster components](https://www.mongodb.com/docs/manual/core/sharded-cluster-components/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)

---

<a id="ch-16-51"></a>

## 16.51–56  Recovery, diagnosis and a versioned routing lab

A deployment changes a venue flag and fills start appearing twice. Reproduce the state change on synthetic documents before proposing a repair.

### What proves a database can recover?

**Syllabus**  16.51  Backup and restore · 16.52  Monitoring

Choose topology-aware consistent backups and a recovery point covering metadata and data. Test restoration in isolation, prevent test workers from sending real traffic and verify collection counts, indexes, validators, active revisions, latest durable business keys and time to recover. Replication alone can copy a logical mistake.

Track query latency, operation mix, connections, cache pressure, disk headroom, replication progress, elections and backup age. Alert on verified recovery readiness and oldest unprocessed event as well as server uptime.

**Monitoring the read path**  Separate connection checkout wait, server execution, result size and client decoding. A query returning 500 large documents may have a fast index scan yet spend most of its time transferring data. Compare examined-to-returned ratio, replication lag, pool saturation and operation latency before adding another index.

**Interview follow-up**  Why restore indexes and validators before reopening writes?

A missing unique key or schema rule can accept duplicate or malformed events even though restored document counts agree.

### How do you separate a connection problem from a slow query?

**Syllabus**  16.53  Slow query investigation · 16.54  Connection failures

Measure DNS and TLS setup, authentication, driver server selection, checkout and server execution individually. Verify service name, trust chain, authentication database, replica set name, required privileges and eligible primary. A full client pool can mimic a network timeout. Compare the same bounded query on representative data, review slow-operation evidence with sensitive filters redacted and examine plan changes.

**Interview follow-up**  Why avoid simply increasing every timeout?

It can hold scarce connections longer and widen the ambiguous write interval. Identify the blocked stage and keep the operation within its business deadline.

### How would you choose MongoDB or MySQL for configuration and executions?

**Syllabus**  16.55  MongoDB versus MySQL · 16.56  Trading configuration and order event case study

MongoDB documents suit bounded heterogeneous desk configurations commonly read together. MySQL’s foreign keys, relational joins and typed constraints suit a ledger with complex cross-entity reporting. Either can store events. Base the decision on actual invariants, operational expertise and recovery evidence. Splitting systems creates cross-store ordering work, so choose a clear source for each fact and persist the config revision used by each order.

Download config-events.js for a local disposable mongosh exercise on MongoDB 5.0 or later. It creates a fresh practice database, prints its name and leaves it available for inspection. Use only an isolated training deployment. The example updates revision 1 to 2, rejects a stale writer and tests an identical replay plus a changed payload. It stores only the current profile for brevity. Retain a version history for actual audit.

**Practice file**  config-events.js

~~~javascript
// Run with mongosh in a disposable local training deployment, MongoDB 5.0+.
// A unique database name per run leaves prior practice attempts untouched.
const lab = db.getSiblingDB("tradeprep_" + new ObjectId().toHexString());
print(lab.getName());
const config = lab.config;
const events = lab.events;
config.insertOne({_id: "desk7", rev: 1, venues: [
    {name: "X", enabled: false}, {name: "Y", enabled: true}
]});
const stale = config.updateOne({_id: "desk7", rev: 0},
    {$set: {limitQty: 800}, $inc: {rev: 1}});
if (stale.matchedCount !== 0) throw Error("stale revision accepted");
const current = config.updateOne({_id: "desk7", rev: 1},
    {$set: {limitQty: 1200}, $inc: {rev: 1}});
if (current.modifiedCount !== 1) throw Error("configuration update failed");
const x = config.countDocuments({venues: {$elemMatch: {name: "X", enabled: true}}});
if (x !== 0) throw Error("venue mismatch");
events.createIndex({session: 1, epoch: 1, exec: 1}, {unique: true});
events.createIndex({order: 1, seq: 1});
const rows = [
    {session:"A", epoch:1, exec:"E1", order:101, seq:40, qty:400, px:2495, configRev:2},
    {session:"A", epoch:1, exec:"E2", order:101, seq:42, qty:600, px:2500, configRev:2}
];
function ingest(row) {
    const key = {session:row.session, epoch:row.epoch, exec:row.exec};
    const result = events.updateOne(key, {$setOnInsert: row}, {upsert:true});
    if (result.upsertedCount === 1) return "added";
    const old = events.findOne(key);
    for (const k of ["order", "qty", "px", "configRev"]) {
        if (old[k] !== row[k]) throw Error("conflict " + row.exec);
    }
    return "replay";
}
rows.forEach(r => print(ingest(r)));
print(ingest(rows[1]));
let conflict = false;
try { ingest({...rows[1], qty:601}); }
catch (e) { if (e.message !== "conflict E2") throw e; conflict = true; }
if (!conflict) throw Error("conflict missed");
const total = events.aggregate([
    {$match:{order:101}},
    {$group:{_id:"$order", shares:{$sum:"$qty"}, cents:{$sum:{$multiply:["$qty","$px"]}}}}
]).toArray();
if (total.length !== 1 || total[0].shares !== 1000 || total[0].cents !== 2498000)
    throw Error("unexpected totals");
printjson(total);
printjson(events.aggregate([
    {$setWindowFields:{partitionBy:"$order",sortBy:{seq:1},
        output:{running:{$sum:"$qty",window:{documents:["unbounded","current"]}}}}},
    {$sort:{seq:1}}, {$project:{_id:0,seq:1,running:1}}
]).toArray());
~~~

**Interview follow-up**  What should this fixture demonstrate?

Two additions and one replay, a rejected 601-share conflict, a total of 1,000 shares for 2,498,000 cents and running quantities 400 then 1,000. A gap in execution numbers here is insufficient to infer a missing FIX message.

### Quick revision

Diagnose by stage, retain the applied revision and validate replay behavior independently of database availability.

### Solved practice

**The correct execution quantity is 600. A repeat uses 601 with the same scoped identifier. What should the script preserve?**

Hint — Inspect the payload after the upsert match.

**Solution**  Keep the original 600 and flag the conflicting delivery. The aggregate remains 1,000. A real approved correction needs a separate linked event and downstream reconciliation.

### Further reading

- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB / Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

### Mock interview • The missing acknowledgement

The current desk document is revision 18. O17 records revision 17. A support query matches the venue name in one array element and enabled=true in another. The desk wants to know whether venue X was eligible when O17 routed.

#### Scenario • What evidence would let you answer the eligibility question?

I would retrieve the immutable approved document for this exact desk and revision 17, verify the instance’s loaded revision and effective time, then require both name X and enabled true on the same array element using $elemMatch. I would also check instrument, account and order-type eligibility and the decision audit record. Revision 18 cannot reconstruct an earlier decision. If revision 17 is missing, I would record an evidence gap and seek the authoritative deployment or configuration archive.

**Follow-up**  Does a majority read of the current document settle the historical question?

No. It changes the visibility guarantee for what was read. It cannot recreate an overwritten historical revision or prove which instance used it.
