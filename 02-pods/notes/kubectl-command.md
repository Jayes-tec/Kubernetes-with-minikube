# Kubernetes kubectl Commands — Complete Practical Guide

## 1. What is kubectl?

`kubectl` is the command-line tool used to communicate with the Kubernetes API Server.

Through kubectl, we can create, inspect, update, delete and troubleshoot Kubernetes resources.

### Architecture

```text
Developer / DevOps Engineer
          |
          v
       kubectl
          |
          v
    Kubernetes API Server
          |
          v
       etcd
          |
          v
 Kubernetes Controllers / Scheduler / Kubelet
```

**Important:** kubectl does not directly communicate with Pods. It communicates with the Kubernetes API Server, which processes the requested operation.

## 2. Basic kubectl Syntax

```bash
kubectl [command] [TYPE] [NAME] [flags]
```

Example:

```bash
kubectl get pods -n nginx
```

Explanation:

- `kubectl`: Kubernetes command-line tool.
- `get`: Retrieves resource information.
- `pods`: Resource type.
- `-n nginx`: Selects the nginx namespace.

## 3. Cluster Information Commands

### Check Kubernetes client version

```bash
kubectl version --client
```

### Check client and server versions

```bash
kubectl version
```

### Display cluster information

```bash
kubectl cluster-info
```

### Display cluster nodes

```bash
kubectl get nodes
```

### Display detailed node information

```bash
kubectl describe nodes
```

### Display available API resources

```bash
kubectl api-resources
```

### Display API versions

```bash
kubectl api-versions
```

## 4. Resource Management Commands

### Get resources

```bash
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get namespaces
```

### Get all commonly listed resources in a namespace

```bash
kubectl get all -n nginx
```

Note: `get all` does not literally display every Kubernetes resource type.

### Detailed resource information

```bash
kubectl describe pod nginx-pod -n nginx
```

### Create a resource imperatively

```bash
kubectl create namespace development
```

### Apply a YAML manifest

```bash
kubectl apply -f nginx-pod.yml
```

### Delete a resource

```bash
kubectl delete pod nginx-pod -n nginx
```

### Delete using a manifest

```bash
kubectl delete -f nginx-pod.yml
```

## 5. Pod Commands

### List Pods

```bash
kubectl get pods
kubectl get pods -A
kubectl get pods -n nginx
```

### Display additional details

```bash
kubectl get pods -o wide
```

### Watch Pod status

```bash
kubectl get pods -w
```

### Describe a Pod

```bash
kubectl describe pod nginx-pod -n nginx
```

### View Pod logs

```bash
kubectl logs nginx-pod -n nginx
```

### Follow logs continuously

```bash
kubectl logs -f nginx-pod -n nginx
```

### View logs from a specific container

```bash
kubectl logs multi-container-pod -n nginx -c nginx
```

### View previous container logs

```bash
kubectl logs restart-pod -n nginx --previous
```

### Execute a command inside a container

```bash
kubectl exec -it nginx-pod -n nginx -- /bin/sh
```

### Execute a command in a particular container

```bash
kubectl exec -it multi-container-pod -n nginx -c nginx -- /bin/sh
```

### Execute a command without opening a shell

```bash
kubectl exec nginx-pod -n nginx -- ls /
```

## 6. Namespace Commands

### List namespaces

```bash
kubectl get namespaces
```

### Create namespace

```bash
kubectl create namespace development
```

### Describe namespace

```bash
kubectl describe namespace development
```

### Delete namespace

```bash
kubectl delete namespace development
```

### Set current namespace in the active context

```bash
kubectl config set-context --current --namespace=development
```

### Check current context

```bash
kubectl config current-context
```

## 7. YAML Manifest Commands

### Apply a manifest

```bash
kubectl apply -f nginx-pod.yml
```

### Apply all manifests from a directory

```bash
kubectl apply -f manifests/
```

### Preview changes

```bash
kubectl diff -f nginx-pod.yml
```

### Generate YAML for a resource

```bash
kubectl get pod nginx-pod -n nginx -o yaml
```

### Validate a manifest without persisting changes

```bash
kubectl apply --dry-run=server -f nginx-pod.yml
```

### Client-side dry run

```bash
kubectl apply --dry-run=client -f nginx-pod.yml
```

## 8. Output Formatting

### YAML output

```bash
kubectl get pod nginx-pod -n nginx -o yaml
```

### JSON output

```bash
kubectl get pod nginx-pod -n nginx -o json
```

### Wide output

```bash
kubectl get pods -o wide
```

### Custom columns

```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase
```

### JSONPath

```bash
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
```

### Display Pod IP

```bash
kubectl get pod nginx-pod -n nginx -o jsonpath='{.status.podIP}'
```

## 9. Port Forwarding

Forward local port 8080 to Pod port 80:

```bash
kubectl port-forward pod/nginx-pod 8080:80 -n nginx
```

Access:

```text
http://localhost:8080
```

Port forwarding is useful for local debugging and development. It is not a production traffic-exposure strategy.

## 10. Labels and Selectors

### Display labels

```bash
kubectl get pods --show-labels
```

### Filter using a label

```bash
kubectl get pods -l app=nginx
```

### Add a label

```bash
kubectl label pod nginx-pod environment=development -n nginx
```

### Update an existing label

```bash
kubectl label pod nginx-pod environment=production --overwrite -n nginx
```

### Remove a label

```bash
kubectl label pod nginx-pod environment- -n nginx
```

## 11. Resource Events and Troubleshooting

### Display events

```bash
kubectl get events -n nginx
```

### Sort events by timestamp

```bash
kubectl get events -n nginx --sort-by=.metadata.creationTimestamp
```

### Describe Pod

```bash
kubectl describe pod nginx-pod -n nginx
```

### Check Pod status

```bash
kubectl get pods -n nginx -o wide
```

### Check container restart count

```bash
kubectl get pod restart-pod -n nginx -o jsonpath='{.status.containerStatuses[*].restartCount}'
```

## 12. Deployment Commands

### Create Deployment

```bash
kubectl create deployment nginx --image=nginx:1.27
```

### List Deployments

```bash
kubectl get deployments
```

### Scale Deployment

```bash
kubectl scale deployment nginx --replicas=3
```

### Update image

```bash
kubectl set image deployment/nginx nginx=nginx:latest
```

### Check rollout status

```bash
kubectl rollout status deployment/nginx
```

### View rollout history

```bash
kubectl rollout history deployment/nginx
```

### Undo rollout

```bash
kubectl rollout undo deployment/nginx
```

## 13. Context and Kubeconfig

### View configuration

```bash
kubectl config view
```

### List contexts

```bash
kubectl config get-contexts
```

### Current context

```bash
kubectl config current-context
```

### Switch context

```bash
kubectl config use-context CONTEXT_NAME
```

## 14. Minikube Commands

### Start cluster

```bash
minikube start --driver=docker --cpus=2 --memory=3072
```

### Check status

```bash
minikube status
```

### Stop cluster

```bash
minikube stop
```

### Delete cluster

```bash
minikube delete
```

### Open dashboard

```bash
minikube dashboard
```

### List nodes

```bash
minikube node list
```

### SSH into Minikube node

```bash
minikube ssh
```

## 15. Important kubectl Flags

| Flag | Purpose |
|---|---|
| `-n` | Select namespace |
| `-A` | All namespaces |
| `-o yaml` | YAML output |
| `-o json` | JSON output |
| `-o wide` | Additional resource information |
| `-f` | File or directory input |
| `-l` | Label selector |
| `-w` | Watch changes |
| `-c` | Select container |
| `-it` | Interactive terminal |
| `--previous` | Previous container logs |
| `--dry-run=client` | Client-side dry run |
| `--dry-run=server` | Server-side dry run |

## 16. Best Practices

1. Prefer declarative management with YAML and `kubectl apply`.
2. Always specify the namespace when working across multiple environments.
3. Use `kubectl describe` and `kubectl logs` for troubleshooting.
4. Use labels to organize and select resources.
5. Use `--dry-run=server` to validate against the API Server before applying.
6. Avoid deleting resources without understanding their ownership.
7. Do not store secrets in plain-text Git repositories.
8. Avoid manually modifying running containers as a permanent deployment strategy.
9. Use version-controlled manifests.
10. Use RBAC and least-privilege access in production.

---

**Learning principle:** Never memorize a kubectl command without understanding which Kubernetes API resource it interacts with and what change it makes to the cluster.