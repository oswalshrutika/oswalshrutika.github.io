# Python — Red Flags (What NOT to Say)

**Audience:** Technical Analyst / Production Support / Trading Systems Support. These are the wrong things candidates say that immediately signal weak Python skills.

---

### 1. "I'd load the whole 40GB log into a list to process it"
**Why it's wrong:** This will cause out-of-memory errors. Large files must be streamed line-by-line using file iteration or generators.

**What to say instead:** "I'd stream the log line-by-line using a generator or file iteration to keep memory usage constant, regardless of log size."

---

### 2. "Pandas is always faster than pure Python"
**Why it's wrong:** Pandas has overhead. For simple tasks (single-pass counting, filtering), dict/list operations are faster and use less memory. Pandas shines for complex aggregations, joins, and multi-column operations.

**What to say instead:** "I'd use pandas for complex multi-column aggregations and joins. For simple single-pass tasks like counting or filtering, native dict/list operations are faster and lighter."

---

### 3. "I'd use `os.system()` to call grep with string formatting"
**Why it's wrong:** `os.system()` is deprecated and string formatting creates shell injection vulnerabilities. User input could contain `; rm -rf /`.

**What to say instead:** "I'd use `subprocess.run()` with a list of arguments to avoid shell injection, or `shlex.quote()` if I must use a shell."

---

### 4. "Threading makes Python CPU-intensive code run faster"
**Why it's wrong:** The GIL prevents multiple threads from executing Python bytecode simultaneously. Threading only helps with I/O-bound tasks. CPU-bound tasks need multiprocessing.

**What to say instead:** "Threading is for I/O-bound tasks like network calls. For CPU-bound tasks like parsing huge logs, I'd use multiprocessing to bypass the GIL."

---

### 5. "Mutable default arguments are fine, I just need to be careful"
**Why it's wrong:** Mutable defaults (list, dict) are shared across all calls to the function. This causes subtle bugs that are hard to debug. There's no valid use case — always use `None`.

**What to say instead:** "I always use `None` as the default and construct the mutable object inside the function. Mutable defaults are a well-known Python gotcha."

---

### 6. "I'd use `try/except Exception: pass` to handle errors"
**Why it's wrong:** This silently swallows all exceptions, including bugs, KeyboardInterrupt, and SystemExit. You lose visibility into what's failing.

**What to say instead:** "I'd catch specific exceptions (FileNotFoundError, HTTPError) and log them. I'd never catch Exception without logging or re-raising."

---

### 7. "I'd compare floating-point prices with `==`"
**Why it's wrong:** Floating-point arithmetic is imprecise (`0.1 + 0.2 != 0.3`). Direct equality checks fail. Financial calculations need `decimal.Decimal` or tolerance-based comparison.

**What to say instead:** "I'd use `decimal.Decimal` for exact financial calculations, or `math.isclose()` for tolerance-based float comparison."

---

### 8. "I'd store timestamps as strings in the format '2026-08-03 14:32:15 EDT'"
**Why it's wrong:** String timestamps can't be compared, sorted, or converted reliably. Timezone abbreviations (EDT, EST) are ambiguous. DST transitions break logic.

**What to say instead:** "I'd store timestamps as timezone-aware `datetime` objects in UTC, and use `pytz`/`zoneinfo` for conversions. I'd never store timezone abbreviations."

---

### 9. "I'd use `print()` for logging in production scripts"
**Why it's wrong:** `print()` has no timestamps, log levels, or rotation. You lose visibility into when events happened and can't filter by severity. Output isn't structured.

**What to say instead:** "I'd use the `logging` module with levels (INFO, WARNING, ERROR), timestamps, and file handlers. I'd never use `print()` in production."

---

### 10. "I'd read the entire CSV into memory, then filter it"
**Why it's wrong:** If the CSV is large (millions of fills), this wastes memory and time. You should filter during the read pass, not after.

**What to say instead:** "I'd filter rows while reading with `csv.DictReader` in a single pass, or use pandas with `chunksize` for very large files."

---

### 11. "I'd manually track timezone offsets (UTC-4 for Eastern, UTC-5 for EST)"
**Why it's wrong:** DST transitions change offsets twice a year. Hardcoding offsets breaks during transitions. You need a timezone library that handles DST rules.

**What to say instead:** "I'd use `pytz` or `zoneinfo` to handle timezone conversions and DST transitions automatically. I'd never hardcode offsets."

---

### 12. "I'd store API keys and passwords in the script or commit them to git"
**Why it's wrong:** This exposes credentials in version control history (even if deleted later) and on any machine that clones the repo. Credentials should be externalized.

**What to say instead:** "I'd store credentials in environment variables or a secrets manager (AWS Secrets Manager, Vault), and never commit them to git. I'd use `.env` files with `python-dotenv` for local dev, and add `.env` to `.gitignore`."

---
