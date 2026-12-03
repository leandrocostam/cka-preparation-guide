## kube-apiserver

- Exposes the Kubernetes REST API.
- Acts as the frontend of the Kubernetes control plane.
- Default secure port: TCP 6443.
- All Kubernetes API requests go through the API Server.

### API Request Processing

1. Authentication
2. Authorization
3. Admission Control (for applicable requests)
4. Object validation
5. Persist accepted changes to etcd

### Important Points

- kubectl communicates with kube-apiserver.
- Other control-plane components communicate through the API Server.
- Admission controllers do not process ordinary GET/LIST requests.
- API Server rejects unauthorized requests.

### kubeadm Inspection

```bash
kubectl get pods -n kube-system
kubectl describe pod kube-apiserver-k8s-lab -n kube-system
sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml

reading https://kubernetes.io/docs/concepts/architecture/