# Bash — Red Flags (What NOT to Say)

### 1. "I don't quote variables — it works fine in my tests."
**Why it's wrong:** Unquoted variables undergo word-splitting and globbing. Works in test with simple values, breaks in production with spaces or special characters. `rm -rf $DIR/*` with unset `$DIR` becomes `rm -rf /*` (filesystem deletion).

**What to say instead:** "I always quote variables (`"$var"`) to prevent word-splitting and globbing. I use `${var:?message}` for required variables and combine with `set -u` to catch undefined variable references."

---

### 2. "`set -e` catches every error, so I don't need explicit checks."
**Why it's wrong:** `set -e` has gotchas: doesn't catch failures in the middle of pipes (without `pipefail`), doesn't trigger in conditionals (`if cmd; then`), and some commands like `grep` return nonzero for no-match (not an error). Relying solely on `set -e` creates blind spots.

**What to say instead:** "I use `set -euo pipefail` as a baseline, but I still use explicit checks (`if ! cmd; then`) for expected failures like `grep -q` returning 1 (no match). I understand `set -e`'s limitations and combine it with manual error handling."

---

### 3. "I use `cat file | grep pattern` all the time."
**Why it's wrong:** Useless use of `cat` — creates an extra process and pipe. `grep pattern file` is simpler, faster, and idiomatic.

**What to say instead:** "I use `grep pattern file` directly instead of `cat | grep`. I only use pipes when the input is from a command that doesn't accept file arguments, or when I'm chaining multiple transformations."

---

### 4. "I parse `ls` output in a loop to process files."
**Why it's wrong:** `ls` output is formatted for humans, not machines — breaks on filenames with spaces, newlines, or special characters. `for file in $(ls); do` is fragile.

**What to say instead:** "I use globs or `find` for file iteration: `for file in /var/log/oms/*.log; do` or `find /var/log/oms -name '*.log' -print0 | xargs -0`. Never parse `ls` output."

---

### 5. "Cron uses my login PATH, so I don't need to set it."
**Why it's wrong:** Cron runs with minimal environment (`PATH=/usr/bin:/bin`), not your shell profile. Scripts that work interactively fail in cron because commands aren't found.

**What to say instead:** "Cron has a minimal environment. I always set `PATH` explicitly at the top of cron scripts and use absolute paths for commands. I test cron scripts with `env -i PATH=/usr/bin:/bin bash -c './script.sh'`."

---

### 6. "I run cleanup with `rm -rf $DIR/` — it's simple."
**Why it's wrong:** If `$DIR` is unset or typo'd, this expands to `rm -rf /` (deletes entire filesystem if run as root). No guard against catastrophic failure.

**What to say instead:** "I use `${DIR:?ERROR: DIR not set}` to exit if unset, validate the path (`[[ -d "$DIR" ]]`), and sanity-check it contains `/log/` or similar. I always test destructive commands with `echo` or `-print` first."

---

### 7. "Backticks are fine for command substitution — `cmd`."
**Why it's wrong:** Backticks are legacy syntax, don't nest well, and are harder to read. `$(cmd)` is modern, nests cleanly, and is preferred in all style guides.

**What to say instead:** "I use `$(cmd)` for command substitution, never backticks. `$(...)` nests cleanly and is the modern standard."

---

### 8. "I use `[ $var == value ]` — it's POSIX and portable."
**Why it's wrong:** Unquoted `$var` undergoes word-splitting. If `var` is unset or contains spaces, the test breaks. `[[ ]]` is safer and more powerful.

**What to say instead:** "I use `[[ "$var" == value ]]` in bash scripts — it's safer (no word-splitting), supports `&&`/`||`, and allows regex matching with `=~`. I only use `[ ]` if the script must run in pure POSIX `sh`."

---

### 9. "I don't use `shellcheck` — I test my scripts manually."
**Why it's wrong:** Manual testing misses common bugs (quoting, undefined vars, deprecated syntax). `shellcheck` catches these in seconds. Skipping static analysis is like skipping a compiler.

**What to say instead:** "I run `shellcheck` on every script before committing — it catches quoting errors, unused variables, and POSIX compliance issues. I integrate it into CI/CD pipelines to enforce quality."

---

### 10. "I use `$$` for unique temp filenames — `/tmp/myfile.$$`."
**Why it's wrong:** `$$` (PID) is predictable and creates race conditions — another script might use the same filename. Not atomic.

**What to say instead:** "I use `mktemp` for temp files — it's atomic and collision-free. `TMPFILE=$(mktemp)` creates a unique file, and I use `trap 'rm -f "$TMPFILE"' EXIT` for cleanup."

---

### 11. "I don't need `flock` for cron jobs — they won't overlap."
**Why it's wrong:** Long-running jobs can overlap if the previous run hasn't finished. This causes resource contention, duplicate work, or data corruption.

**What to say instead:** "I use `flock` to enforce single-instance execution for cron jobs: `exec 200>/var/lock/script.lock; flock -n 200 || exit 1`. This prevents overlaps and ensures only one instance runs at a time."

---

### 12. "I use `set -e` so I don't need to check return codes."
**Why it's wrong:** Some commands return nonzero for non-error conditions (e.g., `grep -q` returns 1 if no match). `set -e` exits the script, but you may want to handle this gracefully. Also, `set -e` doesn't catch failures in command substitution or the middle of pipes (without `pipefail`).

**What to say instead:** "I use `set -euo pipefail` for baseline safety, but I explicitly check return codes for commands where nonzero is expected: `if ! grep -q pattern file; then echo 'Not found'; fi`. I know when `set -e` applies and when it doesn't."

---
