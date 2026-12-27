# TradePrep  /  Technical interview guide

Subjects 11–20  •  26 December 2026

Each subject includes a five-stage interview and a worked variation. Find the interview by searching for its heading. Study one lesson, reconstruct the example independently and answer the interview prompts aloud. Subjects 03–20 use interview questions as section headings. The explanation below each question is its model answer. Follow-ups probe the next level of reasoning. The website lets you rehearse these questions with the answers hidden.

The commands use fictional inputs. Run code only in a private practice environment. Linux examples assume GNU tools and systemd where indicated. SQL uses MySQL 8.0 as the reference, with portable practice queries. See Syllabus → Practice files in the reader for seven downloadable examples.

## Contents

### 11  Linux and Unix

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

### 12  Operating Systems

- [12.01–05  Kernel boundaries, system calls and interrupts](#ch-12-01)

- [12.06–12  Tasks, context switches and scheduling policy](#ch-12-06)

- [12.13–18  Shared state and synchronization](#ch-12-13)

- [12.19–21  Deadlock, starvation and livelock](#ch-12-19)

- [12.22–26  Interprocess communication](#ch-12-22)

- [12.27–34  Address translation, paging and allocation](#ch-12-27)

- [12.35–39  Filesystem durability and asynchronous I/O](#ch-12-35)

- [12.40–41  Designing and diagnosing a trading process](#ch-12-40)

### 13  Bash and Shell Scripting

- [13.01–06  Interpreter, variables and environment](#ch-13-01)

- [13.07–11  Quoting and arguments](#ch-13-07)

- [13.12–16  Streams, pipelines and exit status](#ch-13-12)

- [13.17–25  Branches, loops and function contracts](#ch-13-17)

- [13.26–34  Arrays, patterns and safe file reading](#ch-13-26)

- [13.35–39  Streaming text and filename pipelines](#ch-13-35)

- [13.40–46  Failure handling, locks and concurrent jobs](#ch-13-40)

- [13.47–53  Running a script as a production job](#ch-13-47)

- [13.lab  Twelve Bash checks on a fictional trading day](#ch-13-lab)

### 14  SQL and MySQL

- [14.01  SQL Fundamentals](#ch-14-01)

- [14.02  Query Fundamentals](#ch-14-02)

- [14.03  Aggregate Functions](#ch-14-03)

- [14.04  Joins](#ch-14-04)

- [14.05  Subqueries and CTEs](#ch-14-05)

- [14.06  Window Functions](#ch-14-06)

- [14.07  String and Date Functions](#ch-14-07)

- [14.08  Advanced SQL](#ch-14-08)

- [14.09  MySQL Architecture](#ch-14-09)

- [14.10  Indexes](#ch-14-10)

- [14.11  Transactions and Locking](#ch-14-11)

- [14.12  Query Optimization](#ch-14-12)

- [14.13  MySQL Administration Fundamentals](#ch-14-13)

- [14.14  Trading Database Practice](#ch-14-14)

- [14.lab  Sixteen trading database investigations](#ch-14-lab)

### 15  Database Management Systems

- [15.01–06  Database models and entity relationships](#ch-15-01)

- [15.07–12  Keys, integrity and time-dependent identity](#ch-15-07)

- [15.13–19  Normalization by worked decomposition](#ch-15-13)

- [15.20–24  Transactional and analytical storage](#ch-15-20)

- [15.25–30  Concurrency, conflicts and recovery](#ch-15-25)

- [15.31–36  Replication, sharding and partition behavior](#ch-15-31)

- [15.37–42  Distributed commit, pools, caches and continuity](#ch-15-37)

- [15.43–45  Financial precision and ledger design](#ch-15-43)

### 16  MongoDB

- [16.01–06  Documents, BSON and event identity](#ch-16-01)

- [16.07–10  Embedding, references and document versioning](#ch-16-07)

- [16.11–17  Queries, array matching and pagination](#ch-16-11)

- [16.18–20  Updates, upserts and bulk recovery](#ch-16-18)

- [16.21–26  Aggregation and enrichment](#ch-16-21)

- [16.27–30  Arrays, facets and running balances](#ch-16-27)

- [16.31–37  Indexes, expiry and explain plans](#ch-16-31)

- [16.38–45  Replica elections and read guarantees](#ch-16-38)

- [16.46–50  Transactions and sharded routing](#ch-16-46)

- [16.51–56  Recovery, diagnosis and a versioned routing lab](#ch-16-51)

### 17  Python Programming

- [17.01  Python Fundamentals](#ch-17-01)

- [17.02  Collections](#ch-17-02)

- [17.03  Control Flow](#ch-17-03)

- [17.04  Functions](#ch-17-04)

- [17.05  Object-Oriented Programming](#ch-17-05)

- [17.06  Exception Handling](#ch-17-06)

- [17.07  Files and Data Processing](#ch-17-07)

- [17.08  Advanced Python](#ch-17-08)

- [17.09  Python Standard Libraries](#ch-17-09)

- [17.10  Testing and Code Quality](#ch-17-10)

- [17.11  Coding practice with a trade ledger](#ch-17-11)

### 18  Python Automation

- [18.01–05  Designing an operational command-line tool](#ch-18-01)

- [18.06–09  Streaming logs, CSV and JSON](#ch-18-06)

- [18.10–13  FIX parsing, sequence and lifecycle reconstruction](#ch-18-10)

- [18.14–15  Timestamp normalization and incident ordering](#ch-18-14)

- [18.16–19  Database adapters, parameters and resource ownership](#ch-18-16)

- [18.20–27  REST clients, streams and safe retries](#ch-18-20)

- [18.28–36  pandas reconciliation and Excel reporting](#ch-18-28)

- [18.37–41  Operational monitoring and bounded processing](#ch-18-37)

- [18.42–45  Secure deployment and failure recovery](#ch-18-42)

- [18.lab  Ten Python automation projects](#ch-18-lab)

### 19  Computer Networking

- [19.01–07  From an order message to an Ethernet frame](#ch-19-01)

- [19.08–13  IPv4, IPv6 and subnet arithmetic](#ch-19-08)

- [19.14–20  Routing, switching, translation and sockets](#ch-19-14)

- [19.21–24  TCP establishment and byte accounting](#ch-19-21)

- [19.25–31  Windows, retransmission and small writes](#ch-19-25)

- [19.32–35  Socket state and half-open recovery](#ch-19-32)

- [19.36–39  UDP distribution and market data fan-out](#ch-19-36)

- [19.40–44  Name service, address configuration and TLS](#ch-19-40)

- [19.45–50  Firewalls, proxies and private links](#ch-19-45)

- [19.51–57  Latency budgets, loss and packet size](#ch-19-51)

- [19.58–64  Interpreting connection errors and trace evidence](#ch-19-58)

- [19.65–67  FIX outages, multicast loss and latency engineering](#ch-19-65)

### 20  REST APIs and Integrations

- [20.01–07  Client, server and resource contracts](#ch-20-01)

- [20.08–12  HTTP methods and business intent](#ch-20-08)

- [20.13–19  Parameters, representations and error classification](#ch-20-13)

- [20.20–24  Authentication, authorization and credentials](#ch-20-20)

- [20.25–29  OAuth, OpenID Connect, JWT and HTTPS](#ch-20-25)

- [20.30–33  Stable pagination and shared rate limits](#ch-20-30)

- [20.34–38  Deadlines, jitter and idempotent writes](#ch-20-34)

- [20.39–42  Push delivery, polling and stream recovery](#ch-20-39)

- [20.43–47  Versioning, OpenAPI and reproducible client tests](#ch-20-43)

- [20.48–50  Python integration, failures and monitoring](#ch-20-48)

- [20.51–54  REST, FIX, WebSocket, SOAP and gRPC](#ch-20-51)

- [20.55–58  Order API design and a lost-response incident](#ch-20-55)

- [Mock interview • The missing acknowledgement](#incident)

# Subject 11  /  Linux and Unix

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

# Subject 12  /  Operating Systems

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

# Subject 13  /  Bash and Shell Scripting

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

# Subject 14  /  SQL and MySQL

---

<a id="ch-14-01"></a>

## 14.01  SQL Fundamentals

Use MySQL 8.0 with InnoDB for the engine-specific notes. The downloadable practice database in 14.14 also uses a portable subset so you can rehearse the queries locally.

### How does a request become rows?

**Syllabus**  SQL execution model · Tables · Rows · Columns · Data types · Schemas

A schema groups tables and other database objects. In MySQL database and schema are commonly interchangeable. A table represents records at a defined grain. orders has one row per order and executions one per delivery. Columns constrain the domain. Store identifiers with meaningful leading zeros as text, quantities in suitable integers or fixed precision, and money with explicit currency and scale. Enforce identity with a key rather than relying on apparent row order.

The server parses a statement, resolves names and privileges, considers plans using statistics, executes operators and asks the storage engine for rows under the relevant transaction view. A result is unordered without an outer ORDER BY.

**Interview follow-up**  Why choose DECIMAL over FLOAT for a price?

Decimal fractions such as 0.1 need not have exact binary representations. Choose precision for worst-case aggregates and state how fractional amounts round. Scaled integers also work with a fixed instrument scale.

### Which SQL operations belong in one transaction?

**Syllabus**  DDL · DML · DQL · DCL · Transaction control

Data definition language (DDL) defines objects. Data manipulation (DML) adds, updates or removes rows. SELECT is often taught as data query language (DQL). GRANT and REVOKE control privileges. Transaction control sets the unit of commitment. Reserve an execution identity, record the trade and update its local effect together. Error handling must roll back the whole intended unit.

~~~sql
START TRANSACTION;
UPDATE positions SET qty=qty+10
 WHERE account_id=7 AND symbol='ALD';
SELECT ROW_COUNT() AS changed_rows;
ROLLBACK;
~~~

In the exercise this would temporarily move ALD from 820 to 830 then roll back. A real application must first prove the execution is new and verify exactly one intended row changed. A missing row cannot be ignored.

**DCL and permission boundaries**  Data control language includes granting and revoking privileges. A reconciliation reader needs scoped SELECT on approved views. A migration identity needs separate authority to change schema. Inspect SHOW GRANTS for the current training user and verify effective roles. A report that works only under the migration account has an access-design defect.

**Interview follow-up**  Can transaction control undo an external trade?

No. A broker acceptance lives outside the database. Persist intent and correlate external acknowledgement before retrying.

### How do DELETE, TRUNCATE and DROP behave differently?

**Syllabus**  CREATE, ALTER, DROP · INSERT, UPDATE, DELETE · SELECT · TRUNCATE · DELETE versus TRUNCATE versus DROP

CREATE defines a table and ALTER changes its structure. These operations can require metadata locks even when data changes are online. INSERT adds rows and UPDATE changes selected values. DELETE can filter by predicate and InnoDB can roll it back before commit. TRUNCATE removes all rows, typically resets AUTO_INCREMENT, has foreign-key restrictions and bypasses DELETE triggers. DROP removes the object definition as well. Ordinary permanent-table DDL such as TRUNCATE or DROP causes implicit commits in MySQL. Atomic DDL concerns crash safety and does not give the caller a transaction undo button.

**Interview follow-up**  How do you make a large retention change safer?

Verify the approved policy, backups, dependencies and predicate with read-only checks. Use bounded indexed batches, rate limits and independently reconciled counts. Avoid unbounded changes on a hot table.

### Quick revision

Define row grain, identifier and unit before choosing types. Identify implicit commits before relying on rollback.

### Solved practice

**A developer starts a transaction, updates positions, truncates an unrelated permanent table, then rolls back. What survives?**

Hint — Consider where an implicit commit occurs.

**Solution**  The update can be committed before TRUNCATE. The truncate itself is not reversed by the later rollback. Verify actual state and use approved recovery. Never test this on business data.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Implicit commits](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)

---

<a id="ch-14-02"></a>

## 14.02  Query Fundamentals

Build a stable order blotter. The example asks for a page of orders from one account, with unknown values handled explicitly.

### How do predicates change the population?

**Syllabus**  SELECT · DISTINCT · Aliases · WHERE · AND, OR, NOT · IN · BETWEEN · LIKE · Wildcards

SELECT chooses expressions. Aliases describe results. DISTINCT removes duplicate result tuples, which can accidentally collapse two orders with identical visible fields. WHERE keeps true predicates only. AND binds more tightly than OR. Always parenthesize mixed logic around an account restriction. IN represents membership, BETWEEN includes both endpoints and NOT negates a condition subject to unknown values.

LIKE uses percent for zero or more characters and underscore for one character. Escaping and collation determine literal and case matching. A leading wildcard usually removes the opportunity for an ordinary prefix range search.

~~~sql
SELECT order_id AS ticket, symbol, qty
FROM orders WHERE account_id=7
 AND (symbol IN ('ALD','BRK') OR symbol LIKE 'X_')
 AND qty BETWEEN 100 AND 500
ORDER BY sent_ms DESC,order_id DESC LIMIT 2 OFFSET 0;
~~~

**Interview follow-up**  Which rows appear from the fixture?

104 then 103. Order 102 also qualifies but is on the next page. Order 101 exceeds the quantity range.

### Why can page two repeat an order?

**Syllabus**  ORDER BY · LIMIT · OFFSET

LIMIT bounds output and OFFSET skips rows. Without a unique ordering key ties can reorder. With concurrent inserts, even stable sorts can shift page boundaries. For descending order continue below the last pair using sent_ms less than the last time, or equal time and smaller order_id. Index by account, sent_ms and order_id. Use a common snapshot or immutable cutoff for an exact export.

**Interview follow-up**  Why does a large offset get slower?

The engine may locate and discard many preceding rows. A seek predicate can begin near the continuation key, subject to plan and selectivity.

### What is SQL’s third truth value?

**Syllabus**  NULL · IS NULL · COALESCE · IFNULL · CASE · Type conversion · Logical query processing order

NULL means absent or unknown. Equality to NULL yields unknown. Test IS NULL or IS NOT NULL. COALESCE returns the first non-null argument and IFNULL offers two choices in MySQL. CASE can preserve an explicit unknown branch. Casting a text identifier to a number can collapse different strings and prevent efficient indexed lookup. Validate the domain before CAST.

Think FROM and joins, WHERE, GROUP BY, HAVING, window calculations, projection, DISTINCT, ORDER BY and limiting. This logical order explains why a SELECT alias typically cannot be referenced in the same WHERE. MySQL permits some alias uses in HAVING and ordering. Physical execution can differ.

**Interview follow-up**  When should an absent value become zero?

An absent matching fill count for a fully observed order can mean zero. An unavailable price is unknown and setting it to zero creates fictitious losses.

### Quick revision

Keep account scope explicit, preserve unknowns and choose a unique order for every page.

### Solved practice

**An order has NULL broker Comment. Does WHERE Comment <> 'HOLD' keep it?**

Hint — Apply three-valued logic.

**Solution**  No. The comparison is unknown. If policy includes missing comments, use Comment IS NULL OR Comment <> 'HOLD' inside parentheses under the account filter.

### Further reading

- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-14-03"></a>

## 14.03  Aggregate Functions

A dashboard reports average price $24.975 for order 101. Check its denominator and the number of times each economic event entered the calculation.

### What exactly does each aggregate count?

**Syllabus**  COUNT · SUM · AVG · MIN · MAX

COUNT(*) counts rows. COUNT(column) ignores NULL. SUM, AVG, MIN and MAX consider non-null values. On an empty population without grouping, COUNT returns zero while SUM returns NULL. AVG(price) gives equal influence to every row. Multiply quantity by price, sum consideration and divide by the sum of eligible quantity for a weighted result. Reject or separately report missing prices so numerator and denominator cover the same fills.

Order 101 has 400 at $24.95 and 600 at $25. The simple average is $24.975, but (9,980 + 15,000) / 1,000 gives $24.98. Counting the replay changes both the size and price.

**Interview follow-up**  Would AVG(DISTINCT price) solve replay?

No. Two independent executions can have identical prices. Deduplicate on an approved event key before aggregating economic attributes.

### How do you calculate a desk-level rate?

**Syllabus**  GROUP BY · HAVING · Conditional aggregation · Multiple-level aggregation

WHERE filters input rows. GROUP BY forms groups and HAVING filters groups after aggregation. Conditional sums let the same scan produce multiple counts. For a desk rate, add numerators and denominators across groups before dividing. Averaging percentages gives small groups equal weight.

~~~sql
SELECT broker_id,COUNT(*) AS tickets,
 SUM(CASE WHEN side='B' THEN qty ELSE 0 END) AS buy_qty
FROM orders WHERE trade_day='2026-06-15'
GROUP BY broker_id HAVING COUNT(*)>=2 ORDER BY broker_id;
~~~

The fixture gives two tickets each, with buy quantities 1,200 for broker 1 and 100 for broker 2.

**Interview follow-up**  What changes with a group that has no data?

It produces no group row. Start from a complete dimension table and left join summaries if zero-activity brokers must appear.

### Why can an apparently valid GROUP BY be wrong?

**Syllabus**  NULL handling · DISTINCT aggregation · GROUP BY errors

COUNT(DISTINCT exec_id) ignores NULL and collapses equal IDs even if their accounts differ. Define identity scope first. Under ONLY_FULL_GROUP_BY selected unaggregated expressions generally must be grouping keys or functionally dependent on them, subject to MySQL’s rules. Selecting a free order ID next to MAX(at_ms) is not a reliable latest-row query. Rank the rows and define the tie rule.

**Interview follow-up**  Why is SUM(DISTINCT qty) dangerous?

It treats two trades of 100 as a single 100. Distinct quantities and distinct events are different populations.

### Quick revision

State the population, event identity, group grain, numerator, denominator and missing-data policy.

### Solved practice

**One broker fills 9 of 10 and another 10 of 100. Calculate combined fill rate.**

Hint — Add quantities first.

**Solution**  19/110 is about 17.27%. The mean of 90% and 10% is 50%, answering a different question about the average broker.

### Further reading

- [MySQL 8.0 / Aggregate functions](https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)

---

<a id="ch-14-04"></a>

## 14.04  Joins

Reconcile two systems without losing unmatched records or manufacturing extra fills. Predict row counts before writing the join.

### How do you preserve unmatched events from both ledgers?

**Syllabus**  INNER JOIN · LEFT JOIN · RIGHT JOIN · FULL OUTER JOIN concepts · MySQL alternatives for FULL OUTER JOIN

An inner join retains matching pairs. LEFT preserves unmatched left rows with null extensions and RIGHT is the mirror. A conceptual FULL OUTER JOIN preserves both populations. MySQL 8.0 lacks that native join. Build the union of business keys and left join each prevalidated side, as in Q08, or combine a left join with only unmatched right rows using UNION ALL. Test a non-null key to detect absence.

~~~sql
SELECT o.order_id,f.exec_id FROM orders o
LEFT JOIN own_fills f ON f.order_id=o.order_id
ORDER BY o.order_id,f.exec_id;
~~~

This returns five rows for four orders because 101 has two fills and 103 contributes one unmatched row.

**Interview follow-up**  Why avoid an unqualified UNION of the two halves?

It removes equal projected rows, potentially hiding separate events. Make the two branches disjoint and keep multiplicity.

### How does a correct join multiply money?

**Syllabus**  CROSS JOIN · SELF JOIN · Multiple-table joins · Composite join conditions · Join cardinality · Duplicate multiplication

A cross join pairs every row and is useful for a small date-by-broker calendar. A self join gives two roles to one relation, such as child and parent. A composite join must match every part of identity, including day and session when IDs repeat. First determine one-to-one, one-to-many or many-to-many cardinality.

An order with two fills and three status events gives six pairs if both children join on order ID. The sum of fill quantity triples. Aggregate each child to the requested grain before joining. For fill-level allocations, use the execution key. A foreign key ensures a parent exists but cannot make its children unique.

**Interview follow-up**  How do you catch multiplication early?

Compare row counts, distinct parent counts and invariant sums after each join. Include repeated legitimate quantities so a mistaken DISTINCT cannot hide the bug.

### Where does the right-side filter belong?

**Syllabus**  Filtering in ON versus WHERE · Missing matching records · Anti-joins · Semi-joins

A predicate in ON decides which records match. A WHERE predicate requiring a right-side value drops null-extended rows. To retain every order with its ACK if any, include the ACK condition in ON. To require existence without multiplying a parent, use EXISTS as a semi-join. For missing matches use NOT EXISTS as an anti-join. Multiple ACKs may need a pre-aggregated first timestamp.

**Interview follow-up**  What if the ACK filter is put in WHERE with OR event_id IS NULL?

An order with only a SENT event has a match before filtering, so no null extension is generated. It still disappears. Constrain the match first.

### Quick revision

Write the grain on each side and the population that must survive. Reconcile totals after every expansion.

### Solved practice

**One order has three fills, two allocations per fill and four order events. How many rows arise when allocations join correctly but events join by order?**

Hint — Count independent branches.

**Solution**  Three times two times four gives 24 rows. A fill appears eight times. Aggregate events and allocations separately before summing fill-level amounts.

### Further reading

- [MySQL 8.0 / JOIN](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)

---

<a id="ch-14-05"></a>

## 14.05  Subqueries and CTEs

Interviews often ask for orders with no execution or all descendants of a parent. The intended result shape determines the right subquery.

### How do scalar, multirow and correlated subqueries differ?

**Syllabus**  Scalar subqueries · Multiple-row subqueries · Correlated subqueries · EXISTS

A scalar subquery supplies one value. No row yields NULL and more than one row is an error in MySQL. An aggregate such as MAX normally supplies one row without GROUP BY. A multirow subquery supplies a set for membership or a derived relation. A correlated subquery refers to the outer row. EXISTS depends only on whether a row qualifies.

~~~sql
SELECT o.order_id FROM orders o WHERE EXISTS
 (SELECT 1 FROM own_fills f WHERE f.order_id=o.order_id AND f.qty>=400);
~~~

Order 101 appears once despite having two qualifying executions. A logical per-row dependency does not force a literal nested execution. Inspect the optimized plan.

**Interview follow-up**  Why avoid LIMIT 1 to silence a duplicate error?

Without an explicit selection rule it hides ambiguity. Establish uniqueness or order by the true business priority with a deterministic tie break.

### Why can NOT IN lose every unmatched order?

**Syllabus**  NOT EXISTS · IN versus EXISTS · NOT IN and NULL behavior

If the inner set contains NULL, an unmatched value compared against the set may yield unknown rather than true after negation. WHERE discards unknown. Prefer NOT EXISTS with explicit equality and decide how to treat missing outer IDs separately. IN can be clear for a small non-null list. Performance depends on indexes and transformations, not the keyword alone.

**Interview follow-up**  What does 7 NOT IN (3,NULL) produce?

Unknown. Seven differs from three but the unknown element might match. No row passes that predicate alone.

### When does a CTE improve a trading query?

**Syllabus**  Derived tables · Common Table Expressions · Recursive CTEs · Query readability and performance

A derived table lives inside FROM. A common table expression gives a statement-local name to a relation. Separate raw delivery normalization, per-order totals and account reporting. MySQL can merge or materialize eligible expressions. Reuse and readability do not guarantee a cheaper plan.

~~~sql
WITH RECURSIVE steps(n) AS (
 SELECT 1 UNION ALL SELECT n+1 FROM steps WHERE n<4
)
SELECT n FROM steps ORDER BY n;
~~~

The anchor contributes 1. Each iteration reads the prior frontier and stops at 4. For an order tree replace the increment with a child join. Track visited IDs, bound depth, enforce account scope and size the anchor’s path type for later growth.

**Interview follow-up**  Why can a depth limit alone give an incorrect answer?

A cycle can repeat quantities before reaching the cap. Detect the cycle, report incomplete lineage and exclude invalid contributions.

### Quick revision

Choose scalar, membership, existence or a relation intentionally. Treat recursion as a bounded traversal.

### Solved practice

**Orders 1, 2 and 3 exist. The execution order IDs are 1 and NULL. Which result should a missing-fill report return?**

Hint — Compare NOT EXISTS with NOT IN.

**Solution**  For non-null orders return 2 and 3 using NOT EXISTS. Quarantine the execution without an order ID separately. NOT IN can incorrectly return no rows.

### Further reading

- [MySQL 8.0 / Common table expressions](https://dev.mysql.com/doc/refman/8.0/en/with.html)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-14-06"></a>

## 14.06  Window Functions

A window computes over related rows while retaining each input row. This is essential when you need the latest event, cumulative fill or a sequence break.

### How do you rank tied executions?

**Syllabus**  OVER · PARTITION BY · ORDER BY · ROW_NUMBER · RANK · DENSE_RANK

OVER defines a window. PARTITION BY restarts it per key. Its ORDER BY controls computation, while an outer ORDER BY controls presentation. For scores 10, 10, 8 descending, ROW_NUMBER gives 1, 2, 3, RANK gives 1, 1, 3 and DENSE_RANK gives 1, 1, 2. Supply a unique tie-breaker for choosing one winner. Adding that key to a rank intended to preserve economic ties would remove the ties.

**Interview follow-up**  Why filter row number in an outer query?

The WHERE of the same query block runs logically before window computation. Rank inside a derived table or CTE and filter outside.

### How can the final value equal the current value?

**Syllabus**  LAG · LEAD · FIRST_VALUE · LAST_VALUE · NTILE

LAG and LEAD look to neighboring rows in the ordered partition. FIRST_VALUE and LAST_VALUE use the frame. With ordering and the common default frame through the current peer group, LAST_VALUE can return the current value. Specify ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING for the true final value. NTILE(4) assigns near-equal row-count groups and can split ties. It is not a measured latency percentile.

~~~sql
SELECT order_id,event_id,kind,
 at_ms-LAG(at_ms) OVER(PARTITION BY order_id ORDER BY at_ms,event_id) AS step_ms,
 LAST_VALUE(kind) OVER(PARTITION BY order_id ORDER BY at_ms,event_id
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS final_kind
FROM order_events ORDER BY order_id,at_ms,event_id;
~~~

**Interview follow-up**  What does the first delay contain?

NULL. There is no prior observation. Use the known send timestamp for an initial latency if that is the intended boundary.

### How do ROWS and RANGE change a running total?

**Syllabus**  Running totals · Moving averages · Window frames · ROWS versus RANGE

ROWS counts physical ordered rows. RANGE groups by ordering values and can include all peers. For two fills of 40 and 60 at the same timestamp, a default peer-inclusive cumulative sum over time can show 100 on both. A deterministic ROWS frame over time and event ID shows 40 then 100. AVG over ROWS BETWEEN 2 PRECEDING AND CURRENT ROW uses up to three observations, not three minutes.

**Interview follow-up**  How do you avoid using later data in a replay?

Order by information available at the simulated cutoff and use a backward-looking frame. Late corrections must retain receipt times.

### How do you identify gaps and islands?

**Syllabus**  Latest record per group · Deduplication · Gaps and islands

Rank descending by authoritative sequence and a deterministic revision within each order to obtain current state. For duplicate deliveries, compare payloads before choosing a survivor. For gaps sort distinct observed sequences per direction and epoch. A difference above one defines a missing interval. For consecutive integer islands the difference between a unique sequence and ROW_NUMBER stays constant within an uninterrupted run.

**Interview follow-up**  What can an internal-gap query miss?

A missing prefix or suffix needs an independently known starting value and terminal high-water mark. A deliberate protocol gap fill changes interpretation.

### Quick revision

Choose the grain, partition, order, tie rule and frame explicitly. Equal timestamps do not imply a single event.

### Solved practice

**Observed unique sequences are 7, 8, 11, 12, 13. Find the islands and missing interval.**

Hint — Subtract ranks starting at one.

**Solution**  The differences are 6, 6, 8, 8, 8. The islands are 7–8 and 11–13, with 9–10 unobserved. Confirm session resets before requesting recovery.

**An order has fills of 5, 5 and 7. A join doubles each row. What do SUM and SUM(DISTINCT qty) show?**

Hint — Compare values with execution identities.

**Solution**  The joined sum is 34 and the distinct-quantity sum is 12. Both are wrong. Preserve the three scoped execution keys before joining or aggregate the child relation first. The expected quantity is 17.

### Five-stage interview · A running fill total jumps ahead

Try each question aloud before checking the reasoning. Related practice is in Project 16.

#### 1. Two fills share the same millisecond. Why might the first already show the full quantity?

A window ordered only by timestamp can group peers under a RANGE frame. A cumulative aggregate may then include both rows. I would define whether the report needs one value per timestamp or one value after each execution.

#### 2. For quantities 30 and 20 at time t followed by 10 at t+1, what are the two valid results?

A peer-inclusive total can show 50, 50, 60. With a unique event sequence ordering the 30 first, event-by-event totals are 30, 50, 60. If the source supplies no order among peers, a stable display tie-break cannot establish economic causality.

#### 3. What expression would you put in MySQL 8?

Use SUM(qty) OVER (PARTITION BY order_id ORDER BY event_time, event_seq ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW). Make the partition reflect the complete order identity. Use an outer ORDER BY as well when presenting the rows.

#### 4. A later allocation join doubles the cumulative figure. How do you isolate it?

Count rows and distinct execution keys at each join. Aggregate allocations to execution grain or calculate the window before joining. Two accounts per execution can multiply amounts even when no execution is duplicated at source. DISTINCT on quantity would also collapse legitimate equal fills.

#### 5. When would you replace the window with a stored projection?

Use a window for reproducible investigation over bounded history. A high-rate dashboard may need incremental state with an event watermark and a correction policy. Inspect the actual plan and sort footprint on realistic partitions. Periodically reconcile stored totals against an independent window query.

### Further reading

- [MySQL 8.0 / Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-14-07"></a>

## 14.07  String and Date Functions

A desk needs all orders from the local opening hour. Preserve identifiers and convert the bounds once, with the time zone and date stated.

### How can string cleanup change identity?

**Syllabus**  CONCAT · SUBSTRING · LENGTH · CHAR_LENGTH · TRIM · REPLACE · UPPER and LOWER · Pattern matching · Regular expressions

CONCAT builds display labels and in MySQL returns NULL if an input is NULL. SUBSTRING uses one-based positions for positive offsets. LENGTH counts bytes and CHAR_LENGTH characters. A multibyte character can occupy several bytes. TRIM removes boundary spaces by default, REPLACE substitutes matching substrings, and UPPER or LOWER can implement approved case normalization. Preserve raw values alongside normalized ones.

~~~sql
SELECT CONCAT('ord-',order_id) AS label,SUBSTRING(symbol,1,2) AS prefix,
 LENGTH(symbol) AS bytes_n,CHAR_LENGTH(symbol) AS chars_n
FROM orders WHERE REGEXP_LIKE(symbol,'^[A-Z]{3}$','c');
~~~

A constrained prefix LIKE can use an index more readily than an arbitrary regular expression. Match case and collation to the counterparty contract. Use parameters for supplied values.

**Character length versus wire length**  In a utf8mb4 column containing a single precomposed é, CHAR_LENGTH returns 1 and LENGTH returns 2 bytes. Check lengths before normalizing. The visually similar sequence of e plus a combining accent has a different representation. Retain raw client IDs and follow the agreed case and whitespace semantics before using TRIM or UPPER in matching.

**Interview follow-up**  Why might trimming a client ID merge orders?

Some profiles treat trailing characters or letter case as significant. Check comparison collation, data type and canonicalization policy before enforcing uniqueness.

### What is the difference between DATETIME and TIMESTAMP?

**Syllabus**  DATE · DATETIME · TIMESTAMP

DATE stores a calendar date. DATETIME stores calendar fields without automatic time-zone conversion. MySQL TIMESTAMP converts between session time zone and UTC and has a narrower range in 8.0. Set the session zone explicitly and declare required fractional precision such as DATETIME(6). Keep the original source offset, UTC instant and exchange business date when needed. A local wall time can be ambiguous during a fall-back hour.

**Interview follow-up**  Why can the same stored event display differently in two clients?

Sessions using different time zones render a TIMESTAMP differently. Compare session settings, type and a known UTC value before altering data.

### How should you filter an intraday interval?

**Syllabus**  DATE_ADD · DATE_SUB · DATEDIFF · TIMESTAMPDIFF · Date formatting · Time-zone conversion · Intraday trading windows

DATE_ADD and DATE_SUB shift calendar values. DATEDIFF counts date boundaries ignoring time of day, while TIMESTAMPDIFF returns whole specified units in end minus start order. DATE_FORMAT is useful for display. CONVERT_TZ with named zones requires populated time-zone tables and verified rules. Check its result for NULL. Compute both boundaries independently, then use an inclusive start and exclusive end on the indexed column.

~~~sql
SELECT DATEDIFF('2026-06-16 00:01','2026-06-15 23:59') AS days_n,
 TIMESTAMPDIFF(MINUTE,'2026-06-15 23:59','2026-06-16 00:01') AS minutes_n;
-- For an event table with UTC column received_at and supplied bounds
-- WHERE received_at >= ? AND received_at < ?
~~~

**A midnight boundary**  From 23:59:59 to 00:00:01 the next day, DATEDIFF(end,start) returns one calendar day but TIMESTAMPDIFF(SECOND,start,end) returns two seconds on the same time basis. For an intraday query convert the session boundaries once, then use event_time >= start AND event_time < end. Adjacent runs will not count a boundary event twice.

**Interview follow-up**  Why avoid applying DATE to each stored timestamp?

It can prevent ordinary range access, omit time-zone intent and mix calendar days with trading sessions. A suitable functional index is a separate design.

### Quick revision

Preserve raw identifiers and timestamps. Convert business windows to exact half-open intervals, then format for display.

### Solved practice

**The table stores microseconds. Is a filter ending at 15:59:59 inclusive enough for the 15:00 hour?**

Hint — Consider 15:59:59.500000.

**Solution**  It misses fractional events. Use at least 15:00:00 and strictly before 16:00:00 in the correct zone. The example above spans one date boundary but only two minutes.

### Further reading

- [MySQL 8.0 / Date and time functions](https://dev.mysql.com/doc/refman/8.0/en/date-and-time-functions.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)

---

<a id="ch-14-08"></a>

## 14.08  Advanced SQL

A reconciliation service must combine two sources, expose a stable reporting interface and avoid stretching a transaction over an entire export.

### What changes when you combine two result sets?

**Syllabus**  UNION · UNION ALL · Set operations · Views · Temporary tables

UNION ALL concatenates compatible rows and preserves multiplicity. UNION removes duplicates under the resulting type and collation. Specify columns explicitly, align units and retain a source label. INTERSECT returns common rows and EXCEPT the left-hand difference in MySQL 8.0.31 and later. For earlier 8.0 releases use existence predicates with explicit duplicate and NULL rules.

A view names a query and normally stores no independent result. A temporary table can hold a reusable intermediate set with indexes. It is session-scoped in MySQL, so connection pools must clear it before another borrower inherits the connection. Check underlying privileges or view security context.

**Interview follow-up**  When should two identical rows survive?

Two deliveries matter in a transport audit even if they represent one economic effect. Preserve both in the raw stream and collapse only in a validated business view.

### Where should transformation logic live?

**Syllabus**  Stored procedures · Functions · Triggers · Dynamic SQL concepts · Prepared statements

A procedure can coordinate statements and return results through CALL. A stored function returns a value in an expression. A trigger runs automatically for specified row changes and can enforce local audit rules, but hidden writes increase latency and complicate replay. Version and test each alongside its schema. Keep remote side effects outside the database transaction.

Static parameterized statements separate values from SQL text. For dynamic sort columns select from a hard-coded mapping, then bind data values. A placeholder cannot generally stand in for a column name. Keep credentials and sensitive bound values out of logs.

**Interview follow-up**  Why is a trigger a bad place to send an external confirmation?

A rollback cannot withdraw an already delivered notice. Commit an outbox record in the same transaction, then deliver with idempotency.

### How do you reshape and export millions of rows?

**Syllabus**  JSON data · Pivoting and unpivoting techniques · Pagination · Large dataset processing

Extract validated optional JSON fields using JSON_EXTRACT or the unquoting arrow operator in MySQL. Distinguish missing paths from explicit JSON nulls. Put frequently filtered fields into typed, indexed columns where appropriate. A pivot uses conditional aggregation. An unpivot can combine labeled columns with UNION ALL.

~~~sql
WITH totals AS (
 SELECT broker_id,
  SUM(CASE WHEN side='B' THEN qty ELSE 0 END) AS buys,
  SUM(CASE WHEN side='S' THEN qty ELSE 0 END) AS sells
 FROM orders GROUP BY broker_id)
SELECT broker_id,'buy' AS leg,buys AS units FROM totals
UNION ALL SELECT broker_id,'sell',sells FROM totals;
~~~

Use keyset pages with a stable cutoff, bounded batches, row and cash control totals, and a checkpoint only after durable writes. A high-water ID alone will not freeze updates to older rows. Use versioned facts or a consistent snapshot when required.

**Pivoting and unpivoting techniques**  For one row per symbol use SUM(CASE WHEN side='B' THEN qty ELSE 0 END) AS buys and an analogous expression for sells, grouped by symbol. To unpivot, select symbol, a literal side and its quantity from each column and combine with UNION ALL. Decide whether a missing side represents zero or unavailable evidence.

**Stable pagination**  For ascending event time and unique ID, request WHERE event_time > ? OR (event_time = ? AND eid > ?) ORDER BY event_time, eid LIMIT 100. Bind both time parameters to the previous final time. Add a fixed reporting cutoff or snapshot for consistent export. An index on the filter prefix and sort keys can avoid rescanning deep offsets.

**Interview follow-up**  What is the cost of one very long snapshot?

Earlier versions may need retention for the reader, delaying purge and increasing storage. Measure history growth and prefer an immutable export source when available.

### Quick revision

Choose set semantics deliberately. Keep query shape stable and separate database commit from external delivery.

### Solved practice

**Two feeds each contain E1 and a source-specific timestamp. Does UNION deduplicate the business event?**

Hint — Identify the full projected tuple.

**Solution**  No, the timestamps differ. Even if identical, UNION would lose transport evidence. Preserve source rows and group by a scoped execution key with payload validation.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / SELECT](https://dev.mysql.com/doc/refman/8.0/en/select.html)
- [MySQL 8.0 / Common table expressions](https://dev.mysql.com/doc/refman/8.0/en/with.html)

---

<a id="ch-14-09"></a>

## 14.09  MySQL Architecture

For MySQL 8.0, distinguish server-layer query processing from the storage engine’s concurrency and durability mechanisms.

### Where does a slow SELECT spend time?

**Syllabus**  Use MySQL 8.0 as the practical baseline. · Client-server architecture · Connection handling · SQL parser · Optimizer · Execution engine · Storage engines · InnoDB

The client borrows or creates a connection, authenticates and establishes session settings. The server parses SQL, resolves objects and checks privileges. The optimizer estimates cardinalities, chooses join order and access methods, and the executor requests rows from a storage engine. InnoDB supplies transactional data and indexes. The server can aggregate, sort and stream results. Slow client consumption can extend observed duration.

**Query path**  Pool checkout → Session → Parse and resolve → Optimize → Execute → InnoDB pages → Return rows

Measure pool wait, server execution, transfer and client decoding separately. An execution plan cannot reveal a five-second queue before the server receives the query.

**Interview follow-up**  What does changing a connection pool size affect?

It can reduce local waiting but increase concurrent work, memory, lock contention and database saturation. Check both sides.

### Why can the same plan have different timings?

**Syllabus**  Buffer pool · Data pages

InnoDB caches index and data pages in its buffer pool. An index traversal requires logical page accesses. Warm pages may be served from memory while a cold run needs storage reads. A dirty page differs from its persistent copy and will be written later. Broad scans can pressure the working set. Read-ahead, checkpoint writes and concurrent jobs influence observed latency.

**Interview follow-up**  Can a 99.9% hit rate coexist with slow trades?

Yes. A small fraction of expensive misses concentrated on the critical path can dominate tail latency. Check per-query reads, lock waits and storage queues.

### What survives a crash after COMMIT?

**Syllabus**  Redo logs · Undo logs · Binary logs · Checkpoints · Crash recovery

Write-ahead redo describes page changes and lets recovery replay changes not yet reflected in data files. Undo preserves earlier versions for consistent reads and rollback. The server binary log records changes for replication and point-in-time recovery. A checkpoint advances the point from which redo must be retained. Dirty-page flushing can lag transaction commit.

On recovery InnoDB applies required redo and rolls back unfinished work using undo. Local durability depends on redo flushing and the storage stack. Binary log synchronization matters for replicated recovery. If the server commits but the reply is lost, reconnect and look up the durable business key before retrying.

**Interview follow-up**  Why is the binary log insufficient by itself?

Point-in-time recovery needs a consistent base backup and a complete ordered log chain from that position. Binary logs do not substitute for InnoDB’s local crash recovery structures.

### Quick revision

Separate the query path, buffer pool, redo, undo and replication history. A lost reply leaves commit status uncertain.

### Solved practice

**An insert reached COMMIT but the client timed out. The replica does not show it. Can you reinsert?**

Hint — Identify the authoritative read and deduplication key.

**Solution**  No reliable absence has been established. Query the current writer using the request key, verify payload and retry through a unique constraint only under the agreed idempotency contract.

### Further reading

- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)
- [MySQL 8.0 — Consistent nonlocking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)

---

<a id="ch-14-10"></a>

## 14.10  Indexes

Design for a precise query. A desk repeatedly retrieves the latest events of one order. An index that works for this query may do little for a search across all orders.

### Why does InnoDB primary key width matter?

**Syllabus**  Primary indexes · Secondary indexes · Clustered indexes · Nonclustered index concepts · B+ trees · Hash index concepts

InnoDB clusters row data in the primary-key index when one is defined. Its B+ tree branches route a search and ordered leaf records support ranges. Secondary index entries contain the secondary columns and the primary-key value used to fetch the row. A wide primary key increases other indexes too. Without a declared primary key InnoDB chooses a suitable unique non-null index or an internal identifier.

A nonclustered lookup may need another traversal. A hash structure can accelerate equality but has no inherent sorted range traversal. InnoDB’s adaptive hash behavior is internal and differs from explicitly declaring a general hash index for an InnoDB table.

**Interview follow-up**  Why avoid a random large key for a hot clustered table?

It can spread inserts and increase page splits and secondary storage. An increasing surrogate can improve locality but concentrate writes. Keep a unique business constraint either way.

### How would you order a composite index?

**Syllabus**  Composite indexes · Covering indexes · Unique indexes · Index selectivity · Cardinality · Leftmost prefix rule

For WHERE order_id=? AND at_ms>=? ORDER BY at_ms,event_id, the fixture index (order_id,at_ms,event_id) starts with equality and then an ordered time range with a tie-breaker. It supports leftmost prefixes, but a time-only search generally cannot perform the same direct seek. A covering index contains all data needed for a query. Adding kind may avoid clustered lookups but increases writes.

Cardinality measures distinct values. Selectivity describes how much of the table a predicate keeps. A unique index enforces nonduplicate keys with MySQL’s NULL semantics. Make all required deduplication key parts NOT NULL. Consider skew, such as one account responsible for half the events.

**Interview follow-up**  Does a range make every later index column useless?

No. Later parts can still help filtering, coverage or ordering even when they cannot narrow a contiguous lookup interval.

### When is an index a net loss?

**Syllabus**  Index condition pushdown · Index maintenance cost · Situations where indexes are ineffective

Index condition pushdown lets eligible predicates on index columns be evaluated by the storage engine before full row retrieval. It cannot recover a missing selective access path. Functions on columns, mismatched conversions, leading wildcard searches or predicates matching most of a small table may favor scans. Indexes consume page cache and increase insert, update, logging and maintenance costs.

~~~sql
EXPLAIN SELECT at_ms,event_id FROM order_events
WHERE order_id=101 AND at_ms>=4 ORDER BY at_ms,event_id;
~~~

**Interview follow-up**  Should a small fixture be forced to use the proposed index?

No. Its scan may be cheaper. Validate estimates and actual work on representative data, including the hottest key.

### Quick revision

Start from equality, range, ordering and projection. Compare saved lookups against write amplification.

### Solved practice

**The only index is (account_id,symbol,at_ms). Can it efficiently return all symbols of one account sorted globally by time?**

Hint — Look at the order inside that account.

**Solution**  Rows are ordered by symbol before time. The account prefix helps filtering but a global time sort may remain. Test (account_id,at_ms) for this workload.

### Further reading

- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)
- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)

---

<a id="ch-14-11"></a>

## 14.11  Transactions and Locking

One execution must change a position once even if two workers receive it. Separate transactional boundaries from what concurrent sessions can observe.

### What belongs inside the unit of work?

**Syllabus**  ACID · Autocommit · BEGIN · COMMIT · ROLLBACK · SAVEPOINT

Atomicity keeps local effects together, consistency preserves defined invariants, isolation constrains concurrent observations and durability covers committed effects under stated failure assumptions. With autocommit enabled, standalone statements normally commit independently. BEGIN or START TRANSACTION groups statements. SAVEPOINT permits partial rollback of selected changes, while COMMIT and ROLLBACK end the unit. A savepoint does not make a partial outcome durable.

~~~sql
START TRANSACTION;
SAVEPOINT before_test;
UPDATE positions SET qty=qty-20 WHERE account_id=7 AND symbol='ALD';
ROLLBACK TO SAVEPOINT before_test;
SELECT qty FROM positions WHERE account_id=7 AND symbol='ALD';
ROLLBACK;
~~~

The fixture returns 820. In production insert the unique economic event and update the position in the same transaction. Do not apply the update when the event insert conflicts.

**ACID applied to a fill**  Atomicity ties ledger and position changes together. Consistency depends on constraints and rules such as valid quantity. Isolation controls interactions with concurrent fills. Durability concerns survival after successful commit under the configured storage guarantees. A successful local commit still leaves an external message delivery problem.

**Interview follow-up**  Why roll back explicitly after a statement error?

Some errors roll back only the statement. Leaving a transaction open may retain locks or allow a later borrower to commit unintended changes.

### Which anomalies can a second reader observe?

**Syllabus**  Isolation levels · Dirty reads · Nonrepeatable reads · Phantom reads · MVCC

A dirty read sees an uncommitted value. A nonrepeatable read sees a changed row on a second read. A phantom changes the membership of a predicate result. InnoDB multi-version concurrency control (MVCC) uses earlier versions to serve consistent reads without ordinary shared row locks.

| Isolation | Important InnoDB behavior |
|---|---|
| READ UNCOMMITTED | Can expose uncommitted changes |
| READ COMMITTED | Each ordinary consistent read obtains a fresh snapshot |
| REPEATABLE READ | Ordinary consistent reads normally share the first snapshot. Locking reads can see newer rows |
| SERIALIZABLE | Stronger coordination. Plain reads can become shared locking reads when autocommit is disabled |

With two sessions A reads 820, B commits 800, A reads again. Under READ COMMITTED expect 800. Under REPEATABLE READ a second ordinary consistent read in the same transaction ordinarily still sees 820. Mixing snapshot and current locking reads can surprise a reconciliation job.

**Interview follow-up**  Does a repeatable snapshot enforce a portfolio limit across two independently updated rows?

No. Concurrent decisions can read the same total then modify disjoint rows. Protect a shared guard row or use an appropriate serializable transaction with retries.

### Why might an insert wait when its key does not exist?

**Syllabus**  Row locks · Table locks · Shared locks · Exclusive locks · Gap locks · Next-key locks

InnoDB row locks are locks on index records. Shared locks allow compatible readers, exclusive locks protect writes. Intention locks at table level coordinate row and table locking. A gap lock protects an interval against insertion. A next-key lock combines an index record and its preceding gap. Under REPEATABLE READ a locking range scan can block inserts in scanned intervals. An exact lookup of an existing unique key normally needs only a record lock.

READ COMMITTED reduces gap locking for many searches, with exceptions including foreign-key and duplicate checks. A poor index can enlarge the lock footprint dramatically. Verify access path and actual locks instead of inferring from returned rows.

**Interview follow-up**  Does a plain snapshot SELECT take the same locks as FOR UPDATE?

Generally no at ordinary consistent-read levels. A locking read requests current rows and retains relevant locks within the transaction.

### What do you do about repeated deadlocks?

**Syllabus**  Lock waits · Deadlocks · Deadlock investigation

A waits for B’s lock while B waits for A’s lock. With detection enabled InnoDB can choose a victim and roll it back. Capture the latest deadlock section in SHOW ENGINE INNODB STATUS and live waits in performance_schema.data_lock_waits with authorized access. Compare statements, index ranges, lock order and transaction age. A long one-way wait can time out without a cycle.

Acquire keys consistently, shorten transactions, move external calls outside locks and index search predicates. Retry the entire aborted operation with the same business identity and a small bounded delay. A lock wait timeout can undo just the failing statement by default, so reset the transaction before a whole-unit retry.

**Interview follow-up**  When should retries stop?

On a permanent constraint or data error, exhausted deadline, repeated contention incident or unresolved external effect. Preserve request identity for investigation.

### Quick revision

Name isolation, read type, index footprint and error semantics. Transactional safety still needs a business key.

### Solved practice

**A locks account 7 then 8. B locks 8 then 7. A deadlock victim has already sent an email. What can be retried?**

Hint — Separate committed state from external effects.

**Solution**  The database unit can be retried after rollback using one key and sorted lock order. The email may already exist. Reconcile it and move delivery to a deduplicated post-commit worker.

### Further reading

- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 — Consistent nonlocking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)

---

<a id="ch-14-12"></a>

## 14.12  Query Optimization

A report once took 80 ms and now takes 12 seconds for a large client. Capture one representative slow parameter set and a comparable normal one.

### How do you read a plan without mistaking estimates for facts?

**Syllabus**  EXPLAIN · EXPLAIN ANALYZE · Execution plans · Full table scans · Index scans · Join strategies

EXPLAIN describes the chosen plan and estimated work. EXPLAIN ANALYZE, available from MySQL 8.0.18, executes the supported statement and reports measured iterator behavior. Use it only for reviewed, bounded tests on an appropriate environment. Compare estimated and actual rows, loops and timings. A child returning 500 rows per loop for 2,000 loops can process about a million rows.

A full scan reads the table, an index scan traverses index entries and a range scan restricts a key interval. Nested loops repeatedly probe an inner input. A hash join builds a hash table and probes matches for eligible plans. Look for the earliest cardinality error, a large inner loop or an expensive sort. Parent iterator times include descendants.

**Interview follow-up**  Why avoid running an unbounded EXPLAIN ANALYZE during an incident?

It performs real work and can worsen the outage. Start with existing metrics and plain EXPLAIN, then reproduce safely.

### What makes a predicate sargable?

**Syllabus**  Temporary tables · Filesort · Sargable predicates

A search-argument-friendly predicate lets an index locate the relevant range. Rewrite DATE(received_at)=? as a half-open timestamp range in the correct time zone. Align types and collation. Restrict projection. An internal temporary table can support grouping or distinct processing. Filesort means an extra sorting operation and may run in memory. Check spills and examined rows before changing memory settings.

~~~sql
EXPLAIN SELECT event_id,at_ms FROM order_events
WHERE order_id=102 AND at_ms>=100 AND at_ms<300
ORDER BY at_ms,event_id LIMIT 50;
~~~

**Interview follow-up**  Why might LIMIT 50 still examine millions of rows?

A plan may need to filter or sort a large candidate population before identifying the first 50. Check order-compatible access and rows examined.

### How would you prove an optimization is safe?

**Syllabus**  Slow query log · Statistics · Query rewriting · Performance measurement · Safe production query practices

Compare slow-log or statement digest timings, rows examined, lock time and request rate. Protect sensitive parameters. Stale statistics, skew and changed data distributions can alter estimates. Test a rewritten query and any approved statistics or index change against representative input. Compare row identities, multiplicity, timestamps and amounts before comparing p50, p99, CPU and write cost.

Use read-only credentials, bounded windows, statement deadlines and a suitable replica when freshness permits. Limit concurrency, avoid uncontrolled fan-out and document rollback. Recheck performance after the next market-open burst.

**Interview follow-up**  What if a report becomes faster but drops unfilled orders?

Reject the change. A misplaced predicate may have null-rejected a left join. A faster answer to the wrong population is a correctness failure.

### Quick revision

Estimate work, measure it safely, preserve result semantics and check costs on competing traffic.

### Solved practice

**Estimated inner rows are 2 and actual rows are 200 for each of 5,000 loops. Quantify the discrepancy.**

Hint — Multiply rows by loops.

**Solution**  Estimated work is 10,000 rows versus about 1,000,000 actual, a factor of 100. Check skew, selectivity, join grain and available indexes.

### Further reading

- [MySQL 8.0 / EXPLAIN](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)

---

<a id="ch-14-13"></a>

## 14.13  MySQL Administration Fundamentals

After a failover the reporting pool saturates and one order appears to vanish. Follow the connection, the replication position and the recovery point separately.

### What should you check before increasing max_connections?

**Syllabus**  Users · Roles · Privileges · Connections · Connection pools · Maximum connections · Process list

A MySQL account includes user and host context. Roles bundle privileges, and active roles determine effective permissions. Use separate identities for read-only support, migrations and order writes. Require protected transport and managed credentials. Compare pool checkout latency, active and idle counts, leaked transactions and server process list under approved visibility.

Ten instances with pools of 30 permit 300 sessions before reporting, failover overlap and administrative reserve. A 250-session budget cannot support that worst case. More connections can increase memory and lock contention. Bound checkout, reset session state, roll back unfinished work and discard broken connections.

**Interview follow-up**  What distinguishes pool starvation from slow SQL?

Time the checkout separately. High checkout delay with fast measured query time suggests held or leaked connections, a small cap or blocked return paths.

### Can you treat a replica miss as proof of no trade?

**Syllabus**  Replication · Replication lag · Read replicas

A source commits changes, its binary log reaches a replica, then an applier makes them visible. An asynchronous replica can lag or stop. A lag-seconds metric alone can mislead during idle or disconnected periods. Check receiver and applier state, error history and executed log positions or GTIDs against a known write.

Serve stale-tolerant reports on replicas with freshness labels. Route critical read-after-write checks to the authoritative writer or wait for the required position under a deadline. Isolate the former writer before promotion to avoid split ownership.

**Interview follow-up**  Could a promoted replica still lack an acknowledged write?

Yes under some replication and durability contracts. Bound the uncertain interval and reconcile authoritative logs, external acknowledgements and idempotency keys before accepting resubmissions.

### How do you prove recovery capability?

**Syllabus**  Backup and restore · Point-in-time recovery concepts · Failover · Database monitoring

Recovery point objective (RPO) bounds acceptable data loss and recovery time objective (RTO) bounds interruption. Restore a consistent backup into an isolated target. Replay the complete binary-log chain from its recorded position up to a verified transaction boundary before the bad change. Validate constraints, balances, execution identities and required later legitimate events. A replica can reproduce the erroneous delete and is insufficient as the sole backup.

Practice promotion, writer fencing, connection renewal and rollback. Monitor error rates, pool wait, deadlocks, storage, replica lag and last successfully tested backup. Record actual recovery time and the independently verified last durable business event.

**Interview follow-up**  What if valid fills arrived after the unwanted change?

A point-in-time restore alone loses them. Identify affected rows and replay approved later events or perform a controlled selective repair with deduplication and external reconciliation.

### Quick revision

Budget sessions globally. Make replica freshness explicit and prove recovery by restoring and reconciling.

### Solved practice

**Eight app instances use 20 connections each. During a rolling release four old instances overlap. Reporting needs 25 and emergency reserve is 15. Required budget?**

Hint — Compute the peak simultaneous instance count.

**Solution**  Twelve times 20 plus 25 plus 15 gives 280. Under a 250 limit reduce concurrency or overlap and verify checkout deadlines under load.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)
- [MySQL 8.0 — Consistent nonlocking reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)

---

<a id="ch-14-14"></a>

## 14.14  Trading Database Practice

Download trading.sql below. Use an empty disposable schema in MySQL 8.0, or pipe it into a new in-memory SQLite database with the sqlite3 command below. The file creates 15 related tables, inserts fictional data, defines three views and runs 16 read-only investigations.

### How do you set the grain of the trading database?

**Syllabus**  Use a fictional trading database for these tables. · clients · accounts · instruments · brokers · orders

A client owns accounts. An order belongs to one account, instrument and broker. Orders 101 and 102 trade ALD in opposite directions. Orders 103 and 104 trade BRK. All prices and fees are integer US cents for one day. The BRK source code also denotes the broker feed in a separate column. Timestamps are elapsed milliseconds from 14:30 UTC. Order 101 requests 1,000 shares at an arrival reference of $25.

**Core relationships**  Client → Account → Order with broker and instrument → Events and fills → Allocations → Settlement receipts

**Interview follow-up**  What is simplified by the one-day fixture?

Execution IDs are globally comparable within this example. Production keys need the issuer, business date, account or session scope guaranteed by counterparties.

### Why preserve both deliveries and independently computed positions?

**Syllabus**  order_events · executions · allocations · positions · market_prices

order_events records status history. executions retains physical deliveries from both sources. The fixture has identical replays within a source, so the fills view selects distinct complete economic rows. Q01 identifies conflicts that invalidate that assumption. A real intake would quarantine those cases before calculating anything. own_fills contains only OMS effects. Allocations split quantities across beneficiaries and positions represent a separately supplied snapshot at the same cutoff. Market prices form a history with one selected mark per symbol.

**Interview follow-up**  Why is exec_id not unique on raw deliveries?

The same economic trade can arrive more than once and from different sources. A separate canonical execution table would let allocation and fee records reference validated business effects.

### What can you reproduce from one clean run?

**Syllabus**  fix_messages · sessions · commissions · settlements · incidents

Session 1 has an internal inbound gap and a replay. Session 2 is contiguous. Commissions attach once per execution. Settlements measure delivered share magnitudes per allocation. Incident tickets can repeat for an order. Sum these branches separately. The fixture assumes no corrections, short borrow charges, opening holdings, crossed currencies or session resets. These restrictions make the expected answers auditable.

~~~bash
sqlite3 :memory: < trading.sql
~~~

For MySQL choose an empty training schema and execute the file with its SQL client. The script intentionally creates objects without dropping existing tables. Run once per empty database. The portable queries use the common SQL subset. Storage behavior, locking and plans in the earlier lessons refer specifically to MySQL. Work through the next lesson one query at a time.

**Practice file**  trading.sql

~~~sql
-- Standalone practice in a NEW, empty training schema. MySQL 8.0 or SQLite 3.25+.
-- One USD trading day. Prices and fees in cents. Times in ms since 14:30 UTC.
-- IDs are global ONLY within this closed one-day example.
CREATE TABLE clients (client_id INT PRIMARY KEY, label VARCHAR(20) NOT NULL);
CREATE TABLE accounts (account_id INT PRIMARY KEY, client_id INT NOT NULL,
  FOREIGN KEY (client_id) REFERENCES clients(client_id));
CREATE TABLE instruments (symbol VARCHAR(8) PRIMARY KEY, currency CHAR(3) NOT NULL);
CREATE TABLE brokers (broker_id INT PRIMARY KEY, label VARCHAR(20) NOT NULL);
CREATE TABLE orders (order_id INT PRIMARY KEY, account_id INT NOT NULL,
  symbol VARCHAR(8) NOT NULL, broker_id INT NOT NULL, side CHAR(1) NOT NULL,
  qty INT NOT NULL, arrival_cents INT NOT NULL, sent_ms INT NOT NULL,
  trade_day DATE NOT NULL,
  FOREIGN KEY (account_id) REFERENCES accounts(account_id),
  FOREIGN KEY (symbol) REFERENCES instruments(symbol),
  FOREIGN KEY (broker_id) REFERENCES brokers(broker_id));
CREATE TABLE order_events (event_id INT PRIMARY KEY, order_id INT NOT NULL,
  kind VARCHAR(12) NOT NULL, at_ms INT NOT NULL,
  FOREIGN KEY (order_id) REFERENCES orders(order_id));
CREATE INDEX events_by_order ON order_events(order_id,at_ms,event_id);
CREATE TABLE executions (delivery_id INT PRIMARY KEY, src VARCHAR(8) NOT NULL,
  exec_id VARCHAR(8) NOT NULL, order_id INT NOT NULL, qty INT NOT NULL,
  px_cents INT NOT NULL, FOREIGN KEY (order_id) REFERENCES orders(order_id));
CREATE TABLE allocations (allocation_id INT PRIMARY KEY, exec_id VARCHAR(8) NOT NULL,
  account_id INT NOT NULL, qty INT NOT NULL, FOREIGN KEY (account_id) REFERENCES accounts(account_id));
CREATE TABLE positions (account_id INT, symbol VARCHAR(8), qty INT NOT NULL,
  PRIMARY KEY(account_id,symbol), FOREIGN KEY(account_id) REFERENCES accounts(account_id),
  FOREIGN KEY(symbol) REFERENCES instruments(symbol));
CREATE TABLE market_prices (symbol VARCHAR(8), at_ms INT, px_cents INT NOT NULL,
  PRIMARY KEY(symbol,at_ms), FOREIGN KEY(symbol) REFERENCES instruments(symbol));
CREATE TABLE sessions (session_id INT PRIMARY KEY, broker_id INT NOT NULL,
  FOREIGN KEY(broker_id) REFERENCES brokers(broker_id));
CREATE TABLE fix_messages (msg_id INT PRIMARY KEY, session_id INT NOT NULL,
  seq_no INT NOT NULL, kind VARCHAR(4) NOT NULL, FOREIGN KEY(session_id) REFERENCES sessions(session_id));
CREATE TABLE commissions (exec_id VARCHAR(8) PRIMARY KEY, fee_cents INT NOT NULL);
CREATE TABLE settlements (instruction_id INT PRIMARY KEY, allocation_id INT NOT NULL,
  delivered INT NOT NULL, FOREIGN KEY(allocation_id) REFERENCES allocations(allocation_id));
CREATE TABLE incidents (ticket INT PRIMARY KEY, order_id INT NOT NULL, kind VARCHAR(30),
  FOREIGN KEY(order_id) REFERENCES orders(order_id));
INSERT INTO clients VALUES (1,'Cedar');
INSERT INTO accounts VALUES (7,1);
INSERT INTO instruments VALUES ('ALD','USD'),('BRK','USD');
INSERT INTO brokers VALUES (1,'Oak'),(2,'Elm');
INSERT INTO orders VALUES
 (101,7,'ALD',1,'B',1000,2500,0,'2026-06-15'),
 (102,7,'ALD',2,'S',500,2520,100,'2026-06-15'),
 (103,7,'BRK',1,'B',200,1000,200,'2026-06-15'),
 (104,7,'BRK',2,'B',100,1000,300,'2026-06-15');
INSERT INTO order_events VALUES
 (1,101,'SENT',0),(2,101,'ACK',4),(3,101,'PARTIAL',10),(4,101,'FILLED',12),
 (5,102,'SENT',100),(6,102,'ACK',250),(7,102,'PARTIAL',260),
 (8,103,'SENT',200),(9,104,'SENT',300),(10,104,'ACK',305),(11,104,'FILLED',308);
INSERT INTO executions VALUES
 (1,'OMS','E1',101,400,2495),(2,'OMS','E2',101,600,2500),
 (3,'OMS','E2',101,600,2500),(4,'OMS','E3',102,200,2515),
 (5,'OMS','E4',104,100,1000),(6,'BRK','E1',101,400,2495),
 (7,'BRK','E2',101,600,2500),(8,'BRK','E3',102,180,2515),
 (9,'BRK','E5',102,20,2515);
INSERT INTO allocations VALUES (1,'E1',7,400),(2,'E2',7,600),(3,'E3',7,200),(4,'E4',7,100);
INSERT INTO positions VALUES (7,'ALD',820),(7,'BRK',100);
INSERT INTO market_prices VALUES ('ALD',500,2510),('ALD',1000,2530),('BRK',1000,990);
INSERT INTO sessions VALUES (1,1),(2,2);
INSERT INTO fix_messages VALUES (1,1,40,'0'),(2,1,42,'8'),(3,1,42,'8'),(4,2,7,'0'),(5,2,8,'8');
INSERT INTO commissions VALUES ('E1',40),('E2',60),('E3',20),('E4',10);
INSERT INTO settlements VALUES (71,1,400),(72,2,500),(73,3,200),(74,4,100);
INSERT INTO incidents VALUES (1,103,'NO_ACK'),(2,102,'DELAY'),(3,102,'MISMATCH');
-- Fixture has exact replays only within a source. Stop on conflicting keys before these views.
CREATE VIEW fills AS
 SELECT DISTINCT src,exec_id,order_id,qty,px_cents FROM executions;
CREATE VIEW own_fills AS SELECT * FROM fills WHERE src='OMS';
CREATE VIEW last_state AS
 SELECT order_id,kind,at_ms FROM
 (SELECT e.*,ROW_NUMBER() OVER(PARTITION BY order_id ORDER BY at_ms DESC,event_id DESC) AS rn
  FROM order_events e) ranked WHERE rn=1;

-- Q01 Duplicate deliveries and distinct economic payloads
SELECT src,exec_id,COUNT(*) AS deliveries,
 CASE WHEN MIN(qty)<>MAX(qty) OR MIN(px_cents)<>MAX(px_cents)
 OR MIN(order_id)<>MAX(order_id) THEN 'CONFLICT' ELSE 'REPLAY' END AS verdict
FROM executions GROUP BY src,exec_id HAVING COUNT(*)>1;
-- Q02 Missing on either side
SELECT a.src AS present_in,a.exec_id FROM fills a
WHERE NOT EXISTS (SELECT 1 FROM fills b WHERE b.src<>a.src AND b.exec_id=a.exec_id)
ORDER BY a.exec_id;
-- Q03 Weighted execution price in dollars
SELECT order_id,ROUND(SUM(qty*px_cents)/NULLIF(100.0*SUM(qty),0),4) AS avg_usd
FROM own_fills GROUP BY order_id ORDER BY order_id;
-- Q04 Partials with a working state
SELECT o.order_id,SUM(f.qty) AS filled FROM orders o
JOIN own_fills f ON f.order_id=o.order_id JOIN last_state s ON s.order_id=o.order_id
WHERE s.kind IN ('ACK','PARTIAL') GROUP BY o.order_id,o.qty
HAVING SUM(f.qty)>0 AND SUM(f.qty)<o.qty;
-- Q05 Unexecuted amount including uncertain sent requests
SELECT o.order_id,o.qty-COALESCE(SUM(f.qty),0) AS unexecuted
FROM orders o LEFT JOIN own_fills f ON o.order_id=f.order_id
GROUP BY o.order_id,o.qty ORDER BY o.order_id;
-- Q06 No explicit acknowledgement
SELECT o.order_id FROM orders o WHERE NOT EXISTS
 (SELECT 1 FROM order_events e WHERE e.order_id=o.order_id AND e.kind='ACK');
-- Q07 Latest state with deterministic tie break
SELECT order_id,kind,at_ms FROM last_state ORDER BY order_id;
-- Q08 Reconciliation by the union of business keys
WITH ids AS (SELECT exec_id FROM own_fills UNION SELECT exec_id FROM fills WHERE src='BRK')
SELECT i.exec_id,a.qty AS local_qty,b.qty AS broker_qty FROM ids i
LEFT JOIN own_fills a ON a.exec_id=i.exec_id
LEFT JOIN fills b ON b.exec_id=i.exec_id AND b.src='BRK'
WHERE a.exec_id IS NULL OR b.exec_id IS NULL OR a.qty<>b.qty
 OR a.order_id<>b.order_id OR a.px_cents<>b.px_cents ORDER BY i.exec_id;
-- Q09 Internal gaps in observed unique inbound numbers, one epoch
WITH nums AS (SELECT DISTINCT session_id,seq_no FROM fix_messages),
lagged AS (SELECT session_id,seq_no,LAG(seq_no) OVER
 (PARTITION BY session_id ORDER BY seq_no) AS prev_seq FROM nums)
SELECT session_id,prev_seq+1 AS gap_start,seq_no-1 AS gap_end
FROM lagged WHERE seq_no>prev_seq+1;
-- Q10 Daily gross shares by symbol
SELECT o.trade_day,o.symbol,SUM(f.qty) AS shares FROM own_fills f
JOIN orders o ON o.order_id=f.order_id GROUP BY o.trade_day,o.symbol ORDER BY o.symbol;
-- Q11 Arrival shortfall in bps, lower is better, excluding fees
WITH costs AS (SELECT o.broker_id,
 10000.0*SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)*f.qty*(f.px_cents-o.arrival_cents))
 /NULLIF(SUM(f.qty*o.arrival_cents),0) AS bps
 FROM own_fills f JOIN orders o ON f.order_id=o.order_id GROUP BY o.broker_id)
SELECT broker_id,ROUND(bps,3) AS cost_bps,DENSE_RANK() OVER(ORDER BY bps) AS place_no
FROM costs ORDER BY place_no,broker_id;
-- Q12 Net mark-to-market in cents, zero opening holdings
WITH marks AS (SELECT m.*,ROW_NUMBER() OVER(PARTITION BY symbol ORDER BY at_ms DESC) AS rn
 FROM market_prices m WHERE at_ms<=1000)
SELECT o.symbol,SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)
 *f.qty*(m.px_cents-f.px_cents)-c.fee_cents) AS net_cents
FROM own_fills f JOIN orders o ON f.order_id=o.order_id
JOIN marks m ON m.symbol=o.symbol AND m.rn=1
JOIN commissions c ON c.exec_id=f.exec_id GROUP BY o.symbol ORDER BY o.symbol;
-- Q13 First ACK over 50 ms
SELECT o.order_id,MIN(e.at_ms)-o.sent_ms AS delay_ms
FROM orders o JOIN order_events e ON o.order_id=e.order_id AND e.kind='ACK'
GROUP BY o.order_id,o.sent_ms HAVING MIN(e.at_ms)-o.sent_ms>50;
-- Q14 Nonterminal orders quiet over 700 ms at t=1000
SELECT order_id,kind,1000-at_ms AS age_ms FROM last_state
WHERE kind IN ('SENT','ACK','PARTIAL') AND at_ms<300 ORDER BY order_id;
-- Q15 Signed position breaks across both key sets
WITH calc AS (SELECT o.account_id,o.symbol,
 SUM(CASE WHEN o.side='B' THEN f.qty ELSE -f.qty END) AS net
 FROM orders o JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id,o.symbol),
keys_all AS (SELECT account_id,symbol FROM calc UNION SELECT account_id,symbol FROM positions)
SELECT k.account_id,k.symbol,a.net,p.qty FROM keys_all k
LEFT JOIN calc a ON a.account_id=k.account_id AND a.symbol=k.symbol
LEFT JOIN positions p ON p.account_id=k.account_id AND p.symbol=k.symbol
WHERE a.net IS NULL OR p.qty IS NULL OR a.net<>p.qty;
-- Q16 Account report across independent grains
WITH trades AS (SELECT o.account_id,SUM(f.qty) AS gross_qty FROM orders o
 JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id),
issues AS (SELECT o.account_id,COUNT(*) AS tickets FROM orders o
 JOIN incidents i ON i.order_id=o.order_id GROUP BY o.account_id),
delivery AS (SELECT a.account_id,SUM(a.qty-COALESCE(x.done,0)) AS remaining
 FROM allocations a LEFT JOIN
 (SELECT allocation_id,SUM(delivered) AS done FROM settlements GROUP BY allocation_id) x
 ON x.allocation_id=a.allocation_id GROUP BY a.account_id)
SELECT c.label,b.account_id,t.gross_qty,i.tickets,d.remaining FROM accounts b
JOIN clients c ON b.client_id=c.client_id LEFT JOIN trades t ON t.account_id=b.account_id
LEFT JOIN issues i ON i.account_id=b.account_id LEFT JOIN delivery d ON d.account_id=b.account_id;
~~~

**Interview follow-up**  Which rows would you validate before trusting profit?

Check one agreed economic effect per key, order side, one complete fee per effect, one eligible mark per symbol and opening inventory. Missing rows can silently fall out of inner joins.

### Quick revision

Define units, source scope, business key, cutoff and one-to-many relationships before interpreting reports.

### Solved practice

**Count raw and canonical OMS records. What quantity would a naive raw sum produce?**

Hint — E2 appears twice at 600 shares.

**Solution**  Five deliveries represent four trades. Gross raw quantity is 1,900 versus 1,300 canonical. The duplicated $25 fill inflates consideration by $15,000.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)
- [MySQL 8.0 / JOIN](https://dev.mysql.com/doc/refman/8.0/en/join.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-14-lab"></a>

## 14.lab  Sixteen trading database investigations

Use the database in 14.14. Each worked query uses the same fixed cutoff. For an independent attempt open Exercises first, write your SQL and compare output before checking the reasoning.

### Which delivery is duplicated within its source?

**Syllabus**  Find duplicate executions.

Group before deduplicating. Compare every economic field to distinguish a replay from a conflict.

~~~sql
SELECT src,exec_id,COUNT(*) AS deliveries,
 CASE WHEN MIN(qty)<>MAX(qty) OR MIN(px_cents)<>MAX(px_cents)
 OR MIN(order_id)<>MAX(order_id) THEN 'CONFLICT' ELSE 'REPLAY' END AS verdict
FROM executions GROUP BY src,exec_id HAVING COUNT(*)>1;
~~~

| src | exec_id | deliveries | verdict |
|---|---|---|---|
| OMS | E2 | 2 | REPLAY |

E2 has two OMS deliveries with identical order, quantity and price. Count the delivery twice in transport metrics and its economic effect once.

**Interview follow-up**  What if one copy has a different price?

Quarantine the conflict and inspect corrections. A first-row or last-row rule can misstate profit.

### Which trade IDs are present on only one ledger?

**Syllabus**  Identify missing trades.

Use a symmetric existence test. The exercise has exactly two sources.

~~~sql
SELECT a.src AS present_in,a.exec_id FROM fills a
WHERE NOT EXISTS (SELECT 1 FROM fills b WHERE b.src<>a.src AND b.exec_id=a.exec_id)
ORDER BY a.exec_id;
~~~

| present_in | exec_id |
|---|---|
| OMS | E4 |
| BRK | E5 |

E4 is OMS-only. E5 is broker-only. A quantity discrepancy on E3 is a separate exception and cannot be found by an ID-only test.

**Interview follow-up**  Can you insert E5 immediately?

Check cutoff, cancel or correction history, source completeness and account. Resolve by approved replay or adjustment.

### How do you calculate execution-weighted price per order?

**Syllabus**  Calculate weighted average execution price.

Divide total gross cents by total eligible shares and by 100.

~~~sql
SELECT order_id,ROUND(SUM(qty*px_cents)/NULLIF(100.0*SUM(qty),0),4) AS avg_usd
FROM own_fills GROUP BY order_id ORDER BY order_id;
~~~

| order_id | avg_usd |
|---|---|
| 101 | 24.98 |
| 102 | 25.15 |
| 104 | 10.0 |

Order 101 has 2,498,000 cents over 1,000 shares or $24.98. Orders 102 and 104 average $25.15 and $10. Order 103 has no qualifying fill.

**Interview follow-up**  Why NULLIF around the denominator?

An empty or zero effective size has no defined average. A displayed zero would look like a real price.

### Which order is genuinely working and partially filled?

**Syllabus**  Find partially filled orders.

Require both a working latest status and a filled amount between zero and requested size.

~~~sql
SELECT o.order_id,SUM(f.qty) AS filled FROM orders o
JOIN own_fills f ON f.order_id=o.order_id JOIN last_state s ON s.order_id=o.order_id
WHERE s.kind IN ('ACK','PARTIAL') GROUP BY o.order_id,o.qty
HAVING SUM(f.qty)>0 AND SUM(f.qty)<o.qty;
~~~

| order_id | filled |
|---|---|
| 102 | 200 |

Order 102 has 200 of 500 recorded and the latest event is PARTIAL. A canceled order with historical fills would be a different category.

**Interview follow-up**  What if state says FILLED for 200 of 500?

Check reductions, corrections, late events and event ordering. Send inconsistent states to an exceptions report.

### What quantity has yet to execute on each request?

**Syllabus**  Calculate remaining quantities.

Left join from all orders and keep negative results visible.

~~~sql
SELECT o.order_id,o.qty-COALESCE(SUM(f.qty),0) AS unexecuted
FROM orders o LEFT JOIN own_fills f ON o.order_id=f.order_id
GROUP BY o.order_id,o.qty ORDER BY o.order_id;
~~~

| order_id | unexecuted |
|---|---|
| 101 | 0 |
| 102 | 300 |
| 103 | 200 |
| 104 | 0 |

101 and 104 have zero, 102 has 300 and 103 has 200. The 200 on 103 is unconfirmed exposure. An unexecuted quantity is not necessarily live leaves.

**Interview follow-up**  Why not clamp negatives to zero?

A negative can reveal an overfill, duplicated execution or missing quantity change. Preserve the diagnostic.

### Which order lacks an explicit acknowledgement?

**Syllabus**  Find orders without acknowledgements.

Use a correlated anti-join against only ACK events.

~~~sql
SELECT o.order_id FROM orders o WHERE NOT EXISTS
 (SELECT 1 FROM order_events e WHERE e.order_id=o.order_id AND e.kind='ACK');
~~~

| order_id |
|---|
| 103 |

103 has SENT and no ACK. It might still be live at the broker. Search independent broker state using the original identity before considering any resend.

**Interview follow-up**  Could a fill arrive before a separate ACK?

Yes under some profiles. Compare the expected business protocol and any later evidence of acceptance.

### How do you recover the last recorded state for every order?

**Syllabus**  Find the latest order state.

Partition events by order and order by time and the deterministic event tie-breaker.

~~~sql
SELECT order_id,kind,at_ms FROM last_state ORDER BY order_id;
~~~

| order_id | kind | at_ms |
|---|---|---|
| 101 | FILLED | 12 |
| 102 | PARTIAL | 260 |
| 103 | SENT | 200 |
| 104 | FILLED | 308 |

101 FILLED at 12, 102 PARTIAL at 260, 103 SENT at 200 and 104 FILLED at 308 ms. Inspect the last_state view definition in 14.14.

**Interview follow-up**  When is this rule insufficient?

If arrival order differs from authoritative event order. Reconstruct from source sequence, revisions and explicit cancellation links.

### Which execution breaks remain after matching both ledgers?

**Syllabus**  Reconcile OMS and broker executions.

Start from the union of scoped keys and compare amount, order and price.

~~~sql
WITH ids AS (SELECT exec_id FROM own_fills UNION SELECT exec_id FROM fills WHERE src='BRK')
SELECT i.exec_id,a.qty AS local_qty,b.qty AS broker_qty FROM ids i
LEFT JOIN own_fills a ON a.exec_id=i.exec_id
LEFT JOIN fills b ON b.exec_id=i.exec_id AND b.src='BRK'
WHERE a.exec_id IS NULL OR b.exec_id IS NULL OR a.qty<>b.qty
 OR a.order_id<>b.order_id OR a.px_cents<>b.px_cents ORDER BY i.exec_id;
~~~

| exec_id | local_qty | broker_qty |
|---|---|---|
| E3 | 200 | 180 |
| E4 | 100 | NULL |
| E5 | NULL | 20 |

E3 is 200 versus 180. E4 has 100 locally only. E5 has 20 at the broker only. The E3 excess and E5 absence offset for order 102 while the execution histories disagree.

**Interview follow-up**  Why can equal net share quantities hide settlement risk?

Fees, allocations and settlement instructions can use the individual execution ID. A net match cannot validate those references.

### Which inbound FIX range is absent?

**Syllabus**  Identify sequence number gaps.

Deduplicate sequence observations and compare adjacent values separately by session.

~~~sql
WITH nums AS (SELECT DISTINCT session_id,seq_no FROM fix_messages),
lagged AS (SELECT session_id,seq_no,LAG(seq_no) OVER
 (PARTITION BY session_id ORDER BY seq_no) AS prev_seq FROM nums)
SELECT session_id,prev_seq+1 AS gap_start,seq_no-1 AS gap_end
FROM lagged WHERE seq_no>prev_seq+1;
~~~

| session_id | gap_start | gap_end |
|---|---|---|
| 1 | 41 | 41 |

Session 1 jumps from 40 to 42, so 41 is missing in the observed records. The second 42 should not create a second gap. Session 2 has 7 and 8.

**Interview follow-up**  What must you check before requesting replay?

Direction, epoch, initial expected number, log completeness, resets and any valid gap fills. Use the session recovery procedure.

### What is the gross traded volume for each instrument?

**Syllabus**  Calculate daily trading volume.

Sum unsigned effective shares by trading date and symbol on one ledger.

~~~sql
SELECT o.trade_day,o.symbol,SUM(f.qty) AS shares FROM own_fills f
JOIN orders o ON o.order_id=f.order_id GROUP BY o.trade_day,o.symbol ORDER BY o.symbol;
~~~

| trade_day | symbol | shares |
|---|---|---|
| 2026-06-15 | ALD | 1200 |
| 2026-06-15 | BRK | 100 |

On June 15 ALD has 1,000 buys plus 200 sells for 1,200 gross. BRK has 100. The local ALD position from zero is 800, a different measure.

**Interview follow-up**  How do you handle multiple currencies?

Share volume remains instrument-specific. Convert cash measures at stated rates and times before summing across currencies.

### Which broker has the lower signed arrival shortfall?

**Syllabus**  Rank brokers by execution performance.

For buys use fill minus reference. Reverse it for sells. Weight by traded quantity and divide by reference consideration.

~~~sql
WITH costs AS (SELECT o.broker_id,
 10000.0*SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)*f.qty*(f.px_cents-o.arrival_cents))
 /NULLIF(SUM(f.qty*o.arrival_cents),0) AS bps
 FROM own_fills f JOIN orders o ON f.order_id=o.order_id GROUP BY o.broker_id)
SELECT broker_id,ROUND(bps,3) AS cost_bps,DENSE_RANK() OVER(ORDER BY bps) AS place_no
FROM costs ORDER BY place_no,broker_id;
~~~

| broker_id | cost_bps | place_no |
|---|---|---|
| 1 | -8.0 | 1 |
| 2 | 16.556 | 2 |

Oak has −2,000 cents cost over 2,500,000 reference cents or −8 bp. Elm has +1,000 over 604,000 cents or +16.556 bp. Lower cost ranks first. Fees and missed quantity are excluded.

**Interview follow-up**  Is this a defensible broker selection rule?

Only a descriptive fixture. Compare similar size, spread, volatility, urgency, completion, fees and uncertainty across many orders.

### What is marked P&L by symbol after commissions?

**Syllabus**  Calculate instrument-level P&L.

Select one price at the cutoff. Use signed quantity times mark less fill price, then subtract each fee once.

~~~sql
WITH marks AS (SELECT m.*,ROW_NUMBER() OVER(PARTITION BY symbol ORDER BY at_ms DESC) AS rn
 FROM market_prices m WHERE at_ms<=1000)
SELECT o.symbol,SUM((CASE WHEN o.side='B' THEN 1 ELSE -1 END)
 *f.qty*(m.px_cents-f.px_cents)-c.fee_cents) AS net_cents
FROM own_fills f JOIN orders o ON f.order_id=o.order_id
JOIN marks m ON m.symbol=o.symbol AND m.rn=1
JOIN commissions c ON c.exec_id=f.exec_id GROUP BY o.symbol ORDER BY o.symbol;
~~~

| symbol | net_cents |
|---|---|
| ALD | 28880 |
| BRK | -1010 |

ALD buy legs earn 14,000 and 18,000 cents. The sale loses 3,000 against the mark. After 120 cents in fees net is $288.80. BRK loses $10.10. Combined net is $278.70.

**Interview follow-up**  What if the mark is missing?

Publish an explicit unpriced exception and suppress completeness claims. The fixture’s inner join assumes every symbol has a valid mark and fee.

### Which first acknowledgement took longer than 50 ms?

**Syllabus**  Find abnormal processing delays.

Use the earliest matching ACK per order and subtract the send time.

~~~sql
SELECT o.order_id,MIN(e.at_ms)-o.sent_ms AS delay_ms
FROM orders o JOIN order_events e ON o.order_id=e.order_id AND e.kind='ACK'
GROUP BY o.order_id,o.sent_ms HAVING MIN(e.at_ms)-o.sent_ms>50;
~~~

| order_id | delay_ms |
|---|---|
| 102 | 150 |

Order 102 took 250 minus 100 or 150 ms. No measured response exists for 103. Report it as outstanding rather than a zero-latency success.

**Interview follow-up**  What does the interval include?

Everything between the two capture points, potentially queuing, network, broker and local handling. It is not automatically network latency.

### Which nonterminal orders have been quiet for over 700 ms?

**Syllabus**  Identify stale orders.

Use the last event and a reproducible observation time of 1,000 ms.

~~~sql
SELECT order_id,kind,1000-at_ms AS age_ms FROM last_state
WHERE kind IN ('SENT','ACK','PARTIAL') AND at_ms<300 ORDER BY order_id;
~~~

| order_id | kind | age_ms |
|---|---|---|
| 102 | PARTIAL | 740 |
| 103 | SENT | 800 |

Order 102 has been quiet 740 ms and 103 for 800 ms. The first is partially executed. The second lacks acknowledgement. A quiet limit can legitimately keep working.

**Interview follow-up**  Should both trigger identical remediation?

No. Compare session, expected activity, order type, open exposure and service targets separately.

### Where does the supplied position disagree with fills?

**Syllabus**  Investigate position mismatches.

Roll up signed effective quantities by account and symbol, including keys on either side.

~~~sql
WITH calc AS (SELECT o.account_id,o.symbol,
 SUM(CASE WHEN o.side='B' THEN f.qty ELSE -f.qty END) AS net
 FROM orders o JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id,o.symbol),
keys_all AS (SELECT account_id,symbol FROM calc UNION SELECT account_id,symbol FROM positions)
SELECT k.account_id,k.symbol,a.net,p.qty FROM keys_all k
LEFT JOIN calc a ON a.account_id=k.account_id AND a.symbol=k.symbol
LEFT JOIN positions p ON p.account_id=k.account_id AND p.symbol=k.symbol
WHERE a.net IS NULL OR p.qty IS NULL OR a.net<>p.qty;
~~~

| account_id | symbol | net | qty |
|---|---|---|---|
| 7 | ALD | 800 | 820 |

Account 7 ALD computes to 800 versus reported 820, a +20 reported excess. BRK agrees at 100. Verify opening positions, corrections and cutoff before any repair.

**Interview follow-up**  Which independent evidence should settle the dispute?

Use time-aligned broker and custody records with matching settlement basis. Distinguish trade-date positions from settled holdings.

### What does a one-row-per-account operating report show?

**Syllabus**  Generate operational reports.

Aggregate trades, incidents and delivery obligations independently before joining.

~~~sql
WITH trades AS (SELECT o.account_id,SUM(f.qty) AS gross_qty FROM orders o
 JOIN own_fills f ON o.order_id=f.order_id GROUP BY o.account_id),
issues AS (SELECT o.account_id,COUNT(*) AS tickets FROM orders o
 JOIN incidents i ON i.order_id=o.order_id GROUP BY o.account_id),
delivery AS (SELECT a.account_id,SUM(a.qty-COALESCE(x.done,0)) AS remaining
 FROM allocations a LEFT JOIN
 (SELECT allocation_id,SUM(delivered) AS done FROM settlements GROUP BY allocation_id) x
 ON x.allocation_id=a.allocation_id GROUP BY a.account_id)
SELECT c.label,b.account_id,t.gross_qty,i.tickets,d.remaining FROM accounts b
JOIN clients c ON b.client_id=c.client_id LEFT JOIN trades t ON t.account_id=b.account_id
LEFT JOIN issues i ON i.account_id=b.account_id LEFT JOIN delivery d ON d.account_id=b.account_id;
~~~

| label | account_id | gross_qty | tickets | remaining |
|---|---|---|---|---|
| Cedar | 7 | 1300 | 3 | 100 |

Cedar account 7 has 1,300 gross shares, three tickets and 100 not yet delivered. Allocation 2 expects 600 against 500 received. Counting tickets after a raw fill join could inflate totals.

**Interview follow-up**  What extra fields belong on a live report?

Business cutoff, source freshness, units, owners, severity, due time and unresolved exception IDs. Pending delivery need not yet be overdue.

### Quick revision

Separate delivery identity, economic effect and report grain. Verify all three using an independent ledger.

### Solved practice

**Which delivery is duplicated within its source?**

Hint — Group before deduplicating. Compare every economic field to distinguish a replay from a conflict.

**Solution**  E2 has two OMS deliveries with identical order, quantity and price. Count the delivery twice in transport metrics and its economic effect once. See Q01 in trading.sql for the complete query.

**Which trade IDs are present on only one ledger?**

Hint — Use a symmetric existence test. The exercise has exactly two sources.

**Solution**  E4 is OMS-only. E5 is broker-only. A quantity discrepancy on E3 is a separate exception and cannot be found by an ID-only test. See Q02 in trading.sql for the complete query.

**How do you calculate execution-weighted price per order?**

Hint — Divide total gross cents by total eligible shares and by 100.

**Solution**  Order 101 has 2,498,000 cents over 1,000 shares or $24.98. Orders 102 and 104 average $25.15 and $10. Order 103 has no qualifying fill. See Q03 in trading.sql for the complete query.

**Which order is genuinely working and partially filled?**

Hint — Require both a working latest status and a filled amount between zero and requested size.

**Solution**  Order 102 has 200 of 500 recorded and the latest event is PARTIAL. A canceled order with historical fills would be a different category. See Q04 in trading.sql for the complete query.

**What quantity has yet to execute on each request?**

Hint — Left join from all orders and keep negative results visible.

**Solution**  101 and 104 have zero, 102 has 300 and 103 has 200. The 200 on 103 is unconfirmed exposure. An unexecuted quantity is not necessarily live leaves. See Q05 in trading.sql for the complete query.

**Which order lacks an explicit acknowledgement?**

Hint — Use a correlated anti-join against only ACK events.

**Solution**  103 has SENT and no ACK. It might still be live at the broker. Search independent broker state using the original identity before considering any resend. See Q06 in trading.sql for the complete query.

**How do you recover the last recorded state for every order?**

Hint — Partition events by order and order by time and the deterministic event tie-breaker.

**Solution**  101 FILLED at 12, 102 PARTIAL at 260, 103 SENT at 200 and 104 FILLED at 308 ms. Inspect the last_state view definition in 14.14. See Q07 in trading.sql for the complete query.

**Which execution breaks remain after matching both ledgers?**

Hint — Start from the union of scoped keys and compare amount, order and price.

**Solution**  E3 is 200 versus 180. E4 has 100 locally only. E5 has 20 at the broker only. The E3 excess and E5 absence offset for order 102 while the execution histories disagree. See Q08 in trading.sql for the complete query.

**Which inbound FIX range is absent?**

Hint — Deduplicate sequence observations and compare adjacent values separately by session.

**Solution**  Session 1 jumps from 40 to 42, so 41 is missing in the observed records. The second 42 should not create a second gap. Session 2 has 7 and 8. See Q09 in trading.sql for the complete query.

**What is the gross traded volume for each instrument?**

Hint — Sum unsigned effective shares by trading date and symbol on one ledger.

**Solution**  On June 15 ALD has 1,000 buys plus 200 sells for 1,200 gross. BRK has 100. The local ALD position from zero is 800, a different measure. See Q10 in trading.sql for the complete query.

**Which broker has the lower signed arrival shortfall?**

Hint — For buys use fill minus reference. Reverse it for sells. Weight by traded quantity and divide by reference consideration.

**Solution**  Oak has −2,000 cents cost over 2,500,000 reference cents or −8 bp. Elm has +1,000 over 604,000 cents or +16.556 bp. Lower cost ranks first. Fees and missed quantity are excluded. See Q11 in trading.sql for the complete query.

**What is marked P&L by symbol after commissions?**

Hint — Select one price at the cutoff. Use signed quantity times mark less fill price, then subtract each fee once.

**Solution**  ALD buy legs earn 14,000 and 18,000 cents. The sale loses 3,000 against the mark. After 120 cents in fees net is $288.80. BRK loses $10.10. Combined net is $278.70. See Q12 in trading.sql for the complete query.

**Which first acknowledgement took longer than 50 ms?**

Hint — Use the earliest matching ACK per order and subtract the send time.

**Solution**  Order 102 took 250 minus 100 or 150 ms. No measured response exists for 103. Report it as outstanding rather than a zero-latency success. See Q13 in trading.sql for the complete query.

**Which nonterminal orders have been quiet for over 700 ms?**

Hint — Use the last event and a reproducible observation time of 1,000 ms.

**Solution**  Order 102 has been quiet 740 ms and 103 for 800 ms. The first is partially executed. The second lacks acknowledgement. A quiet limit can legitimately keep working. See Q14 in trading.sql for the complete query.

**Where does the supplied position disagree with fills?**

Hint — Roll up signed effective quantities by account and symbol, including keys on either side.

**Solution**  Account 7 ALD computes to 800 versus reported 820, a +20 reported excess. BRK agrees at 100. Verify opening positions, corrections and cutoff before any repair. See Q15 in trading.sql for the complete query.

**What does a one-row-per-account operating report show?**

Hint — Aggregate trades, incidents and delivery obligations independently before joining.

**Solution**  Cedar account 7 has 1,300 gross shares, three tickets and 100 not yet delivered. Allocation 2 expects 600 against 500 received. Counting tickets after a raw fill join could inflate totals. See Q16 in trading.sql for the complete query.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Window functions](https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

# Subject 15  /  Database Management Systems

---

<a id="ch-15-01"></a>

## 15.01–06  Database models and entity relationships

A blotter needs fast reads, but support also needs an auditable history. Start with the questions that must survive a crash, correction and replay.

### How do you choose a database model?

**Syllabus**  15.01  Database fundamentals · 15.02  Relational databases · 15.03  Nonrelational databases · 15.04  Database models

A database management system mediates persistent storage, access control, concurrent changes, queries and recovery. A relational model describes facts in relations with explicit domains, keys and constraints. SQL tables under ordinary queries can contain duplicate values, so declare required uniqueness. An order, its executions and settlement instructions often benefit from independent relations because they have different lifetimes.

A document model groups fields and bounded nested values around a read or write boundary. Key-value storage is efficient for direct lookups, a wide-column model can arrange events around partition access, and a graph model favors relationship traversal. Nonrelational does not imply no schema or no transactions. Validate identifiers and change rules in every model.

**Interview follow-up**  Why keep an event journal if the order row already has current status?

A projection answers what is visible now. An immutable history helps reproduce prior decisions, resolve competing reports and rebuild a damaged projection. Retain ordering and corrections.

### How would you draw the order domain?

**Syllabus**  15.05  Entities and relationships · 15.06  ER diagrams

An entity is something with persistent identity. A relationship describes participation and cardinality. Each order belongs to one account in this simplified design. It may have zero or many executions. A block execution split across funds needs a bridge entity carrying the allocated amount, account and revision.

~~~text
Client 1 ─── 1..* Account 1 ─── 0..* Order
Instrument 1 ─── 0..* Order 1 ─── 0..* Execution
Execution 1 ─── 0..* Allocation * ─── 1 Account
Allocation 1 ─── 0..* Settlement receipt
~~~

The minimums express business policy. Here a client needs an account before activation, while an accepted order can exist before a fill. An allocation may temporarily be missing while a block awaits instructions.

**Read ER diagrams from cardinality**  One parent can have zero or many children. A child references one parent and can have many executions. An account can receive portions of multiple executions, so introduce an allocation relation with execution ID, account ID, version and amount. A foreign key proves existence, while a separate control proves allocations sum to the trade.

**Interview follow-up**  Can a foreign key alone ensure a block is fully allocated?

No. It checks referenced existence. Compare the sum of effective allocations to the effective fill at the workflow transition into complete status.

### Quick revision

Choose identity, cardinality, lifecycle and atomic boundaries before picking a storage engine.

### Solved practice

**One execution is allocated 60 and 40 across two funds. The second fund receives two partial deliveries. Where should those deliveries live?**

Hint — Check which fact can repeat.

**Solution**  Create separate receipt rows under the second allocation. Sum receipts per allocation before joining to the execution so the 100-share fill is counted once.

### Further reading

- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)

---

<a id="ch-15-07"></a>

## 15.07–12  Keys, integrity and time-dependent identity

An execution ID repeats tomorrow. Distinguish accidental duplicates from legitimate reuse by writing down the identity guarantee.

### Which key should identify the trade?

**Syllabus**  15.07  Primary keys · 15.08  Foreign keys · 15.09  Candidate keys · 15.10  Composite keys

A superkey uniquely identifies rows. A candidate key is a minimal superkey. One candidate becomes the primary key and others remain alternate candidates. A composite key spans columns. If a broker guarantees IDs only within account and trade date, (broker, account, trade_date, exec_id) can be a candidate. Removing date makes legitimate reuse collide. Validate whether side, venue or session epoch actually belongs to that contract.

A compact surrogate trade_id is a practical primary key for child references. A distinct unique, non-null business constraint must still block the replay. Foreign keys from allocations to trade_id then connect to a stable parent. Delivery IDs remain independent.

**Interview follow-up**  Why can a wider key weaken deduplication?

Adding a changing receive timestamp lets the same event insert twice. Include only attributes defining the intended identity.

### What belongs in a constraint and what needs a transaction?

**Syllabus**  15.11  Constraints · 15.12  Referential integrity

NOT NULL makes required facts explicit. A CHECK can enforce positive quantity on ordinary fills, with corrections modeled as related events. A foreign key protects referential integrity. Choose restrictive parent deletion for audit history. Cascades are convenient for disposable children but can erase evidence. Index referencing keys for joins and enforcement.

An allocation sum spanning rows needs coordinated writes. Lock the relevant parent or use an atomic remaining-balance update, then commit the child and its effect together. When fills arrive before local order recovery, stage the evidence and link it after verification.

**Interview follow-up**  Why keep a payload comparison when a unique key exists?

A repeated ID with a different price could be a correction or counterparty defect. The constraint prevents double insertion but cannot decide which economics are correct.

### Quick revision

Use minimal scoped keys to protect business identity, surrogates for stable references and coordinated updates for cross-row invariants.

### Solved practice

**E7 belongs to broker B on Monday and Tuesday. Monday repeats with an altered price. How many effects are safe to infer?**

Hint — Compare date scope and payload separately.

**Solution**  Two dates permit two distinct identities. Quarantine the competing Monday versions pending authoritative correction evidence. Do not count the changed Monday delivery as a third fill.

### Further reading

- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)

---

<a id="ch-15-13"></a>

## 15.13–19  Normalization by worked decomposition

A flat export repeats desk names, broker details and order limits on every line. Use the business dependencies to decide which facts can safely be updated together.

### What is a functional dependency and why normalize?

**Syllabus**  15.13  Functional dependencies · 15.14  Normalization · 15.15  First normal form

X determines Y when any rows agreeing on X must agree on Y in every valid database state. A sample with one trade per account does not prove account determines trade. Repetition creates update anomalies, insertion constraints and loss of independent facts when the last child is removed.

For a current-state example let a line have key (order_id,line_no). order_id determines account_id and account_id determines desk_id. The pair determines allocated_qty. First normal form represents one value from its declared domain per attribute. Replace a comma-separated list of independently queried allocations with one row per line. Choose atomicity relative to the operations required.

**Interview follow-up**  When is a repeated desk identifier historically correct?

If it records assignment as of the trade. Define an effective-dated relation or immutable snapshot reference. Never silently reassign old trades after a later desk move.

### How do second and third normal forms change the design?

**Syllabus**  15.16  Second normal form · 15.17  Third normal form

Second normal form removes partial dependencies of non-prime attributes on any candidate key. Move account_id, which depends on order alone, out of the line relation. Keep Order(order_id,account_id) and Line(order_id,line_no,allocated_qty). Third normal form addresses dependencies such as order to account to desk. Store the current desk under Account(account_id,desk_id). Formally for each nontrivial dependency the determinant must be a superkey or the dependent attribute prime, meaning part of some candidate key.

Check that joining the decomposition reconstructs exactly the original facts without spurious combinations. For a binary decomposition a common attribute that determines one side is a sufficient lossless-join condition.

**Interview follow-up**  Does a single-column surrogate remove every partial dependency?

No. Alternate composite candidate keys still matter. Analyze meaning and all candidate keys before declaring a relation normalized.

### When does BCNF go further and when should you denormalize?

**Syllabus**  15.18  BCNF · 15.19  Denormalization

Boyce–Codd normal form requires every determinant of a nontrivial functional dependency to be a superkey. Suppose assignments use (desk,product) → specialist and specialist → product. Candidate keys are (desk,product) and (desk,specialist). Every attribute is prime, so the relation satisfies 3NF. Specialist alone does not determine desk, violating BCNF.

Separate SpecialistProduct and DeskSpecialist. Their join is lossless because specialist determines product. Preventing two specialists per desk-product now needs a cross-relation check. Dependency preservation can trade off against stronger normalization. A denormalized blotter should name its authoritative inputs, refresh lag, version and rebuild procedure.

**Denormalization**  Keeping client display name beside each historic trade may be an intentional as-of snapshot. Copying the current name into every open order creates update fan-out and disagreement when one write fails. Decide whether the field means then or now, define its owner and document how derived copies can be rebuilt.

**Interview follow-up**  How do you detect a drifting read model?

Compare counts, business keys, signed quantities and latest source offset at the same cutoff, then rebuild a sample from authoritative events.

### Quick revision

Infer dependencies from rules. Verify lossless reconstruction, enforceability and historical meaning after decomposition.

### Solved practice

**A table has fill_id, account_id, account_name and qty. Each fill belongs to one account. What update anomaly exists?**

Hint — Follow the transitive dependency.

**Solution**  Changing one current account name requires every associated fill to change. Move the name into an account relation unless the original text is an intentionally preserved execution-time fact.

### Further reading

- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)

---

<a id="ch-15-20"></a>

## 15.20–24  Transactional and analytical storage

One workload commits a single order at a time. Another examines a year of executions. Their preferred access patterns and failure boundaries differ.

### Why separate OLTP from OLAP?

**Syllabus**  15.20  OLTP · 15.21  OLAP · 15.22  Data warehouses

Online transaction processing favors short, selective operations, current state, concurrency and predictable commits. Online analytical processing favors scans, joins and aggregation across historical data. A warehouse can ingest transaction changes into an execution fact table with dimensions for time, instrument, broker and desk. Define one fact grain and handle corrections with a version or reversing effect.

Publish the warehouse’s last complete source position. A report at 16:00 might contain trades only through 15:57. Compare by watermark before raising a missing-trade incident. Use effective intervals when a dimension such as sector changes over time.

**Interview follow-up**  Why avoid running the annual report on the primary?

Large reads can evict hot pages, consume I/O and retain old versions. Even a read-only workload competes with order processing.

### How does physical layout affect work?

**Syllabus**  15.23  Indexing · 15.24  Storage structures

Row storage keeps attributes of a record together for point reads and updates. Columnar storage keeps like values together, allowing compression and selective scans. Ordered trees support point and range access. Log-structured designs accumulate writes in memory and sorted runs, then merge through compaction. This shifts work to later reads and background maintenance. Indexes speed selected searches at the cost of write amplification and memory.

**Indexing for different access paths**  A support query seeking one order can use an ordered index beginning with tenant and order ID. A report totaling almost all rows may be faster with a scan over a narrow analytical representation. Measure rows examined, storage and write amplification. Every extra index also consumes update and recovery work.

**Interview follow-up**  When is a full scan sensible?

When reading a large portion of a small table or a compressed analytical column. Thousands of random row lookups can exceed sequential scan cost.

### Quick revision

Match physical access and consistency to the workload. Label every analytical result with its grain and freshness.

### Solved practice

**An analyst sums a daily account balance snapshot across seven days. What is wrong?**

Hint — Distinguish stocks from flows.

**Solution**  Balances describe state at a point. For ending exposure select the last appropriate balance per account. For average exposure define a sampling or time-weighted average. Trade flow can be added across disjoint intervals.

### Further reading

- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [MySQL 8.0 / Storage engine](https://dev.mysql.com/doc/refman/8.0/en/innodb-storage-engine.html)

---

<a id="ch-15-25"></a>

## 15.25–30  Concurrency, conflicts and recovery

Two transactions both see enough remaining capacity. Explain precisely what prevents a double release and how a crash changes the answer.

### When should you lock and when should you compare versions?

**Syllabus**  15.25  Transactions · 15.26  Concurrency control · 15.27  Optimistic and pessimistic locking

A transaction groups changes. Concurrency control admits safe overlap using locks, snapshots or validation. Pessimistic locking obtains an exclusive decision right before changing data, useful when conflicts are frequent and transactions short. Optimistic control reads a version and updates only if still current. A zero affected count demands investigation, not an automatic assumption of success.

~~~sql
-- Illustrative risk table with one row per account
UPDATE risk_budget
SET available=available-70, version=version+1
WHERE account_id=7 AND version=12 AND available>=70;
~~~

A competing version change, absent row or exhausted amount can all return zero. Reread and revalidate. Record the unique reservation request in the same transaction so retry after a lost confirmation cannot reserve twice.

**Interview follow-up**  Why can optimistic locking be expensive on a hot account?

Many workers compute using the same old version and all but one repeat. A single ordered owner can reduce wasted work.

### Which anomalies survive a consistent snapshot?

**Syllabus**  15.28  Isolation anomalies · 15.29  Deadlock handling · 15.30  Recovery mechanisms

Lost updates overwrite earlier work. Write skew occurs when transactions read one shared invariant but update separate rows. If two gateways each see the other on duty and both disable themselves, no gateway remains. Guard the shared decision explicitly. Deadlocks arise when waiters form cycles. Capture the resource order, roll back the victim and retry the complete bounded unit.

Recovery depends on durable logs, checkpoints and a distinction between committed and incomplete transactions. A committed intent may need redelivery after a crash. Preserve a stable outbox ID and let the receiver deduplicate, because a crash after delivery but before marking sent will cause replay.

**Interview follow-up**  How do you test recovery rather than only the happy path?

Interrupt before commit, immediately after commit and after delivery before acknowledgement. Verify one business effect, no lost intent and a terminal audit record.

### Quick revision

Choose the invariant and its serialization point. State exactly what survives a crash and what can be replayed.

### Solved practice

**Two workers read version 12 with 100 remaining. They request 70 and 50. The 70 update commits first. What should the other do?**

Hint — Check affected rows before proceeding.

**Solution**  The second update fails the version predicate. Reread 30 remaining and reject or replan under the original authorization. Never subtract 50 from the stale copy.

### Further reading

- [MySQL 8.0 / InnoDB isolation](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)
- [MySQL 8.0 / Locking](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)

---

<a id="ch-15-31"></a>

## 15.31–36  Replication, sharding and partition behavior

A regional link fails while both desks can still reach their local database. Which operations may continue without double-spending a limit?

### Why replicate and partition for different reasons?

**Syllabus**  15.31  Replication · 15.32  Partitioning · 15.33  Sharding · 15.34  Distributed databases

Replication maintains copies of largely the same data for recovery or reads. Partitioning divides data, for example monthly ranges. Sharding distributes partitions across hosts. A distributed database must route requests, agree on ownership, handle membership changes and account for partially failed operations. Replication does not divide all writes and a shard is not automatically a backup.

Hashing account ID tends to spread independent accounts. Range sharding supports contiguous reads but a rising timestamp can concentrate new writes. One account producing half the traffic can stay hot even with uniform hashing. Consider separating expensive analytics while preserving one owner for the account limit.

**Interview follow-up**  Why can a query become slower as shards are added?

Without a targeting key it may scatter to every shard. Merge and coordination cost grow, and the slowest participant can determine response time.

### How do you explain CAP without the slogan?

**Syllabus**  15.35  CAP theorem · 15.36  Strong and eventual consistency

During a network partition, a system cannot guarantee both linearizable behavior for every operation and a successful response to every request at every nonfailed node. With one remaining reservation, disconnected writers cannot independently approve the same last unit and still present one correct real-time history. A minority may reject writes. That sacrifices availability for that operation under the theorem’s definition.

Eventual consistency describes convergence if changes cease and communication resumes under the model. It supplies no automatic maximum staleness. An activity view can tolerate visible lag, but a hard limit needs an authority, consensus or preallocated disjoint budgets. State what “strong” means, for instance linearizable reads and writes on a single key.

**Interview follow-up**  Could both regions still accept some reservations?

Yes if each was granted a non-overlapping budget beforehand. They cannot safely spend one another’s unused share during the partition without coordination.

### Quick revision

Separate data placement, replicas, consistency contract and partition policy per operation.

### Solved practice

**Regions A and B each hold 50 units of a 100-unit budget. During disconnection A receives 70 and B receives 20. Can A approve all 70?**

Hint — Check local authority.

**Solution**  Only 50 are preallocated to A. It must defer or reject the excess under this design, even with spare global capacity. B can approve its 20.

**Three partitions each issue 50 against a global limit of 120. Give an offline-safe allocation.**

Hint — Bound the sum of local budgets.

**Solution**  Three individual budgets of 40 allow at most 120. This loses flexibility when one shard is busy. Reallocate only after an old budget is fenced or returned, preventing overlap during a partition.

### Five-stage interview · The risk check reads an old replica

Try each question aloud before checking the reasoning. Related practice is in Project 02.

#### 1. A write committed on the primary and a replica says no order exists. Is the commit lost?

A replica can lag while the primary commit remains durable under its configured policy. Check the write receipt, primary history and replica replay position. Treat absence on an asynchronously updated copy as inconclusive for a risk decision.

#### 2. Why can two individually valid writes exceed the limit?

With a limit of 100 and existing usage of 60, two writers each see room for 30. Both approve and usage becomes 120. Even fresh reads race if the check and reservation are separate operations. Enforce the invariant at the write owner.

#### 3. What does an atomic reservation look like?

Use a conditional update on one account row that increments reserved by the requested amount only when used plus reserved plus request is within limit. Require one affected row. Store the idempotency key and order in the same transaction and retry the whole unit on a retryable conflict.

#### 4. How do you handle a timeout after a possible commit?

Query the authoritative owner for the original request key and compare its payload. Do not release or reissue a reservation from stale data. During failover fence the former writer, establish the recovered commit boundary and reconcile uncertain orders.

#### 5. Should orders be sharded by instrument or account?

Account placement simplifies a per-account limit. Instrument placement can favor book locality while distributing an account’s exposure. For cross-shard limits choose a central authority or conservative preallocated budgets. Specify behavior when a shard is unreachable and prove aggregate budgets never exceed the cap.

### Further reading

- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Sharded cluster components](https://www.mongodb.com/docs/manual/core/sharded-cluster-components/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)

---

<a id="ch-15-37"></a>

## 15.37–42  Distributed commit, pools, caches and continuity

A filled order changes two services and triggers a client notification. Avoid promising an atomic outcome across systems that do not participate in one protocol.

### What does two-phase commit actually guarantee?

**Syllabus**  15.37  Distributed transactions · 15.38  Two-phase commit

A coordinator asks every transactional participant to prepare. Each yes vote requires durable state sufficient to honor the later decision and may retain locks. If every participant agrees the coordinator records commit durably before announcing it. A no vote leads to abort. Participants apply the decision and can acknowledge repeated delivery safely.

A prepared participant that loses contact may be unable to determine the outcome. It must recover the decision instead of choosing locally because others may already have committed. This blocking risk matters for latency-sensitive operations. A broker or email endpoint normally lies outside such a transaction.

**Interview follow-up**  When would an outbox or compensation be preferable?

When a local commit and reliable asynchronous delivery are acceptable. A compensating action is another business event, such as a correcting booking, and may need authorization. It does not erase a completed trade.

### What usually fails first when read traffic grows?

**Syllabus**  15.39  Database scaling · 15.40  Connection pooling · 15.41  Caching

Measure service time and utilization before adding replicas, partitioning writes or scaling vertically. At 500 requests/s holding one connection for 40 ms each, mean checked-out demand is 20. A pool of 20 has no burst margin. Bound queues and total connections across instances. Avoid holding a connection while waiting on unrelated network calls.

A cache-aside read checks cache, loads on miss and stores with a lifetime. A burst of concurrent misses can overwhelm the database. Coalesce refreshes and spread expiration times. Version entries to prevent a slow old read from overwriting a newer value. Keep authorization or risk data authoritative when stale actions are unsafe.

**Caching and staleness**  A cache entry marking an account enabled may outlive a suspension. Include account, environment and entitlement version in the key. Invalidate on changes, cap lifetime and require fresh authoritative evidence for critical permissions. A high hit ratio is meaningless if a risk decision used an obsolete limit.

**Interview follow-up**  Why can a larger cache make stale decisions last longer?

Capacity eviction becomes less likely. Invalidation, freshness checks and TTL must enforce the required policy independently of memory pressure.

### How do you test a restore spanning databases?

**Syllabus**  15.42  Database backup and recovery

Record consistent recovery positions and application schema versions. Restore into isolation, replay each log to the agreed business boundary and compare upstream intent, downstream receipt and outstanding outbox state. Disable external delivery during the restore. Re-enable only after deduplication state is proven. Record measured data loss and time to first verified transaction.

**Interview follow-up**  What would you check beyond row count?

Key sets, signed amounts, per-account balances, referential checks, permission restoration and the ability to replay one known event without duplicating it.

### Quick revision

Name participants in atomic commit, bound pool and cache behavior, and recover to a shared business boundary.

### Solved practice

**A prepared participant times out after sending yes. Why not roll back immediately?**

Hint — Consider what the coordinator could already have recorded.

**Solution**  A committed decision may exist and another participant may already have applied it. Consult durable coordinator recovery state and follow the transaction protocol. Alert on held locks and elapsed time.

### Further reading

- [MIT / Distributed systems](https://pdos.csail.mit.edu/6.824/)
- [Carnegie Mellon / Database systems lectures](https://15445.courses.cs.cmu.edu/fall2024/schedule.html)
- [MySQL 8.0 / Point-in-time recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)

---

<a id="ch-15-43"></a>

## 15.43–45  Financial precision and ledger design

A one-cent discrepancy across a million postings can be a deterministic rounding policy error. Make every scale, conversion and rounding boundary reproducible.

### How would you store a fractional execution and its fee?

**Syllabus**  15.43  Financial data precision · 15.44  Decimal versus floating-point storage

Binary floating point approximates many decimal fractions. It works for numerical risk models with tolerances, but booked amounts need explicit decimal or scaled-integer rules. DECIMAL(p,s) reserves p total decimal digits including s fractional digits. DECIMAL(12,4) permits eight integer digits. Store currency, unit, scale and applicable instrument version. Check intermediate products and cumulative sums for overflow.

At a 0.5% fee on two $1 fills each fee is $0.005. Under half-up rounding per fill the total is $0.02. On the $2 order rounding once gives $0.01. Neither convention is implied just by the database type. Keep unrounded inputs and the contract’s rounding stage.

**Interview follow-up**  How should a rounding remainder be allocated?

Use a documented deterministic policy such as largest fractional remainders with a stable tie break. Assert the allocated minor units add back exactly.

### What makes a ledger rebuildable?

**Syllabus**  15.45  Trading database design

Keep immutable source deliveries with received time, source scope and sequence. Validate to one business event plus explicit cancellations and corrections. Record balanced postings in native units with linked revisions. Update the query projection and delivery intent at a documented transaction boundary. Use separate event time, booking time and effective date, and retain reference data versions.

Rebuild an isolated projection from a checkpoint through a chosen offset. Compare balances, individual keys, allocation completeness and unposted events before switching readers. Preserve the prior projection for controlled rollback.

**Interview follow-up**  Why store the original value if the current one is correct?

Support must explain what was known when a decision occurred. Replacing the original loses the audit chain and makes an earlier statement impossible to reproduce.

### Quick revision

Treat scale, rounding scope, effective time and event identity as parts of the data model.

### Solved practice

**Allocate 100 cents equally to three accounts with ties broken by ascending account ID.**

Hint — Work in cents and distribute the remainder.

**Solution**  Flooring gives 33 cents each, leaving one. Assign it to the first account for 34, 33 and 33. Preserve the allocation rule and verify the total.

### Further reading

- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
- [Oracle / MySQL 8.0 reference manual](https://dev.mysql.com/doc/refman/8.0/en/)
- [MySQL 8.0 / Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)

# Subject 16  /  MongoDB

---

<a id="ch-16-01"></a>

## 16.01–06  Documents, BSON and event identity

An order gateway reads one desk configuration per session and appends thousands of events. MongoDB can represent both, but they have different update patterns.

### What does a MongoDB deployment store?

**Syllabus**  16.01  NoSQL fundamentals · 16.02  MongoDB architecture · 16.03  Databases and collections

NoSQL covers several nonrelational models. MongoDB organizes named databases into collections of BSON documents. A mongod process stores data and indexes and may be part of a replica set. A driver discovers eligible servers, pools connections and encodes commands. In a sharded cluster a mongos router targets shards. A database name is a namespace and authorization boundary, not proof of physical isolation.

A collection can contain differently shaped documents. Use validation for required fields, types and allowed ranges, and version the schema. Otherwise a new writer can store quantity as text and change comparison or aggregation semantics without a migration error.

**Interview follow-up**  Which access patterns would you define first?

Read current configuration by desk and revision, list a day’s ordered events and look up one execution by scoped identity. Each has a different index and retention requirement.

### Why does a document ID make a poor event clock?

**Syllabus**  16.04  Documents · 16.05  BSON · 16.06  ObjectId

BSON is a binary document representation with types beyond JSON, including Date, ObjectId, binary data, integer widths and Decimal128. Use UTC Date values for millisecond instants. Keep higher precision or source sequence separately. A string of hex characters and an ObjectId with the same display text differ in type. Index queries must use the stored type.

A standard ObjectId has 12 bytes including a seconds-level timestamp, process-random component and counter. Different generators and clock skew prevent strict business ordering. Use an explicit sequence per stream and epoch. The _id value identifies a document and does not automatically deduplicate two separately generated copies of one fill.

**Interview follow-up**  Why preserve the original timestamp next to a BSON Date?

A feed may have microseconds, offsets or an exchange day needed for audit. Converting to millisecond precision can create ties.

### Quick revision

Give identity, chronology and type separate fields. Design around actual reads and writes.

### Solved practice

**Two replicas of an incoming event receive different ObjectIds. Which index protects economic uniqueness?**

Hint — Identify the scope guaranteed by the source.

**Solution**  Use a unique compound key such as issuer, epoch and execution ID if that is the agreed scope. Compare the repeated economic fields and preserve delivery evidence independently.

### Further reading

- [MongoDB / BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)
- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)

---

<a id="ch-16-07"></a>

## 16.07–10  Embedding, references and document versioning

A desk needs one coherent set of routing limits. A continuously growing execution history has very different size and retention constraints.

### What belongs inside one document?

**Syllabus**  16.07  Embedded documents · 16.08  Arrays

Embed data read together, bounded in size and updated under the same invariant. An approved venue array with name, enabled flag and limit can change in one document update. MongoDB writes are atomic at the single-document level. Concurrent writers can still overwrite intentions if their filters check only the desk ID. Include the expected revision and increment it on change.

~~~javascript
db.config.updateOne(
  {_id:"desk7", rev:1},
  {$set:{limitQty:1200}, $inc:{rev:1}}
)
~~~

Inspect matchedCount. Zero can mean missing desk or stale revision. A match with no modification has a different meaning. Compare the loaded version before attempting another change.

**Interview follow-up**  How do you prevent an audit from using today’s limits for yesterday’s order?

Store the immutable approved revision and bind each decision to it. A mutable pointer can identify the active version without deleting history.

### When should you reference another collection?

**Syllabus**  16.09  Schema design · 16.10  Embedding versus referencing

Reference shared or independently changing entities and unbounded histories. Embedding all fills on an order can approach the 16 MiB BSON document limit and create a hot document. Store events separately with an ordered lookup index. Keep only a bounded projection on the order. Document the source offset used to build it.

Embedding duplicates some data but avoids extra reads. References avoid copying a frequently changing object but require a join, a second request or a maintained view. For rollout, let readers accept old and new versions, backfill in controlled batches, measure remaining legacy documents and then enforce validation.

**Interview follow-up**  What does a partial configuration rollout look like?

Two gateway instances report different revision IDs. Identify which requests used each, validate entitlements and restore a consistent accepted revision before releasing affected flows.

### Quick revision

Embed bounded facts sharing an atomic boundary. Reference unbounded history and independently owned data.

### Solved practice

**A profile embeds 100,000 events averaging 250 bytes each. Is it viable?**

Hint — Estimate payload before overhead.

**Solution**  About 25 million bytes already exceeds 16 MiB. Store append-only events separately and retain a bounded summary with a rebuild cursor.

### Further reading

- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)

---

<a id="ch-16-11"></a>

## 16.11–17  Queries, array matching and pagination

A venue exists in a configuration and another venue is enabled. A poorly scoped search can join those independent facts and route incorrectly.

### How do CRUD and comparison operators select records?

**Syllabus**  16.11  CRUD operations · 16.12  Query operators · 16.13  Comparison operators · 16.14  Logical operators

Create with insertOne or insertMany, read with find or findOne, change with updateOne or an intentional replacement, and remove only precisely scoped disposable records with deleteOne. A replacement can discard omitted fields. Use immutable event history and explicit correction records for trading facts.

Filters combine different fields by implicit AND. Use $or for alternatives, $and for explicit compound conditions, $in for a set, and $gt, $gte, $lt and $lte for bounds. A query for a null value can match missing fields too. Distinguish existence, type and explicit null when validating a configuration.

~~~javascript
db.events.find({session:"A",seq:{$gte:40,$lt:43},
  $or:[{qty:{$gte:500}},{exec:"E1"}]}, {_id:0,exec:1,seq:1})
~~~

**Interview follow-up**  Why validate numeric types before relying on a range query?

A text quantity and numeric quantity do not generally match the same numeric comparison. Count schema exceptions separately.

### How do you require two conditions on the same array element?

**Syllabus**  16.15  Array operators

For venues [{name:"X",enabled:false},{name:"Y",enabled:true}], independent dotted predicates on venues.name and venues.enabled can match different elements. Use $elemMatch for one element meeting both. Use $all to require multiple values in an array and $size for an exact length.

~~~javascript
db.config.find({venues:{$elemMatch:{name:"X",enabled:true}}})
~~~

**Interview follow-up**  What does this query return for the sample?

Nothing. X exists but is disabled. A separate enabled element cannot satisfy both conditions.

### How do you paginate a changing collection?

**Syllabus**  16.16  Projection · 16.17  Sorting and pagination

A projection selects returned fields. Inclusion and exclusion normally cannot mix except for _id suppression. Project identifiers and timestamps needed for the next cursor. Sort by an indexed compound key ending in a unique tie-breaker. Deep skip still discards work. Continue from the last tuple instead.

~~~javascript
db.events.find({order:101,$or:[
  {seq:{$gt:40}},{seq:40,exec:{$gt:"E1"}}
]}, {_id:0,seq:1,exec:1}).sort({seq:1,exec:1}).limit(50)
~~~

Use the sequence order only in the correct session and epoch. For a reproducible export define a fixed source boundary. A cursor alone cannot prevent a historical correction from changing already read pages.

**Sorting and pagination**  Sort on eventAt and a unique _id, then request later timestamps or equal timestamps with a larger _id. Include the same tenant scope in every request. A range index matching the scope and order can avoid deep skip costs. An ObjectId tie-break provides deterministic presentation without proving the true order of external events.

**Interview follow-up**  What breaks if two events share a timestamp and you page by timestamp alone?

A strict greater-than condition skips the rest of the tied group. Greater-than-or-equal can repeat it forever. Include a unique continuation key.

### Quick revision

Test types, missing fields, array element scope and tied sort keys. Validate both membership and order.

### Solved practice

**Enabled X and disabled Y are stored. A query asks for Y and enabled with separate dotted predicates. What is the danger?**

Hint — Each predicate can choose its own array element.

**Solution**  The document can be returned even though Y is disabled. Require both values in one $elemMatch and test negative examples.

### Further reading

- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [MongoDB / BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/)

---

<a id="ch-16-18"></a>

## 16.18–20  Updates, upserts and bulk recovery

An acknowledgement is lost after a write. Choose an update that can recover without applying a fill twice.

### Which update operators are replay-safe?

**Syllabus**  16.18  Update operators

$set assigns a specified value and $unset removes a field. Repeating the same assignment can be idempotent, but an old retry can overwrite a newer version without a revision guard. $inc changes a numeric field atomically within one document, so parallel increments can both count, including an unintended replay. $push appends even duplicate elements. $addToSet avoids an equal element and does not enforce uniqueness by one business attribute of an embedded object.

**Interview follow-up**  How can you apply a transition once?

Match order ID and expected prior state or revision, update state and increment revision together. If the match fails, read the current state and determine whether this transition already committed.

### What does an upsert guarantee?

**Syllabus**  16.19  Upserts

With upsert enabled, a match is updated and a miss can insert. Enforce uniqueness on the stable business key. $setOnInsert initializes only a new record. A replay must compare the stored payload. A duplicate-key error during a race is evidence to re-read the existing record under an appropriate consistency policy, not proof of equality.

~~~javascript
db.events.updateOne(
 {session:"A",epoch:1,exec:"E2"},
 {$setOnInsert:{order:101,qty:600,px:2500,seq:42}},
 {upsert:true}
)
~~~

**Interview follow-up**  Why exclude price from the identity filter?

Price can be the conflicting field. Using it as identity can make a changed message look like a second trade unless the true scoped unique key prevents it.

### What happens when a bulk write partially fails?

**Syllabus**  16.20  Bulk operations

An ordered batch normally stops at the first write error and preserves earlier successes outside a transaction. An unordered batch can continue other operations without preserving dependency order. Neither is automatically one atomic commit. Record input index, business ID, operation result, write-concern errors and any unknown outcomes. Retry only after classifying which operations can safely be repeated.

**Interview follow-up**  Can you use unordered writes for successive states of one order?

Only with independent commutative changes or explicit sequence guards and a recovery path. For an ordered state machine serialize by order.

### Quick revision

Distinguish atomic mutation from replay safety. Upsert needs scoped uniqueness and conflict handling.

### Solved practice

**An ordered batch of five operations fails on item 3 with a validation error. Which items should be retried?**

Hint — Separate confirmed successes from unattempted operations.

**Solution**  Verify 1 and 2 committed, correct 3, then address 3 through 5 in dependency order. A network interruption instead of a definite item error would require additional reconciliation.

### Further reading

- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)
- [MongoDB / Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

---

<a id="ch-16-21"></a>

## 16.21–26  Aggregation and enrichment

An execution dashboard should show one weighted price per order, together with the correct instrument. Start with the grain of each pipeline stage.

### Why filter early and project deliberately?

**Syllabus**  16.21  Aggregation pipelines · 16.22  $match · 16.23  $project

An aggregation pipeline passes documents between stages. $match reduces the population and can use a suitable index when placed early. $project defines output shape, expressions and allowed fields. Retain all join and identity fields until their final use. Pipeline optimizers can move some filters or prune fields, so measure stage cardinality rather than assuming an extra projection is faster.

**Interview follow-up**  How do you prevent aggregating transport duplicates?

Build from a validated economic event collection or explicitly classify duplicate keys first. Summing all raw deliveries reintroduces repeats.

### How do you calculate weighted price without averaging averages?

**Syllabus**  16.24  $group · 16.25  $sort

~~~javascript
db.events.aggregate([
 {$match:{session:"A",epoch:1,order:101}},
 {$group:{_id:"$order",shares:{$sum:"$qty"},
          cents:{$sum:{$multiply:["$qty","$px"]}}}},
 {$project:{shares:1,cents:1,avgCents:{$cond:[
   {$gt:["$shares",0]},{$divide:["$cents","$shares"]},null]}}},
 {$sort:{shares:-1,_id:1}}
])
~~~

$group collapses rows to one per key and does not guarantee output order. $sort reorders and can consume significant memory. For 400 at 2,495 cents and 600 at 2,500, the sums are 1,000 and 2,498,000. The result is 2,498 cents per share. Validate missing and nonnumeric fields before summing. Use exact types for booked monetary values.

**Interview follow-up**  Why include the secondary sort field?

Equal sizes otherwise have no guaranteed ordering. A unique secondary key makes pages and tests stable.

### What does $lookup return?

**Syllabus**  16.26  $lookup

A simple $lookup attaches an array of matching foreign documents. An order may have no match, one reference or many revisions. Joining current profile by desk alone can attach every version. Match both ID and recorded revision using an appropriate pipeline and index, and check match count before unwinding. Avoid repeating a large lookup for every raw tick when a small validated summary suffices.

**Interview follow-up**  Why can an empty result after enrichment be a serious fault?

An unmatched array dropped by a later unwind can erase trades from a report. Count unresolved references and show exceptions explicitly.

### Quick revision

Write down the input and output grain at every stage and retain the numerator and denominator.

### Solved practice

**Order A has 100 shares at 10 and B has 900 at 20. What should a combined pipeline return?**

Hint — Sum cash before dividing.

**Solution**  Total cash is 19,000 and total size 1,000. The weighted price is 19. An average of the two order averages gives 15.

**One execution has allocations of 30 and 70. Another has no allocations. Both executions have quantity 100. Explain how a naive unwind can hide the break.**

Hint — Check both multiplicity and disappearing documents.

**Solution**  Unwind repeats the first execution twice and drops the second, leaving an apparently correct total of 200. Summing by original identity reveals a missing allocation of 100 on the second execution.

### Five-stage interview · A MongoDB pipeline multiplies turnover

Try each question aloud before checking the reasoning. Related practice is in Project 16.

#### 1. One 100-share execution has three allocation documents. What should turnover count?

The execution contributes 100 shares once. An allocation report may have three rows summing to 100. Define the grain first and match the account, trading interval and event status on the correct collection.

#### 2. Why does a lookup followed by unwind produce 300?

The lookup attaches an array of matches. Unwinding repeats the parent once per element. Summing the parent quantity then counts three copies. An empty array can also remove an unallocated trade unless explicitly preserved, biasing the population in both directions.

#### 3. How would you expose allocation differences?

Match a bounded day, join by the full scoped execution ID and project both execution quantity and the sum of allocation quantities. Compute the difference before any unwind. For allocations 50, 30 and 15 the residual is 5. Distinguish a missing array from a valid zero.

#### 4. The code works on samples but scans a whole collection. What evidence matters?

Inspect execution statistics for the initial match and foreign access path, including keys and documents examined per result. Check type mismatches between string IDs and object identifiers. A selective initial index cannot make an unindexed foreign join cheap.

#### 5. Would you embed allocations instead?

Embedding can keep a small bounded allocation set with its execution and simplify atomic changes. Independently revised or unbounded histories favor separate versioned records. Capture the as-of version for reconciliation so a concurrent correction cannot masquerade as a missing account.

### Further reading

- [MongoDB / Aggregation](https://www.mongodb.com/docs/manual/aggregation/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

---

<a id="ch-16-27"></a>

## 16.27–30  Arrays, facets and running balances

A single report must show allocations, aggregate totals and event progression without multiplying the parent quantity.

### Where can an aggregation inflate totals?

**Syllabus**  16.27  $unwind · 16.28  $addFields · 16.29  $facet

$unwind emits one document per array element. With two allocations a parent quantity of 100 appears twice. Sum allocation quantities after unwinding or compute parent totals on the original stream. preserveNullAndEmptyArrays retains parents without elements for exception reporting. $addFields computes or replaces values while retaining other fields, so avoid overwriting raw measurements.

$facet passes one input population into parallel logical subpipelines. One branch can count parents while another unwinds allocations. Match before the facet and keep arrays bounded. Facet processing and final documents have size limits. It is unsuitable for packaging every raw message into one result.

~~~javascript
db.orders.aggregate([
 {$match:{desk:7}},
 {$facet:{
   parents:[{$count:"n"}],
   allocations:[{$unwind:"$allocations"},
    {$group:{_id:"$allocations.account",qty:{$sum:"$allocations.qty"}}}]
 }}
])
~~~

**Interview follow-up**  Why might a count branch produce an empty array?

A count stage with no input may yield no document. Distinguish an empty successful population from an incomplete source.

### What does a window preserve?

**Syllabus**  16.30  Window functions

$setWindowFields, available starting in MongoDB 5.0, adds a calculation to each document instead of reducing to one group. Partition by the business key, sort in a deterministic sequence and choose a documents frame or a value range. For the fixture a cumulative quantity of 400 then 1,000 does not establish session continuity because another sequence number may belong to a heartbeat or different order. Apply a final sort to guarantee display order.

**Interview follow-up**  When is a documents frame misleading?

A moving average of ten events covers different elapsed times during quiet and busy periods. Define the intended interval and missing-data policy.

### Quick revision

Unwind changes row multiplicity, facets isolate calculations and windows preserve event rows.

### Solved practice

**Two orders contain two allocations and no allocations respectively. How many output rows after unwind?**

Hint — Check the empty-array setting.

**Solution**  The default yields two rows for the first parent and none for the second. Preserving empty arrays yields three. Count distinct parent identities or use the parent branch for order totals.

### Further reading

- [MongoDB / Aggregation](https://www.mongodb.com/docs/manual/aggregation/)
- [MongoDB / Window stage](https://www.mongodb.com/docs/manual/reference/operator/aggregation/setWindowFields/)

---

<a id="ch-16-31"></a>

## 16.31–37  Indexes, expiry and explain plans

An order lookup takes seconds even though an index exists. Compare the query’s equality, ordering and range fields to the actual index definition.

### Which index serves each invariant?

**Syllabus**  16.31  Indexes · 16.32  Compound indexes · 16.33  Multikey indexes · 16.34  Unique indexes

A compound index such as {order:1,seq:1} can support equality on order and ordered sequence scans for that order. A sequence-only query may still examine many keys. A unique compound index on session, epoch and execution ID enforces the stated deduplication scope. Decide how missing keys are handled and require the necessary fields. In a sharded collection observe shard-key restrictions on unique indexes.

Indexing array values creates a multikey index. One document can contribute many keys, increasing write and memory cost. A compound multikey index cannot index two separate array-valued fields in the same indexed document. Use $elemMatch for constraints intended to apply to one element.

**Interview follow-up**  Can a unique multikey index enforce that an array has no duplicate elements inside one document?

No. Uniqueness primarily restricts duplicate index keys across documents. Enforce the intra-document rule separately.

### When is TTL appropriate?

**Syllabus**  16.35  TTL indexes

A single-field time-to-live index can expire temporary diagnostic documents using a BSON date and duration or an absolute expiry date with expireAfterSeconds zero. A background process removes eligible documents asynchronously. Expired data may still be readable until removal. Enforce access expiry in the application and avoid TTL on records subject to retention or on deduplication keys still needed for replay.

**Interview follow-up**  What if ten million records become eligible together?

Deletion work can consume substantial I/O and replication capacity. Plan staged retention and monitor lag and backlog before enabling a shorter lifetime.

### How do you interpret executionStats?

**Syllabus**  16.36  Explain plans · 16.37  Query optimization

~~~javascript
db.events.find({order:101}).sort({seq:1}).explain("executionStats")
~~~

Inspect the winning plan for collection scan, index scan, fetch and blocking sort. Compare nReturned, totalKeysExamined and totalDocsExamined. Reading 200,000 documents for 20 rows is about 10,000 documents per result. Check filters, types, collation, multikey fan-out and sort compatibility. A covered query may examine keys without fetching documents. Execution statistics run the query work, so reproduce with limits in a safe environment.

**Interview follow-up**  Why might a fast index scan still be expensive?

It can visit much of a large index, fetch many rows, sort or send a huge response. Compare total work and end-to-end latency under realistic concurrency.

### Quick revision

Choose indexes for an access path or invariant, then measure read benefit, write cost and retention effects.

### Solved practice

**The query returns 10 documents, examines 20 keys and 10 documents, but takes 1.5 seconds in the client. What else do you measure?**

Hint — The server plan only covers part of the request.

**Solution**  Instrument pool checkout, server selection, network, result sizes, decoding and application queuing. Compare server duration with the same request ID.

### Further reading

- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)
- [MongoDB / TTL indexes](https://www.mongodb.com/docs/manual/core/index-ttl/)
- [MongoDB / CRUD](https://www.mongodb.com/docs/manual/crud/)

---

<a id="ch-16-38"></a>

## 16.38–45  Replica elections and read guarantees

A successful update is followed by a stale configuration read. Identify write acknowledgement, eligible reader and visibility requirement separately.

### What happens during an election?

**Syllabus**  16.38  Replica sets · 16.39  Primary and secondary nodes · 16.40  Elections · 16.41  Oplog

A replica set elects a primary to accept ordinary writes. Secondaries replicate operations using the oplog and apply them locally. A primary that loses the required voting majority cannot remain a writable authority indefinitely. An election and driver topology refresh can interrupt writes. A three-voting-data-member example requires two votes. A candidate must satisfy eligibility and freshness requirements.

The oplog is a rolling history. A secondary offline beyond available history may require initial synchronization. A formerly primary node may roll back writes that never reached majority commitment. Record the uncertain write interval and inspect durable keys before application retries.

**Interview follow-up**  Why are three replicas in one failure domain insufficient?

The same outage can remove a voting majority together. Place voting data-bearing members across the failure domains the service must tolerate and measure cross-site acknowledgement latency.

### Is the nearest secondary a current source?

**Syllabus**  16.42  Replication lag · 16.43  Read preference

Replication lag is the distance between source progress and the secondary’s fetched or applied position. Inspect optimes, observed lag and oplog window. Read preference determines which members are eligible, for example primary, secondary or nearest subject to driver rules. Network proximity cannot guarantee recency. A stale-tolerant dashboard can use a secondary with a displayed watermark. A trading enablement decision needs stricter verification.

**Interview follow-up**  What if the writer is healthy but one region sees older limits?

Compare selected host, reader preference, applied position, configuration revision and any cache versions by region.

### What do read concern and write concern each control?

**Syllabus**  16.44  Read concern · 16.45  Write concern

Write concern governs requested acknowledgement, such as w:1 or majority, with journaling and topology settings affecting durability. A write-concern timeout does not undo the operation. Read concern governs permitted visibility, such as local or majority-committed data. A majority read on a lagging member may still be older than a recent write. Causally consistent sessions with appropriate majority reads and writes can provide read-your-writes under the documented conditions.

**Interview follow-up**  Does majority mean every replica has applied the write?

No. A majority acknowledgement is not an all-member visibility guarantee. Track the required revision explicitly when enabling a route.

### Quick revision

Write acknowledgement, read visibility and member selection answer three separate questions.

### Solved practice

**An update times out waiting for majority. A second lookup on a secondary shows revision 8 instead of 9. Should the client apply the increment again?**

Hint — Both observations can coexist with a successful write.

**Solution**  Treat the result as uncertain. Query the expected request identity and revision through the appropriate authority. Use the original version predicate and avoid a second unguarded increment.

### Further reading

- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)
- [MongoDB — Majority read concern](https://www.mongodb.com/docs/manual/reference/read-concern-majority/)

---

<a id="ch-16-46"></a>

## 16.46–50  Transactions and sharded routing

An order event and position may live on different shards. Check whether the invariant truly requires a synchronous distributed commit.

### When do you need a transaction?

**Syllabus**  16.46  Transactions

A single-document conditional update is atomic. A multi-document transaction can bind an event insert and a related position change when both must be visible together. Use a supported replica set or sharded deployment, one session, a short lifetime and compatible concerns. Avoid user interaction, large analytics and external delivery inside the callback. Some drivers retry transient transaction errors and handle uncertain commit outcomes separately.

**Interview follow-up**  Why can a notification inside a transaction callback repeat?

The callback may be retried after a transient failure. Persist an outbox item in the transaction and deliver separately by stable ID.

### How do the shard key, config servers and mongos interact?

**Syllabus**  16.47  Sharding · 16.48  Shard keys · 16.49  Config servers · 16.50  mongos

The shard key maps documents to distributed key ranges. Config servers maintain routing metadata. A mongos uses that metadata to target shards, combines results and refreshes stale routing information. Each shard typically runs as a replica set. A key equality can target a shard while an unrelated lookup may scatter. Migrations and skew can change latency without a query change.

A monotonically increasing timestamp can focus new writes in one range. A hashed key can distribute independent writes while making contiguous range queries more distributed. Evaluate cardinality, frequency, query targeting and the largest tenant. A single overactive account can remain hot under hashing.

**Sharding**  A monotonically rising time key may funnel new inserts into one range. A hashed key can distribute writes while making time-only investigations touch many shards. Compare targeted query count, observed skew and migration cost using tenant and date workloads. An index and a good shard distribution solve separate problems.

**Interview follow-up**  How can sharding affect deduplication?

A unique index incompatible with the shard key may not be supported for global uniqueness. Co-locate the business key under an enforceable unique constraint or use a designated identity authority.

### Quick revision

Co-locate facts with one invariant where practical. Model how reads, uniqueness and failures cross shards.

### Solved practice

**An account-based shard scheme sends 70% of writes to one customer. Will doubling shard count halve peak load?**

Hint — Consider whether one account can split.

**Solution**  No. That account remains targeted together. Consider a bounded subpartition for independent events while retaining coordinated account risk, then test read fan-out and migration cost.

### Further reading

- [MongoDB / Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [MongoDB / Sharded cluster components](https://www.mongodb.com/docs/manual/core/sharded-cluster-components/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)

---

<a id="ch-16-51"></a>

## 16.51–56  Recovery, diagnosis and a versioned routing lab

A deployment changes a venue flag and fills start appearing twice. Reproduce the state change on synthetic documents before proposing a repair.

### What proves a database can recover?

**Syllabus**  16.51  Backup and restore · 16.52  Monitoring

Choose topology-aware consistent backups and a recovery point covering metadata and data. Test restoration in isolation, prevent test workers from sending real traffic and verify collection counts, indexes, validators, active revisions, latest durable business keys and time to recover. Replication alone can copy a logical mistake.

Track query latency, operation mix, connections, cache pressure, disk headroom, replication progress, elections and backup age. Alert on verified recovery readiness and oldest unprocessed event as well as server uptime.

**Monitoring the read path**  Separate connection checkout wait, server execution, result size and client decoding. A query returning 500 large documents may have a fast index scan yet spend most of its time transferring data. Compare examined-to-returned ratio, replication lag, pool saturation and operation latency before adding another index.

**Interview follow-up**  Why restore indexes and validators before reopening writes?

A missing unique key or schema rule can accept duplicate or malformed events even though restored document counts agree.

### How do you separate a connection problem from a slow query?

**Syllabus**  16.53  Slow query investigation · 16.54  Connection failures

Measure DNS and TLS setup, authentication, driver server selection, checkout and server execution individually. Verify service name, trust chain, authentication database, replica set name, required privileges and eligible primary. A full client pool can mimic a network timeout. Compare the same bounded query on representative data, review slow-operation evidence with sensitive filters redacted and examine plan changes.

**Interview follow-up**  Why avoid simply increasing every timeout?

It can hold scarce connections longer and widen the ambiguous write interval. Identify the blocked stage and keep the operation within its business deadline.

### How would you choose MongoDB or MySQL for configuration and executions?

**Syllabus**  16.55  MongoDB versus MySQL · 16.56  Trading configuration and order event case study

MongoDB documents suit bounded heterogeneous desk configurations commonly read together. MySQL’s foreign keys, relational joins and typed constraints suit a ledger with complex cross-entity reporting. Either can store events. Base the decision on actual invariants, operational expertise and recovery evidence. Splitting systems creates cross-store ordering work, so choose a clear source for each fact and persist the config revision used by each order.

Download config-events.js for a local disposable mongosh exercise on MongoDB 5.0 or later. It creates a fresh practice database, prints its name and leaves it available for inspection. Use only an isolated training deployment. The example updates revision 1 to 2, rejects a stale writer and tests an identical replay plus a changed payload. It stores only the current profile for brevity. Retain a version history for actual audit.

**Practice file**  config-events.js

~~~javascript
// Run with mongosh in a disposable local training deployment, MongoDB 5.0+.
// A unique database name per run leaves prior practice attempts untouched.
const lab = db.getSiblingDB("tradeprep_" + new ObjectId().toHexString());
print(lab.getName());
const config = lab.config;
const events = lab.events;
config.insertOne({_id: "desk7", rev: 1, venues: [
    {name: "X", enabled: false}, {name: "Y", enabled: true}
]});
const stale = config.updateOne({_id: "desk7", rev: 0},
    {$set: {limitQty: 800}, $inc: {rev: 1}});
if (stale.matchedCount !== 0) throw Error("stale revision accepted");
const current = config.updateOne({_id: "desk7", rev: 1},
    {$set: {limitQty: 1200}, $inc: {rev: 1}});
if (current.modifiedCount !== 1) throw Error("configuration update failed");
const x = config.countDocuments({venues: {$elemMatch: {name: "X", enabled: true}}});
if (x !== 0) throw Error("venue mismatch");
events.createIndex({session: 1, epoch: 1, exec: 1}, {unique: true});
events.createIndex({order: 1, seq: 1});
const rows = [
    {session:"A", epoch:1, exec:"E1", order:101, seq:40, qty:400, px:2495, configRev:2},
    {session:"A", epoch:1, exec:"E2", order:101, seq:42, qty:600, px:2500, configRev:2}
];
function ingest(row) {
    const key = {session:row.session, epoch:row.epoch, exec:row.exec};
    const result = events.updateOne(key, {$setOnInsert: row}, {upsert:true});
    if (result.upsertedCount === 1) return "added";
    const old = events.findOne(key);
    for (const k of ["order", "qty", "px", "configRev"]) {
        if (old[k] !== row[k]) throw Error("conflict " + row.exec);
    }
    return "replay";
}
rows.forEach(r => print(ingest(r)));
print(ingest(rows[1]));
let conflict = false;
try { ingest({...rows[1], qty:601}); }
catch (e) { if (e.message !== "conflict E2") throw e; conflict = true; }
if (!conflict) throw Error("conflict missed");
const total = events.aggregate([
    {$match:{order:101}},
    {$group:{_id:"$order", shares:{$sum:"$qty"}, cents:{$sum:{$multiply:["$qty","$px"]}}}}
]).toArray();
if (total.length !== 1 || total[0].shares !== 1000 || total[0].cents !== 2498000)
    throw Error("unexpected totals");
printjson(total);
printjson(events.aggregate([
    {$setWindowFields:{partitionBy:"$order",sortBy:{seq:1},
        output:{running:{$sum:"$qty",window:{documents:["unbounded","current"]}}}}},
    {$sort:{seq:1}}, {$project:{_id:0,seq:1,running:1}}
]).toArray());
~~~

**Interview follow-up**  What should this fixture demonstrate?

Two additions and one replay, a rejected 601-share conflict, a total of 1,000 shares for 2,498,000 cents and running quantities 400 then 1,000. A gap in execution numbers here is insufficient to infer a missing FIX message.

### Quick revision

Diagnose by stage, retain the applied revision and validate replay behavior independently of database availability.

### Solved practice

**The correct execution quantity is 600. A repeat uses 601 with the same scoped identifier. What should the script preserve?**

Hint — Inspect the payload after the upsert match.

**Solution**  Keep the original 600 and flag the conflicting delivery. The aggregate remains 1,000. A real approved correction needs a separate linked event and downstream reconciliation.

### Further reading

- [MongoDB / Data modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB / Transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [MongoDB / Replication](https://www.mongodb.com/docs/manual/replication/)
- [MongoDB / Indexes](https://www.mongodb.com/docs/manual/indexes/)

# Subject 17  /  Python Programming

---

<a id="ch-17-01"></a>

## 17.01  Python Fundamentals

A Python gateway checker accepts a quantity, computes consideration and formats a report. Trace each step from text input to object identity and exact money.

### What happens when you run a Python file?

**Syllabus**  Interpreter · Python execution · Source code and bytecode

The interpreter starts with an environment and module search path. CPython typically parses source, builds a code object containing bytecode and executes it in interpreter frames. Imported modules may use a compatible cached bytecode file. Bytecode is implementation and release specific. Syntax errors can prevent execution before any statement runs. Input-dependent conversion errors occur when the statement executes.

Use an if __name__ == "__main__" guard for command-line entry. Imports execute module-level initialization and normally reuse a loaded module within the process. Avoid opening database connections, launching jobs or reading production inputs merely because a test imported a utility.

**Interview follow-up**  Why might a package import in a terminal yet fail in a scheduler?

Check the actual executable, virtual environment, working directory, search path and installed version. Invoke the same interpreter for installation diagnostics and execution.

### What is the difference between assigning and copying?

**Syllabus**  Variables · Dynamic typing · Objects and references

Names refer to objects. Dynamic typing allows a name to be rebound to a different type. An assignment does not copy the original object. Equality compares values using the object protocol while is compares identity. Use is None for the singleton. Mutating a shared list changes what both names observe. Rebinding one name leaves the other binding alone.

~~~python
a = {"fills": [400]}
b = a
b["fills"].append(600)
b = {"fills": []}
print(a["fills"], a is b)   # [400, 600] False
~~~

**Interview follow-up**  Does Python pass a copy of a dictionary into a function?

The parameter receives a reference to the same object. An in-place mutation is visible, but assigning the parameter a new dictionary does not rebind the caller’s name.

### How would you validate and format an execution value?

**Syllabus**  Built-in data types · Type conversion · Operators · Input and output · Formatting · Mutable and immutable objects

Text input, including input(), arrives as str. bytes represents encoded data. Integers support arbitrary precision subject to memory. Floating point has binary rounding. bool is an int subclass, so reject booleans when accepting strict JSON integer quantities. Strings, integers and tuples are immutable containers or values. Lists, dictionaries and sets support mutation. A tuple can still reference a mutable list.

~~~python
from decimal import Decimal
raw = "00400"
if not (raw.isascii() and raw.isdecimal() and len(raw)<=9):
    raise ValueError("invalid quantity")
qty = int(raw,10)
if qty <= 0:
    raise ValueError("nonpositive quantity")
amount = qty * Decimal("24.95")
print(f"{qty:,} shares, USD {amount:,.2f}")
~~~

This prints 400 shares, USD 9,980.00. The slash operator performs true division, double slash floors and percent gives a remainder. For negative values floor division rounds down. Formatting is a presentation rule, not an accounting policy. Validate finiteness, sign, permitted scale and tick before booking.

**Interview follow-up**  Why preserve a raw identifier even if it looks numeric?

Converting 00400 to 400 is appropriate for a quantity but may merge two distinct external identifiers.

### Quick revision

Python names reference typed objects. Put strict validation and exact units at the boundary.

### Solved practice

**What do bool("False"), int("008") and -5 // 2 return?**

Hint — Check truthiness, default decimal parsing and floor division.

**Solution**  True, 8 and −3. Parse explicit allowed Boolean words rather than converting a nonempty string directly.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-17-02"></a>

## 17.02  Collections

Choose a collection by its invariant. Order, uniqueness, lookup cost and isolation between test cases matter more than concise syntax.

### Which container belongs in a replay detector?

**Syllabus**  Strings · Lists · Tuples · Sets · Dictionaries

A string represents Unicode text and supports immutable transformations. A list preserves ordered duplicates and efficient append. A tuple can express fixed fields. A set supports membership and difference without meaningful business ordering. A dictionary maps keys to values in insertion order, which is not automatically event-time order. Set and dict membership are typically constant time on average, while scanning a list is linear.

Keep a dictionary from a validated tuple of source, epoch and execution ID to canonical economics. A set answers “seen?” but cannot distinguish an identical replay from an altered price. A list of raw deliveries should remain available for diagnostics.

**Interview follow-up**  Why is dict(rows) risky when inputs contain repeated keys?

Later values replace earlier values silently. Compare payloads and classify repeats before insertion.

### How do sorting and slicing change the original?

**Syllabus**  Indexing · Slicing · Comprehensions · Sorting · Hashability

Index zero selects the first item and -1 the last. A slice excludes the stop. A list slice builds a shallow list. A comprehension materializes selected values while a generator expression can stream them. sorted returns a new list, list.sort changes the list in place and returns None. Python’s stable sort preserves input order on equal keys. If input order is arbitrary, include a deterministic secondary key.

~~~python
rows = [("E2",600),("E1",400),("E3",400)]
ranked = sorted(rows,key=lambda r:(-r[1],r[0]))
print([name for name,size in ranked[:2]])  # E2, E1
~~~

A dictionary key must be hashable with equality-compatible, stable hashing. A tuple of strings is suitable. A tuple containing a list is unhashable. Avoid mutable fields in equality-based keys.

**Hashability**  Equal dictionary keys must have equal hashes and must remain stable while stored. A tuple of immutable strings such as (venue, day, execution_id) can model a scoped key. A tuple containing a mutable list cannot be hashed. A mutable payload belongs in the value. A dictionary still needs a durable counterpart across process restarts.

**Interview follow-up**  When is sorting unnecessary?

To select a single maximum use max with a complete key. It scans once. Sorting all n records typically takes up to order n log n comparisons.

### Why does a copied configuration still change?

**Syllabus**  Shallow copy · Deep copy · Nested collections · collections module

A shallow copy duplicates the outer container but nested objects remain shared. deepcopy recursively copies supported objects and memoizes shared references, yet sockets, large graphs and identity-sensitive objects need explicit handling. Prefer small immutable versioned values for routing rules.

~~~python
from copy import deepcopy
from collections import Counter, defaultdict, deque
base = {"venues":["X"]}
shallow, isolated = base.copy(), deepcopy(base)
shallow["venues"].append("Y")
print(base,isolated)
counts = Counter(["E2","E1","E2"])
groups = defaultdict(list)
groups["A"].append(400)
recent = deque([1,2,3],maxlen=2)
~~~

Counter gives E2 twice. defaultdict creates missing buckets on indexing, and the bounded deque retains 2 and 3. Its silent eviction suits a rolling diagnostic sample, not a complete trade ledger.

**Interview follow-up**  Why avoid a list of repeated empty lists using multiplication?

Every element references the same inner list. Construct independent lists with a comprehension.

### Quick revision

Use the collection that preserves the facts you need. Know which operations allocate, mutate or silently discard.

### Solved practice

**Two records of E1 have quantities 400 and 401. What do a set, counter and keyed ledger each reveal?**

Hint — Ask which structure retains the payload.

**Solution**  An ID set shows one ID. A Counter shows two arrivals. A ledger comparing both values detects a conflict and should block automatic posting.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)

---

<a id="ch-17-03"></a>

## 17.03  Control Flow

A streaming reconciliation loop needs a clear decision for each row and a reliable statement about whether all input was examined.

### What does the loop else clause actually mean?

**Syllabus**  Conditions · Loops · break · continue · pass

if and elif select the first matching branch. A for loop consumes an iterable and a while loop reevaluates a condition. break exits the nearest loop. continue skips to its next iteration. pass performs no operation, so statements after it still run. A loop else runs on normal exhaustion, including zero iterations, and is skipped when break terminates the loop.

~~~python
for status in ["HEARTBEAT","FILL","GAP","FILL"]:
    if status == "HEARTBEAT":
        continue
    if status == "GAP":
        print("hold"); break
    print("apply",status)
else:
    print("complete")
~~~

Only the first fill applies. HOLD requires a recovery cursor. Do not mark an empty input complete unless the manifest allows it.

**Interview follow-up**  Why is except Exception followed by pass especially damaging here?

It can silently skip invalid events while the loop still finishes normally. Record rejected counts and make completeness conditional.

### How do enumerate, zip and range affect completeness?

**Syllabus**  enumerate · zip · range

enumerate(lines,2) labels the first data line after a one-line header as 2. range(0,10,3) represents 0,3,6,9 without a full list. zip pairs by position and normally stops at the shortest iterable. On Python 3.10+ strict=True raises on mismatched lengths. For older versions use zip_longest with an unambiguous sentinel. Even a strict positional pair does not establish matching trade identities.

**Interview follow-up**  Why not zip two sorted broker files?

One missing ID shifts every following pair. Use a full key comparison or advance a sorted merge according to the smaller key.

### How can a valid zero disappear?

**Syllabus**  Truthiness · Short-circuit evaluation

False, zero, None and empty collections are false in conditions. and and or short-circuit and return an operand. Using leaves or requested converts a valid zero into the original order quantity. Select the fallback only if leaves is None. For a denominator check, distinguish zero, missing, invalid and genuine empty business populations.

**Interview follow-up**  When is short-circuiting useful?

Check that a row exists before indexing it or that a denominator is valid before dividing. Avoid hiding required accounting side effects in a skipped expression.

### Quick revision

State the exit reason and input coverage. Treat zero, missing, unknown and failed separately.

### Solved practice

**What is the result of zip([1,2,3],["A","B"]) when consumed normally? How would you surface the issue?**

Hint — Which side controls termination?

**Solution**  Only (1,A) and (2,B) are produced. Use strict pairing where supported or zip_longest and explicitly reject the extra 3. Compare by identity for real events.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-04"></a>

## 17.04  Functions

A function contract should expose the inputs that affect a booking decision, including defaults, hidden state and exception behavior.

### Which parameters make invalid calls easy to spot?

**Syllabus**  Function definitions · Parameters · Return values · Positional arguments · Keyword arguments

def creates a callable and binds its name. Parameters are local names initialized by the call. Positional arguments bind by order and keyword arguments by name. A slash marks positional-only parameters and a bare star introduces keyword-only ones. return sends a value to the caller. Falling off the end returns None.

~~~python
def remaining(total: int, filled: int, *, canceled: int = 0) -> int:
    if min(total,filled,canceled)<0 or filled+canceled>total:
        raise ValueError("inconsistent cumulative state")
    return total-filled-canceled
print(remaining(1000,400,canceled=50))
~~~

The result is 550. Type annotations help readers and static analysis, but a boundary validator must still check incoming types.

**Interview follow-up**  Why force canceled to be named?

It is easy to swap numeric dimensions accidentally. A named call makes the unit and intention visible in review.

### When does a default argument become shared state?

**Syllabus**  Default arguments · Mutable default argument issues · *args · **kwargs · Lambda functions

Defaults are evaluated when the function is defined. A list default persists across calls, so a second account may see the first account’s entries. Use None as a sentinel and allocate inside the function. If None itself is meaningful, use a dedicated sentinel. Variadic positional arguments arrive in an args tuple and variadic keywords in a kwargs dictionary. Forward only documented options. A lambda is an expression-based function useful for short sort keys.

~~~python
def collect(*values, bucket=None, **options):
    if set(options) - {"reverse"}:
        raise ValueError("unknown option")
    if bucket is None:
        bucket = []
    bucket.extend(values)
    return sorted(bucket,reverse=options.get("reverse",False))
~~~

**Interview follow-up**  Does this helper mutate an explicitly supplied list?

Yes. It extends the caller’s bucket even though it returns a newly sorted list. Document that effect or copy first.

### What do closures and decorators retain?

**Syllabus**  Scope · Closures · Recursion · Decorators · Type hints

A name lookup generally follows local, enclosing, global and built-in scopes. A closure retains bindings from its enclosing function. Loop-created functions may all see the final loop value. Bind a current value through a factory or evaluated default. Recursion needs a base case and bounded depth. Prefer an iterative stack plus visited keys for untrusted order graphs.

A decorator transforms a callable at definition time. A wrapper can time calls and preserve metadata with functools.wraps. It should return the original result, propagate failures and keep measurements from masking errors. Type hints can express optional returns and callable contracts.

~~~python
def threshold(limit):
    return lambda qty: qty <= limit
checks = [threshold(n) for n in (100,200)]
print([f(150) for f in checks])  # False, True
~~~

**Interview follow-up**  Why might timing a generator function show near-zero time?

Calling it creates an iterator. Most work happens during consumption. Measure iteration and completion or abandonment explicitly.

### Quick revision

Make default state, argument binding, return type, mutation and failure behavior part of the contract.

### Solved practice

**What do three lambdas created as lambda: i inside a comprehension over range(3) return when called afterward?**

Hint — Consider when the free name is resolved.

**Solution**  All return 2. Use lambda i=i: i or a factory to preserve each iteration’s value.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-05"></a>

## 17.05  Object-Oriented Programming

Model a trade as immutable data and a booking service as behavior. Keep transport-specific details outside the economic calculation.

### Which data belongs to each object?

**Syllabus**  Classes · Objects · Constructors · Instance attributes · Class attributes · Instance methods · Class methods · Static methods

A class defines behavior and shared attributes. An instance carries its own state. Calling a class typically invokes __new__ to create and __init__ to initialize. Instance methods receive self. Class methods receive cls and make good alternate constructors. Static methods receive neither automatically. A mutable class attribute is shared unless shadowed, so build per-order lists inside the instance or with default_factory.

~~~python
from dataclasses import dataclass, field
@dataclass
class Order:
    target: int
    fills: list = field(default_factory=list)
    @classmethod
    def from_text(cls,text):
        return cls(int(text))
    @staticmethod
    def valid(qty):
        return type(qty) is int and qty>0
    def apply(self,qty):
        if not self.valid(qty) or sum(self.fills)+qty>self.target:
            raise ValueError("invalid fill")
        self.fills.append(qty)
o = Order.from_text("1000")
o.apply(400)
print(o.fills)
~~~

**Interview follow-up**  Why is this insufficient on a real desk?

It lacks identity, ordering, durability and synchronization. The list is publicly mutable and the sum is recomputed for every fill. Use a validated event ledger and maintain a checked total.

### When should you prefer composition over inheritance?

**Syllabus**  Inheritance · Encapsulation · Abstraction · Polymorphism · Method resolution order · Composition

Encapsulation hides representation behind operations enforcing invariants. An underscore is a convention rather than an access-control boundary. Abstraction exposes only the contract a caller needs. Polymorphism lets a simulator and live adapter implement the same interface. Inheritance fits a genuine substitutable subtype. Composition injects a transport, clock or repository so each can be replaced independently.

In multiple inheritance Python uses a consistent method resolution order visible through the class mro method. super follows that order, including cooperating siblings. Compatible signatures and a single cooperative call per layer matter. Avoid deep adapter hierarchies where an override can bypass a required control.

**Interview follow-up**  How would you test a gateway without sending an order?

Inject a fake transport that records requests and can return a timeout after accepting an ID. Assert the caller performs status reconciliation instead of creating a new ID.

### What do abstract classes, dataclasses and special methods add?

**Syllabus**  Abstract base classes · Special methods · Dataclasses

An abstract base class with abstract methods prevents instantiation until required behavior is provided. A dataclass can generate initialization, repr and equality from declared fields. frozen=True blocks ordinary field reassignment but does not recursively freeze nested objects. Special methods define behavior such as equality, hashing and representation. Keep secrets out of repr, and use stable immutable key fields for hash-based collections.

**Interview follow-up**  Should two reports with one execution ID automatically compare equal?

Separate identity from payload equality. One identity with different quantity or price needs conflict handling, so compare the key and economic payload independently.

### Quick revision

Use objects to enforce behavior, composition to isolate external effects and small immutable values for identity.

### Solved practice

**Two orders share a class-level fills list. One books 80. What does the other see and how do you fix it?**

Hint — Check where the list was allocated.

**Solution**  Both can see 80. Use an instance attribute or field(default_factory=list). Test that the two lists are distinct and that applying to one leaves the other empty.

**Two orders each get a separate list built from the same dictionary record. Does copying the lists isolate edits?**

Hint — Check object identity at each nesting level.

**Solution**  The containers differ but the nested dictionary remains shared. Mutating its quantity changes both views. Use immutable records or copy the mutable contents intentionally and test the behavior at the nested level.

### Five-stage interview · Two Python order objects share fills

Try each question aloud before checking the reasoning. Related practice is in Project 02.

#### 1. Why can updating one order change another?

A mutable list defined in the class body belongs to the class unless an instance shadows it. Attribute lookup can therefore return the same list for both orders. Appending mutates that shared object and does not assign a new instance attribute.

#### 2. What experiment exposes the bug?

Create two fresh orders A and B. Compare A.fills is B.fills, append one execution to A, and require B.fills to remain empty. Comparing two empty lists by value misses aliasing. Repeat with two service requests handled by the same long-lived process.

#### 3. How do you fix both construction paths?

Assign self.fills = [] during initialization or use dataclasses.field(default_factory=list). For an optional caller-supplied sequence decide whether to copy it. list(source) separates the container but still shares mutable elements. Prefer immutable fill records when practical.

#### 4. Would a frozen dataclass guarantee a safe ledger?

Freezing blocks ordinary reassignment of fields. A nested list can still change. Represent history as immutable values or expose a controlled append method that checks identity and quantity. Reconcile any contamination from original events before rebuilding cached state.

#### 5. How would you support two fee models without duplicating the order class?

Inject a callable pricing policy that consumes a validated fill and returns a fee with currency and rounding convention. Test each policy against the same order lifecycle. Persist the policy version with the result so historic replays do not silently use today’s rules.

### Further reading

- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)
- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-06"></a>

## 17.06  Exception Handling

An invalid input, temporary outage and programming defect need different handling. An exception should retain enough evidence to distinguish them.

### How do try, except, else and finally interact?

**Syllabus**  try · except · else · finally · raise

Keep the try block narrow around the operation that can fail. except selects a matching exception type. else runs after a successful try so unrelated work is outside its exception handler. finally runs during normal or exceptional exit, including a return. Avoid returning from finally because that can suppress an exception. Use raise to report a domain failure, or bare raise inside a handler to preserve the current error.

~~~python
class BadQuantity(ValueError):
    pass

def parse_qty(text):
    try:
        n = int(text)
    except (TypeError,ValueError) as exc:
        raise BadQuantity("integer required") from exc
    else:
        if n <= 0:
            raise BadQuantity("positive quantity required")
        return n
~~~

For this helper the contract is integer text. int also accepts other inputs such as floats, so a public JSON boundary must verify types before this conversion.

**Interview follow-up**  Why put the positivity check in else?

A domain violation should keep its specific message instead of being caught as another conversion error by a broad ValueError handler.

### How do you preserve a useful traceback?

**Syllabus**  Custom exceptions · Exception hierarchy · Tracebacks · Exception chaining

Define business exceptions under Exception or a suitable subtype. Catch specific errors before broad ones. Interrupts such as KeyboardInterrupt and termination signals represented by SystemExit derive directly from BaseException. Avoid swallowing them. A traceback identifies the call path and failing line. Explicit chaining with raise NewError from exc links the business classification to the technical cause.

Record one structured error at the ownership boundary with safe context, input revision and record number. Protect stack traces because exception values can include private input or connection information.

**Interview follow-up**  What if you catch an exception solely to log it at every layer?

A single fault may create multiple alerts and obscure the first cause. Add context where useful and emit once at the boundary responsible for recovery.

### What recovery belongs in an exception handler?

**Syllabus**  Resource cleanup · Error recovery

Use with for deterministic cleanup of handles and appropriate transaction scopes. Release acquired resources even on validation errors. Quarantine malformed rows with counts. Retry temporary operations only when safe and bounded. After a write timeout, check the durable key before deciding whether repeating the call can create another business effect.

**Interview follow-up**  Can cleanup rely on garbage collection?

No timing guarantee across Python implementations or reference cycles is suitable for transaction and file ownership. Close explicitly.

### Quick revision

Classify the failure, preserve the original cause, release resources and choose recovery by business impact.

### Solved practice

**A parser catches ValueError and immediately returns zero. Why can this break reconciliation?**

Hint — Consider the difference between no trade and invalid data.

**Solution**  An invalid quantity becomes a legitimate-looking zero. Reject it explicitly with a record reference, exclude it from trusted results and mark totals incomplete.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-17-07"></a>

## 17.07  Files and Data Processing

A broker sends a large file with quoted commas, non-ASCII names and a truncated final row. Validate structure before calculating totals.

### How do text and binary modes change what you read?

**Syllabus**  Text files · Binary files · Context managers · File modes · Character encoding

Binary mode gives bytes, appropriate for FIX byte lengths and exact archives. Text mode decodes using an encoding and may translate newlines. Set the encoding explicitly. A decoding exception can indicate a source-contract change. Ignoring errors can alter a key. Mode r reads, w truncates, a appends, x creates only if absent and b selects binary. Context managers close the handle on exit even after exceptions.

~~~python
from pathlib import Path
def first_bytes(path):
    with Path(path).open("rb") as stream:
        return stream.read(64)
~~~

**Interview follow-up**  Why can character count differ from the declared payload length?

UTF-8 characters can occupy several bytes and newline translation can remove bytes. Validate the original frame before decoding.

### How do you parse structured inputs safely?

**Syllabus**  CSV · JSON · XML · Configuration files · Regular expressions

Use csv.DictReader on text opened with newline="" so quoted fields and embedded line breaks work. Check exact headers, duplicate column names, row width and types. JSON objects map naturally to dictionaries but duplicate keys can be lost by default. Parse decimal values deliberately. For XML use a bounded parser appropriate for untrusted input with external resources disabled. Preserve namespaces when selecting fields.

Treat configuration as typed data. Validate required keys, allowed paths and ranges before starting. Use re.fullmatch for bounded identifiers and avoid complex patterns on huge arbitrary strings. A regex cannot reliably parse every nested JSON or FIX group.

~~~python
import csv, json, re
from decimal import Decimal
print(next(csv.reader(['"Desk, A",400'])))
print(json.loads('{"px":24.95}',parse_float=Decimal))
print(bool(re.fullmatch(r"E[0-9]{1,12}", "E102")))
~~~

**Interview follow-up**  What is special about a CSV row number?

One logical record may span several physical lines. Keep both a record index and the reader’s source line position if error reporting requires them.

### How can you process a file larger than RAM?

**Syllabus**  Large file processing · Streaming data · pathlib

Iterate over the handle and emit validated rows into bounded batches. Keep running integer totals. Limit maximum record size and avoid readlines. An in-memory set of every unique event can still exhaust memory. Spill deduplication to a keyed database or externally sorted runs. Checkpoint only at complete record boundaries against the immutable input version.

pathlib simplifies path composition and opening. For supplied names enforce an approved input root, reject unexpected links and avoid writing results into the source glob. Stage and atomically publish after matching the input control totals.

**Interview follow-up**  Why can resuming at a byte offset fail?

The source may have changed, a multibyte character can span the boundary or a quoted CSV record may contain newlines. Checkpoint identity and parser-safe boundaries together.

### Quick revision

Preserve bytes for protocol checks, parse by format and bound every structure that grows with input.

### Solved practice

**One CSV record contains "Desk, A",400. What does a naive comma split return?**

Hint — The first comma belongs to quoted text.

**Solution**  A naive split gives three pieces and can misalign every subsequent field. A CSV reader returns two values, Desk, A as one field and 400 as the other.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)

---

<a id="ch-17-08"></a>

## 17.08  Advanced Python

A Python process consumes fills, enriches records and writes summaries. Decide whether the constraint is interpreter work, I/O, memory or serialization before choosing a concurrency model.

### How do you process lazily without leaking a file?

**Syllabus**  Iterators · Generators · yield · Context managers · Decorator internals

An iterable can supply an iterator. Calling next advances the iterator until StopIteration. A generator suspends at yield with locals retained. It is normally single-pass. A with block invokes a context manager’s entry and exit methods. Keep the resource lifetime outside a partially consumed pipeline or explicitly close the generator when abandoning it.

~~~python
from contextlib import contextmanager
from time import perf_counter

@contextmanager
def elapsed():
    start = perf_counter()
    try:
        yield
    finally:
        print("seconds",perf_counter()-start)

def sizes(rows):
    for row in rows:
        yield int(row)

with elapsed():
    print(sum(sizes(["400","600"])))
~~~

The decorator turns the one-yield function into a context-manager factory. Code before yield runs at entry, and cleanup runs at exit. A general decorator receives the original function and returns a callable, often a closure. Preserve metadata and exceptions.

**Interview follow-up**  Why can a generator still consume unbounded memory?

A suspended frame can hold large buffers. Downstream list conversion, growing dictionaries or a lagging duplicate iterator can retain the entire stream.

### How do you make a deployment reproducible?

**Syllabus**  Modules · Packages · Imports · Virtual environments · Dependency management

A module is an importable unit and a package groups modules. Imports resolve through configured finders and paths, cache loaded modules and can execute code. A local file named csv.py can shadow the standard library. Factor parsing, domain logic and adapters into distinct modules with a small main entry point.

Create a virtual environment with python3 -m venv .venv in a private project and use its interpreter consistently. Record supported Python and platform versions, pin and review dependencies and test a fresh installation using approved sources. A virtual environment isolates installed packages but cannot isolate operating-system permissions.

**Dependency management**  Create an isolated environment for each utility. Record the supported Python version and reviewed direct and transitive dependencies. Rebuild in a clean environment and run tests on fixed inputs. A lock file reduces version drift, while compatibility tests catch platform differences and changed output behavior.

**Interview follow-up**  What causes a circular import to expose a missing attribute?

One module can observe the other before initialization reaches that definition. Move shared types or configuration into a lower-level module and remove import-time side effects.

### What does the GIL actually protect?

**Syllabus**  Memory management · Reference counting · Garbage collection · GIL and interpreter-version considerations

Conventional CPython uses reference counting and cyclic garbage collection. Freed objects can leave allocator arenas reserved. Compare tracemalloc snapshots, live counts and RSS because native allocations may be invisible to Python-level tracing. Retained queues and caches need explicit bounds.

In ordinary GIL-enabled CPython, a thread generally holds the global interpreter lock while executing Python bytecode. Blocking I/O and some native operations release it. Optional free-threaded builds exist starting with Python 3.13. Verify the actual build, interpreter mode and extension support. Neither mode makes a multi-step check-and-update a transaction.

**Interview follow-up**  How can two threads both apply the same trade?

Both can observe an absent key before either completes the effect. Use one owner or lock for the entire local invariant, plus durable uniqueness across processes and restarts.

### Which concurrency model fits which work?

**Syllabus**  Multithreading · Multiprocessing · asyncio · Futures

Threads fit moderate blocking I/O with synchronous libraries. A process pool can parallelize CPU-heavy pure Python on conventional builds, with serialization and startup costs. Use importable worker functions, guard main and select a compatible start method if required. Platform defaults vary, including changes in Python 3.14. Never assume inherited network clients are safe.

asyncio runs cooperative tasks on an event loop. Tasks yield at operations that suspend. A blocking database call or a CPU loop delays every task on that loop. A Future represents a result or exception available later. Retrieve results to observe worker failures. A waiting timeout need not stop work already running elsewhere.

**Multithreading**  A thread pool can overlap independent blocking I/O. Bound workers and queued work against the connection pool and service capacity. For CPU-heavy Python code on a conventional GIL-enabled interpreter, compare process-based execution while measuring serialization costs. A thread-safe queue does not make a multi-step check and update atomic.

**Interview follow-up**  What goes wrong when every task creates another task without a limit?

Outstanding requests, memory and downstream queues can grow faster than useful completions. Bound concurrency and waiting work separately.

### How do you preserve order and thread safety?

**Syllabus**  Thread safety · Queues · Locks

Partition by a stable order key, pass immutable messages through a bounded queue and let one consumer own each ordered state. Use locks for shared critical sections with a fixed acquisition order. Queue operations can be thread-safe while a sequence of them is not. Use blocking get or handle an empty exception. Avoid testing empty and then assuming a later get must succeed.

On shutdown stop intake, signal completion, drain or record pending work and join workers. Pair every successful queue get with task_done in finally when using task tracking. Record failures separately so joining a queue cannot masquerade as successful booking.

**Interview follow-up**  Why avoid waiting on a second future inside the only pool worker?

If that future needs the same worker the pool deadlocks. Coordinate dependencies in the caller or use a nonblocking composition design.

### Quick revision

Locate the bottleneck and ordering boundary. Concurrency needs a capacity budget, cancellation policy and observable failures.

### Solved practice

**An async program schedules 1,000 tasks. Each calls a synchronous function for 10 ms without yielding. Estimate serial loop blockage.**

Hint — Count actual suspension points.

**Solution**  Around ten seconds of blocking work can accumulate. Use a compatible async client or a bounded executor for blocking I/O and measure event-loop delay. CPU work needs a different parallelism plan.

### Further reading

- [Python / Free-threaded builds](https://docs.python.org/3/howto/free-threading-python.html)
- [Python / Process start methods](https://docs.python.org/3/library/multiprocessing.html)
- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python / Asynchronous I/O](https://docs.python.org/3/library/asyncio.html)
- [Python / Data model](https://docs.python.org/3/reference/datamodel.html)

---

<a id="ch-17-09"></a>

## 17.09  Python Standard Libraries

Use this standard-library reference to explain why a module belongs in a support tool and what can go wrong at its boundary.

### How should a Python tool invoke another program?

**Syllabus**  os · sys · pathlib · subprocess

os exposes process and operating-system interfaces. sys supplies interpreter information, argument and stream access. pathlib represents paths. subprocess.run launches a child and can enforce status checks and a timeout. Pass a fixed argument list with shell interpretation disabled. Bound captured output and keep credentials out of arguments and exceptions.

~~~python
import os, sys, subprocess
from pathlib import Path
result = subprocess.run([sys.executable,"-c","print(6*7)"],
                        check=True,capture_output=True,text=True,timeout=5)
print(Path.cwd().name,os.name,result.stdout.strip())
~~~

**An operational wrapper**  Read explicit configuration from a controlled environment, resolve a permitted input with pathlib, and run an approved executable with subprocess using an argument list, a timeout and checked status. Separate process launch errors from nonzero exit and incomplete output. Stream a large report to a file instead of collecting all stdout in memory.

**Interview follow-up**  Why use sys.executable here?

It selects the active interpreter, reducing accidental changes in dependencies or Python version.

### How do you measure time and calculate money?

**Syllabus**  datetime · zoneinfo · time · decimal · math · statistics · random

datetime with zoneinfo represents business instants and regional rules. time.monotonic measures elapsed time without wall-clock adjustments within a compatible clock domain. decimal supplies controlled decimal arithmetic. math supplies functions such as isfinite and isclose for approximate models. statistics supports mean and median. random.Random with a seed gives repeatable simulations for a specified implementation and algorithm. It is unsuitable for security tokens.

~~~python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo
from decimal import Decimal, ROUND_HALF_UP
from statistics import median
t = datetime(2026,6,15,14,30,tzinfo=timezone.utc)
print(t.astimezone(ZoneInfo("America/New_York")).isoformat())
print(Decimal("0.005").quantize(Decimal("0.01"),rounding=ROUND_HALF_UP))
print(median([1,1,2,2,800]))
~~~

The instant displays 10:30 with offset −04:00 on that date in New York. The fee rounds to 0.01. The median of 2 ms hides the 800 ms tail. ZoneInfo requires a system zone database or appropriate zone data package.

**Choose time and number types by meaning**  Use timezone-aware datetime and zoneinfo for a reported instant, a monotonic clock for elapsed time and Decimal constructed from strings for decimal cash. Keep the actual currency rounding rule at the posting boundary. Use a local seeded random generator for repeatable simulation and report the distribution of repeated results alongside any mean.

**Interview follow-up**  How would you compare timestamps from two servers?

Retain UTC, precision and synchronization uncertainty. A monotonic clock value from one host cannot be subtracted from another’s to establish network latency.

### Which modules turn a feed into a report?

**Syllabus**  re · csv · json · logging · argparse · collections · itertools · functools

Use argparse for a typed command line, re for bounded field validation, csv and json for their record formats and logging for structured diagnostics with run IDs. collections.Counter summarizes bounded categories. itertools.islice takes a bounded prefix and groupby groups consecutive equal keys. functools.wraps preserves callable metadata and lru_cache can bound repeated pure lookups. Include configuration revision in any cache key and monitor stale entries.

~~~python
from itertools import groupby
rows = ["A","B","A"]
print([(k,len(list(g))) for k,g in groupby(rows)])
~~~

**Build a streaming parser**  Use argparse for required inputs, csv for quoted delimiters, json for named records and re for a bounded format check. A Counter can summarize a finite error vocabulary. itertools.groupby groups adjacent equal keys, so sort first or use an indexed store for arbitrary input order. Keep logging separate from machine-readable report output.

**Interview follow-up**  Why does the code produce two separate A groups?

groupby starts a new group on every key change. Sort by key first or use a Counter when order does not matter.

### What belongs in the concurrency and test toolkit?

**Syllabus**  threading · multiprocessing · concurrent.futures · asyncio · unittest · tempfile

threading supplies locks and events. multiprocessing supplies separate interpreter processes and IPC. concurrent.futures gives a common submission interface to pools. asyncio provides an event loop and cooperative tasks. Choose by blocking behavior, data transfer cost and ordering. unittest provides independent cases, discovery and mock helpers. tempfile creates controlled temporary paths for each test.

~~~python
from concurrent.futures import ThreadPoolExecutor
from tempfile import TemporaryDirectory
from pathlib import Path
with TemporaryDirectory() as root:
    paths = [Path(root)/str(i) for i in range(2)]
    for p in paths:
        p.write_text("E1",encoding="utf-8")
    with ThreadPoolExecutor(max_workers=2) as pool:
        print(list(pool.map(Path.read_text,paths)))
~~~

**Make concurrency testable**  Use a bounded executor to overlap independent blocking calls. Asyncio helps when adapters yield control, but a blocking call on its event loop stalls unrelated tasks. Isolate CPU-intensive work in processes when justified. In unittest, use a temporary directory and control task completion order to prove that the result remains deterministic.

**Interview follow-up**  Why close the executor before leaving the directory context?

Tasks may still need the files. Shut down the dependent resource first, then remove the fixture.

### Quick revision

Select modules by boundary and check time base, precision, resource ownership and determinism.

### Solved practice

**Times are 2, 2, 2, 2 and 992 ms. Compare mean and median.**

Hint — Check the sum and middle observation.

**Solution**  Mean is 200 ms and median 2 ms. Report slow samples and a statistically meaningful tail distribution over a larger window.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-17-10"></a>

## 17.10  Testing and Code Quality

A reconciliation refactor is acceptable only if it preserves identity, quantities, errors and performance on realistic data.

### What tests discriminate between a correct and plausible implementation?

**Syllabus**  Unit testing · pytest · Assertions · Mocking · Fixtures

Unit-test pure transformations with fixed input and independently calculated expectations. pytest fixtures can build isolated inputs and clean them after yield. Parametrize normal, malformed, boundary, replay and conflicting cases. Use unittest.mock to replace a time source or failing adapter where the code looks it up. Keep an integration test against a real disposable store for constraints and transaction semantics.

~~~python
# Save beside fills.py as test_fills.py. Run python3 -m unittest test_fills.
import io, unittest
from decimal import Decimal
from fills import ledger, weighted, SAMPLE
class Cases(unittest.TestCase):
    def test_replay(self):
        rows,_ = ledger(io.StringIO(SAMPLE))
        self.assertEqual(weighted(rows.values()),(1000,Decimal("24.98")))
    def test_conflict(self):
        with self.assertRaises(ValueError):
            ledger(io.StringIO(SAMPLE.replace(",600,",",601,",1)))
~~~

Plain assert is useful for tests, but optimized execution can remove it. Use explicit exceptions for production validation.

**Mocking**  Replace the dependency where the code under test looks it up. Simulate a timeout followed by success, assert the same request identity on both attempts and verify only one booking. Keep a real integration fixture as well. A mock can reproduce assumptions that the actual adapter violates.

**Interview follow-up**  What should a timeout mock simulate beyond raising an exception?

The server may have committed first. Make the fake persist the original key, raise a timeout and require a status check before another attempt.

### How do you debug and refactor without changing behavior?

**Syllabus**  Debugging · Logging · Code organization · Type annotations · Refactoring

Reproduce one failing input with release and configuration. Find the first changed invariant, inspect local variables in a safe environment and record a small regression test before editing. Separate input adapters, validation, pure calculations and output. Type annotations document units and optional values. They need runtime validation at untrusted boundaries.

Keep the old implementation available during comparison. Compare full output by business key, including exception categories and row order where contracted. Log stage counts and bounded identifiers with a correlation key instead of entire messages.

**Debugging and refactoring**  Minimize the failing input to a single repeat or out-of-order report. Capture it as a failing test, isolate parsing from state mutation and rerun the test after each change. For a behavior-preserving refactor, compare complete output records and errors on a frozen corpus, including malformed rows.

**Interview follow-up**  Why can an apparently harmless refactor break a report?

Replacing a list with a set changes multiplicity and iteration order. Changing numeric type can alter rounding. Specify both before optimizing.

### How do you prove performance improved?

**Syllabus**  Complexity analysis · Performance profiling · Error handling · Maintainability

A double loop matching n local and m broker rows costs O(nm). A hash-based join typically uses O(n+m) time with O(n+m) storage. A presorted streaming merge can use bounded working memory per key. Include sorting cost when needed. Profile realistic inputs with cProfile, use perf_counter for elapsed stages and tracemalloc for Python allocation growth. Separate I/O wait from CPU and measure worst-case skew.

Compare repeated runs, memory ceiling and behavior under partial failure. A faster implementation that silently drops conflicting records is invalid. Preserve a small documented function boundary for each recovery decision.

**Maintainability**  Separate parsing, validation, domain transitions and output formatting. A new log dialect should require an adapter and input tests without changing cash arithmetic. Provide a stable error contract and document units on public interfaces. Measure whether a reviewer can trace a rejected row back to the original input.

**Interview follow-up**  Why might a microbenchmark predict the wrong winner?

It can omit parsing, cache misses, serialization and real key distribution. Measure the full workflow as well as the hot function.

### Quick revision

Turn every confirmed defect into a small deterministic test. Measure resource cost and business equivalence together.

### Solved practice

**Two unsorted files have 100,000 rows each. Estimate nested comparisons versus dictionary processing.**

Hint — Consider the worst case of no matches.

**Solution**  A naive nested scan approaches ten billion comparisons. Building one index and probing the other takes about 200,000 row operations on average, plus key costs and memory. Reject duplicate keys explicitly.

### Further reading

- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [pytest / Fixtures and test practice](https://docs.pytest.org/en/stable/)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-17-11"></a>

## 17.11  Coding practice with a trade ledger

Download fills.py and run python3 fills.py. The example uses one source scope and a UTC-day identity. Extend the key before using a different counterparty policy.

### How do you count arrivals and keep one economic record?

**Syllabus**  String manipulation · Frequency counting · Duplicate detection · Searching and sorting · List and dictionary problems

Normalize only agreed fields. Validate E followed by digits with a full match. A Counter records arrival frequency. A dictionary keyed by UTC day and execution ID retains a frozen Fill value. Identical copies increment the counter but leave the effective ledger unchanged. A differing quantity, order or price raises a conflict. Sorted union keys produce deterministic differences across two ledgers.

**Interview follow-up**  Why not use a binary search on the incoming file?

It requires an appropriate sorted random-access structure. A dictionary fits this bounded one-day case. For sorted large inputs use a merge and validate key runs.

### How does the parser fail safely?

**Syllabus**  File processing · Log parsing · Date manipulation

The reader checks headers, row shape, bounded integer text and timezone-aware timestamps. ISO UTC suffixes become explicit offsets. It converts to UTC before selecting the date. A bad row raises a domain error chained to the original cause. A decoded log timestamp is not necessarily its trading date. Apply the venue calendar and session rules in a real feed.

**Interview follow-up**  What change makes this usable with an actual CSV file?

Open it in text mode with explicit encoding and newline="" and pass the stream to ledger. Validate a sealed input manifest and refuse to publish partial totals on error.

### What results prove the economic calculation?

**Syllabus**  Financial calculations · Order aggregation · Trade matching · Data reconciliation · Object-oriented trading examples

The script aggregates cents with integer products, then uses Decimal for the average. E1 and E2 give 1,000 shares at $24.98. A broker extract intentionally omits E2. The difference lists the 600-share record and a missing counterpart. Separate tests reject conflicting quantity, malformed ID, zero quantity and missing zone. The formal tests in 17.10 import these same functions.

**Practice file**  fills.py

~~~python
"""Run with Python 3.9+. No external packages or network. All prices in cents."""
import csv
import io
import re
from collections import Counter
from dataclasses import dataclass
from datetime import datetime, timezone
from decimal import Decimal
from typing import Iterable

SAMPLE = """date,execution,order,qty,cents
2026-06-15T14:30:00Z,E1,101,400,2495
2026-06-15T14:30:01Z,E2,101,600,2500
2026-06-15T14:30:02Z,E2,101,600,2500
"""

@dataclass(frozen=True)
class Fill:
    order: int
    qty: int
    cents: int

def records(lines: Iterable[str]):
    reader = csv.DictReader(lines)
    if reader.fieldnames != ["date","execution","order","qty","cents"]:
        raise ValueError("unexpected columns")
    for number,row in enumerate(reader,2):
        try:
            if None in row or not re.fullmatch(r"E[0-9]+",row["execution"]):
                raise ValueError("bad identifier or shape")
            stamp = datetime.fromisoformat(row["date"].replace("Z","+00:00"))
            if stamp.tzinfo is None:
                raise ValueError("missing timezone")
            key = (stamp.astimezone(timezone.utc).date(),row["execution"])
            values = [row[k] for k in ("order","qty","cents")]
            if not all(re.fullmatch(r"[1-9][0-9]{0,8}",s) for s in values):
                raise ValueError("expected positive integers")
            yield key,Fill(*map(int,values))
        except (ValueError,TypeError,AttributeError) as exc:
            raise ValueError(f"bad record {number}") from exc

def ledger(lines):
    result, counts = {}, Counter()
    for key,fill in records(lines):
        counts[key] += 1
        if key in result and result[key] != fill:
            raise ValueError(f"conflicting execution {key}")
        result[key] = fill
    return result,counts

def compare(left,right):
    return [(k,left.get(k),right.get(k)) for k in sorted(left.keys() | right.keys())
            if left.get(k) != right.get(k)]

def weighted(fills):
    units = cash = 0
    for f in fills:
        units += f.qty
        cash += f.qty*f.cents
    if not units:
        raise ValueError("no shares")
    return units,Decimal(cash)/(100*units)

if __name__ == "__main__":
    own,counts = ledger(io.StringIO(SAMPLE))
    print("repeats",sorted(k[1] for k,n in counts.items() if n>1))
    print("quantity and USD average",weighted(own.values()))
    print("by order",Counter(f.order for f in own.values()))
    broker,_ = ledger(io.StringIO(SAMPLE.splitlines()[0]+"\n"+SAMPLE.splitlines()[1]+"\n"))
    diff = compare(own,broker)
    print("unmatched",[(k[1],a,b) for k,a,b in diff])
    assert weighted(own.values()) == (1000,Decimal("24.98"))
    assert len(diff)==1 and diff[0][0][1]=="E2"
    for bad in [SAMPLE.replace(",600,",",601,",1),SAMPLE.replace("E1","bad"),
                SAMPLE.replace(",400,",",0,"),SAMPLE.replace("Z","",1)]:
        try:
            ledger(io.StringIO(bad))
        except ValueError as e:
            print("rejected",e)
        else:
            raise AssertionError("invalid fixture accepted")
~~~

**Interview follow-up**  What is the main scaling limitation?

The file iterates lazily but the ledger and counts retain all distinct keys. Bound by partition, persist canonical keys or merge sorted inputs. Keep the correction window long enough.

### Quick revision

Keep the input parser, economic model, aggregation and comparison independently testable.

### Solved practice

**Change the second E2 delivery to 601 shares. Why must the result fail before comparison?**

Hint — Separate duplicate transport from conflicting content.

**Solution**  The same day and execution identity now map to two economic payloads. The script raises ValueError and refuses a new average. A confirmed correction must be represented separately.

**The sample gains a new independent 200-share fill at 2,510 cents on order 101. What average should a pure fill calculator return?**

Hint — Use the original 2,498,000 cents and add the new amount.

**Solution**  Total 3,000,000 cents over 1,200 shares gives $25. A separate order validator should flag an overfill if the original target stayed at 1,000.

### Further reading

- [Python / Tutorial](https://docs.python.org/3/tutorial/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)

# Subject 18  /  Python Automation

---

<a id="ch-18-01"></a>

## 18.01–05  Designing an operational command-line tool

An automated check must express what it observed, the freshness of its inputs and whether another process can safely use the output.

### How do you turn a manual check into a repeatable utility?

**Syllabus**  18.01  Production automation principles · 18.02  Command-line utilities · 18.03  Argument parsing

Write down input owner, schema, cutoff, success invariant, permitted side effects, deadlines and escalation. Begin with read-only reporting. Separate pure transformations from files, database adapters and alert delivery. A scheduler should pass an explicit business date and input revision, capture stdout as data and stderr as diagnostics and distinguish a business exception from an unavailable check.

~~~python
import argparse
from datetime import date
def options(argv):
    p = argparse.ArgumentParser()
    p.add_argument("--day",type=date.fromisoformat,required=True)
    p.add_argument("--mode",choices=["check","preview"],default="check")
    return p.parse_args(argv)
print(options(["--day","2026-06-15"]))
~~~

argparse handles missing options and converts dates before the job starts. Document exit codes, for example 0 complete, 1 completed with breaks and 2 invalid input. If the scheduler interprets every nonzero as retryable, add a wrapper that understands the contract.

**A command-line contract**  Define an input location, business date, destination, run identity and dry-run behavior. Distinguish a clean result, business exceptions and a failure to finish through documented exit codes. Send diagnostics to stderr. A scheduler should never mark a report complete merely because an output file exists.

**Interview follow-up**  Why not default to the machine’s current date?

A retry after midnight can read a different batch. Determine the business date from an explicit calendar and retain the original run parameters.

### What does a useful structured log contain?

**Syllabus**  18.04  Configuration management · 18.05  Structured logging

Define configuration precedence, for example explicit nonsecret arguments, approved environment values, versioned file and safe defaults. Reject unknown keys, invalid ranges and contradictory modes. Include the resolved configuration revision without its secrets. A log event should have UTC time, stable run ID, step, outcome, duration, bounded error class, rows in and out and a safe correlation key.

~~~json
{"run":"R17","step":"compare","input":4,"distinct":3,"breaks":2,"status":"HOLD"}
~~~

**Interview follow-up**  What if the tool stops before it initializes logging?

The supervisor must observe launch errors, exit status and missing completion independently. Monitor the expected artifact as well as the process.

### Quick revision

Define one observable run contract with validated inputs, bounded work and explicit outcome semantics.

### Solved practice

**A command exits zero, emits a HOLD record and sends no alert. What contract is broken?**

Hint — Look beyond process completion.

**Solution**  The scheduler assumed exit zero means business readiness. Parse the result or map HOLD to a distinct policy outcome, retain the report and test that publication remains disabled.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-18-06"></a>

## 18.06–09  Streaming logs, CSV and JSON

A 30 GB log is rotated while an exception report is running. Counting lines twice can generate a false incident while skipping a partial record can hide a real one.

### How do you keep memory and checkpoints bounded?

**Syllabus**  18.06  File handling · 18.07  Large log processing

Identify a sealed input by manifest revision, source and length. Process streams record by record, enforce maximum sizes and store summaries by bounded categories. For live tailing, track file identity and offset, finish the old descriptor across rename and handle truncation explicitly. Keep a partial record for the next read. Detect rotation gaps with independent sequence or source totals.

Durably commit output and cursor together where possible. Otherwise write idempotent rows keyed by source revision and record identity before advancing the checkpoint. Repeating a completed row after failure is then harmless. Checkpointing first can lose it permanently.

**Interview follow-up**  How do you scale a high-cardinality count?

Partition stable keys into bounded runs or use a keyed store and merge summaries. A Counter of millions of unique order IDs is still a memory commitment.

### How do you turn unstructured lines into reliable records?

**Syllabus**  18.08  CSV and JSON processing · 18.09  Regular expressions

Use the correct parser for CSV quoting or JSON syntax, then validate fields. A newline-delimited JSON contract supports bounded independent objects. Ordinary multi-line JSON cannot be split that way. Use anchored regular expressions for simple known line formats. Parse dates and numbers separately. Reject overlong or malformed data and report how much was excluded.

~~~python
import re
pattern = re.compile(r"(?P<kind>ACK|REJECT) id=(?P<id>[0-9]{1,12})")
line = "ACK id=101"
match = pattern.fullmatch(line)
if match is None:
    raise ValueError("unsupported log format")
print(match.groupdict())
~~~

**Interview follow-up**  Why keep records rejected instead of merely logging a warning?

A report over incomplete input can look accurate. Count quarantined records, retain authorized references and prevent a complete status until policy allows it.

### Quick revision

Make source identity and accepted, rejected and pending counts reconcile to observed input.

### Solved practice

**After restart a file at the same path is smaller than the last checkpoint. Should the tool seek to the old offset?**

Hint — Path identity and stream identity differ.

**Solution**  No. Check inode or source revision, length and rotation manifest. Resolve the unprocessed tail of the prior stream, then start the new stream at a verified boundary.

**A one-million-row import reports 999,970 accepted and 20 rejected. What should happen?**

Hint — Prove conservation before publishing.

**Solution**  The known populations sum to 999,990, leaving ten unexplained. Check the header convention, skipped blank records, retries and the input version. Block publication until every source record has an explained disposition.

### Five-stage interview · A streaming import stops after 800,000 rows

Try each question aloud before checking the reasoning. Related practice is in Project 17.

#### 1. What does streaming solve and what can still exhaust memory?

Reading a row at a time bounds raw input buffering. A dictionary of every observed ID, an unbounded error list or a final global sort can still grow with the file. Estimate memory at peak distinct keys and cap diagnostic samples.

#### 2. How do you resume without double counting?

Bind the job to an immutable input version and parser configuration. Persist a stable row identity and commit staged output with the last completed logical record. For general CSV, a physical newline can occur inside a quoted field, so blindly seeking to the next line can corrupt parsing.

#### 3. With 10,000-row transactions and a crash at 805,200, what is durable?

Assuming the first 80 batches committed and batch 81 did not, resume after logical record 800,000. Replay 5,200 processed but uncommitted rows. If commit acknowledgment was lost, inspect the saved checkpoint and keys before choosing the boundary.

#### 4. How do you handle a malformed timestamp at record 805,201?

Record input version, logical row number and rejection reason in a restricted quarantine. Keep valid and rejected counts separate. A critical event missing its time can block latency reporting even if other extracts can proceed. Never assign the ingestion clock silently.

#### 5. How would you prove a faster implementation is equivalent?

Compare accepted identities, reject reasons, time normalization, totals and ordering against a small trusted reference. Then vary batch size while measuring peak resident memory, temporary disk, commit latency and restart work. A faster partial report is a failed run.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)

---

<a id="ch-18-10"></a>

## 18.10–13  FIX parsing, sequence and lifecycle reconstruction

A log contains an out-of-order heartbeat and two deliveries of one fill. FIX session continuity and economic identity require separate state machines.

### How do you validate a FIX frame before using fields?

**Syllabus**  18.10  FIX message parsing · 18.11  FIX message validation

Buffer raw bytes per connection. Read BeginString and the decimal BodyLength field in their required positions. Count from immediately after the SOH ending tag 9 through the SOH before tag 10. Read precisely that body and the seven-byte checksum trailer. The checksum sums all preceding bytes modulo 256 and uses three decimal digits. Bound the claimed length before reserving memory. Wait for an incomplete frame rather than treating a partial socket read as corruption.

Only after framing should the selected dictionary validate required fields, message type, data types, repeating groups and length-delimited data. Splitting a log on display pipes loses original byte evidence. A simple dictionary also overwrites repeated group fields. The lab deliberately supports only a narrow heartbeat subset.

**Interview follow-up**  What if two complete frames arrive in one read?

Extract and validate the first by its exact boundaries, then continue with the remaining bytes. Keep any incomplete suffix for the next read.

### What should an automated gap detector track?

**Syllabus**  18.12  Session sequence analysis

Maintain an expected sequence for each directional session and reset epoch. For 40,42,41,42 starting at 40, advance to 41, flag the hole while holding 42, apply 41 then buffered 42 and classify the last 42 as an earlier delivery. Expected becomes 43. Store observation time, message identity and unresolved ranges separately. Bound out-of-order storage.

A compliant recovery implementation must interpret resend flags, sequence resets, gap fills and log completeness under the profile. A diagnostic detector should report evidence and avoid transmitting recovery traffic on its own.

**Interview follow-up**  Why is 42 after 40 not conclusive evidence of wire loss?

The log may filter administrative messages, arrive out of order or combine streams. Verify complete session data and known resets.

### How do you rebuild an order across a replace and a replay?

**Syllabus**  18.13  Order lifecycle reconstruction

Link client IDs through original-client references and broker order IDs. Separate pending requests from accepted changes. Classify each ExecutionReport event, maintain valid fill effects by scoped execution ID and follow correction or cancellation references. Use cumulative quantities as cross-checks. Do not sum successive cumulative values.

**Reconstruction**  Raw deliveries → Validated frames → Session ordering → Order chain → Effective fill ledger → State and position comparison

For 400 filled followed by cumulative 1,000, the increment is 600 when no other changes occurred. If the latter is delivered again, the position remains 1,000. Compare against an independent source at the same cutoff.

**Interview follow-up**  Can status alone establish settlement?

No. Order state, allocation, clearing and custody are different workflows. Trace each downstream identity.

### Quick revision

Validate bytes before fields, session order before application and trade identity before posting.

### Solved practice

**A replay arrives under a new transport sequence with the same execution ID and altered price. Should it count?**

Hint — Check economics separately from transport acceptance.

**Solution**  The sequence can be valid while economic content conflicts. Preserve both deliveries, hold the position change and verify correction references and broker records.

### Further reading

- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="ch-18-14"></a>

## 18.14–15  Timestamp normalization and incident ordering

A New York log and a UTC log show apparently negative latency. Determine whether the clocks describe the same instant before comparing them.

### How do you normalize timestamps without inventing precision?

**Syllabus**  18.14  Timestamp normalization

Preserve original text, source, offset, timezone rule, precision and receive sequence. Parse into an aware datetime and convert to UTC. Keep integer submicrosecond fields separately when needed. Reject naive values unless a documented source convention resolves them. A wall-clock timestamp establishes a civil time. Use a monotonic clock for elapsed durations within one clock domain.

~~~python
from datetime import datetime, timezone
for s in ["2026-06-15T10:30:00.004-04:00","2026-06-15T14:30:00+00:00"]:
    print(datetime.fromisoformat(s).astimezone(timezone.utc))
~~~

The first instant is four milliseconds after the second. If each host has an independent ±3 ms error bound, the difference may be off by up to 6 ms. The observed order is then not conclusive.

**Interview follow-up**  How do you order events that remain tied?

Use authoritative sequence and causal references within their scope. Use a documented deterministic display tie-breaker and label uncertain chronology.

### What makes a regional wall time ambiguous?

**Syllabus**  18.15  Time-zone handling

A fall-back hour repeats. A spring-forward interval may not exist. ZoneInfo applies regional rules. The fold attribute distinguishes repeated times when evidence identifies which occurrence was intended. A naive replacement of tzinfo is an assertion about interpretation and cannot convert an already known instant.

~~~python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo
zone = ZoneInfo("America/New_York")
for fold in (0,1):
    t = datetime(2026,11,1,1,30,tzinfo=zone,fold=fold)
    print(t.astimezone(timezone.utc))
~~~

The two outputs are 05:30 and 06:30 UTC. If the original log lacks an offset, use corroborating sequence and source metadata or mark it ambiguous. For planned local appointments validate a local-to-UTC-to-local round trip to detect nonexistent times.

**Interview follow-up**  Why can the UTC date differ from the trade date?

An overnight session can be assigned to a later local business day. Apply the venue calendar separately from timestamp normalization.

### Quick revision

Keep the source representation and uncertainty. Never force uncertain cross-host events into fictional causal order.

### Solved practice

**An ACK appears 2 ms before send. Each host can be 5 ms off. What latency can you claim?**

Hint — Bound the error of the difference.

**Solution**  The clock-derived interval spans −12 to +8 ms. A causal ACK cannot precede its send, so a nonnegative latency up to 8 ms fits the data. Seek same-clock measurements before stating a precise number.

### Further reading

- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)
- [Python / Library reference](https://docs.python.org/3/library/)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="ch-18-16"></a>

## 18.16–19  Database adapters, parameters and resource ownership

A reconciliation job needs a reproducible SQL cutoff and a matching configuration revision. Make the read boundaries explicit in each store.

### How do you read SQL safely from a scheduled program?

**Syllabus**  18.16  SQL database connectivity · 18.17  Parameterized database queries · 18.18  Connection management

Use the driver’s parameter binding for values. SQLite uses question marks here and MySQL drivers often use percent-style placeholders. Syntax depends on the driver. Table names and sort directions require allowlisted mappings. Set read-only permissions, connection and statement deadlines, and limit concurrency. Record the source snapshot or watermark before comparing data.

~~~python
from contextlib import closing
import sqlite3
with closing(sqlite3.connect(":memory:")) as db:
    with db:
        db.execute("CREATE TABLE fills (account INTEGER, qty INTEGER)")
        db.executemany("INSERT INTO fills VALUES (?,?)",[(7,400),(7,600),(8,90)])
    with closing(db.execute("SELECT SUM(qty) FROM fills WHERE account=?", (7,))) as cur:
        print(cur.fetchone()[0])
~~~

The output is 1,000. The SQLite transaction context manages commit or rollback where a transaction is active and does not itself close the connection. closing handles resource lifetime. In a pool, reset transaction state before returning a connection and discard broken ones.

**Interview follow-up**  Why might fetchmany still consume significant memory?

Some drivers buffer the entire result before exposing batches. Verify streaming cursor mode and measure resident memory with representative input.

### How do you join MongoDB configuration to SQL decisions?

**Syllabus**  18.19  MongoDB integration

Use a managed PyMongo client per appropriate process with bounded server selection and operation deadlines. Pass a validated identifier and the actual revision recorded on the SQL event. Project only necessary fields. Require an exact revision or an explicit missing outcome. A current document with a higher revision cannot explain the original decision by itself.

~~~python
def lookup_revision(collection, desk, rev):
    row = collection.find_one({"desk":desk,"rev":rev},
                              {"_id":0,"venues":1,"rev":1})
    if row is None:
        raise LookupError("unresolved revision")
    return row
~~~

Enforce uniqueness on desk and revision. Deduplicate requested keys, batch appropriately and retain a run-local cache by both fields. Independent reads across stores do not automatically share a snapshot.

**Interview follow-up**  What if the revision appears only minutes later?

Keep the affected decisions pending and retry lookup at a bounded freshness deadline. Never substitute the newest config silently.

### Quick revision

Bind values, own the connection lifecycle and carry explicit versions across stores.

### Solved practice

**Thirty parallel partitions each request four connections. The database permits 60 for this job. What is the first control?**

Hint — Budget simultaneous checkouts.

**Solution**  Worst case is 120. Use a bounded shared pool and restructure work so no partition holds scarce connections while waiting for others. With four simultaneous slots per partition the theoretical ceiling is 15 before reserves.

### Further reading

- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [MongoDB / PyMongo driver](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)
- [MongoDB / Read isolation and recency](https://www.mongodb.com/docs/manual/core/read-isolation-consistency-recency/)

---

<a id="ch-18-20"></a>

## 18.20–27  REST clients, streams and safe retries

An automation client combines a REST snapshot, a live WebSocket stream and occasional state-changing requests. Each needs a separate recovery rule.

### How can a client connect snapshot and stream without a gap?

**Syllabus**  18.20  REST API integration · 18.21  WebSocket integration

Subscribe and buffer a bounded sequence of updates, then fetch a snapshot with a documented source boundary. Discard updates covered by the snapshot, apply the first bridging event and continue in order. On a missing range, stale heartbeat or buffer overflow, mark the cache stale and recover from replay or a fresh snapshot. This procedure requires a compatible sequence contract across both interfaces.

**Interview follow-up**  What if the snapshot carries no comparable sequence?

Use a documented server cursor, transactional handover or periodic reconciliation. Do not advertise gap-free continuity based on local receipt times.

### What belongs in a robust paginated fetch?

**Syllabus**  18.22  HTTP error handling · 18.23  Pagination · 18.24  Rate limits

Check HTTP status and content type before decoding. Validate response schema, record identities and usable next cursor. Follow documented pagination until the terminal condition. Preserve filter and sort scope, detect repeated cursor loops and limit total pages. If following links constrain origins so authorization headers never follow an arbitrary destination.

Respect shared rate budgets. On 429 use the server’s Retry-After when supplied, bounded by the remaining deadline, and avoid a stampede from multiple workers. A malformed response or denied permission normally needs investigation instead of repeated identical requests.

**Interview follow-up**  Can a short page indicate completion?

Only if the API contract says so. Some services return sparse or empty pages with a valid next cursor.

### What is safe to retry after a timeout?

**Syllabus**  18.25  Timeout handling · 18.26  Retry strategies · 18.27  Idempotency

Separate pool, connect, read and end-to-end budgets. Many client read timeouts limit inactivity rather than total duration. Retry suitable transient reads with capped exponential backoff and jitter. Reserve enough deadline for the next attempt. Never create a fresh order identity to resolve an ambiguous submission. Persist the canonical request, key and outcome and query by that key. Reuse it only under a documented idempotency guarantee.

~~~python
def next_delay(attempt, remaining, rng):
    cap = min(2.0,0.1*2**min(attempt,6))
    delay = rng.uniform(0,cap)
    return delay if remaining-delay>=0.5 else None
~~~

**Interview follow-up**  What if the receiver’s deduplication window has expired?

A retry can create another effect. Stop automatic submission and resolve against durable order history and independent reports.

### Quick revision

Recover a stream by position, a read by cursor and a write by durable business identity.

### Solved practice

**Snapshot covers 100. Buffer contains 99, 101, 103. What should appear on the display?**

Hint — Find the last contiguous sequence.

**Solution**  Discard 99, apply 101 and hold 103 pending 102. Mark the state stale, request recovery or a new snapshot and avoid presenting 103 as a complete book.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)
- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)

---

<a id="ch-18-28"></a>

## 18.28–36  pandas reconciliation and Excel reporting

Two feeds agree on total shares while individual executions differ. Build an auditable table of exceptions before exporting a workbook.

### What does a DataFrame represent and how should you aggregate it?

**Syllabus**  18.28  Pandas fundamentals · 18.29  DataFrames · 18.30  Filtering and sorting · 18.31  Grouping and aggregation

A DataFrame is a labeled two-dimensional collection of typed columns. A Series is one labeled column. Inspect shape, dtypes, distinct keys and missing values before analysis. Read identifiers as strings to preserve leading zeros and use nullable integer units where necessary. Boolean filters combine parenthesized comparisons with elementwise operators. Sort using complete tie-breakers.

~~~python
import pandas as pd
df = pd.DataFrame({"desk":["A","A","B"],"qty":[400,600,100],"px":[2495,2500,1000]})
a = df.loc[df["desk"].eq("A") & df["qty"].gt(0)].copy()
a["cash"] = a.qty*a.px
print(a.groupby("desk",dropna=False).agg(shares=("qty","sum"),cents=("cash","sum")))
~~~

Desk A yields 1,000 and 2,498,000 cents. Divide the aggregated cash by size for weighted price. Check overflow bounds for fixed-width integers and define how all-missing groups are treated.

**Interview follow-up**  Why can row arithmetic create unexpected missing values?

Many pandas operations align by index labels. After independent filtering or sorting, join on explicit business keys before comparing columns.

### Which merge detects every kind of break?

**Syllabus**  18.32  Merging and joining · 18.33  Missing values · 18.34  Duplicate detection · 18.35  Data reconciliation

Reject missing keys. Unlike ordinary SQL equality, pandas merge can match null keys on both sides. Classify identical replays versus contradictory duplicates before removing exact copies. Validate one-to-one cardinality and outer-merge with an indicator. Keep left-only and right-only keys, plus both-present rows whose economic fields disagree. A zero quantity is not a missing source.

For large inputs use projected columns, bounded partitions and chunked aggregation. A duplicate spanning two chunks escapes per-chunk validation unless the key is partitioned consistently or checked in a persistent index.

**Merging and joining**  In pandas, join on the scoped execution key with how='outer', indicator=True and validate='one_to_one' after separately reporting repeats. Inspect left_only and right_only before comparing matched amounts. Reject null keys before joining since pandas can pair missing keys across inputs. Use exact integer minor units for equality checks.

**Interview follow-up**  Why might a merge create four rows for one ID?

Two rows on each side create a Cartesian product. validate="one_to_one" should reject it. Resolve the identity violation rather than silently deduplicating the merged output.

### What should an Excel handoff contain?

**Syllabus**  18.36  Excel reporting

The optional reports.py uses pandas and openpyxl with fictional data. It creates a temporary workbook, verifies the exception and presence sheets and removes it on exit. It shows E2 present on both sides with unequal quantity and E3 missing locally. The presence count alone cannot identify all economic mismatches.

For delivery include cutoff, source revision, signed differences, exclusions, controls and owner. Write IDs as text and suppress spreadsheet formula interpretation for untrusted fields using writer-appropriate safe string handling. Reopen the completed artifact, compare totals and publish through an approved restricted destination. A temporary file alone is not a delivery workflow.

**Practice file**  reports.py

~~~python
"""Optional local pandas + openpyxl practice. Uses only synthetic, validated columns."""
from pathlib import Path
from tempfile import TemporaryDirectory
import pandas as pd
from openpyxl import load_workbook

def canonical(frame):
    if frame[["exec","qty","cents"]].isna().any().any():
        raise ValueError("incomplete input")
    distinct = frame.drop_duplicates()
    if distinct["exec"].duplicated().any():
        raise ValueError("conflicting payloads")
    return distinct.copy()

def report(left,right):
    a,b=canonical(left),canonical(right)
    joined=a.merge(b,on="exec",how="outer",indicator=True,validate="one_to_one",
                   suffixes=("_oms","_broker"))
    different=(joined["_merge"]!="both") | (joined.qty_oms!=joined.qty_broker) | (
                joined.cents_oms!=joined.cents_broker)
    detail=joined[different].sort_values("exec")
    counts=joined.groupby("_merge",observed=True).size().rename("keys").reset_index()
    return detail,counts

if __name__=="__main__":
    cols=["exec","qty","cents"]
    left=pd.DataFrame([["E1",400,2495],["E2",600,2500],["E2",600,2500]],columns=cols)
    right=pd.DataFrame([["E1",400,2495],["E2",500,2500],["E3",100,2500]],columns=cols)
    bad,counts=report(left,right)
    assert bad["exec"].tolist()==["E2","E3"]
    print(bad.to_string(index=False))
    with TemporaryDirectory() as tmp:
        path=Path(tmp)/"practice.xlsx"
        with pd.ExcelWriter(path,engine="openpyxl") as out:
            bad.to_excel(out,sheet_name="Exceptions",index=False)
            counts.to_excel(out,sheet_name="Presence",index=False)
        book=load_workbook(path,read_only=True)
        try:
            assert book["Exceptions"].max_row==3
            print("Verified sheets",book.sheetnames)
        finally:
            book.close()
~~~

**Interview follow-up**  Why keep a machine-readable exception file too?

It preserves unambiguous types and is easier to compare, replay and audit than a user-edited spreadsheet. Version both outputs against the same run.

### Quick revision

Check data types, key validity and cardinality before joining. Separate presence exceptions from value exceptions.

### Solved practice

**E2 is 600 on the left and 500 on the right. E3 is absent on the left and 100 on the right. What do net and gross breaks show?**

Hint — Compute signed and absolute differences.

**Solution**  Signed net is zero. Gross absolute quantity discrepancy is 200 shares across two keys. Both exceptions must stay visible.

### Further reading

- [pandas / User guide](https://pandas.pydata.org/docs/user_guide/)
- [pandas / Merge and validation](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
- [Python — Decimal arithmetic](https://docs.python.org/3/tutorial/stdlib2.html)

---

<a id="ch-18-37"></a>

## 18.37–41  Operational monitoring and bounded processing

A checker polls 80 services every minute. A slow dependency must not prevent healthy targets from being observed or an old result from expiring.

### How do you turn raw checks into reliable alerts?

**Syllabus**  18.37  Operational health checks · 18.38  Alert generation · 18.39  Scheduling

Separate liveness, readiness, freshness and business correctness. A process can respond while its newest market update is minutes old. Give each observation a timestamp, source, deadline and result including unknown. Use sustained thresholds for noisy capacity signals, immediate escalation for selected integrity breaks and recovery hysteresis to prevent flapping.

Group alerts by service, environment and failure mode. Keep first seen, last seen and repeat count. Assign a clear owner and link to the runbook. A scheduler needs an overlap policy, a business calendar, a run ID and an external missed-run alarm.

**Scheduling**  A run nominally due at 01:30 local time can be skipped or repeated around a clock change. Derive an unambiguous business interval from the trading calendar and store UTC boundaries. Lock by job and interval, not actual start time. Run a late backfill with the original interval and an auditable attempt ID.

**Interview follow-up**  Why monitor the monitor?

A crashed worker produces no failing results. Independent last-success checks prevent silence from being treated as health.

### How do you size concurrent workers?

**Syllabus**  18.40  Concurrent processing · 18.41  Memory optimization

Eighty two-second checks require 160 worker-seconds. Eight workers could finish in about 20 seconds under ideal balance. Bound individual request time and queue depth, spread starts and budget per downstream service. Use threads or cooperative tasks for compatible I/O and isolate CPU-heavy transformations. A timeout waiting on a future may leave the worker running, so impose deadlines in the underlying client too.

Retain compact summaries, stream large responses, bound submitted tasks as well as active workers and expire completed state. If throughput falls, record overdue checks and prioritize critical services. Avoid submitting another unbounded round.

**Interview follow-up**  What if all checks hit a shared outage?

Use a capped retry budget, backoff and a dependency-level alert while preserving per-service impact. Probe recovery gradually.

### Quick revision

Budget concurrency, queue depth, timeout and freshness together. Never equate missing data with success.

### Solved practice

**All checks now take eight seconds and there are eight workers. Can they meet a one-minute schedule?**

Hint — Compute the best-case makespan.

**Solution**  Ten waves take 80 seconds before overhead. Lower per-check deadlines, adjust cadence or raise capacity only if the dependency can support it. Alert on overdue checks.

### Further reading

- [Python / Executors and futures](https://docs.python.org/3/library/concurrent.futures.html)
- [Python / Asynchronous I/O](https://docs.python.org/3/library/asyncio.html)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

---

<a id="ch-18-42"></a>

## 18.42–45  Secure deployment and failure recovery

A report was published but the process crashed before writing its success marker. The next run must recover the true outcome without sending a second report.

### What should a production test plan cover?

**Syllabus**  18.42  Secure configuration handling · 18.43  Unit and integration testing

Validate configuration types, allowed destinations and permissions at startup. Retrieve credentials through an approved secret mechanism, grant only necessary read or delivery access and keep private values out of logs, tracebacks and test data. Exercise rotation and permission loss without widening access.

Unit-test transformations with deterministic clocks and synthetic fixtures. Integration-test driver parameters, constraints, duplicate deliveries, output permissions and alert contracts. Add failure injection at every durable boundary. Compare report content by business key rather than a volatile generation timestamp.

**Interview follow-up**  What is the most revealing timeout test?

Make the receiver persist a delivery and drop its response. The caller must query the original key and avoid a second send.

### How should release and restart work?

**Syllabus**  18.44  Automation deployment · 18.45  Failure recovery

Version artifact, dependency set, configuration and input schema. First compare a shadow run against known output without sending. Promote a bounded group, track duration and exception counts and preserve a tested rollback artifact. Backward-compatible state changes matter because rolling back executable code may leave newer checkpoint formats.

Use a unique run key, durable states such as prepared and delivered, immutable output digest and receiver receipt. Reconcile the receiver’s recorded key after a crash. Resume only incomplete work. For an unverifiable delivery, hold and escalate instead of guessing.

**Automation deployment**  Promote one reviewed package and separate environment configuration. Establish a least-privilege identity, a bounded runtime and a preflight input check. Run against a historical partition first, compare counts and output schema and verify that a repeat does not publish twice. Keep the earlier compatible package available for recovery.

**Interview follow-up**  Why is a filesystem lock insufficient?

It can stop overlapping jobs but cannot tell a later process whether the receiver accepted a prior report before a crash.

### Quick revision

Deploy code and state together. Prove whether the side effect happened before repeating it.

### Solved practice

**The destination reports the run key exists with different content. Is the run complete?**

Hint — Compare the approved revision and digest.

**Solution**  Treat it as a conflict. Preserve both references, stop automatic overwrite, compare input revision and generation settings and obtain a controlled correction decision.

### Further reading

- [Python / Unit testing](https://docs.python.org/3/library/unittest.html)
- [pytest / Fixtures and test practice](https://docs.pytest.org/en/stable/)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)

---

<a id="ch-18-lab"></a>

## 18.lab  Ten Python automation projects

Download operations.py. Run python3 operations.py for all projects or append a task name. All inputs are embedded and fictional. Optional --output writes a new JSON file without replacing an existing path.

### How do you verify the parser, gap detector and log analyzer?

**Syllabus**  FIX parser · FIX sequence gap detector · Trading log analyzer

The fix task builds an ASCII heartbeat and verifies byte length, checksum, field uniqueness and a restricted header. Negative examples alter length or contents. gaps uses one direction and epoch. The waiting list records a historical hole and the final held set shows whether it remains. logs counts event classes independently of transport messages.

**Interview follow-up**  Why is a clean final buffer insufficient evidence of no incident?

A gap may have delayed processing before recovery. Save first observation, peak backlog, duration and the identity of the recovered range.

### What do the reconciliation, database, latency and CSV checks reveal?

**Syllabus**  Trade reconciliation tool · Database health report · Order latency analyzer · CSV comparison utility

compare outer-compares canonical CSV records and keeps both payloads. reconcile computes signed quantity differences for those exceptions. database runs SQLite quick_check plus a parameterized missing-ACK query against an in-memory fixture. latency pairs send with first ACK and preserves None when the response is absent. Small fixed samples use one scoped request ID and millisecond timestamps.

**Interview follow-up**  Could a price-only discrepancy show a quantity difference of zero?

Yes. It remains an exception in compare. A quantity-only aggregate is insufficient to classify a successful reconciliation.

### How do market data quality, closing controls and a timeline connect?

**Syllabus**  Market data quality checker · End-of-day report generator · Production incident timeline generator

quotes flags a crossed and old BRK sample. A real check would account for phase, quote source and sequence continuity. close totals canonical local trades and holds publication on any difference. timeline merges source offsets into UTC, retaining the input row for ties. The toy program processes bounded fixtures and writes only a requested new file. Add durable checkpoints, authenticated adapters and atomic publication before operational use.

**Practice file**  operations.py

~~~python
"""Ten offline operational checks. Python 3.9+. Run python3 operations.py or pass a named task."""
import argparse
import csv
import io
import json
import sqlite3
from collections import Counter
from contextlib import closing
from datetime import datetime,timezone,timedelta
from decimal import Decimal
from pathlib import Path

SOH = b"\x01"
def frame(seq,kind):
    fields = [f"35={kind}","49=FUND","56=BRKR",f"34={seq}","52=20260615-14:30:00"]
    body = SOH.join(f.encode("ascii") for f in fields)+SOH
    prefix = b"8=FIX.4.4"+SOH+b"9="+str(len(body)).encode()+SOH+body
    return prefix + b"10=%03d" % (sum(prefix)%256) + SOH

def parse(raw):
    # Teaching subset: one flat ASCII FIX 4.4 heartbeat. No groups or binary data.
    if not 24 <= len(raw) <= 4096 or not raw.endswith(SOH):
        raise ValueError("frame size or delimiter")
    begin,length,rest = raw.split(SOH,2)
    if begin!=b"8=FIX.4.4" or length!=b"9="+str(len(rest)-7).encode():
        raise ValueError("version or length")
    if rest[-7:] != b"10=%03d" % (sum(raw[:-7])%256) + SOH:
        raise ValueError("checksum")
    body = rest[:-7]
    if not body.startswith(b"35=0"+SOH) or not body.endswith(SOH):
        raise ValueError("expected heartbeat")
    fields = {}
    for item in body[:-1].split(SOH):
        key,value=item.decode("ascii").split("=",1)
        if key in fields or not value or key not in ("35","49","56","34","52"):
            raise ValueError("unsupported field")
        fields[key]=value
    if len(fields)!=5 or not fields["34"].isdigit() or int(fields["34"])<1:
        raise ValueError("missing or invalid header")
    datetime.strptime(fields["52"],"%Y%m%d-%H:%M:%S")
    return fields

def fix():
    raw=frame(40,"0")
    for bad in (raw.replace(b"40",b"41",1),raw.replace(b"FUND",b"FUNDS")):
        try: parse(bad)
        except ValueError: pass
        else: raise AssertionError("corruption admitted")
    return parse(raw)

def gaps():
    # Single epoch and direction. Report observed holes, never release live messages.
    expected,pending,report=40,set(),[]
    for n in (40,42,41,42):
        seq=int(parse(frame(n,"0"))["34"])
        if seq<expected or seq in pending:
            report.append(["repeat",seq])
            continue
        if seq>expected: report.append(["waiting",expected,seq-1])
        pending.add(seq)
        while expected in pending:
            pending.remove(expected)
            expected+=1
    return {"observed":report,"next":expected,"held":sorted(pending)}

LOG="""2026-06-15T14:30:00.000+00:00,101,SENT
2026-06-15T10:30:00.004-04:00,101,ACK
2026-06-15T14:30:00.100+00:00,102,SENT
2026-06-15T14:30:00.200+00:00,103,SENT
2026-06-15T14:30:00.250+00:00,102,ACK
2026-06-15T14:30:00.260+00:00,102,PARTIAL"""
def events(text=LOG):
    for index,(stamp,order,kind) in enumerate(csv.reader(io.StringIO(text)),1):
        t=datetime.fromisoformat(stamp)
        if t.tzinfo is None: raise ValueError("timezone")
        yield t.astimezone(timezone.utc),index,order,kind

def logs():
    return dict(Counter(kind for t,i,o,kind in events()))

def timeline():
    return [[t.isoformat(timespec="milliseconds"),i,o,k] for t,i,o,k in sorted(events())]

def latency():
    sent,first={},{}
    for t,i,o,k in sorted(events()):
        if k=="SENT":
            if o in sent: raise ValueError("ambiguous request")
            sent[o]=t
        if k=="ACK" and o not in first:
            if o not in sent: raise ValueError("unmatched ACK")
            first[o]=(t-sent[o])//timedelta(milliseconds=1)
    return {o:first.get(o) for o in sent}

LOCAL="exec,qty,px\nE1,400,2495\nE2,600,2500\nE2,600,2500\n"
BROKER="exec,qty,px\nE1,400,2495\nE2,500,2500\nE3,100,2500\n"
def load(text):
    book={}
    rows=csv.DictReader(io.StringIO(text))
    if rows.fieldnames!=["exec","qty","px"]: raise ValueError("schema")
    for r in rows:
        key=r["exec"]
        if not key or None in r: raise ValueError("invalid row")
        pair=int(r["qty"]),int(r["px"])
        if min(pair)<=0: raise ValueError("units")
        if key in book and pair!=book[key]: raise ValueError("conflict")
        book[key]=pair
    return book

def compare(a=LOCAL,b=BROKER):
    x,y=load(a),load(b)
    return [[k,x.get(k),y.get(k)] for k in sorted(x.keys()|y.keys()) if x.get(k)!=y.get(k)]

def reconcile():
    return {k:(left or (0,))[0]-(right or (0,))[0] for k,left,right in compare()}

def database():
    with closing(sqlite3.connect(":memory:")) as con:
        con.execute("CREATE TABLE events (ticket TEXT, kind TEXT)")
        con.executemany("INSERT INTO events VALUES (?,?)",[(o,k) for t,i,o,k in events()])
        con.commit()
        integrity=con.execute("PRAGMA quick_check").fetchone()[0]
        missing=con.execute("""SELECT COUNT(*) FROM events s WHERE s.kind=?
          AND NOT EXISTS(SELECT 1 FROM events a WHERE a.ticket=s.ticket AND a.kind=?)""",
          ("SENT","ACK")).fetchone()[0]
        return {"sqlite":integrity,"no_ack":missing}

def quotes():
    issues=[]
    for symbol,bid,ask,age in [("ALD",2499,2500,5),("BRK",1020,1010,2300)]:
        if bid>ask: issues.append([symbol,"crossed"])
        if age>1000: issues.append([symbol,"stale"])
    return issues

def close_report():
    pairs=load(LOCAL).values()
    shares=sum(q for q,p in pairs)
    cents=sum(q*p for q,p in pairs)
    return {"shares":shares,"usd":str(Decimal(cents)/100),
            "breaks":len(compare()),"publication":"HOLD" if compare() else "READY"}

TASKS=dict(fix=fix,gaps=gaps,logs=logs,reconcile=reconcile,database=database,
           latency=latency,compare=compare,quotes=quotes,close=close_report,timeline=timeline)

def main():
    ap=argparse.ArgumentParser(description=__doc__)
    ap.add_argument("task",nargs="?",choices=["all",*TASKS],default="all")
    ap.add_argument("--output",type=Path,help="new local JSON file, never overwrites")
    args=ap.parse_args()
    result={k:fn() for k,fn in TASKS.items() if args.task in ("all",k)}
    data=json.dumps(result,indent=2,sort_keys=True)
    if args.output:
        with args.output.open("x",encoding="utf-8") as output:
            output.write(data+"\n")
    else: print(data)

if __name__=="__main__":
    main()
~~~

**Interview follow-up**  Why is one script useful for all ten projects?

The same identities and data make cross-checks reproducible. In deployment isolate permissions and failure boundaries so a reporting issue cannot block critical collection.

### Quick revision

Run each task independently, predict its output and explain which incident it can detect and which evidence is still missing.

### Solved practice

**Run fix and gaps separately. Which number should follow recovery?**

Hint — Trace 40, 42, 41 and repeated 42.

**Solution**  Expected becomes 43 and held becomes empty. The detector retains the observed 41 gap and the replay of 42. It does not send a resend request.

**Run latency and database. Why do the checks agree even though one reports an error condition?**

Hint — Inspect missing response handling.

**Solution**  101 took 4 ms and 102 took 150 ms. Order 103 has no ACK. SQLite integrity is OK and the business query still finds one missing response.

**Run compare, reconcile and close. Can the report be approved?**

Hint — Check the identity exceptions alongside cash.

**Solution**  E2 differs by +100 and E3 by −100. Local value is $24,980 for 1,000 shares but two breaks remain, so the report returns HOLD.

**Run logs, quotes and timeline. Identify the final recorded event and the quality exceptions.**

Hint — Normalize offsets before sorting.

**Solution**  Three sends, two ACKs and one partial appear. The partial for 102 occurs at 14:30:00.260 UTC. BRK is crossed and 2,300 ms old against a 1,000 ms threshold.

### Further reading

- [Python / Library reference](https://docs.python.org/3/library/)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [FIX / TagValue encoding](https://fixtrading.org/packages/fix-tagvalue-encoding/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [Python / Time zone support](https://docs.python.org/3/library/zoneinfo.html)

# Subject 19  /  Computer Networking

---

<a id="ch-19-01"></a>

## 19.01–07  From an order message to an Ethernet frame

A gateway sends a FIX order to another network. Identify which address stays associated with the destination and which changes along the path.

### How do the OSI and TCP/IP models help diagnose a failure?

**Syllabus**  19.01  Networking fundamentals · 19.02  OSI model · 19.03  TCP/IP model · 19.04  Encapsulation

A network connects endpoints over links using agreed addressing and protocol rules. The OSI model separates physical signaling, data link, network, transport, session, presentation and application concerns. The Internet model commonly groups these into link, internet, transport and application. They are diagnostic models. A concrete protocol like TLS need not fit neatly in one theoretical layer.

**Encapsulation**  FIX fields → Optional TLS records → TCP byte segments → IP packets → Link frames → Signals

Each layer adds information used by its peer. TCP can split one message into several segments or carry adjacent messages together. IP delivers between networks. Ethernet frames carry the next local transfer. The receiver removes the corresponding headers and reconstructs a stream before application framing. A FIX session rejection is evidence that several lower layers already worked.

**Networking fundamentals**  An application record can span many TCP segments, and one read can contain parts of adjacent records. Ethernet delivery is local to each link. IP provides routed delivery. TCP supplies an ordered byte stream. A FIX decoder must retain partial frames and extract complete messages using the protocol’s own framing.

**Interview follow-up**  Can a successful link test prove an order reached the broker?

No. Physical connectivity establishes only a prerequisite. Verify routing, transport, security, session, application identity and outcome separately.

### How does the sender learn the Ethernet destination?

**Syllabus**  19.05  Ethernet · 19.06  MAC addresses · 19.07  ARP

A switch learns source MAC addresses per local forwarding domain and forwards frames by destination. A host uses its routing table to decide whether the next hop is the peer or a router. For IPv4 on Ethernet, Address Resolution Protocol maps the local next-hop IP to a link-layer address, with a cache to avoid resolving it for every packet. A request is normally broadcast locally and a reply supplies the mapping. Remote hosts do not require end-to-end MAC resolution.

At a routed hop the router forwards the IP packet in another frame. The new link addresses depend on the next segment. Ordinary forwarding changes hop lifetime but generally retains the original IP endpoints absent translation.

**Interview follow-up**  What if the router is reachable but the remote service is not?

Local link and next-hop resolution are working for that path. Investigate onward routes, return path, policy and listener state using approved telemetry.

### Quick revision

Name the application record, transport connection, IP destination and immediate link neighbor separately.

### Solved practice

**An Ethernet host sends to a remote subnet through gateway G. Whose MAC appears on the first frame?**

Hint — Resolve the next hop selected by routing.

**Solution**  The destination MAC is G’s local interface. The destination IP remains the remote host in this unmodified example. The next router builds a fresh frame.

### Further reading

- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [IETF / ARP](https://www.rfc-editor.org/rfc/rfc826.html)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-19-08"></a>

## 19.08–13  IPv4, IPv6 and subnet arithmetic

Use documentation addresses for pencil-and-paper examples. The goal is to reason about routing scope without probing any infrastructure.

### What differs between address families?

**Syllabus**  19.08  IPv4 · 19.09  IPv6 fundamentals · 19.10  Public and private IP addresses

IPv4 carries 32-bit addresses commonly written as four decimal octets. Private IPv4 blocks are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. A public unicast address can be globally routed subject to policy. Outside the private blocks there are also loopback, documentation, link-local and other special-use addresses. Private addressing does not provide access control by itself.

IPv6 has 128-bit addresses written in hexadecimal groups. A single double colon compresses a run of zero groups. Link-local communication has interface scope. IPv6 uses Neighbor Discovery over ICMPv6 instead of ARP and has multicast without IPv4-style broadcast. A dual-stack client may choose a different family than a manual test.

**Interview follow-up**  Why can a hostname work for one process but time out for another?

Compare resolver answers, address selection, selected family, source namespace, listener binding and actual route. Do not assume both chose IPv4.

### How do you calculate a subnet without memorizing a table?

**Syllabus**  19.11  Subnet masks · 19.12  CIDR · 19.13  Subnet calculations

Classless inter-domain routing (CIDR) specifies the number of leading network bits. For IPv4 /26 leaves six host bits and a mask of 255.255.255.192. There are 64 addresses. Bitwise AND with the mask yields the network. Set every host bit to one for the conventional directed broadcast. For 192.0.2.142/26, the block begins at 128 and ends at 191, with conventional host addresses .129 through .190.

In an ordinary IPv4 subnet usable host count is often 2 raised to host bits minus two. A /31 point-to-point link can use both endpoints under its specific rules and /32 describes a single address. IPv6 has no equivalent subtraction for broadcast.

~~~python
from ipaddress import ip_interface, ip_network
host = ip_interface("192.0.2.142/26")
print(host.network,host.network.broadcast_address)
print(ip_network("2001:db8:1::/64").num_addresses)
~~~

**Interview follow-up**  Why is comparing the first three octets insufficient?

It assumes /24. With /26, .126 and .130 share the first three octets but belong to different prefixes.

### Quick revision

Convert the prefix into host bits and block size. Apply special-use and link rules after the arithmetic.

### Solved practice

**Find the range for 198.51.100.77/28 and decide if .81 is on that subnet.**

Hint — A /28 has blocks of 16.

**Solution**  The block is .64 through .79, ordinary hosts .65 through .78. Address .81 belongs to the next block starting .80. Consult the route table for actual forwarding.

### Further reading

- [IETF / IPv6](https://www.rfc-editor.org/rfc/rfc8200.html)
- [IETF / IPv6 Neighbor Discovery](https://www.rfc-editor.org/rfc/rfc4861.html)
- [IETF / Private IPv4 space](https://www.rfc-editor.org/rfc/rfc1918.html)
- [IETF / Classless routing](https://www.rfc-editor.org/rfc/rfc4632.html)
- [IETF / IPv4 point-to-point links](https://www.rfc-editor.org/rfc/rfc3021.html)

---

<a id="ch-19-14"></a>

## 19.14–20  Routing, switching, translation and sockets

A service reaches its database locally, but the broker sees a different source address. Trace the path and its stateful devices before changing application settings.

### How does a host choose between a gateway and a more specific route?

**Syllabus**  19.14  Default gateway · 19.15  Routing

For a selected routing table, the most specific matching prefix normally wins. A directly connected route can send to an on-link neighbor. A remote prefix identifies a next hop. The default route covers otherwise unmatched destinations. Equal-length paths may depend on metrics and multipath policy. Source-based policy can select another table entirely.

A 192.0.2.128/25 route through A beats a 192.0.2.0/24 route through B for .150. A default via C loses to both. Verify the selected source address and return path. A successful outbound transmission does not prove return policy admits the response.

**Interview follow-up**  Can asymmetric routing break an otherwise reachable flow?

Yes. A stateful intermediary on only one leg may lack the connection state needed to accept return traffic.

### What do VLANs and NAT change?

**Syllabus**  19.16  Switching · 19.17  VLANs · 19.18  NAT

Switching forwards link frames. A virtual LAN separates logical link-layer domains even on a shared switch. Hosts on different VLANs usually need routed connectivity and appropriate policies. Access ports commonly present one network to the endpoint while trunks carry tagged traffic for multiple networks.

Network address translation changes addresses, and port translation can let many internal connections share an external address. A counterparty may see the translated source. Translation depends on state, available ports and idle lifetimes. Correlate inside and outside tuples and timestamps when a session fails after quiet periods.

**Interview follow-up**  Does putting two hosts in one VLAN guarantee application access?

No. IP settings, host policy, bind address, transport and authorization still matter. A VLAN is a link boundary.

### How do ports and sockets identify a connection?

**Syllabus**  19.19  Ports · 19.20  Sockets

A port is a transport-layer number. TCP and UDP have separate port spaces. A socket is an operating-system endpoint with protocol, addresses, buffers and state. A TCP connection is distinguished by the local and remote addresses and ports within its protocol and network context. A listening socket accepts separate connected sockets sharing its local service port.

A client usually obtains an ephemeral source port. Creating a new connection per message can consume ephemeral ports and intermediary state. Pooling helps if health, idle expiry and identity boundaries are managed.

**Interview follow-up**  How can one server port serve thousands of clients?

Accepted sockets differ by peer addresses or ports. The listener remains available for additional connections within backlog and resource limits.

### Quick revision

Trace the selected route, link domain, translation and full endpoint tuple in both directions.

### Solved practice

**After a failover the broker sees a new source address. The application’s local IP is unchanged. What do you compare?**

Hint — Look at the egress path.

**Solution**  Check active route and translated source on both gateways against the broker’s approved identity. Use controlled change management for the intended egress path and validate both primary and failover.

### Further reading

- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / Classless routing](https://www.rfc-editor.org/rfc/rfc4632.html)

---

<a id="ch-19-21"></a>

## 19.21–24  TCP establishment and byte accounting

A TCP acknowledgement arrives before the trading acknowledgement. They prove different facts about the same request.

### Why does TCP need a handshake?

**Syllabus**  19.21  TCP · 19.22  Three-way handshake

TCP provides a bidirectional ordered byte stream with retransmission and duplicate handling within a connection. The peers establish initial sequence positions independently. Suppose client initial sequence is 1000 and server 7000. The client sends SYN 1000. The server sends SYN-ACK 7000 acknowledging 1001. The client replies ACK 7001 with sequence 1001. Each SYN consumes one sequence number. Options can negotiate capabilities such as maximum segment size and scaling.

**After transport establishment**  TLS if configured → FIX Logon → Sequence synchronization → Application readiness → New order

**Interview follow-up**  Can the first ACK be lost?

Yes. The peer can retransmit its SYN-ACK if still awaiting confirmation. Packet evidence must distinguish retransmitted transport state from repeated application requests.

### How do data acknowledgements and graceful close work?

**Syllabus**  19.23  TCP connection termination · 19.24  TCP sequence and acknowledgement

The client sends 120 bytes starting at sequence 1001. A cumulative ACK of 1121 means all preceding bytes through 1120 were received contiguously by the peer transport. Pure ACKs consume no application sequence space. Out-of-order bytes beyond a hole do not advance the cumulative ACK beyond the hole, although selective acknowledgements may describe received blocks.

A FIN closes one sending direction and consumes one sequence number. The other direction can continue. A typical close has two FINs and corresponding ACKs, which may be combined. An abrupt reset can discard outstanding data. Neither a transport ACK nor graceful close establishes a committed execution.

**Interview follow-up**  What if the server crashes after acknowledging bytes but before processing?

The sender has an uncertain application outcome. Query the durable business ID or use the agreed recovery protocol. A new connection starts a fresh transport sequence space.

### Quick revision

TCP orders bytes within a connection. Preserve application framing, session state and economic identity above it.

### Solved practice

**After the 120 bytes the client sends 80 more bytes and then FIN. Which cumulative ACK covers all of it?**

Hint — Begin at 1001 and count both data and FIN.

**Solution**  1001 + 120 + 80 + 1 = 1202. A pure acknowledgement from the client would not increase this value.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-19-25"></a>

## 19.25–31  Windows, retransmission and small writes

A feed works on a local test machine but delivers poor throughput across a wide-area link. Determine whether the receiver, sender or path limits progress.

### Which window limits in-flight data?

**Syllabus**  19.25  Flow control · 19.26  Congestion control · 19.27  Retransmission · 19.28  Window sizes

Flow control protects the receiver using an advertised receive window. Congestion control protects the path using the sender’s congestion window. The usable in-flight allowance is bounded by both, with already outstanding bytes consuming that allowance. A zero receive window can mean the application is not draining its socket. A congestion response can reduce throughput even when the receiver advertises ample space.

Bandwidth-delay product estimates data needed in flight. A 100 Mbit/s path with 40 ms round-trip time needs about 4 Mbits or 500,000 bytes to fill it. With only 100,000 bytes effectively in flight the idealized ceiling is about 20 Mbit/s before overhead and loss.

Duplicate acknowledgements, selective reports or timeout-based detection can drive retransmission. A lost earlier byte can hold back later application delivery even after later segments arrive. Inspect sender metrics, packet evidence and receiver processing rather than treating every retransmit as proof of physical failure.

**Interview follow-up**  What if the receive window repeatedly closes?

Measure application reads, worker saturation, pauses and socket queue growth. Enlarging the buffer can delay recurrence without fixing the slow consumer.

### Should a low-latency gateway enable TCP_NODELAY?

**Syllabus**  19.29  TCP keepalive · 19.30  Nagle's algorithm · 19.31  TCP_NODELAY

Nagle’s algorithm can hold small new writes while previous data is unacknowledged, reducing small packets. Delayed ACK behavior can interact with this and produce a visible pause on some request patterns. TCP_NODELAY disables Nagle on the socket. It cannot remove user-space buffering, TLS batching, scheduling or congestion limits. Measure representative traffic, packets per message and latency percentiles before and after.

TCP keepalive can probe an otherwise idle connection if enabled and configured. Its timers may be much longer than trading tolerances. An application heartbeat or FIX TestRequest checks the session and supports a different deadline. Tune consistently with network devices and counterparty policy.

**Interview follow-up**  Can TCP keepalive prove the matching engine is healthy?

No. The remote network stack may acknowledge probes while business processing is stalled. Check application timestamps and progress.

### Quick revision

Distinguish receiver limits, path congestion, missing-byte delivery, socket batching and business heartbeat expiry.

### Solved practice

**At 1 Gbit/s and 2 ms RTT, what window is needed under ideal conditions? What if only 64 KiB is available?**

Hint — Convert bits to bytes.

**Solution**  The product is 250,000 bytes. A 65,536-byte window gives about 262 Mbit/s under the simplified model. Compare actual congestion and receive windows before changing configuration.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IETF / TCP congestion control](https://www.rfc-editor.org/rfc/rfc5681.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-19-32"></a>

## 19.32–35  Socket state and half-open recovery

Thousands of sockets appear after a deployment. Inspect the state distribution and its rate of change before calling it a leak.

### What do TIME_WAIT and CLOSE_WAIT reveal?

**Syllabus**  19.32  TCP connection states · 19.33  TIME_WAIT · 19.34  CLOSE_WAIT

LISTEN waits for peers. SYN-SENT and SYN-RECEIVED describe establishment. ESTABLISHED permits both directions. The side initiating an ordinary close typically passes through FIN-WAIT-1, FIN-WAIT-2 and TIME-WAIT. The peer seeing FIN enters CLOSE-WAIT until its application closes, then LAST-ACK. Simultaneous close can follow another path.

TIME-WAIT allows handling delayed segments and retransmitted FINs. Many short connections can create a large healthy population. Persistent growing CLOSE-WAIT often indicates the local application holds sockets after receiving EOF. Compare accepted and closed counts, descriptor owners, error paths and pool eviction.

**Interview follow-up**  Why avoid forcibly recycling TIME_WAIT as a first fix?

It serves transport correctness. Reduce unnecessary churn with suitable connection reuse and assess actual source-port pressure first.

### What makes a connection half-open?

**Syllabus**  19.35  Half-open connections

A crash or loss of intermediary state may leave one end believing an established connection is usable while the other no longer has matching state. An idle descriptor can look established until a write, keepalive or application deadline reveals failure. This differs from an intentional half-close where one direction ends gracefully and the other can still send.

Detect missed heartbeats, mark the session unavailable, establish a replacement under single ownership, reconcile incoming and outgoing sequences and investigate live orders independently. A reconnect alone does not authorize resending.

**Interview follow-up**  What if the connection closes while a cancel is pending?

A trade may have filled before the cancel. Query the order chain and executions, and retain the pending exposure until a definitive outcome is obtained.

### Quick revision

Count sockets by state and duration. Determine which side still owes an application close or a business response.

### Solved practice

**The server sees CLOSE_WAIT rise by 60 per minute while TIME_WAIT stays flat. Which code path deserves inspection?**

Hint — Who has already sent FIN?

**Solution**  Inspect the local EOF, timeout and exception cleanup paths. Confirm sockets are returned or closed and descriptors plateau under repeated disconnect tests.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)

---

<a id="ch-19-36"></a>

## 19.36–39  UDP distribution and market data fan-out

One publisher needs to distribute the same price update to many consumers. The delivery model determines where recovery must live.

### When do datagrams help?

**Syllabus**  19.36  UDP · 19.37  Unicast

UDP preserves datagram boundaries and has little connection state. It offers no built-in guarantee of delivery, order, duplicate suppression or congestion recovery. A receive buffer too small for a datagram can truncate it rather than leaving a readable stream suffix. Applications must detect loss, control rate and design recovery. Unicast sends to a particular destination, useful for snapshots or a targeted retransmission.

**Interview follow-up**  Why might a fast feed choose UDP over TCP?

A feed protocol can detect a gap and recover only the missing information or refresh state, while other instruments continue where permitted. The cost moves into sequence handling, capacity engineering and correctness controls.

### What differs between broadcast and multicast?

**Syllabus**  19.38  Broadcast · 19.39  Multicast

IPv4 broadcast targets a local broadcast audience. Multicast addresses a group whose receivers subscribe on the intended interface. Switch snooping and multicast routing influence distribution. A publisher can send one update and let the network replicate toward interested receivers. Joining a group does not ensure delivery, entitlement or adequate receive capacity.

Keep an expected position per defined feed channel. If redundant A and B lines carry the same event IDs, take the first valid delivery, fill gaps from the peer and compare conflicting copies. If neither covers the gap, hold dependent publication and install an authoritative snapshot with a matching boundary.

**Interview follow-up**  Why is receiving some symbols insufficient proof of full health?

Symbols can be split across channels or subscriptions. Measure continuity, heartbeat and freshness by actual partition and source.

### Quick revision

Datagrams preserve messages but leave sequence recovery to the application. Identify exactly which stream can repair which gap.

### Solved practice

**Line A has 51, 53 and line B has 51, 52, 53. What reaches the book?**

Hint — Assume identical channel IDs and matching payloads.

**Solution**  Apply 51, 52 and 53 once each. Hold early 53 until 52 arrives. Record line-specific loss on A even though the combined publication stayed complete.

### Further reading

- [IETF / UDP usage guidelines](https://www.rfc-editor.org/rfc/rfc8085.html)
- [IETF / IP multicast host extensions](https://www.rfc-editor.org/rfc/rfc1112.html)
- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)

---

<a id="ch-19-40"></a>

## 19.40–44  Name service, address configuration and TLS

A hostname resolves and TCP connects, yet the HTTPS order endpoint is unusable. These are separate protocol stages.

### What do DNS, DHCP and ICMP each establish?

**Syllabus**  19.40  DNS · 19.41  DHCP · 19.42  ICMP

DNS maps names to records such as IPv4 A and IPv6 AAAA. A stub resolver asks a recursive service which can use cached results or follow referrals to authoritative servers. TTL controls cache lifetime under applicable rules. NXDOMAIN means the name was reported nonexistent, while a timeout or SERVFAIL points to a different failure. Local caching and split DNS can change the answer by environment.

DHCP commonly supplies IPv4 address, subnet, gateway, lease and resolver settings through discover, offer, request and acknowledgement. Lease renewal can change effective settings. ICMP carries diagnostic and error information including reachability and packet-size feedback. Echo replies are useful evidence but can be filtered independently of application traffic.

**Interview follow-up**  Why does a changed DNS record not move an existing FIX session?

Resolution selected an address when the connection was established. The active stream retains its endpoint until reconnect or explicit failover.

### Which checks make HTTPS more than an open TCP port?

**Syllabus**  19.43  HTTP and HTTPS · 19.44  TLS handshake and certificate validation

HTTP exchanges method, target, headers, status and content. HTTPS protects the exchange with TLS. In a typical full TLS 1.3 handshake the client advertises supported parameters and server name, the server selects parameters and proves its authenticated identity, and the peers verify handshake completion before normal protected application traffic. Mutual TLS can also require a client certificate.

Use a maintained TLS library. Validate the service identity against the expected hostname, trust path, validity time and usage policy. Check the selected endpoint, certificate chain supplied, trust configuration, client clock and required client identity. Keep verification enabled. A successful handshake still leaves HTTP authentication and application authorization.

**Interview follow-up**  How can two clients see different certificate results?

Different trust stores, clocks, server names, proxies or backend certificate deployments. Compare sanitized issuer, names, validity and selected endpoint.

### Quick revision

Separate address configuration, resolution, network reachability, authenticated channel and application response.

### Solved practice

**Every endpoint resolves, but one backend starts failing certificate checks after a rollout. What would you compare?**

Hint — Isolate by endpoint without losing the expected hostname.

**Solution**  Compare the deployed chain, hostname coverage, trust path and time on the affected backend. Restore the approved certificate bundle, then verify the normal hostname path through all backends.

### Further reading

- [IETF / DNS concepts](https://www.rfc-editor.org/rfc/rfc1034.html)
- [IETF / DHCP](https://www.rfc-editor.org/rfc/rfc2131.html)
- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)

---

<a id="ch-19-45"></a>

## 19.45–50  Firewalls, proxies and private links

An integration crosses several administrative boundaries. Draw two directions of traffic and mark whether each intermediary forwards packets or terminates a connection.

### How do a firewall and proxy differ?

**Syllabus**  19.45  Firewalls · 19.46  Proxies · 19.47  Reverse proxies

A firewall applies policy to traffic. A stateful firewall tracks permitted flows and can expire idle state. A forward proxy acts on behalf of clients and may enforce outbound access policy. A reverse proxy accepts traffic for origin services, can terminate TLS and route by hostname or path. A connection-terminating proxy creates separate client-facing and backend connections, so one TCP ACK does not prove receipt by the origin.

**Example path**  Client → Egress policy → Private link → Reverse proxy → Backend session → Order service

Correlate trusted request IDs and timings on both legs. Accept forwarded client identity only from configured trusted intermediaries. Distinguish a proxy-generated error from a response produced by the order service.

**Proxies**  A forwarding proxy may choose an upstream on behalf of a client. A reverse proxy accepts traffic for a service and selects a backend. Trace the two connection legs separately, including timeouts and identity. A healthy client connection can coexist with a failing upstream pool. Preserve a request ID across both legs.

**Interview follow-up**  Why might the client see a timeout while the backend completes?

A proxy can exhaust its response deadline after forwarding the request. Query the durable business ID before considering another attempt.

### What does a leased link change compared with a VPN?

**Syllabus**  19.48  VPN · 19.49  Leased lines · 19.50  Load balancers

A VPN provides a logical private path over another network, commonly with encryption and additional header overhead. A leased circuit provides contracted connectivity and capacity but does not itself guarantee payload encryption, zero loss or independent physical diversity. Check actual route diversity, failover behavior and effective packet size.

A layer-four load balancer usually selects a backend by flow. A layer-seven proxy can route individual application requests. Long-lived FIX sessions require backend ownership, consistent sequence state and controlled drain. A TCP health probe can admit a process whose session store is unavailable. Prefer role-aware readiness.

**Interview follow-up**  Why might two separately purchased links fail together?

They can share conduit, building entry, power or provider equipment. Validate physical and logical diversity and exercise failover.

### Quick revision

Track connection termination, policy state, deadlines and ownership at every hop.

### Solved practice

**An idle session fails after exactly ten minutes behind a new proxy. What evidence supports a timer mismatch?**

Hint — Check each leg’s last traffic and closure times.

**Solution**  Compare proxy idle policy, application heartbeat interval, observed packets and reason logs. Align approved timers, then test idle periods longer than the former cutoff and confirm sequence continuity.

### Further reading

- [IETF / Host communication layers](https://www.rfc-editor.org/rfc/rfc1122.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-19-51"></a>

## 19.51–57  Latency budgets, loss and packet size

A 1 Gbit/s link carries only 100 Mbit/s on average, yet opening bursts create delays. Look at queueing and packet rate on short intervals.

### How do bandwidth and latency interact?

**Syllabus**  19.51  Network latency · 19.52  Jitter · 19.53  Bandwidth · 19.54  Throughput

Latency includes propagation, serialization, processing and queueing. Jitter measures variation in delay, so name the statistic used. Bandwidth is available bit rate. Throughput is delivered rate and goodput counts useful payload after overhead and retransmission. Sending 1,500 bytes at 1 Gbit/s requires about 12 microseconds of serialization ignoring additional framing. A 1 MB queue ahead adds roughly 8 ms at the same rate.

Use synchronized points for one-way measurement or measure round trip with a monotonic local clock. A round trip divided by two assumes symmetry. Compare percentiles, sample counts and market phase. Correlated bursts can dominate client experience while average utilization remains low.

**Interview follow-up**  Can you add median network time and p99 processing time to get p99 end-to-end?

No. Quantiles of separate distributions do not compose that way. Trace the same events and compute the end-to-end distribution.

### Why do small requests succeed while larger ones stall?

**Syllabus**  19.55  Packet loss · 19.56  MTU · 19.57  Fragmentation

Loss can trigger TCP retransmission and in-order delay or a UDP sequence hole. The maximum transmission unit (MTU) limits the IP packet size carried by a link. A tunnel can reduce effective path MTU. With a 1,500-byte IP MTU and ordinary 20-byte IPv4 and 8-byte UDP headers, the largest unfragmented UDP payload is 1,472 bytes. Options, IPv6 headers and encapsulation change the budget.

IPv4 can fragment when allowed. IPv6 routers do not fragment forwarded packets and senders must account for path size. Losing one fragment can invalidate the entire datagram. If required size feedback is lost, larger transfers may stall. Compare known payload sizes and approved path telemetry before adjusting the sender.

**Fragmentation**  A tunnel reduces the available payload size. Large packets can fail where small probes pass. Check the effective path MTU and negotiated TCP segment size using approved evidence. IPv6 routers do not fragment forwarded packets. Path MTU discovery relies on appropriate feedback, and the sender must adapt packet size.

**Interview follow-up**  How do you distinguish receive overload from upstream loss?

Compare redundant receivers, source sequences, interface drops, kernel socket overflow and consumer backlog for the same interval. Packet capture itself can drop under load.

### Quick revision

Quantify rates and units. Separate propagation from queueing and packet-size effects.

### Solved practice

**Traffic arrives at 1.4 Gbit/s for 10 ms into a 1 Gbit/s egress. Estimate excess bytes and drain time after arrivals stop.**

Hint — Use excess rate times burst duration.

**Solution**  0.4 Gbit/s for 0.01 s produces 4 Mbits, or 500,000 bytes. At 1 Gbit/s it drains in 4 ms if the queue can hold it. A smaller queue loses traffic.

**A 25 ms round trip permits 250,000 bytes in flight. Estimate the window-limited throughput.**

Hint — Divide bytes by seconds before converting to bits.

**Solution**  250,000/0.025 is 10 million bytes per second or 80 Mbit/s. This is an upper bound from the window alone, before other flow and congestion constraints.

### Five-stage interview · A larger link does not cure tail latency

Try each question aloud before checking the reasoning. Related practice is in Project 19.

#### 1. What distinguishes bandwidth from observed order latency?

Bandwidth is a capacity rate. A request also pays serialization, propagation, queueing, protocol and application time. Specify direction, message size, warm or new connection and the percentile before comparing paths.

#### 2. How long does 1,500 bytes take on a 100 Mbit/s link?

Multiply by eight and divide 12,000 bits by 100 million bits per second. Serialization is 120 microseconds before framing overhead. A 1 Gbit/s link reduces it to 12 microseconds. This saves 108 microseconds per such transmission, far below a 20 ms spike.

#### 3. What window can sustain 100 Mbit/s over a 40 ms round trip?

The bandwidth-delay product is 4 million bits or 500,000 bytes. With only 64,000 bytes in flight, the simple window bound is 1.6 MB/s, about 12.8 Mbit/s. Loss, congestion control and application pacing can lower this further.

#### 4. How do you separate a queued request from network loss?

Join send, receive and application timestamps by request ID. Use monotonic local durations, bound cross-host clock error and compare retransmissions, socket queues and worker wait. If the receiver processes 18 ms after arrival, the link cannot explain that interval.

#### 5. Would batching reduce the slowest acknowledgment?

It can cut syscall overhead and improve throughput under load. Low-rate traffic may wait for a batch to fill. Compare capped batch age and size under quiet and burst tests, tracking p50, p99, loss and oldest unacknowledged order together.

### Further reading

- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)
- [IETF / UDP usage guidelines](https://www.rfc-editor.org/rfc/rfc8085.html)
- [IETF / IPv6](https://www.rfc-editor.org/rfc/rfc8200.html)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)

---

<a id="ch-19-58"></a>

## 19.58–64  Interpreting connection errors and trace evidence

Use recorded or authorized diagnostic evidence. The same phrase “network issue” can describe a lookup error, explicit refusal, vanished connection or application delay.

### How do you distinguish timeout, refusal, reset and broken pipe?

**Syllabus**  19.58  Network timeouts · 19.59  Connection refused · 19.60  Connection reset · 19.61  Broken pipe · 19.62  DNS resolution failures

| Observation | Evidence to request | Business implication |
|---|---|---|
| Resolution fails | Exact name, resolver, record type, reply code and cache age | A new connection may never have started |
| Connect times out | Selected destination, elapsed budget, retransmission and policy evidence | No timely completion. Silent drop, path loss and congestion remain possible |
| Connection refused | Immediate transport refusal, often a reset in response to SYN | Check intended listener, binding and active reject policy |
| Established connection resets | Direction and time of reset, proxy and process logs | Previously sent bytes may already have produced a business effect |
| Broken pipe on write | Earlier EOF or socket error, local send state | Write cannot proceed normally. Check what earlier data was accepted |

A read timeout after a request differs from a connect timeout. It leaves the remote result uncertain. Preserve the request key and check peer records. Never infer an absent order merely from a local exception.

**Interview follow-up**  Can a reset identify exactly which application failed?

No. A peer, intermediary or local stack can trigger termination. Compare both ends and transport-terminating hops before assigning cause.

### How would you interpret a short authorized trace?

**Syllabus**  19.63  Packet capture interpretation in authorized environments · 19.64  Network troubleshooting tools

Use the resolver’s answer, local route and socket tables, application timings and an approved minimal packet summary. ss can show pending data and state. ip shows local addressing and route selection. dig covers DNS questions. curl can time an authorized HTTP health check. In an existing Wireshark or tcpdump summary, locate the correct connection and compare sequence ranges, acknowledgements, retransmits, windows and resets. Account for offloading, capture drops and clock skew.

~~~text
0 ms   client SYN
3 ms   peer SYN ACK
4 ms   client ACK
8 ms   client data 120 bytes
11 ms  peer ACK of 120 bytes
510 ms client application deadline
~~~

The transport handshake is short and the peer TCP stack acknowledged bytes. Nothing proves business processing or the cause of the missing response. Compare gateway queue, proxy upstream duration, engine logs and any independent execution copy. Protect traces as sensitive material.

**Interview follow-up**  Which single follow-up is most valuable?

Ask whether the durable client request ID was recorded at the authoritative order service and which event followed it.

### Quick revision

Classify by stage and time. State both what the trace establishes and which hypotheses remain open.

### Solved practice

**The client times out at 510 ms. A drop copy reports a fill at 650 ms. Should the desk resubmit?**

Hint — The response path and execution path differ.

**Solution**  No. Reconcile the fill against the original request, remaining quantity and any pending cancel. Restore missing report delivery and explain the late response separately.

### Further reading

- [Linux man-pages / TCP sockets](https://man7.org/linux/man-pages/man7/tcp.7.html)
- [IETF / DNS concepts](https://www.rfc-editor.org/rfc/rfc1034.html)
- [curl / Command options](https://curl.se/docs/manpage.html)
- [IETF / TCP specification](https://www.rfc-editor.org/rfc/rfc9293.html)

---

<a id="ch-19-65"></a>

## 19.65–67  FIX outages, multicast loss and latency engineering

A busy morning produces two alarms. Broker orders stop acknowledging and a display misses prices. Resist treating simultaneous symptoms as one proven cause.

### How would you handle a FIX connection loss after send?

**Syllabus**  19.65  FIX connectivity case studies

At 09:30:01 order C17 leaves the local session. A reset follows before the ExecutionReport. Stop automatic resubmission, preserve the outbound message and last inbound sequence, identify potentially live orders and inform trading control. Compare independent broker or drop-copy evidence. Establish a single active session owner and recover the agreed sequence range. Apply replayed effects once. If a fill occurred, reconcile quantity, position and allocation before enabling normal flow.

**Interview follow-up**  What if a new TCP connection appears healthy?

Check Logon acceptance, inbound and outbound sequence agreement, test-request behavior, store ownership and business state. A healthy new socket cannot resolve the old order by itself.

### Where would you look for a multicast gap on one host?

**Syllabus**  19.66  Market data multicast case studies

A and B streams on host H miss sequences 90–95 while another receiver has both. Start near H’s shared path. Compare interface drops, ring overflow, socket receive errors, CPU affinity, consumer pauses and application queue age. Recover the authoritative range or install a snapshot and replay subsequent contiguous events. Validate instrument state against an independent source. If every receiver misses the same data, inspect publisher and shared distribution evidence.

**Interview follow-up**  Why can two redundant lines fail on the same host?

They may share a receive queue, CPU, process, switch or storage dependency. Measure independence through the full ingest path.

### Which changes lower latency without compromising recovery?

**Syllabus**  19.67  Low-latency trading infrastructure

Map timestamped boundaries from network interface to parser, risk decision, journal, routing and reply. Consider co-location for propagation, CPU and memory locality, receive queue placement, reduced allocations, efficient message batching and bounded queues. Busy polling can trade dedicated CPU for wakeup latency. Interrupt coalescing can reduce overhead yet delay sparse events. Evaluate one change at a time under representative bursts.

Measure p50, p99, p99.9, worst interval, drops, cost per message and recovery time. Generate input at the intended rate even while the system stalls so the test records missed work. Reconcile identifiers and verify controls and failover after any tuning.

**Interview follow-up**  How would you explain your own role in an interview?

Use a real incident you can substantiate. Separate evidence you collected, decisions you owned, changes approved by others and the metric proving recovery. Use this case only as a hypothetical.

### Quick revision

Protect live orders and mark uncertain prices stale. Tune latency only after preserving correctness and recovery.

### Solved practice

**After tuning, median latency falls from 60 to 35 microseconds, p99 rises from 300 to 900 and gaps appear. Would you ship?**

Hint — Check the stated service objective and correctness gate.

**Solution**  Hold the change. Gap-free recovery and tail targets are unmet. Reproduce the burst, isolate scheduling and queue behavior and compare on the same input before reconsidering.

### Further reading

- [CME / Feed recovery](https://www.cmegroup.com/tools-information/webhelp/autocert-mdp3/Content/Autocert-MDP3-User-Manual.pdf)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [NIST / Financial clocks](https://www.nist.gov/nist-work/fair-stock-trades)
- [Linux kernel — Resource pressure](https://www.kernel.org/doc/html/latest/accounting/psi.html)

# Subject 20  /  REST APIs and Integrations

---

<a id="ch-20-01"></a>

## 20.01–07  Client, server and resource contracts

An order ticket travels from an application through an API gateway to an order service. A well-defined interface describes what the caller can rely on even as implementation changes.

### Which properties make an interface RESTful?

**Syllabus**  20.01  Client-server architecture · 20.02  API fundamentals · 20.03  REST principles

An application programming interface defines operations, representations, preconditions, errors and outcomes. In a client-server model the caller sends a request and the service owns the authoritative state. An intermediary may route, authorize or cache under the contract. Representational State Transfer (REST) describes constraints including separation of client and server, stateless requests, cacheability, a uniform interface and layered components. Code on demand is optional.

Stateless means a request supplies the context needed to interpret it. Servers still persist orders, permissions and deduplication records. A uniform interface identifies resources, exchanges representations, makes messages self-describing and can use links to indicate available actions. Many practical JSON-over-HTTP services apply only part of this style.

**Interview follow-up**  Can a REST-style service store an open order?

Yes. Resource state persists. Each later request still identifies its target and supplies the credentials and preconditions needed to act.

### How would you name order resources?

**Syllabus**  20.04  Resources and endpoints · 20.05  URI and URL

A URI identifies a resource. A URL is a locator that also describes how to reach it. In https://example.invalid/v1/orders/101?include=fills the scheme is HTTPS, host example.invalid, path /v1/orders/101 and query include=fills. Fragments after a hash are handled by the client and are not sent in the ordinary HTTP request target. An endpoint contract combines a method, target and agreed semantics.

Expose a collection of orders, a resource for each order and a nested collection of executions. A separate cancellation request can have its own identity and outcome, preserving the original order and distinguishing a request from a terminal cancellation.

**Interview follow-up**  Should a caller’s account in the path be trusted?

No. Resolve the authenticated principal, verify tenant and object-level access and apply the correct account filter to every operation.

### What crosses the wire in an order lookup?

**Syllabus**  20.06  HTTP request structure · 20.07  HTTP response structure

~~~http
GET /v1/orders/101 HTTP/1.1
Host: example.invalid
Accept: application/json
X-Request-ID: demo-7

HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
ETag: "rev-4"

{"id":"101","state":"PARTIAL","filled":400,"leaves":600}
~~~

This is a readable HTTP/1.1 illustration with credentials and response framing omitted. A request carries method, target, headers and optional content. A response carries a status, headers and possibly a representation. HTTP/2 and HTTP/3 encode the exchange differently while retaining HTTP semantics. A correlation ID locates this interaction. The order ID identifies the business object across interactions.

**Interview follow-up**  Why choose no-store for a sensitive order response?

It instructs compliant caches not to store the response. Authorization, encrypted transport and safe application logging remain necessary.

### Quick revision

Separate request identity, business identity, representation revision and authorization scope.

### Solved practice

**A second server receives a status lookup after load balancing. Which state must it find?**

Hint — The request is self-contained, but business data is shared.

**Solution**  It needs authenticated context, authorization and an appropriate authoritative resource view. It should not depend on a prior request landing on the same worker.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [OpenAPI Initiative / Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)

---

<a id="ch-20-08"></a>

## 20.08–12  HTTP methods and business intent

A support engineer receives a timeout on an amendment. The method helps assess retry semantics but cannot answer whether a venue accepted the amendment.

### Why use GET for retrieval and POST for submission?

**Syllabus**  20.08  GET · 20.09  POST

GET requests a representation and is defined as safe and idempotent. Incidental logging can still happen. Avoid actions such as releasing an order through a GET link because automated retrieval may occur. POST asks the target to process a representation according to its own semantics. Creating a new order, recording a cancel request and initiating an export are possible contracts.

A POST can return 201 with a Location identifying the created request, or 202 for accepted asynchronous processing. Neither alone proves an exchange fill. Repeating a POST without an idempotency contract can create a second order.

**Interview follow-up**  Can an HTTP 200 contain a business rejection?

Yes if the endpoint returns the status of a completed operation or an order resource whose state is REJECTED. Inspect the documented business state and reason.

### How do PUT, PATCH and DELETE differ on a live order?

**Syllabus**  20.10  PUT · 20.11  PATCH · 20.12  DELETE

PUT requests creation or replacement of the target state using the supplied representation. Repeated identical requests have an idempotent intended effect. PATCH applies a change document. Setting a value can be idempotent under a particular patch contract, while incrementing by 100 twice changes it twice. Use a strong validator with If-Match for supported optimistic concurrency and handle failed preconditions by rereading.

DELETE requests removal of the target association and is idempotent in intended effect even if a second response changes from success to 404. A trading cancellation is often better represented as a new cancel request linked to a durable order. Preserve the order journal, process late fills and wait for a terminal business response.

~~~http
PATCH /v1/drafts/101 HTTP/1.1
Host: example.invalid
If-Match: "rev-4"
Content-Type: application/merge-patch+json
Content-Length: 11

{"qty":800}
~~~

**Interview follow-up**  Why avoid automatically replacing If-Match with the latest ETag after a failure?

The user’s change was based on an older state. Reevaluate concurrent changes and authorization before constructing a new request.

### Quick revision

Safe concerns requested side effects. Idempotent concerns repeated intended effect. Neither guarantees the same response body or final venue state.

### Solved practice

**An order was 1,000 with 400 filled when a user asked to reduce total to 600. A new fill of 300 precedes the change. What now?**

Hint — Recompute cumulative size before amendment.

**Solution**  Cumulative is already 700. Reject or escalate the stale request according to contract. Do not send negative leaves or silently reinterpret 600 as remaining quantity.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / PATCH method](https://www.rfc-editor.org/rfc/rfc5789.html)

---

<a id="ch-20-13"></a>

## 20.13–19  Parameters, representations and error classification

A client reports “the API failed.” First identify whether the error concerns transport, syntax, authorization, state, throttling or downstream processing.

### Where does each input belong?

**Syllabus**  20.13  HTTP headers · 20.14  Query parameters · 20.15  Path parameters · 20.16  Request bodies

A path parameter selects a resource. Query parameters shape a collection or representation, such as a symbol filter, cursor or limit. Encode values with a URL builder so special characters stay data. Headers carry metadata such as accepted format, authorization, tracing and conditions. A body carries structured content. Avoid secrets in URLs because histories, proxy logs and analytics can retain them.

Validate path, query and body consistently. Refuse conflicting account keys, invalid sizes, unknown mandatory fields and unsupported media types. Distinguish an omitted update field from one deliberately set to null. GET request content has no generally defined semantics and is poorly portable.

**Interview follow-up**  Why use opaque string IDs?

Leading zeroes and large numeric identifiers can be lost by clients that coerce to limited-precision numbers. A documented string preserves identity.

### How do you keep JSON and XML interpretations consistent?

**Syllabus**  20.17  JSON · 20.18  XML

JSON provides objects, arrays, numbers, strings, booleans and null. Use a schema to constrain fields, enums, lengths and ranges. For price choose a documented decimal string or scaled integer with currency. Disallow ambiguous duplicate keys and invalid numeric values. XML supports namespaced elements, attributes and schema-based contracts. Handle namespaces explicitly, limit depth and size and disallow unwanted external resource resolution.

~~~json
{"clientOrderId":"C017","symbol":"ALD","side":"BUY","qty":1000,"limitCents":2500}
~~~

**Interview follow-up**  Why reject a Boolean where quantity is expected?

Some languages treat true as an integer-like value. Require an explicit integer domain and test fractional, huge, zero, negative and Boolean inputs.

### Which status codes change the next action?

**Syllabus**  20.19  HTTP status codes

| Status | Interpretation | Action |
|---|---|---|
| 200, 201, 202, 204 | Success, created, accepted or no content | Read operation state and Location when present. Avoid parsing 204 as JSON |
| 301, 302, 307, 308 | Redirection with differing method rules | Validate destination and method before following, especially for writes |
| 400, 415, 422 | Bad request, unsupported media or unprocessable content | Repair representation or field meanings |
| 401, 403, 404 | Authentication needed, access refused or resource unavailable | Verify credentials, scope and path without disclosing other tenants |
| 409, 412 | State conflict or failed precondition | Read current state and check revision or key conflict |
| 429 | Too many requests | Respect the retry instructions and shared quota |
| 500, 502, 503, 504 | Internal failure, bad upstream response, unavailable service or gateway timeout | Identify the failing hop and resolve uncertain effects before retrying |

Use a stable machine-readable error type and a safe correlation ID. RFC 9457 problem details can carry type, title, status, detail and instance. Client logic should use the documented type or code rather than matching changing human text.

**Interview follow-up**  Is every 5xx safe to retry?

No. A backend can commit before a proxy produces 504. A read may be retried within its budget. A mutation needs outcome reconciliation or an explicit repeat-safe contract.

### Quick revision

Parse status, headers, error schema and resource state as separate evidence. Protect confidential identifiers in every diagnostic.

### Solved practice

**A client receives 204 and fails JSON decoding. Did the business operation fail?**

Hint — Check the response contract.

**Solution**  204 has no response content. The parser failed after a successful HTTP response. Skip decoding, retain the response metadata and confirm any asynchronous state separately.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)

---

<a id="ch-20-20"></a>

## 20.20–24  Authentication, authorization and credentials

A user can read their own desk’s orders. That does not imply permission to cancel every order under the same client organization.

### Which checks protect an order operation?

**Syllabus**  20.20  Authentication · 20.21  Authorization

Authentication establishes a principal. Authorization decides whether that principal can perform this operation on this object now. Check tenant membership, account, desk, role, entitlement, instrument, order state and current restrictions. Derive identity from validated credentials. Scope lookups to the authorized tenant before returning data. A permitted read and a permitted cancel can differ.

Record the principal, policy version, decision, resource and request ID in protected audit logs. Avoid storing access tokens. Ensure the same controls apply to searches, exports, status endpoints and duplicate-response lookup.

**Interview follow-up**  How do you test this defensively?

Use synthetic users and owned local fixtures with an explicit permission matrix. Verify allowed actions, denied cross-account operations and absence of unintended data in responses and logs.

### How should a client handle API keys, Basic credentials and bearer tokens?

**Syllabus**  20.22  API keys · 20.23  Basic authentication · 20.24  Bearer tokens

An API key typically identifies an integration or project and may also grant access. Restrict its scope, issuer, lifetime and storage. HTTP Basic carries an encoded username and password with each request. Encoding provides no confidentiality. Use only inside approved protected transport when required by an integration. A bearer token permits use by its holder within the token’s scope and validity.

Use a managed secret store or workload identity, protect in transit, rotate and revoke on exposure, keep credentials out of URLs and sanitize traces. A 401 may justify a documented refresh. A 403 usually needs an entitlement decision. Avoid refresh loops and preserve the original business key across any allowed retry.

**Interview follow-up**  Why avoid sharing one privileged key among environments?

It widens exposure and prevents attribution or independent revocation. Separate test and production principals and grant only the actions each needs.

### Quick revision

Verify the principal, then authorize the exact resource and operation. Do not infer business authority from connectivity.

### Solved practice

**A token can read account 7 and the request body names account 8. What should the service do?**

Hint — Which authority controls the requested object?

**Solution**  Reject the unauthorized scope without returning account 8 details. Record the policy decision using the validated principal and a safe request reference.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)

---

<a id="ch-20-25"></a>

## 20.25–29  OAuth, OpenID Connect, JWT and HTTPS

An integration sends a valid identity token to an order API and receives 401. Check who issued the credential, its intended recipient and its purpose.

### How does delegated authorization differ from sign-in?

**Syllabus**  20.25  OAuth 2.0 · 20.26  OpenID Connect overview

OAuth 2.0 defines roles for client, resource owner, authorization server and resource server. In an interactive authorization-code flow with PKCE, the client sends the user to an authorization server, receives a code through a registered callback and exchanges it using the verifier. The API receives an access token scoped to protected resources. A confidential service can use an approved client-credentials flow for its own service authority where supported.

OpenID Connect adds an identity layer and an ID token for the relying client. The ID token conveys authentication claims for that client. An API ordinarily needs an access token intended for that resource server. A refresh token belongs with the authorized client and token endpoint. Keep it away from resource requests.

**Interview follow-up**  Why can client credentials be inappropriate for a user action?

They ordinarily represent the service itself. If the action requires delegated user authority, use the approved delegation flow and retain both identities in the audit chain.

### What must be verified before accepting a JWT?

**Syllabus**  20.27  JWT

A JSON Web Token is a claims format. In a common signed representation it has encoded header, payload and signature components. An access token may instead be opaque. Decoding a token cannot establish trust. Use a maintained validation library and trusted issuer configuration to verify the expected token type, allowed algorithms, signature, issuer, audience, expiry and other required claims. Apply bounded clock skew and issuer-approved key rotation. Check permissions after validation.

Signed claims can still be readable. Avoid secrets in payloads, logs or support tickets. On an unknown signing key, use the issuer’s trusted refresh mechanism with bounds and fail closed when identity remains unresolved.

**Interview follow-up**  Why can a correctly signed token still be wrong?

It may target another audience, be expired or represent a different token type or scope. Authenticity is only one acceptance condition.

### What happens before an API can interpret content?

**Syllabus**  20.28  HTTPS · 20.29  Content negotiation

HTTPS authenticates the expected service and protects traffic using TLS. Check hostname, trust, validity time, negotiated protocol and mutual certificate requirements. Reverse-proxy termination creates another backend protection decision. Keep peer verification enabled at each required boundary.

Content-Type describes what was sent and Accept describes acceptable response representations. A client asking for JSON can still receive a gateway-generated HTML error. Check status and media type before decoding, account for allowed problem-detail types and keep bounded redacted evidence. A server can return 406 when it cannot provide an acceptable representation.

**Interview follow-up**  What if all clients fail after identity-provider rotation?

Check deployment times, issuer metadata, key-refresh status, clocks and trust configuration. Restore trusted configuration through the approved path without bypassing validation.

### Quick revision

Use the right credential at the right audience. Validate trust, token purpose, scope and representation separately.

### Solved practice

**TLS succeeds and the token signature is valid, but its audience names the web frontend. Should the trading API accept it?**

Hint — Which recipient is trusted?

**Solution**  No. Obtain a valid access token for the API and check order permissions. Do not reuse an ID token as a generic API credential.

### Further reading

- [IETF / OAuth security best practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OpenID Foundation / OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
- [IETF / JSON Web Token best practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [IETF / TLS](https://www.rfc-editor.org/info/rfc8446/)
- [IETF / Service identity in TLS](https://www.rfc-editor.org/rfc/rfc9525.html)

---

<a id="ch-20-30"></a>

## 20.30–33  Stable pagination and shared rate limits

A morning reconciliation must enumerate 12,500 executions while other processes share the same provider quota.

### How do you prevent missing or duplicate pages?

**Syllabus**  20.30  Pagination · 20.31  Filtering and sorting

Offset pagination is simple for small stable collections. Live inserts and deletions can shift offsets. With keyset pagination sort by an immutable pair such as recorded time and event ID. Request entries strictly after the last tuple. A server-provided opaque cursor may also preserve a snapshot token. Treat it as opaque and keep tenant, filters and ordering unchanged.

Choose a source boundary, validate cursor progression and retain a durable page checkpoint after committing its rows. Deduplicate across adjacent pages and document handling of corrections received after the boundary. Limit response sizes. A client filter applied after pagination can hide the existence of later matches.

**Filtering and sorting**  Treat a pagination cursor as bound to the original tenant, filters, sort direction and stable tie-break. Changing status from open to all while reusing the old cursor can skip orders. Start a new traversal for a changed query and recheck authorization on every page. Record an as-of boundary for a consistent export.

**Interview follow-up**  What happens if the cursor expires halfway through?

Resume from a supported durable watermark or start a new consistent export and reconcile overlap by event identity. Avoid mixing two snapshots silently.

### How do you cooperate with a provider’s quota?

**Syllabus**  20.32  Rate limiting · 20.33  Throttling

A rate limit expresses allowed consumption over time. Throttling can delay, shape or reject excess work. A token bucket can permit bursts while refilling at a bounded average. A concurrency cap independently limits in-flight requests. Coordinate across workers and reserve capacity for higher-priority status and risk checks. Respect the provider’s actual accounting unit and any 429 Retry-After response.

At 250 rows per page the export needs 50 requests. If the quota allows 5 requests/s and two are reserved each second, the long-run budget leaves 3/s. Plan about 17 seconds of service capacity plus response delays, cursor dependencies and retries. Do not assume cursors can be parallelized.

**Interview follow-up**  What if adding workers increases total completion time?

They may exhaust a shared bucket, trigger retries and queue behind each other. Measure successful pages per second, 429 rate and time waiting for permits.

### Quick revision

Use a stable snapshot and cursor. Budget rate, concurrency and deadlines together across the whole client fleet.

### Solved practice

**A service allows 120 requests per minute. Four workers each send one per second. What is the excess?**

Hint — Convert both rates to the same units.

**Solution**  Demand is 240 per minute, twice the quota. Allocate fewer than two requests per second in aggregate if other work also needs capacity. Coordinate retries globally.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)
- [OpenAPI Initiative / Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)

---

<a id="ch-20-34"></a>

## 20.34–38  Deadlines, jitter and idempotent writes

A gateway accepts a request and loses the reply. A support process must preserve intent during uncertainty.

### What does a retry budget control?

**Syllabus**  20.34  Timeouts · 20.35  Retries · 20.36  Exponential backoff

Measure time waiting for a pool, establishing TCP and TLS, uploading, waiting for first response and reading the body. Bound each relevant phase and maintain a total deadline. Per-read inactivity limits alone can allow an indefinitely slow response. A timeout does not necessarily cancel remote work.

Classify failures by operation and stage. Retry suitable transient reads with a capped exponential delay, for example a random delay between zero and min(2 s, 0.1 s × 2 raised to the attempt index). Honor provider delays and stop when insufficient time remains. Permanent validation errors need changed input. Multiple nested retry layers can multiply attempts.

**Interview follow-up**  How many requests can three layers of three total attempts produce?

In the worst case 3 × 3 × 3 gives 27 underlying calls. Assign one owner for retries and propagate a deadline.

### How do you make order creation repeat-safe?

**Syllabus**  20.37  Idempotency · 20.38  Idempotency keys

Idempotency concerns the intended effect of repeated identical requests. A client creates and durably stores one key per business intent before sending. The server scopes uniqueness to the authenticated tenant and operation, validates the canonical payload and atomically creates a record plus delivery intent. A duplicate with the same content returns the existing identity or current progress. Changed content under that key is a conflict.

**Lost reply**  Persist key and intent → Send request → Commit order and outbox → Response lost → Look up original key → Reconcile accepted state

Define simultaneous duplicate behavior, outcome lookup, retention and expiry. Deduplication must outlive every legitimate retry or delayed replay. The outbox worker needs its own downstream identity. Local API idempotency alone cannot guarantee a single external submission after a worker crash.

**Interview follow-up**  Why not deduplicate on symbol, side, quantity and price?

Two legitimate decisions can have identical economics. A business key identifies intent. The payload comparison protects that key from accidental reuse.

### Quick revision

Bound waiting and retries. On a mutation timeout retain the original identity, resolve uncertainty and keep external effects separately controlled.

### Solved practice

**The client has 500 ms left, the provider requests a two-second wait, and the last POST result is unknown. What now?**

Hint — A deadline cannot be met by violating the retry policy.

**Solution**  Return a pending or unknown outcome with the original key, schedule authorized reconciliation outside the request deadline and prevent a fresh order until state is resolved.

**A retry carries the original request key but increases quantity from 20 to 25. What should the server return?**

Hint — Separate retransmission from changed economics.

**Solution**  Return the documented key-conflict result, preserve the original order and expose its status to the authorized caller. Any change must follow the explicit amendment workflow and current risk checks.

### Five-stage interview · An order POST times out after acceptance

Try each question aloud before checking the reasoning. Related practice is in Project 22.

#### 1. The client saw a timeout. What is the order state?

Unknown from the client’s perspective. The server may have committed and lost its response. Keep the original business reference, request identity and authorized account. Check the application’s status and retry contract before another submission.

#### 2. Which fields define an equivalent retry?

Scope the key to caller, account and operation. Canonicalize material fields including instrument, side, size, price scale, time in force and destination restrictions. A formatting change may be equivalent. A size change is a new intent and must conflict under the old key.

#### 3. How do two concurrent copies get one order ID?

Claim a unique scoped key in durable storage. Commit its payload fingerprint, order and result reference together, or expose an explicit in-progress state. Return the prior reference for identical retries and surface a documented conflict for different terms. Record downstream dispatch independently.

#### 4. A 202 response exists but the venue has no record yet. Can you retry with a new key?

Acceptance for processing leaves routing unresolved. Inspect durable work, dispatch sequence and broker evidence. Keep the original key, apply a bounded status-poll deadline and escalate uncertainty. A fresh key could create a second executable instruction.

#### 5. How long should deduplication evidence live?

Cover client retry windows, outages, delayed delivery and operational replay. Bound storage through archived lookup or tombstones. After expiry require authoritative intent resolution before automation retries. A recovery drill should include acknowledged, ambiguous and expired keys.

### Further reading

- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html)

---

<a id="ch-20-39"></a>

## 20.39–42  Push delivery, polling and stream recovery

A dashboard needs prices in near real time and a downstream service needs durable fill notifications. They have different refresh and delivery guarantees.

### How do you receive a webhook reliably?

**Syllabus**  20.39  Webhooks

A provider invokes the consumer’s endpoint when an event occurs. Follow the provider’s authenticated delivery contract. Validate the raw body and required metadata with its approved library, enforce freshness and identify the intended tenant before processing. Store a unique event ID and payload durably, then acknowledge within the required deadline and process asynchronously. Redeliveries and out-of-order callbacks need idempotent handlers and version checks.

An acknowledgement before durable intake can lose events. Acknowledging only after slow downstream work risks unnecessary redelivery. Track lag, duplicate rates, quarantine and failures. Reconcile periodically against an authoritative status interface.

**Interview follow-up**  What if the consumer finishes a payment or booking and crashes before returning success?

The provider may retry. Match the delivery and economic identity, return the stored outcome and avoid reapplying the effect.

### Which stream fits the interaction?

**Syllabus**  20.40  WebSocket · 20.41  Server-sent events overview

WebSocket creates a persistent full-duplex framed channel suited to subscriptions, control messages and continuous updates. Application contracts still define message type, heartbeats, sequence, replay and slow-consumer policy. Server-sent events (SSE) deliver a one-way UTF-8 event stream over HTTP with event IDs and browser reconnection support. Last-Event-ID helps only if the server retains and honors replay positions.

A reconnect establishes a new delivery path. Buffer updates around a snapshot boundary, drop covered messages and verify continuity before declaring the view current. Bound per-client queues. Coalesce replaceable quotes only when the contract allows. Do not collapse independent executions into one latest display update.

**Interview follow-up**  Can a WebSocket keepalive prove the subscription is current?

No. Check acknowledged subscriptions, source timestamps, event sequences and freshness for the requested instruments.

### How much does polling cost?

**Syllabus**  20.42  Polling versus streaming

With N consumers polling every T seconds the average request rate is N/T. A uniformly timed change waits about T/2 before the next poll plus network and processing delay. Conditional requests may reduce bytes, while request count remains. Streaming reduces repeated reads but creates long-lived state, fan-out, backpressure and reconnect storms. A common design uses REST snapshots, a stream of changes and periodic independent verification.

**Interview follow-up**  When is polling preferable?

For infrequent, tolerant status checks where a bounded snapshot is simpler to operate and well within quota. Add jitter so clients do not all poll simultaneously.

### Quick revision

Choose direction, latency target, event retention and loss policy before selecting a transport.

### Solved practice

**Two thousand clients poll every five seconds. What average traffic and detection delay result?**

Hint — Assume uniformly distributed updates and phases.

**Solution**  About 400 requests/s and 2.5 seconds average wait before network time. Synchronized clients can create bursts of 2,000 requests. Spread polls or use push where the latency budget requires it.

### Further reading

- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)
- [WHATWG / Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)

---

<a id="ch-20-43"></a>

## 20.43–47  Versioning, OpenAPI and reproducible client tests

A new API release adds an order state. The JSON remains valid, but an existing client marks every unfamiliar state complete. Compatibility includes meaning.

### What belongs in the contract?

**Syllabus**  20.43  API versioning · 20.44  API documentation · 20.45  OpenAPI and Swagger

Choose a documented version policy, for example /v1 in the path, and state compatibility, deprecation and migration dates. Removing a field, making an optional field mandatory, changing units or altering retry semantics is breaking. Adding an enum value can break exhaustive consumers. Teach clients to represent unknown state safely and query authoritative status before acting.

OpenAPI describes paths, operations, parameters, request and response schemas, security requirements and examples. Swagger tools can render, edit or exercise the description. The contract also needs prose for state transitions, retry windows, pagination and failure timing. Validate examples and use consumer contract tests as well as syntax checks.

~~~yaml
openapi: 3.1.1
info: {title: Practice orders, version: "1.0"}
paths:
  /orders/{id}:
    get:
      parameters:
        - {in: path, name: id, required: true, schema: {type: string}}
      responses:
        "200":
          description: Current order representation
          content:
            application/json:
              schema:
                type: object
                required: [id, state]
                properties:
                  id: {type: string}
                  state: {type: string}
        "404": {description: No visible order}
~~~

This is a minimal training description. A deployed service also needs its explicit authentication scheme, scopes, error schema, headers and authorization rules.

**Interview follow-up**  How do you roll out a renamed field?

Introduce the replacement while supporting the old contract, test consistency and adoption, provide migration guidance and retire the old behavior only under the announced version policy.

### How do you create a support reproduction?

**Syllabus**  20.46  Postman · 20.47  curl

In Postman, use a dedicated synthetic environment and named request collection. Define base URL, method, parameters, expected status, media type and required fields. Keep private values out of shared exports. Test success, absent objects, stale revisions, repeated keys and invalid sizes against an authorized mock. Save a sanitized example and convert it to a minimal curl command.

~~~bash
# Optional local lab only. Requires your own mock listener.
curl --silent --show-error --include --connect-timeout 1 --max-time 3 \
  -H 'Accept: application/json' http://127.0.0.1:8080/orders/101
~~~

Check HTTP status explicitly. A successful transfer can carry a 404. Record the request ID, latency and sanitized body. A local connection refusal simply means the demonstration listener is absent or refused the connection. The Python simulator below runs independently.

**Interview follow-up**  Why might Postman work while the application fails?

Compare selected environment, encoded URL, proxy, trust store, timeout, headers, token audience, redirect handling and serialized types one difference at a time.

### Quick revision

Version the business contract and test the generated request as well as the schema. Reproductions need synthetic data and explicit expectations.

### Solved practice

**An older client receives state PENDING_REVIEW and knows only OPEN, FILLED and REJECTED. What is a safe default?**

Hint — Unknown does not imply terminal.

**Solution**  Preserve the exact new value, flag unsupported state, prevent automatic resubmission and retrieve authoritative status. Add a contract test before deployment.

### Further reading

- [OpenAPI Initiative / Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)
- [Postman / Sending API requests](https://learning.postman.com/docs/sending-requests/requests/)
- [curl / Command options](https://curl.se/docs/manpage.html)

---

<a id="ch-20-48"></a>

## 20.48–50  Python integration, failures and monitoring

A service that returns 200 with the wrong order ID is unsafe even when its latency chart looks excellent. Verify the response against the request.

### What should a Python client validate?

**Syllabus**  20.48  Python API integration

Keep base address and transport configuration under application control. Encode path IDs, pass an explicit timeout and accept only the expected media and schema. Inject the transport so tests can simulate HTTP errors and late responses without live requests. This sample expects a requests-compatible Session with trusted configuration. It is a read-only adapter for a fictional local mock.

~~~python
from urllib.parse import quote
def fetch_order(session,order_id):
    if not isinstance(order_id,str) or not order_id.isascii() or not order_id.isdigit():
        raise ValueError("expected digits")
    url = "http://127.0.0.1:8080/orders/" + quote(order_id,safe="")
    with session.get(url,headers={"Accept":"application/json"},
                     timeout=(1,3),allow_redirects=False) as r:
        if r.status_code != 200:
            raise RuntimeError(f"status {r.status_code}")
        if r.headers.get("Content-Type","").split(";")[0].strip().lower() != "application/json":
            raise ValueError("unexpected media type")
        obj = r.json()
        if not isinstance(obj,dict) or obj.get("id")!=order_id:
            raise ValueError("wrong order")
        if obj.get("state") not in ("OPEN","PARTIAL","FILLED","REJECTED","CANCELED"):
            raise ValueError("unknown state")
        return obj
~~~

The tuple specifies connect and read timeouts in this interface. It is not a whole-request deadline. A real implementation needs protected HTTPS, an authorization provider, bounded response size, an explicit total time budget and richer error mapping.

**Interview follow-up**  Why inject a session rather than create a new client per call?

It enables deterministic tests, centralized trust settings and connection reuse. Scope clients to compatible credentials and lifecycle.

### Which errors and metrics should be kept separate?

**Syllabus**  20.49  API error handling · 20.50  API monitoring

Classify DNS, connection, TLS, write, read timeout, HTTP status, decoding, schema and business rejection failures. Map each to a retry policy and safe client message. Log method, route template, elapsed time, upstream request reference, attempt and status without credentials or sensitive bodies. Use low-cardinality metric labels. Put request IDs in protected logs or traces.

Monitor rate, error ratio, tail latency, saturation, throttling, retry amplification, outstanding unknown outcomes and time to terminal acknowledgement. Track HTTP success separately from business success. A fast 202 with an hour-old queue can meet the front-end metric while missing the desk deadline.

**Interview follow-up**  How would you calculate a meaningful success rate?

Define the denominator, for example unique valid requests due for resolution. Count each once and report known rejections, unknowns and late outcomes separately from transport attempts.

### Quick revision

Validate identity and semantics. Measure both network exchanges and eventual business outcomes.

### Solved practice

**100 unique requests produce 120 HTTP attempts, 95 confirmed outcomes and five still unknown. What should appear on the dashboard?**

Hint — Choose denominators before calculating.

**Solution**  Resolution is 95%, unknowns 5% and attempts per request 1.2. HTTP success and proportion filled require additional data. Never report 120 distinct orders.

### Further reading

- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [IETF / Problem details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [Python / Library reference](https://docs.python.org/3/library/)

---

<a id="ch-20-51"></a>

## 20.51–54  REST, FIX, WebSocket, SOAP and gRPC

A trading platform can use several interfaces because business vocabulary, delivery behavior and service invocation are separate design choices.

### Which responsibilities do FIX and WebSocket take away from a REST client?

**Syllabus**  20.51  REST versus FIX · 20.52  REST versus WebSocket

A classic FIX session defines directional sequencing, heartbeats and recovery conventions together with standard business messages and agreed profiles. A REST-style order API often relies on explicit client keys, resource versions and status queries. Neither supplies automatic exactly-once business processing. FIX integrations also need economic deduplication, corrections and independent reconciliation.

WebSocket provides a persistent two-way message channel. A subscription service built on it must define replay, auth renewal, sequence gaps and slow-client policy. REST works well for bounded requests, configuration, history and snapshots. A WebSocket can deliver incremental changes between snapshots. Session continuity is a separate application contract.

**Interview follow-up**  Would replacing FIX with WebSocket alone retain order recovery?

No. The new service must define durable identities, states, replay, reject behavior, gap handling and reconciliation equivalent to its requirements.

### When would SOAP or gRPC be appropriate?

**Syllabus**  20.53  REST versus SOAP · 20.54  gRPC overview

SOAP defines an XML message envelope with headers, body and fault model. Enterprise integrations often use WSDL for service definitions and specific policy extensions. It can fit existing contract-heavy back-office workflows. REST emphasizes resources and HTTP semantics and is not limited to JSON.

gRPC commonly defines typed services and messages with Protocol Buffers and generated stubs. Unary, server-streaming, client-streaming and bidirectional calls support different interactions. Standard deployments typically use HTTP/2, deadlines and status codes. Coordinate schema evolution, cancellation, proxy support and retries. A deadline can expire after the server applied the effect.

| Need | Candidate | Extra responsibility |
|---|---|---|
| Broker execution and replay | FIX profile | Counterparty certification and trade reconciliation |
| Historical orders | REST | Stable pagination and authorization |
| Live dashboard | WebSocket or SSE | Gap recovery and bounded client queues |
| Established XML service | SOAP | Schema, policy and fault mapping |
| Typed internal risk checks | gRPC | Deadline propagation and compatibility |

**Interview follow-up**  How would you compare performance fairly?

Use equivalent payloads, concurrency, transport security, serialization, connection reuse, business checks and failure paths. Compare tail latency and correct completions under burst load.

### Quick revision

Identify what the protocol standardizes and what the application must still guarantee.

### Solved practice

**An institution offers FIX order entry and REST history. FIX disconnects after a send and history is delayed. Which source wins?**

Hint — Establish authority and freshness for each channel.

**Solution**  Use the broker’s documented recovery and order-status procedure, restore the FIX stream and compare independent records at a common cutoff. An empty delayed history page proves no absence.

### Further reading

- [FIX / Technical standards](https://fixtrading.org/standards/technical-standards/)
- [FIX Trading Community — Session layer](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX_Session_Layer_June_2020.pdf)
- [IETF / WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html)
- [gRPC / Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [W3C / SOAP messaging framework](https://www.w3.org/TR/soap12-part1/)

---

<a id="ch-20-55"></a>

## 20.55–58  Order API design and a lost-response incident

A client sends 1,000 ALD shares at $25. The server commits the order, then the connection fails. Design a recovery path that cannot turn uncertainty into an accidental second order.

### What should a trading order API persist before returning success?

**Syllabus**  20.55  Trading order API design

Authenticate the caller, authorize account and instrument, validate quantity, side, currency, tick, trading phase and constraints, then reserve risk under a consistent authority. Generate a server order ID and bind the authenticated tenant, operation, client intent key and canonical economics. Commit the initial state, audit record and dispatch intent together. Return the order location and a precise state such as recorded. Publish later state through events and an authoritative lookup.

**Order states**  Recorded → Risk accepted → Dispatched → Acknowledged → Partial fills → Filled or canceled → Reconciled

Rejection can occur at several stages. A cancel request does not stop a race with fills. Preserve cumulative, remaining and canceled quantities, last event version and reason codes. Use integer or exact decimal units and times with an agreed source.

**Interview follow-up**  Why might a synchronous order response still leave execution pending?

The service can commit intent before the broker receives the order. Distinguish local receipt, venue acceptance and terminal execution in the response.

### How do concurrent submissions avoid duplicate creation?

**Syllabus**  20.56  Duplicate order prevention

Protect one durable uniqueness constraint over the authorized business scope and request key. Only the winner creates the dispatch intent. A matching replay returns the existing ID with a consistent state. A different payload under the same key returns a conflict. An exception after commit must not erase deduplication evidence. Set expiration according to the full recovery horizon. A request correlation ID can change on retry while the economic key stays the same.

The standalone order_api.py below uses a single SQLite writer, one operation per tenant and fixed synthetic inputs. It simulates the API contract entirely in memory. It does not send a trade. Production needs authenticated access, independent risk checks, downstream acknowledgement and concurrency testing against the actual data store.

**Practice file**  order_api.py

~~~python
"""Offline API contract simulation. No sockets, authentication or external trading."""
import json
import sqlite3
from contextlib import closing

def submit(db, tenant, key, order, *, lose_reply=False):
    # One connection, one writer, no nested transactions. Tenant supplied by trusted fixture.
    if not key or not tenant or not isinstance(order,dict):
        return 400, {"error":"bad envelope"}
    if (set(order)!={"symbol","side","qty","limitCents"} or
        order["symbol"]!="ALD" or order["side"] not in ("buy","sell") or
        any(type(order[k]) is not int or not 0<order[k]<10**8 for k in ("qty","limitCents"))):
        return 422, {"error":"invalid order"}
    body = json.dumps(order,sort_keys=True,separators=(",",":"))
    with db:
        db.execute("BEGIN IMMEDIATE")
        previous = db.execute("SELECT id,payload FROM intent WHERE tenant=? AND request_key=?",
                              (tenant,key)).fetchone()
        if previous:
            if previous[1]!=body:
                return 409, {"error":"key already used for a different order"}
            return 200, {"id":previous[0],"state":"recorded"}
        cur=db.execute("INSERT INTO intent(tenant,request_key,payload) VALUES(?,?,?)",
                       (tenant,key,body))
        oid=cur.lastrowid
        db.execute("INSERT INTO outbox(order_id) VALUES (?)",(oid,))
    if lose_reply:
        raise TimeoutError("reply lost after commit")
    return 201, {"id":oid,"state":"recorded"}

def lookup(db,tenant,key):
    return db.execute("SELECT id FROM intent WHERE tenant=? AND request_key=?",
                      (tenant,key)).fetchone()

def run(db):
    db.executescript("""
    CREATE TABLE intent(id INTEGER PRIMARY KEY, tenant TEXT NOT NULL,
      request_key TEXT NOT NULL,payload TEXT NOT NULL,UNIQUE(tenant,request_key));
    CREATE TABLE outbox(order_id INTEGER PRIMARY KEY REFERENCES intent(id));
    """)
    order=dict(symbol="ALD",side="buy",qty=1000,limitCents=2500)
    try:
        submit(db,"A","K1",order,lose_reply=True)
    except TimeoutError:
        found=lookup(db,"A","K1")
        print("Unknown reply, lookup found",found)
        assert found==(1,)
    replay=submit(db,"A","K1",dict(reversed(list(order.items()))))
    conflict=submit(db,"A","K1",{**order,"qty":999})
    invalid=submit(db,"A","K2",{**order,"qty":True})
    assert [r[0] for r in (replay,conflict,invalid)]==[200,409,422]
    assert lookup(db,"B","K1") is None
    for table in ("intent","outbox"):
        assert db.execute("SELECT COUNT(*) FROM "+table).fetchone()==(1,)
    print(replay,conflict,invalid)
    print("One intent, one outbox item, no exchange submission.")

if __name__=="__main__":
    with closing(sqlite3.connect(":memory:")) as c:
        c.execute("PRAGMA foreign_keys=ON")
        run(c)
~~~

**Interview follow-up**  How does the script handle a second tenant presenting the same key?

Lookups are scoped by tenant. A lookup for B cannot reveal A’s order. Real services must derive the tenant from verified identity and enforce authorization before returning any prior outcome.

### How do you resolve an unknown order after a timeout?

**Syllabus**  20.57  Unknown order status after timeout

At t=0 the client durably records K1. At 15 ms the service commits order 1 and one outbox item. At 20 ms the reply is lost. At 500 ms the client deadline expires. Mark K1 unknown, preserve risk, query the authoritative K1 lookup and compare any subsequent broker acknowledgement. If it exists, attach to that order. If absent on an eventually consistent reader, seek an authoritative answer. Follow the documented same-key retry path only when still protected.

The script returns existing ID 1 for an equivalent reordered payload, conflict 409 for 999 shares under K1, and 422 for a Boolean quantity. Both tables retain one row. These status choices are this exercise’s contract. No exchange outcome is implied.

**Interview follow-up**  What if the outbox worker already sent before crashing?

Recover its stable broker request ID, inspect session and broker records and deduplicate downstream. A single local row cannot prove a single network delivery.

### How would you give a senior incident update?

**Syllabus**  20.58  API integration troubleshooting

“Order K1 has a confirmed local record. Its response was lost and venue acceptance remains unverified. We have paused repeat submission and retained exposure. We are checking the outbound record, broker acknowledgement and independent execution feed. The next update will include confirmed filled and working quantities or an explicit unresolved status.”

Correlate request, trace, order, outbox and external identifiers. Compare queue age, proxy deadline, service commit time and downstream response. Resolve discrepancies, reconcile positions, validate new traffic through an approved check and monitor repeats. Test crash points before commit, after commit, after send and after venue response. Document the owner and residual risk.

**Interview follow-up**  What would demonstrate successful remediation?

Replay identical, concurrent and changed requests in an isolated environment. Verify one authorized intent per key, consistent status after restart, no duplicated downstream economic effect and visible recovery deadlines.

### Quick revision

An unknown order is a risk state. Preserve the original intent and prove the outcome at every boundary before allowing a new decision.

### Solved practice

**Run python3 order_api.py. Why does reordering the JSON fields return the same ID while changing quantity yields 409?**

Hint — Check the canonical representation and unique scope.

**Solution**  The simulation validates fields and sorts object keys before comparison. Field order has no meaning. Changing 1,000 to 999 changes economics under an existing key. The server retains the original record and one outbox item.

**A broker confirms a 400-share fill while the original POST is still unknown. The desk wants to send another 1,000. What do you say?**

Hint — Bound both known and potentially live exposure.

**Solution**  The 400 is a confirmed execution. Up to 600 of the original request may still be working under these assumptions. Reconcile status and obtain an authorized decision on the residual before releasing anything else.

### Further reading

- [IETF — HTTP semantics, section 9.2.2](https://datatracker.ietf.org/doc/html/rfc9110#section-9.2.2)
- [IETF / HTTP semantics and status codes](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Python / SQLite bindings](https://docs.python.org/3/library/sqlite3.html)
- [FIX Trading Community — Order state changes](https://www.fixtrading.org/wp-content/uploads/download-manager-files/FIX-Latest-as-of-EP284-Order-State-Changes.pdf)

---

<a id="incident"></a>

## Mock interview • The missing acknowledgement

Use this fictional market-open incident to rehearse one response per subject. Read only the new evidence and the prompt first. In the website, open Practice and choose Start incident interview for a scored run.

### Round 1  /  Linux and Unix

At the 09:30 New York open a client submits K17, a buy for 1,000 ALD shares with a $25 limit. The client times out after 500 ms. The gateway unit is active. New connections succeed. One thread uses 99% of a logical CPU and queue age is rising.

#### Scenario • What would you tell the desk before touching the gateway?

K17 has an unknown outcome. I would hold any automatic repeat and ask trading control to preserve the potential 1,000-share exposure. I would establish whether cancels and execution reports are affected, record the request and session IDs, compare an unaffected gateway and agree on an update deadline. An active process and listening port say little about the order. I would capture per-thread CPU, blocked tasks, queue progress, current release and the first anomalous log entries before a restart could erase evidence.

**Follow-up**  What would change your decision to keep the process running?

A defined safety limit such as loss of cancel control can require an immediate approved failover. Fence the old writer and preserve independent order status. Resource pressure alone does not establish that a second active session is safe.

### Round 2  /  Operating Systems

K17 uses partition 3. Its queue was empty at the start of a two-second burst. Input was 12,000 events/s and completion was 8,000/s. After the burst input fell to 6,000/s. Other partitions were idle. No events were dropped.

#### Scenario • Could queueing explain a 500 ms deadline failure? Estimate how long the backlog lasts.

Excess arrival was 4,000/s for two seconds, adding 8,000 events. At the end of the burst a new event behind them waits about 8,000/8,000 or one second in a FIFO model. That exceeds 500 ms. The queue as a whole drains at 2,000/s after the burst, so it takes four seconds to clear. These calculations make queueing plausible. I still need K17’s actual enqueue and dequeue times, because the particular event may have arrived before the peak.

**Follow-up**  Why not route half of this account’s events to an idle partition immediately?

The risk and state machine may depend on one serial owner. Rebalance independent keys with a fenced handoff, or prove a new partitioning invariant before moving part of a key.

### Round 3  /  Bash and Shell Scripting

A sealed, redacted application extract has four pipe-separated fields in the order request, stage, elapsed milliseconds and host. K17 appears at RECEIVED 0, COMMITTED 15, DISPATCHED 22 and RESPONSE_QUEUED 27. A reject-count job printed zero but its input filename was wrong.

#### Scenario • How would you prove what the shell report actually examined?

I would validate the exact manifest, file readability, byte and row totals and expected schema. I would use awk with a literal pipe field separator and equality on field one, count malformed rows and preserve all stages for K17. I would capture the producer’s exit status before logging. A downstream count can print zero even after an open failure. The four local stages show a response was queued, without proving a successful socket write or a broker acknowledgement. I would report the reject count as unknown until a verified rerun.

**Follow-up**  Which two exit outcomes would you keep distinct in a grep-based version?

No matching records on a readable, complete file and a failure to read the input. For GNU grep the usual statuses are 1 and 2. A read failure blocks publishing a clean report.

### Round 4  /  SQL and MySQL

The authoritative order database shows one request row for K17, one order O17 and one outbox item. Raw broker copies contain E41 for 400 shares at 2,495 cents and two identical copies of E42 for 200 at 2,500 cents. The orders table still says SENT. There are no corrections in this sample.

#### Scenario • What quantity and value can you establish from SQL, and how would you handle the stale status?

I would group by the broker’s scoped execution identity and compare quantity, order and price before keeping one economic row per matching payload. The two unique fills total 600 shares. Consideration is 400 × 2,495 plus 200 × 2,500, or 1,498,000 cents and $14,980. The average is $24.9666667 before rounding. Up to 400 shares may remain live. I would investigate the status projection’s offset and compare the actual broker record instead of rewriting the order row or joining raw reports to repeated status events.

**Follow-up**  What would a raw sum have overstated?

It would show 800 shares and $19,980. The extra 200 shares and $5,000 are a repeated delivery. Preserve both copies for the transport investigation.

### Round 5  /  Database Management Systems

The authoritative execution ledger has 600 shares for O17. A reporting replica shows 400 and the position projection still shows zero. A projection worker checkpoint advanced before its last write committed. The starting position was zero.

#### Scenario • How do you distinguish replication lag from a lost projection update?

Align account, cutoff and source position first. Verify the primary’s commit position and the replica’s applied position. If the replica catches up to 600, that explains its earlier 400. A projector that stored a later cursor before committing its effect can permanently skip work. I would pause its owner, rebuild a shadow position from the last trusted checkpoint, validate 600 shares and $14,980, then switch under controlled ownership. Commit cursor and projection atomically where possible or use idempotent event keys before advancing the cursor.

**Follow-up**  Why would an extra 600-share adjustment be unsafe?

Delayed original events may later arrive and apply again. Reconstruct a deterministic projection from canonical events and retain any authorized adjustments as separate, linked records.

### Round 6  /  MongoDB

The current desk document is revision 18. O17 records revision 17. A support query matches the venue name in one array element and enabled=true in another. The desk wants to know whether venue X was eligible when O17 routed.

#### Scenario • What evidence would let you answer the eligibility question?

I would retrieve the immutable approved document for this exact desk and revision 17, verify the instance’s loaded revision and effective time, then require both name X and enabled true on the same array element using $elemMatch. I would also check instrument, account and order-type eligibility and the decision audit record. Revision 18 cannot reconstruct an earlier decision. If revision 17 is missing, I would record an evidence gap and seek the authoritative deployment or configuration archive.

**Follow-up**  Does a majority read of the current document settle the historical question?

No. It changes the visibility guarantee for what was read. It cannot recreate an overwritten historical revision or prove which instance used it.

### Round 7  /  Python Programming

An interviewer gives you an iterator with three O17 deliveries. E41 has 400 shares at 2,495 cents. E42 has 200 at 2,500 and repeats exactly. A fourth test row reuses E42 with 201 shares.

#### Scenario • Describe a one-pass Python solution and the test that prevents silent corruption.

I would map a scoped key tuple to immutable order, quantity and price. On first occurrence I add signed units and integer cash. On an exact repeat I increment a delivery counter only. On a conflicting payload I retain evidence and fail validation before publishing totals. The three-row test expects two keys, one repeat, 600 shares and 1,498,000 cents. The fourth row must produce a conflict and no approved report. Average runtime is linear in deliveries and memory is proportional to distinct active keys.

**Follow-up**  How would you handle a file too large for this dictionary?

Partition on the stable key so every copy meets in one partition, or use external sorting or a persistent unique-key store. Align checkpoint and results and test a duplicate crossing the chunk boundary.

### Round 8  /  Python Automation

A scheduled reconciliation used a 09:29 snapshot because the 09:30 upload was incomplete. Its status says success. A newer extract has 600 confirmed O17 shares. The downstream report recipient has not confirmed delivery.

#### Scenario • How would you make the rerun both current and safe?

I would withhold a clean status, label the stale artifact and check whether it was delivered. Require the intended business date, cutoff, immutable source revision, completion marker and control totals. Rebuild from validated inputs under a new revision linked to the original run. Check exception rows and balances, stage and atomically publish only after validation. Resolve any prior external receipt by delivery key before resending or issuing a clearly identified correction. Monitor last valid business result independently of process exit.

**Follow-up**  What would your failure-injection test do?

Crash after the receiver records the artifact but before the local completion marker. The next run must discover the existing receipt, verify the same content and avoid duplicate delivery.

### Round 9  /  Computer Networking

K17’s request bytes and the gateway’s TCP ACK are visible at the client-facing capture point by 4 ms. The gateway queued the response at 27 ms. A same-host monotonic trace shows its congested response worker first wrote at 780 ms. The proxy’s client deadline was 500 ms.

#### Scenario • Where was the observed delay and what can the packet trace establish?

The measured queue-to-first-write interval is 753 ms. The first write began 280 ms after the deadline. The early TCP acknowledgement establishes receipt of request bytes at that transport endpoint. It does not establish execution or delivery of an application reply. I would correlate the same request at the proxy, verify clock domains and compare partition 3 dequeue spans with normal traffic. This supports a local response delay without claiming there were no other faults.

**Follow-up**  Why can the earlier CPU evidence and the confirmed broker fills coexist?

Outbound dispatch and client response delivery can use different work queues. A fast dispatch can create live exposure while a saturated response worker leaves the caller uncertain.

### Round 10  /  REST APIs and Integrations

The broker confirms 600 filled on O17 and 400 still working. The original K17 lookup maps to that order. The client proposes a new 1,000-share request with a fresh key. The reporting view now agrees with the two unique fills.

#### Scenario • Give a final desk update. How much could be bought if the proposed repeat also fills?

I would report 600 confirmed at $14,980 gross and 400 still working under O17. No repeat is authorized by the timeout. If both the original residual and a fresh 1,000 execute, total purchases reach 2,000, exceeding the intended 1,000 by 1,000. I would keep the original identity, communicate the remaining exposure and request an explicit desk decision on it. The response worker missed the proxy deadline. Confirm latency recovery, position agreement, reliable report delivery and a tested same-key retry policy before closing.

**Follow-up**  What would you put in the post-incident action list?

Bound response queue age, separate critical acknowledgements from bulk work, expose authoritative lookup by client key and test lost responses after commit. Track owners and acceptance evidence for projection checkpointing, config history, stale reports and duplicate suppression.
