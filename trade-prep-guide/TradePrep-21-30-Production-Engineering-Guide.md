# TradePrep  /  Production engineering interview guide

Subjects 21–30  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

Use **Syllabus → Practice files** in the website for the seven new downloadable examples. **Practice → Start release interview** follows one incident through ten rounds.

## Contents

### 21  GDB and Core Dump Analysis

- [21.01–06  From C++ source to the crashing build](#ch-21-01)

- [21.07–12  Object lifetime, call frames and memory corruption](#ch-21-07)

- [21.13–17  Signals and the difference between a fault and an abort](#ch-21-13)

- [21.18–22  Capturing and opening a trustworthy core](#ch-21-18)

- [21.23–30  Reading frames, variables and registers](#ch-21-23)

- [21.31–33  A debugger exercise with cumulative fills](#ch-21-31)

- [21.34–39  Investigating hangs and the cost of attaching](#ch-21-34)

- [21.40–43  When the debugger cannot reconstruct the process](#ch-21-40)

- [21.44–46  Separating leaks from memory corruption](#ch-21-44)

- [21.47–50  Case study · A router dies after sending an order](#ch-21-47)

- [21.lab  GDB command desk guide](#ch-21-lab)

### 22  Production and Application Support

- [22.01–05  Who owns production?](#ch-22-01)

- [22.06–09  Trading hours, on-call and handover](#ch-22-06)

- [22.10–13  Starting, draining and closing a trading service](#ch-22-10)

- [22.14–16  Batch dependencies and service health](#ch-22-14)

- [22.17–21  First response and impact assessment](#ch-22-17)

- [22.22–25  Tracing an order across four evidence sources](#ch-22-22)

- [22.26–31  Restart decisions, escalation and client communication](#ch-22-26)

- [22.32–36  Access, procedures and an auditable ticket](#ch-22-32)

- [22.37–41  Reducing repeat incidents and planning continuity](#ch-22-37)

- [22.42–45  Production readiness review and support scorecard](#ch-22-42)

### 23  Incident, Problem and Change Management

- [23.01–07  Classifying work without losing the service outcome](#ch-23-01)

- [23.08–10  Severity, priority and the next deadline](#ch-23-08)

- [23.11–14  SLIs, objectives, agreements and error budgets](#ch-23-11)

- [23.15–17  Reconstructing detection, response and recovery time](#ch-23-15)

- [23.18–23  Running a major incident bridge](#ch-23-18)

- [23.24–30  From first update to verified closure](#ch-23-24)

- [23.31–36  Building a defensible root cause analysis](#ch-23-31)

- [23.37–39  Problem management and durable corrective actions](#ch-23-37)

- [23.40–45  Choosing a change path and assessing risk](#ch-23-40)

- [23.46–50  A simulated P1 from change approval through review](#ch-23-46)

### 24  Monitoring and Observability

- [24.01–08  Observing a trading request from both sides](#ch-24-01)

- [24.09–18  Golden signals, RED and USE](#ch-24-09)

- [24.19–24  Percentiles and metric types under missing data](#ch-24-19)

- [24.25–32  Alerts people can act on](#ch-24-25)

- [24.33–38  Monit checks and bounded restart control](#ch-24-33)

- [24.39–45  Choosing a telemetry stack and following a trace](#ch-24-39)

- [24.46–50  Project · Design a market-open monitoring system](#ch-24-46)

- [24.lab  Trading dashboard field guide](#ch-24-lab)

### 25  Log Analysis and Troubleshooting

- [25.01–08  Choosing the right log for the question](#ch-25-01)

- [25.09–14  Designing a log line that survives an incident](#ch-25-09)

- [25.15–19  Joining IDs and interpreting stack traces](#ch-25-15)

- [25.20–26  Searching large files and quantifying a burst](#ch-25-20)

- [25.27–32  Rotation, retention and centralized search](#ch-25-27)

- [25.33–38  Reconstructing missing and duplicate events](#ch-25-33)

- [25.39–40  Lab · Five sources, one delayed acknowledgement](#ch-25-39)

### 26  Application Architecture and System Design

- [26.01–06  Choosing service boundaries](#ch-26-01)

- [26.07–11  Request paths, queues and subscriptions](#ch-26-07)

- [26.12–16  Kafka partitions, consumer groups and recovery](#ch-26-12)

- [26.17–22  RabbitMQ and the limits of delivery guarantees](#ch-26-17)

- [26.23–28  Idempotency, ordering and controlled retries](#ch-26-23)

- [26.29–33  Isolating dependency failure and caching safely](#ch-26-29)

- [26.34–41  Scaling state, consistency and exclusive ownership](#ch-26-34)

- [26.42–47  Event history, projections and the transactional outbox](#ch-26-42)

- [26.48–55  Latency, capacity and disaster recovery](#ch-26-48)

- [26.lab  Ten trading system design interviews](#ch-26-lab)

### 27  Git and GitHub

- [27.01–09  Git’s three views and commit graph](#ch-27-01)

- [27.10–16  A local change from initialization to evidence](#ch-27-10)

- [27.17–21  Branches, switching and integrating histories](#ch-27-17)

- [27.22–25  Remote synchronization and interrupted work](#ch-27-22)

- [27.26–30  Undoing the right thing](#ch-27-26)

- [27.31–34  Release tags, conflicts and pull-request review](#ch-27-31)

- [27.35–40  Branch strategy, hotfixes and protection](#ch-27-35)

- [27.41–42  Recovering source history and a running release](#ch-27-41)

### 28  SDLC and Release Management

- [28.01–05  From business need to testable design](#ch-28-01)

- [28.06–09  Development, verification, deployment and maintenance](#ch-28-06)

- [28.10–14  Planning controlled releases and interrupt-driven work](#ch-28-10)

- [28.15–17  Stories, acceptance criteria and defect triage](#ch-28-15)

- [28.18–25  Testing a trading release at the right boundary](#ch-28-18)

- [28.26–32  Preparing artifacts, environments and compatible migrations](#ch-28-26)

- [28.33–40  Go-live, rollback and hypercare](#ch-28-33)

- [28.41–43  Case study · A release fails only at the open](#ch-28-41)

### 29  DevOps and CI/CD

- [29.01–04  DevOps and the two meanings of CD](#ch-29-01)

- [29.05–10  Building once and promoting by identity](#ch-29-05)

- [29.11–14  Jenkins, GitHub Actions and secret boundaries](#ch-29-11)

- [29.15–18  Infrastructure as code and configuration convergence](#ch-29-15)

- [29.19–25  Deployment patterns and observable rollback](#ch-29-19)

- [29.26–30  Troubleshooting pipelines and scheduled dependencies](#ch-29-26)

- [29.31–36  Airflow task instances, intervals and backfills](#ch-29-31)

- [29.37  Lab · Simulate a trading release gate](#ch-29-37)

### 30  Docker and Kubernetes

- [30.01–06  What a container isolates](#ch-30-01)

- [30.07–10  Dockerfiles, layers and registry provenance](#ch-30-07)

- [30.11–16  Volumes, connectivity and runtime configuration](#ch-30-11)

- [30.17–19  Resource limits and Compose troubleshooting](#ch-30-17)

- [30.20–25  Kubernetes reconciliation from API to Pod](#ch-30-20)

- [30.26–30  Services, Ingress, configuration and access](#ch-30-26)

- [30.31–34  Picking a controller and a persistence model](#ch-30-31)

- [30.35–39  Scheduling, probes and autoscaling](#ch-30-35)

- [30.40–44  Rolling releases and read-only investigation](#ch-30-40)

- [30.45–50  Case study · A Running Pod that cannot serve orders](#ch-30-45)

- [Mock interview • The opening release](#release-incident)

# Subject 21  /  GDB and Core Dump Analysis

---

<a id="ch-21-01"></a>

## 21.01–06  From C++ source to the crashing build

An exchange adapter fails on one host. Before trusting the source line, establish exactly which executable, libraries and symbols produced it.

### What runs before and after main?

**Syllabus**  21.01  Compiled applications · 21.02  C and C++ runtime fundamentals

A compiled program executes machine instructions for a target architecture and application binary interface (ABI). On a typical dynamically linked Linux build the kernel maps ELF segments, hands control to a loader and arranges the initial stack. Runtime startup initializes library state and static objects before entering main. A failure in a global C++ constructor can therefore precede application logging.

C makes ownership explicit through conventions. C++ can tie file handles, locks and allocations to object lifetimes through RAII. Destructors normally run on scope exit and during exception unwinding. Abrupt termination can skip cleanup. Recover queue ownership and durable offsets independently of shutdown hooks.

**Interview follow-up**  Why can a clean build fail only at startup?

Compare target architecture, loader path, deployed dependencies and constructor side effects. An initialization error can occur before the first log sink opens.

### Where do compilation and linking fail differently?

**Syllabus**  21.03  Compilation and linking · 21.04  Shared libraries

Preprocessing expands headers and macros. Compilation and assembly produce relocatable objects with symbols and references. A linker resolves definitions, lays out sections and records dynamic dependencies. Static archives contribute selected objects to the executable. A shared object can be mapped by many processes, but its ABI, symbol versions and runtime search path become deployment dependencies.

~~~bash
cc -g -Og -c quantity.c -o quantity.o
cc quantity.o -o quantity
readelf -n ./quantity
readelf -d ./quantity
~~~

An undeclared name usually fails at compilation. An unresolved external at link time suggests missing definitions, archive order or name mangling. A missing symbol only on one node suggests a runtime library or plugin mismatch. Inspect the loaded mappings and build IDs. A filename alone cannot distinguish two builds.

**Interview follow-up**  Why compare the container image as well?

A host-side library listing can differ from the process namespace. Preserve the image digest and mounted libraries.

### How do you debug a fast binary without changing its behaviour?

**Syllabus**  21.05  Debug symbols · 21.06  Optimized binaries

Debug information such as DWARF maps instruction ranges to source, types and variable locations. A stripped deployment can use matching separate debug files indexed by build ID. Keep immutable symbols and source revisions with each artifact. Debug information and optimization are independent choices.

Inlining, tail calls, instruction reordering and eliminated storage break the one-line, one-frame intuition. Use the exact release for the original core. A lower-optimization build is useful for a separate reproduction, but can hide a race or move a memory fault.

**Interview follow-up**  Would you rebuild from the same commit to symbolize a core?

Only if binary identity can be established. Toolchain, flags, generated sources and dependencies can change addresses.

### Quick revision

Establish the build, loader, runtime and matching debug information before interpreting a source line.

### Solved practice

**A plugin loads in QA but reports an undefined symbol on node B. What do you compare?**

Hint — Separate build-time and load-time resolution.

**Solution**  Compare the plugin and executable build IDs, required symbol versions, resolved library paths and mapped file identities against the healthy node. Reproduce with that exact image before proposing a coordinated rollback.

### Further reading

- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [GCC — Debugging flags](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)

---

<a id="ch-21-07"></a>

## 21.07–12  Object lifetime, call frames and memory corruption

When a price changes unexpectedly, ask who owns the underlying bytes and when the last legal access ended.

### How are storage, ownership and lifetime related?

**Syllabus**  21.07  Stack and heap · 21.08  Pointers and references · 21.09  Memory allocation

Each thread normally has a bounded stack for call state and automatic objects. Heap allocations may outlive a call and can be shared. Static storage lasts across calls. Compilers may keep values in registers. Neither the storage region nor a nonzero address proves an object is alive.

A pointer can be null, reassigned or dangling. A C++ reference aliases an existing object and does not generally extend its lifetime. A vector reallocation can invalidate both. Pair malloc with free, new with delete and array new with array delete. Prefer values or unique ownership for a message, and share ownership only when lifetime genuinely spans consumers.

**Interview follow-up**  Can a smart pointer prevent all memory faults?

It can manage lifetime but cannot prevent an out-of-bounds index, data race or stale raw alias. Shared ownership cycles can leak.

### What does a stack frame tell you about a call?

**Syllabus**  21.10  Stack frames · 21.11  Function calls

The calling convention places arguments in registers or memory, preserves selected registers and records a return location. The callee may allocate space for locals. Unwind metadata lets a debugger reconstruct older contexts even if a frame pointer is omitted. Frame zero is the selected thread’s innermost visible execution point. Older frames explain how control arrived there.

**Synchronous receive path**  poll loop → decode order → look up instrument → read tick size

A worker dequeuing a message has a separate stack. To identify the producer, join the task ID and queue timestamps. You cannot step up into a producer that already returned.

**Interview follow-up**  Why might a recursive function crash with free RAM?

Each call consumes thread stack space. Inspect repeated frames, input depth and the stack bound before diagnosing a heap leak.

### Why can an allocator be the crash site for a decoder bug?

**Syllabus**  21.12  Memory corruption

An earlier write beyond a buffer can damage metadata that is checked only during a later deallocation. A borrowed pointer into a recycled buffer may show valid-looking data belonging to another order. Capture the offending input shape, owner history, allocation and release sites. Reproduce with lifetime instrumentation and test the first invalid access.

**Interview follow-up**  Which regression case matters after copying a queued message?

Force the producer to reuse its buffer before consumption. Confirm that the consumer still sees the original bytes under concurrency.

### Quick revision

Trace allocation, last legal use, ownership transfer and destruction separately from the fault location.

### Solved practice

**A worker receives a reference to a callback-local string ten milliseconds later. Would a mutex fix it?**

Hint — Check lifetime before access ordering.

**Solution**  The object has been destroyed when the callback returned. Transfer an owned value into the queue. A lock cannot revive the string. Test delayed consumption and queue cancellation.

### Further reading

- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [Clang — AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)

---

<a id="ch-21-13"></a>

## 21.13–17  Signals and the difference between a fault and an abort

A termination status starts the investigation. It rarely identifies the defect on its own.

### When is a segmentation fault consistent with a null pointer?

**Syllabus**  21.13  Null pointer dereference · 21.14  Invalid memory access · 21.15  Segmentation faults

Dereferencing a missing instrument record is undefined behaviour in C or C++. On Linux, accessing an unmapped page or violating page permissions commonly produces SIGSEGV. A fault address close to zero can suggest a member access through a null base. Check the faulting instruction and register value against the object layout and input.

Other possibilities include an expired owner, an index beyond a mapping, a write to read-only memory and stack exhaustion. Some invalid accesses hit mapped memory and silently corrupt data. A truncated mapped file may instead produce SIGBUS.

**Interview follow-up**  Why check both the instruction pointer and fault address?

The first locates executing code. The second may identify the data address it tried to access. A bad indirect call can make both suspicious.

### How do aborts, termination requests and forced kills differ?

**Syllabus**  21.16  Abort signals · 21.17  Linux signals

SIGABRT often comes from abort(), a failed assertion, a runtime consistency check or an uncaught exception leading to termination. Move past runtime frames to find the failed invariant and collect stderr. A signal may also come from another process. Check sender evidence and supervisor history before assigning intent.

| Signal | Typical interpretation | First corroboration |
|---|---|---|
| SIGTERM | Request for orderly shutdown, catchable | Deployment event and drain log |
| SIGKILL | Immediate termination, cannot be caught | Kernel or cgroup OOM record, supervisor deadline |
| SIGPIPE | Write after peer closed its read end | Socket errors and reconnect policy |
| SIGSEGV or SIGABRT | Default action can produce a core | Signal metadata, core policy and build ID |

Signal masks can defer delivery to a thread. Avoid unsafe calls such as ordinary buffered logging from asynchronous handlers. Use an established signal-handling pattern and collect diagnostic detail outside the handler.

**Interview follow-up**  Does status 137 prove an out-of-memory kill?

No. Many launchers encode 128 plus signal 9. Check the actual termination reason, memory events, human actions and grace-period expiry.

### Quick revision

Use signal, sender, faulting context and lifecycle events together.

### Solved practice

**The last log says assertion leaves >= 0 failed, followed by abort frames. What do you preserve?**

Hint — Follow the invariant to the ledger.

**Solution**  Capture the assertion site, order version, original quantity, fills, corrections and replay markers. Compare cumulative and incremental quantities. Hold affected routing until state is reconciled.

### Further reading

- [Linux man-pages — Core dump policy](https://man7.org/linux/man-pages/man5/core.5.html)
- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)

---

<a id="ch-21-18"></a>

## 21.18–22  Capturing and opening a trustworthy core

A core is a selected snapshot of a process at termination. It can contain customer data, credentials and proprietary logic. Restrict storage, transfer and access.

### Why can a crash leave only a journal entry?

**Syllabus**  21.18  Core dumps · 21.19  Core dump configuration · 21.20  systemd-coredump

Linux considers signal disposition, dumpability, limits and the core pattern. A path pattern writes a file subject to directory, size and filesystem constraints. A leading pipe sends data to a collector. For piped dumps the kernel’s usual RLIMIT_CORE file limit does not apply in the same way. Collector size and retention policies still matter.

On a systemd host the handler may retain journal metadata after removing or truncating the external payload. Match executable, host, boot, timestamp and PID. Inspect the service’s effective limits, since an interactive shell can have different settings.

~~~bash
cat /proc/sys/kernel/core_pattern
systemctl show router.service -p LimitCORE
coredumpctl list router
coredumpctl info 4221
~~~

With approval, export the uniquely identified event into restricted storage. Check space before copying gigabytes on a trading host. Validate collection on a test instance before changing production policy.

**Interview follow-up**  Does changing the shell limit repair a running service?

No. The service inherited its own limits. Validate service manager policy, the collector and retention separately.

### How do you initialize an offline session safely?

**Syllabus**  21.21  Matching core files and binaries · 21.22  GDB initialization

Preserve original hashes and use a working copy. Match ELF build IDs, exact mapped shared objects, architecture, source revision and debug packages. Start a clean debugger with untrusted initialization and auto-loading disabled. Work in an isolated environment and avoid unexpected network lookups.

~~~bash
gdb -nx -iex 'set auto-load off' -iex 'set debuginfod enabled off' ./router
~~~

~~~gdb
set sysroot /evidence/rootfs
set debug-file-directory /evidence/debug
core-file /evidence/core.router
info files
info sharedlibrary
~~~

The sysroot mirrors paths inside the crashed system. Symbols do not recover absent memory or history. A core cannot be continued. Starting a new run creates a different execution.

**Interview follow-up**  What if the host reused PID 4221?

Narrow by boot and time and compare executable metadata. Avoid exporting another process’s memory by accident.

### Quick revision

Preserve evidence privately and validate identity and completeness before loading symbols.

### Solved practice

**The journal lists an event but its storage field says missing. What now?**

Hint — Separate event metadata from payload retention.

**Solution**  Check collector cleanup and approved archives. Preserve available signal, stack summary, logs and build metadata. If no copy survives, document the gap and test retention on a disposable replica.

### Further reading

- [Linux man-pages — Core dump policy](https://man7.org/linux/man-pages/man5/core.5.html)
- [systemd — coredumpctl](https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html)
- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)

---

<a id="ch-21-23"></a>

## 21.23–30  Reading frames, variables and registers

Work from the terminating thread toward the first business decision you can verify.

### How do you read a backtrace without blaming the top frame?

**Syllabus**  21.23  Backtraces · 21.24  Full backtraces · 21.25  Stack frame navigation

A backtrace unwinds the selected thread. Read frame zero for the stopping instruction, then walk callers until you find the first application operation. A full backtrace adds available locals per frame and may expose sensitive buffers. Limit its scope and redact before reporting.

~~~gdb
bt 12
bt full 6
frame 2
up
down
list
~~~

Frame numbers increase toward older callers. Up selects an older frame and down returns toward the current call. Selection changes the inspection context only. In an abort stack, a caller such as applyFill may explain why a runtime check terminated the process.

**Interview follow-up**  What if frame 2 changes after a rebuild?

Use the actual stack and symbol names for each occurrence. Inlining and runtime library versions change the visible depth.

### What can you conclude from arguments and locals?

**Syllabus**  21.26  Local variables · 21.27  Function arguments · 21.28  Printing values

Inspect parameters with info args and scoped working values with info locals. Print one relevant typed expression at a time. Compare requested, cumulative and remaining quantities against an independent ledger. A plausible argument is evidence at the captured location, and may differ from its entry value.

~~~gdb
info args
info locals
print sent
print filled
print sent - filled
~~~

Avoid invoking application functions from the debugger. In a live target expressions can mutate state. In a core, there is no running process to perform the call.

**Interview follow-up**  How do you distinguish a bad input from bad arithmetic?

Compare the same order version in the caller, the serialized event and the persisted record. Check units and whether the feed reports cumulative values.

### How do you inspect raw memory when source information is incomplete?

**Syllabus**  21.29  Examining memory · 21.30  Registers

Use info registers for the selected context and x with a bounded count, format and unit. For example x/4xb reads four bytes in hexadecimal. x/i $pc displays the instruction at the program counter. Interpret bytes using target endianness, alignment and type layout. Older frames can lack recoverable volatile registers.

**Interview follow-up**  Does a memory read failure prove an invalid pointer?

A mapping may have been excluded from the dump or the file truncated. Check core segments and mapping evidence before concluding corruption.

### Quick revision

Move from stopping instruction to relevant caller, then cross-check typed values against independent evidence.

### Solved practice

**A trace shows abort, enforceLimit, applyFill and consume. Where do you start?**

Hint — Identify the invariant and then the input boundary.

**Solution**  Record the abort reason. Inspect enforceLimit arguments and applyFill quantities, then trace consume’s event version and replay indicators. Compare against the journal before suggesting a fix.

### Further reading

- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)
- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)

---

<a id="ch-21-31"></a>

## 21.31–33  A debugger exercise with cumulative fills

A 100-share order receives cumulative snapshots of 30 and 50. The program prints 70 then 20 shares remaining. Find the first wrong assignment.

### Where would you set a breakpoint and a watchpoint?

**Syllabus**  21.31  Breakpoints · 21.32  Watchpoints

A breakpoint stops when execution reaches a location. A watchpoint can stop on a change to a selected expression. Hardware watchpoints have limited capacity and sizes. Software fallback can slow execution dramatically. Use this fixture only in a private practice directory.

**Practice file**  quantity.c

~~~c
/* Offline fixture. No broker connection, order entry or crash. */
#include <stdio.h>
static int leaves(int sent, int filled) {
    int remaining = sent - filled;
    return remaining;
}
int main(void) {
    int sent = 100;
    int cumulative[] = {30, 50};
    int filled = 0;
    for (int i = 0; i < 2; ++i) {
        filled += cumulative[i]; /* deliberate accounting bug */
        printf("snapshot %d leaves %d\n", i + 1, leaves(sent, filled));
    }
    return 0;
}
~~~

~~~bash
cc -g -O0 quantity.c -o quantity
gdb -nx ./quantity
~~~

~~~gdb
break main
run
next
next
next
watch filled
continue
continue
~~~

Line stepping varies by compiler. Use list and install the watch after initialization, before the first loop update. Expect transitions 0 to 30 and 30 to 80. A watchpoint may report the line following a write.

A representative session can look like the following. The exact source line and address will depend on the compiler.

~~~text
Hardware watchpoint: filled
Old value = 30
New value = 80
(gdb) print i
$1 = 1
(gdb) print cumulative[i]
$2 = 50
(gdb) print sent - filled
$3 = 20
~~~

At index 1 the upstream quantity describes all fills so far. The change from 30 to 80 is therefore wrong before leaves executes. Compare the expected second remaining quantity of 50 with the observed 20.

**Interview follow-up**  Why is a breakpoint at the final print less helpful?

It shows the result after the mutation. The watchpoint identifies the write and its calling context.

### How do you separate a calculation bug from a bad argument?

**Syllabus**  21.33  Stepping through code

On a fresh run, break at leaves, use info args, then finish to observe the return to the caller. Continue to the second call. Next executes a source line without intentionally entering calls, step follows a debuggable call and finish resumes until the selected frame returns or another stop occurs. Other threads can run while stepping.

The subtraction is correct for the arguments received. The caller has added two snapshots. Assign the cumulative value for this ordered fixture. Real adapters must also handle old versions, cancellations and explicit corrections.

**Interview follow-up**  Why would taking the maximum cumulative value fail?

An authorized trade bust may legitimately reduce cumulative quantity. Apply versioned business events and keep the correction trail.

### Quick revision

Stop at the first wrong state change, then test the corrected rule against duplicates and legitimate reversals.

### Solved practice

**Change the snapshots to 30 and 30. Predict both versions.**

Hint — A repeated snapshot contributes no additional fill.

**Solution**  The original prints 70 then 40. Assignment prints 70 twice. A separate incremental feed would require deduplication by execution identity before summing.

### Further reading

- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [GCC — Debugging flags](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)

---

<a id="ch-21-34"></a>

## 21.34–39  Investigating hangs and the cost of attaching

A live process can retain a socket and emit heartbeats while every order worker is blocked.

### How would you prove a deadlock?

**Syllabus**  21.34  Thread inspection · 21.35  Thread backtraces · 21.36  Deadlock investigation

List debugger thread numbers and their OS thread IDs. Match a busy OS thread to its stack. Capture short backtraces for all threads, then inspect selected waiters and owners. A futex wait is common in idle pools. To establish a lock cycle, identify the exact synchronization objects, ownership and acquisition paths.

~~~gdb
info threads
thread apply all bt 8
thread 3
bt full 5
~~~

| Thread | Holds | Waits for |
|---|---|---|
| Route | Order A | Session B |
| Reconnect | Session B | Order A |

If both waits are indefinite and neither can release, the cycle explains the hang. Define a single acquisition order or copy state and release before invoking callbacks. Test forced interleaving. Avoid depending on undocumented mutex layout across library versions.

**Interview follow-up**  Why take more than one sample?

An unchanged wait chain together with zero completions is stronger evidence than a transient lock collision. Repeated sampling itself must be safe.

### What comes before attaching to a live gateway?

**Syllabus**  21.37  Application hang investigation · 21.38  Debugging running processes · 21.39  Production impact of attaching debuggers

Compare ingress with completions, queue age, per-thread CPU, I/O waits, downstream response and lock telemetry. High CPU with repeated computation suggests spinning. Stable socket reads across workers suggest a dependency. Threads making progress while one starves warrant queue and scheduling analysis.

GDB normally stops threads on attach in all-stop mode. Pauses can expire leases, trigger watchdogs, delay cancels or induce failover. Prefer existing telemetry or a replica. For an approved drained instance, verify PID and start time, designate a watchkeeper, define a time limit, detach explicitly and validate heartbeats and business flow. Never assume closing a terminal is a controlled handback.

**Interview follow-up**  Can capturing a live core avoid the pause?

Snapshot tools can also stop the process and generate substantial I/O. Assess capture latency, sensitive memory and headroom first.

### Quick revision

Classify waiting, spinning and starvation by progress. Prove lock ownership before calling a deadlock.

### Solved practice

**Four workers wait on the same socket pool. Its only connection is waiting on the broker. Is this a deadlock?**

Hint — Draw the dependency chain.

**Solution**  No cycle has been shown. Inspect broker response age and pool checkout time, bound waiting work and protect cancels. Blindly adding connections can amplify dependency load.

**Two successive captures show identical stack names, but the process completed 200 requests between them. Is a process-wide deadlock proven?**

Hint — Separate sample state from interval progress.

**Solution**  No. A healthy pool can repeatedly be sampled in a waiting state. Trace the stuck request and its owning threads separately. A deadlocked subset remains possible even while unrelated work succeeds.

### Five-stage interview · The router is alive but no worker advances

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. What evidence would distinguish a hang from a slow dependency?

Take two authorized snapshots several seconds apart and line them up with queue age, completion counts, CPU and dependency latency. A single stack in a wait function can be healthy. Start with existing telemetry and a matching offline dump when available.

#### 2. Which debugger views would you request?

In a matching offline debug session use info threads, thread apply all bt and then thread N and frame M for a selected worker. Verify module and symbol identities first. A core captures one instant. Two independent captures are needed to establish lack of progress.

#### 3. Worker 4 holds A and needs B. Worker 9 holds B and needs A. What is proved?

Given verified ownership, blocking acquisition and no timeout or recovery path, the wait-for graph contains a cycle. Confirm the locks are distinct and map owners to the correct thread IDs. Similar-looking stacks in a pool are insufficient evidence of a cycle.

#### 4. What if both stacks just show a low-level wait?

A wait primitive may back an idle condition variable, mutex or queue. Identify the predicate and expected notifier. Check whether a producer exited, a queue is empty or a downstream timeout is missing. An optimized frame may hide ownership. State that limitation.

#### 5. Would you attach to the live router?

Only under an approved incident procedure after weighing the pause against session deadlines and evidence sensitivity. Prefer a replica or bounded capture. Fence uncertain sends before recovery. Reproduce the lock order in a lab and test a global acquisition order under concurrency.

### Further reading

- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)
- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)

---

<a id="ch-21-40"></a>

## 21.40–43  When the debugger cannot reconstruct the process

Separate missing metadata from destroyed state. Each requires a different remedy.

### Why do you see question marks or implausible source lines?

**Syllabus**  21.40  Missing debug symbols · 21.41  Shared library mismatch

An address may lack a symbol because the binary was stripped, a plugin was loaded dynamically, or the matching library is absent. Use info files and info sharedlibrary. Compare build IDs and the crashed root filesystem against release records before installing separate debug files. A correct executable with yesterday’s decoder library can produce convincing but wrong names.

Source paths embedded at build time may be unavailable locally. Map the recorded path to an exact source checkout with set substitute-path. This changes where text is found, independent of binary identity.

**Interview follow-up**  Can installing the newest debug package repair this?

Only the corresponding build can be trusted. Preserve the original mismatch warning and verify every relevant module.

### How do you handle optimized-out variables and broken unwinding?

**Syllabus**  21.42  Optimized-out variables · 21.43  Corrupted stack investigation

A compiler may fold a constant, reuse a register or remove a variable after its final use. Examine surviving caller arguments and persisted input, mark inferred values explicitly and reproduce under both optimized and diagnostic builds. No debugger switch can reconstruct an eliminated value with certainty.

Nonsensical callers, repeated impossible addresses or unwind failures also arise from missing unwind data, mixed architectures or incomplete dumps. Validate those first. Compare other threads and the last reliable instruction with memory maps. If corruption remains plausible, exercise the same input with bounds and lifetime instrumentation.

**Interview follow-up**  Would a single bad frame invalidate every thread?

No. Each has its own stack. Corroborate reliable frames independently and stop the suspect chain at its first unsupported transition.

### Quick revision

Recover metadata where possible and clearly mark state that can only be inferred.

### Solved practice

**Symbols load, but the file on screen does not contain the function named in the stack. What do you check?**

Hint — Debug files and source text are distinct.

**Solution**  Verify executable and debug IDs, recover the recorded source revision and inspect path substitutions. Confirm the line table against that checkout before reporting a source location.

### Further reading

- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [GCC — Debugging flags](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)

---

<a id="ch-21-44"></a>

## 21.44–46  Separating leaks from memory corruption

A growing resident set can represent retained application data, allocator fragmentation, mapped pages or queued work. Choose a diagnostic tool after characterizing the growth.

### How would you narrow a suspected leak?

**Syllabus**  21.44  Memory leak investigation · 21.45  Valgrind overview

Plot resident and proportional memory, allocator live bytes, queue depth, cache size and request count through equivalent load and drain cycles. Repeat after warm-up. If live bytes return to baseline but RSS stays high, inspect allocator arenas and mappings. A retained unbounded map can be reachable yet operationally harmful.

Valgrind Memcheck instruments instructions and tracks addressability and definedness. In a small test run inspect the first invalid access and leak classifications. Definitely lost allocations have no remaining pointer recognized by the tool. Indirect loss follows lost owners. Interior pointers may produce possible loss. Still-reachable allocations need lifetime analysis.

~~~bash
valgrind --tool=memcheck --leak-check=full --show-leak-kinds=all ./quantity
~~~

**Interview follow-up**  Why normalize by completed orders?

It distinguishes growing retained bytes per transaction from a longer or busier session. Control for instrument universe and pending work.

### When would you choose AddressSanitizer?

**Syllabus**  21.46  AddressSanitizer overview

Compile and link an instrumented test build. Shadow memory and poisoned red zones expose many out-of-bounds and use-after-free accesses. Compare allocation, free and access stacks in the report. Quarantine and instrumentation alter timing and memory demand. Leak detection support varies by platform. A clean run covers only exercised paths.

~~~bash
clang -g -O1 -fsanitize=address -fno-omit-frame-pointer quantity.c -o quantity-check
./quantity-check
~~~

Memcheck is useful when rebuilding is difficult and for uninitialized-value use. ASan often makes larger regression runs practical. Neither detects a valid addition with incorrect business semantics.

**Interview follow-up**  Will either tool prove a race is absent?

No. Use a separate thread-sanitized run and deterministic concurrency tests where supported.

### Quick revision

Measure retained state under a repeatable workload and distinguish invalid access from legal but unbounded retention.

### Solved practice

**After three equal drains, live bytes are 40, 60 and 80 MiB. Each cycle completed 20,480 orders. Estimate growth.**

Hint — Use the change between equal endpoints.

**Solution**  20 MiB per cycle divided by 20,480 gives 1,024 bytes per order. Compare allocation stacks and retained keys. The ratio motivates a test and does not prove a leak.

### Further reading

- [Valgrind — Memcheck manual](https://valgrind.org/docs/manual/mc-manual.html)
- [Clang — AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html)

---

<a id="ch-21-47"></a>

## 21.47–50  Case study · A router dies after sending an order

At 09:30:04 a router terminates after recording an outbound order. The desk cannot see an acknowledgement. Treat technical recovery and financial exposure as separate decisions.

### What belongs in a developer escalation?

**Syllabus**  21.47  Crash investigation methodology · 21.48  Evidence collection · 21.49  Developer escalation

First prevent overlapping session owners and unsafe resubmissions. Establish last good traffic, affected routes, open exposure and alternate control paths. Preserve UTC timeline, host and container identity, release digest, signal, collector reference, deployment changes and a redacted order trail. Keep raw dumps in restricted evidence storage.

Provide the shortest reproducible input, expected invariant, observed values, matching symbols, relevant frames, healthy comparison and what remains unproven. Name the business owner, technical owner, requested decision and next update. Avoid sending an entire memory snapshot in a ticket.

**A crash location is not an order status**  A core shows a fault immediately after a socket write. The process may have sent all, part or none of the intended message before dying. Preserve the binary, symbols, build identity, session log and durable intent. Have the session owner resolve receipt with the peer before authorizing recovery. A stack frame cannot establish economic acceptance.

**Interview follow-up**  Why ask for a good example?

Matching route, revision and order shape isolates a differing event. Comparing unrelated flows can create a false explanation.

### How do you recover when the broker received the order?

**Syllabus**  21.50  Trading application crash case study

The broker confirms 100 shares accepted and 40 filled while the local ledger shows sent only. Verify the current venue status, execution identifier and subsequent cancels or replacements. Reconcile through the approved session recovery or drop-copy path. Deduplicate replays. Restore one writer with correct persisted sequence state and validate risk and positions before opening new flow.

**Recovery gates**  Contain route → Confirm external state → Repair ledger once → Check leaves and exposure → Gradually reopen

If the order remains live and unchanged, 60 shares are working. A local restart cannot cancel those shares. A measured successful recovery still leaves a separate defect investigation.

**Interview follow-up**  What would trigger renewed containment?

A repeated signature, divergent positions, unresolved sequence state or two active owners. Preserve the new evidence and stop expansion.

### Quick revision

Pair the technical fault report with an independently reconciled order state.

### Solved practice

**The recovery feed contains execution E7 twice, each for 40. Can you post 80?**

Hint — Check identity scope and event type.

**Solution**  If both are identical deliveries of the same execution within its defined scope, post 40 once. Preserve both observations. Investigate conflicting payloads or corrections before calculating leaves.

### Further reading

- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)
- [systemd — coredumpctl](https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-21-lab"></a>

## 21.lab  GDB command desk guide

Use one path for an offline snapshot and another for a program you launched in a sandbox. The following commands are grouped in the syllabus order.

### How do you open a core and inspect one caller?

**Syllabus**  gdb · core-file · bt · bt full · frame

Start gdb with the matching executable. Load the core with core-file, confirm the reported signal, then inspect the short stack. Use the full variant selectively. Frame numbers come from this trace and may vary by build.

~~~text
$ gdb -nx -iex 'set auto-load off' ./router
(gdb) core-file core.router
(gdb) bt
(gdb) bt full 5
(gdb) frame 1
~~~

**A trustworthy first frame**  Open the exact program and core, verify symbol and shared-library correspondence and start with a short bt. A bt full can expose sensitive locals. Keep it restricted. Select frame 0 for the fault location and frame 1 for its caller. The last executed instruction identifies where failure surfaced, which may be far from the earlier corrupting write.

**Interview follow-up**  What if the target is quantity.c?

It deliberately exits normally. Use the live practice path below, without a core-file command.

### How do you inspect scope and memory?

**Syllabus**  up · down · info locals · info args · print · display · x

Up moves toward the caller, down toward its callee. Info locals and info args reflect the selected frame. Print evaluates once. Display registers an expression to show at future stops when in scope. The memory examiner uses a count, format and unit size.

~~~gdb
up
down
info locals
info args
print filled
display sent - filled
x/1dw &filled
~~~

The final command reads one four-byte word as signed decimal when filled has an address and the target int is four bytes. Optimized builds may have no such address.

**Read relative to the selected frame**  If a local variable is unavailable, check whether you selected the correct caller and whether optimization removed it. Use info args for the current call, then up to inspect the caller and down to return. A print of a stored value differs from a live function call. Avoid expressions with side effects during diagnosis.

**Interview follow-up**  How do you stop an automatic display?

List displays with info display and remove the relevant number with undisplay N.

### How do you connect threads, code and modules?

**Syllabus**  info threads · thread · thread apply all bt · info sharedlibrary · list

Select a debugger thread number from the list. Compare its stack with the others, check loaded symbols, then inspect the source near the selected frame. Apply-all output can be very large in a pooled process.

~~~gdb
info threads
thread 1
thread apply all bt 5
info sharedlibrary
list
~~~

**Compare workers**  Use info threads to map debugger thread numbers to the system thread IDs observed in CPU metrics. Select the hot thread and compare its stack with other workers. A pool of idle waits plus one thread in a retry loop suggests a different investigation from all workers blocked on one shared resource.

**Interview follow-up**  Why does thread 1 sometimes look healthy?

The fault may be on a worker. Identify the thread selected at the stop and correlate its native ID.

### How do you control a separate sandbox execution?

**Syllabus**  break · watch · run · continue · next · step · finish · detach · quit

Break before running. Install a watch only while its expression is in scope. Continue runs to the next stop. Next advances over calls, step can enter them, and finish runs to the selected frame’s return. Treat the following as choices at appropriate stops.

~~~gdb
break main
run
next
next
next
watch filled
continue
step
finish
~~~

On an approved attached process, detach releases debugger control and normally resumes the target. Verify service health, then quit the debugger. In a sandbox, quitting while a launched child is running can prompt to terminate it. A completed offline analysis needs only quit.

**Live versus postmortem commands**  A core cannot continue, single-step or trigger a watchpoint. Reproduce the failure in the supplied disposable program, break before the incorrect assignment and watch the selected value while it remains in scope. Use next to advance over a call, step to enter it and finish to return. Verify the expected value after the corrected build.

**Interview follow-up**  Why avoid run in a core session?

It starts a fresh process that could use real configuration and has no continuity with the captured state.

### Quick revision

Choose commands by target type and scope. Core files support inspection, while movement through execution requires a live target.

### Solved practice

**At a stop in leaves, inspect its caller and return without executing instructions. Which commands work?**

Hint — Moving between frames differs from resuming.

**Solution**  Use bt, up, info locals and down. Finish would actually run to a return and can change state.

### Further reading

- [GNU GDB — Debugging with GDB](https://sourceware.org/gdb/current/onlinedocs/gdb.html/)
- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)

# Subject 22  /  Production and Application Support

---

<a id="ch-22-01"></a>

## 22.01–05  Who owns production?

Production is the environment whose outputs create real obligations. Even a read-only reporting service can influence risk decisions and settlement instructions.

### How should development, QA, UAT and production differ?

**Syllabus**  22.01  Production environment fundamentals · 22.02  Development, QA, UAT and production

Development favors fast iteration with isolated fixtures. Quality assurance (QA) uses repeatable, versioned integration data and negative paths. In user acceptance testing (UAT), business users validate workflows such as cancel and replace across a partial fill. Production uses approved artifacts, controlled access, monitoring and recoverable state.

Keep the artifact and configuration schema consistent across stages. Vary endpoints, credentials and datasets deliberately. A UAT pass with one session says little about a production reconnect storm. Record scale, dependency and permission differences as release risks. Use segregated identities and simulated counterparties to prevent accidental routing.

**Interview follow-up**  Why might an identical executable fail only in production?

Compare configuration resolution, identity grants, traffic mix, time zones, reference data, network policy and dependency versions before rebuilding.

### Where does support responsibility change hands?

**Syllabus**  22.03  L1, L2 and L3 support · 22.04  Application ownership · 22.05  Support responsibilities

A common model gives L1 intake, validation and documented low-risk checks. L2 reconstructs workflows, correlates telemetry and coordinates approved mitigation. L3 investigates code, data-model or infrastructure defects and owns engineering changes. These boundaries vary. Route by authority and expertise, never delay a critical escalation to satisfy a sequence.

The service owner maintains reliability objectives, support coverage, dependencies, recovery plans and lifecycle decisions. During an incident name one coordinator, one technical lead and one business validator. Assign an owner and deadline to every unresolved order even after transferring a ticket.

**Interview follow-up**  Can L2 own an issue that a broker must fix?

Yes. Keep internal coordination, exposure tracking and updates until the broker’s evidence and business validation close the loop.

### Quick revision

Identify the environment, authority to act, decision owner and evidence of a successful outcome.

### Solved practice

**UAT asks support to copy yesterday’s production session configuration. What do you deliver?**

Hint — Separate structure from identity.

**Solution**  Provide the same schema and approved feature settings with test identities, simulated destinations and synthetic records. Verify outbound isolation and document differences affecting sign-off.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-22-06"></a>

## 22.06–09  Trading hours, on-call and handover

An unresolved order does not disappear when a regional desk closes. Design the rota around market obligations and overlapping ownership.

### What changes as the market opens?

**Syllabus**  22.06  Trading hours support · 22.07  Follow-the-sun support · 22.08  On-call responsibilities

Before open, verify rosters, holiday calendars, overnight exceptions, risk files, market data and gateway state. During auctions and continuous trading protect cancel access and limit disruptive diagnostics. At close track residual orders, late fills and downstream cutoffs. Market hours depend on venue, product and daylight-saving rules.

The primary on-call engineer acknowledges pages, checks impact and invokes the response plan. A secondary covers parallel actions, escalation or an unavailable primary. Test paging and access before the shift. If repeated alerts prevent investigation, bring in relief and record the operational burden.

**Interview follow-up**  Is a quiet feed at a local holiday a fault?

Validate the instrument calendar, expected session and independent heartbeat. A closed market can still expect session traffic.

### What makes a follow-the-sun handover complete?

**Syllabus**  22.09  Shift handovers

Use an overlap call and a durable record. Include UTC with business date, impact, affected identifiers, last confirmed facts, active safeguards, pending requests and next stakeholder deadline. Ask the incoming engineer to repeat the risk and next action and explicitly accept ownership. Until then the outgoing shift retains responsibility under the coverage plan.

~~~text
13:45 UTC | Route B paused for new flow. Cancels confirmed.
K8 status unknown. Broker case V32, reply due 13:50.
Incoming owner Lin accepts 13:46. Update desk by 13:55.
Do not resend. Escalate to duty lead if broker misses deadline.
~~~

**Read back the handover**  At shift change one broker is healthy and nine orders on a second broker remain unacknowledged. Transfer the exact scope, last known sequence, decision owner, next update time and cancel route through approved records. Require the incoming owner to state the nine-order exposure and the next evidence check before the outgoing owner leaves.

**Interview follow-up**  What if the next region is offline?

Page the backup through the escalation matrix, keep named coverage and record the failed transfer. Resolve the roster gap after containment.

### Quick revision

Transfer authority, unresolved exposure and a timed next action together.

### Solved practice

**London says “all green” but one US order has an unknown status. Rewrite the handover.**

Hint — Separate service health from order state.

**Solution**  Report restored service, the unresolved ID, route safeguards, owner of the broker check, evidence deadline and next desk update. Require read-back.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-22-10"></a>

## 22.10–13  Starting, draining and closing a trading service

Use explicit gates before accepting orders and again before declaring a business date complete.

### In what order would you start and stop components?

**Syllabus**  22.10  Application startup · 22.11  Application shutdown

Start with clock, identity, configuration and storage. Recover journals and obtain exclusive writer ownership. Validate reference data and risk limits. Start downstream adapters, reconcile session state and enable ingress only after end-to-end checks. Record the run ID and the exact gate that authorized traffic.

For planned shutdown, restrict new orders while preserving approved cancellation and execution intake. Drain or explicitly transfer outstanding work, persist offsets, flush evidence, coordinate logout and release ownership. Stop dependencies last. If drain exceeds its deadline, escalate remaining exposure. Persisted good-till-cancelled orders can survive logout.

**Interview follow-up**  Why avoid starting both gateways to see which works?

They may compete for a session, diverge sequence stores or submit twice. Fence the former owner and verify exclusivity first.

### What do start-of-day and end-of-day prove?

**Syllabus**  22.12  Start-of-day checks · 22.13  End-of-day checks

| Gate | Evidence | Failure decision |
|---|---|---|
| Start of day | Correct venue calendar, prices with as-of times, positions, credit limits, sessions and open orders | Hold the affected universe if inputs are stale |
| Intraday | Accepted orders, timely acks, executions and cancels | Isolate failing routes and investigate uncertain states |
| End of day | Trades, busts, fees, quantities and allocations match agreed cutoffs | Record breaks with owners and defer dependent certification |

End-of-day processing must distinguish live overnight orders from genuinely stale ones. Compare source control totals and record late-arrival rules. The next business date may start while yesterday’s settlement exceptions remain open.

**Interview follow-up**  Does a successful login satisfy start-of-day?

It proves session establishment. Validate permitted symbols, risk state and downstream responses using the authorized readiness method.

### Quick revision

Start from recoverable state, open by evidence and close against business controls.

### Solved practice

**A risk file arrived at 08:55 but contains the previous business date. What do you do?**

Hint — Compare effective date with arrival time.

**Solution**  Hold dependent activity, verify holiday and rollover rules, request a corrected version and validate totals and effective date. Record the decision before opening.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-22-14"></a>

## 22.14–16  Batch dependencies and service health

A green scheduler entry can describe a job that processed the wrong partition successfully.

### How do you make a nightly batch restartable?

**Syllabus**  22.14  Batch processing · 22.15  Dependency validation

Represent dependencies as a directed acyclic graph. Require a completion manifest with date, source, version, row count and totals before consuming a file. Stage validated rows under a run ID, reconcile counts and publish through a single commit or version switch. Keep the previous certified version available.

**Position build**  Completed executions → Validate reference snapshot → Stage signed fills → Match control totals → Publish positions

Checkpoint only durable work. Key writes by business date, source and stable event identity. On restart, distinguish a missing partition from a valid zero-row file and an amended version from a duplicate. A successful retry must also refresh dependent outputs.

**Interview follow-up**  Why is “file exists” insufficient?

A producer may still be writing or may have left yesterday’s file. Validate atomic handoff, completion metadata, integrity and date.

### Which health check should stop traffic?

**Syllabus**  22.16  Service health checks

Separate liveness, readiness and business correctness. Liveness tests local progress. Readiness asks if this instance can safely accept its intended traffic. Business checks compare actual order flow or positions against a control. Keep frequent probes bounded and cheap. Querying every shared dependency from every instance can deepen an outage.

**Interview follow-up**  Should an unavailable reporting database remove an order gateway?

Only if safe order handling requires it. Isolate optional reporting and alarm on the delay while preserving mandatory controls.

### Quick revision

Test data completeness, durable publication and the ability to serve the intended workflow.

### Solved practice

**The job wrote 998 of 1,000 rows and exited zero. Can downstream start?**

Hint — Inspect the manifest, rejects and economic totals.

**Solution**  Hold publication. Locate both rows, reconcile accepted and rejected counts and signed value, then correct or obtain explicit exception treatment and publish a versioned result.

**A job needs 18 minutes to run, seven to validate and five to deliver. The cutoff is 17:00. What is the last theoretical start?**

Hint — Sum serial durations, then allow operational contingency.

**Solution**  The three stages require 30 minutes. Starting at 16:30 leaves zero slack. If a ten-minute retry reserve is required, the decision deadline moves to 16:20.

### Five-stage interview · A green batch has stale business data

Try each question aloud before checking the reasoning. Related practice is in Project 18.

#### 1. The end-of-day job finished with exit code zero. Can the next job start?

Check the expected business date, upstream completion, completeness controls and published version. A successful process can read yesterday’s input or publish an empty partition. The downstream contract should describe acceptable data, not just a process exit.

#### 2. The desk sent 12 files. Eleven landed and one is a duplicate. What is missing?

Only ten distinct expected files are present if the duplicate repeats one of the eleven. Compare the manifest’s identities, date and sizes with the received set. The two missing files may have different economic impact. Establish which accounts and deadlines are exposed.

#### 3. How do you make reruns safe?

Stage by business date and run ID. Validate schema, totals and uniqueness, then promote a single authorized version. Record each outbound acknowledgment under a stable delivery key. A rerun can rebuild a calculation without retransmitting an already accepted instruction.

#### 4. One downstream consumer already used the wrong version. How do you recover?

Freeze further promotion, identify every consumer and external delivery, then agree correction or cancellation with each owner. Publish a linked replacement and compare old and new account totals. Preserve both versions and record which consumers acknowledged the correction.

#### 5. What would you automate before the next close?

An expected-input manifest, freshness checks, gross and net control totals, explicit dependencies and an alert tied to remaining deadline slack. A soft delay may permit isolated reporting. Missing settlement data requires stronger blocking and early escalation.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)

---

<a id="ch-22-17"></a>

## 22.17–21  First response and impact assessment

A desk reports “the system is slow.” Convert the report into an observable boundary, a business risk and an immediate decision.

### How do you reproduce safely?

**Syllabus**  22.17  First-response investigation · 22.18  Issue reproduction

Get a UTC interval, affected action, observed and expected result, client scope and a redacted example. Identify last known good, first bad, recent changes and a comparable healthy path. Review existing telemetry first. Reconstruct the same build, configuration and input shape in an isolated simulator, varying one factor at a time.

Avoid submitting a real duplicate to reproduce a timeout. If the problem appears only at scale, replay representative concurrency, burst shape and dependency latency against synthetic accounts. Record negative findings and differences from production.

**Issue reproduction**  Recreate the smallest failing case in an isolated environment with the same mapping and product metadata. Change one dimension such as account or order type and retain a passing control. If the issue depends on market phase, replay that phase explicitly. Do not submit an extra live order to reproduce an ambiguous execution.

**Interview follow-up**  What if no ticket ID was generated?

Start with session, narrow timestamp, route and sender-side reference. Test whether the request crossed ingress and whether the logging path was healthy.

### How do you prioritize two simultaneous reports?

**Syllabus**  22.19  Impact assessment · 22.20  Prioritization · 22.21  Evidence collection

Estimate affected clients and orders, cash or position exposure, ability to cancel, time to auction or cutoff, workaround safety and rate of deterioration. One inaccessible high-risk cancellation may outrank hundreds of delayed cosmetic updates. Separate confirmed counts from the upper bound still under investigation.

Preserve time window, release identity, alert values, sample IDs, exact query and data freshness before logs rotate. Keep originals restricted and share redacted extracts. Give each investigation a next decision time.

**Prioritization**  A cosmetic issue affecting 300 viewers and a missing cancellation for one large order compete for attention. Assess plausible financial exposure, time to irreversibility, client scope and workaround quality. Protect the uncertain order first when risk warrants it. Delegate the broader communication and reassess when evidence changes.

**Interview follow-up**  What could lower priority without closing the incident?

Independent confirmation that orders and cancels work, the defect affects only a delayed view and an approved alternate view is available.

### Quick revision

Define the failed action and last proven boundary, quantify risk, then choose the least disruptive test.

### Solved practice

**12 of 200 acknowledgements are missing locally. The broker confirms 10. How do you report impact?**

Hint — Separate the client symptom from external uncertainty.

**Solution**  Report 6% missing locally. Two of 200, or 1%, remain externally unconfirmed. Check all ten confirmed statuses and repair local visibility. Hold resubmission for the two unknowns.

### Further reading

- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-22-22"></a>

## 22.22–25  Tracing an order across four evidence sources

An order can traverse the network successfully, commit at the broker and still be absent from a client screen.

### What do logs and database rows establish?

**Syllabus**  22.22  Log investigation · 22.23  Database investigation

Find the ingress ID, internal ID and outbound session mapping. Link receive, validate, persist, enqueue, send and acknowledgement. Identify whether each log is emitted before or after success. Query an authorized read-only view with a bounded key and time window. Verify replica delay, isolation and tenant filters before interpreting an absent row.

~~~sql
SELECT event_seq, state, event_utc
FROM order_events
WHERE desk_id = 'D7' AND order_id = 'O51'
ORDER BY event_seq;
~~~

A “saving” log plus no replica row is consistent with rollback, replica lag or the wrong key. Compare a commit marker and authoritative state. Avoid broad scans on peak trading tables.

**Find the first disagreement**  A client log shows submit, the gateway journal shows transmit, the broker confirms fill and the order screen shows pending. Compare the inbound session, durable execution record and projection checkpoint in that order. If the ledger is correct and the projection is behind, rebuild the view. A fresh order would create new exposure.

**Interview follow-up**  Can increasing timestamps alone order these events?

Clock skew and asynchronous log flushing can invert order. Prefer a scoped event sequence and causal references.

### How do you distinguish network and configuration failures?

**Syllabus**  22.24  Network investigation · 22.25  Configuration investigation

Compare DNS target, connection establishment, TLS identity, session logon and application replies from the affected path. A working TCP connection does not prove route entitlement. Compare effective endpoint, feature flag, certificate version, session IDs and loaded configuration fingerprint against a healthy instance without exposing secrets.

If one node fails after reload, inspect precedence of environment overrides and mounted files. A changed file does not guarantee process reload. Confirm the active value with safe diagnostics before requesting a controlled correction.

**Interview follow-up**  What if the same endpoint works from your laptop?

Recheck from the service network and identity. Source policy, name resolution and routing may differ.

### Quick revision

Correlate log intent with durable database state and effective runtime configuration.

### Solved practice

**Node A connects, node B receives a session rejection after TLS. What moved down the list?**

Hint — Locate the highest successful layer.

**Solution**  A total network outage is less likely. Compare rejection text, active session identity, permission profile and duplicate logons. Confirm destination identity and partner records before changing networking.

### Further reading

- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)
- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-22-26"></a>

## 22.26–31  Restart decisions, escalation and client communication

Restoring a process is useful only when its recovered state is safe for the desk.

### What must be known before a restart?

**Syllabus**  22.26  Application restart considerations · 22.27  Temporary workarounds · 22.28  Permanent resolutions

Determine whether the failure is local, whether a dependency will immediately recreate it, and what transient evidence will be lost. Capture safe diagnostics, in-flight IDs, unflushed journal state, writer ownership, session sequences and available failover capacity. Agree authority, attempt limit, stop criteria and a business validator.

A workaround such as disabling a nonessential calculation buys time. Record its side effects, owner, expiry and removal test. A permanent resolution addresses the causal mechanism and includes a regression test, deployment and measured recurrence check. Repeated restarts can mask leaks and create replay risk.

**Interview follow-up**  When is a restart a poor first action?

When an external dependency is failing, ownership is ambiguous, live order state is unknown or critical evidence has not been preserved.

### How do you communicate uncertainty to a client and a vendor?

**Syllabus**  22.29  Escalation · 22.30  Client communication · 22.31  Vendor coordination

Escalate by severity and the time remaining to a decision. Send engineering the evidence and exact question. Send a vendor the agreed session identifiers, UTC interval, sanitized messages, observations from each side and a response deadline through an approved channel. Keep the internal incident owner accountable.

> 09:42 UTC. New orders on Route B are paused. Three earlier orders await broker confirmation. Please use the desk’s approved cancellation channel and avoid resubmission. We will update you by 09:50 UTC.

State what is known, what users should do and when they will hear again. Avoid speculative causes, other clients’ information and unverified recovery times.

**Interview follow-up**  The vendor says “fixed.” What closes the loop?

Check fresh responses, reconcile all affected orders, confirm user-visible recovery and monitor for recurrence.

### Quick revision

Authorize recovery against explicit state checks and separate a time-limited workaround from a verified fix.

### Solved practice

**Restart succeeds but the pending queue shrinks by 40 with only 34 broker responses. What is next?**

Hint — Do not equate removal from a queue with completion.

**Solution**  Trace six residual IDs through cancellation, expiry, transfer, retry and external status. Keep them under explicit ownership and defer full recovery until accounted for.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-22-32"></a>

## 22.32–36  Access, procedures and an auditable ticket

A second operator should be able to reconstruct why a decision was made without needing the original responder’s personal notes.

### How do access controls and procedures fit together?

**Syllabus**  22.32  Production access controls · 22.33  Runbooks · 22.34  Standard operating procedures

Use named identities, least privilege, read-only defaults and time-bounded elevation. Emergency access needs logged justification, appropriate oversight, automatic expiry and retrospective review. Record identity and action while keeping secrets out of incident channels.

A standard operating procedure describes the policy, roles, approval path and control evidence for a repeated operation. A runbook turns it into environment-specific checks, expected results, failure branches, backout and escalation. Test it on a disposable environment and assign a review date.

**A controlled diagnostic**  Record the ticket, environment, approved query, read-only role, bounded time range and expected row count. If an investigation expands from one account to a full trading day, reassess permissions and resource impact. Store restricted results under the retention policy and put a sanitized finding in the ticket.

**Interview follow-up**  What if an instruction refers to a retired cluster?

Stop before making a change. Confirm the target in inventory with its owner, use a verified procedure and correct the obsolete reference.

### What belongs in the ticket versus the knowledge base?

**Syllabus**  22.35  Knowledge base management · 22.36  Ticket documentation

The ticket records this event’s timeline, scope, evidence links, queries, approvals, interventions, results, stakeholder updates and residual owners. Separate observations from hypotheses. A knowledge article extracts the reusable signature, affected versions, diagnostic decision tree, validated workaround, expiry conditions and permanent fix.

If a workaround applies only before a schema migration, put that precondition at the top. Link articles to release history and track unsuccessful uses as feedback.

**Interview follow-up**  Why retain failed diagnostic steps?

They prevent repeated disruption, preserve context for the next shift and expose assumptions that need a better test.

### Quick revision

Define who may act, how they act and what evidence shows the action worked.

### Solved practice

**An operator writes “restarted, OK.” Replace it with a usable record.**

Hint — Include authority, target, evidence and outcome.

**Solution**  Record the UTC time, approval reference, drained instance and build, pre-restart symptoms, runbook version, action result, restored checks, outstanding IDs, validation owner and monitoring deadline.

### Further reading

- [Google SRE — Being on call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-22-37"></a>

## 22.37–41  Reducing repeat incidents and planning continuity

A weekly queue alert may indicate capacity pressure, a bad retry policy or an alert that fires during expected catch-up. Measure before automating.

### What work should support automate first?

**Syllabus**  22.37  Automation opportunities · 22.38  Recurring issue reduction

Rank recurring tasks by frequency, minutes consumed, error consequences and rule clarity. Start with read-only evidence collection and consistency checks. Add validation, limits, dry runs, structured results and a human decision for ambiguous state. Compare false positives, time saved and escaped cases after rollout.

Group tickets by mechanism and affected version. A single noisy symptom may conceal multiple causes. Assign the dominant cause to an owner and verify recurrence per unit of traffic after the fix.

**Automation opportunities**  Measure how often a check repeats, the time spent and the cost of a wrong decision. Automate an evidence-only report before enabling automatic recovery. Compare its decisions with a human-reviewed sample, including stale inputs and unknown states. Give every automated action an owner, a limit and an observable stop condition.

**Interview follow-up**  Why avoid automating all recovery?

Restart loops and repeated order replay can multiply exposure. A script needs an unambiguous safety condition and a bounded stop.

### How do you size for a failure during a peak?

**Syllabus**  22.39  Capacity planning · 22.40  Operational risk · 22.41  Business continuity

Use burst arrival rates and sustainable throughput at the required tail latency. Include replay and failover workload. At 900 requests/s per worker and 2,400 peak requests/s, three surviving workers are required. With one lost, provision at least four under the stated assumptions. Verify shared database, broker quotas and network headroom separately.

Operational risk includes failed processes, human actions, supplier outages and corrupted state. For business continuity define essential functions, recovery time objective (RTO), allowable data loss in time (RPO), alternate communications and authority to operate in degraded mode. Exercise failover and return, including fencing and reconciliation. Backups alone cannot operate the desk.

**Interview follow-up**  Does an RPO of five minutes permit ignoring recent trades?

No. It describes a recovery target. Reconstruct missing obligations from independent sources and hold affected activity until reconciled.

### Quick revision

Prioritize repeatable, measurable work and verify continuity under the failure conditions that matter.

### Solved practice

**Each survivor handles 900/s. With one of four lost and replay adding 500/s to 2,400/s, what happens?**

Hint — Calculate the net backlog rate.

**Solution**  Demand is 2,900/s against 2,700/s capacity. Backlog rises by 200/s or 12,000 per minute. Bound replay if permitted or add tested capacity while preserving urgent traffic.

### Further reading

- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-22-42"></a>

## 22.42–45  Production readiness review and support scorecard

Use a readiness review to expose risk before launching a new route. Rehearse how the support team will detect failure and recover.

### Which release evidence would you request?

**Syllabus**  22.42  Audit requirements · 22.43  Production readiness reviews

Trace approved requirement to tested build, configuration version, named approvers, deployment identity and timestamped validation. Keep access and retention under the applicable policy. Verify how evidence can be retrieved without exposing sensitive payloads.

Require a supported service owner, dependency map, on-call cover, expected peak, failure tests, alerts with runbooks, backup restoration, reconciliation and rollback rehearsal. Classify outstanding items by impact. Missing order recovery is a launch blocker in this example. A minor dashboard label can have an owner and deadline.

**Interview follow-up**  Who should accept residual risk?

The accountable authority under the organization’s policy, with explicit scope, compensating controls and expiry. Record dissent and unresolved dependencies.

### How would you evaluate support across two trading incidents?

**Syllabus**  22.44  Support metrics · 22.45  Trading application support case studies

Track detection and restoration distributions, client impact minutes, recurrence, reopen rate, escalation latency and overdue corrective actions. Segment by severity and session. A lower average closure time can hide a long high-impact tail.

At open, reject rates rise on one route after a reference update. Split rejects by code, compare instrument versions and pause unsafe names. Verify corrected mappings and outstanding submissions. At close, a report is late while fills reconcile. Preserve the cutoff snapshot, notify downstream users, rerun the affected partition idempotently and compare totals before publication.

**Interview follow-up**  Why avoid measuring only tickets closed?

Duplicate tickets, premature closure and different severities distort the count. Include business recovery and recurrence.

### Quick revision

Launch only with clear ownership, recoverable state, observable controls and evidence of business acceptance.

### Solved practice

**Nine incidents took 2 minutes each and one took 102. What does the average hide?**

Hint — Compute the mean and examine the longest incident.

**Solution**  The mean is 12 minutes and median 2. The longest accounts for 85% of total elapsed incident minutes. Examine its severity, user impact and response separately.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

# Subject 23  /  Incident, Problem and Change Management

---

<a id="ch-23-01"></a>

## 23.01–07  Classifying work without losing the service outcome

ITIL offers a vocabulary for managing services and creating value. Apply the organization’s adopted practices and decision rights. Ticket labels alone do not restore service.

### How do incidents, problems and requests differ?

**Syllabus**  23.01  ITIL fundamentals · 23.02  Incidents · 23.03  Problems · 23.04  Service requests

An incident is an unplanned interruption or degradation. Its immediate objective is safe restoration. A problem is an actual or potential cause of incidents. Its owner investigates mechanisms and reduces recurrence or impact. A major incident can warrant a problem record without waiting for repetition.

A service request is a predefined user need such as approved access to an existing report. Route through authorization and fulfillment. If previously authorized access suddenly fails for everyone, investigate degradation before treating each report as an independent request.

**ITIL fundamentals**  A desk outage triggers incident management to restore service. Recurring outages justify a linked problem investigation even if service is back. Deploying the permanent correction requires an appropriate change path. A standard access request belongs in the service request process. Define ownership and closure evidence separately for each record.

**Interview follow-up**  Can a problem be opened before any incident?

Yes. A load test showing imminent queue exhaustion can trigger proactive problem work.

### Which records would you link after a failed deployment?

**Syllabus**  23.05  Events · 23.06  Changes · 23.07  Incidents versus problems

An event is an observed state change. A deployment completion is an informational event. A rising error rate can trigger investigation and an incident when service is at risk or impaired. A change is an addition, modification or removal with potential service impact. It needs an appropriate risk and authorization path.

**Traceability**  Change C7 → Abnormal event E2 → Incident I9 → Problem P4 → Corrective change C8

One change may trigger multiple incidents. One problem may explain many symptoms. Restore the route, record the temporary mitigation and retain the problem owner until the fix is verified.

**Interview follow-up**  Must every alert create an incident?

No. Deduplicate repeated observations and use thresholds and context to decide whether a human response is required.

### Quick revision

Classify by the work required, then link the records that explain restoration and prevention.

### Solved practice

**Classify a disk warning, a stalled export and a scheduled storage expansion.**

Hint — Separate signal, service impact and intervention.

**Solution**  Record the warning as an event, the stalled service as an incident and expansion as a change. Investigate unexpected retention growth as a linked problem.

### Further reading

- [Atlassian — Incident management](https://www.atlassian.com/incident-management/handbook)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)

---

<a id="ch-23-08"></a>

## 23.08–10  Severity, priority and the next deadline

Severity describes consequence. Priority determines handling order under an agreed policy, incorporating urgency and alternatives.

### What would P1 through P4 look like on a trading desk?

**Syllabus**  23.08  Severity versus priority · 23.09  P1, P2, P3 and P4 examples

The following is an illustrative priority matrix. Organizations map categories differently. Check safety, client scope, exposure, deadlines, available workarounds and the time needed to recover.

| Priority | Example | Initial handling |
|---|---|---|
| P1 | Live orders cannot be cancelled across the desk near an auction | Declare major response, protect exposure and activate alternative controls |
| P2 | One broker route unavailable with a tested alternate | Assign urgent investigation and watch remaining capacity |
| P3 | Report delayed with an accurate approved alternative and ample time | Schedule prompt repair and notify consumers |
| P4 | Cosmetic formatting defect in a noncritical view | Track through routine work |

**Deadline sensitivity**  A failed overnight file with eight hours remaining can become urgent as settlement cutoff approaches. If recovery takes 40 minutes and verification 15, only five minutes of slack remain at one hour to cutoff. Escalate against the predicted completion time and communicate the decision point before all slack disappears.

**Interview follow-up**  Can a single client justify P1?

Yes. Material uncontrolled exposure or a critical deadline can outweigh breadth. State the actual harm and policy trigger.

### How would you revise priority as evidence changes?

**Syllabus**  23.10  Impact and urgency

Impact includes affected functions, volume, financial risk and downstream obligations. Urgency includes time to harm minus remediation lead time. A 15-minute cutoff with a 12-minute fallback leaves three minutes for decision and activation. Reassess when the workaround fails or scope grows.

Do not downgrade on a green dashboard alone. Confirm business control, record who authorized the change and keep the timeline of peak impact for review.

**Interview follow-up**  What if the impact is initially unknown?

Use a provisional classification based on credible downside, communicate uncertainty and set a near-term recheck.

### Quick revision

State consequence, time to harm, alternatives and the next reassessment.

### Solved practice

**A file is due in 25 minutes. Fallback needs 18 minutes and approval takes five. What is the decision window?**

Hint — Account for the entire fallback path.

**Solution**  Only two minutes remain before activation must start, with no contingency. Escalate immediately and start obtaining approval while diagnostics continue.

### Further reading

- [Atlassian — Incident management](https://www.atlassian.com/incident-management/handbook)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-23-11"></a>

## 23.11–14  SLIs, objectives, agreements and error budgets

Reliability discussions become concrete when the team defines exactly which user events count.

### How do you define a usable order acknowledgement SLI?

**Syllabus**  23.11  SLA · 23.12  SLO · 23.13  SLI

A service level indicator is a measured ratio or distribution. For example, count unique eligible submissions receiving a definitive response within 250 ms, divided by all eligible submissions. Start at gateway acceptance, end at the client-visible response and include timed-out submissions once their deadline passes. Specify retry deduplication, exclusions, clock basis and missing telemetry rules.

The service level objective (SLO) could require 99.9% good over a rolling 28-day window. A service level agreement (SLA) defines an agreed commitment, scope and consequences or remedies. Its window and exclusions may differ. Track business acceptance separately since timely policy rejects can satisfy a response-latency indicator.

**Interview follow-up**  Why measure at the client boundary?

A fast internal handler can coexist with slow queues or a failed outbound path. Use internal timings to localize the client-visible shortfall.

### What does an exhausted error budget mean for releases?

**Syllabus**  23.14  Error budgets

For an event objective the allowed bad fraction is one minus the target. With 2,000,000 eligible events and 99.9%, 2,000 bad events consume the budget. After 1,600 failures, 400 remain at this denominator. A 0.5% bad fraction burns at five times the sustainable 0.1% rate.

Agree the response in advance. Restrict discretionary risky changes, prioritize repairs and define exceptions for urgent safety work. In rolling windows both total traffic and aging failures alter the balance. A fraction of orders cannot automatically be converted to minutes.

**Interview follow-up**  What if the denominator is zero?

Report no eligible traffic or insufficient evidence. Separately monitor expected traffic and synthetic reachability.

### Quick revision

Write the measurement contract before calculating the objective, budget or burn.

### Solved practice

**500,000 requests, target 99.95%, 300 bad. Find achieved performance and excess.**

Hint — Divide bad events by all eligible requests.

**Solution**  Allowed bad events are 250. Actual bad rate is 0.06%, so performance is 99.94%. The service exceeded its budget by 50 events, consuming 120%.

### Further reading

- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

---

<a id="ch-23-15"></a>

## 23.15–17  Reconstructing detection, response and recovery time

MTTD, MTTA and MTTR become comparable only after defining clocks and event boundaries.

### Which timestamps start the detection and acknowledgement clocks?

**Syllabus**  23.15  MTTD · 23.16  MTTA

Mean time to detect averages time from actual impact onset to detection. Mean time to acknowledge often measures page creation to explicit responder acceptance. Record separate detection and page timestamps to expose routing delay. If onset is bounded only by last good and first bad, record the range.

~~~text
09:30 impact begins       09:33 monitor detects
09:34 page created        09:36 responder accepts
09:46 service restored    09:51 desk validates
10:20 incident closed
~~~

Here detection took three minutes, notification routing one and acknowledgement two. Automatic ticket creation alone does not prove an engineer accepted responsibility.

**MTTD and MTTA**  Across three incidents detected after 2, 4 and 24 minutes, mean time to detect is 10 minutes and median is 4. If acknowledgment follows the alert by 1, 2 and 3 minutes, mean time to acknowledge is 2. Keep alert creation, user impact and responder acknowledgment as separate timestamps. A fast MTTA can coexist with prolonged undetected impact.

**Interview follow-up**  How can MTTA improve while users wait longer?

A slower detector or delayed page creation can precede faster acceptance. Track end-to-end impact duration as well.

### Which MTTR are you reporting?

**Syllabus**  23.17  MTTR

Repair, recovery, restoration and resolution are used differently. Define the chosen interval explicitly. Impact to technical restoration above is 16 minutes. Impact to confirmed business recovery is 21 minutes and administrative closure takes 50. Record all three when exposure may outlast service recovery.

Use the arithmetic mean over comparable incidents and publish sample size, tail distribution and outstanding incidents. Removing long unresolved incidents can flatter the metric.

**Interview follow-up**  Why track validation separately?

The service can respond while prior orders remain in doubt. Validation delay points to a distinct improvement opportunity.

### Quick revision

Use named timestamps and a defined population before comparing incident metrics.

### Solved practice

**Two incidents affected the same service. One ran from 09:00 to 09:34 and the other from 09:24 to 09:30. What were the mean duration and unique affected time?**

Hint — Calculate each duration, then take the union of the two intervals.

**Solution**  Mean duration is 20 minutes. With the six-minute incident contained in the 34-minute one, the union is 34 minutes. Always check actual intervals and whether users overlap.

**Three outages of 12, 15 and 20 minutes occur without overlap in a 30-day continuous month. Is a 99.9% objective met?**

Hint — Compute budget from total eligible minutes.

**Solution**  47 minutes exceed the 43.2-minute allowance by 3.8. Availability is about 99.8912%. Recheck exclusions, overlap and the actual service indicator before applying contractual language.

### Five-stage interview · Four clocks in a major incident

Try each question aloud before checking the reasoning. Related practice is in Project 20.

#### 1. Impact begins at 09:10, detection at 09:16 and acknowledgment at 09:19. Which interval belongs to whom?

Detection lag is six minutes. Acknowledgment took three minutes after detection. Define the timestamps before naming a metric because teams use different start points. Establish impact onset from business evidence and qualify an inferred time.

#### 2. Risk is contained at 09:24, service restored at 09:40 and reconciliation ends at 10:05. How long was the outage?

If the agreed service was unavailable until 09:40, impact lasted 30 minutes. Time from detection to restoration was 24 minutes. Financial verification took another 25. Report each milestone separately and record any continued partial restriction.

#### 3. What does a 99.9% time-based monthly objective permit?

For an illustrative 30-day continuous month there are 43,200 minutes. The allowance is 43.2 minutes. Thirty minutes consume about 69.4% of that budget. An eligible-request objective or trading-hours calendar requires a different denominator.

#### 4. A late execution appears after closure. What changes?

Reopen or link the incident under the local process, preserve the earlier timeline and extend the affected population. Determine whether service actually remained impaired or reconciliation missed an exception. Correct reports transparently and notify the accountable owner.

#### 5. Which preventive action would you prioritize?

Compare six minutes of missed detection with the longest controllable restoration step and the risk of undetected trades. Choose a named owner and an observable acceptance test, such as detecting missing acknowledgments within two minutes in a replay. Check effectiveness at the next drill.

### Further reading

- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)

---

<a id="ch-23-18"></a>

## 23.18–23  Running a major incident bridge

A bridge should shorten decisions. Ten engineers repeating the same query can delay containment and add load.

### When do you declare a major incident?

**Syllabus**  23.18  Incident lifecycle · 23.19  Incident classification · 23.20  Major incident management

Detect, register, classify, assign ownership, investigate and contain, recover, validate and close. Classification should record the service, region, symptom, business action and provisional impact. Trigger the major path when agreed impact or coordination criteria are met. Waiting for proof of the root cause can consume the recovery window.

Use one incident ID, a canonical timeline and a shared status document. Start with impact, active safeguards, known unknowns and next decision time. Keep sensitive diagnostics in restricted channels.

**Bridge roles**  Assign one incident commander, one communication owner, one recorder and named investigators for each hypothesis. When a routing change is proposed, record the evidence, approving owner, expected signal, backout and review time. Concurrent untracked changes make a recovery difficult to explain and dangerous to repeat.

**Interview follow-up**  What if three alerts describe the same disruption?

Link them to a coordinating incident and retain separate evidence. Reassess the grouping if the symptoms diverge.

### How does the commander keep parallel teams productive?

**Syllabus**  23.21  Incident commander responsibilities · 23.22  Technical investigation teams · 23.23  Incident bridges

The incident commander sets objectives, delegates, resolves competing mitigations and approves or routes decisions under policy. A technical lead coordinates experiments. A scribe records UTC facts, decisions and outcomes. A communications lead updates stakeholders. The business lead validates exposure and fallback.

Assign bounded workstreams, such as broker status, gateway health and recent changes. At each checkpoint require observation, confidence, proposed action, risk and next report time. Serialize conflicting interventions so outcomes remain interpretable.

**Interview follow-up**  What if the commander is the only person able to diagnose the fault?

Explicitly transfer command and confirm acceptance before taking the technical role. Avoid silently losing coordination.

### Quick revision

Activate on impact, split work by evidence source and retain a single record of decisions.

### Solved practice

**Two teams propose a restart and a network cutover simultaneously. What do you do?**

Hint — Consider diagnostic ambiguity and overlapping risk.

**Solution**  Compare time to benefit, reversibility and effect on live state. Authorize one bounded action with an observer and stop condition. Keep the other ready if the first fails.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

---

<a id="ch-23-24"></a>

## 23.24–30  From first update to verified closure

An effective update reduces risky decisions by clients and responders. It should still be useful when the cause is unknown.

### What should the escalation matrix specify?

**Syllabus**  23.24  Stakeholder communication · 23.25  Escalation matrices

Define triggers, primary and alternate contacts, acknowledgement timeouts, authority to pause flow and business, security or compliance escalation paths. Use functional escalation for expertise and management escalation for resource or risk decisions. Confirm receipt and record the next escalation deadline.

> 14:06 UTC. Route A confirmations are delayed for two desks. New submissions are held. Use the approved cancellation channel. Broker status checks are under way. Next update by 14:15 UTC.

Keep the same facts across audiences. Engineers need exact evidence. Clients need affected services, safe actions and timing. Avoid attributing blame during diagnosis.

**Interview follow-up**  Do you send an update when nothing changes?

Yes, at the promised time. State what was checked, the remaining uncertainty and the next decision.

### How do containment, mitigation and recovery differ?

**Syllabus**  23.26  Containment · 23.27  Mitigation · 23.28  Recovery

Containment bounds spread, for example isolating a bad route. Mitigation reduces impact, such as directing eligible new orders through a separately validated route. Recovery restores the intended service and state. One action can serve several purposes. Preserve cancel access and avoid rerouting orders that might already be live.

**Interview follow-up**  When can a workaround be riskier than waiting?

If it bypasses mandatory controls, exceeds alternate capacity or creates two independent owners of one order.

### What evidence permits closure?

**Syllabus**  23.29  Business validation · 23.30  Incident closure

Check fresh end-to-end responses, old queue age, replay state, all affected orders and downstream positions. Obtain business acceptance over a representative interval. Record total impact, observed recovery time, residual exceptions under named ownership and a final update. Link problem and review actions with deadlines.

**Interview follow-up**  Must every code fix ship before closing the incident?

Service restoration and problem removal have distinct lifecycles. Follow local closure criteria and keep tracked risk visible.

### Quick revision

Separate limiting damage, restoring function and verifying outstanding obligations.

### Solved practice

**The old queue is empty after failover but buyers see two fills. Can you close?**

Hint — Inspect execution identity before counting.

**Solution**  Compare broker execution IDs, revisions, quantities and client delivery copies with the ledger. Account for genuine fills and display duplicates separately before declaring recovery.

### Further reading

- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

---

<a id="ch-23-31"></a>

## 23.31–36  Building a defensible root cause analysis

A good review explains why the failure happened, why it spread and why recovery took as long as it did.

### When do you use Five Whys and a fishbone diagram?

**Syllabus**  23.31  Root cause analysis · 23.32  Five Whys · 23.33  Fishbone analysis

Use Five Whys to pursue a causal chain, testing each link. Acks stalled because workers waited. They waited because the pool was exhausted. Connections remained occupied during partner retries. Retries held resources because the call sat inside the checkout scope. That design escaped because tests covered fast responses only. Reproduce by injecting partner delay and changing checkout scope.

A fishbone analysis branches across code, infrastructure, load, external dependencies, process and detection. For each branch record a test and evidence for or against it. Five is a prompt, not a required depth. Avoid forcing a single chain through independent causes.

**Interview follow-up**  What would disprove the pool theory?

Evidence that checkout latency stayed low and capacity remained available throughout the same affected cohort, or reproduction with no pool involvement.

### What makes a timeline blameless and technically useful?

**Syllabus**  23.34  Incident timelines · 23.35  Contributing factors · 23.36  Blameless post-incident reviews

Normalize clocks, record source and confidence and distinguish event occurrence from ingestion. Separate trigger, latent weakness, amplifiers, detection gap and recovery barriers. A release may trigger a fault whose impact depends on unbounded retries and an absent alarm.

Describe what the operator saw and what options were available then. Ask why the system made an unsafe choice easy. Include the decisions that helped, invite affected teams to verify facts and assign concrete improvements. Blameless review remains accountable for follow-through.

**Contributing factors**  A configuration change can trigger a failure while absent validation, shared failover configuration and an insensitive alert amplify impact. Separate the initiating event from propagation and detection gaps. For each proposed cause identify a counterfactual test. Replaying the same invalid mapping against a new preflight check should stop promotion.

**Interview follow-up**  Why keep a rejected hypothesis?

It documents a discriminating observation and helps responders avoid repeating a costly test.

### Quick revision

Build causal claims from testable links, timestamped evidence and alternatives.

### Solved practice

**An incident starts two minutes after deploy. What would strengthen causality?**

Hint — Control for traffic, dependency and routing differences.

**Solution**  Compare equivalent old and new cohorts, reproduce the failure with the same inputs and isolate the changed path. A successful rollback supports the hypothesis but can coincide with reduced traffic.

### Further reading

- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)

---

<a id="ch-23-37"></a>

## 23.37–39  Problem management and durable corrective actions

A workaround becomes operational debt if nobody owns the condition under which it can be removed.

### What distinguishes a fix from prevention?

**Syllabus**  23.37  Corrective and preventive actions

A corrective action addresses the observed mechanism, such as releasing a connection before a retry wait. A preventive action limits recurrence or spread, such as a dependency fault test, a bounded retry budget and a review of similar callers. Detection work shortens future impact even if the defect recurs.

Assign each action an owner, due date, scope, verification signal and evidence link. “Improve monitoring” becomes “page the gateway on-call when oldest pending age exceeds the agreed limit in a replay test, and verify delivery before the next release.”

**Validate prevention**  A known-error record should describe conditions, symptoms, safe workaround and risks. A permanent fix can close the defect when verified. Close the associated prevention action only after representative replay or monitoring demonstrates the failure cannot recur under the tested conditions. Give residual risks a named owner.

**Interview follow-up**  Which action has priority?

Rank by material risk reduced, likelihood, time to delivery and interim protection. A small containment improvement may be urgent while the larger redesign proceeds.

### How do you manage a known error?

**Syllabus**  23.38  Known errors · 23.39  Problem management

Record an analyzed, unresolved problem with the recognized signature, affected versions, evidence, safe workaround if available, contraindications and escalation path. Link incidents so responders can reuse knowledge and owners can measure recurrence. A known error does not guarantee a safe workaround exists.

After deploying the correction, recreate the prior trigger, compare recurrence at representative volume, retire obsolete instructions and review residual risk. Reopen if the signature returns.

**Interview follow-up**  Can zero new tickets prove the repair?

Only weakly. Check exposure to the trigger, alert coverage and whether tickets were suppressed or recategorized.

### Quick revision

Track the defect, interim protection and independent verification until the risk has genuinely changed.

### Solved practice

**Rewrite “be more careful during cutover” as a verifiable action.**

Hint — Choose a control that catches the error before exposure.

**Solution**  The release owner adds a preflight check for a single active session owner before enabling routing, tests a duplicate-owner fixture and links the blocked rehearsal result to the change.

### Further reading

- [Google SRE — Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)

---

<a id="ch-23-40"></a>

## 23.40–45  Choosing a change path and assessing risk

Change control matches decision effort to expected harm, reversibility and uncertainty. Local policy defines the exact authority.

### How do standard, normal and emergency changes differ?

**Syllabus**  23.40  Standard changes · 23.41  Normal changes · 23.42  Emergency changes

A standard change follows a pre-authorized, repeatable and low-risk procedure within defined limits. A normal change receives risk-based assessment and authorization for the specific proposal. An emergency change uses an expedited path to address urgent harm, retaining essential recording, authority, validation and later review.

A routine certificate rotation within a tested scope might be standard. Adding a new authentication dependency is typically normal. Restoring an expiring critical service during an outage may need the emergency path. An implementation falling outside its standard template requires reassessment.

**Emergency change evidence**  Urgency compresses the decision window while risk remains. Record the affected service, decision authority, narrowest effective change, current backup, observable success condition and latest safe backout. After restoration compare the actual revision with the approved state, verify business outcomes and review the emergency path.

**Interview follow-up**  Does an emergency remove the need for testing?

No. Run the most relevant feasible validations, make untested risk explicit and record compensating controls and follow-up.

### How should a Change Advisory Board evaluate risk?

**Syllabus**  23.43  Change approvals · 23.44  Change Advisory Board · 23.45  Risk assessment

Identify blast radius, correlated dependencies, reversibility, data conversion, simultaneous changes, client commitments and time to recover before the next market event. A CAB can provide cross-functional advice and scheduling coordination. The authorized decision-maker depends on policy and change type.

Assess likelihood and impact with evidence, then residual risk after staged rollout, tested backout and monitoring. A nominally small probability can still be unacceptable when a duplicate trade cannot be undone.

**Interview follow-up**  What would justify deferral despite test success?

A competing dependency change, unavailable validator, untested recovery of migrated state or insufficient safe time remaining.

### Quick revision

Use the right authority for the risk and document what could still go wrong after controls.

### Solved practice

**A standard restart now includes a new sequence-store migration. Which path applies?**

Hint — Check whether the original authorization includes data conversion.

**Solution**  It exceeds the usual restart scope. Raise a new assessed change with migration, compatibility and recovery evidence. Use expedited review only if the actual urgency warrants it.

### Further reading

- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)

---

<a id="ch-23-46"></a>

## 23.46–50  A simulated P1 from change approval through review

In this fictional market, a route upgrade must finish before the local change freeze. The old and new services share a backward-compatible journal.

### What belongs in the execution and rollback plan?

**Syllabus**  23.46  Implementation plans · 23.47  Rollback plans · 23.48  Post-implementation reviews · 23.49  Trading-hours change restrictions

Record precise artifact and configuration versions, prerequisite evidence, named executor and observer, order of actions, expected outputs, abort thresholds and the last safe decision time. Backout must account for state written since deployment. Confirm old readers, ownership transfer, session continuity and downstream reconciliation. Test the plan in advance.

A trading-hours freeze protects critical intervals such as auctions. Document market calendars, time zones and exception authority. After implementation compare intended and actual results, deviations, residual risks, incidents and whether safeguards worked.

**Interview follow-up**  A window ends at 09:00 and rollback plus validation takes 18 minutes. When is the boundary?

08:42 at the very latest without contingency. Set a decision point earlier to allow for approval and variation.

### How would you command a failed release with live exposure?

**Syllabus**  23.50  Complete simulated P1 incident

| UTC | Evidence | Decision |
|---|---|---|
| 08:40 | Version B enabled after checks | Observer compares matched cohorts |
| 09:30 | Cancel acknowledgements silent, 24 live orders | Declare P1, pause new flow, invoke authorized broker cancel path |
| 09:32 | Only B affected, evidence retained | Emergency authority approves isolating B and restoring A |
| 09:35 | Broker reports 20 cancelled, 3 filled, 1 unknown | Reconcile executions and escalate remaining ID individually |
| 09:39 | Last order confirmed cancelled, single owner restored | Verify 21 cancels and 3 fills against risk and records |
| 09:44 | Controlled flow stable, desk confirms | Expand gradually, monitor, issue recovery update |

After the agreed observation period, publish final impact and timeline. Open a problem for the suspect cancel path and an action to reproduce the opening burst. Preserve evidence before concluding the deployment caused the failure.

**Interview follow-up**  Why not reopen at 09:35?

One order is unresolved and the replacement route has yet to prove safe cancellation and consistent ownership.

### Quick revision

Time-box recovery decisions, retain authority during a freeze and reconcile every live obligation before broad reopening.

### Solved practice

**The first alert fired at 09:30, command accepted at 09:31 and the desk validated at 09:44. What do you report?**

Hint — Separate timestamps from inferred start time.

**Solution**  Alert to acceptance was one minute and alert to business validation fourteen. Establish actual impact onset separately before claiming detection or total outage duration.

### Further reading

- [Atlassian — Change types and approvals](https://www.atlassian.com/itsm/change-management/types)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Google SRE — Incident response](https://sre.google/workbook/incident-response/)

# Subject 24  /  Monitoring and Observability

---

<a id="ch-24-01"></a>

## 24.01–08  Observing a trading request from both sides

Monitoring asks whether the expected service is healthy. Observability also lets an engineer explain an unexpected failure using the evidence a system emits.

### How do you start with a user question?

**Syllabus**  24.01  Monitoring fundamentals · 24.02  Observability

Choose an outcome such as “Can the desk cancel an order before a cutoff?” Define the eligible population, expected time and what happens when a reply is missing. Instrument boundaries that distinguish validation, queuing, transport, partner processing and delivery. Design for questions such as whether one release and one route interact badly.

A fixed dashboard is fast for known failure modes. Investigating a new combination requires correlated, queryable data with consistent service identity, deployment version and time. Collecting everything can make both cost and privacy risk unmanageable.

**Observability in an unfamiliar failure**  A monitor can detect a high rejection rate. To ask why one account failed only on a particular revision, correlate bounded route metrics, a trace across the validation stages and restricted logs containing the rule version. Instrument missing decision points. Logging every customer payload adds privacy risk without necessarily making the decision explainable.

**Interview follow-up**  What if telemetry stops during an outage?

Monitor collector health and last sample age independently. Mark data unavailable and use an external probe instead of reporting zero errors.

### What does each signal contribute?

**Syllabus**  24.03  Logs · 24.04  Metrics · 24.05  Traces · 24.06  Events

| Evidence | Question answered | Limitation |
|---|---|---|
| Metric | How many and how slow across a cohort? | Aggregation can hide individual causes |
| Log | What decision or exception occurred for this ID? | Missing or delayed entries can mislead |
| Trace | Which spans formed the critical path? | Sampling may omit the failing transaction |
| Event | What changed, such as a rollout or failover? | Coincidence alone cannot prove causation |

Use bounded labels for metrics and protected identifiers in logs and traces. Link an example from an anomalous histogram bucket to a trace, then inspect the matching event journal.

**Interview follow-up**  Where should an order ID go?

Use a controlled log or trace field. An unbounded time series per order can exhaust monitoring resources.

### How do white-box and black-box checks disagree?

**Syllabus**  24.07  White-box monitoring · 24.08  Black-box monitoring

White-box checks inspect internal queue age or pool use. Black-box checks exercise the visible path from a client-like location. A healthy internal handler with a failing external synthetic suggests an edge, identity or dependency issue. A passing probe can miss an entitlement-specific fault.

**Interview follow-up**  What makes a trading synthetic safe?

Use a sanctioned test endpoint or non-routing identity, verify containment and exclude synthetic traffic from real order counts.

### Quick revision

Pair user outcomes with enough internal evidence to identify the failing boundary.

### Solved practice

**The external probe passes and one client fails repeatedly. Choose the next comparison.**

Hint — Look for dimensions absent from the probe.

**Solution**  Match region, entitlement profile, route and release against a successful client. Compare real outcome counts and trace a redacted failure through the same path.

### Further reading

- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [OpenTelemetry — Signals and context](https://opentelemetry.io/docs/concepts/signals/)

---

<a id="ch-24-09"></a>

## 24.09–18  Golden signals, RED and USE

Read dashboards from business harm down to resource constraints. A CPU chart alone cannot tell whether orders are late.

### Which three layers need coverage?

**Syllabus**  24.09  Infrastructure monitoring · 24.10  Application monitoring · 24.11  Business monitoring

Infrastructure exposes CPU scheduling, memory pressure, filesystem latency, connection drops and capacity. Application telemetry shows queue age, pool waits, exceptions, thread progress and dependency calls. Business telemetry shows acknowledgement rates, actionable rejects, stale orders, reconciliation differences and cancellation success.

For example, increasing pool wait with normal CPU and rising pending age points toward blocked work. Check downstream service time and connection checkout before proposing more cores.

**Interview follow-up**  Can infrastructure alarms precede client impact?

Yes. Forecast exhaustion or loss of redundancy can justify action before latency moves, particularly when expansion has long lead time.

### How do availability and the golden signals fit together?

**Syllabus**  24.12  Availability · 24.13  Latency · 24.14  Traffic · 24.15  Errors · 24.16  Saturation

Availability measures the fraction of eligible service outcomes that meet the agreed success definition. Latency separates successful, failed and timed-out operations. Traffic measures demand, including attempts and unique work. Errors include explicit failures and incorrect responses. Saturation measures how near a constrained resource is to exhaustion, often through queue age or wait.

A fast error path can lower aggregate latency during a serious outage. Split by outcome and expose missing completions with an overdue counter.

**Interview follow-up**  What does declining traffic mean?

It may reflect market close, upstream throttling or a broken entry path. Compare expected calendar volume, attempted submissions and independent reachability.

### When would you use RED versus USE?

**Syllabus**  24.17  RED method · 24.18  USE method

RED tracks rate, errors and duration for a request-serving component. USE examines utilization, saturation and errors for each resource. For a broker adapter, start with reply rate and duration, then examine pool occupancy, waiters and acquisition failures. Include queue processing delay for asynchronous flows.

**Interview follow-up**  Is 100% utilization always a page?

Inspect queue growth, reserve requirements and user harm. A batch worker using allocated CPU productively differs from a saturated cancel queue.

### Quick revision

Use RED to identify affected work and USE to find constrained resources.

### Solved practice

**Requests remain at 500/s, completions fall from 500 to 440/s. Estimate outstanding work after 90 seconds.**

Hint — Assume no departures through another path.

**Solution**  The shortfall is 60/s or 5,400 additional requests. Verify queue age, drops and backpressure before sizing a remedy.

### Further reading

- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

---

<a id="ch-24-19"></a>

## 24.19–24  Percentiles and metric types under missing data

A seemingly excellent p95 can coexist with unacceptable timeouts. Define both the population and the measurement method.

### How do p50, p95, p99 and p99.9 differ?

**Syllabus**  24.19  Percentiles · 24.20  p50, p95, p99 and p99.9

Sort observed latencies. Under the nearest-rank convention take rank ceiling(p × n) with one-based ranks. For 1,000 observations these are ranks 500, 950, 990 and 999. Median describes a typical observation. Higher quantiles expose rare delays, but p99.9 on 100 samples is just the maximum under this convention.

Do not average instance percentiles. Merge raw samples or compatible histogram counts before estimating a fleet quantile. Timing only completed requests excludes the slowest unfinished work. Count all elapsed deadlines separately.

**Practice file**  latency.py

~~~python
"""Fictional accepted submissions. None means overdue without a reply."""
from collections import Counter
from math import ceil

def report(rows, limit_ms=250):
    completed = sorted(t for t in rows if t is not None)
    p95 = completed[ceil(.95 * len(completed))-1] if completed else None
    good = sum(t <= limit_ms for t in completed)
    pct = round(100 * good / len(rows), 3) if rows else None
    return len(rows), p95, pct, Counter(
        'overdue' if t is None else 'late' if t > limit_ms else 'good'
        for t in rows
    )

if __name__ == '__main__':
    east = [40] * 95 + [280] * 4 + [None]
    west = [80] * 900
    for label, values in [('East', east), ('West', west), ('All', east+west)]:
        print(label, report(values))
    assert report([])[1:3] == (None, None)
    assert report([None])[1:3] == (None, 0)
    assert report(east)[1:3] == (40, 95)
    assert report(east+west)[1:3] == (80, 99.5)
~~~

The East cohort has a 40 ms completed p95 yet only 95% meet the 250 ms deadline. West dominates fleet volume and raises the combined good fraction to 99.5%. Inspect both cohort and aggregate.

**Interview follow-up**  Why can two dashboards disagree on p99?

Check interval, population, unit, bucket interpolation, client versus server measurement and whether timeouts were observed.

### How do counters, gauges and histograms behave?

**Syllabus**  24.21  Time-series data · 24.22  Counters · 24.23  Gauges · 24.24  Histograms

A time series consists of samples keyed by metric name and label set. A counter accumulates events and may reset on restart. Estimate rates per series before adding so resets are handled locally. A gauge can rise or fall, such as current pending orders. A classic histogram uses cumulative bucket counters, a count and a sum. Choose bucket boundaries around the service objective.

~~~promql
histogram_quantile(0.99,
  sum by (le, route) (rate(ack_seconds_bucket[5m])))
~~~

This estimates a quantile per route for compatible classic buckets. A bucket at 0.25 seconds provides a direct count within target. Divide by an aligned eligible population for the SLI. Buckets cannot count requests never observed by this instrument.

**Interview follow-up**  Why avoid a gauge for total errors?

A changing current value can lose intervening increments. A monotonic event counter supports rates across scrapes and restarts.

### Quick revision

State the denominator, quantile convention, reset behaviour and treatment of overdue work.

### Solved practice

**Four of 100 requests timed out and the other 96 took 20 ms. Is p99 enough?**

Hint — Calculate two measures.

**Solution**  Completed p99 is 20 ms. Only 96% of all requests met a 250 ms deadline. Alert on the latter and inspect the timeout path.

**One interval has 20 slow requests out of 100. Another has 10 out of 900. Compute the combined slow fraction.**

Hint — Weight by request counts.

**Solution**  30/1,000 = 3%. Averaging 20% and 1.11% would give about 10.56%, incorrectly weighting the intervals equally.

### Five-stage interview · A fast dashboard hides a slow route

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. Can the team average p95 values from two gateways?

Percentiles describe rank within individual distributions. They generally cannot be averaged into a combined percentile. Obtain raw observations or compatible histogram counts over the same interval, including request populations and failed or censored samples.

#### 2. A handles 990 calls at 5 ms and B handles ten at 2 seconds. What is the fleet p95?

Using nearest rank, observation 950 of 1,000 is 5 ms. Route B still gives every caller a two-second delay. Even the nearest-rank fleet p99 is 5 ms here. Measure route objectives and counts as well as the fleet distribution.

#### 3. How can you compute the fraction meeting 100 ms?

Using identical cumulative bucket boundaries, sum the interval increases in the 100 ms buckets across instances and divide by increases in total observations. The example gives 990/1,000 or 99%. Account for counter resets before aggregation and represent no traffic explicitly.

#### 4. What happens if the slow gateway stops exporting metrics?

The apparent fraction can rise to 100% while the service degrades. Compare expected targets with successful scrapes, independently check logical session health and reconcile accepted requests with terminal outcomes. Treat stale samples as unknown.

#### 5. How do you preserve route visibility without exploding metric count?

Keep a bounded set of service, route, region and result labels. Place order IDs in access-controlled logs or traces and link representative slow requests. Set low-traffic policies based on individual severe failures and backlog age alongside aggregate burn rates.

### Further reading

- [Prometheus — Metric types](https://prometheus.io/docs/concepts/metric_types/)
- [Prometheus — Histograms and summaries](https://prometheus.io/docs/practices/histograms/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)

---

<a id="ch-24-25"></a>

## 24.25–32  Alerts people can act on

An alert earns a page when a named responder can prevent or reduce material harm in the time available.

### How do you set thresholds for an opening burst?

**Syllabus**  24.25  Alert thresholds · 24.26  Static and dynamic thresholds · 24.27  Alert fatigue

Use static bounds for hard safety constraints, such as a failed risk snapshot. Dynamic bounds compare equivalent periods by venue, session and weekday. Guard against holidays and a baseline that learns an ongoing incident. Combine a short confirmation window with sustained evidence and a minimum sample count for noisy ratios.

Use different enter and recovery thresholds to reduce flapping. Review repeated false positives, nonactionable pages and missed incidents together. A low-volume route may need a single aging-order rule because percentage thresholds lack power.

**Interview follow-up**  When should you skip a long persistence window?

An urgent cancellation failure or invariant breach may require immediate response even at low volume.

### How do you reduce duplicate alerts without concealing impact?

**Syllabus**  24.28  Alert deduplication · 24.29  Alert suppression · 24.30  Alert correlation · 24.31  Escalation policies

Deduplication combines repeated notifications for the same fingerprint. Grouping batches related instances. Inhibition suppresses a dependent symptom when an upstream condition is active. A silence is a scoped, expiring notification exception. Correlation proposes related events using topology, timing and change records.

Preserve underlying alerts and independent business alarms. Escalate unacknowledged pages to a secondary and then the duty lead according to policy. Test the entire delivery path, including out-of-hours routing.

**Interview follow-up**  What is a dangerous silence?

A wildcard that hides all routes through the next open. Scope by service and instance, record an owner and test automatic expiry.

### How would you lay out an incident dashboard?

**Syllabus**  24.32  Dashboard design

Put customer outcome, volume, missing-data status and business deadline first. Show route and build breakdowns next, then queue, dependency and resource evidence. Align time axes and units, annotate releases and link directly to filtered traces, logs, runbooks and the service owner.

**Interview follow-up**  Why show counts next to percentages?

One error out of two and 5,000 out of 10,000 have the same rate and different operational consequences.

### Quick revision

Page on actionable risk, preserve independent signals and build the path from symptom to evidence.

### Solved practice

**One upstream outage generates 80 pod alerts and 2 desk alerts. What is grouped?**

Hint — Use shared cause and distinct business impact.

**Solution**  Group pod alerts under the dependency while preserving instance detail. Keep desk impact visible and separately escalate if cancellations fail. Verify that inhibition ends after the dependency recovers.

### Further reading

- [Google SRE — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Prometheus — Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana — Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)

---

<a id="ch-24-33"></a>

## 24.33–38  Monit checks and bounded restart control

Monit can check local services, resources and files on a schedule. Decide which supervisor owns recovery before enabling automated actions.

### How does a Monit cycle work?

**Syllabus**  24.33  Monit architecture · 24.34  Monit configuration · 24.35  Process monitoring

The daemon reads its control file, polls configured tests, tracks state across cycles and executes configured actions or notifications. A PID file can be stale or reused. Check service behaviour as well as process existence. Restrict control-file permissions and validate syntax before a reviewed reload.

~~~text
set daemon 30
check process demo with pidfile /run/demo.pid
  if does not exist then alert
  if failed host 127.0.0.1 port 9080 protocol http
     request "/ready" for 3 cycles then alert
check file batch_marker with path /srv/demo/complete
  if timestamp > 26 hours then alert
check filesystem queue_disk with path /srv/demo
  if space usage > 85% then alert
~~~

This is an alert-only example. Configure recipients and delivery separately. Check paths and supported syntax using monit -t against the practice configuration. Three failed polls at 30-second intervals ordinarily detect a persistent failure in roughly 60–90 seconds plus probe time.

**Interview follow-up**  Can a PID check prove service health?

No. The process may be alive but deadlocked. Use bounded functional checks and independent completion metrics.

### What should prevent a restart loop?

**Syllabus**  24.36  Service restart controls · 24.37  File monitoring · 24.38  Resource monitoring

Use one supervisor, bounded attempts, an escalation and a stop condition. For an eligible stateless process with validated start and stop methods, a Monit rule such as “if 3 restarts within 5 cycles then unmonitor” stops repeated intervention. Arrange independent notification and explicit recovery of monitoring. An order-session owner needs stronger state and fencing checks.

File age detects an old marker but cannot prove its business date or totals. Resource tests should include disk space and inodes, sustained CPU or memory and remaining time to depletion. A full queue disk can make a restart more damaging.

| Monitor | Useful threshold example | Recovery test |
|---|---|---|
| Process | PID missing on a second observation | Correct executable, owner and functional response |
| File | Completion marker older than scheduled tolerance | Expected business date, version and reconciled totals |
| Resource | Free space below required replay headroom | Drain succeeds and time to exhaustion stabilizes |

**Interview follow-up**  Why might the file check page on a holiday?

It measures elapsed wall time. Add calendar-aware business validation and the expected next completion time.

### Quick revision

Combine process, task, file and capacity evidence with one bounded recovery owner.

### Solved practice

**A 30-second cycle checks for five consecutive failures. Is it suitable for a 45-second cutoff?**

Hint — Account for poll alignment.

**Solution**  Detection takes about 120–150 seconds plus probe time. Use a faster dedicated signal and test its end-to-end notification delay.

### Further reading

- [Monit — Configuration manual](https://mmonit.com/monit/documentation/monit.html)
- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

---

<a id="ch-24-39"></a>

## 24.39–45  Choosing a telemetry stack and following a trace

Start with the investigation you need to support. Storage, visualization, alert evaluation and instrumentation solve different parts of it.

### How would you divide work across monitoring products?

**Syllabus**  24.39  Datadog · 24.40  Grafana · 24.41  InfluxDB · 24.42  Splunk

| Tool | Typical use | Design check |
|---|---|---|
| Datadog | Managed infrastructure, application telemetry and monitors | Agent coverage, tags, sampling, data residency and cost |
| Grafana | Query data sources and align panels and alerts | Time range, source access and query cost |
| InfluxDB | Store time-stamped measurements with fields and tags | Schema, retention and version-specific query language |
| Splunk | Index events and investigate with SPL | Extraction quality, ingestion delay and access controls |

A small team may choose a managed platform for integrated operations. An existing metrics store plus a dashboard and log search can serve the same investigation with less migration. Estimate ingestion and retention before duplicating high-volume FIX traffic.

For one route, use a Datadog monitor scoped to service and environment and group it by a bounded route tag. Require a minimum eligible count for the ratio and configure a separate no-data response. In an InfluxDB v2 schema, a measurement such as route_health can store route and region as tags, pending_count and oldest_ms as numeric fields and the observation instant as timestamp. Do not create a tag per order. In Grafana, use a route variable to constrain panels and carry the same time interval into the linked Splunk investigation.

**Interview follow-up**  Why can a Grafana panel disagree with its source?

Check time zone, downsampling, dashboard variables, missing-value transformations and aggregation interval.

### How does Prometheus obtain a rate?

**Syllabus**  24.43  Prometheus fundamentals

In the usual pull model, Prometheus discovers and scrapes targets, stores labeled samples and evaluates rules. PromQL computes windowed rates and aggregates. Alert rules feed Alertmanager for grouping and routing. A failed scrape can remove evidence of errors, so monitor target health and absent series separately.

~~~promql
sum by (route) (rate(order_rejects_total[5m]))
~~~

**Interview follow-up**  What grows when you add a label?

Every distinct combination creates another series. Estimate route × instance × outcome × bucket counts before rollout.

### How does a distributed trace cross a queue?

**Syllabus**  24.44  OpenTelemetry fundamentals · 24.45  Distributed tracing

OpenTelemetry APIs and SDKs create spans and propagate context. A collector can receive, process, filter and export telemetry. Instrument enqueue, wait and consumption with propagated context or span links for batches. Preserve a business correlation ID independently of sampling. Do not put credentials in propagated baggage.

A trace groups related spans. Identify the critical path instead of summing overlapping child durations. A 100 ms parent with parallel 60 and 70 ms children may spend only 70 ms waiting if both start together.

**Interview follow-up**  Why can a trace break at a broker?

Headers may be stripped, sampling differ or another organization may not propagate context. Correlate approved message IDs and timestamps instead.

### Quick revision

Select a measurement pipeline with explicit boundaries, cost controls and trace continuity.

### Solved practice

**Two parallel spans take 40 and 55 ms, followed by 12 ms serial work. Estimate elapsed time.**

Hint — Assume simultaneous start and no extra delay.

**Solution**  The longer branch gates progress. Elapsed time is 55 + 12 = 67 ms. Compare with the parent duration to find uninstrumented gaps.

### Further reading

- [Datadog — Monitors](https://docs.datadoghq.com/monitors/)
- [Grafana — Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)
- [InfluxData — InfluxDB concepts](https://docs.influxdata.com/influxdb/v2/reference/key-concepts/)
- [Splunk — Stats command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/stats)
- [Prometheus — Metric types](https://prometheus.io/docs/concepts/metric_types/)
- [OpenTelemetry — Traces](https://opentelemetry.io/docs/concepts/signals/traces/)

---

<a id="ch-24-46"></a>

## 24.46–50  Project · Design a market-open monitoring system

Design for a desk that must detect a silent order path, a slow partner and exhaustion of replay capacity.

### What distinguishes endpoint checks, synthetics and capacity alarms?

**Syllabus**  24.46  Health endpoints · 24.47  Synthetic monitoring · 24.48  Capacity monitoring

A local liveness check tests progress. Readiness checks safe admission. Expose minimal responses and restrict detailed diagnostics. An independent synthetic checks a real path through authorization and a simulator without creating market exposure. Monitor the probe runner itself and separate test identities.

Forecast capacity from queue growth, oldest age and sustainable drain rate. With 30,000 waiting and service exceeding arrivals by 500/s, estimated recovery is 60 seconds under constant load. If arrivals exceed service there is no finite catch-up without intervention. Include failure and replay headroom.

**Interview follow-up**  Why avoid restarting all instances on a partner outage?

They share the failed dependency. Restarting removes warm capacity, risks synchronized retries and obscures the original evidence.

### What would you build and how would you test it?

**Syllabus**  24.49  Trading system dashboards · 24.50  Monitoring design project

**Telemetry path**  Gateway counters and spans → Local filtering → Metrics and trace stores → Rules and dashboards → On-call and desk

Start with accepted orders, time to definitive response, pending age, cancel success and reconciliation breaks by bounded route. Define a deadline and expected volume by session. Build a separate page for missing telemetry. Link each alert to a first query, named owner, fallback and recovery test.

Rehearse a disconnected gateway, an instrument-specific stale quote, a replay storm and a stopped collector. Record detection time, correct page routing, deduplication, evidence quality and time to verified recovery. Compare the dashboard with the simulator’s known truth.

**Interview follow-up**  What would make the project fail acceptance?

A silent collector appears healthy, the wrong team is paged, or the dashboard clears while the known outstanding orders remain stuck.

### Quick revision

Specify outcomes and failure tests before selecting charts or setting thresholds.

### Solved practice

**A queue falls from 45,000 to 39,000 in 30 seconds. How long to clear now?**

Hint — Assume net drain stays constant.

**Solution**  Net drain is 200/s. The remaining 39,000 need 195 seconds. If the deadline is two minutes away, escalate capacity or admission controls now.

### Further reading

- [Kubernetes — Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)

---

<a id="ch-24-lab"></a>

## 24.lab  Trading dashboard field guide

Each row describes an observable contract. Calibrate thresholds against the venue agreement, session schedule, route and business risk.

### How do you detect a broken FIX session?

**Syllabus**  FIX session availability · Heartbeat activity · Sequence gaps

Session availability is time logged on and usable divided by scheduled service time. Track inbound and outbound activity separately. A quiet application can be healthy when negotiated heartbeat and test-request behaviour are correct. A sequence number above the next expected inbound value indicates a possible gap. Track unresolved ranges, resend progress and age.

**Interview follow-up**  Should any gap trigger a sequence reset?

No. Follow the negotiated recovery procedure, distinguish gap fills from missing business messages and reconcile recovered state.

### Which order-level indicators expose hidden risk?

**Syllabus**  Order acknowledgement latency · Order rejection rate · Execution delays · Pending order counts · Stale orders

Measure acceptance to correlated acknowledgement, including overdue submissions. Split rejects by business rule, technical reason and route using an eligible denominator. Separate time waiting for a market fill from the delay delivering a confirmed execution. Pending count measures work in unresolved states. Stale-order detection compares age with expected state transitions, order type and time in force.

**A denominator for acknowledgments**  In the last minute 1,000 orders were accepted, 970 have timely responses, 20 are overdue and ten are still inside the response window. For the 990 mature requests the on-time ratio is 970/990 or about 97.98%. Display the ten pending separately and include late rejects according to the declared service definition.

**Interview follow-up**  Is a resting limit order stale after five minutes?

Possibly not. An acknowledged working limit can legitimately rest. A five-minute pending cancel warrants a different response.

### How do you localize data, queue and connectivity failures?

**Syllabus**  Market data freshness · Message queue depth · Broker connectivity

Measure market data source age and receive age by active instrument class. A quiet instrument needs feed-level sequence and heartbeat context. Pair queue depth with oldest age, ingress and egress. Check broker connectivity at TCP, TLS, FIX and business layers to distinguish a reachable socket from a usable route.

**Interview follow-up**  Why show quote age and queue age together?

Fresh arrivals with old published quotes suggest local consumer lag. Both stale suggests an earlier feed failure or clock issue.

### What closes the loop after trading?

**Syllabus**  Position mismatches · Trade reconciliation breaks · Batch completion · Start-of-day readiness · End-of-day processing

Compare positions on the same as-of basis, account, instrument and unit. Reconcile trade IDs, versions, side, quantity and economics, since net quantities can mask opposing breaks. Monitor each batch against expected input, completion, totals and deadline. Start-of-day readiness requires approved limits and reference versions. End-of-day requires late-event handling, outstanding order review and explicit sign-off.

**Gate the start and end of day**  At the open, require current reference data, ready sessions, prior-day exception ownership and a successful readiness probe. At the close, compare expected files, unique executions, position totals and settlement instructions at a common watermark. Page on an unresolved material break or a missed deadline. An empty exception table is ambiguous until upstream completion is proven.

**Interview follow-up**  What if the position difference is zero but two trades are missing?

Offsetting fills can cancel in net exposure while fees and settlement remain wrong. Preserve trade-level checks.

### Quick revision

Observe session continuity, order outcomes, data freshness and business-date completion independently.

### Solved practice

**Design an alarm for a logged-on session with six orders awaiting acknowledgements and no queue growth.**

Hint — A flat queue can still be unhealthy.

**Solution**  Measure the oldest pending age and completion rate against the route deadline. Inspect heartbeat, sequence continuity and broker status. Escalate overdue IDs even if no new orders arrive.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Implementing SLOs](https://sre.google/workbook/implementing-slos/)

# Subject 25  /  Log Analysis and Troubleshooting

---

<a id="ch-25-01"></a>

## 25.01–08  Choosing the right log for the question

Every record has a producer, a write point and a blind spot. Locate the system that can actually establish the fact in dispute.

### What does each trading application record prove?

**Syllabus**  25.01  Application logs · 25.02  System logs · 25.03  Audit logs · 25.04  FIX logs

Application logs describe decisions, retries and local context. A log emitted before a send proves intent only. System logs show process exits, kernel pressure and supervisor actions. Audit logs establish who performed an action under which identity and authorization. Protect them against tampering and limit access.

A FIX journal exposes message direction, session identity, sequence and business tags. Distinguish a local serialized message from a peer acknowledgement. In a replay, the same business event may be observed again. Compare the session epoch, sender, target, sequence, execution ID and event type.

**Interview follow-up**  What proves a client saw an acknowledgement?

An outbound log alone is insufficient. Look for agreed delivery confirmation or the client-side receipt and processing trail.

### How do database, network, access and error logs change your diagnosis?

**Syllabus**  25.05  Database logs · 25.06  Network logs · 25.07  Access logs · 25.08  Error logs

| Record | Useful evidence | Blind spot |
|---|---|---|
| Database | Commit, rollback, lock waits and slow statements where recorded | A slow-query entry alone does not prove commit |
| Network | Connection attempts, resets, path and retransmissions | Encrypted packets rarely expose the business result |
| Access | Request path, caller identity, status and duration at the edge | A 202 response can precede asynchronous failure |
| Error | Exception chain and failing component | The visible error may be a consequence of earlier saturation |

Build the minimal timeline that joins these sources. Confirm zone, scope, retention and whether each producer samples or buffers. Avoid centralizing entire sensitive payloads for convenience.

**Interview follow-up**  Why can an HTTP 200 coexist with a failed order?

The request may return a valid application-level rejection or an earlier accepted status. Check the documented payload and terminal business event.

### Quick revision

Match the assertion to the producer capable of proving it.

### Solved practice

**The gateway reports sent, access logs show acceptance and the desk reports no order. What do you request?**

Hint — Trace beyond the local boundary.

**Solution**  Obtain broker status using the scoped order ID, inbound session history, committed ledger events and downstream delivery. Preserve unknown status until the external obligation is resolved.

### Further reading

- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)

---

<a id="ch-25-09"></a>

## 25.09–14  Designing a log line that survives an incident

A useful event can be filtered by machines and interpreted by a person without the host’s local settings.

### What belongs in structured logs?

**Syllabus**  25.09  Structured logging · 25.10  Unstructured logging · 25.11  Logging levels

Use a stable event name, schema version, timestamp with offset, service, build, host, severity, scoped correlation ID, outcome and typed duration with units. A JSON record supports direct filtering. Free text can preserve human context, but changing word order breaks positional parsing. Retain original text for exceptions under appropriate controls.

~~~json
{"v":1,"ts":"2026-06-15T13:30:01.250Z","event":"ack_timeout","level":"WARN","order":"K17","route":"B","elapsed_ms":250}
~~~

Debug records provide bounded diagnostics, info records state transitions, warnings indicate degradation, errors identify failed operations and fatal records describe termination. Reserve paging for actionable impact. Rate-limit repeated noise while preserving counts and audit evidence.

**Unstructured logging**  A message such as “late reply for O7 after 200” leaves both units and event meaning implicit. Emit event=ack_received, correlation=O7, elapsed_ms=200 and clock_source=monotonic under a versioned schema. Preserve the original timezone where relevant. A parser should count unknown formats and retain safe evidence for investigation.

**Interview follow-up**  Why store elapsed_ms as a number?

String sorting can rank 100 before 20. A typed measure with explicit units supports accurate aggregation.

### How do you compare clocks across machines?

**Syllabus**  25.12  Timestamp formats · 25.13  UTC and local time · 25.14  Time synchronization

Keep the original timestamp and convert offset-aware instants to UTC. Local time can repeat during daylight-saving transitions. A time zone region and business date are useful for calendars. A numeric offset disambiguates an instant. Store event and observed time separately to detect ingestion lag.

Time synchronization reduces drift but leaves uncertainty. Record clock quality and steps. For local elapsed durations use a monotonic clock. For cross-host ordering use sequence, causal links and skew bounds. Nanosecond formatting does not guarantee nanosecond accuracy.

**Interview follow-up**  Can an apparent negative latency be real?

The physical duration is nonnegative. Check time zone conversion, clock skew, mixed event definitions and buffered logs.

### Quick revision

Capture typed fields, two relevant clocks and enough context to distinguish time from ordering.

### Solved practice

**Host A sends at .100 and B receives at .097. Both may be off by 4 ms. What can you infer?**

Hint — Combine the two uncertainty bounds.

**Solution**  Observed difference is −3 ms with up to ±8 ms clock error. The possible physical interval includes 0–5 ms. The timestamps alone cannot measure a precise transit time.

### Further reading

- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)

---

<a id="ch-25-15"></a>

## 25.15–19  Joining IDs and interpreting stack traces

Business identity usually outlives an individual request, process or connection. Choose the join key for the question you are asking.

### How do correlation IDs and trace IDs differ?

**Syllabus**  25.15  Correlation identifiers · 25.16  Trace identifiers

An application correlation ID follows a logical workflow across retries and asynchronous steps if deliberately propagated. A trace ID identifies a particular tracing context and span IDs distinguish operations within it. A retry can create a new trace and retain a stable workflow ID. Store a mapping at trust boundaries and validate inbound identifiers.

**Trace the causal chain**  An outer exception says order publication failed. The inner exception reports a connection timeout while acquiring a database connection. Inspect pool wait and transaction state before classifying it as a broker problem. Join one failed trace with a successful neighbor and determine the last completed durable step.

**Interview follow-up**  Why keep a workflow ID if every service emits spans?

Sampling, cross-company gaps and delayed processing can break trace continuity. Durable records need an independent lookup key.

### Which IDs link a replacement and its executions?

**Syllabus**  25.17  Order identifiers · 25.18  Session identifiers

Join the original client order ID to its replacement chain, broker OrderID and execution reports. Preserve OrigClOrdID references and distinguish parent and child orders. Scope by relevant counterparty, trading date or agreed uniqueness domain. MsgSeqNum belongs to a session and direction, not a global trade.

~~~text
workflow W9   client K17 -> replace K18 (original K17)
session S1    inbound 92    broker order B7    execution A2
trace T8      ingress span S4    persistence span S5
~~~

**Interview follow-up**  Can the same sequence number appear twice legitimately?

Yes, across directions or session epochs and on replay. Compare the full context and business effect.

### How do you read a nested exception?

**Syllabus**  25.19  Stack traces

Identify the exception type, message, first relevant application frame and chained causes. In a Java-style wrapper a top-level submission failure may contain a pool timeout caused by unavailable connections. Inspect pool metrics and prior checkout durations before claiming a database outage. A stack describes one execution path and may end at an asynchronous boundary.

**Interview follow-up**  What does an identical stack across 500 errors suggest?

A common failure location. Group by normalized type and frame, then split by upstream cause, version and affected input.

### Quick revision

Use correlation for workflow, trace for execution, scoped IDs for business identity and frames for code context.

### Solved practice

**K17 and K18 appear with the same broker ID. Is this a duplicate?**

Hint — Look for state transitions.

**Solution**  A replacement can preserve broker identity while changing client ID. Verify the original reference, accepted replacement and execution history before treating either record as duplicate.

### Further reading

- [OpenTelemetry — Traces](https://opentelemetry.io/docs/concepts/signals/traces/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [GDB — Backtraces](https://sourceware.org/gdb/download/onlinedocs/gdb.html/Backtrace.html)

---

<a id="ch-25-20"></a>

## 25.20–26  Searching large files and quantifying a burst

Narrow by time, host and stream before scanning. Preserve the original files and run expensive searches against approved copies.

### How do you search rotated and multiline logs?

**Syllabus**  25.20  Searching large files · 25.21  Compressed logs · 25.22  Regular expressions · 25.23  Multiline event processing

Use a fixed string for a known ID and a bounded regular expression when token boundaries matter. Search active and rotated windows. Stream decompression to avoid a large temporary copy. Limit context and treat a nonmatch differently from a missing or unreadable source.

~~~bash
LC_ALL=C grep -nF 'order=K17 ' gateway.log
gzip -cd gateway.log.1.gz | grep -E '(^|[[:space:]])order=K17([[:space:]]|$)'
awk '/^[0-9][0-9][0-9][0-9]-/ {keep=($0 ~ /order=K17( |$)/)} keep' service.log
~~~

The awk example assumes each event begins with an ISO date and continuation lines never do. It retains following stack lines for a matching header. For interleaved writers use structured event boundaries at the source. Avoid applying an untested pattern across a full fleet during peak load.

**Interview follow-up**  Why might the fixed search miss a real match?

It assumes a trailing space and a particular field format. Check line endings, JSON encoding, compression and whether the ID appears only in a continuation.

### How do you compare frequency and latency across releases?

**Syllabus**  25.24  Error aggregation · 25.25  Frequency analysis · 25.26  Latency analysis

Normalize variable IDs out of error signatures, preserve type and first relevant frame, then count unique affected operations per interval. Separate logged attempts from business failures. Normalize by eligible volume and compare equivalent market phases, versions and routes.

Compute latency by pairing the right start and terminal events per attempt or logical order. Report p50, p95 and tail counts with sample size and open timeouts. Match units and clock domains. Late-arriving records can revise the last interval.

**Interview follow-up**  Why avoid counting stack lines as errors?

One exception may span dozens of lines and be logged by multiple layers. Use a normalized event and scoped identity.

### Quick revision

Bound the scan, reconstruct complete events and normalize by eligible traffic.

### Solved practice

**Version A has 60 errors in 30,000 attempts. Version B has 20 in 2,000. Which deserves attention?**

Hint — Normalize by exposure.

**Solution**  A has 0.2% and B has 1%. B’s rate is five times higher. Check retry amplification and comparable traffic before attributing it to the release.

### Further reading

- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU / awk programming](https://www.gnu.org/software/gawk/manual/gawk.html)
- [Splunk — Stats command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/stats)

---

<a id="ch-25-27"></a>

## 25.27–32  Rotation, retention and centralized search

A search system is another distributed application. A silent index can indicate ingestion failure rather than a quiet service.

### How do you avoid losing evidence during rotation?

**Syllabus**  25.27  Log rotation · 25.28  Log retention · 25.29  Sensitive data handling

Renaming an active file and creating another requires the writer to reopen its handle. Otherwise the process continues writing the old inode. Copy-and-truncate helps legacy writers but can lose records during the copy boundary. Track offsets with file identity and test collector behaviour on restart and rotation.

Define separate retention and access for operational, audit and regulated records using approved schedules and holds. Protect in transit and at rest, restrict export, redact before ingestion and exclude credentials, tokens and unnecessary personal data. Encode untrusted fields to prevent forged lines.

**Interview follow-up**  Why can disk use stay high after deletion?

A process may still hold the deleted file open. Identify its descriptor and arrange an approved reopen. Preserve needed evidence first.

### How do you validate a Splunk query?

**Syllabus**  25.30  Centralized logging · 25.31  Splunk searches · 25.32  Querying structured logs

Collectors buffer and forward, an indexer stores events and search extracts fields. Check source heartbeat, timestamp parsing, index lag, access scope and dropped records before interpreting a zero. On a fictional JSON index, constrain time and source before extracting and aggregating fields.

~~~spl
index=training sourcetype=router_json earliest=-30m latest=now
| spath
| search event=ack_result
| stats count AS attempts count(eval(outcome="timeout")) AS missed
    perc95(elapsed_ms) AS p95 BY route
| eval miss_pct=round(100*missed/attempts,2)
~~~

This assumes one result per attempt, including timed-out results. It excludes submissions that never emitted a result. Reconcile against ingress and investigate null durations. Confirm field extraction and sample events before saving the query.

**Centralized logging**  A producer, file tailer, transport buffer and search index can each introduce delay or duplication. Measure event, collection and index times separately. Rotate a fixture under load and compare source record IDs with searchable records. Retention must cover the required investigation horizon while honoring access and deletion obligations.

**Interview follow-up**  Can p95 from result records prove the gateway SLO?

Only if its population and measurement boundaries match the SLI. Otherwise compare submitted IDs with definitive results at the deadline.

### Quick revision

Protect the source trail and validate ingestion, field meaning and denominator before trusting an aggregate.

### Solved practice

**An index shows zero errors and zero events for a normally busy route. Is it healthy?**

Hint — Check evidence availability first.

**Solution**  Compare source files, collector checkpoints, last ingest time, routing and independent demand. Mark the panel unknown until the missing evidence is explained.

### Further reading

- [logrotate — Rotation and file handling](https://github.com/logrotate/logrotate/blob/main/logrotate.8.in)
- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Splunk — Stats command reference](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.4/search-commands/stats)
- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

---

<a id="ch-25-33"></a>

## 25.33–38  Reconstructing missing and duplicate events

Model a successful workflow as a series of expected transitions, each with a correlation key, source and deadline. Then compare a failed one.

### How do you prove a transition is missing?

**Syllabus**  25.33  Cross-system correlation · 25.34  Distributed event timelines · 25.35  Identifying missing events

Join by scoped order and attempt, normalize event time and retain source sequence and ingestion time. Establish which stages are mandatory, including valid rejection branches. Compare expected sends with receipts using an anti-join after the allowed lateness interval. Check coverage of rotated logs, alternate hosts and unsampled business records.

~~~sql
SELECT s.session_id, s.client_id
FROM submitted s
WHERE s.deadline_utc <= '2026-06-15 13:31:00'
  AND NOT EXISTS (
    SELECT 1 FROM responses r
    WHERE r.session_id=s.session_id AND r.client_id=s.client_id
      AND r.business_date=s.business_date
      AND r.received_utc <= s.deadline_utc);
~~~

This assumes one submission per scoped key. It finds missing on-time responses, including late successes. Use another lookup without the deadline to separate late from never observed.

**Interview follow-up**  When should you avoid a session-only join?

A recovery feed or drop copy can deliver the same business event through another session. Use the documented mapping.

### How do you distinguish duplicate observation from duplicate effect?

**Syllabus**  25.36  Duplicate event detection · 25.37  Comparing successful and failed workflows · 25.38  Root cause versus downstream symptoms

Compare direction, replay markers, event identity and economic payload. One execution logged by two collectors, a replay of that execution and two distinct fills require different responses. Confirm the number of durable postings and resulting position before modifying any state.

Align a healthy and failed timeline at submit. Locate the first meaningful divergence, then test candidate causes against independent evidence. A later client timeout is a symptom if the acknowledgement worker stopped earlier. A nearby network event alone cannot establish why the worker stopped.

**Interview follow-up**  What if an execution ID is reused with changed economics?

Quarantine the conflict. Check correction references and uniqueness scope. Never silently discard changed content as a repeat.

### Quick revision

Test missing events against a complete expected population and count economic effects independently of log lines.

### Solved practice

**K17 receives two identical reports and one database commit. What should you inspect next?**

Hint — Determine event type and effect.

**Solution**  Check whether the reports acknowledge order acceptance or a fill, compare scoped identity, inspect the ledger uniqueness rule and verify external state. One commit line may include more than one change.

**Two machines record send at 10 ms and receive at 8 ms. The receiver clock is five milliseconds behind. Estimate transit.**

Hint — Convert to a common clock.

**Solution**  Receive becomes 13 on the sender clock, giving 3 ms. Document uncertainty and measurement location. If the offset is only known within ±4 ms, the comparison cannot establish a precise one-way latency.

### Five-stage interview · A duplicate fill appears only in the logs

Try each question aloud before checking the reasoning. Related practice is in Project 17.

#### 1. Two matching lines appear 300 ms apart. Has the desk bought twice?

First establish where the duplication happened. A collector can reread a rotated file, a session can resend a report, or an application can commit twice. Correlate source file identity and offset, session epoch and sequence, execution key and committed ledger.

#### 2. Which timeline supports a collector replay?

Two indexed records with the same host, file identity, byte offset and event body but different ingestion times suggest recollection. Confirm a single native entry, one gateway receipt and one posting. Preserve the source before rotation removes it.

#### 3. A 40-share report repeats and another 60 arrives. What totals should you compare?

Raw logged quantity may be 140. For a confirmed repeat with identical business payload, effective fills total 100. Compare order cumulative quantity, signed position movement and broker confirmation. Equal totals can still hide a price discrepancy.

#### 4. The repeated execution ID carries a new price. How should the report classify it?

Keep both versions and label a conflict. Look for a correction event, a reference to the original trade or a mapping error. An arbitrary first-row or last-row rule would hide the disagreement. Isolate affected settlements until authorized resolution.

#### 5. Where would you deduplicate?

At ingestion, preserve raw evidence and mark collector duplicates. At the business writer, atomically enforce the agreed economic key and idempotent effects. Each layer needs its own retention and collision tests. Deleting apparent duplicates from source logs sacrifices diagnostic evidence.

### Further reading

- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
- [Google SRE — Effective troubleshooting](https://sre.google/sre-book/effective-troubleshooting/)

---

<a id="ch-25-39"></a>

## 25.39–40  Lab · Five sources, one delayed acknowledgement

The fixture joins application, FIX, database, system and network records. It uses selected tags and a single fictional session. It is intentionally small enough to reconstruct by hand.

### How do you preserve a reproducible investigation?

**Syllabus**  25.39  Evidence preservation

Capture original time range plus context, system identity, timezone, version, query, extraction time and known gaps. Store approved originals with integrity checks and access history. Work on redacted copies and keep the mapping restricted. Record each transformation so another investigator can reproduce the timeline.

**A falsifiable timeline**  A gateway records a receipt 25 ms after send, the database commits 10 ms later and the screen changes after a further 900 ms. If clocks align, most delay follows persistence. Check the projection watermark and client refresh interval. If clocks differ by up to a second, obtain local duration measurements before assigning blame.

**Interview follow-up**  Why preserve both event and ingest order?

Event order supports causality, while ingestion order can explain why the on-call view initially lacked the recovery event.

### What can the automated timeline conclude?

**Syllabus**  25.40  Automated log analysis

Run the script and compare K16 with K17. It normalizes offsets, sorts records, calculates submit-to-visible duration and flags repeated inbound business observations. Inspect the raw events before reading the solution. The fixture assumes a single submit and visibility event per order. Production processing must preserve retries, session epochs, malformed records and corrections.

**Practice file**  timeline.py

~~~python
"""Fictional cross-system evidence. FIX rows show selected tags only."""
from datetime import datetime, timezone
from collections import Counter

records = """2026-06-15T09:30:00.000-04:00 app K16 submit
2026-06-15T13:30:00.004Z fix K16 OUT 35=D 34=7 11=K16
2026-06-15T13:30:00.020Z fix K16 IN 35=8 34=91 11=K16 17=A1 150=0
2026-06-15T13:30:00.022Z db K16 COMMIT state=NEW seq=1
2026-06-15T13:30:00.023Z app K16 visible
2026-06-15T13:30:01.000Z app K17 submit
2026-06-15T13:30:01.003Z fix K17 OUT 35=D 34=8 11=K17
2026-06-15T13:30:01.050Z system - rx_worker_stalled host=g1
2026-06-15T13:30:01.060Z network - tcp_reset peer=demo session=S1
2026-06-15T13:30:01.250Z app K17 timeout
2026-06-15T13:30:02.100Z fix K17 IN 35=8 34=92 11=K17 17=A2 150=0 43=Y
2026-06-15T13:30:02.105Z db K17 COMMIT state=NEW seq=1
2026-06-15T13:30:02.110Z fix K17 IN 35=8 34=92 11=K17 17=A2 150=0 43=Y
2026-06-15T13:30:02.120Z app K17 visible"""

events = []
for line in records.splitlines():
    stamp, source, key, detail = line.split(' ', 3)
    when = datetime.fromisoformat(stamp.replace('Z', '+00:00'))
    events.append((when.astimezone(timezone.utc), source, key, detail))
seen = Counter()
start, elapsed = {}, {}
for when, source, key, detail in sorted(events, key=lambda e: e[0]):
    print(when.isoformat(), source, key, detail)
    if source == 'app' and detail == 'submit':
        start[key] = when
    if source == 'app' and detail == 'visible':
        elapsed[key] = round((when-start[key]).total_seconds()*1000)
    if source == 'fix' and detail.startswith('IN '):
        fields = dict(x.split('=', 1) for x in detail.split()[1:])
        seen[(key, fields['17'], fields['150'])] += 1
print('submit to visible (ms)', elapsed)
print('repeated observations', [k for k, n in seen.items() if n > 1])
print('no visible event', sorted(set(start)-set(elapsed)))
assert elapsed == {'K16': 23, 'K17': 1120}
assert seen[('K17', 'A2', '0')] == 2
~~~

K16 becomes visible in 23 ms. K17 times out at 250 ms and becomes visible at 1,120 ms. Two replay-marked observations carry the same acceptance ID. One committed NEW transition is shown. The worker stall and TCP reset are investigation leads. Establish cause with thread evidence, peer logs and clock quality.

**Interview follow-up**  Why is the repeated report not evidence of two trades?

ExecType 0 conveys a new-order acknowledgement in this example. Neither row represents a trade. Check fill records separately.

### Quick revision

Automate normalization and candidate detection while preserving uncertainty and source records.

### Solved practice

**Remove K17’s visible event in a working copy. Predict the diagnostic and test outcome.**

Hint — Compare the set of submits with visible IDs.

**Solution**  K17 is listed as missing visibility and the expected-duration assertion fails. The broker acknowledgement and database commit remain. Investigate downstream delivery before considering a resend.

### Further reading

- [OWASP — Logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [OpenTelemetry — Logs data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

# Subject 26  /  Application Architecture and System Design

---

<a id="ch-26-01"></a>

## 26.01–06  Choosing service boundaries

A desk needs an order ticket, risk validation and an audit trail. Design around ownership and failure boundaries before deciding how many processes to deploy.

### How do client-server and three-tier designs relate?

**Syllabus**  26.01  Client-server architecture · 26.02  Three-tier architecture

A client requests work and a server exposes a contract. In a three-tier application the presentation layer collects intent, the application layer enforces entitlement, validation and workflow, and the data layer preserves state. Logical layers need not occupy separate machines. Keep authoritative checks server-side because clients can be stale or disconnected.

**Order submission**  Desktop or web client → Authenticated API → Risk and order workflow → Durable ledger → Acknowledgement

**Interview follow-up**  Why avoid desktop clients writing directly to the database?

It spreads credentials, duplicates business rules and couples releases to schema changes. A service can enforce invariants and consistent evidence.

### When would you keep a monolith or split services?

**Syllabus**  26.03  Monolithic applications · 26.04  Service-oriented architecture · 26.05  Microservices

A modular monolith deploys together and can enforce a transaction across internal modules cheaply. Its costs include shared fault scope and coordinated scaling. Service-oriented architecture exposes reusable business capabilities through contracts, sometimes with centralized integration and governance. Microservices emphasize independently deployable, narrowly owned capabilities with explicit data ownership.

Extract a separately scaling reporting workload before splitting an atomic risk reservation across unreliable network calls. Separate deployments add identity, schema compatibility, monitoring and partial failure costs. Shared database writes across nominal services can preserve most of the coupling.

**Monolithic applications**  An in-process order and risk module can share a transaction and one deployment. Separating them permits independent scaling but introduces timeout, retry and version-compatibility concerns. First make the boundary explicit in code. Split deployment only where measured load, ownership or isolation benefits justify remote failure handling.

**Interview follow-up**  What evidence supports extraction?

Independent scaling pressure, clear data ownership, separate release cadence and a failure boundary whose isolation justifies operational cost.

### When should a change become an event?

**Syllabus**  26.06  Event-driven architecture

Publish a durable fact such as OrderAccepted when several independent consumers need it. Carry event identity, entity version and schema version. Consumers can update positions, notifications and audit projections independently. Delayed delivery, replay and ordering become explicit obligations. Keep mandatory pre-trade checks on the decision path.

**Interview follow-up**  What is the difference between a command and an event?

A command asks an owner to perform an action that can be rejected. An event records a fact that has already occurred.

### Quick revision

Choose boundaries by invariants, ownership, change rate and failure cost.

### Solved practice

**The reporting service is slow and order admission must stay available. What can move off the path?**

Hint — Identify the minimum atomic decision.

**Solution**  Keep authorization, risk reservation and durable acceptance together. Feed a reporting projection asynchronously with replay and freshness checks. Expose report lag to users.

### Further reading

- [Microsoft — Architecture styles](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

---

<a id="ch-26-07"></a>

## 26.07–11  Request paths, queues and subscriptions

Decide what the caller is entitled to know when it receives a response. Acceptance, completion and delivery are different states.

### When should a caller wait?

**Syllabus**  26.07  Synchronous communication · 26.08  Asynchronous communication · 26.09  Request-response models

Synchronous calls keep the caller waiting for an outcome. They simplify immediate decisions but connect latency and availability across dependencies. Request-response describes the interaction and can also be asynchronous when a later reply carries a correlation ID.

For long work, persist the intent, return a tracking ID and expose a query or callback. Define deadlines, status transitions and retry identity. A transport timeout leaves the result unknown. Query status before resubmitting a command with side effects.

**A queue changes the meaning of success**  An HTTP request can return after its command is durable while execution remains pending. Give the caller a status reference and expose queued, rejected and completed states. Bound queue length and oldest age. At 200 additional messages per second a spare capacity of 12,000 items lasts just one minute.

**Interview follow-up**  Why might asynchronous processing increase end-to-end latency?

Serialization, queue delay, polling and batch boundaries add time even while the immediate request returns faster.

### Which consumers should share a queue?

**Syllabus**  26.10  Publish-subscribe models · 26.11  Message queues

Competing workers consume tasks from a queue so one worker handles each delivery attempt. Publish-subscribe distributes events to independent subscriptions. A durable subscription may itself feed competing workers. Use separate subscriptions when both positions and reconciliation must see every execution.

| Need | Model | Failure control |
|---|---|---|
| Generate one statement per account | Work queue | Lease, idempotent output and retry limit |
| Deliver fills to multiple functions | Publish-subscribe | Independent offsets or queues and replay |
| Authorize immediate exposure | Bounded request-response | Deadline and defined failure policy |

**Interview follow-up**  Does a queue solve overload?

It can absorb a burst. Sustained excess arrivals increase age and disk use. Bound admission and measure drain time.

### Quick revision

Specify reply semantics, delivery ownership and what should happen when a consumer is slow.

### Solved practice

**Two downstream services share one competing queue and each sees half the fills. Repair the topology.**

Hint — Each needs a complete stream.

**Solution**  Give each service its own durable subscription and scale workers within it. Reconstruct the historical gap from the authoritative journal with deduplication.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [RabbitMQ — Publisher confirms and consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

---

<a id="ch-26-12"></a>

## 26.12–16  Kafka partitions, consumer groups and recovery

Kafka stores events in partitioned logs. Reading a record does not immediately remove it, so several applications can replay the same stream independently.

### How does a producer choose an ordering boundary?

**Syllabus**  26.12  Kafka fundamentals · 26.13  Topics and partitions · 26.14  Producers and consumers

A topic contains partitions, each an ordered append log with offsets. Producers can use a key such as order ID so related events normally land together under a stable partitioner and partition count. Brokers replicate partitions. Producer acknowledgements, in-sync replica policy and error handling determine durability.

Within a partition, append order may differ from business causality when multiple writers race. Include entity versions and detect gaps. Changing partition count can move a key. Plan a migration barrier if per-key order matters.

**Interview follow-up**  Why avoid keying all events by market?

A dominant market can overload one partition. Choose the narrowest key that preserves the required invariant and measure skew.

### What happens when a consumer dies?

**Syllabus**  26.15  Consumer groups · 26.16  Offsets

In a conventional consumer group each assigned partition is handled by one member at a time. A membership change can cause reassignment. The current read position can be ahead of the committed recovery position. If offsets 40–42 are durably processed, commit 43 as the next record to read.

A crash after a database commit and before committing the offset replays work. Committing first can lose effects. Deduplicate durable writes and commit only through the highest contiguous completed offset. Monitor lag, oldest unprocessed age and rebalance time.

**Interview follow-up**  With six partitions and eight group members, what is the useful parallelism?

At most six active partition assignments in that group under ordinary exclusive assignment. More members cannot split a single hot partition.

### Quick revision

Scope ordering and recovery to partitions and commit the next safe offset.

### Solved practice

**Offsets 50 and 52 finished but 51 is pending. What may be committed?**

Hint — Advance only through a complete prefix.

**Solution**  Commit 51 if all prior offsets are finished. A restart may replay 52, so make its effect idempotent. Committing 53 risks skipping 51.

**Partition offsets 9 and 11 completed. Offset 10 failed. Which next offset can safely be committed if all earlier work is done?**

Hint — Only commit a contiguous prefix.

**Solution**  Commit 10 as the next record to consume. Recovery can replay 11, so its destination must tolerate duplicate delivery. Committing 12 would skip the failed 10.

### Five-stage interview · A consumer rebalance after a database write

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. A consumer commits a fill to SQL and exits before saving its Kafka offset. What is replayed?

The next owner resumes from the committed group position and may receive that record again. A Kafka offset identifies a partition position. It does not by itself establish whether the database side effect committed.

#### 2. The group commits offset 42 after processing offset 41. What happens to a failed 40?

A commit of 42 declares prior work complete for that partition. If 40 is still unresolved, ordinary restart skips it. Track a contiguous completion watermark when work runs concurrently and commit only through the last fully handled prefix.

#### 3. How do you design the database write?

In one transaction insert a uniquely scoped receipt, post the ledger movement and advance the projection version. An exact repeat becomes a no-op. A different payload for the same key is quarantined. Commit the next offset only after durable success.

#### 4. A revoked worker completes late. Can it still write?

Losing partition ownership does not automatically revoke an open database connection. Drain or cancel in-flight work on revocation and enforce a current ownership epoch at the sink where ordering matters. Reconcile stale attempts and replay from the stable prefix.

#### 5. Which partition key fits the application?

An order-chain key preserves per-order ordering but spreads one account across partitions. Account keys simplify account-state sequencing but can create hot partitions. Choose the invariant that needs serialization, then explicitly coordinate cross-key risk and rebalancing.

### Further reading

- [Apache Kafka — Introduction](https://kafka.apache.org/intro)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)

---

<a id="ch-26-17"></a>

## 26.17–22  RabbitMQ and the limits of delivery guarantees

Every guarantee needs an endpoint. Broker acceptance, consumer receipt, durable processing and an external trade are distinct effects.

### How do confirmations differ from acknowledgements?

**Syllabus**  26.17  RabbitMQ fundamentals · 26.18  Message acknowledgements

In RabbitMQ a producer publishes to an exchange. Bindings and routing keys direct messages to queues. A publisher confirm tracks broker handling under the configured queue and durability policy. Check unroutable messages separately, for example through mandatory publishing and returned-message handling.

A consumer acknowledgement tells the broker a delivery can be removed. With manual acknowledgements, commit the durable result first. Limit unacknowledged work through prefetch. A channel loss can cause unacknowledged deliveries to be redelivered. Rejecting repeatedly with requeue can create a hot loop.

**Interview follow-up**  Can the producer infer a completed trade from a confirm?

No. A confirm does not report the consumer’s business decision. Require a correlated result from the business owner.

### Which delivery guarantee fits an execution ledger?

**Syllabus**  26.19  Delivery guarantees · 26.20  At-most-once processing · 26.21  At-least-once processing · 26.22  Exactly-once processing limitations

| Contract | Failure window | Typical application |
|---|---|---|
| At most once | Remove or acknowledge before work, so a crash can lose it | Replaceable snapshots with a fresh full update |
| At least once | Complete then acknowledge, so a crash can repeat it | Durable fills with deduplicated posting |
| Exactly once within a defined transaction | Input progress and output commit together within supported scope | Transactional Kafka read-process-write with suitable isolation |

An external database or broker action outside the transaction does not inherit exactly-once semantics. Require a stable key, durable uniqueness, result lookup and reconciliation. Preserving every change generally matters more than avoiding duplicate delivery at transport level.

**Interview follow-up**  Why can a retry deliver twice even with publisher confirms?

The broker may have accepted the first publication while its confirm was lost. A retry creates another delivery unless the relevant scope deduplicates it.

### Quick revision

Identify which component acknowledges which effect and test failures on both sides of that boundary.

### Solved practice

**The ledger commits, then the worker dies before ack. Walk through recovery.**

Hint — Assume manual consumer acknowledgements.

**Solution**  The broker may redeliver. The new worker recognizes the committed event ID and matching payload, skips a second posting, returns the existing outcome and acknowledges.

### Further reading

- [RabbitMQ — Publisher confirms and consumer acknowledgements](https://www.rabbitmq.com/docs/confirms)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)

---

<a id="ch-26-23"></a>

## 26.23–28  Idempotency, ordering and controlled retries

An event handler must tolerate duplicates, missing predecessors, slow consumers and messages that cannot be processed by any retry.

### How do you prevent a second economic effect?

**Syllabus**  26.23  Idempotency · 26.24  Duplicate detection · 26.25  Message ordering

Define a stable scoped identity and a deterministic representation of business fields. In one transaction record the identity, result and ledger update under a uniqueness constraint. A repeated identical request returns the recorded result. A different payload with the same key requires conflict handling. A preliminary lookup alone races under concurrency.

Partition by business key, record the last applied version and hold gaps for recovery. A late correction is a new event referencing a previous effect. Never deduplicate simply because price and quantity match. Size the retention horizon for the longest possible replay.

**Interview follow-up**  How do you handle version 9 arriving before version 8?

Buffer or park version 9 within a bound, request missing history and resume after verifying the sequence. Snapshot replacement is safe only under an explicit contract.

### How do you stop a slow dependency from growing an unbounded queue?

**Syllabus**  26.26  Backpressure · 26.27  Dead-letter queues · 26.28  Retry policies

Use bounded queues, admission limits, producer flow control and separate capacity for urgent cancels. Retry transient failures only when the operation is safe, with an overall deadline, capped exponential backoff and jitter. Assign a single layer the retry budget. Permanent schema failures need diagnosis.

After bounded attempts isolate a poison event in a dead-letter queue with reason, schema version and original identity. Alert an owner, assess blocked successors and replay after correction through the same idempotency path. Skipping an ordered event can corrupt later state.

**Interview follow-up**  Why add jitter?

Synchronized clients otherwise wake together and recreate overload. Randomized delays spread retries across the recovery interval.

### Quick revision

Deduplicate effects atomically, preserve causality and budget retries against useful time.

### Solved practice

**Three layers make up to three attempts each. What is the worst downstream amplification?**

Hint — Attempts include the initial request.

**Solution**  Up to 3 × 3 × 3 = 27 calls for one logical operation. Give one layer authority to retry and propagate a deadline.

### Further reading

- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)

---

<a id="ch-26-29"></a>

## 26.29–33  Isolating dependency failure and caching safely

Protect the trading path from a slow optional dependency while preserving authoritative controls.

### How do circuit breakers and bulkheads work together?

**Syllabus**  26.29  Circuit breakers · 26.30  Bulkheads

A circuit breaker tracks eligible failures in a window. Closed permits calls. Open fails fast during a cooldown. Half-open admits bounded probes and closes after demonstrated recovery. Exclude valid business rejects from dependency fault counts and limit concurrent recovery probes.

A bulkhead isolates resources, for example a separate executor and connection pool for noncritical reports. A failing report service then cannot consume all cancel workers. Separate pools can waste idle capacity and still share a vulnerable database. Measure both isolation and end-to-end load.

**Interview follow-up**  What should happen when the risk breaker opens?

Follow the approved safe-failure policy. Hold new risk if current authorization cannot be established. Keep permitted risk-reducing operations separately available.

### When is Redis an appropriate cache?

**Syllabus**  26.31  Caching · 26.32  Redis fundamentals · 26.33  Cache invalidation

For cache-aside reads, look up a tenant- and version-scoped key, fetch authority on miss and populate with an expiry. Redis can store strings, hashes and other structures in memory. Set a memory policy, measure evictions and hit rate and plan for cache loss. Use request coalescing and varied expiries to prevent a stampede.

A write can commit while an earlier reader repopulates stale data after invalidation. Use versioned keys or compare-and-set rules and a bounded staleness contract. Expiry limits residence time but cannot establish current truth. Do not use an evictable cache as the only deduplication ledger.

**Caching**  A hundred simultaneous misses on one expensive key can overload a recovering database. Coalesce concurrent refreshes, bound refresh time and stagger expiry. Serve older content only under an explicit staleness budget. A cached product description and an authorization decision should have different fallback policies.

**Interview follow-up**  Why can a high hit rate be dangerous?

It can describe repeated reads of stale entitlements or prices. Monitor age and compare sampled values to authority.

### Quick revision

Bound dependency time, isolate resource use and make cache freshness an explicit business decision.

### Solved practice

**The entitlement store fails and a cached grant is two hours old. Would you route?**

Hint — Check freshness and failure policy.

**Solution**  Do not assume a stale grant is valid. Apply the approved authorization policy, hold affected new activity and use the separately authorized recovery path.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Redis — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Amazon Builders’ Library — Timeouts, retries and backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

---

<a id="ch-26-34"></a>

## 26.34–41  Scaling state, consistency and exclusive ownership

Adding instances helps only if work can be distributed without violating the state each request depends on.

### What belongs behind a load balancer?

**Syllabus**  26.34  Load balancing · 26.35  Horizontal scaling · 26.36  Vertical scaling · 26.37  Stateless and stateful services

A load balancer chooses healthy targets using a policy such as round robin, least outstanding work or key-based routing. Readiness gates new work. Draining preserves existing connections during replacement. Long-lived FIX sessions can stay concentrated on old instances.

Vertical scaling increases resources of one host, preserving local state but facing hardware ceilings. Horizontal scaling distributes requests across replicas, adding coordination cost. Stateless services externalize durable state. Stateful session owners require stable identity and recovery. Sticky routing alone does not protect state when a node dies.

**Interview follow-up**  Why might doubling API replicas reduce throughput?

All replicas may compete for one database, multiply connection pools or overwhelm a partner quota.

### How do partitioning and replication solve different problems?

**Syllabus**  26.38  Data partitioning · 26.39  Replication · 26.40  Consistency

Partitioning divides a dataset, often by account or instrument. It spreads storage and computation but creates hot keys and cross-partition transactions. Replication holds multiple copies for availability and read scale. Synchronous coordination increases write latency. Asynchronous replicas can lag and may lose recent acknowledged data on failover depending on policy.

Choose consistency per invariant. A delayed reporting projection may be acceptable with an as-of marker. A credit reservation may need an atomic conditional update at the owner. Reading an old replica and then writing a new order is unsafe under concurrent admission.

**Interview follow-up**  When is read-your-writes important?

Immediately after submission a user should see the accepted version. Route to authority or wait for the projection to reach that version within a bound.

### Why does a distributed lease need fencing?

**Syllabus**  26.41  Distributed locking

A paused owner can resume after expiry when a new owner has already acquired the lease. Issue monotonically increasing fencing tokens and make the protected resource reject earlier tokens. If the external broker cannot enforce tokens, establish exclusivity at an enforcing gateway or session boundary and verify handover.

**Interview follow-up**  Why is a longer expiry insufficient?

It increases takeover time and still cannot rule out a longer pause or a partition.

### Quick revision

Scale independent work, define the authority for each invariant and prevent stale writers at the point of effect.

### Solved practice

**Owner A has token 41 and owner B acquires 42. A resumes and submits a delayed write. What happens?**

Hint — Enforcement must occur at the protected resource.

**Solution**  Once the resource has advanced to 42, it rejects 41. Ensure activation registers the new token before B accepts work. A client-side ownership check alone can race.

### Further reading

- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

---

<a id="ch-26-42"></a>

## 26.42–47  Event history, projections and the transactional outbox

A database commit followed by a broker publish has a failure window. First decide what constitutes the durable record, then design the handoff.

### How do event sourcing and CQRS differ?

**Syllabus**  26.42  Event sourcing · 26.43  CQRS

Event sourcing stores immutable domain events as the source of truth. Rebuild state by applying them in version order, optionally starting from a verified snapshot. Reject conflicting expected versions. Record a correction as a compensating event to preserve history. Replays must not send real orders or notifications.

Command Query Responsibility Segregation separates write decisions from read models. It can use an ordinary current-state database. Event sourcing can also exist without separate query infrastructure. Projections improve read scalability at the cost of eventual consistency, checkpointing and rebuild procedures.

**Interview follow-up**  How can a client avoid seeing stale state after an accepted command?

Return the committed entity version. Let reads expose projection version and use bounded waiting or authoritative fallback.

### How do you close the database-to-message gap?

**Syllabus**  26.44  Database transactions · 26.45  Transactional outbox

Commit a state change and an outbox row in the same local transaction. A relay publishes pending rows, waits for confirmation and records progress. A crash after publication but before marking sent produces a duplicate. The consumer must atomically record receipt with its own effect.

**Practice file**  outbox.py

~~~python
"""SQLite transaction and replay exercise. In-memory only."""
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders(id TEXT PRIMARY KEY, qty INTEGER NOT NULL);
CREATE TABLE outbox(id TEXT PRIMARY KEY, qty INTEGER, sent INTEGER DEFAULT 0);
CREATE TABLE inbox(id TEXT PRIMARY KEY, qty INTEGER);
CREATE TABLE position(qty INTEGER);
INSERT INTO position VALUES (0);
""")

def accept(key, qty, fail=False):
    with db:
        db.execute("INSERT INTO orders VALUES (?,?)", (key, qty))
        if fail:
            raise RuntimeError("simulated failure before outbox insert")
        db.execute("INSERT INTO outbox(id,qty) VALUES (?,?)", (key, qty))

def consume(key, qty):
    with db:
        prior = db.execute("SELECT qty FROM inbox WHERE id=?", (key,)).fetchone()
        if prior is not None:
            if prior[0] != qty:
                raise ValueError("conflicting event")
            return "replay"
        db.execute("INSERT INTO inbox VALUES (?,?)", (key, qty))
        db.execute("UPDATE position SET qty=qty+?", (qty,))
        return "applied"

try:
    accept("X", 10, fail=True)
except RuntimeError:
    assert db.execute("SELECT COUNT(*) FROM orders").fetchone()[0] == 0
accept("Y", 40)
event = db.execute("SELECT id,qty FROM outbox WHERE sent=0").fetchone()
# In this toy model the single order is immediately filled in full.
print(consume(*event))  # Relay stops before marking the source row sent.
print(consume(*event))  # Relay reads the same row after recovery.
with db:
    db.execute("UPDATE outbox SET sent=1 WHERE id=?", (event[0],))
try:
    consume("Y", 80)
except ValueError:
    print("conflict quarantined")
else:
    raise AssertionError("conflict was accepted")
balance = db.execute("SELECT qty FROM position").fetchone()[0]
assert balance == 40
print("position", balance)
~~~

The exercise rolls back an interrupted write, processes one synthetic full fill twice and rejects changed content. One connection models serialized handlers. Production workers need safe claiming, transactional uniqueness under concurrency, ordered retries, monitoring and cleanup. A genuine order is not a fill until execution is confirmed.

**Interview follow-up**  Why not mark sent before publishing?

A crash between those operations hides an unpublished event permanently unless an independent reconciliation detects it.

### What if the remote outcome or schema is unknown?

**Syllabus**  26.46  Distributed failure handling · 26.47  Schema evolution

Use bounded status lookup and reconciliation for uncertain outcomes. A saga coordinates local steps and explicit compensations, such as releasing a reservation after confirmed rejection. Some effects, including executed trades, require a separate authorized business process instead of technical reversal.

Evolve schemas by adding optional fields with clear defaults, testing old and new readers and retaining versioned transformations for history. Changes of unit or meaning need explicit versioning. Preserve unsupported events for repair and controlled replay.

**Interview follow-up**  Can an additive field break consumers?

Yes. Strict decoders, size limits and changed business assumptions can still fail. Test actual deployed reader versions.

### Quick revision

Make state and publication intent atomic, keep consumers replay-safe and rehearse schema transitions.

### Solved practice

**The relay publishes Y, crashes and retries. What output proves the intended effect?**

Hint — Run the fixture and inspect the final position.

**Solution**  The first event is applied, the second is a replay and different content is quarantined. Position stays at 40. The initial failed transaction created no durable order.

### Further reading

- [Microsoft — Event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
- [Microsoft — Command and query responsibility segregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-26-48"></a>

## 26.48–55  Latency, capacity and disaster recovery

Design from the target workload and failure conditions. State assumptions so an interviewer can change one and test your reasoning.

### How would you size the hot path?

**Syllabus**  26.48  Latency budgets · 26.49  Throughput estimation · 26.50  Capacity planning

For a 100 ms deadline, allocate 10 ms to ingress, 20 to risk, 15 to commit, 35 to partner communication and 20 to queueing and contingency. Time parallel dependencies by the critical path. Adding component p99 values does not establish the end-to-end p99. Validate with complete traces under representative bursts.

At a stable 4,000 requests/s and mean residence of 50 ms, Little’s law gives 200 requests in flight on average. If a worker sustains 750/s at the latency objective, six are needed at peak plus a seventh to tolerate one loss under ideal distribution. Test skew, retries, reconnects, storage and quotas.

**Interview follow-up**  Why can sizing from daily totals fail?

A concentrated opening minute can exceed the average by orders of magnitude. Measure burst duration, drain time and the actual bottleneck.

### How do you design for partial failure?

**Syllabus**  26.51  Observability · 26.52  Fault tolerance · 26.53  Graceful degradation

Instrument outcomes and lag by dependency, bounded cohort and version. Track saturation and remaining redundancy. Use isolated pools, deadlines, idempotent retries and redundant fault domains. Drop optional enrichment first, show stale analytics with an explicit timestamp when permitted and stop unsafe admission if mandatory controls fail.

**Observability and graceful degradation**  Under overload preserve risk checks, order state and cancellations. Defer a historical chart or lower a noncritical refresh rate. Measure rejected intake, delayed reports, oldest outstanding command and time to recover after load falls. Display the degradation so users know which views may be stale.

**Interview follow-up**  How do you test graceful degradation?

Remove the optional service under load. Verify bounded latency, correct mandatory checks, clear user messaging and recovery without a retry storm.

### What changes when the whole region is lost?

**Syllabus**  26.54  Disaster recovery · 26.55  Performance trade-offs

Set RTO and RPO by workflow. Maintain recovery infrastructure, keys, data and dependency access. Fence the original site, verify replication position, recover and reconcile missing orders, establish a single session owner and validate business flow before cutover. Test failback against writes created during recovery.

Synchronous cross-region durability can narrow data loss at a latency cost. Active-active designs require explicit conflict ownership. A warm standby may be simpler when a venue permits only one session owner.

**Interview follow-up**  Why can a replicated database still require backups?

Replication can copy a bad update or deletion. Restore a known-good point and replay verified events in isolation.

### Quick revision

Budget the critical path, size for a failure and measure recovery through reconciled business service.

### Solved practice

**An outage creates 120,000 queued events. Restored throughput is 7,000/s and new demand 5,000/s. Does a 45-second recovery target hold?**

Hint — Use surplus processing capacity.

**Solution**  Only 2,000/s are available to drain. Catch-up needs 60 seconds before validation, so the target is missed. Test greater capacity or an approved admission plan.

### Further reading

- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)
- [Google SRE — Monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)

---

<a id="ch-26-lab"></a>

## 26.lab  Ten trading system design interviews

For each design, sketch the write path, identify the source of truth, choose the unit of ordering, then inject one failure. The examples assume institutional trading and fictional service targets.

### How would you design an OMS?

**Syllabus**  Design an OMS.

Authenticate the desk and reserve risk against an account limit. Persist a versioned parent order and routing intent atomically. Give each authorized child a stable ID. Aggregate executions, replacements and cancellations under explicit state transitions. Expose a read projection with an as-of version. Separate client acceptance from venue acceptance.

**OMS**  Client intent → Entitlement and risk → Order journal and outbox → Execution service → State projection

The parent record can use a key such as (institution, account, client request ID). Accept only if its expected version matches. Keep a risk reservation ID on the order. If the process dies after reservation but before acceptance, a recovery worker resolves the incomplete intent against both stores. Expiring the reservation while a child might still be live would free credit incorrectly.

**Interview follow-up**  What happens when two desks consume the last credit simultaneously?

Serialize or conditionally reserve at the shared limit owner. Do not use two independent stale balance reads. Release only on a confirmed lifecycle transition.

### How would you design an EMS?

**Syllabus**  Design an EMS.

Accept the parent mandate, permitted venues, limits and participation constraints. Maintain child schedules against market data and actual fills. Bound aggregate working plus executed quantity across all routes. Persist schedule decisions and child IDs before external submission. Measure slippage against the selected benchmark and monitor stale data.

**Child lifecycle**  Parent mandate → Schedule a slice → Reserve child quantity → Route and monitor → Apply fill or terminal cancel → Recompute balance

For a volume participation limit, compute permitted cumulative quantity using the agreed market volume definition. At 10% of 50,000 eligible market shares, the target is 5,000. With 4,200 filled and 600 working, additional headroom is 200 shares before lot rounding and other controls. Pause if volume timestamps become unreliable. Track schedule drift separately from price slippage.

**Interview follow-up**  A child cancel is pending. May you reallocate its full size?

It may still fill. Reserve outstanding capacity until cancellation or another confirmed state removes the exposure. Handle late executions.

### How would you design a FIX gateway?

**Syllabus**  Design a FIX gateway.

Separate transport and session handling from order translation. Validate identity, dictionary and agreed business fields. Persist per-direction sequence state and recoverable outbound messages. Use bounded queues, one fenced session owner, controlled resend handling and a durable delivery boundary into the OMS.

If sequence 121 arrives while 118 is expected, retain enough context to recover 118–120. Follow the session agreement for requesting and processing missing records, including gap fills for eligible administrative traffic. Keep higher messages from producing premature business effects. Track last persisted inbound state separately from last delivered business event. Verify both checkpoints after recovery.

**Interview follow-up**  What if the gateway crashes after a socket write?

Recover the journal, validate session state and obtain business status. Reconcile replays with stable IDs. A socket write alone leaves the business result unknown.

### How would you design an order matching engine?

**Syllabus**  Design an order matching engine.

For a price-time venue, partition by instrument and sequence commands through one deterministic owner per book. Keep ordered price levels with FIFO queues and an ID index for cancels. Match against the best eligible resting price, record partial fills and publish ordered executions and book changes. Persist enough sequenced input and decisions for deterministic recovery.

For a book with offers of 100 at 20.00, 80 at 20.00 and 90 at 20.01 in that arrival order, a marketable buy limit of 150 at 20.00 consumes the first 100 and 50 of the second. The remaining 30 retain priority at 20.00. A replay must produce the same two execution identities and quantities. Benchmark peak commands per instrument, since one hot book can limit a whole partition.

**Interview follow-up**  A cancel and a crossing order arrive together. Who wins?

The venue’s authoritative sequencing rule orders them. Replay that order and verify identical fills and remaining queue priority. Wall-clock ties cannot replace the rule.

### How would you design market data distribution?

**Syllabus**  Design a market data distribution system.

Normalize feeds while preserving source sequence, timestamps and venue semantics. Build snapshots plus incremental streams per channel. Detect gaps, buffer bounded later updates, obtain missing data or a consistent snapshot and resume after its sequence. Scale delivery with fan-out and per-client backpressure.

At 200,000 updates/s and 100 bytes per payload, raw ingress is 20 MB/s before headers. Direct unicast to 50 full-feed consumers is about 1 GB/s before overhead. Compare filtered fan-out, multicast where available and independent recovery channels. Cap client-specific buffers so one slow subscriber cannot force publisher-wide queueing.

**Interview follow-up**  May a slow consumer skip updates?

A latest-value display may coalesce complete quotes. A depth book built from deltas needs all required updates or a fresh snapshot. Advertise stale status while recovering.

### How would you design trade reconciliation?

**Syllabus**  Design a trade reconciliation platform.

Ingest immutable internal and external files with manifests and business dates. Normalize identifiers, units, currency and corrections. Match exact scoped IDs first, then explicitly approved composite keys. Separate missing, duplicate and economic mismatches. Route ambiguous candidates to a human queue with evidence and versioned decisions.

| Internal event | External event | Classification and owner |
|---|---|---|
| E1 buy 100 at 25.00 | E1 buy 100 at 25.00 | Exact economic match after unit checks |
| E2 sell 80 at 25.10 | E2 sell 60 at 25.10 | Quantity break of 20, investigate correction history |
| E3 buy 50 | No row at cutoff | Internal only, check file completeness and late arrival |
| No matching event | E4 buy 50 | External only, verify identity before linking to E3 |

**Interview follow-up**  Why avoid matching solely on amount and time?

Different legitimate fills can share both. Require unique evidence and compare quantities, side, price and fees. Reconcile signed and gross controls after matching.

### How would you design a notification service?

**Syllabus**  Design a notification system.

Consume durable events, apply authorized recipient preferences and create one delivery record per event, destination and channel. Separate time-critical operational alerts from bulk reports. Use bounded retries, provider idempotency where available and a dead-letter queue. Track provider acceptance separately from recipient acknowledgement.

At 1,200 urgent messages per minute and provider capacity of 15/s, demand exceeds capacity by 5/s. A ten-minute burst leaves 3,000 undelivered even without retries. Use a second approved provider or reduce nonessential demand. Track oldest age by urgency and escalate critical nonreceipt through another authorized channel.

**Interview follow-up**  What if the provider times out?

Look up the delivery key and provider status before retrying. When outcome cannot be resolved, record uncertainty and apply the defined duplicate-versus-loss policy.

### How would you design real-time positions?

**Syllabus**  Design a real-time position service.

Seed a verified opening position and apply signed, normalized execution deltas in a durable ledger. Key by account, instrument and relevant book. Deduplicate fills, reverse referenced effects for busts and apply corrected versions. Materialize snapshots with source watermarks and compare them periodically against an independent rebuild.

**Position rebuild**  Verified opening snapshot → Contiguous ledger events → Apply signed deltas → Publish version and watermark → Compare independent control

For simultaneous readers, publish the balance with the last applied source version in one atomic write. On recovery, start after the checkpoint and validate gap-free history. If a corrected execution changes instrument or account, reverse the original key before posting the new key and make the transfer auditable.

**Interview follow-up**  A portfolio query spans partitions with different lag. What do you return?

Use a consistent cutoff or show the individual as-of points. Never silently represent mixed freshness as an atomic risk snapshot.

### How would you design incident monitoring?

**Syllabus**  Design an incident monitoring platform.

Collect client outcomes, queue age, member health and deployment events. Evaluate time-windowed objectives and invariant checks, route by ownership, group fingerprints and retain escalation state. Provide a separate heartbeat and external path that can alert even when the primary telemetry stack fails.

A route alert fingerprint might combine service, route, region and symptom. Keep order IDs in protected evidence so one burst creates one coordinated response. Persist acknowledgment and escalation deadlines independently of the user interface. On recovery after an outage, re-evaluate whether each symptom still exists before flooding responders with expired alerts.

**Interview follow-up**  How would you test the monitoring system itself?

Send a tagged synthetic fault through collection, rule evaluation, delivery and acknowledgement. Measure each delay and test expiry of suppressions.

### How would you design a multi-asset institutional platform?

**Syllabus**  Design a multi-asset institutional trading platform.

Keep identity, entitlement, audit, portfolio and order lineage common. Use typed product models for equity lots, option contracts and multipliers, fixed-income accrued interest and FX currency legs. Version calendars, currencies, valuation inputs and risk conversions. Route through asset-specific adapters and reconcile downstream cash, positions and settlement independently.

**Institutional workflow**  Portfolio intent → Typed product and risk checks → OMS and EMS → Venue adapters → Executions and allocations → Positions and reconciliation

| Native trade | Illustrative conversion | Risk of conflation |
|---|---|---|
| 10 equity shares at $50 | $500 gross before charges | Shares differ from a contract count |
| 10 options at $2 premium per underlying unit, multiplier 100 | $2,000 premium | Premium differs from exposure to the underlying |
| $10,000 face value at clean price 98 per 100 | $9,800 before accrued interest | Clean amount differs from settlement cash |
| Buy EUR 1,000 at USD 1.08 per EUR | Receive EUR 1,000 and pay USD 1,080 | A single net number loses currency and settlement obligations |

**Interview follow-up**  Why is one quantity and one price insufficient?

A contract count, face value and currency amount have different economic dimensions. Retain native units and explicit conversion rules alongside normalized risk.

### Quick revision

Each design needs a clear invariant, authoritative state, ordering rule, bounded failure behaviour and a recovery test.

### Solved practice

**An OMS parent is 1,000 shares. Filled quantity is 300, live children are 250 and 200, and a third child of 100 awaits cancellation. What may the EMS route?**

Hint — Assume the pending cancel can still fill.

**Solution**  Committed exposure is 300 + 250 + 200 + 100 = 850. At most 150 more can be sent under this quantity constraint, subject to all other risk and venue controls.

**The matching service restores a snapshot through sequence 800. Events 802–804 are available. What is the reopening condition?**

Hint — Find the missing causal predecessor.

**Solution**  Recover 801 or a newer authoritative snapshot covering it. Replay the contiguous suffix, compare book and execution totals and verify exclusive ownership before resuming.

**An opening position is 500. Buy E1 for 80 arrives twice, sell E2 for 20 arrives once, then E1 is corrected to 60. Compute the result.**

Hint — Reverse only the original recognized effect.

**Solution**  Apply E1 once, then subtract 20 for E2, reverse 80 and apply 60. The final position is 540. Retain original and correction IDs for audit.

### Further reading

- [Microsoft — Cloud design patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
- [Apache Kafka — Design and delivery semantics](https://kafka.apache.org/41/design/design/)
- [AWS — Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Microsoft — Command and query responsibility segregation](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)

# Subject 27  /  Git and GitHub

---

<a id="ch-27-01"></a>

## 27.01–09  Git’s three views and commit graph

Version control records how a service changed and provides a shared vocabulary for identifying releases. Begin by predicting what the next commit would contain.

### What is distributed version control?

**Syllabus**  27.01  Version control · 27.02  Distributed version control · 27.03  Repository

A Git repository stores objects and references. A normal full clone has local history and lets you commit, compare revisions and branch without contacting the hosting service. A remote is another repository reached through a configured name. Shallow or partial clones deliberately omit history or objects. GitHub adds hosting, access, reviews and automation.

A clone is not a complete backup of untracked files, issues, secrets or build artifacts. Keep release provenance and operational evidence in designated systems.

**Interview follow-up**  If GitHub is unavailable can you still review yesterday’s change?

Yes if the necessary commits are present locally. You cannot assume local remote-tracking references include the latest remote changes.

### What exactly gets committed?

**Syllabus**  27.04  Working directory · 27.05  Staging area · 27.06  Commits

The working directory contains checked-out files and local edits. The index or staging area holds the proposed snapshot. A commit records a snapshot reference, parent or parents, author and committer information and a message. Staging copies current content into the index. Later edits remain outside that proposed snapshot until staged.

| View | Content in the example | Comparison |
|---|---|---|
| HEAD | deadline 250 | Committed version |
| Index | deadline 25 | git diff --cached shows 250 to 25 |
| Working tree | deadline 2500 | git diff shows 25 to 2500 |

**Interview follow-up**  Which value does an ordinary git commit record?

25. The working directory still contains 2500 and appears modified afterward.

### What are HEAD, branches and objects?

**Syllabus**  27.07  Branches · 27.08  HEAD · 27.09  Git objects overview

A branch is a movable reference to a commit. HEAD normally names the checked-out branch and can instead point directly at a commit. A blob represents file content, a tree binds names and modes to objects, a commit references its tree and parents, and an annotated tag is an object carrying release metadata.

**Interview follow-up**  Why can two commits have the same file tree and different IDs?

Parents, message or metadata can differ even if the resulting snapshot is identical.

### Quick revision

Predict HEAD, index and working content separately before changing anything.

### Solved practice

**You commit from detached HEAD and want to keep the work. What next?**

Hint — Create a durable reference before switching away.

**Solution**  Use git switch -c review-fix at the current commit, verify git log and inspect status. If already away, identify the commit through the local reflog and create a branch there.

**A file is edited after git add but before a normal commit. Which two comparisons establish what went into the commit?**

Hint — Use the index and the new commit independently.

**Solution**  Before commit, git diff --cached shows staged content and git diff shows later edits. After commit inspect git show HEAD and compare the working tree. Preserve any remaining unstaged work.

### Five-stage interview · A release includes the wrong version of a file

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A file was staged, edited again and committed. Which version was captured?

A normal git commit uses the index. The later unstaged edit remains in the working tree. Compare git diff for working tree versus index and git diff --cached for index versus HEAD before committing. Record untracked files separately.

#### 2. How do the Git objects explain this?

A blob records file content. A tree associates names and modes with objects. A commit points to a root tree and parent history. A branch normally names a movable commit and HEAD identifies the current checkout. A path exists in the tree structure, outside the blob.

#### 3. How would you verify the shipped configuration without changing the checkout?

Use git show with the release commit and path to read the committed file. Compare that commit with the build manifest and the running configuration revision. A clean checkout today cannot prove which artifact or runtime overlay was deployed yesterday.

#### 4. A fix was committed on a detached HEAD. What do you preserve?

Record the commit ID and establish a named branch at that commit in the working repository before moving away. If already switched, inspect the local reflog within retention. Verify the diff, tests and base branch before integrating through review.

#### 5. Is reverting the commit enough to roll back a release?

A revert creates a compensating source change. It does not roll back a deployed artifact, restore a data migration or withdraw sent orders. Confirm compatible binaries, configuration and data separately and retain the incident-to-release evidence chain.

### Further reading

- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)
- [Git — Command reference](https://git-scm.com/docs)

---

<a id="ch-27-10"></a>

## 27.10–16  A local change from initialization to evidence

Run the example in an ordinary training directory. It creates an isolated repository and leaves it available for inspection.

### When do you use init versus clone?

**Syllabus**  27.10  git init · 27.11  git clone

Git init creates repository metadata around a new or existing directory. It does not automatically commit existing files. Git clone obtains a repository from a source, configures a remote and normally checks out its default branch. Verify the intended remote and repository root before preparing any change.

~~~bash
git init -b main demo
git clone ./demo demo-copy
~~~

Cloning an empty repository yields no history. For a useful comparison clone the completed practice repository after the exercise.

**Interview follow-up**  Why might CI lack yesterday’s release tag?

The checkout may be shallow or restricted to selected refs. Explicitly fetch the history and tags required for versioning.

### How do you stage a reviewable change?

**Syllabus**  27.12  git status · 27.13  git add · 27.14  git commit

Run git status --short. Its first column describes the index relative to HEAD and its second the working tree relative to the index. Inspect a path, stage it or selected hunks with git add -p, inspect the staged diff and commit one coherent change with its rationale. Never include real credentials or captured trading payloads.

**Practice file**  git-lab.sh

~~~bash
#!/bin/sh
# Local, disposable history. Never edits an existing repository or remote.
set -eu
for name in $(env | sed -n 's/^\(GIT_[A-Za-z0-9_]*\)=.*/\1/p'); do
  unset "$name"
done
lab=$(mktemp -d "$PWD/tradeprep-git.XXXXXXXX")
cd "$lab"
export GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null
git init -q -b main
git config user.name 'Training Desk'
git config user.email 'desk@example.invalid'
printf 'deadline_ms=250\n' > route.cfg
git add route.cfg
git commit -qm 'Record the approved deadline'
git switch -qc tune
printf 'deadline_ms=25\n' > route.cfg
git add route.cfg
printf 'deadline_ms=2500\n' > route.cfg
echo 'HEAD to index'
git diff --cached
echo 'Index to working tree'
git diff
git restore --worktree -- route.cfg
git commit -qm 'Shorten the deadline'
git switch -q main
git merge --ff-only tune
git revert --no-edit HEAD
git log --oneline -3
test "$(cat route.cfg)" = 'deadline_ms=250'
test -z "$(git status --porcelain)"
printf 'Restored by a new commit in %s\n' "$lab"
~~~

The lab intentionally stages 25, edits the file to 2500 and discards only that known disposable edit. It then merges and reverses the 25 ms change with a new commit. Read the two diffs before interpreting the log.

**Interview follow-up**  Why avoid indiscriminate staging?

Generated files, unrelated debugging and sensitive local settings can enter the review. Check the exact index and ignore appropriate local files.

### How do you compare production and the candidate?

**Syllabus**  27.15  git diff · 27.16  git log

Git diff compares snapshots or working states. Git log walks commit history. Compare the two release commits for net content and inspect commits reachable only from the candidate for intent. Confirm which commit actually built the deployed artifact.

~~~bash
git status --short
git diff --cached
git log --oneline --decorate --graph --all
git diff HEAD~2 HEAD -- route.cfg
~~~

**Interview follow-up**  Why is the last diff empty in this lab?

The change and its reversal cancel in the final file. The log still records both decisions.

### Quick revision

Review the staged snapshot before committing and compare deployed artifacts with explicit commit IDs.

### Solved practice

**The status code is MM for route.cfg. What does that mean?**

Hint — Read both columns independently.

**Solution**  The index differs from HEAD and the working file differs from the index. Inspect both diffs. Choose which hunks belong in the commit and verify again.

### Further reading

- [Git — Command reference](https://git-scm.com/docs)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)

---

<a id="ch-27-17"></a>

## 27.17–21  Branches, switching and integrating histories

An integration choice changes which ancestry a later investigator can see. State who else depends on the branch.

### How do branch, switch and checkout differ?

**Syllabus**  27.17  git branch · 27.18  git switch · 27.19  git checkout

Git branch lists or creates a reference without switching by default. Git switch changes the current branch and -c creates one. Git checkout is the older multipurpose operation that can switch commits or replace paths. Use explicit commands and inspect status to avoid overwriting work.

~~~bash
git branch -vv
git switch -c investigate-lag
git switch main
git checkout --detach HEAD~1
git switch main
~~~

An uncommitted edit may follow a switch when safe or cause Git to refuse a conflicting change. Save important work and confirm the checked-out branch before committing.

**Trace the graph**  Main advances from A to B while a feature advances from A to C. A merge can preserve B and C as parents of a new commit. Rebasing the private feature onto B creates a new C with a different identity. Previously recorded test evidence for C does not automatically establish the rebased result.

**Interview follow-up**  Why check out a release in detached mode?

It allows inspection of an exact historical snapshot. Create a branch before making changes you intend to keep.

### When do you merge or rebase?

**Syllabus**  27.20  git merge · 27.21  git rebase

A fast-forward advances a branch when its current tip is an ancestor of the target. Divergent histories can be combined using a merge commit with both parents. Rebase replays commits on a new base, normally producing new IDs. It can simplify a private topic history but disrupt others who based work on published commits.

~~~text
Before     A--B--C   main
               \--D   topic
Merge      A--B--C--M   M also has D as parent
Rebase     A--B--C--D'  topic now contains a replay of D
~~~

**Interview follow-up**  Why can a rebase produce multiple conflict stops?

It applies work commit by commit. The same area can conflict at several steps. Review each resolution and rerun tests.

### Quick revision

Use fast-forward for a direct descendant, merge to preserve branches and rebase only with clear ownership of rewritten history.

### Solved practice

**The integration branch is shared and two engineers built on its tip. Should you rebase it without coordination?**

Hint — Identify whose history changes.

**Solution**  No. Merge through the team’s approved process or agree an explicit coordinated migration. Protect published commit references used by builds and reviewers.

### Further reading

- [Git — Command reference](https://git-scm.com/docs)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)

---

<a id="ch-27-22"></a>

## 27.22–25  Remote synchronization and interrupted work

Treat the remote-tracking branch as your local record of a remote observation. It can be stale until the next fetch.

### What do fetch, pull and push change?

**Syllabus**  27.22  git fetch · 27.23  git pull · 27.24  git push

Fetch obtains selected objects and updates configured remote-tracking refs. It normally leaves local work alone. Pull fetches and then integrates using the selected merge, rebase or fast-forward policy. Push requests a remote ref update. Server permissions, protections and non-fast-forward checks can reject it.

~~~bash
git fetch origin
git log --left-right --oneline HEAD...origin/main
git diff HEAD origin/main
git pull --ff-only origin main
~~~

Run the final command only on the intended local branch. Fast-forward-only refuses divergent histories. Review the graph and integrate intentionally. A publication such as git push -u origin fix-deadline sets tracking on success. Use the correct authorized repository.

**A safe synchronization check**  Fetch updates to remote-tracking references, inspect local and upstream history, then choose the agreed integration path. Before switching tasks, identify staged, unstaged and untracked work separately. A stash may omit untracked files by default. Verify that any saved work is recoverable before leaving the branch.

**Interview follow-up**  Why might push fail after tests pass?

The remote advanced, the ref is protected, credentials lack rights or required reviews are missing. Check the exact rejection before changing history.

### How do you pause a local change for an incident?

**Syllabus**  27.25  git stash

A stash saves tracked work and normally restores a clean tracked tree. The -u option also includes untracked files. Ignored files are separate. Name the stash, inspect its contents and apply it on the intended base. Use apply first so the record remains while you verify conflicts and tests.

~~~bash
git stash push -u -m 'pause report formatting'
git stash list
git stash show -p 'stash@{0}'
git stash apply 'stash@{0}'
~~~

**Interview follow-up**  Why avoid using stash as a team handover?

Stashes are local and may contain sensitive unfinished files. Use a reviewed branch or documented patch through approved channels.

### Quick revision

Fetch to inspect, integrate deliberately and verify local work before resuming it.

### Solved practice

**Your branch and origin/main each have two unique commits. What will fast-forward-only do?**

Hint — Neither tip is an ancestor of the other.

**Solution**  It refuses integration. Inspect both sides and use the agreed merge or private rebase workflow. Retest against the resulting base.

### Further reading

- [Git — Command reference](https://git-scm.com/docs)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)

---

<a id="ch-27-26"></a>

## 27.26–30  Undoing the right thing

First inspect status, staged changes, untracked work and the commit graph. Preserve valued changes before any operation that may overwrite a path or move a reference.

### When do you choose restore, reset or revert?

**Syllabus**  27.26  git restore · 27.27  git reset · 27.28  git revert

| Intent | Operation | Effect |
|---|---|---|
| Unstage route.cfg | git restore --staged -- route.cfg | Restores the index from HEAD and keeps the working edit |
| Discard a verified disposable edit | git restore --worktree -- route.cfg | Copies the index into the working path |
| Move a private branch back one commit | git reset --soft HEAD~1 | Moves the tip and keeps index and working files |
| Undo a published commit | git revert COMMIT | Creates a new inverse commit after any conflicts are resolved |

Mixed reset normally updates the index as well as the branch, leaving working edits. A hard reset can discard tracked work and overwrite obstructing untracked paths. Reflog does not preserve every uncommitted edit. For a merge revert, understand which parent represents the mainline and how it affects later merges.

**Interview follow-up**  Why might revert itself conflict?

Later edits have changed the surrounding lines or semantics. Resolve against the current desired behaviour and test the result.

### How do cherry-pick and reflog help recovery?

**Syllabus**  27.29  git cherry-pick · 27.30  git reflog

Cherry-pick applies a selected commit’s change to another base, usually creating a new commit. Check dependent schema changes and configuration. Use a traceable backport through review. Reflog records local reference movements and can locate a reachable or recently abandoned commit while the record and object survive.

~~~bash
git reflog --date=iso
git show 'HEAD@{2}'
git branch rescue-reviewed 'HEAD@{2}'
~~~

Select the verified entry for your repository. The example assumes that entry exists. Create a rescue branch before editing history again. Reflogs expire and are not shared backups.

**Interview follow-up**  Why review the full change after a clean cherry-pick?

Textual success does not establish compatibility. A helper, migration or feature flag may exist only on the original branch.

### Quick revision

Choose the scope of recovery first. Protect shared history and preserve uncommitted work separately.

### Solved practice

**You staged the wrong file and pushed a bad change yesterday. Which actions are independent?**

Hint — One affects the index and one affects shared history.

**Solution**  Unstage the file while retaining edits. Prepare a separate reviewed revert of the published change on a clean branch. Verify the deployment process separately.

### Further reading

- [Git — Revert](https://git-scm.com/docs/git-revert.html)
- [Git — Reset and restore](https://git-scm.com/docs/git-reset)
- [Git — Reflog](https://git-scm.com/docs/git-reflog)

---

<a id="ch-27-31"></a>

## 27.31–34  Release tags, conflicts and pull-request review

A release must be traceable to a reviewed source snapshot, a tested artifact and the configuration that was deployed.

### How would you resolve a release conflict?

**Syllabus**  27.31  Tags · 27.32  Merge conflicts

A lightweight tag names an object. An annotated tag includes metadata and a message and can carry a signature. Protect published release tags from replacement and verify the artifact digest independently. A tag alone cannot identify runtime configuration.

During a conflict inspect git status and the base and both changes. Reconstruct the intended business behaviour. If one branch lowers a timeout and another adds retries, accepting both can exceed the total deadline. Resolve the logic, remove markers, stage paths and continue the relevant merge, rebase or cherry-pick. Abort the specific operation if the correct outcome is unknown.

**A semantic conflict**  Two branches modify different files. One changes the unit from cents to dollars while another adds a risk comparison assuming cents. Git can merge both cleanly. Review the combined diff and test an amount whose expected behavior differs by a factor of 100. Textual merge success is only the first check.

**Interview follow-up**  Why are “ours” and “theirs” risky shortcuts?

Their roles depend on the operation, particularly rebase. Compare actual versions and the shared base before selecting content.

### What does a useful pull request contain?

**Syllabus**  27.33  Pull requests · 27.34  Code reviews

State the defect, reproduction, proposed mechanism, affected versions, test evidence, rollback limits and monitoring plan. Link the change record. Review the diff for boundary cases, compatibility, sensitive logging, idempotency, migration safety and ownership. Require a second review after materially different commits.

**Interview follow-up**  How would you question a proposed retry fix?

Ask which key survives retries, what happens after an unknown outcome, how many attempts are possible and how monitoring distinguishes attempts from new orders.

### Quick revision

Tie a stable release reference to a reviewed change, passing checks and measurable operational behaviour.

### Solved practice

**A new 200 ms per-attempt timeout permits three attempts plus 50 and 100 ms waits. Can it meet a 500 ms deadline?**

Hint — Calculate the worst-case serial time.

**Solution**  Three attempts take 600 ms and waits add 150, for 750 ms before overhead. Propagate a total budget, reduce attempts or stop early.

### Further reading

- [GitHub — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [Git — Pro Git, second edition](https://git-scm.com/book/en/v2)
- [Git — Command reference](https://git-scm.com/docs)

---

<a id="ch-27-35"></a>

## 27.35–40  Branch strategy, hotfixes and protection

Choose a model based on supported versions and release cadence. The cost of a branch is the future effort to integrate and test it.

### How should a hotfix reach both production and main?

**Syllabus**  27.35  Branching strategies · 27.36  Feature branches · 27.37  Release branches · 27.38  Hotfixes

Short-lived feature branches isolate work for review and merge frequently. A trunk-oriented team integrates small changes behind tested flags. A release branch supports a stabilized version while main advances. Long-lived branches increase drift and repeated conflict resolution.

If production runs 2.4 and main contains a 3.0 migration, branch from the verified 2.4 source. Reproduce the defect, add a regression, review a minimal change and promote the resulting patch artifact. Merge or backport the equivalent fix into main and every supported affected version. Track each result.

**Branching strategies and hotfixes**  For a live release behind main, base the correction on the deployed version when the release policy requires that isolation. Reproduce the failure, review the smallest compatible change, build and test it, then integrate the fix into ongoing development. Track the release artifact and the forward integration separately.

**Interview follow-up**  When does a release branch add value?

When multiple supported versions need independent patching or certification. A single continuously delivered service may benefit from simpler short-lived branches.

### What should GitHub enforce?

**Syllabus**  27.39  GitHub workflows · 27.40  Protected branches

A common flow creates a branch, opens a pull request, runs checks, requests review, integrates and verifies deployment. Configure branch rules for required checks, reviews and restrictions on force pushes or deletion as appropriate. Separate permission to merge code from permission to deploy to production.

Check which commits were tested, who can bypass and whether proposed automation edits can access secrets. Use narrowly scoped credentials and review workflow files as executable code.

**Interview follow-up**  Can green CI prove an approved release?

No. Check artifact identity, review status, change authority, deployment gates and the actual rollout result.

### Quick revision

Release from a known base, carry fixes to all affected lines and enforce the review process on shared refs.

### Solved practice

**Support fixes release/2.4 but main still fails the same test. What remains?**

Hint — Preserve the regression across versions.

**Solution**  Open a linked forward-port, adapt it to the current design, run the same behavioural test and track all supported branches before closing the underlying defect.

### Further reading

- [GitHub — GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub — Protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

---

<a id="ch-27-41"></a>

## 27.41–42  Recovering source history and a running release

A Git correction and a service rollback act on different state. Both may be necessary during an incident.

### What does rolling back production actually require?

**Syllabus**  27.41  Release rollback concepts

Identify the active image digest, configuration version, migration level, flags and dependent contracts. Select the last validated compatible artifact. Preserve writes and unresolved external obligations, drain or fence the bad owner and follow approved progressive recovery. Observe technical and trading outcomes before expanding.

A revert creates source history for a future build. It leaves running containers unchanged until a deployment occurs. A Git tag cannot undo a database migration, a message already published or a trade already executed.

**Recovery evidence**  Source history can recover code. A release may also require a compiler version, dependency set, configuration, migration state and external message history. Demonstrate a clean rebuild and compare the delivered artifact identity. If they differ, investigate provenance before assuming an older commit is a safe rollback.

**Interview follow-up**  When is roll-forward safer?

When old readers cannot interpret new durable state and a narrowly tested compatibility correction is available. Compare time, reversibility and business risk.

### How would you triage common mistakes?

**Syllabus**  27.42  Safe recovery from common Git mistakes

For a lost local commit inspect reflog and create a rescue branch. For a commit on the wrong private branch preserve its ID and cherry-pick onto the intended base, then review cleanup separately. For a rejected push fetch and inspect divergence. For a published credential revoke or rotate it immediately, restrict exposure and follow the security response process. A later deletion does not remove old copies.

**Interview follow-up**  What if the missing work was never committed or stashed?

Reflog may be of no help. Preserve the current workspace and check editor history or approved backups before destructive recovery.

### Quick revision

Restore the running system with compatible artifacts and fix the source line through reviewed history.

### Solved practice

**GitHub shows the revert merged, yet error rate is unchanged. What do you verify?**

Hint — Follow the commit into the running process.

**Solution**  Check the pipeline run, built digest, deployment target, traffic split, loaded configuration and schema. Compare errors for actual old and new replicas before concluding the revert failed.

### Further reading

- [Git — Revert](https://git-scm.com/docs/git-revert.html)
- [Git — Reflog](https://git-scm.com/docs/git-reflog)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

# Subject 28  /  SDLC and Release Management

---

<a id="ch-28-01"></a>

## 28.01–05  From business need to testable design

The software development lifecycle connects a user need to an operated service. Trace one requirement through design, implementation, verification, release and maintenance.

### How do you gather requirements for a cancellation feature?

**Syllabus**  28.01  Software development lifecycle · 28.02  Requirements gathering

Interview traders, operations, risk, compliance, integration partners and on-call staff. Observe the current workflow. Define who may act, when the action becomes binding, which systems are authoritative and what happens when a fill crosses the cancel. Capture normal examples, exceptional cases, data definitions and unresolved decisions.

Agree which business clock matters. A button click, gateway acceptance and venue cancellation are different events. Record dependencies and have owners resolve conflicting terminology before estimating delivery.

**Software development lifecycle**  Trace an authorized cancel requirement through design, implementation, testing, deployment, maintenance and retirement. The acceptance condition must specify how a fill racing cancellation affects the final booked quantity. Give that rule a stable ID and carry it through the test evidence, operating guide and regression suite.

**Interview follow-up**  How do you handle a request for instant cancellation?

Separate immediate local feedback from venue confirmation. Agree a measurable response target and a visible pending state until external confirmation.

### How do functional and nonfunctional requirements shape design?

**Syllabus**  28.03  Functional requirements · 28.04  Nonfunctional requirements · 28.05  Design

Functional requirements describe behaviour such as suppressing a duplicate cancel and retaining the original result. Nonfunctional requirements constrain qualities such as latency, availability, auditability, capacity and authorized access. Make them measurable under stated conditions.

| Requirement | Design choice | Evidence |
|---|---|---|
| One effect per cancel intent | Scoped key and durable outcome | Retry after lost response |
| p99 local acceptance under 100 ms at 2,000/s | Bounded queue and indexed lookup | Representative peak test |
| Audit every decision | Versioned event and actor identity | Reconstruct a sample workflow |

Write down alternatives and rejected assumptions. A synchronous wait for final venue state may violate local latency requirements. An asynchronous state machine adds complexity but accurately describes uncertainty.

**Interview follow-up**  Which missing requirement could block the design?

Who may cancel during failover and how the service identifies outstanding orders when the primary site is inaccessible.

### Quick revision

Tie each requirement to a business decision, design mechanism and verifiable result.

### Solved practice

**Rewrite “the system should be reliable” into an acceptance target.**

Hint — Specify population, interval, outcome and evidence.

**Solution**  For example, over 28 days at least 99.95% of eligible cancel requests receive a durable receipt within 250 ms at the client boundary, with overdue requests included. Track final venue outcome separately.

### Further reading

- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-28-06"></a>

## 28.06–09  Development, verification, deployment and maintenance

A feature is operable when someone can detect failure, recover it and explain its state after the original developer has left.

### What should engineering provide before handing a change to QA?

**Syllabus**  28.06  Development · 28.07  Testing

Implement a narrow, reviewable increment. Preserve compatibility, validate inputs, log bounded decision fields and define behaviour under retry, invalid state and missing dependencies. Supply unit tests, fixtures, contracts and a reproducible build. Keep test data fictional and avoid real network effects.

Testing compares the artifact to agreed requirements. Use automated checks for deterministic behaviour and exploratory testing for unexpected interactions. Record missing coverage explicitly, especially partial fills during reconnects and time-dependent market transitions.

**Development exit criteria**  A component test may prove a valid replace updates state. Integration must also show that both adapters agree on quantity units, and user acceptance should demonstrate that the desk can identify the active version. A deployed change becomes operationally complete only after monitored verification and support handover.

**Interview follow-up**  Why involve support before deployment?

Support can identify missing correlation IDs, unsafe restart assumptions, difficult-to-observe failure states and runbook gaps while changes are inexpensive.

### How do deployment and maintenance feed the next cycle?

**Syllabus**  28.08  Deployment · 28.09  Maintenance

Deployment places an artifact in an environment. A release makes behaviour available to users and may occur later via a flag. Track both moments. Begin with a bounded cohort, verify version and health, then compare business outcomes before expanding.

Maintenance includes corrective fixes, adaptation to changed partner protocols, usability or performance improvements and preventive work such as updating dependencies. Feed incidents, user feedback and support cost back into the backlog with measured impact.

**Interview follow-up**  How do you detect unused flags becoming a liability?

Track flag owner, intended lifetime, actual exposure, both code paths and removal tests. Retire the obsolete branch after the recovery window.

### Quick revision

Build observability and recovery into the same increment as the user-facing feature.

### Solved practice

**A feature is deployed Monday and enabled Thursday. Failures begin Thursday. What should the timeline contain?**

Hint — A code rollout and a behaviour change are separate events.

**Solution**  Record both timestamps, effective flag targeting, cohorts, config changes and dependency events. Compare enabled and disabled traffic on the same build before isolating the cause.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-28-10"></a>

## 28.10–14  Planning controlled releases and interrupt-driven work

Delivery methods organize feedback and risk. They do not exempt a trading change from validation or authorization.

### When do sequential and iterative approaches fit?

**Syllabus**  28.10  Waterfall · 28.11  Agile

A waterfall-style plan sequences requirements, design, build, test and deployment with formal handoffs. Stable external certification milestones can benefit from explicit dependencies, but discovering a misunderstood workflow late is expensive. Agile delivery uses smaller increments and frequent feedback to revise priorities and assumptions.

A practical integration can keep a fixed broker certification date while rehearsing logon, orders, cancels and recovery incrementally. Demonstrate working behaviours to users and track release evidence continuously.

**Interview follow-up**  Does iterative delivery mean incomplete documentation?

No. Maintain diagrams, decisions, contracts and runbooks as working parts of each increment. The useful level depends on risk and future users.

### How do Scrum and Kanban handle competing work?

**Syllabus**  28.12  Scrum · 28.13  Kanban · 28.14  Sprints

Scrum organizes work around a Product Goal and a Sprint Goal. A Product Owner orders the backlog, Developers plan and produce a usable increment and a Scrum Master supports effectiveness. A Sprint lasts one month or less. Planning, Daily Scrum, Review and Retrospective serve different inspection and adaptation needs.

Kanban defines workflow and explicit policies, controls work in progress and improves flow. Track throughput, cycle time, work item age and queue size. An on-call team can reserve capacity and use an explicit expedite policy for severe incidents. Too many expedited items break the limit and starve prevention.

**Interview follow-up**  Can the team change scope during a Sprint?

Developers and Product Owner may renegotiate scope as learning occurs without endangering the Sprint Goal. Make unplanned support work visible.

### Quick revision

Select a feedback cadence, protect urgent incident work and measure the cost of interruptions.

### Solved practice

**An operations team completes 15 comparable tickets per week with 30 in progress on average. Estimate average flow time.**

Hint — Use a stable system with consistent start and finish boundaries.

**Solution**  Little’s law gives 30 ÷ 15 = two weeks. Examine blocked work and age before increasing intake. Averages do not guarantee a particular ticket deadline.

### Further reading

- [Schwaber and Sutherland — Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [Kanban Guides — The Kanban Guide](https://kanbanguides.org/english/)
- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)

---

<a id="ch-28-15"></a>

## 28.15–17  Stories, acceptance criteria and defect triage

A story describes value. Acceptance criteria remove ambiguity at the boundaries where production failures occur.

### How do you write a useful story for a retry?

**Syllabus**  28.15  User stories · 28.16  Acceptance criteria

“As a dealer, I want to retry a timed-out cancel without creating a second venue instruction, so I can control outstanding exposure.” Define the scope of the retry key, expiry and expected result when the original request is still pending.

| Given | When | Then |
|---|---|---|
| Accepted cancel with lost client response | Same key and payload arrive | Return existing state and emit no new command |
| Prior request exists | Same key with another order arrives | Reject the conflict and retain evidence |
| Fill arrives before cancel confirmation | Status is recomputed | Apply the fill and reconcile cancellable leaves |

Acceptance criteria apply to the specific story. The team’s Definition of Done covers common quality obligations such as review, tests and operational documentation.

**Interview follow-up**  Why include a negative criterion?

The happy path alone cannot establish safety when identity is reused or state has changed.

### How should a defect move from report to closure?

**Syllabus**  28.17  Defect lifecycle

Capture environment, exact build and config, expected and observed outcomes, minimal steps, frequency, scope and sanitized evidence. Reproduce, triage severity and priority, assign ownership, identify cause and implement a fix with a failing-then-passing regression. Retest the original case and neighboring paths. Verify deployment if closure requires live confirmation.

A nonreproducible timing issue may need more instrumentation. A duplicate report should link to its controlling defect. A deferred defect requires explicit residual risk and a review point.

**Interview follow-up**  When should QA reopen a defect?

When the agreed outcome still fails on the intended fixed build or an original condition was missed. A separate newly introduced failure may warrant a linked regression defect.

### Quick revision

Define concrete examples, preserve reproducibility and verify the original outcome after repair.

### Solved practice

**The screen displays one cancellation but the adapter sent twice. Did the story pass?**

Hint — Test the specified side effect.

**Solution**  No. The criterion requires one venue instruction. Verify the outbound journal and counterparty result, then retest timeout and concurrent retry with an assertion on actual commands.

### Further reading

- [Agile Manifesto — Principles](https://agilemanifesto.org/principles.html)
- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)

---

<a id="ch-28-18"></a>

## 28.18–25  Testing a trading release at the right boundary

A test’s value depends on which defects it can expose and which dependencies it replaces.

### How do unit, integration and system tests differ?

**Syllabus**  28.18  Unit testing · 28.19  Integration testing · 28.20  System testing

A unit test verifies a small rule in isolation, such as rejecting a negative quantity. Integration tests exercise actual boundaries such as a database transaction, adapter serialization or session recovery. A system test drives the assembled product through a realistic workflow with controlled external dependencies.

A mocked venue can return the expected acknowledgement even if the actual serializer sends the wrong tag. Add contract fixtures, negative examples and partner certification where appropriate. Control test clocks, record seeds and clean state between runs.

**Interview follow-up**  Which test catches two workers posting the same fill?

A concurrent integration test against the real uniqueness and transaction semantics. Also verify the user-visible position in a system test.

### How do regression, UAT and smoke testing overlap?

**Syllabus**  28.21  Regression testing · 28.22  User acceptance testing · 28.23  Smoke testing

Regression tests protect existing behaviour after change and can run at any level. UAT asks business representatives to validate fitness for actual workflows. Smoke tests quickly check the essential path on a candidate deployment before expensive verification. A successful login is a weak smoke test for order routing.

**Interview follow-up**  Can UAT replace failure testing?

No. Business sign-off cannot establish internal crash recovery, capacity or every concurrency invariant.

### How would you design a performance test?

**Syllabus**  28.24  Performance testing · 28.25  Load and stress testing

Define peak arrival rate, burst shape, payload distribution, warm-up, observation interval and latency and error targets. Load testing exercises expected demand. Stress testing pushes beyond capacity to expose the saturation knee and recovery behaviour. A soak detects leaks and slow accumulation. Simulate partner slowdown, retries and one lost node.

Use a generator that records scheduled arrival versus actual start so a slow system does not artificially reduce demand. Report completions, outstanding work, tail latency, dropped requests and recovery time together.

**Interview follow-up**  Why does a flat throughput line with rising latency matter?

The bottleneck has likely saturated. Additional demand waits in queues. Compare arrival, service and queue age to locate the constraint.

### Quick revision

Use small tests for rules, integrated tests for boundaries and representative workloads for operational confidence.

### Solved practice

**The test sends 3,000/s for 60 seconds and completes 171,000 by the cutoff. Is that a 5% error rate?**

Hint — Distinguish incomplete from failed.

**Solution**  180,000 were offered and 9,000 remain unaccounted for, or 5%. Split rejected, queued, timed out, dropped and late-success cases before assigning an error rate.

### Further reading

- [Google SRE — Testing for reliability](https://sre.google/sre-book/testing-reliability/)
- [Google SRE — Handling overload](https://sre.google/sre-book/handling-overload/)

---

<a id="ch-28-26"></a>

## 28.26–32  Preparing artifacts, environments and compatible migrations

A release is a specific combination of code, configuration, dependencies and data shape. A version number alone is insufficient to reproduce it.

### What should stay constant across environments?

**Syllabus**  28.26  Environment management · 28.27  Configuration management · 28.28  Build management

Build from a reviewed commit with pinned inputs and record build metadata, dependency inventory and digest. Promote that same tested artifact. Track legitimate environment differences such as endpoints, scale and identities in versioned configuration. Validate schema, precedence, required values and feature flags without logging secret material.

Detect drift by comparing desired and effective configuration. A mounted value may change while the process still uses its startup copy. Exercise reload semantics and prove what is actually serving.

**Interview follow-up**  Why avoid rebuilding at the production gate?

A dependency or toolchain can change after testing. Promoting an identified artifact narrows the untested difference to its environment.

### What does a decision-ready release note include?

**Syllabus**  28.29  Release notes · 28.30  Release planning · 28.31  Dependency validation

State user impact, affected components, version and digest, prerequisites, compatibility limits, feature exposure, known issues, monitoring and recovery instructions. Plan owners, sequence, calendar, support coverage and fallback time. Validate actual partner versions, permissions, certificate availability, capacity and dependency contracts before the window.

**Interview follow-up**  Who needs a different version of the release notes?

Users need behaviour, timing and required actions. Operators need evidence, failure gates and exact recovery steps. Use consistent scope across both.

### How do you migrate a live column without breaking rollback?

**Syllabus**  28.32  Database migrations

Use expand, migrate, contract. Add a compatible field first. Deploy writers maintaining old and new representations consistently. Backfill in bounded, restartable batches with version checks so a recent edit is not overwritten. Compare counts and values, switch readers, monitor and keep the previous representation through the rollback window. Remove it in a later reviewed change.

**Interview follow-up**  Which risk remains during an additive migration?

DDL locks, extra write load, replication lag and compatibility with strict clients. Measure these with realistic data and stop thresholds.

### Quick revision

Promote one known artifact and keep old and new readers compatible until recovery no longer depends on the old representation.

### Solved practice

**A new field stores cents and the old field stores currency units. How do you verify the backfill?**

Hint — Check semantics and concurrency, beyond non-null counts.

**Solution**  Define currency precision and rounding, compare converted values by currency including negatives and boundary cases, reconcile aggregates and detect rows modified during the batch.

**A new quantity field is 12,345 hundredths. An old consumer accepts only integral shares. Is rounding an acceptable rollback?**

Hint — Test conservation of economic quantity.

**Solution**  The exact amount is 123.45. Rounding to 123 loses 0.45 and rounding up adds 0.55. Restrict incompatible flow and use a compatible reader or authorized transformation with explicit residual treatment.

### Five-stage interview · A rolling upgrade changes quantity units

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. A new release stores quantities in hundredths. Why is a type-compatible schema still dangerous?

Both old and new readers may accept the same integer while interpreting it at different scales. A stored 125 can mean 125 shares or 1.25. Compatibility includes units, rounding, null behavior, downstream exports and recovery paths.

#### 2. How would you stage the migration?

Add an explicit scaled field and a version discriminator. Deploy readers that understand both forms before enabling new writes. Backfill deterministically from the old field, compare representations, then switch reads. Delay destructive cleanup until rollback and retention windows close.

#### 3. Which fixtures would reveal conversion defects?

Use zero, one whole share, 1.25, the largest supported amount, a correction and a historical record without the new field. Compare UI, risk reservation, outbound message and allocation totals. Reject fractions on routes that accept only whole shares.

#### 4. The new writer has emitted fractional trades. Can you immediately restore the old binary?

First stop incompatible writes and identify every fractional record and external effect. An old binary may truncate exposure. Use a compatible recovery version or forward correction and reconcile with the broker. Avoid overwriting committed fractional history.

#### 5. What evidence is required to retire the old column?

Inventory every reader, archival export, job and recovery image. Require a completed backfill with zero unexplained differences, observed absence of old reads and a rehearsed restore. A release note should identify who can pause the transition and the last reversible point.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)

---

<a id="ch-28-33"></a>

## 28.33–40  Go-live, rollback and hypercare

Write the stop conditions before the window. A healthy deployment command cannot authorize the next stage on its own.

### What is on your go-live checklist?

**Syllabus**  28.33  Deployment checklist · 28.34  Change approval · 28.35  Maintenance windows · 28.36  Go-live decisions

Confirm signed-off scope, target inventory, tested artifact, current backups and restore evidence, capacity, compatibility, change authority, named executor, business validator, communications and escalation cover. Verify baseline charts and alerts. Rehearse the commands and rollback including a data-state check.

Calculate the last safe decision from window end minus rollback, validation and contingency. Reassess after each delay. A maintenance window grants scheduled time subject to controls. A missing critical dependency is still a no-go.

**Interview follow-up**  What if the approver is unreachable?

Use the authorized alternate path. Without the required decision, defer the step and preserve remaining safe time.

### When do you roll back versus forward?

**Syllabus**  28.37  Rollback · 28.38  Roll-forward

Roll back when the old artifact remains compatible, the fault is isolated to the change and backout is tested within the remaining time. Roll forward when new state makes reversal unsafe and a bounded verified correction reduces overall risk. Either choice can require traffic isolation, fencing and reconciliation.

**Interview follow-up**  Can disabling a flag count as mitigation?

Yes when it actually bypasses the faulty path and preserves state. Verify effective exposure and track the durable fix and flag cleanup.

### What ends hypercare?

**Syllabus**  28.39  Post-deployment validation · 28.40  Hypercare

During heightened post-release support compare control and candidate by version and route. Check latency, rejections, consumer lag, errors, positions and unknown order state. Confirm actual business workflows with their owners. Maintain enhanced staffing until representative traffic and critical batch cycles pass agreed criteria.

**Interview follow-up**  Why avoid declaring success on a quiet Sunday?

Key market-open or volume-dependent paths may remain unexercised. Plan monitored exposure at the next representative session.

### Quick revision

Use an explicit go/no-go authority, compatibility-based recovery and measurable exit criteria.

### Solved practice

**The window ends at 22:00. Backout takes 12 minutes, verification 8 and contingency 5. It is 21:37. Can you begin a risky step?**

Hint — Compute the last safe decision point.

**Solution**  The boundary was 21:35. Do not initiate the step. Invoke the agreed stop, recovery or authorized extension process while accounting for the current state.

### Further reading

- [Google SRE — Launch checklist](https://sre.google/sre-book/launch-checklist/)
- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

---

<a id="ch-28-41"></a>

## 28.41–43  Case study · A release fails only at the open

An adapter upgrade passes overnight smoke tests. At open the candidate has 48 late acknowledgements in 600 submissions. The stable cohort has 12 in 2,400.

### How would you investigate and stabilize?

**Syllabus**  28.41  Release failure investigation · 28.42  Production stabilization

Candidate late rate is 8% versus 0.5% on stable, a sixteenfold difference. Check that routes, order types and load are comparable. Freeze expansion and engage the incident path. Preserve image, config and deployment timeline. Compare pool wait, downstream timings, queue age and partner rejects.

Stabilization means bounding exposure, protecting cancels, accounting for unknown orders and restoring sustainable processing. Confirm spare capacity before rerouting. Observe the backlog after admission recovers. A falling error count can merely reflect throttling.

**Reproduce the opening burst**  A steady 100 orders per second can conceal a failure at 2,000 per second for five seconds. Replay the burst against the same cold caches and session startup sequence. Measure queue ages, pool wait, acknowledgment latency and residual backlog. Compare the previous release on the identical fixture.

**Interview follow-up**  What could confound the cohort comparison?

If only the candidate handles a slow partner, the version association may reflect routing. Compare matched cohorts or reproduce against a controlled simulator.

### How would you finish the deployment case?

**Syllabus**  28.43  Trading application deployment case study

In this exercise the candidate introduced a smaller connection pool. Reproduce peak concurrency with both pool settings and confirm wait time changes. Restore the approved compatible configuration on a bounded cohort, verify loaded values and reconcile outstanding responses. Expand only after representative traffic, normal queue age and desk sign-off.

Record the exact results, rejected hypotheses and validation timeline. Add a peak-load regression, configuration-range check and cohort dashboard. Schedule removal of temporary workarounds and assign review owners.

**Interview follow-up**  Why not just double the pool everywhere?

The downstream service may have a hard connection limit. Measure total concurrency across replicas and budget the dependency before increasing it.

### Quick revision

Compare matched cohorts, stabilize the actual workflow and turn the observed failure into a release gate.

### Solved practice

**Stable traffic can absorb only 300 extra orders per minute and the candidate carries 600. What can you do?**

Hint — Distinguish route removal from available capacity.

**Solution**  A full shift would overload stable by 300 per minute. Bound new intake under the agreed policy, protect risk-reducing actions and activate tested spare capacity or a compatible repair. Track waiting orders explicitly.

### Further reading

- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Google SRE — Managing incidents](https://sre.google/sre-book/managing-incidents/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

# Subject 29  /  DevOps and CI/CD

---

<a id="ch-29-01"></a>

## 29.01–04  DevOps and the two meanings of CD

DevOps joins engineering and operations around the outcome of running a service. A pipeline is one mechanism for making that responsibility repeatable.

### What does continuous integration change?

**Syllabus**  29.01  DevOps principles · 29.02  Continuous Integration

Integrate small changes frequently into a shared line. Trigger a clean build and fast, meaningful tests on each proposed integration. Keep the shared build healthy and make failures visible to the author. Version application code, deployment definitions and operational tests together where practical.

Shared ownership includes runbooks, alert quality, production feedback and incident learning. A separate automation team cannot compensate for a service with no recovery contract. Track change lead time and failed rollouts alongside reliability and operational burden.

**DevOps principles**  Shared ownership means the people changing a service also design how to detect and recover its failures. For an order adapter, pair automated protocol checks with a release metric for rejected messages and a documented backout. Use incident findings to improve the same tests that guard future delivery.

**Interview follow-up**  Why can a successful nightly build still leave integration risk?

Several divergent changes may accumulate before feedback. Test the actual merge candidate and keep integration batches small.

### How do continuous delivery and continuous deployment differ?

**Syllabus**  29.03  Continuous Delivery · 29.04  Continuous Deployment

Continuous delivery maintains a production-ready candidate that can be released on demand, potentially after business approval. Continuous deployment automatically promotes qualifying changes to production. Both require repeatable tests, traceable artifacts and evidence of safe rollback or repair.

A trading gateway may automatically build, test and deploy to certification while a human checks market windows and live exposure before production. A low-risk internal view might automatically progress through monitored stages. A feature flag can separate deployment time from customer availability.

**Interview follow-up**  Does a manual approval make a pipeline safer?

Only when the reviewer has evidence, authority and a real decision. A routine click without context adds delay and little protection.

### Quick revision

Integrate early, keep a releasable artifact and choose production promotion controls by risk.

### Solved practice

**Every merge automatically reaches staging and a release manager approves live promotion. Which CD applies?**

Hint — Identify the last automatic step.

**Solution**  This is continuous delivery if the candidate stays ready to release. Continuous deployment would automate the qualifying production promotion as well.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)

---

<a id="ch-29-05"></a>

## 29.05–10  Building once and promoting by identity

A pipeline should tell an operator which source was tested, which artifact reached an environment and which evidence authorized the transition.

### How do you wire source control to meaningful tests?

**Syllabus**  29.05  Build pipelines · 29.06  Source control integration · 29.07  Automated testing

Trigger work from explicit events such as a pull request, merge or protected release tag. Record the exact commit and target. Run inexpensive checks first, then unit, integration, contract and migration tests. Exercise retries, duplicate messages and degraded dependencies. Test the actual integrated candidate when merge order matters.

Isolate untrusted changes from deployment credentials. Keep logs and reports for failed as well as successful runs. A flaky test needs an owner, diagnostic evidence and a repair deadline. Unlimited reruns conceal intermittent defects.

**Automated testing**  Fail fast on syntax and unit tests, then validate interfaces, database migrations and a bounded end-to-end replay. Attach test evidence to the exact artifact identity. Promote the tested package rather than rebuilding per environment. A flaky retry should preserve the first failure and receive an investigation owner.

**Interview follow-up**  Why test against a clean checkout?

Local generated files, cached dependencies and developer-specific settings can hide missing build inputs.

### What separates an artifact repository from a build cache?

**Syllabus**  29.08  Build artifacts · 29.09  Artifact repositories · 29.10  Pipeline stages

An artifact is a consumable output such as an image, package or archive. Store immutable versions, content digest, provenance and retention policy in a controlled repository. A cache accelerates work and should be replaceable. Never treat a mutable cache key as release identity.

**Promotion**  Reviewed commit → Build and fast tests → Publish identified candidate → Integration and policy gates → Staged rollout → Business validation

Run independent checks in parallel, then require all mandatory results before promotion. Separate publishing an unapproved candidate from approving its use. Retain a known compatible prior artifact and record the environment-specific configuration separately.

**Interview follow-up**  What can go wrong with a latest tag?

Two nodes can resolve it at different times and run different content. Pin the reviewed digest and verify the runtime image identity.

### Quick revision

Bind evidence to an immutable candidate and promote that candidate through explicit gates.

### Solved practice

**Staging tests artifact X. Production rebuilds the commit and gets Y. Can X’s results certify Y?**

Hint — Compare content identity and inputs.

**Solution**  No. Investigate toolchain, dependency and generation differences. Promote X if approved or repeat validation on Y and retain its provenance.

### Further reading

- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub — Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

---

<a id="ch-29-11"></a>

## 29.11–14  Jenkins, GitHub Actions and secret boundaries

A pipeline executes code with access to infrastructure. Treat workflow changes, build agents and credentials as part of the service’s security boundary.

### How would you express the same validation in both systems?

**Syllabus**  29.11  Jenkins · 29.12  GitHub Actions

Jenkins typically coordinates jobs on a controller and executes on agents. A Jenkinsfile declares stages and steps. GitHub Actions uses event-triggered workflows containing jobs on runners. Steps within a job share its environment. Separate jobs need declared dependencies and explicit output or artifact transfer.

~~~groovy
pipeline {
  agent { label 'training-python' }
  stages {
    stage('Check release rules') {
      steps { sh 'python3 rollout.py' }
    }
  }
}
~~~

~~~yaml
name: Release rule tests
on: [pull_request]
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - run: python3 rollout.py
~~~

Both illustrative snippets assume the lab file is in the checkout root and Python is available. For production verify and pin approved action revisions, restrict runner access and review workflow changes. Neither snippet deploys.

**Trust boundaries in a pipeline**  Separate untrusted change validation from deployment. A proposed change can run isolated tests without access to production credentials. Restrict promotion to reviewed revisions and short-lived environment-specific permissions. Record the artifact, approver, initiating identity and effective environment in the deployment history.

**Interview follow-up**  What if a later job cannot see the built file?

Check runner boundaries and working directory. Publish and retrieve the intended artifact explicitly and verify its digest.

### How do environment variables differ from secret storage?

**Syllabus**  29.13  Environment variables · 29.14  Secrets management

Environment variables supply runtime inputs such as route or region and have scope and precedence. A credential injected through an environment variable can leak through process diagnostics, inherited children or logs. Use short-lived scoped identity where available, a managed secret store, protected environments and narrowly targeted injection.

Avoid echoing values, dumping environments, embedding tokens in images or passing secrets through untrusted pull requests. Redaction may fail after transformation. Rotate exposed material and review access history.

**Interview follow-up**  How do you diagnose a missing credential safely?

Check presence, reference name, authorized environment, identity, expiry and secret version metadata. Use a minimal approved access check without printing the credential.

### Quick revision

Separate runner trust, code review, artifact transfer and the authority to retrieve secrets.

### Solved practice

**An external pull request passes unit tests but has no production token. Is that a defect?**

Hint — Check what the validation job actually needs.

**Solution**  Usually this is correct isolation. Use synthetic fixtures and run privileged deployment only from a trusted, reviewed context with explicit authorization.

### Further reading

- [Jenkins — Pipeline concepts](https://www.jenkins.io/doc/book/pipeline/)
- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub — Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

---

<a id="ch-29-15"></a>

## 29.15–18  Infrastructure as code and configuration convergence

Make the intended environment reviewable. Compare what should exist with what the provider and hosts actually report.

### What does Terraform state do?

**Syllabus**  29.15  Infrastructure as Code · 29.16  Terraform fundamentals

Infrastructure as Code represents resources and relationships in versioned definitions. Terraform providers communicate with APIs. State binds resource addresses to managed real objects. Planning compares configuration, state and refreshed observations to propose creates, updates, replacements and removals.

**Controlled change**  Validate configuration → Initialize providers → Review plan → Approve specific changes → Apply through authorized runner → Verify actual service

Store sensitive state and saved plans under access controls. Use supported locking and isolate environments. Review replacements, data retention and dependency order. A manual repair can produce drift. Reconcile the intended configuration and actual object through review before the next apply.

**Desired versus observed state**  Two identical applications of an unchanged configuration should converge without a second service restart. Test the second run and inspect unexpected differences for timestamps, generated identifiers or manual drift. Review replacements of persistent resources separately from in-place metadata changes.

**Interview follow-up**  Why not edit state to make the plan look clean?

Removing a binding can leave real infrastructure unmanaged or lead to unintended creation. Determine the desired ownership and use supported, reviewed migration procedures.

### When is Ansible a better fit for a task?

**Syllabus**  29.17  Configuration management · 29.18  Ansible fundamentals

Configuration management applies operating-system packages, templates and service settings consistently. Ansible targets an inventory using plays, tasks and modules. A handler can respond to a changed file by reloading a service at an appropriate point. Prefer modules expressing desired state over shell commands that always report a change.

~~~yaml
- name: Verify a sandbox directory
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Ensure a private practice directory
      ansible.builtin.file:
        path: "{{ playbook_dir }}/demo-state"
        state: directory
        mode: "0700"
~~~

Terraform can provision a compute resource while Ansible configures its guest. Define one owner per setting. Check mode predicts supported tasks but cannot prove every external side effect.

**Interview follow-up**  How do you test idempotence?

Run against an isolated target twice. The second run should make no unnecessary changes or restarts. Deliberately introduce drift and verify convergence.

### Quick revision

Review resource identity, state security and repeatability. Avoid two tools competing over one setting.

### Solved practice

**A plan replaces a database after a resource rename. What is your response?**

Hint — Determine whether the physical resource should change.

**Solution**  Pause the change. Compare old and new addresses, confirm the actual object and plan a reviewed move of the binding if appropriate. Verify preservation, restore capability and a revised plan.

### Further reading

- [HashiCorp — Terraform workflow](https://developer.hashicorp.com/terraform/intro/core-workflow)
- [Ansible — Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)

---

<a id="ch-29-19"></a>

## 29.19–25  Deployment patterns and observable rollback

Automated deployment needs explicit preconditions and a stopping policy. The release strategy determines who is exposed while evidence accumulates.

### When do blue-green, canary and rolling deployments fit?

**Syllabus**  29.19  Automated deployment · 29.20  Blue-green deployment · 29.21  Canary deployment · 29.22  Rolling deployment

| Strategy | Mechanism | Cost or failure mode |
|---|---|---|
| Blue-green | Prepare a parallel environment and switch traffic | Duplicate capacity, stale state and persistent connections on the old side |
| Canary | Expose a representative subset and compare to control | Small or biased samples and cross-cohort contamination |
| Rolling | Replace instances incrementally while keeping capacity | Mixed protocol versions, temporary surge and reduced headroom |

Verify image identity, config, schema, access, capacity and health before admission. A blue-green cutover of a session owner needs explicit fencing. A stateless API can usually support concurrent versions more easily. A rollout percentage describes routing or replica selection, not guaranteed business exposure.

**Interview follow-up**  Can a rolling release also be a canary?

Yes if initial exposure is deliberately bounded, compared with a control and gated on evidence before further replacement.

### How do flags, monitoring and rollback interact?

**Syllabus**  29.23  Feature flags · 29.24  Rollback strategies · 29.25  Deployment monitoring

Use a flag to control behaviour by a stable cohort. Verify defaults, cache propagation, both branches and removal time. A flag cannot undo already-written data. Track eligible volume, failure rate, latency, unresolved orders, resource use and dependency health by actual version and exposure.

Stop expansion on predefined harm, stale evidence or a failed invariant. Restore a compatible configuration, route or artifact, then verify business state. If rollback cannot read new data, use the tested compatibility path or an authorized forward fix.

**Interview follow-up**  What should happen if the metric collector is down?

Hold automatic promotion. Use independent evidence and an approved decision path. Missing evidence is not a pass.

### Quick revision

Choose an exposure unit, validate comparability, and specify how to stop safely before starting.

### Solved practice

**A 5% replica canary owns one broker carrying 40% of orders. How much exposure do you report?**

Hint — Measure actual routed business volume.

**Solution**  Report 40% of orders and check exposure by value, client and cancellation risk. Reduce traffic or redesign the canary cohort before relying on a 5% label.

**With independent 1% failure probability, how likely is a clean 100-request canary?**

Hint — Compute the probability all requests succeed.

**Solution**  0.99 to the power 100 is approximately 36.6%. A green sample leaves material uncertainty. Add deterministic edge cases, a longer representative window and risk-sensitive stop criteria.

### Five-stage interview · A canary deployment on a stateful gateway

Try each question aloud before checking the reasoning. Related practice is in Project 21.

#### 1. Why is sending 5% of packets to a canary unsafe for a trading session?

A session has a single ordered stream, durable counters and a designated writer. Splitting arbitrary packets across processes can corrupt protocol state. Define a whole isolated session or authorized account cohort as the unit of rollout.

#### 2. How would you select the pilot?

Choose eligible low-exposure flow with representative order types and a tested cancel path. Record the promoted artifact and configuration versions. Compare with a similar control cohort over the same market interval. Never duplicate real submissions into a shadow destination.

#### 3. The pilot has zero errors in ten requests. Is the release proven?

Even a system with a true independent 5% failure probability passes ten requests about 0.95 to the tenth power, roughly 60% of the time. Predefine minimum evidence, duration and business checks. Rare critical failures still require deterministic tests and immediate stop rules.

#### 4. Acknowledgment time doubles after cutover. How do you back out?

Restrict new flow, preserve cancellation handling, record outstanding IDs and fence the new writer. Transfer the verified sequence and order boundary to the compatible owner. Restore traffic only after reconciling uncertain messages and proving session continuity.

#### 5. When would blue-green be preferable?

Parallel environments reduce binary switch time and make preflight checks easier. They cost extra capacity and still share state migration risk. Choose based on isolation, recovery time, data compatibility and the ability to demonstrate exclusive writer ownership.

### Further reading

- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

---

<a id="ch-29-26"></a>

## 29.26–30  Troubleshooting pipelines and scheduled dependencies

Find the first missing or failed transition. A downstream task marked skipped can be behaving exactly as configured.

### What do you inspect when a job did not run?

**Syllabus**  29.26  Pipeline troubleshooting · 29.27  Scheduled jobs · 29.28  Batch dependencies

First distinguish missing trigger, queued work, startup failure, failed task and downstream block. Check event filters, schedule timezone, branch, concurrency policy, available runners, permissions, quota and prerequisites. Compare the first failed stage with a known good run using the same inputs. Keep logs and exit codes before retrying.

A batch dependency needs more than a successful predecessor exit. Validate business date, manifest, row counts, accepted exceptions and a durable readiness marker. Calendar holidays and daylight-saving transitions may change expected inputs. Prevent overlapping runs from publishing the same partition.

**Interview follow-up**  What if the job succeeded in one second instead of ten minutes?

Check for skipped branches, empty inputs, stale success markers and incorrect partitions. Verify output control totals before celebrating faster runtime.

### What does Airflow coordinate?

**Syllabus**  29.29  Apache Airflow · 29.30  DAGs

Apache Airflow represents a workflow as a directed acyclic graph (DAG) of tasks and dependencies. A scheduler determines eligible task instances using run metadata and dependencies. The configured executor arranges execution. A metadata store tracks run and task state. Keep bulk trading data in controlled external storage.

**Daily reconciliation DAG**  Check manifest → Ingest and normalize → Match trades → Validate totals → Publish approved result

Independent branches such as internal and broker ingestion can run in parallel and converge at matching. Acyclic structure makes prerequisites explicit. Retries belong to task execution, not a dependency cycle.

**Interview follow-up**  Why might a task be waiting with no worker log?

It may lack an upstream success, available pool slot or eligible run. Check scheduler and task state before debugging the worker.

### Quick revision

Locate the first broken transition and verify both orchestration state and data readiness.

### Solved practice

**Broker ingest succeeded for Monday and internal ingest for Tuesday. Both tasks show green. Can matching start?**

Hint — Check the data interval used by both.

**Solution**  No. Validate matching business dates and versions, recover the missing partition and require explicit manifest checks at the join.

### Further reading

- [Apache Airflow — Core concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html)
- [Apache Airflow — DAG runs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)

---

<a id="ch-29-31"></a>

## 29.31–36  Airflow task instances, intervals and backfills

A task describes work. A task instance ties that work to a specific run and execution state. Recovery must target the intended business interval.

### How do operators and scheduling relate?

**Syllabus**  29.31  Tasks · 29.32  Operators · 29.33  Scheduling

An operator defines a kind of work such as calling a Python function. Instantiating it within a DAG creates a task. A sensor waits for a condition such as a completed file. Long waits can use rescheduling or deferral where supported to avoid occupying scarce workers.

For an interval-based daily timetable a scheduled run commonly becomes eligible after its data interval ends. The logical date identifies the interval under the timetable and can differ from wall-clock start. Use explicit interval boundaries and a trading calendar. Other schedules, including asset triggers, need their own event semantics.

**Interview follow-up**  Why avoid deriving the partition from today’s date?

A delayed retry or historical run would read the wrong data. Pass the intended interval and input version explicitly.

### How do you recover a failed period without creating duplicate outputs?

**Syllabus**  29.34  Retries · 29.35  Backfills · 29.36  Failed job investigation

Check run identity, upstream readiness, task logs, retry history, worker resources and whether any side effect already committed. Retry transient errors with a bounded delay. Quarantine invalid input. For a backfill choose exact intervals, reprocessing policy, concurrency and downstream publication controls. Catchup concerns scheduler-created missed intervals. Backfill deliberately requests historical processing.

Stage outputs by partition and version, compare with previous reports and authorize replacement explicitly. Review downstream consumers and suppress duplicate notifications by an idempotent publication key. Check final validation tasks and trigger rules, since a permissive leaf can obscure upstream trouble.

For a concrete rehearsal, label three partitions D1, D2 and D3. D1 is certified, D2 failed matching and D3 has not run. A failed-only backfill policy would not necessarily create the missing D3 run. Inspect the proposed run list before execution. Protect D1, process D2 with corrected inputs and explicitly schedule or include D3 as needed. Run one at a time if the match database is shared with live settlement.

**Interview follow-up**  Why cap concurrent backfill runs?

Historical queries can exhaust the same storage, worker pool or broker budget needed for current settlement. Reserve current-day capacity.

### Quick revision

Diagnose the correct task instance, verify committed effects and replay only the intended intervals.

### Solved practice

**Friday’s matching failed after publishing, and Monday’s job is due. What would you rerun?**

Hint — First inspect the publication ledger.

**Solution**  Confirm Friday’s output digest, row totals and consumer receipt. If publication succeeded, recover the missing status without reissuing it. Otherwise replay the exact partition with controls while reserving Monday’s capacity.

### Further reading

- [Apache Airflow — Core concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html)
- [Apache Airflow — DAG runs](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html)
- [Apache Airflow — Backfill](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html)

---

<a id="ch-29-37"></a>

## 29.37  Lab · Simulate a trading release gate

Continue the release case from Subject 28. This offline exercise makes no deployments. It checks whether the next bounded stage is eligible for consideration.

### How should a deployment gate respond to bad or missing evidence?

**Syllabus**  29.37  Trading application release pipeline simulation

The fictional policy requires approval and compatibility, zero unresolved orders, fresh matched cohorts and at least 500 submissions per group. Stable late rate must be at most 1%. The candidate must stay at or below 1% and no more than 0.3 percentage points above stable. These thresholds illustrate policy, not statistical proof.

**Practice file**  rollout.py

~~~python
"""Offline go/no-go exercise. No deployment, API calls or credentials."""
from dataclasses import dataclass

@dataclass(frozen=True)
class Sample:
    sent: int
    late: int
    unknown: int = 0
    matched: bool = True
    fresh: bool = True

def gate(control, candidate, compatible=True, approved=True):
    for row in (control, candidate):
        if not 0 <= row.late <= row.sent or not 0 <= row.unknown <= row.sent:
            raise ValueError("invalid count")
    if not compatible or not approved:
        return "BLOCK: prerequisite missing"
    if any(row.unknown for row in (control, candidate)):
        return "HOLD: reconcile outstanding orders"
    if not all(row.fresh and row.matched for row in (control, candidate)):
        return "HOLD: incomplete comparison"
    if min(control.sent, candidate.sent) < 500:
        return "HOLD: collect more evidence"
    base = control.late / control.sent
    rate = candidate.late / candidate.sent
    if base > .01:
        return "HOLD: baseline degraded"
    if rate > .01 or rate > base + .003:
        return "STOP: investigate candidate"
    return "PASS: next bounded stage only"

base = Sample(2400, 12)
cases = [
    (Sample(40, 0), "HOLD"),
    (Sample(600, 48), "STOP"),
    (Sample(600, 3, unknown=1), "HOLD"),
    (Sample(600, 3, fresh=False), "HOLD"),
    (Sample(600, 3), "PASS"),
]
for sample, expected in cases:
    decision = gate(base, sample)
    print(sample, decision)
    assert decision.startswith(expected)
assert gate(base, base, compatible=False).startswith("BLOCK")
assert gate(base, base, approved=False).startswith("BLOCK")
assert gate(Sample(600, 20), base).startswith("HOLD")
assert gate(base, Sample(1000, 9)).startswith("STOP")
~~~

Read the decisions in order. A tiny sample is held. The 8% candidate stops. Unknown orders and stale evidence each hold promotion. A comparable 0.5% candidate passes only the current gate. A real pipeline must also evaluate sustained windows, correlated failures, tail latency, rollback availability, clock quality and business sign-off.

**A failure-injection matrix**  Start with a passing candidate. Independently alter the artifact identity, remove approval, fail a smoke test and breach a business threshold. Each change should block its intended gate and report the cause. Retest multiple simultaneous failures. A successful rerun must still identify the exact approved artifact.

**Interview follow-up**  Why check the control itself?

Both versions can fail together during a dependency outage. A small relative difference cannot justify increasing exposure when the baseline is already unsafe.

### Quick revision

Evaluate prerequisites, invariant breaches, evidence quality and relative and absolute performance before expanding.

### Solved practice

**Stable has 12 late in 2,400. Candidate has 9 in 1,000. Decide.**

Hint — Compare both thresholds.

**Solution**  Stable is 0.5%. Candidate is 0.9%, below 1% but 0.4 percentage points worse. The difference exceeds 0.3 points. Stop and investigate.

**Candidate has no late responses in 40 orders. What do you do?**

Hint — A zero numerator says little without coverage.

**Solution**  Hold for more observations and representative market conditions. An independent serious safety breach would warrant immediate containment even before the volume threshold.

### Further reading

- [Google SRE — Canarying releases](https://sre.google/workbook/canarying-releases/)
- [Google SRE — Release engineering](https://sre.google/sre-book/release-engineering/)
- [Amazon Builders’ Library — Rollback safety](https://aws.amazon.com/builders-library/ensuring-rollback-safety-during-deployments/)

# Subject 30  /  Docker and Kubernetes

---

<a id="ch-30-01"></a>

## 30.01–06  What a container isolates

A containerized gateway still runs processes that need CPU, memory, file descriptors and network access. Identify the isolation boundary before diagnosing a failure.

### How do containers and virtual machines differ?

**Syllabus**  30.01  Virtual machines versus containers · 30.02  Container architecture

A typical virtual machine runs a guest kernel on virtual hardware supplied by a hypervisor. Linux containers normally share the host kernel but run isolated processes with their own filesystem view. This often reduces startup and packaging overhead. Kernel compatibility and isolation requirements can favor a VM. A Linux container on a desktop may itself run inside a Linux VM.

The Docker client sends requests to an engine that coordinates images, networking, storage and a runtime. The runtime constructs the execution environment and starts the configured process. When that main process exits the container stops unless restarted by policy.

**Interview follow-up**  Why might the same image behave differently on another machine?

CPU architecture, kernel capabilities, resource limits, mounts, network and runtime configuration all sit outside the image.

### What do namespaces and control groups do?

**Syllabus**  30.03  Linux namespaces · 30.04  Control groups

Linux namespaces scope visibility and identity. PID isolates process views, mount scopes filesystem mounts, network provides separate interfaces and routing, and user namespaces can map identities. Control groups account for and constrain resource use across processes, including CPU and memory. A PID namespace does not provide a CPU quota.

Use unprivileged users, reduced capabilities, minimal writable paths and appropriate isolation policy. Sharing a kernel means the security boundary differs from a separate guest kernel.

**Interview follow-up**  Why can a low system CPU graph coexist with slow container work?

A specific cgroup can hit its quota and be throttled while other host capacity stays idle. Check throttling and per-container usage.

### What is the relationship between an image and a container?

**Syllabus**  30.05  Docker images · 30.06  Containers

An image packages immutable content layers and execution configuration. Each container adds a writable layer and runtime settings. Two replicas can share image content and still have independent transient files, identities and limits. Removing the container removes its writable layer. Restarting the same container generally preserves that layer.

**Interview follow-up**  What belongs outside the image?

Runtime secrets, environment-specific endpoints and durable trading state. Inject configuration through controlled mechanisms and persist state separately.

### Quick revision

Differentiate packaged content, kernel isolation, resource enforcement and durable data.

### Solved practice

**Two instances share an image. Only one loses recent orders on replacement. What do you check?**

Hint — Locate the actual persistence path.

**Solution**  Compare mount destinations, volume identity and effective journal path. It may have written inside a disposable layer. Recover from authoritative records before enabling new traffic.

### Further reading

- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)

---

<a id="ch-30-07"></a>

## 30.07–10  Dockerfiles, layers and registry provenance

A deployable image should contain the minimum runtime dependencies and a reproducible connection to reviewed source.

### How would you build a small training image?

**Syllabus**  30.07  Dockerfile · 30.08  Image layers

A Dockerfile describes a base, build operations, copied files and runtime defaults. Filesystem-changing instructions usually contribute layers. Later changes do not remove sensitive bytes from earlier layers. Put stable dependency steps before frequently changed application copies to improve cache reuse.

~~~dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY rollout.py /app/rollout.py
USER 10001:10001
ENTRYPOINT ["python", "-B", "/app/rollout.py"]
~~~

Save beside the Subject 29 lab. The fixture runs its checks and exits. It is a batch process. Use an approved digest-pinned base for a controlled release. Multi-stage builds can leave compilers and temporary assets behind in the build stage.

**Interview follow-up**  Why prefer the JSON exec form?

The intended process receives signals directly without an extra shell interpreting the command. It still needs correct shutdown behaviour.

### What reaches the builder and registry?

**Syllabus**  30.09  Build context · 30.10  Registries

The build context defines which local files are available to the builder. Use a dedicated folder and .dockerignore to exclude credentials, data exports and unnecessary history. COPY sources refer to the context. Build secrets need an appropriate temporary mount instead of build arguments or copied files.

~~~bash
docker build -t tradeprep-gate:demo .
docker run --rm --network none tradeprep-gate:demo
~~~

A registry stores and distributes manifests and layers. A tag can move. A digest identifies specific content. For multi-platform releases verify the referenced platform and runtime image identity. Restrict push privileges and retain tested rollback versions.

**Registries and image identity**  A tag such as release can move to a new image. Resolve the deployed digest and compare it with the tested build and target platform. Two nodes can run different content under the same mutable tag. Preserve the previous compatible digest and the associated runtime configuration for recovery.

**Interview follow-up**  Why might a cached build hide a dependency change?

The cache key may not reflect remote repository updates. Pin inputs and deliberately rebuild and retest when updating them.

### Quick revision

Minimize the build context, isolate build secrets and promote an identified artifact.

### Solved practice

**The sample exits with status 0 and disappears. Is that a crash?**

Hint — Read the command and container lifecycle.

**Solution**  No. The assertions completed and --rm removes the finished container. A long-running service controller would restart this finite task. Use a Job model for such work.

### Further reading

- [Docker — Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)
- [GitHub — Secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use)

---

<a id="ch-30-11"></a>

## 30.11–16  Volumes, connectivity and runtime configuration

Map the path a byte takes, whether it is a journal entry written to disk or a request crossing a published port.

### When do you use a volume or a bind mount?

**Syllabus**  30.11  Volumes · 30.12  Bind mounts

A Docker volume is managed independently of an individual container and can persist through replacement. A bind mount exposes a particular host path, which suits a controlled development fixture or read-only configuration. Bind mounts couple the service to host layout and permissions and may allow host writes. Prefer the least writable scope.

A mount hides underlying image files at its destination. A fresh named volume may be initialized from existing image content under default Docker behaviour. Neither mechanism guarantees a consistent backup or protects against an application deleting data.

**Interview follow-up**  Why might a previously visible configuration vanish?

A mount over the directory masks the image content. Compare source, destination, file ownership and actual loaded configuration.

### How do you trace a port mapping?

**Syllabus**  30.13  Container networking · 30.14  Port mapping

On a user-defined bridge, containers can reach peers by network name and container port. Each normally has its own loopback. Publishing 127.0.0.1:8080:8000 maps a host-local port to container port 8000. The service must bind an address reachable through that path. EXPOSE documents a port and does not publish it.

**Host request**  127.0.0.1 port 8080 → Published forwarding → Container interface port 8000 → Application listener

**Interview follow-up**  Why avoid publishing every database port?

Peers on a private network can use internal addressing. Publishing enlarges exposure and may violate access policy.

### How do environment variables and logs affect support?

**Syllabus**  30.15  Environment variables · 30.16  Container logs

Runtime variables can override image defaults at process creation. Updating a host file or shell does not retroactively change an existing process environment. Check effective nonsecret settings and configuration precedence. Applications normally emit operational records to stdout and stderr. Docker’s logging driver determines collection, retention and local availability.

~~~bash
docker logs --since 10m --tail 100 demo-api
docker port demo-api
~~~

**Interview follow-up**  Why might docker logs miss the error?

The app may write to a private file, use a remote driver without local reads or have rotated records. Inspect the configured sink and event time.

### Quick revision

Check persistence, effective configuration, listener binding and logging destination independently.

### Solved practice

**The API container calls localhost:5432 but PostgreSQL runs in another Compose service called db. What changes?**

Hint — Loopback belongs to the calling network namespace.

**Solution**  Use db and the database’s internal port on the shared network. Verify DNS, listener, access policy and readiness. External host publication is unnecessary for this path.

### Further reading

- [Docker — Storage](https://docs.docker.com/engine/storage/)
- [Docker — Publishing ports](https://docs.docker.com/engine/network/port-publishing/)
- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)

---

<a id="ch-30-17"></a>

## 30.17–19  Resource limits and Compose troubleshooting

A repeatable local stack helps distinguish image problems from resource and dependency failures.

### How would you model a bounded batch service?

**Syllabus**  30.17  Resource limits · 30.18  Docker Compose

CPU quotas cap scheduled compute time and can add latency. Memory limits can cause reclaim or termination under pressure. Include interpreter or native overhead, buffers and burst allocations in the budget. Observe usage and throttling during representative load before selecting limits.

~~~yaml
services:
  gate:
    build: .
    network_mode: none
    read_only: true
    mem_limit: 128m
    cpus: 0.50
    restart: "no"
~~~

Save as compose.yaml alongside the prior Dockerfile and rollout.py in a private directory. Compose describes services, networks and volumes as a project. Validate resolved configuration locally, build and run this finite job. In a multi-service stack, dependency startup order alone does not guarantee readiness. Use bounded retries and appropriate health conditions.

~~~bash
docker compose config --quiet
docker compose build gate
docker compose run --rm gate
~~~

**Container capacity**  A service may be CPU-throttled while its node still has idle time. Compare the container’s quota, throttled periods, request latency and queue age under fixed load. A memory-limit termination follows a different path. Check termination reason, recent usage and prior logs before raising a limit or increasing replicas.

**Interview follow-up**  Why choose no restart here?

The demonstration is supposed to finish. Restarting after successful completion would repeat the work and hide its lifecycle.

### Where do you begin on an unexpected exit?

**Syllabus**  30.19  Container troubleshooting

Preserve container identity, exit reason, restart count and a bounded log interval. Compare actual image, entrypoint, user, filesystem and environment to the working instance. Inspect memory events and dependency failures. Avoid dumping all configuration into a ticket because it may expose secrets.

~~~bash
docker ps -a
docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' demo-api
docker stats --no-stream demo-api
~~~

Stats are most useful while the container is running. Historical metrics and host events are needed after exit.

**Interview follow-up**  Why might a read-only image fail at startup?

The program may write a PID, cache or temporary file. Identify the required path and provision restricted temporary storage rather than granting broad write access.

### Quick revision

Declare lifecycle and resource intent, then compare actual state against it.

### Solved practice

**The container exits 137, OOMKilled is false and the deployment system terminated it after 30 seconds. What next?**

Hint — Check termination timing and signal handling.

**Solution**  Investigate grace-period expiry, shutdown handlers and stuck drains. Verify host evidence too. Raising the memory limit without evidence may miss the actual forced stop.

### Further reading

- [Docker — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker — Compose overview](https://docs.docker.com/compose/)
- [Docker — Engine architecture](https://docs.docker.com/get-started/docker-overview/)

---

<a id="ch-30-20"></a>

## 30.20–25  Kubernetes reconciliation from API to Pod

Kubernetes controllers continually compare desired state with observations. A successful API write means the request was accepted, while scheduling and readiness still have to happen.

### How do the control plane and worker nodes interact?

**Syllabus**  30.20  Kubernetes architecture · 30.21  Control plane · 30.22  Worker nodes

The API server authenticates, authorizes and admits operations. Cluster state is persisted in etcd. Controllers reconcile resources and the scheduler selects a suitable node for an unscheduled Pod. The kubelet on that node works with the container runtime and networking and storage integrations to realize the Pod and report status.

**Desired state**  API server → Deployment controller → ReplicaSet controller → Unscheduled Pod → Scheduler → Kubelet and runtime

A control-plane outage may leave existing workloads running, yet impede scheduling, repair or updates. Check current serving health independently from management access.

**Controller reconciliation**  A Deployment describes a desired revision. A ReplicaSet maintains the requested Pods, the scheduler assigns an eligible node and the kubelet drives local container state. If the Pod never receives a node, inspect scheduling events. If assigned but unavailable, investigate image pull, startup, mounts and readiness at that node.

**Interview follow-up**  Which component starts the container?

The node kubelet requests it through the configured runtime. The scheduler chooses placement.

### Why do Deployments create ReplicaSets?

**Syllabus**  30.23  Pods · 30.24  Deployments · 30.25  ReplicaSets

A Pod groups containers sharing networking and optionally volumes. Its IP and UID can change on replacement. A ReplicaSet maintains the desired number of matching Pods. A Deployment manages ReplicaSets and revision transitions when the Pod template changes.

A container restart within one Pod differs from a replacement Pod with a new UID. Both can lose process state. Editing a managed Pod directly is temporary. Change the owning template through the reviewed deployment path and observe rollout conditions.

**Interview follow-up**  Why can three desired replicas coexist with only one ready endpoint?

Other Pods may be pending, unable to start or failing readiness. Check desired, current, updated, available and ready counts plus endpoint selection.

### Quick revision

Follow resource ownership and compare desired, scheduled, running, ready and serving state.

### Solved practice

**You see two ReplicaSets after an upgrade. Is that unexpected?**

Hint — Inspect template revisions and counts.

**Solution**  A rollout may run old and new replicas concurrently and retain a zero-scale prior revision afterward. Verify the Deployment owner, readiness and progression before intervening.

### Further reading

- [Kubernetes — Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

---

<a id="ch-30-26"></a>

## 30.26–30  Services, Ingress, configuration and access

Trace a client request through discovery, routing and the application listener. A reachable cluster address does not guarantee a usable backend.

### How does a Service find a Pod?

**Syllabus**  30.26  Services · 30.27  Ingress

A typical selector-based Service provides stable discovery and a virtual address. A controller maintains EndpointSlices for matching backends. A network data plane directs traffic to eligible endpoints. The Service port is what clients target. The targetPort identifies the Pod listener. Readiness normally controls eligibility.

Ingress describes external HTTP or HTTPS routing by host and path and requires a controller implementation. Check class, host, path, TLS and backend Service. A raw persistent FIX connection needs a suitable transport-level design. HTTP Ingress rules alone do not provide that.

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: adapter
  namespace: training
spec:
  selector:
    app: adapter
  ports:
    - name: http
      port: 80
      targetPort: 8080
~~~

This internal Service assumes an HTTP listener for a training adapter. A Pod labeled app=router would not match. A correctly labeled Pod listening only on loopback would still be unreachable through its Pod IP. Confirm both selection and application binding before modifying the Service.

**Interview follow-up**  The Service has no ready addresses. Where do you look?

Compare namespace, label selector, Pod labels, readiness and EndpointSlice conditions before diagnosing external routing.

### How do you deliver configuration without exposing credentials?

**Syllabus**  30.28  ConfigMaps · 30.29  Secrets · 30.30  Namespaces

ConfigMaps carry nonconfidential settings. Secrets hold sensitive material. Base64 representation provides no confidentiality. Restrict API and workload access, use appropriate encryption at rest, mount only into required containers and avoid logging complete objects. Keep versioned nonsecret identifiers for comparison.

Namespaces scope names and many policy objects. They do not automatically isolate network traffic or guarantee tenant security. Combine access rules, network controls and quotas. Environment-based configuration usually requires replacement to pick up changes. Projected volumes can update after propagation, but the application must reload them and subPath mounts do not receive those updates.

**Interview follow-up**  Why can two Pods in one rollout load different settings?

They may start on different sides of a mutable configuration update. Pin configuration versions or trigger a deliberate rollout and compare effective fingerprints.

### Quick revision

Check selectors and actual listeners, then verify configuration delivery and the boundary enforcing access.

### Solved practice

**A Service exposes 443 with targetPort 8443. The application listens on 9443. What should change?**

Hint — Identify the endpoint that actually serves traffic.

**Solution**  Correct the reviewed targetPort or restore the intended listener. Check TLS termination, health probes and policy for the same port, then verify the client path.

### Further reading

- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes — Cluster architecture](https://kubernetes.io/docs/concepts/architecture/)

---

<a id="ch-30-31"></a>

## 30.31–34  Picking a controller and a persistence model

Choose a controller by identity and completion semantics. Adding persistent storage does not automatically make a service safe to fail over.

### When do StatefulSets and DaemonSets fit?

**Syllabus**  30.31  StatefulSets · 30.32  DaemonSets

A StatefulSet provides stable ordinal identities, network names with appropriate service configuration and per-Pod storage claims when configured. It is useful when replicas have distinct state or membership. The application still owns replication, data correctness and leader election.

A DaemonSet maintains a Pod on each eligible node, such as a log collector or network agent. Eligibility depends on node selection and scheduling constraints. It scales with eligible nodes rather than a desired service replica count.

**Interview follow-up**  Does StatefulSet identity guarantee a single broker session?

No. Storage and stable names cannot rule out a partitioned old process. Enforce exclusive ownership and reconcile before takeover.

### How do Jobs and CronJobs differ from Deployments?

**Syllabus**  30.33  Jobs and CronJobs

A Job manages work to completion and can retry failures subject to policy. A CronJob creates Jobs on a schedule. Specify time zone, late-start policy and concurrency behaviour. Duplicate or missed scheduling is possible, so give a settlement job an idempotent business-date key and durable publication record. Preventing overlap alone does not eliminate duplicate effects.

**Interview follow-up**  Which controller suits the release simulation?

A Job. It should finish after evaluating the sample. A Deployment would try to keep the main process running.

### How does a workload acquire persistent storage?

**Syllabus**  30.34  Persistent volumes

A PersistentVolume represents cluster storage. A PersistentVolumeClaim requests capacity, access mode and class. A StorageClass can enable dynamic provisioning. Binding and topology can constrain scheduling. Check access mode, reclaim policy, storage location and tested backups before replacing workloads.

**Interview follow-up**  Why might a claim be Pending?

No matching volume, an unavailable provisioner, quota limits or a policy waiting for a consumer’s scheduling decision. Inspect claim and Pod events together.

### Quick revision

Use stable identity, node coverage or completion controllers according to workload semantics. Test persistence separately.

### Solved practice

**A nightly export times out after publishing. CronJob starts a retry. How do you prevent duplicate distribution?**

Hint — Make business publication idempotent.

**Solution**  Check the business date, source version, recipient and output digest in the publication ledger. Confirm prior delivery or recover status instead of issuing another file automatically.

### Further reading

- [Kubernetes — Workload controllers](https://kubernetes.io/docs/concepts/workloads/controllers/)
- [Kubernetes — Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes — CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)

---

<a id="ch-30-35"></a>

## 30.35–39  Scheduling, probes and autoscaling

A Pod can be scheduled, running, unready and throttled at the same time. Interpret each state independently.

### How do requests and limits change behaviour?

**Syllabus**  30.35  Resource requests and limits

The scheduler considers resource requests against allocatable capacity and other constraints. CPU 500m means half a CPU unit. Memory 256Mi uses binary mebibytes. CPU limits can cause throttling. Memory limits are enforced reactively and can result in an OOM kill. Requests influence placement and resource allocation under contention.

Two 600Mi requests do not fit on a node with only 1Gi of remaining schedulable memory even if observed use is low. Account for other containers, effective initialization requirements and overhead.

**Interview follow-up**  Why not reduce requests just to clear Pending?

Understating real demand can concentrate workloads and induce contention or eviction. Measure demand and provide capacity or change placement safely.

### What should readiness, liveness and startup probes test?

**Syllabus**  30.36  Readiness probes · 30.37  Liveness probes · 30.38  Startup probes

Readiness asks whether the Pod can serve intended traffic. Failure normally removes it from regular Service endpoint selection. Liveness detects local failure requiring restart. A startup probe protects slow initialization by delaying the other probes until it succeeds. Persistent startup failure can restart the container.

~~~yaml
startupProbe:
  httpGet: {path: /started, port: 8080}
  periodSeconds: 5
  failureThreshold: 24
readinessProbe:
  httpGet: {path: /ready, port: 8080}
  periodSeconds: 5
livenessProbe:
  httpGet: {path: /live, port: 8080}
  periodSeconds: 10
~~~

This container-spec fragment gives roughly two minutes of startup tolerance. Include timeout and scheduling effects in testing. Keep liveness independent of a shared broker outage to avoid synchronized restarts.

**Interview follow-up**  Does readiness failure terminate existing TCP sessions?

No automatic application-level drain is guaranteed. Handle persistent sessions explicitly and validate proxy and client behaviour.

### How does horizontal autoscaling choose a target?

**Syllabus**  30.39  Autoscaling

A simplified Horizontal Pod Autoscaler calculation is ceiling(current replicas × observed metric ÷ target). With four replicas at 90% CPU utilization relative to requests and a 60% target, the raw recommendation is six. The controller also accounts for missing samples, readiness, tolerance, stabilization and configured limits.

**Interview follow-up**  Why can CPU autoscaling miss a growing backlog?

I/O-bound workers may wait with low CPU. Consider a suitable queue metric, processing parallelism, downstream limits and pre-scaling for predictable opens.

### Quick revision

Requests guide placement, limits constrain use, probes control eligibility or restarts and autoscaling changes desired replicas.

### Solved practice

**Four replicas request 500m each and consume 300m each. At a target of 60%, what is the raw recommendation?**

Hint — Utilization is relative to the request.

**Solution**  300 divided by 500 is 60%. The simplified recommendation is four. Changing requests changes that ratio even if actual usage stays fixed.

### Further reading

- [Kubernetes — Container resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Container probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
- [Kubernetes — Horizontal autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)

---

<a id="ch-30-40"></a>

## 30.40–44  Rolling releases and read-only investigation

Capture the revision and timeline before a failing Pod disappears. The previous container log is useful only while retained.

### How do you decide whether to undo a rollout?

**Syllabus**  30.40  Rolling updates · 30.41  Rollback

A rolling Deployment scales new and old ReplicaSets under maxSurge and maxUnavailable limits. Four desired replicas, maxSurge 1 and maxUnavailable 0 allow one additional active candidate while targeting four available. If it cannot schedule or become ready, progress can stall. Terminating Pods may consume resources beyond that simple count.

Check progress conditions, updated replicas, actual ready endpoints and business outcomes. A progress deadline failure does not itself guarantee automatic rollback. Under authorized change control restore the chosen compatible template revision. A Deployment rollback does not reverse external schema changes, mutable configuration or business effects.

**Interview follow-up**  Why can rollback to a prior template reproduce the fault?

The old template may reference the same changed ConfigMap or mutable image tag. Compare effective runtime inputs.

### Which kubectl evidence would you collect?

**Syllabus**  30.42  kubectl · 30.43  Pod logs · 30.44  Kubernetes events

Confirm approved context and namespace. Identify owner and image, inspect status and events, then capture current and previous logs from the correct container. Commands below are read-only examples for a fictional namespace. Limit access and redact outputs.

~~~bash
kubectl config current-context
kubectl -n training get deploy,rs,pods -o wide
kubectl -n training rollout history deployment/adapter
kubectl -n training describe pod adapter-new
kubectl -n training logs adapter-new -c api --since=10m --tail=100 --timestamps
kubectl -n training logs adapter-new -c api --previous --tail=100
kubectl -n training get events --sort-by=.metadata.creationTimestamp
kubectl -n training get endpointslices -l kubernetes.io/service-name=adapter
~~~

Events are retained for a limited time and may aggregate repeated occurrences. Creation order is not a complete incident timeline. Preserve central logs and Deployment and Pod UIDs.

**Interview follow-up**  Why might previous logs be absent?

That container may never have started, the Pod may have been replaced or logs may have rotated. Check waiting reasons, events and centralized storage.

### Quick revision

Relate actual revisions, capacity, readiness and service outcomes before choosing a recovery action.

### Solved practice

**Desired four, available four, updated one, new readiness failing. Is the update complete?**

Hint — Old replicas can keep availability green.

**Solution**  No. Check ReplicaSet composition, candidate events and readiness details. Hold expansion while verifying old capacity and investigating the candidate.

**A four-replica service permits one unavailable Pod. Each handles 400 requests/s. Can it safely carry 1,300 requests/s during the rollout?**

Hint — Compare peak demand with minimum ready capacity.

**Solution**  Three remaining Pods sustain only 1,200/s in this simplified model. Backlog grows by 100/s. Increase tested headroom or delay the rollout, including time for warmup and connection migration.

### Five-stage interview · A Kubernetes rollout stalls at three replicas

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. Three replicas are desired and all existing Pods are Running. Why is a deployment stuck?

Check desired, updated, ready and available counts by revision. Running is a lifecycle phase. Readiness, minimum ready time and scheduling determine whether the controller can progress. A Service can still depend entirely on the previous revision.

#### 2. With maxUnavailable zero and maxSurge one, how many slots are needed?

The rollout can attempt a fourth Pod before retiring a healthy old one. With capacity for three and no scheduling headroom, the surge may stay Pending. Check requests, quotas, node selectors and placement constraints before changing strategy.

#### 3. Which read-only commands distinguish resource pressure from a probe failure?

In the authorized namespace inspect kubectl get deploy,rs,pods, then kubectl describe pod NAME. For a started container inspect bounded recent logs and the previous instance where available. Compare scheduling events with probe failures and ready endpoint membership.

#### 4. The readiness probe fails because a downstream database is unavailable. Should liveness use the same test?

A common dependency failure could trigger a restart storm without restoring service. Use readiness to control suitable traffic, startup checks for initialization and liveness for local faults a restart can actually repair. Check how existing long-lived connections drain.

#### 5. Should you relax maxUnavailable to finish?

Estimate capacity after one old Pod leaves, including peak load, session ownership and recovery deadlines. Add authorized headroom or postpone if the remaining capacity is unsafe. A rollback also needs compatible configuration, schema and order-state recovery.

### Further reading

- [Kubernetes — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes — kubectl reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Kubernetes — Debugging applications](https://kubernetes.io/docs/tasks/debug/debug-application/)

---

<a id="ch-30-45"></a>

## 30.45–50  Case study · A Running Pod that cannot serve orders

The control plane reports a Running adapter Pod. Only one old instance is eligible for traffic. Inspect current and previous container states independently.

### How do CrashLoopBackOff and ImagePullBackOff differ?

**Syllabus**  30.45  CrashLoopBackOff · 30.46  ImagePullBackOff

CrashLoopBackOff describes delayed restart attempts after repeated container failures. Examine the last termination reason, exit code, times, prior logs, signal, startup checks and configuration. The current waiting state does not explain the original exit.

ImagePullBackOff indicates image acquisition failed and retries are delayed. Check pull events, repository and digest, platform support, authorized registry credentials and reachability from the node. There may be no application log because no process started.

**Interview follow-up**  Why avoid deleting the Pod first?

It can discard local evidence and reproduce the same template failure under a new identity.

### How do you investigate OOMKilled and Pending?

**Syllabus**  30.47  OOMKilled · 30.48  Pending pods

For OOMKilled compare cgroup and host evidence, limits, peak usage, buffer growth, worker count and changes in workload. Distinguish transient bursts, a leak and node pressure. An exit code alone is weaker than the recorded reason. Increasing limits needs actual node headroom and a tested budget.

Pending includes unscheduled Pods and some waiting setup states. Check PodScheduled and events for insufficient requested resources, affinity, taints, volume binding or image pull. A scheduled container waiting for an image needs different action from a Pod with no eligible node.

**Interview follow-up**  What if metrics never reached the memory limit?

A short spike may fall between scrapes. Compare termination events, higher-resolution samples and allocation evidence.

### How would you restore a Service with one usable backend?

**Syllabus**  30.49  Service connectivity failures · 30.50  Containerized application support case study

Trace DNS, Service port, selector, EndpointSlices, Pod readiness, target port, listener binding and applicable network policies from the authorized client path. Check Ingress routing separately. Compare candidate and stable traffic, protect cancellation capacity and freeze expansion while accounting for unconfirmed orders.

**Practice file**  pod-review.py

~~~python
"""Inspect fictional Kubernetes status fragments offline. No cluster access."""
pods = [
    {"metadata":{"name":"adapter-old","labels":{"app":"adapter"}},
     "status":{"phase":"Running","containerStatuses":[
         {"ready":True,"state":{"running":{}},"restartCount":0}]}},
    {"metadata":{"name":"adapter-new","labels":{"app":"adapter"}},
     "status":{"phase":"Running","containerStatuses":[
         {"ready":False,"state":{"waiting":{"reason":"CrashLoopBackOff"}},
          "lastState":{"terminated":{"reason":"OOMKilled","exitCode":137}},
          "restartCount":6}]}},
    {"metadata":{"name":"adapter-extra","labels":{"app":"adapter"}},
     "status":{"phase":"Pending","conditions":[
         {"type":"PodScheduled","status":"False","reason":"Unschedulable",
          "message":"Insufficient memory"}]}},
    {"metadata":{"name":"report","labels":{"app":"report"}},
     "status":{"phase":"Pending","containerStatuses":[
         {"ready":False,"state":{"waiting":{"reason":"ImagePullBackOff"}}}]}}
]

def inspect(pod):
    status = pod["status"]
    # This fixture has one regular container per Pod.
    item = status.get("containerStatuses", [{}])[0]
    current = item.get("state", {}).get("waiting", {}).get("reason")
    previous = item.get("lastState", {}).get("terminated", {}).get("reason")
    blocked = next((c.get("message") for c in status.get("conditions", [])
                    if c["type"] == "PodScheduled" and c["status"] == "False"), None)
    return (pod["metadata"]["name"], current or blocked or status["phase"],
            previous, item.get("ready", False))

for pod in pods:
    print(inspect(pod))
ready = [p["metadata"]["name"] for p in pods
         if p["metadata"]["labels"]["app"] == "adapter" and inspect(p)[3]]
assert ready == ["adapter-old"]
assert inspect(pods[1])[1:3] == ("CrashLoopBackOff", "OOMKilled")
print("Ready adapter candidates in this simplified fixture", ready)
~~~

This offline fixture recognizes four distinct states. The new adapter is backing off after OOM termination. An extra Pod cannot schedule for memory. A separate report image cannot be pulled. Only adapter-old is a ready candidate by this simplified check. Real routing also depends on Pod conditions, readiness gates, termination and EndpointSlices.

**Interview follow-up**  Why is adding replicas an incomplete response?

An unschedulable replica contributes no capacity. More candidates with the same memory profile can worsen pressure. Restore tested capacity and identify the cause before expanding.

### Quick revision

Read Pod conditions, current wait, prior termination, placement and endpoint eligibility as separate evidence.

### Solved practice

**The old adapter sustains 800/s, current arrivals are 950/s and a queue holds 9,000 remaining slots. How long before saturation?**

Hint — Assume constant rates and no other departures.

**Solution**  Backlog grows by 150/s. Remaining space lasts 60 seconds. Activate the approved capacity or admission response immediately. Prioritize cancels and reconcile outstanding orders.

**The report image now pulls successfully but adapter traffic still fails. What has been resolved?**

Hint — Separate unrelated resources.

**Solution**  Only the report workload’s image issue. Recheck the adapter’s memory termination, scheduling and actual ready endpoints. Verify business responses and backlog before closing its incident.

### Further reading

- [Kubernetes — Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes — Debugging applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Kubernetes — Container resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes — Services](https://kubernetes.io/docs/concepts/services-networking/service/)

---

<a id="release-incident"></a>

## Mock interview • The opening release

This is a fictional incident. Read the evidence and question first. State what you know, what is uncertain, your decision and the next validation. Each round builds on prior evidence.

### Round 1  /  GDB and Core Dump Analysis

At 13:30:02 UTC the opening burst reaches version B of a C++ route adapter. One candidate aborts. The supervisor starts a replacement. The desk reports delayed cancellation responses. The last line says “remaining quantity below zero.”

#### Scenario • What can you establish from the abort and what do you preserve?

The invariant failed at an observed point. An abort is compatible with a deliberate guard, but I would verify the termination signal and the initiating frame. I would preserve the crash timestamp, exact image and module build IDs, restricted core reference, redacted assertion and the scoped order trail. I would locate the first application caller and compare cumulative and incremental quantities with persisted input. In parallel I would have the service owner contain the affected path and protect cancellation access.

**Follow-up**  Would you attach to the remaining session owner?

Only with explicit operational approval and a verified safe pause. I prefer offline evidence because stopping the only remaining owner can trigger timeouts or a second failover.

### Round 2  /  Production and Application Support

At 13:30:25 the route has 24 unresolved cancellations. Stable version A still serves other routes. A colleague wants to restart all remaining B instances and resubmit the cancels.

#### Scenario • What instructions do you give the shift?

Hold new affected submissions under the runbook. Preserve a verified cancellation path and ask the desk and broker to establish external order status using the original references. Assign a named owner to the 24 cases. Avoid broad restarts or fresh cancel identities until journal durability, writer ownership, partner state and fallback capacity are understood. Announce the confirmed scope and next update time. Start an explicit handover record now.

**Follow-up**  What changes if one request remains unknown after the service recovers?

Keep that exposure tracked with an owner and escalation deadline. Service recovery does not determine the last order’s status. Obtain independent evidence before releasing the associated risk reservation.

### Round 3  /  Incident, Problem and Change Management

At 13:31 the desk has no confirmed electronic cancellation path for Route B. The broker offers an approved voice procedure. The trading-hours change freeze is active.

#### Scenario • How do you organize the response and authorize intervention?

Apply the local major-incident matrix. I would treat lost cancellation control as critical pending confirmation, assign a commander, scribe, technical lead, communications owner and desk validator, and activate the authenticated contingency procedure. Record original order references to avoid overlapping instructions. Use the named emergency change authority for a bounded intervention with observed baseline, exit criteria, backout and an independent observer. Give stakeholders a timed update without guessing the cause.

**Follow-up**  What must the post-incident review contain?

The impact interval, decisions and evidence available then, technical trigger, contributing factors, recovery delays and corrective work with owners, deadlines and tests. Verify actual exposure and reconcile verbal instructions as well as electronic ones.

### Round 4  /  Monitoring and Observability

At 13:32 the dashboard reports completed-response p95 of 42 ms. Of 600 eligible B submissions past their deadline, 576 have an on-time definitive reply and 24 have no recorded reply. The control has 2,388 timely replies out of 2,400.

#### Scenario • Which measure changes your decision to expand the release?

B achieves 96% timely responses, against 99.5% on the control. Its bad fraction is 4% versus 0.5%, eight times higher. The p95 omits unfinished requests and cannot certify the path. I would stop expansion, page on unresolved cancellation age and compare matched route cohorts with independent broker evidence. I would check that the metrics are fresh and the definitions align before attributing the difference to code.

**Follow-up**  How would you prevent a deceptively green percentile chart?

Display eligible traffic, overdue count, oldest unresolved age and on-time fraction next to completed percentiles. Alarm separately on missing telemetry and ensure the overdue detector still runs if the consumer stops.

### Round 5  /  Log Analysis and Troubleshooting

For order Q8 the broker confirms one 60-share partial execution on an original 100-share order. Two local records show the same scoped ExecID and cumulative quantity 60, one marked as replay. A later line reports remaining quantity −20. The broker confirms the other 40 were cancelled.

#### Scenario • What explains the negative value and how would you test it?

Subtracting 60 twice from 100 gives −20. That supports a double-application hypothesis but duplicate log lines alone do not prove a duplicate posting. I would compare sequence, replay metadata, correction references, normalized payloads and the committed execution journal. Reproduce the pair against versions A and B, checking whether one execution contributes exactly 60 and the cancelled remainder leaves no working quantity. Reconcile any persisted side effects independently.

**Follow-up**  Why is simply taking the largest cumulative quantity insufficient?

A legitimate bust or correction can reduce cumulative filled quantity. Use documented event identity, version ordering and explicit correction semantics.

### Round 6  /  Application Architecture and System Design

The candidate posts the fill in one transaction, then marks its input as processed in another. A worker can exit between them. The team proposes committing the queue offset first.

#### Scenario • Where would you place the durable processing boundary?

Committing progress first could lose an execution if the worker dies before posting. Enforce a scoped event identity and commit the processed-event record, position delta and any required outbox intent together. Advance input progress only after that transaction commits. On redelivery verify payload equality and return the existing result. Quarantine conflicting versions. External effects still require idempotent consumers or explicit reconciliation.

**Follow-up**  Which failure test would establish the improvement?

Stop the worker after commit and before acknowledgement. Restart and replay the identical event. Check for one position change, a recorded replay, consistent progress and no second economic effect. Repeat with changed content to verify conflict handling.

### Round 7  /  Git and GitHub

The release tag points to a commit that introduced the split transaction. The previous artifact remains in the registry. A developer offers to move the published tag and force-update the shared branch.

#### Scenario • How would you preserve provenance while preparing recovery?

Keep the original tag and shared history. Verify the deployed digest, source revision, configuration and schema. Prepare a reviewed revert or minimal backport on the supported release line with the failing replay test. Independently determine whether the previous artifact can read the current state. Use the approved deployment process for recovery and track the equivalent fix in the main line.

**Follow-up**  Why can a clean Git revert leave incorrect positions?

It changes future source. Existing ledger entries and external orders remain. Resolve discrepancies through an authorized, auditable reconciliation or correction workflow.

### Round 8  /  SDLC and Release Management

At 13:38 the broker confirms 21 cancellations and 3 completed orders among the 24 unresolved requests. The old artifact is compatible. The emergency authorization expires at 13:55. Backout needs 8 minutes, validation 5 and contingency 3.

#### Scenario • How much decision time is left and what would you verify?

The latest planned start is 13:39, leaving one minute. I would confirm authority, artifact identity, prior rehearsal, configuration compatibility, exclusive ownership and adequate capacity. Independently reconcile the 21 cancelled orders and three completions, including partial fills before cancellation, against positions and desk records. If prerequisites cannot be met in time, preserve containment and invoke the authorized extension or alternate plan.

**Follow-up**  Why are matching order counts insufficient?

Order counts do not validate side, filled quantity, correction history, price or account. Reconcile economic effects and remaining working quantity per order.

### Round 9  /  DevOps and CI/CD

After controlled recovery the pipeline team tests a proposed repair. The control has 12 late replies in 2,400. The candidate has 0 late in 40. Policy requires 500 observations per cohort, fresh matched traffic and no unresolved orders.

#### Scenario • What result should the next promotion gate return?

Hold for more evidence. Forty observations cannot satisfy the specified minimum. Verify that the cohort includes replay, reconnect, partial fills and peak concurrency. Bind the result to the immutable artifact, keep approval separate and block automatic promotion if the metrics stream goes stale. A severe invariant violation can stop the trial before the minimum sample.

**Follow-up**  Later the candidate has 9 late out of 1,000. Policy allows at most 1% and at most 0.3 percentage points above control. What now?

Stop expansion. The candidate is at 0.9% versus 0.5%. The 0.4 percentage point increase exceeds the relative-to-control allowance even though the absolute ceiling is met.

### Round 10  /  Docker and Kubernetes

A later corrected build passes the application tests. In rehearsal a new Pod is Running but not ready. Its current wait is CrashLoopBackOff and the previous termination says OOMKilled. Another replica is Pending with insufficient memory. Old replicas still answer.

#### Scenario • What is your final readiness recommendation?

Hold the rollout. Preserve current and previous logs, events, image, limits, memory high-water marks and the scheduling constraints. Compare replay buffer growth and concurrency against the stable build. Check actual ready EndpointSlices and remaining capacity. Correct measured demand or capacity in rehearsal, then repeat the opening burst with a node unavailable. Require a stable observation window, reconciled outstanding orders, a working cancel path, desk acceptance and a tested rollback before expansion.

**Follow-up**  Does this prove the original C++ abort was an out-of-memory event?

No. These are separate builds and observed failure modes. Keep the original assertion investigation distinct from the later memory-pressure evidence and link them only if a reproducible mechanism establishes causation.
