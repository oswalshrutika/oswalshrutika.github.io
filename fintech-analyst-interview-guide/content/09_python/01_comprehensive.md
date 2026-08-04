# Python — Comprehensive Q&A

**Audience:** Technical Analyst / Production Support / Trading Systems Support supporting OMS + FIX connectivity + US market flows.

---

### Q1. What is the mutable default argument gotcha, and why does it matter in production scripts?
**Interviewer signal:** Do you understand Python's function-definition-time binding and shared state bugs?

**Answer:**
If you use a mutable default argument (list, dict), it's created once when the function is defined, not per call:
```python
def add_fill(fill, fills=[]):  # BAD
    fills.append(fill)
    return fills

print(add_fill({'id': 1}))  # [{'id': 1}]
print(add_fill({'id': 2}))  # [{'id': 1}, {'id': 2}] — OOPS
```
All calls share the same list. In a reconciliation script that accumulates breaks, this causes old breaks to leak into new runs.

**Fix:**
```python
def add_fill(fill, fills=None):
    if fills is None:
        fills = []
    fills.append(fill)
    return fills
```

**Watch-outs:** This also applies to `{}` and `set()` defaults. Always use `None` and construct inside the function.

---

### Q2. What's the difference between `is` and `==`?
**Interviewer signal:** Do you understand identity vs. equality?

**Answer:**
- `==` tests value equality (calls `__eq__`).
- `is` tests identity (same object in memory).

```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)  # True — same contents
print(a is b)  # False — different objects

c = a
print(a is c)  # True — same object
```

In trading scripts, use `is` only for singletons (`None`, `True`, `False`):
```python
if order_status is None:
    logging.warning('Order status missing')
```

**Watch-outs:** Never use `is` for string/number comparison in production — identity is implementation-dependent (small ints/strings are cached, but not reliably).

---

### Q3. What is the GIL, and when should you use threading vs. multiprocessing?
**Interviewer signal:** Can you choose the right concurrency model for I/O vs. CPU workloads?

**Answer:**
The **Global Interpreter Lock (GIL)** prevents multiple threads from executing Python bytecode simultaneously. This means:
- **Threading:** Good for I/O-bound tasks (network calls, file reads, waiting on broker APIs). While one thread waits, others can run.
- **Multiprocessing:** Good for CPU-bound tasks (parsing 10GB FIX logs, VWAP calculations across millions of fills). Each process has its own GIL.

**Example (I/O-bound — threading):**
```python
import threading
import requests

def fetch_fills(session_id):
    r = requests.get(f'http://broker/fills/{session_id}')
    process(r.json())

threads = [threading.Thread(target=fetch_fills, args=(sid,)) for sid in session_ids]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

**Example (CPU-bound — multiprocessing):**
```python
from multiprocessing import Pool

def parse_log_chunk(chunk_path):
    # CPU-heavy parsing
    return analyze_fix_log(chunk_path)

with Pool(4) as p:
    results = p.map(parse_log_chunk, chunk_paths)
```

**Watch-outs:** Multiprocessing has higher overhead (serialization, IPC). For small tasks, threading or sequential may be faster.

---

### Q4. Explain `*args` and `**kwargs`.
**Interviewer signal:** Do you understand variadic functions and unpacking?

**Answer:**
- `*args` captures positional arguments as a tuple.
- `**kwargs` captures keyword arguments as a dict.

```python
def log_trade(order_id, *tags, **metadata):
    print(f'Order {order_id}')
    print('Tags:', tags)
    print('Metadata:', metadata)

log_trade('ABC123', 'Urgent', 'NeedACK', trader='JohnD', desk='Equity')
# Output:
# Order ABC123
# Tags: ('Urgent', 'NeedACK')
# Metadata: {'trader': 'JohnD', 'desk': 'Equity'}
```

**Unpacking:**
```python
fills = [100, 200, 300]
print(*fills)  # 100 200 300

config = {'host': 'oms.local', 'port': 8080}
connect(**config)  # equivalent to connect(host='oms.local', port=8080)
```

**Watch-outs:** In trading scripts, use `**kwargs` to pass config dicts to functions cleanly (e.g., `send_fix_order(order_id, **fix_fields)`).

---

### Q5. What's a decorator, and when would you use one in a support script?
**Interviewer signal:** Can you abstract cross-cutting concerns (retry, timing, logging)?

**Answer:**
A decorator wraps a function to add behavior without modifying its code.

**Retry decorator (for flaky broker APIs):**
```python
import time
from functools import wraps

def retry(max_attempts=3, delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    logging.warning('Attempt %d failed: %s. Retrying...', attempt, e)
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2)
def fetch_broker_fills(session_id):
    r = requests.get(f'http://broker/api/fills/{session_id}')
    r.raise_for_status()
    return r.json()
```

**Timing decorator:**
```python
def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        elapsed = time.time() - start
        logging.info('%s took %.2fs', func.__name__, elapsed)
        return result
    return wrapper

@timed
def reconcile_fills():
    # heavy processing
    pass
```

**Watch-outs:** Use `functools.wraps` to preserve the original function's metadata (`__name__`, `__doc__`).

---

### Q6. What's a context manager, and why use it instead of open/close?
**Interviewer signal:** Do you write robust file-handling code that won't leak resources?

**Answer:**
A context manager ensures cleanup (file close, lock release) even if an exception occurs. Use `with` for files, locks, DB connections.

```python
# BAD — file may not close if exception
f = open('fills.csv')
data = f.read()
process(data)
f.close()

# GOOD — auto-closes even if process() raises
with open('fills.csv') as f:
    data = f.read()
    process(data)
```

**Custom context manager (for FIX session):**
```python
class FIXSession:
    def __init__(self, host, port):
        self.host = host
        self.port = port
        self.sock = None
    
    def __enter__(self):
        self.sock = socket.create_connection((self.host, self.port))
        self.send_logon()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.send_logout()
        self.sock.close()
        return False  # don't suppress exceptions

with FIXSession('oms.local', 5001) as session:
    session.send_order(order)
# auto-logout and close
```

**Watch-outs:** `contextlib.contextmanager` decorator can simplify this for one-off cases.

---

### Q7. List vs. generator — when does it matter?
**Interviewer signal:** Do you understand memory trade-offs for large datasets (logs, fills)?

**Answer:**
- **List:** Loads all items into memory at once.
- **Generator:** Yields items one at a time (lazy evaluation).

For a 10GB FIX log with 50M messages, a list would consume 10+ GB RAM. A generator streams line-by-line.

```python
# BAD — loads entire log into RAM
def load_fix_log(path):
    with open(path) as f:
        return [parse_fix_line(line) for line in f]

messages = load_fix_log('huge.log')  # OOM

# GOOD — streams line-by-line
def stream_fix_log(path):
    with open(path) as f:
        for line in f:
            if '35=' in line:
                yield parse_fix_line(line)

for msg in stream_fix_log('huge.log'):
    process(msg)  # constant memory
```

**Watch-outs:** You can't index or `len()` a generator. If you need multiple passes, use `itertools.tee` or convert to a list (if it fits in memory).

---

### Q8. What's a list comprehension, and when is it better than a for loop?
**Interviewer signal:** Do you write idiomatic, readable Python?

**Answer:**
A list comprehension builds a list in one line. It's faster and more Pythonic than appending in a loop.

```python
# Extract all filled orders (OrdStatus='2')
filled = [o for o in orders if o['OrdStatus'] == '2']

# Compute notional per fill
notionals = [float(f['LastPx']) * int(f['LastQty']) for f in fills]

# With transformation
clordids = [o['ClOrdID'].upper() for o in orders]
```

**Equivalent loop (more verbose):**
```python
filled = []
for o in orders:
    if o['OrdStatus'] == '2':
        filled.append(o)
```

**Watch-outs:** Don't overuse — if the logic is complex, a for loop is clearer. Also, use generator expressions `(...)` if you don't need a list:
```python
total = sum(int(f['LastQty']) for f in fills)  # no intermediate list
```

---

### Q9. How do you parse a SOH-delimited FIX message into a dict?
**Interviewer signal:** Can you handle FIX protocol basics in Python?

**Answer:**
FIX messages use `\x01` (SOH, ASCII 1) as the field delimiter. Each field is `tag=value`.

```python
def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

line = '8=FIX.4.2\x019=100\x0135=D\x0111=ABC123\x0155=AAPL\x0154=1\x0138=100\x0144=150.50\x0110=123\x01'
msg = parse_fix_line(line)
print(msg['35'], msg['11'], msg['55'])  # D ABC123 AAPL
```

**Watch-outs:** Some fields may contain `=` in the value (e.g., `58=Error: Price=invalid`). Use `split('=', 1)` to split only on the first `=`.

---

### Q10. How do you read a CSV file with headers and process each row?
**Interviewer signal:** Do you use `csv.DictReader` for clean column access?

**Answer:**
```python
import csv

with open('oms_fills.csv') as f:
    for row in csv.DictReader(f):
        print(row['ClOrdID'], row['Symbol'], row['LastQty'], row['LastPx'])
```

**Why DictReader:** Column names are keys — no need to remember indices. Handles quoting, escaping automatically.

**Watch-outs:** If the CSV has no header, use `csv.reader` and access by index:
```python
for row in csv.reader(f):
    clordid = row[0]
    symbol = row[1]
```

---

### Q11. How do you count occurrences of items (e.g., ExecType frequencies)?
**Interviewer signal:** Do you know `collections.Counter`?

**Answer:**
```python
from collections import Counter

exec_types = [msg['150'] for msg in messages if '150' in msg]
counts = Counter(exec_types)
print(counts)  # Counter({'0': 1200, '1': 340, 'F': 15})
print(counts.most_common(3))  # [('0', 1200), ('1', 340), ('F', 15)]
```

**Alternative (manual):**
```python
counts = {}
for msg in messages:
    et = msg.get('150')
    if et:
        counts[et] = counts.get(et, 0) + 1
```

**Watch-outs:** `Counter` is a subclass of dict with convenient methods (`most_common`, arithmetic operations).

---

### Q12. How do you group items by a key (e.g., fills per symbol)?
**Interviewer signal:** Do you use `collections.defaultdict`?

**Answer:**
```python
from collections import defaultdict

fills_by_symbol = defaultdict(list)
for fill in fills:
    fills_by_symbol[fill['Symbol']].append(fill)

# Now compute VWAP per symbol
for symbol, symbol_fills in fills_by_symbol.items():
    vwap = compute_vwap(symbol_fills)
    print(f'{symbol}: {vwap:.2f}')
```

**Alternative (manual):**
```python
fills_by_symbol = {}
for fill in fills:
    symbol = fill['Symbol']
    if symbol not in fills_by_symbol:
        fills_by_symbol[symbol] = []
    fills_by_symbol[symbol].append(fill)
```

**Watch-outs:** `defaultdict(list)` auto-creates an empty list for new keys — cleaner than manual `if key not in dict`.

---

### Q13. How do you compute VWAP from a list of fills?
**Interviewer signal:** Do you understand weighted averages and float precision?

**Answer:**
VWAP = (Σ price × quantity) / Σ quantity

```python
def compute_vwap(fills):
    total_value = sum(float(f['LastPx']) * int(f['LastQty']) for f in fills)
    total_qty = sum(int(f['LastQty']) for f in fills)
    if total_qty == 0:
        return 0.0
    return total_value / total_qty

fills = [
    {'LastPx': '150.50', 'LastQty': '100'},
    {'LastPx': '150.60', 'LastQty': '200'},
]
print(f'VWAP: {compute_vwap(fills):.2f}')  # 150.57
```

**Watch-outs:** Always check for division by zero. For production, use `decimal.Decimal` if precision matters (equity prices have 4+ decimal places).

---

### Q14. How do you parse a FIX SendingTime (tag 52) into a Python datetime?
**Interviewer signal:** Do you handle FIX timestamp formats?

**Answer:**
FIX `SendingTime` (tag 52) format: `YYYYMMDD-HH:MM:SS.sss` (UTC).

```python
from datetime import datetime

sending_time = '20260803-14:32:15.123'
dt = datetime.strptime(sending_time, '%Y%m%d-%H:%M:%S.%f')
print(dt)  # 2026-08-03 14:32:15.123000
```

**Watch-outs:** Some venues omit milliseconds (`%Y%m%d-%H:%M:%S`). Handle both:
```python
def parse_fix_timestamp(ts):
    for fmt in ['%Y%m%d-%H:%M:%S.%f', '%Y%m%d-%H:%M:%S']:
        try:
            return datetime.strptime(ts, fmt)
        except ValueError:
            continue
    raise ValueError(f'Invalid timestamp: {ts}')
```

---

### Q15. How do you convert exchange local time to UTC in Python?
**Interviewer signal:** Do you use `pytz` or `zoneinfo` for timezone-aware datetimes?

**Answer:**
Always store and log timestamps in UTC. Convert exchange local time (e.g., US Eastern) to UTC for comparison.

```python
import pytz
from datetime import datetime

# Exchange timestamp (Eastern time)
local_dt = datetime(2026, 8, 3, 9, 30, 0)
eastern = pytz.timezone('America/New_York')
eastern_dt = eastern.localize(local_dt)
utc_dt = eastern_dt.astimezone(pytz.UTC)
print(utc_dt)  # 2026-08-03 13:30:00+00:00 (EDT = UTC-4)
```

**Python 3.9+ (prefer `zoneinfo`):**
```python
from zoneinfo import ZoneInfo

eastern_dt = datetime(2026, 8, 3, 9, 30, 0, tzinfo=ZoneInfo('America/New_York'))
utc_dt = eastern_dt.astimezone(ZoneInfo('UTC'))
```

**Watch-outs:** Eastern time toggles between EST (UTC-5) and EDT (UTC-4) — `pytz`/`zoneinfo` handle this automatically.

---

### Q16. How do you compute market hours (9:30 AM – 4:00 PM Eastern) in UTC for a given date?
**Interviewer signal:** Do you understand session windows and DST transitions?

**Answer:**
```python
import pytz
from datetime import datetime, time

def market_hours_utc(date):
    """Returns (market_open_utc, market_close_utc) for US equities on date."""
    eastern = pytz.timezone('America/New_York')
    market_open_local = eastern.localize(datetime.combine(date, time(9, 30)))
    market_close_local = eastern.localize(datetime.combine(date, time(16, 0)))
    return market_open_local.astimezone(pytz.UTC), market_close_local.astimezone(pytz.UTC)

from datetime import date
open_utc, close_utc = market_hours_utc(date(2026, 8, 3))
print(open_utc, close_utc)  # 2026-08-03 13:30:00+00:00 2026-08-03 20:00:00+00:00
```

**Watch-outs:** DST transitions mean market open is sometimes 13:30 UTC (EDT), sometimes 14:30 UTC (EST).

---

### Q17. How do you safely run a shell command from Python?
**Interviewer signal:** Do you avoid shell injection and use `subprocess` correctly?

**Answer:**
Use `subprocess.run` with a list of arguments (not a shell string):

```python
import subprocess

# GOOD — no shell, no injection
result = subprocess.run(['grep', 'ClOrdID=ABC123', 'fix.log'], capture_output=True, text=True)
print(result.stdout)

# BAD — shell injection risk
clordid = user_input  # could be "ABC123; rm -rf /"
subprocess.run(f'grep ClOrdID={clordid} fix.log', shell=True)  # NEVER
```

**With error handling:**
```python
result = subprocess.run(['grep', pattern, logfile], capture_output=True, text=True, check=True)
# check=True raises CalledProcessError if exit code != 0
```

**Watch-outs:** If you must use shell (e.g., pipes), use `shlex.quote()`:
```python
import shlex
subprocess.run(f"grep {shlex.quote(pattern)} {shlex.quote(logfile)}", shell=True)
```

---

### Q18. How do you stream a huge file line-by-line without loading it all into memory?
**Interviewer signal:** Do you understand generators and file iteration?

**Answer:**
Files are iterable — loop directly, don't call `readlines()` or `read()`:

```python
# BAD — loads entire file into RAM
with open('huge.log') as f:
    lines = f.readlines()  # 10GB list
    for line in lines:
        process(line)

# GOOD — streams line-by-line
with open('huge.log') as f:
    for line in f:  # yields one line at a time
        process(line)
```

**As a generator:**
```python
def stream_log(path):
    with open(path) as f:
        for line in f:
            yield line.strip()

for line in stream_log('huge.log'):
    if 'ERROR' in line:
        logging.error(line)
```

**Watch-outs:** If you need to process in chunks (e.g., 1000 lines at a time), use `itertools.islice`.

---

### Q19. How do you extract FIX tag values using regex?
**Interviewer signal:** Do you use `re` for pattern matching in logs?

**Answer:**
```python
import re

line = '8=FIX.4.2\x019=100\x0135=D\x0111=ABC123\x0155=AAPL\x0154=1\x01'

# Extract ClOrdID (tag 11)
match = re.search(r'11=([^\x01]+)', line)
if match:
    clordid = match.group(1)
    print(clordid)  # ABC123

# Extract all tag-value pairs
tags = dict(re.findall(r'(\d+)=([^\x01]+)', line))
print(tags['35'], tags['11'])  # D ABC123
```

**Watch-outs:** Regex is slower than `str.split` for simple parsing. Use regex for complex patterns (e.g., "find all NewOrderSingle with Symbol=AAPL").

---

### Q20. How do you use `argparse` to build a CLI tool?
**Interviewer signal:** Do you write production-ready scripts with command-line options?

**Answer:**
```python
import argparse

parser = argparse.ArgumentParser(description='Reconcile OMS fills vs. broker drop-copy')
parser.add_argument('--date', required=True, help='Trade date (YYYYMMDD)')
parser.add_argument('--oms-file', required=True, help='Path to OMS fills CSV')
parser.add_argument('--broker-file', required=True, help='Path to broker drop-copy CSV')
parser.add_argument('--output', default='breaks.csv', help='Output file for breaks')
parser.add_argument('--verbose', action='store_true', help='Enable verbose logging')

args = parser.parse_args()

if args.verbose:
    logging.basicConfig(level=logging.DEBUG)
else:
    logging.basicConfig(level=logging.INFO)

reconcile(args.date, args.oms_file, args.broker_file, args.output)
```

**Usage:**
```bash
python reconcile.py --date 20260803 --oms-file oms.csv --broker-file broker.csv --verbose
```

**Watch-outs:** Use `type=int` for numeric args, `choices=['dev', 'prod']` for enums.

---

### Q21. How do you configure logging for a production script?
**Interviewer signal:** Do you use `logging` instead of `print`, with levels and formatting?

**Answer:**
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
    handlers=[
        logging.FileHandler('reconcile.log'),
        logging.StreamHandler()  # also print to console
    ]
)

logging.info('Starting reconciliation for date %s', trade_date)
logging.warning('Missing fills for ClOrdID %s', clordid)
logging.error('Broker API returned 500: %s', response.text)
```

**Levels:** `DEBUG` < `INFO` < `WARNING` < `ERROR` < `CRITICAL`

**Watch-outs:** Never use `print` in production scripts — you lose timestamps, levels, and log rotation. Use `%s` formatting (lazy evaluation) instead of f-strings in log messages for performance.

---

### Q22. How do you handle exceptions robustly in a reconciliation script?
**Interviewer signal:** Do you write defensive code with proper error handling?

**Answer:**
```python
import sys
import logging

try:
    oms_fills = load_oms_fills(oms_file)
    broker_fills = load_broker_fills(broker_file)
    breaks = reconcile(oms_fills, broker_fills)
    write_breaks(output_file, breaks)
    logging.info('Reconciliation complete: %d breaks found', len(breaks))
except FileNotFoundError as e:
    logging.error('Input file not found: %s', e)
    sys.exit(1)
except requests.HTTPError as e:
    logging.error('Broker API error: %s', e)
    sys.exit(2)
except Exception as e:
    logging.exception('Unexpected error:')  # logs full traceback
    sys.exit(3)
```

**Specific exceptions first, generic last.** Use `logging.exception()` to log full traceback.

**Watch-outs:** Don't catch `Exception` without re-raising or logging — it hides bugs. Use `sys.exit(non-zero)` to signal failure to callers (cron, CI).

---

### Q23. How do you retry a flaky API call with exponential backoff?
**Interviewer signal:** Do you handle transient failures gracefully?

**Answer:**
```python
import time
import requests
import logging

def fetch_with_retry(url, max_attempts=3, base_delay=1):
    for attempt in range(1, max_attempts + 1):
        try:
            r = requests.get(url, timeout=10)
            r.raise_for_status()
            return r.json()
        except requests.RequestException as e:
            if attempt == max_attempts:
                logging.error('Failed after %d attempts: %s', max_attempts, e)
                raise
            delay = base_delay * (2 ** (attempt - 1))  # 1s, 2s, 4s
            logging.warning('Attempt %d failed: %s. Retrying in %ds...', attempt, e, delay)
            time.sleep(delay)

fills = fetch_with_retry('http://broker/api/fills/20260803')
```

**Watch-outs:** Add jitter (`delay * (1 + random.random() * 0.1)`) to avoid thundering herd if many scripts retry at once.

---

### Q24. How do you ensure a reconciliation script is idempotent (safe to re-run)?
**Interviewer signal:** Do you design for operational safety (cron, manual re-runs)?

**Answer:**
Idempotent = running multiple times has the same effect as running once.

**Key strategies:**
1. **Read-only inputs:** Don't modify source files.
2. **Atomic output:** Write to a temp file, then rename:
```python
import os

output = 'breaks.csv'
temp = output + '.tmp'
with open(temp, 'w') as f:
    f.write(data)
os.rename(temp, output)  # atomic on POSIX
```
3. **Timestamp output files:** `breaks_20260803_143215.csv` — never overwrite.
4. **Check for prior completion:**
```python
marker = f'/tmp/reconcile_{trade_date}.done'
if os.path.exists(marker):
    logging.info('Already reconciled %s', trade_date)
    sys.exit(0)

# ... do work ...

open(marker, 'w').close()
```

**Watch-outs:** If you write to a database, use `INSERT ... ON CONFLICT` (Postgres) or `REPLACE` (MySQL) to avoid duplicates.

---

### Q25. How do you test a function that parses FIX messages?
**Interviewer signal:** Do you use `unittest` or `pytest`?

**Answer:**
```python
import unittest

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

class TestFIXParser(unittest.TestCase):
    def test_parse_new_order_single(self):
        line = '8=FIX.4.2\x0135=D\x0111=ABC123\x0155=AAPL\x0154=1\x0138=100\x0110=123\x01'
        msg = parse_fix_line(line)
        self.assertEqual(msg['35'], 'D')
        self.assertEqual(msg['11'], 'ABC123')
        self.assertEqual(msg['55'], 'AAPL')
    
    def test_empty_line(self):
        self.assertEqual(parse_fix_line(''), {})
    
    def test_missing_checksum(self):
        line = '8=FIX.4.2\x0135=D\x01'
        msg = parse_fix_line(line)
        self.assertNotIn('10', msg)

if __name__ == '__main__':
    unittest.main()
```

**pytest version (cleaner):**
```python
def test_parse_fix_line():
    line = '8=FIX.4.2\x0135=D\x0111=ABC123\x01'
    msg = parse_fix_line(line)
    assert msg['35'] == 'D'
    assert msg['11'] == 'ABC123'
```

**Watch-outs:** Test edge cases (empty input, malformed tags, fields with `=` in the value).

---

### Q26. How do you mock an external API call in a test?
**Interviewer signal:** Do you isolate unit tests from external dependencies?

**Answer:**
Use `unittest.mock` to replace the API call with a fake response:

```python
import unittest
from unittest.mock import patch, MagicMock
import requests

def fetch_broker_fills(session_id):
    r = requests.get(f'http://broker/api/fills/{session_id}')
    r.raise_for_status()
    return r.json()

class TestBrokerAPI(unittest.TestCase):
    @patch('requests.get')
    def test_fetch_fills_success(self, mock_get):
        mock_response = MagicMock()
        mock_response.json.return_value = [
            {'ExecID': 'E1', 'LastQty': '100'},
            {'ExecID': 'E2', 'LastQty': '200'},
        ]
        mock_get.return_value = mock_response
        
        fills = fetch_broker_fills('SID123')
        self.assertEqual(len(fills), 2)
        self.assertEqual(fills[0]['ExecID'], 'E1')
    
    @patch('requests.get')
    def test_fetch_fills_error(self, mock_get):
        mock_get.side_effect = requests.HTTPError('500 Server Error')
        
        with self.assertRaises(requests.HTTPError):
            fetch_broker_fills('SID123')
```

**Watch-outs:** Patch at the point of use (`'requests.get'` in the module under test), not where it's defined.

---

### Q27. How do you use pandas to reconcile two CSVs (OMS fills vs. broker fills)?
**Interviewer signal:** Do you know pandas merge/comparison operations?

**Answer:**
```python
import pandas as pd

oms = pd.read_csv('oms_fills.csv')
broker = pd.read_csv('broker_dropcopy.csv')

# Standardize columns
oms['ExecID'] = oms['ExecID'].str.strip().str.upper()
broker['ExecID'] = broker['ExecID'].str.strip().str.upper()

# Find fills in OMS but not in broker
oms_only = oms[~oms['ExecID'].isin(broker['ExecID'])]
print(f'{len(oms_only)} fills in OMS missing from broker')

# Find fills in broker but not in OMS
broker_only = broker[~broker['ExecID'].isin(oms['ExecID'])]
print(f'{len(broker_only)} fills in broker missing from OMS')

# Find quantity mismatches
merged = pd.merge(oms, broker, on='ExecID', suffixes=('_oms', '_broker'))
qty_breaks = merged[merged['LastQty_oms'] != merged['LastQty_broker']]
print(f'{len(qty_breaks)} quantity breaks')
qty_breaks.to_csv('qty_breaks.csv', index=False)
```

**Watch-outs:** Normalize data (strip whitespace, uppercase IDs, cast types) before comparing. Use `indicator=True` in merge to see `_merge` column (`left_only`, `right_only`, `both`).

---

### Q28. How do you compute a rolling position from a list of fills?
**Interviewer signal:** Do you understand cumulative sums and Buy/Sell side logic?

**Answer:**
Position = cumulative net quantity (Buy = +, Sell = -).

```python
import pandas as pd

fills = [
    {'Symbol': 'AAPL', 'Side': '1', 'LastQty': 100},  # Buy
    {'Symbol': 'AAPL', 'Side': '2', 'LastQty': 50},   # Sell
    {'Symbol': 'AAPL', 'Side': '1', 'LastQty': 30},   # Buy
]

df = pd.DataFrame(fills)
df['LastQty'] = df['LastQty'].astype(int)
df['SignedQty'] = df.apply(lambda row: row['LastQty'] if row['Side'] == '1' else -row['LastQty'], axis=1)
df['Position'] = df.groupby('Symbol')['SignedQty'].cumsum()

print(df[['Symbol', 'Side', 'LastQty', 'Position']])
# Output:
#   Symbol Side  LastQty  Position
# 0   AAPL    1      100       100
# 1   AAPL    2       50        50
# 2   AAPL    1       30        80
```

**Without pandas:**
```python
position = 0
for fill in fills:
    qty = int(fill['LastQty'])
    if fill['Side'] == '1':  # Buy
        position += qty
    else:  # Sell
        position -= qty
    print(f"After fill: position = {position}")
```

**Watch-outs:** FIX Side: 1=Buy, 2=Sell, 5=SellShort. Handle short sales correctly.

---

### Q29. How do you pivot fills to show VWAP per symbol and side?
**Interviewer signal:** Do you use pandas `groupby` and aggregation?

**Answer:**
```python
import pandas as pd

fills = pd.read_csv('fills.csv')
fills['Notional'] = fills['LastPx'] * fills['LastQty']

summary = fills.groupby(['Symbol', 'Side']).agg(
    TotalQty=('LastQty', 'sum'),
    TotalNotional=('Notional', 'sum'),
    FillCount=('ExecID', 'count')
).reset_index()

summary['VWAP'] = summary['TotalNotional'] / summary['TotalQty']
print(summary)
#   Symbol Side  TotalQty  TotalNotional  FillCount      VWAP
# 0   AAPL    1       300         45150          3  150.5000
# 1   AAPL    2       100         15060          1  150.6000
```

**Watch-outs:** Use `reset_index()` to convert grouped keys back to columns. Check for division by zero before computing VWAP.

---

### Q30. How do you tail a rotating log file in Python (like `tail -F`)?
**Interviewer signal:** Do you handle file rotation and inode changes?

**Answer:**
```python
import time
import os

def tail_log(path):
    with open(path) as f:
        f.seek(0, os.SEEK_END)  # jump to end
        inode = os.stat(path).st_ino
        while True:
            line = f.readline()
            if line:
                yield line.strip()
            else:
                # Check if file was rotated
                try:
                    new_inode = os.stat(path).st_ino
                    if new_inode != inode:
                        # File rotated — reopen
                        f.close()
                        f = open(path)
                        inode = new_inode
                except FileNotFoundError:
                    pass  # file deleted, wait for new one
                time.sleep(0.1)

for line in tail_log('session.log'):
    if 'ERROR' in line:
        print(line)
```

**Watch-outs:** This is a basic implementation. For production, use `pyinotify` (Linux) or `watchdog` (cross-platform) for filesystem events.

---

### Q31. Trading scenario: Parse a FIX log and count ExecReports by ExecType (tag 150).
**Interviewer signal:** Can you combine FIX parsing, filtering, and counting?

**Answer:**
```python
from collections import Counter

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

exec_types = []
with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if msg.get('35') == '8':  # ExecutionReport
            exec_type = msg.get('150')
            if exec_type:
                exec_types.append(exec_type)

counts = Counter(exec_types)
print('ExecType frequencies:')
for exec_type, count in counts.most_common():
    print(f'  {exec_type}: {count}')
# Output:
#   0: 1200  (New)
#   1: 340   (Partial Fill)
#   2: 1100  (Fill)
#   4: 50    (Canceled)
```

**Watch-outs:** ExecType values: 0=New, 1=PartialFill, 2=Fill, 4=Canceled, 8=Rejected, etc.

---

### Q32. Trading scenario: Reconcile OMS fills vs. broker drop-copy CSV.
**Interviewer signal:** Can you build an end-to-end reconciliation script?

**Answer:**
```python
import csv

def load_fills(path, id_col):
    """Load fills into a dict keyed by ExecID."""
    fills = {}
    with open(path) as f:
        for row in csv.DictReader(f):
            exec_id = row[id_col].strip().upper()
            fills[exec_id] = row
    return fills

oms_fills = load_fills('oms_fills.csv', 'ExecID')
broker_fills = load_fills('broker_dropcopy.csv', 'ExecID')

# Find breaks
oms_only = set(oms_fills) - set(broker_fills)
broker_only = set(broker_fills) - set(oms_fills)
qty_breaks = []

for exec_id in set(oms_fills) & set(broker_fills):
    oms_qty = int(oms_fills[exec_id]['LastQty'])
    broker_qty = int(broker_fills[exec_id]['LastQty'])
    if oms_qty != broker_qty:
        qty_breaks.append((exec_id, oms_qty, broker_qty))

print(f'OMS-only: {len(oms_only)}, Broker-only: {len(broker_only)}, Qty breaks: {len(qty_breaks)}')

# Write breaks to CSV
with open('breaks.csv', 'w', newline='') as f:
    writer = csv.writer(f)
    writer.writerow(['ExecID', 'OMS_Qty', 'Broker_Qty'])
    for exec_id, oms_qty, broker_qty in qty_breaks:
        writer.writerow([exec_id, oms_qty, broker_qty])
```

**Watch-outs:** Normalize IDs (strip, uppercase) before comparing. Check price and side mismatches too.

---

### Q33. Trading scenario: Detect MsgSeqNum gaps in a FIX log.
**Interviewer signal:** Can you track sequence numbers and detect drops?

**Answer:**
```python
def detect_seqnum_gaps(logfile):
    expected = None
    gaps = []
    
    with open(logfile) as f:
        for line in f:
            tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
            if '34' in tags:  # MsgSeqNum
                seqnum = int(tags['34'])
                if expected is not None and seqnum != expected:
                    gaps.append((expected, seqnum - 1))
                    print(f'Gap detected: expected {expected}, got {seqnum}')
                expected = seqnum + 1
    
    return gaps

gaps = detect_seqnum_gaps('fix.log')
print(f'Total gaps: {len(gaps)}')
```

**Watch-outs:** Gaps indicate missed messages (network loss, resend requests). Tag 34 is MsgSeqNum.

---

### Q34. Trading scenario: Compute fill % per order (filled qty / order qty).
**Interviewer signal:** Can you aggregate fills per ClOrdID?

**Answer:**
```python
from collections import defaultdict

orders = {}  # ClOrdID -> order qty
fills = defaultdict(int)  # ClOrdID -> cumulative filled qty

# Parse log for NewOrderSingle (35=D) and ExecutionReport (35=8)
with open('fix.log') as f:
    for line in f:
        tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
        msg_type = tags.get('35')
        clordid = tags.get('11')
        
        if msg_type == 'D' and clordid:  # NewOrderSingle
            orders[clordid] = int(tags.get('38', 0))  # OrderQty
        elif msg_type == '8' and clordid:  # ExecutionReport
            last_qty = int(tags.get('32', 0))  # LastQty
            fills[clordid] += last_qty

# Compute fill %
for clordid, order_qty in orders.items():
    filled_qty = fills.get(clordid, 0)
    fill_pct = (filled_qty / order_qty * 100) if order_qty > 0 else 0
    print(f'{clordid}: {filled_qty}/{order_qty} ({fill_pct:.1f}%)')
```

**Watch-outs:** Tag 32 (LastQty) is per-fill qty, tag 38 (OrderQty) is total order qty. Sum LastQty across fills for cumulative filled.

---

### Q35. Trading scenario: Alert if an order gets no ACK within N seconds.
**Interviewer signal:** Can you track order lifecycle timing?

**Answer:**
```python
from datetime import datetime, timedelta

def parse_fix_timestamp(ts):
    return datetime.strptime(ts, '%Y%m%d-%H:%M:%S.%f')

orders = {}  # ClOrdID -> send time
acked = set()
threshold = timedelta(seconds=2)

with open('fix.log') as f:
    for line in f:
        tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
        msg_type = tags.get('35')
        clordid = tags.get('11')
        timestamp = parse_fix_timestamp(tags['52'])
        
        if msg_type == 'D' and clordid:  # NewOrderSingle
            orders[clordid] = timestamp
        elif msg_type == '8' and clordid:  # ExecutionReport
            exec_type = tags.get('150')
            if exec_type == '0':  # New (ACK)
                acked.add(clordid)

# Check for unacked orders
for clordid, send_time in orders.items():
    if clordid not in acked:
        print(f'ALERT: {clordid} sent at {send_time}, no ACK received')
```

**Watch-outs:** In production, use sliding window (last N seconds) and page via PagerDuty/Slack if no ACKs.

---

### Q36. Trading scenario: Dedupe fills by ExecID.
**Interviewer signal:** Can you handle duplicate messages in a FIX log?

**Answer:**
```python
seen_execids = set()
unique_fills = []

with open('fix.log') as f:
    for line in f:
        tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
        if tags.get('35') == '8':  # ExecutionReport
            exec_id = tags.get('17')  # ExecID
            if exec_id and exec_id not in seen_execids:
                seen_execids.add(exec_id)
                unique_fills.append(tags)

print(f'Total fills: {len(unique_fills)} (deduped from {len(seen_execids)} messages)')
```

**Watch-outs:** ExecID (tag 17) is unique per fill. Duplicates can occur from resends (tag 43=Y).

---

### Q37. Trading scenario: Top-N symbols by traded notional.
**Interviewer signal:** Can you aggregate and rank?

**Answer:**
```python
from collections import defaultdict

notional_by_symbol = defaultdict(float)

with open('fills.csv') as f:
    for row in csv.DictReader(f):
        symbol = row['Symbol']
        notional = float(row['LastPx']) * int(row['LastQty'])
        notional_by_symbol[symbol] += notional

top_symbols = sorted(notional_by_symbol.items(), key=lambda x: x[1], reverse=True)[:10]
print('Top 10 symbols by notional:')
for symbol, notional in top_symbols:
    print(f'  {symbol}: ${notional:,.2f}')
```

**Watch-outs:** Use `sorted()` with `key=lambda` or `itemgetter(1)`. For pandas: `df.groupby('Symbol')['Notional'].sum().nlargest(10)`.

---

### Q38. Trading scenario: Build an EOD position rollup script.
**Interviewer signal:** Can you aggregate multi-symbol positions?

**Answer:**
```python
import csv
from collections import defaultdict

positions = defaultdict(int)

with open('fills.csv') as f:
    for row in csv.DictReader(f):
        symbol = row['Symbol']
        side = row['Side']  # 1=Buy, 2=Sell
        qty = int(row['LastQty'])
        
        if side == '1':
            positions[symbol] += qty
        else:
            positions[symbol] -= qty

print('EOD Positions:')
for symbol, position in sorted(positions.items()):
    print(f'  {symbol}: {position:+d}')  # +100 or -50

# Write to CSV
with open('eod_positions.csv', 'w', newline='') as f:
    writer = csv.writer(f)
    writer.writerow(['Symbol', 'Position'])
    for symbol, position in sorted(positions.items()):
        writer.writerow([symbol, position])
```

**Watch-outs:** Handle short sales (Side=5) same as Sell (Side=2). Include prior-day positions if this is a running tally.

---

### Q39. Trading scenario: Find orders with ClOrdID containing a specific pattern.
**Interviewer signal:** Can you filter and search logs?

**Answer:**
```python
import re

pattern = r'^DESK1-.*'  # ClOrdID starts with DESK1-

matching_orders = []
with open('fix.log') as f:
    for line in f:
        tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
        if tags.get('35') == 'D':  # NewOrderSingle
            clordid = tags.get('11', '')
            if re.match(pattern, clordid):
                matching_orders.append(tags)

print(f'Found {len(matching_orders)} orders matching pattern "{pattern}"')
for order in matching_orders[:5]:
    print(f"  {order['11']} - {order.get('55', 'N/A')} - {order.get('38', 'N/A')} shares")
```

**Watch-outs:** Use `re.search` for substring match, `re.match` for start-of-string.

---

### Q40. How do you profile a slow Python script to find bottlenecks?
**Interviewer signal:** Can you diagnose performance issues?

**Answer:**
Use `cProfile` for function-level timing:

```bash
python -m cProfile -o profile.stats reconcile.py
python -m pstats profile.stats
> sort cumulative
> stats 20
```

**In code:**
```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()

# ... slow code ...

profiler.disable()
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats(20)
```

**Line-level profiling (more granular):**
```bash
pip install line_profiler
kernprof -l -v reconcile.py
```

**Watch-outs:** Common bottlenecks: repeated CSV parsing (cache in memory), nested loops (use pandas/numpy), regex in tight loops (compile once with `re.compile`).

---

### Q41. How do you read environment variables for config (DB password, API key)?
**Interviewer signal:** Do you avoid hardcoding secrets?

**Answer:**
```python
import os

api_key = os.environ.get('BROKER_API_KEY')
if not api_key:
    raise ValueError('BROKER_API_KEY environment variable not set')

db_host = os.getenv('DB_HOST', 'localhost')  # default to localhost
db_port = int(os.getenv('DB_PORT', '5432'))

headers = {'Authorization': f'Bearer {api_key}'}
```

**Setting environment variables:**
```bash
export BROKER_API_KEY=abc123
python reconcile.py
```

**Watch-outs:** Never commit secrets to git. Use `.env` file + `python-dotenv` for local dev:
```python
from dotenv import load_dotenv
load_dotenv()
api_key = os.getenv('BROKER_API_KEY')
```

---

### Q42. How do you create a virtual environment and install dependencies?
**Interviewer signal:** Do you understand Python packaging basics?

**Answer:**
```bash
# Create venv
python3 -m venv venv

# Activate
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install requests pandas pytz

# Save to requirements.txt
pip freeze > requirements.txt

# Later: install from requirements.txt
pip install -r requirements.txt
```

**Watch-outs:** Always use a venv to isolate dependencies per project. Add `venv/` to `.gitignore`.

---

### Q43. How do you read a JSON config file?
**Interviewer signal:** Do you externalize config cleanly?

**Answer:**
```python
import json

with open('config.json') as f:
    config = json.load(f)

oms_host = config['oms']['host']
oms_port = config['oms']['port']
```

**config.json:**
```json
{
  "oms": {
    "host": "oms.prod.local",
    "port": 5001
  },
  "broker": {
    "api_url": "https://broker.example.com/api"
  }
}
```

**Watch-outs:** Use `json.dumps(obj, indent=2)` to write pretty-printed JSON. Handle `FileNotFoundError` if config is missing.

---

### Q44. How do you write a CSV file from a list of dicts?
**Interviewer signal:** Do you use `csv.DictWriter` for clean output?

**Answer:**
```python
import csv

breaks = [
    {'ExecID': 'E1', 'OMS_Qty': 100, 'Broker_Qty': 90},
    {'ExecID': 'E2', 'OMS_Qty': 200, 'Broker_Qty': 200},
]

with open('breaks.csv', 'w', newline='') as f:
    fieldnames = ['ExecID', 'OMS_Qty', 'Broker_Qty']
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerows(breaks)
```

**Watch-outs:** Always use `newline=''` on Windows to avoid extra blank lines. Use `csv.QUOTE_MINIMAL` or `csv.QUOTE_NONNUMERIC` if fields contain commas.

---

### Q45. How do you send an email alert from Python?
**Interviewer signal:** Can you integrate alerting into a monitoring script?

**Answer:**
```python
import smtplib
from email.message import EmailMessage

def send_alert(subject, body, to_addr):
    msg = EmailMessage()
    msg.set_content(body)
    msg['Subject'] = subject
    msg['From'] = 'ops@trading.example.com'
    msg['To'] = to_addr
    
    with smtplib.SMTP('smtp.example.com', 587) as smtp:
        smtp.starttls()
        smtp.login('ops@trading.example.com', 'password')
        smtp.send_message(msg)

if len(breaks) > 10:
    send_alert(
        subject='ALERT: High reconciliation breaks',
        body=f'Found {len(breaks)} breaks on {trade_date}',
        to_addr='ops-team@trading.example.com'
    )
```

**Watch-outs:** Store SMTP credentials in env vars. For production, use a dedicated alert service (PagerDuty, Slack webhook).

---

### Q46. Trading scenario: Compute average order size per trader from a FIX log.
**Interviewer signal:** Can you extract custom tags and aggregate?

**Answer:**
Assume tag 1 = Account (trader ID), tag 38 = OrderQty.

```python
from collections import defaultdict

trader_orders = defaultdict(list)

with open('fix.log') as f:
    for line in f:
        tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
        if tags.get('35') == 'D':  # NewOrderSingle
            trader = tags.get('1')
            order_qty = int(tags.get('38', 0))
            if trader and order_qty > 0:
                trader_orders[trader].append(order_qty)

for trader, qtys in sorted(trader_orders.items()):
    avg_size = sum(qtys) / len(qtys)
    print(f'{trader}: {len(qtys)} orders, avg size {avg_size:.0f} shares')
```

**Watch-outs:** Tag 1 may not be trader ID in all FIX specs — check your firm's FIX dictionary.

---

### Q47. How do you use `set` operations to find one-sided differences?
**Interviewer signal:** Do you use set algebra for reconciliation?

**Answer:**
```python
oms_execids = {'E1', 'E2', 'E3', 'E4'}
broker_execids = {'E2', 'E3', 'E5'}

oms_only = oms_execids - broker_execids  # {'E1', 'E4'}
broker_only = broker_execids - oms_execids  # {'E5'}
common = oms_execids & broker_execids  # {'E2', 'E3'}

print(f'OMS-only: {oms_only}')
print(f'Broker-only: {broker_only}')
print(f'Common: {common}')
```

**Watch-outs:** Sets are unordered and don't allow duplicates. If you need counts, use `Counter`.

---

### Q48. How do you parse command-line flags with boolean switches?
**Interviewer signal:** Do you build user-friendly CLIs?

**Answer:**
```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('--dry-run', action='store_true', help='Print actions without executing')
parser.add_argument('--verbose', action='store_true', help='Verbose output')
args = parser.parse_args()

if args.verbose:
    print('Verbose mode enabled')

if args.dry_run:
    print('DRY RUN: would reconcile fills')
else:
    reconcile_fills()
```

**Usage:**
```bash
python reconcile.py --dry-run --verbose
```

**Watch-outs:** `action='store_true'` sets the arg to `True` if present, `False` if absent (no value needed).

---

### Q49. How do you handle SIGTERM/SIGINT gracefully in a long-running script?
**Interviewer signal:** Do you write scripts that clean up on Ctrl+C or kill?

**Answer:**
```python
import signal
import sys

shutdown_requested = False

def signal_handler(sig, frame):
    global shutdown_requested
    print('Shutdown signal received. Finishing current task...')
    shutdown_requested = True

signal.signal(signal.SIGINT, signal_handler)
signal.signal(signal.SIGTERM, signal_handler)

for i in range(1000):
    if shutdown_requested:
        print('Exiting gracefully.')
        sys.exit(0)
    process_order(i)
    time.sleep(0.1)
```

**Watch-outs:** Flush buffers, close files/sockets, write partial state to disk before exiting.

---

### Q50. How do you use `decimal.Decimal` for precise financial calculations?
**Interviewer signal:** Do you understand float precision issues?

**Answer:**
Float arithmetic is imprecise:
```python
>>> 0.1 + 0.2
0.30000000000000004
```

Use `Decimal` for money:
```python
from decimal import Decimal

price = Decimal('150.50')
qty = Decimal('100')
notional = price * qty
print(notional)  # 15050.00
```

**In a VWAP calculation:**
```python
from decimal import Decimal

def compute_vwap(fills):
    total_value = sum(Decimal(f['LastPx']) * Decimal(f['LastQty']) for f in fills)
    total_qty = sum(Decimal(f['LastQty']) for f in fills)
    return total_value / total_qty if total_qty > 0 else Decimal('0')
```

**Watch-outs:** Always construct `Decimal` from strings, not floats (`Decimal('1.1')`, not `Decimal(1.1)`).

---
