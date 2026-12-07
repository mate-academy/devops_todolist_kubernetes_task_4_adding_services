# Run and test the ToDo application

Prerequisites: a running Kubernetes cluster, `kubectl` configured for that cluster,
and access to Docker Hub to pull the images. Run these commands from the repository
root. For Docker Desktop, start Docker Desktop and enable Kubernetes first.

## Deploy

Create the namespace before applying the other resources:

```sh
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/
kubectl wait --namespace todoapp --for=condition=Ready pod -l app=todolist --timeout=180s
kubectl wait --namespace todoapp --for=condition=Ready pod/busybox --timeout=180s
kubectl get pods,services --namespace todoapp -o wide
kubectl get endpointslices --namespace todoapp -l kubernetes.io/service-name=todoapp-clusterip -o wide
```

The `todoapp` and `todoapp-2` Pods both have the label `app: todolist`.
Both Services select that label and forward port `80` to container port `8080`.
The ClusterIP Service distributes new connections across the ready Pods; requests
are not guaranteed to alternate between them. Its EndpointSlices should contain
both Pod IP addresses after readiness succeeds. The application deliberately
returns an unsuccessful readiness response for its first 30 seconds.

Both Pod specifications explicitly set `PYTHONUNBUFFERED=1` and
`DJANGO_SETTINGS_MODULE=todolist.settings`. The image supplies the application and
its startup command; no local image build is needed.

## Test ClusterIP DNS from BusyBox

The supplied BusyBox Pod includes `curl`. Resolve the Service name and request its
health endpoint from inside the cluster:

```sh
kubectl exec --namespace todoapp busybox -- nslookup todoapp-clusterip.todoapp.svc.cluster.local
kubectl exec --namespace todoapp busybox -- curl -fsS http://todoapp-clusterip.todoapp.svc.cluster.local/api/health
kubectl exec --namespace todoapp busybox -- curl -fsS http://todoapp-clusterip.todoapp.svc.cluster.local/
```

The health request should print `Health OK`; the root request returns the ToDo
application's HTML. `cluster.local` is the usual cluster DNS domain; substitute
your cluster's domain if it differs. Within namespace `todoapp`, the short hostname
`todoapp-clusterip` also works. The supplied BusyBox container sleeps for 1,000
seconds; if it has restarted, wait for it to become Ready before running commands.

## Test with Service port forwarding

Run this command and leave its terminal open:

```sh
kubectl port-forward --namespace todoapp service/todoapp-clusterip 8000:80
```

Open <http://localhost:8000/> in a browser, or use another terminal:

```sh
curl -fsS http://localhost:8000/api/health
```

Stop forwarding with Ctrl+C. Port forwarding picks a single backing Pod for the
session, so this checks access through the Service without demonstrating traffic
distribution between Pods.

## Test NodePort access

Find an address of a node reachable from your computer:

```sh
kubectl get nodes -o wide
kubectl get service todoapp-nodeport --namespace todoapp
```

Replace `NODE_IP` below with that node's reachable internal or external IP:

```sh
curl -fsS http://NODE_IP:30080/api/health
```

Open `http://NODE_IP:30080/` in a browser to use the application. The Service exposes
TCP port `30080` on the nodes; the node's network/firewall must allow access to that
port. Docker Desktop commonly exposes it at <http://localhost:30080/>. With
Minikube, use `minikube service todoapp-nodeport --namespace todoapp --url` and open
the printed URL (keep the command running if it creates a tunnel).

## Demo limitations and cleanup

Each Pod uses its own SQLite database from the image. Accounts, sessions, and ToDo
data are not shared between Pods, so data may differ across requests and is lost
when a Pod is replaced. This task demonstrates Kubernetes Service networking;
shared persistent storage would be needed for a multi-Pod application deployment.

Remove only this demo's resources when finished:

```sh
kubectl delete -f .infrastructure/todoapp-nodeport-service.yml
kubectl delete -f .infrastructure/todoapp-clusterip-service.yml
kubectl delete -f .infrastructure/todoapp-pod.yml
kubectl delete -f .infrastructure/busybox.yml
```
