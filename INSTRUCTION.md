
# Django ToDo Kubernetes

## 1. Apply manifests

```bash
kubectl create namespace todoapp

kubectl apply -f pod.yml
kubectl apply -f clusterip.yml
kubectl apply -f nodeport.yml
```

## 2. Check Pods

```bash
kubectl get pods -n todoapp --show-labels
```

## 3. Test ClusterIP using BusyBox

Start BusyBox:

```bash
kubectl run busybox \
  --image=busybox:1.36 \
  -n todoapp \
  -it --rm --restart=Never \
  -- sh
```

Check DNS resolution:

```bash
nslookup todoapp-service.todoapp.svc.cluster.local
```

Test the application:

```bash
wget -qO- http://todoapp-service:8080/
```

## 4. Test using port-forward

```bash
kubectl port-forward -n todoapp service/todoapp-service 8000:8080
```

Open:

http://localhost:8000

## 5. Test using NodePort

Get the NodePort:

kubectl get svc nodeport -n todoapp

Get the node IP:

kubectl get nodes -o wide

Open the application using:

http://<NODE_IP>:<NODE_PORT>

For local clusters, you can also try:

http://localhost:<NODE_PORT>

## 6. Check Services

```bash
kubectl get services -n todoapp
```
