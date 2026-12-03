# kubectl speed drills

These are the commands worth being fast at. The exam allows the [kubectl cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/). You do not need to memorize every flag.

Autocomplete is already configured in the exam. Locally:

```bash
source <(kubectl completion bash)
```

## Look before you edit

```bash
kubectl describe pods <pod>
kubectl explain deployment --recursive
kubectl get pods -o wide
kubectl get pods --all-namespaces
```

`describe` shows Events. `explain` shows the API fields so you can write a manifest without guessing the key names.

## Generate YAML, then apply it

```bash
kubectl create service clusterip my-service --tcp=8080 --dry-run=client -o yaml
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml
kubectl run nginx --image=nginx --restart=Never --dry-run=client -o yaml
```

Pipe a modified manifest on stdin:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: cka-practice
spec:
  containers:
  - name: nginx
    image: nginx:1.27
EOF
```

Prefer `kubectl apply -f -` over `kubectl create -f -` when you might run the same command twice.

## Drill

Set a timer for 15 minutes. In `cka-practice`, create each object with `--dry-run=client -o yaml` first, then apply it. Delete the namespace at the end.

| Object | Starting command |
|---|---|
| Pod, never restart | `kubectl run` |
| Deployment, 2 replicas | `kubectl create deployment` |
| ClusterIP Service on port 80 | `kubectl expose` or `kubectl create service clusterip` |
| ConfigMap with one key | `kubectl create configmap --from-literal` |
| Secret with one key | `kubectl create secret generic --from-literal` |

After each one, run `kubectl get` and `kubectl explain` on that kind. The point of the drill is the path through the docs plus the dry-run, not a perfect manifest on the first try.
