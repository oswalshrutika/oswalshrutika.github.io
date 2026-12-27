# TradePrep  /  Operating Systems

Subject 12  •  8 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [12.01–05  Kernel boundaries, system calls and interrupts](#ch-12-01)

- [12.06–12  Tasks, context switches and scheduling policy](#ch-12-06)

- [12.13–18  Shared state and synchronization](#ch-12-13)

- [12.19–21  Deadlock, starvation and livelock](#ch-12-19)

- [12.22–26  Interprocess communication](#ch-12-22)

- [12.27–34  Address translation, paging and allocation](#ch-12-27)

- [12.35–39  Filesystem durability and asynchronous I/O](#ch-12-35)

- [12.40–41  Designing and diagnosing a trading process](#ch-12-40)

---

<a id="ch-12-01"></a>

## 12.01–05  Kernel boundaries, system calls and interrupts

Follow a price update from a device to an application. The operating system allocates resources while preventing one failed program from directly controlling another.

### Why put some work in the kernel?

**Syllabus**  12.01  Operating system responsibilities · 12.02  Kernel architecture

The kernel mediates CPU time, virtual memory, files, networks, device access and isolation. Applications see processes, descriptors and sockets instead of device-specific operations. Linux uses a monolithic kernel with loadable modules. Core services can call each other directly in privileged space, so a buggy driver can have a large failure radius. A microkernel moves more services into separate processes. That can improve isolation while adding communication and scheduling costs.

**Interview follow-up**  Does a loadable module run like an ordinary application?

No. Loading it dynamically changes deployment flexibility. It still runs with kernel privileges.

### What happens between a packet arriving and a waiting thread running?

**Syllabus**  12.03  User mode and kernel mode · 12.04  System calls · 12.05  Interrupts

User mode restricts privileged instructions and memory access. A system call enters kernel mode synchronously on behalf of the caller. A device interrupt arrives independently of that program. On a typical receive path the interface places bytes in memory, signals work and the kernel drains packets, often using batched polling. The protocol stack queues data to the socket and wakes a waiting thread. Runnable means eligible, so scheduling delay can follow wakeup.

**Packet path**  Device receives → Interrupt or poll → Kernel socket queue → Wakeup → Runnable task → Read bytes → Decode message

Interrupt coalescing reduces overhead per packet at the cost of additional wait for some packets. Compare CPU per packet and high-percentile latency under both sparse and burst traffic.

**Interview follow-up**  How does a page fault differ from a timer interrupt?

The fault follows the current memory access synchronously. A timer interrupt can arrive independently and trigger a scheduling decision.

### Quick revision

Entry into kernel mode, blocking, wakeup and execution are distinct events. Timestamp them separately.

### Solved practice

**A packet enters the socket queue at 1.2 ms, wakes a worker at 1.3 ms and reaches its parser at 5.4 ms. What is unknown?**

Hint — The worker may run before it reaches the parser.

**Solution**  The wake-to-parse interval is 4.1 ms. Capture scheduled-in time and intervening work before blaming the scheduler. Queue-to-wake was only 0.1 ms.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)

---

<a id="ch-12-06"></a>

## 12.06–12  Tasks, context switches and scheduling policy

A single CPU can make several workers appear concurrent. A scheduling example shows why average response, completion time and deadlines require different policies.

### What state must survive a context switch?

**Syllabus**  12.06  Processes and threads · 12.07  Process control blocks · 12.08  Process lifecycle · 12.09  Context switching

A process owns resources such as an address space. Threads within it share mappings and usually descriptors, but each has its own instruction position, registers, stack and scheduling state. A process control block is the textbook record of identity, state, accounting and resource links. Linux represents schedulable tasks with per-task structures referencing shared objects.

**Task lifecycle**  Created → Ready → Running → Blocked on event → Ready after wakeup → Running → Exited and reaped

On a switch the kernel saves execution context, selects another runnable task and restores its state. A change of address space may also affect translation caches. Even when direct switch time is small, lost cache locality matters. The same task can execute a syscall and return without giving up the CPU.

**Interview follow-up**  When are processes worth the extra boundary?

For separate crash domains, permissions or CPU-parallel work. Threads make sharing cheaper but a bad write or exhausted heap can affect every worker.

### How do scheduling policies change tail latency?

**Syllabus**  12.10  CPU scheduling · 12.11  Preemptive scheduling · 12.12  Scheduling algorithms

First-come first-served is simple but a long batch can delay short cancels. Shortest-job-first can reduce mean waiting time when durations are known but long work can starve. Round robin limits uninterrupted service using a time quantum. Priority scheduling favors urgent work but may starve others. Preemption allows interruption before voluntary blocking. Very small quanta can waste capacity on switches.

Suppose a 10 ms report and a 1 ms cancel arrive together, report first. On a single CPU first-come completes them at 10 and 11 ms. Round robin with a 2 ms slice completes the cancel at 3 ms and the report at 11 ms ignoring overhead. Real Linux policies depend on class, weights, kernel release, affinity and quotas. The example illustrates a trade-off.

**Interview follow-up**  Why can a high-priority cancel still wait behind a report?

The report may hold a required mutex. Under priority inversion, unrelated medium-priority work can delay the lock owner. Bound the critical section and consider supported priority inheritance.

### Quick revision

Identify the runnable set, policy, longest nonpreemptible dependency and objective before changing priorities.

### Solved practice

**On one CPU, jobs 6, 2 and 1 ms are ready at time zero. Compare mean completion in arrival and shortest-first order.**

Hint — List cumulative finish times.

**Solution**  Arrival order finishes at 6, 8 and 9, averaging 7.67 ms. Shortest first finishes at 1, 3 and 9, averaging 4.33 ms. The long job now finishes last.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)

---

<a id="ch-12-13"></a>

## 12.13–18  Shared state and synchronization

Two workers can each validate a trade against the same available limit. Correctness depends on protecting the entire decision.

### How does a risk limit race arise?

**Syllabus**  12.13  Concurrency and parallelism · 12.14  Race conditions · 12.15  Critical sections

Concurrency permits overlapping lifetimes even on a single core. Parallelism executes work simultaneously. A race arises when outcome depends on interleaving. Two workers read 100 available, approve 70 and 60 independently, then each writes a remainder. Even if each individual write is atomic, accepted quantity is 130. A lost update can leave an apparently positive balance.

Keep the read, validation, reservation and associated identity in one critical section, atomic conditional update or serialized owner. A process-local lock cannot protect a second gateway instance. Specify what happens if sending fails after the reservation.

**Interview follow-up**  Why not hold a lock while waiting for the broker?

A slow broker would block unrelated work and could deadlock a callback. Persist the reservation and intent, release the lock and resolve the external outcome through events.

### When do you choose a mutex, semaphore or condition variable?

**Syllabus**  12.16  Mutexes · 12.17  Semaphores · 12.18  Condition variables

A mutex gives one owner access to protected state. A counting semaphore limits concurrent permits such as eight database connections. A condition variable lets a worker release the associated mutex and sleep while a predicate is false. On return it reacquires the mutex and checks again. Another consumer can take the item first or a wakeup can occur without a usable item.

~~~text
under queue mutex
    while queue empty and accepting
        wait on changed with mutex
    if queue empty and closed
        return
    take one item
release mutex before expensive work
~~~

Change the predicate under the same synchronization discipline and notify waiters. On shutdown wake all affected waiters. A notification alone is not a durable queue item.

**Mutexes and condition variables**  A mutex protects the queue and its predicate. A consumer checks for work under the lock and waits in a loop. The wait releases the lock while sleeping and reacquires it before return. Another worker may consume the item first, so recheck the predicate after waking. Sleeping while holding the queue lock can prevent the producer from making progress.

**Interview follow-up**  Why does one producer notify one worker while shutdown notifies all?

One item normally enables one consumer. Closure changes the exit condition for every sleeping consumer.

### Quick revision

Protect the invariant across all writers. Use permits for capacity and predicates for state changes.

### Solved practice

**Ten handlers each reserve 15 against a shared 100. How many may commit if reservations are serialized and indivisible?**

Hint — Use integer division.

**Solution**  Six commit for 90. The remaining 10 cannot satisfy a seventh. Persist a decision per request so a retry cannot reserve twice.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)

---

<a id="ch-12-19"></a>

## 12.19–21  Deadlock, starvation and livelock

No business progress can coexist with sleeping threads or with very busy ones. Capture who holds what and which request last completed.

### What creates deadlock and how can you remove it?

**Syllabus**  12.19  Deadlocks

Thread A holds account then waits for order. Thread B holds order then waits for account. Four conditions coexist — exclusive resources, hold-and-wait, no forced release and circular wait. Record a wait-for graph and look for a cycle across repeated samples. Use one global acquisition order, for example account ID then order ID, and avoid callbacks or blocking I/O inside a lock.

A timeout can break a wait but requires rollback of all partial state before retry. Retrying inside a half-applied operation can compound the error.

**Classify absence of progress**  Two workers each waiting for the other’s lock are deadlocked. Repeatedly releasing and immediately reacquiring in synchrony can cause livelock even with high CPU. One low-priority task repeatedly bypassed by successful peers is starvation. Inspect ownership, retry rate and per-worker completion counts. Global lock ordering, randomized backoff and fair scheduling solve different causes.

**Interview follow-up**  Can a single worker deadlock itself?

Yes, a callback can try to acquire the same non-reentrant lock. Reentrant locks only address some cases. Prefer a clear ownership boundary.

### Why might only some orders stop progressing?

**Syllabus**  12.20  Starvation · 12.21  Livelocks

With starvation other requests complete but one class rarely gets scheduled, perhaps because strict priority lets continuous quotes displace recovery work. Track oldest age by class and reserve minimum service. With livelock both workers repeatedly yield or retry when they collide, so state changes without useful commits. Randomized bounded delays, deterministic ownership or a queue can restore progress.

**Interview follow-up**  How do you distinguish these from overload?

Compare completions and waits per class. Overload can still retire work near capacity. Livelock gives high retries with almost no successful completions. A stable lock cycle supports deadlock.

### Quick revision

Ask whether anyone completes, who is waiting, and whether retries change the business state.

### Solved practice

**Two routines lock pairs A/B and B/C. A third locks C/A. Which rule prevents a cycle?**

Hint — Choose a total order shared by every caller.

**Solution**  Acquire alphabetically in all routines, so the third takes A before C. Release on every failure path and test conflicting pairs under load.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)

---

<a id="ch-12-22"></a>

## 12.22–26  Interprocess communication

A feed handler must publish quotes to a risk engine and an audit writer. Select a boundary based on reliability, latency and what a slow reader is allowed to lose.

### When is a pipe enough?

**Syllabus**  12.22  Interprocess communication · 12.23  Pipes

Interprocess communication moves data or notifications between isolated tasks. A pipe is a kernel-buffered byte stream often inherited across fork. It has no arbitrary record boundaries. Small writes up to the applicable PIPE_BUF have atomicity guarantees between writers, but reads can still combine or split records. A reader sees EOF once all writers close and buffered bytes are consumed. A slow consumer fills the buffer and propagates backpressure.

**Interview follow-up**  Why can a parent waiting for its child hang?

The child may be blocked writing to a full output pipe that the parent never drains. Drain both streams safely or use a bounded communication helper.

### How would you choose between shared memory, a queue and a socket?

**Syllabus**  12.24  Shared memory · 12.25  Message queues · 12.26  Sockets

Shared memory maps a region into several processes. A ring buffer can avoid copies, but publishing a slot requires correct synchronization and memory ordering. Publish the sequence only after payload visibility. Detect wraparound by comparing each reader cursor with the writer and capacity. A crashed writer must not expose a partial record.

Message queues provide record boundaries and possible acknowledgements or persistence depending on implementation. Specify redelivery and deduplication. Unix-domain sockets support local IPC, while network sockets can connect hosts with additional failure modes. Stream sockets require framing. A durable audit path needs replay even when a replaceable display can refresh from a snapshot.

**Interview follow-up**  What if the audit consumer is slower than production?

Use bounded queues, a durable spill or journal and a defined admission policy. Never silently drop executions. Monitor oldest lag and replay capacity.

### Quick revision

Specify framing, ownership, visibility, backpressure, crash behavior and recovery for each consumer.

### Solved practice

**A 4,096-slot ring advances to sequence 7,000. A reader last consumed 2,800. Can it resume directly?**

Hint — Compute the oldest retained sequence.

**Solution**  The retained interval is 2,905–7,000. Events 2,801–2,904 are gone, a gap of 104. Recover them or install a consistent snapshot before replay.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-12-27"></a>

## 12.27–34  Address translation, paging and allocation

Memory access can be fast on average yet introduce long stalls during a burst. Trace the path from a virtual address to a resident page.

### How do stack, heap and virtual memory interact?

**Syllabus**  12.27  Stack and heap · 12.28  Virtual memory · 12.29  Paging · 12.30  Page replacement

Each thread normally has a stack for calls and local execution state. Heap allocations can outlive their creator and require lifetime management. Both occupy virtual ranges. The OS maps virtual pages to physical frames or backing data. Mapping a range does not require all its pages to be resident immediately.

When memory is scarce, replacement tries to retain useful pages. FIFO can evict a frequently used old page. Least recently used is intuitive but tracking every access exactly is costly, so systems approximate recency with sampled access information. A working set larger than available frames can thrash as displaced pages are needed again.

**Interview follow-up**  Why warm a gateway before taking traffic?

Touching representative code and data can shift first faults and initialization outside the opening burst. Confirm actual resident headroom and avoid loading irrelevant data.

### How does the TLB change a memory access?

**Syllabus**  12.31  Segmentation concepts · 12.32  Page tables and TLB

Segmentation describes variable-sized logical regions with bases, bounds or protection. Paging uses fixed-size units and per-page mappings. Modern systems often present a flat address model with page protection. With 4 KiB pages a virtual address has a 12-bit offset. A translation lookaside buffer caches recent translations. A miss requires translation lookup, often a multilevel page-table walk. A valid resident mapping can satisfy it without a page fault. Missing or disallowed mappings cause faults.

**Interview follow-up**  When might larger pages help?

They cover more bytes per cached translation. They can increase allocation difficulty, internal waste and unpredictable compaction. Compare tail latency and measured translation misses.

### How do you distinguish a leak from allocator fragmentation?

**Syllabus**  12.33  Memory allocation · 12.34  Memory leaks

Allocate and release identical batches, drain the queues and compare live objects, allocated bytes, reserved arena bytes and resident mappings. A leak retains resources no longer useful. Fragmentation leaves capacity stranded in unsuitable blocks or partially used pages. Pooling common objects can reduce churn but an unbounded pool becomes a second retention problem.

**Interview follow-up**  Can reachable memory be operationally leaked?

Yes. A cache keyed by every historic order keeps objects reachable indefinitely. Define expiry, size limits and durable storage for required history.

### Quick revision

Separate mapping, address translation, residency and useful live data. They have different failure modes.

### Solved practice

**Map 1 GiB and touch one byte in every fourth 4 KiB page. Estimate touched data pages.**

Hint — Assume ordinary private writes and no huge pages.

**Solution**  The mapping covers 262,144 pages. Touching 65,536 distinct pages makes about 256 MiB of page data resident before reclaim, excluding page tables.

**A checkpoint causes 50,000 separate 4 KiB private page copies. Estimate extra storage before overhead.**

Hint — Use binary units.

**Solution**  50,000 × 4,096 = 204,800,000 bytes or about 195.31 MiB. This is a simple bound for new copies. Reclamation, huge pages and shared mappings can change measured RSS.

### Five-stage interview · A warm cache still produces latency spikes

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. Why can a process show 8 GiB of virtual memory and only 2 GiB resident?

Virtual mappings reserve address ranges. Some pages are untouched, shared, file-backed or evicted. Resident size measures mapped physical pages currently present and can count the same shared page across processes. It cannot by itself identify a leak.

#### 2. What happens on a first write to a private copied page?

The processor faults on the protected mapping. The kernel checks permission and may allocate a private page, copy the original content and update translation state. This copy-on-write fault can consume CPU and memory even without a disk read.

#### 3. How do you distinguish page activity from a slow disk?

Measure deltas of minor and major faults for the same PID alongside block-device latency, swap activity, memory pressure and cgroup limits. A million minor faults over ten seconds means 100,000 per second. Correlate that burst with allocation and fork events.

#### 4. Only the child doing a checkpoint is busy. Why does the parent slow?

A checkpoint can keep old pages shared while the parent dirties a large working set. Both compete for memory bandwidth and headroom. Compare proportional memory, dirty pages and reclaim time before and during the checkpoint under the same input rate.

#### 5. Would you pre-touch all memory at startup?

Pre-touching a bounded hot set moves some first-use work away from the critical path. It lengthens startup and can exhaust a constrained container. Compare cold and warm tail latency, restart time and pressure under a measured memory budget.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

---

<a id="ch-12-35"></a>

## 12.35–39  Filesystem durability and asynchronous I/O

A process says a report was written while the downstream reader sees an old version. Identify which layer acknowledged completion.

### How do buffering and caching change durability?

**Syllabus**  12.35  Filesystems · 12.36  Buffering and caching

A filesystem maps names and metadata to storage. A user-space buffer accumulates writes before passing them to the kernel. The page cache can retain dirty data after write returns. A library flush drains its own buffer. For a durable local replacement, write a temporary file in the destination filesystem, flush and synchronize its contents, atomically rename, then synchronize the parent directory where supported. Check every error. Filesystem and storage guarantees matter.

A cache speeds reuse. A buffer absorbs a rate mismatch. A structure can do both. Journaling filesystem metadata does not automatically make every application-level transaction durable.

**Interview follow-up**  Why can a reader still see old contents after rename?

An already open descriptor can continue referencing the old object. Reopen by name after the committed version changes.

### Is nonblocking I/O the same as asynchronous completion?

**Syllabus**  12.37  Blocking and nonblocking I/O · 12.38  Synchronous and asynchronous I/O

A blocking read may wait for data. A nonblocking read can immediately return a would-block condition. With readiness notification the application later performs the actual read and handles partial data. With a completion API it submits work and later receives its result. Protect the lifetime of any buffer until completion and distinguish acceptance from successful completion.

**Interview follow-up**  Why can a readable notification be followed by EAGAIN?

Another consumer may have drained the socket between notification and read. Handle the transient condition and return to the event loop.

### When does epoll improve on select and poll?

**Syllabus**  12.39  select, poll and epoll

select scans descriptor sets and common implementations constrain descriptor numbers. poll passes an array of requested events on each call. epoll maintains a kernel interest set and returns ready entries, useful for many mostly idle sockets. Level triggering reports continued readiness. Edge triggering requires nonblocking work until EAGAIN or a correctly scheduled continuation. A hot socket can monopolize the loop, so bound work while preserving pending readiness.

**Interview follow-up**  Will epoll fix a parser doing a blocking database call?

No. Move blocking dependencies off the loop and bound their queues. Measure loop delay and oldest pending callback.

### Quick revision

State what completed, whose buffer owns the bytes and what happens under a slow consumer.

### Solved practice

**An edge-triggered consumer reads 1 KiB of an 8 KiB burst and waits. Nothing else arrives. Why can it stall?**

Hint — Consider whether another edge is required.

**Solution**  Data remains readable without a new transition. Drain nonblocking until EAGAIN or retain a runnable continuation. Preserve any partial message.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux man-pages / Event notification](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)

---

<a id="ch-12-40"></a>

## 12.40–41  Designing and diagnosing a trading process

Design for a 20,000-event/s burst where no order update may be lost. Separate ordering requirements from work that can run independently.

### Where would you introduce parallelism?

**Syllabus**  12.40  Multithreaded trading application design

Assign one owner per session for byte framing and message sequence validation. Partition business processing by a stable key such as account when reservations span orders. Serialize each key, record business effects and outbound intent durably, and publish independent reporting work after commit. Route corrections to the same owner as their original trade. Cross-key risk limits need a separate atomic authority.

**Order pipeline**  Socket owner → Frame and sequence → Bounded partition queue → Reserve and journal → Outbox delivery → Independent reconciliation

Size every buffer by peak excess rate and duration. Stop admitting new orders before exhausting capacity. Preserve control traffic and cancellations with explicit ordering rules. On failover fence the previous writer, restore the checkpoint and replay with business deduplication.

**Interview follow-up**  Why not assign one thread per order?

It introduces scheduling and coordination overhead while leaving account-wide races. Parallelize independent keys and measure skew per partition.

### How would you prove a 40 ms tail spike is operating-system related?

**Syllabus**  12.41  Operating system performance investigation

Instrument receive, wakeup, dequeue, business commit and send using a monotonic clock within each host. Join spans by request ID. Suppose a slow sample spends 1 ms before wakeup, 22 ms runnable, 3 ms parsing, 12 ms waiting for journal synchronization and 2 ms sending. Investigate scheduling competition and storage together. Compare pressure, CPU quotas, thread affinity, device await and a healthy control. Percentiles from different stages cannot simply be added.

**Interview follow-up**  What validates the fix?

Reproduce the workload with only one controlled change, compare end-to-end percentiles, loss and throughput, then reconcile accepted identifiers and test a restart.

### Quick revision

Parallelize by ownership. Diagnose latency by following the same request through every queue and wait.

### Solved practice

**Four partitions each retire 5,000/s. One gets 8,000/s for three seconds while the other three receive 3,000/s each. Is total capacity sufficient?**

Hint — Check the hottest key before the aggregate.

**Solution**  Total input 17,000/s is below 20,000/s, but the hot queue gains 9,000 events. Rebalance independent keys or redesign the serialized critical path. Blindly adding idle workers does not move that key.

### Further reading

- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)
- [Linux man-pages / Event notification](https://man7.org/linux/man-pages/man7/epoll.7.html)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)

### Mock interview • The missing acknowledgement

K17 uses partition 3. Its queue was empty at the start of a two-second burst. Input was 12,000 events/s and completion was 8,000/s. After the burst input fell to 6,000/s. Other partitions were idle. No events were dropped.

#### Scenario • Could queueing explain a 500 ms deadline failure? Estimate how long the backlog lasts.

Excess arrival was 4,000/s for two seconds, adding 8,000 events. At the end of the burst a new event behind them waits about 8,000/8,000 or one second in a FIFO model. That exceeds 500 ms. The queue as a whole drains at 2,000/s after the burst, so it takes four seconds to clear. These calculations make queueing plausible. I still need K17’s actual enqueue and dequeue times, because the particular event may have arrived before the peak.

**Follow-up**  Why not route half of this account’s events to an idle partition immediately?

The risk and state machine may depend on one serial owner. Rebalance independent keys with a fenced handoff, or prove a new partitioning invariant before moving part of a key.
