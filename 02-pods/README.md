# Kubernetes Pods — Complete Practical Guide

## 1. Introduction

A Pod is the smallest deployable unit in Kubernetes.

A Pod represents one or more containers that share certain resources, including network identity and optionally mounted storage volumes.

Kubernetes does not normally deploy containers directly. Instead, it schedules and manages Pods on worker nodes.

### Learning objectives

By completing this module, you will understand:

- What a Pod is and why Kubernetes uses Pods.
- Difference between Containers, Pods and Nodes.
- What exists inside a Pod.
- Single-container and multi-container Pods.
- Pod networking and shared storage.
- Pod lifecycle and phases.
- Pod creation using YAML.
- Pod inspection, logs and debugging.
- Resource requests and limits.
- Health checks and restart policies.
- Pod deletion and recreation behaviour.
- Why Deployments are preferred over standalone Pods in most application deployments.

---

## 2. What is a Pod?

A Pod is the smallest deployable object in the Kubernetes API.

It acts as a logical host for one or more containers.

Example:

```text
Kubernetes Cluster
       |
       v
   Worker Node
       |
       v
      Pod
       |
       +---- Container 1
       |
       +---- Container 2 (optional)
```

A Pod can contain:

1. One application container.
2. Multiple tightly coupled containers.
3. Init containers that execute before application containers.
4. Sidecar containers that provide supporting functionality.

A single-container Pod is the most common pattern.

### Why does Kubernetes use Pods?

Kubernetes needs a way to manage containers that belong together.

For example, an application container and a supporting proxy may need:

- The same network namespace.
- Communication through localhost.
- Shared storage.
- Coordinated lifecycle management.

A Pod provides this shared execution environment.

---

## 3. Container vs Pod vs Node

| Component | Meaning |
|---|---|
| Container | Runs an application process in an isolated environment |
| Pod | Kubernetes unit that hosts one or more containers |
| Node | Machine that runs Kubernetes Pods |
| Cluster | Collection of Kubernetes control plane and worker infrastructure |

Example:

```text
Kubernetes Cluster
|
+-- Worker Node 1
|   |
|   +-- Pod 1
|   |   |
|   |   +-- Nginx Container
|   |
|   +-- Pod 2
|       |
|       +-- Node.js Container
|
+-- Worker Node 2
    |
    +-- Pod 3
        |
        +-- PostgreSQL Container
```

Important: A Pod is not a virtual machine. It is a Kubernetes workload unit whose containers run using the node's container runtime.

---

## 4. What is inside a Pod?

A Pod consists of several important elements.

### 4.1 Application containers

These run the actual application.

Examples:

- Nginx
- Node.js
- Python
- Java
- PostgreSQL

Each container has its own container filesystem and process environment.

### 4.2 Shared network namespace

Containers in the same Pod share a network namespace.

This means:

- They share the same Pod IP address.
- They can communicate using localhost.
- They share the same network port space.

Example:

```text
Pod IP: 10.244.0.5
|
+-- Node.js Container
|   +-- Application listens on port 3000
|
+-- Sidecar Container
    +-- Can access localhost:3000
```

Two containers in the same Pod cannot normally listen on the same IP and port simultaneously because they share the network namespace.

### 4.3 Volumes

A Pod can define volumes and mount them into one or more containers.

Volumes can provide shared files between containers or persistent storage, depending on the volume type and configuration.

Important: Containers do not automatically share their filesystems. Shared storage must be explicitly configured and mounted.

### 4.4 Pod sandbox and infrastructure container

Container runtimes create a Pod sandbox to establish the Pod's shared execution environment.

Some implementations use a pause container to maintain the shared namespaces.

This is an implementation detail; developers generally do not create or manage it manually.

---

## 5. Types of Containers in a Pod

### 5.1 Application Container

Runs the primary application.

Example: Node.js backend.

### 5.2 Sidecar Container

Provides supporting functionality alongside the main application.

Examples:

- Log collection.
- Proxy functionality.
- Telemetry collection.

### 5.3 Init Container

Runs initialization tasks before application containers start.

Examples:

- Waiting for a dependency.
- Downloading required configuration.
- Performing initialization tasks.

Init containers normally execute to completion before regular application containers start.

### 5.4 Ephemeral Container

Used for temporary debugging of an existing Pod.

It is useful when the original application container does not contain debugging tools.

---

## 6. Pod Networking

Every Pod receives its own IP address within the cluster network.

Example:

```text
Worker Node
|
+-- Pod A
|   +-- IP: 10.244.0.5
|
+-- Pod B
    +-- IP: 10.244.0.6
```

Pods can communicate with each other using their IP addresses, subject to cluster networking and NetworkPolicy configuration.

However, Pod IPs are generally not stable across Pod recreation.

This is why Kubernetes Services are used to provide stable networking.

We will study Services in Module 04.

---

## 7. Pod Lifecycle

Kubernetes reports the lifecycle phase of a Pod.

| Phase | Meaning |
|---|---|
| Pending | Pod has been accepted but one or more containers are not yet running |
| Running | Pod has been bound to a node and at least one container is running or starting |
| Succeeded | All containers completed successfully |
| Failed | All containers terminated and at least one failed |
| Unknown | Pod state cannot be determined |

Important distinctions:

- Running does not necessarily mean the application is healthy.
- A container can restart while its Pod remains in Running phase.
- CrashLoopBackOff is a container waiting reason, not a Pod phase.

---

## 8. First Practical: Create an Nginx Pod

We will create our first Pod using Nginx.

### Step 1: Verify Minikube

```bash
minikube status
```

### Step 2: Verify Kubernetes nodes

```bash
kubectl get nodes
```

### Step 3: Create the manifest

Create a file:

`manifests/nginx-pod.yaml`

The YAML is provided separately in this module.

### Step 4: Apply the manifest

```bash
kubectl apply -f manifests/nginx-pod.yaml
```

### Step 5: Verify the Pod

```bash
kubectl get pods
```

### Step 6: Get detailed information

```bash
kubectl describe pod nginx-pod
```

### Step 7: View Pod IP and node

```bash
kubectl get pod nginx-pod -o wide
```

### Step 8: View Pod YAML

```bash
kubectl get pod nginx-pod -o yaml
```

### Step 9: View container logs

```bash
kubectl logs nginx-pod
```

### Step 10: Execute a command inside the container

```bash
kubectl exec nginx-pod -- nginx -v
```

### Step 11: Access Nginx locally

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Open:

`http://localhost:8080`

Keep the port-forward terminal running while testing.

Stop port forwarding with Ctrl+C.

---

## 9. Understanding kubectl Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get pods -o wide` | Show additional Pod information |
| `kubectl describe pod NAME` | Show detailed Pod information and events |
| `kubectl get pod NAME -o yaml` | Display complete Pod specification and status |
| `kubectl logs NAME` | Display container logs |
| `kubectl logs NAME -f` | Stream container logs |
| `kubectl exec NAME -- COMMAND` | Execute a command in a container |
| `kubectl delete pod NAME` | Delete a Pod |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Inspect recent cluster events |

---

## 10. Multi-container Pods

A multi-container Pod contains more than one container.

Containers can communicate using localhost and can mount the same configured volumes.

Common patterns include:

- Sidecar pattern.
- Adapter pattern.
- Ambassador pattern.

We will implement a two-container Pod in:

`manifests/multi-container-pod.yaml`

Do not combine unrelated applications into one Pod merely because they belong to the same website. Containers should share a Pod when they have a strong operational relationship.

---

## 11. Pod Storage

Containers have their own filesystems.

If two containers need to share files, define a Volume in the Pod specification and mount it in both containers.

Common volume types:

- emptyDir
- configMap
- secret
- persistentVolumeClaim

We will implement shared storage in:

`manifests/pod-with-volume.yaml`

Important:

An emptyDir volume exists for the lifetime of the Pod. It is not permanent storage across Pod recreation.

Persistent storage requires an appropriate persistent volume mechanism.

---

## 12. Resource Requests and Limits

Kubernetes supports resource requests and limits for containers.

### Requests

The amount of CPU and memory Kubernetes uses when scheduling a Pod.

### Limits

The maximum CPU and memory a container is allowed to consume, subject to Kubernetes resource enforcement.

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

CPU units:

- `100m` = 0.1 CPU.
- `500m` = 0.5 CPU.
- `1000m` = 1 CPU.

Memory units:

- `128Mi` = 128 mebibytes.
- `1Gi` = 1024 mebibytes.

---

## 13. Health Checks

Kubernetes supports three important probe types.

| Probe | Purpose |
|---|---|
| Liveness | Checks whether a container should be restarted |
| Readiness | Checks whether a container should receive normal Service traffic |
| Startup | Allows slow-starting applications additional time to initialize |

These checks are configured inside the container specification.

We will implement probes in a later Pod practical.

---

## 14. Restart Policy

Pod restart policy determines how Kubernetes handles terminated containers.

Available values:

| Policy | Behaviour |
|---|---|
| Always | Restart containers whenever they terminate |
| OnFailure | Restart containers when they fail |
| Never | Do not restart terminated containers |

For ordinary Pods, the default restart policy is Always.

Jobs commonly use OnFailure or Never.

---

## 15. Why Standalone Pods Are Not Usually Used for Production Deployments

A standalone Pod is not automatically recreated by Kubernetes if it is deleted or its node fails.

For production workloads, we generally use higher-level controllers.

Example:

```text
Deployment
    |
    v
ReplicaSet
    |
    +-- Pod 1
    +-- Pod 2
    +-- Pod 3
```

Deployment manages the desired number of Pod replicas and supports rolling updates and rollbacks.

We will learn Deployments in Module 03.

---

## 16. Troubleshooting Common Pod Problems

### Pending

Possible reasons:

- Insufficient CPU or memory.
- Scheduling constraints.
- Storage not available.
- No suitable node.

Commands:

```bash
kubectl describe pod POD_NAME
kubectl get events --sort-by=.metadata.creationTimestamp
```

### ImagePullBackOff

Possible reasons:

- Incorrect image name.
- Image tag does not exist.
- Registry authentication failure.
- Network access problem.

Commands:

```bash
kubectl describe pod POD_NAME
```

### CrashLoopBackOff

Possible reasons:

- Application exits repeatedly.
- Incorrect startup command.
- Missing configuration.
- Application dependency failure.

Commands:

```bash
kubectl logs POD_NAME
kubectl logs POD_NAME --previous
kubectl describe pod POD_NAME
```

### CreateContainerConfigError

Possible reasons:

- Missing ConfigMap.
- Missing Secret.
- Invalid container configuration.

Command:

```bash
kubectl describe pod POD_NAME
```

---

## 17. Cleanup

Delete the Nginx Pod:

```bash
kubectl delete -f manifests/nginx-pod.yaml
```

Verify deletion:

```bash
kubectl get pods
```

Stop the local Kubernetes cluster when finished:

```bash
minikube stop
```

---

## 18. Practice Exercises

Complete these exercises independently after understanding the concepts.

1. Create an Nginx Pod using YAML.
2. Create a Pod using the imperative `kubectl run` command.
3. Compare imperative and declarative Pod creation.
4. Inspect a Pod using `kubectl describe`.
5. Find the Pod IP address.
6. View application logs.
7. Execute a command inside the container.
8. Access Nginx using port-forward.
9. Create a Pod with an invalid image name and investigate ImagePullBackOff.
10. Create a Pod with an invalid command and investigate its failure.
11. Delete a standalone Pod and observe what happens.
12. Compare the behaviour of a standalone Pod with a Deployment-managed Pod.

---

## 19. Module Completion Checklist

- [ ] Understand what a Pod is.
- [ ] Understand Container vs Pod vs Node.
- [ ] Understand Pod networking.
- [ ] Understand shared volumes.
- [ ] Understand init and sidecar containers.
- [ ] Understand Pod lifecycle phases.
- [ ] Create a Pod using YAML.
- [ ] Inspect Pod details.
- [ ] Read container logs.
- [ ] Execute commands inside containers.
- [ ] Use port-forwarding.
- [ ] Understand requests and limits.
- [ ] Understand restart policies.
- [ ] Troubleshoot common Pod errors.
- [ ] Understand why Deployments are preferred for production.

**Module Goal:** Become comfortable creating, inspecting, debugging and understanding Kubernetes Pods before moving to ReplicaSets and Deployments.