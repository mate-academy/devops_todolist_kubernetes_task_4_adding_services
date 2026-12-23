# ToDo App Kubernetes Deployment with Services

## Prerequisites
- Kubernetes cluster (Kind, minikube, Docker Desktop, etc.)
- `kubectl` configured

## Apply Manifests

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/todoapp-pod-1.yml
kubectl apply -f .infrastructure/todoapp-pod-2.yml
kubectl apply -f .infrastructure/todoapp-clusterip-service.yml
kubectl apply -f .infrastructure/todoapp-nodeport-service.yml
```

## Verify Resources

```bash
kubectl get pods -n todoapp
kubectl get svc -n todoapp
```

Expected: `todoapp-1` and `todoapp-2` are `Running`, `todoapp-clusterip` is `ClusterIP`, and `todoapp-nodeport` is `NodePort`.

## Test the App via ClusterIP Service DNS from a BusyBox Container

Run BusyBox in the `todoapp` namespace:

```bash
kubectl run -n todoapp -it --rm busybox-test --image=ikulyk404/busyboxplus:curl -- sh
```

Inside the BusyBox shell run:

```bash
curl http://todoapp-clusterip:8000
```

You should see the ToDo application HTML in the output. Type `exit` to leave the BusyBox shell.

If you already have the `busybox` pod from `.infrastructure/busybox.yml`, you can use:

```bash
kubectl exec -n todoapp busybox -- curl http://todoapp-clusterip:8000
```

## Test the App via Service Port-Forward

Forward local port `8080` to the ClusterIP Service port `8000`:

```bash
kubectl port-forward -n todoapp service/todoapp-clusterip 8080:8000
```

Then open your browser at:

[http://localhost:8080](http://localhost:8080)

## Access the App via NodePort Service

Find the node IP:

```bash
kubectl get nodes -o wide
```

Then open your browser at:

```text
http://<NODE_IP>:30080
```

For Docker Desktop / Kind, you can also try:

```bash
curl http://localhost:30080
```
