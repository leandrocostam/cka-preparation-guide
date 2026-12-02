# Linux Fundamentals for Kubernetes Administrators

## 1. Objective

Understand essential Linux concepts required for Kubernetes administration, kubeadm cluster setup and troubleshooting.

Our focus is not generic Linux commands. We focus on how Linux works underneath Kubernetes nodes and containers.

## 2. Linux and Ubuntu

- Linux is an operating system kernel.
- Ubuntu is a Linux distribution that uses the Linux kernel.
- Kubernetes nodes commonly use Linux to run container workloads.
- Linux knowledge is important for understanding processes, networking, storage, resource management and container isolation.

## 3. Linux Filesystem Hierarchy

Linux has a single directory tree that starts at `/`, called the root directory.

| Directory | Purpose | Kubernetes relevance |
|---|---|---|
| `/` | Root of the filesystem | Starting point |
| `/bin` | Essential commands | Linux utilities |
| `/sbin` | System administration commands | Node administration |
| `/etc` | Configuration files | `/etc/kubernetes`, `/etc/cni/net.d` |
| `/var` | Frequently changing data | Logs and application state |
| `/var/log` | System and application logs | Pod and service troubleshooting |
| `/var/lib` | Persistent application state | kubelet and container runtime data |
| `/usr` | Applications, binaries and libraries | Executables |
| `/home` | Normal users' home directories | User files |
| `/root` | Root user's home directory | Root user files |
| `/proc` | Process and kernel information | Process and PID inspection |
| `/sys` | Kernel and hardware interfaces | `/sys/fs/cgroup` |
| `/dev` | Device files | Disks and device access |
| `/run` | Runtime information | Runtime sockets and PID files |
| `/tmp` | Temporary files | Temporary application data |
| `/boot` | Kernel and bootloader files | System boot |
| `/mnt` | Mount point for filesystems | Manual mounts |
| `/opt` | Optional third-party software | Additional tools |

Note: On Ubuntu, `/bin`, `/sbin` and `/lib` are commonly symbolic links to their corresponding `/usr` locations.

### Important Kubernetes paths

```text
/etc/kubernetes/       # Kubernetes configuration
/var/lib/kubelet/      # Kubelet state and data
/var/lib/containerd/   # Container runtime data
/var/log/pods/         # Pod logs
/etc/cni/net.d/        # CNI configuration
/sys/fs/cgroup/        # Cgroup hierarchy
```

The exact directories present depend on installed components and configuration.

## 4. Linux Processes and PID

A process is a running instance of a program.

- The Linux kernel assigns a Process ID (PID) to each process.
- Processes have execution states and consume resources.
- The kernel manages process creation, execution and termination.

Useful commands:

```bash
# Current shell PID
echo $$

# Inspect current shell process
ps -p $$ -o pid,ppid,comm

# List processes
ps -ef

# Find a process by name
pgrep -a nginx
```

### Process signals

| Signal | Number | Purpose |
|---|---:|---|
| SIGTERM | 15 | Request graceful termination |
| SIGKILL | 9 | Forcefully terminate a process |

Examples:

```bash
kill -15 <PID>
kill -9 <PID>
```

Prefer SIGTERM first because it allows the process to shut down gracefully. Use SIGKILL only when necessary.

Kubernetes relevance:
- Troubleshooting kubelet and containerd processes.
- Understanding container process lifecycle.
- Investigating processes consuming CPU and memory.

## 5. Understanding `/proc`

`/proc` is a pseudo filesystem exposed by the Linux kernel.

It does not behave like a normal disk-based filesystem. It provides dynamically generated information about processes and the kernel.

Examples:

```text
/proc/cpuinfo
/proc/meminfo
/proc/1234/status
/proc/1234/cmdline
/proc/1234/ns/
```

Each running process has a directory named after its PID.

### Understanding `$$`

In Bash, `$$` represents the PID of the current shell.

```bash
echo $$
ps -p $$ -o pid,ppid,comm
ls -l /proc/$$/
```

`/proc/$$/ns/` exposes references to the namespaces associated with the current process.

```bash
ls -l /proc/$$/ns
```

The namespace objects are managed by the kernel. They are not physically stored inside `/proc`.

## 6. Linux Namespaces

Namespaces provide isolation of selected system resources.

| Namespace | What it isolates |
|---|---|
| MNT | Mount points and filesystem view |
| PID | Process ID view |
| NET | Network stack |
| IPC | Inter-process communication |
| UTS | Hostname and domain name |
| USER | User and group IDs |
| CGROUP | Cgroup hierarchy view |
| TIME | System clocks |

Inspect namespaces:

```bash
ls -l /proc/$$/ns
lsns -p $$
```

Inspect individual namespaces:

```bash
readlink /proc/$$/ns/pid
readlink /proc/$$/ns/net
readlink /proc/$$/ns/mnt
```

### Kubernetes relevance

- Containers use Linux namespaces for isolation.
- PID namespaces isolate process ID views.
- Network namespaces isolate network stacks.
- Mount namespaces isolate filesystem mount views.
- Containers in a Pod share the Pod network namespace.
- PID namespace sharing within a Pod is configurable.

Important distinction:

Linux namespaces are kernel-level isolation mechanisms.

Kubernetes API Namespaces such as `dev`, `test` and `prod` are a separate Kubernetes resource.

## 7. cgroups

Linux Control Groups (cgroups) manage and restrict resources used by processes.

Examples:
- CPU usage
- Memory usage
- Process resource accounting

Kubernetes uses cgroups to enforce container resource requests and limits through the container runtime and kubelet.

Inspect cgroup filesystem:

```bash
stat -fc %T /sys/fs/cgroup
cat /proc/cgroups
```

Typical output of the first command:
- `cgroup2fs` indicates cgroup v2.
- `tmpfs` can indicate a v1 or hybrid layout and needs further inspection.

## 8. Swap

Swap is disk space used by Linux as an extension to physical memory.

Kubernetes kubelet traditionally expects swap to be disabled by default. Configured swap support is available in newer Kubernetes versions, but our initial kubeadm lab will use the conventional no-swap configuration.

Useful commands:

```bash
swapon --show
free -h
sudo swapoff -a
```

Important: Understand the current swap configuration before changing it. `swapoff -a` disables active swap devices for the current session; persistent configuration also needs to be checked.

## 9. Absolute Paths, Relative Paths and Links

### Absolute path

A path that starts from the root directory `/`.

Example:

```text
/usr/sbin/nginx
/etc/nginx/nginx.conf
```

### Relative path

A path specified relative to the current working directory.

Example:

```text
./config/nginx.conf
../logs/
```

### Symbolic link

A link that points to another file or directory through a path.

```bash
ln -s original.txt shortcut.txt
ls -l shortcut.txt
```

If the target is deleted or moved, the symbolic link may become broken.

### Hard link

An additional directory entry pointing to the same inode as the original file.

```bash
ln original.txt hardlink.txt
ls -li original.txt hardlink.txt
```

Both names reference the same underlying file data.

Hard links generally cannot cross filesystems and are normally not created for directories.

## 10. Understanding Application Installation — Nginx Example

When Nginx is installed using Ubuntu's package manager:

```bash
sudo apt update
sudo apt install nginx
```

Different files are placed in different locations based on package conventions.

| Path | Purpose |
|---|---|
| `/usr/sbin/nginx` | Nginx executable |
| `/etc/nginx/` | Nginx configuration |
| `/var/log/nginx/` | Nginx log files |
| `/var/www/html/` | Default website content |
| `/usr/lib/systemd/system/` | Packaged service unit files, depending on package version |

Find the executable:

```bash
command -v nginx
```

Inspect files installed by the package:

```bash
dpkg -L nginx
```

Run Nginx in foreground mode:

```bash
nginx -g 'daemon off;'
```

The shell finds the executable through its `PATH` environment variable. Nginx then reads its configuration and starts in foreground mode because of `daemon off;`.

`/etc/resolv.conf` is system DNS resolver configuration. It does not belong to Nginx.

## 11. Key Kubernetes Learning Connections

| Linux concept | Kubernetes application |
|---|---|
| Process and PID | kubelet and container process troubleshooting |
| SIGTERM and SIGKILL | Graceful and forced process termination |
| `/proc` | Process and kernel inspection |
| Namespaces | Container isolation |
| cgroups | CPU and memory resource control |
| `/etc` | Kubernetes and service configuration |
| `/var/log` | Logs and troubleshooting |
| `/var/lib` | Runtime and kubelet state |
| `/sys/fs/cgroup` | Resource control hierarchy |
| Swap | kubelet memory management |
| Linux networking | Node and Pod communication |

## 12. Practical Commands Reference

```bash
# System and process information
uname -r
echo $$
ps -ef
pgrep -a nginx

# Filesystem
ls -la /
df -hT
findmnt /proc

# Process information
cat /proc/$$/status
ls -l /proc/$$/ns

# Namespace information
lsns -p $$
readlink /proc/$$/ns/net

# Resources and cgroups
nproc
free -h
cat /proc/cgroups
stat -fc %T /sys/fs/cgroup

# Network basics
ip addr
ip route
ss -tulpn

# Swap
swapon --show
```

## 13. Learning Progress

- [ ] Understand Linux filesystem hierarchy.
- [ ] Understand absolute and relative paths.
- [ ] Understand hard links and symbolic links.
- [ ] Understand Linux processes and PIDs.
- [ ] Understand SIGTERM and SIGKILL.
- [ ] Understand `/proc`.
- [ ] Understand Linux namespaces.
- [ ] Understand cgroups and resource controls.
- [ ] Understand swap and kubelet requirements.
- [ ] Connect Linux concepts to Kubernetes administration.

## 14. Official References

- Linux filesystem hierarchy: https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html
- Linux proc filesystem: https://docs.kernel.org/filesystems/proc.html
- Linux namespaces: https://man7.org/linux/man-pages/man7/namespaces.7.html
- Linux cgroups: https://docs.kernel.org/admin-guide/cgroup-v2.html
- Kubernetes cgroup v2: https://kubernetes.io/docs/concepts/architecture/cgroups/
- Kubernetes Pods: https://kubernetes.io/docs/concepts/workloads/pods/
- kubeadm installation: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
