# TradePrep practical projects

All 22 projects work on fictional data in an isolated local process. Extract the entire folder before running a command. Keep the files together. Use Python 3.9 or newer with SQLite support. Project 18 and the full verification suite also use Bash. On Windows, use a local environment with Python and Bash, such as WSL. No installation of Python packages, exchange client, external database, cloud account or network service is required.

## Start here

Open a terminal in the folder containing run.py. Use python instead of python3 if that is the name of your Python 3 interpreter.

~~~sh
python3 run.py 01
python3 run.py 01 1
python3 run.py 01 2
python3 run.py test
python3 verify.py
~~~

The first argument selects the project. The second selects one of three scenarios numbered 0, 1 and 2. Omitting it selects 0. The first command matches 70 shares against two sellers. The second gives the earlier seller a replacement that loses priority. The third sweeps the available asks and expires the remainder.

The test command runs all scenarios and each module’s assertions. The verification command also checks the recorded results under expected/ against new executions. JSON object fields can have a different order on different systems. A SQLite query planner can reasonably choose a different access path. Review the indexed indicator separately if that occurs. Use ordinary Python without optimization for the assertions.

## Test a boundary

Each module ends with an extra test marked “Boundary check”. Predict the result in the guide before reading the assertions. The test covers a failure or edge case beyond the three recorded scenarios. The exact check runs in both the project tests and the verification command. When adapting a fixture, keep the original expected results until you have independently verified any intentional change.

## Try an investigation

~~~sh
python3 run.py 20 play
python3 run.py 22 desk
python3 p17.py orders.log report01
printf '1 200 85 100 89 100 89 120 1\n' | bash health.sh
~~~

The first command asks for a case and four choices. The second prompts for a size and failure mode, then sends a request through an in-process order API. The third writes reports to a new folder. Choose a new name on a repeat run. The last example deliberately reports high CPU and returns status 1. The health script evaluates a supplied sample and never inspects your computer.

## Contents

- [01  Equity Order Matching Engine](#project-01)
- [02  Simulated OMS](#project-02)
- [03  Simulated EMS](#project-03)
- [04  FIX Message Parser](#project-04)
- [05  FIX Session Simulator](#project-05)
- [06  FIX Order Lifecycle Analyzer](#project-06)
- [07  Market Data Simulator](#project-07)
- [08  Algorithmic Trading Simulator](#project-08)
- [09  Bond Pricing System](#project-09)
- [10  Futures Trading Simulator](#project-10)
- [11  Options Analytics System](#project-11)
- [12  Crypto Exchange Simulator](#project-12)
- [13  FX Trading Calculator](#project-13)
- [14  Swap Cash-Flow Generator](#project-14)
- [15  Additional Financial Product Simulations](#project-15)
- [16  SQL Trade Reconciliation System](#project-16)
- [17  Python Log Analysis Utility](#project-17)
- [18  Bash Production Health Checker](#project-18)
- [19  Monitoring and Alerting System](#project-19)
- [20  Production Incident Simulator](#project-20)
- [21  Complete Client Onboarding Simulation](#project-21)
- [22  Integrated Trading Platform Capstone](#project-22)

---

<a id="project-01"></a>

## 01  Equity Order Matching Engine

Build a deterministic continuous market for ALD. At any instant you should be able to explain which order traded, why it was first and how much remains. This venue uses price before arrival and executes at the resting price. All replacements lose priority under this exercise’s rules.

### Requirements

- Maintain buy and sell order books.
- Implement price-time priority.
- Handle limit and market orders.
- Generate executions.
- Handle partial fills.
- Support cancellation and replacement.
- Maintain audit history.
- Calculate market depth.
- Test edge cases.

### Architecture

Incoming ticket → validation → opposite book → executions → resting remainder or expiry → audit and depth

### Inputs and local setup

Three asks arrive in order. A offers 40 at 1,000 cents, B offers 50 at 1,000 and C offers 60 at 1,002. X wants 70 at a maximum of 1,000. Predict which seller remains at the best price before opening the trace.

Keep these files beside run.py in the extracted folder. p01.py.

~~~sh
python3 run.py 01
python3 run.py 01 1
python3 run.py 01 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Validate before changing priority or reserving a reference

Use integer cents and integer shares. Store the identities of completed orders separately from the working map. A repeated reference must fail even after the original leaves the book. Record arrival by the serial audit position so equal timestamps cannot change priority.

p01.py · line 1

~~~python
"""Continuous book for one fictional symbol. Prices are positive integer cents."""
from collections import Counter


# Step 1. Validate before changing priority or reserving a reference
class Book:
    def __init__(self):
        self.live = {}
        self.seen = set()
        self.audit = []
        self.fills = []

    def validate(self, ref, side, qty, price):
        if not ref or ref in self.seen or side not in ("B", "S"):
            raise ValueError("identity or side")
        if type(qty) is not int or qty <= 0:
            raise ValueError("quantity")
        if price is not None and (type(price) is not int or price <= 0):
            raise ValueError("price")
~~~

#### 2. Rank contra orders and trade at the resting price

For a buy, sort sellers by ascending price then arrival. For a sell, negate bid prices to put the largest first. Stop at the first unacceptable price because later levels cannot improve. A trade removes min(incoming, resting) from both sides and creates one execution identity. Only a priced remainder may rest.

p01.py · line 21

~~~python
    # Step 2. Rank contra orders and trade at the resting price
    def submit(self, ref, side, qty, price=None):
        self.validate(ref, side, qty, price)
        self.seen.add(ref)
        self.audit.append(("NEW", ref, side, qty, price))
        direction = 1 if side == "B" else -1
        offers = [x for x in self.live.values() if x["side"] != side]
        offers.sort(key=lambda x: (direction * x["px"], x["arrival"]))
        trades = []
        for x in offers:
            if not qty or (price is not None and direction * (x["px"] - price) > 0):
                break
            size = min(qty, x["left"])
            qty -= size
            x["left"] -= size
            trade = (f"E{len(self.fills)+1}", x["ref"], ref, size, x["px"])
            trades.append(trade)
            self.fills.append(trade)
            self.audit.append(("FILL",) + trade)
            if x["left"] == 0:
                del self.live[x["ref"]]
        if qty and price is not None:
            self.live[ref] = dict(ref=ref, side=side, left=qty, px=price,
                                  arrival=len(self.audit))
        elif qty:
            self.audit.append(("EXPIRE", ref, qty))
        return trades
~~~

#### 3. Amend a working order and expose aggregated depth

A cancellation removes future eligibility while preserving history. Validate the new reference, price and working quantity before removing the old order. The new quantity means desired remaining size. Add leaves by price for depth. A book with long queues needs a price index, FIFO queues and direct cancellation handles to avoid sorting the entire opposite side on every arrival.

p01.py · line 49

~~~python
    # Step 3. Amend a working order and expose aggregated depth
    def cancel(self, ref):
        old = self.live.pop(ref)
        self.audit.append(("CANCEL", ref, old["left"]))
        return old

    def replace(self, old, new, leaves, price):
        side = self.live[old]["side"]
        self.validate(new, side, leaves, price)
        if price is None:
            raise ValueError("replacement must be a limit")
        self.cancel(old)
        self.audit.append(("REPLACE", old, new))
        return self.submit(new, side, leaves, price)

    def depth(self, side):
        levels = Counter()
        for x in self.live.values():
            if x["side"] == side:
                levels[x["px"]] += x["left"]
        return sorted(levels.items(), reverse=side == "B")
~~~

#### 4. Replay a queue with one controlled change

Trace X by hand. After taking A, X needs 30. B retains 20 and C stays untouched. Verify 150 initial shares offered = 70 executed + 80 remaining. A last-trade price without the audit references cannot prove time priority.

p01.py · line 72

~~~python
# Step 4. Replay a queue with one controlled change
def run(case=0):
    b = Book()
    for ref, size, price in [("A", 40, 1000), ("B", 50, 1000), ("C", 60, 1002)]:
        b.submit(ref, "S", size, price)
    if case == 1:
        b.replace("A", "A2", 40, 1000)
    if case == 2:
        b.cancel("B")
    trades = b.submit("X", "B", 180 if case == 2 else 70,
                      None if case == 2 else 1000)
    return dict(fills=trades, asks=b.depth("S"), history=b.audit)
~~~

### Results to reproduce

#### 0  Equal prices

**Expected result**  A fills 40, then B fills 30. Best ask depth is 20.

The earlier seller has precedence at a tied price.

#### 1  Replace A

**Expected result**  B fills 50 before A2 fills 20.

Losing the original arrival position matters even with an unchanged limit.

#### 2  Market sweep

**Expected result**  B is cancelled. X fills 100 and the unfilled 80 expire.

A market order has no resting price in this venue.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/01.json.

~~~python
def test():
    assert [x[3] for x in run()["fills"]] == [40, 30]
    assert run(1)["fills"][0][1] == "B"
    assert run(2)["history"][-1] == ("EXPIRE", "X", 80)
    b = Book()
    b.submit("A", "B", 12, 20)
    try:
        b.replace("A", "R", -1, 20)
    except ValueError:
        pass
    else:
        raise AssertionError("bad replace accepted")
    assert b.depth("B") == [(20, 12)]
    assert b.submit("X", "S", 4, 21) == []
    assert b.submit("Y", "S", 6, 20)[0][4] == 20

    # Boundary check · Bid priority and conservation
    b = Book()
    b.submit("L","B",7,99)
    b.submit("H","B",10,100)
    trades = b.submit("S","S",13,99)
    assert [x[1:] for x in trades] == [("H","S",10,100),("L","S",3,99)]
    assert b.depth("B") == [(99,4)]
~~~

### Boundary test · Bid priority and conservation

A sell for 13 meets bids of 7 at 99 and 10 at 100. What survives?

The 100 bid receives 10 before the earlier 99 bid receives 3. Four remain at 99. Assert maker IDs, prices and residual depth together. A check of total volume alone would pass even with reversed priority.

### Failure investigation

A replacement with a negative size must leave the old order intact. Try it on a live order, catch the validation error and compare the depth and final audit row. A missing old order means validation happened too late.

### Change one input

**What changes if X instead bids for 120 at 1,002 in the original book?**

A fills 40, B 50 and C 30. The cost is 120,060 cents, average 1,000.5 cents. Exactly 30 remain offered by C.

### Interview practice

**Can two machines match the same symbol independently?**

Both could allocate the same resting quantity. Establish a single ordered decision stream for the instrument and replicate the decisions for recovery.

**What would you persist for deterministic replay?**

Persist ordered accepted instructions, rule versions, stable identifiers and control outcomes. Rebuild from a known checkpoint and compare both executions and remaining depth.

### Further reading

- [SEC Investor.gov · Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [BIS · Market liquidity and stress](https://www.bis.org/publ/r_qt0011e.pdf)
- [Python / Tutorial](https://docs.python.org/3/tutorial/)

---

<a id="project-02"></a>

## 02  Simulated OMS

Create a buy-only order manager that survives a restart and keeps an execution history independent of the order summary. One SQLite file represents one account and one trading day. The test checks outstanding order value, not portfolio-wide credit.

### Requirements

- Create orders.
- Validate orders.
- Apply risk controls.
- Maintain order state.
- Generate order identifiers.
- Route orders.
- Process executions.
- Update positions.
- Maintain execution history.
- Persist records.
- Reconcile order states.

### Architecture

Client reference → risk reservation → internal ID → broker route → transactional execution journal → position → reconciliation

### Inputs and local setup

P1 is a request for 100 ALD at a cap of 1,010 cents. A reports X1 for 40 at 1,000, then X2 for 60 at 1,001. Reopen the database between reports. Replaying X1 is intentional.

Keep these files beside run.py in the extracted folder. p02.py.

~~~sh
python3 run.py 02
python3 run.py 02 1
python3 run.py 02 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Persist intent and constrain fill identity

Store unique intent references on orders and enforce the execution identity at the database boundary. In this profile an execution ID is unique within a venue for the file’s day. Keep positions as a projection that can be rebuilt by summing accepted fills. The file is temporary for the demonstration. Supply a new local path to OMS to keep a training ledger.

p02.py · line 1

~~~python
"""Small durable order manager. One account, long purchases only."""
import sqlite3
from tempfile import TemporaryDirectory
from pathlib import Path


# Step 1. Persist intent and constrain fill identity
class OMS:
    def __init__(self, path=":memory:"):
        self.db = sqlite3.connect(path)
        self.db.execute("PRAGMA foreign_keys=ON")
        self.db.executescript("""
          CREATE TABLE IF NOT EXISTS orders(
            id INTEGER PRIMARY KEY, ref TEXT UNIQUE, symbol TEXT,
            qty INTEGER, cap INTEGER, filled INTEGER DEFAULT 0,
            state TEXT DEFAULT 'NEW', route TEXT);
          CREATE TABLE IF NOT EXISTS fills(
            venue TEXT, eid TEXT, oid INTEGER REFERENCES orders(id),
            qty INTEGER, px INTEGER, PRIMARY KEY(venue,eid));
          CREATE TABLE IF NOT EXISTS positions(symbol TEXT PRIMARY KEY, qty INTEGER);
        """)
~~~

#### 2. Check individual and outstanding exposure before acceptance

Start a write transaction before looking up P1 or measuring reservations. The same P1 and terms return the same ID. Changed terms require an explicit amendment workflow. Reserve leaves times cap on existing orders, add the incoming amount and reject over 500,000 cents or 500 shares per order. Routing is a conditional NEW-to-ROUTED update.

p02.py · line 23

~~~python
    # Step 2. Check individual and outstanding exposure before acceptance
    def create(self, ref, symbol, qty, cap):
        if not ref or symbol != "ALD" or any(type(x) is not int or x <= 0 for x in (qty, cap)):
            raise ValueError("reference data or size")
        with self.db as d:
            d.execute("BEGIN IMMEDIATE")
            previous = d.execute("SELECT id,symbol,qty,cap FROM orders WHERE ref=?", (ref,)).fetchone()
            if previous:
                if previous[1:] != (symbol, qty, cap):
                    raise ValueError("conflicting intent")
                return previous[0]
            used = d.execute("SELECT IFNULL(SUM((qty-filled)*cap),0) FROM orders").fetchone()[0]
            if qty > 500 or used + qty*cap > 500000:
                raise ValueError("risk limit")
            return d.execute("INSERT INTO orders(ref,symbol,qty,cap) VALUES(?,?,?,?)",
                             (ref, symbol, qty, cap)).lastrowid

    def route(self, oid, venue):
        if venue not in ("A", "B"):
            raise ValueError("unapproved route")
        with self.db as d:
            changed = d.execute("UPDATE orders SET route=?,state='ROUTED' WHERE id=? AND state='NEW'",
                                (venue, oid)).rowcount
            if changed != 1:
                raise ValueError("invalid transition")
~~~

#### 3. Apply all effects in one transaction

Check replay content before terminal-state rules so a duplicate final fill does not appear to be an overfill. A new execution must match the approved route, be within the cap and keep cumulative size within the order. Commit order summary, unique fill and position together. Raising an error rolls back the transaction.

p02.py · line 49

~~~python
    # Step 3. Apply all effects in one transaction
    def fill(self, oid, venue, eid, qty, px):
        if not eid or any(type(n) is not int or n <= 0 for n in (qty, px)):
            raise ValueError("execution input")
        with self.db as d:
            d.execute("BEGIN IMMEDIATE")
            row = d.execute("SELECT oid,qty,px FROM fills WHERE venue=? AND eid=?",
                            (venue, eid)).fetchone()
            if row:
                if row != (oid, qty, px):
                    raise ValueError("conflicting execution")
                return "REPLAY"
            changed = d.execute("""
              UPDATE orders SET filled=filled+?,
                state=CASE WHEN filled+?=qty THEN 'FILLED' ELSE 'PARTIAL' END
              WHERE id=? AND route=? AND state IN ('ROUTED','PARTIAL')
              AND filled+?<=qty AND cap>=?""", (qty, qty, oid, venue, qty, px)).rowcount
            if not changed:
                raise ValueError("invalid execution")
            d.execute("INSERT INTO fills VALUES(?,?,?,?,?)", (venue, eid, oid, qty, px))
            symbol = d.execute("SELECT symbol FROM orders WHERE id=?", (oid,)).fetchone()[0]
            d.execute("""INSERT INTO positions VALUES(?,?) ON CONFLICT(symbol)
                         DO UPDATE SET qty=qty+excluded.qty""", (symbol, qty))
            return "POSTED"
~~~

#### 4. Compare stored state, durable fills and independent broker quantity

Compute the accepted quantity from raw fills and compare it separately with the summary and broker total. A state label is insufficient. A FILLED order with a total below its requested size is inconsistent even when the broker and ledger agree with each other. For the release check, compare the complete positions table with grouped execution quantities. This independent control assumes a flat opening position and buys only. A corrupted projection can otherwise pass the individual order check.

p02.py · line 74

~~~python
    # Step 4. Compare stored state, durable fills and independent broker quantity
    def reconcile(self, oid, broker_qty):
        qty, booked, state, total = self.db.execute("""
          SELECT o.qty, o.filled, o.state, COALESCE(SUM(f.qty),0)
          FROM orders o LEFT JOIN fills f ON f.oid=o.id WHERE o.id=? GROUP BY o.id""",
          (oid,)).fetchone()
        valid = (state in ("ROUTED", "NEW") if not total else
                 state == ("FILLED" if total == qty else "PARTIAL"))
        return dict(state=state, ledger=total, broker=broker_qty,
                    match=valid and booked == total == broker_qty and self.balanced())
~~~

#### 5. Close the connection and verify the reopened book

Close and reopen the same file, replay the previous message and inspect the actions. POSTED, REPLAY, POSTED should advance position only twice. In a wider system, publish downstream updates from a durable outbox committed alongside the fill.

p02.py · line 86

~~~python
# Step 5. Close the connection and verify the reopened book
    def balanced(self):
        # This lab starts flat and records buys only. Compare the entire book.
        actual = dict(self.db.execute("SELECT symbol,qty FROM positions"))
        ledger = dict(self.db.execute("""
            SELECT symbol,SUM(f.qty) FROM orders o JOIN fills f ON f.oid=o.id
            GROUP BY symbol"""))
        return actual == ledger


def run(case=0):
    with TemporaryDirectory() as folder:
        path = Path(folder)/"orders.db"
        m = OMS(path)
        oid = m.create("P1", "ALD", 100, 1010)
        m.route(oid, "A")
        actions = [m.fill(oid, "A", "X1", 40, 1000)]
        m.db.close()
        m = OMS(path)
        try:
            actions.append(m.fill(oid, "A", "X1", 40, 1000))
            if case != 1:
                actions.append(m.fill(oid, "A", "X2", 60, 1001))
            return dict(id=oid, actions=actions,
                        position=m.db.execute("SELECT qty FROM positions").fetchone()[0],
                        check=m.reconcile(oid, [100,40,90][case]))
        finally:
            m.db.close()
~~~

### Results to reproduce

#### 0  Restart and replay

**Expected result**  The final position is 100 and all quantities agree.

Reopening does not erase the durable execution identity.

#### 1  Partial day

**Expected result**  40 shares are booked and 60 remain working.

A nonterminal order can still reconcile correctly.

#### 2  Broker disagreement

**Expected result**  The local position is 100 and the broker says 90. Match is false.

Investigate corrections, timing and independent execution details before changing a balance.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/02.json.

~~~python
def test():
    assert run()["position"] == 100 and run(1)["check"]["state"] == "PARTIAL"
    assert not run(2)["check"]["match"]
    m = OMS()
    oid = m.create("A", "ALD", 400, 1000)
    assert oid == m.create("A", "ALD", 400, 1000)
    m.route(oid, "A")
    for fn in (lambda: m.create("B","ALD",200,1000), lambda: m.fill(oid,"A","E",401,999)):
        try:
            fn()
        except ValueError:
            continue
        raise AssertionError("limit ignored")
    assert m.reconcile(oid, 0)["match"]
    m.db.close()

    # Boundary check · Position drift after a valid fill
    m = OMS()
    try:
        oid = m.create("D","ALD",3,10)
        m.route(oid,"A")
        m.fill(oid,"A","X",3,10)
        assert m.reconcile(oid,3)["match"]
        m.db.execute("UPDATE positions SET qty=2")
        assert not m.reconcile(oid,3)["match"]
    finally:
        m.db.close()
~~~

### Boundary test · Position drift after a valid fill

Can a reconciled order still hide a wrong position?

Start flat, route three shares, book three and change only the position projection to two. Both execution sources still say three. Rebuild the symbol total across orders and hold on disagreement. A two-sided book would start with an opening balance and sign each movement.

### Failure investigation

Simulate an execution above the cap or a fill for 101 shares. The guarded update should affect no rows and the fill and position must remain unchanged. A failed validation of a real broker report would require quarantine and escalation because the economic obligation might still exist.

### Change one input

**After 40 fills, how much of the 500,000-cent reservation limit remains?**

Open exposure is 60 × 1,010 = 60,600 cents. There are 439,400 cents available under this narrow rule. The filled position would also count in a portfolio risk model.

### Interview practice

**Why separate an order reference from its execution IDs?**

A single accepted order can accumulate several distinct trades. Using only order ID for duplicate detection would discard legitimate partial fills.

**What fails if the risk check runs before the transaction?**

Two submissions can read the same unused capacity and both pass. Serialize the decision on the risk bucket or make the reservation an atomic conditional write.

### Further reading

- [SEC Investor.gov · Order types](https://www.investor.gov/introduction-investing/investing-basics/how-stock-markets-work/types-orders)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [AWS · Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

---

<a id="project-03"></a>

## 03  Simulated EMS

Build an execution manager for one parent buy. It translates instructions into broker-specific children. Compare outcomes using visible price, incremental fees, freshness, permissions and measured response time. This is a deterministic decision exercise with immediate simulated fills.

### Requirements

- Display broker routes.
- Display market data.
- Manage execution instructions.
- Select execution strategies.
- Track child orders.
- Monitor execution quality.
- Compare brokers.

### Architecture

Broker quotes → eligibility and price cap → cost or speed ranking → children → fill accounting → execution quality

### Inputs and local setup

Buy 120 shares with a 1,001-cent cap. A and B both quote 1,000. A shows 80 with a 0.8-cent fee and 7 ms delay. B shows 70 with a 0.1-cent fee and 25 ms delay. C is cheaper and ineligible.

Keep these files beside run.py in the extracted folder. p03.py.

~~~sh
python3 run.py 03
python3 run.py 03 1
python3 run.py 03 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Freeze a quote with size, access and observed latency

Capture every quote as an immutable observation. A reproducible decision needs the prices and permissions available at decision time. Record age separately from latency. One measures how old the data is and the other estimates the response path. The input contract accepts one current quote per broker. Consolidate a multi-level feed before invoking this planner or supply distinct level identities and fee terms.

p03.py · line 1

~~~python
"""Simulated buy-side execution ticket. Costs in cents per share."""
from dataclasses import dataclass, asdict


# Step 1. Freeze a quote with size, access and observed latency
@dataclass(frozen=True)
class Quote:
    broker: str
    ask: int
    size: int
    fee: float
    age_ms: int
    latency_ms: int
    allowed: bool = True
~~~

#### 2. Filter hard constraints before applying the ranking policy

Remove ineligible brokers, depleted sizes, observations older than 100 ms and prices above limit. A fast, cheaper route can fail this stage. Sort survivors by effective cost or response time with a deterministic secondary criterion. Subtract each assigned size from the remaining parent quantity.

p03.py · line 17

~~~python
# Step 2. Filter hard constraints before applying the ranking policy
def plan(parent, qty, cap, quotes, policy="cost"):
    if not parent or type(qty) is not int or qty <= 0 or policy not in ("cost", "speed"):
        raise ValueError("instruction")
    if any(type(q.size) is not int or q.size < 0 or q.latency_ms < 0 for q in quotes):
        raise ValueError("quote units or latency")
    if len({q.broker for q in quotes}) != len(quotes):
        raise ValueError("supply one current quote per broker")
    candidates = [q for q in quotes if q.allowed and 0 <= q.age_ms <= 100
                  and 0 < q.ask <= cap and q.size > 0]
    def score(q):
        cost = q.ask + q.fee
        return (cost, q.latency_ms) if policy == "cost" else (q.latency_ms, cost)
    children = []
    for i, q in enumerate(sorted(candidates, key=score), 1):
        size = min(qty, q.size)
        children.append(dict(ref=f"{parent}-{i}", route=q.broker, qty=size, limit=q.ask))
        qty -= size
        if not qty:
            break
    return children, qty
~~~

#### 3. Match acknowledgements to child tickets and benchmark filled shares

Use a child reference to apply each fill to the correct unfilled quantity. Reject impossible size and price before measuring performance. For this buy, fee-inclusive basis points equal 10,000 times the ratio of average all-in price to arrival price minus 10,000. A blank result is appropriate when nothing traded.

p03.py · line 40

~~~python
# Step 3. Match acknowledgements to child tickets and benchmark filled shares
def performance(children, reports, quotes, arrival):
    if len({q.broker for q in quotes}) != len(quotes):
        raise ValueError("ambiguous broker fee")
    if arrival <= 0:
        raise ValueError("positive arrival price required")
    fees = {q.broker: q.fee for q in quotes}
    done = cost = 0
    remaining = {c["ref"]: c["qty"] for c in children}
    for ref, qty, price in reports:
        child = next((c for c in children if c["ref"] == ref), None)
        if child is None:
            raise ValueError("unknown child")
        if type(qty) is not int or not 0 < qty <= remaining[ref] or not 0 < price <= child["limit"]:
            raise ValueError("report violates ticket")
        remaining[ref] -= qty
        done += qty
        cost += qty * (price + fees[child["route"]])
    return dict(executed=done, child_leaves=remaining,
                cost_bps=round((cost/done/arrival-1)*10000, 3) if done else None)
~~~

#### 4. Compare the policy on identical quotes, then age one feed

At the same displayed price, using B for 70 and A for 50 costs 7 + 40 = 47 cents above arrival. Divide by 120,000 cents and scale by 10,000. The speed alternative takes A first. Both fill, so the comparison has equal size here.

p03.py · line 62

~~~python
# Step 4. Compare the policy on identical quotes, then age one feed
def run(case=0):
    quotes = [Quote("A", 1000, 80, 0.8, 5, 7), Quote("B", 1000, 70, 0.1, 160 if case==2 else 9, 25),
              Quote("C", 999, 200, 0, 8, 2, False)]
    policy = "speed" if case == 1 else "cost"
    children, held = plan("P1", 120, 1001, quotes, policy)
    reports = [(c["ref"], c["qty"], c["limit"]) for c in children]
    return dict(quotes=[asdict(q) for q in quotes], strategy=policy, children=children,
                held=held, quality=performance(children, reports, quotes, 1000))
~~~

### Results to reproduce

#### 0  Lowest cost

**Expected result**  B gets 70 and A gets 50. Cost is 3.917 bp.

Fees break the tie in displayed prices.

#### 1  Lowest latency

**Expected result**  A gets 80 and B gets 40. Cost rises to 5.667 bp.

The policy values response time over the extra fee.

#### 2  B goes stale

**Expected result**  A fills 80. The remaining 40 stay unassigned.

Held parent size differs from a working child. Check both before rerouting.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/03.json.

~~~python
def test():
    assert run()["children"][0]["route"] == "B"
    assert run(1)["quality"]["cost_bps"] > run()["quality"]["cost_bps"]
    assert run(2)["held"] == 40
    assert plan("X", 1, 999, [Quote("A",1000,1,0,1,1)]) == ([], 1)

    # Boundary check · Quote identity and available size
    q = Quote("A",100,10,0,1,1)
    try:
        plan("P",20,100,[q,q])
    except ValueError:
        pass
    else:
        raise AssertionError("counted the quote twice")
~~~

### Boundary test · Quote identity and available size

Two records show the same broker offering 10. Can the parent route 20?

A repeated snapshot would double apparent liquidity and the later fee could overwrite the earlier fee. This one-level model rejects ambiguous input. A deeper model needs a level identifier, feed sequence, update semantics and the fee version used for each child.

### Failure investigation

A stale child acknowledgement creates uncertainty about live quantity. Reserve it against the parent until the broker confirms status. Otherwise the same 40 shares could be assigned twice. The immediate-fill fixture deliberately excludes this asynchronous state.

### Change one input

**Set B’s fee to one cent, leave both quotes fresh and rank by cost. Who goes first?**

A now has the lower fee. It fills 80 and B fills 40. Total fees are 104 cents, about 8.667 bp against arrival.

### Interview practice

**Why can the cheapest filled average be misleading?**

It may represent only easy fills. Compare completion, opportunity cost of remaining quantity, rejections and time alongside fees.

**What should a broker comparison control for?**

Match comparable order size, urgency, liquidity, instrument and time of day. Separate routing selection effects from broker outcomes.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [FINRA · Rule 5310](https://www.finra.org/rules-guidance/rulebooks/finra-rules/5310)
- [SEC / Order execution quality measures](https://www.sec.gov/files/rules/final/2024/34-99679.pdf)

---

<a id="project-04"></a>

## 04  FIX Message Parser

Implement a byte-oriented decoder for a deliberately small FIX 4.4 profile. Recognize a new order, execution report or heartbeat and retain repeated party fields. The training parser consumes exactly one complete ASCII frame per call.

### Requirements

- Parse raw FIX messages.
- Identify message type.
- Decode tags.
- Handle repeating groups.
- Validate selected required fields.
- Calculate BodyLength and CheckSum.
- Produce readable output.
- Identify malformed messages.

### Architecture

Ordered fields → SOH-delimited bytes → length and checksum → framing checks → group boundaries → named output

### Inputs and local setup

Encode a limit buy for 50 ALD at 10.00 with two parties. The printed vertical bars represent the actual single-byte delimiter 0x01. Calculate on the raw bytes before producing the display string.

Keep these files beside run.py in the extracted folder. p04.py.

~~~sh
python3 run.py 04
python3 run.py 04 1
python3 run.py 04 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Work with bytes and preserve field order

Represent fields as ordered pairs. A dictionary would lose repeated 448 values. BodyLength is the byte count after the delimiter ending tag 9 through the delimiter immediately before tag 10. Prefix the body with 8 and 9. Sum all bytes before tag 10 modulo 256, then write three digits and the final delimiter.

p04.py · line 1

~~~python
"""Strict ASCII FIX 4.4 teaching profile. No raw-data fields or nested groups."""
SOH = b"\x01"
NAMES = {35:"MsgType", 49:"SenderCompID", 56:"TargetCompID", 34:"MsgSeqNum",
         52:"SendingTime", 11:"ClOrdID", 55:"Symbol", 54:"Side", 38:"OrderQty",
         40:"OrdType", 44:"Price", 60:"TransactTime", 453:"NoPartyIDs",
         448:"PartyID", 447:"PartyIDSource", 452:"PartyRole", 17:"ExecID",
         37:"OrderID", 150:"ExecType", 39:"OrdStatus", 32:"LastQty",
         31:"LastPx", 14:"CumQty", 151:"LeavesQty"}
TYPES = {"D":"NewOrderSingle", "8":"ExecutionReport", "0":"Heartbeat"}


# Step 1. Work with bytes and preserve field order
def encode(fields):
    chunks = []
    for tag, value in fields:
        raw = str(value).encode("ascii")
        if not raw or SOH in raw:
            raise ValueError("invalid value")
        chunks.append(str(tag).encode() + b"=" + raw + SOH)
    body = b"".join(chunks)
    frame = b"8=FIX.4.4" + SOH + f"9={len(body)}".encode() + SOH + body
    return frame + ("10=%03d" % (sum(frame) % 256)).encode() + SOH


def header(kind, seq, sender="DESK", target="SIM"):
    return [(35,kind),(49,sender),(56,target),(34,seq),(52,"20260302-09:30:00.000")]
~~~

#### 2. Check the envelope before interpreting business fields

Read 8 and 9 first, take the fixed seven-byte checksum trailer and compare measured body size with the supplied size. Compute the expected trailer independently. Split each remaining field only on the first equals sign. Check that 35 leads the body. Text display length can differ from encoded byte length.

p04.py · line 29

~~~python
# Step 2. Check the envelope before interpreting business fields
def parse(raw):
    first, size, rest = raw.split(SOH, 2)
    if first != b"8=FIX.4.4" or not size.startswith(b"9=") or not size[2:].isdigit():
        raise ValueError("invalid header")
    body, trailer = rest[:-7], rest[-7:]
    if not body.endswith(SOH) or len(body) != int(size[2:]):
        raise ValueError("BodyLength")
    expected = sum(raw[:-7]) % 256
    if trailer != f"10={expected:03d}".encode() + SOH:
        raise ValueError("CheckSum")
    fields = []
    for pair in body[:-1].split(SOH):
        tag, sep, value = pair.partition(b"=")
        if not tag.isdigit() or not sep or not value:
            raise ValueError("field format")
        fields.append((int(tag), value.decode("ascii")))
    if not fields or fields[0][0] != 35:
        raise ValueError("MsgType order")
~~~

#### 3. Consume one complete party at a time

Tag 453 is the entry count in the supported party layout. Consume exactly one 448, 447 and 452 per entry in this order. Missing delimiters, stray group fields and duplicate top-level tags fail the profile. A general implementation must consult the negotiated dictionary for nested groups and optional entries.

p04.py · line 49

~~~python
    # Step 3. Consume one complete party at a time
    top, parties, i = {}, [], 0
    while i < len(fields):
        tag, value = fields[i]
        i += 1
        if tag in top or tag in (8,9,10,448,447,452):
            raise ValueError("unexpected field")
        top[tag] = value
        if tag == 453:
            if not value.isdigit():
                raise ValueError("group count")
            for _ in range(int(value)):
                group = fields[i:i+3]
                if [k for k,v in group] != [448,447,452]:
                    raise ValueError("party group")
                parties.append(dict(group))
                i += 3
~~~

#### 4. Apply selected message-specific rules and decode names

Require routing and sequence header tags, then add type-specific requirements. A limit order also needs a price. Names improve readability, while unknown numeric tags remain visible. Presence checks cannot prove that the account or trade is authorized.

p04.py · line 67

~~~python
    # Step 4. Apply selected message-specific rules and decode names
    required = {35,49,56,34,52}
    kind = top[35]
    if kind == "D":
        required.update([11,55,54,38,40,60])
        if top.get(40) == "2":
            required.add(44)
    elif kind == "8":
        required.update([37,17,150,39,54,14,151])
    if kind not in TYPES or not required.issubset(top):
        raise ValueError("unsupported type or missing field")
    return dict(message=TYPES[kind], length=len(body), checksum=f"{expected:03d}",
                tags={NAMES.get(k,str(k)):v for k,v in top.items()}, parties=parties)


def order(ref, size, price, seq=1):
    return header("D", seq) + [(11,ref),(55,"ALD"),(54,1),(60,"20260302-09:30:00.000"),
                               (38,size),(40,2),(44,price)]
~~~

#### 5. Separate framing errors from dictionary errors

Compare three separately built frames. A same-length value edit leaves BodyLength unchanged but invalidates the trailer. Re-encoding an incomplete group fixes the envelope yet the semantic parser still rejects the message. This isolates transport formatting from business validation.

p04.py · line 87

~~~python
# Step 5. Separate framing errors from dictionary errors
def run(case=0):
    fields = order("C1", 50, "10.00") + [(453,2),(448,"DESK1"),(447,"D"),(452,1),
                                         (448,"FUND2"),(447,"D"),(452,3)]
    raw = encode(fields[:-1] if case == 2 else fields)
    if case == 1:
        raw = raw.replace(b"38=50", b"38=51")
    try:
        result = parse(raw)
    except ValueError as exc:
        result = {"reject": str(exc)}
    return dict(wire=raw.replace(SOH,b"|").decode(), result=result)
~~~

### Results to reproduce

#### 0  Two parties

**Expected result**  NewOrderSingle is decoded with two distinct party rows.

The parser retains both Dealer and Fund references in their original order.

#### 1  Altered quantity

**Expected result**  The parser reports CheckSum.

Changing 50 to 51 alters the byte sum without changing length.

#### 2  Missing party role

**Expected result**  The parser reports party group.

The final party lacks its required 452 under this profile.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/04.json.

~~~python
def test():
    assert len(run()["result"]["parties"]) == 2
    assert run(1)["result"]["reject"] == "CheckSum"
    assert run(2)["result"]["reject"] == "party group"
    for raw in (encode(order("X",1,10)[:-1]), encode(order("X",1,10)).replace(b"ALD",b"LONG")):
        try:
            parse(raw)
        except ValueError:
            continue
        raise AssertionError("bad frame accepted")

    # Boundary check · Correct envelope with wrong body semantics
    raw = encode(order("A",10,100)+[(11,"B")])
    try:
        parse(raw)
    except ValueError as exc:
        assert str(exc) == "unexpected field"
    else:
        raise AssertionError("ambiguous identity")
~~~

### Boundary test · Correct envelope with wrong body semantics

Will recomputing the checksum make two ClOrdID fields valid?

Build the frame with both tag 11 values before encoding it. Length and checksum now pass. Reject the second singleton during dictionary parsing. Repeated tags are only valid in the permitted context, such as successive PartyID entries inside separate count-delimited groups.

### Failure investigation

Do not split an arbitrary TCP read into a presumed message. It can contain half a frame or several frames. Buffer bounded input, parse the length prefix, wait for the expected trailer, then decode one complete message and keep the suffix.

### Change one input

**Replace ALD with ALDX after encoding without changing the prefix. Which check fails first?**

The body is a byte longer. The measured length disagrees before the checksum is evaluated. Regenerate both fields when building a new fixture.

### Interview practice

**Does a valid trailer prove the sender’s identity?**

No. The trailer is a framing and error check. Authentication, transport protection and session permissions belong to separate controls.

**Why is this insufficient for every valid FIX message?**

The exercise supports a few types and one fixed group layout. Binary data fields, version-specific rules, nested groups and stream assembly need a complete engine and dictionary.

### Further reading

- [FIX Trading Community / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [FIX Trading Community · FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [QuickFIX / FIX 4.4 field and message dictionary](https://github.com/quickfix/quickfix/blob/master/spec/FIX44.xml)

---

<a id="project-05"></a>

## 05  FIX Session Simulator

Reconstruct the dialogue between two FIX peers. The exercise transmits logical events, keeping inbound expectations separate from outbound allocation. Each SQLite journal represents one agreed session epoch. The caller simulates the transport and its timer events.

### Requirements

- Logon and logout.
- Sequence number management.
- Heartbeats.
- Test requests.
- Resend requests.
- Gap fills.
- Duplicate handling.
- Disconnect and reconnect.
- Persistent recovery.

### Architecture

Session journal → logon → activity and liveness → gap detection → replay or gap fill → reconnect → logout

### Inputs and local setup

Both cursors start at 1. Send Logon, one order and a TestRequest T1. Receive the peer Logon and its matching heartbeat. An inbound execution at 4 appears while 3 is expected.

Keep these files beside run.py in the extracted folder. p05.py.

~~~sh
python3 run.py 05
python3 run.py 05 1
python3 run.py 05 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Give each direction its own persistent next number

Persist each direction’s messages and next number together. An uncommitted increase could create an unexplained hole. The journal is recovered on restart while socket state and outstanding probes are transient. In the example a sent Logon opens the logical link immediately and the script supplies the peer Logon next.

p05.py · line 1

~~~python
"""Logical FIX session events. The journal belongs to one session and epoch."""
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory


# Step 1. Give each direction its own persistent next number
class Session:
    def __init__(self, path):
        self.db = sqlite3.connect(path)
        self.db.executescript("""
          CREATE TABLE IF NOT EXISTS journal(direction TEXT, n INTEGER, kind TEXT,
             body TEXT, PRIMARY KEY(direction,n));
          CREATE TABLE IF NOT EXISTS cursor(direction TEXT PRIMARY KEY, n INTEGER);
          INSERT OR IGNORE INTO cursor VALUES ('in',1), ('out',1);
        """)
        self.online = False
        self.probe = None

    def next(self, direction):
        return self.db.execute("SELECT n FROM cursor WHERE direction=?", (direction,)).fetchone()[0]

    def record(self, direction, kind, body, after=None):
        n = self.next(direction)
        with self.db as d:
            d.execute("INSERT INTO journal VALUES(?,?,?,?)", (direction,n,kind,body))
            d.execute("UPDATE cursor SET n=? WHERE direction=?", (after or n+1,direction))
        return (n, kind, body)
~~~

#### 2. Model logon, heartbeat, TestRequest and logout

A heartbeat can represent idle activity or answer a specific TestRequest. Echo the peer’s identifier when asked. An unrelated heartbeat does not clear T1. A real timer would separately track last inbound traffic, idle outbound time and a deadline for that probe. Clear an outstanding probe when either side logs out. The durable sequence store survives the logout. This simulator models logical session events and omits a full FIX engine’s logon negotiation and timers.

p05.py · line 30

~~~python
    # Step 2. Model logon, heartbeat, TestRequest and logout
    def send(self, kind, body=""):
        if (kind == "A") == self.online:
            raise ValueError("wrong session state")
        msg = self.record("out", kind, body)
        if kind == "A":
            self.online = True
        if kind == "1":
            self.probe = body
        if kind == "5":
            self.online = False
            self.probe = None
        return msg

    def disconnect(self):
        self.online = False
        self.probe = None
        self.db.close()
~~~

#### 3. Stop on gaps, compare old content and apply forward gap fills

On a high sequence, keep the missing inbound cursor stationary and allocate a new outbound ResendRequest. The driver resupplies the held high message after recovery. A low sequence is ignored only when flagged for possible duplication and identical to a recorded event. Otherwise hold for review.

p05.py · line 49

~~~python
    # Step 3. Stop on gaps, compare old content and apply forward gap fills
    def receive(self, n, kind, body="", possdup=False):
        if not self.online:
            raise ValueError("offline")
        want = self.next("in")
        if type(n) is not int or n < 1:
            raise ValueError("positive sequence number required")
        if n > want:
            return self.send("2", f"{want}-{n-1}")
        if n < want:
            old = self.db.execute("SELECT kind,body FROM journal WHERE direction='in' AND n=?",
                                  (n,)).fetchone()
            return "DUPLICATE" if possdup and old == (kind,body) else "HOLD"
        if kind == "4":  # this exercise permits GapFill mode only
            if int(body) <= n:
                raise ValueError("non-advancing gap fill")
            self.record("in", kind, body, int(body))
            return "GAP FILLED"
        self.record("in", kind, body)
        if kind == "1":
            return self.send("0", body)
        if kind == "0" and body == self.probe:
            self.probe = None
        if kind == "5":
            self.online = False
            self.probe = None
        return "ACCEPT"
~~~

#### 4. Replay stored business messages without spending new numbers

Reproduce application messages at their former numbers. For administrative slots, emit explicit one-slot gap fills in this simplified policy. A gap fill carries the next sequence after the skipped interval. The original replay does not advance the current outbound cursor. Real peers must agree which messages can be skipped.

p05.py · line 77

~~~python
    # Step 4. Replay stored business messages without spending new numbers
    def resend(self, lo, hi):
        if not 1 <= lo <= hi < self.next("out"):
            raise ValueError("unknown resend range")
        answer = []
        for n, kind, body in self.db.execute(
            "SELECT n,kind,body FROM journal WHERE direction='out' AND n BETWEEN ? AND ? ORDER BY n",
            (lo,hi)):
            if kind in ("A","0","1","2","5"):
                answer.append((n, "4", n+1, "GapFill"))
            else:
                answer.append((n, kind, body, "PossDup"))
        if len(answer) != hi-lo+1:
            raise ValueError("journal incomplete")
        return answer
~~~

#### 5. Restart on the original journal

Close SQLite after simulating transport loss. Reconnect using the same file and compare its next values with the peer’s history. Resumed numbering prevents accidental reuse. The exercise records a HOLD decision but does not implement an operator-controlled session quarantine.

p05.py · line 94

~~~python
# Step 5. Restart on the original journal
def run(case=0):
    with TemporaryDirectory() as folder:
        path = Path(folder)/"session.db"
        s = Session(path)
        trace = [s.send("A"), s.receive(1,"A"), s.send("D","C1"), s.send("1","T1"),
                 s.receive(2,"0","T1"), s.receive(4,"8","E2")]
        trace.append(s.receive(3,"4","4") if case == 1 else s.receive(3,"8","E1",True))
        trace.append(s.receive(4,"8","E2",True))
        trace.append(s.receive(4,"8","BAD" if case == 2 else "E2",True))
        replay = s.resend(1,3)
        s.disconnect()
        s = Session(path)
        try:
            restored = [s.next("in"),s.next("out")]
            trace += [s.send("A"),s.receive(5,"A"),s.send("5")]
            return dict(events=trace, resend=replay, restored=restored)
        finally:
            s.disconnect()
~~~

### Results to reproduce

#### 0  Replay the gap

**Expected result**  Request 3, accept E1 and E2, suppress one repeat and reopen at 5 in both directions.

The ResendRequest consumed outbound 4.

#### 1  Administrative gap

**Expected result**  A forward gap fill at 3 advances the expectation to 4.

Only use this branch when 3 is agreed skippable.

#### 2  Conflicting repeat

**Expected result**  A changed payload at inbound 4 yields HOLD.

A replay marker cannot authorize a conflicting business effect.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/05.json.

~~~python
def test():
    assert run()["restored"] == [5,5]
    assert run()["events"][8] == "DUPLICATE" and run(2)["events"][8] == "HOLD"
    assert run(1)["events"][6] == "GAP FILLED"
    s = Session(":memory:")
    s.send("A")
    assert s.receive(1,"1","U") == (2,"0","U")
    s.send("1","T")
    s.receive(2,"0","other")
    assert s.probe == "T"
    s.receive(3,"0","T")
    assert s.probe is None
    s.disconnect()

    # Boundary check · Gap fill and logout boundaries
    s = Session(":memory:")
    try:
        s.send("A")
        s.receive(1,"A")
        try:
            s.receive(2,"4","2")
        except ValueError:
            pass
        assert s.next("in") == 2
        s.receive(2,"0")
        s.send("1","probe")
        s.send("5")
        assert s.probe is None and s.next("in") == 3
    finally:
        s.disconnect()
~~~

### Boundary test · Gap fill and logout boundaries

While expecting 2, a gap fill requests new sequence 2. What can advance?

Nothing advances. The rejected frame must leave the durable cursor at 2. Accept a valid heartbeat at 2, then log out with an outstanding probe. Clear the transient probe on logout and keep the next inbound number at 3 for a same-epoch logon.

### Failure investigation

If a recovery copy is stale, stop before starting a second sender. Identify the authoritative journal, confirm the active owner and reconcile any uncertain outbound orders. Starting fresh at sequence 1 can conceal unresolved activity.

### Change one input

**What should resending outbound 1 through 3 return?**

Gap-fill Logon 1 to 2, replay order 2 as a possible duplicate and gap-fill TestRequest 3 to 4. The current outbound counter remains unchanged.

### Interview practice

**Can session recovery fix a missed posting?**

It can recover the report. A separate durable execution identity and ledger check must establish whether the posting already exists.

**Why reject a backward gap fill?**

Moving the receive cursor backwards would allow old traffic to be processed as new. Verify the epoch and the negotiated recovery procedure.

### Further reading

- [FIX Trading Community · Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [QuickFIX/J / Configuration](https://quickfixj.org/docs/configuration/)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="project-06"></a>

## 06  FIX Order Lifecycle Analyzer

Turn an event extract into an order timeline that survives identifier changes. The original instruction is the root. Updates can refer to a current client ID, a prior ID or the broker order ID. Define execution scope before classifying duplicates.

### Requirements

- Correlate ClOrdID, OrigClOrdID and OrderID.
- Track executions.
- Identify missing events.
- Detect duplicate execution identifiers within the correct scope.
- Calculate order processing latency.
- Generate order timelines.

### Architecture

Normalized FIX rows → sequence check → identity graph → execution ledger → cumulative comparison → elapsed timeline

### Inputs and local setup

Each tuple holds milliseconds, session, day, sequence, event, ClOrdID, OrigClOrdID, OrderID, ExecID, LastQty and CumQty. C1 changes to C2 while O1 remains stable. A separate S2 execution reuses X.

Keep these files beside run.py in the extracted folder. p06.py.

~~~sh
python3 run.py 06
python3 run.py 06 1
python3 run.py 06 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Resolve each accepted reference to the original instruction

Track sequence per session, business day and direction. This fixture starts at 1 and contains the relevant session events. Map C1 to its original start time. For a later report collect all known candidate roots. Only one consistent root may acquire new aliases. Quarantine missing or contradictory links. Repeated NEW identities and missing execution IDs are exceptions. A raw ACK may be absent because a fill itself can establish the order. Distinguish missing business evidence from a numeric wire gap and resolve the expected message sequence with the peer.

p06.py · line 1

~~~python
"""Normalize a FIX extract. Each event includes a monotonic timestamp in ms."""


# Step 1. Resolve each accepted reference to the original instruction
def analyze(rows):
    client, broker, executions = {}, {}, {}
    clocks, totals, expected = {}, {}, {}
    timeline, issues, waiting = [], [], set()
    for ms, session, day, seq, kind, cid, orig, oid, eid, qty, cum in rows:
        scope = (session,day)
        inbound = kind != "NEW" and kind != "REPLACE"
        wire = scope + (inbound,)
        if seq > expected.get(wire, 1):
            issues.append(["sequence gap", session, expected.get(wire,1), seq-1])
        expected[wire] = max(seq+1, expected.get(wire,1))
        if kind == "NEW":
            root = scope + (cid,)
            if not cid or root in client:
                issues.append(["missing or reused client ID", cid])
                continue
            clocks[root] = ms
            totals[root] = 0
            waiting.add(root)
        else:
            roots = {r for r in (client.get(scope+(cid,)), client.get(scope+(orig,)),
                                 broker.get(scope+(oid,))) if r}
            if len(roots) != 1:
                issues.append(["ambiguous or orphan", cid])
                continue
            root = roots.pop()
        if cid:
            client[scope+(cid,)] = root
        if oid:
            broker[scope+(oid,)] = root
~~~

#### 2. Compare replay identity and quantity, then test cumulative state

For the agreed identity scope, compare execution ID plus original instruction, quantity and cumulative quantity. The identical repeat remains visible in the trace with no new position effect. A changed value is a conflict. A new execution contributes LastQty once. Compare the sum to CumQty as an independent signal.

p06.py · line 36

~~~python
        # Step 2. Compare replay identity and quantity, then test cumulative state
        status = kind
        if kind == "FILL":
            if not eid or qty <= 0:
                issues.append(["invalid execution", cid])
                continue
            key = scope + (eid,)
            signature = (root, qty, cum)
            if key in executions:
                status = "repeat" if executions[key] == signature else "conflict"
                if status == "conflict":
                    issues.append(["execution conflict",eid])
            else:
                executions[key] = signature
                totals[root] += qty
                if totals[root] != cum:
                    issues.append(["unexplained cumulative difference",cum-totals[root]])

        if kind in ("ACK","FILL","REJECT") and status != "conflict":
            waiting.discard(root)
~~~

#### 3. Retain the observation even if the economic event was ignored

Compute elapsed time from the original submission. The first ACK takes 8 ms. The acceptance at 19 ms is 19 ms from the original and only 6 ms from the replacement. Use a common monotonic clock for elapsed times here. Cross-host clocks need an uncertainty bound.

p06.py · line 56

~~~python
        # Step 3. Retain the observation even if the economic event was ignored
        timeline.append([ms,session,root[-1],cid,oid,status,ms-clocks[root]])
    for root in sorted(waiting):
        issues.append(["no response observed by cutoff", "/".join(root)])
    return dict(columns="ms, session, original, current, broker ID, event, elapsed ms",
                timeline=timeline, quantities={"/".join(k):v for k,v in totals.items()}, issues=issues)
~~~

#### 4. Model a replacement and a second independent session

Follow S1 through the repeated X and distinct Y. The second session has its own O1 and X. Its 15 shares must stay separate. Do not merge orders by symbol and timestamp merely because they arrived close together.

p06.py · line 64

~~~python
# Step 4. Model a replacement and a second independent session
def run(case=0):
    rows = [(0,"S1","D1",1,"NEW","C1","","","",0,0),
            (8,"S1","D1",1,"ACK","C1","","O1","",0,0),
            (13,"S1","D1",2,"REPLACE","C2","C1","O1","",0,0),
            (19,"S1","D1",2,"ACK","C2","C1","O1","",0,0),
            (24,"S1","D1",3,"FILL","C2","","O1","X",30,30),
            (27,"S1","D1",3,"FILL","C2","","O1","X",31 if case==1 else 30,30),
            (32,"S1","D1",5 if case==2 else 4,"FILL","C2","","O1","Y",10,60 if case==2 else 40),
            (35,"S2","D1",1,"NEW","Z","","","",0,0),
            (39,"S2","D1",1,"FILL","Z","","O1","X",15,15)]
    return analyze(rows)
~~~

### Results to reproduce

#### 0  Replacement chain

**Expected result**  C1 and C2 resolve to one 40-share total. Z has 15.

Duplicate X is counted only once in S1.

#### 1  Conflicting X

**Expected result**  The changed replay raises an execution conflict.

Keep the first value until there is authoritative correction evidence.

#### 2  Gap and mismatch

**Expected result**  Inbound 4 is absent and 20 shares are unexplained.

The two signals are related clues. They do not establish the missing event’s type or price.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/06.json.

~~~python
def test():
    assert sorted(run()["quantities"].values()) == [15,40]
    assert run()["timeline"][1][-1] == 8
    assert not run()["issues"] and len(run(1)["issues"]) == 1
    assert run(2)["issues"][-1][-1] == 20

    # Boundary check · Reused client order ID
    data = analyze([(0,"S","D",1,"NEW","A","","","",0,0),
                    (1,"S","D",1,"FILL","A","","B","E",2,2),
                    (4,"S","D",2,"NEW","A","","","",0,0)])
    assert data["quantities"] == {"S/D/A":2}
    assert data["issues"] == [["missing or reused client ID","A"]]
    waiting = analyze([(0,"S","D",1,"NEW","T","","","",0,0)])
    assert waiting["issues"] == [["no response observed by cutoff","S/D/T"]]
~~~

### Boundary test · Reused client order ID

How can a new request erase a genuine partial fill in an analysis report?

If NEW initializes an existing chain, the accumulator and start clock reset. Inject a second NEW after a two-share fill. Quarantine the ID reuse while retaining the original two shares. Seek session, trading date and resend evidence before deciding whether this was a retransmission.

### Failure investigation

A filtered business extract can omit ordinary administrative messages. Verify a proposed sequence hole against the complete session journal before calling it loss. Corrections and busts need explicit reference lineage outside this additive fixture.

### Change one input

**Change S2’s execution ID from X to Z9. What should change?**

Only its execution identity. Correctly scoped totals and both elapsed clocks are independent of the textual coincidence.

### Interview practice

**Can execution identifiers always be scoped by session and day?**

No. The counterparty agreement may define a different uniqueness boundary, especially for redundant feeds or overnight orders. Normalize to that contract.

**What if one alias points at C1 and another at a different root?**

Hold the event, inspect raw identity fields and resolve the contradiction before updating either ledger. Picking the latest mapping risks cross-order contamination.

### Further reading

- [FIX Trading Community · Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community · FIX 4.4 repository](https://fixtrading.org/packages/fix-4-4-orchestra-repository/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="project-07"></a>

## 07  Market Data Simulator

Build a two-sided price-level book with absolute sizes. An update replaces one level and zero deletes it. The essential output is whether a quote can safely be consumed after a gap or a quiet interval.

### Requirements

- Generate bid and ask updates.
- Build order books.
- Generate incremental updates.
- Introduce sequence gaps.
- Detect stale data.
- Recover from snapshots.

### Architecture

Snapshot at sequence N → ordered increments → consistency check → freshness gate → top of book or recovery

### Inputs and local setup

Snapshot 10 has a bid of 25 at 998 and asks of 80 at 1,001 and 40 at 1,002. Updates 11–14 introduce a better bid, delete the best ask, replace the next ask size and change a deeper bid.

Keep these files beside run.py in the extracted folder. p07.py.

~~~sh
python3 run.py 07
python3 run.py 07 1
python3 run.py 07 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Publish an atomic snapshot

Copy both sides before exposing the new snapshot so callers cannot mutate the published view. Reject nonpositive levels and locked or crossed snapshots for this fictional continuous venue. A sequence watermark identifies the last incremental already reflected. Sequence and local observation time are monotonic in this exercise. Reject an older snapshot without changing the last trusted timestamp. A production implementation also needs channel epochs across reconnects.

p07.py · line 1

~~~python
"""Price-level replacement feed. Sizes are absolute. Zero deletes a level."""


# Step 1. Publish an atomic snapshot
class Feed:
    def __init__(self):
        self.seq = -1
        self.valid = False

    def snapshot(self, seq, ms, bids, asks):
        if seq < 0 or ms < getattr(self, "ms", 0):
            raise ValueError("invalid snapshot sequence or time")
        if seq < self.seq or any(p<=0 or q<=0 for side in (bids,asks) for p,q in side.items()):
            raise ValueError("old or invalid snapshot")
        if bids and asks and max(bids) >= min(asks):
            raise ValueError("crossed snapshot")
        self.book = {"B":dict(bids), "S":dict(asks)}
        self.seq, self.ms, self.valid = seq, ms, True
~~~

#### 2. Invalidate the view instead of applying a noncontiguous update

Check the next sequence before applying a change. A jump invalidates the entire view even when the changed side looks correct. In the missing-12 case the old ask at 1,001 would otherwise remain executable on screen. A duplicated old sequence is ignored within the assumed epoch.

p07.py · line 20

~~~python
    # Step 2. Invalidate the view instead of applying a noncontiguous update
    def change(self, seq, ms, side, px, size):
        if seq <= self.seq:
            return "OLD"
        if not self.valid or seq != self.seq+1:
            self.valid = False
            return "GAP"
        if ms < self.ms or side not in self.book or px <= 0 or size < 0:
            self.valid = False
            return "INVALID"
        if size:
            self.book[side][px] = size
        else:
            self.book[side].pop(px, None)
        self.seq, self.ms = seq, ms
        if all(self.book.values()) and max(self.book["B"]) >= min(self.book["S"]):
            self.valid = False
            return "CROSSED"
        return "APPLIED"
~~~

#### 3. Check freshness independently of sequence continuity

Require both sides and a trusted clock. A connected stream that has not changed for more than 100 ms fails this fixture’s age gate independently of sequence validity. A real feed may need a separate liveness message or symbol-specific threshold in quiet markets.

p07.py · line 40

~~~python
    # Step 3. Check freshness independently of sequence continuity
    def top(self, now, horizon=100):
        if not self.valid:
            return "RECOVER"
        if not 0 <= now-self.ms <= horizon:
            return "STALE"
        bids, asks = self.book["B"], self.book["S"]
        if not bids or not asks:
            return "ONE SIDED"
        b, a = max(bids), min(asks)
        return dict(bid=[b,bids[b]], ask=[a,asks[a]], seq=self.seq)


def updates():
    for i, event in enumerate([("B",999,50),("S",1001,0),("S",1002,70),("B",998,5)], 11):
        yield (i,(i-10)*10,*event)
~~~

#### 4. Replay only updates newer than the recovery watermark

After missing 12, load an independent snapshot already covering the deletion. Reapply buffered 13 and then 14. Both recovered and uninterrupted books should report 999 for 50 by 1,002 for 70. A later snapshot would require discarding more of the buffered data.

p07.py · line 58

~~~python
# Step 4. Replay only updates newer than the recovery watermark
def run(case=0):
    feed = Feed()
    feed.snapshot(10,0,{998:25},{1001:80,1002:40})
    events = list(updates())
    trace = []
    for e in events:
        if case == 1 and e[0] == 12:
            continue
        status = feed.change(*e)
        trace.append([e,status,feed.top(e[1])])
        if status == "GAP":
            feed.snapshot(12,20,{998:25,999:50},{1002:40})
            trace.append(["reapply",feed.change(*e)])
    return dict(trace=trace, quote=feed.top(150 if case == 2 else 50))
~~~

### Results to reproduce

#### 0  Continuous updates

**Expected result**  Best bid 999 × 50 and ask 1,002 × 70 at 14.

Changing a deeper bid must leave the best bid intact.

#### 1  Lose the deletion

**Expected result**  GAP precedes a snapshot and successful reapplication.

The final quote matches the clean path.

#### 2  Quiet receiver

**Expected result**  At 150 ms the last change at 40 ms is STALE.

The age is 110 ms, above the configured limit.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/07.json.

~~~python
def test():
    assert run()["quote"] == run(1)["quote"]
    assert run(2)["quote"] == "STALE"
    f = Feed()
    f.snapshot(2,0,{9:5},{11:5})
    assert f.change(2,10,"B",10,4) == "OLD"
    assert f.change(3,20,"B",11,2) == "CROSSED" and f.top(20) == "RECOVER"

    # Boundary check · Snapshot clock regression
    f = Feed()
    f.snapshot(8,20,{9:3},{11:2})
    try:
        f.snapshot(9,19,{8:3},{12:2})
    except ValueError:
        pass
    assert f.top(120)["seq"] == 8 and f.top(121) == "STALE"
~~~

### Boundary test · Snapshot clock regression

Can a higher sequence arrive with an earlier local observation time?

Within this synthetic monotonic clock that would be a corrupt timestamp. Keep the last accepted quote at sequence 8 and do not refresh its age. A real feed may carry exchange and receipt clocks with different origins. Compare like clocks and track source freshness independently.

### Failure investigation

If buffered traffic still starts beyond the new snapshot’s next sequence, keep the book invalid. Bound memory and request a newer snapshot. Confirm feed channel and epoch before treating lower numbers as repeats.

### Change one input

**Change the final observation to 140 ms. What happens?**

Age is exactly 100 ms. The inclusive freshness test allows the quote. At 141 ms it fails.

### Interview practice

**Why can a crossed book indicate a data problem?**

A current bid combined with an old ask may cross. Compare venue state, message ordering, listing and age before describing an economic opportunity.

**What changes on an order-by-order feed?**

Track individual order identities, price changes and removals. Derive aggregate sizes from those events and reconcile them against a trusted snapshot.

### Further reading

- [Nasdaq / Depth feed](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/Totalview-ITCH-cloud.pdf)
- [Cboe / Market data recovery](https://www.cboe.com/document/tech-spec/document/technical-specifications/cboe-titanium-cboe-futures-exchange-multicast-depth-of-book-pitch-specification)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)

---

<a id="project-08"></a>

## 08  Algorithmic Trading Simulator

Compare three execution schedules on one fixed tape. TWAP spreads the target over time. A VWAP schedule follows forecast volume weights. POV targets a fraction of observed market volume. This experiment assumes immediate fills at each eligible interval price with no market impact.

### Requirements

- TWAP
- VWAP
- POV
- Parent and child orders
- Price limits
- Volume constraints
- Execution performance comparison
- Algo-Wheel allocation

### Architecture

Parent instruction → approved wheel assignment → interval target → price and volume guards → fills → benchmark comparison

### Inputs and local setup

Buy 300 shares across four intervals. Prices in cents are 1,000, 1,004, 999 and 1,001. Observed volumes are 400, 1,200, 800 and 600. The forecast weights are 2, 4, 3 and 1. Initial price cap is 1,005.

Keep these files beside run.py in the extracted folder. p08.py.

~~~sh
python3 run.py 08
python3 run.py 08 1
python3 run.py 08 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Turn a target curve into integer child sizes without rounding drift

Construct cumulative integer targets, then difference them. Equal weights give 75 each. Forecast weights give 60, 120, 90 and 30. Rounding cumulative targets guarantees the final share count when the schedule totals 100%. No interval is entitled to exceed the risk limits.

p08.py · line 1

~~~python
"""Buy schedules on an exogenous tape. All shares and prices are integers."""


# Step 1. Turn a target curve into integer child sizes without rounding drift
def schedule(total, weights):
    if type(total) is not int or any(type(w) is not int for w in weights) or total <= 0 or not weights or min(weights)<0 or sum(weights)==0:
        raise ValueError("invalid target curve")
    cumulative = sent = 0
    denominator = sum(weights)
    result = []
    for weight in weights:
        cumulative += weight
        target = total*cumulative//denominator
        result.append(target-sent)
        sent = target
    return result
~~~

#### 2. Make the wheel deterministic and auditable

Model a broker wheel with slots A, A, B. Six eligible independent parents produce four A assignments and two B assignments. This controls assignment across comparable parent orders. It is separate from dividing an individual parent into children. Production allocation would check eligibility before selecting from the applicable wheel.

p08.py · line 19

~~~python
# Step 2. Make the wheel deterministic and auditable
def wheel(count):
    slots = ["A","A","B"]  # authorized destinations in this exercise
    return [slots[i % len(slots)] for i in range(count)]
~~~

#### 3. Compare time, forecast-volume and realized participation policies

At each interval, subtract shares already filled from the desired cumulative target. Block above-limit prices and cap participation at 20% of observed interval volume. POV adds 10% of each observed interval. Carry prior deficits so POV can catch up up to the hard cap. This end-of-interval model has no intrainterval prediction. Reject negative tape volume. A fill must never be negative. The 10% participation calculation rounds down per interval and can accumulate a rounding residual on a fine-grained tape.

p08.py · line 25

~~~python
# Step 3. Compare time, forecast-volume and realized participation policies
def simulate(name, target, cap, tape):
    if cap <= 0 or any(type(p) is not int or p <= 0 or type(v) is not int or v < 0 for p,v in tape):
        raise ValueError("invalid price or volume")
    weights = [1]*len(tape) if name == "TWAP" else [2,4,3,1]
    plan = schedule(target, weights)
    if len(plan) != len(tape) or name not in ("TWAP","VWAP","POV"):
        raise ValueError("horizon or policy")
    rows = []
    done = spend = due = 0
    for i, (px, volume) in enumerate(tape):
        due += volume*10//100 if name == "POV" else plan[i]
        wanted = min(due,target) - done
        fill = min(wanted, volume*20//100) if px <= cap else 0
        rows.append([f"P1-{i+1}",px,volume,wanted,fill])
        done += fill
        spend += px*fill
    return dict(parent="P1", children=rows, filled=done, residual=target-done,
                average=round(spend/done,4) if done else None,
                shortfall_cents=spend+(target-done)*tape[-1][0]-target*tape[0][0])
~~~

#### 4. Stress the price guard and liquidity independently

Compare paid consideration plus remaining quantity valued at the final mark against all 300 at arrival. Positive shortfall is adverse for a buy. Report fill ratio as well. The end mark is an opportunity-cost estimate, not a guaranteed execution price.

p08.py · line 47

~~~python
# Step 4. Stress the price guard and liquidity independently
def run(case=0):
    tape = [(1000,400),(1004,1200),(999,800),(1001,600)]
    if case == 2:
        tape = [(p,v//4) for p,v in tape]
    cap = 1000 if case==1 else 1005
    return dict(limit=cap, wheel=wheel(6), columns="child, price, tape volume, due now, fill",
                results={name:simulate(name,300,cap,tape) for name in ("TWAP","VWAP","POV")})
~~~

### Results to reproduce

#### 0  Normal tape

**Expected result**  All fill 300. Shortfalls are 300, 420 and 460 cents respectively.

The schedule with less exposure to interval two has an advantage on this tape.

#### 1  Limit at 1,000

**Expected result**  TWAP fills 225, VWAP 220 and POV 200.

The apparently favorable averages omit differing residual exposure.

#### 2  Quarter volume

**Expected result**  TWAP and VWAP fill 150. POV fills 75.

The 20% hard limit and 10% target now determine the outcome.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/08.json.

~~~python
def test():
    assert schedule(5,[1,1,1]) == [1,2,2]
    assert run()["results"]["POV"]["filled"] == 300
    assert run(1)["results"]["TWAP"]["residual"] > 0
    assert run(2)["results"]["POV"]["filled"] == 75
    assert wheel(6).count("A") == 4

    # Boundary check · Zero executable volume
    for policy in ("TWAP","VWAP","POV"):
        row = simulate(policy,11,101,[(100,0)]*4)
        assert row["residual"] == 11 and row["average"] is None
        assert row["shortfall_cents"] == 0
~~~

### Boundary test · Zero executable volume

Does a zero shortfall prove that the parent completed?

Set each tape price equal to the arrival benchmark and every volume to zero. Each policy carries the full quantity to the close. Opportunity cost is zero because the mark never moves. The average fill price is undefined. Pair cost with completion and explain the limits of an exogenous tape.

### Failure investigation

Using full-day actual volume to plan the first child leaks future information. Keep forecast weights fixed before the experiment. Separate realized volume used by participation rules from the history used to estimate a curve.

### Change one input

**With a five-share target and three equal weights, why are the child sizes 1, 2 and 2?**

Cumulative floors are 1, 3 and 5. Independent floors would route only three shares and hide a two-share rounding deficit.

### Interview practice

**Can the winning schedule be recommended from one day?**

No. Repeat on matched liquidity and volatility regimes, include fees and impact and inspect tail completion risk.

**How would a sell order differ?**

Reverse the price constraint and the sign of adverse shortfall. Retain quantity conservation and volume controls.

### Further reading

- [BIS / Execution algorithms](https://www.bis.org/publications/fx-execution-algorithms-and-market-functioning)
- [SEC / Order execution quality measures](https://www.sec.gov/files/rules/final/2024/34-99679.pdf)
- [CFA Institute / Trading costs and electronic markets](https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/trading-costs-and-electronic-markets)

---

<a id="project-09"></a>

## 09  Bond Pricing System

Price a fixed-rate, noncallable bond between coupons. Recover its nominal annual yield from a quoted clean price and measure the response to a small yield move. All amounts are per 100 face. The exercise uses semiannual compounding and actual days as a fraction of the current regular coupon period.

### Requirements

- Coupon schedules
- Accrued interest
- Clean and dirty prices
- YTM
- Duration
- Convexity
- DV01

### Architecture

Terms → coupon dates → accrued interest → dirty consideration → yield solver → rate sensitivities

### Inputs and local setup

Settle on 15 April 2026 for a bond maturing 15 January 2028. Its annual coupon is 6%, payable each January and July. The clean quote is 99.50. Maturity pays the last coupon plus principal.

Keep these files beside run.py in the extracted folder. p09.py.

~~~sh
python3 run.py 09
python3 run.py 09 1
python3 run.py 09 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Generate coupons backwards and locate the settlement stub

Generate dates backwards from maturity while the date lies after settlement. The previous coupon was 15 January. Of the 181 days to 15 July, 90 have elapsed. Accrued interest is 3 × 90/181 = 1.491713. The first discount exponent is the remaining 91/181 of a half-year. At a coupon boundary this fixture assumes the just-paid coupon belongs to the prior holder.

p09.py · line 1

~~~python
"""Regular semiannual coupons on the 15th. Actual days within each period."""
from datetime import date
from calendar import monthrange


# Step 1. Generate coupons backwards and locate the settlement stub
def shift(d, months):
    year, m = divmod(d.year*12+d.month-1+months,12)
    return date(year,m+1,min(d.day,monthrange(year,m+1)[1]))


def flows(settle, maturity, face, coupon):
    if settle >= maturity or face <= 0 or maturity.day != 15:
        raise ValueError("expected a future maturity on the 15th")
    dates = []
    d = maturity
    while d > settle:
        dates.append(d)
        d = shift(d,-6)
    dates.reverse()
    elapsed = (settle-d).days/(dates[0]-d).days
    cash = face*coupon/2
    return cash*elapsed, [(x.isoformat(), i+1-elapsed, cash+face*(x==maturity))
                          for i,x in enumerate(dates)]
~~~

#### 2. Discount fractional coupon periods and solve for nominal annual yield

Add accrued to the clean price to get the settlement amount. For each future amount C and fractional period count t, compute C divided by (1 + y/2) raised to t. Positive scheduled cash flows give a decreasing price in the chosen bracket. If trial price is too high, increase the lower yield bound. Stop rather than returning an endpoint for an unbracketed input.

p09.py · line 27

~~~python
# Step 2. Discount fractional coupon periods and solve for nominal annual yield
def dirty(schedule, y):
    if y <= -2:
        raise ValueError("nonpositive discount base")
    return sum(cash/(1+y/2)**t for _,t,cash in schedule)


def ytm(schedule, price):
    low, high = -0.5, 1.0
    if not dirty(schedule,high) <= price <= dirty(schedule,low):
        raise ValueError("outside yield bracket")
    for _ in range(80):
        middle = (low+high)/2
        if dirty(schedule,middle) > price:
            low = middle
        else:
            high = middle
    return (low+high)/2
~~~

#### 3. Estimate local price sensitivity with symmetric one-basis-point bumps

Weight each payment date in years by its share of present value for Macaulay duration. Modified duration estimates percentage change per unit yield. Bump annual yield by 0.0001 each way. Half the price difference is a positive DV01 for this bond. Normalize the second difference by price and squared bump for convexity.

p09.py · line 47

~~~python
# Step 3. Estimate local price sensitivity with symmetric one-basis-point bumps
def risk(schedule, y):
    h = 0.0001
    down, p, up = (dirty(schedule,y+b) for b in (-h,0,h))
    macaulay = sum(t/2*c/(1+y/2)**t for _,t,c in schedule)/p
    return dict(macaulay_years=macaulay, modified_years=(down-up)/(2*h*p),
                convexity=(down+up-2*p)/(p*h*h), dv01=(down-up)/2)
~~~

#### 4. Quote clean, settle dirty and reproduce the observed yield

Reprice at the solved yield and compare with the dirty target before rounding. The base DV01 is about 0.016306 per 100 face. At 1 million face that scales to about 163.06 currency units for one basis point. A larger move needs full repricing or a convexity adjustment.

p09.py · line 56

~~~python
# Step 4. Quote clean, settle dirty and reproduce the observed yield
def run(case=0):
    settlement = date(2026,4,15) if case != 2 else date(2026,7,15)
    accrued, rows = flows(settlement,date(2028,1,15),100,0.06)
    observed = [99.5,95,100][case]
    y = ytm(rows, observed+accrued)
    return dict(settlement=str(settlement), clean=observed, accrued=round(accrued,6),
                dirty=round(dirty(rows,y),6), ytm_pct=round(100*y,6),
                flows=[[d,round(t,6),c] for d,t,c in rows],
                risk={k:round(v,7) for k,v in risk(rows,y).items()})
~~~

### Results to reproduce

#### 0  Between coupons

**Expected result**  Dirty price is 100.991713 and nominal yield is 6.298878%.

Discounting to the clean quote directly would overstate yield.

#### 1  Lower clean price

**Expected result**  At 95 clean the yield rises to 9.143644%.

The payment schedule did not change.

#### 2  Coupon date

**Expected result**  Accrued resets to zero. At par the yield is 6%.

This is a useful independent anchor for the solver.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/09.json.

~~~python
def test():
    assert run(2)["accrued"] == 0 and run(2)["ytm_pct"] == 6
    assert run(1)["ytm_pct"] > run()["ytm_pct"]
    _, rows = flows(date(2026,4,15),date(2028,1,15),100,.06)
    r = risk(rows,.05)
    assert abs(r["macaulay_years"]/1.025-r["modified_years"]) < 1e-6
    assert abs(dirty(rows,ytm(rows,95))-95)<1e-8

    # Boundary check · Discount factor cross-check
    accrued, stream = flows(date(2026,1,15),date(2027,1,15),100,0)
    assert accrued == 0 and len(stream) == 2
    assert abs(ytm(stream,100/1.03**2) - .06) < 1e-10
~~~

### Boundary test · Discount factor cross-check

How can you check the yield solver without reusing the solver as its own oracle?

At a coupon boundary, a zero coupon bond paying 100 in exactly two half-years has no accrued interest. Discount twice at 3% for a nominal 6% annual yield. Feed the independently calculated dirty price into the solver and require it to recover 6%. A missing redemption or annualization error becomes visible.

### Failure investigation

A discrepancy concentrated around coupon dates suggests different settlement rules, day counts, holiday treatment or ex-coupon assumptions. Compare the actual schedule before adjusting the numerical solver. This model excludes stubs, default, calls and irregular calendars.

### Change one input

**Estimate the price effect of a 10 bp increase using the base DV01.**

The first-order change is approximately −0.16306 per 100. Positive convexity makes the actual decline slightly smaller under the same flat-yield assumption.

### Interview practice

**Why is the coupon rate different from yield?**

Coupon determines promised interest on face value. Yield is the rate that discounts remaining cash flows to the current settlement price.

**When is a single DV01 inadequate?**

Nonparallel curve changes, embedded optionality and credit spread shifts require additional sensitivities or scenario repricing.

### Further reading

- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [FINRA / Duration](https://syndication.finra.org/content/duration-what-interest-rate-hike-could-do-your-bond-portfolio)
- [US Treasury / Curve methodology](https://home.treasury.gov/policy-issues/financing-the-government/interest-rate-statistics/treasury-yield-curve-methodology/)

---

<a id="project-10"></a>

## 10  Futures Trading Simulator

Build a cash ledger for a fictional linear futures contract. Separate notional, posted collateral, daily variation and external funding. The assumed call restores initial collateral whenever equity falls strictly below maintenance.

### Requirements

- Contract specifications
- Notional value
- Tick value
- Margin
- Daily settlement
- Variation margin
- Margin calls
- Rollover

### Architecture

Contract terms → entry → daily settlement → variation → margin gate → close near month → open far month

### Inputs and local setup

Start with two June contracts at 100. One point is worth 50 per contract. A tick is 0.25, initial margin is 1,200 per lot and maintenance is 900. The default settlement path is 102 then 101.

Keep these files beside run.py in the extracted folder. p10.py.

~~~sh
python3 run.py 10
python3 run.py 10 1
python3 run.py 10 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Define the unit of exposure and posted collateral

Validate price alignment before opening. A tick is worth 0.25 × 50 = 12.50 per contract. Signed entry notional is 100 × 50 × 2 = 10,000. Initial cash is 2,400. A short reverses directional exposure but still posts positive collateral.

p10.py · line 1

~~~python
"""Fictional linear futures contract. One currency and whole tick moves."""
from dataclasses import dataclass


# Step 1. Define the unit of exposure and posted collateral
@dataclass(frozen=True)
class Spec:
    symbol: str
    multiplier: int = 50
    tick: float = .25
    initial: int = 1200
    maintenance: int = 900


class Account:
    def __init__(self, contract, lots, entry):
        if type(lots) is not int or not lots or entry % contract.tick:
            raise ValueError("invalid position")
        self.c, self.n, self.last = contract, lots, entry
        self.cash = abs(lots)*contract.initial
        self.history = []
~~~

#### 2. Transfer variation margin only since the previous mark

Use the change from the last settlement, not from the original entry every day. On day one, 2 × 50 × 2 produces 200. On day two the one-point decline transfers −100. Update the settlement basis each time. Compare the resulting cash with the two-lot maintenance level of 1,800.

p10.py · line 23

~~~python
    # Step 2. Transfer variation margin only since the previous mark
    def mark(self, settlement):
        if settlement % self.c.tick:
            raise ValueError("off tick")
        vm = (settlement-self.last)*self.c.multiplier*self.n
        self.cash += vm
        self.last = settlement
        call = 0
        if self.cash < abs(self.n)*self.c.maintenance:
            call = abs(self.n)*self.c.initial-self.cash
        self.history.append([self.c.symbol,settlement,vm,self.cash,call])
        return call
~~~

#### 3. Close the near contract, open the far contract at its own basis

Close June at its current price and establish September two points higher. The spread between expiries creates a different entry basis. It is not two points of instant profit. A new position must satisfy the initial requirement even when the old one was still above maintenance. The fixture assumes compatible multipliers and immediate execution of both legs. Preview both the old close and the new collateral requirement before posting anything in this atomic exercise. If a real first leg has filled, record it independently even if the second leg fails.

p10.py · line 36

~~~python
    # Step 3. Close the near contract, open the far contract at its own basis
    def roll(self, close, next_spec, opening):
        if opening % next_spec.tick or next_spec.multiplier != self.c.multiplier:
            raise ValueError("check replacement contract")
        # One all-or-nothing roll in this exercise. A failed preview posts no VM.
        available = self.cash + (close-self.last)*self.c.multiplier*self.n
        if available < abs(self.n)*max(self.c.maintenance, next_spec.initial):
            raise ValueError("insufficient rollover collateral")
        self.mark(close)
        self.c, self.last = next_spec, opening
~~~

#### 4. Separate external top-ups from economic profit

Sum every variation row and compare with final equity minus initial cash and deposits. In the stress path, a drop to 92 takes cash to 1,600 and calls for 800. Depositing 800 restores collateral without reversing the loss. Record the distinction in the ledger.

p10.py · line 48

~~~python
# Step 4. Separate external top-ups from economic profit
def run(case=0):
    spec = Spec("JUN")
    lots = -2 if case == 2 else 2
    a = Account(spec,lots,100)
    deposits = 0
    for settlement in ([92,94] if case == 1 else [102,101]):
        call = a.mark(settlement)
        deposits += call
        a.cash += call
    roll_deposit = max(0, abs(lots)*spec.initial-a.cash)
    deposits += roll_deposit
    a.cash += roll_deposit
    a.roll(a.last, Spec("SEP"), a.last+2)
    a.mark(a.last+0.5)
    return dict(entry_notional=100*spec.multiplier*lots, tick_per_lot=spec.tick*spec.multiplier,
                columns="contract, settlement, variation, pre-deposit balance, call",
                ledger=a.history, deposits=deposits, cash=a.cash,
                pnl=a.cash-deposits-abs(lots)*spec.initial)
~~~

### Results to reproduce

#### 0  Long and roll

**Expected result**  Daily variation is +200, −100, 0 and +50. Net profit is 150.

The zero row closes the already marked June contract.

#### 1  Margin call

**Expected result**  An 800 deposit precedes a final trading loss of 550.

The final cash balance includes outside money.

#### 2  Short position

**Expected result**  Net P&L is −150. A 100 top-up is needed at the roll.

Equity above maintenance can still fall short of initial margin.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/10.json.

~~~python
def test():
    assert run()["pnl"] == 150 and run(2)["pnl"] == -150
    assert run(1)["deposits"] == 800
    for i in range(3):
        assert sum(r[2] for r in run(i)["ledger"]) == run(i)["pnl"]

    # Boundary check · Failed rollover and cash integrity
    a = Account(Spec("JUN"),1,100)
    try:
        a.roll(99,Spec("SEP",initial=1500),101)
    except ValueError:
        pass
    assert (a.cash,a.last,a.c.symbol,a.history) == (1200,100,"JUN",[])
~~~

### Boundary test · Failed rollover and cash integrity

If the next contract requires more cash, does a rejected roll post variation margin?

This exercise treats the paired roll as atomic. One long lot falls one point, which would leave 1,150 after a 50 loss. A 1,500 initial requirement fails the preview. Preserve cash, basis, history and expiry. A real close that already traded must be recorded separately and the remaining leg escalated.

### Failure investigation

If only September fills, the original June position still exists. Track both contract IDs and confirmed lots before reporting completion. This simulation excludes fees, partial roll fills, changing portfolio offsets and intraday calls.

### Change one input

**For a three-lot short, what is the variation on a two-tick fall?**

Two ticks are half a point. A short benefits by 0.5 × 50 × 3 = 75 units.

### Interview practice

**Why is margin a poor proxy for market exposure?**

It is collateral determined by a risk methodology. Economic exposure follows price, multiplier and lots.

**How would a changed multiplier affect the roll?**

Compare equivalent exposure, tick values and hedge ratios. One near lot may no longer replace one far lot.

### Further reading

- [CME Group · Performance bonds and margin](https://www.cmegroup.com/solutions/risk-management/performance-bonds-margins.html)
- [CME / Introduction to futures](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)
- [CME / Initial and maintenance margin](https://www.cmegroup.com/education/courses/introduction-to-futures/margin-know-what-is-needed)

---

<a id="project-11"></a>

## 11  Options Analytics System

Build a small European option chain, price a call and put, infer volatility from a premium and explain the expiry payoff. Assume continuous compounding, no dividends, constant volatility and one underlying unit per contract. Prices and sensitivities are theoretical.

### Requirements

- Option chain
- Payoff diagrams
- Premium
- Break-even
- Strategy comparison
- Black-Scholes pricing
- Implied volatility
- Greeks

### Architecture

Spot and strikes → discounted strike and normal probabilities → premiums and Greeks → implied volatility → expiry P&L

### Inputs and local setup

Spot is 100, strikes are 90, 100 and 110, time is one year, rate is 4% and volatility is 20%. Use the 100-strike premiums for the long call, long put and long straddle. The chain columns are strike, call, put.

Keep these files beside run.py in the extracted folder. p11.py.

~~~sh
python3 run.py 11
python3 run.py 11 1
python3 run.py 11 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Price a call and put on the same forward distribution

Compute d1 from log moneyness plus the rate and half the variance times time, divided by volatility times square-root time. Subtract that volatility-time term for d2. The normal CDF weights the spot and discounted strike terms. The put reverses the signs. Keep time in years, rate and volatility in decimal form.

p11.py · line 1

~~~python
"""European options with continuous rates, no dividends and constant volatility."""
from math import log, exp, sqrt, erf, pi


# Step 1. Price a call and put on the same forward distribution
def N(x):
    return (1+erf(x/sqrt(2)))/2


def analytics(s, k, t, r, vol, put=False):
    if min(s,k,t,vol) <= 0:
        raise ValueError("positive spot, strike, time and volatility required")
    z = -1 if put else 1
    d1 = (log(s/k)+(r+vol*vol/2)*t)/(vol*sqrt(t))
    d2 = d1-vol*sqrt(t)
    pdf = exp(-d1*d1/2)/sqrt(2*pi)
    pvk = k*exp(-r*t)
    price = z*(s*N(z*d1)-pvk*N(z*d2))
~~~

#### 2. State the units for each sensitivity

Delta estimates the change per unit spot, gamma the change in delta per spot unit. The model reports vega and rho per percentage point and theta per calendar day. Divide conventional unit sensitivities by 100 or 365 where required. Confusing vega per 1.0 with vega per 0.01 creates a hundredfold error.

p11.py · line 20

~~~python
    # Step 2. State the units for each sensitivity
    return dict(price=price, delta=z*N(z*d1), gamma=pdf/(s*vol*sqrt(t)),
                vega_per_point=s*pdf*sqrt(t)/100,
                theta_per_day=(-s*pdf*vol/(2*sqrt(t))-z*r*pvk*N(z*d2))/365,
                rho_per_point=z*t*pvk*N(z*d2)/100)
~~~

#### 3. Invert a premium only inside a valid numerical bracket

Invert the 100-strike call premium using bisection. Hold all other inputs fixed. Positive vega gives increasing price with volatility in this model. Check that the quote lies strictly inside the numerical bracket. Near expiration or for deep intrinsic options the premium can carry too little information for stable inversion.

p11.py · line 27

~~~python
# Step 3. Invert a premium only inside a valid numerical bracket
def implied(premium, s, k, t, r, put=False):
    def value(v):
        return analytics(s,k,t,r,v,put)["price"]
    a,b = 1e-6,5
    if not value(a) < premium < value(b):
        raise ValueError("premium outside solver bracket")
    for _ in range(70):
        m = (a+b)/2
        if value(m) < premium:
            a = m
        else:
            b = m
    return (a+b)/2
~~~

#### 4. Separate expiry cash flow from profit after premium

For each final spot subtract the premium from the intrinsic value. A straddle buys both options, so net profit is absolute distance from strike minus both premiums. Expiry charts use the entry premium without carry or fees. In the text plots rows are final spots, the vertical bar is zero and each horizontal character represents two currency units.

p11.py · line 43

~~~python
# Step 4. Separate expiry cash flow from profit after premium
def strategies(x, c, p):
    return [max(x-100,0)-c, max(100-x,0)-p, abs(x-100)-c-p]


def diagram(rows, column):
    # One character per two currency units, origin at column 15.
    plot = []
    for row in rows:
        line = [" "]*45
        line[15] = "|"
        line[min(44,max(0,15+round(row[column]/2)))] = "*"
        plot.append(f"{row[0]:3} " + "".join(line).rstrip())
    return plot


def run(case=0):
    s, t, vol = [(100,1,.2),(90,.25,.4),(105,.02,.15)][case]
    def quote(k, put=False):
        return analytics(s,k,t,.04,vol,put)
    chain = [[k,round(quote(k)["price"],4),round(quote(k,True)["price"],4)]
             for k in (90,100,110)]
    c,p = quote(100)["price"],quote(100,True)["price"]
    rows = [[x]+[round(v,3) for v in strategies(x,c,p)] for x in range(60,141,5)]
    return dict(spot=s, years=t, chain_strike_call_put=chain,
                call={k:round(v,6) for k,v in quote(100).items()},
                implied=round(implied(c,s,100,t,.04),6),
                break_even=[round(v,3) for v in (100+c,100-p,100-c-p,100+c+p)],
                expiry_columns="spot, call, put, straddle", expiry=rows,
                charts={name:diagram(rows,i) for i,name in enumerate(("call","put","straddle"),1)})
~~~

#### 5. Verify parity and compare analytic delta with bump-and-reprice

Check call minus put against spot minus discounted strike. Independently estimate delta by repricing spot ±0.01. Compare analytic and numerical results before trusting the other sensitivities. These tests catch sign and scale mistakes even when a single premium looks plausible.

p11.py · line 75

~~~python
# Step 5. Verify parity and compare analytic delta with bump-and-reprice
~~~

### Results to reproduce

#### 0  One year

**Expected result**  Call is about 9.9251, put about 6.004. Straddle breaks even near 84.071 and 115.929.

The implied volatility round-trip returns 0.20.

#### 1  Shorter and volatile

**Expected result**  Spot 90, quarter year and 40% volatility. The call is about 3.8614.

Multiple inputs changed. Do not attribute the difference to volatility alone.

#### 2  Near expiry

**Expected result**  Spot 105 with 0.02 years left. The 100 put is nearly worthless.

Inspect sensitivity to small quote rounding before reporting implied volatility.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/11.json.

~~~python
def test():
    c,p = (analytics(100,100,1,.04,.2,flag)["price"] for flag in [False,True])
    assert abs(c-p-100+100*exp(-.04))<1e-8
    assert [run(i)["implied"] for i in range(3)] == [.2,.4,.15]
    a,b = [analytics(x,100,1,.04,.2)["price"] for x in (99.99,100.01)]
    assert abs((b-a)/.02-run()["call"]["delta"]) < 1e-6
    assert abs(strategies(100+c+p,c,p)[2]) < 1e-9

    # Boundary check · Vega convention and put inversion
    def put(v):
        return analytics(95,100,.5,.03,v,True)
    finite = (put(.2001)["price"]-put(.1999)["price"])/.02
    assert abs(finite-put(.2)["vega_per_point"]) < 1e-6
    assert abs(implied(put(.2)["price"],95,100,.5,.03,True)-.2) < 1e-9
~~~

### Boundary test · Vega convention and put inversion

How do you catch a factor-of-100 error in vega?

Reprice a put at 19.99% and 20.01% volatility. The shift between runs is 0.02 volatility points. Divide the premium difference by 0.02 and compare with vega per point. Recover the same 20% implied volatility from the original put and confirm that the put flag is carried through the solve.

### Failure investigation

A premium below the discounted intrinsic lower bound cannot be repaired by forcing volatility toward zero. Check rights, dividend treatment, expiry units, stale quotes and contract multiplier. Reject invalid input explicitly.

### Change one input

**At final spot 120 in the base case, what does the straddle earn?**

Gross payoff is 20. Subtract about 15.929 in premiums to get approximately 4.071 per underlying unit.

### Interview practice

**Why can a correct directional view lose money?**

The spot move can be smaller than the paid premium. Before expiry time decay and changes in implied volatility can also dominate delta.

**How would you handle expiry exactly?**

Use intrinsic value directly. The d1 denominator vanishes at zero time and a unique implied volatility cannot be recovered from expiry payoff.

### Further reading

- [OIC / Options pricing](https://www.optionseducation.org/advancedconcepts/black-scholes-formula)
- [OIC / Greeks](https://www.optionseducation.org/advancedconcepts/understanding-options-greeks)
- [OCC / Options disclosure](https://www.theocc.com/company-information/documents-and-archives/options-disclosure-document)

---

<a id="project-12"></a>

## 12  Crypto Exchange Simulator

Reconcile a fictional spot wallet and a separately margined linear perpetual. No live venue, keys or transfers are involved. Spot fees are charged in USD. The perpetual charges positive funding to longs and uses a single end-of-interval mark for its maintenance test.

### Requirements

- Spot trading
- Wallet balances
- Locked balances
- Maker and taker fees
- Perpetual futures
- Funding
- Margin
- Liquidation
- Exchange-specific assumptions

### Architecture

Available balance → order reserve → fills and fees → cancellation release → separate perpetual margin → funding and liquidation decision

### Inputs and local setup

Start with 1,000 USD. Bid for five ALD at 100. Receive two at 99 as maker and one at 100 as taker. The perpetual starts with 20 collateral against two units at 100, a 0.1% funding event and a maintenance rate of 5%.

Keep these files beside run.py in the extracted folder. p12.py.

~~~sh
python3 run.py 12
python3 run.py 12 1
python3 run.py 12 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Reserve quote currency at the maximum fee

Lock the full limit value plus the maximum fee of 0.2%. The reservation is 501, leaving 499 immediately available. Keep locked and free balances distinct. A second order cannot spend the same reserve. Decimal arithmetic keeps the wallet equality exact at this precision.

p12.py · line 1

~~~python
"""Fictional ALD/USD venue. Entirely local, no private keys or exchange API."""
from decimal import Decimal as D


# Step 1. Reserve quote currency at the maximum fee
class Wallet:
    def __init__(self, dollars):
        self.free = D(dollars)
        self.coins = self.locked = self.fees = D(0)
        self.remaining = 0

    def bid(self, coins, limit):
        reserve = D(coins)*limit*D("1.002")
        if self.remaining or min(coins,limit)<=0 or reserve > self.free:
            raise ValueError("cannot reserve")
        self.limit, self.remaining = limit, coins
        self.free -= reserve
        self.locked = reserve
~~~

#### 2. Release price improvement and unused fee reserve per fill

On each spot fill, release its original reservation and debit actual gross plus fee. The maker pays 198 × 0.001 = 0.198. The taker pays 100 × 0.002 = 0.200. Return all unused reserve on cancel. The optional sell path tests the opposite cash and asset directions.

p12.py · line 20

~~~python
    # Step 2. Release price improvement and unused fee reserve per fill
    def buy(self, size, price, maker):
        if not 0 < size <= self.remaining or not 0 < price <= self.limit:
            raise ValueError("invalid trade")
        release = D(size)*self.limit*D("1.002")
        gross = D(size)*price
        fee = gross*D("0.001" if maker else "0.002")
        self.free += release-gross-fee
        self.locked -= release
        self.fees += fee
        self.coins += size
        self.remaining -= size

    def sell(self, size, price, maker=False):
        if not 0 < size <= self.coins or price <= 0:
            raise ValueError("insufficient asset or invalid price")
        proceeds = D(size)*price
        fee = proceeds*D("0.001" if maker else "0.002")
        self.coins -= size
        self.free += proceeds-fee
        self.fees += fee

    def cancel(self):
        self.free += self.locked
        self.locked = D(0)
        self.remaining = 0
~~~

#### 3. Keep the isolated linear perpetual separate from the spot wallet

For signed units n, mark-to-market is n times mark minus entry inside parentheses. Funding cash flow is −n × mark × rate. Add both to collateral, then compare with 5% of absolute marked exposure. This exercise closes the isolated position at the mark on a breach. It does not simulate a liquidation auction or guarantee recovery at that price.

p12.py · line 48

~~~python
# Step 3. Keep the isolated linear perpetual separate from the spot wallet
def perpetual(units, entry, mark, rate, collateral):
    if not units or min(entry,mark) <= 0 or collateral < abs(units)*entry*.10:
        raise ValueError("invalid initial margin")
    funding = -units*mark*rate
    pnl = units*(mark-entry)
    equity = collateral+pnl+funding
    maintenance = abs(units)*mark*.05
    liquidate = equity <= maintenance
    return dict(funding=round(funding,4), pnl=pnl, equity=round(equity,4),
                maintenance=round(maintenance,4), liquidation=liquidate,
                units_after_mark=0 if liquidate else units)
~~~

#### 4. Inspect balances before and after cancellation

Prove wallet conservation separately from derivatives equity. Remaining free USD plus 298 gross and 0.398 fees equals 1,000 after cancellation. The three coins remain in the wallet. Do not add unrealized derivative profit to available spot cash in this isolated design.

p12.py · line 62

~~~python
# Step 4. Inspect balances before and after cancellation
def run(case=0):
    w = Wallet(1000)
    w.bid(5,100)
    w.buy(2,99,True)
    w.buy(1,100,False)
    before = [str(w.free),str(w.locked)]
    w.cancel()
    return dict(before_cancel=before, free_usd=str(w.free), coins=str(w.coins),
                fees=str(w.fees), locked=str(w.locked),
                perp=perpetual(-2 if case==2 else 2,100,[102,92,102][case],.001,20))
~~~

### Results to reproduce

#### 0  Long at 102

**Expected result**  Perpetual equity is 23.796 with maintenance 10.20.

Positive price movement exceeds the funding payment.

#### 1  Mark falls to 92

**Expected result**  Equity is 3.816 versus 9.20 required. Remaining perpetual size becomes zero.

The maintenance test uses the mark under this contract.

#### 2  Short at 102

**Expected result**  Funding is +0.204 and equity is 16.204.

Shorts receive positive funding here but lose on the higher mark.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/12.json.

~~~python
def test():
    x = run()
    assert D(x["free_usd"])+D(x["fees"])+298 == 1000
    assert run(1)["perp"]["liquidation"] and run(1)["perp"]["units_after_mark"] == 0
    assert x["perp"]["funding"] == -run(2)["perp"]["funding"]
    w = Wallet(1000)
    w.bid(1,100)
    w.buy(1,100,True)
    w.sell(1,100)
    assert w.free == D("999.700") and w.coins == 0

    # Boundary check · Partial reserve release
    w = Wallet(300)
    w.bid(2,100)
    w.buy(1,98,True)
    assert w.locked == D("100.20")
    w.cancel()
    w.cancel()
    assert (w.coins,w.locked,w.free) == (1,0,D("201.902"))
~~~

### Boundary test · Partial reserve release

A cancellation is delivered twice after a better-priced maker fill. Which balances should change?

Reserve 200.40 for two coins. One fills at 98 with a 0.098 maker fee. The first cancellation releases the remaining 100.20. The second can release zero only. End with one coin, zero locked and 201.902 free. Reconcile cash plus cost plus fees to the original 300.

### Failure investigation

A dispute may compare last trade with the contractual mark. Reconstruct position at the funding cutoff, mark, fee currency, collateral mode and event order. Cross margin, inverse contracts and tiered maintenance require different equations.

### Change one input

**Buy one coin at 100 as maker and sell at the same price as taker. What remains?**

With 1,000 initial USD, the two fees total 0.30. The wallet ends flat at 999.70.

### Interview practice

**Does maker always mean lower fees?**

Only the illustrative schedule guarantees that here. Apply the actual execution role, tier, applicable discounts and fee asset.

**Why use separate balance buckets?**

A reserve protects open obligations, whereas realized cash, collateral and unrealized P&L follow different release and withdrawal rules.

### Further reading

- [Deribit / Inverse and linear perpetuals](https://support.deribit.com/hc/en-us/articles/31424954847133-Inverse-Perpetual)
- [Kraken / Feed updates](https://docs.kraken.com/exchange/guides/websockets/reconnection)
- [Bitcoin / Confirmations](https://developer.bitcoin.org/devguide/block_chain.html)

---

<a id="project-13"></a>

## 13  FX Trading Calculator

Translate a two-way FX quote into the actual currency amounts paid and received. Use executable sides for inversion and a cross, apply signed forward points and calculate a joint business-date settlement in an illustrative T+2 convention.

### Requirements

- Currency conversion
- Bid and ask
- Pip value
- Cross rates
- Forward points
- FX P&L
- Value dates

### Architecture

Currency pair → client direction → executable side → amount and pip value → cross and forward → joint settlement → exit P&L

### Inputs and local setup

EUR/USD quotes 1.1000 by 1.1002 in USD per EUR. USD/JPY quotes 149.98 by 150.02 in JPY per USD. Buy 100,000 EUR on Friday 6 March 2026. The calendars are synthetic.

Keep these files beside run.py in the extracted folder. p13.py.

~~~sh
python3 run.py 13
python3 run.py 13 1
python3 run.py 13 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Quote in units of counter currency per unit of base

Buying the base costs the dealer’s ask. Selling the base earns the bid. Inverting reverses the two sides before reciprocation, because the largest original price is the smallest reciprocal. For EUR/JPY, selling EUR produces USD at bid and selling that USD earns JPY at bid. Multiply corresponding asks for the reverse trade.

p13.py · line 1

~~~python
"""EUR/USD and USD/JPY in a synthetic two-dealer market."""
from datetime import date, timedelta
from decimal import Decimal as D


# Step 1. Quote in units of counter currency per unit of base
def validate(pair):
    if not 0 < pair[0] <= pair[1]:
        raise ValueError("bad spread")
    return pair


def invert(pair):
    bid,ask = validate(pair)
    return 1/ask,1/bid


def cross(ab,bc):
    b,a = validate(ab)
    x,y = validate(bc)
    return b*x,a*y
~~~

#### 2. Count only shared settlement days

Start counting after trade date. Skip weekends and any closure affecting either currency in the exercise. With Monday open, Monday and Tuesday are the first two eligible days. A holiday in either calendar shifts the second day to Wednesday. Real pairs can have other conventions, cutoffs and intervening-day rules. Validate the lag as a nonnegative integer before entering the day-count loop. A fractional lag would never reach zero by subtraction of whole days.

p13.py · line 24

~~~python
# Step 2. Count only shared settlement days
def spot_date(trade, closed_a, closed_b, lag=2):
    if type(lag) is not int or lag < 0:
        raise ValueError("lag")
    while lag:
        trade += timedelta(days=1)
        if trade.weekday() < 5 and trade not in closed_a and trade not in closed_b:
            lag -= 1
    return trade
~~~

#### 3. Select the executable side and apply signed forward points

One pip is 0.0001 USD per EUR in the fixture, so 100,000 EUR has a 10 USD pip value. Add the signed bid and ask points to the corresponding spot sides. Eight and ten points produce 1.1008 by 1.1012. This converts a quote and does not derive a funding curve.

p13.py · line 35

~~~python
# Step 3. Select the executable side and apply signed forward points
def run(case=0):
    eu = (D("1.1000"), D("1.1002"))
    uj = (D("149.98"), D("150.02"))
    base = D(100000)
    pip = D("0.0001")
    entry = eu[1]
    exit_bid = [D("1.1020"),D("1.0990"),eu[0]][case]
    holidays = {date(2026,3,9)} if case==1 else set()
    value = spot_date(date(2026,3,6),set(),holidays)
    points = (-15,-13) if case==2 else (8,10)
    fwd = validate(tuple(v+x*pip for v,x in zip(eu,points)))
    return dict(buy_eur_cost_usd=str(base*entry), sell_eur_proceeds_usd=str(base*eu[0]),
                inverse=[str(round(x,7)) for x in invert(eu)],
                eur_jpy=[str(x) for x in cross(eu,uj)], pip_usd=str(base*pip),
                forward=[str(x) for x in fwd], value_date=str(value),
                pnl_usd=str(base*(exit_bid-entry)))
~~~

#### 4. Check spread direction, weekend and holiday boundaries

For the long EUR trade, multiply the exit bid less entry ask by the base amount. Exit at 1.1020 earns 18 pips, or 180 USD. In the unchanged market the round trip costs the two-pip spread. Verify that an inverted quote never has bid above ask.

p13.py · line 54

~~~python
# Step 4. Check spread direction, weekend and holiday boundaries
~~~

### Results to reproduce

#### 0  Ordinary spot

**Expected result**  Cost is 110,020 USD and value date is 10 March.

Cross bid is 164.978 JPY per EUR.

#### 1  One currency closed

**Expected result**  Value date is 11 March and the lower exit bid loses 120 USD.

Timing and economic changes have separate causes.

#### 2  Negative points

**Expected result**  Forward bid and ask are 1.0985 and 1.0989. Spot round trip loses 20 USD.

Points must retain sign and scale.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/13.json.

~~~python
def test():
    assert D(run()["pnl_usd"]) == 180 and D(run(2)["pnl_usd"]) == -20
    assert run()["value_date"] == "2026-03-10"
    assert run(1)["value_date"] == "2026-03-11"
    assert invert((2,4)) == (.25,.5)

    # Boundary check · Two calendars and a shared holiday
    fri = date(2026,3,6)
    mon, tue = fri+timedelta(days=3), fri+timedelta(days=4)
    assert spot_date(fri,{mon},{mon,tue}) == date(2026,3,12)
    assert spot_date(fri,{mon},{tue}) == date(2026,3,12)
~~~

### Boundary test · Two calendars and a shared holiday

Friday is the trade date. Monday is closed in both currencies and Tuesday only in the second. When is T+2?

Wednesday is the first shared business day and Thursday the second. Taking the later of two independently counted spot dates can fail when closures alternate. This exercise counts the intersection directly. Real settlement requires the pair’s calendars, cut-off and lag conventions.

### Failure investigation

An off-by-one value date can cause a funding break even when P&L agrees. Compare currency calendars, trade timestamp, local cutoff and fixing convention. Do not silently change trade date to make settlement match.

### Change one input

**How many EUR can 55,010 USD purchase at the given spot quote?**

Divide 55,010 by the EUR ask of 1.1002 to receive exactly 50,000 EUR.

### Interview practice

**Can every currency pair use the same pip scale?**

No. Keep the quotation and pip conventions in instrument metadata and convert the resulting pip value into the reporting currency if necessary.

**Why can multiplying two midpoints mislead?**

Midpoints omit the spread paid on both executable legs. Timing, depth and settlement mismatches can add further differences.

### Further reading

- [GFXC / FX Global Code](https://www.globalfxc.org/fx-global-code/)
- [BIS / FX settlement](https://www.bis.org/publications/settlement-risk-foreign-exchange-transactions.pdf)
- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)

---

<a id="project-14"></a>

## 14  Swap Cash-Flow Generator

Build a one-year receive-floating, pay-fixed interest rate swap. Separate reset decisions, accrual, payment and discounting. This example uses a fictional term fixing known at period start, not compounded overnight SOFR.

### Requirements

- Fixed leg
- Floating leg
- Payment schedule
- Reset dates
- Accrual factors
- Net payments
- Present value

### Architecture

Quarterly schedule → observed fixing or projected rate → accrual fraction → opposing coupons → net payment → present value

### Inputs and local setup

Start 15 January 2026 with 1,000,000 notional. Pay 3.6% fixed. Receive 3.2% at the first reset, followed by forecasts of 3.7%, 3.9% and 4.1%. Use a 3% continuously compounded discount rate. Project 09 supplies the month-shift function.

Keep these files beside run.py in the extracted folder. p14.py, p09.py.

~~~sh
python3 run.py 14
python3 run.py 14 1
python3 run.py 14 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Keep unadjusted accrual dates distinct from payment dates

Generate unadjusted three-month boundaries, then move a weekend payment forward. Accrue actual calendar days divided by 360 between the unadjusted dates. The first interval has 90 days. A later payment adjustment changes its discount time without changing this contractual accrual rule.

p14.py · line 1

~~~python
"""Receive a simple floating term rate, pay fixed. Synthetic USD swap."""
from datetime import date, timedelta
from math import exp
from p09 import shift


# Step 1. Keep unadjusted accrual dates distinct from payment dates
def schedule(start, periods):
    for i in range(periods):
        a,b = shift(start,3*i),shift(start,3*(i+1))
        pay = b
        while pay.weekday()>=5:
            pay += timedelta(days=1)
        yield a,b,pay,(b-a).days/360
~~~

#### 2. Use the observed reset when known and a forecast for future resets

Select observed fixings for resets on or before valuation. Future rates come from the forecast map. Multiply each rate by notional and accrual fraction. The first floating receipt is 8,000 against a 9,000 fixed payment, so the net is −1,000. Discount each net payment using actual days to pay divided by 365.

p14.py · line 17

~~~python
# Step 2. Use the observed reset when known and a forecast for future resets
def value(today, start, notional, fixed, fixings, forwards, discount):
    rows = []
    pv = annuity = floating_pv = 0
    for reset,end,pay,alpha in schedule(start,4):
        if pay <= today:
            continue
        known = reset <= today
        rates = fixings if known else forwards
        if reset not in rates:
            raise ValueError("missing rate for "+str(reset))
        fixed_cf = notional*fixed*alpha
        float_cf = notional*rates[reset]*alpha
        net = float_cf-fixed_cf
        factor = exp(-discount*(pay-today).days/365)
        pv += factor*net
        floating_pv += factor*float_cf
        annuity += factor*notional*alpha
        rows.append([str(reset),str(end),str(pay),"fixed reset" if known else "forecast",
                     round(alpha,6),round(fixed_cf,2),round(float_cf,2),
                     round(net,2),round(factor,7),round(factor*net,2)])
    return dict(columns="reset, end, pay, source, accrual, fixed, floating, net, DF, PV",
                payments=rows, value=round(pv,2), par=floating_pv/annuity if annuity else None)
~~~

#### 3. Shock the forecast curve without overwriting an observed fixing

Raise only the future forecasts by one percentage point. The first known receipt must stay 8,000. A missing historical reset results in a hold even when a forecast appears available. Record the valuation date and source of each row to distinguish data loss from market movement.

p14.py · line 42

~~~python
# Step 3. Shock the forecast curve without overwriting an observed fixing
def run(case=0):
    start = date(2026,1,15)
    forwards = {shift(start,3*i):.035+i*.002+(.01 if case==1 else 0) for i in (1,2,3)}
    fixings = {start:.032} if case!=2 else {}
    try:
        return value(start,start,1000000,.036,fixings,forwards,.03)
    except ValueError as exc:
        return {"hold":str(exc)}
~~~

#### 4. Zero the present value at the solved par rate

Compute the par fixed rate as the present value of floating payments divided by the discounted notional-weighted accrual sum. Substitute it back into the fixed leg. The resulting net value should be zero within reporting precision. This also tests the sign of the two legs.

p14.py · line 53

~~~python
# Step 4. Zero the present value at the solved par rate
~~~

### Results to reproduce

#### 0  Observed and projected

**Expected result**  Net present value is 1,246.08. Par is approximately 3.7252%.

Higher later receipts outweigh the first negative payment.

#### 1  Forecast shock

**Expected result**  Value rises to 8,715.41 while the known fixing stays unchanged.

This is forecast risk with the discount curve held fixed.

#### 2  Missing reset

**Expected result**  Valuation is held for the 15 January rate.

A published rate and an estimate have different evidentiary status.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/14.json.

~~~python
def test():
    assert run(1)["value"] > run()["value"] and "hold" in run(2)
    a = date(2026,1,15)
    f = {shift(a,3*i):.035+i*.002 for i in (1,2,3)}
    assert value(a,a,1e6,run()["par"],{a:.032},f,.03)["value"] == 0

    # Boundary check · Payment roll versus accrual
    a,b,pay,fraction = next(schedule(date(2025,11,15),1))
    assert b == date(2026,2,15) and pay == date(2026,2,16)
    assert fraction == 92/360
~~~

### Boundary test · Payment roll versus accrual

What changes if an unadjusted quarter ends on Sunday?

From 15 November 2025 to 15 February 2026 the accrual contains 92 days. In this convention Monday is the payment date. Use 92/360 for each coupon and discount to Monday. Accruing the extra day would add 100 on 900,000 at 4%.

### Failure investigation

If valuations disagree, first compare schedule dates, calendars, day counts and cash-flow directions row by row. Only then compare curves. This model has no holiday center, collateral basis, accrual stubs or exchange of principal.

### Change one input

**Increase just the fixed coupon by 10 bp. What happens to the receiver’s value?**

It falls by 0.001 times the discounted fixed-leg annuity. Payment dates and floating amounts are unchanged.

### Interview practice

**Why can there be two curves?**

Future reference rates and the discounting of collateralized cash flows answer different economic questions. A contract-specific framework determines both.

**What changes for compounded overnight interest?**

Build a daily observation schedule and compound the realized daily factors under the applicable lookback, holiday and rounding conventions. A single reset at the period start is insufficient.

### Further reading

- [BIS / Derivative terms](https://data.bis.org/help/glossary?item=Forwards+and+swaps)
- [NY Fed / SOFR methodology](https://www.newyorkfed.org/markets/reference-rates/sofr-averages-and-index)
- [ISDA / Collateral operations](https://www.isda.org/collateral-management-sop)

---

<a id="project-15"></a>

## 15  Additional Financial Product Simulations

Work through seven independent product calculations. Write the units and cash-flow direction next to each input. The common reconciliation problem is applying a valid rate to the wrong base, instrument or set of dates.

### Requirements

- Commodity hedging
- ETF creation and redemption
- Mutual fund NAV
- Structured product payoff
- Treasury bill yield
- Repo interest
- Securities borrowing costs

### Architecture

Contract terms → exposure or entitlement → rate and calendar → cash flow → independent arithmetic check

### Inputs and local setup

A buyer needs 1,050 commodity units. ETF creations use 50,000 shares. A separate fund has 5,000 units. A note has a terminal barrier at 70% and capped upside of 12%. The financing exercises use simple actual days over 360.

Keep these files beside run.py in the extracted folder. p15.py.

~~~sh
python3 run.py 15
python3 run.py 15 1
python3 run.py 15 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Hedge a future purchase and retain basis risk

Hedge a future purchase with ten long futures of 100 units. Spot rises from 75 to 82 while futures rise from 76 to 82. The futures gain is 6,000, leaving 86,100 − 6,000 = 80,100 of effective cost. The 1,350 increase from the original budget combines 1,000 of imperfect price tracking and 350 on the 50 unhedged units.

p15.py · line 1

~~~python
"""Independent product worksheets. All numbers use fictional contract terms."""


# Step 1. Hedge a future purchase and retain basis risk
def hedge(units, lot, spot_start, spot_end, future_start, future_end):
    lots = units//lot
    offset = lots*lot*(future_end-future_start)
    return dict(lots=lots, unhedged_units=units-lots*lot, futures_gain=offset,
                effective_cost=units*spot_end-offset,
                cost_change=units*(spot_end-spot_start)-offset)
~~~

#### 2. Keep primary-market units separate from investor NAV

For ETF creation, the fund receives 2,500 A at 80, 1,000 B at 50 and 500 cash. Basket value 250,500 divided by 50,000 shares gives 5.01 per share. Redemption reverses the transfers. Separately, mutual fund NAV equals 49,000 holdings plus 2,000 cash less 1,000 liabilities over 5,000 units, or 10. The exercise ignores fees and cutoffs.

p15.py · line 13

~~~python
# Step 2. Keep primary-market units separate from investor NAV
def create(redeem=False):
    sign = -1 if redeem else 1
    return dict(fund_shares=sign*50000, basket_A=sign*2500, basket_B=sign*1000,
                cash_to_fund=sign*500, basket_per_share=(2500*80+1000*50+500)/50000)


def nav(holdings, cash, liabilities, shares):
    if shares <= 0:
        raise ValueError("no units")
    return (sum(q*p for q,p in holdings)+cash-liabilities)/shares
~~~

#### 3. Map terminal product terms to cash, then annualize a bill two ways

Below the note barrier the holder receives 100 times the terminal ratio. Exactly at 70% protection applies, and above par gains stop at 112. This is a terminal-only condition. For a bill priced at 98 redeeming at 100 in 90 days, bank discount is 2/100 × 360/90 = 8%. Simple annualized investment yield is 2/98 × 365/90, about 8.277%. These are different quotation conventions.

p15.py · line 26

~~~python
# Step 3. Map terminal product terms to cash, then annualize a bill two ways
def note(ratio):
    if ratio < 0:
        raise ValueError("negative underlying")
    return 100*(ratio if ratio < .7 else 1+min(.12,max(0,ratio-1)))


def bill(face, price, days):
    if min(face, price, days) <= 0:
        raise ValueError("positive bill inputs required")
    gain = face-price
    return dict(bank_discount=round(gain/face*360/days,6),
                simple_investment_yield=round(gain/price*365/days,6))
~~~

#### 4. Apply each financing rate to its contractual base

A 2% haircut on 100,000 of collateral supplies 98,000 of repo cash. Interest is 98,000 × 5% × days/360. Repurchase cash adds that interest. Borrowing 500 securities marked at 80 costs 40,000 × 3% × days/360. The fictional borrow uses constant value and rate. A real schedule may revalue both daily.

p15.py · line 41

~~~python
# Step 4. Apply each financing rate to its contractual base
def run(case=0):
    days = [1,3,7][case]
    ratio = [.69,.70,1.20][case]
    cash = 100000*(1-.02)
    repo = cash*.05*days/360
    loan = 500*80*.03*days/360
    return dict(hedge=hedge(1050,100,75,[82,70,81][case],76,[82,72,76][case]),
                etf=create(case==1), nav=nav([(800,50),(100,90)],2000,1000,5000),
                terminal_ratio=ratio, note_cash=round(note(ratio),2), bill=bill(100,98,90),
                days=days, repo_interest=round(repo,2), repurchase=round(cash+repo,2),
                borrow_fee=round(loan,2))
~~~

### Results to reproduce

#### 0  One day

**Expected result**  Note pays 69. Repo interest is 13.61 and borrow fee 3.33.

The terminal ratio is just below the barrier.

#### 1  Three days

**Expected result**  Note pays 100 at the barrier. Borrow charge is 10 and the ETF transfers reverse.

Use unrounded daily amounts when accumulating interest.

#### 2  Seven days

**Expected result**  Note caps at 112. Hedge cost rises 6,300 because futures are flat.

A nominal hedge does not remove basis risk.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/15.json.

~~~python
def test():
    assert [run(i)["note_cash"] for i in range(3)] == [69,100,112]
    assert run()["nav"] == 10 and run(1)["borrow_fee"] == 10
    assert run(1)["etf"]["basket_A"] == -run()["etf"]["basket_A"]
    assert run(2)["hedge"]["cost_change"] == 6300

    # Boundary check · Barrier equality and basket direction
    assert abs(note(.6999)-69.99)<1e-8 and note(.7)==100
    assert abs(note(2)-112)<1e-8
    a,b = create(),create(True)
    for field in ("fund_shares","basket_A","basket_B","cash_to_fund"):
        assert a[field]+b[field] == 0
    assert a["basket_per_share"] == b["basket_per_share"] > 0
~~~

### Boundary test · Barrier equality and basket direction

How do you test whether a protection barrier is inclusive?

Value the note immediately below 70%, at 70% and far above the cap. The first value participates in the loss, equality returns par and the upside stops at 112. Separately reverse a creation basket and require the cash and every quantity to net to zero. The per-share ratio must stay positive.

### Failure investigation

A valuation dispute around a barrier requires the observation rule, exact fixing, rounding sequence and issuer terms. A continuously monitored knock-in and a terminal-only condition can pay differently on the same final price.

### Change one input

**Double the haircut to 4% and hold the rate and three-day term fixed. What changes?**

Available cash becomes 96,000. Interest becomes 40.00 and repurchase amount 96,040. The borrowing fee belongs to a separate contract and stays 10.

### Interview practice

**Does an ETF market price have to equal the basket value?**

No. Creation and redemption support arbitrage, but liquidity, costs and stale constituent prices can produce differences.

**Why distinguish a repo from a securities loan?**

The economic objective and calculation base differ. Reconcile cash financing against the repo principal and the loan fee against the contractually valued securities or collateral base.

### Further reading

- [CME / Commodity hedging](https://www.cmegroup.com/trading/agricultural/files/grain-oilseed-hedgers-guide.pdf)
- [SEC / ETF mechanics](https://www.investor.gov/introduction-investing/investing-basics/glossary/authorized-participants)
- [SEC / Mutual funds](https://www.investor.gov/introduction-investing/investing-basics/glossary/mutual-funds)
- [SEC / Structured notes](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-76)
- [TreasuryDirect / Bills, notes and bonds](https://treasurydirect.gov/marketable-securities/understanding-pricing/)
- [New York Fed / Repo](https://www.newyorkfed.org/markets/domestic-market-operations/monetary-policy-implementation/repo-reverse-repo-agreements)
- [ISLA / Securities lending](https://www.islaemea.org/assets/smart-pdfs/isla-securities-lending-market-report-march-2021/files/downloads/ISLA_SLReport_Feb2021_final.pdf)

---

<a id="project-16"></a>

## 16  SQL Trade Reconciliation System

Build an exception-first reconciliation between independent desk and broker files. Using SQLite lets you run the schema, queries and query plan locally. The ledger represents one day of activity with zero opening positions.

### Requirements

- Create realistic database schemas.
- Insert fictional trading data.
- Introduce mismatches.
- Identify duplicate trades.
- Identify missing executions.
- Calculate quantity discrepancies.
- Reconcile positions.
- Generate exception reports.
- Optimize investigation queries.

### Architecture

Source rows → raw stage → grouped execution identities → exception classes → signed position differences → indexed investigation

### Inputs and local setup

The schema lives in reconcile.sql. The Python driver seeds five executions E1–E5 at broker A for F1. Sizes are 10, 20, 30, 40 and 50 shares. E3 is a sale. Modify only one population at a time when reproducing a break.

Keep these files beside run.py in the extracted folder. p16.py, reconcile.sql.

~~~sh
python3 run.py 16
python3 run.py 16 1
python3 run.py 16 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Store independent populations. Raw staging deliberately allows repeats.

Load raw source rows with a separate row ID. A uniqueness constraint on an execution would discard the very duplicate we want to observe. Constrain the source, positive quantities, instrument and account. The index begins with the day and broker used to narrow an investigation. The SQLite checks require non-null source, account, symbol and side plus integer storage for lots and ticks. Null comparisons can conceal a mismatch, so reject incomplete evidence before classification.

reconcile.sql · line 1

~~~sql
-- Step 1. Store independent populations. Raw staging deliberately allows repeats.
PRAGMA foreign_keys=ON;
CREATE TABLE account(code TEXT PRIMARY KEY, currency TEXT NOT NULL);
CREATE TABLE instrument(symbol TEXT PRIMARY KEY, scale INTEGER CHECK(scale>0));
CREATE TABLE stage(
  row_id INTEGER PRIMARY KEY, source TEXT NOT NULL CHECK(source IN ('desk','broker')),
  trade_day TEXT NOT NULL, broker TEXT NOT NULL, eid TEXT NOT NULL,
  acct TEXT NOT NULL REFERENCES account(code), symbol TEXT NOT NULL REFERENCES instrument(symbol),
  side TEXT NOT NULL CHECK(side IN ('B','S')), qty INTEGER NOT NULL CHECK(typeof(qty)='integer' AND qty>0),
  price INTEGER NOT NULL CHECK(typeof(price)='integer' AND price>0)
);
INSERT INTO account VALUES ('F1','USD'),('F2','USD');
INSERT INTO instrument VALUES ('ALD',100),('BIR',100);
CREATE INDEX scoped ON stage(trade_day,broker,eid,source);
~~~

#### 2. Collapse rows at execution identity before comparing populations

Aggregate at day, broker and execution before comparing. Conditional counts reveal missing sides and repeated rows without an m-by-n join. The case expression reports a primary cause in priority order. Preserve the raw count, amount and distinct-value columns for secondary errors. Here execution identity is independent of allocation so a wrong account can be detected.

reconcile.sql · line 16

~~~sql
-- Step 2. Collapse rows at execution identity before comparing populations
CREATE VIEW exceptions AS
WITH paired AS (
 SELECT trade_day,broker,eid,
   SUM(source='desk') nd, SUM(source='broker') nb,
   SUM(CASE WHEN source='desk' THEN qty ELSE -qty END) raw_qty_difference,
   COUNT(DISTINCT acct) accts, COUNT(DISTINCT symbol) symbols,
   COUNT(DISTINCT side) sides, COUNT(DISTINCT price) prices
 FROM stage GROUP BY trade_day,broker,eid
), classified AS (
 SELECT *, CASE
   WHEN nd>1 OR nb>1 THEN 'DUPLICATE'
   WHEN nd=0 THEN 'MISSING_DESK'
   WHEN nb=0 THEN 'MISSING_BROKER'
   WHEN accts>1 OR symbols>1 OR sides>1 THEN 'ALLOCATION_OR_SIDE'
   WHEN raw_qty_difference<>0 THEN 'QUANTITY'
   WHEN prices>1 THEN 'PRICE'
   ELSE 'MATCH' END AS reason
 FROM paired
)
SELECT * FROM classified WHERE reason<>'MATCH';
~~~

#### 3. Reconcile signed daily movement independently of per-fill matching

For position movement assign buys positive and sells negative. Apply the opposite sign to the broker source before grouping by date, account and symbol. A missing 30-share sale gives a positive 30-share desk-minus-broker difference. A price-only error has no quantity effect.

reconcile.sql · line 38

~~~sql
-- Step 3. Reconcile signed daily movement independently of per-fill matching
CREATE VIEW differences AS
SELECT trade_day,acct,symbol,
       SUM(qty * CASE side WHEN 'B' THEN 1 ELSE -1 END
               * CASE source WHEN 'desk' THEN 1 ELSE -1 END) AS desk_less_broker
FROM stage GROUP BY trade_day,acct,symbol HAVING desk_less_broker<>0;
~~~

#### 4. Open an isolated training database and load the supplied schema

Run the driver in a fresh in-memory database. Read the SQL file relative to the Python module, insert the two populations with bound values and keep the schema identical across scenarios. To retain a training database, change the connection to a new disposable file and commit after loading. Avoid loading into an existing ledger.

p16.py · line 1

~~~python
"""SQLite staging, exception report and indexed investigation."""
import sqlite3
from pathlib import Path
from contextlib import closing


# Step 1. Open an isolated training database and load the supplied schema
def compare(rows):
    with closing(sqlite3.connect(":memory:")) as db:
        db.executescript(Path(__file__).with_name("reconcile.sql").read_text())
        db.executemany("""INSERT INTO stage(source,trade_day,broker,eid,acct,symbol,side,qty,price)
                          VALUES(?,?,?,?,?,?,?,?,?)""", rows)
~~~

#### 5. Extract the independent views and inspect a selective access path

Query exceptions and positions independently. The sample point lookup uses a bound day, broker and execution ID. Inspect EXPLAIN QUERY PLAN for the scoped index. A tiny dataset cannot establish performance. Measure read counts and elapsed time on representative skew before adding more indexes.

p16.py · line 14

~~~python
        # Step 2. Extract the independent views and inspect a selective access path
        breaks = db.execute("""SELECT broker,eid,reason,nd,nb,raw_qty_difference
                              FROM exceptions ORDER BY trade_day,broker,eid""").fetchall()
        moves = db.execute("SELECT * FROM differences ORDER BY 1,2,3").fetchall()
        plan = db.execute("""EXPLAIN QUERY PLAN SELECT * FROM stage
                         WHERE trade_day=? AND broker=? AND eid=?""",
                          ("D1","A","E2")).fetchall()
        return dict(columns="broker, execution, reason, desk rows, broker rows, raw qty delta",
                    exceptions=breaks, positions=moves,
                    indexed=any("scoped" in r[-1] for r in plan))
~~~

#### 6. Seed matching rows and introduce controlled breaks

For the broken run, two E1 desk rows contribute +10, E2 contributes +5, the missing sale contributes +30 and missing broker E4 contributes +40. E5 changes price only. The position report should total +85 while the exception report retains all five reasons.

p16.py · line 26

~~~python
# Step 3. Seed matching rows and introduce controlled breaks
def run(case=0):
    source = [("D1","A",f"E{i}","F1","ALD","S" if i==3 else "B",10*i,1000)
              for i in range(1,6)]
    desk, broker = list(source), list(source)
    if case == 0:
        desk.append(source[0])
        desk[1] = (*source[1][:-2],25,1000)
        desk.remove(source[2])
        broker.remove(source[3])
        desk[3] = (*source[4][:-1],999)
    if case == 2:
        desk[0] = (*source[0][:-2],15,1000)
        desk[1] = (*source[1][:-2],15,1000)
    return compare([("desk",*r) for r in desk]+[("broker",*r) for r in broker])
~~~

### Results to reproduce

#### 0  Five breaks

**Expected result**  Duplicate E1, quantity E2, missing desk E3, missing broker E4 and price E5.

A single net balance could not classify these causes.

#### 1  Matched books

**Expected result**  Both reports are empty.

Empty exceptions mean only that the supplied populations agree under these checks.

#### 2  Offsetting breaks

**Expected result**  Two execution differences of +5 and −5 remain while net positions agree.

Test both event-level and aggregate completeness.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/16.json.

~~~python
def test():
    x = run()
    assert len(x["exceptions"]) == 5 and x["positions"][0][-1] == 85
    assert not run(1)["exceptions"]
    assert len(run(2)["exceptions"]) == 2 and not run(2)["positions"]

    # Boundary check · Nulls and fractional fills
    for field,bad in [(4,None),(6,None),(7,2.5),(8,10.2)]:
        row = ["desk","D1","A","E","F1","ALD","B",3,10]
        row[field] = bad
        try:
            compare([row])
        except sqlite3.IntegrityError:
            continue
        raise AssertionError("accepted incomplete execution")
~~~

### Boundary test · Nulls and fractional fills

Why can two SQL rows look identical if one side is missing its account?

COUNT(DISTINCT acct) skips NULL, so one known account and one missing account can produce a count of one. Reject missing keys at ingestion. Require whole lots and integer price ticks in this SQLite fixture. Preserve malformed rows separately for correction in a production ingestion pipeline.

### Failure investigation

An empty broker extract can make every order appear missing. Verify business date, expected file coverage, row counts and source freshness before requesting corrections. Do not automate adjustments directly from the primary reason code.

### Change one input

**In the clean scenario, change E3 only on the desk from sell to buy. Predict both views.**

ALLOCATION_OR_SIDE appears for E3. Replacing −30 with +30 creates a +60 position discrepancy even though unsigned quantity difference is zero.

### Interview practice

**Why not inner join matching execution IDs?**

It drops unmatched IDs on either side and multiplies repeats. Staging both populations and grouping the union preserves both absence and multiplicity.

**How would you reconcile a correction?**

Normalize event type, revision and reference to the prior execution. Compare the complete lineage and final effective quantity against the same source cutoff.

### Further reading

- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [SQLite / Transactions](https://www.sqlite.org/lang_transaction.html)
- [SQLite / Explain query plan](https://sqlite.org/eqp.html)
- [SQLite · Column types and table constraints](https://www.sqlite.org/lang_createtable.html)

---

<a id="project-17"></a>

## 17  Python Log Analysis Utility

Reconstruct a multi-service incident without loading a large log into a Python list. Preserve source line numbers, normalize timestamps and produce a timeline, error report and latency report. Use only sanitized training data.

### Requirements

- Process large log files.
- Parse timestamps.
- Extract errors.
- Correlate order identifiers.
- Calculate latency.
- Generate incident timelines.
- Export reports.

### Architecture

Line iterator → timestamp normalization → disk-backed SQLite → indexed correlation → three CSV reports

### Inputs and local setup

Each line contains timestamp, severity, service, order reference and event. C1 starts at 09:30 UTC. Its acknowledgement arrives at 10:30:00.040 with a +01:00 offset. C2 starts 10 ms later and has a timeout but initially no ACK.

Keep these files beside run.py in the extracted folder. p17.py, orders.log.

~~~sh
python3 run.py 17
python3 run.py 17 1
python3 run.py 17 2
python3 p17.py orders.log report01
~~~

~~~text
2026-03-02T09:30:00.000+00:00 INFO OMS C1 NEW
2026-03-02T09:30:00.008+00:00 INFO GW C1 SEND
2026-03-02T09:30:00.010+00:00 INFO OMS C2 NEW
2026-03-02T09:30:00.016+00:00 INFO GW C2 SEND
2026-03-02T09:30:00.340+00:00 ERROR VIEW C2 TIMEOUT
2026-03-02T10:30:00.040+01:00 INFO GW C1 ACK
2026-03-02T09:30:00.046+00:00 INFO DB C1 COMMIT
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Normalize offsets exactly and reject malformed records

Parse five fields, reject missing offsets and unexpected severities, and convert aware timestamps to integer milliseconds from the UTC epoch. Preserve the source line number to break millisecond ties deterministically. The fixture accepts alphanumeric identifiers. Count malformed records separately so silently missing lines cannot improve the latency result.

p17.py · line 1

~~~python
"""Stream a five-field log into a disk-backed timeline. Output is CSV."""
import csv
import sqlite3
from pathlib import Path
from contextlib import closing
from datetime import datetime, timezone
from tempfile import TemporaryDirectory
from itertools import chain


# Step 1. Normalize offsets exactly and reject malformed records
def rows(lines, counts):
    epoch = datetime(1970,1,1,tzinfo=timezone.utc)
    for number, line in enumerate(lines,1):
        try:
            raw, level, service, cid, event = line.split()
            t = datetime.fromisoformat(raw.replace("Z","+00:00"))
            if t.tzinfo is None or level not in ("INFO","WARN","ERROR"):
                raise ValueError("time or severity")
            if not all(x.isalnum() for x in (service,cid,event)):
                raise ValueError("unexpected identifier")
            d = t-epoch
            ms = d.days*86400000+d.seconds*1000+d.microseconds//1000
            counts["errors"] += int(level=="ERROR")
            yield ms, number, level, service, cid, event
        except ValueError:
            counts["rejected"] += 1
~~~

#### 2. Index the stream and group only unambiguous start/end pairs

Feed the iterator directly to executemany. SQLite retains the history and can sort observations that arrived out of order. An index over time and line supports deterministic reporting. A second over client ID and event supports correlation. The application avoids a whole-file Python list but still needs disk for data and indexes.

p17.py · line 30

~~~python
# Step 2. Index the stream and group only unambiguous start/end pairs
def report(lines, folder):
    counts = {"errors":0,"rejected":0}
    folder = Path(folder)
    folder.mkdir()
    with closing(sqlite3.connect(folder/"events.db")) as db:
        db.execute("CREATE TABLE logs(ms INT,line INT,severity TEXT,service TEXT,cid TEXT,event TEXT)")
        db.executemany("INSERT INTO logs VALUES(?,?,?,?,?,?)",rows(lines,counts))
        db.execute("CREATE INDEX timeline ON logs(ms,line)")
        db.execute("CREATE INDEX orders ON logs(cid,event)")
        db.commit()
        query = """SELECT cid, SUM(event='NEW') starts, SUM(event='ACK') acks,
                    MAX(CASE WHEN event='ACK' THEN ms END) -
                    MIN(CASE WHEN event='NEW' THEN ms END) diff
                    FROM logs GROUP BY cid ORDER BY cid"""
~~~

#### 3. Export ordered evidence, errors and latency without collecting all rows

Export each cursor incrementally. Subtract the unique NEW from the unique ACK only for an unambiguous, nonnegative interval. Leave missing or repeated acknowledgements in INVESTIGATE with a blank duration. A zero would falsely imply instant service. Keep a separate timeout count regardless of eventual success.

p17.py · line 45

~~~python
        # Step 3. Export ordered evidence, errors and latency without collecting all rows
        for name, sql in [("timeline","SELECT * FROM logs ORDER BY ms,line"),
                          ("errors","SELECT * FROM logs WHERE severity='ERROR' ORDER BY ms,line"),
                          ("latency",query)]:
            with (folder/(name+".csv")).open("w",newline="") as out:
                writer = csv.writer(out)
                cur = db.execute(sql)
                writer.writerow(["cid","status","ms"] if name=="latency" else
                                [c[0] for c in cur.description])
                for row in cur:
                    if name == "latency":
                        cid,n,m,dt = row
                        ok = n == m == 1 and dt >= 0
                        row = (cid,"COMPLETE" if ok else "INVESTIGATE",dt if ok else "")
                    writer.writerow(row)
    return counts
~~~

#### 4. Reproduce missing, late and ambiguous acknowledgements

Run python3 p17.py orders.log report01 from the extracted folder to keep timeline.csv, errors.csv, latency.csv and events.db. Use a fresh output folder on each attempt. The common runner uses temporary output and displays only these small sample reports. For a large test use the direct streaming command and a new fictional file.

p17.py · line 63

~~~python
# Step 4. Reproduce missing, late and ambiguous acknowledgements
def run(case=0):
    with TemporaryDirectory() as tmp, Path(__file__).with_name("orders.log").open() as lines:
        more = [[],["2026-03-02T09:30:00.410Z INFO GW C2 ACK"],
                ["broken", "2026-03-02T09:30:00.050Z INFO GW C1 ACK"]][case]
        path = Path(tmp)/"out"
        counts = report(chain(lines,more),path)
        return dict(counts=counts, **{k:(path/(k+".csv")).read_text().splitlines()
                                     for k in ("timeline","errors","latency")})
~~~

### Results to reproduce

#### 0  Out-of-order input

**Expected result**  C1 completes in 40 ms. C2 remains unresolved.

Sorting by timestamp text alone would misplace the offset-bearing ACK.

#### 1  Late acknowledgement

**Expected result**  C2 eventually completes in 400 ms.

A timeout can describe the client experience even when a later success exists.

#### 2  Bad row and repeated ACK

**Expected result**  One rejected line and an ambiguous C1 pair are visible.

Selecting the fastest acknowledgement would hide the defect.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/17.json.

~~~python
def test():
    assert "C1,COMPLETE,40" in run()["latency"]
    assert "C2,COMPLETE,400" in run(1)["latency"]
    assert run(2)["counts"]["rejected"] == 1 and "C1,INVESTIGATE," in run(2)["latency"]

    # Boundary check · Clock normalization and negative latency
    with TemporaryDirectory() as folder:
        dest = Path(folder)/"case"
        report(["2026-03-02T09:00:01Z INFO GW X NEW",
                "2026-03-02T10:00:00+01:00 INFO GW X ACK"],dest)
        assert (dest/"latency.csv").read_text().splitlines()[-1] == "X,INVESTIGATE,"
~~~

### Boundary test · Clock normalization and negative latency

Can a later log line describe an earlier instant?

An ACK stamped 10:00 at UTC+01 occurs at 09:00 UTC. NEW at 09:00:01 UTC is one second later. Keep both observations and mark latency for investigation. Taking an absolute value would turn a clock or correlation problem into a plausible 1,000 ms measurement.

### Failure investigation

A common timezone cannot correct unsynchronized clocks. Compare the maximum possible skew to the reported interval and use component-local monotonic times where possible. This exercise assumes one day and globally unique sample references.

### Change one input

**Move C1’s ACK to 10:30:00.060+01:00. What does the report show?**

The elapsed time becomes 60 ms. Its timestamp would now be after the sample COMMIT at 46 ms, a reason to investigate event semantics or clocks even though the latency pair is valid.

### Interview practice

**How would you process a continuously rotating log?**

Checkpoint file identity and byte offset after durable ingestion, handle truncation and rotation, retain an overlap window and deduplicate by immutable event identity.

**What would a latency dashboard miss by counting only completions?**

The worst pending requests disappear from the denominator. Publish completion rate, oldest outstanding age and timeout population alongside percentiles.

### Further reading

- [OpenTelemetry · Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [Python / Date and time](https://docs.python.org/3/library/datetime.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="project-18"></a>

## 18  Bash Production Health Checker

Implement the decision layer of a production health check in Bash. It consumes a reproducible telemetry snapshot. No live host or remote service is probed. The same inputs can be collected separately by an authorized monitoring agent.

### Requirements

- Process status
- Service availability
- CPU utilization
- Memory utilization
- Disk usage
- Log freshness
- Batch status
- Alert generation

### Architecture

Nine observation fields → input validation → independent checks → alert lines → scheduler exit code

### Inputs and local setup

The row 1 200 32 100 400 1000 63 30 1 means one writer, HTTP 200, 32 busy CPU ticks of 100 elapsed, 400 memory units used of 1,000, disk 63%, log age 30 seconds and successful batch flag 1.

Keep these files beside run.py in the extracted folder. p18.py, health.sh.

~~~sh
python3 run.py 18
python3 run.py 18 1
python3 run.py 18 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Read a single snapshot from a named file or standard input

Read one row from a file or standard input. Require nine unsigned decimal fields without leading zeros and reject a zero denominator, impossible capacity or extra field. Validate before arithmetic. The bounded numeric pattern prevents shell arithmetic from interpreting names or arbitrary expressions.

health.sh · line 1

~~~bash
#!/usr/bin/env bash
# Fixture columns use unsigned decimal counts and a service status code.
set -eu
# Step 1. Read a single snapshot from a named file or standard input
read -r pid_count status busy total used capacity disk age batch extra < "${1:-/dev/stdin}" || exit 2
for v in "$pid_count" "$status" "$busy" "$total" "$used" "$capacity" "$disk" "$age" "$batch"; do
  if ! [[ "$v" =~ ^(0|[1-9][0-9]{0,8})$ ]]; then
    echo "UNKNOWN invalid sample"
    exit 2
  fi
done
if [[ -n "$extra" ]] || (( !total || !capacity || busy>total || used>capacity || disk>100 || batch>1 )); then
  echo "UNKNOWN inconsistent sample"
  exit 2
fi
~~~

#### 2. Turn each failed check into an independent diagnostic

Check for exactly one expected writer and the configured HTTP status. These answer different questions. A process may exist while readiness fails. CPU should use deltas between two cumulative samples. Memory should use one consistent definition of available capacity. Compare numerator products rather than truncated percentages at threshold boundaries.

health.sh · line 17

~~~bash
# Step 2. Turn each failed check into an independent diagnostic
rc=0
alert() { printf 'ALERT %s\n' "$1"; rc=1; }
(( pid_count == 1 )) || alert "expected one writer"
(( status == 200 )) || alert "service unavailable"
(( busy*100 < 85*total )) || alert "CPU at least 85%"
(( used*100 < 90*capacity )) || alert "memory at least 90%"
(( disk < 90 )) || alert "disk at least 90%"
(( age <= 120 )) || alert "log stale"
(( batch == 1 )) || alert "batch incomplete"
~~~

#### 3. Emit a scheduler-friendly status

Return 0 for healthy, 1 for a valid observation with failed checks and 2 for unknown data. The alert function accumulates failures so a full disk cannot obscure a stalled batch. The displayed percentages use integer division. Escalate based on the exact threshold comparisons.

health.sh · line 28

~~~bash
# Step 3. Emit a scheduler-friendly status
printf 'cpu=%d%% memory=%d%% disk=%d%% log_age=%ds\n' "$((busy*100/total))" "$((used*100/capacity))" "$disk" "$age"
if (( rc==0 )); then echo "OK"; fi
exit "$rc"
~~~

#### 4. Provide reproducible telemetry without depending on machine load

The Python wrapper supplies three deterministic rows to the real Bash process. For a direct test, save a nine-field line with its newline in sample.txt and run bash health.sh sample.txt. Inspect the printed lines and immediately run echo $? to see the exit status. A real collector should scope the writer to a service or container and record the measurement time.

p18.py · line 1

~~~python
"""Invoke the real Bash script with a synthetic observation, never a live host."""
from pathlib import Path
import subprocess


# Step 1. Provide reproducible telemetry without depending on machine load
samples = ["1 200 32 100 400 1000 63 30 1",
           "0 503 95 100 950 1000 95 240 0",
           "1 200 12 0 400 1000 55 10 1"]
~~~

#### 5. Capture a nonzero health decision without hiding it

The harness captures standard error, status and lines separately. A timeout or absent interpreter is an execution failure, not a healthy check. Schedule frequency must match log expectations. A quiet reporting process may legitimately exceed a threshold designed for continuous order flow.

p18.py · line 12

~~~python
# Step 2. Capture a nonzero health decision without hiding it
def check(sample):
    proc = subprocess.run(["bash",str(Path(__file__).with_name("health.sh"))],
                          input=sample+"\n",text=True,capture_output=True, timeout=5)
    return dict(input=sample, exit=proc.returncode, lines=proc.stdout.splitlines(),
                errors=proc.stderr.splitlines())


def run(case=0):
    return check(samples[case])
~~~

### Results to reproduce

#### 0  Healthy

**Expected result**  The script prints CPU 32%, memory 40%, disk 63% and OK. Exit is 0.

Both availability and resource checks pass.

#### 1  Cascading failure

**Expected result**  Seven independent alerts and exit 1.

Correlate the missing writer with HTTP 503 and stale logs before assigning root cause.

#### 2  Invalid counters

**Expected result**  A zero CPU total produces UNKNOWN and exit 2.

Do not manufacture a utilization value for a missing interval.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/18.json.

~~~python
def test():
    assert [run(i)["exit"] for i in range(3)] == [0,1,2]
    assert len([x for x in run(1)["lines"] if x.startswith("ALERT")]) == 7
    assert check("1 200 85 100 0 100 0 120 1")["exit"] == 1

    # Boundary check · Borderline health and unknown input
    s = "1 200 84 100 89 100 89 {} 1"
    assert [check(s.format(v))["exit"] for v in [120,121,"-"]] == [0,1,2]
    assert check(s.format(121))["lines"][0] == "ALERT log stale"
~~~

### Boundary test · Borderline health and unknown input

How do you distinguish a stale log from invalid telemetry at the time threshold?

Hold CPU at 84%, memory and disk at 89%, and set the log age to exactly 120 seconds. Expect success. At 121 seconds require one alert. A missing age supplied as a dash must exit with status 2. Preserve UNKNOWN separately so monitoring never treats a failed measurement as health.

### Failure investigation

A stalled telemetry agent can replay an old healthy sample. Add collection time and enforce maximum sample age before evaluating its contents. The included log age describes the application log, not the freshness of the complete sample.

### Change one input

**How does the row 1 200 85 100 89 100 89 120 1 score?**

Only CPU alerts. Exactly 85% breaches its inclusive threshold. Log age must exceed 120 seconds. Exit is 1.

### Interview practice

**Why check the batch result separately from process status?**

A scheduled task may exit normally without producing its expected artifact. Check business date, completion status and record totals.

**How would you avoid noisy incidents?**

Retain the raw observations. Require persistence for fluctuating resource symptoms, group correlated alerts and route a lost singleton writer immediately.

### Further reading

- [GNU · Bash manual](https://www.gnu.org/software/bash/manual/bash.pdf)
- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)

---

<a id="project-19"></a>

## 19  Monitoring and Alerting System

Implement a stateful route monitor. Distinguish a transient signal from an incident and preserve all observations even when duplicate pages are suppressed. The dashboard has one row per minute for one route.

### Requirements

- Define health metrics.
- Create thresholds.
- Configure simulated monitoring.
- Design dashboards.
- Generate alerts.
- Reduce duplicate alerts.
- Correlate failures.

### Architecture

Window measurements → threshold checks → per-route state → page or recovery → dashboard history

### Inputs and local setup

The six windows contain connectivity, oldest unprocessed age, completed request count, supplied p95 latency and rejects. Normal means connected, oldest 12 ms, p95 30 ms and no rejects. The monitor consumes precomputed windows.

Keep these files beside run.py in the extracted folder. p19.py.

~~~sh
python3 run.py 19
python3 run.py 19 1
python3 run.py 19 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Define four observable conditions and a minimum latency sample

Set explicit conditions. The oldest age must exceed 500 ms, p95 must exceed 100 ms with at least 20 samples, or rejections must reach three. A failed session is urgent on its own. The sample floor guards noisy percentiles. Missing completions still require backlog and telemetry checks.

p19.py · line 1

~~~python
"""Health windows and alert state. One correlated incident per affected route."""


# Step 1. Define four observable conditions and a minimum latency sample
def symptoms(x):
    issues = []
    if not x["session"]:
        issues.append("session")
    if x["oldest_ms"] > 500:
        issues.append("backlog")
    if x["samples"] >= 20 and x["p95"] > 100:
        issues.append("latency")
    if x["rejects"] >= 3:
        issues.append("rejects")
    return issues
~~~

#### 2. Group by route, page once and require sustained recovery

Maintain bad and good streaks, incident-open state and the last observation timestamp per route. Reject repeated or out-of-order timestamps. Ordinary symptoms need two consecutive bad observations. Connectivity loss opens immediately. Suppress further pages while open and require two good windows to resolve. A new symptom is still present on the dashboard. A missing minute clears both streak counts. It cannot establish a good observation or close an active alert. Monitor missing telemetry separately.

p19.py · line 18

~~~python
# Step 2. Group by route, page once and require sustained recovery
class Monitor:
    def __init__(self):
        self.state = {}
        self.events = []

    def observe(self, route, t, sample):
        bad = symptoms(sample)
        s = self.state.setdefault(route,dict(bad=0,good=0,open=False,last=-1))
        if t <= s["last"]:
            raise ValueError("out of order")
        # Each slot represents one minute. Missing evidence breaks a streak.
        if t != s["last"] + 1:
            s["bad"] = s["good"] = 0
        s["last"] = t
        s["bad"] = s["bad"]+1 if bad else 0
        s["good"] = s["good"]+1 if not bad else 0
        if not s["open"] and ("session" in bad or s["bad"] >= 2):
            s["open"] = True
            self.events.append([t,route,"PAGE",bad])
        elif s["open"] and s["good"] >= 2:
            s["open"] = False
            self.events.append([t,route,"RESOLVED",[]])
        return "OPEN" if s["open"] else ("WATCH" if bad else "OK")
~~~

#### 3. Render a time-aligned dashboard and retain every raw signal

Walk minute 0 through 5. Two bad points at 1 and 2 generate a page at 2. A third bad point stays open. Healthy observations at 4 and 5 resolve at 5. Route grouping links symptoms in time and ownership without claiming that one caused the others. Compare independent gateway, network and queue evidence.

p19.py · line 44

~~~python
# Step 3. Render a time-aligned dashboard and retain every raw signal
def run(case=0):
    m = Monitor()
    rows = []
    for t,load in enumerate([[0,1,1,1,0,0],[0,1,0,0,0,0],[0,2,2,1,0,0]][case]):
        s = dict(session=load!=2,oldest_ms=750 if load else 12,
                 samples=30,p95=120 if load else 30,rejects=5 if load==2 else 0)
        rows.append([t,*s.values(),m.observe("A",t,s)])
    return dict(columns="minute, connected, oldest ms, count, p95 ms, rejects, status",
                dashboard=rows, notifications=m.events)
~~~

### Results to reproduce

#### 0  Persistent load

**Expected result**  One page at minute 2 and one resolution at 5.

A continuous incident should not notify on every sample.

#### 1  Brief spike

**Expected result**  WATCH returns to OK without a page.

The elevated observation remains available for trend analysis.

#### 2  Session outage

**Expected result**  The first page moves to minute 1 and includes correlated symptoms.

A later backlog keeps the incident open while the session recovers.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/19.json.

~~~python
def test():
    assert [e[0] for e in run()["notifications"]] == [2,5]
    assert not run(1)["notifications"]
    assert run(2)["notifications"][0][0] == 1
    assert not symptoms(dict(session=True,oldest_ms=500,samples=2,p95=500,rejects=2))

    # Boundary check · Gaps in consecutive observations
    m = Monitor()
    s = dict(session=True,oldest_ms=2,samples=25,p95=10,rejects=0)
    assert m.observe("A",0,dict(s,session=False)) == "OPEN"
    assert [m.observe("A",t,s) for t in (1,5,6)] == ["OPEN","OPEN","OK"]
    assert [x[0] for x in m.events] == [0,6]
~~~

### Boundary test · Gaps in consecutive observations

If the feed skips three minutes between good samples, can an incident close?

A missing slot breaks the evidence streak. Page immediately on a disconnect. A clean minute at 1 and another at 5 leave the page open. Minute 6 supplies the second consecutive clean observation. In operation, page independently for missed telemetry so gaps cannot hide an outage.

### Failure investigation

The demonstration has contiguous minute samples. A production monitor must detect a missing window and expire stale state. Treating a ten-minute gap as two adjacent observations would create false confidence. Persist open incident state across monitor restarts.

### Change one input

**What happens if minute 5 is bad again in the baseline?**

The recovery streak resets. There is no resolution and no second opening page. Two fresh healthy windows are needed.

### Interview practice

**Why aggregate by route instead of globally?**

One broken route could otherwise suppress an unrelated outage or dilute a serious local problem in fleet averages.

**How can paging rules be evaluated?**

Replay labelled incidents and quiet periods. Measure missed user-impact events, delay to detection, duplicate notifications and time to clear.

### Further reading

- [Google SRE · Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Prometheus · Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Google SRE · Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

---

<a id="project-20"></a>

## 20  Production Incident Simulator

Run a staged incident interview. You own the first investigation and update, while the desk owns trading decisions. Each simulation exposes four observations in order and asks you to choose a response. The score measures decisions in these fictional conditions.

### Requirements

- Provide a fictional production environment.
- Introduce realistic failures.
- Present alerts and complaints.
- Allow step-by-step investigation.
- Reveal additional evidence progressively.
- Evaluate investigation decisions.
- Produce an RCA and client communication.

### Architecture

Complaint → containment → independent evidence → intervention → business validation → post-incident review

### Inputs and local setup

Select a delayed order view, a possible duplicate fill or a frozen quote. Use the website’s incident exercise or run python3 run.py 20 play. State the harm, assumption and next decision aloud before selecting an answer. Keep the reference run closed for a blind attempt.

Keep these files beside run.py in the extracted folder. p20.py.

~~~sh
python3 run.py 20
python3 run.py 20 1
python3 run.py 20 2
python3 run.py 20 play
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Separate reports, observations, choices and debriefs

Each scenario stores an alert, four decision records, a root-cause explanation and a client update. A record contains only the evidence available at that step, two actions, the accepted action index and a justification. Write alternatives that test a specific misconception. An alert is a reported symptom until supporting evidence arrives.

p20.py · line 1

~~~python
"""Tabletop exercises. Run python3 run.py 20 play for a blind investigation."""

# Step 1. Separate reports, observations, choices and debriefs
CASES = [
 dict(alert="09:30 UTC · Five dealers cannot see newly accepted ALD orders.",
      stages=[
       ["What happens before diagnosis?", "Restart both gateways", "Hold repeats and identify affected orders",
        1, "A missing display does not rule out a working instruction. Keep cancels available."],
       ["The broker confirms C1 is live. The journal contains its acknowledgement. What next?",
        "Compare view and journal checkpoints", "Reissue C1 with a new ID",
        0, "A new ID can create a second instruction. Follow the confirmed event downstream."],
       ["Journal 512, view 498. The consumer stopped on schema v3 just after a release.",
        "Skip the failed event", "Test a compatible consumer and replay from 499",
        1, "Skipping a valid event leaves an invisible order. Require idempotent posting."],
       ["The queue is empty. What is the final check?", "Reconcile the affected IDs, positions and fresh updates",
        "Close when CPU returns to normal",0,"Empty queues can result from deletion. Confirm business outcomes."]],
      rca="An incompatible view consumer stopped at the first v3 record. Certification missed mixed versions. Add compatibility fixtures and a view-age alarm.",
      update="The broker confirmed the example order. We’re reconciling the delayed order display. Please hold repeat orders and use the approved desk channel for cancels. Next update 09:40 UTC."),
 dict(alert="10:02 UTC · A desk reports two fills for 40 after a reconnect.",
      stages=[
       ["What do you protect first?", "Freeze automatic correction and preserve both events", "Delete the second row",
        0,"Two rows could describe two genuine trades. Preserve the evidence."],
       ["Reports carry E7 and the second is marked as possible replay. What can establish impact?",
        "Treat every replay as a non-event","Compare broker history with committed ledger entries",
        1,"The original application effect could be missing."],
       ["One broker execution, two economic postings, acknowledgement lost after commit.",
        "Book a new sell to offset", "Arrange controlled reversal of only the extra posting",
        1,"A new trade would change market exposure. Correction needs an authorized ledger workflow."],
       ["Which regression test matters?", "Crash after commit and redeliver E7", "Test login only",
        0,"Verify one durable effect, visible replay and an unchanged position."]],
      rca="A replay after commit bypassed a volatile deduplication cache. Persist identity and effect atomically. Test the restart boundary.",
      update="The broker confirms one fill. We’re correcting an extra internal posting and reviewing the position. Please retain the original reference. Next update 10:12 UTC."),
 dict(alert="13:55 UTC · ALD quotes look frozen on the primary receiver before the auction.",
      stages=[
       ["First containment?", "Publish the previous midpoint as live", "Flag stale data and restrict dependent automated orders",
        1,"A plausible stale quote can trigger a bad decision. Retain an authorized cancellation channel."],
       ["Exchange time is advancing on receiver B. What narrows the failure?",
        "Compare sequence and packet counters on both paths", "Assume a market halt",
        0,"An independently current path weakens the halt explanation."],
       ["A jumped from 700 to 704. Host drop counter rose. B is licensed only for display.",
        "Route automation to B", "Recover A from a valid snapshot and ordered updates",
        1,"Entitlements still apply during an incident."],
       ["Snapshot 705 loaded. Updates 706 through 710 arrive. What before release?",
        "Validate age, sides, sequence, external comparison and approval", "Release as soon as a bid exists",
        0,"A nonempty book can be stale, incomplete or crossed."]],
      rca="Primary receive buffers overflowed during a burst. Restore from a snapshot and test sustained peak load. Monitor drops, continuity and age together.",
      update="We’ve restricted activity using the delayed feed while we validate the rebuilt quotes. Please use the approved contingency channel. Next update 14:00 UTC.")
]
~~~

#### 2. Record each decision and defer the debrief until all evidence is seen

Record every selection. Award one point for each response matching the safe path. The same next observation is shown after either choice for fair comparison. Wrong actions are discussed without executing them. After four decisions, compare the chosen action, preferred response and implication. Treat a dangerous resend as a separate coaching issue even at three out of four.

p20.py · line 51

~~~python
# Step 2. Record each decision and defer the debrief until all evidence is seen
def exercise(case, choose):
    incident = CASES[case]
    log = []
    for i, (evidence,a,b,best,why) in enumerate(incident["stages"]):
        pick = choose(i,evidence,a,b)
        if pick not in (0,1):
            raise ValueError("choose A or B")
        log.append(dict(evidence=evidence, choice=[a,b][pick], correct=pick==best,
                        better=[a,b][best], reasoning=why))
    return dict(alert=incident["alert"], decisions=log,
                score=sum(x["correct"] for x in log), out_of=len(log),
                rca=incident["rca"], client=incident["update"])
~~~

#### 3. Expose an interactive console and reproducible reference paths

The interactive console accepts A or B and prints the review after the final answer. The standard runner intentionally selects the reference path to produce reproducible solved examples. For a practice interview ask a partner to challenge your evidence, rollback boundary and authority for each action.

p20.py · line 66

~~~python
# Step 3. Expose an interactive console and reproducible reference paths
def play():
    case = int(input("Select incident 0, 1 or 2 > "))
    if case not in range(len(CASES)):
        raise ValueError("unknown case")
    print(CASES[case]["alert"])
    def ask(i, evidence, a, b):
        print(evidence, "A. "+a, "B. "+b, sep="\n")
        while True:
            choice = input("A/B > ").upper().strip()
            if choice in ("A","B"):
                return int(choice=="B")
    result = exercise(case,ask)
    for d in result["decisions"]:
        print("OK" if d["correct"] else "REVIEW", "·", d["better"])
        print("  "+d["reasoning"])
    print("Score", result["score"], "/ 4")
    print("Root cause and prevention", result["rca"], sep="\n")
    print("Client update", result["client"], sep="\n")


def run(case=0):
    return exercise(case,lambda i,*_: CASES[case]["stages"][i][3])
~~~

### Results to reproduce

#### 0  Missing orders

**Expected result**  A live broker order and a delayed consumer point to the view path.

Do not create a second order to repair a display.

#### 1  Repeated fill

**Expected result**  One external execution has two durable ledger effects.

Preserve the valid posting and correct the extra effect under authorized controls.

#### 2  Frozen quotes

**Expected result**  A missing sequence range and local drops invalidate receiver A.

An alternate licensed for display cannot automatically support execution.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/20.json.

~~~python
def test():
    for n in range(3):
        assert run(n)["score"] == 4
        assert exercise(n,lambda i,*_:1-CASES[n]["stages"][i][3])["score"] == 0

    # Boundary check · One wrong decision in a good response
    stages = CASES[0]["stages"]
    mixed = exercise(0,lambda i,*_: stages[i][3] ^ int(i==1))
    assert mixed["score"] == 3
    assert [r["correct"] for r in mixed["decisions"]] == [True,False,True,True]
~~~

### Boundary test · One wrong decision in a good response

Would three correct decisions justify ignoring one unsafe step?

Change the second action only. The score must fall to three and the debrief must identify that exact choice. Rehearse the preferred action and its reason. If it concerned duplicate order exposure, require a separate retest before claiming readiness. A total score masks which decision failed.

### Failure investigation

Before closing, record detection and impact times, affected population, containment decision, confirmed cause, contributing conditions, validation evidence and a named corrective action with a due date. A component restart alone is insufficient evidence of recovery.

### Change one input

**Draft a follow-up prevention test for the duplicate-fill scenario.**

Persist E7 and its position effect in one commit. Stop before the delivery acknowledgement, resume and redeliver E7. Require a visible replay, one posting and an unchanged position. The ledger owner should attach the result to the incident review.

### Interview practice

**What if the broker cannot confirm order status in time?**

Keep the order potentially live, escalate to the desk and broker, preserve cancellation access and issue a timed update naming the uncertainty.

**How would you make this a branching simulation?**

Represent observations as state nodes and each action as a transition with a time cost. Track safety separately from speed, and compare outcomes only for equivalent starting conditions.

### Further reading

- [Google SRE · Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE · Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE · Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)

### Incident debriefs

#### 09:30 UTC · Five dealers cannot see newly accepted ALD orders.

What happens before diagnosis?

- A. Restart both gateways
- B. Hold repeats and identify affected orders

**Preferred response B.** A missing display does not rule out a working instruction. Keep cancels available.

The broker confirms C1 is live. The journal contains its acknowledgement. What next?

- A. Compare view and journal checkpoints
- B. Reissue C1 with a new ID

**Preferred response A.** A new ID can create a second instruction. Follow the confirmed event downstream.

Journal 512, view 498. The consumer stopped on schema v3 just after a release.

- A. Skip the failed event
- B. Test a compatible consumer and replay from 499

**Preferred response B.** Skipping a valid event leaves an invisible order. Require idempotent posting.

The queue is empty. What is the final check?

- A. Reconcile the affected IDs, positions and fresh updates
- B. Close when CPU returns to normal

**Preferred response A.** Empty queues can result from deletion. Confirm business outcomes.

**Root cause and prevention**  An incompatible view consumer stopped at the first v3 record. Certification missed mixed versions. Add compatibility fixtures and a view-age alarm.

**Client update**  The broker confirmed the example order. We’re reconciling the delayed order display. Please hold repeat orders and use the approved desk channel for cancels. Next update 09:40 UTC.

#### 10:02 UTC · A desk reports two fills for 40 after a reconnect.

What do you protect first?

- A. Freeze automatic correction and preserve both events
- B. Delete the second row

**Preferred response A.** Two rows could describe two genuine trades. Preserve the evidence.

Reports carry E7 and the second is marked as possible replay. What can establish impact?

- A. Treat every replay as a non-event
- B. Compare broker history with committed ledger entries

**Preferred response B.** The original application effect could be missing.

One broker execution, two economic postings, acknowledgement lost after commit.

- A. Book a new sell to offset
- B. Arrange controlled reversal of only the extra posting

**Preferred response B.** A new trade would change market exposure. Correction needs an authorized ledger workflow.

Which regression test matters?

- A. Crash after commit and redeliver E7
- B. Test login only

**Preferred response A.** Verify one durable effect, visible replay and an unchanged position.

**Root cause and prevention**  A replay after commit bypassed a volatile deduplication cache. Persist identity and effect atomically. Test the restart boundary.

**Client update**  The broker confirms one fill. We’re correcting an extra internal posting and reviewing the position. Please retain the original reference. Next update 10:12 UTC.

#### 13:55 UTC · ALD quotes look frozen on the primary receiver before the auction.

First containment?

- A. Publish the previous midpoint as live
- B. Flag stale data and restrict dependent automated orders

**Preferred response B.** A plausible stale quote can trigger a bad decision. Retain an authorized cancellation channel.

Exchange time is advancing on receiver B. What narrows the failure?

- A. Compare sequence and packet counters on both paths
- B. Assume a market halt

**Preferred response A.** An independently current path weakens the halt explanation.

A jumped from 700 to 704. Host drop counter rose. B is licensed only for display.

- A. Route automation to B
- B. Recover A from a valid snapshot and ordered updates

**Preferred response B.** Entitlements still apply during an incident.

Snapshot 705 loaded. Updates 706 through 710 arrive. What before release?

- A. Validate age, sides, sequence, external comparison and approval
- B. Release as soon as a bid exists

**Preferred response A.** A nonempty book can be stale, incomplete or crossed.

**Root cause and prevention**  Primary receive buffers overflowed during a burst. Restore from a snapshot and test sustained peak load. Monitor drops, continuity and age together.

**Client update**  We’ve restricted activity using the delayed feed while we validate the rebuilt quotes. Please use the approved contingency channel. Next update 14:00 UTC.

---

<a id="project-21"></a>

## 21  Complete Client Onboarding Simulation

Lead a fictional institutional onboarding from requirements to a controlled pilot. Readiness depends on evidence for the exact promoted revision. A matched FIX message alone does not prove that the intended desk can trade safely.

### Requirements

- Requirements gathering
- Architecture planning
- Configuration
- FIX certification
- Test evidence
- UAT
- Production readiness
- Go-live
- Hypercare

### Architecture

Alder UI → user and account permissions → OMS → FIX adapter → broker A → ledger → desk acceptance and monitored handover

### Inputs and local setup

Alder’s dealer D1 may buy ALD for F1 through A only. Broker B is excluded. The client needs partial fills during a pending cancellation, replay protection and a signed readiness decision. Revision v7 is the proposed deployment.

Keep these files beside run.py in the extracted folder. p21.py, p01.py, p02.py, p04.py.

~~~sh
python3 run.py 21
python3 run.py 21 1
python3 run.py 21 2
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Bind signed scope to executable routing rules

Interview the desk about order types, allocation, deadlines, fallback and approval ownership. Give each accepted condition a stable ID. Bind eligible users, products, accounts and broker routes to a version. The fixture is scoped to one permitted combination. A multi-client system needs explicit grants per relationship so independent lists do not create unintended combinations.

p21.py · line 1

~~~python
"""Readiness gates for fictional Alder Capital. No external approvals are sent."""
from p01 import Book
from p04 import order, encode, parse


# Step 1. Bind signed scope to executable routing rules
REQUIREMENTS = {
    "R1":"Dealer D1 may buy ALD for account F1 via broker A only.",
    "R2":"A late fill may arrive before a cancellation completes.",
    "R3":"After a restart no duplicate fill may affect positions.",
    "R4":"Desk, implementation and operations must sign the tested revision."}
ARCH = ["Alder UI","entitlements","OMS","FIX adapter","broker A","ledger","desk view"]


def eligible(config, user, account, symbol, broker):
    return (user in config["users"] and account in config["accounts"]
            and symbol in config["products"] and broker in config["routes"])
~~~

#### 2. Transform acceptance criteria into reproducible certification checks

Run a positive permission check and change one dimension at a time for negative checks. Round-trip a limit order through the local FIX encoder and parser. Then let a resting buy trade 30 and 10 before cancellation. Confirm only 60 are cancelled and replay the second execution without double booking. A separate restart test checks the persisted identity. Real certification also requires counterparties, disconnects and agreed protocol-specific test evidence.

p21.py · line 20

~~~python
# Step 2. Transform acceptance criteria into reproducible certification checks
def certify(config):
    from p02 import OMS
    checks = []
    def check(req, name, actual, expected):
        checks.append(dict(requirement=req, test=name, actual=actual,
                           expected=expected, passed=actual==expected))
    for test, args, allowed in [
        ("primary",("D1","F1","ALD","A"),True),
        ("wrong account",("D1","F2","ALD","A"),False),
        ("wrong user",("D2","F1","ALD","A"),False),
        ("wrong instrument",("D1","F1","BIR","A"),False),
        ("route exclusion",("D1","F1","ALD","B"),False)]:
        check("R1",test,eligible(config,*args),allowed)
    wire = encode(order("T1",100,"10.00"))
    check("R1","FIX tag round trip",parse(wire)["tags"]["ClOrdID"],"T1")
    venue = Book()
    venue.submit("T1","B",100,1000)
    venue.submit("S1","S",30,1000)
    venue.submit("S2","S",10,1000)
    check("R2","residual to cancel",venue.cancel("T1")["left"],60)
    m = OMS()
    try:
        oid = m.create("T1","ALD",100,1000)
        m.route(oid,"A")
        for eid,bid,ask,qty,px in venue.fills+[venue.fills[-1]]:
            m.fill(oid,"A",eid,qty,px)
        result = m.reconcile(oid,40)
        check("R3","late fill and repeat",result["ledger"] if result["match"] else None,40)
        from p02 import run as restarted
        check("R3","restart and replay",restarted()["position"],100)
    finally:
        m.db.close()
    return checks
~~~

#### 3. Require named UAT evidence and version-matched sign-off

Make each gate produce expected and observed outcomes. Ask the dealer to verify the order history, implementation to identify the exact mapping revision and operations to verify cancel access, fallback and support coverage. A prior-version approval cannot release v7. Store dated acceptance, evidence and named authority in a real change record. Here an approval map represents these inputs. Compare effective permissions against the full signed allowlist after individual negative checks. A newly added account could otherwise pass every sample test. For this one-client exercise, every approved dimension has exactly one permitted value.

p21.py · line 56

~~~python
# Step 3. Require named UAT evidence and version-matched sign-off
def gate(config, approvals, before_open, day_one):
    checks = certify(config)
    missing = [role for role in ("desk","implementation","operations")
               if approvals.get(role) != config["revision"]]
    failures = [r["test"] for r in checks if not r["passed"]]
    expected = dict(users={"D1"}, accounts={"F1"}, products={"ALD"}, routes={"A"})
    if not failures and any(set(config[k]) != allowed for k,allowed in expected.items()):
        failures.append("R1 unexpected entitlement")
    failures += ["R4 "+role for role in missing]
    failures += [key for key in ("cancel_test","backout","staffed") if before_open.get(key) is not True]
    actions = ["Freeze revision", "Run certification", "Validate desk UAT and signatures"]
    if failures:
        decision = "HOLD"
        actions.append("Retain former route and assign failed gates")
    else:
        actions += ["Fence former writer", "Open A for pilot", "Reconcile first order"]
        if day_one["breaks"] or day_one["ack_ms"]>100:
            decision = "RESTRICT"
            actions += ["Hold new entries", "Preserve cancel path", "Escalate and reconcile"]
        else:
            decision = "PILOT ACCEPTED"
            actions.append("Monitor through allocation and hand over after sign-off")
    return dict(evidence=checks, approvals=approvals, blockers=failures,
                decision=decision, steps=actions,
                hypercare=None if failures else day_one)
~~~

#### 4. Replay a clean pilot, a bad promotion and a post-launch regression

For the accepted pilot, freeze the candidate, establish one writer and introduce bounded flow. Track acknowledgement time and reconciled executions. A post-launch break restricts new entries while preserving cancellation access. Reconcile outstanding exposure before any backout. Hypercare should extend through allocation and settlement checks before the receiving team accepts ownership.

p21.py · line 84

~~~python
# Step 4. Replay a clean pilot, a bad promotion and a post-launch regression
def run(case=0):
    config = dict(revision="v7", users=["D1"],accounts=["F1"],products=["ALD"],
                  routes=["A","B"] if case==1 else ["A"])
    approvals = dict(desk="v6" if case==1 else "v7",implementation="v7",operations="v7")
    before_open = dict(cancel_test=True,backout=True,staffed=True)
    return gate(config,approvals,before_open,dict(breaks=1 if case==2 else 0,ack_ms=40))
~~~

### Results to reproduce

#### 0  Accepted v7

**Expected result**  All checks and three signatures pass. The pilot is accepted.

The sample has zero breaks and 40 ms acknowledgements.

#### 1  Configuration drift

**Expected result**  Broker B is enabled and the desk approved v6. Launch is held.

Both the exclusion test and current approval must be repaired.

#### 2  Break after cutover

**Expected result**  The pilot becomes restricted when one reconciliation break appears.

A successful gate cannot guarantee post-launch correctness.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/21.json.

~~~python
def test():
    assert [run(i)["decision"] for i in range(3)] == ["PILOT ACCEPTED","HOLD","RESTRICT"]
    assert run(1)["blockers"] == ["route exclusion","R4 desk"]

    # Boundary check · Untested access beyond the signed scope
    cfg = dict(revision="v7", users=["D1","D9"], accounts=["F1"], products=["ALD"], routes=["A"])
    decision = gate(cfg,dict.fromkeys(["desk","implementation","operations"],"v7"),
                    dict(cancel_test=True,backout=True,staffed=True),dict(breaks=0,ack_ms=5))
    assert decision["decision"] == "HOLD" and "R1 unexpected entitlement" in decision["blockers"]
~~~

### Boundary test · Untested access beyond the signed scope

Every named negative test passes. What if another dealer also has access?

Add D9, leaving D2 excluded. Examples can all pass although production entitlements exceed the signed scope. Compare the entire effective permission set with the agreed singleton in this lab and hold the launch. With multiple clients, compare approved tuples rather than combining independent lists.

### Failure investigation

Do not let a client request the night before go-live silently change the candidate. Estimate impact on routing, FIX tags, booking, limits and recovery. Offer the independently certified subset only when the excluded route is technically disabled.

### Change one input

**If B is removed but the desk signature still names v6, can the project launch?**

No. The scope check passes, but R4 still lacks acceptance of the exact revision. Obtain a new desk review and re-evaluate readiness.

### Interview practice

**How do you demonstrate traceability?**

Follow R2 from client workflow to the late-fill fixture, its expected residual, observed ledger result, UAT acceptance and post-launch reconciliation.

**What belongs in the operational handover?**

Current revision, allowed routes, support calendar, first-line diagnostics, outstanding exceptions, escalation contacts, cancellation fallback and proof that the incoming team can use them.

### Further reading

- [Google SRE · Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [FIX Trading Community · Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [Atlassian · Change types and approvals](https://www.atlassian.com/itsm/change-management/types)

---

<a id="project-22"></a>

## 22  Integrated Trading Platform Capstone

Operate an integrated trading day for a single portfolio instruction. Submit a protected order, split it, route it to a simulated venue, persist its executions and decide whether the resulting allocation can be released. Use python3 run.py 22 desk for an editable order size.

### Requirements

- Connect portfolio intent, OMS, EMS, FIX gateway, simulated venue, executions, post-trade processing and reconciliation.
- Monitoring
- Logging
- Alerting
- Database
- REST API
- Message queues
- Authentication
- Recovery mechanisms
- Incident investigation

### Architecture

Portfolio manager → desk form → authenticated order API → OMS and risk → market data and EMS → schedule and router → FIX gateway → exchange → trade capture → allocation → reconciliation and reporting

### Inputs and local setup

Portfolio P1 buys 100 ALD for F1 up to 1,001 cents. The venue offers 60 at 1,000 and 140 at 1,001. Only A is approved. The desk accepts 2–200 shares. Use a fresh temporary environment for each run and inspect the timeline beside the wire records.

Keep these files beside run.py in the extracted folder. p22.py, p01.py, p02.py, p03.py, p04.py, p05.py, p07.py, p08.py, p16.py, p17.py, p19.py, p21.py, reconcile.sql.

~~~sh
python3 run.py 22
python3 run.py 22 1
python3 run.py 22 2
python3 run.py 22 desk
~~~

### Implementation

Read the numbered sections in order. The excerpts preserve file indentation. Use the complete files in the project download to run or edit the code.

#### 1. Assemble a closed environment with a single approved identity

Construct one in-memory venue and sequenced quote view, an order database and a separate FIX journal. The application creates an ephemeral bearer value at startup, maps that training identity to D1 and never prints the value. The dispatch queue holds internal order IDs. A separate queue buffers execution reports. Their recovery boundaries differ.

p22.py · line 1

~~~python
"""One portfolio intent per simulation. No socket, real credential or real venue."""
import json
import secrets
from io import BytesIO
from tempfile import TemporaryDirectory
from pathlib import Path
from collections import deque
from http import HTTPStatus
from p01 import Book
from p02 import OMS
from p03 import Quote, plan
from p04 import order, header, parse, encode
from p05 import Session
from p07 import Feed
from p08 import schedule
from p16 import compare
from p17 import report
from p19 import Monitor
from p21 import eligible


# Step 1. Assemble a closed environment with a single approved identity
class Platform:
    def __init__(self, directory):
        self.path = Path(directory)
        self.secret = secrets.token_urlsafe(24)
        self.oms = OMS(self.path/"orders.db")
        self.fix = Session(self.path/"fix.db")
        self.fix.send("A")
        self.fix.receive(1,"A")
        self.venue = Book()
        self.venue.submit("S1","S",60,1000)
        self.venue.submit("S2","S",140,1001)
        self.feed = Feed()
        self.feed.snapshot(30,0,{999:120},{1000:60,1001:140})
        self.policy = dict(users=["D1"],accounts=["F1"],products=["ALD"],routes=["A"])
        self.log, self.wire, self.external = [], [], []
        self.reports, self.jobs = deque(), deque()
        self.monitor = Monitor()

    def event(self, name, component="OMS", severity="INFO"):
        stamp = f"2026-03-02T09:30:00.{len(self.log)*10:03d}Z"
        self.log.append(f"{stamp} {severity} {component} P1 {name}")

    def close(self):
        self.fix.disconnect()
        self.oms.db.close()
~~~

#### 2. Implement the WSGI order resource with bearer authentication

The in-process WSGI resource accepts POST /orders and GET /orders/1 without opening a socket. Prove a missing credential returns 401 and an excluded account returns 403. Validate the supported product, route, size, cap and stable intent reference. The same POST twice returns the original identity. A 202 acknowledges intake only. The desk must consult order state for completion.

p22.py · line 49

~~~python
    # Step 2. Implement the WSGI order resource with bearer authentication
    def api(self, env, start_response):
        def reply(code, data):
            start_response(f"{code} {HTTPStatus(code).phrase}",[("Content-Type","application/json")])
            return [json.dumps(data).encode()]
        supplied = env.get("HTTP_AUTHORIZATION","").encode()
        if not secrets.compare_digest(supplied,("Bearer "+self.secret).encode()):
            return reply(401,{"error":"authentication required"})
        url, method = env["PATH_INFO"],env["REQUEST_METHOD"]
        if method=="GET" and url=="/orders/1":
            row = self.oms.db.execute("SELECT state,filled FROM orders WHERE id=1").fetchone()
            if row:
                return reply(200,dict(state=row[0],filled=row[1]))
            return reply(404,{"error":"unknown order"})
        if (method,url) != ("POST","/orders"):
            return reply(404,{"error":"unknown resource"})
        try:
            size = int(env.get("CONTENT_LENGTH","0"))
            if not 0 < size <= 2048:
                raise ValueError("request size")
            body = json.loads(env["wsgi.input"].read(size))
            if not isinstance(body,dict) or body.get("ref") != "P1":
                raise ValueError("this drill accepts one intent P1")
            if not eligible(self.policy,"D1",body["account"],body["symbol"],"A"):
                return reply(403,{"error":"scope"})
            qty, cap = body["qty"],body["cap"]
            if type(qty) is not int or not 2 <= qty <= 200 or cap != 1001:
                raise ValueError("pilot size or price")
            oid = self.oms.create("P1","ALD",qty,cap)
        except (ValueError,KeyError,TypeError):
            return reply(400,{"error":"invalid or conflicting order"})
        if oid not in self.jobs and self.state(oid)=="NEW":
            self.jobs.append(oid)
            self.event("NEW")
        return reply(202,{"order":oid})

    def state(self, oid):
        return self.oms.db.execute("SELECT state FROM orders WHERE id=?",(oid,)).fetchone()[0]
~~~

#### 3. Repopulate unsent work and slice against a sequenced book

Recover NEW work from SQLite if its queue notification is lost. Split 100 into two 50-share time slices. For each slice, inspect eligible fresh liquidity. The first child fills 50 at 1,000. The second slice needs a child for the remaining 10 there and another for 40 at 1,001. Although B is cheaper, the route filter rejects it. Feed quantities advance after each matched child.

p22.py · line 88

~~~python
    # Step 3. Repopulate unsent work and slice against a sequenced book
    def dispatch(self):
        if not self.jobs:
            self.jobs.extend(x[0] for x in self.oms.db.execute(
                "SELECT id FROM orders WHERE state='NEW' ORDER BY id"))
        if not self.jobs:
            return
        oid = self.jobs.popleft()
        size,cap = self.oms.db.execute("SELECT qty,cap FROM orders WHERE id=?",(oid,)).fetchone()
        if not isinstance(self.feed.top(1),dict):
            raise ValueError("market data unavailable")
        self.oms.route(oid,"A")
        for i, part in enumerate(schedule(size,[1,1])):
            while part:
                quote = self.feed.top(2+i)
                if not isinstance(quote,dict):
                    raise ValueError("hold remaining child")
                px,available = quote["ask"]
                routes = [Quote("A",px,available,.2,1,5),Quote("B",px-1,300,0,1,1,False)]
                children,held = plan(f"P1C{i}N{part}",part,cap,routes)
                if not children:
                    raise ValueError("limit or liquidity")
                child = children[0]
                self.transmit(oid,child)
                self.feed.change(self.feed.seq+1,2+i,"S",px,available-child["qty"])
                part = held
~~~

#### 4. Serialize, sequence and parse both sides of a simulated trade

Encode each instruction at the next outbound session number. Decode and compare identifiers and price before crossing the venue book. For each fill, generate an execution report with LastQty, LastPx, CumQty and LeavesQty. Keep a separate venue copy before queuing the local posting. Child quantities reset per child, while the OMS accumulates at the parent. The vertical bars are a display of SOH delimiters.

p22.py · line 115

~~~python
    # Step 4. Serialize, sequence and parse both sides of a simulated trade
    def transmit(self, oid, child):
        ref, qty, limit = child["ref"],child["qty"],child["limit"]
        n,_,_ = self.fix.send("D",ref)
        frame = encode(order(ref,qty,f"{limit/100:.2f}",n))
        self.wire.append(frame.replace(b"\x01",b"|").decode())
        fields = parse(frame)["tags"]
        if int(fields["Price"].replace(".","")) != limit:
            raise ValueError("wire price mismatch")
        self.event("SEND","GW")
        trades = self.venue.submit(fields["ClOrdID"],"B",int(fields["OrderQty"]),limit)
        total = 0
        for eid,resting,taker,amount,px in trades:
            total += amount
            seq = self.fix.next("in")
            msg = header("8",seq,"SIM","DESK")+[
                (37,"B"+ref),(11,ref),(17,eid),(150,"F"),(39,2 if total==qty else 1),
                (54,1),(14,total),(151,qty-total),(32,amount),(31,f"{px/100:.2f}")]
            raw = encode(msg)
            self.wire.append(raw.replace(b"\x01",b"|").decode())
            inbound = parse(raw)["tags"]
            if self.fix.receive(int(inbound["MsgSeqNum"]),"8",eid)!="ACCEPT":
                raise ValueError("session review required")
            self.external.append(("D1","A",eid,"F1","ALD","B",amount,px))
            self.reports.append((oid,"A",inbound["ExecID"],int(inbound["LastQty"]),
                                 int(inbound["LastPx"].replace(".",""))))
            self.event("ACK","GW")
~~~

#### 5. Inject a crash between economic commit and queue acknowledgement

The consumer commits one economic effect before acknowledging the queue item. In the restart variant, close and reopen only the OMS database connection while the queue stays alive. The same E1 is delivered again and returns REPLAY. Confirm the final position is still 100. Real whole-process recovery would require a durable inbox and dispatch outbox, stable broker identifiers and a single fenced session owner.

p22.py · line 143

~~~python
    # Step 5. Inject a crash between economic commit and queue acknowledgement
    def consume(self, crash=False):
        while self.reports:
            message = self.reports[0]
            outcome = self.oms.fill(*message)
            self.event(outcome,"DB")
            if crash:
                crash = False
                self.event("RESTART","DB","ERROR")
                self.oms.db.close()
                self.oms = OMS(self.path/"orders.db")
                continue  # queue survives the simulated consumer restart
            self.reports.popleft()
~~~

#### 6. Attribute the execution, reconcile, page and build a timeline

Allocate accepted fills to the only account, F1. Compare every desk execution with the independent venue copy through the SQL engine and separately compare signed size. If the last broker row is withheld, the parent can be FILLED while release remains HOLD. Feed the exception’s unresolved-age signal to two monitoring windows. Inspect the single page and reconstruct the event order using the log report. Require the order to be fully executed, with the cumulative field and independently rebuilt position matching the broker. Even with zero execution exceptions, inconsistent parent state holds the allocation.

p22.py · line 157

~~~python
    # Step 6. Attribute the execution, reconcile, page and build a timeline
    def finish(self, omit=False):
        desk = [("D1",venue,eid,"F1","ALD","B",qty,px) for venue,eid,qty,px in
                self.oms.db.execute("SELECT venue,eid,qty,px FROM fills ORDER BY eid")]
        broker = self.external[:-1] if omit else self.external
        report_data = compare([("desk",*r) for r in desk]+[("broker",*r) for r in broker])
        position = self.oms.db.execute("SELECT qty FROM positions WHERE symbol='ALD'").fetchone()
        pos = position[0] if position else None
        # This single-parent desk expects a fully executed order before release.
        control = self.oms.reconcile(1, sum(x[-2] for x in broker))
        held = bool(report_data["exceptions"]) or not control["match"] or control["state"] != "FILLED"
        for t in (1,2):
            self.monitor.observe("A",t,dict(session=True,samples=len(desk),p95=10,
                                          oldest_ms=800 if held else 0,rejects=0))
        self.event("RECONBREAK" if held else "MATCH","OPS","ERROR" if held else "INFO")
        report(self.log,self.path/"audit")
        return dict(position=pos, allocation={"F1":pos}, gateway=self.wire,
                    timeline=self.log, breaks=report_data["exceptions"],
                    alerts=self.monitor.events, release="HOLD" if held else "RECONCILED",
                    next_action=("Check drop-copy completeness against venue executions" if report_data["exceptions"]
                                 else "Rebuild parent and position from confirmed executions" if held
                                 else "Confirm allocation and archive reconciliation"))
~~~

#### 7. Exercise the API in memory with a desk form and a controlled replay

The request helper builds HTTP-style input and records response codes locally. Use the desk prompt to change size, then select baseline, restart or missing drop-copy. Reconcile 60 × 1,000 + 40 × 1,001 = 100,040 cents for the default trade. Weighted execution price is 1,000.4 cents before fees. Check the final status, position, allocation, exceptions and alert history independently.

p22.py · line 181

~~~python
# Step 7. Exercise the API in memory with a desk form and a controlled replay
def request(app, method, path, body=None, authorized=True):
    raw = json.dumps(body).encode()
    env = {"REQUEST_METHOD":method,"PATH_INFO":path,"wsgi.input":BytesIO(raw),
           "CONTENT_LENGTH":str(len(raw)),
           "HTTP_AUTHORIZATION":"Bearer "+app.secret if authorized else ""}
    status = []
    content = app.api(env,lambda line,headers: status.append(int(line.split()[0])))
    return status[0],json.loads(b"".join(content))


def run(case=0, qty=100):
    with TemporaryDirectory() as tmp:
        app = Platform(tmp)
        try:
            intent = dict(ref="P1",account="F1",symbol="ALD",qty=qty,cap=1001)
            status, accepted = request(app,"POST","/orders",intent)
            if status!=202:
                return accepted
            request(app,"POST","/orders",intent)
            app.dispatch()
            app.consume(crash=case==1)
            return dict(intent=intent, accepted=accepted,
                        status=request(app,"GET","/orders/1")[1], **app.finish(case==2))
        finally:
            app.close()


def desk():
    qty = int(input("Buy ALD for F1, shares from 2 to 200 > "))
    case = int(input("0 normal, 1 restart, 2 incomplete drop-copy > "))
    if case not in range(3):
        raise ValueError("choose 0, 1 or 2")
    print(json.dumps(run(case,qty),indent=2))
~~~

### Results to reproduce

#### 0  Clean path

**Expected result**  Three executions produce a 100-share position and RECONCILED release.

A duplicate submission creates neither another parent nor another fill.

#### 1  Crash after commit

**Expected result**  The log contains RESTART followed by REPLAY. Position stays 100.

The database uniqueness boundary survives the consumer restart.

#### 2  Drop-copy omission

**Expected result**  E3 is missing from the broker extract. The platform holds release and emits one page.

A missing confirmation is investigated without fabricating a reversal.

### Verify the implementation

~~~sh
python3 run.py test
python3 verify.py
~~~

These are the assertions for this project. The download also includes the three complete recorded outputs in expected/22.json.

~~~python
def test():
    assert run()["position"] == run(1)["position"] == 100
    assert any("REPLAY" in row for row in run(1)["timeline"])
    assert run(2)["release"] == "HOLD" and len(run(2)["alerts"])==1
    assert run(0,200)["status"]["filled"] == 200
    with TemporaryDirectory() as tmp:
        app = Platform(tmp)
        try:
            order_data = dict(ref="P1",account="F1",symbol="ALD",qty=100,cap=1001)
            assert request(app,"POST","/orders",order_data,False)[0] == 401
            assert request(app,"POST","/orders",{**order_data,"account":"F2"})[0] == 403
            assert request(app,"POST","/orders",order_data)[0] == 202
            app.jobs.clear()
            app.dispatch()
            assert len(app.external) == 3
        finally:
            app.close()

    # Boundary check · Independent release state
    with TemporaryDirectory() as tmp:
        app = Platform(tmp)
        try:
            ticket = dict(ref="P1",account="F1",symbol="ALD",qty=5,cap=1001)
            assert request(app,"POST","/orders",ticket)[0] == 202
            app.dispatch()
            app.consume()
            app.oms.db.execute("UPDATE orders SET state='ROUTED'")
            result = app.finish()
            assert result["breaks"] == [] and result["release"] == "HOLD"
            assert "parent" in result["next_action"]
        finally:
            app.close()
~~~

### Boundary test · Independent release state

What if broker fills and positions agree but the parent still says ROUTED?

Book a complete five-share order. Change only the parent state, leaving both execution populations intact. Per-execution comparison is clean. The final release also checks parent state, cumulative fills and the position projection. Hold for a state investigation and reconstruct from committed history before any release.

### Failure investigation

A crash after external transmission but before a local confirmation is outside the automatic recovery demonstrated here. Never requeue all ROUTED orders as NEW. Freeze uncertain work, retrieve the broker history, compare business IDs and reopen only after independent reconciliation. The exercise models an API boundary, no live network, concurrent dealer access or production credential lifecycle.

### Change one input

**Enter 160 shares and choose the missing drop-copy scenario. What should the desk see?**

The first slice consumes 60 at 1,000 and 20 at 1,001. The next consumes 80 at 1,001. OMS position is 160. With E3 absent from the extract, broker evidence covers only 80. Keep release held while the broker copy is recovered.

### Interview practice

**Why can API acceptance, FILLED status and release status disagree?**

They attest to different stages. Intake validates intent, executions establish trading state, and release requires downstream agreement with independent records.

**Which failure would you test next?**

Stop between recording an outbound instruction and receiving broker confirmation. Require one live intent, a status inquiry rather than an automatic retry, and clear ownership of open exposure.

**How would you scale beyond one symbol?**

Serialize each matching book, partition ordered event ownership, make account risk reservation atomic across symbols and preserve a stable identity for replay and reconciliation.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [FIX Trading Community · Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [AWS · Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Google SRE · Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
