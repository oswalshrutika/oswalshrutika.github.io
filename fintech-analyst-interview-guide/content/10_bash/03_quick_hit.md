# Bash — Quick-Hit (25 Q&A)

### Q1. What shebang should every bash script start with?

**Answer:**
`#!/usr/bin/env bash` — uses `env` to find bash in `$PATH`, making the script portable across systems where bash may be in different locations.

---

### Q2. What does `set -euo pipefail` do?

**Answer:**
`-e` exits on error, `-u` exits on undefined variable, `-o pipefail` fails pipeline if any command fails (not just the last). Essential for catching errors early and preventing silent failures.

---

### Q3. Why quote variables (`"$var"`)?

**Answer:**
Prevents word-splitting on spaces and pathname expansion (globbing). Unquoted `$DIR` in `rm -rf $DIR/*` is catastrophic if `$DIR` is unset (expands to `/*`).

---

### Q4. How do you provide a default value for a variable?

**Answer:**
`VAR=${VAR:-default}` — if `VAR` is unset or null, use `default`. For required variables: `VAR=${VAR:?ERROR: VAR required}`.

---

### Q5. What's the difference between `[[ ]]` and `[ ]`?

**Answer:**
`[[ ]]` is bash-specific, supports `&&`/`||`/`=~`, no word-splitting. `[ ]` is POSIX, requires quoting, uses `-a`/`-o`. Always use `[[ ]]` in bash scripts.

---

### Q6. How do you parse command-line options?

**Answer:**
Use `getopts`:
```bash
while getopts "s:d:h" opt; do
  case $opt in
    s) SESSION=$OPTARG ;;
    d) DATE=$OPTARG ;;
    h) usage; exit 0 ;;
  esac
done
```

---

### Q7. How do you reference all positional parameters preserving spaces?

**Answer:**
`"$@"` expands to `"$1" "$2" "$3" ...` (each arg quoted separately). `"$*"` expands to `"$1 $2 $3"` (single string).

---

### Q8. How do you make a script exit immediately on undefined variables?

**Answer:**
`set -u` (or `set -o nounset`). Catches typos like `$LOG_FIL` instead of `$LOG_FILE`.

---

### Q9. How do you check if a command succeeded?

**Answer:**
```bash
if grep -q "pattern" "$file"; then
  # success
fi
```
Or check `$?`: `cmd; [[ $? -eq 0 ]] && echo "OK"`. Exit codes: 0=success, nonzero=failure.

---

### Q10. How do you safely create a temp file?

**Answer:**
`TMPFILE=$(mktemp)` and `trap 'rm -f "$TMPFILE"' EXIT`. `mktemp` creates unique file atomically, `trap` ensures cleanup on exit/error.

---

### Q11. What does `trap 'cleanup' EXIT` do?

**Answer:**
Registers `cleanup` function to run when script exits (normally, on error with `set -e`, or on interrupt). Used for temp file cleanup.

---

### Q12. How do you enforce single-instance execution for a cron job?

**Answer:**
```bash
exec 200>/var/lock/script.lock
flock -n 200 || exit 1
```
`flock -n` acquires non-blocking lock; exits if another instance holds it.

---

### Q13. How do you make a script cron-safe?

**Answer:**
Set `PATH` explicitly, use absolute paths, redirect output (`>> log 2>&1`), use `flock` for single-instance, test with `env -i`.

---

### Q14. How do you read a config file line-by-line?

**Answer:**
```bash
while IFS='|' read -r col1 col2 col3; do
  # process
done < config.txt
```
`IFS='|'` splits on delimiter, `-r` disables backslash escaping.

---

### Q15. How do you iterate over an array?

**Answer:**
```bash
declare -a arr=("a" "b" "c")
for item in "${arr[@]}"; do
  echo "$item"
done
```
Always quote `"${arr[@]}"` to preserve elements with spaces.

---

### Q16. How do you debug a bash script?

**Answer:**
`bash -x script.sh` (trace execution), or `set -x` / `set +x` in script. Use `shellcheck` for static analysis.

---

### Q17. How do you parse SOH-delimited FIX logs with awk?

**Answer:**
`awk -F'\001' '{for(i=1;i<=NF;i++) if($i~/^35=/) print $i}'` — `\001` is SOH, search for tag 35 (MsgType).

---

### Q18. How do you count FIX message types?

**Answer:**
```bash
awk -F'\001' '{
  for(i=1;i<=NF;i++) if($i~/^35=/) {
    sub(/^35=/,"",$i); count[$i]++
  }
} END {for(mt in count) print mt, count[mt]}'
```

---

### Q19. How do you process compressed logs?

**Answer:**
`zgrep` reads `.gz` files transparently: `zgrep "pattern" /var/log/*.gz`.

---

### Q20. How do you gzip yesterday's logs?

**Answer:**
```bash
DATE=$(date -d yesterday +%Y%m%d)
for log in /var/log/oms/*_${DATE}.log; do
  gzip -9 "$log"
done
```

---

### Q21. How do you safely delete old logs?

**Answer:**
```bash
LOG_DIR=${LOG_DIR:?}
find "$LOG_DIR" -name "*.log" -mtime +30 -delete
```
Always validate `$LOG_DIR` and test with `-print` first.

---

### Q22. How do you check disk usage and alert?

**Answer:**
```bash
USAGE=$(df -h /var/log | awk 'NR==2 {print $(NF-1)}' | sed 's/%//')
[[ $USAGE -gt 85 ]] && mail -s "Disk Alert" ops@firm.com <<< "Usage: ${USAGE}%"
```

---

### Q23. How do you run commands in parallel and wait?

**Answer:**
```bash
cmd1 &
cmd2 &
cmd3 &
wait  # waits for all background jobs
```

---

### Q24. How do you validate that a variable matches a pattern?

**Answer:**
`[[ "$VAR" =~ ^[A-Za-z0-9_]+$ ]]` — regex match, alphanumeric + underscore only.

---

### Q25. How do you source a library file?

**Answer:**
```bash
source /opt/oms/lib/common.sh
```
Or `. /opt/oms/lib/common.sh`. Check file exists first: `[[ -f "$LIB" ]] || exit 1`.

---
