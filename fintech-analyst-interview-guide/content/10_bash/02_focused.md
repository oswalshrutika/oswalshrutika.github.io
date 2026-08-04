# Bash — Focused Q&A (Top ~30)

### Q1. Why use `#!/usr/bin/env bash` and `set -euo pipefail`?
**Interviewer signal:** Do you write robust, portable scripts?

**Answer:**
`#!/usr/bin/env bash` finds bash via `$PATH` (portable across systems). `set -euo pipefail`: `-e` exits on error, `-u` exits on undefined variable (catches typos), `-o pipefail` fails pipeline if any command fails (not just the last). These three flags catch 90% of common script bugs and prevent silent failures in production.

---

### Q2. Why must you always quote variables (`"$var"`)?
**Interviewer signal:** Do you prevent word-splitting and globbing bugs?

**Answer:**
Unquoted variables split on `IFS` (space/tab/newline) and expand globs. `rm -rf $DIR/*` where `$DIR` is unset becomes `rm -rf /*` (disaster). Always quote: `"$var"`, use `${var:?message}` for required variables, and combine with `set -u`. Quote to preserve spaces, prevent injection, and avoid glob expansion.

---

### Q3. How do you parse command-line options?
**Interviewer signal:** Do you write user-friendly scripts?

**Answer:**
Use `getopts` for short options:
```bash
while getopts "s:d:h" opt; do
  case $opt in
    s) SESSION=$OPTARG ;;
    d) DATE=$OPTARG ;;
    h) usage; exit 0 ;;
    \?) usage; exit 2 ;;
  esac
done
[[ -z "$SESSION" ]] && { echo "ERROR: -s required" >&2; exit 2; }
```
Validate inputs, show usage on error, exit with code 2 for usage errors. For long options (`--session`), use `case` over `"$@"` or GNU `getopt`.

---

### Q4. How do you enforce single-instance execution for cron jobs?
**Interviewer signal:** Do you prevent overlapping runs?

**Answer:**
Use `flock`:
```bash
exec 200>/var/lock/myscript.lock
flock -n 200 || { echo "Already running" >&2; exit 1; }
# ... critical section ...
```
`-n` is non-blocking; exit if lock held. Lock releases on exit/crash (FD closes). Alternative: PID file, but `flock` is cleaner and handles crashes automatically.

---

### Q5. How do you make scripts cron-safe?
**Interviewer signal:** Do you understand minimal cron environment?

**Answer:**
1. Set `PATH=/usr/local/bin:/usr/bin:/bin` explicitly.
2. Use absolute paths for commands and files.
3. Redirect output: `>> /var/log/script.log 2>&1`.
4. Use `flock` to prevent overlaps.
5. Test with: `env -i PATH=/usr/bin:/bin bash -c './script.sh'`.

Cron has no shell profile, no `$HOME`, no TTY — must be self-contained.

---

### Q6. How do you safely create and clean up temp files?
**Interviewer signal:** Do you prevent temp-file collisions and leaks?

**Answer:**
```bash
TMPFILE=$(mktemp /tmp/script.XXXXXX) || { echo "mktemp failed" >&2; exit 1; }
trap 'rm -f "$TMPFILE"' EXIT
# ... use $TMPFILE ...
# cleanup runs on exit, error, or interrupt
```
`mktemp` creates unique file atomically. `trap EXIT` ensures cleanup even on failure. For directories: `mktemp -d`.

---

### Q7. How do you read a config file line-by-line?
**Interviewer signal:** Do you parse files correctly?

**Answer:**
```bash
while IFS='|' read -r col1 col2 col3; do
  [[ "$col1" =~ ^# ]] && continue  # skip comments
  echo "Processing: $col1 $col2 $col3"
done < /etc/oms/sessions.conf
```
`IFS='|'` splits on delimiter. `-r` disables backslash escaping. Always check file exists first: `[[ -f "$file" ]] || exit 1`.

---

### Q8. How do you handle arrays?
**Interviewer signal:** Do you store and iterate lists correctly?

**Answer:**
```bash
declare -a sessions=("FIX01" "FIX02" "FIX03")
sessions+=("FIX04")  # append
for sess in "${sessions[@]}"; do  # quoted [@] preserves spaces
  echo "$sess"
done
echo "Count: ${#sessions[@]}"
```
For associative arrays (bash 4+): `declare -A map; map[key]=value`.

---

### Q9. How do you check if a command succeeded?
**Interviewer signal:** Do you handle errors explicitly?

**Answer:**
```bash
if grep -q "35=8" "$log"; then
  echo "Fills found"
else
  echo "No fills" >&2
fi

# Or check $?
cmd
[[ $? -eq 0 ]] && echo "Success" || echo "Failed"

# With set -e, use explicit check to prevent exit
if ! cmd; then
  echo "Expected failure" >&2
fi
```
Exit codes: 0=success, 1=error, 2=usage, 126=not executable, 127=not found, 128+N=signal N.

---

### Q10. How do you debug a bash script?
**Interviewer signal:** Do you have a systematic debugging workflow?

**Answer:**
1. `bash -x script.sh` — trace execution.
2. `set -x` / `set +x` in script for section tracing.
3. Custom `PS4` for line numbers: `export PS4='+(${BASH_SOURCE}:${LINENO}): '`.
4. `shellcheck script.sh` — static analysis.
5. Add debug `echo`/`printf` statements.
6. Test in isolation with known inputs.

---

### Q11. How do you gzip and archive yesterday's FIX logs?
**Interviewer signal:** Can you write safe EOD automation?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_DIR=/var/log/oms
ARCHIVE_DIR=/var/log/oms/archive
DATE=$(date -d yesterday +%Y%m%d)

mkdir -p "$ARCHIVE_DIR"
shopt -s nullglob
for log in "$LOG_DIR"/FIX*_${DATE}.log; do
  gzip -9 "$log"
  mv "${log}.gz" "$ARCHIVE_DIR/"
done
```
Check disk space before gzipping. Alert if no logs found (possible issue). Use `shopt -s nullglob` so glob expands to nothing if no match.

---

### Q12. How do you count FIX message types (tag 35)?
**Interviewer signal:** Can you parse SOH-delimited FIX logs?

**Answer:**
```bash
awk -F'\001' '
  {
    for(i=1;i<=NF;i++) {
      if($i ~ /^35=/) {
        msgtype=$i
        sub(/^35=/, "", msgtype)
        count[msgtype]++
        break
      }
    }
  }
  END {
    for(mt in count) print mt, count[mt]
  }
' /var/log/oms/FIX01.log | sort -k2 -rn
```
FIX is SOH-delimited (`\001`). Extract tag 35, aggregate with awk array, sort by count.

---

### Q13. How do you extract fills (35=8) for a specific ClOrdID across rotated logs?
**Interviewer signal:** Can you process compressed logs?

**Answer:**
```bash
#!/usr/bin/env bash
CLORDID=${1:?Usage: $0 <ClOrdID>}
zgrep -h "35=8.*11=$CLORDID" /var/log/oms/*.log /var/log/oms/archive/*.gz 2>/dev/null \
  | awk -F'\001' '{
      for(i=1;i<=NF;i++) {
        if($i~/^14=/) print $i  # CumQty
      }
    }'
```
`zgrep` reads `.gz` transparently. `-h` omits filenames. `2>/dev/null` suppresses "file not found" if no `.gz`.

---

### Q14. How do you write a health-check script with meaningful exit codes?
**Interviewer signal:** Can you write monitorable scripts?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
SESSION=${1:?Usage: $0 <session>}
LOG=/var/log/oms/${SESSION}.log
MAX_AGE=300

LAST_HB=$(grep "35=0" "$LOG" | tail -1 | awk '{print $1}')
[[ -z "$LAST_HB" ]] && { echo "No heartbeats" >&2; exit 2; }

AGE=$(($(date +%s) - LAST_HB))
if [[ $AGE -gt $MAX_AGE ]]; then
  echo "STALE: ${AGE}s old" >&2
  exit 3
fi
echo "OK: ${AGE}s old"
exit 0
```
Caller checks: `./check.sh FIX01 || page_oncall`.

---

### Q15. How do you restart a stuck FIX session with retries?
**Interviewer signal:** Can you design resilient automation?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
SESSION=${1:?}
MAX_RETRIES=3

for i in $(seq 1 $MAX_RETRIES); do
  echo "Attempt $i/$MAX_RETRIES"
  systemctl restart oms-${SESSION}.service && exit 0
  sleep 10
done

echo "ERROR: Restart failed" >&2
mail -s "URGENT: $SESSION restart failed" oncall@firm.com <<< "Manual intervention"
exit 1
```

---

### Q16. How do you implement retry with exponential backoff?
**Interviewer signal:** Do you understand resilience patterns?

**Answer:**
```bash
retry_with_backoff() {
  local max=$1; shift
  local attempt=1 delay=1
  while [[ $attempt -le $max ]]; do
    "$@" && return 0
    [[ $attempt -lt $max ]] && sleep $delay
    delay=$((delay * 2))
    attempt=$((attempt + 1))
  done
  return 1
}

retry_with_backoff 5 curl -f https://api.exchange.com/status
```

---

### Q17. How do you check disk usage and alert?
**Interviewer signal:** Can you write proactive monitoring?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
MOUNT=/var/log
THRESHOLD=85
USAGE=$(df -h "$MOUNT" | awk 'NR==2 {print $(NF-1)}' | sed 's/%//')

if [[ $USAGE -gt $THRESHOLD ]]; then
  echo "ALERT: ${USAGE}% (threshold ${THRESHOLD}%)" >&2
  mail -s "Disk Alert" ops@firm.com <<< "Usage: ${USAGE}%"
  exit 1
fi
echo "OK: ${USAGE}%"
```

---

### Q18. How do you safely delete old log files?
**Interviewer signal:** Do you write safe cleanup scripts?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_DIR=${LOG_DIR:?ERROR: not set}
DAYS=30

[[ -d "$LOG_DIR" && "$LOG_DIR" =~ /log/ ]] || { echo "Invalid dir" >&2; exit 1; }

find "$LOG_DIR" -type f \( -name "*.log" -o -name "*.gz" \) -mtime +$DAYS -print
# Verify output, then replace -print with -delete

find "$LOG_DIR" -type f \( -name "*.log" -o -name "*.gz" \) -mtime +$DAYS -delete
```
Always use `${VAR:?}`, validate path, test with `-print` first.

---

### Q19. How do you count rejects (35=3) by SenderCompID (49)?
**Interviewer signal:** Can you aggregate FIX data?

**Answer:**
```bash
grep -h "35=3" /var/log/oms/*.log | awk -F'\001' '
  {
    for(i=1;i<=NF;i++) {
      if($i~/^49=/) {
        sender=$i; sub(/^49=/,"",sender)
        count[sender]++; break
      }
    }
  }
  END { for(s in count) print s, count[s] }
' | sort -k2 -rn
```

---

### Q20. How do you tail a log and alert on patterns?
**Interviewer signal:** Can you write real-time monitoring?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
LOG=/var/log/oms/FIX01.log
tail -F "$LOG" | while IFS= read -r line; do
  if echo "$line" | grep -qE "REJECT|35=3"; then
    echo "ALERT: $line" >&2
    echo "$line" | mail -s "Reject Alert" ops@firm.com
  fi
done
```
`tail -F` follows even after rotation. Run as systemd service or in `screen`/`tmux`.

---

### Q21. How do you write a start/stop/status wrapper?
**Interviewer signal:** Can you encapsulate service control?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
SERVICE=oms-fix01
PIDFILE=/var/run/${SERVICE}.pid

start() {
  [[ -f "$PIDFILE" ]] && kill -0 $(cat "$PIDFILE") 2>/dev/null && return 1
  /opt/oms/bin/fixengine &
  echo $! > "$PIDFILE"
}

stop() {
  [[ -f "$PIDFILE" ]] || return 1
  kill $(cat "$PIDFILE"); rm -f "$PIDFILE"
}

status() {
  [[ -f "$PIDFILE" ]] && kill -0 $(cat "$PIDFILE") 2>/dev/null
}

case "${1:-}" in
  start) start ;;
  stop) stop ;;
  status) status ;;
  *) echo "Usage: $0 {start|stop|status}" >&2; exit 2 ;;
esac
```

---

### Q22. How do you handle SIGTERM gracefully?
**Interviewer signal:** Do you write interruptible logic?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
RUNNING=true

shutdown() { echo "Shutting down..." >&2; RUNNING=false; }
trap 'shutdown' TERM INT

while $RUNNING; do
  # ... work ...
  sleep 10
done
echo "Shutdown complete"
```

---

### Q23. How do you source a common library?
**Interviewer signal:** Do you modularize code?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
LIB=/opt/oms/lib/common.sh
[[ -f "$LIB" ]] || { echo "Library missing" >&2; exit 1; }
source "$LIB"
# Use library functions
check_heartbeat /var/log/oms/FIX01.log
```

---

### Q24. How do you run commands in parallel?
**Interviewer signal:** Do you understand job control?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail

for sess in FIX01 FIX02 FIX03; do
  process_session "$sess" &
done
wait  # wait for all background jobs

# With failure detection
pids=()
for sess in FIX01 FIX02 FIX03; do
  process_session "$sess" & pids+=($!)
done
for pid in "${pids[@]}"; do
  wait "$pid" || { echo "Job $pid failed" >&2; exit 1; }
done
```

---

### Q25. How do you validate user input?
**Interviewer signal:** Do you write defensive scripts?

**Answer:**
```bash
SESSION=${1:-}
[[ -z "$SESSION" ]] && { echo "ERROR: SESSION required" >&2; exit 2; }
[[ "$SESSION" =~ ^[A-Za-z0-9_]+$ ]] || { echo "Invalid format" >&2; exit 2; }
grep -q "^$SESSION|" /etc/oms/sessions.conf || { echo "Unknown session" >&2; exit 2; }
```
Always validate before using in commands (prevent injection).

---

### Q26. How do you rotate logs manually?
**Interviewer signal:** Do you understand log rotation mechanics?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
LOG=/var/log/oms/app.log
MAX_SIZE_MB=100
SIZE_MB=$(du -m "$LOG" | awk '{print $1}')

if [[ $SIZE_MB -ge $MAX_SIZE_MB ]]; then
  TIMESTAMP=$(date +%Y%m%d-%H%M%S)
  mv "$LOG" "${LOG}.${TIMESTAMP}"
  touch "$LOG"; chmod 640 "$LOG"
  gzip "${LOG}.${TIMESTAMP}"
fi
```
Better: use `logrotate` with `/etc/logrotate.d/` config.

---

### Q27. How do you write a deploy/rollback script?
**Interviewer signal:** Can you automate deployments safely?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
DEPLOY_DIR=/opt/oms
BACKUP_DIR=/opt/oms/backups
TIMESTAMP=$(date +%Y%m%d-%H%M%S)

deploy() {
  tar czf "$BACKUP_DIR/backup-${TIMESTAMP}.tar.gz" -C "$DEPLOY_DIR" .
  tar xzf "$1" -C "$DEPLOY_DIR"
  systemctl restart oms.service
  systemctl is-active oms.service || { rollback "$BACKUP_DIR/backup-${TIMESTAMP}.tar.gz"; return 1; }
}

rollback() {
  systemctl stop oms.service
  rm -rf "${DEPLOY_DIR:?}/"*
  tar xzf "$1" -C "$DEPLOY_DIR"
  systemctl start oms.service
}

case "${1:-}" in
  deploy) deploy "$2" ;;
  rollback) rollback "$2" ;;
  *) echo "Usage: $0 {deploy|rollback} <file>" >&2; exit 2 ;;
esac
```

---

### Q28. How do you sum a column of numbers?
**Interviewer signal:** Do you know awk aggregation?

**Answer:**
```bash
awk -F'|' '{sum+=$3} END {print "Total:", sum}' fills.txt

# Or from FIX log (tag 14 = CumQty)
grep "35=8" /var/log/oms/*.log \
  | awk -F'\001' '{for(i=1;i<=NF;i++) if($i~/^14=/) {sub(/^14=/,"",$i); sum+=$i}} END {print sum}'
```

---

### Q29. How do you handle configuration drift detection?
**Interviewer signal:** Can you write auditing scripts?

**Answer:**
```bash
#!/usr/bin/env bash
set -euo pipefail
BASELINE=/opt/oms/baseline
CONFIG=/etc/oms
DIFF_FOUND=0

for base in "$BASELINE"/*.conf; do
  current="$CONFIG/$(basename "$base")"
  [[ -f "$current" ]] || { echo "MISSING: $current" >&2; DIFF_FOUND=1; continue; }
  diff -q "$base" "$current" || { echo "DRIFT: $current" >&2; DIFF_FOUND=1; }
done

[[ $DIFF_FOUND -eq 0 ]] || exit 1
```

---

### Q30. How do you integrate with systemd?
**Interviewer signal:** Do you understand service management?

**Answer:**
**Script:** `/opt/oms/bin/start.sh` with `exec /opt/oms/bin/fixengine`.

**Unit file:** `/etc/systemd/system/oms.service`
```ini
[Unit]
Description=OMS FIX Engine
After=network.target

[Service]
Type=simple
User=omsuser
ExecStart=/opt/oms/bin/start.sh
Restart=on-failure
StandardOutput=journal

[Install]
WantedBy=multi-user.target
```
```bash
systemctl daemon-reload
systemctl enable --now oms.service
journalctl -u oms.service -f
```

---
