# Services & Networking (20%)

Pod networking, Service types, Gateway API, Ingress, and CoreDNS.

Prerequisite: namespace `cka-practice` ([workflow](study-workflow.md)). This lab has one node, so NodePort is reachable on that node's IP. Ingress and Gateway do nothing until a controller is installed. The exercises still create the objects the exam asks for.

## Objectives

### Connectivity between Pods

- [Pod networking](https://kubernetes.io/docs/concepts/workloads/pods/#pod-networking)
- [Kubernetes networking design](https://raw.githubusercontent.com/kubernetes/design-proposals-archive/main/network/networking.md)

### ClusterIP, NodePort, LoadBalancer, and endpoints

- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)

### Gateway API and Ingress

- [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Ingress controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)

### CoreDNS

- [Using CoreDNS for Service Discovery](https://kubernetes.io/docs/tasks/administer-cluster/coredns/)

## Exercises

### Exercise 1 — Pod to pod, then ClusterIP

**Goal.** Two pods reach each other by pod IP, then clients use a stable Service DNS name instead.

```bash
kubectl create deployment net-nginx --image=nginx:1.27 --replicas=2 -n cka-practice
kubectl expose deployment net-nginx --port=80 --target-port=80 -n cka-practice
kubectl get pods -n cka-practice -o wide -l app=net-nginx
kubectl get svc net-nginx -n cka-practice
kubectl get endpointslices -n cka-practice -l kubernetes.io/service-name=net-nginx
```

`kubectl expose` creates a ClusterIP Service. The selector matches the Deployment pods.

**Verify.** Take one pod IP from `kubectl get pods -o wide` and call it `POD_IP`.

```bash
kubectl run curl --image=curlimages/curl:8.10.1 --restart=Never -n cka-practice --command -- sleep 3600
kubectl wait --for=condition=Ready pod/curl -n cka-practice
kubectl exec -n cka-practice curl -- curl -s -o /dev/null -w "%{http_code}\n" http://POD_IP
kubectl exec -n cka-practice curl -- curl -s -o /dev/null -w "%{http_code}\n" http://net-nginx.cka-practice.svc.cluster.local
```

Expected: both commands print `200`. The Service answers even if you delete one of the two nginx pods.

**Cleanup**

```bash
kubectl delete pod curl -n cka-practice
kubectl delete service net-nginx -n cka-practice
kubectl delete deployment net-nginx -n cka-practice
```

### Exercise 2 — NodePort

**Goal.** Open the same application on a port on the node, and find that port.

```bash
kubectl create deployment nodeport-nginx --image=nginx:1.27 -n cka-practice
kubectl expose deployment nodeport-nginx \
  --type=NodePort \
  --port=80 \
  --target-port=80 \
  -n cka-practice
kubectl get svc nodeport-nginx -n cka-practice
```

**Verify.** Note the high port in the `PORT(S)` column (30000–32767). From the VM:

```bash
NODE_PORT=$(kubectl get svc nodeport-nginx -n cka-practice -o jsonpath='{.spec.ports[0].nodePort}')
curl -s -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:${NODE_PORT}"
```

Expected: `200`.

LoadBalancer is the same object with `type: LoadBalancer`. This Multipass lab has no cloud load balancer, so that type stays pending for an external address. Read the Service types table in the [Service](https://kubernetes.io/docs/concepts/services-networking/service/) doc and write one line on ClusterIP, NodePort, and LoadBalancer.

**Cleanup**

```bash
kubectl delete service nodeport-nginx -n cka-practice
kubectl delete deployment nodeport-nginx -n cka-practice
```

### Exercise 3 — Broken selector, then EndpointSlice

**Goal.** A Service with no matching pods has an empty EndpointSlice. Fixing the selector fills it.

```bash
kubectl create deployment ep-nginx --image=nginx:1.27 -n cka-practice
kubectl expose deployment ep-nginx --port=80 --target-port=80 -n cka-practice
kubectl patch service ep-nginx -n cka-practice --type=merge \
  -p '{"spec":{"selector":{"app":"missing"}}}'
kubectl get endpointslices -n cka-practice -l kubernetes.io/service-name=ep-nginx
kubectl get pods -n cka-practice --show-labels
kubectl get svc ep-nginx -n cka-practice -o jsonpath='{.spec.selector}{"\n"}'
```

The pods are labeled `app=ep-nginx`. The Service now selects `app=missing`, so the EndpointSlice has no pod address.

Put the selector back:

```bash
kubectl patch service ep-nginx -n cka-practice --type=merge \
  -p '{"spec":{"selector":{"app":"ep-nginx"}}}'
```

**Verify**

```bash
kubectl get endpointslices -n cka-practice -l kubernetes.io/service-name=ep-nginx
```

Expected: an endpoint address equal to the nginx pod IP.

**Cleanup**

```bash
kubectl delete service ep-nginx -n cka-practice
kubectl delete deployment ep-nginx -n cka-practice
```

### Exercise 4 — Ingress object without pretending a controller exists

**Goal.** Create an Ingress that points at a Service. Confirm whether any controller is present.

```bash
kubectl create deployment ing-nginx --image=nginx:1.27 -n cka-practice
kubectl expose deployment ing-nginx --port=80 --target-port=80 -n cka-practice
kubectl get pods -A | grep -i ingress || true
```

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ing-nginx
  namespace: cka-practice
spec:
  rules:
  - host: nginx.cka.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ing-nginx
            port:
              number: 80
EOF
```

**Verify**

```bash
kubectl describe ingress ing-nginx -n cka-practice
```

Expected: the backend is `ing-nginx:80`. The address stays empty until an Ingress controller is installed. That empty address is the correct observation on this lab.

Gateway API is the same idea with `Gateway` and `HTTPRoute`. Those CRDs are not installed by kubeadm. `kubectl api-resources | grep -i gateway` tells you if they exist. The doc to know is [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/).

**Cleanup**

```bash
kubectl delete ingress ing-nginx -n cka-practice
kubectl delete service ing-nginx -n cka-practice
kubectl delete deployment ing-nginx -n cka-practice
```

### Exercise 5 — CoreDNS

**Goal.** Resolve `kubernetes.default` from a pod using cluster DNS.

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide
kubectl get svc kube-dns -n kube-system
```

```bash
kubectl run dns-check --image=busybox:1.36 --restart=Never -n cka-practice --command -- sleep 3600
kubectl wait --for=condition=Ready pod/dns-check -n cka-practice
kubectl exec -n cka-practice dns-check -- nslookup kubernetes.default
kubectl exec -n cka-practice dns-check -- nslookup kubernetes.default.svc.cluster.local
```

**Verify.** Both lookups return the ClusterIP of the `kubernetes` Service in `default`. Compare with:

```bash
kubectl get svc kubernetes -n default
```

**Cleanup**

```bash
kubectl delete pod dns-check -n cka-practice
```
