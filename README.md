![Check Kubernetes documentation links](https://github.com/KarthikHDB657/cka-preparation-guide/actions/workflows/k8s-docs-link-check.yml/badge.svg)

# Certified Kubernetes Administrator (CKA) — V1.35

This repository is a study path for the [CKA exam](https://www.cncf.io/certification/cka/), built around the [exam curriculum 1.35](https://github.com/cncf/curriculum/blob/008b73c0ac99d04abf0d95bf7803fc5d147da54a/CKA_Curriculum_v1.35.pdf). Each domain has the official documentation links and hands-on exercises.

The exam is 120 minutes of hands-on tasks. Kubernetes documentation is allowed. Your own notes are not. Skip a stuck question and come back to it. Exam cost is $445 and includes one free retake.

There is no application to build. Read the workflow, then run the exercises on the lab cluster.

## Study workflow

Follow [docs/study-workflow.md](docs/study-workflow.md). Order matters: the cluster and Linux notes come first, troubleshooting comes last.

| Order | Domain | Weight | Exercises |
|---|---|---|---|
| 0 | [Lab setup](00-lab-setup/README.md) | — | Multipass VM `k8s-lab` |
| 1 | [Linux for Kubernetes](linux-fund/linux-for-k8s.md) | — | Paths, processes, `/proc` |
| 2 | [Cluster Architecture, Installation & Configuration](docs/01-cluster-architecture.md) | 25% | 6 |
| 3 | [Workloads & Scheduling](docs/02-workloads-and-scheduling.md) | 15% | 5 |
| 4 | [Services & Networking](docs/03-services-and-networking.md) | 20% | 5 |
| 5 | [Storage](docs/04-storage.md) | 10% | 3 |
| 6 | [Troubleshooting](docs/05-troubleshooting.md) | 30% | 5 |

Speed drills used in every domain: [docs/kubectl-ninja.md](docs/kubectl-ninja.md).

Deeper control-plane notes already in this repo: [kube-apiserver](02-kubernetes-architecture/01-cluster-overview.md).

## How to practice

Exercises assume a working cluster. Finish the unchecked steps in [00-lab-setup/README.md](00-lab-setup/README.md) first (package updates, prerequisites, kubeadm).

```powershell
multipass shell k8s-lab
```

Inside the VM:

```bash
kubectl create namespace cka-practice
```

Then open one domain doc and do the exercises in order. Each one has a goal, commands, a verify step, and cleanup. Cluster-scoped objects (PersistentVolumes, CRDs, node labels) are deleted in the exercise that created them. Everything else lives in `cka-practice`.

```bash
kubectl delete namespace cka-practice
```

## Courses and extra practice

- [Free CKA Self-Study Course - RX-M](https://rx-m.com/cka-online-training/)
- [Certified Kubernetes Administrator (CKA) video course - Pluralsight](https://www.pluralsight.com/paths/certified-kubernetes-administrator)
- [Kubernetes Fundamentals (LFS258) video course - Linux Foundation](https://training.linuxfoundation.org/training/kubernetes-fundamentals/)
- [Certified Kubernetes Administrator (CKA) 5-day live Boot Camp - RX-M](https://rx-m.com/training/certified-kubernetes-administrator-cka-boot-camp/)
- [Certified Kubernetes Administrator (CKA) 1-day Exam Prep - RX-M](https://rx-m.com/training/certified-kubernetes-administrator-cka-exam-prep/)
- [Certified Kubernetes Administrator (CKA) video course - Udemy](https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/)

Simulators and a full install lab:

- [Killer.sh - CKA Simulator](https://killer.sh/cka)
- [KillerCoda - CKA Simulator](https://killercoda.com/cka)
- [Kubernetes the Hard Way by Kelsey Hightower](https://github.com/kelseyhightower/kubernetes-the-hard-way)

## Other guides

- [Certified Kubernetes Security Specialist (CKS) - Preparation Guide](https://github.com/leandrocostam/cks-preparation-guide)

## Tips

- [How to pass the Certified Kubernetes Administrator (CKA) exam on the first attempt](https://medium.com/devopslinks/how-to-pass-certified-kubernetes-administrator-cka-exam-on-first-attempt-36c0ceb4c9e)
- [Everything you need to know about Kubernetes certification CNCF webinar](https://youtu.be/vFvelHoxeP0)

Pull requests are welcome when a link is stale or an exercise no longer matches the curriculum. The link check in [`.github/workflows/k8s-docs-link-check.yml`](.github/workflows/k8s-docs-link-check.yml) runs on pull requests.
