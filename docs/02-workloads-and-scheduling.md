# Workloads & Scheduling (15%)

Deployments, rollouts, ConfigMaps, Secrets, autoscaling, probes, requests and limits, and scheduling.

Prerequisite: namespace `cka-practice` ([workflow](study-workflow.md)).

## Objectives

### Deployments, rolling updates, and rollbacks

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

Reference manifest from the original guide:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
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

```bash
kubectl create -f dep-nginx.yaml
kubectl get deployments
kubectl edit deployment.v1.apps/nginx-deployment
kubectl rollout status deployment.v1.apps/nginx-deployment
kubectl describe deployment
kubectl rollout undo deployment.v1.apps/nginx-deployment
```

### ConfigMaps and Secrets

- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)

### Autoscaling

- [Scaling your application](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/#scaling-your-application)
- [Autoscaling workloads](https://kubernetes.io/docs/concepts/workloads/autoscaling/)

```bash
kubectl scale deployment/nginx-deployment --replicas=5
kubectl autoscale deployment/nginx-deployment --min=2 --max=5
```

### Self-healing pods

- [Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Liveness, readiness, and startup probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)

### Admission and scheduling

- [Managing resources for containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Policy](https://kubernetes.io/docs/concepts/policy/)
- [Assign Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)

## Exercises

### Exercise 1 — Deployment, scale, rollout, undo

**Goal.** Create a Deployment from a dry-run, scale it, change the image, and roll back.

```bash
kubectl create deployment nginx-deployment \
  --image=nginx:1.27 \
  --replicas=3 \
  --dry-run=client -o yaml \
  -n cka-practice | kubectl apply -f -

kubectl get deployment nginx-deployment -n cka-practice
kubectl rollout status deployment/nginx-deployment -n cka-practice
```

Expose port 80 on the container. `kubectl create deployment` does not set a container port:

```bash
kubectl patch deployment nginx-deployment -n cka-practice --type=strategic -p \
  '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","ports":[{"containerPort":80}]}]}}}}'
```

Scale, then roll the image forward and back:

```bash
kubectl scale deployment/nginx-deployment --replicas=5 -n cka-practice
kubectl set image deployment/nginx-deployment nginx=nginx:1.26 -n cka-practice
kubectl rollout status deployment/nginx-deployment -n cka-practice
kubectl rollout history deployment/nginx-deployment -n cka-practice
kubectl rollout undo deployment/nginx-deployment -n cka-practice
```

**Verify**

```bash
kubectl get deployment nginx-deployment -n cka-practice
kubectl get pods -n cka-practice -l app=nginx-deployment -o jsonpath='{.items[0].spec.containers[0].image}{"\n"}'
```

Expected: 5 ready replicas, and the image is back to `nginx:1.27` after undo.

The selector label from `kubectl create deployment` is `app=nginx-deployment`, not `app=nginx`. Check it with `kubectl get deploy nginx-deployment -o yaml` if the pod list is empty.

**Cleanup**

```bash
kubectl delete deployment nginx-deployment -n cka-practice
```

### Exercise 2 — ConfigMap and Secret as environment variables

**Goal.** A pod starts only when both objects exist, and the values show up in the container environment.

```bash
kubectl create configmap app-config \
  --from-literal=APP_COLOR=blue \
  -n cka-practice

kubectl create secret generic app-secret \
  --from-literal=APP_PASSWORD=s3cret \
  -n cka-practice
```

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: configured
  namespace: cka-practice
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh", "-c", "echo color=\$APP_COLOR; sleep 3600"]
    env:
    - name: APP_COLOR
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: APP_COLOR
    - name: APP_PASSWORD
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: APP_PASSWORD
EOF
```

**Verify**

```bash
kubectl exec -n cka-practice configured -- printenv APP_COLOR APP_PASSWORD
```

Expected:

```text
blue
s3cret
```

**Cleanup**

```bash
kubectl delete pod configured -n cka-practice
kubectl delete configmap app-config -n cka-practice
kubectl delete secret app-secret -n cka-practice
```

### Exercise 3 — Manual scale and an HPA object

**Goal.** Change replica count imperatively, then create a HorizontalPodAutoscaler. The HPA will not change replicas until metrics-server is installed. Creating the object is the exam skill.

```bash
kubectl create deployment nginx-hpa --image=nginx:1.27 -n cka-practice
kubectl scale deployment/nginx-hpa --replicas=2 -n cka-practice
kubectl autoscale deployment/nginx-hpa --min=2 --max=5 --cpu-percent=50 -n cka-practice
```

**Verify**

```bash
kubectl get deployment nginx-hpa -n cka-practice
kubectl get hpa -n cka-practice
kubectl describe hpa nginx-hpa -n cka-practice
```

Expected: 2/2 ready, and an HPA with MIN 2 and MAX 5. `describe` may say metrics are unavailable. That is expected on this lab.

**Cleanup**

```bash
kubectl delete hpa nginx-hpa -n cka-practice
kubectl delete deployment nginx-hpa -n cka-practice
```

### Exercise 4 — Readiness and liveness probes

**Goal.** The pod is not Ready until nginx answers on port 80, and a bad liveness probe restarts it.

Start with a healthy probe:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-probes
  namespace: cka-practice
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    ports:
    - containerPort: 80
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 2
      periodSeconds: 5
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
EOF
```

**Verify**

```bash
kubectl get pod nginx-probes -n cka-practice
```

Expected: `Running` and `READY 1/1`.

Point the liveness probe at a missing path so kubelet restarts the container:

```bash
kubectl delete pod nginx-probes -n cka-practice

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-probes
  namespace: cka-practice
spec:
  containers:
  - name: nginx
    image: nginx:1.27
    ports:
    - containerPort: 80
    livenessProbe:
      httpGet:
        path: /does-not-exist
        port: 80
      initialDelaySeconds: 2
      periodSeconds: 5
EOF

kubectl describe pod nginx-probes -n cka-practice
```

Expected: a liveness probe failure and a rising restart count.

**Cleanup**

```bash
kubectl delete pod nginx-probes -n cka-practice
```

### Exercise 5 — Requests, limits, and a node label

**Goal.** Schedule a pod only onto a node you labeled, with a CPU request and a memory limit.

```bash
kubectl get nodes
```

Replace `NODE` with that name:

```bash
kubectl label node NODE workload=cka --overwrite
```

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pinned
  namespace: cka-practice
spec:
  nodeSelector:
    workload: cka
  containers:
  - name: pause
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        cpu: "50m"
        memory: "32Mi"
      limits:
        memory: "64Mi"
EOF
```

**Verify**

```bash
kubectl get pod pinned -n cka-practice -o wide
kubectl describe pod pinned -n cka-practice | grep -A5 -E 'Node:|Limits:|Requests:'
```

Expected: the pod is Running on `NODE`, with the requests and the memory limit you set.

**Cleanup**

```bash
kubectl delete pod pinned -n cka-practice
kubectl label node NODE workload-
```
