# TradePrep  /  Data Structures and Coding Fundamentals

Subject 34  •  9 lessons  •  26 December 2026

Unnumbered lists in Subjects 31, 32, 33, 36 and 38 have study IDs in syllabus order. The trading problems, seven introductions and investigation method each have a dedicated lesson. Subject 39 includes 141 independent fictional cases. Find the case ID in the website or evidence.tsv. Treat all personal examples as rehearsal prompts and use only verified experience. Use authorized training environments and fictional inputs.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [34.01–05  Reasoning about algorithms and complexity](#ch-34-01)

- [34.06–11  Choosing sequential storage](#ch-34-06)

- [34.12–19  Indexing identities, prices and dependencies](#ch-34-12)

- [34.20–24  Search boundaries and elementary sorts](#ch-34-20)

- [34.25–29  Efficient sorting, stability and recursion](#ch-34-25)

- [34.30–33  Two pointers, rolling windows and prefix queries](#ch-34-30)

- [34.34–37  Traversals, greedy choices and dynamic programming](#ch-34-34)

- [34.38–40  Presenting a correct solution under pressure](#ch-34-38)

- [34.lab  Ten trading coding problems with executable solutions](#ch-34-lab)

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
