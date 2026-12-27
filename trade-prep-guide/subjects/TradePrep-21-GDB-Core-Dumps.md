# TradePrep  /  GDB and Core Dump Analysis

Subject 21  •  11 lessons  •  26 December 2026

Related syllabus entries share a lesson. Each interview question is followed by a model answer and a follow-up. Subject 29 uses 29.01 to 29.37 in the order of the original unnumbered list. The three practical lists have their own chapters. All examples use fictional data. Run training code in isolation. Commands and decision thresholds are illustrative and require local validation.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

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

### Mock interview • The opening release

At 13:30:02 UTC the opening burst reaches version B of a C++ route adapter. One candidate aborts. The supervisor starts a replacement. The desk reports delayed cancellation responses. The last line says “remaining quantity below zero.”

#### Scenario • What can you establish from the abort and what do you preserve?

The invariant failed at an observed point. An abort is compatible with a deliberate guard, but I would verify the termination signal and the initiating frame. I would preserve the crash timestamp, exact image and module build IDs, restricted core reference, redacted assertion and the scoped order trail. I would locate the first application caller and compare cumulative and incremental quantities with persisted input. In parallel I would have the service owner contain the affected path and protect cancellation access.

**Follow-up**  Would you attach to the remaining session owner?

Only with explicit operational approval and a verified safe pause. I prefer offline evidence because stopping the only remaining owner can trigger timeouts or a second failover.
