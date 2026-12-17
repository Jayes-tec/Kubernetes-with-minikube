# Kubernetes Pod Lifecycle

## 1. Introduction

Pod Lifecycle describes the different phases and state transitions a Pod experiences from creation to termination.

Kubernetes continuously observes the actual state of Pods and works towards maintaining the desired state.

## 2. Pod Lifecycle Phases

Kubernetes defines five Pod phases:

| Phase | Description |
|---|---|
| Pending | Pod has been accepted but required setup is incomplete |
| Running | Pod is bound to a Node and at least one container is running or starting |
| Succeeded | All containers terminated successfully |
| Failed | All containers terminated and at least one failed |
| Unknown | Kubernetes cannot determine the Pod's current state |

## 3. Pod Lifecycle Flow

```text
        Pod Creation
             |
             v
          Pending
             |
             v
       Node Assigned
             |
             v
     Container Startup
             |
             v
          Running
          /     \
         /       \
        v         v
   Succeeded    Failed
```

This is a simplified flow. A Pod may remain Pending for an extended period, transition to Unknown in exceptional situations, or be deleted while running.

## 4. Pod Phase vs Container State

Pod phase and container state are different concepts.

### Pod phases

- Pending
- Running
- Succeeded
- Failed
- Unknown

### Container states

- Waiting
- Running
- Terminated

Example:

```text
Pod: nginx-pod
Phase: Running

Container:
  Name: nginx
  State: Running
```

A Pod can be Running while one of its containers is waiting or restarting, provided the Pod has multiple containers and at least one is running or starting.

## 5. Container Waiting Reasons

Common waiting reasons include:

| Reason | Meaning |
|---|---|
| ContainerCreating | Container is being prepared |
| ImagePullBackOff | Image pull repeatedly failed |
| ErrImagePull | Image could not be pulled |
| CrashLoopBackOff | Container repeatedly exits and Kubernetes is delaying another restart |

CrashLoopBackOff is a container waiting reason, not a Pod phase.

## 6. Practical 1 — Inspect Existing Pod

First check the cluster:

```bash
minikube status
```

List Pods:

```bash
kubectl get pods
```

Inspect the Nginx Pod:

```bash
kubectl describe pod nginx-pod -n nginx
```

Check its phase:

```bash
kubectl get pod nginx-pod -n nginx \
  -o jsonpath='{.status.phase}'
```

Inspect container states:

```bash
kubectl get pod nginx-pod -n nginx -o yaml
```

Look for:

- status.phase
- status.containerStatuses
- state
- lastState
- restartCount

## 7. Practical 2 — Create a Successfully Completed Pod

Create:

`manifests/completed-pod.yml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: completed-pod

spec:
  restartPolicy: Never

  containers:
    - name: task
      image: busybox:1.36
      command:
        - sh
        - -c
        - "echo Task completed successfully; sleep 5"
```

Apply:

```bash
kubectl apply -f 02-pods/manifests/completed-pod.yml
```

Observe:

```bash
kubectl get pods -w
```

After the container finishes, expected phase:

```text
NAME            READY   STATUS      RESTARTS
completed-pod   0/1     Completed   0
```

The actual Pod phase is Succeeded.

Verify:

```bash
kubectl get pod completed-pod \
  -o jsonpath='{.status.phase}'
```

Expected:

```text
Succeeded
```

Inspect logs:

```bash
kubectl logs completed-pod
```

Expected:

```text
Task completed successfully
```

## 8. Practical 3 — Create a Failed Pod

Create:

`manifests/failed-pod.yml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: failed-pod

spec:
  restartPolicy: Never

  containers:
    - name: failing-task
      image: busybox:1.36
      command:
        - sh
        - -c
        - "echo Simulating failure; exit 1"
```

Apply:

```bash
kubectl apply -f 02-pods/manifests/failed-pod.yml
```

Inspect:

```bash
kubectl get pods
```

Expected phase:

```text
NAME         READY   STATUS   RESTARTS
failed-pod   0/1     Error    0
```

The Pod phase should be Failed.

Verify:

```bash
kubectl get pod failed-pod \
  -o jsonpath='{.status.phase}'
```

Expected:

```text
Failed
```

Inspect logs:

```bash
kubectl logs failed-pod
```

Inspect container termination details:

```bash
kubectl describe pod failed-pod
```

Look for the termination exit code. Exit code 1 indicates that the command failed.

## 9. Practical 4 — Observe Container Restart

Create:

`manifests/restart-pod.yml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: restart-pod

spec:
  restartPolicy: Always

  containers:
    - name: restart-container
      image: busybox:1.36
      command:
        - sh
        - -c
        - "echo Container starting; exit 1"
```

Apply:

```bash
kubectl apply -f 02-pods/manifests/restart-pod.yml
```

Watch:

```bash
kubectl get pods -w
```

Inspect restart count:

```bash
kubectl get pod restart-pod
```

Inspect the container's previous logs:

```bash
kubectl logs restart-pod --previous
```

The container repeatedly exits, and Kubernetes attempts to restart it according to the Always restart policy.

After repeated failures, you may observe CrashLoopBackOff.

## 10. Important Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get pods -w` | Watch Pod changes |
| `kubectl describe pod NAME` | Inspect Pod details and events |
| `kubectl get pod NAME -o yaml` | Inspect full Pod information |
| `kubectl logs NAME` | Read container logs |
| `kubectl logs NAME --previous` | Read previous container instance logs |
| `kubectl get events` | Inspect cluster events |

## 11. Important Notes

1. A Pod phase is not the same as a container state.
2. Running does not guarantee application health.
3. CrashLoopBackOff is not a Pod phase.
4. A Pod with restartPolicy Always can remain in Running phase while its container repeatedly restarts.
5. Succeeded and Failed Pods are terminal phases.
6. A standalone Pod is not automatically recreated after deletion.
7. Controllers such as Deployments manage desired Pod replicas.

## 12. Cleanup

Delete the practical Pods:

```bash
kubectl delete -f 02-pods/manifests/completed-pod.yml
kubectl delete -f 02-pods/manifests/failed-pod.yml
kubectl delete -f 02-pods/manifests/restart-pod.yml
```

Verify:

```bash
kubectl get pods
```

**Module Outcome:** Understand how Kubernetes reports Pod lifecycle and how to investigate container startup, completion and failure.