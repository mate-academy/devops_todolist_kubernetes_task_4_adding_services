# Testing the ToDo application

Apply the namespace and application resources:

```sh
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/todoapp-pod.yml \
  -f .infrastructure/clusterIp.yml \
  -f .infrastructure/nodeport.yml \
  -f .infrastructure/busybox.yml
kubectl get pods,services -n todoapp
```

Wait until both application pods and the BusyBox pod are ready:

```sh
kubectl wait --for=condition=Ready pod --all -n todoapp --timeout=120s
```

## Test the ClusterIP service from BusyBox

The service is reachable inside the cluster by its DNS name. Call the app's
API from the BusyBox pod:

```sh
kubectl exec -n todoapp busybox -- \
  curl -i http://todoapp-clusterip.todoapp.svc.cluster.local/api/
```

## Test with port-forward

Forward the ClusterIP service's port 80 to port 8080 on your machine:

```sh
kubectl port-forward -n todoapp service/todoapp-clusterip 8080:80
```

While the command is running, open <http://localhost:8080/> or call the API:

```sh
curl -i http://localhost:8080/api/
```

## Access through the NodePort service

The NodePort service listens on port `30007` on each cluster node. Find a
node address:

```sh
kubectl get nodes -o wide
```

If the node address is reachable from your machine, open
`http://<NODE_IP>:30007/` in a browser or call the API with:

```sh
curl -i http://<NODE_IP>:30007/api/
```

