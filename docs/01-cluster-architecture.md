# Cluster Architecture, Installation & Configuration (25%)

Control plane, kubeadm, RBAC, Helm, Kustomize, extension interfaces, and CRDs.

Local notes on the API server: [cluster overview](../02-kubernetes-architecture/01-cluster-overview.md).

Lab prerequisite: [00-lab-setup](../00-lab-setup/README.md). Exercises assume `kubectl` talks to a cluster and the namespace `cka-practice` exists ([workflow](study-workflow.md)).

## Objectives

### Manage role based access control (RBAC)

- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

### Prepare infrastructure and install a cluster with kubeadm

- [Getting started](https://kubernetes.io/docs/setup/)
- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

### Manage the cluster lifecycle and a highly available control plane

- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Creating Highly Available clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)

### Install cluster components with Helm and Kustomize

- [Managing Resources](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/)
- [Manage Kubernetes Objects](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/)
- [Helm Cheat Sheet](https://helm.sh/docs/intro/CheatSheet)

### Extension interfaces (CNI, CSI, CRI)

- [Compute, Storage, and Networking Extensions](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/)
- [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Cluster Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)

### CRDs and operators

- [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Operators](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)

## Commands used across this domain

```bash
kubectl cluster-info
kubectl cluster-info dump
kubectl get nodes
kubectl top node
kubectl get pods -o wide --all-namespaces
kubectl get svc -o wide --all-namespaces
```

`kubectl top` needs metrics-server. If it errors, that fact matters in Troubleshooting.

## Exercises

### Exercise 1 — Inspect the control plane

**Goal.** Name the control-plane pods and confirm every API call goes through `kube-apiserver`.

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system -o wide
```

On the control-plane node (this lab: the `k8s-lab` VM):

```bash
ls /etc/kubernetes/manifests
sudo grep -E 'kube-apiserver|--etcd' /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Verify**

- `kubectl cluster-info` prints the control-plane URL on port **6443**.
- `kube-system` contains pods whose names start with `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and `etcd`.
- The API server manifest is a static pod file under `/etc/kubernetes/manifests/`.

**Cleanup.** None. This exercise only reads.

### Exercise 2 — RBAC: Role and RoleBinding

**Goal.** A ServiceAccount can list pods and cannot delete them.

```bash
kubectl create serviceaccount pod-reader -n cka-practice

kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n cka-practice

kubectl create rolebinding pod-reader \
  --role=pod-reader \
  --serviceaccount=cka-practice:pod-reader \
  -n cka-practice
```

**Verify**

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:cka-practice:pod-reader \
  -n cka-practice
```

Expected: `yes`.

```bash
kubectl auth can-i delete pods \
  --as=system:serviceaccount:cka-practice:pod-reader \
  -n cka-practice
```

Expected: `no`.

**Cleanup**

```bash
kubectl delete rolebinding pod-reader -n cka-practice
kubectl delete role pod-reader -n cka-practice
kubectl delete serviceaccount pod-reader -n cka-practice
```

### Exercise 3 — kubeadm lifecycle runbook

**Goal.** Write the upgrade order from the official doc without running an upgrade. This VM is the only node and only has 3 GB of RAM. An in-place upgrade is a rebuild exercise, not a first drill.

Read [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/) and record this order in your lab notes:

1. Upgrade the control-plane node (`kubeadm upgrade plan`, then `kubeadm upgrade apply`).
2. Upgrade `kubelet` and `kubectl` on that node, then restart kubelet.
3. For each worker: `kubectl drain`, upgrade kubeadm and kubelet, `kubectl uncordon`.

Read [High availability with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/) and write one sentence on stacked etcd versus external etcd.

**Verify.** Local commands only:

```bash
kubeadm version
kubectl version
kubectl get nodes -o wide
```

You can say which node is a control plane (`control-plane` role) and which Kubernetes version it runs.

**Cleanup.** None.

### Exercise 4 — Kustomize

**Goal.** Ship the same Deployment with a different replica count, without editing the base file.

```bash
mkdir -p "$HOME/cka-kustomize/base"
```

`~/cka-kustomize/base/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
```

`~/cka-kustomize/base/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
```

```bash
cd "$HOME/cka-kustomize/base"
kubectl apply -k . -n cka-practice
kubectl scale deployment nginx --replicas=3 -n cka-practice
```

Scaling with `kubectl scale` is imperative. The Kustomize exercise is the next two files. Put them in `~/cka-kustomize` (the parent), not in `base/`:

`~/cka-kustomize/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- base
replicas:
- name: nginx
  count: 3
```

```bash
cd "$HOME/cka-kustomize"
kubectl apply -k . -n cka-practice
```

**Verify**

```bash
kubectl get deployment nginx -n cka-practice
```

Expected: `READY 3/3`.

**Cleanup**

```bash
kubectl delete -k "$HOME/cka-kustomize" -n cka-practice
```

### Exercise 5 — Helm, without a remote chart

**Goal.** Render a chart into manifests you can read. Install Helm on the VM if `helm version` fails. The install steps are on the [Helm cheat sheet](https://helm.sh/docs/intro/CheatSheet).

```bash
helm version
helm create "$HOME/cka-chart"
helm template demo "$HOME/cka-chart" --namespace cka-practice | head
helm install demo "$HOME/cka-chart" -n cka-practice
```

**Verify**

```bash
helm list -n cka-practice
kubectl get pods -n cka-practice -l app.kubernetes.io/name=cka-chart
```

Expected: one release named `demo` and a running pod.

**Cleanup**

```bash
helm uninstall demo -n cka-practice
```

### Exercise 6 — See the extensions, then add a CRD

**Goal.** Identify CRI, CNI, and any CSI drivers already on the node, then create a namespaced custom resource.

```bash
kubectl get nodes -o wide
ps -ef | grep -E 'kubelet|containerd' | grep -v grep
ls /etc/cni/net.d
kubectl get crd
kubectl api-resources | head
```

**Verify.** You can name the container runtime from the node info or the process list, and you can see at least one CNI config file.

Create `~/cka-crontab-crd.yaml`:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: crontabs.stable.example.com
spec:
  group: stable.example.com
  scope: Namespaced
  names:
    plural: crontabs
    singular: crontab
    kind: CronTab
    shortNames:
    - ct
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              cronSpec:
                type: string
              image:
                type: string
```

```bash
kubectl apply -f "$HOME/cka-crontab-crd.yaml"
```

```bash
cat <<EOF | kubectl apply -f -
apiVersion: stable.example.com/v1
kind: CronTab
metadata:
  name: hello
  namespace: cka-practice
spec:
  cronSpec: "* * * * */5"
  image: nginx:1.27
EOF
```

**Verify**

```bash
kubectl get crontabs -n cka-practice
kubectl explain crontab.spec --api-version=stable.example.com/v1
```

Expected: a `hello` CronTab, and `explain` prints `cronSpec` and `image`.

**Cleanup**

```bash
kubectl delete crontab hello -n cka-practice
kubectl delete crd crontabs.stable.example.com
```
