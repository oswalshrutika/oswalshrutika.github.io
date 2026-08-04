# Python — Focused Q&A (Top ~30)

**Audience:** Technical Analyst / Production Support / Trading Systems Support supporting OMS + FIX connectivity + US market flows. These are the highest-likelihood questions for this role.

---

### Q1. How do you parse a SOH-delimited FIX message into a dict?
**Interviewer signal:** Can you handle FIX protocol basics in Python?

**Answer:**
FIX messages use `\x01` (SOH) as delimiter. Each field is `tag=value`.

```python
def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

line = '8=FIX.4.2\x0135=D\x0111=ABC123\x0155=AAPL\x0110=123\x01'
msg = parse_fix_line(line)
print(msg['35'], msg['11'])  # D ABC123
```

**Watch-outs:** Use `split('=', 1)` to handle values containing `=`.

---

### Q2. What's the mutable default argument gotcha?
**Interviewer signal:** Do you understand Python's function-definition-time binding?

**Answer:**
Mutable defaults (list, dict) are shared across calls:
```python
def add_fill(fill, fills=[]):  # BAD
    fills.append(fill)
    return fills

print(add_fill({'id': 1}))  # [{'id': 1}]
print(add_fill({'id': 2}))  # [{'id': 1}, {'id': 2}] — OOPS
```

**Fix:**
```python
def add_fill(fill, fills=None):
    if fills is None:
        fills = []
    fills.append(fill)
    return fills
```

---

### Q3. List vs. generator — when does it matter?
**Interviewer signal:** Do you understand memory trade-offs for large log files?

**Answer:**
- **List:** Loads all items into memory.
- **Generator:** Yields items one at a time (lazy).

For a 10GB FIX log, a list would OOM. A generator streams line-by-line:
```python
def stream_fix_log(path):
    with open(path) as f:
        for line in f:
            if '35=' in line:
                yield parse_fix_line(line)

for msg in stream_fix_log('huge.log'):
    process(msg)  # constant memory
```

---

### Q4. GIL — threading vs. multiprocessing?
**Interviewer signal:** Can you choose the right concurrency model?

**Answer:**
- **Threading:** Good for I/O-bound (network calls, file reads). Threads can wait concurrently.
- **Multiprocessing:** Good for CPU-bound (parsing huge logs, VWAP calculations). Each process has its own GIL.

**Threading example (fetching fills from broker API):**
```python
import threading

threads = [threading.Thread(target=fetch_fills, args=(sid,)) for sid in session_ids]
for t in threads:
    t.start()
for t in threads:
    t.join()
```

---

### Q5. How do you compute VWAP from a list of fills?
**Interviewer signal:** Do you understand weighted averages?

**Answer:**
VWAP = (Σ price × quantity) / Σ quantity

```python
def compute_vwap(fills):
    total_value = sum(float(f['LastPx']) * int(f['LastQty']) for f in fills)
    total_qty = sum(int(f['LastQty']) for f in fills)
    return total_value / total_qty if total_qty > 0 else 0.0
```

**Watch-outs:** Always check for division by zero. Use `decimal.Decimal` for precision in production.

---

### Q6. How do you count occurrences (e.g., ExecType frequencies)?
**Interviewer signal:** Do you know `collections.Counter`?

**Answer:**
```python
from collections import Counter

exec_types = [msg['150'] for msg in messages if '150' in msg]
counts = Counter(exec_types)
print(counts.most_common(3))  # [('0', 1200), ('1', 340), ('F', 15)]
```

---

### Q7. How do you group items by key (fills per symbol)?
**Interviewer signal:** Do you use `collections.defaultdict`?

**Answer:**
```python
from collections import defaultdict

fills_by_symbol = defaultdict(list)
for fill in fills:
    fills_by_symbol[fill['Symbol']].append(fill)
```

`defaultdict(list)` auto-creates an empty list for new keys.

---

### Q8. How do you parse a FIX timestamp (tag 52)?
**Interviewer signal:** Do you handle FIX timestamp formats?

**Answer:**
FIX `SendingTime` format: `YYYYMMDD-HH:MM:SS.sss` (UTC).

```python
from datetime import datetime

sending_time = '20260803-14:32:15.123'
dt = datetime.strptime(sending_time, '%Y%m%d-%H:%M:%S.%f')
```

**Watch-outs:** Some venues omit milliseconds. Handle both formats.

---

### Q9. How do you convert exchange local time to UTC?
**Interviewer signal:** Do you use `pytz` for timezone-aware datetimes?

**Answer:**
```python
import pytz
from datetime import datetime

local_dt = datetime(2026, 8, 3, 9, 30, 0)
eastern = pytz.timezone('America/New_York')
eastern_dt = eastern.localize(local_dt)
utc_dt = eastern_dt.astimezone(pytz.UTC)
print(utc_dt)  # 2026-08-03 13:30:00+00:00
```

**Watch-outs:** Eastern time toggles between EST (UTC-5) and EDT (UTC-4). `pytz` handles DST automatically.

---

### Q10. How do you safely run a shell command from Python?
**Interviewer signal:** Do you avoid shell injection?

**Answer:**
Use `subprocess.run` with a list of arguments (not a shell string):

```python
import subprocess

result = subprocess.run(['grep', 'ClOrdID=ABC', 'fix.log'], capture_output=True, text=True)
print(result.stdout)
```

**BAD (shell injection risk):**
```python
subprocess.run(f'grep ClOrdID={user_input} fix.log', shell=True)  # NEVER
```

---

### Q11. How do you stream a huge file without loading it all?
**Interviewer signal:** Do you understand file iteration?

**Answer:**
Files are iterable — loop directly:

```python
with open('huge.log') as f:
    for line in f:  # streams line-by-line
        process(line)
```

**BAD:**
```python
lines = f.readlines()  # loads entire file into RAM
```

---

### Q12. What's a context manager, and why use it?
**Interviewer signal:** Do you write robust file-handling code?

**Answer:**
A context manager ensures cleanup (file close, lock release) even if an exception occurs.

```python
with open('fills.csv') as f:
    data = f.read()
    process(data)  # file auto-closes even if exception
```

---

### Q13. How do you configure logging for a production script?
**Interviewer signal:** Do you use `logging` instead of `print`?

**Answer:**
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
    handlers=[
        logging.FileHandler('reconcile.log'),
        logging.StreamHandler()
    ]
)

logging.info('Starting reconciliation for %s', trade_date)
logging.error('Broker API error: %s', response.text)
```

**Watch-outs:** Never use `print` in production scripts. Use `%s` formatting (lazy evaluation) instead of f-strings in log messages.

---

### Q14. How do you handle exceptions robustly?
**Interviewer signal:** Do you write defensive code?

**Answer:**
```python
import sys

try:
    fills = load_broker_fills(session_id)
except FileNotFoundError as e:
    logging.error('File not found: %s', e)
    sys.exit(1)
except requests.HTTPError as e:
    logging.error('API error: %s', e)
    sys.exit(2)
except Exception as e:
    logging.exception('Unexpected error:')  # logs traceback
    sys.exit(3)
```

**Specific exceptions first, generic last.** Use `sys.exit(non-zero)` to signal failure.

---

### Q15. How do you retry a flaky API call with backoff?
**Interviewer signal:** Do you handle transient failures?

**Answer:**
```python
import time

def fetch_with_retry(url, max_attempts=3, base_delay=1):
    for attempt in range(1, max_attempts + 1):
        try:
            r = requests.get(url, timeout=10)
            r.raise_for_status()
            return r.json()
        except requests.RequestException as e:
            if attempt == max_attempts:
                raise
            delay = base_delay * (2 ** (attempt - 1))
            logging.warning('Retry in %ds: %s', delay, e)
            time.sleep(delay)
```

---

### Q16. How do you use `argparse` for CLI tools?
**Interviewer signal:** Do you build production-ready scripts?

**Answer:**
```python
import argparse

parser = argparse.ArgumentParser(description='Reconcile fills')
parser.add_argument('--date', required=True, help='Trade date (YYYYMMDD)')
parser.add_argument('--oms-file', required=True)
parser.add_argument('--broker-file', required=True)
args = parser.parse_args()

reconcile(args.date, args.oms_file, args.broker_file)
```

---

### Q17. How do you read a CSV file with headers?
**Interviewer signal:** Do you use `csv.DictReader`?

**Answer:**
```python
import csv

with open('fills.csv') as f:
    for row in csv.DictReader(f):
        print(row['ClOrdID'], row['Symbol'], row['LastQty'])
```

**Watch-outs:** `DictReader` uses column names as keys — no need to remember indices.

---

### Q18. How do you ensure a script is idempotent (safe to re-run)?
**Interviewer signal:** Do you design for operational safety?

**Answer:**
Key strategies:
1. **Read-only inputs** — don't modify source files.
2. **Atomic output** — write to temp file, then rename:
```python
temp = 'breaks.csv.tmp'
with open(temp, 'w') as f:
    f.write(data)
os.rename(temp, 'breaks.csv')
```
3. **Timestamp outputs** — `breaks_20260803_143215.csv` — never overwrite.
4. **Completion marker:**
```python
marker = f'/tmp/reconcile_{date}.done'
if os.path.exists(marker):
    sys.exit(0)
# ... do work ...
open(marker, 'w').close()
```

---

### Q19. How do you test a function with `unittest`?
**Interviewer signal:** Do you write tests?

**Answer:**
```python
import unittest

class TestFIXParser(unittest.TestCase):
    def test_parse_new_order(self):
        line = '8=FIX.4.2\x0135=D\x0111=ABC\x01'
        msg = parse_fix_line(line)
        self.assertEqual(msg['35'], 'D')
        self.assertEqual(msg['11'], 'ABC')

if __name__ == '__main__':
    unittest.main()
```

---

### Q20. How do you mock an external API in a test?
**Interviewer signal:** Do you isolate tests from dependencies?

**Answer:**
```python
from unittest.mock import patch, MagicMock

@patch('requests.get')
def test_fetch_fills(mock_get):
    mock_response = MagicMock()
    mock_response.json.return_value = [{'ExecID': 'E1'}]
    mock_get.return_value = mock_response
    
    fills = fetch_broker_fills('SID123')
    assert len(fills) == 1
```

---

### Q21. Trading scenario: Count ExecReports by ExecType.
**Interviewer signal:** Can you combine FIX parsing and counting?

**Answer:**
```python
from collections import Counter

exec_types = []
with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if msg.get('35') == '8':  # ExecutionReport
            exec_type = msg.get('150')
            if exec_type:
                exec_types.append(exec_type)

counts = Counter(exec_types)
for et, count in counts.most_common():
    print(f'{et}: {count}')
```

---

### Q22. Trading scenario: Reconcile OMS vs. broker fills.
**Interviewer signal:** Can you build an end-to-end reconciliation script?

**Answer:**
```python
import csv

def load_fills(path, id_col):
    fills = {}
    with open(path) as f:
        for row in csv.DictReader(f):
            exec_id = row[id_col].strip().upper()
            fills[exec_id] = row
    return fills

oms_fills = load_fills('oms.csv', 'ExecID')
broker_fills = load_fills('broker.csv', 'ExecID')

oms_only = set(oms_fills) - set(broker_fills)
broker_only = set(broker_fills) - set(oms_fills)

print(f'OMS-only: {len(oms_only)}, Broker-only: {len(broker_only)}')
```

**Watch-outs:** Normalize IDs (strip, uppercase) before comparing.

---

### Q23. Trading scenario: Detect MsgSeqNum gaps.
**Interviewer signal:** Can you track FIX sequence numbers?

**Answer:**
```python
expected = None
gaps = []

with open('fix.log') as f:
    for line in f:
        tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
        if '34' in tags:
            seqnum = int(tags['34'])
            if expected is not None and seqnum != expected:
                gaps.append((expected, seqnum - 1))
            expected = seqnum + 1

print(f'Total gaps: {len(gaps)}')
```

---

### Q24. Trading scenario: Compute fill % per order.
**Interviewer signal:** Can you aggregate fills per ClOrdID?

**Answer:**
```python
from collections import defaultdict

orders = {}  # ClOrdID -> order qty
fills = defaultdict(int)  # ClOrdID -> cumulative filled qty

with open('fix.log') as f:
    for line in f:
        tags = parse_fix_line(line)
        msg_type = tags.get('35')
        clordid = tags.get('11')
        
        if msg_type == 'D':  # NewOrderSingle
            orders[clordid] = int(tags.get('38', 0))
        elif msg_type == '8':  # ExecutionReport
            fills[clordid] += int(tags.get('32', 0))

for clordid, order_qty in orders.items():
    filled = fills.get(clordid, 0)
    pct = (filled / order_qty * 100) if order_qty > 0 else 0
    print(f'{clordid}: {filled}/{order_qty} ({pct:.1f}%)')
```

---

### Q25. Trading scenario: Alert if no ACK within N seconds.
**Interviewer signal:** Can you track order lifecycle timing?

**Answer:**
```python
from datetime import datetime, timedelta

orders = {}  # ClOrdID -> send time
acked = set()
threshold = timedelta(seconds=2)

with open('fix.log') as f:
    for line in f:
        tags = parse_fix_line(line)
        msg_type = tags.get('35')
        clordid = tags.get('11')
        timestamp = datetime.strptime(tags['52'], '%Y%m%d-%H:%M:%S.%f')
        
        if msg_type == 'D':
            orders[clordid] = timestamp
        elif msg_type == '8' and tags.get('150') == '0':  # ACK
            acked.add(clordid)

for clordid, send_time in orders.items():
    if clordid not in acked:
        print(f'ALERT: {clordid} no ACK')
```

---

### Q26. How do you use pandas to reconcile two CSVs?
**Interviewer signal:** Do you know pandas merge operations?

**Answer:**
```python
import pandas as pd

oms = pd.read_csv('oms.csv')
broker = pd.read_csv('broker.csv')

oms_only = oms[~oms['ExecID'].isin(broker['ExecID'])]
broker_only = broker[~broker['ExecID'].isin(oms['ExecID'])]

print(f'{len(oms_only)} in OMS only, {len(broker_only)} in broker only')
```

---

### Q27. How do you dedupe fills by ExecID?
**Interviewer signal:** Can you handle duplicate messages?

**Answer:**
```python
seen = set()
unique_fills = []

with open('fix.log') as f:
    for line in f:
        tags = parse_fix_line(line)
        if tags.get('35') == '8':
            exec_id = tags.get('17')
            if exec_id and exec_id not in seen:
                seen.add(exec_id)
                unique_fills.append(tags)
```

---

### Q28. How do you compute EOD positions from fills?
**Interviewer signal:** Can you aggregate multi-symbol positions?

**Answer:**
```python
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

for symbol, pos in sorted(positions.items()):
    print(f'{symbol}: {pos:+d}')
```

---

### Q29. How do you use a decorator to add retry logic?
**Interviewer signal:** Can you abstract cross-cutting concerns?

**Answer:**
```python
from functools import wraps
import time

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
                    logging.warning('Retry: %s', e)
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2)
def fetch_fills(session_id):
    r = requests.get(f'http://broker/api/fills/{session_id}')
    r.raise_for_status()
    return r.json()
```

---

### Q30. How do you read environment variables for config?
**Interviewer signal:** Do you avoid hardcoding secrets?

**Answer:**
```python
import os

api_key = os.environ.get('BROKER_API_KEY')
if not api_key:
    raise ValueError('BROKER_API_KEY not set')

db_host = os.getenv('DB_HOST', 'localhost')  # default
```

**Setting:**
```bash
export BROKER_API_KEY=abc123
python reconcile.py
```

**Watch-outs:** Never commit secrets to git. Use `.env` file + `python-dotenv` for local dev.

---
