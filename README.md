# Learning Kubernetes

Manifests I wrote while learning Kubernetes, grouped by topic. These are practice exercises, not production configuration.

## Contents

| Topic | Files |
|---|---|
| Pods | `pod.yaml`, `nginx-pod.yaml`, `nginx-pod.json`, `nginx-deployment.yaml` (a Pod, despite its name) |
| ReplicaSets | `replicaset.yaml`, `ReplicaSetsExample.yaml` |
| Deployments | `deployment.yaml`, `Deployments-1.yaml`, `test/deployment.yaml` |
| DaemonSets | `DaemonSet-1.yaml` (Fluentd agent) |
| Namespaces | `namespace.yaml` |
| Services | `services/`: ClusterIP, NodePort, LoadBalancer and ExternalName |
| Health checks | `healthcheck.yaml` (liveness probe that fails on purpose) |
| Volumes | `volume.yaml` (containers sharing a `hostPath` volume) |
| Configuration | `configmap/` |
| Access control | `rbac/`: certificate signing request, Role and RoleBinding |
| Combined example | `practical-example/`: an Nginx Deployment behind a NodePort Service |

## Try the combined example

You need `kubectl` and a local cluster, such as minikube or kind.

```bash
kubectl apply -f practical-example/
kubectl get pods -l app=nginx
kubectl port-forward service/web-service 8080:80
```

Open http://localhost:8080, then clean up:

```bash
kubectl delete -f practical-example/
```

## Try the liveness probe

```bash
kubectl apply -f healthcheck.yaml
kubectl get pod liveness-exec --watch
```

The container deletes its own health file after 30 seconds. The probe then fails, and Kubernetes restarts the container.

## RBAC exercise

The files in `rbac/` give a user named `bob` read-only access to pods in the `lfs158` namespace. The private key isn't stored here. To do the exercise, generate your own key and signing request:

```bash
openssl genrsa -out bob.key 2048
openssl req -new -key bob.key -out bob.csr -subj "/CN=bob/O=learner"
```

Then put the base64-encoded `bob.csr` in the `request` field of `rbac/signing-request.yaml`.
