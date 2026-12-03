
# Linux Fundamentals for Kubernetes

## Objective
Understand the Linux operating system and essential commands required for Kubernetes administration and troubleshooting.

## Lab Environment
- OS: Ubuntu Server 24.04.5 LTS
- VM: k8s-lab
- VM Manager: Multipass

## 1. Linux and Ubuntu
- Linux is an operating system kernel.
- Ubuntu is a Linux distribution.
- Kubernetes nodes use Linux capabilities to manage containers, processes and resources.

## 2. System Information

| Command | Purpose |
|---|---|
| whoami | Displays current user |
| hostname | Displays machine hostname |
| pwd | Displays current directory |
| uname -r | Displays Linux kernel version |
| cat /etc/os-release | Displays OS information |

## 3. Filesystem Navigation

| Command | Purpose |
|---|---|
| ls -la | Lists files including hidden files |
| cd | Changes directory |
| pwd | Shows current directory |
| cd ~ | Moves to user's home directory |

Important Linux paths:
- / : Root directory
- /home : User home directories
- /etc : System configuration
- /var : Variable application and system data
- /proc : Process and kernel information

## 4. Resource Inspection

| Command | Purpose |
|---|---|
| nproc | Displays available CPU count |
| free -h | Displays memory usage |
| df -h / | Displays root filesystem disk usage |
| ps -ef | Lists running processes |

## 5. Kubernetes Relevance

- Linux processes help us understand container execution.
- CPU and memory inspection helps troubleshoot resource issues.
- Disk inspection helps identify storage capacity problems.
- Linux filesystem knowledge helps troubleshoot application and system configuration.

## Learning Progress

- [ ] Understand Linux vs Ubuntu
- [ ] Practice system information commands
- [ ] Practice filesystem navigation
- [ ] Inspect CPU, memory and disk
- [ ] Understand running processes

## Practical Notes

Add command outputs, observations and troubleshooting examples here.

## Next

The longer notes are [linux-for-k8s.md](linux-for-k8s.md) and [extralearning.md](extralearning.md). After that, start the CKA domains in the [study workflow](../docs/study-workflow.md).
