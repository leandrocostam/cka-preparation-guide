
# Kubernetes Lab Setup

## Objective
Build a local Kubernetes learning environment using Ubuntu Server and Multipass.

## Host Machine

| Component | Configuration |
|---|---|
| OS | Windows 11 |
| CPU | AMD Ryzen 5 3500U |
| CPU Cores | 4 |
| Logical Processors | 8 |
| RAM | 8 GB |
| Virtualization | Enabled |

## Virtualization Environment

| Component | Configuration |
|---|---|
| VM Manager | Multipass |
| Multipass Version | 1.17.2 |
| Virtualization Backend | HCS |
| VM Name | k8s-lab |
| Operating System | Ubuntu Server 24.04.5 LTS |
| vCPU | 2 |
| Memory | 3 GB |
| Disk | 35 GB |
| Network | Multipass managed network |

## VM Information

- Initial VM IP: 10.97.0.47
- VM Status: Running
- Disk usage: 1.9 GiB / 33.8 GiB
- Memory usage: Approximately 360 MiB

Note: VM IP can change after restarting.

## VM Management Commands

### Create VM

```powershell
multipass launch 24.04 --name k8s-lab --cpus 2 --memory 3G --disk 35G
```

### List VMs

```powershell
multipass list
```

### View VM details

```powershell
multipass info k8s-lab
```

### Login to Ubuntu

```powershell
multipass shell k8s-lab
```

### Stop VM

```powershell
multipass stop k8s-lab
```

### Start VM

```powershell
multipass start k8s-lab
```

## Setup Progress

- [x] Install Multipass
- [x] Configure HCS backend
- [x] Create Ubuntu VM
- [x] Verify VM resources
- [ ] Login to Ubuntu
- [ ] Update Ubuntu packages
- [ ] Verify network connectivity
- [ ] Install Kubernetes prerequisites
- [ ] Install Kubernetes using kubeadm

## Learning Notes

Document commands, configurations, errors and troubleshooting steps here.

## Next

When kubeadm is installed and `kubectl get nodes` shows the node Ready, continue with the [study workflow](../docs/study-workflow.md). Linux practice for this VM is in [linux-fund](../linux-fund/README.md).
