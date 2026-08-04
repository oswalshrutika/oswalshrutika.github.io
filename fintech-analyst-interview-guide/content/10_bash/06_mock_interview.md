# Bash — Mock Interview

## Scenario 1: Live-Code EOD Log Archive Script

**Interviewer:** We need a cron script that runs at 2am daily to gzip and archive yesterday's FIX logs. The logs are in `/var/log/oms/` with names like `FIX01_20260802.log`. Move the gzipped files to `/var/log/oms/archive/`. The script should alert if no logs are found or if any step fails. Can you write this now?

**Candidate:** Sure. Let me start with the script header and set up safety flags.

```bash
#!/usr/bin/env bash
set -euo pipefail
```

**Interviewer:** Good. Why those specific flags?

**Candidate:** `-e` exits on error so failures don't cascade, `-u` exits on undefined variables to catch typos, and `-o pipefail` makes the entire pipeline fail if any command in it fails, not just the last one. This is critical for catching errors early in production automation.

**Candidate:** Now I'll set up the directories and calculate yesterday's date.

```bash
LOG_DIR=/var/log/oms
ARCHIVE_DIR=/var/log/oms/archive
DATE=$(date -d yesterday +%Y%m%d)  # GNU date; for BSD use date -v-1d

# Create archive directory if it doesn't exist
mkdir -p "$ARCHIVE_DIR"
```

**Interviewer:** Why quote `"$ARCHIVE_DIR"`?

**Candidate:** To prevent word-splitting and globbing. If `ARCHIVE_DIR` contained spaces or glob characters (unlikely here, but defensive), unquoted it would expand incorrectly. I quote all variable references by habit.

**Candidate:** Now I'll find and process yesterday's logs. I'll use `nullglob` so the glob expands to nothing if no logs match, rather than the literal pattern.

```bash
shopt -s nullglob
declare -a logs=("$LOG_DIR"/FIX*_${DATE}.log)

if [[ ${#logs[@]} -eq 0 ]]; then
  echo "ERROR: No logs found for $DATE" >&2
  mail -s "EOD Archive Alert: No logs" support@firm.com <<< "No logs found for $DATE"
  exit 1
fi

for log in "${logs[@]}"; do
  echo "Archiving $log"
  gzip -9 "$log"  # creates log.gz, removes original
  mv "${log}.gz" "$ARCHIVE_DIR/"
done

echo "Successfully archived ${#logs[@]} logs for $DATE"
exit 0
```

**Interviewer:** What happens if `gzip` fails? Does the script stop?

**Candidate:** Yes, because of `set -e`. If `gzip` fails (e.g., disk full), the script exits immediately with nonzero status. Cron will email the stderr output, alerting us to the failure.

**Interviewer:** What if the log is still being written to when this runs at 2am?

**Candidate:** Good point. The log rotation should have already happened — typically at midnight or 1am, the OMS rotates logs so `FIX01_20260802.log` is closed and a new `FIX01_20260803.log` is opened. This script runs at 2am to archive yesterday's closed logs. I'd validate with the team that log rotation happens before this script runs. If there's overlap risk, I'd add a check to ensure the log file hasn't been modified in the last hour using `find -mmin +60`.

**Interviewer:** How would you test this without waiting for 2am?

**Candidate:** I'd create test log files with a specific date pattern, set `DATE` to that date, and run the script interactively. For example:
```bash
touch /tmp/testlogs/FIX01_20260801.log /tmp/testlogs/FIX02_20260801.log
LOG_DIR=/tmp/testlogs ARCHIVE_DIR=/tmp/archive DATE=20260801 ./eod_archive.sh
```
I'd verify the `.gz` files appear in `/tmp/archive/` and that the originals are removed. Then I'd test the failure case — run with a date that has no logs and verify the alert email is sent.

**Interviewer:** What about preventing overlapping runs if the previous archive job is still running?

**Candidate:** I'd add `flock` at the top:
```bash
exec 200>/var/lock/eod_archive.lock
flock -n 200 || { echo "Another instance running" >&2; exit 1; }
```
This ensures only one instance runs at a time. If the previous run is stuck, this exits immediately instead of piling up processes.

**Interviewer:** Excellent. One more thing — how do you ensure disk space is sufficient before gzipping?

**Candidate:** I'd add a disk-usage check before the loop:
```bash
USAGE=$(df -h "$LOG_DIR" | awk 'NR==2 {print $(NF-1)}' | sed 's/%//')
if [[ $USAGE -gt 90 ]]; then
  echo "ERROR: Disk usage at ${USAGE}% — not enough space to gzip" >&2
  mail -s "EOD Archive Alert: Disk Full" support@firm.com <<< "Disk at ${USAGE}%"
  exit 1
fi
```
This prevents the script from starting if disk is above 90%, alerting us before the problem gets worse.

---

## Scenario 2: Postmortem — Cleanup Script Disaster

**Interviewer:** Last week, a script deleted the wrong directory in production. Here's the script. What went wrong?

```bash
#!/bin/bash
# Cleanup old FIX logs

rm -rf $LOG_DIR/archive/*
find $LOG_DIR/archive -name "*.gz" -mtime +30 -delete
```

**Candidate:** This is a disaster waiting to happen. Multiple critical issues:

**Candidate:** First, no shebang with `env`. Minor, but `#!/usr/bin/env bash` is more portable.

**Candidate:** Second, **no `set` flags**. No `-e`, so errors don't stop the script. No `-u`, so undefined variables expand to empty strings silently.

**Candidate:** Third, **`$LOG_DIR` is never defined in this script**. With `set -u`, this would exit with an error. Without it, `$LOG_DIR` expands to nothing, so the line becomes:
```bash
rm -rf /archive/*
```
If `/archive/` doesn't exist, this might fail. But if the script is run from `/`, it could delete `/archive/` if it exists, or worse, if there's a typo and `LOG_DIR` is supposed to be set earlier but isn't, this silently deletes the wrong path.

**Candidate:** Fourth, **no quoting** around `$LOG_DIR`. Even if `LOG_DIR` were set, unquoted expansion is dangerous with spaces or glob characters.

**Candidate:** Fifth, **no validation**. The script doesn't check if `LOG_DIR` is set, if it's a valid directory, or if it matches an expected pattern like `/log/`.

**Interviewer:** So how did this delete the wrong directory?

**Candidate:** Most likely, `LOG_DIR` was either:
1. Not set (so `$LOG_DIR` expanded to nothing, and the command became `rm -rf /archive/*` or worse).
2. Set incorrectly (e.g., `LOG_DIR=/` or `LOG_DIR=/opt`), and there was no validation.

Either way, `rm -rf` ran on an unintended path. Combined with no `set -u`, the script didn't exit on the undefined variable — it just kept running.

**Interviewer:** How would you fix this script?

**Candidate:** Here's the corrected version:

```bash
#!/usr/bin/env bash
set -euo pipefail

LOG_DIR=${LOG_DIR:?ERROR: LOG_DIR not set}

# Validate LOG_DIR exists and is absolute
if [[ ! -d "$LOG_DIR" ]]; then
  echo "ERROR: LOG_DIR does not exist: $LOG_DIR" >&2
  exit 1
fi

if [[ "$LOG_DIR" != /* ]]; then
  echo "ERROR: LOG_DIR must be an absolute path" >&2
  exit 1
fi

# Sanity check: LOG_DIR must contain /log/ or /archive/
if [[ ! "$LOG_DIR" =~ /(log|archive)/ ]]; then
  echo "ERROR: LOG_DIR does not look like a log directory: $LOG_DIR" >&2
  exit 1
fi

ARCHIVE_DIR="$LOG_DIR/archive"

# Validate archive dir exists
if [[ ! -d "$ARCHIVE_DIR" ]]; then
  echo "ERROR: Archive directory does not exist: $ARCHIVE_DIR" >&2
  exit 1
fi

echo "Deleting files older than 30 days in $ARCHIVE_DIR"

# Dry-run first
find "$ARCHIVE_DIR" -type f -name "*.gz" -mtime +30 -print

# Prompt for confirmation if interactive
if [[ -t 0 ]]; then
  read -r -p "Proceed? (yes/no): " confirm
  [[ "$confirm" == "yes" ]] || { echo "Aborted"; exit 0; }
fi

# Delete
find "$ARCHIVE_DIR" -type f -name "*.gz" -mtime +30 -delete
echo "Cleanup complete"
```

**Interviewer:** Walk me through the key changes.

**Candidate:** 
1. **`set -euo pipefail`** — catches errors, undefined variables, and pipe failures.
2. **`${LOG_DIR:?ERROR: LOG_DIR not set}`** — exits immediately if `LOG_DIR` is unset with a clear error message.
3. **Validation** — checks that `LOG_DIR` is a directory, is an absolute path, and matches a log-like pattern (`/log/` or `/archive/`).
4. **Quoting** — all variable references are quoted.
5. **Dry-run** — uses `find -print` to show what would be deleted before using `-delete`. In production, I'd test with `-print` first.
6. **Interactive confirmation** — if run interactively, prompts before deleting. Cron runs are non-interactive, so this is skipped automatically.

**Interviewer:** How would you prevent this from ever happening again?

**Candidate:** 
1. **Code review** — all production scripts reviewed by a second engineer.
2. **Static analysis** — run `shellcheck` on all scripts in CI/CD. It would flag the unquoted `$LOG_DIR`.
3. **Testing** — test scripts in a staging environment with realistic data before deploying to production.
4. **Immutable variables** — for critical paths, use `readonly LOG_DIR=/var/log/oms` so it can't be overridden.
5. **Least privilege** — run cleanup scripts as a non-root service account with restricted permissions.

---

## Scenario 3: Design a Monitoring Script

**Interviewer:** We have a FIX session that occasionally hangs — the process is running but not sending heartbeats. Design a monitoring script that:
1. Checks if the last heartbeat is older than 5 minutes.
2. If stale, restarts the session.
3. If the restart fails twice, pages the on-call engineer.
4. Runs every minute from cron without overlapping.

Walk me through your design.

**Candidate:** I'll break this into a health-check function, a restart function, a retry-with-alerting loop, and a single-instance cron wrapper.

**Candidate:** First, the script header and lock:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Single-instance lock
exec 200>/var/lock/monitor_fix_session.lock
flock -n 200 || { echo "Another instance running" >&2; exit 0; }

SESSION=${1:?Usage: $0 <session_id>}
LOG_FILE=/var/log/oms/${SESSION}.log
MAX_AGE_SEC=300  # 5 minutes
MAX_RETRIES=2
```

**Interviewer:** Why `exit 0` if the lock fails, not `exit 1`?

**Candidate:** If the previous instance is still running (because the health-check or restart is slow), failing with `exit 1` would trigger cron to send an alert email every minute. `exit 0` silently skips this run, since the previous instance is already monitoring. If the previous instance is stuck for a long time, we have a bigger problem that the on-call page will catch.

**Candidate:** Now the health-check function:

```bash
check_heartbeat() {
  if [[ ! -f "$LOG_FILE" ]]; then
    echo "ERROR: Log file not found: $LOG_FILE" >&2
    return 1
  fi
  
  # Extract timestamp of last heartbeat (35=0)
  local last_hb_time
  last_hb_time=$(grep "35=0" "$LOG_FILE" | tail -1 | awk '{print $1}')
  
  if [[ -z "$last_hb_time" ]]; then
    echo "ERROR: No heartbeats found in log" >&2
    return 1
  fi
  
  # Calculate age (assumes timestamp is epoch seconds)
  local now
  now=$(date +%s)
  local age=$((now - last_hb_time))
  
  if [[ $age -gt $MAX_AGE_SEC ]]; then
    echo "Heartbeat STALE: ${age}s old (max ${MAX_AGE_SEC}s)" >&2
    return 1
  fi
  
  echo "Heartbeat OK: ${age}s old"
  return 0
}
```

**Interviewer:** What if the timestamp format is ISO8601, not epoch?

**Candidate:** I'd convert it: `last_hb_time=$(date -d "$iso_timestamp" +%s)`. For this design, I'm assuming epoch for simplicity. I'd validate the log format with the team.

**Candidate:** Now the restart function with verification:

```bash
restart_session() {
  echo "Restarting $SESSION..."
  systemctl restart oms-${SESSION}.service
  sleep 5
  
  # Verify restart succeeded
  if systemctl is-active oms-${SESSION}.service > /dev/null; then
    echo "Restart successful"
    return 0
  else
    echo "Restart FAILED" >&2
    return 1
  fi
}
```

**Candidate:** Now the main logic with retry and paging:

```bash
# Check heartbeat
if check_heartbeat; then
  # All good
  exit 0
fi

# Heartbeat stale — attempt restart with retries
for attempt in $(seq 1 $MAX_RETRIES); do
  echo "Restart attempt $attempt/$MAX_RETRIES"
  
  if restart_session; then
    # Wait and verify heartbeat recovers
    sleep 10
    if check_heartbeat; then
      echo "Session recovered after restart"
      exit 0
    else
      echo "Session restarted but heartbeat still stale" >&2
    fi
  fi
  
  # If not the last attempt, wait before retrying
  if [[ $attempt -lt $MAX_RETRIES ]]; then
    echo "Waiting 10s before retry..." >&2
    sleep 10
  fi
done

# All retries failed — page on-call
echo "CRITICAL: Failed to recover $SESSION after $MAX_RETRIES attempts" >&2
mail -s "URGENT: $SESSION restart failed" oncall@firm.com <<EOF
Session: $SESSION
Heartbeat stale for more than ${MAX_AGE_SEC}s.
Restart attempted $MAX_RETRIES times, all failed.
Manual intervention required.
EOF

exit 1
```

**Interviewer:** Why verify the heartbeat again after restart?

**Candidate:** Because `systemctl is-active` only confirms the process is running, not that it's functioning correctly. The process could start but still not send heartbeats (e.g., stuck in init, network issue, config problem). Checking the heartbeat again ensures the session is actually recovered.

**Interviewer:** What if the session takes longer than 10 seconds to send the first heartbeat after restart?

**Candidate:** I'd increase the sleep or add a retry loop for the post-restart health-check with a longer timeout (e.g., 30 seconds). I'd also log a warning if the heartbeat is slow to recover, to track if this is a pattern.

**Interviewer:** How would you test this?

**Candidate:** 
1. **Simulate stale heartbeat** — stop the FIX session, let 5 minutes pass, run the script manually, verify it attempts restart.
2. **Simulate restart failure** — break the systemd service (e.g., invalid config), run the script, verify it retries and pages after 2 failures.
3. **Test lock** — run two instances simultaneously, verify the second one exits with "Another instance running".
4. **Cron test** — add to crontab with `*/1 * * * * /opt/oms/scripts/monitor.sh FIX01 >> /var/log/oms/monitor.log 2>&1`, monitor the log for a few minutes, verify no overlaps and that it exits quickly when healthy.

**Interviewer:** Great. One last question — what's your exit code strategy?

**Candidate:** 
- **`0`** — heartbeat healthy (no action needed) or session successfully recovered.
- **`1`** — recovery failed after all retries (triggers the page).
- **`0`** on lock conflict (to avoid alert spam).

Cron can be configured to alert only on nonzero exits, so only genuine failures trigger notifications.

---
