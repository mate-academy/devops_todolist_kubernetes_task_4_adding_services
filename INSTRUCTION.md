# Instruction

## 1. Deploy the application

Apply the manifests:

```
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/todoapp-pod.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/nodeport.yml
```

Check that all pods are running:

```
kubectl get pods -n todoapp
```

## 2. Test the app using the ClusterIP service DNS from busybox

Connect to the busybox container:

```
kubectl exec -it busybox -n todoapp -- sh
```

Call the service by its DNS name:

```
wget -qO- http://todoapp-service.todoapp.svc.cluster.local
```

You should see the HTML of the ToDo app. Type `exit` to leave the container.

## 3. Test the app using port-forward

Run the command:

```
kubectl port-forward service/todoapp-service 8081:80 -n todoapp
```

Open in the browser: http://localhost:8081

Press `Ctrl+C` to stop port-forward.

## 4. Access the app using the NodePort service

Open in the browser: http://localhost:30040

If the cluster is not local, use `http://<NodeIP>:30040`.