# TradePrep  /  Linux and Unix

Subject 11  •  12 lessons  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The examples use fictional data and simplified assumptions for interview practice. Check the current instrument, date, jurisdiction, agreement and counterparty profile before applying any rule.

## Contents

- [11.01  Linux Fundamentals](#ch-11-01)

- [11.02  Filesystem](#ch-11-02)

- [11.03  Essential Commands](#ch-11-03)

- [11.04  Permissions and Ownership](#ch-11-04)

- [11.05  Processes](#ch-11-05)

- [11.06  CPU Troubleshooting](#ch-11-06)

- [11.07  Memory Management](#ch-11-07)

- [11.08  Disk and I/O](#ch-11-08)

- [11.09  Linux Networking](#ch-11-09)

- [11.10  Services and Scheduling](#ch-11-10)

- [11.11  Advanced Troubleshooting](#ch-11-11)

- [11.12  Production Exercises](#ch-11-12)

---

<a id="ch-11-01"></a>

## 11.01  Linux Fundamentals

A desk reports “Linux is up, the gateway is down.” Separate the operating system, service manager, process and business session before deciding what to restart.

### Where do Unix, Linux, a distribution and a shell fit?

**Syllabus**  Linux history · Unix versus Linux · Distributions · Kernel · Shell

Unix grew from Bell Labs work starting in 1969. Its process model, hierarchical files and composable tools influenced POSIX interfaces. Linux began in 1991 as an independently developed Unix-like kernel. UNIX certification and compatibility are distinct questions. A distribution such as Debian or RHEL combines a kernel with libraries, commands, packaging, defaults and a support lifecycle. Check /etc/os-release for the distribution and uname -r for the running kernel. A container can show a different distribution from its host while using the host kernel.

The kernel schedules tasks, manages memory and mediates devices. Bash is a user-space command interpreter. A shell builtin like cd changes the shell’s own working directory. An external program usually runs in a child. A service may start with no interactive shell at all, so aliases and login profiles can disappear.

**Interview follow-up**  Why does a script work on one Unix-like system only?

Check interpreter, shell extensions and utility behavior. GNU and BSD date options differ. Record the actual interpreter and test with the deployment image.

### What happens when a gateway reads a socket?

**Syllabus**  User space and kernel space · System calls

A user-space library issues a system call with a file descriptor, destination buffer and size. The kernel validates access and socket state. It can return available bytes, suspend a blocking reader or report that a nonblocking read would wait. A successful read can deliver half a FIX message or several. Accumulate complete frames under a size limit. A transition into kernel mode need not switch to a different task.

**Receive path**  Network interface → Kernel receive queue → read or recv → User buffer → Frame validation → Order state

**Interview follow-up**  Why can system CPU increase at unchanged trade volume?

Smaller writes, more wakeups, logging, retries and packet processing increase kernel work per trade. Compare calls and bytes per accepted message.

### What must succeed between power-on and trading readiness?

**Syllabus**  Boot process · Services and daemons · Linux architecture

On a typical Linux server firmware selects a bootloader or kernel image. The kernel initializes hardware, uses early user space where needed to access the root filesystem and starts PID 1. A manager such as systemd activates mounts, sockets and services according to dependencies. A daemon is a long-lived background program. A managed service can stay in the foreground so its supervisor can observe it.

Check boot ID, effective unit, exit status, configuration revision and logs for this boot. Require a recent market snapshot, restored sequence store, reconciled open orders and explicit business enablement before routing. A reachable TCP listener proves little about these prerequisites.

**Interview follow-up**  Why can starting after a network target still fail?

Ordering only sequences jobs. DNS, credentials, routes or an external provider can remain unavailable. Use bounded dependency checks and expose a useful readiness reason.

### Quick revision

Move from kernel health to process health to the business invariant. Name which boundary each observation actually proves.

### Solved practice

**The host rebooted, the unit is active and its port accepts connections. Its sequence store mount is absent. Should routing resume?**

Hint — Consider what a fresh local directory would contain.

**Solution**  Hold order entry. Verify the intended mount and ownership, recover the authoritative session state, compare outstanding orders and agree recovery with the peer. Only then test readiness and release under approval.

### Further reading

- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)

---

<a id="ch-11-02"></a>

## 11.02  Filesystem

A log file has vanished but its disk is full. Understanding names, inodes and open descriptions explains how both observations can be true.

### How does a process resolve a path?

**Syllabus**  Filesystem hierarchy · Root directory · /etc, /var, /opt, /usr, /home, /tmp · /proc, /sys and /dev · Absolute and relative paths

An absolute path starts at the process’s root /. A relative one starts at its working directory unless an interface supplies a directory descriptor. Symlinks, container mount namespaces and service root settings can make apparently identical paths resolve differently. Use pwd -P, readlink and the process’s /proc/PID/cwd and mountinfo with permission.

| Location | Operational meaning |
|---|---|
| /etc and /usr | System configuration and installed programs or libraries |
| /opt and /home | Add-on software and user directories. Services may have no usable home |
| /var and /tmp | Changing state and logs versus scratch data that may be cleaned |
| /proc and /sys | Kernel views of processes and system or device attributes |
| /dev | Device nodes and special stream endpoints |

**Interview follow-up**  Why does a configuration edit have no effect?

Confirm namespace, resolved path, mounted version, environment override and whether the application reloads. Compare its reported config revision before changing more files.

### What exactly survives unlink or rename?

**Syllabus**  File metadata · Inodes · File descriptors · Hard links · Symbolic links

A directory entry maps a name to an inode within a filesystem. The inode tracks metadata such as mode, owner, link count, size, timestamps and data references. An open file descriptor is a per-process integer referencing an open file description with offset and status flags. Duplicated descriptors can share that offset. Separate opens normally do not.

A hard link adds a name for the same inode on that filesystem. A symbolic link stores a target path and may dangle. Renaming a replacement over a path changes future lookup while a running writer may continue using its original descriptor. Compare device and inode together. ctime tracks status changes and is unreliable as creation time.

**Interview follow-up**  Why does tail -f stay quiet after rotation?

It may follow the old descriptor. GNU tail -F follows the name with retry. Check both files around rotation for late writes or gaps.

### How do you find the real space consumer?

**Syllabus**  Mount points · Partitions · Filesystem types · Disk utilization · Deleted but open files

A partition divides a block device. A filesystem such as ext4 or XFS organizes storage. A mount attaches a filesystem to a directory and can hide files originally written beneath it. tmpfs uses memory-backed pages and overlay filesystems may charge a writable layer. Inspect the mount containing the actual failing path.

~~~bash
findmnt -T /var/log
df -h /var/log
df -i /var/log
du -x -h --max-depth=1 /var/log
lsof +L1
~~~

df reports filesystem accounting. du walks visible, accessible names and by default measures allocated blocks. A deleted inode with no names remains allocated while referenced. Match its device, size, descriptor and writer. Request an approved log reopen, verify the new sink and remeasure space. Snapshots, metadata, reservations and missing directory access can also explain differences.

**Interview follow-up**  Can simply removing another filename free a multiply linked file?

Only when the last link and remaining references are gone. Preserve required records and verify backups before retention actions.

### Quick revision

Resolve the actual mount, device and inode. A pathname alone cannot identify the object a running process holds.

### Solved practice

**A 6 GiB file has two hard links and one live descriptor. Both names are removed. How much becomes immediately reusable?**

Hint — Count live references.

**Solution**  Typically none of its data blocks yet. Close or reopen the writer through the supported mechanism, then verify filesystem usage. Snapshots may retain blocks.

### Further reading

- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

---

<a id="ch-11-03"></a>

## 11.03  Essential Commands

A support investigation should be repeatable. Fix the time window, locale, input version and sort key before comparing two reports. Examples assume GNU tools in a private exercise directory.

### How do you inspect files without changing the evidence?

**Syllabus**  pwd, cd, ls, tree · cat, less, more · head, tail · touch, mkdir · cp, mv, rm

Use pwd and cd to orient the shell, ls -la for hidden names and permissions, and tree -L 2 for a bounded hierarchy. file infers format. Inspect text with less for backward navigation or more for forward paging. cat concatenates small files. head -n 3 and tail -n 3 sample boundaries. Avoid dumping binary or confidential logs to a terminal.

mkdir creates a directory and touch creates a missing file or alters timestamps. Work on an approved copy. cp duplicates bytes subject to options. mv can rename atomically within one filesystem but a cross-device move can copy then delete. rm removes names without a general undo. Verify exact expansion before destructive work.

**Interview follow-up**  What can go wrong when copying a growing log?

The copy may end mid-record or span a rotation. Identify a sealed file or snapshot, record byte boundaries and reject incomplete final records.

### How would you count rejects by session?

**Syllabus**  find, locate, which, whereis · file, stat, readlink · wc, sort, uniq · cut, paste, tr · grep, awk, sed

find evaluates the current tree, while locate searches a possibly stale index. which typically searches PATH, whereis looks for installed binaries, sources and manuals, and type -a also reveals builtins and aliases. stat and readlink establish identity before analysis.

~~~bash
printf '%s\n' 'A|ACK|1' 'B|REJ|2' 'A|REJ|3' 'B|REJ|4' > sample.log
export LC_ALL=C
grep -F '|REJ|' sample.log | cut -d '|' -f1 | sort | uniq -c
awk -F '[|]' 'NF==3 && $2=="REJ"{n[$1]++} END{for(k in n) print k,n[k]}' sample.log
sed -n '2,3p' sample.log
~~~

The first pipeline groups adjacent equal session names after sorting, producing A once and B twice. The awk version matches the actual second field and stores one counter per key. wc -l counts newline characters, so an unterminated final record needs care. paste combines by line position and can silently pair unrelated orders. tr translates or deletes characters, useful for displaying SOH on a copy.

**Interview follow-up**  When would grep count the wrong event?

If the marker appears in free text or escaped fields. Check the message schema and match a validated field. Preserve original bytes for length checks.

### How do you compare two batches and preserve output?

**Syllabus**  diff, cmp, comm · xargs, tee

diff -u shows line edits. cmp finds byte differences. comm -3 compares sorted files under the same collation and omits common lines. Repeated keys can matter. Use sort without deduplicating when comparing multiplicity. tee copies a stream to a file and standard output. Inspect each stage’s status. For filenames with spaces or newlines keep NUL delimiters end to end.

~~~bash
find . -type f -name '*.log' -print0 | xargs -0 -r wc -l
printf '%s\n' A B B | sort | tee expected.txt
printf '%s\n' A B | sort > actual.txt
comm -23 expected.txt actual.txt
~~~

**Interview follow-up**  What will the final command show?

One B. Using sort -u on both would conceal the missing second occurrence.

### How would you hand over an incident archive?

**Syllabus**  tar, gzip, gunzip · zip and unzip · date, uptime, history · man and help

tar bundles paths and metadata. gzip compresses a stream and gunzip reverses it. zip combines archiving with compression and unzip can list or test the archive. Inspect members and destinations before extraction. For a copied sample use tar -czf sample.tgz sample.log then tar -tzf sample.tgz and verify recovered bytes in a private directory. Compression alone provides no confidentiality.

date -u records UTC, uptime gives time since boot and recent load. history is incomplete, shell-specific and potentially sensitive. Consult man 1 time versus man 2 time to distinguish commands and interfaces. Use help read for the active Bash builtin. Document tool versions and redact credentials before sharing.

**Interview follow-up**  Why record locale?

It affects sorting, character classes and numeric output. For bytewise log comparisons explicitly select the same locale for every stage.

### Quick revision

Separate discovery, sampling, parsing, grouping and comparison. Preserve multiplicity and check pipeline failures.

### Solved practice

**Records A, B, A arrive without sorting. Why might uniq -c appear to find no duplicates?**

Hint — Inspect adjacency.

**Solution**  It reports three separate runs. Sort by the complete business key first, then count. For chronological logs keep the original and sort a derived list.

### Further reading

- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU / Finding files](https://www.gnu.org/software/findutils/manual/html_mono/find.html)
- [GNU / awk programming](https://www.gnu.org/software/gawk/manual/gawk.html)
- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)

---

<a id="ch-11-04"></a>

## 11.04  Permissions and Ownership

A service user can read a file only if the full path, credentials and applicable policies allow it. Test as the actual identity with an approved diagnostic.

### How do you derive permissions after creation?

**Syllabus**  Users and groups · UID and GID · Read, write and execute permissions · Numeric permissions · chmod · chown · chgrp · umask

The kernel evaluates effective user and group identities, supplementary groups and applicable access controls. For ordinary mode bits, use the matching owner class first, then matching group, otherwise other. Classes are not cumulative. Read, write and execute carry weights 4, 2 and 1. On a directory they mean list names, change entries and search through it. Removing an entry generally depends on parent permissions.

chmod 640 selects owner read/write, group read, others none. chown changes owner and may change group, while chgrp targets group ownership. With no default ACL, creation mode is requested bits AND the complement of umask. A 0027 mask turns 0666 into 0640 and 0777 into 0750. It cannot add execute permission.

**UID and GID**  A process may run with a numeric user ID and several group IDs. Name lookups are labels. Compare id output for the service identity with ls -ln on the file and each parent directory. A host user called trader and a container user of the same name may have different numeric IDs. Check traversal permissions and ACLs before broadening access.

**Interview follow-up**  Can a user open a known filename without listing the parent?

Yes, with search permission on every ancestor and appropriate file access. Listing names needs directory read permission.

### Why can mode bits look correct while access fails?

**Syllabus**  ACLs · SUID · SGID · Sticky bit · sudo · Permission troubleshooting

An access control list (ACL) can name specific users or groups. Its mask limits the effective permissions of named users, owning group and named groups. Inspect getfacl output and default ACL inheritance. A set-user-ID executable may run with the owner’s effective identity. Set-group-ID on a shared directory normally makes new entries inherit its group. Sticky directories restrict who may remove or rename entries. Keep privileged execution narrowly delegated using approved sudo policies.

Check id, namei -l on the full path, file metadata, ACL, read-only mounts, security labels and service sandbox restrictions. Compare the running process’s groups with the account database. Newly granted membership may need a fresh process. Avoid broad mode changes that expose private data.

**SUID and SGID**  On supported executables, set-user-ID or set-group-ID can change the effective identity at execution subject to system restrictions. On a shared directory, SGID commonly makes new files inherit its group. The umask or default ACL can still withhold group write access. Audit unexpected special bits against the approved baseline. Avoid granting elevated execution to fix a log-directory issue.

**Interview follow-up**  Why did an administrator’s successful read prove little?

The service may use different credentials, a restricted mount namespace and a mandatory access policy. Reproduce the precise operation under the service context.

### Quick revision

Check the operation, effective identity, each ancestor, file ACL and independent policy layers.

### Solved practice

**A service belongs to desk. File mode is 0640, group desk. Parent is 0700 owned by another user. Why does reading fail?**

Hint — Check the path before the file.

**Solution**  The service cannot traverse the parent. Grant only required traversal through the approved group or ACL, retest the exact read and verify other files remain protected.

### Further reading

- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)

---

<a id="ch-11-05"></a>

## 11.05  Processes

A stalled worker, an exited child and an abandoned order represent different lifecycles. Locate the process responsible for each durable change.

### What is created by fork and replaced by exec?

**Syllabus**  Process creation · PID and PPID · Process states · fork and exec · Background jobs · Foreground jobs · Process hierarchy · Threads

A process has a PID, parent PID, address space and resource references. fork creates a child with initially similar memory, usually copy-on-write, and inherited descriptor references. exec replaces the calling process image while retaining its PID. Descriptors lacking close-on-exec can leak into the new image. Threads share address space and descriptors but have separate stacks, registers and scheduling identities.

Use pstree for ancestry and ps -eLo pid,ppid,tid,stat,comm for threads. R means runnable or running, S interruptible sleep, D uninterruptible wait, T stopped and Z zombie. An interactive foreground job normally controls terminal input. A background job can continue after returning the prompt but may stop on terminal reads.

**Interview follow-up**  Why can a pipe reader never see end of file?

A parent or exec’d child may still hold a write descriptor. Close unused ends and set inheritance intentionally.

### What is the safest response to a nonresponsive worker?

**Syllabus**  Zombie processes · Orphan processes · Signals · Graceful shutdown · Forced termination risks

A zombie has exited and awaits status collection by wait or waitpid. Its parent must reap it. An orphaned living child is reparented to a subreaper or PID 1. Signals request actions. SIGTERM can be handled for cleanup. SIGKILL cannot be caught and cannot ensure immediate completion in an uninterruptible wait.

Stop new work, establish whether live orders remain at the venue, drain bounded queues, persist checkpoints and wait for a clean exit. Escalate under the service procedure only after recording evidence. On restart reconcile uncertain operations by identity. A successful exit cannot recall an order already accepted remotely.

**Graceful shutdown**  On a planned stop, remove intake, allow bounded in-flight work to complete, durably record unresolved items, release ownership and then exit. A signal being delivered proves none of these steps. Compare stop timestamps with worker drain and session logout. An abrupt termination leaves a recovery obligation even when the replacement process starts normally.

**Interview follow-up**  What does exit status 137 establish?

Many shells encode SIGKILL as 128 + 9, but explicit exits can mimic this. Check supervisor metadata, kernel logs and control-group memory events before attributing an OOM kill.

### How do interactive job controls differ from supervision?

**Syllabus**  Process priorities · nice and renice · ps, top, htop, pgrep, pstree · jobs, fg, bg, nohup

jobs lists the current shell’s jobs. fg and bg continue a job in foreground or background. nohup changes hangup handling and may redirect terminal output. It supplies no health checks or automatic recovery. Use a managed unit for persistent services. pgrep narrows candidates, then verify process start time and command to avoid PID reuse. top and htop provide changing views.

nice sets an initial niceness adjustment and renice changes it for running tasks subject to privileges. Higher niceness normally reduces relative CPU preference under contention. It cannot fix blocking, a CPU quota or a deadlock.

**Interview follow-up**  How do you verify a worker is doing useful work?

Sample its committed event offset, queue age and output counter across intervals. A live PID with no advancement can be unhealthy.

### Quick revision

Distinguish process identity, scheduler state, ownership of resources and externally committed work.

### Solved practice

**A supervisor shows 200 zombies and only two live workers. Should you force-stop the zombies?**

Hint — Ask which task can collect child status.

**Solution**  No useful work remains in the zombies. Inspect the parent’s child-reaping path, restore capacity safely and monitor process table limits. Test repeated failures against the fixed parent.

### Further reading

- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [GNU / Bash reference](https://www.gnu.org/software/bash/manual/bash.html)

---

<a id="ch-11-06"></a>

## 11.06  CPU Troubleshooting

An eight-CPU host reports 12.5% busy while a price feed falls behind. One serial consumer can saturate its entire allocation.

### How do you read CPU accounting?

**Syllabus**  CPU cores · Logical CPUs · User CPU · System CPU · Idle CPU · I/O wait · Steal time

A physical core may expose multiple logical CPUs sharing execution resources. On eight logical CPUs one fully busy thread can consume about one CPU-second per second. Some tools show this as 100% of one CPU and others as 12.5% of the host. Verify the denominator and sampling interval.

User time covers application execution, system time kernel work, idle unused time and steal time virtual CPU time withheld by the hypervisor. Linux I/O wait accounting is an imperfect indicator of idle time associated with outstanding I/O. It cannot attribute a particular task’s latency. Check per-device latency and blocked stacks.

**Interview follow-up**  How can a container be throttled while the host is mostly idle?

A quota of 50,000 microseconds per 100,000 permits half a CPU on average. Inspect cpu.max and changes in cpu.stat throttling counters alongside host utilization.

### What distinguishes CPU saturation from high load?

**Syllabus**  Load average · Run queue · CPU affinity · Context switching

Linux load averages smooth counts of runnable and certain uninterruptible tasks over approximately one, five and fifteen minutes. Load 12 on four CPUs could mean runnable competition or many blocked tasks. Check vmstat r and b, pressure stall data, task states and per-core busy time. Affinity can restrict a runnable thread to an oversubscribed CPU.

A voluntary switch often follows waiting. Involuntary switches can follow preemption. Frequent switches also disrupt caches. Compare switching per processed message and run-queue delay before pinning threads. Affinity can improve locality but can also concentrate interrupts or starve a worker.

**Interview follow-up**  Why can adding threads increase latency?

They compete for the same critical section and caches. Measure throughput, queue age and lock wait as concurrency increases.

### How do you trace an opening-auction CPU spike?

**Syllabus**  High CPU investigation · Per-thread CPU analysis · top, mpstat, pidstat, vmstat, sar

~~~bash
mpstat -P ALL 1 5
pidstat -u -w -t -p "$pid" 1 5
top -H -p "$pid"
vmstat 1 6
sar -u
~~~

Start with the incident interval and baseline. Use mpstat for imbalance, pidstat for thread time and switches, top for live attribution, vmstat for the whole system and configured sar history for earlier conditions. The first vmstat report often summarizes time since boot. Correlate a hot thread with sampled stacks and the ratio of input to completed messages. Protect order entry by shedding optional work before changing scheduling.

**Interview follow-up**  What would distinguish useful parsing from a busy loop?

A busy loop has sustained CPU and repeated stacks with little progress. Useful parsing should show throughput or a measurable change in cost per record.

### Quick revision

Normalize by available CPUs, quota and completed work. Averages hide hot threads and short bursts.

### Solved practice

**A burst brings 14,000 events/s to an 11,000/s stage for four seconds. Normal arrival is 8,000/s. Estimate recovery.**

Hint — Balance arrival and service rates.

**Solution**  The backlog grows by 12,000. Afterward spare capacity is 3,000/s, so the queue drains in four seconds under constant rates. Check memory headroom and oldest age.

### Further reading

- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux / CPU counters and I/O wait limits](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

---

<a id="ch-11-07"></a>

## 11.07  Memory Management

An order server’s resident memory doubles by lunch. Establish what grew, whether it is reclaimable and which limit applies before diagnosing a leak.

### Why do RSS, VSZ and available memory disagree?

**Syllabus**  Physical memory · Virtual memory · RSS · VSZ · Shared memory · Page cache · Buffers

Physical RAM holds currently resident pages. A process sees a virtual address space of code, stacks, heaps and mappings. Virtual size (VSZ) includes reserved or mapped ranges that may never be touched. Resident set size (RSS) counts resident pages and can count shared libraries or shared memory in multiple processes. Proportional set size (PSS) divides shared cost among mappings. Unique set size isolates private resident memory.

File reads can populate the page cache. Linux also accounts for buffers associated with block-device data and metadata. Clean cache can often be reclaimed while dirty pages need writeback. MemAvailable estimates usable headroom without swapping more realistically than MemFree. A container has separate limits and accounting.

**Interview follow-up**  Two workers each show 500 MiB RSS and share the same 300 MiB. What is the combined footprint?

With the remaining pages private and no other sharers, 300 + 200 + 200 = 700 MiB. PSS would attribute about 350 MiB each.

### What does a page fault cost?

**Syllabus**  Swap · Paging · Page faults · Memory leaks · OOM killer · Memory fragmentation fundamentals

A first touch can allocate a zero page or map an already cached page with a minor fault. A major fault requires I/O. Paging moves or maps fixed-size units. Anonymous pages may move to swap, while clean file-backed pages can be discarded and reread. Swap allocated yesterday is different from sustained swap-in today. Under pressure a thread can spend its own time reclaiming memory.

Growth may reflect reachable but unbounded queues, an actual leak, allocator arenas retaining released objects or fragmentation. Free bytes in small holes may not satisfy a large request. If reclaim fails, global or control-group out-of-memory handling may choose a victim. The killed process need not have caused the entire pressure.

**Interview follow-up**  How do you distinguish backlog from retained data?

Drain a controlled workload. Compare queue length, live allocation counts, anonymous PSS and resident high-water marks over repeated equal cycles. A flat live heap with high RSS suggests allocator retention or non-heap mappings.

### Which measurements would you collect before a restart?

**Syllabus**  free, vmstat, pmap, smem · /proc memory statistics · Memory pressure investigation

~~~bash
free -h
vmstat 1 6
pmap -x "$pid"
cat "/proc/$pid/smaps_rollup"
cat /proc/pressure/memory
~~~

Use smem where available for proportional accounting. Compare process status, /proc/meminfo, sustained si and so, major faults and pressure stall time. In the effective cgroup read memory.current, memory.max and deltas in memory.events. Align the rise with batch volume or a deployment. Cap new admissions, preserve diagnostics, recover a replica at a time and validate both memory and order progress.

**Interview follow-up**  Why might a heap snapshot be a poor first step?

It can pause a large process, consume disk and contain sensitive values. Start with counters and bounded allocation sampling.

### Quick revision

Track private growth, reclaim cost and the limit actually enforced. A large virtual mapping alone proves little.

### Solved practice

**Memory rises 90 MiB every 15 minutes with 720 MiB headroom. Estimate the deadline and state one caveat.**

Hint — Convert the slope to MiB per minute.

**Solution**  At 6 MiB/min the linear estimate is 120 minutes. An opening burst, reclaim or a lower group limit can move it earlier. Set an action threshold well before exhaustion.

### Further reading

- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux kernel / Control groups v2](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)
- [Arpaci-Dusseau and Arpaci-Dusseau / Operating Systems, Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)

---

<a id="ch-11-08"></a>

## 11.08  Disk and I/O

A trading gateway must append its order journal before acknowledging work. A drive can have ample free space and still make this path unusable.

### How can a small file fail with no space left?

**Syllabus**  Disk capacity · Inode exhaustion

Block capacity and inode availability are separate constraints. A directory of millions of tiny files can exhaust allocatable inodes. Check df -h and df -i on the failing mount, quotas, reserved space and writable status. Establish whether the failing call created a new file or extended an existing one. Avoid a full recursive scan on a saturated volume.

**Interview follow-up**  Why might only one account fail?

A user, group or project quota may bind before global capacity. Check the service identity, target filesystem and exact error.

### What do IOPS, throughput and queueing tell you?

**Syllabus**  IOPS · Throughput · Latency · Disk queues

IOPS counts operations per second. For fixed-size requests bandwidth equals rate times bytes. At 4,000 operations/s and 8 KiB each, about 31.25 MiB/s moves. At steady state 4,000/s × 0.003 s gives about 12 outstanding operations. Include the same service boundary in rate and latency.

Inspect iostat -xz 1 for await, average queue and transfer rates. Device busy percentage alone is a weak saturation test for parallel storage. Compare small synchronous journal writes with bulk sequential exports. A stable average can hide rare flushes that dominate tail latency. A successful buffered write may precede stable storage.

**Interview follow-up**  Can batching commits lower latency?

It can amortize flushes at high load but adds waiting to the first item. Bound batch size and maximum delay, and state exactly when durability is promised.

### How would you restore a full journal volume?

**Syllabus**  Filesystem utilization · Log growth · Open deleted files · df, du, lsblk, mount · iostat, iotop, lsof · Disk-full investigation

Use lsblk and mount or findmnt to map path to backing storage. Compare df with bounded du and lsof +L1. Attribute writers with iotop when available and permitted. Calculate growth from timed samples. Separate recoverable cache from regulated records and active journals. Stop optional producers, use an approved retention or expansion path and verify the process returns to the expected inode.

After recovery confirm durable appends, checkpoint continuity, retained record range, downstream catch-up and correct alert thresholds. A restart can remove the only open reference to unarchived records. Preserve evidence before closing descriptors.

**Interview follow-up**  How do you prevent recurrence?

Alert on projected time to full, inode runway, rotation errors and write latency. Test log reopen and archive failure with synthetic traffic.

### Quick revision

Check space, inode count, write access and tail latency independently. Preserve the durable event stream.

### Solved practice

**An archive frees 5 GiB every hour. Logs grow at 2 MiB/s. Is this sustainable?**

Hint — Convert to a common interval.

**Solution**  Growth is 7,200 MiB/h against 5,120 MiB removed. Net growth is 2,080 MiB/h, with a larger peak just before each archive.

### Further reading

- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)

---

<a id="ch-11-09"></a>

## 11.09  Linux Networking

A broker connection shows no acknowledgements. Work outward from the local application and test only an approved endpoint. The example targets an optional lab service on loopback.

### What can you prove from the local socket table?

**Syllabus**  IP configuration · Network interfaces · Routing table · Listening ports · Established connections · Socket states

An interface needs usable link state and an address for the relevant family. Routing selects an output interface, next hop and often a preferred source. Check within the service namespace. A listener bound to 127.0.0.1 accepts local IPv4 traffic only. An established socket records transport state, independent of FIX authentication or order acceptance.

SYN-SENT suggests a connection attempt waiting for a reply. CLOSE-WAIT means the peer closed its sending half and the local application has not completed close. Compare receive and send queues over time. A growing established receive queue is consistent with slow local consumption.

**Interview follow-up**  Why can a healthy host test fail to represent a container?

It may use different DNS settings, source addresses, routing tables, policy and certificates. Test the same execution context.

### How do you narrow a reachability failure?

**Syllabus**  ip · ss · netstat · ping · traceroute · dig · nslookup · curl

~~~bash
ip -brief address
ip route get 127.0.0.1
ss -ltn
ss -tin
curl --connect-timeout 1 --max-time 3 -i http://127.0.0.1:8080/ready
~~~

ip shows interfaces and routing. ss provides socket state and TCP metrics. Older netstat output may provide equivalent summaries. ping tests permitted ICMP exchanges and traceroute elicits hop responses. Missing ICMP replies do not establish a failed application path. dig and nslookup inspect name service answers. Compare the application resolver, search path, cache, IPv4 and IPv6 choices.

curl can isolate connect success from an HTTP 503 readiness response. In this lab an immediate refusal is expected with no service listening. For HTTPS keep hostname and trust validation enabled.

**Interview follow-up**  What if DNS returns several addresses?

Compare the address actually selected by the failing process with the set returned, health of each authorized backend and resolution time. One stale answer can make a failure intermittent.

### When do you need packet evidence?

**Syllabus**  nc · tcpdump · Connectivity investigation using authorized systems

An approved nc connection to a known lab listener tests a transport handshake only. Avoid arbitrary payloads on financial sessions. A bounded, authorized tcpdump trace or a pre-recorded header summary can distinguish repeated SYNs, a reset or a delayed application response. Use minimal capture scope, protect artifacts and align clocks. On a fictional trace SYN at 0 ms, SYN-ACK at 3 ms, ACK at 4 ms and first request at 820 ms, investigate local scheduling, pool waits or TLS preparation before blaming the wire.

**Interview follow-up**  What evidence proves a business acknowledgement?

A validated response correlated by the negotiated order and session identifiers, with the expected application state. A TCP ACK only confirms stream receipt at the transport layer.

### Quick revision

Resolve the name, verify source and route, inspect socket state, then measure the authenticated application exchange.

### Solved practice

**A local readiness endpoint returns 503 in 4 ms. The application reports a stale snapshot. Where do you start?**

Hint — Which layers already responded?

**Solution**  The listener and HTTP path responded. Inspect last snapshot sequence, gap recovery and subscription status. Keep routing disabled until a fresh, reconciled state is available.

**A socket has 900 KiB queued, new data arrives at 300 KiB/s and readers drain 450 KiB/s. Estimate clearing time.**

Hint — Keep incoming traffic in the calculation.

**Solution**  Net drain is 150 KiB/s. The initial queue clears in about six seconds if rates stay constant. Recheck oldest age and consumer progress. A falling queue caused by dropped data would invalidate that conclusion.

### Five-stage interview · The port is open but confirmations are slow

Try each question aloud before checking the reasoning. Related practice is in Project 18.

#### 1. A Linux host accepts TCP connections. What remains untested?

A listener can accept a handshake while its worker queue, downstream session or storage path is stalled. Identify the network namespace, peer and port, then compare request timestamps at ingress, application dispatch and acknowledgment. Keep diagnostics bounded on the authorized lab host.

#### 2. Which read-only observations separate routing from listener state?

Use ip route get with the approved peer address to inspect the selected interface and source. Use ss -lnt for listeners and ss -tin for established sockets. A successful name lookup with getent hosts shows the local resolver answer. It cannot establish which address the existing process used.

#### 3. An established socket’s receive queue grows 120 KiB each second. What do you measure?

Take timestamped samples. If ingress is 500 KiB/s and the application drains 380 KiB/s, an extra 600 KiB accumulates in five seconds before backpressure. Check worker scheduling, CPU throttling, read-loop progress and downstream blocking against the same interval.

#### 4. A colleague sees high Send-Q at the other end. Is that contradictory?

Both may occur when the receiver stops draining data. Inspect advertised windows, retransmissions and the peer’s processing times. Distinguish an established socket’s queued bytes from a listening socket’s pending connections. Compare both directions before attributing the delay to packet loss.

#### 5. Would increasing socket buffers fix the incident?

Larger buffers can absorb a short burst but lengthen waits under a sustained deficit. Contain flow, restore consumer throughput and verify that oldest age and queue depth decline together. Reconcile requests already written before reconnecting or retrying.

### Further reading

- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [curl / Command options](https://curl.se/docs/manpage.html)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-11-10"></a>

## 11.10  Services and Scheduling

A service starts interactively and fails at boot. Compare its effective execution contract with the working invocation.

### Why is the unit environment different?

**Syllabus**  systemd · systemctl · journalctl · Service dependencies · Environment configuration

systemd manages units and dependencies. After orders jobs if both are present. Wants or Requires pulls in another unit with different failure consequences. Neither guarantees a remote dependency is ready. Check the effective unit and drop-ins, User, WorkingDirectory, absolute ExecStart, approved environment files, mounts and restrictions. Shell pipelines are not implicitly interpreted in ExecStart.

~~~bash
systemctl status example-gateway.service --no-pager
systemctl cat example-gateway.service
systemctl show example-gateway.service -p Result -p ExecMainStatus -p NRestarts
journalctl -u example-gateway.service -b --since '10 minutes ago' --no-pager
~~~

Limit sensitive output. Use journal boot and time filters to distinguish the first failure from later restart noise. Unit file edits require manager reload before new definitions apply. Application configuration may have a separate reload contract.

**Interview follow-up**  Should an active service receive orders?

Only after business readiness. A simple service can be active before startup work completes. Notification-based readiness also depends on what the application verifies.

### How do you handle a restart storm?

**Syllabus**  Startup failures · Restart policies

Read the earliest exit cause, status and elapsed runtime. Separate an invalid executable or unreadable config from a dependency timeout. Restart on appropriate failures with delay and rate limits. Repeated startup can amplify a database outage or repeatedly submit uncertain work. Pause automation under the incident procedure, restore the known configuration and test one instance through reconciliation.

**Interview follow-up**  When might restarting be dangerous?

If another instance still owns the session or outbound intent was persisted without a known outcome. Establish single ownership before activation.

### Why did a scheduled report miss the market close?

**Syllabus**  cron · crontab · Scheduling errors · Time zones · logrotate

A user crontab usually has minute, hour, day of month, month and day of week followed by command. System crontabs also identify the user. A weekday rule knows nothing about exchange holidays. Verify daemon time zone and daylight-saving behavior, sparse PATH, working directory, quoting, output destination and overlap control. Test a duplicate invocation for the same business date.

logrotate can rename, compress and expire logs. Prefer a supported reopen after rotation. Copy-and-truncate can lose writes in the copy window. Match ownership of the new file, retention and downstream reader behavior. Record completion separately from scheduling.

**Interview follow-up**  Why did a job marked successful produce yesterday’s figures?

It may have read the last available file after the current producer failed. Validate the business date, row count, checksum and upstream completion marker before publication.

### Quick revision

Separate activation, readiness, scheduled launch and verified output. Tie each to a dated business control.

### Solved practice

**At 18:00 a weekday job starts, finishes at 18:17 and another trigger fires at 18:10. What protects the report?**

Hint — Separate mutual exclusion from durable identity.

**Solution**  Use one lock across the run and a durable report key for business date and revision. Reject or queue the overlap, publish atomically and alert if no verified result exists by cutoff.

### Further reading

- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [GNU / Core utilities](https://www.gnu.org/software/coreutils/manual/coreutils.html)

---

<a id="ch-11-11"></a>

## 11.11  Advanced Troubleshooting

A gateway still answers its local health check but accepts no new sessions. Diagnose the failure at the resource or thread that must advance.

### How do you prove file descriptor exhaustion?

**Syllabus**  strace · ltrace overview · lsof · ulimit · Resource limits · File descriptor exhaustion

EMFILE indicates a process descriptor limit. ENFILE indicates a system-wide file table constraint. Check the running process’s /proc/PID/limits and descriptor counts. ulimit -n in your shell describes that shell’s limit. Compare soft and hard limits with systemd LimitNOFILE. Classify sockets, pipes, files and anonymous descriptors with lsof and sample their growth over time.

In an isolated replica a short strace can expose accept returning EMFILE or read waiting on a descriptor. ltrace can show selected calls through dynamic library boundaries and may miss inlined or static calls. Both can perturb latency and disclose data. Start with counters and scope any tracing to approved, redacted diagnostics.

**Interview follow-up**  Why might raising the limit only postpone an outage?

At 20 leaked descriptors per minute, 2,000 additional slots buy about 100 minutes. Find the missing close on timeout and exception paths and test that counts return to baseline.

### How do you distinguish a crash from an external kill?

**Syllabus**  Core dumps · dmesg · Kernel messages

Correlate supervisor exit information with kernel messages from dmesg or journalctl -k for the same boot. Check OOM events, hardware faults, service watchdog and deployment history. A core dump may preserve program state after selected fatal signals, subject to limits, handler and storage policy. A missing dump does not prove a clean exit. Keep matching build identifiers and debugging symbols, restrict access and remove client data from reports.

**Interview follow-up**  What should be saved first?

UTC interval, boot ID, PID and start time, release and configuration, exact exit reason, queue checkpoints and immutable links to authorized diagnostics.

### What do repeated thread samples tell you?

**Syllabus**  Process hangs · Thread investigation · Performance profiling fundamentals

Sample thread states, waits and progress several times. A stable wait inside a socket read may be expected for an idle receiver. The same wait on a critical consumer while its queue grows requires a dependency trace. Map locks to owners, compare CPU samples with elapsed-time profiles and test whether the oldest request advances. CPU profiling can miss blocked time entirely.

**Hypothesis test**  Freeze incident interval → Measure useful progress → Identify blocking resource → Check owner → Mitigate safely → Verify catch-up

**Interview follow-up**  How would you detect a livelock?

Threads repeatedly run and change state but retry counts rise while completions flatline. Inspect conflicting retry paths and enforce arbitration or bounded backoff.

### Quick revision

Diagnose a stall using resource limits, repeated thread evidence and business progress over the same interval.

### Solved practice

**Descriptors rise from 1,000 to 1,600 in 10 minutes. Soft limit 4,096. Estimate the remaining time.**

Hint — Use the observed growth slope.

**Solution**  At 60/min the 2,496 remaining slots last 41.6 minutes if growth continues. Allow reserve for recovery and measure by descriptor class immediately.

### Further reading

- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

---

<a id="ch-11-12"></a>

## 11.12  Production Exercises

In a senior interview, lead with order safety, affected scope and the next observation that could disprove your theory. Use these eleven incidents as short drills.

### What would you do in the first two minutes of a stalled opening?

**Syllabus**  Application not starting · Application running but unresponsive · High CPU · High memory

Establish whether new orders, cancels and execution reports are affected independently. Preserve identifiers, last confirmed state and a common UTC interval. Escalate loss of control over live risk immediately. Compare a healthy instance before taking a disruptive action.

| Symptom | Discriminating evidence | Response and proof |
|---|---|---|
| Fails to start | First journal error before retries, changed release or unit | Restore known artifact or dependency. Verify initialization and actual readiness |
| Alive but hung | Queue age rising and identical blocked stacks | Restore dependency or break contention under control. Prove offsets advance |
| CPU high | One hot thread versus all cores, quota and completions | Limit optional work. Compare throughput and p99 against baseline |
| Memory high | Anonymous growth, cache, cgroup events and backlog | Bound buffers and drain safely. Confirm live set plateaus through a repeat burst |

**Interview follow-up**  Why preserve the last confirmed state?

It defines the boundary for replay and external reconciliation. Restarting before recording it can turn a local delay into an uncertain business outcome.

### How do you distinguish deployment and capacity failures?

**Syllabus**  Disk full · Inode exhaustion · Port already in use · Permission denied · Missing shared library

Check the failing operation and error code before changing permissions or storage. For a library issue use the build manifest and readelf -d on the approved artifact to identify declared dependencies. Compare the service image and loader paths. An existing executable may reference a missing interpreter.

| Symptom | Test | Controlled recovery |
|---|---|---|
| Disk full | df on exact mount and lsof for unlinked files | Restore space without losing journals and prove durable writes |
| Inodes exhausted | df -i low while blocks remain free | Apply approved small-file retention and verify creation |
| Address in use | ss listener with exact family and bind address | Identify intended owner and prevent two live gateways |
| Permission denied | Service identity, ancestor search, ACL and labels | Correct only the missing permission and retest |
| Missing shared library | Loader error and release dependency mismatch | Restore the compatible package and test startup in staging |

**Interview follow-up**  What if the port owner is a healthy older instance?

Treat this as an ownership or deployment problem. Verify which instance is authorized, drain and transfer ownership through the deployment plan.

### How would you explain a killed process followed by slow trading?

**Syllabus**  Process killed unexpectedly · Trading application slowdown

A worker disappears at 09:30:05. Its cgroup oom_kill counter increases and a kernel event names the worker. The replacement begins replay. Input is 6,000/s, replay plus current work can retire 8,000/s and backlog is 90,000. The minimum drain time is 45 seconds. During replay inspect sequence continuity, duplicate suppression, queue age, risk state and journal latency. A second restart would discard progress.

Report confirmed facts separately from cause. Memory growth may follow a slow consumer or a leak. Preserve evidence, reduce optional load, validate counts against broker reports and retest under the same burst size. State owner and next update time.

**Interview follow-up**  How do you close the incident?

Show normal tail latency over a representative interval, zero unexplained execution breaks, recovered resource headroom and a tested prevention action with an owner.

### Quick revision

For each symptom give two plausible causes, a discriminating observation, reversible mitigation and a measurable exit condition.

### Solved practice

**During recovery input rises to 8,500/s while capacity stays at 8,000/s. Can the team retain the 45-second estimate?**

Hint — Check the sign of spare capacity.

**Solution**  No. Backlog grows 500/s. Protect critical flows, apply approved admission controls or add correctly partitioned capacity, then remeasure spare throughput before publishing a new estimate.

### Further reading

- [systemd / Service units and restart policy](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [Linux kernel / Process and memory statistics](https://docs.kernel.org/filesystems/proc.html)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)
- [Linux man-pages / System interfaces](https://man7.org/linux/man-pages/)

### Mock interview • The missing acknowledgement

At the 09:30 New York open a client submits K17, a buy for 1,000 ALD shares with a $25 limit. The client times out after 500 ms. The gateway unit is active. New connections succeed. One thread uses 99% of a logical CPU and queue age is rising.

#### Scenario • What would you tell the desk before touching the gateway?

K17 has an unknown outcome. I would hold any automatic repeat and ask trading control to preserve the potential 1,000-share exposure. I would establish whether cancels and execution reports are affected, record the request and session IDs, compare an unaffected gateway and agree on an update deadline. An active process and listening port say little about the order. I would capture per-thread CPU, blocked tasks, queue progress, current release and the first anomalous log entries before a restart could erase evidence.

**Follow-up**  What would change your decision to keep the process running?

A defined safety limit such as loss of cancel control can require an immediate approved failover. Fence the old writer and preserve independent order status. Resource pressure alone does not establish that a second active session is safe.
