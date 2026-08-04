# Python Exercises — 15 Hands-On Problems

**Audience:** Technical Analyst / Production Support / Trading Systems Support. These exercises mirror real production tasks you'd perform in an OMS/FIX support role.

---

## Table of Contents
1. Count ExecReports by ExecType from a FIX log
2. Compute VWAP per ClOrdID
3. Reconcile OMS vs. broker fills (find breaks)
4. Detect MsgSeqNum gaps in a FIX log
5. Compute fill % per order
6. Stream a huge log without loading it all
7. Parse SOH FIX into dicts
8. Timezone-convert exchange timestamps to UTC
9. Find orders with no ACK within 2s
10. Dedupe fills by ExecID
11. Top-N symbols by traded notional
12. Rolling position rollup
13. Retry-with-backoff wrapper for a flaky broker API
14. Tail -F equivalent in Python
15. Argparse CLI that filters a FIX log by ClOrdID

---

## Sample data

### `fix.log` (SOH-delimited FIX messages)
```
8=FIX.4.2\x019=150\x0135=D\x0134=1\x0152=20260803-09:30:00.123\x0111=ORD001\x0155=AAPL\x0154=1\x0138=100\x0144=150.50\x0110=123\x01
8=FIX.4.2\x019=160\x0135=8\x0134=2\x0152=20260803-09:30:01.456\x0111=ORD001\x0117=EXEC001\x0139=0\x01150=0\x0155=AAPL\x0154=1\x0138=100\x0110=124\x01
8=FIX.4.2\x019=170\x0135=8\x0134=3\x0152=20260803-09:30:02.789\x0111=ORD001\x0117=EXEC002\x0139=2\x01150=2\x0155=AAPL\x0154=1\x0132=100\x0131=150.50\x0110=125\x01
```

### `oms_fills.csv`
```
ExecID,ClOrdID,Symbol,Side,LastQty,LastPx
EXEC001,ORD001,AAPL,1,100,150.50
EXEC002,ORD002,MSFT,1,200,300.20
EXEC003,ORD003,GOOGL,2,50,2800.00
```

### `broker_dropcopy.csv`
```
ExecID,ClOrdID,Symbol,Side,LastQty,LastPx
EXEC001,ORD001,AAPL,1,100,150.50
EXEC002,ORD002,MSFT,1,200,300.20
EXEC004,ORD004,TSLA,1,75,650.00
```

---

### Q1. Count ExecReports by ExecType from a FIX log
**Interviewer signal:** Can you parse FIX messages and aggregate by a field?

**Problem:** Parse `fix.log` and count how many ExecutionReports (tag 35=8) of each ExecType (tag 150) you find. Print the counts sorted by frequency.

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
```

**Why it works:** We parse each line into a dict of FIX tags, filter for ExecutionReports (35=8), extract tag 150 (ExecType), and use `Counter` to aggregate. `most_common()` sorts by frequency descending.

---

### Q2. Compute VWAP per ClOrdID
**Interviewer signal:** Do you understand weighted averages?

**Problem:** Parse `fix.log` for ExecutionReports with fills (tag 150=2), group by ClOrdID (tag 11), and compute VWAP (tag 31=LastPx, tag 32=LastQty) per order.

**Answer:**
```python
from collections import defaultdict

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

notional = defaultdict(float)
qty = defaultdict(int)

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if msg.get('35') == '8' and msg.get('150') == '2':  # Fill
            clordid = msg.get('11')
            last_px = float(msg.get('31', 0))
            last_qty = int(msg.get('32', 0))
            if clordid and last_qty > 0:
                notional[clordid] += last_px * last_qty
                qty[clordid] += last_qty

print('VWAP per ClOrdID:')
for clordid in sorted(qty):
    vwap = notional[clordid] / qty[clordid]
    print(f'  {clordid}: {vwap:.2f}')
```

**Why it works:** VWAP = (Σ price × qty) / Σ qty. We track both numerator (notional) and denominator (qty) per ClOrdID, then divide at the end.

---

### Q3. Reconcile OMS vs. broker fills (find breaks)
**Interviewer signal:** Can you build an end-to-end reconciliation script?

**Problem:** Compare `oms_fills.csv` and `broker_dropcopy.csv`. Find ExecIDs that are in OMS but not in broker (OMS-only), in broker but not in OMS (broker-only), and quantity mismatches.

**Answer:**
```python
import csv

def load_fills(path):
    fills = {}
    with open(path) as f:
        for row in csv.DictReader(f):
            exec_id = row['ExecID'].strip().upper()
            fills[exec_id] = row
    return fills

oms = load_fills('oms_fills.csv')
broker = load_fills('broker_dropcopy.csv')

oms_only = set(oms) - set(broker)
broker_only = set(broker) - set(oms)
qty_breaks = []

for exec_id in set(oms) & set(broker):
    oms_qty = int(oms[exec_id]['LastQty'])
    broker_qty = int(broker[exec_id]['LastQty'])
    if oms_qty != broker_qty:
        qty_breaks.append((exec_id, oms_qty, broker_qty))

print(f'OMS-only: {len(oms_only)} fills')
print(f'Broker-only: {len(broker_only)} fills')
print(f'Quantity breaks: {len(qty_breaks)} fills')

for exec_id, oms_qty, broker_qty in qty_breaks:
    print(f'  {exec_id}: OMS={oms_qty}, Broker={broker_qty}')
```

**Why it works:** We load both CSVs into dicts keyed by ExecID, compute set differences for one-sided breaks, and iterate over the intersection to find quantity mismatches.

---

### Q4. Detect MsgSeqNum gaps in a FIX log
**Interviewer signal:** Can you track FIX sequence numbers and detect drops?

**Problem:** Parse `fix.log` and detect gaps in MsgSeqNum (tag 34). Print all gaps (expected range, actual value).

**Answer:**
```python
def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

expected = None
gaps = []

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if '34' in msg:  # MsgSeqNum
            seqnum = int(msg['34'])
            if expected is not None and seqnum != expected:
                gaps.append((expected, seqnum - 1, seqnum))
                print(f'Gap detected: expected {expected}, got {seqnum} (missing {expected}-{seqnum-1})')
            expected = seqnum + 1

print(f'\nTotal gaps: {len(gaps)}')
```

**Why it works:** We track the expected next seqnum. If the actual seqnum doesn't match, we have a gap. This indicates missed messages (network loss, resend requests).

---

### Q5. Compute fill % per order
**Interviewer signal:** Can you aggregate fills per ClOrdID?

**Problem:** Parse `fix.log` for NewOrderSingle (tag 35=D, tag 38=OrderQty) and ExecutionReports (tag 35=8, tag 32=LastQty). Compute cumulative filled qty per ClOrdID and fill %.

**Answer:**
```python
from collections import defaultdict

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

orders = {}  # ClOrdID -> order qty
fills = defaultdict(int)  # ClOrdID -> cumulative filled qty

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        msg_type = msg.get('35')
        clordid = msg.get('11')
        
        if msg_type == 'D' and clordid:  # NewOrderSingle
            orders[clordid] = int(msg.get('38', 0))
        elif msg_type == '8' and clordid:  # ExecutionReport
            last_qty = int(msg.get('32', 0))
            fills[clordid] += last_qty

print('Fill % per order:')
for clordid, order_qty in sorted(orders.items()):
    filled_qty = fills.get(clordid, 0)
    fill_pct = (filled_qty / order_qty * 100) if order_qty > 0 else 0
    print(f'  {clordid}: {filled_qty}/{order_qty} ({fill_pct:.1f}%)')
```

**Why it works:** We track order qty from NewOrderSingle (tag 38) and sum LastQty (tag 32) from ExecutionReports. Fill % = (filled / order) × 100.

---

### Q6. Stream a huge log without loading it all
**Interviewer signal:** Do you understand generators and memory management?

**Problem:** Write a generator function that streams a FIX log line-by-line, parsing each line into a dict. Demonstrate that it doesn't load the entire log into memory.

**Answer:**
```python
def stream_fix_log(path):
    """Generator that yields parsed FIX messages one at a time."""
    with open(path) as f:
        for line in f:
            if '35=' in line:  # Quick filter for FIX messages
                tags = {}
                for pair in line.strip().split('\x01'):
                    if '=' in pair:
                        tag, value = pair.split('=', 1)
                        tags[tag] = value
                yield tags

# Usage
for msg in stream_fix_log('fix.log'):
    if msg.get('35') == '8':  # ExecutionReport
        print(msg.get('11'), msg.get('55'))
```

**Why it works:** The generator yields messages one at a time. Memory usage is constant regardless of log size. The `with open` context manager auto-closes the file.

---

### Q7. Parse SOH FIX into dicts
**Interviewer signal:** Can you handle FIX protocol basics?

**Problem:** Write a robust function that parses a SOH-delimited FIX line into a dict, handling edge cases (empty lines, missing fields, fields with `=` in the value).

**Answer:**
```python
def parse_fix_line(line):
    """Parse SOH-delimited FIX line into dict of tag->value."""
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)  # split only on first =
            tags[tag] = value
    return tags

# Test cases
line1 = '8=FIX.4.2\x0135=D\x0111=ORD001\x0155=AAPL\x0110=123\x01'
print(parse_fix_line(line1))  # {'8': 'FIX.4.2', '35': 'D', '11': 'ORD001', ...}

line2 = '8=FIX.4.2\x0158=Error: Price=invalid\x0110=999\x01'
print(parse_fix_line(line2))  # {'8': 'FIX.4.2', '58': 'Error: Price=invalid', ...}

line3 = ''
print(parse_fix_line(line3))  # {}
```

**Why it works:** `split('=', 1)` splits only on the first `=`, so values containing `=` are preserved. The `if '=' in pair` check skips malformed fields.

---

### Q8. Timezone-convert exchange timestamps to UTC
**Interviewer signal:** Do you handle timezones correctly?

**Problem:** Given a list of timestamps in US Eastern time (market hours), convert each to UTC and print both.

**Answer:**
```python
import pytz
from datetime import datetime

eastern = pytz.timezone('America/New_York')
utc = pytz.UTC

timestamps_et = [
    '2026-08-03 09:30:00',  # Market open
    '2026-08-03 12:00:00',  # Midday
    '2026-08-03 16:00:00',  # Market close
]

print('Eastern -> UTC:')
for ts_str in timestamps_et:
    local_dt = datetime.strptime(ts_str, '%Y-%m-%d %H:%M:%S')
    eastern_dt = eastern.localize(local_dt)
    utc_dt = eastern_dt.astimezone(utc)
    print(f'  {ts_str} ET -> {utc_dt.strftime("%Y-%m-%d %H:%M:%S")} UTC')
```

**Why it works:** `localize()` attaches the Eastern timezone to a naive datetime. `astimezone(utc)` converts to UTC, handling DST automatically.

---

### Q9. Find orders with no ACK within 2s
**Interviewer signal:** Can you track order lifecycle timing?

**Problem:** Parse `fix.log` for NewOrderSingle (35=D) and ExecutionReport ACKs (35=8, 150=0). Alert if an order gets no ACK within 2 seconds of send time.

**Answer:**
```python
from datetime import datetime, timedelta

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

def parse_timestamp(ts):
    return datetime.strptime(ts, '%Y%m%d-%H:%M:%S.%f')

orders = {}  # ClOrdID -> send time
acked = set()
threshold = timedelta(seconds=2)

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        msg_type = msg.get('35')
        clordid = msg.get('11')
        timestamp = parse_timestamp(msg.get('52', '19700101-00:00:00.000'))
        
        if msg_type == 'D' and clordid:  # NewOrderSingle
            orders[clordid] = timestamp
        elif msg_type == '8' and msg.get('150') == '0' and clordid:  # ACK
            acked.add(clordid)

print('Orders with no ACK within 2s:')
for clordid, send_time in orders.items():
    if clordid not in acked:
        print(f'  ALERT: {clordid} sent at {send_time}, no ACK')
```

**Why it works:** We track send time for each order, and mark orders that receive an ACK (ExecType=0). Orders not in the acked set are flagged.

---

### Q10. Dedupe fills by ExecID
**Interviewer signal:** Can you handle duplicate messages in a FIX log?

**Problem:** Parse `fix.log` for ExecutionReports and dedupe by ExecID (tag 17). Print unique fill count and list any duplicates.

**Answer:**
```python
def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

seen_execids = set()
unique_fills = []
duplicates = []

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if msg.get('35') == '8':  # ExecutionReport
            exec_id = msg.get('17')
            if exec_id:
                if exec_id in seen_execids:
                    duplicates.append(exec_id)
                else:
                    seen_execids.add(exec_id)
                    unique_fills.append(msg)

print(f'Unique fills: {len(unique_fills)}')
print(f'Duplicates: {len(duplicates)}')
if duplicates:
    print(f'  Duplicate ExecIDs: {duplicates[:10]}')
```

**Why it works:** We use a set to track seen ExecIDs. If we see an ExecID twice, we count it as a duplicate but don't add it to `unique_fills`.

---

### Q11. Top-N symbols by traded notional
**Interviewer signal:** Can you aggregate and rank?

**Problem:** Load `oms_fills.csv`, compute notional (LastPx × LastQty) per symbol, and print the top 3 symbols by total notional.

**Answer:**
```python
import csv
from collections import defaultdict

notional_by_symbol = defaultdict(float)

with open('oms_fills.csv') as f:
    for row in csv.DictReader(f):
        symbol = row['Symbol']
        notional = float(row['LastPx']) * int(row['LastQty'])
        notional_by_symbol[symbol] += notional

top_symbols = sorted(notional_by_symbol.items(), key=lambda x: x[1], reverse=True)[:3]

print('Top 3 symbols by notional:')
for symbol, notional in top_symbols:
    print(f'  {symbol}: ${notional:,.2f}')
```

**Why it works:** We aggregate notional per symbol using `defaultdict(float)`, then sort by notional descending and take the top 3 with slice `[:3]`.

---

### Q12. Rolling position rollup
**Interviewer signal:** Do you understand cumulative sums and Buy/Sell side logic?

**Problem:** Load `oms_fills.csv` and compute running position per symbol (Buy=+, Sell=-). Print position after each fill.

**Answer:**
```python
import csv
from collections import defaultdict

positions = defaultdict(int)

with open('oms_fills.csv') as f:
    for row in csv.DictReader(f):
        symbol = row['Symbol']
        side = row['Side']  # 1=Buy, 2=Sell
        qty = int(row['LastQty'])
        
        if side == '1':
            positions[symbol] += qty
        else:
            positions[symbol] -= qty
        
        print(f'{row["ExecID"]}: {symbol} {side} {qty} -> Position={positions[symbol]:+d}')

print('\nFinal positions:')
for symbol, pos in sorted(positions.items()):
    print(f'  {symbol}: {pos:+d}')
```

**Why it works:** We track cumulative position per symbol. Side 1 (Buy) adds to position, Side 2 (Sell) subtracts. The `:+d` format prints sign (`+100` or `-50`).

---

### Q13. Retry-with-backoff wrapper for a flaky broker API
**Interviewer signal:** Can you abstract cross-cutting concerns with decorators?

**Problem:** Write a decorator that retries a function up to 3 times with exponential backoff (1s, 2s, 4s) if it raises an exception.

**Answer:**
```python
import time
from functools import wraps

def retry_with_backoff(max_attempts=3, base_delay=1):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    delay = base_delay * (2 ** (attempt - 1))
                    print(f'Attempt {attempt} failed: {e}. Retrying in {delay}s...')
                    time.sleep(delay)
        return wrapper
    return decorator

# Usage
@retry_with_backoff(max_attempts=3, base_delay=1)
def fetch_broker_fills(session_id):
    import requests
    r = requests.get(f'http://broker/api/fills/{session_id}')
    r.raise_for_status()
    return r.json()

# Test
fills = fetch_broker_fills('SID123')
```

**Why it works:** The decorator wraps the function in a retry loop. Delay doubles each attempt (1s, 2s, 4s). `@wraps(func)` preserves the original function's metadata.

---

### Q14. Tail -F equivalent in Python
**Interviewer signal:** Can you implement real-time log monitoring?

**Problem:** Write a script that tails a log file like `tail -F` (follows the file even after rotation). Print each new line to stdout.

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
                print(line.strip())
            else:
                # Check for file rotation
                try:
                    new_inode = os.stat(path).st_ino
                    if new_inode != inode:
                        print('[File rotated, reopening...]')
                        f.close()
                        f = open(path)
                        inode = new_inode
                except FileNotFoundError:
                    pass  # file deleted, wait for new one
                time.sleep(0.1)

# Usage
tail_log('session.log')
```

**Why it works:** We seek to the end, then poll for new lines. If the inode changes, the file was rotated — we reopen it. This mirrors `tail -F` behavior.

---

### Q15. Argparse CLI that filters a FIX log by ClOrdID
**Interviewer signal:** Can you build user-friendly CLI tools?

**Problem:** Write a script that takes `--log-file` and `--clordid` arguments, filters the log for messages matching that ClOrdID, and prints them.

**Answer:**
```python
import argparse

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

def main():
    parser = argparse.ArgumentParser(description='Filter FIX log by ClOrdID')
    parser.add_argument('--log-file', required=True, help='Path to FIX log')
    parser.add_argument('--clordid', required=True, help='ClOrdID to filter')
    args = parser.parse_args()
    
    count = 0
    with open(args.log_file) as f:
        for line in f:
            msg = parse_fix_line(line)
            if msg.get('11') == args.clordid:
                print(line.strip())
                count += 1
    
    print(f'\nFound {count} messages for ClOrdID={args.clordid}')

if __name__ == '__main__':
    main()
```

**Usage:**
```bash
python filter_fix.py --log-file fix.log --clordid ORD001
```

**Why it works:** We use `argparse` to parse command-line arguments, then filter the log for messages where tag 11 (ClOrdID) matches the argument.

---
