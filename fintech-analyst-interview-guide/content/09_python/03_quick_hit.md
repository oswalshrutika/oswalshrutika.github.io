# Python — Quick-Hit (25 Q&A)

**Audience:** Technical Analyst / Production Support / Trading Systems Support. Phone-screen style, sub-30-second answers.

---

### Q1. What's the mutable default argument bug?
**Answer:**
Mutable defaults (list, dict) are shared across calls. Always use `None` and construct inside:
```python
def foo(x, items=None):
    if items is None:
        items = []
```

---

### Q2. `is` vs. `==`?
**Answer:**
`==` tests value equality. `is` tests object identity. Use `is` only for `None`, `True`, `False`.

---

### Q3. What's the GIL?
**Answer:**
Global Interpreter Lock prevents multiple threads from executing Python bytecode simultaneously. Use threading for I/O, multiprocessing for CPU tasks.

---

### Q4. When would you use a generator over a list?
**Answer:**
When dealing with large datasets that don't fit in memory (e.g., 10GB FIX log). Generators yield items one at a time.

---

### Q5. What's a context manager?
**Answer:**
Ensures cleanup (file close, lock release) even if an exception occurs. Use `with` for files, sockets, DB connections.

---

### Q6. How do you parse a SOH-delimited FIX message?
**Answer:**
```python
tags = dict(pair.split('=', 1) for pair in line.strip().split('\x01') if '=' in pair)
```

---

### Q7. How do you count item occurrences?
**Answer:**
```python
from collections import Counter
counts = Counter(items)
```

---

### Q8. How do you group items by a key?
**Answer:**
```python
from collections import defaultdict
grouped = defaultdict(list)
for item in items:
    grouped[item['key']].append(item)
```

---

### Q9. How do you compute VWAP?
**Answer:**
VWAP = (Σ price × qty) / Σ qty. Always check for division by zero.

---

### Q10. What does `*args` and `**kwargs` mean?
**Answer:**
`*args` captures positional arguments as a tuple. `**kwargs` captures keyword arguments as a dict.

---

### Q11. How do you avoid shell injection in subprocess?
**Answer:**
Use `subprocess.run` with a list of arguments, not a shell string:
```python
subprocess.run(['grep', pattern, logfile], capture_output=True)
```

---

### Q12. How do you stream a huge file line-by-line?
**Answer:**
Files are iterable — loop directly:
```python
with open('huge.log') as f:
    for line in f:  # streams, doesn't load all
        process(line)
```

---

### Q13. How do you parse a FIX timestamp?
**Answer:**
```python
from datetime import datetime
dt = datetime.strptime(tags['52'], '%Y%m%d-%H:%M:%S.%f')
```

---

### Q14. How do you convert exchange local time to UTC?
**Answer:**
```python
import pytz
eastern = pytz.timezone('America/New_York')
utc_dt = eastern.localize(local_dt).astimezone(pytz.UTC)
```

---

### Q15. How do you read a CSV with headers?
**Answer:**
```python
import csv
with open('file.csv') as f:
    for row in csv.DictReader(f):
        print(row['ColumnName'])
```

---

### Q16. How do you write a CSV from a list of dicts?
**Answer:**
```python
import csv
with open('out.csv', 'w', newline='') as f:
    writer = csv.DictWriter(f, fieldnames=['Col1', 'Col2'])
    writer.writeheader()
    writer.writerows(data)
```

---

### Q17. What's the difference between `logging` and `print`?
**Answer:**
`logging` provides levels (DEBUG/INFO/WARNING/ERROR), timestamps, formatting, and log rotation. Always use `logging` in production.

---

### Q18. How do you retry a flaky API call?
**Answer:**
Loop with exponential backoff:
```python
for attempt in range(1, 4):
    try:
        return requests.get(url).json()
    except:
        time.sleep(2 ** attempt)
```

---

### Q19. How do you ensure a script is idempotent?
**Answer:**
Write to temp file then rename (atomic). Timestamp outputs. Check for completion marker before running.

---

### Q20. How do you handle timezones correctly?
**Answer:**
Always store timestamps in UTC. Use `pytz` or `zoneinfo` to convert exchange local time to UTC.

---

### Q21. How do you dedupe fills by ExecID?
**Answer:**
```python
seen = set()
for fill in fills:
    if fill['ExecID'] not in seen:
        seen.add(fill['ExecID'])
        process(fill)
```

---

### Q22. How do you detect MsgSeqNum gaps?
**Answer:**
Track expected next seqnum. If actual != expected, log gap:
```python
if seqnum != expected:
    print(f'Gap: expected {expected}, got {seqnum}')
```

---

### Q23. How do you compute EOD positions from fills?
**Answer:**
Sum signed quantities (Buy = +, Sell = -) grouped by symbol.

---

### Q24. How do you mock an API in a test?
**Answer:**
```python
from unittest.mock import patch
@patch('requests.get')
def test_fetch(mock_get):
    mock_get.return_value.json.return_value = {'data': 'value'}
```

---

### Q25. How do you read environment variables?
**Answer:**
```python
import os
api_key = os.getenv('API_KEY')
```

---
