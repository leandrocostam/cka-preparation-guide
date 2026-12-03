# Storage (10%)

StorageClasses, dynamic provisioning, volume types, access modes, reclaim policies, PersistentVolumes, and PersistentVolumeClaims.

Prerequisite: namespace `cka-practice` ([workflow](study-workflow.md)). This lab has no cloud provisioner. Practice static `hostPath` volumes first, then read how a StorageClass would provision dynamically.

## Objectives

### Storage classes and dynamic provisioning

- [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)

### Volume types, access modes, and reclaim policies

- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistent-volumes)

### Persistent volumes and claims

- [PersistentVolumeClaims](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims)
- [Configure a Pod to Use a PersistentVolume for Storage](https://kubernetes.io/docs/tutorials/configuration/configure-persistent-volume-storage/#create-a-persistentvolume)

## Exercises

### Exercise 1 — What this cluster can provision

**Goal.** List StorageClasses and say whether a PVC would be provisioned dynamically or wait forever.

```bash
kubectl get storageclass
kubectl get pv,pvc -A
```

**Verify.** Write down the name of the default class, if one is marked `(default)`. kubeadm does not install one. An empty list means a PVC that omits `storageClassName` stays `Pending`.

**Cleanup.** None.

### Exercise 2 — Static PersistentVolume and claim

**Goal.** Bind a 1Gi `hostPath` volume and mount it in a pod. `storageClassName: manual` keeps the default class, if one appears later, from stealing the claim.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: cka-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/cka-pv
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cka-pvc
  namespace: cka-practice
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: cka-writer
  namespace: cka-practice
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ["sh", "-c", "echo hello-from-pod > /data/message && sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: cka-pvc
EOF
```

**Verify**

```bash
kubectl get pv cka-pv
kubectl get pvc cka-pvc -n cka-practice
kubectl exec -n cka-practice cka-writer -- cat /data/message
sudo cat /mnt/cka-pv/message
```

Expected:

- PV status `Bound`, claim `cka-practice/cka-pvc`.
- PVC status `Bound`.
- Both `cat` commands print `hello-from-pod`. The second one reads the file on the node, which is the hostPath.

Access modes to remember while you are here: `ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`, and `ReadWriteOncePod`. This volume used `ReadWriteOnce`.

**Cleanup** is in Exercise 3, after you watch the reclaim policy.

### Exercise 3 — Reclaim policy

**Goal.** Delete the claim and watch a `Retain` volume stay behind with its data. Then switch the policy and remove it.

```bash
kubectl delete pod cka-writer -n cka-practice
kubectl delete pvc cka-pvc -n cka-practice
kubectl get pv cka-pv
sudo cat /mnt/cka-pv/message
```

**Verify.** PV status is `Released`, not `Available`. The file is still on disk because the policy is `Retain`. A new PVC will not bind to a `Released` hostPath volume until you clear the claim reference or recreate the PV.

Put it back only to practice the other policy. Delete the Released volume, then create it again with `persistentVolumeReclaimPolicy: Delete`. You do not need the pod.

```bash
kubectl delete pv cka-pv
sudo rm -rf /mnt/cka-pv

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: cka-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: manual
  hostPath:
    path: /mnt/cka-pv
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: cka-pvc
  namespace: cka-practice
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 1Gi
EOF

kubectl get pv cka-pv
kubectl delete pvc cka-pvc -n cka-practice
kubectl get pv cka-pv
```

**Verify.** With `Delete` and `hostPath`, Kubernetes removes the PV object after the claim is gone. It does not always remove the directory. Check `kubectl get pv` and `/mnt/cka-pv`.

**Cleanup**

```bash
kubectl delete pvc cka-pvc -n cka-practice --ignore-not-found
kubectl delete pv cka-pv --ignore-not-found
sudo rm -rf /mnt/cka-pv
```
