
# Linux Processes, procfs and Namespaces

## 1. Linux Process

A process is a running instance of a program.

- Linux kernel assigns a Process ID (PID) to each process.
- A process has its own execution state and resources.
- The kernel manages process lifecycle.

Useful commands:

```bash
echo $$
ps -p $$ -o pid,ppid,comm
ps -ef
```

## 2. What is /proc?

`/proc` is a pseudo filesystem provided by the Linux kernel.

It exposes information about:

- Running processes
- CPU and memory
- Kernel information
- Kernel parameters

It is not a normal disk-based filesystem. Its information is dynamically provided by the kernel.

## 3. Process Information in /proc

Each running process has a directory named after its PID.

Example:

```text
/proc/
  1/
  500/
  720/
  cpuinfo
  meminfo
  sys/
```

Useful paths:

| Path | Information |
|---|---|
| /proc/PID/status | Process status |
| /proc/PID/cmdline | Process command line |
| /proc/PID/comm | Process name |
| /proc/PID/ns/ | Process namespaces |
| /proc/self | Current accessing process |

## 4. Understanding $$

In Bash, `$$` represents the PID of the current shell.

```bash
echo $$
```

To inspect the current process:

```bash
ps -p $$ -o pid,ppid,comm
```

To inspect its proc directory:

```bash
ls -l /proc/$$/
```

## 5. Linux Namespaces

Namespaces provide isolation of selected system resources.

Types:

| Namespace | Isolation |
|---|---|
| MNT | Mount points |
| PID | Process IDs |
| NET | Network stack |
| IPC | Inter-process communication |
| UTS | Hostname |
| USER | User and group IDs |
| CGROUP | Cgroup hierarchy view |
| TIME | System clocks |

## 6. Inspecting Namespaces

```bash
ls -l /proc/$$/ns
lsns -p $$
```

To inspect a specific namespace:

```bash
readlink /proc/$$/ns/pid
readlink /proc/$$/ns/net
readlink /proc/$$/ns/mnt
```

Namespace links show namespace type and inode identifier.

Processes with the same inode identifier for the same namespace type share that namespace.

## 7. Kubernetes Relevance

- Containers use Linux namespaces for isolation.
- PID namespaces provide isolated process ID views.
- Network namespaces provide isolated networking stacks.
- Mount namespaces provide isolated filesystem mount views.
- Container runtimes configure namespaces for containers.
- Containers in a Pod share the Pod network namespace.

## 8. Practical Learning Checklist

- [ ] Understand Linux processes and PIDs
- [ ] Understand pseudo filesystem /proc
- [ ] Inspect current shell PID
- [ ] Explore /proc/PID directory
- [ ] Inspect Linux namespace references
- [ ] Understand namespace isolation
- [ ] Connect namespaces to Kubernetes containers

## References

- Linux procfs documentation:
  https://docs.kernel.org/filesystems/proc.html

- Linux namespaces:
  https://man7.org/linux/man-pages/man7/namespaces.7.html

- Kubernetes Pods:
  https://kubernetes.io/docs/concepts/workloads/pods/
