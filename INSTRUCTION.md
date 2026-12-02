# Instruction

## Apply all manifests

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/todoapp-pod.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/nodeport.yml
```

## Test app using ClusterIP DNS from busybox

```bash
kubectl exec -it -n todoapp busybox -- wget -O- http://cluster-todoapp.todoapp.svc.cluster.local:80
```

## Test app using port-forward

```bash
kubectl port-forward -n todoapp service/cluster-todoapp 8080:80
```

Then open http://localhost:8080 in your browser.

## Access app using NodePort

```bash
kubectl get nodes -o wide
```

Then open http://\<NODE_IP\>:30007 in your browser.
