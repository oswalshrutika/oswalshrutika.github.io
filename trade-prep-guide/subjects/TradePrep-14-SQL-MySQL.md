# TradePrep  /  SQL and MySQL

Subject 14  •  15 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [14.01  SQL Fundamentals](#ch-14-01)

- [14.02  Query Fundamentals](#ch-14-02)

- [14.03  Aggregate Functions](#ch-14-03)

- [14.04  Joins](#ch-14-04)

- [14.05  Subqueries and CTEs](#ch-14-05)

- [14.06  Window Functions](#ch-14-06)

- [14.07  String and Date Functions](#ch-14-07)

- [14.08  Advanced SQL](#ch-14-08)

- [14.09  MySQL Architecture](#ch-14-09)

- [14.10  Indexes](#ch-14-10)

- [14.11  Transactions and Locking](#ch-14-11)

- [14.12  Query Optimization](#ch-14-12)

- [14.13  MySQL Administration Fundamentals](#ch-14-13)

- [14.14  Trading Database Practice](#ch-14-14)

- [14.lab  Sixteen trading database investigations](#ch-14-lab)

---

<a id="ch-14-01"></a>

## 14.01  SQL Fundamentals

Use MySQL 8.0 with InnoDB for the engine-specific notes. The downloadable practice database in 14.14 also uses a portable subset so you can rehearse the queries locally.

### How does a request become rows?

**Syllabus**  SQL execution model · Tables · Rows · Columns · Data types · Schemas

A schema groups tables and other database objects. In MySQL database and schema are commonly interchangeable. A table represents records at a defined grain. orders has one row per order and executions one per delivery. Columns constrain the domain. Store identifiers with meaningful leading zeros as text, quantities in suitable integers or fixed precision, and money with explicit currency and scale. Enforce identity with a key rather than relying on apparent row order.

The server parses a statement, resolves names and privileges, considers plans using statistics, executes operators and asks the storage engine for rows under the relevant transaction view. A result is unordered without an outer ORDER BY.

**Interview follow-up**  Why choose DECIMAL over FLOAT for a price?

Decimal fractions such as 0.1 need not have exact binary representations. Choose precision for worst-case aggregates and state how fractional amounts round. Scaled integers also work with a fixed instrument scale.

### Which SQL operations belong in one transaction?

**Syllabus**  DDL · DML · DQL · DCL · Transaction control

Data definition language (DDL) defines objects. Data manipulation (DML) adds, updates or removes rows. SELECT is often taught as data query language (DQL). GRANT and REVOKE control privileges. Transaction control sets the unit of commitment. Reserve an execution identity, record the trade and update its local effect together. Error handling must roll back the whole intended unit.

~~~sql
START TRANSACTION;
UPDATE positions SET qty=qty+10
 WHERE account_id=7 AND symbol='ALD';
SELECT ROW_COUNT() AS changed_rows;
ROLLBACK;
~~~

In the exercise this would temporarily move ALD from 820 to 830 then roll back. A real application must first prove the execution is new and verify exactly one intended row changed. A missing row cannot be ignored.

**DCL and permission boundaries**  Data control language includes granting and revoking privileges. A reconciliation reader needs scoped SELECT on approved views. A migration identity needs separate authority to change schema. Inspect SHOW GRANTS for the current training user and verify effective roles. A report that works only under the migration account has an access-design defect.

**Interview follow-up**  Can transaction control undo an external trade?

No. A broker acceptance lives outside the database. Persist intent and correlate external acknowledgement before retrying.

### How do DELETE, TRUNCATE and DROP behave differently?

**Syllabus**  CREATE, ALTER, DROP · INSERT, UPDATE, DELETE · SELECT · TRUNCATE · DELETE versus TRUNCATE versus DROP

CREATE defines a table and ALTER changes its structure. These operations can require metadata locks even when data changes are online. INSERT adds rows and UPDATE changes selected values. DELETE can filter by predicate and InnoDB can roll it back before commit. TRUNCATE removes all rows, typically resets AUTO_INCREMENT, has foreign-key restrictions and bypasses DELETE triggers. DROP removes the object definition as well. Ordinary permanent-table DDL such as TRUNCATE or DROP causes implicit commits in MySQL. Atomic DDL concerns crash safety and does not give the caller a transaction undo button.

**Interview follow-up**  How do you make a large retention change safer?

Verify the approved policy, backups, dependencies and predicate with read-only checks. Use bounded indexed batches, rate limits and independently reconciled counts. Avoid unbounded changes on a hot table.

### Quick revision

Define row grain, identifier and unit before choosing types. Identify implicit commits before relying on rollback.

### Solved practice

**A developer starts a transaction, updates positions, truncates an unrelated permanent table, then rolls back. What survives?**

Hint — Consider where an implicit commit occurs.

**Solution**  The update can be committed before TRUNCATE. The truncate itself is not reversed by the later rollback. Verify actual state and use approved recovery. Never test this on business data.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Implicit commits](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)

---

<a id="ch-14-02"></a>

## 14.02  Query Fundamentals

Build a stable order blotter. The example asks for a page of orders from one account, with unknown values handled explicitly.

### How do predicates change the population?

**Syllabus**  SELECT · DISTINCT · Aliases · WHERE · AND, OR, NOT · IN · BETWEEN · LIKE · Wildcards

SELECT chooses expressions. Aliases describe results. DISTINCT removes duplicate result tuples, which can accidentally collapse two orders with identical visible fields. WHERE keeps true predicates only. AND binds more tightly than OR. Always parenthesize mixed logic around an account restriction. IN represents membership, BETWEEN includes both endpoints and NOT negates a condition subject to unknown values.

LIKE uses percent for zero or more characters and underscore for one character. Escaping and collation determine literal and case matching. A leading wildcard usually removes the opportunity for an ordinary prefix range search.

~~~sql
SELECT order_id AS ticket, symbol, qty
FROM orders WHERE account_id=7
 AND (symbol IN ('ALD','BRK') OR symbol LIKE 'X_')
 AND qty BETWEEN 100 AND 500
ORDER BY sent_ms DESC,order_id DESC LIMIT 2 OFFSET 0;
~~~

**Interview follow-up**  Which rows appear from the fixture?

104 then 103. Order 102 also qualifies but is on the next page. Order 101 exceeds the quantity range.

### Why can page two repeat an order?

**Syllabus**  ORDER BY · LIMIT · OFFSET

LIMIT bounds output and OFFSET skips rows. Without a unique ordering key ties can reorder. With concurrent inserts, even stable sorts can shift page boundaries. For descending order continue below the last pair using sent_ms less than the last time, or equal time and smaller order_id. Index by account, sent_ms and order_id. Use a common snapshot or immutable cutoff for an exact export.

**Interview follow-up**  Why does a large offset get slower?

The engine may locate and discard many preceding rows. A seek predicate can begin near the continuation key, subject to plan and selectivity.

### What is SQL’s third truth value?

**Syllabus**  NULL · IS NULL · COALESCE · IFNULL · CASE · Type conversion · Logical query processing order

NULL means absent or unknown. Equality to NULL yields unknown. Test IS NULL or IS NOT NULL. COALESCE returns the first non-null argument and IFNULL offers two choices in MySQL. CASE can preserve an explicit unknown branch. Casting a text identifier to a number can collapse different strings and prevent efficient indexed lookup. Validate the domain before CAST.

Think FROM and joins, WHERE, GROUP BY, HAVING, window calculations, projection, DISTINCT, ORDER BY and limiting. This logical order explains why a SELECT alias typically cannot be referenced in the same WHERE. MySQL permits some alias uses in HAVING and ordering. Physical execution can differ.

**Interview follow-up**  When should an absent value become zero?

An absent matching fill count for a fully observed order can mean zero. An unavailable price is unknown and setting it to zero creates fictitious losses.

### Quick revision

Keep account scope explicit, preserve unknowns and choose a unique order for every page.

### Solved practice

**An order has NULL broker Comment. Does WHERE Comment <> 'HOLD' keep it?**

Hint — Apply three-valued logic.

**Solution**  No. The comparison is unknown. If policy includes missing comments, use Comment IS NULL OR Comment <> 'HOLD' inside parentheses under the account filter.

### Further reading

- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-14-03"></a>

## 14.03  Aggregate Functions

A dashboard reports average price $24.975 for order 101. Check its denominator and the number of times each economic event entered the calculation.

### What exactly does each aggregate count?

**Syllabus**  COUNT · SUM · AVG · MIN · MAX

COUNT(*) counts rows. COUNT(column) ignores NULL. SUM, AVG, MIN and MAX consider non-null values. On an empty population without grouping, COUNT returns zero while SUM returns NULL. AVG(price) gives equal influence to every row. Multiply quantity by price, sum consideration and divide by the sum of eligible quantity for a weighted result. Reject or separately report missing prices so numerator and denominator cover the same fills.

Order 101 has 400 at $24.95 and 600 at $25. The simple average is $24.975, but (9,980 + 15,000) / 1,000 gives $24.98. Counting the replay changes both the size and price.

**Interview follow-up**  Would AVG(DISTINCT price) solve replay?

No. Two independent executions can have identical prices. Deduplicate on an approved event key before aggregating economic attributes.

### How do you calculate a desk-level rate?

**Syllabus**  GROUP BY · HAVING · Conditional aggregation · Multiple-level aggregation

WHERE filters input rows. GROUP BY forms groups and HAVING filters groups after aggregation. Conditional sums let the same scan produce multiple counts. For a desk rate, add numerators and denominators across groups before dividing. Averaging percentages gives small groups equal weight.

~~~sql
SELECT broker_id,COUNT(*) AS tickets,
 SUM(CASE WHEN side='B' THEN qty ELSE 0 END) AS buy_qty
FROM orders WHERE trade_day='2026-06-15'
GROUP BY broker_id HAVING COUNT(*)>=2 ORDER BY broker_id;
~~~

The fixture gives two tickets each, with buy quantities 1,200 for broker 1 and 100 for broker 2.

**Interview follow-up**  What changes with a group that has no data?

It produces no group row. Start from a complete dimension table and left join summaries if zero-activity brokers must appear.

### Why can an apparently valid GROUP BY be wrong?

**Syllabus**  NULL handling · DISTINCT aggregation · GROUP BY errors

COUNT(DISTINCT exec_id) ignores NULL and collapses equal IDs even if their accounts differ. Define identity scope first. Under ONLY_FULL_GROUP_BY selected unaggregated expressions generally must be grouping keys or functionally dependent on them, subject to MySQL’s rules. Selecting a free order ID next to MAX(at_ms) is not a reliable latest-row query. Rank the rows and define the tie rule.

**Interview follow-up**  Why is SUM(DISTINCT qty) dangerous?

It treats two trades of 100 as a single 100. Distinct quantities and distinct events are different populations.

### Quick revision

State the population, event identity, group grain, numerator, denominator and missing-data policy.

### Solved practice

**One broker fills 9 of 10 and another 10 of 100. Calculate combined fill rate.**

Hint — Add quantities first.

**Solution**  19/110 is about 17.27%. The mean of 90% and 10% is 50%, answering a different question about the average broker.

### Further reading

- [MySQL 8.0 / Aggregate functions](https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)

---

<a id="ch-14-04"></a>

## 14.04  Joins

Reconcile two systems without losing unmatched records or manufacturing extra fills. Predict row counts before writing the join.

### How do you preserve unmatched events from both ledgers?

**Syllabus**  INNER JOIN · LEFT JOIN · RIGHT JOIN · FULL OUTER JOIN concepts · MySQL alternatives for FULL OUTER JOIN

An inner join retains matching pairs. LEFT preserves unmatched left rows with null extensions and RIGHT is the mirror. A conceptual FULL OUTER JOIN preserves both populations. MySQL 8.0 lacks that native join. Build the union of business keys and left join each prevalidated side, as in Q08, or combine a left join with only unmatched right rows using UNION ALL. Test a non-null key to detect absence.

~~~sql
SELECT o.order_id,f.exec_id FROM orders o
LEFT JOIN own_fills f ON f.order_id=o.order_id
ORDER BY o.order_id,f.exec_id;
~~~

This returns five rows for four orders because 101 has two fills and 103 contributes one unmatched row.

**Interview follow-up**  Why avoid an unqualified UNION of the two halves?

It removes equal projected rows, potentially hiding separate events. Make the two branches disjoint and keep multiplicity.

### How does a correct join multiply money?

**Syllabus**  CROSS JOIN · SELF JOIN · Multiple-table joins · Composite join conditions · Join cardinality · Duplicate multiplication

A cross join pairs every row and is useful for a small date-by-broker calendar. A self join gives two roles to one relation, such as child and parent. A composite join must match every part of identity, including day and session when IDs repeat. First determine one-to-one, one-to-many or many-to-many cardinality.

An order with two fills and three status events gives six pairs if both children join on order ID. The sum of fill quantity triples. Aggregate each child to the requested grain before joining. For fill-level allocations, use the execution key. A foreign key ensures a parent exists but cannot make its children unique.

**Interview follow-up**  How do you catch multiplication early?

Compare row counts, distinct parent counts and invariant sums after each join. Include repeated legitimate quantities so a mistaken DISTINCT cannot hide the bug.

### Where does the right-side filter belong?

**Syllabus**  Filtering in ON versus WHERE · Missing matching records · Anti-joins · Semi-joins

A predicate in ON decides which records match. A WHERE predicate requiring a right-side value drops null-extended rows. To retain every order with its ACK if any, include the ACK condition in ON. To require existence without multiplying a parent, use EXISTS as a semi-join. For missing matches use NOT EXISTS as an anti-join. Multiple ACKs may need a pre-aggregated first timestamp.

**Interview follow-up**  What if the ACK filter is put in WHERE with OR event_id IS NULL?

An order with only a SENT event has a match before filtering, so no null extension is generated. It still disappears. Constrain the match first.

### Quick revision

Write the grain on each side and the population that must survive. Reconcile totals after every expansion.

### Solved practice

**One order has three fills, two allocations per fill and four order events. How many rows arise when allocations join correctly but events join by order?**

Hint — Count independent branches.

**Solution**  Three times two times four gives 24 rows. A fill appears eight times. Aggregate events and allocations separately before summing fill-level amounts.

### Further reading

- [MySQL 8.0 / JOIN](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)

---

<a id="ch-14-05"></a>

## 14.05  Subqueries and CTEs

Interviews often ask for orders with no execution or all descendants of a parent. The intended result shape determines the right subquery.

### How do scalar, multirow and correlated subqueries differ?

**Syllabus**  Scalar subqueries · Multiple-row subqueries · Correlated subqueries · EXISTS

A scalar subquery supplies one value. No row yields NULL and more than one row is an error in MySQL. An aggregate such as MAX normally supplies one row without GROUP BY. A multirow subquery supplies a set for membership or a derived relation. A correlated subquery refers to the outer row. EXISTS depends only on whether a row qualifies.

~~~sql
SELECT o.order_id FROM orders o WHERE EXISTS
 (SELECT 1 FROM own_fills f WHERE f.order_id=o.order_id AND f.qty>=400);
~~~

Order 101 appears once despite having two qualifying executions. A logical per-row dependency does not force a literal nested execution. Inspect the optimized plan.

**Interview follow-up**  Why avoid LIMIT 1 to silence a duplicate error?

Without an explicit selection rule it hides ambiguity. Establish uniqueness or order by the true business priority with a deterministic tie break.

### Why can NOT IN lose every unmatched order?

**Syllabus**  NOT EXISTS · IN versus EXISTS · NOT IN and NULL behavior

If the inner set contains NULL, an unmatched value compared against the set may yield unknown rather than true after negation. WHERE discards unknown. Prefer NOT EXISTS with explicit equality and decide how to treat missing outer IDs separately. IN can be clear for a small non-null list. Performance depends on indexes and transformations, not the keyword alone.

**Interview follow-up**  What does 7 NOT IN (3,NULL) produce?

Unknown. Seven differs from three but the unknown element might match. No row passes that predicate alone.

### When does a CTE improve a trading query?

**Syllabus**  Derived tables · Common Table Expressions · Recursive CTEs · Query readability and performance

A derived table lives inside FROM. A common table expression gives a statement-local name to a relation. Separate raw delivery normalization, per-order totals and account reporting. MySQL can merge or materialize eligible expressions. Reuse and readability do not guarantee a cheaper plan.

~~~sql
WITH RECURSIVE steps(n) AS (
 SELECT 1 UNION ALL SELECT n+1 FROM steps WHERE n<4
)
SELECT n FROM steps ORDER BY n;
~~~

The anchor contributes 1. Each iteration reads the prior frontier and stops at 4. For an order tree replace the increment with a child join. Track visited IDs, bound depth, enforce account scope and size the anchor’s path type for later growth.

**Interview follow-up**  Why can a depth limit alone give an incorrect answer?

A cycle can repeat quantities before reaching the cap. Detect the cycle, report incomplete lineage and exclude invalid contributions.

### Quick revision

Choose scalar, membership, existence or a relation intentionally. Treat recursion as a bounded traversal.

### Solved practice

**Orders 1, 2 and 3 exist. The execution order IDs are 1 and NULL. Which result should a missing-fill report return?**

Hint — Compare NOT EXISTS with NOT IN.

**Solution**  For non-null orders return 2 and 3 using NOT EXISTS. Quarantine the execution without an order ID separately. NOT IN can incorrectly return no rows.

### Further reading

- [MySQL 8.0 / Common table expressions](https://dev.mysql.com/doc/refman/8.0/en/with.html)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-14-06"></a>

## 14.06  Window Functions

A window computes over related rows while retaining each input row. This is essential when you need the latest event, cumulative fill or a sequence break.

### How do you rank tied executions?

**Syllabus**  OVER · PARTITION BY · ORDER BY · ROW_NUMBER · RANK · DENSE_RANK

OVER defines a window. PARTITION BY restarts it per key. Its ORDER BY controls computation, while an outer ORDER BY controls presentation. For scores 10, 10, 8 descending, ROW_NUMBER gives 1, 2, 3, RANK gives 1, 1, 3 and DENSE_RANK gives 1, 1, 2. Supply a unique tie-breaker for choosing one winner. Adding that key to a rank intended to preserve economic ties would remove the ties.

**Interview follow-up**  Why filter row number in an outer query?

The WHERE of the same query block runs logically before window computation. Rank inside a derived table or CTE and filter outside.

### How can the final value equal the current value?

**Syllabus**  LAG · LEAD · FIRST_VALUE · LAST_VALUE · NTILE

LAG and LEAD look to neighboring rows in the ordered partition. FIRST_VALUE and LAST_VALUE use the frame. With ordering and the common default frame through the current peer group, LAST_VALUE can return the current value. Specify ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING for the true final value. NTILE(4) assigns near-equal row-count groups and can split ties. It is not a measured latency percentile.

~~~sql
SELECT order_id,event_id,kind,
 at_ms-LAG(at_ms) OVER(PARTITION BY order_id ORDER BY at_ms,event_id) AS step_ms,
 LAST_VALUE(kind) OVER(PARTITION BY order_id ORDER BY at_ms,event_id
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS final_kind
FROM order_events ORDER BY order_id,at_ms,event_id;
~~~

**Interview follow-up**  What does the first delay contain?

NULL. There is no prior observation. Use the known send timestamp for an initial latency if that is the intended boundary.

### How do ROWS and RANGE change a running total?

**Syllabus**  Running totals · Moving averages · Window frames · ROWS versus RANGE

ROWS counts physical ordered rows. RANGE groups by ordering values and can include all peers. For two fills of 40 and 60 at the same timestamp, a default peer-inclusive cumulative sum over time can show 100 on both. A deterministic ROWS frame over time and event ID shows 40 then 100. AVG over ROWS BETWEEN 2 PRECEDING AND CURRENT ROW uses up to three observations, not three minutes.

**Interview follow-up**  How do you avoid using later data in a replay?

Order by information available at the simulated cutoff and use a backward-looking frame. Late corrections must retain receipt times.

### How do you identify gaps and islands?

**Syllabus**  Latest record per group · Deduplication · Gaps and islands

Rank descending by authoritative sequence and a deterministic revision within each order to obtain current state. For duplicate deliveries, compare payloads before choosing a survivor. For gaps sort distinct observed sequences per direction and epoch. A difference above one defines a missing interval. For consecutive integer islands the difference between a unique sequence and ROW_NUMBER stays constant within an uninterrupted run.

**Interview follow-up**  What can an internal-gap query miss?

A missing prefix or suffix needs an independently known starting value and terminal high-water mark. A deliberate protocol gap fill changes interpretation.

### Quick revision

Choose the grain, partition, order, tie rule and frame explicitly. Equal timestamps do not imply a single event.

### Solved practice

**Observed unique sequences are 7, 8, 11, 12, 13. Find the islands and missing interval.**

Hint — Subtract ranks starting at one.

**Solution**  The differences are 6, 6, 8, 8, 8. The islands are 7–8 and 11–13, with 9–10 unobserved. Confirm session resets before requesting recovery.

**An order has fills of 5, 5 and 7. A join doubles each row. What do SUM and SUM(DISTINCT qty) show?**

Hint — Compare values with execution identities.

**Solution**  The joined sum is 34 and the distinct-quantity sum is 12. Both are wrong. Preserve the three scoped execution keys before joining or aggregate the child relation first. The expected quantity is 17.

### Five-stage interview · A running fill total jumps ahead

Try each question aloud before checking the reasoning. Related practice is in Project 16.

#### 1. Two fills share the same millisecond. Why might the first already show the full quantity?

A window ordered only by timestamp can group peers under a RANGE frame. A cumulative aggregate may then include both rows. I would define whether the report needs one value per timestamp or one value after each execution.

#### 2. For quantities 30 and 20 at time t followed by 10 at t+1, what are the two valid results?

A peer-inclusive total can show 50, 50, 60. With a unique event sequence ordering the 30 first, event-by-event totals are 30, 50, 60. If the source supplies no order among peers, a stable display tie-break cannot establish economic causality.

#### 3. What expression would you put in MySQL 8?

Use SUM(qty) OVER (PARTITION BY order_id ORDER BY event_time, event_seq ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW). Make the partition reflect the complete order identity. Use an outer ORDER BY as well when presenting the rows.

#### 4. A later allocation join doubles the cumulative figure. How do you isolate it?

Count rows and distinct execution keys at each join. Aggregate allocations to execution grain or calculate the window before joining. Two accounts per execution can multiply amounts even when no execution is duplicated at source. DISTINCT on quantity would also collapse legitimate equal fills.

#### 5. When would you replace the window with a stored projection?

Use a window for reproducible investigation over bounded history. A high-rate dashboard may need incremental state with an event watermark and a correction policy. Inspect the actual plan and sort footprint on realistic partitions. Periodically reconcile stored totals against an independent window query.

### Further reading

- [MySQL 8.0 / Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-14-07"></a>

## 14.07  String and Date Functions

A desk needs all orders from the local opening hour. Preserve identifiers and convert the bounds once, with the time zone and date stated.

### How can string cleanup change identity?

**Syllabus**  CONCAT · SUBSTRING · LENGTH · CHAR_LENGTH · TRIM · REPLACE · UPPER and LOWER · Pattern matching · Regular expressions

CONCAT builds display labels and in MySQL returns NULL if an input is NULL. SUBSTRING uses one-based positions for positive offsets. LENGTH counts bytes and CHAR_LENGTH characters. A multibyte character can occupy several bytes. TRIM removes boundary spaces by default, REPLACE substitutes matching substrings, and UPPER or LOWER can implement approved case normalization. Preserve raw values alongside normalized ones.

~~~sql
SELECT CONCAT('ord-',order_id) AS label,SUBSTRING(symbol,1,2) AS prefix,
 LENGTH(symbol) AS bytes_n,CHAR_LENGTH(symbol) AS chars_n
FROM orders WHERE REGEXP_LIKE(symbol,'^[A-Z]{3}$','c');
~~~

A constrained prefix LIKE can use an index more readily than an arbitrary regular expression. Match case and collation to the counterparty contract. Use parameters for supplied values.

**Character length versus wire length**  In a utf8mb4 column containing a single precomposed é, CHAR_LENGTH returns 1 and LENGTH returns 2 bytes. Check lengths before normalizing. The visually similar sequence of e plus a combining accent has a different representation. Retain raw client IDs and follow the agreed case and whitespace semantics before using TRIM or UPPER in matching.

**Interview follow-up**  Why might trimming a client ID merge orders?

Some profiles treat trailing characters or letter case as significant. Check comparison collation, data type and canonicalization policy before enforcing uniqueness.

### What is the difference between DATETIME and TIMESTAMP?

**Syllabus**  DATE · DATETIME · TIMESTAMP

DATE stores a calendar date. DATETIME stores calendar fields without automatic time-zone conversion. MySQL TIMESTAMP converts between session time zone and UTC and has a narrower range in 8.0. Set the session zone explicitly and declare required fractional precision such as DATETIME(6). Keep the original source offset, UTC instant and exchange business date when needed. A local wall time can be ambiguous during a fall-back hour.

**Interview follow-up**  Why can the same stored event display differently in two clients?

Sessions using different time zones render a TIMESTAMP differently. Compare session settings, type and a known UTC value before altering data.

### How should you filter an intraday interval?

**Syllabus**  DATE_ADD · DATE_SUB · DATEDIFF · TIMESTAMPDIFF · Date formatting · Time-zone conversion · Intraday trading windows

DATE_ADD and DATE_SUB shift calendar values. DATEDIFF counts date boundaries ignoring time of day, while TIMESTAMPDIFF returns whole specified units in end minus start order. DATE_FORMAT is useful for display. CONVERT_TZ with named zones requires populated time-zone tables and verified rules. Check its result for NULL. Compute both boundaries independently, then use an inclusive start and exclusive end on the indexed column.

~~~sql
SELECT DATEDIFF('2026-06-16 00:01','2026-06-15 23:59') AS days_n,
 TIMESTAMPDIFF(MINUTE,'2026-06-15 23:59','2026-06-16 00:01') AS minutes_n;
-- For an event table with UTC column received_at and supplied bounds
-- WHERE received_at >= ? AND received_at < ?
~~~

**A midnight boundary**  From 23:59:59 to 00:00:01 the next day, DATEDIFF(end,start) returns one calendar day but TIMESTAMPDIFF(SECOND,start,end) returns two seconds on the same time basis. For an intraday query convert the session boundaries once, then use event_time >= start AND event_time < end. Adjacent runs will not count a boundary event twice.

**Interview follow-up**  Why avoid applying DATE to each stored timestamp?

It can prevent ordinary range access, omit time-zone intent and mix calendar days with trading sessions. A suitable functional index is a separate design.

### Quick revision

Preserve raw identifiers and timestamps. Convert business windows to exact half-open intervals, then format for display.

### Solved practice

**The table stores microseconds. Is a filter ending at 15:59:59 inclusive enough for the 15:00 hour?**

Hint — Consider 15:59:59.500000.

**Solution**  It misses fractional events. Use at least 15:00:00 and strictly before 16:00:00 in the correct zone. The example above spans one date boundary but only two minutes.

### Further reading

- [MySQL 8.0 / Date and time functions](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)

---

<a id="ch-14-08"></a>

## 14.08  Advanced SQL

A reconciliation service must combine two sources, expose a stable reporting interface and avoid stretching a transaction over an entire export.

### What changes when you combine two result sets?

**Syllabus**  UNION · UNION ALL · Set operations · Views · Temporary tables

UNION ALL concatenates compatible rows and preserves multiplicity. UNION removes duplicates under the resulting type and collation. Specify columns explicitly, align units and retain a source label. INTERSECT returns common rows and EXCEPT the left-hand difference in MySQL 8.0.31 and later. For earlier 8.0 releases use existence predicates with explicit duplicate and NULL rules.

A view names a query and normally stores no independent result. A temporary table can hold a reusable intermediate set with indexes. It is session-scoped in MySQL, so connection pools must clear it before another borrower inherits the connection. Check underlying privileges or view security context.

**Interview follow-up**  When should two identical rows survive?

Two deliveries matter in a transport audit even if they represent one economic effect. Preserve both in the raw stream and collapse only in a validated business view.

### Where should transformation logic live?

**Syllabus**  Stored procedures · Functions · Triggers · Dynamic SQL concepts · Prepared statements

A procedure can coordinate statements and return results through CALL. A stored function returns a value in an expression. A trigger runs automatically for specified row changes and can enforce local audit rules, but hidden writes increase latency and complicate replay. Version and test each alongside its schema. Keep remote side effects outside the database transaction.

Static parameterized statements separate values from SQL text. For dynamic sort columns select from a hard-coded mapping, then bind data values. A placeholder cannot generally stand in for a column name. Keep credentials and sensitive bound values out of logs.

**Interview follow-up**  Why is a trigger a bad place to send an external confirmation?

A rollback cannot withdraw an already delivered notice. Commit an outbox record in the same transaction, then deliver with idempotency.

### How do you reshape and export millions of rows?

**Syllabus**  JSON data · Pivoting and unpivoting techniques · Pagination · Large dataset processing

Extract validated optional JSON fields using JSON_EXTRACT or the unquoting arrow operator in MySQL. Distinguish missing paths from explicit JSON nulls. Put frequently filtered fields into typed, indexed columns where appropriate. A pivot uses conditional aggregation. An unpivot can combine labeled columns with UNION ALL.

~~~sql
WITH totals AS (
 SELECT broker_id,
  SUM(CASE WHEN side='B' THEN qty ELSE 0 END) AS buys,
  SUM(CASE WHEN side='S' THEN qty ELSE 0 END) AS sells
 FROM orders GROUP BY broker_id)
SELECT broker_id,'buy' AS leg,buys AS units FROM totals
UNION ALL SELECT broker_id,'sell',sells FROM totals;
~~~

Use keyset pages with a stable cutoff, bounded batches, row and cash control totals, and a checkpoint only after durable writes. A high-water ID alone will not freeze updates to older rows. Use versioned facts or a consistent snapshot when required.

**Pivoting and unpivoting techniques**  For one row per symbol use SUM(CASE WHEN side='B' THEN qty ELSE 0 END) AS buys and an analogous expression for sells, grouped by symbol. To unpivot, select symbol, a literal side and its quantity from each column and combine with UNION ALL. Decide whether a missing side represents zero or unavailable evidence.

**Stable pagination**  For ascending event time and unique ID, request WHERE event_time > ? OR (event_time = ? AND eid > ?) ORDER BY event_time, eid LIMIT 100. Bind both time parameters to the previous final time. Add a fixed reporting cutoff or snapshot for consistent export. An index on the filter prefix and sort keys can avoid rescanning deep offsets.

**Interview follow-up**  What is the cost of one very long snapshot?

Earlier versions may need retention for the reader, delaying purge and increasing storage. Measure history growth and prefer an immutable export source when available.

### Quick revision

Choose set semantics deliberately. Keep query shape stable and separate database commit from external delivery.

### Solved practice

**Two feeds each contain E1 and a source-specific timestamp. Does UNION deduplicate the business event?**

Hint — Identify the full projected tuple.

**Solution**  No, the timestamps differ. Even if identical, UNION would lose transport evidence. Preserve source rows and group by a scoped execution key with payload validation.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [MySQL 8.0 / Common table expressions](https://dev.mysql.com/doc/refman/8.0/en/with.html)

---

<a id="ch-14-09"></a>

## 14.09  MySQL Architecture

For MySQL 8.0, distinguish server-layer query processing from the storage engine’s concurrency and durability mechanisms.

### Where does a slow SELECT spend time?

**Syllabus**  Use MySQL 8.0 as the practical baseline. · Client-server architecture · Connection handling · SQL parser · Optimizer · Execution engine · Storage engines · InnoDB

The client borrows or creates a connection, authenticates and establishes session settings. The server parses SQL, resolves objects and checks privileges. The optimizer estimates cardinalities, chooses join order and access methods, and the executor requests rows from a storage engine. InnoDB supplies transactional data and indexes. The server can aggregate, sort and stream results. Slow client consumption can extend observed duration.

**Query path**  Pool checkout → Session → Parse and resolve → Optimize → Execute → InnoDB pages → Return rows

Measure pool wait, server execution, transfer and client decoding separately. An execution plan cannot reveal a five-second queue before the server receives the query.

**Interview follow-up**  What does changing a connection pool size affect?

It can reduce local waiting but increase concurrent work, memory, lock contention and database saturation. Check both sides.

### Why can the same plan have different timings?

**Syllabus**  Buffer pool · Data pages

InnoDB caches index and data pages in its buffer pool. An index traversal requires logical page accesses. Warm pages may be served from memory while a cold run needs storage reads. A dirty page differs from its persistent copy and will be written later. Broad scans can pressure the working set. Read-ahead, checkpoint writes and concurrent jobs influence observed latency.

**Interview follow-up**  Can a 99.9% hit rate coexist with slow trades?

Yes. A small fraction of expensive misses concentrated on the critical path can dominate tail latency. Check per-query reads, lock waits and storage queues.

### What survives a crash after COMMIT?

**Syllabus**  Redo logs · Undo logs · Binary logs · Checkpoints · Crash recovery

Write-ahead redo describes page changes and lets recovery replay changes not yet reflected in data files. Undo preserves earlier versions for consistent reads and rollback. The server binary log records changes for replication and point-in-time recovery. A checkpoint advances the point from which redo must be retained. Dirty-page flushing can lag transaction commit.

On recovery InnoDB applies required redo and rolls back unfinished work using undo. Local durability depends on redo flushing and the storage stack. Binary log synchronization matters for replicated recovery. If the server commits but the reply is lost, reconnect and look up the durable business key before retrying.

**Interview follow-up**  Why is the binary log insufficient by itself?

Point-in-time recovery needs a consistent base backup and a complete ordered log chain from that position. Binary logs do not substitute for InnoDB’s local crash recovery structures.

### Quick revision

Separate the query path, buffer pool, redo, undo and replication history. A lost reply leaves commit status uncertain.

### Solved practice

**An insert reached COMMIT but the client timed out. The replica does not show it. Can you reinsert?**

Hint — Identify the authoritative read and deduplication key.

**Solution**  No reliable absence has been established. Query the current writer using the request key, verify payload and retry through a unique constraint only under the agreed idempotency contract.

### Further reading

- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)
- [MySQL 8.0 — Consistent nonlocking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)

---

<a id="ch-14-10"></a>

## 14.10  Indexes

Design for a precise query. A desk repeatedly retrieves the latest events of one order. An index that works for this query may do little for a search across all orders.

### Why does InnoDB primary key width matter?

**Syllabus**  Primary indexes · Secondary indexes · Clustered indexes · Nonclustered index concepts · B+ trees · Hash index concepts

InnoDB clusters row data in the primary-key index when one is defined. Its B+ tree branches route a search and ordered leaf records support ranges. Secondary index entries contain the secondary columns and the primary-key value used to fetch the row. A wide primary key increases other indexes too. Without a declared primary key InnoDB chooses a suitable unique non-null index or an internal identifier.

A nonclustered lookup may need another traversal. A hash structure can accelerate equality but has no inherent sorted range traversal. InnoDB’s adaptive hash behavior is internal and differs from explicitly declaring a general hash index for an InnoDB table.

**Interview follow-up**  Why avoid a random large key for a hot clustered table?

It can spread inserts and increase page splits and secondary storage. An increasing surrogate can improve locality but concentrate writes. Keep a unique business constraint either way.

### How would you order a composite index?

**Syllabus**  Composite indexes · Covering indexes · Unique indexes · Index selectivity · Cardinality · Leftmost prefix rule

For WHERE order_id=? AND at_ms>=? ORDER BY at_ms,event_id, the fixture index (order_id,at_ms,event_id) starts with equality and then an ordered time range with a tie-breaker. It supports leftmost prefixes, but a time-only search generally cannot perform the same direct seek. A covering index contains all data needed for a query. Adding kind may avoid clustered lookups but increases writes.

Cardinality measures distinct values. Selectivity describes how much of the table a predicate keeps. A unique index enforces nonduplicate keys with MySQL’s NULL semantics. Make all required deduplication key parts NOT NULL. Consider skew, such as one account responsible for half the events.

**Interview follow-up**  Does a range make every later index column useless?

No. Later parts can still help filtering, coverage or ordering even when they cannot narrow a contiguous lookup interval.

### When is an index a net loss?

**Syllabus**  Index condition pushdown · Index maintenance cost · Situations where indexes are ineffective

Index condition pushdown lets eligible predicates on index columns be evaluated by the storage engine before full row retrieval. It cannot recover a missing selective access path. Functions on columns, mismatched conversions, leading wildcard searches or predicates matching most of a small table may favor scans. Indexes consume page cache and increase insert, update, logging and maintenance costs.

~~~sql
EXPLAIN SELECT at_ms,event_id FROM order_events
WHERE order_id=101 AND at_ms>=4 ORDER BY at_ms,event_id;
~~~

**Interview follow-up**  Should a small fixture be forced to use the proposed index?

No. Its scan may be cheaper. Validate estimates and actual work on representative data, including the hottest key.

### Quick revision

Start from equality, range, ordering and projection. Compare saved lookups against write amplification.

### Solved practice

**The only index is (account_id,symbol,at_ms). Can it efficiently return all symbols of one account sorted globally by time?**

Hint — Look at the order inside that account.

**Solution**  Rows are ordered by symbol before time. The account prefix helps filtering but a global time sort may remain. Test (account_id,at_ms) for this workload.

### Further reading

- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)
- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)

---

<a id="ch-14-11"></a>

## 14.11  Transactions and Locking

One execution must change a position once even if two workers receive it. Separate transactional boundaries from what concurrent sessions can observe.

### What belongs inside the unit of work?

**Syllabus**  ACID · Autocommit · BEGIN · COMMIT · ROLLBACK · SAVEPOINT

Atomicity keeps local effects together, consistency preserves defined invariants, isolation constrains concurrent observations and durability covers committed effects under stated failure assumptions. With autocommit enabled, standalone statements normally commit independently. BEGIN or START TRANSACTION groups statements. SAVEPOINT permits partial rollback of selected changes, while COMMIT and ROLLBACK end the unit. A savepoint does not make a partial outcome durable.

~~~sql
START TRANSACTION;
SAVEPOINT before_test;
UPDATE positions SET qty=qty-20 WHERE account_id=7 AND symbol='ALD';
ROLLBACK TO SAVEPOINT before_test;
SELECT qty FROM positions WHERE account_id=7 AND symbol='ALD';
ROLLBACK;
~~~

The fixture returns 820. In production insert the unique economic event and update the position in the same transaction. Do not apply the update when the event insert conflicts.

**ACID applied to a fill**  Atomicity ties ledger and position changes together. Consistency depends on constraints and rules such as valid quantity. Isolation controls interactions with concurrent fills. Durability concerns survival after successful commit under the configured storage guarantees. A successful local commit still leaves an external message delivery problem.

**Interview follow-up**  Why roll back explicitly after a statement error?

Some errors roll back only the statement. Leaving a transaction open may retain locks or allow a later borrower to commit unintended changes.

### Which anomalies can a second reader observe?

**Syllabus**  Isolation levels · Dirty reads · Nonrepeatable reads · Phantom reads · MVCC

A dirty read sees an uncommitted value. A nonrepeatable read sees a changed row on a second read. A phantom changes the membership of a predicate result. InnoDB multi-version concurrency control (MVCC) uses earlier versions to serve consistent reads without ordinary shared row locks.

| Isolation | Important InnoDB behavior |
|---|---|
| READ UNCOMMITTED | Can expose uncommitted changes |
| READ COMMITTED | Each ordinary consistent read obtains a fresh snapshot |
| REPEATABLE READ | Ordinary consistent reads normally share the first snapshot. Locking reads can see newer rows |
| SERIALIZABLE | Stronger coordination. Plain reads can become shared locking reads when autocommit is disabled |

With two sessions A reads 820, B commits 800, A reads again. Under READ COMMITTED expect 800. Under REPEATABLE READ a second ordinary consistent read in the same transaction ordinarily still sees 820. Mixing snapshot and current locking reads can surprise a reconciliation job.

**Interview follow-up**  Does a repeatable snapshot enforce a portfolio limit across two independently updated rows?

No. Concurrent decisions can read the same total then modify disjoint rows. Protect a shared guard row or use an appropriate serializable transaction with retries.

### Why might an insert wait when its key does not exist?

**Syllabus**  Row locks · Table locks · Shared locks · Exclusive locks · Gap locks · Next-key locks

InnoDB row locks are locks on index records. Shared locks allow compatible readers, exclusive locks protect writes. Intention locks at table level coordinate row and table locking. A gap lock protects an interval against insertion. A next-key lock combines an index record and its preceding gap. Under REPEATABLE READ a locking range scan can block inserts in scanned intervals. An exact lookup of an existing unique key normally needs only a record lock.

READ COMMITTED reduces gap locking for many searches, with exceptions including foreign-key and duplicate checks. A poor index can enlarge the lock footprint dramatically. Verify access path and actual locks instead of inferring from returned rows.

**Interview follow-up**  Does a plain snapshot SELECT take the same locks as FOR UPDATE?

Generally no at ordinary consistent-read levels. A locking read requests current rows and retains relevant locks within the transaction.

### What do you do about repeated deadlocks?

**Syllabus**  Lock waits · Deadlocks · Deadlock investigation

A waits for B’s lock while B waits for A’s lock. With detection enabled InnoDB can choose a victim and roll it back. Capture the latest deadlock section in SHOW ENGINE INNODB STATUS and live waits in performance_schema.data_lock_waits with authorized access. Compare statements, index ranges, lock order and transaction age. A long one-way wait can time out without a cycle.

Acquire keys consistently, shorten transactions, move external calls outside locks and index search predicates. Retry the entire aborted operation with the same business identity and a small bounded delay. A lock wait timeout can undo just the failing statement by default, so reset the transaction before a whole-unit retry.

**Interview follow-up**  When should retries stop?

On a permanent constraint or data error, exhausted deadline, repeated contention incident or unresolved external effect. Preserve request identity for investigation.

### Quick revision

Name isolation, read type, index footprint and error semantics. Transactional safety still needs a business key.

### Solved practice

**A locks account 7 then 8. B locks 8 then 7. A deadlock victim has already sent an email. What can be retried?**

Hint — Separate committed state from external effects.

**Solution**  The database unit can be retried after rollback using one key and sorted lock order. The email may already exist. Reconcile it and move delivery to a deduplicated post-commit worker.

### Further reading

- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 — Consistent nonlocking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)

---

<a id="ch-14-12"></a>

## 14.12  Query Optimization

A report once took 80 ms and now takes 12 seconds for a large client. Capture one representative slow parameter set and a comparable normal one.

### How do you read a plan without mistaking estimates for facts?

**Syllabus**  EXPLAIN · EXPLAIN ANALYZE · Execution plans · Full table scans · Index scans · Join strategies

EXPLAIN describes the chosen plan and estimated work. EXPLAIN ANALYZE, available from MySQL 8.0.18, executes the supported statement and reports measured iterator behavior. Use it only for reviewed, bounded tests on an appropriate environment. Compare estimated and actual rows, loops and timings. A child returning 500 rows per loop for 2,000 loops can process about a million rows.

A full scan reads the table, an index scan traverses index entries and a range scan restricts a key interval. Nested loops repeatedly probe an inner input. A hash join builds a hash table and probes matches for eligible plans. Look for the earliest cardinality error, a large inner loop or an expensive sort. Parent iterator times include descendants.

**Interview follow-up**  Why avoid running an unbounded EXPLAIN ANALYZE during an incident?

It performs real work and can worsen the outage. Start with existing metrics and plain EXPLAIN, then reproduce safely.

### What makes a predicate sargable?

**Syllabus**  Temporary tables · Filesort · Sargable predicates

A search-argument-friendly predicate lets an index locate the relevant range. Rewrite DATE(received_at)=? as a half-open timestamp range in the correct time zone. Align types and collation. Restrict projection. An internal temporary table can support grouping or distinct processing. Filesort means an extra sorting operation and may run in memory. Check spills and examined rows before changing memory settings.

~~~sql
EXPLAIN SELECT event_id,at_ms FROM order_events
WHERE order_id=102 AND at_ms>=100 AND at_ms<300
ORDER BY at_ms,event_id LIMIT 50;
~~~

**Interview follow-up**  Why might LIMIT 50 still examine millions of rows?

A plan may need to filter or sort a large candidate population before identifying the first 50. Check order-compatible access and rows examined.

### How would you prove an optimization is safe?

**Syllabus**  Slow query log · Statistics · Query rewriting · Performance measurement · Safe production query practices

Compare slow-log or statement digest timings, rows examined, lock time and request rate. Protect sensitive parameters. Stale statistics, skew and changed data distributions can alter estimates. Test a rewritten query and any approved statistics or index change against representative input. Compare row identities, multiplicity, timestamps and amounts before comparing p50, p99, CPU and write cost.

Use read-only credentials, bounded windows, statement deadlines and a suitable replica when freshness permits. Limit concurrency, avoid uncontrolled fan-out and document rollback. Recheck performance after the next market-open burst.

**Interview follow-up**  What if a report becomes faster but drops unfilled orders?

Reject the change. A misplaced predicate may have null-rejected a left join. A faster answer to the wrong population is a correctness failure.

### Quick revision

Estimate work, measure it safely, preserve result semantics and check costs on competing traffic.

### Solved practice

**Estimated inner rows are 2 and actual rows are 200 for each of 5,000 loops. Quantify the discrepancy.**

Hint — Multiply rows by loops.

**Solution**  Estimated work is 10,000 rows versus about 1,000,000 actual, a factor of 100. Check skew, selectivity, join grain and available indexes.

### Further reading

- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)

---

<a id="ch-14-13"></a>

## 14.13  MySQL Administration Fundamentals

After a failover the reporting pool saturates and one order appears to vanish. Follow the connection, the replication position and the recovery point separately.

### What should you check before increasing max_connections?

**Syllabus**  Users · Roles · Privileges · Connections · Connection pools · Maximum connections · Process list

A MySQL account includes user and host context. Roles bundle privileges, and active roles determine effective permissions. Use separate identities for read-only support, migrations and order writes. Require protected transport and managed credentials. Compare pool checkout latency, active and idle counts, leaked transactions and server process list under approved visibility.

Ten instances with pools of 30 permit 300 sessions before reporting, failover overlap and administrative reserve. A 250-session budget cannot support that worst case. More connections can increase memory and lock contention. Bound checkout, reset session state, roll back unfinished work and discard broken connections.

**Interview follow-up**  What distinguishes pool starvation from slow SQL?

Time the checkout separately. High checkout delay with fast measured query time suggests held or leaked connections, a small cap or blocked return paths.

### Can you treat a replica miss as proof of no trade?

**Syllabus**  Replication · Replication lag · Read replicas

A source commits changes, its binary log reaches a replica, then an applier makes them visible. An asynchronous replica can lag or stop. A lag-seconds metric alone can mislead during idle or disconnected periods. Check receiver and applier state, error history and executed log positions or GTIDs against a known write.

Serve stale-tolerant reports on replicas with freshness labels. Route critical read-after-write checks to the authoritative writer or wait for the required position under a deadline. Isolate the former writer before promotion to avoid split ownership.

**Interview follow-up**  Could a promoted replica still lack an acknowledged write?

Yes under some replication and durability contracts. Bound the uncertain interval and reconcile authoritative logs, external acknowledgements and idempotency keys before accepting resubmissions.

### How do you prove recovery capability?

**Syllabus**  Backup and restore · Point-in-time recovery concepts · Failover · Database monitoring

Recovery point objective (RPO) bounds acceptable data loss and recovery time objective (RTO) bounds interruption. Restore a consistent backup into an isolated target. Replay the complete binary-log chain from its recorded position up to a verified transaction boundary before the bad change. Validate constraints, balances, execution identities and required later legitimate events. A replica can reproduce the erroneous delete and is insufficient as the sole backup.

Practice promotion, writer fencing, connection renewal and rollback. Monitor error rates, pool wait, deadlocks, storage, replica lag and last successfully tested backup. Record actual recovery time and the independently verified last durable business event.

**Interview follow-up**  What if valid fills arrived after the unwanted change?

A point-in-time restore alone loses them. Identify affected rows and replay approved later events or perform a controlled selective repair with deduplication and external reconciliation.

### Quick revision

Budget sessions globally. Make replica freshness explicit and prove recovery by restoring and reconciling.

### Solved practice

**Eight app instances use 20 connections each. During a rolling release four old instances overlap. Reporting needs 25 and emergency reserve is 15. Required budget?**

Hint — Compute the peak simultaneous instance count.

**Solution**  Twelve times 20 plus 25 plus 15 gives 280. Under a 250 limit reduce concurrency or overlap and verify checkout deadlines under load.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)
- [MySQL 8.0 — Consistent nonlocking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)

---

<a id="ch-14-14"></a>

## 14.14  Trading Database Practice

Download trading.sql below. Use an empty disposable schema in MySQL 8.0, or pipe it into a new in-memory SQLite database with the sqlite3 command below. The file creates 15 related tables, inserts fictional data, defines three views and runs 16 read-only investigations.

### How do you set the grain of the trading database?

**Syllabus**  Use a fictional trading database for these tables. · clients · accounts · instruments · brokers · orders

A client owns accounts. An order belongs to one account, instrument and broker. Orders 101 and 102 trade ALD in opposite directions. Orders 103 and 104 trade BRK. All prices and fees are integer US cents for one day. The BRK source code also denotes the broker feed in a separate column. Timestamps are elapsed milliseconds from 14:30 UTC. Order 101 requests 1,000 shares at an arrival reference of $25.

**Core relationships**  Client → Account → Order with broker and instrument → Events and fills → Allocations → Settlement receipts

**Interview follow-up**  What is simplified by the one-day fixture?

Execution IDs are globally comparable within this example. Production keys need the issuer, business date, account or session scope guaranteed by counterparties.

### Why preserve both deliveries and independently computed positions?

**Syllabus**  order_events · executions · allocations · positions · market_prices

order_events records status history. executions retains physical deliveries from both sources. The fixture has identical replays within a source, so the fills view selects distinct complete economic rows. Q01 identifies conflicts that invalidate that assumption. A real intake would quarantine those cases before calculating anything. own_fills contains only OMS effects. Allocations split quantities across beneficiaries and positions represent a separately supplied snapshot at the same cutoff. Market prices form a history with one selected mark per symbol.

**Interview follow-up**  Why is exec_id not unique on raw deliveries?

The same economic trade can arrive more than once and from different sources. A separate canonical execution table would let allocation and fee records reference validated business effects.

### What can you reproduce from one clean run?

**Syllabus**  fix_messages · sessions · commissions · settlements · incidents

Session 1 has an internal inbound gap and a replay. Session 2 is contiguous. Commissions attach once per execution. Settlements measure delivered share magnitudes per allocation. Incident tickets can repeat for an order. Sum these branches separately. The fixture assumes no corrections, short borrow charges, opening holdings, crossed currencies or session resets. These restrictions make the expected answers auditable.

~~~bash
sqlite3 :memory: < trading.sql
~~~

For MySQL choose an empty training schema and execute the file with its SQL client. The script intentionally creates objects without dropping existing tables. Run once per empty database. The portable queries use the common SQL subset. Storage behavior, locking and plans in the earlier lessons refer specifically to MySQL. Work through the next lesson one query at a time.

**Practice file**  trading.sql

~~~sql
-- Standalone practice in a NEW, empty training schema. MySQL 8.0 or SQLite 3.25+.
-- One USD trading day. Prices and fees in cents. Times in ms since 14:30 UTC.
-- IDs are global ONLY within this closed one-day example.
CREATE TABLE clients (client_id INT PRIMARY KEY, label VARCHAR(20) NOT NULL);
CREATE TABLE accounts (account_id INT PRIMARY KEY, client_id INT NOT NULL,
  FOREIGN KEY (client_id) REFERENCES clients(client_id));
CREATE TABLE instruments (symbol VARCHAR(8) PRIMARY KEY, currency CHAR(3) NOT NULL);
CREATE TABLE brokers (broker_id INT PRIMARY KEY, label VARCHAR(20) NOT NULL);
CREATE TABLE orders (order_id INT PRIMARY KEY, account_id INT NOT NULL,
  symbol VARCHAR(8) NOT NULL, broker_id INT NOT NULL, side CHAR(1) NOT NULL,
  qty INT NOT NULL, arrival_cents INT NOT NULL, sent_ms INT NOT NULL,
  trade_day DATE NOT NULL,
  FOREIGN KEY (account_id) REFERENCES accounts(account_id),
  FOREIGN KEY (symbol) REFERENCES instruments(symbol),
  FOREIGN KEY (broker_id) REFERENCES brokers(broker_id));
CREATE TABLE order_events (event_id INT PRIMARY KEY, order_id INT NOT NULL,
  kind VARCHAR(12) NOT NULL, at_ms INT NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(order_id));
CREATE INDEX events_by_order ON order_events(order_id,at_ms,event_id);
CREATE TABLE executions (delivery_id INT PRIMARY KEY, src VARCHAR(8) NOT NULL,
  exec_id VARCHAR(8) NOT NULL, order_id INT NOT NULL, qty INT NOT NULL,
  px_cents INT NOT NULL, FOREIGN KEY (order_id) REFERENCES orders(order_id));
CREATE TABLE allocations (allocation_id INT PRIMARY KEY, exec_id VARCHAR(8) NOT NULL,
  account_id INT NOT NULL, qty INT NOT NULL, FOREIGN KEY (account_id) REFERENCES accounts(account_id));
CREATE TABLE positions (account_id INT, symbol VARCHAR(8), qty INT NOT NULL,
  PRIMARY KEY(account_id,symbol), FOREIGN KEY(account_id) REFERENCES accounts(account_id),
  FOREIGN KEY(symbol) REFERENCES instruments(symbol));
CREATE TABLE market_prices (symbol VARCHAR(8), at_ms INT, px_cents INT NOT NULL,
  PRIMARY KEY(symbol,at_ms), FOREIGN KEY(symbol) REFERENCES instruments(symbol));
CREATE TABLE sessions (session_id INT PRIMARY KEY, broker_id INT NOT NULL,
  FOREIGN KEY(broker_id) REFERENCES brokers(broker_id));
CREATE TABLE fix_messages (msg_id INT PRIMARY KEY, session_id INT NOT NULL,
  seq_no INT NOT NULL, kind VARCHAR(4) NOT NULL, FOREIGN KEY(session_id) REFERENCES sessions(session_id));
CREATE TABLE commissions (exec_id VARCHAR(8) PRIMARY KEY, fee_cents INT NOT NULL);
CREATE TABLE settlements (instruction_id INT PRIMARY KEY, allocation_id INT NOT NULL,
  delivered INT NOT NULL, FOREIGN KEY(allocation_id) REFERENCES allocations(allocation_id));
CREATE TABLE incidents (ticket INT PRIMARY KEY, order_id INT NOT NULL, kind VARCHAR(30),
  FOREIGN KEY(order_id) REFERENCES orders(order_id));
INSERT INTO clients VALUES (1,'Cedar');
INSERT INTO accounts VALUES (7,1);
INSERT INTO instruments VALUES ('ALD','USD'),('BRK','USD');
INSERT INTO brokers VALUES (1,'Oak'),(2,'Elm');
INSERT INTO orders VALUES
 (101,7,'ALD',1,'B',1000,2500,0,'2026-06-15'),
 (102,7,'ALD',2,'S',500,2520,100,'2026-06-15'),
 (103,7,'BRK',1,'B',200,1000,200,'2026-06-15'),
 (104,7,'BRK',2,'B',100,1000,300,'2026-06-15');
INSERT INTO order_events VALUES
 (1,101,'SENT',0),(2,101,'ACK',4),(3,101,'PARTIAL',10),(4,101,'FILLED',12),
 (5,102,'SENT',100),(6,102,'ACK',250),(7,102,'PARTIAL',260),
 (8,103,'SENT',200),(9,104,'SENT',300),(10,104,'ACK',305),(11,104,'FILLED',308);
INSERT INTO executions VALUES
 (1,'OMS','E1',101,400,2495),(2,'OMS','E2',101,600,2500),
 (3,'OMS','E2',101,600,2500),(4,'OMS','E3',102,200,2515),
 (5,'OMS','E4',104,100,1000),(6,'BRK','E1',101,400,2495),
 (7,'BRK','E2',101,600,2500),(8,'BRK','E3',102,180,2515),
 (9,'BRK','E5',102,20,2515);
INSERT INTO allocations VALUES (1,'E1',7,400),(2,'E2',7,600),(3,'E3',7,200),(4,'E4',7,100);
INSERT INTO positions VALUES (7,'ALD',820),(7,'BRK',100);
INSERT INTO market_prices VALUES ('ALD',500,2510),('ALD',1000,2530),('BRK',1000,990);
INSERT INTO sessions VALUES (1,1),(2,2);
INSERT INTO fix_messages VALUES (1,1,40,'0'),(2,1,42,'8'),(3,1,42,'8'),(4,2,7,'0'),(5,2,8,'8');
INSERT INTO commissions VALUES ('E1',40),('E2',60),('E3',20),('E4',10);
INSERT INTO settlements VALUES (71,1,400),(72,2,500),(73,3,200),(74,4,100);
INSERT INTO incidents VALUES (1,103,'NO_ACK'),(2,102,'DELAY'),(3,102,'MISMATCH');
-- Fixture has exact replays only within a source. Stop on conflicting keys before these views.
CREATE VIEW fills AS
 SELECT DISTINCT src,exec_id,order_id,qty,px_cents FROM executions;
CREATE VIEW own_fills AS SELECT * FROM fills WHERE src='OMS';
CREATE VIEW last_state AS
 SELECT order_id,kind,at_ms FROM
 (SELECT e.*,ROW_NUMBER() OVER(PARTITION BY order_id ORDER BY at_ms DESC,event_id DESC) AS rn
  FROM order_events e) ranked WHERE rn=1;

-- Q01 Duplicate deliveries and distinct economic payloads
SELECT src,exec_id,COUNT(*) AS deliveries,
 CASE WHEN MIN(qty)<>MAX(qty) OR MIN(px_cents)<>MAX(px_cents)
 OR MIN(order_id)<>MAX(order_id) THEN 'CONFLICT' ELSE 'REPLAY' END AS verdict
FROM executions GROUP BY src,exec_id HAVING COUNT(*)>1;
-- Q02 Missing on either side
SELECT a.src AS present_in,a.exec_id FROM fills a
WHERE NOT EXISTS (SELECT 1 FROM fills b WHERE b.src<>a.src AND b.exec_id=a.exec_id)
ORDER BY a.exec_id;
-- Q03 Weighted execution price in dollars
SELECT order_id,ROUND(SUM(qty*px_cents)/NULLIF(100.0*SUM(qty),0),4) AS avg_usd
FROM own_fills GROUP BY order_id ORDER BY order_id;
-- Q04 Partials with a working state
SELECT o.order_id,SUM(f.qty) AS filled FROM orders o
JOIN own_fills f ON f.order_id=o.order_id JOIN last_state s ON s.order_id=o.order_id
WHERE s.kind IN ('ACK','PARTIAL') GROUP BY o.order_id,o.qty
HAVING SUM(f.qty)>0 AND SUM(f.qty)<o.qty;
-- Q05 Unexecuted amount including uncertain sent requests
SELECT o.order_id,o.qty-COALESCE(SUM(f.qty),0) AS unexecuted
FROM orders o LEFT JOIN own_fills f ON o.order_id=f.order_id
GROUP BY o.order_id,o.qty ORDER BY o.order_id;
-- Q06 No explicit acknowledgement
SELECT o.order_id FROM orders o WHERE NOT EXISTS
 (SELECT 1 FROM order_events e WHERE e.order_id=o.order_id AND e.kind='ACK');
-- Q07 Latest state with deterministic tie break
SELECT order_id,kind,at_ms FROM last_state ORDER BY order_id;
-- Q08 Reconciliation by the union of business keys
WITH ids AS (SELECT exec_id FROM own_fills UNION SELECT exec_id FROM fills WHERE src='BRK')
SELECT i.exec_id,a.qty AS local_qty,b.qty AS broker_qty FROM ids i
LEFT JOIN own_fills a ON a.exec_id=i.exec_id
LEFT JOIN fills b ON b.exec_id=i.exec_id AND b.src='BRK'
WHERE a.exec_id IS NULL OR b.exec_id IS NULL OR a.qty<>b.qty
 OR a.order_id<>b.order_id OR a.px_cents<>b.px_cents ORDER BY i.exec_id;
-- Q09 Internal gaps in observed unique inbound numbers, one epoch
WITH nums AS (SELECT DISTINCT session_id,seq_no FROM fix_messages),
lagged AS (SELECT session_id,seq_no,LAG(seq_no) OVER
 (PARTITION BY session_id ORDER BY seq_no) AS prev_seq FROM nums)
SELECT session_id,prev_seq+1 AS gap_start,seq_no-1 AS gap_end
FROM lagged WHERE seq_no>prev_seq+1;
-- Q10 Daily gross shares by symbol
SELECT o.trade_day,o.symbol,SUM(f.qty) AS shares FROM own_fills f
JOIN orders o ON o.order_id=f.order_id GROUP BY o.trade_day,o.symbol ORDER BY o.symbol;
-- Q11 Arrival shortfall in bps, lower is better, excluding fees
WITH costs AS (SELECT o.broker_id,
 10000.0*SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)*f.qty*(f.px_cents-o.arrival_cents))
 /NULLIF(SUM(f.qty*o.arrival_cents),0) AS bps
 FROM own_fills f JOIN orders o ON f.order_id=o.order_id GROUP BY o.broker_id)
SELECT broker_id,ROUND(bps,3) AS cost_bps,DENSE_RANK() OVER(ORDER BY bps) AS place_no
FROM costs ORDER BY place_no,broker_id;
-- Q12 Net mark-to-market in cents, zero opening holdings
WITH marks AS (SELECT m.*,ROW_NUMBER() OVER(PARTITION BY symbol ORDER BY at_ms DESC) AS rn
 FROM market_prices m WHERE at_ms<=1000)
SELECT o.symbol,SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)
 *f.qty*(m.px_cents-f.px_cents)-c.fee_cents) AS net_cents
FROM own_fills f JOIN orders o ON f.order_id=o.order_id
JOIN marks m ON m.symbol=o.symbol AND m.rn=1
JOIN commissions c ON c.exec_id=f.exec_id GROUP BY o.symbol ORDER BY o.symbol;
-- Q13 First ACK over 50 ms
SELECT o.order_id,MIN(e.at_ms)-o.sent_ms AS delay_ms
FROM orders o JOIN order_events e ON o.order_id=e.order_id AND e.kind='ACK'
GROUP BY o.order_id,o.sent_ms HAVING MIN(e.at_ms)-o.sent_ms>50;
-- Q14 Nonterminal orders quiet over 700 ms at t=1000
SELECT order_id,kind,1000-at_ms AS age_ms FROM last_state
WHERE kind IN ('SENT','ACK','PARTIAL') AND at_ms<300 ORDER BY order_id;
-- Q15 Signed position breaks across both key sets
WITH calc AS (SELECT o.account_id,o.symbol,
 SUM(CASE WHEN o.side='B' THEN f.qty ELSE -f.qty END) AS net
 FROM orders o JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id,o.symbol),
keys_all AS (SELECT account_id,symbol FROM calc UNION SELECT account_id,symbol FROM positions)
SELECT k.account_id,k.symbol,a.net,p.qty FROM keys_all k
LEFT JOIN calc a ON a.account_id=k.account_id AND a.symbol=k.symbol
LEFT JOIN positions p ON p.account_id=k.account_id AND p.symbol=k.symbol
WHERE a.net IS NULL OR p.qty IS NULL OR a.net<>p.qty;
-- Q16 Account report across independent grains
WITH trades AS (SELECT o.account_id,SUM(f.qty) AS gross_qty FROM orders o
 JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id),
issues AS (SELECT o.account_id,COUNT(*) AS tickets FROM orders o
 JOIN incidents i ON i.order_id=o.order_id GROUP BY o.account_id),
delivery AS (SELECT a.account_id,SUM(a.qty-COALESCE(x.done,0)) AS remaining
 FROM allocations a LEFT JOIN
 (SELECT allocation_id,SUM(delivered) AS done FROM settlements GROUP BY allocation_id) x
 ON x.allocation_id=a.allocation_id GROUP BY a.account_id)
SELECT c.label,b.account_id,t.gross_qty,i.tickets,d.remaining FROM accounts b
JOIN clients c ON b.client_id=c.client_id LEFT JOIN trades t ON t.account_id=b.account_id
LEFT JOIN issues i ON i.account_id=b.account_id LEFT JOIN delivery d ON d.account_id=b.account_id;
~~~

**Interview follow-up**  Which rows would you validate before trusting profit?

Check one agreed economic effect per key, order side, one complete fee per effect, one eligible mark per symbol and opening inventory. Missing rows can silently fall out of inner joins.

### Quick revision

Define units, source scope, business key, cutoff and one-to-many relationships before interpreting reports.

### Solved practice

**Count raw and canonical OMS records. What quantity would a naive raw sum produce?**

Hint — E2 appears twice at 600 shares.

**Solution**  Five deliveries represent four trades. Gross raw quantity is 1,900 versus 1,300 canonical. The duplicated $25 fill inflates consideration by $15,000.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)
- [MySQL 8.0 / JOIN](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-14-lab"></a>

## 14.lab  Sixteen trading database investigations

Use the database in 14.14. Each worked query uses the same fixed cutoff. For an independent attempt open Exercises first, write your SQL and compare output before checking the reasoning.

### Which delivery is duplicated within its source?

**Syllabus**  Find duplicate executions.

Group before deduplicating. Compare every economic field to distinguish a replay from a conflict.

~~~sql
SELECT src,exec_id,COUNT(*) AS deliveries,
 CASE WHEN MIN(qty)<>MAX(qty) OR MIN(px_cents)<>MAX(px_cents)
 OR MIN(order_id)<>MAX(order_id) THEN 'CONFLICT' ELSE 'REPLAY' END AS verdict
FROM executions GROUP BY src,exec_id HAVING COUNT(*)>1;
~~~

| src | exec_id | deliveries | verdict |
|---|---|---|---|
| OMS | E2 | 2 | REPLAY |

E2 has two OMS deliveries with identical order, quantity and price. Count the delivery twice in transport metrics and its economic effect once.

**Interview follow-up**  What if one copy has a different price?

Quarantine the conflict and inspect corrections. A first-row or last-row rule can misstate profit.

### Which trade IDs are present on only one ledger?

**Syllabus**  Identify missing trades.

Use a symmetric existence test. The exercise has exactly two sources.

~~~sql
SELECT a.src AS present_in,a.exec_id FROM fills a
WHERE NOT EXISTS (SELECT 1 FROM fills b WHERE b.src<>a.src AND b.exec_id=a.exec_id)
ORDER BY a.exec_id;
~~~

| present_in | exec_id |
|---|---|
| OMS | E4 |
| BRK | E5 |

E4 is OMS-only. E5 is broker-only. A quantity discrepancy on E3 is a separate exception and cannot be found by an ID-only test.

**Interview follow-up**  Can you insert E5 immediately?

Check cutoff, cancel or correction history, source completeness and account. Resolve by approved replay or adjustment.

### How do you calculate execution-weighted price per order?

**Syllabus**  Calculate weighted average execution price.

Divide total gross cents by total eligible shares and by 100.

~~~sql
SELECT order_id,ROUND(SUM(qty*px_cents)/NULLIF(100.0*SUM(qty),0),4) AS avg_usd
FROM own_fills GROUP BY order_id ORDER BY order_id;
~~~

| order_id | avg_usd |
|---|---|
| 101 | 24.98 |
| 102 | 25.15 |
| 104 | 10.0 |

Order 101 has 2,498,000 cents over 1,000 shares or $24.98. Orders 102 and 104 average $25.15 and $10. Order 103 has no qualifying fill.

**Interview follow-up**  Why NULLIF around the denominator?

An empty or zero effective size has no defined average. A displayed zero would look like a real price.

### Which order is genuinely working and partially filled?

**Syllabus**  Find partially filled orders.

Require both a working latest status and a filled amount between zero and requested size.

~~~sql
SELECT o.order_id,SUM(f.qty) AS filled FROM orders o
JOIN own_fills f ON f.order_id=o.order_id JOIN last_state s ON s.order_id=o.order_id
WHERE s.kind IN ('ACK','PARTIAL') GROUP BY o.order_id,o.qty
HAVING SUM(f.qty)>0 AND SUM(f.qty)<o.qty;
~~~

| order_id | filled |
|---|---|
| 102 | 200 |

Order 102 has 200 of 500 recorded and the latest event is PARTIAL. A canceled order with historical fills would be a different category.

**Interview follow-up**  What if state says FILLED for 200 of 500?

Check reductions, corrections, late events and event ordering. Send inconsistent states to an exceptions report.

### What quantity has yet to execute on each request?

**Syllabus**  Calculate remaining quantities.

Left join from all orders and keep negative results visible.

~~~sql
SELECT o.order_id,o.qty-COALESCE(SUM(f.qty),0) AS unexecuted
FROM orders o LEFT JOIN own_fills f ON o.order_id=f.order_id
GROUP BY o.order_id,o.qty ORDER BY o.order_id;
~~~

| order_id | unexecuted |
|---|---|
| 101 | 0 |
| 102 | 300 |
| 103 | 200 |
| 104 | 0 |

101 and 104 have zero, 102 has 300 and 103 has 200. The 200 on 103 is unconfirmed exposure. An unexecuted quantity is not necessarily live leaves.

**Interview follow-up**  Why not clamp negatives to zero?

A negative can reveal an overfill, duplicated execution or missing quantity change. Preserve the diagnostic.

### Which order lacks an explicit acknowledgement?

**Syllabus**  Find orders without acknowledgements.

Use a correlated anti-join against only ACK events.

~~~sql
SELECT o.order_id FROM orders o WHERE NOT EXISTS
 (SELECT 1 FROM order_events e WHERE e.order_id=o.order_id AND e.kind='ACK');
~~~

| order_id |
|---|
| 103 |

103 has SENT and no ACK. It might still be live at the broker. Search independent broker state using the original identity before considering any resend.

**Interview follow-up**  Could a fill arrive before a separate ACK?

Yes under some profiles. Compare the expected business protocol and any later evidence of acceptance.

### How do you recover the last recorded state for every order?

**Syllabus**  Find the latest order state.

Partition events by order and order by time and the deterministic event tie-breaker.

~~~sql
SELECT order_id,kind,at_ms FROM last_state ORDER BY order_id;
~~~

| order_id | kind | at_ms |
|---|---|---|
| 101 | FILLED | 12 |
| 102 | PARTIAL | 260 |
| 103 | SENT | 200 |
| 104 | FILLED | 308 |

101 FILLED at 12, 102 PARTIAL at 260, 103 SENT at 200 and 104 FILLED at 308 ms. Inspect the last_state view definition in 14.14.

**Interview follow-up**  When is this rule insufficient?

If arrival order differs from authoritative event order. Reconstruct from source sequence, revisions and explicit cancellation links.

### Which execution breaks remain after matching both ledgers?

**Syllabus**  Reconcile OMS and broker executions.

Start from the union of scoped keys and compare amount, order and price.

~~~sql
WITH ids AS (SELECT exec_id FROM own_fills UNION SELECT exec_id FROM fills WHERE src='BRK')
SELECT i.exec_id,a.qty AS local_qty,b.qty AS broker_qty FROM ids i
LEFT JOIN own_fills a ON a.exec_id=i.exec_id
LEFT JOIN fills b ON b.exec_id=i.exec_id AND b.src='BRK'
WHERE a.exec_id IS NULL OR b.exec_id IS NULL OR a.qty<>b.qty
 OR a.order_id<>b.order_id OR a.px_cents<>b.px_cents ORDER BY i.exec_id;
~~~

| exec_id | local_qty | broker_qty |
|---|---|---|
| E3 | 200 | 180 |
| E4 | 100 | NULL |
| E5 | NULL | 20 |

E3 is 200 versus 180. E4 has 100 locally only. E5 has 20 at the broker only. The E3 excess and E5 absence offset for order 102 while the execution histories disagree.

**Interview follow-up**  Why can equal net share quantities hide settlement risk?

Fees, allocations and settlement instructions can use the individual execution ID. A net match cannot validate those references.

### Which inbound FIX range is absent?

**Syllabus**  Identify sequence number gaps.

Deduplicate sequence observations and compare adjacent values separately by session.

~~~sql
WITH nums AS (SELECT DISTINCT session_id,seq_no FROM fix_messages),
lagged AS (SELECT session_id,seq_no,LAG(seq_no) OVER
 (PARTITION BY session_id ORDER BY seq_no) AS prev_seq FROM nums)
SELECT session_id,prev_seq+1 AS gap_start,seq_no-1 AS gap_end
FROM lagged WHERE seq_no>prev_seq+1;
~~~

| session_id | gap_start | gap_end |
|---|---|---|
| 1 | 41 | 41 |

Session 1 jumps from 40 to 42, so 41 is missing in the observed records. The second 42 should not create a second gap. Session 2 has 7 and 8.

**Interview follow-up**  What must you check before requesting replay?

Direction, epoch, initial expected number, log completeness, resets and any valid gap fills. Use the session recovery procedure.

### What is the gross traded volume for each instrument?

**Syllabus**  Calculate daily trading volume.

Sum unsigned effective shares by trading date and symbol on one ledger.

~~~sql
SELECT o.trade_day,o.symbol,SUM(f.qty) AS shares FROM own_fills f
JOIN orders o ON o.order_id=f.order_id GROUP BY o.trade_day,o.symbol ORDER BY o.symbol;
~~~

| trade_day | symbol | shares |
|---|---|---|
| 2026-06-15 | ALD | 1200 |
| 2026-06-15 | BRK | 100 |

On June 15 ALD has 1,000 buys plus 200 sells for 1,200 gross. BRK has 100. The local ALD position from zero is 800, a different measure.

**Interview follow-up**  How do you handle multiple currencies?

Share volume remains instrument-specific. Convert cash measures at stated rates and times before summing across currencies.

### Which broker has the lower signed arrival shortfall?

**Syllabus**  Rank brokers by execution performance.

For buys use fill minus reference. Reverse it for sells. Weight by traded quantity and divide by reference consideration.

~~~sql
WITH costs AS (SELECT o.broker_id,
 10000.0*SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)*f.qty*(f.px_cents-o.arrival_cents))
 /NULLIF(SUM(f.qty*o.arrival_cents),0) AS bps
 FROM own_fills f JOIN orders o ON f.order_id=o.order_id GROUP BY o.broker_id)
SELECT broker_id,ROUND(bps,3) AS cost_bps,DENSE_RANK() OVER(ORDER BY bps) AS place_no
FROM costs ORDER BY place_no,broker_id;
~~~

| broker_id | cost_bps | place_no |
|---|---|---|
| 1 | -8.0 | 1 |
| 2 | 16.556 | 2 |

Oak has −2,000 cents cost over 2,500,000 reference cents or −8 bp. Elm has +1,000 over 604,000 cents or +16.556 bp. Lower cost ranks first. Fees and missed quantity are excluded.

**Interview follow-up**  Is this a defensible broker selection rule?

Only a descriptive fixture. Compare similar size, spread, volatility, urgency, completion, fees and uncertainty across many orders.

### What is marked P&L by symbol after commissions?

**Syllabus**  Calculate instrument-level P&L.

Select one price at the cutoff. Use signed quantity times mark less fill price, then subtract each fee once.

~~~sql
WITH marks AS (SELECT m.*,ROW_NUMBER() OVER(PARTITION BY symbol ORDER BY at_ms DESC) AS rn
 FROM market_prices m WHERE at_ms<=1000)
SELECT o.symbol,SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)
 *f.qty*(m.px_cents-f.px_cents)-c.fee_cents) AS net_cents
FROM own_fills f JOIN orders o ON f.order_id=o.order_id
JOIN marks m ON m.symbol=o.symbol AND m.rn=1
JOIN commissions c ON c.exec_id=f.exec_id GROUP BY o.symbol ORDER BY o.symbol;
~~~

| symbol | net_cents |
|---|---|
| ALD | 28880 |
| BRK | -1010 |

ALD buy legs earn 14,000 and 18,000 cents. The sale loses 3,000 against the mark. After 120 cents in fees net is $288.80. BRK loses $10.10. Combined net is $278.70.

**Interview follow-up**  What if the mark is missing?

Publish an explicit unpriced exception and suppress completeness claims. The fixture’s inner join assumes every symbol has a valid mark and fee.

### Which first acknowledgement took longer than 50 ms?

**Syllabus**  Find abnormal processing delays.

Use the earliest matching ACK per order and subtract the send time.

~~~sql
SELECT o.order_id,MIN(e.at_ms)-o.sent_ms AS delay_ms
FROM orders o JOIN order_events e ON o.order_id=e.order_id AND e.kind='ACK'
GROUP BY o.order_id,o.sent_ms HAVING MIN(e.at_ms)-o.sent_ms>50;
~~~

| order_id | delay_ms |
|---|---|
| 102 | 150 |

Order 102 took 250 minus 100 or 150 ms. No measured response exists for 103. Report it as outstanding rather than a zero-latency success.

**Interview follow-up**  What does the interval include?

Everything between the two capture points, potentially queuing, network, broker and local handling. It is not automatically network latency.

### Which nonterminal orders have been quiet for over 700 ms?

**Syllabus**  Identify stale orders.

Use the last event and a reproducible observation time of 1,000 ms.

~~~sql
SELECT order_id,kind,1000-at_ms AS age_ms FROM last_state
WHERE kind IN ('SENT','ACK','PARTIAL') AND at_ms<300 ORDER BY order_id;
~~~

| order_id | kind | age_ms |
|---|---|---|
| 102 | PARTIAL | 740 |
| 103 | SENT | 800 |

Order 102 has been quiet 740 ms and 103 for 800 ms. The first is partially executed. The second lacks acknowledgement. A quiet limit can legitimately keep working.

**Interview follow-up**  Should both trigger identical remediation?

No. Compare session, expected activity, order type, open exposure and service targets separately.

### Where does the supplied position disagree with fills?

**Syllabus**  Investigate position mismatches.

Roll up signed effective quantities by account and symbol, including keys on either side.

~~~sql
WITH calc AS (SELECT o.account_id,o.symbol,
 SUM(CASE WHEN o.side='B' THEN f.qty ELSE -f.qty END) AS net
 FROM orders o JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id,o.symbol),
keys_all AS (SELECT account_id,symbol FROM calc UNION SELECT account_id,symbol FROM positions)
SELECT k.account_id,k.symbol,a.net,p.qty FROM keys_all k
LEFT JOIN calc a ON a.account_id=k.account_id AND a.symbol=k.symbol
LEFT JOIN positions p ON p.account_id=k.account_id AND p.symbol=k.symbol
WHERE a.net IS NULL OR p.qty IS NULL OR a.net<>p.qty;
~~~

| account_id | symbol | net | qty |
|---|---|---|---|
| 7 | ALD | 800 | 820 |

Account 7 ALD computes to 800 versus reported 820, a +20 reported excess. BRK agrees at 100. Verify opening positions, corrections and cutoff before any repair.

**Interview follow-up**  Which independent evidence should settle the dispute?

Use time-aligned broker and custody records with matching settlement basis. Distinguish trade-date positions from settled holdings.

### What does a one-row-per-account operating report show?

**Syllabus**  Generate operational reports.

Aggregate trades, incidents and delivery obligations independently before joining.

~~~sql
WITH trades AS (SELECT o.account_id,SUM(f.qty) AS gross_qty FROM orders o
 JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id),
issues AS (SELECT o.account_id,COUNT(*) AS tickets FROM orders o
 JOIN incidents i ON i.order_id=o.order_id GROUP BY o.account_id),
delivery AS (SELECT a.account_id,SUM(a.qty-COALESCE(x.done,0)) AS remaining
 FROM allocations a LEFT JOIN
 (SELECT allocation_id,SUM(delivered) AS done FROM settlements GROUP BY allocation_id) x
 ON x.allocation_id=a.allocation_id GROUP BY a.account_id)
SELECT c.label,b.account_id,t.gross_qty,i.tickets,d.remaining FROM accounts b
JOIN clients c ON b.client_id=c.client_id LEFT JOIN trades t ON t.account_id=b.account_id
LEFT JOIN issues i ON i.account_id=b.account_id LEFT JOIN delivery d ON d.account_id=b.account_id;
~~~

| label | account_id | gross_qty | tickets | remaining |
|---|---|---|---|---|
| Cedar | 7 | 1300 | 3 | 100 |

Cedar account 7 has 1,300 gross shares, three tickets and 100 not yet delivered. Allocation 2 expects 600 against 500 received. Counting tickets after a raw fill join could inflate totals.

**Interview follow-up**  What extra fields belong on a live report?

Business cutoff, source freshness, units, owners, severity, due time and unresolved exception IDs. Pending delivery need not yet be overdue.

### Quick revision

Separate delivery identity, economic effect and report grain. Verify all three using an independent ledger.

### Solved practice

**Which delivery is duplicated within its source?**

Hint — Group before deduplicating. Compare every economic field to distinguish a replay from a conflict.

**Solution**  E2 has two OMS deliveries with identical order, quantity and price. Count the delivery twice in transport metrics and its economic effect once. See Q01 in trading.sql for the complete query.

**Which trade IDs are present on only one ledger?**

Hint — Use a symmetric existence test. The exercise has exactly two sources.

**Solution**  E4 is OMS-only. E5 is broker-only. A quantity discrepancy on E3 is a separate exception and cannot be found by an ID-only test. See Q02 in trading.sql for the complete query.

**How do you calculate execution-weighted price per order?**

Hint — Divide total gross cents by total eligible shares and by 100.

**Solution**  Order 101 has 2,498,000 cents over 1,000 shares or $24.98. Orders 102 and 104 average $25.15 and $10. Order 103 has no qualifying fill. See Q03 in trading.sql for the complete query.

**Which order is genuinely working and partially filled?**

Hint — Require both a working latest status and a filled amount between zero and requested size.

**Solution**  Order 102 has 200 of 500 recorded and the latest event is PARTIAL. A canceled order with historical fills would be a different category. See Q04 in trading.sql for the complete query.

**What quantity has yet to execute on each request?**

Hint — Left join from all orders and keep negative results visible.

**Solution**  101 and 104 have zero, 102 has 300 and 103 has 200. The 200 on 103 is unconfirmed exposure. An unexecuted quantity is not necessarily live leaves. See Q05 in trading.sql for the complete query.

**Which order lacks an explicit acknowledgement?**

Hint — Use a correlated anti-join against only ACK events.

**Solution**  103 has SENT and no ACK. It might still be live at the broker. Search independent broker state using the original identity before considering any resend. See Q06 in trading.sql for the complete query.

**How do you recover the last recorded state for every order?**

Hint — Partition events by order and order by time and the deterministic event tie-breaker.

**Solution**  101 FILLED at 12, 102 PARTIAL at 260, 103 SENT at 200 and 104 FILLED at 308 ms. Inspect the last_state view definition in 14.14. See Q07 in trading.sql for the complete query.

**Which execution breaks remain after matching both ledgers?**

Hint — Start from the union of scoped keys and compare amount, order and price.

**Solution**  E3 is 200 versus 180. E4 has 100 locally only. E5 has 20 at the broker only. The E3 excess and E5 absence offset for order 102 while the execution histories disagree. See Q08 in trading.sql for the complete query.

**Which inbound FIX range is absent?**

Hint — Deduplicate sequence observations and compare adjacent values separately by session.

**Solution**  Session 1 jumps from 40 to 42, so 41 is missing in the observed records. The second 42 should not create a second gap. Session 2 has 7 and 8. See Q09 in trading.sql for the complete query.

**What is the gross traded volume for each instrument?**

Hint — Sum unsigned effective shares by trading date and symbol on one ledger.

**Solution**  On June 15 ALD has 1,000 buys plus 200 sells for 1,200 gross. BRK has 100. The local ALD position from zero is 800, a different measure. See Q10 in trading.sql for the complete query.

**Which broker has the lower signed arrival shortfall?**

Hint — For buys use fill minus reference. Reverse it for sells. Weight by traded quantity and divide by reference consideration.

**Solution**  Oak has −2,000 cents cost over 2,500,000 reference cents or −8 bp. Elm has +1,000 over 604,000 cents or +16.556 bp. Lower cost ranks first. Fees and missed quantity are excluded. See Q11 in trading.sql for the complete query.

**What is marked P&L by symbol after commissions?**

Hint — Select one price at the cutoff. Use signed quantity times mark less fill price, then subtract each fee once.

**Solution**  ALD buy legs earn 14,000 and 18,000 cents. The sale loses 3,000 against the mark. After 120 cents in fees net is $288.80. BRK loses $10.10. Combined net is $278.70. See Q12 in trading.sql for the complete query.

**Which first acknowledgement took longer than 50 ms?**

Hint — Use the earliest matching ACK per order and subtract the send time.

**Solution**  Order 102 took 250 minus 100 or 150 ms. No measured response exists for 103. Report it as outstanding rather than a zero-latency success. See Q13 in trading.sql for the complete query.

**Which nonterminal orders have been quiet for over 700 ms?**

Hint — Use the last event and a reproducible observation time of 1,000 ms.

**Solution**  Order 102 has been quiet 740 ms and 103 for 800 ms. The first is partially executed. The second lacks acknowledgement. A quiet limit can legitimately keep working. See Q14 in trading.sql for the complete query.

**Where does the supplied position disagree with fills?**

Hint — Roll up signed effective quantities by account and symbol, including keys on either side.

**Solution**  Account 7 ALD computes to 800 versus reported 820, a +20 reported excess. BRK agrees at 100. Verify opening positions, corrections and cutoff before any repair. See Q15 in trading.sql for the complete query.

**What does a one-row-per-account operating report show?**

Hint — Aggregate trades, incidents and delivery obligations independently before joining.

**Solution**  Cedar account 7 has 1,300 gross shares, three tickets and 100 not yet delivered. Allocation 2 expects 600 against 500 received. Counting tickets after a raw fill join could inflate totals. See Q16 in trading.sql for the complete query.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

### Mock interview • The missing acknowledgement

The authoritative order database shows one request row for K17, one order O17 and one outbox item. Raw broker copies contain E41 for 400 shares at 2,495 cents and two identical copies of E42 for 200 at 2,500 cents. The orders table still says SENT. There are no corrections in this sample.

#### Scenario • What quantity and value can you establish from SQL, and how would you handle the stale status?

I would group by the broker’s scoped execution identity and compare quantity, order and price before keeping one economic row per matching payload. The two unique fills total 600 shares. Consideration is 400 × 2,495 plus 200 × 2,500, or 1,498,000 cents and $14,980. The average is $24.9666667 before rounding. Up to 400 shares may remain live. I would investigate the status projection’s offset and compare the actual broker record instead of rewriting the order row or joining raw reports to repeated status events.

**Follow-up**  What would a raw sum have overstated?

It would show 800 shares and $19,980. The extra 200 shares and $5,000 are a repeated delivery. Preserve both copies for the transport investigation.
