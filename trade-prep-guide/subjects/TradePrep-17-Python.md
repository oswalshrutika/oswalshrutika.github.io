# TradePrep  /  Python Programming

Subject 17  •  11 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [17.01  Python Fundamentals](#ch-17-01)

- [17.02  Collections](#ch-17-02)

- [17.03  Control Flow](#ch-17-03)

- [17.04  Functions](#ch-17-04)

- [17.05  Object-Oriented Programming](#ch-17-05)

- [17.06  Exception Handling](#ch-17-06)

- [17.07  Files and Data Processing](#ch-17-07)

- [17.08  Advanced Python](#ch-17-08)

- [17.09  Python Standard Libraries](#ch-17-09)

- [17.10  Testing and Code Quality](#ch-17-10)

- [17.11  Coding practice with a trade ledger](#ch-17-11)

---

<a id="ch-17-01"></a>

## 17.01  Python Fundamentals

A Python gateway checker accepts a quantity, computes consideration and formats a report. Trace each step from text input to object identity and exact money.

### What happens when you run a Python file?

**Syllabus**  Interpreter · Python execution · Source code and bytecode

The interpreter starts with an environment and module search path. CPython typically parses source, builds a code object containing bytecode and executes it in interpreter frames. Imported modules may use a compatible cached bytecode file. Bytecode is implementation and release specific. Syntax errors can prevent execution before any statement runs. Input-dependent conversion errors occur when the statement executes.

Use an if __name__ == "__main__" guard for command-line entry. Imports execute module-level initialization and normally reuse a loaded module within the process. Avoid opening database connections, launching jobs or reading production inputs merely because a test imported a utility.

**Interview follow-up**  Why might a package import in a terminal yet fail in a scheduler?

Check the actual executable, virtual environment, working directory, search path and installed version. Invoke the same interpreter for installation diagnostics and execution.

### What is the difference between assigning and copying?

**Syllabus**  Variables · Dynamic typing · Objects and references

Names refer to objects. Dynamic typing allows a name to be rebound to a different type. An assignment does not copy the original object. Equality compares values using the object protocol while is compares identity. Use is None for the singleton. Mutating a shared list changes what both names observe. Rebinding one name leaves the other binding alone.

~~~python
a = {"fills": [400]}
b = a
b["fills"].append(600)
b = {"fills": []}
print(a["fills"], a is b)   # [400, 600] False
~~~

**Interview follow-up**  Does Python pass a copy of a dictionary into a function?

The parameter receives a reference to the same object. An in-place mutation is visible, but assigning the parameter a new dictionary does not rebind the caller’s name.

### How would you validate and format an execution value?

**Syllabus**  Built-in data types · Type conversion · Operators · Input and output · Formatting · Mutable and immutable objects

Text input, including input(), arrives as str. bytes represents encoded data. Integers support arbitrary precision subject to memory. Floating point has binary rounding. bool is an int subclass, so reject booleans when accepting strict JSON integer quantities. Strings, integers and tuples are immutable containers or values. Lists, dictionaries and sets support mutation. A tuple can still reference a mutable list.

~~~python
from decimal import Decimal
raw = "00400"
if not (raw.isascii() and raw.isdecimal() and len(raw)<=9):
    raise ValueError("invalid quantity")
qty = int(raw,10)
if qty <= 0:
    raise ValueError("nonpositive quantity")
amount = qty * Decimal("24.95")
print(f"{qty:,} shares, USD {amount:,.2f}")
~~~

This prints 400 shares, USD 9,980.00. The slash operator performs true division, double slash floors and percent gives a remainder. For negative values floor division rounds down. Formatting is a presentation rule, not an accounting policy. Validate finiteness, sign, permitted scale and tick before booking.

**Interview follow-up**  Why preserve a raw identifier even if it looks numeric?

Converting 00400 to 400 is appropriate for a quantity but may merge two distinct external identifiers.

### Quick revision

Python names reference typed objects. Put strict validation and exact units at the boundary.

### Solved practice

**What do bool("False"), int("008") and -5 // 2 return?**

Hint — Check truthiness, default decimal parsing and floor division.

**Solution**  True, 8 and −3. Parse explicit allowed Boolean words rather than converting a nonempty string directly.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-17-02"></a>

## 17.02  Collections

Choose a collection by its invariant. Order, uniqueness, lookup cost and isolation between test cases matter more than concise syntax.

### Which container belongs in a replay detector?

**Syllabus**  Strings · Lists · Tuples · Sets · Dictionaries

A string represents Unicode text and supports immutable transformations. A list preserves ordered duplicates and efficient append. A tuple can express fixed fields. A set supports membership and difference without meaningful business ordering. A dictionary maps keys to values in insertion order, which is not automatically event-time order. Set and dict membership are typically constant time on average, while scanning a list is linear.

Keep a dictionary from a validated tuple of source, epoch and execution ID to canonical economics. A set answers “seen?” but cannot distinguish an identical replay from an altered price. A list of raw deliveries should remain available for diagnostics.

**Interview follow-up**  Why is dict(rows) risky when inputs contain repeated keys?

Later values replace earlier values silently. Compare payloads and classify repeats before insertion.

### How do sorting and slicing change the original?

**Syllabus**  Indexing · Slicing · Comprehensions · Sorting · Hashability

Index zero selects the first item and -1 the last. A slice excludes the stop. A list slice builds a shallow list. A comprehension materializes selected values while a generator expression can stream them. sorted returns a new list, list.sort changes the list in place and returns None. Python’s stable sort preserves input order on equal keys. If input order is arbitrary, include a deterministic secondary key.

~~~python
rows = [("E2",600),("E1",400),("E3",400)]
ranked = sorted(rows,key=lambda r:(-r[1],r[0]))
print([name for name,size in ranked[:2]])  # E2, E1
~~~

A dictionary key must be hashable with equality-compatible, stable hashing. A tuple of strings is suitable. A tuple containing a list is unhashable. Avoid mutable fields in equality-based keys.

**Hashability**  Equal dictionary keys must have equal hashes and must remain stable while stored. A tuple of immutable strings such as (venue, day, execution_id) can model a scoped key. A tuple containing a mutable list cannot be hashed. A mutable payload belongs in the value. A dictionary still needs a durable counterpart across process restarts.

**Interview follow-up**  When is sorting unnecessary?

To select a single maximum use max with a complete key. It scans once. Sorting all n records typically takes up to order n log n comparisons.

### Why does a copied configuration still change?

**Syllabus**  Shallow copy · Deep copy · Nested collections · collections module

A shallow copy duplicates the outer container but nested objects remain shared. deepcopy recursively copies supported objects and memoizes shared references, yet sockets, large graphs and identity-sensitive objects need explicit handling. Prefer small immutable versioned values for routing rules.

~~~python
from copy import deepcopy
from collections import Counter, defaultdict, deque
base = {"venues":["X"]}
shallow, isolated = base.copy(), deepcopy(base)
shallow["venues"].append("Y")
print(base,isolated)
counts = Counter(["E2","E1","E2"])
groups = defaultdict(list)
groups["A"].append(400)
recent = deque([1,2,3],maxlen=2)
~~~

Counter gives E2 twice. defaultdict creates missing buckets on indexing, and the bounded deque retains 2 and 3. Its silent eviction suits a rolling diagnostic sample, not a complete trade ledger.

**Interview follow-up**  Why avoid a list of repeated empty lists using multiplication?

Every element references the same inner list. Construct independent lists with a comprehension.

### Quick revision

Use the collection that preserves the facts you need. Know which operations allocate, mutate or silently discard.

### Solved practice

**Two records of E1 have quantities 400 and 401. What do a set, counter and keyed ledger each reveal?**

Hint — Ask which structure retains the payload.

**Solution**  An ID set shows one ID. A Counter shows two arrivals. A ledger comparing both values detects a conflict and should block automatic posting.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)

---

<a id="ch-17-03"></a>

## 17.03  Control Flow

A streaming reconciliation loop needs a clear decision for each row and a reliable statement about whether all input was examined.

### What does the loop else clause actually mean?

**Syllabus**  Conditions · Loops · break · continue · pass

if and elif select the first matching branch. A for loop consumes an iterable and a while loop reevaluates a condition. break exits the nearest loop. continue skips to its next iteration. pass performs no operation, so statements after it still run. A loop else runs on normal exhaustion, including zero iterations, and is skipped when break terminates the loop.

~~~python
for status in ["HEARTBEAT","FILL","GAP","FILL"]:
    if status == "HEARTBEAT":
        continue
    if status == "GAP":
        print("hold"); break
    print("apply",status)
else:
    print("complete")
~~~

Only the first fill applies. HOLD requires a recovery cursor. Do not mark an empty input complete unless the manifest allows it.

**Interview follow-up**  Why is except Exception followed by pass especially damaging here?

It can silently skip invalid events while the loop still finishes normally. Record rejected counts and make completeness conditional.

### How do enumerate, zip and range affect completeness?

**Syllabus**  enumerate · zip · range

enumerate(lines,2) labels the first data line after a one-line header as 2. range(0,10,3) represents 0,3,6,9 without a full list. zip pairs by position and normally stops at the shortest iterable. On Python 3.10+ strict=True raises on mismatched lengths. For older versions use zip_longest with an unambiguous sentinel. Even a strict positional pair does not establish matching trade identities.

**Interview follow-up**  Why not zip two sorted broker files?

One missing ID shifts every following pair. Use a full key comparison or advance a sorted merge according to the smaller key.

### How can a valid zero disappear?

**Syllabus**  Truthiness · Short-circuit evaluation

False, zero, None and empty collections are false in conditions. and and or short-circuit and return an operand. Using leaves or requested converts a valid zero into the original order quantity. Select the fallback only if leaves is None. For a denominator check, distinguish zero, missing, invalid and genuine empty business populations.

**Interview follow-up**  When is short-circuiting useful?

Check that a row exists before indexing it or that a denominator is valid before dividing. Avoid hiding required accounting side effects in a skipped expression.

### Quick revision

State the exit reason and input coverage. Treat zero, missing, unknown and failed separately.

### Solved practice

**What is the result of zip([1,2,3],["A","B"]) when consumed normally? How would you surface the issue?**

Hint — Which side controls termination?

**Solution**  Only (1,A) and (2,B) are produced. Use strict pairing where supported or zip_longest and explicitly reject the extra 3. Compare by identity for real events.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-04"></a>

## 17.04  Functions

A function contract should expose the inputs that affect a booking decision, including defaults, hidden state and exception behavior.

### Which parameters make invalid calls easy to spot?

**Syllabus**  Function definitions · Parameters · Return values · Positional arguments · Keyword arguments

def creates a callable and binds its name. Parameters are local names initialized by the call. Positional arguments bind by order and keyword arguments by name. A slash marks positional-only parameters and a bare star introduces keyword-only ones. return sends a value to the caller. Falling off the end returns None.

~~~python
def remaining(total: int, filled: int, *, canceled: int = 0) -> int:
    if min(total,filled,canceled)<0 or filled+canceled>total:
        raise ValueError("inconsistent cumulative state")
    return total-filled-canceled
print(remaining(1000,400,canceled=50))
~~~

The result is 550. Type annotations help readers and static analysis, but a boundary validator must still check incoming types.

**Interview follow-up**  Why force canceled to be named?

It is easy to swap numeric dimensions accidentally. A named call makes the unit and intention visible in review.

### When does a default argument become shared state?

**Syllabus**  Default arguments · Mutable default argument issues · *args · **kwargs · Lambda functions

Defaults are evaluated when the function is defined. A list default persists across calls, so a second account may see the first account’s entries. Use None as a sentinel and allocate inside the function. If None itself is meaningful, use a dedicated sentinel. Variadic positional arguments arrive in an args tuple and variadic keywords in a kwargs dictionary. Forward only documented options. A lambda is an expression-based function useful for short sort keys.

~~~python
def collect(*values, bucket=None, **options):
    if set(options) - {"reverse"}:
        raise ValueError("unknown option")
    if bucket is None:
        bucket = []
    bucket.extend(values)
    return sorted(bucket,reverse=options.get("reverse",False))
~~~

**Interview follow-up**  Does this helper mutate an explicitly supplied list?

Yes. It extends the caller’s bucket even though it returns a newly sorted list. Document that effect or copy first.

### What do closures and decorators retain?

**Syllabus**  Scope · Closures · Recursion · Decorators · Type hints

A name lookup generally follows local, enclosing, global and built-in scopes. A closure retains bindings from its enclosing function. Loop-created functions may all see the final loop value. Bind a current value through a factory or evaluated default. Recursion needs a base case and bounded depth. Prefer an iterative stack plus visited keys for untrusted order graphs.

A decorator transforms a callable at definition time. A wrapper can time calls and preserve metadata with functools.wraps. It should return the original result, propagate failures and keep measurements from masking errors. Type hints can express optional returns and callable contracts.

~~~python
def threshold(limit):
    return lambda qty: qty <= limit
checks = [threshold(n) for n in (100,200)]
print([f(150) for f in checks])  # False, True
~~~

**Interview follow-up**  Why might timing a generator function show near-zero time?

Calling it creates an iterator. Most work happens during consumption. Measure iteration and completion or abandonment explicitly.

### Quick revision

Make default state, argument binding, return type, mutation and failure behavior part of the contract.

### Solved practice

**What do three lambdas created as lambda: i inside a comprehension over range(3) return when called afterward?**

Hint — Consider when the free name is resolved.

**Solution**  All return 2. Use lambda i=i: i or a factory to preserve each iteration’s value.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-05"></a>

## 17.05  Object-Oriented Programming

Model a trade as immutable data and a booking service as behavior. Keep transport-specific details outside the economic calculation.

### Which data belongs to each object?

**Syllabus**  Classes · Objects · Constructors · Instance attributes · Class attributes · Instance methods · Class methods · Static methods

A class defines behavior and shared attributes. An instance carries its own state. Calling a class typically invokes __new__ to create and __init__ to initialize. Instance methods receive self. Class methods receive cls and make good alternate constructors. Static methods receive neither automatically. A mutable class attribute is shared unless shadowed, so build per-order lists inside the instance or with default_factory.

~~~python
from dataclasses import dataclass, field
@dataclass
class Order:
    target: int
    fills: list = field(default_factory=list)
    @classmethod
    def from_text(cls,text):
        return cls(int(text))
    @staticmethod
    def valid(qty):
        return type(qty) is int and qty>0
    def apply(self,qty):
        if not self.valid(qty) or sum(self.fills)+qty>self.target:
            raise ValueError("invalid fill")
        self.fills.append(qty)
o = Order.from_text("1000")
o.apply(400)
print(o.fills)
~~~

**Interview follow-up**  Why is this insufficient on a real desk?

It lacks identity, ordering, durability and synchronization. The list is publicly mutable and the sum is recomputed for every fill. Use a validated event ledger and maintain a checked total.

### When should you prefer composition over inheritance?

**Syllabus**  Inheritance · Encapsulation · Abstraction · Polymorphism · Method resolution order · Composition

Encapsulation hides representation behind operations enforcing invariants. An underscore is a convention rather than an access-control boundary. Abstraction exposes only the contract a caller needs. Polymorphism lets a simulator and live adapter implement the same interface. Inheritance fits a genuine substitutable subtype. Composition injects a transport, clock or repository so each can be replaced independently.

In multiple inheritance Python uses a consistent method resolution order visible through the class mro method. super follows that order, including cooperating siblings. Compatible signatures and a single cooperative call per layer matter. Avoid deep adapter hierarchies where an override can bypass a required control.

**Interview follow-up**  How would you test a gateway without sending an order?

Inject a fake transport that records requests and can return a timeout after accepting an ID. Assert the caller performs status reconciliation instead of creating a new ID.

### What do abstract classes, dataclasses and special methods add?

**Syllabus**  Abstract base classes · Special methods · Dataclasses

An abstract base class with abstract methods prevents instantiation until required behavior is provided. A dataclass can generate initialization, repr and equality from declared fields. frozen=True blocks ordinary field reassignment but does not recursively freeze nested objects. Special methods define behavior such as equality, hashing and representation. Keep secrets out of repr, and use stable immutable key fields for hash-based collections.

**Interview follow-up**  Should two reports with one execution ID automatically compare equal?

Separate identity from payload equality. One identity with different quantity or price needs conflict handling, so compare the key and economic payload independently.

### Quick revision

Use objects to enforce behavior, composition to isolate external effects and small immutable values for identity.

### Solved practice

**Two orders share a class-level fills list. One books 80. What does the other see and how do you fix it?**

Hint — Check where the list was allocated.

**Solution**  Both can see 80. Use an instance attribute or field(default_factory=list). Test that the two lists are distinct and that applying to one leaves the other empty.

**Two orders each get a separate list built from the same dictionary record. Does copying the lists isolate edits?**

Hint — Check object identity at each nesting level.

**Solution**  The containers differ but the nested dictionary remains shared. Mutating its quantity changes both views. Use immutable records or copy the mutable contents intentionally and test the behavior at the nested level.

### Five-stage interview · Two Python order objects share fills

Try each question aloud before checking the reasoning. Related practice is in Project 02.

#### 1. Why can updating one order change another?

A mutable list defined in the class body belongs to the class unless an instance shadows it. Attribute lookup can therefore return the same list for both orders. Appending mutates that shared object and does not assign a new instance attribute.

#### 2. What experiment exposes the bug?

Create two fresh orders A and B. Compare A.fills is B.fills, append one execution to A, and require B.fills to remain empty. Comparing two empty lists by value misses aliasing. Repeat with two service requests handled by the same long-lived process.

#### 3. How do you fix both construction paths?

Assign self.fills = [] during initialization or use dataclasses.field(default_factory=list). For an optional caller-supplied sequence decide whether to copy it. list(source) separates the container but still shares mutable elements. Prefer immutable fill records when practical.

#### 4. Would a frozen dataclass guarantee a safe ledger?

Freezing blocks ordinary reassignment of fields. A nested list can still change. Represent history as immutable values or expose a controlled append method that checks identity and quantity. Reconcile any contamination from original events before rebuilding cached state.

#### 5. How would you support two fee models without duplicating the order class?

Inject a callable pricing policy that consumes a validated fill and returns a fee with currency and rounding convention. Test each policy against the same order lifecycle. Persist the policy version with the result so historic replays do not silently use today’s rules.

### Further reading

- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-06"></a>

## 17.06  Exception Handling

An invalid input, temporary outage and programming defect need different handling. An exception should retain enough evidence to distinguish them.

### How do try, except, else and finally interact?

**Syllabus**  try · except · else · finally · raise

Keep the try block narrow around the operation that can fail. except selects a matching exception type. else runs after a successful try so unrelated work is outside its exception handler. finally runs during normal or exceptional exit, including a return. Avoid returning from finally because that can suppress an exception. Use raise to report a domain failure, or bare raise inside a handler to preserve the current error.

~~~python
class BadQuantity(ValueError):
    pass

def parse_qty(text):
    try:
        n = int(text)
    except (TypeError,ValueError) as exc:
        raise BadQuantity("integer required") from exc
    else:
        if n <= 0:
            raise BadQuantity("positive quantity required")
        return n
~~~

For this helper the contract is integer text. int also accepts other inputs such as floats, so a public JSON boundary must verify types before this conversion.

**Interview follow-up**  Why put the positivity check in else?

A domain violation should keep its specific message instead of being caught as another conversion error by a broad ValueError handler.

### How do you preserve a useful traceback?

**Syllabus**  Custom exceptions · Exception hierarchy · Tracebacks · Exception chaining

Define business exceptions under Exception or a suitable subtype. Catch specific errors before broad ones. Interrupts such as KeyboardInterrupt and termination signals represented by SystemExit derive directly from BaseException. Avoid swallowing them. A traceback identifies the call path and failing line. Explicit chaining with raise NewError from exc links the business classification to the technical cause.

Record one structured error at the ownership boundary with safe context, input revision and record number. Protect stack traces because exception values can include private input or connection information.

**Interview follow-up**  What if you catch an exception solely to log it at every layer?

A single fault may create multiple alerts and obscure the first cause. Add context where useful and emit once at the boundary responsible for recovery.

### What recovery belongs in an exception handler?

**Syllabus**  Resource cleanup · Error recovery

Use with for deterministic cleanup of handles and appropriate transaction scopes. Release acquired resources even on validation errors. Quarantine malformed rows with counts. Retry temporary operations only when safe and bounded. After a write timeout, check the durable key before deciding whether repeating the call can create another business effect.

**Interview follow-up**  Can cleanup rely on garbage collection?

No timing guarantee across Python implementations or reference cycles is suitable for transaction and file ownership. Close explicitly.

### Quick revision

Classify the failure, preserve the original cause, release resources and choose recovery by business impact.

### Solved practice

**A parser catches ValueError and immediately returns zero. Why can this break reconciliation?**

Hint — Consider the difference between no trade and invalid data.

**Solution**  An invalid quantity becomes a legitimate-looking zero. Reject it explicitly with a record reference, exclude it from trusted results and mark totals incomplete.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-17-07"></a>

## 17.07  Files and Data Processing

A broker sends a large file with quoted commas, non-ASCII names and a truncated final row. Validate structure before calculating totals.

### How do text and binary modes change what you read?

**Syllabus**  Text files · Binary files · Context managers · File modes · Character encoding

Binary mode gives bytes, appropriate for FIX byte lengths and exact archives. Text mode decodes using an encoding and may translate newlines. Set the encoding explicitly. A decoding exception can indicate a source-contract change. Ignoring errors can alter a key. Mode r reads, w truncates, a appends, x creates only if absent and b selects binary. Context managers close the handle on exit even after exceptions.

~~~python
from pathlib import Path
def first_bytes(path):
    with Path(path).open("rb") as stream:
        return stream.read(64)
~~~

**Interview follow-up**  Why can character count differ from the declared payload length?

UTF-8 characters can occupy several bytes and newline translation can remove bytes. Validate the original frame before decoding.

### How do you parse structured inputs safely?

**Syllabus**  CSV · JSON · XML · Configuration files · Regular expressions

Use csv.DictReader on text opened with newline="" so quoted fields and embedded line breaks work. Check exact headers, duplicate column names, row width and types. JSON objects map naturally to dictionaries but duplicate keys can be lost by default. Parse decimal values deliberately. For XML use a bounded parser appropriate for untrusted input with external resources disabled. Preserve namespaces when selecting fields.

Treat configuration as typed data. Validate required keys, allowed paths and ranges before starting. Use re.fullmatch for bounded identifiers and avoid complex patterns on huge arbitrary strings. A regex cannot reliably parse every nested JSON or FIX group.

~~~python
import csv, json, re
from decimal import Decimal
print(next(csv.reader(['"Desk, A",400'])))
print(json.loads('{"px":24.95}',parse_float=Decimal))
print(bool(re.fullmatch(r"E[0-9]{1,12}", "E102")))
~~~

**Interview follow-up**  What is special about a CSV row number?

One logical record may span several physical lines. Keep both a record index and the reader’s source line position if error reporting requires them.

### How can you process a file larger than RAM?

**Syllabus**  Large file processing · Streaming data · pathlib

Iterate over the handle and emit validated rows into bounded batches. Keep running integer totals. Limit maximum record size and avoid readlines. An in-memory set of every unique event can still exhaust memory. Spill deduplication to a keyed database or externally sorted runs. Checkpoint only at complete record boundaries against the immutable input version.

pathlib simplifies path composition and opening. For supplied names enforce an approved input root, reject unexpected links and avoid writing results into the source glob. Stage and atomically publish after matching the input control totals.

**Interview follow-up**  Why can resuming at a byte offset fail?

The source may have changed, a multibyte character can span the boundary or a quoted CSV record may contain newlines. Checkpoint identity and parser-safe boundaries together.

### Quick revision

Preserve bytes for protocol checks, parse by format and bound every structure that grows with input.

### Solved practice

**One CSV record contains "Desk, A",400. What does a naive comma split return?**

Hint — The first comma belongs to quoted text.

**Solution**  A naive split gives three pieces and can misalign every subsequent field. A CSV reader returns two values, Desk, A as one field and 400 as the other.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)

---

<a id="ch-17-08"></a>

## 17.08  Advanced Python

A Python process consumes fills, enriches records and writes summaries. Decide whether the constraint is interpreter work, I/O, memory or serialization before choosing a concurrency model.

### How do you process lazily without leaking a file?

**Syllabus**  Iterators · Generators · yield · Context managers · Decorator internals

An iterable can supply an iterator. Calling next advances the iterator until StopIteration. A generator suspends at yield with locals retained. It is normally single-pass. A with block invokes a context manager’s entry and exit methods. Keep the resource lifetime outside a partially consumed pipeline or explicitly close the generator when abandoning it.

~~~python
from contextlib import contextmanager
from time import perf_counter

@contextmanager
def elapsed():
    start = perf_counter()
    try:
        yield
    finally:
        print("seconds",perf_counter()-start)

def sizes(rows):
    for row in rows:
        yield int(row)

with elapsed():
    print(sum(sizes(["400","600"])))
~~~

The decorator turns the one-yield function into a context-manager factory. Code before yield runs at entry, and cleanup runs at exit. A general decorator receives the original function and returns a callable, often a closure. Preserve metadata and exceptions.

**Interview follow-up**  Why can a generator still consume unbounded memory?

A suspended frame can hold large buffers. Downstream list conversion, growing dictionaries or a lagging duplicate iterator can retain the entire stream.

### How do you make a deployment reproducible?

**Syllabus**  Modules · Packages · Imports · Virtual environments · Dependency management

A module is an importable unit and a package groups modules. Imports resolve through configured finders and paths, cache loaded modules and can execute code. A local file named csv.py can shadow the standard library. Factor parsing, domain logic and adapters into distinct modules with a small main entry point.

Create a virtual environment with python3 -m venv .venv in a private project and use its interpreter consistently. Record supported Python and platform versions, pin and review dependencies and test a fresh installation using approved sources. A virtual environment isolates installed packages but cannot isolate operating-system permissions.

**Dependency management**  Create an isolated environment for each utility. Record the supported Python version and reviewed direct and transitive dependencies. Rebuild in a clean environment and run tests on fixed inputs. A lock file reduces version drift, while compatibility tests catch platform differences and changed output behavior.

**Interview follow-up**  What causes a circular import to expose a missing attribute?

One module can observe the other before initialization reaches that definition. Move shared types or configuration into a lower-level module and remove import-time side effects.

### What does the GIL actually protect?

**Syllabus**  Memory management · Reference counting · Garbage collection · GIL and interpreter-version considerations

Conventional CPython uses reference counting and cyclic garbage collection. Freed objects can leave allocator arenas reserved. Compare tracemalloc snapshots, live counts and RSS because native allocations may be invisible to Python-level tracing. Retained queues and caches need explicit bounds.

In ordinary GIL-enabled CPython, a thread generally holds the global interpreter lock while executing Python bytecode. Blocking I/O and some native operations release it. Optional free-threaded builds exist starting with Python 3.13. Verify the actual build, interpreter mode and extension support. Neither mode makes a multi-step check-and-update a transaction.

**Interview follow-up**  How can two threads both apply the same trade?

Both can observe an absent key before either completes the effect. Use one owner or lock for the entire local invariant, plus durable uniqueness across processes and restarts.

### Which concurrency model fits which work?

**Syllabus**  Multithreading · Multiprocessing · asyncio · Futures

Threads fit moderate blocking I/O with synchronous libraries. A process pool can parallelize CPU-heavy pure Python on conventional builds, with serialization and startup costs. Use importable worker functions, guard main and select a compatible start method if required. Platform defaults vary, including changes in Python 3.14. Never assume inherited network clients are safe.

asyncio runs cooperative tasks on an event loop. Tasks yield at operations that suspend. A blocking database call or a CPU loop delays every task on that loop. A Future represents a result or exception available later. Retrieve results to observe worker failures. A waiting timeout need not stop work already running elsewhere.

**Multithreading**  A thread pool can overlap independent blocking I/O. Bound workers and queued work against the connection pool and service capacity. For CPU-heavy Python code on a conventional GIL-enabled interpreter, compare process-based execution while measuring serialization costs. A thread-safe queue does not make a multi-step check and update atomic.

**Interview follow-up**  What goes wrong when every task creates another task without a limit?

Outstanding requests, memory and downstream queues can grow faster than useful completions. Bound concurrency and waiting work separately.

### How do you preserve order and thread safety?

**Syllabus**  Thread safety · Queues · Locks

Partition by a stable order key, pass immutable messages through a bounded queue and let one consumer own each ordered state. Use locks for shared critical sections with a fixed acquisition order. Queue operations can be thread-safe while a sequence of them is not. Use blocking get or handle an empty exception. Avoid testing empty and then assuming a later get must succeed.

On shutdown stop intake, signal completion, drain or record pending work and join workers. Pair every successful queue get with task_done in finally when using task tracking. Record failures separately so joining a queue cannot masquerade as successful booking.

**Interview follow-up**  Why avoid waiting on a second future inside the only pool worker?

If that future needs the same worker the pool deadlocks. Coordinate dependencies in the caller or use a nonblocking composition design.

### Quick revision

Locate the bottleneck and ordering boundary. Concurrency needs a capacity budget, cancellation policy and observable failures.

### Solved practice

**An async program schedules 1,000 tasks. Each calls a synchronous function for 10 ms without yielding. Estimate serial loop blockage.**

Hint — Count actual suspension points.

**Solution**  Around ten seconds of blocking work can accumulate. Use a compatible async client or a bounded executor for blocking I/O and measure event-loop delay. CPU work needs a different parallelism plan.

### Further reading

- [Python / Free-threaded builds](https://docs.python.org/3/howto/free-threading-python.html)
- [Python / Process start methods](https://docs.python.org/3/library/multiprocessing.html)
- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python / Asynchronous I/O](https://docs.python.org/3/library/asyncio.html)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)

---

<a id="ch-17-09"></a>

## 17.09  Python Standard Libraries

Use this standard-library reference to explain why a module belongs in a support tool and what can go wrong at its boundary.

### How should a Python tool invoke another program?

**Syllabus**  os · sys · pathlib · subprocess

os exposes process and operating-system interfaces. sys supplies interpreter information, argument and stream access. pathlib represents paths. subprocess.run launches a child and can enforce status checks and a timeout. Pass a fixed argument list with shell interpretation disabled. Bound captured output and keep credentials out of arguments and exceptions.

~~~python
import os, sys, subprocess
from pathlib import Path
result = subprocess.run([sys.executable,"-c","print(6*7)"],
                        check=True,capture_output=True,text=True,timeout=5)
print(Path.cwd().name,os.name,result.stdout.strip())
~~~

**An operational wrapper**  Read explicit configuration from a controlled environment, resolve a permitted input with pathlib, and run an approved executable with subprocess using an argument list, a timeout and checked status. Separate process launch errors from nonzero exit and incomplete output. Stream a large report to a file instead of collecting all stdout in memory.

**Interview follow-up**  Why use sys.executable here?

It selects the active interpreter, reducing accidental changes in dependencies or Python version.

### How do you measure time and calculate money?

**Syllabus**  datetime · zoneinfo · time · decimal · math · statistics · random

datetime with zoneinfo represents business instants and regional rules. time.monotonic measures elapsed time without wall-clock adjustments within a compatible clock domain. decimal supplies controlled decimal arithmetic. math supplies functions such as isfinite and isclose for approximate models. statistics supports mean and median. random.Random with a seed gives repeatable simulations for a specified implementation and algorithm. It is unsuitable for security tokens.

~~~python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo
from decimal import Decimal, ROUND_HALF_UP
from statistics import median
t = datetime(2026,6,15,14,30,tzinfo=timezone.utc)
print(t.astimezone(ZoneInfo("America/New_York")).isoformat())
print(Decimal("0.005").quantize(Decimal("0.01"),rounding=ROUND_HALF_UP))
print(median([1,1,2,2,800]))
~~~

The instant displays 10:30 with offset −04:00 on that date in New York. The fee rounds to 0.01. The median of 2 ms hides the 800 ms tail. ZoneInfo requires a system zone database or appropriate zone data package.

**Choose time and number types by meaning**  Use timezone-aware datetime and zoneinfo for a reported instant, a monotonic clock for elapsed time and Decimal constructed from strings for decimal cash. Keep the actual currency rounding rule at the posting boundary. Use a local seeded random generator for repeatable simulation and report the distribution of repeated results alongside any mean.

**Interview follow-up**  How would you compare timestamps from two servers?

Retain UTC, precision and synchronization uncertainty. A monotonic clock value from one host cannot be subtracted from another’s to establish network latency.

### Which modules turn a feed into a report?

**Syllabus**  re · csv · json · logging · argparse · collections · itertools · functools

Use argparse for a typed command line, re for bounded field validation, csv and json for their record formats and logging for structured diagnostics with run IDs. collections.Counter summarizes bounded categories. itertools.islice takes a bounded prefix and groupby groups consecutive equal keys. functools.wraps preserves callable metadata and lru_cache can bound repeated pure lookups. Include configuration revision in any cache key and monitor stale entries.

~~~python
from itertools import groupby
rows = ["A","B","A"]
print([(k,len(list(g))) for k,g in groupby(rows)])
~~~

**Build a streaming parser**  Use argparse for required inputs, csv for quoted delimiters, json for named records and re for a bounded format check. A Counter can summarize a finite error vocabulary. itertools.groupby groups adjacent equal keys, so sort first or use an indexed store for arbitrary input order. Keep logging separate from machine-readable report output.

**Interview follow-up**  Why does the code produce two separate A groups?

groupby starts a new group on every key change. Sort by key first or use a Counter when order does not matter.

### What belongs in the concurrency and test toolkit?

**Syllabus**  threading · multiprocessing · concurrent.futures · asyncio · unittest · tempfile

threading supplies locks and events. multiprocessing supplies separate interpreter processes and IPC. concurrent.futures gives a common submission interface to pools. asyncio provides an event loop and cooperative tasks. Choose by blocking behavior, data transfer cost and ordering. unittest provides independent cases, discovery and mock helpers. tempfile creates controlled temporary paths for each test.

~~~python
from concurrent.futures import ThreadPoolExecutor
from tempfile import TemporaryDirectory
from pathlib import Path
with TemporaryDirectory() as root:
    paths = [Path(root)/str(i) for i in range(2)]
    for p in paths:
        p.write_text("E1",encoding="utf-8")
    with ThreadPoolExecutor(max_workers=2) as pool:
        print(list(pool.map(Path.read_text,paths)))
~~~

**Make concurrency testable**  Use a bounded executor to overlap independent blocking calls. Asyncio helps when adapters yield control, but a blocking call on its event loop stalls unrelated tasks. Isolate CPU-intensive work in processes when justified. In unittest, use a temporary directory and control task completion order to prove that the result remains deterministic.

**Interview follow-up**  Why close the executor before leaving the directory context?

Tasks may still need the files. Shut down the dependent resource first, then remove the fixture.

### Quick revision

Select modules by boundary and check time base, precision, resource ownership and determinism.

### Solved practice

**Times are 2, 2, 2, 2 and 992 ms. Compare mean and median.**

Hint — Check the sum and middle observation.

**Solution**  Mean is 200 ms and median 2 ms. Report slow samples and a statistically meaningful tail distribution over a larger window.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-17-10"></a>

## 17.10  Testing and Code Quality

A reconciliation refactor is acceptable only if it preserves identity, quantities, errors and performance on realistic data.

### What tests discriminate between a correct and plausible implementation?

**Syllabus**  Unit testing · pytest · Assertions · Mocking · Fixtures

Unit-test pure transformations with fixed input and independently calculated expectations. pytest fixtures can build isolated inputs and clean them after yield. Parametrize normal, malformed, boundary, replay and conflicting cases. Use unittest.mock to replace a time source or failing adapter where the code looks it up. Keep an integration test against a real disposable store for constraints and transaction semantics.

~~~python
# Save beside fills.py as test_fills.py. Run python3 -m unittest test_fills.
import io, unittest
from decimal import Decimal
from fills import ledger, weighted, SAMPLE
class Cases(unittest.TestCase):
    def test_replay(self):
        rows,_ = ledger(io.StringIO(SAMPLE))
        self.assertEqual(weighted(rows.values()),(1000,Decimal("24.98")))
    def test_conflict(self):
        with self.assertRaises(ValueError):
            ledger(io.StringIO(SAMPLE.replace(",600,",",601,",1)))
~~~

Plain assert is useful for tests, but optimized execution can remove it. Use explicit exceptions for production validation.

**Mocking**  Replace the dependency where the code under test looks it up. Simulate a timeout followed by success, assert the same request identity on both attempts and verify only one booking. Keep a real integration fixture as well. A mock can reproduce assumptions that the actual adapter violates.

**Interview follow-up**  What should a timeout mock simulate beyond raising an exception?

The server may have committed first. Make the fake persist the original key, raise a timeout and require a status check before another attempt.

### How do you debug and refactor without changing behavior?

**Syllabus**  Debugging · Logging · Code organization · Type annotations · Refactoring

Reproduce one failing input with release and configuration. Find the first changed invariant, inspect local variables in a safe environment and record a small regression test before editing. Separate input adapters, validation, pure calculations and output. Type annotations document units and optional values. They need runtime validation at untrusted boundaries.

Keep the old implementation available during comparison. Compare full output by business key, including exception categories and row order where contracted. Log stage counts and bounded identifiers with a correlation key instead of entire messages.

**Debugging and refactoring**  Minimize the failing input to a single repeat or out-of-order report. Capture it as a failing test, isolate parsing from state mutation and rerun the test after each change. For a behavior-preserving refactor, compare complete output records and errors on a frozen corpus, including malformed rows.

**Interview follow-up**  Why can an apparently harmless refactor break a report?

Replacing a list with a set changes multiplicity and iteration order. Changing numeric type can alter rounding. Specify both before optimizing.

### How do you prove performance improved?

**Syllabus**  Complexity analysis · Performance profiling · Error handling · Maintainability

A double loop matching n local and m broker rows costs O(nm). A hash-based join typically uses O(n+m) time with O(n+m) storage. A presorted streaming merge can use bounded working memory per key. Include sorting cost when needed. Profile realistic inputs with cProfile, use perf_counter for elapsed stages and tracemalloc for Python allocation growth. Separate I/O wait from CPU and measure worst-case skew.

Compare repeated runs, memory ceiling and behavior under partial failure. A faster implementation that silently drops conflicting records is invalid. Preserve a small documented function boundary for each recovery decision.

**Maintainability**  Separate parsing, validation, domain transitions and output formatting. A new log dialect should require an adapter and input tests without changing cash arithmetic. Provide a stable error contract and document units on public interfaces. Measure whether a reviewer can trace a rejected row back to the original input.

**Interview follow-up**  Why might a microbenchmark predict the wrong winner?

It can omit parsing, cache misses, serialization and real key distribution. Measure the full workflow as well as the hot function.

### Quick revision

Turn every confirmed defect into a small deterministic test. Measure resource cost and business equivalence together.

### Solved practice

**Two unsorted files have 100,000 rows each. Estimate nested comparisons versus dictionary processing.**

Hint — Consider the worst case of no matches.

**Solution**  A naive nested scan approaches ten billion comparisons. Building one index and probing the other takes about 200,000 row operations on average, plus key costs and memory. Reject duplicate keys explicitly.

### Further reading

- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [pytest / Fixtures and test practice](https://docs.pytest.org/en/stable/)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-11"></a>

## 17.11  Coding practice with a trade ledger

Download fills.py and run python3 fills.py. The example uses one source scope and a UTC-day identity. Extend the key before using a different counterparty policy.

### How do you count arrivals and keep one economic record?

**Syllabus**  String manipulation · Frequency counting · Duplicate detection · Searching and sorting · List and dictionary problems

Normalize only agreed fields. Validate E followed by digits with a full match. A Counter records arrival frequency. A dictionary keyed by UTC day and execution ID retains a frozen Fill value. Identical copies increment the counter but leave the effective ledger unchanged. A differing quantity, order or price raises a conflict. Sorted union keys produce deterministic differences across two ledgers.

**Interview follow-up**  Why not use a binary search on the incoming file?

It requires an appropriate sorted random-access structure. A dictionary fits this bounded one-day case. For sorted large inputs use a merge and validate key runs.

### How does the parser fail safely?

**Syllabus**  File processing · Log parsing · Date manipulation

The reader checks headers, row shape, bounded integer text and timezone-aware timestamps. ISO UTC suffixes become explicit offsets. It converts to UTC before selecting the date. A bad row raises a domain error chained to the original cause. A decoded log timestamp is not necessarily its trading date. Apply the venue calendar and session rules in a real feed.

**Interview follow-up**  What change makes this usable with an actual CSV file?

Open it in text mode with explicit encoding and newline="" and pass the stream to ledger. Validate a sealed input manifest and refuse to publish partial totals on error.

### What results prove the economic calculation?

**Syllabus**  Financial calculations · Order aggregation · Trade matching · Data reconciliation · Object-oriented trading examples

The script aggregates cents with integer products, then uses Decimal for the average. E1 and E2 give 1,000 shares at $24.98. A broker extract intentionally omits E2. The difference lists the 600-share record and a missing counterpart. Separate tests reject conflicting quantity, malformed ID, zero quantity and missing zone. The formal tests in 17.10 import these same functions.

**Practice file**  fills.py

~~~python
"""Run with Python 3.9+. No external packages or network. All prices in cents."""
import csv
import io
import re
from collections import Counter
from dataclasses import dataclass
from datetime import datetime, timezone
from decimal import Decimal
from typing import Iterable

SAMPLE = """date,execution,order,qty,cents
2026-06-15T14:30:00Z,E1,101,400,2495
2026-06-15T14:30:01Z,E2,101,600,2500
2026-06-15T14:30:02Z,E2,101,600,2500
"""

@dataclass(frozen=True)
class Fill:
    order: int
    qty: int
    cents: int

def records(lines: Iterable[str]):
    reader = csv.DictReader(lines)
    if reader.fieldnames != ["date","execution","order","qty","cents"]:
        raise ValueError("unexpected columns")
    for number,row in enumerate(reader,2):
        try:
            if None in row or not re.fullmatch(r"E[0-9]+",row["execution"]):
                raise ValueError("bad identifier or shape")
            stamp = datetime.fromisoformat(row["date"].replace("Z","+00:00"))
            if stamp.tzinfo is None:
                raise ValueError("missing timezone")
            key = (stamp.astimezone(timezone.utc).date(),row["execution"])
            values = [row[k] for k in ("order","qty","cents")]
            if not all(re.fullmatch(r"[1-9][0-9]{0,8}",s) for s in values):
                raise ValueError("expected positive integers")
            yield key,Fill(*map(int,values))
        except (ValueError,TypeError,AttributeError) as exc:
            raise ValueError(f"bad record {number}") from exc

def ledger(lines):
    result, counts = {}, Counter()
    for key,fill in records(lines):
        counts[key] += 1
        if key in result and result[key] != fill:
            raise ValueError(f"conflicting execution {key}")
        result[key] = fill
    return result,counts

def compare(left,right):
    return [(k,left.get(k),right.get(k)) for k in sorted(left.keys() | right.keys())
            if left.get(k) != right.get(k)]

def weighted(fills):
    units = cash = 0
    for f in fills:
        units += f.qty
        cash += f.qty*f.cents
    if not units:
        raise ValueError("no shares")
    return units,Decimal(cash)/(100*units)

if __name__ == "__main__":
    own,counts = ledger(io.StringIO(SAMPLE))
    print("repeats",sorted(k[1] for k,n in counts.items() if n>1))
    print("quantity and USD average",weighted(own.values()))
    print("by order",Counter(f.order for f in own.values()))
    broker,_ = ledger(io.StringIO(SAMPLE.splitlines()[0]+"\n"+SAMPLE.splitlines()[1]+"\n"))
    diff = compare(own,broker)
    print("unmatched",[(k[1],a,b) for k,a,b in diff])
    assert weighted(own.values()) == (1000,Decimal("24.98"))
    assert len(diff)==1 and diff[0][0][1]=="E2"
    for bad in [SAMPLE.replace(",600,",",601,",1),SAMPLE.replace("E1","bad"),
                SAMPLE.replace(",400,",",0,"),SAMPLE.replace("Z","",1)]:
        try:
            ledger(io.StringIO(bad))
        except ValueError as e:
            print("rejected",e)
        else:
            raise AssertionError("invalid fixture accepted")
~~~

**Interview follow-up**  What is the main scaling limitation?

The file iterates lazily but the ledger and counts retain all distinct keys. Bound by partition, persist canonical keys or merge sorted inputs. Keep the correction window long enough.

### Quick revision

Keep the input parser, economic model, aggregation and comparison independently testable.

### Solved practice

**Change the second E2 delivery to 601 shares. Why must the result fail before comparison?**

Hint — Separate duplicate transport from conflicting content.

**Solution**  The same day and execution identity now map to two economic payloads. The script raises ValueError and refuses a new average. A confirmed correction must be represented separately.

**The sample gains a new independent 200-share fill at 2,510 cents on order 101. What average should a pure fill calculator return?**

Hint — Use the original 2,498,000 cents and add the new amount.

**Solution**  Total 3,000,000 cents over 1,200 shares gives $25. A separate order validator should flag an overfill if the original target stayed at 1,000.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)

### Mock interview • The missing acknowledgement

An interviewer gives you an iterator with three O17 deliveries. E41 has 400 shares at 2,495 cents. E42 has 200 at 2,500 and repeats exactly. A fourth test row reuses E42 with 201 shares.

#### Scenario • Describe a one-pass Python solution and the test that prevents silent corruption.

I would map a scoped key tuple to immutable order, quantity and price. On first occurrence I add signed units and integer cash. On an exact repeat I increment a delivery counter only. On a conflicting payload I retain evidence and fail validation before publishing totals. The three-row test expects two keys, one repeat, 600 shares and 1,498,000 cents. The fourth row must produce a conflict and no approved report. Average runtime is linear in deliveries and memory is proportional to distinct active keys.

**Follow-up**  How would you handle a file too large for this dictionary?

Partition on the stable key so every copy meets in one partition, or use external sorting or a persistent unique-key store. Align checkpoint and results and test a duplicate crossing the chunk boundary.
