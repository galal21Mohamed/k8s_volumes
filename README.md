# Kubernetes Volumes & Persistent Storage Lab
---
## Part 1 — emptyDir and hostPath

### Task 1 — emptyDir: Share Data Between Containers

Two containers share the same `/shared` directory inside the pod. The `writer` writes timestamps every 5s, the `reader` reads the file every 10s.

![emptyDir Architecture](images/01-emptydir-diagram.svg)

```bash
kubectl apply -f 01-emptydir-volume.yaml
kubectl logs emptydir-demo -c reader
kubectl exec emptydir-demo -c writer -- cat /shared/log.txt
kubectl delete pod emptydir-demo && kubectl apply -f 01-emptydir-volume.yaml
```

**Screenshot 01 — writer logs & shared file confirmed:**

![Screenshot 01](images/screenshot-01-emptydir.png)

> Data is lost when the pod is deleted.

---

### Task 2 — hostPath: Serve Files from Node

Mounts `/tmp/webdata` from the Minikube node into the nginx container. Changes on the node are reflected instantly without restarting the pod.

![hostPath Architecture](images/02-hostpath-diagram.svg)

```bash
minikube ssh -- mkdir -p /tmp/webdata
minikube ssh -- 'echo "<h1>From the Node!</h1>" > /tmp/webdata/index.html'
kubectl apply -f 02-hostpath-volume.yaml
kubectl exec hostpath-demo -- curl localhost
minikube ssh -- 'echo "<h1>Updated!</h1>" > /tmp/webdata/index.html'
```

**Screenshot 02 — curl returns custom HTML, then live update confirmed:**

![Screenshot 02](images/screenshot-02-hostpath.png)

---

## Part 2 — PersistentVolume and PVC

### Task 3 — Create a PersistentVolume

```bash
kubectl apply -f 03-persistentvolume.yaml && kubectl get pv
```

PV `my-pv`: capacity `1Gi` · access mode `ReadWriteOnce` · reclaim policy `Retain`

---

### Task 4 — Create a PVC and Bind it to the PV

```bash
kubectl apply -f 04-persistentvolumeclaim.yaml
kubectl get pv,pvc
```

PVC `my-pvc` requests `500Mi`. Kubernetes automatically matches it to `my-pv`.

**Screenshot 03 — both PV and PVC show Bound:**

![Screenshot 03](images/screenshot-03-pv-pvc.png)

---

### Task 5 — Use the PVC in a Pod

![PV → PVC → Pod Flow](images/03-pv-pvc-pod-diagram.svg)

```bash
kubectl apply -f 05-pod-with-pvc.yaml
kubectl exec pvc-demo -- sh -c 'echo persistent > /usr/share/nginx/html/test.txt'
kubectl delete pod pvc-demo && kubectl apply -f 05-pod-with-pvc.yaml
kubectl exec pvc-demo -- cat /usr/share/nginx/html/test.txt
```

**Screenshot 04 — file survives pod deletion:**

![Screenshot 04](images/screenshot-04-pvc-persist.png)

> Unlike `emptyDir`, data on a PVC survives pod deletion.

---

## Part 3 — Multi-Volume Pod

### Task 6 — Pod with Multiple Volumes

A single pod mounting three different volume types at once.

![Multi-Volume Pod Architecture](images/04-multi-volume-diagram.svg)

| Volume | Type | Mount Path |
|---|---|---|
| `cache-vol` | `emptyDir (Memory)` | `/tmp/cache` |
| `data-vol` | PVC `app-pvc` | `/data` |
| `config-vol` | ConfigMap `app-config` | `/etc/config` |

```bash
kubectl apply -f 06-deployment-with-pvc.yaml
kubectl create configmap app-config --from-literal=KEY=value
kubectl apply -f 07-multi-volume-pod.yaml
kubectl exec multi-volume-demo -- df -h
kubectl exec multi-volume-demo -- ls /etc/config
```

**Screenshot 05 — all 3 mounts verified:**

![Screenshot 05](images/screenshot-05-multi-volume.png)
