# Kubernetes Multi-Container Pods

## 1. What is a Multi-Container Pod?

A Multi-Container Pod contains two or more containers running within the same Pod.

These containers share certain resources, including:

- Network namespace.
- Pod IP address.
- Localhost communication.
- Explicitly configured shared volumes.

## 2. Why use multiple containers?

Multiple containers are useful when an application needs tightly coupled supporting functionality.

Examples:

- Application with a logging sidecar.
- Application with a proxy sidecar.
- Application with a metrics adapter.

Do not place unrelated applications in the same Pod simply because they belong to the same system.

## 3. Common patterns

| Pattern | Purpose | Example |
|---|---|---|
| Sidecar | Supporting functionality | Log collector |
| Ambassador | Proxy communication | Database proxy |
| Adapter | Standardize output | Metrics adapter |

## 4. Practical: Nginx + BusyBox

Manifest: `manifests/multi-container-pod.yml`

The Pod contains:

- Nginx as the main application.
- BusyBox as a supporting container.

Both containers share the Pod network namespace.

## 5. Create the Pod

```bash
kubectl apply -f 02-pods/manifests/multi-container-pod.yml
```

Check:

```bash
kubectl get pods -n nginx
```

## 6. Inspect containers

```bash
kubectl describe pod multi-container-pod -n nginx
```

List container names:

```bash
kubectl get pod multi-container-pod -n nginx \
  -o jsonpath='{.spec.containers[*].name}'
```

## 7. Execute commands in individual containers

Nginx:

```bash
kubectl exec -it -n nginx multi-container-pod -c nginx -- /bin/sh
```

Sidecar:

```bash
kubectl exec -it -n nginx multi-container-pod -c sidecar -- sh
```

The `-c` option selects the target container.

## 8. Verify shared networking

Enter the sidecar:

```bash
kubectl exec -it -n nginx multi-container-pod -c sidecar -- sh
```

Request the Nginx application:

```bash
wget -qO- http://127.0.0.1:80
```

A successful response demonstrates that containers in the same Pod share localhost networking.

## 9. Important concepts

- Containers in a Pod share one network namespace.
- Containers share the same Pod IP.
- Containers use the same port space.
- Explicit volume mounts are required for shared files.
- Containers in the same Pod are scheduled on the same Node.
- Containers have coordinated Pod lifecycle management.
- Each container still has its own filesystem and resource configuration.

## 10. Useful commands

```bash
kubectl get pods -n nginx

kubectl describe pod multi-container-pod -n nginx

kubectl logs multi-container-pod -n nginx -c nginx

kubectl logs multi-container-pod -n nginx -c sidecar

kubectl exec -it -n nginx multi-container-pod -c sidecar -- sh
```

## 11. Cleanup

```bash
kubectl delete -f 02-pods/manifests/multi-container-pod.yml
```

