# TradePrep  /  Bash and Shell Scripting

Subject 13  •  9 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [13.01–06  Interpreter, variables and environment](#ch-13-01)

- [13.07–11  Quoting and arguments](#ch-13-07)

- [13.12–16  Streams, pipelines and exit status](#ch-13-12)

- [13.17–25  Branches, loops and function contracts](#ch-13-17)

- [13.26–34  Arrays, patterns and safe file reading](#ch-13-26)

- [13.35–39  Streaming text and filename pipelines](#ch-13-35)

- [13.40–46  Failure handling, locks and concurrent jobs](#ch-13-40)

- [13.47–53  Running a script as a production job](#ch-13-47)

- [13.lab  Twelve Bash checks on a fictional trading day](#ch-13-lab)

---

<a id="ch-13-01"></a>

## 13.01–06  Interpreter, variables and environment

A start-of-day script runs from a terminal and fails under a scheduler. Recreate the interpreter, working directory and environment before changing business logic.

### Which program actually runs a shell script?

**Syllabus**  13.01  Shell fundamentals · 13.02  Bash versus sh · 13.03  Script execution and shebang

A shell parses commands, expands words, arranges descriptors and executes builtins or external programs. sh names a portable shell interface and may resolve to dash or another implementation. Bash adds arrays, extended tests and process substitution. For a directly executed file the operating system reads the shebang and requires executable permissions. Invoking sh file forces sh even if the first line requests Bash.

~~~bash
#!/usr/bin/env bash
printf 'interpreter=%s cwd=%s\n' "$BASH_VERSION" "$PWD"
~~~

The env form selects Bash through PATH. A controlled service may pin an absolute approved interpreter. Check line endings, permissions and mount flags. Sourcing a file runs it inside the current shell, allowing its variable and directory changes to persist.

**Interview follow-up**  Why can a script fail with a bad interpreter when Bash exists?

A carriage return can become part of the shebang argument or path. Inspect bytes and use the intended file format.

### When does a child receive a variable?

**Syllabus**  13.04  Variables · 13.05  Environment variables · 13.06  Exporting variables

A normal shell assignment creates or changes shell state without spaces around the equals sign. export marks a variable for inheritance by subsequently executed programs. A command prefix can set it just for one invocation. The child receives a copy. It cannot update its parent’s environment by assigning a new value.

~~~bash
desk=ALPHA
export desk
desk=BETA bash -c 'printf "%s\n" "$desk"'
printf '%s\n' "$desk"
~~~

The child prints BETA and the parent ALPHA. Avoid dumping the full environment because other entries may contain credentials.

**Interview follow-up**  How can a function deliberately affect its caller?

It executes in the current shell unless isolated. Use local variables for internal state and a documented output or status contract.

### Quick revision

Identify the interpreter and process boundary. Test with the same environment the scheduler supplies.

### Solved practice

**A script uses a Bash array and fails only under sh report.sh. Why did editing the shebang fail?**

Hint — Locate who chooses the interpreter.

**Solution**  The explicit sh invocation overrides the shebang. Run the script under the required Bash version or replace extensions with portable syntax and retest using the scheduler command.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

---

<a id="ch-13-07"></a>

## 13.07–11  Quoting and arguments

A pathname containing a space can turn one authorized input into two arguments. Keep each value separate from shell syntax.

### What expansions can change a command’s arguments?

**Syllabus**  13.07  Quoting and escaping · 13.08  Command substitution · 13.09  Arithmetic operations

Single quotes preserve literal characters. Double quotes allow parameter, arithmetic and command substitution while normally preserving each resulting word. Backslash escapes the next special character in its applicable context. An unquoted variable can be split by IFS and expanded as a filename pattern. Command substitution removes trailing newlines. Capture binary data in a file instead.

~~~bash
label='Desk A *'
printf '<%s>\n' "$label"
stamp=$(date -u +%Y%m%d) || exit 2
n=08
[[ $n =~ ^[0-9]{1,6}$ ]] || exit 2
printf '%d\n' "$((10#$n + 1))"
~~~

The numeric result is 9. Bash arithmetic uses integers and a leading zero can indicate octal. Validate bounded decimal text before arithmetic. Use an exact decimal library for money with fractional units.

**Preserve argument boundaries**  A path named desk A.log must reach a utility as one argument. Quote variable expansions, pass a Bash array as "${files[@]}" and use -- where supported before filenames. A test that prints each argument between brackets catches accidental splitting, empty values and wildcard expansion before a report touches real files.

**Interview follow-up**  Why avoid building and evaluating a command string?

It reinterprets data as shell code. Build an array of arguments and execute the fixed program with quoted array expansion.

### How do you forward arguments without losing empty values?

**Syllabus**  13.10  Positional parameters · 13.11  Special variables

$0 identifies the invocation, $1 the first argument, ${10} the tenth and $# the count. Quoted "$@" expands each original argument separately. Quoted "$*" joins using the first IFS character. shift discards leading positional arguments. $? is the last status and $! the most recent asynchronous PID. Capture both immediately. $$ identifies the invoking shell process and can remain unchanged in a subshell.

~~~bash
show_args() {
  printf 'count=%s\n' "$#"
  printf '[%s]\n' "$@"
}
show_args 'A B' '' '*.log'
~~~

**Interview follow-up**  What changes if you call another command before inspecting $?

It overwrites the status. Branch directly on the original command or store its status before logging.

### Quick revision

Preserve boundaries, validate before numeric interpretation and pass argument vectors without re-parsing.

### Solved practice

**Forward three inputs, including a blank value and a literal asterisk. What output verifies the example?**

Hint — Count the fields rather than visible words.

**Solution**  The count is three, followed by [A B], [], and [*.log]. A wildcard must never expand to actual files.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU — Bash manual](https://www.gnu.org/software/bash/manual/bash.pdf)

---

<a id="ch-13-12"></a>

## 13.12–16  Streams, pipelines and exit status

An empty report can mean no rejects or a failed producer. Keep data, diagnostics and exit status separate.

### Why does redirection order matter?

**Syllabus**  13.12  Input and output · 13.13  Standard input, output and error · 13.14  Redirection

Standard input, output and error use descriptors 0, 1 and 2. A command can read data through standard input and reserve standard error for diagnostics. A single greater-than opens or truncates an output, a double greater-than appends. Redirections are processed left to right.

~~~bash
emit() { printf 'E1\n'; printf 'warning\n' >&2; }
emit > both.log 2>&1
emit 2>&1 > rows.log
~~~

In the first call error duplicates the already redirected output. In the second error duplicates the original output and only E1 reaches rows.log. Reading and redirecting back into the same input path can destroy the input before processing.

**Interview follow-up**  How do you prevent a partial report from becoming visible?

Write to a private staging file on the destination filesystem, validate it and rename atomically. Address durability and locking separately.

### How do you distinguish a failed pipeline from no matches?

**Syllabus**  13.15  Pipes · 13.16  Exit codes

A pipe connects one program’s output to the next input. By default Bash returns the last stage’s status. With pipefail it returns the rightmost nonzero status or zero. Capture PIPESTATUS before any further command resets it. grep returns 1 for no matches and ordinarily 2 for an error in GNU grep. A task can accept no matches while still failing on an unreadable input.

~~~bash
printf 'OK\n' | grep 'REJECT' | wc -l
status=("${PIPESTATUS[@]}")
printf 'stages %s\n' "${status[*]}"
~~~

With errexit disabled the example prints zero and stages 0 1 0. An early consumer such as head may intentionally close its pipe and cause upstream SIGPIPE. Decide success according to the pipeline’s contract.

**Interview follow-up**  Why does a variable set inside a piped while loop sometimes disappear?

Pipeline components normally run in separate shell environments. Redirect a file into the loop when the parent needs its final state.

### Quick revision

Treat status as structured information. An empty result can be legitimate only after successful input validation.

### Solved practice

**A missing file feeds grep then wc. The count is zero. What should the job publish?**

Hint — Inspect both stage statuses.

**Solution**  Publish a failed or unknown check. Preserve the error and last valid report with its age. Never call the batch clean just because wc succeeded.

**A three-stage Bash pipeline reports statuses 0, 1, 0. What does the scheduler see?**

Hint — Distinguish pipefail from the default.

**Solution**  Normally the last stage returns zero. With pipefail the rightmost nonzero status is 1. Inspect the middle command’s documented meaning before classifying the business outcome.

### Five-stage interview · A green pipeline produced a partial report

Try each question aloud before checking the reasoning. Related practice is in Project 18.

#### 1. Why can a shell report success after its input command fails?

In Bash the usual pipeline status comes from the last command. A counter can read an empty stream and exit successfully even when upstream extraction failed. Distinguish a valid zero from incomplete input before publishing any operational report.

#### 2. How can you reproduce it safely?

In a disposable Bash shell run false followed by a pipe into wc -l. The counter prints zero. Repeat after set -o pipefail. The pipeline now returns a nonzero result. The printed count alone contains no information about input completeness.

#### 3. How do you determine which stage failed?

Immediately copy the Bash array with statuses=("${PIPESTATUS[@]}") after the pipeline, before another command replaces it. Inspect each index. When using errexit, put the pipeline in a tested conditional and capture statuses first in the relevant branch.

#### 4. Grep returns 1. Is the report broken?

For grep, 1 normally means there was no matching line. Verify that extraction and file reads succeeded, then apply the business rule for an empty set. Treat an actual grep error separately. An unconditional success fallback could conceal missing input.

#### 5. How do you prevent readers from picking up half the output?

Write to a unique temporary file in the destination filesystem, validate record count, cutoff and status, then rename under single-writer control. Retain the last known good version with its as-of time. Atomic visibility and durable storage after a crash are separate requirements.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [Bash / Shell options and errexit exceptions](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

---

<a id="ch-13-17"></a>

## 13.17–25  Branches, loops and function contracts

A readiness script must distinguish absent data, unhealthy state and tool failure. Give each a stable outcome.

### How do you express a reliable decision?

**Syllabus**  13.17  Conditional statements · 13.18  File and string tests · 13.19  Numeric comparisons · 13.20  Case statements

Use if, elif and else with command success. A portable test requires separate arguments and spaces around brackets. In Bash, double brackets suppress normal word splitting and pathname expansion. Use -f for regular files, -r for apparent readability, -s for nonempty size and -z for empty strings. Validate integer text before numeric comparisons. String ordering can put 10 before 2. A case statement selects the first matching pattern.

~~~bash
check_age() {
  local age=$1
  case "$age" in ''|*[!0-9]*|???????*) return 2 ;; esac
  if (( 10#$age > 30 )); then return 1; fi
  return 0
}
~~~

The function accepts zero to thirty seconds, reports stale with 1 and invalid input with 2. A prior file test cannot guarantee a later open succeeds. Handle the actual open failure.

**Interview follow-up**  Why avoid a bare arithmetic increment under errexit?

A standalone arithmetic command can return failure when its evaluated value is zero. Use assignment or explicitly handle the status.

### Which loop fits a bounded dependency check?

**Syllabus**  13.21  For loops · 13.22  While and until loops

A for loop visits a fixed list or array. while repeats while a command succeeds. until retries while it fails. Bound waits by a deadline and cap individual command durations. Distinguish permanent failure from temporary startup. A timeout around the entire job protects against a dependency hanging inside one iteration.

~~~bash
for age in 4 32 invalid; do
  if check_age "$age"; then printf 'ready\n'
  else rc=$?; printf 'hold code=%d\n' "$rc"; fi
done
~~~

**Interview follow-up**  What does the example print?

Ready for 4, hold code 1 for 32 and hold code 2 for invalid. The caller keeps validation errors separate.

### How should a shell function return a value?

**Syllabus**  13.23  Functions · 13.24  Return values · 13.25  Local and global variables

return communicates a small exit status. Write data to stdout and diagnostics to stderr. local limits variable lifetime within Bash function scope, although called functions can see dynamically scoped locals. Keep shared state explicit. Declare a local separately from a fallible command substitution so the declaration cannot obscure the command’s failure.

**Interview follow-up**  Why use return instead of exit in a reusable helper?

exit can terminate the entire caller. A function status lets the caller choose retry, degradation or termination.

### Quick revision

Assign meaning to every expected status and bound every retry. Keep the output channel clean.

### Solved practice

**A timestamp is 000031 seconds old. How does check_age classify it?**

Hint — The limit applies to decimal seconds.

**Solution**  Six digits pass validation. Explicit base ten makes 31 greater than 30 and the function returns 1. A seventh digit would trigger the size guard.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU — Bash manual](https://www.gnu.org/software/bash/manual/bash.pdf)

---

<a id="ch-13-26"></a>

## 13.26–34  Arrays, patterns and safe file reading

A batch checker needs to retain paths with spaces, distinguish missing settings and handle a final line with no newline.

### How do you represent ordered inputs and counters?

**Syllabus**  13.26  Indexed arrays · 13.27  Associative arrays

An indexed array stores elements under integer indices and can be sparse. Expand with quoted ${files[@]} to keep each path intact. Associative arrays in Bash 4 or newer use string keys. They are convenient for bounded category counts but have no business-defined iteration order. Sort keys for reproducible reports.

~~~bash
files=('day 1.log' 'day 2.log')
printf '%s\n' "${files[@]}"
# The following three lines require Bash 4 or newer.
declare -A counts
for key in ACK ERR ACK; do counts[$key]=$(( ${counts[$key]:-0} + 1 )); done
printf '%d\n' "${counts[ACK]}"
~~~

**Interview follow-up**  What if the deployment has Bash 3.2?

Use an awk associative array or require and test a pinned newer interpreter. Do not assume the interactive Bash is the scheduled one.

### Where do shell patterns differ from regular expressions?

**Syllabus**  13.28  String manipulation · 13.29  Parameter expansion · 13.30  Globbing · 13.31  Regular expressions

Parameter expansion can supply a default when unset or empty with :-, require a value with :?, trim a prefix with # and a suffix with %. A double marker removes the longest match. A glob such as *.log matches filenames using shell rules. Without nullglob an unmatched pattern may remain literal. A Bash regular expression inside double brackets uses =~ and supports anchors and repetition. Quote the value, leave the regex variable unquoted when it represents a pattern.

~~~bash
path='/desk/close.v2.log'
name=${path##*/}
printf '%s\n' "${name%.*}"
pattern='^[A-Z]{2}[0-9]{4}$'
[[ AB0123 =~ $pattern ]] && printf 'valid\n'
~~~

**Globbing**  The shell expands an unquoted pattern before starting the command. In default Bash an unmatched pattern can survive literally. With nullglob it may produce no arguments, which some tools interpret as a request to read stdin. Build the input array, check its length and report a missing delivery explicitly before processing.

**Interview follow-up**  What does a default hide?

An omitted date can silently become today during a historical replay. Require explicit business dates for publishing jobs.

### How do you preserve whitespace and backslashes?

**Syllabus**  13.32  Here documents · 13.33  Reading files safely · 13.34  Field separators

~~~bash
while IFS= read -r line || [[ -n $line ]]; do
  printf '[%s]\n' "$line"
done <<'DATA'
  Desk A\close
$literal
DATA
~~~

An empty IFS prevents trimming. The -r option preserves backslashes. The second condition processes a nonempty unterminated final line. Quoting the here-document delimiter disables expansion of its body. For a simple fixed delimiter, set IFS only on the read command. Shell splitting cannot reliably parse quoted CSV containing commas or newlines.

**Interview follow-up**  How do you handle paths containing newlines?

Use a NUL-delimited source and compatible reader. A newline-delimited file list cannot represent every pathname unambiguously.

### Quick revision

Choose an array for arguments, a suitable parser for records and a precisely scoped pattern for validation.

### Solved practice

**Given /desk/in/fill.2026.csv, remove only the directory and final extension.**

Hint — Apply two parameter expansions.

**Solution**  Strip the longest prefix ending in slash, then the shortest suffix matching dot and any characters. The result is fill.2026.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU — Bash manual](https://www.gnu.org/software/bash/manual/bash.pdf)

---

<a id="ch-13-35"></a>

## 13.35–39  Streaming text and filename pipelines

A 40 GB gateway log contains a handful of reject reasons. Avoid loading the entire file or starting a new process per record.

### Which work belongs in grep, sed or awk?

**Syllabus**  13.35  grep · 13.36  sed · 13.37  awk

grep -F searches literal text and grep -E interprets extended regular expressions. sed performs line transformations or selection. awk evaluates field and record conditions and retains state across rows. Select the cheapest safe filter and parse the field that carries business meaning. Printing only an allowlist is safer than attempting to remove every secret from raw logs.

~~~bash
printf '%s\n' 'E1|ACK|0' 'E2|REJ|PRICE' 'E3|REJ|PRICE' |
awk -F '[|]' 'NF==3 && $2=="REJ" {n[$3]++} END{for(x in n) print x,n[x]}'
printf '%s\n' '  ALD  ' | sed -E 's/^[[:space:]]+//;s/[[:space:]]+$//'
~~~

The first result is PRICE 2 and the second ALD. For production count malformed records separately. Retaining a counter per reason is bounded only when the vocabulary is bounded.

**Interview follow-up**  Why might a fast text prefilter lose records?

Encoded values, multi-line events and rotated records can break line assumptions. Validate the format and compare input control totals first.

### How do you scale a count beyond memory?

**Syllabus**  13.38  sort and uniq · 13.39  find and xargs

sort can spill sorted runs to disk, then merge them. uniq only combines adjacent equal lines. Set consistent collation and a private temporary area with monitored free space. For many paths use find with a batched exec form or NUL-delimited xargs. Limit fan-out to avoid overwhelming storage. Batches produce partial counts, so aggregate again by the same key.

~~~bash
find ./fixtures -type f -name '*.log' -exec awk '$1=="ERROR"{print $3}' {} + |
  LC_ALL=C sort | uniq -c
~~~

**Bound the grouping key**  Counting five severity levels with awk requires at most five counters. Counting one unique order ID per row can grow with the entire file. For that job use a disk-backed aggregation or a controlled external sort and grouped count. Set an explicit locale for consistent ordering and verify temporary storage before the run.

**Interview follow-up**  What could inflate a count even with correct syntax?

A file can rotate during discovery or replay the same event. Freeze the input manifest and distinguish observed log lines from unique economic events.

### Quick revision

Stream bounded summaries, sort only necessary fields, and make partial failure visible.

### Solved practice

**One file contains 3 STALE lines and another 5. Both contain the same two retry IDs. What does the pipeline establish?**

Hint — Separate lines from independent incidents.

**Solution**  It proves eight matching lines for the fixed input. If exactly two IDs overlap once and all others are unique, six distinct events remain. Incident grouping needs a separate definition.

### Further reading

- [GNU / awk programming](https://www.gnu.org/software/gawk/manual/gawk.html)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU / Finding files](https://www.gnu.org/software/findutils/manual/html_mono/find.html)

---

<a id="ch-13-40"></a>

## 13.40–46  Failure handling, locks and concurrent jobs

A report job that exits successfully after losing a worker is more dangerous than an explicit failure. Design cleanup and publication together.

### Why is strict mode insufficient?

**Syllabus**  13.40  Error handling · 13.41  set options and their limitations · 13.42  trap and signal handling

set -u treats many unset expansions as errors, pipefail exposes pipeline failures and -e exits on some unhandled failures. Conditions, parts of AND/OR lists, inverted commands and functions evaluated in tests have exceptions. Command substitution can have different errexit behavior. Check critical operations directly. Log the stage before exiting while retaining the original status.

A trap can request shutdown for TERM or INT and clean up on EXIT. SIGKILL and power loss cannot run cleanup. On restart inspect staged artifacts and a durable completion marker. Never infer success simply because a temporary file exists.

**Interview follow-up**  Why is if ! command followed by rc=$? misleading?

The inversion already turned failure into success. Use an explicit else branch to collect the original status.

### How do you prevent overlapping publication?

**Syllabus**  13.43  Temporary files · 13.44  File locking

In a private controlled directory, create a unique staging file with mktemp and restrictive umask. On a Linux filesystem supporting the required semantics, use flock on an open descriptor so contenders serialize on the same file. Keep the lock file stable. A child can inherit a descriptor and unexpectedly extend the lock. Test the actual filesystem and use a transactional coordinator for multi-host ownership when local locks are insufficient.

~~~bash
# Run inside a private exercise directory on Linux with util-linux.
umask 077
exec 9>report.lock || exit 2
flock -n 9 || exit 75
tmp=$(mktemp ./report.XXXXXXXX) || exit 2
trap 'rm -f -- "$tmp"' EXIT
printf 'date,count\n2026-06-15,2\n' > "$tmp" || exit 2
[[ $(wc -l < "$tmp") -eq 2 ]] || exit 2
mv -- "$tmp" report.csv || exit 2
~~~

**Interview follow-up**  What failure does locking leave unresolved?

A second run after the first exits can repeat a delivery. Use a durable delivery ID and check the receiver’s outcome as well.

### How do you propagate background worker failures?

**Syllabus**  13.45  Background execution · 13.46  Concurrent jobs

Start a bounded number of independent jobs with ampersand, save each PID immediately and wait for each explicitly. Use separate result paths and merge in deterministic order only after validation. A bare wait can mask individual errors. On interruption stop only children owned by this run and account for partial work.

~~~bash
pids=()
for rc in 0 3 0; do (exit "$rc") & pids+=("$!"); done
bad=0
for pid in "${pids[@]}"; do
  if wait "$pid"; then :; else bad=$((bad+1)); fi
done
printf 'failed=%s\n' "$bad"
~~~

**Interview follow-up**  Why not launch a job per input file?

Process, descriptor, storage and database limits may collapse together. Bound concurrency by the slowest resource and track queue age.

### Quick revision

Check critical statuses explicitly, give each run an owner and promote only validated output.

### Solved practice

**One of three workers exits 3 after creating a partial report. What should happen?**

Hint — Count terminated workers and successful partitions separately.

**Solution**  The example prints failed=1. Withhold the combined report, identify the failed partition, retain approved diagnostics and retry against the same sealed input. Publish once after checking all totals.

### Further reading

- [Bash / Shell options and errexit exceptions](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)
- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)

---

<a id="ch-13-47"></a>

## 13.47–53  Running a script as a production job

Build an end-of-day job that can explain every result without exposing confidential order data.

### Which evidence belongs in routine logs?

**Syllabus**  13.47  Logging · 13.48  Script debugging · 13.49  Cron integration

Write UTC time, business date, run ID, input revision, step, count, duration and outcome. Keep structured results on stdout and diagnostics on stderr. Use bash -n for syntax. Trace selected harmless sections with set -x only on fictional data because expansion can reveal secrets. Reproduce with the scheduler’s user, PATH, locale, timezone and working directory.

A cron entry such as 15 18 * * 1-5 runs at 18:15 on configured weekdays under the relevant scheduler’s time rules. Use an absolute script path and explicit destination for diagnostics. Percent signs can have special meaning in crontabs. Put formatting in the script. Check holiday and upstream completion inside the job.

**Interview follow-up**  How do you detect a job that never started?

An independent deadline monitor checks for an expected run or success record. Logging failures inside the absent process cannot raise this alarm.

### How should configuration and credentials enter a script?

**Syllabus**  13.50  Configuration files · 13.51  Secure handling of credentials

Parse a small allowlist of validated settings from a restricted file. Sourcing it executes shell code. Separate data paths and thresholds from secrets. Prefer managed identities or a restricted runtime credential file, avoid command arguments and tracing, and rotate without logging values. Refuse unexpected paths or a writable-by-others configuration.

**Interview follow-up**  What should a failed secret lookup do?

Stop the affected operation with a classified error. Keep the last verified status visibly stale and alert the owning team.

### When should the team replace a shell pipeline?

**Syllabus**  13.52  Performance considerations · 13.53  Production scripting best practices

One awk scan often beats a shell loop starting three programs per line. Compare elapsed time, CPU, peak memory and temporary storage on representative data. Move complex quoting, nested JSON, exact decimals, durable state, concurrency or resumable APIs into a tested language library. Keep Bash as the small scheduling boundary.

**Performance considerations**  A shell loop that starts a subprocess for each of 200,000 lines pays 200,000 startup costs. Prefer one streaming pass. Benchmark the same input, compare output counts and capture wall time, CPU and peak temporary space. Limit parallel readers when logs share a busy volume.

**Interview follow-up**  How do you release a change safely?

Compare old and new results on the same immutable inputs, including empty, malformed, late and duplicate cases. Run in shadow mode, document rollback and reconcile after switching.

### Quick revision

Make failures independently observable. Use Bash where the process boundary is the main abstraction.

### Solved practice

**A report takes 12 minutes with a ten-minute schedule and silently skips when locked. How do you alert?**

Hint — Monitor useful outputs.

**Solution**  Count lock conflicts and monitor age of the newest verified business result. Adjust schedule or capacity, and make skipped dates recoverable by run key.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [Bash / Shell options and errexit exceptions](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

---

<a id="ch-13-lab"></a>

## 13.lab  Twelve Bash checks on a fictional trading day

Download desk.sh below and run bash desk.sh. It creates and removes its own sample directory. A successful script run means the checks executed, even when the sample contains a HOLD. Use individual names to rehearse one check.

### How do you keep four host checks independent?

**Syllabus**  Process health checker · Disk utilization monitor · Memory monitor · Service status checker

The process check requires one desk worker, an acceptable state and a recent heartbeat. Disk flags each mount at 85% or more. Memory reports available over total and service prints manager status. The sample shows OK, /logs at 87%, 12.5% available memory and two active services. In deployment replace the fixtures with validated, read-only observations and report missing observations separately.

**Interview follow-up**  Which input should trigger a capacity page first?

Compare growth rate, remaining bytes, pressure, business criticality and time to intervention. A fixed percent alone cannot rank urgency.

### What does each data quality check prove?

**Syllabus**  FIX session log analyzer · Error frequency report · Scheduled file validation · Log archival utility

The FIX input is a simplified session, sequence and type stream starting at one. The high-water scan flags the first hole and an old delivery. It does not implement FIX recovery. Error frequency counts categories. The scheduled file check validates date, column count, rows and quantity. The archive check reads each compressed member back and compares bytes while preserving originals.

**Interview follow-up**  Why retain the uncompressed input until validation?

A successful archiver can still consume the wrong files. Compare member names, contents and manifest against the correct batch.

### Why can a morning checklist pass process checks and still block trading?

**Syllabus**  Start-of-day checklist · End-of-day reconciliation · Application readiness checker · Alert aggregation utility

The checklist combines process, dated file and business readiness. The report service is active but stale. End-of-day reconciliation compares quantities across the union of execution IDs. Alert aggregation groups by source and failure class so repeated timeouts do not drown a different fault. Production checks also need timestamps, expiry, an exit contract for HOLD and permission-aware escalation.

**Practice file**  desk.sh

~~~bash
#!/usr/bin/env bash
# Bash 3.2+ practice on fixed, fictional inputs. No service changes.
set -eu
set -o pipefail
umask 077
export LC_ALL=C
base=$(mktemp -d "${TMPDIR:-/tmp}/desk.XXXXXXXX") || exit 2
base=$(cd "$base" && pwd -P) || exit 2
cleanup() {
    for item in workers disks ram services session.log app.log trades.csv local.txt broker.txt logs.tgz; do
        rm -f -- "$base/$item"
    done
    rmdir "$base"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
cd "$base" || exit 2
printf '%s\n' '101 desk R 4' '102 audit S 45' > workers
printf '%s\n' '/logs 87' '/data 40' > disks
printf '%s\n' '16384 2048' > ram
printf '%s\n' 'gateway active ready' 'report active stale' > services
printf '%s\n' 'A|1|A' 'A|2|0' 'A|4|8' 'A|4|8' 'B|1|A' > session.log
printf '%s\n' 'ERROR A TIMEOUT' 'INFO B OK' 'ERROR A TIMEOUT' 'ERROR B STALE' > app.log
printf '%s\n' '2026-06-15,ALD,400' '2026-06-15,ALD,600' > trades.csv
printf '%s\n' 'E1 400' 'E2 600' > local.txt
printf '%s\n' 'E1 400' 'E2 500' 'E3 100' > broker.txt
do_check() {
    case "$1" in
      process) awk '$2=="desk" && $3!="Z" && $4<10 {n++}
                     END{print (n==1?"OK":"CHECK")}' workers ;;
      disk) awk '$2>=85{print "HIGH",$1,$2"%"}' disks ;;
      memory) awk '$1>0{printf "available %.1f%%\n",100*$2/$1}' ram ;;
      service) awk '{print $1,$2}' services ;;
      fix) awk -F '[|]' '{s=$1;n=$2+0
              if(n>last[s]+1) print s,"gap",last[s]+1,n-1
              if(n<=last[s]) print s,"old",n
              if(n>last[s]) last[s]=n}' session.log ;;
      errors) awk '$1=="ERROR"{print $3}' app.log | sort | uniq -c ;;
      file) awk -F, 'NF!=3 || $1!="2026-06-15" || $3!~/^[0-9]+$/ {bad=1}
            {qty+=$3} END{print ((!bad && NR==2 && qty==1000)?"OK":"BLOCK")}' trades.csv ;;
      archive) tar -czf logs.tgz app.log session.log
               tar -xOzf logs.tgz app.log | cmp - app.log || return 2
               tar -xOzf logs.tgz session.log | cmp - session.log || return 2
               echo VERIFIED ;;
      sod) do_check process; do_check file; do_check ready ;;
      eod) awk 'FILENAME==ARGV[1]{a[$1]+=$2;all[$1]=1;next}
               {b[$1]+=$2;all[$1]=1}
               END{for(k in all) if(a[k]!=b[k])print k,(a[k]-b[k])}' local.txt broker.txt | sort ;;
      ready) awk '{print $1,($2=="active" && $3=="ready")?"READY":"HOLD"}' services ;;
      alerts) awk '$1=="ERROR"{key=$2"/"$3;n[key]++}
              END{for(k in n)print k,n[k]}' app.log | sort ;;
      *) printf 'Unknown check: %s\n' "$1" >&2; return 64 ;;
    esac
}
if [[ $# == 0 ]]; then
    set -- process disk memory service fix errors file archive sod eod ready alerts
fi
for name in "$@"; do
    printf '\n[%s]\n' "$name"
    do_check "$name"
done
~~~

**Interview follow-up**  What test should follow a repair?

Repeat the same frozen input to verify diagnosis, then run a corrected fixture. Assert both that the intended break disappears and that unrelated breaks remain.

### Quick revision

Separate successful execution of the checker from healthy business status. Inspect each named output before enabling any action.

### Solved practice

**Run bash desk.sh fix errors. Which sequence and category need attention?**

Hint — Look at both the high-water mark and repeated sequence.

**Solution**  A lacks 3 when 4 arrives, then receives an old 4. TIMEOUT occurs twice and STALE once. Verify the missing range before treating the duplicate as a new event.

**Run bash desk.sh eod. Totals are 1,000 on both sides. What remains?**

Hint — Group by execution identity.

**Solution**  Local minus broker is +100 for E2 and −100 for E3. Aggregate totals cancel the discrepancy. Check the event history and correction references.

**Run bash desk.sh sod alerts. Which condition should block a dependent report?**

Hint — Separate service state from freshness.

**Solution**  The report service is stale and prints HOLD. Verify the report source before release. Grouped alerts show two A/TIMEOUT and one B/STALE occurrence.

### Further reading

- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU / awk programming](https://www.gnu.org/software/gawk/manual/gawk.html)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

### Mock interview • The missing acknowledgement

A sealed, redacted application extract has four pipe-separated fields in the order request, stage, elapsed milliseconds and host. K17 appears at RECEIVED 0, COMMITTED 15, DISPATCHED 22 and RESPONSE_QUEUED 27. A reject-count job printed zero but its input filename was wrong.

#### Scenario • How would you prove what the shell report actually examined?

I would validate the exact manifest, file readability, byte and row totals and expected schema. I would use awk with a literal pipe field separator and equality on field one, count malformed rows and preserve all stages for K17. I would capture the producer’s exit status before logging. A downstream count can print zero even after an open failure. The four local stages show a response was queued, without proving a successful socket write or a broker acknowledgement. I would report the reject count as unknown until a verified rerun.

**Follow-up**  Which two exit outcomes would you keep distinct in a grep-based version?

No matching records on a readable, complete file and a failure to read the input. For GNU grep the usual statuses are 1 and 2. A read failure blocks publishing a clean report.
