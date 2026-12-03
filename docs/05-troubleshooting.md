# Troubleshooting (30%)

The largest domain. Each exercise creates one broken object, names the symptom, fixes it, and checks the fix. Do these after the other domains.

Docs:

- [Troubleshoot Clusters](https://kubernetes.io/docs/tasks/debug-application-cluster/debug-cluster/)
- [Cluster failure modes](https://kubernetes.io/docs/tasks/debug/debug-cluster/#cluster-failure-modes)
- [Tools for Monitoring Resources](https://kubernetes.io/docs/tasks/debug-application-cluster/resource-usage-monitoring/)
- [Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Application Introspection and Debugging](https://kubernetes.io/docs/tasks/debug-application-cluster/debug-application-introspection/)

Prerequisite: namespace `cka-practice` ([workflow](study-workflow.md)).

The first commands for almost every incident:

```bash
kubectl get pods -n cka-practice -o wide
kubectl describe pod POD -n cka-practice
kubectl logs POD -n cka-practice
kubectl logs POD -n cka-practice --previous
```

`--previous` is how you read a container that already restarted.

## Exercises

### Exercise 1 — CrashLoopBackOff

**Goal.** The container exits immediately. Find that in events and logs, then keep the process alive.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: crash
  namespace: cka-practice
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo failing; exit 1"]
EOF
```

Wait until the status is `CrashLoopBackOff` or `Error`:

```bash
kubectl get pod crash -n cka-practice
kubectl describe pod crash -n cka-practice
kubectl logs crash -n cka-practice
```

**Verify the diagnosis.** Events mention a non-zero exit, and the log line is `failing`.

Pod container commands cannot be edited in place. Replace the pod:

```bash
kubectl delete pod crash -n cka-practice

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: crash
  namespace: cka-practice
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo ok; sleep 3600"]
EOF
```

**Verify the fix**

```bash
kubectl get pod crash -n cka-practice
kubectl logs crash -n cka-practice
```

Expected: `Running` and a log line `ok`.

**Cleanup**

```bash
kubectl delete pod crash -n cka-practice
```

### Exercise 2 — ImagePullBackOff

**Goal.** Distinguish a bad image name from an application crash.

```bash
kubectl run bad-image --image=nginx:this-tag-does-not-exist --restart=Never -n cka-practice
kubectl describe pod bad-image -n cka-practice
```

**Verify the diagnosis.** Events say the image pull failed (`ErrImagePull` or `ImagePullBackOff`), not that the process exited. The container image on a Pod is immutable, so replace the Pod:

```bash
kubectl delete pod bad-image -n cka-practice
kubectl run bad-image --image=nginx:1.27 --restart=Never -n cka-practice
```

**Verify the fix**

```bash
kubectl wait --for=condition=Ready pod/bad-image -n cka-practice
kubectl get pod bad-image -n cka-practice
```

Expected: `Running`.

**Cleanup**

```bash
kubectl delete pod bad-image -n cka-practice
```

### Exercise 3 — Service with no endpoints

**Goal.** The Service exists, DNS works, and requests still fail because no pod matches.

```bash
kubectl create deployment good-nginx --image=nginx:1.27 -n cka-practice
kubectl expose deployment good-nginx --port=80 --target-port=80 -n cka-practice
kubectl patch service good-nginx -n cka-practice --type=merge \
  -p '{"spec":{"selector":{"app":"missing"}}}'
kubectl run curl --image=curlimages/curl:8.10.1 --restart=Never -n cka-practice --command -- sleep 3600
kubectl wait --for=condition=Ready pod/curl -n cka-practice
kubectl exec -n cka-practice curl -- curl -s -m 5 -o /dev/null -w "%{http_code}\n" http://good-nginx.cka-practice.svc
kubectl get endpointslices -n cka-practice -l kubernetes.io/service-name=good-nginx
kubectl get pods -n cka-practice -l app=good-nginx --show-labels
kubectl get svc good-nginx -n cka-practice -o jsonpath='{.spec.selector}{"\n"}'
```

**Verify the diagnosis.** `curl` fails or returns `000`, and the EndpointSlice has no ready address. Pods are labeled `app=good-nginx`. The Service selects `app=missing`.

Put the selector back:

```bash
kubectl patch service good-nginx -n cka-practice --type=merge \
  -p '{"spec":{"selector":{"app":"good-nginx"}}}'
```

**Verify the fix**

```bash
kubectl get endpointslices -n cka-practice -l kubernetes.io/service-name=good-nginx
kubectl exec -n cka-practice curl -- curl -s -o /dev/null -w "%{http_code}\n" http://good-nginx.cka-practice.svc
```

Expected: an endpoint address, then `200`.

**Cleanup**

```bash
kubectl delete pod curl -n cka-practice
kubectl delete service good-nginx -n cka-practice
kubectl delete deployment good-nginx -n cka-practice
```

### Exercise 4 — Pod stuck Pending

**Goal.** A pod that asks for more memory than the node has stays `Pending`. The reason is on the pod, not in the application log.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: too-big
  namespace: cka-practice
spec:
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        memory: 100Gi
EOF

kubectl describe pod too-big -n cka-practice
kubectl describe node | grep -A10 "Allocated resources"
```

**Verify the diagnosis.** Events include `FailedScheduling` and `Insufficient memory`. `kubectl logs` has nothing useful because the container never started. Resource requests on a Pod are immutable, so replace the Pod:

```bash
kubectl delete pod too-big -n cka-practice

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: too-big
  namespace: cka-practice
spec:
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        memory: 32Mi
EOF
```

**Verify the fix**

```bash
kubectl get pod too-big -n cka-practice
```

Expected: `Running`.

**Cleanup**

```bash
kubectl delete pod too-big -n cka-practice
```

### Exercise 5 — Node and component checks

**Goal.** Walk the cluster checklist you would use if a node went `NotReady`. Do not drain the node. This lab only has one.

```bash
kubectl get nodes
kubectl describe node
kubectl get pods -n kube-system
kubectl get --raw='/readyz?verbose'
kubectl top nodes || true
kubectl top pods -A || true
```

**Verify.** You can answer:

- Is the node `Ready`?
- Are `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, `etcd`, and CoreDNS running?
- Did `/readyz` return `ok`?
- If `kubectl top` failed, is the message about metrics-server missing? That is a monitoring gap, not a down node. The doc is [Tools for Monitoring Resources](https://kubernetes.io/docs/tasks/debug-application-cluster/resource-usage-monitoring/).

Logs for a node problem live on the node, not only in `kubectl logs`:

```bash
sudo journalctl -u kubelet -n 20 --no-pager
ls /var/log/pods
```

**Cleanup.** None.
