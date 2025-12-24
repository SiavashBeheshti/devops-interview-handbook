# Linux

## DevOps Engineer

#### Q: What’s the difference between a process and a thread?

**Answer:**
- A **process** has its own address space; a **thread** shares the process address space.
- Threads are lighter-weight; context switching can be cheaper.
- Failures: one thread crash may bring down the whole process, while separate processes isolate better.

**Follow-ups:**
- How do you see threads per process on Linux?
- Why might you prefer multiple processes over threads for isolation?

#### Q: How do you investigate “disk is full” on a Linux server?

**Answer:**
- Check filesystem usage: `df -h` (and inode usage: `df -i`).
- Identify large directories/files: `du -xh --max-depth=1 /path | sort -h` and `find` for big files.
- Common culprits: logs, container layers, package caches, runaway temp files, deleted-but-open files.
- Check deleted-but-open: `lsof +L1` (files removed from FS but still held by a process).

**Follow-ups:**
- What’s the difference between “no space left” due to blocks vs inodes?
- How do you safely clean logs without breaking services?

#### Q: Explain Linux file permissions and how `umask` works.

**Answer:**
- Permissions: user/group/other with read/write/execute bits; directories need execute to traverse.
- `umask` subtracts permissions from the default (often 666 for files, 777 for dirs).
- Example: `umask 022` → files 644, dirs 755.

**Follow-ups:**
- Why does execute mean “traverse” on directories?
- What does the sticky bit do on `/tmp`?

#### Q: What are soft and hard links?

**Answer:**
- Hard link: another directory entry pointing to the same inode; cannot cross filesystems; generally not for directories.
- Soft (symlink): points to a path; can cross filesystems; breaks if target path is removed/changed.
- `ls -li` shows inode and link count; removing the original name doesn’t delete the inode until link count is 0 and no open handles.

**Follow-ups:**
- When would you use a symlink vs hard link?
- What happens to a symlink if the target is replaced?

#### Q: How do you debug high CPU usage?

**Answer:**
- Start wide: `top`/`htop` to identify process, CPU%, load average.
- Confirm with `pidstat -p <pid> 1`, `ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu | head`.
- If needed: `perf top`/`perf record`, language profilers, and check for runaway loops or excessive GC.
- Consider **iowait** and run queue: high load can mean waiting, not just CPU.

**Follow-ups:**
- What does load average actually measure?
- How do you distinguish CPU-bound vs I/O-bound?

#### Q: How do you debug high memory usage / OOM kills?

**Answer:**
- Inspect memory: `free -m`, `vmstat 1`, `/proc/meminfo`.
- Identify offenders: `ps aux --sort=-%mem | head`, `smem` if available.
- Check kernel logs for OOM: `dmesg -T | grep -i oom` or `journalctl -k`.
- Understand caches: Linux uses free memory for page cache; “available” is better than “free”.

**Follow-ups:**
- What’s the difference between RSS and VSZ?
- How does swap affect latency and OOM behavior?

#### Q: What is systemd, and how do you debug a failing service?

**Answer:**
- systemd manages units (services, timers, sockets) and dependencies.
- Check status/logs: `systemctl status <unit>`, `journalctl -u <unit> -n 200 --no-pager`.
- Validate unit file: `systemd-analyze verify <unitfile>`; check environment, permissions, working directory, and exit codes.

**Follow-ups:**
- When would you use a systemd timer instead of cron?
- What’s the difference between `Restart=on-failure` vs `always`?

#### Q: What’s the difference between `cron` and `at`?

**Answer:**
- `cron` schedules **recurring** jobs; `at` schedules **one-time** jobs.
- Operationally, systemd timers can replace many cron use cases with richer dependency control.

**Follow-ups:**
- How do you ensure scheduled jobs have the right PATH/environment?

## Senior DevOps Engineer

#### Q: Explain cgroups and namespaces. Why do containers work?

**Answer:**
- **Namespaces** isolate “views” of system resources (PID, mount, network, user, UTS, IPC).
- **cgroups** limit and account resources (CPU, memory, IO, pids).
- Containers are “processes with isolation + limits” plus a filesystem layout (layers) and runtime tooling.

**Follow-ups:**
- What happens during an OOM inside a cgroup vs on the host?
- How do user namespaces improve security?

#### Q: How would you harden a Linux host for production workloads?

**Answer:**
- Baseline: minimal packages, automatic security updates, secure SSH (no password, disable root, MFA/SSO if possible).
- Kernel/network hardening: sysctl baseline (rp_filter, redirects off), firewall (nftables/iptables), disable unused modules.
- Least privilege: service users, sudo policy, file permissions, secrets hygiene.
- Observability: audit logs, OS metrics, integrity checks; ensure time sync.

**Follow-ups:**
- What’s your opinion on SELinux/AppArmor in 2025?
- How do you manage kernel upgrades with minimal disruption?

#### Q: What is `nice`/`ionice`, and when would you use them?

**Answer:**
- `nice` adjusts CPU scheduling priority; `ionice` adjusts I/O scheduling class/priority.
- Useful to prevent batch jobs from starving latency-sensitive services.
- Not a substitute for proper capacity planning or cgroup isolation.

**Follow-ups:**
- How do you enforce resource limits consistently (not manually)?

#### Q: How do you approach troubleshooting intermittent production issues on Linux?

**Answer:**
- Form a hypothesis from symptoms; add temporary high-signal telemetry (logs/metrics/traces) with guardrails.
- Capture state during incidents: `sar`, `pidstat`, `ss`, `lsof`, core dumps, profiling snapshots.
- Reduce scope: isolate deployments, correlate to changes, compare to healthy hosts, reproduce in staging if possible.

**Follow-ups:**
- What data do you wish you always had when an incident starts?
- How do you avoid “debugging by reboot” culture?

#### Q: Describe the Linux networking path for an incoming TCP request at a high level.

**Answer:**
- Packet enters NIC → kernel (iptables/nftables, conntrack) → socket lookup → accept queue → userspace accept/read.
- Performance can be affected by backlog sizing, SYN cookies, conntrack, and per-CPU scaling.

**Follow-ups:**
- What metrics would you watch for packet drops / accept queue overflow?


