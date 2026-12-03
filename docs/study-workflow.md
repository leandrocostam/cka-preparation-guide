# CKA study workflow

Use this order. Later domains depend on pods, Services, and a working cluster. Troubleshooting is last because every exercise there breaks something you already know how to build.

Exam weighting is from the [CKA Curriculum 1.35](https://github.com/cncf/curriculum/blob/008b73c0ac99d04abf0d95bf7803fc5d147da54a/CKA_Curriculum_v1.35.pdf). Time below is practice time, not the 120-minute exam.

| Order | Topic | Exam weight | Guide | Practice |
|---|---|---|---|---|
| 0 | Lab | — | [Lab setup](../00-lab-setup/README.md) | Finish the checklist through kubeadm |
| 1 | Linux on the node | — | [Linux for Kubernetes](../linux-fund/linux-for-k8s.md) | Command checklist in [linux-fund](../linux-fund/README.md) |
| 2 | Cluster Architecture, Installation & Configuration | 25% | [Domain guide](01-cluster-architecture.md) | 6 exercises |
| 3 | Workloads & Scheduling | 15% | [Domain guide](02-workloads-and-scheduling.md) | 5 exercises |
| 4 | Services & Networking | 20% | [Domain guide](03-services-and-networking.md) | 5 exercises |
| 5 | Storage | 10% | [Domain guide](04-storage.md) | 3 exercises |
| 6 | Troubleshooting | 30% | [Domain guide](05-troubleshooting.md) | 5 exercises |

Keep [kubectl speed drills](kubectl-ninja.md) open the whole time. The exam allows the Kubernetes docs. Practice finding a page, not memorizing it.

## Before the domain exercises

Run these inside the `k8s-lab` VM, or any cluster you can throw away.

```bash
kubectl cluster-info
kubectl get nodes
kubectl create namespace cka-practice
```

Every exercise uses `-n cka-practice` unless it says the object is cluster-scoped (nodes, PersistentVolumes, CRDs, StorageClasses).

When a domain is finished:

```bash
kubectl delete namespace cka-practice
kubectl create namespace cka-practice
```

Cluster-scoped objects are deleted in the exercise that created them.

## How to run one exercise

1. Read the objective and open the linked Kubernetes doc once, so you know where it lives.
2. Do the steps yourself. Prefer `kubectl ... --dry-run=client -o yaml` and a heredoc over copying a manifest blindly. See [kubectl speed drills](kubectl-ninja.md).
3. Run the **Verify** commands. The expected result is under the command.
4. Run **Cleanup** before the next exercise.
5. If you get stuck for more than 10 minutes, write the symptom in the lab notes and move on. That is the same rule as exam day.

## Suggested calendar

| Day | Work |
|---|---|
| 1 | Lab setup and Linux paths (`/etc/kubernetes`, `/var/lib/kubelet`, `/var/log/pods`) |
| 2 | Cluster architecture exercises 1–3 (inspect, RBAC, kubeadm runbook) |
| 3 | Cluster architecture exercises 4–6 (Kustomize, Helm, CRD) |
| 4 | Workloads exercises 1–5 |
| 5 | Services exercises 1–5 |
| 6 | Storage exercises 1–3 |
| 7 | Troubleshooting exercises 1–5, then repeat any exercise you needed the answer for |

## Exam-day rules to rehearse

- 120 minutes. Skip a stuck task and return to it.
- Docs at kubernetes.io are allowed. Your own notes are not.
- Use the exam notebook for question number, what you changed, and what is left.
- Generate YAML with `--dry-run=client -o yaml` instead of writing manifests from memory.
