# Kubernetes Troubleshooting — Complete Practical Guide

## 1. What is Kubernetes Troubleshooting?

Kubernetes troubleshooting is the process of identifying, investigating and resolving problems occurring inside a Kubernetes cluster and its resources.

A DevOps Engineer should understand:

1. What is failing?
2. Where is it failing?
3. Why is it failing?
4. How can we verify the root cause?
5. How can we fix it?
6. How can we prevent it from happening again?

## 2. Troubleshooting Architecture

```text
          Application Issue
                 |
                 v
          kubectl get pods
                 |
                 v
        Identify Pod Status
                 |
                 v
         kubectl describe
                 |
                 v
          Check Events
                 |
                 v
          Check Logs
                 |
                 v
       Identify Root Cause
                 |
                 v
           Apply Fix
                 |
                 v
          Verify Solution
```

## 3. Golden Troubleshooting Commands

These are the first commands to use when investigating an issue.

### Check all Pods

```bash
kubectl get pods -A
```

### Check Pod details

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

### Check logs

```bash
kubectl logs POD_NAME -n NAMESPACE
```

### Follow logs

```bash
kubectl logs -f POD_NAME -n NAMESPACE
```

### Check previous container logs

```bash
kubectl logs POD_NAME -n NAMESPACE --previous
```

### Check events

```bash
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

### Check nodes

```bash
kubectl get nodes -o wide
```

### Check resource usage

```bash
kubectl top nodes
kubectl top pods -A
```

Note: `kubectl top` requires Metrics Server to be installed and working.

---

# 4. Common Kubernetes Pod Problems

## 4.1 Pending

### What is Pending?

A Pod remains Pending when Kubernetes has accepted the Pod but it has not yet become fully scheduled and running.

### Possible reasons

- Insufficient CPU.
- Insufficient memory.
- No suitable node.
- Node selector mismatch.
- Untolerated taints.
- PersistentVolumeClaim not bound.
- Scheduling constraints.

### Troubleshooting

```bash
kubectl get pods -n NAMESPACE
kubectl describe pod POD_NAME -n NAMESPACE
kubectl get nodes
kubectl get events -n NAMESPACE
```

### Common fix

If resources are insufficient, review CPU and memory requests, available node capacity and scheduling constraints.

Do not blindly reduce resource requests without understanding application requirements.

## 4.2 ImagePullBackOff

### What is ImagePullBackOff?

Kubernetes is unable to pull the requested container image and is retrying with backoff.

### Possible reasons

- Incorrect image name.
- Invalid image tag.
- Private registry authentication failure.
- Registry unavailable.
- Network or DNS problem.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

Check the Events section for image pull errors.

### Common fix

Verify image name and tag:

```yaml
containers:
  - name: nginx
    image: nginx:1.27
```

For a private registry, configure the appropriate imagePullSecret.

## 4.3 ErrImagePull

### What is ErrImagePull?

The container image pull operation has failed.

ImagePullBackOff generally follows repeated image pull failures.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

Check:

- Image repository.
- Image tag.
- Registry access.
- Credentials.
- Registry availability.

## 4.4 CrashLoopBackOff

### What is CrashLoopBackOff?

A container repeatedly starts, crashes and gets restarted. Kubernetes progressively delays restart attempts.

### Possible reasons

- Application startup error.
- Invalid configuration.
- Missing environment variables.
- Database connection failure.
- Incorrect startup command.
- Application process exits unexpectedly.

### Troubleshooting

```bash
kubectl get pods -n NAMESPACE
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE --previous
```

### Common fix

Inspect the application logs and identify why its main process exits.

Do not assume that restarting the Pod fixes the underlying problem.

## 4.5 CreateContainerConfigError

### What is it?

Kubernetes cannot construct the container configuration.

### Possible reasons

- Missing ConfigMap.
- Missing Secret.
- Invalid environment variable reference.
- Missing referenced configuration object.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
kubectl get configmaps -n NAMESPACE
kubectl get secrets -n NAMESPACE
```

Verify that referenced configuration resources exist.

## 4.6 OOMKilled

### What is OOMKilled?

A container has been terminated because it exceeded its available memory limit or was selected by the system's out-of-memory mechanism.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
kubectl get pod POD_NAME -n NAMESPACE -o yaml
kubectl top pod POD_NAME -n NAMESPACE
```

### Common fix

Review memory requests and limits based on actual workload usage.

Example:

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "500m"
```

## 4.7 Init:Error / Init:CrashLoopBackOff

### What is it?

An ordinary init container failed to complete successfully.

Application containers cannot start until all ordinary init containers complete successfully.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE -c INIT_CONTAINER_NAME
kubectl logs POD_NAME -n NAMESPACE -c INIT_CONTAINER_NAME --previous
```

Check the init container command, image, permissions and dependencies.

---

# 5. Application Networking Problems

## 5.1 Service Not Accessible

### Possible reasons

- Service selector does not match Pod labels.
- Incorrect targetPort.
- Application is not listening on the expected port.
- Pod is not ready.
- NetworkPolicy blocks traffic.

### Troubleshooting

```bash
kubectl get services -n NAMESPACE
kubectl describe service SERVICE_NAME -n NAMESPACE
kubectl get endpoints SERVICE_NAME -n NAMESPACE
kubectl get pods --show-labels -n NAMESPACE
```

Also inspect EndpointSlices:

```bash
kubectl get endpointslices -n NAMESPACE
```

### Common fix

Compare Service selectors with Pod labels.

Example:

Service:

```yaml
selector:
  app: nginx
```

Pod:

```yaml
labels:
  app: nginx
```

Both must match.

## 5.2 DNS Resolution Failure

### What is DNS?

Kubernetes DNS allows Pods to discover Services using DNS names.

Example:

```text
my-service.my-namespace.svc.cluster.local
```

### Troubleshooting

```bash
kubectl get services -A
kubectl get pods -n kube-system
kubectl get configmap coredns -n kube-system
```

Run a DNS test from a suitable debugging Pod:

```bash
nslookup kubernetes.default.svc.cluster.local
```

Investigate CoreDNS health, DNS configuration, network connectivity and policies.

## 5.3 Connection Refused

### Possible reasons

- Application is not running.
- Wrong container port.
- Wrong Service targetPort.
- Application listens only on localhost instead of the Pod network interface.
- Application has crashed.

### Troubleshooting

```bash
kubectl logs POD_NAME -n NAMESPACE
kubectl describe pod POD_NAME -n NAMESPACE
kubectl describe service SERVICE_NAME -n NAMESPACE
```

Verify the actual listening port inside the container.

---

# 6. Storage Problems

## 6.1 PVC Pending

### What is PVC?

PersistentVolumeClaim is a request for persistent storage.

### Possible reasons

- No matching PersistentVolume.
- StorageClass unavailable.
- Dynamic provisioner failure.
- Storage capacity or topology constraints.

### Troubleshooting

```bash
kubectl get pvc -A
kubectl describe pvc PVC_NAME -n NAMESPACE
kubectl get pv
kubectl get storageclass
```

Inspect the PVC Events section.

## 6.2 FailedMount

### What is FailedMount?

Kubernetes cannot successfully mount the requested volume into a Pod.

### Possible reasons

- Missing Secret or ConfigMap.
- Storage attachment failure.
- Incorrect volume reference.
- Permissions issue.
- Volume provisioning failure.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
kubectl get pvc -n NAMESPACE
kubectl get pv
kubectl get events -n NAMESPACE
```

---

# 7. Node Problems

## 7.1 Node NotReady

### What is NotReady?

A node is not currently reporting itself as ready to run workloads.

### Possible reasons

- Kubelet failure.
- Node network problem.
- Container runtime problem.
- Resource pressure.
- Node connectivity issue.

### Troubleshooting

```bash
kubectl get nodes
kubectl describe node NODE_NAME
kubectl get pods -n kube-system -o wide
```

On a Linux node, investigate:

```bash
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100 --no-pager
```

These host commands apply when you have access to the actual Linux node.

## 7.2 MemoryPressure

Node memory availability is insufficient for normal scheduling and workload operation.

Check:

```bash
kubectl describe node NODE_NAME
kubectl top nodes
kubectl top pods -A
```

## 7.3 DiskPressure

The node is experiencing disk or inode pressure.

Check:

```bash
kubectl describe node NODE_NAME
```

On a Linux node:

```bash
df -h
df -i
```

Investigate container images, logs, temporary files and ephemeral storage usage before cleanup.

---

# 8. Probe Problems

## 8.1 Liveness Probe Failure

Liveness probes determine whether a container should be restarted.

Possible reasons:

- Application deadlock.
- Wrong health-check endpoint.
- Excessively aggressive probe configuration.
- Application is unable to respond.

## 8.2 Readiness Probe Failure

Readiness probes determine whether a container is ready to receive traffic.

A failed readiness probe removes the Pod from the ready endpoints of its Service.

The container is not restarted merely because its readiness probe fails.

## 8.3 Startup Probe Failure

Startup probes protect slow-starting applications.

If the startup probe repeatedly fails beyond its configured threshold, Kubernetes restarts the container.

### Troubleshooting

```bash
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE
```

Review:

- Probe path.
- Port.
- Initial delay.
- Period.
- Timeout.
- Failure threshold.

---

# 9. Debugging Workflow — Real-World Approach

When an application is unavailable, follow this sequence.

### Step 1: Check cluster

```bash
kubectl get nodes
```

### Step 2: Check application Pods

```bash
kubectl get pods -n NAMESPACE -o wide
```

### Step 3: Inspect unhealthy Pod

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

### Step 4: Read logs

```bash
kubectl logs POD_NAME -n NAMESPACE
```

### Step 5: Check previous logs if it crashed

```bash
kubectl logs POD_NAME -n NAMESPACE --previous
```

### Step 6: Inspect Service

```bash
kubectl get services -n NAMESPACE
kubectl describe service SERVICE_NAME -n NAMESPACE
```

### Step 7: Inspect events

```bash
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

### Step 8: Verify the fix

```bash
kubectl get pods -n NAMESPACE
kubectl get services -n NAMESPACE
```

---

# 10. Production Troubleshooting Best Practices

1. Start with observation before making changes.
2. Identify the affected namespace and workload.
3. Check recent events and application logs.
4. Understand resource ownership before deleting Pods.
5. Avoid changing multiple things simultaneously.
6. Use metrics and dashboards to identify resource problems.
7. Preserve logs and evidence during incident investigation.
8. Use controlled rollbacks when appropriate.
9. Verify recovery after every fix.
10. Document root cause and preventive actions.

Useful production tools:

- Prometheus — Metrics collection.
- Grafana — Monitoring dashboards.
- Loki — Log aggregation.
- OpenTelemetry — Observability instrumentation.
- Kubernetes Events — Cluster event information.

## Learning Principle

Never fix a Kubernetes problem based only on its STATUS.

Understand the underlying cause using `describe`, `logs`, `events`, metrics and application behavior.

**Goal:** Identify the root cause, apply the smallest safe fix and verify recovery.