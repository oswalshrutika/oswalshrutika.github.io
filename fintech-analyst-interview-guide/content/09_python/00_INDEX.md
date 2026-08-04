# 09 — Python Scripting for Trading Support

**Audience:** Technical Analyst / Production Support / Trading Systems Support (~5 years experience) at an investment bank / trading firm supporting a vendor OMS (FlexTrade-style order management + FIX connectivity + US market flows).

## Contents

| # | File | Purpose |
|---|------|---------|
| 00 | `00_INDEX.md` | This file — overview, must-know snippets, interviewer signals |
| 01 | `01_comprehensive.md` | 45+ questions — language core, data handling, FIX/OMS scenarios |
| 02 | `02_focused.md` | Top ~30 highest-likelihood questions, tighter answers |
| 03 | `03_quick_hit.md` | 25 quick-hit Q&A (phone-screen style, sub-30s answers) |
| 05 | `05_red_flags.md` | 12 red flags — what NOT to say |
| 06 | `06_mock_interview.md` | 3 full mock interviews with follow-up probes |
| 07 | `07_exercises.md` | 15 hands-on exercises with solutions |

## How to use this pack

1. **Start with the function-recall cheat sheet below** — make sure you can write these snippets from memory.
2. **Read `01_comprehensive.md` first** — it builds the foundation (language core → data handling → trading scenarios).
3. **Drill `03_quick_hit.md`** for phone screens — practice answering each in under 30 seconds.
4. **Review `05_red_flags.md`** before any interview — know what NOT to say.
5. **Work through `07_exercises.md`** hands-on — actually run the code, tweak inputs, break it.
6. **Use `06_mock_interview.md`** for live-coding practice — read the interviewer's line, answer aloud, then compare.
7. **Day-before-interview:** skim `02_focused.md` for the top 30, review the red flags, and run 3-5 exercises from memory.

## Function/idiom-recall priority

Must-know snippets for trading/OMS support (write these from memory):

```python
# 1. Parse SOH-delimited FIX message
tags = dict(pair.split('=') for pair in line.strip().split('\x01') if '=' in pair)
msg_type = tags.get('35')

# 2. Read CSV with headers
import csv
with open('fills.csv') as f:
    for row in csv.DictReader(f):
        print(row['ClOrdID'], row['LastQty'])

# 3. Count occurrences (ExecType frequencies)
from collections import Counter
exec_types = Counter(msg['150'] for msg in messages if '150' in msg)

# 4. Group by key (fills per symbol)
from collections import defaultdict
fills_by_symbol = defaultdict(list)
for fill in fills:
    fills_by_symbol[fill['Symbol']].append(fill)

# 5. VWAP calculation
total_value = sum(float(f['LastPx']) * int(f['LastQty']) for f in fills)
total_qty = sum(int(f['LastQty']) for f in fills)
vwap = total_value / total_qty if total_qty > 0 else 0

# 6. Parse timestamp (FIX SendingTime 52=YYYYMMDD-HH:MM:SS.sss)
from datetime import datetime
dt = datetime.strptime(tags['52'], '%Y%m%d-%H:%M:%S.%f')

# 7. Timezone conversion (exchange local → UTC)
import pytz
eastern = pytz.timezone('America/New_York')
utc_dt = eastern.localize(local_dt).astimezone(pytz.UTC)

# 8. Stream huge log with generator (don't load all into memory)
def stream_fix_log(path):
    with open(path) as f:
        for line in f:
            if '35=' in line:
                yield parse_fix_line(line)

# 9. Subprocess safely (avoid shell injection)
import subprocess
result = subprocess.run(['grep', 'ClOrdID=ABC', 'fix.log'], capture_output=True, text=True)

# 10. Context manager for files
with open('output.txt', 'w') as f:
    f.write('data\n')  # auto-closes even on exception

# 11. Logging (not print)
import logging
logging.basicConfig(level=logging.INFO, format='%(asctime)s %(levelname)s %(message)s')
logging.info('Reconciliation complete: %d breaks', break_count)

# 12. JSON read/write
import json
with open('config.json') as f:
    config = json.load(f)

# 13. Try/except for robustness
try:
    fills = fetch_broker_fills(session_id)
except requests.HTTPError as e:
    logging.error('Broker API error: %s', e)
    sys.exit(1)

# 14. Argparse for CLI tools
import argparse
parser = argparse.ArgumentParser(description='Reconcile fills')
parser.add_argument('--date', required=True, help='YYYYMMDD')
args = parser.parse_args()

# 15. List comprehension with filter
acked_orders = [o for o in orders if o['OrdStatus'] == '0']
```

## Interviewer-signal cheat sheet

| They ask about... | They actually want to know... |
|-------------------|------------------------------|
| "How would you parse this FIX log?" | Can you handle SOH delimiters, deal with huge files (generator), extract tags? |
| "Calculate VWAP from these fills" | Do you understand weighted averages, float precision, division-by-zero edge cases? |
| "This reconciliation script is slow" | Do you know pandas vs dict, generators, file streaming, profiling? |
| "How do you handle timezones?" | Do you use `pytz`/`zoneinfo`, store UTC, understand exchange local vs UTC? |
| "What's the difference between a list and a generator?" | Do you understand memory trade-offs for large datasets (logs, fills)? |
| "Mutable default argument" | Classic Python gotcha — do you know `def foo(x=[]):` is shared across calls? |
| "Threading vs multiprocessing" | Do you understand the GIL — threads for I/O, processes for CPU? |
| "How do you test this?" | Do you use `unittest`/`pytest`, mock external dependencies (FIX feed, broker API)? |
| "How would you deploy this script?" | Do you know venv, `requirements.txt`, cron/systemd, logging, error handling? |
| "Walk me through debugging" | Do you add logging, reproduce locally, check inputs/outputs, use pdb? |
