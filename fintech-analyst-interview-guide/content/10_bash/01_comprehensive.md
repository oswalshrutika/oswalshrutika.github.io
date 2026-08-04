# Bash — Comprehensive Q&A

### Q1. Why use `#!/usr/bin/env bash` instead of `#!/bin/bash`?
**Interviewer signal:** Do you understand portability and how interpreters are located?

**Answer:**
`#!/usr/bin/env bash` uses the `env` utility to find `bash` in the user's `$PATH`, making the script portable across systems where bash may be installed in different locations (`/bin/bash`, `/usr/local/bin/bash`, `/opt/homebrew/bin/bash` on macOS). `#!/bin/bash` hardcodes the path and fails if bash isn't at `/bin/bash`. On modern RHEL/Rocky systems bash is usually at `/bin/bash`, but `env` is the safer, more portable choice.

**Watch-outs:** `env` itself must be in `/usr/bin` (POSIX standard location). If you need a specific bash version or can't rely on `PATH`, hardcode `/bin/bash` and document the requirement.

---

### Q2. Explain `set -euo pipefail` — what does each flag do and why use it?
**Interviewer signal:** Do you write robust scripts or cargo-cult the header without understanding?

**Answer:**
```bash
set -euo pipefail
```
- **`-e`** (errexit): Exit immediately if any command exits with nonzero status. Prevents cascading failures. **Gotcha:** doesn't catch failures in the middle of a pipe (unless `pipefail` is set) or in conditionals (`if cmd; then`).
- **`-u`** (nounset): Treat unset variables as an error and exit. Catches typos like `$LOG_FIL` instead of `$LOG_FILE`. **Gotcha:** breaks `${var:-default}` idiom if `var` is deliberately unset; use `${var-default}` (no colon) to allow unset.
- **`-o pipefail`**: Return the exit code of the rightmost failing command in a pipe, not just the last command. Without this, `failing_command | grep foo` would return 0 if grep succeeds, masking the failure.

**Why use it:** Catches errors early, prevents silent failures, makes scripts fail fast and loudly. Essential for production automation.

---

### Q3. When would you NOT use `set -e`?
**Interviewer signal:** Do you understand `set -e`'s limitations and when to use explicit error handling?

**Answer:**
Avoid `set -e` or use `set +e` temporarily when:
1. **You expect commands to fail** and need to check the exit code manually (e.g., `grep -q` returns 1 if no match, which isn't an error).
   ```bash
   set +e
   grep -q "35=8" "$log"
   rc=$?
   set -e
   if [[ $rc -eq 0 ]]; then
     # handle match
   fi
   ```
2. **Complex error recovery** is needed — `set -e` makes it hard to distinguish error types.
3. **Interactive scripts** where user commands might fail benignly.

Prefer explicit checks (`if ! cmd; then`) over disabling `set -e` globally.

---

### Q4. What's the difference between `[[ ]]` and `[ ]`?
**Interviewer signal:** Do you know bash-specific vs POSIX-portable test constructs?

**Answer:**
- **`[[ ]]`** is a bash keyword (not POSIX-portable):
  - No word-splitting or globbing inside: `[[ -f $file ]]` works even if `file` has spaces (though quoting is still best practice).
  - Supports `&&`, `||`, `<`, `>`, regex `=~`, pattern matching `==`.
  - Safer and more expressive.
- **`[ ]`** is a POSIX-compliant command (alias for `test`):
  - Word-splitting and globbing apply; must quote: `[ -f "$file" ]`.
  - Use `-a` (and), `-o` (or) instead of `&&`, `||`.
  - More portable to `sh` shells.

**In trading scripts on RHEL/Rocky:** Always use `[[ ]]` for clarity and safety; all modern systems have bash. Use `[ ]` only if you must support pure POSIX `sh`.

---

### Q5. Why must you quote variables (`"$var"`)? Show a disaster scenario.
**Interviewer signal:** Do you understand word-splitting, globbing, and injection risks?

**Answer:**
Unquoted variables undergo word-splitting (split on `IFS` characters: space, tab, newline) and pathname expansion (globbing). This breaks scripts when variables contain spaces or glob characters.

**Disaster scenario:**
```bash
DIR=/var/log/oms/archive
rm -rf $DIR/*   # DANGER: if $DIR is unset or empty, this expands to "rm -rf /*"
```
If `DIR` is unset and `set -u` isn't enabled, `$DIR` expands to nothing, and `rm -rf /*` deletes the entire filesystem (requires root, but still catastrophic).

**Correct:**
```bash
DIR=${DIR:?ERROR: DIR not set}
[[ -d "$DIR" ]] || { echo "DIR does not exist" >&2; exit 1; }
rm -rf "${DIR:?}/"*
```
Always quote: `"$var"`, `"${var}"`, `"$@"`. Use `${var:?message}` to exit with an error if unset.

---

### Q6. What is `IFS` and why set it to `IFS=$'\n\t'` at the top of scripts?
**Interviewer signal:** Do you understand how bash tokenizes input?

**Answer:**
`IFS` (Internal Field Separator) controls how bash splits words. Default is space, tab, newline. This causes unquoted expansions to split on spaces, breaking filenames with spaces.

```bash
IFS=$'\n\t'
```
Resets IFS to newline + tab only, removing space. This makes it safer to iterate over filenames, though **quoting is still required**. Common pattern:
```bash
IFS=$'\n\t'
for file in $(ls); do  # BAD: never parse ls; this is an example
  echo "$file"
done
```
Better: use globs or `find` with `-print0`/`xargs -0`.

In practice, `IFS=$'\n\t'` is defensive hygiene at the top of scripts; it doesn't replace quoting.

---

### Q7. How do you handle default values for variables?
**Interviewer signal:** Do you know parameter expansion idioms?

**Answer:**
```bash
LOG_DIR=${LOG_DIR:-/var/log/oms}        # if unset or null, use default
SESSION=${SESSION-FIX01}                # if unset (but not if null), use default
OUTPUT=${OUTPUT:=/tmp/output.log}       # if unset or null, assign default to OUTPUT
NAME=${NAME:?ERROR: NAME required}      # if unset or null, exit with error message
BASENAME=${FILE##*/}                    # remove longest match from start (dirname/)
EXTENSION=${FILE##*.}                   # get extension
NOEXT=${FILE%.*}                        # remove shortest match from end (.ext)
REPLACED=${VAR//old/new}                # replace all 'old' with 'new'
```

Most common: `${var:-default}`. Use `:?` for required variables. Combine with `set -u` for safety.

---

### Q8. How do you pass and reference positional parameters?
**Interviewer signal:** Do you understand `$@` vs `$*` and quoting?

**Answer:**
```bash
$0    # script name
$1, $2, $3, ...   # positional parameters
$#    # count of positional parameters
"$@"  # expands to "$1" "$2" "$3" ... (preserves spaces within each argument)
"$*"  # expands to "$1 $2 $3 ..." (single string, joined by first char of IFS)
shift # discard $1, shift remaining args left
```

**Always use `"$@"`** when forwarding arguments:
```bash
#!/usr/bin/env bash
set -euo pipefail
if [[ $# -lt 2 ]]; then
  echo "Usage: $0 <session> <date>" >&2
  exit 2
fi
SESSION=$1
DATE=$2
shift 2
# remaining args in "$@"
```

---

### Q9. How do you parse command-line options with `getopts`?
**Interviewer signal:** Do you write user-friendly CLIs with proper option parsing?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  cat >&2 <<EOF
Usage: $0 -s SESSION -d DATE [-l LOGDIR] [-h]
  -s SESSION   FIX session ID
  -d DATE      Date (YYYYMMDD)
  -l LOGDIR    Log directory (default: /var/log/oms)
  -h           Show this help
EOF
}

SESSION=""
DATE=""
LOGDIR="/var/log/oms"

while getopts "s:d:l:h" opt; do
  case $opt in
    s) SESSION=$OPTARG ;;
    d) DATE=$OPTARG ;;
    l) LOGDIR=$OPTARG ;;
    h) usage; exit 0 ;;
    \?) usage; exit 2 ;;
  esac
done

if [[ -z "$SESSION" || -z "$DATE" ]]; then
  echo "ERROR: -s and -d required" >&2
  usage
  exit 2
fi

echo "Session=$SESSION Date=$DATE LogDir=$LOGDIR"
```
**`getopts` only handles short options (`-s`) not long (`--session`). For long options, use a `case` loop over `"$@"` or a library like `getopt` (GNU).**

---

### Q10. How do you define and call a function? How do you return a value?
**Interviewer signal:** Do you modularize scripts and understand function exit codes?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Function definition
check_heartbeat() {
  local log_file=$1
  local max_age_sec=${2:-300}  # default 5 minutes
  
  if [[ ! -f "$log_file" ]]; then
    echo "Heartbeat log missing" >&2
    return 1
  fi
  
  local last_hb
  last_hb=$(grep "35=0" "$log_file" | tail -1 | awk '{print $1}')
  local now
  now=$(date +%s)
  local age=$((now - last_hb))
  
  if [[ $age -gt $max_age_sec ]]; then
    echo "Heartbeat stale: ${age}s old" >&2
    return 1
  fi
  return 0
}

# Call
if check_heartbeat "/var/log/oms/FIX01.log" 600; then
  echo "Heartbeat OK"
else
  echo "Heartbeat STALE - restarting session" >&2
  # restart logic
fi
```
- **Use `local`** for function-scoped variables.
- **Return exit codes** (0-255): `return 0` for success, nonzero for failure.
- **To return a string**, use `echo` and capture: `result=$(my_function)`.

---

### Q11. How do you safely create and clean up temporary files?
**Interviewer signal:** Do you prevent temp-file collisions and leaks?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Create temp file
TMPFILE=$(mktemp /tmp/oms_report.XXXXXX) || {
  echo "ERROR: mktemp failed" >&2
  exit 1
}

# Register cleanup trap (runs on EXIT, even if script errors or is interrupted)
cleanup() {
  rm -f "$TMPFILE"
}
trap 'cleanup' EXIT

# Use temp file
grep "35=8" /var/log/oms/*.log > "$TMPFILE"
awk '{sum+=$10} END {print sum}' "$TMPFILE"

# cleanup runs automatically on exit
```
**For temp directories:** `mktemp -d`. **Never hardcode `/tmp/myfile.$$`** — use `mktemp` for atomic creation and unique names.

---

### Q12. What is `trap` and how do you use it for cleanup?
**Interviewer signal:** Do you handle errors and interrupts gracefully?

**Answer:**
`trap` registers a command to run when the script receives a signal or exits.

```bash
#!/usr/bin/env bash
set -euo pipefail

TMPDIR=$(mktemp -d)
LOCKFILE=/var/lock/eod_job.lock

cleanup() {
  echo "Cleaning up..." >&2
  rm -rf "$TMPDIR"
  rm -f "$LOCKFILE"
}

trap 'cleanup' EXIT        # run on normal exit or error (with set -e)
trap 'cleanup; exit 130' INT  # run on Ctrl-C (SIGINT=2, 128+2=130)

# Script body
touch "$LOCKFILE"
# ... work ...
# cleanup runs automatically
```
**Common signals:** `EXIT` (always), `INT` (Ctrl-C), `TERM` (kill), `ERR` (with `set -E`).

---

### Q13. How do you enforce single-instance execution for a cron job?
**Interviewer signal:** Do you prevent overlapping runs of long-running jobs?

**Answer:**
Use `flock` (file locking):
```bash
#!/usr/bin/env bash
set -euo pipefail

LOCKFILE=/var/lock/$(basename "$0").lock

# Open FD 200 on lockfile, acquire exclusive lock (non-blocking)
exec 200>"$LOCKFILE"
if ! flock -n 200; then
  echo "Another instance is running" >&2
  exit 1
fi

# Critical section - only one instance can reach here
echo "Running EOD job..."
# ... work ...

# Lock released on exit (FD 200 closed)
```
**Alternative:** PID file (less robust; stale if crash):
```bash
PIDFILE=/var/run/eod_job.pid
if [[ -f "$PIDFILE" ]] && kill -0 $(cat "$PIDFILE") 2>/dev/null; then
  echo "Already running" >&2
  exit 1
fi
echo $$ > "$PIDFILE"
trap 'rm -f "$PIDFILE"' EXIT
```
`flock` is cleaner and handles crashes automatically.

---

### Q14. How do you make a script cron-safe?
**Interviewer signal:** Do you understand the differences between interactive and cron environments?

**Answer:**
Cron runs with minimal environment: no `$PATH`, no shell profile, no TTY.

**Cron-safe checklist:**
1. **Set PATH explicitly:**
   ```bash
   PATH=/usr/local/bin:/usr/bin:/bin
   ```
2. **Use absolute paths** for commands and files.
3. **Redirect output:** cron emails stdout/stderr; suppress or log it:
   ```cron
   0 2 * * * /opt/oms/scripts/eod_archive.sh >> /var/log/oms/eod.log 2>&1
   ```
4. **Use `flock`** to prevent overlapping runs (see Q13).
5. **Exit with meaningful codes:** cron checks exit code for alerting.
6. **Test with cron environment:**
   ```bash
   env -i HOME=/home/omsuser PATH=/usr/bin:/bin bash -c '/opt/oms/scripts/myscript.sh'
   ```

---

### Q15. How do you read a config file in a script?
**Interviewer signal:** Do you externalize configuration and parse it safely?

**Answer:**
**Config file (`/etc/oms/sessions.conf`):**
```
FIX01|EXCHANGE_A|host1:5001
FIX02|EXCHANGE_B|host2:5002
```

**Script:**
```bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

CONFIG=/etc/oms/sessions.conf

while IFS='|' read -r session exchange endpoint; do
  [[ "$session" =~ ^# ]] && continue  # skip comments
  echo "Session=$session Exchange=$exchange Endpoint=$endpoint"
  # ... process ...
done < "$CONFIG"
```
**Watch-outs:** 
- Use `IFS='|'` (or appropriate delimiter) for `read`.
- Check file exists: `[[ -f "$CONFIG" ]] || { echo "Config missing" >&2; exit 1; }`
- Validate parsed values before using them.

---

### Q16. How do you loop over lines from a command's output?
**Interviewer signal:** Do you know the correct `while read` idiom?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Correct: process substitution + while read
while IFS= read -r line; do
  echo "Processing: $line"
done < <(find /var/log/oms -name "*.log" -mtime -1)

# Correct: pipe (but creates subshell)
find /var/log/oms -name "*.log" -mtime -1 | while IFS= read -r file; do
  echo "$file"
done

# WRONG: iterating over $(command) splits on spaces
for file in $(find /var/log/oms -name "*.log"); do  # breaks on filenames with spaces
  echo "$file"
done
```
**`IFS= read -r`:**
- `IFS=` prevents trimming leading/trailing whitespace.
- `-r` disables backslash escaping.

**For filenames:** use `find -print0 | xargs -0` or glob (`*.log`).

---

### Q17. How do you handle arrays in bash?
**Interviewer signal:** Do you know how to store and iterate over lists correctly?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Indexed array
declare -a sessions=("FIX01" "FIX02" "FIX03")
sessions+=("FIX04")  # append

for sess in "${sessions[@]}"; do  # "${array[@]}" expands to separate quoted elements
  echo "Session: $sess"
done

echo "Count: ${#sessions[@]}"
echo "First: ${sessions[0]}"

# Associative array (bash 4+)
declare -A endpoints
endpoints[FIX01]="host1:5001"
endpoints[FIX02]="host2:5002"

for sess in "${!endpoints[@]}"; do  # keys
  echo "$sess -> ${endpoints[$sess]}"
done
```
**Always quote:** `"${array[@]}"` preserves elements with spaces. `${array[*]}` joins into a single string.

---

### Q18. How do you check if a command succeeded?
**Interviewer signal:** Do you check exit codes and handle errors explicitly?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Method 1: if statement
if grep -q "35=8" "$log_file"; then
  echo "Fills found"
else
  echo "No fills" >&2
fi

# Method 2: check $? (exit code of last command)
grep -q "35=8" "$log_file"
if [[ $? -eq 0 ]]; then
  echo "Fills found"
fi

# Method 3: short-circuit
grep -q "35=8" "$log_file" && echo "Fills found" || echo "No fills"

# Method 4: with set -e, use explicit check to prevent exit
if ! grep -q "35=8" "$log_file"; then
  echo "No fills — this is OK" >&2
fi
```
**Exit codes:** 0 = success, 1 = general error, 2 = usage/syntax error, 126 = not executable, 127 = command not found, 128+N = signal N (e.g., 130 = SIGINT).

**With `set -e`:** unchecked failing commands exit the script. Use `if ! cmd; then` to handle expected failures.

---

### Q19. How do you structure a script with meaningful exit codes?
**Interviewer signal:** Do you write scripts that are composable and monitorable?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Exit codes
readonly E_SUCCESS=0
readonly E_ERROR=1
readonly E_USAGE=2
readonly E_STALE=3

usage() {
  echo "Usage: $0 -s SESSION" >&2
  exit $E_USAGE
}

# ... getopts ...

if ! check_heartbeat "$SESSION"; then
  echo "Heartbeat stale for $SESSION" >&2
  exit $E_STALE
fi

echo "Heartbeat OK"
exit $E_SUCCESS
```
Caller can act on specific exit codes:
```bash
./check_heartbeat.sh -s FIX01
case $? in
  0) echo "OK" ;;
  3) echo "STALE - paging on-call" ;;
  *) echo "ERROR" ;;
esac
```
**Standard convention:** 0=success, 1=generic error, 2=usage error. Use 3+ for domain-specific codes.

---

### Q20. How do you debug a bash script?
**Interviewer signal:** Do you have a systematic debugging workflow?

**Answer:**
1. **`bash -x script.sh`** — trace execution, print each command before running:
   ```
   + SESSION=FIX01
   + grep -q 35=8 /var/log/oms/FIX01.log
   ```
2. **`set -x` in script** — enable tracing for a section:
   ```bash
   set -x
   # ... commands to trace ...
   set +x
   ```
3. **Custom `PS4`** — enhance trace output with line numbers:
   ```bash
   export PS4='+(${BASH_SOURCE}:${LINENO}): ${FUNCNAME[0]:+${FUNCNAME[0]}(): }'
   set -x
   ```
4. **`shellcheck script.sh`** — static analysis for common mistakes (quoting, unused vars, etc.).
5. **Add `echo` or `printf` debug statements** — log variable values and control flow.
6. **Test in isolation** — create a test harness with known inputs/outputs.

**In production:** log to a file with timestamps, use `logger` to send to syslog.

---

### Q21. What is `shellcheck` and why use it?
**Interviewer signal:** Do you use static analysis in your workflow?

**Answer:**
`shellcheck` is a static analysis tool for shell scripts — catches quoting errors, unquoted variables, unused variables, deprecated syntax, POSIX compliance issues, and common bugs.

```bash
$ shellcheck myscript.sh
In myscript.sh line 10:
rm -rf $DIR/*
       ^-- SC2115: Use "${DIR:?}" to ensure this never expands to /* .

In myscript.sh line 15:
for file in $(ls *.log)
            ^-- SC2045: Iterating over ls output is fragile. Use globs.
```
**Integrate into CI/CD:**
```bash
find scripts/ -name "*.sh" -exec shellcheck {} +
```
Fix warnings before committing. Disable specific checks with `# shellcheck disable=SC2115` if intentional.

---

### Q22. How do you safely delete old log files (e.g., FIX logs older than 30 days)?
**Interviewer signal:** Do you write safe cleanup scripts with guards against disaster?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR=${LOG_DIR:?ERROR: LOG_DIR not set}
DAYS=${DAYS:-30}

# Validate LOG_DIR exists and is absolute
if [[ ! -d "$LOG_DIR" ]]; then
  echo "ERROR: LOG_DIR does not exist: $LOG_DIR" >&2
  exit 1
fi

if [[ "$LOG_DIR" != /* ]]; then
  echo "ERROR: LOG_DIR must be absolute path" >&2
  exit 1
fi

# Sanity check: LOG_DIR must contain /log/ or /archive/
if [[ ! "$LOG_DIR" =~ /(log|archive)/ ]]; then
  echo "ERROR: LOG_DIR does not look like a log directory: $LOG_DIR" >&2
  exit 1
fi

echo "Deleting *.log and *.gz older than $DAYS days in $LOG_DIR"

# Dry-run first
find "$LOG_DIR" -type f \( -name "*.log" -o -name "*.gz" \) -mtime +$DAYS -print

# Prompt for confirmation (skip in cron)
if [[ -t 0 ]]; then
  read -r -p "Proceed? (yes/no): " confirm
  [[ "$confirm" == "yes" ]] || { echo "Aborted"; exit 0; }
fi

# Delete
find "$LOG_DIR" -type f \( -name "*.log" -o -name "*.gz" \) -mtime +$DAYS -delete
echo "Cleanup complete"
```
**Watch-outs:** Always validate the target directory, use `${VAR:?}` to catch unset, test with `-print` before `-delete`.

---

### Q23. How do you gzip and archive yesterday's FIX logs in an EOD script?
**Interviewer signal:** Can you write a safe, idempotent EOD automation script?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR=/var/log/oms
ARCHIVE_DIR=/var/log/oms/archive
DATE=$(date -d yesterday +%Y%m%d)  # GNU date; use 'date -v-1d' on BSD/macOS

# Create archive dir if needed
mkdir -p "$ARCHIVE_DIR"

# Find yesterday's logs (name pattern: FIX01_20260802.log)
shopt -s nullglob  # make glob expand to nothing if no match
for log in "$LOG_DIR"/FIX*_${DATE}.log; do
  [[ -f "$log" ]] || continue
  
  echo "Archiving $log"
  gzip -9 "$log"  # creates log.gz, removes log
  mv "${log}.gz" "$ARCHIVE_DIR/"
done

# Alert if no logs found (possible issue)
if [[ ${#log[@]} -eq 0 ]]; then
  echo "WARNING: No logs found for $DATE" >&2
  # send alert
  exit 1
fi

echo "Archive complete for $DATE"
```
**Watch-outs:** 
- `gzip` modifies in place (removes original) — ensure log rotation has already created new logs.
- Check disk space before gzipping large logs: `df -h "$LOG_DIR" | awk 'NR==2 {if($(NF-1)+0 > 85) exit 1}'`

---

### Q24. How do you extract all fills (35=8) for a specific ClOrdID across multiple rotated logs (including .gz)?
**Interviewer signal:** Can you process compressed logs and parse FIX messages?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -ne 1 ]]; then
  echo "Usage: $0 <ClOrdID>" >&2
  exit 2
fi

CLORDID=$1
LOG_DIR=/var/log/oms

# Search both .log and .gz (zgrep handles both)
zgrep -h "35=8.*11=$CLORDID" "$LOG_DIR"/*.log "$LOG_DIR"/archive/*.gz 2>/dev/null \
  | awk -F'\001' '
      {
        for(i=1; i<=NF; i++) {
          if($i ~ /^11=/) clordid=$i
          if($i ~ /^14=/) cumqty=$i
          if($i ~ /^31=/) lastpx=$i
        }
        print clordid, cumqty, lastpx
      }
    '
```
**Watch-outs:** 
- `zgrep` reads `.gz` files transparently.
- FIX tags are SOH-delimited (`\001`); use `awk -F'\001'`.
- Redirect stderr (`2>/dev/null`) to suppress "file not found" if no `.gz` exist.

---

### Q25. How do you count FIX message types (tag 35) in a log file and produce a summary?
**Interviewer signal:** Can you parse SOH-delimited FIX logs with awk?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE=${1:?Usage: $0 <log_file>}

awk -F'\001' '
  {
    for(i=1; i<=NF; i++) {
      if($i ~ /^35=/) {
        msgtype=$i
        sub(/^35=/, "", msgtype)
        count[msgtype]++
      }
    }
  }
  END {
    print "MsgType | Count"
    print "--------|------"
    for(mt in count) {
      printf "%-8s| %d\n", mt, count[mt]
    }
  }
' "$LOG_FILE"
```
**Example output:**
```
MsgType | Count
--------|------
D       | 1523
8       | 1520
3       | 3
0       | 450
A       | 2
```
**Watch-outs:** Tag 35 is always early in the message; for performance, break after finding it: `if($i ~ /^35=/) { ...; break }`.

---

### Q26. How do you count rejects (35=3) grouped by SenderCompID (tag 49)?
**Interviewer signal:** Can you aggregate FIX data with awk?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR=/var/log/oms

grep -h "35=3" "$LOG_DIR"/*.log | awk -F'\001' '
  {
    sender=""
    for(i=1; i<=NF; i++) {
      if($i ~ /^49=/) {
        sender=$i
        sub(/^49=/, "", sender)
        break
      }
    }
    if(sender != "") count[sender]++
  }
  END {
    for(s in count) {
      print s, count[s]
    }
  }
' | sort -k2 -rn  # sort by count descending
```
Pipe to `mail` for a daily summary:
```bash
./count_rejects.sh | mail -s "Daily Reject Summary" support@firm.com
```

---

### Q27. How do you write a health-check script that exits nonzero if a FIX session heartbeat is stale?
**Interviewer signal:** Can you write a monitorable script with meaningful exit codes?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

SESSION=${1:?Usage: $0 <session_id>}
LOG_FILE=/var/log/oms/${SESSION}.log
MAX_AGE_SEC=300  # 5 minutes

if [[ ! -f "$LOG_FILE" ]]; then
  echo "ERROR: Log file not found: $LOG_FILE" >&2
  exit 1
fi

# Extract timestamp of last heartbeat (35=0)
LAST_HB_TIME=$(grep "35=0" "$LOG_FILE" | tail -1 | awk '{print $1}')

if [[ -z "$LAST_HB_TIME" ]]; then
  echo "ERROR: No heartbeats found in log" >&2
  exit 2
fi

# Convert to epoch (assumes timestamp is epoch; adapt if ISO8601)
NOW=$(date +%s)
AGE=$((NOW - LAST_HB_TIME))

if [[ $AGE -gt $MAX_AGE_SEC ]]; then
  echo "STALE: Last heartbeat ${AGE}s ago (max ${MAX_AGE_SEC}s)" >&2
  exit 3
fi

echo "OK: Last heartbeat ${AGE}s ago"
exit 0
```
**Monitoring integration:**
```bash
if ! ./check_heartbeat.sh FIX01; then
  # page on-call
  ./page.sh "FIX01 heartbeat stale"
fi
```

---

### Q28. How do you write a restart wrapper for a stuck FIX session?
**Interviewer signal:** Can you design a safe restart script with retries and alerting?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

SESSION=${1:?Usage: $0 <session_id>}
MAX_RETRIES=3

restart_session() {
  local session=$1
  echo "Restarting $session..."
  systemctl restart oms-${session}.service
  sleep 5
  systemctl is-active oms-${session}.service
}

for i in $(seq 1 $MAX_RETRIES); do
  echo "Attempt $i/$MAX_RETRIES"
  
  if restart_session "$SESSION"; then
    echo "Restart successful"
    exit 0
  fi
  
  echo "Restart failed, waiting 10s..." >&2
  sleep 10
done

echo "ERROR: Failed to restart $SESSION after $MAX_RETRIES attempts" >&2
# page on-call
mail -s "URGENT: $SESSION restart failed" oncall@firm.com <<< "Manual intervention required"
exit 1
```

---

### Q29. How do you implement retry logic with exponential backoff?
**Interviewer signal:** Do you understand resilience patterns?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

retry_with_backoff() {
  local max_attempts=$1
  shift
  local attempt=1
  local delay=1
  
  while [[ $attempt -le $max_attempts ]]; do
    echo "Attempt $attempt/$max_attempts: $*" >&2
    
    if "$@"; then
      return 0
    fi
    
    if [[ $attempt -lt $max_attempts ]]; then
      echo "Failed, retrying in ${delay}s..." >&2
      sleep $delay
      delay=$((delay * 2))  # exponential backoff
    fi
    
    attempt=$((attempt + 1))
  done
  
  echo "ERROR: All $max_attempts attempts failed" >&2
  return 1
}

# Usage
retry_with_backoff 5 curl -f https://api.exchange.com/status
```

---

### Q30. How do you check disk usage and alert if above a threshold?
**Interviewer signal:** Can you write a proactive monitoring script?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

MOUNT_POINT=/var/log
THRESHOLD=85

USAGE=$(df -h "$MOUNT_POINT" | awk 'NR==2 {print $(NF-1)}' | sed 's/%//')

if [[ $USAGE -gt $THRESHOLD ]]; then
  echo "ALERT: Disk usage at ${USAGE}% (threshold ${THRESHOLD}%)" >&2
  # send alert
  mail -s "Disk Alert: $MOUNT_POINT at ${USAGE}%" support@firm.com <<EOF
Disk usage on $MOUNT_POINT has exceeded ${THRESHOLD}%.
Current usage: ${USAGE}%
Please investigate and clean up old logs.
EOF
  exit 1
fi

echo "OK: Disk usage at ${USAGE}%"
exit 0
```
**Cron:** `*/15 * * * * /opt/oms/scripts/check_disk.sh`

---

### Q31. How do you rotate logs manually in a script (if not using logrotate)?
**Interviewer signal:** Do you understand log rotation mechanics?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE=/var/log/oms/app.log
MAX_SIZE_MB=100

if [[ ! -f "$LOG_FILE" ]]; then
  echo "Log file does not exist: $LOG_FILE" >&2
  exit 1
fi

SIZE_MB=$(du -m "$LOG_FILE" | awk '{print $1}')

if [[ $SIZE_MB -ge $MAX_SIZE_MB ]]; then
  echo "Rotating $LOG_FILE (${SIZE_MB}MB)"
  
  TIMESTAMP=$(date +%Y%m%d-%H%M%S)
  mv "$LOG_FILE" "${LOG_FILE}.${TIMESTAMP}"
  touch "$LOG_FILE"
  chmod 640 "$LOG_FILE"
  
  # Compress old log
  gzip "${LOG_FILE}.${TIMESTAMP}"
  
  echo "Rotated to ${LOG_FILE}.${TIMESTAMP}.gz"
fi
```
**Better:** Use `logrotate` with config in `/etc/logrotate.d/`.

---

### Q32. How do you tail a log and alert on specific patterns (e.g., REJECT)?
**Interviewer signal:** Can you write a real-time monitoring script?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE=/var/log/oms/FIX01.log
PATTERN="REJECT|35=3"

tail -F "$LOG_FILE" | while IFS= read -r line; do
  if echo "$line" | grep -qE "$PATTERN"; then
    echo "ALERT: $line" >&2
    # send alert
    echo "$line" | mail -s "Reject Alert: FIX01" support@firm.com
  fi
done
```
**Watch-outs:** `tail -F` follows log even if rotated. Run in background or as systemd service.

---

### Q33. How do you write a start/stop/status wrapper script for a service?
**Interviewer signal:** Can you encapsulate service control with proper exit codes?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

SERVICE=oms-fix01
PIDFILE=/var/run/${SERVICE}.pid

start() {
  if [[ -f "$PIDFILE" ]] && kill -0 $(cat "$PIDFILE") 2>/dev/null; then
    echo "$SERVICE already running (PID $(cat "$PIDFILE"))" >&2
    return 1
  fi
  
  echo "Starting $SERVICE..."
  /opt/oms/bin/fixengine -c /etc/oms/fix01.conf &
  echo $! > "$PIDFILE"
  sleep 2
  
  if kill -0 $(cat "$PIDFILE") 2>/dev/null; then
    echo "Started (PID $(cat "$PIDFILE"))"
    return 0
  else
    echo "Failed to start" >&2
    rm -f "$PIDFILE"
    return 1
  fi
}

stop() {
  if [[ ! -f "$PIDFILE" ]]; then
    echo "$SERVICE not running" >&2
    return 1
  fi
  
  PID=$(cat "$PIDFILE")
  echo "Stopping $SERVICE (PID $PID)..."
  kill "$PID"
  
  # Wait for graceful shutdown (max 10s)
  for i in {1..10}; do
    if ! kill -0 "$PID" 2>/dev/null; then
      rm -f "$PIDFILE"
      echo "Stopped"
      return 0
    fi
    sleep 1
  done
  
  echo "Forcefully killing..." >&2
  kill -9 "$PID"
  rm -f "$PIDFILE"
  return 0
}

status() {
  if [[ -f "$PIDFILE" ]] && kill -0 $(cat "$PIDFILE") 2>/dev/null; then
    echo "$SERVICE running (PID $(cat "$PIDFILE"))"
    return 0
  else
    echo "$SERVICE not running" >&2
    return 1
  fi
}

case "${1:-}" in
  start) start ;;
  stop) stop ;;
  status) status ;;
  restart) stop; sleep 2; start ;;
  *) echo "Usage: $0 {start|stop|restart|status}" >&2; exit 2 ;;
esac
```

---

### Q34. How do you handle SIGTERM gracefully in a long-running script?
**Interviewer signal:** Do you write interruptible, graceful-shutdown logic?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

RUNNING=true

shutdown() {
  echo "Received SIGTERM, shutting down gracefully..." >&2
  RUNNING=false
}

trap 'shutdown' TERM INT

while $RUNNING; do
  echo "Processing..."
  sleep 10
  # ... work ...
done

echo "Shutdown complete"
exit 0
```
**Test:** `kill -TERM <PID>` or `systemctl stop myservice.service`.

---

### Q35. How do you parse ISO8601 timestamps in bash?
**Interviewer signal:** Can you handle date/time conversions?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

ISO_TIME="2026-08-02T14:30:45Z"

# Convert to epoch (GNU date)
EPOCH=$(date -d "$ISO_TIME" +%s)
echo "Epoch: $EPOCH"

# Convert epoch back to ISO8601
ISO=$(date -d @"$EPOCH" --iso-8601=seconds)
echo "ISO: $ISO"

# Age in seconds
NOW=$(date +%s)
AGE=$((NOW - EPOCH))
echo "Age: ${AGE}s"
```
**BSD/macOS:** `date -j -f "%Y-%m-%dT%H:%M:%SZ" "$ISO_TIME" +%s`

---

### Q36. How do you sum a column of numbers from a file or pipe?
**Interviewer signal:** Do you know awk aggregation?

**Answer:**
```bash
# File: fills.txt (pipe-delimited, qty in column 3)
# FIX01|AAPL|100
# FIX01|AAPL|200
# FIX02|MSFT|150

awk -F'|' '{sum+=$3} END {print "Total:", sum}' fills.txt

# Or from pipe
grep "35=8" /var/log/oms/*.log \
  | awk -F'\001' '{for(i=1;i<=NF;i++) if($i~/^14=/) print $i}' \
  | awk -F'=' '{sum+=$2} END {print sum}'
```

---

### Q37. How do you run commands in parallel in a script?
**Interviewer signal:** Do you understand job control and `wait`?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

process_session() {
  local session=$1
  echo "Processing $session..."
  sleep 2
  echo "$session done"
}

# Start jobs in background
for sess in FIX01 FIX02 FIX03; do
  process_session "$sess" &
done

# Wait for all background jobs to complete
wait

echo "All sessions processed"
```
**With failure detection:**
```bash
pids=()
for sess in FIX01 FIX02 FIX03; do
  process_session "$sess" &
  pids+=($!)
done

failed=0
for pid in "${pids[@]}"; do
  if ! wait "$pid"; then
    echo "Job $pid failed" >&2
    failed=1
  fi
done

[[ $failed -eq 0 ]] || exit 1
```

---

### Q38. How do you source a common library/functions file?
**Interviewer signal:** Do you modularize and reuse code?

**Answer:**
**Library (`/opt/oms/lib/common.sh`):**
```bash
# Common functions for OMS scripts

check_heartbeat() {
  local log_file=$1
  # ... implementation ...
}

send_alert() {
  local message=$1
  echo "$message" | mail -s "OMS Alert" support@firm.com
}
```

**Script:**
```bash
#!/usr/bin/env bash
set -euo pipefail

# Source common library
LIB_DIR=/opt/oms/lib
if [[ -f "$LIB_DIR/common.sh" ]]; then
  # shellcheck source=/opt/oms/lib/common.sh
  source "$LIB_DIR/common.sh"
else
  echo "ERROR: common.sh not found" >&2
  exit 1
fi

# Use library functions
check_heartbeat /var/log/oms/FIX01.log
send_alert "Heartbeat check complete"
```
**Watch-outs:** `source` inherits parent's `set -e`, but errors in sourced file may not propagate. Validate critical functions exist.

---

### Q39. How do you validate user input in a script?
**Interviewer signal:** Do you write defensive, secure scripts?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

SESSION=${1:-}

if [[ -z "$SESSION" ]]; then
  echo "ERROR: SESSION required" >&2
  exit 2
fi

# Validate format (alphanumeric only)
if [[ ! "$SESSION" =~ ^[A-Za-z0-9_]+$ ]]; then
  echo "ERROR: Invalid session ID (alphanumeric only): $SESSION" >&2
  exit 2
fi

# Validate session exists in config
if ! grep -q "^$SESSION|" /etc/oms/sessions.conf; then
  echo "ERROR: Unknown session: $SESSION" >&2
  exit 2
fi

echo "Valid session: $SESSION"
```
**Watch-outs:** Always validate before using input in commands (SQL, file paths, etc.) — prevent injection.

---

### Q40. How do you write a deploy/rollback script?
**Interviewer signal:** Can you design a safe deployment automation script?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

DEPLOY_DIR=/opt/oms
BACKUP_DIR=/opt/oms/backups
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

deploy() {
  local package=$1
  
  echo "Deploying $package..."
  
  # Backup current
  echo "Backing up current version..."
  tar czf "$BACKUP_DIR/oms-${TIMESTAMP}.tar.gz" -C "$DEPLOY_DIR" .
  
  # Extract new
  echo "Extracting $package..."
  tar xzf "$package" -C "$DEPLOY_DIR"
  
  # Restart service
  echo "Restarting service..."
  systemctl restart oms.service
  
  # Health check
  sleep 5
  if ! systemctl is-active oms.service; then
    echo "ERROR: Service failed to start, rolling back..." >&2
    rollback "$BACKUP_DIR/oms-${TIMESTAMP}.tar.gz"
    return 1
  fi
  
  echo "Deploy successful"
}

rollback() {
  local backup=$1
  
  echo "Rolling back to $backup..."
  
  systemctl stop oms.service
  rm -rf "${DEPLOY_DIR:?}/"*
  tar xzf "$backup" -C "$DEPLOY_DIR"
  systemctl start oms.service
  
  if ! systemctl is-active oms.service; then
    echo "ERROR: Rollback failed, manual intervention required" >&2
    exit 1
  fi
  
  echo "Rollback successful"
}

case "${1:-}" in
  deploy)
    [[ -f "$2" ]] || { echo "Package not found: $2" >&2; exit 1; }
    deploy "$2"
    ;;
  rollback)
    [[ -f "$2" ]] || { echo "Backup not found: $2" >&2; exit 1; }
    rollback "$2"
    ;;
  *)
    echo "Usage: $0 {deploy <package.tar.gz> | rollback <backup.tar.gz>}" >&2
    exit 2
    ;;
esac
```

---

### Q41. How do you write a systemd service wrapper script?
**Interviewer signal:** Do you integrate scripts with systemd?

**Answer:**
**Script (`/opt/oms/bin/start_oms.sh`):**
```bash
#!/usr/bin/env bash
set -euo pipefail

cd /opt/oms
exec /opt/oms/bin/fixengine -c /etc/oms/config.conf
```

**Systemd unit (`/etc/systemd/system/oms.service`):**
```ini
[Unit]
Description=OMS FIX Engine
After=network.target

[Service]
Type=simple
User=omsuser
Group=omsuser
ExecStart=/opt/oms/bin/start_oms.sh
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

**Control:**
```bash
systemctl daemon-reload
systemctl enable oms.service
systemctl start oms.service
systemctl status oms.service
journalctl -u oms.service -f
```

---

### Q42. How do you handle configuration drift detection in scripts?
**Interviewer signal:** Can you write auditing/validation scripts?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

CONFIG_DIR=/etc/oms
BASELINE_DIR=/opt/oms/baseline

DIFF_FOUND=0

for config in "$BASELINE_DIR"/*.conf; do
  basename=$(basename "$config")
  current="$CONFIG_DIR/$basename"
  
  if [[ ! -f "$current" ]]; then
    echo "MISSING: $current" >&2
    DIFF_FOUND=1
    continue
  fi
  
  if ! diff -q "$config" "$current" > /dev/null; then
    echo "DRIFT: $current differs from baseline" >&2
    diff -u "$config" "$current"
    DIFF_FOUND=1
  fi
done

if [[ $DIFF_FOUND -eq 1 ]]; then
  echo "Configuration drift detected" >&2
  exit 1
fi

echo "Configuration matches baseline"
exit 0
```

---

### Q43. How do you extract and aggregate data from multiple sources in parallel?
**Interviewer signal:** Can you design efficient data-gathering scripts?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

OUTPUT_DIR=$(mktemp -d)
trap 'rm -rf "$OUTPUT_DIR"' EXIT

# Fetch data in parallel
fetch_exchange_a() {
  curl -s https://api.exchange-a.com/fills > "$OUTPUT_DIR/exchange_a.json"
}

fetch_exchange_b() {
  curl -s https://api.exchange-b.com/fills > "$OUTPUT_DIR/exchange_b.json"
}

fetch_internal_logs() {
  zgrep "35=8" /var/log/oms/*.log /var/log/oms/archive/*.gz \
    > "$OUTPUT_DIR/internal_fills.log"
}

# Start in parallel
fetch_exchange_a &
fetch_exchange_b &
fetch_internal_logs &

# Wait for all
wait

# Aggregate
echo "Aggregating results..."
jq -s 'map(.fills[]) | length' "$OUTPUT_DIR"/*.json
wc -l "$OUTPUT_DIR"/internal_fills.log
```

---
