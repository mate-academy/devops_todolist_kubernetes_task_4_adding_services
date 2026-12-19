# Instruction

## Apply manifests
```
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/todoapp-pod-1.yml
kubectl apply -f .infrastructure/todoapp-pod-2.yml
kubectl apply -f .infrastructure/service-clusterip.yml
kubectl apply -f .infrastructure/service-nodeport.yml
```

## Test ClusterIP service from a busybox container

The `busybox` pod uses the `ikulyk404/busyboxplus:curl` image, which includes `curl`.
```
kubectl exec -n todoapp -it busybox -- curl http://todoapp-clusterip.todoapp.svc.cluster.local/api/ready/
```
Expected output: `OK`.

If your busybox image has no `curl`, `wget` also works:
```
kubectl exec -n todoapp -it busybox -- wget -qO- http://todoapp-clusterip.todoapp.svc.cluster.local/api/ready/
```

## Test with service port-forward
```
kubectl port-forward -n todoapp service/todoapp-clusterip 8080:80
```
Open http://localhost:8080 in a browser.

## Access the app using the NodePort service
```
kubectl get nodes -o wide
```
Open `http://<node-ip>:30007` in a browser. For a local Docker Desktop cluster use http://localhost:30007. If it is not reachable, use:
```
kubectl port-forward -n todoapp service/todoapp-nodeport 8081:80
```
