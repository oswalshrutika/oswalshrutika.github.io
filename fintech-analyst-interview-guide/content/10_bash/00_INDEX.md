# 10 — Bash Scripting for Trading Support

**Audience:** Technical Analyst / Production Support / Trading Systems Support (3–7 years), supporting OMS/FIX platforms (FlexTrade-style), US equities/options, RHEL/Rocky Linux environments.

**Note:** This chapter covers *authoring robust, reusable shell scripts* (shebang, `set` flags, functions, arg parsing, cron wrappers, exit codes, monitoring scripts). Ad-hoc command-line diagnosis (grep/awk/ss/lsof/strace) lives in chapter 05_linux.

| # | File | Purpose |
|---|------|---------|
| 00 | `00_INDEX.md` | This file — map, idiom-recall snippets, interviewer-signal guide |
| 01 | `01_comprehensive.md` | 40+ questions covering script fundamentals, quoting, control flow, robustness, OMS/FIX scenarios |
| 02 | `02_focused.md` | ~30 highest-likelihood questions with tighter answers |
| 03 | `03_quick_hit.md` | 25 rapid-fire Q&A for speed-drills (sub-30s answers) |
| 05 | `05_red_flags.md` | 12 anti-patterns: what NOT to say and why |
| 06 | `06_mock_interview.md` | 3 full mock dialogues (EOD log script, cleanup disaster postmortem, monitoring wrapper) |
| 07 | `07_exercises.md` | 15 hands-on coding problems with working solutions |

## How to use this pack

1. **Start with `01_comprehensive.md`** — read every question, note the "Interviewer signal" field to understand the real question behind the question.
2. **Drill the idiom-recall snippets below** until you can write them from memory; interviewers often ask "show me a safe script header" or "how do you handle temp files".
3. **Practice `07_exercises.md`** hands-on — write each script without looking at the answer, then diff.
4. **Read `05_red_flags.md`** to scrub common mistakes from your vocabulary.
5. **Run a mock interview** from `06_mock_interview.md` with a colleague or record yourself.
6. **Speed-drill with `03_quick_hit.md`** — set a 30s timer per question.

## Idiom-recall priority

Commit these snippets to muscle memory — they're universal in production-support scripting and interview live-coding:

```bash
#!/usr/bin/env bash
# Shebang for portability; env finds bash even if not in /bin/bash

set -euo pipefail
# -e  exit on any command failure (with gotchas; see set -e traps)
# -u  exit on undefined variable reference (catches typos)
# -o pipefail  pipeline fails if ANY command fails, not just the last

IFS=$'\n\t'
# Reset Internal Field Separator to newline+tab; prevents word-splitting on spaces in filenames

# Test with [[ ]] not [ ] (no word-splitting, supports &&, ||, regex =~)
if [[ -f "$file" && -s "$file" ]]; then

# Always quote variables to prevent word-splitting and globbing
echo "$var"
rm -rf "$DIR/"   # unquoted $DIR in rm -rf is a catastrophic mistake

# Command substitution (prefer $(...) over backticks)
now=$(date +%Y%m%d)

# Trap for cleanup on exit/error/interrupt
cleanup() { rm -rf "$TMPDIR"; }
trap 'cleanup' EXIT

# Safe read loop (IFS= prevents trimming whitespace, -r prevents backslash escaping)
while IFS= read -r line; do
  echo "$line"
done < input.txt

# Arrays
declare -a sessions=("FIX01" "FIX02" "FIX03")
for sess in "${sessions[@]}"; do  # quotes + [@] preserves elements with spaces
  echo "$sess"
done

# Getopts for argument parsing
while getopts "s:d:h" opt; do
  case $opt in
    s) SESSION=$OPTARG ;;
    d) DATE=$OPTARG ;;
    h) usage; exit 0 ;;
    *) usage; exit 1 ;;
  esac
done

# Parameter expansion with default
LOG_DIR=${LOG_DIR:-/var/log/oms}
# ${var:-default}  if var unset or null, use default
# ${var%%.*}       remove longest match from end (strip extension)
# ${var##*/}       remove longest match from start (basename)
# ${var//a/b}      replace all 'a' with 'b'

# Exit codes and checking command success
if ! grep -q "35=8" "$fix_log"; then
  echo "No fills found" >&2
  exit 1
fi
# $? holds exit code of last command: 0 = success, nonzero = failure

# Safe temp file/directory
TMPFILE=$(mktemp) || { echo "mktemp failed" >&2; exit 1; }
trap 'rm -f "$TMPFILE"' EXIT

# Single-instance cron lock with flock (prevents overlapping runs)
exec 200>/var/lock/my_script.lock
flock -n 200 || { echo "Another instance running" >&2; exit 1; }

# FIX log processing example: count rejects (35=3) per session
grep -h "35=3" /var/log/oms/*.log \
  | awk -F'\001' '{for(i=1;i<=NF;i++) if($i~/^49=/) print $i}' \
  | sort | uniq -c
```

## Interviewer-signal cheat sheet

| They ask about... | They actually want to know... |
|-------------------|-------------------------------|
| "How do you start a script?" | Do you know shebang, `set -euo pipefail`, and why each flag matters? |
| "How do you handle variables?" | Do you quote `"$var"` to prevent word-splitting? Do you use `${var:-default}`? |
| "How do you parse arguments?" | Do you use `getopts` (not manual `$1` checks), validate inputs, show usage? |
| "What if the script is already running?" | Do you know `flock` or PID files to enforce single-instance? |
| "How do you handle cleanup on failure?" | Do you use `trap 'cleanup' EXIT` to clean temp files even on error/SIGINT? |
| "How do you make this cron-safe?" | Do you set PATH, redirect stderr, use absolute paths, lock with flock? |
| "How do you test/debug a script?" | Do you know `bash -x`, `set -x`, `shellcheck`, and local test harnesses? |
| "Tell me about a script you wrote for log rotation." | Can you write EOD archive+gzip logic safely, check disk space, alert on failure? |
| "How do you count FIX message types?" | Can you parse SOH-delimited logs with awk, extract tag 35, and aggregate? |
| "What's your exit code strategy?" | Do you return meaningful codes (0=success, 1=error, 2=usage) and check them in callers? |
| "How do you handle a stuck FIX session?" | Can you write a health-check that greps heartbeat logs, compares timestamps, restarts, pages? |
| "Walk me through a monitoring script." | Do you design for idempotency, logging, alerting thresholds, and graceful degradation? |
