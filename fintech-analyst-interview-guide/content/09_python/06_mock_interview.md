# Python — Mock Interview

**Audience:** Technical Analyst / Production Support / Trading Systems Support. Three full interviewer↔candidate dialogues for live-coding and design discussions.

---

## Scenario 1: Live-code "Parse FIX log and summarize fills per symbol"

**Interviewer:** We have a FIX log file with ExecutionReports. Each line is SOH-delimited. I want you to parse the log and print the total filled quantity per symbol. How would you approach this?

**Candidate:** I'd stream the log line-by-line to handle large files, parse each line into a dict of FIX tags, filter for ExecutionReport messages (tag 35=8), extract the Symbol (tag 55) and LastQty (tag 32), then aggregate by symbol. I'll use `collections.defaultdict` to group quantities.

**Interviewer:** Good. Can you write the code?

**Candidate:**
```python
from collections import defaultdict

def parse_fix_line(line):
    tags = {}
    for pair in line.strip().split('\x01'):
        if '=' in pair:
            tag, value = pair.split('=', 1)
            tags[tag] = value
    return tags

qty_by_symbol = defaultdict(int)

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if msg.get('35') == '8':  # ExecutionReport
            symbol = msg.get('55')
            last_qty = msg.get('32')
            if symbol and last_qty:
                qty_by_symbol[symbol] += int(last_qty)

print('Total filled qty per symbol:')
for symbol, qty in sorted(qty_by_symbol.items()):
    print(f'  {symbol}: {qty:,}')
```

**Interviewer:** Nice. What if the log has 50 million lines — will this scale?

**Candidate:** Yes. I'm streaming line-by-line, so memory usage is constant regardless of log size. The dict will grow with the number of unique symbols, but that's typically small (hundreds to thousands). If symbols are in the millions, I'd write incremental results to disk or use a database.

**Interviewer:** What if some lines are malformed — missing tags or no `=` separator?

**Candidate:** The `if '=' in pair` check in `parse_fix_line` skips malformed fields. If an entire line is garbage, `msg.get('35')` returns `None` and it's filtered out. For production, I'd add logging to track malformed line counts.

**Interviewer:** Good. One more thing — how would you compute VWAP per symbol instead of just total quantity?

**Candidate:** I'd track both total notional (price × qty) and total qty per symbol, then divide at the end:
```python
from collections import defaultdict

notional_by_symbol = defaultdict(float)
qty_by_symbol = defaultdict(int)

with open('fix.log') as f:
    for line in f:
        msg = parse_fix_line(line)
        if msg.get('35') == '8':
            symbol = msg.get('55')
            last_qty = int(msg.get('32', 0))
            last_px = float(msg.get('31', 0))  # tag 31 = LastPx
            if symbol and last_qty > 0:
                qty_by_symbol[symbol] += last_qty
                notional_by_symbol[symbol] += last_px * last_qty

for symbol in sorted(qty_by_symbol):
    vwap = notional_by_symbol[symbol] / qty_by_symbol[symbol]
    print(f'{symbol}: VWAP={vwap:.2f}, Qty={qty_by_symbol[symbol]:,}')
```

**Interviewer:** Perfect. That's what I was looking for.

---

## Scenario 2: Debugging "Reconciliation script double-counts fills"

**Interviewer:** Our reconciliation script compares OMS fills vs. broker drop-copy. Last night it reported 200 breaks, but when we manually checked, there were only 100. It looks like some fills are being counted twice. Walk me through how you'd debug this.

**Candidate:** First question — are we deduping by a unique key like ExecID, or are we comparing raw row counts?

**Interviewer:** We load both CSVs into lists of dicts keyed by ExecID, then compute set differences.

**Candidate:** Got it. So the double-counting could come from:
1. Duplicate ExecIDs in one or both input files (broker sends the same fill twice).
2. We're not normalizing IDs (whitespace, case differences) before comparing.
3. Logic error in how we're computing breaks (counting the same break twice).

I'd start by checking for duplicates in the input files:
```python
import csv

def check_duplicates(path, id_col):
    ids = []
    with open(path) as f:
        for row in csv.DictReader(f):
            ids.append(row[id_col].strip().upper())
    
    dupes = [id for id in set(ids) if ids.count(id) > 1]
    if dupes:
        print(f'{path} has {len(dupes)} duplicate IDs: {dupes[:5]}')
    return len(ids), len(set(ids))

total, unique = check_duplicates('oms_fills.csv', 'ExecID')
print(f'OMS: {total} rows, {unique} unique ExecIDs')

total, unique = check_duplicates('broker_dropcopy.csv', 'ExecID')
print(f'Broker: {total} rows, {unique} unique ExecIDs')
```

**Interviewer:** Good. Let's say you find that `broker_dropcopy.csv` has 10 duplicate ExecIDs. How do you fix the reconciliation script?

**Candidate:** I'd dedupe while loading:
```python
def load_fills_deduped(path, id_col):
    fills = {}
    dupes = 0
    with open(path) as f:
        for row in csv.DictReader(f):
            exec_id = row[id_col].strip().upper()
            if exec_id in fills:
                dupes += 1
            else:
                fills[exec_id] = row
    if dupes > 0:
        logging.warning('%s: skipped %d duplicate ExecIDs', path, dupes)
    return fills
```
This ensures each ExecID appears once in the comparison.

**Interviewer:** What if the duplicates are legitimate — same ExecID but different quantities (a correction)?

**Candidate:** Then ExecID alone isn't a unique key. I'd need to check if there's a version number or timestamp. If the broker sends corrections, I'd take the latest record by timestamp, or sum quantities if they're additive. I'd clarify the business logic with the broker contact before assuming.

**Interviewer:** Fair. Last question — how would you ensure this doesn't happen again?

**Candidate:** I'd add validation to the script:
1. Log duplicate counts in each input file.
2. Add an assertion that `len(oms_fills) + len(broker_fills) - len(common) == len(breaks)` (basic set algebra).
3. Write a unit test with known duplicate data to verify deduping works.
4. Add monitoring — alert if break count changes by >20% day-over-day (anomaly detection).

**Interviewer:** Excellent. That's thorough.

---

## Scenario 3: Design "Page when a FIX session goes quiet"

**Interviewer:** We need a monitoring script that pages the on-call team if a FIX session stops receiving messages. The session normally gets 10-20 messages per second during market hours. How would you design this?

**Candidate:** I'd tail the FIX session log in real-time, track the timestamp of the last message received, and alert if no message arrives within a threshold (say, 30 seconds). Key design points:
1. **Tail the log** — use file seek to jump to the end, then poll for new lines.
2. **Parse timestamps** — extract `SendingTime` (tag 52) from each message.
3. **Track last message time** — update a variable with each new message.
4. **Alert logic** — in a loop, check if `now - last_message_time > threshold`.
5. **Market hours only** — don't alert outside trading hours (9:30-16:00 ET).
6. **Cooldown** — after paging, don't re-page for N minutes to avoid spam.

**Interviewer:** Can you sketch the code structure?

**Candidate:**
```python
import time
from datetime import datetime, timedelta
import pytz

def is_market_hours():
    eastern = pytz.timezone('America/New_York')
    now_et = datetime.now(eastern)
    market_start = now_et.replace(hour=9, minute=30, second=0)
    market_end = now_et.replace(hour=16, minute=0, second=0)
    return market_start <= now_et <= market_end

def tail_log(path):
    with open(path) as f:
        f.seek(0, 2)  # jump to end
        while True:
            line = f.readline()
            if line:
                yield line.strip()
            else:
                time.sleep(0.1)

def parse_fix_timestamp(tags):
    if '52' in tags:
        return datetime.strptime(tags['52'], '%Y%m%d-%H:%M:%S.%f')
    return None

def send_page(message):
    # PagerDuty API or email
    print(f'PAGING: {message}')

last_message_time = datetime.now()
threshold = timedelta(seconds=30)
last_page_time = None
page_cooldown = timedelta(minutes=5)

for line in tail_log('session.log'):
    tags = parse_fix_line(line)
    ts = parse_fix_timestamp(tags)
    if ts:
        last_message_time = datetime.now()
    
    # Check for silence
    if is_market_hours():
        silence_duration = datetime.now() - last_message_time
        if silence_duration > threshold:
            # Check cooldown
            if last_page_time is None or (datetime.now() - last_page_time) > page_cooldown:
                send_page(f'FIX session silent for {silence_duration.seconds}s')
                last_page_time = datetime.now()
```

**Interviewer:** Good structure. What if the log file rotates while your script is running?

**Candidate:** I'd detect file rotation by checking if the inode changed:
```python
import os

inode = os.stat(path).st_ino
while True:
    line = f.readline()
    if not line:
        try:
            new_inode = os.stat(path).st_ino
            if new_inode != inode:
                f.close()
                f = open(path)
                f.seek(0)
                inode = new_inode
        except FileNotFoundError:
            pass  # wait for new log
        time.sleep(0.1)
```

**Interviewer:** What about false positives — the session is up but just slow?

**Candidate:** I'd tune the threshold based on observed traffic patterns. I could also check for heartbeats (tag 35=0) — if we're getting heartbeats but no business messages, that's a different alert (session up but no flow). I'd log metrics (message rate, time since last message) to a monitoring system (Grafana) for visibility.

**Interviewer:** How would you test this before deploying?

**Candidate:** I'd write a test harness that writes fake FIX messages to a log file at controlled intervals, then run the monitor script and verify:
1. No alerts when messages arrive regularly.
2. Alert triggers after 30s silence.
3. Cooldown prevents re-paging within 5 minutes.
4. No alerts outside market hours.
5. Handles log rotation gracefully.

I'd also test manually by tailing a real session log in dev for a few hours.

**Interviewer:** Perfect. That's exactly the level of rigor we need.

---
