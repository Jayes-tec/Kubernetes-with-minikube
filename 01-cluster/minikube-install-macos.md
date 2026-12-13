# Minikube Installation Guide on macOS

## 1. Introduction

This guide explains how to install and configure Minikube and kubectl on macOS using Docker Desktop as the container driver.

It covers both:
- Intel-based Mac (x86_64 / amd64)
- Apple Silicon Mac (M1, M2, M3, M4 and newer ARM64 processors)

By the end of this guide, you will have a working local Kubernetes cluster on your Mac.

### 1.1 What are we installing?

| Tool | Purpose |
|---|---|
| Docker Desktop | Provides Docker Engine and container runtime environment |
| Minikube | Creates and manages a local Kubernetes cluster |
| kubectl | CLI tool to communicate with the Kubernetes API Server |
| Homebrew | Package manager used to install tools on macOS |

### 1.2 Architecture overview

```text
                    macOS
                      |
          +-----------+-----------+
          |                       |
       Terminal                Docker Desktop
          |                       |
    +-----+------+                |
    |            |                |
 Minikube      kubectl             |
    |            |                |
    |            +------ API -----+
    |                    |
    +--------------------+
              |
       Kubernetes Cluster
              |
       Docker Container
              |
    +---------+----------+
    |                    |
 Control Plane        Worker Node
    |                    |
    |                    |
 API Server          Kubelet
 Scheduler           Container Runtime
 Controller Manager  Pods
 etcd
```

**Note:** With the Docker driver, Minikube runs its Kubernetes node inside a Docker container. In the default single-node setup, control-plane and workload components run on that node.

---

## 2. System Requirements

Before installation, ensure that your Mac meets the following requirements.

| Requirement | Recommended |
|---|---|
| Operating System | Supported macOS version |
| CPU | 2 CPUs or more |
| RAM | At least 4 GB available; 8 GB or more recommended |
| Disk Space | At least 20 GB free |
| Internet | Required for downloading images and packages |
| Container Runtime | Docker Desktop |

Minikube's documented baseline includes 2 CPUs, 2 GB of free memory and 20 GB of free disk space.

Docker Desktop requires at least 4 GB RAM. Check its current macOS compatibility requirements before installation.

### 2.1 Identify your Mac architecture

Open Terminal and execute:

```bash
uname -m
```

Possible outputs:

```text
arm64
```

This means you are using Apple Silicon.

```text
x86_64
```

This means you are using an Intel-based Mac.

Check macOS version:

```bash
sw_vers
```

Check CPU information:

```bash
sysctl -n hw.ncpu
```

Check physical memory:

```bash
sysctl -n hw.memsize
```

Check available disk space:

```bash
df -h /
```

---

## 3. Install Homebrew

Homebrew is a package manager for macOS.

It makes installing, updating and managing developer tools easier.

### 3.1 Check whether Homebrew is already installed

```bash
brew --version
```

If Homebrew is installed, you will see its version.

If the command is not found, install Homebrew.

### 3.2 Install Homebrew

Run the official installation command from the Homebrew website:

https://brew.sh/

After installation, configure the Homebrew PATH if the installer instructs you to do so.

Common Homebrew locations:

| Architecture | Default Homebrew location |
|---|---|
| Apple Silicon | `/opt/homebrew` |
| Intel | `/usr/local` |

Verify installation:

```bash
brew --version
```

Update Homebrew package metadata:

```bash
brew update
```

---

## 4. Install Docker Desktop

Docker Desktop provides Docker Engine, Docker CLI, Docker Compose and other container development tools.

Minikube will use Docker as its driver to create the Kubernetes node.

### 4.1 Download Docker Desktop

Official download page:

https://docs.docker.com/desktop/setup/install/mac-install/

Choose the correct installer:

- Mac with Apple Silicon
- Mac with Intel chip

### 4.2 Install Docker Desktop

1. Open the downloaded `Docker.dmg` file.
2. Drag Docker into the Applications folder.
3. Open Applications.
4. Start Docker Desktop.
5. Accept the required terms and complete the initial setup.
6. Wait until Docker Desktop reports that its engine is running.

### 4.3 Verify Docker installation

Open Terminal:

```bash
docker --version
```

Check Docker client and server:

```bash
docker version
```

Check Docker information:

```bash
docker info
```

Check running containers:

```bash
docker ps
```

Check the container operating system:

```bash
docker info --format '{{.OSType}}'
```

Expected output:

```text
linux
```

**Important:** Docker Desktop's GUI and Docker Engine are different. The GUI window does not need to remain visible, but the Docker Engine must be running for Minikube to use the Docker driver.

---

## 5. Install Minikube

Minikube is a local Kubernetes distribution that makes it easy to learn and develop applications using Kubernetes.

We will install it using Homebrew.

### 5.1 Install Minikube

```bash
brew install minikube
```

### 5.2 Verify installation

```bash
minikube version
```

Expected output format:

```text
minikube version: vX.Y.Z
```

Check where Minikube is installed:

```bash
which minikube
```

---

## 6. Install kubectl

kubectl is the command-line tool used to communicate with the Kubernetes API Server.

We use kubectl to create, inspect, update and delete Kubernetes resources.

### 6.1 Install kubectl

```bash
brew install kubectl
```

### 6.2 Verify installation

```bash
kubectl version --client
```

Check its installation path:

```bash
which kubectl
```

### 6.3 Check installed tools

```bash
brew list --versions minikube kubectl
```

**Version compatibility:** kubectl should be within one minor version of the Kubernetes cluster version.

---

## 7. Start the Kubernetes Cluster

Before starting Minikube, ensure Docker Desktop is running and the Docker Engine is accessible.

### 7.1 Start Minikube

```bash
minikube start --driver=docker --cpus=2 --memory=3072
```

### 7.2 Understand the command

| Argument | Meaning |
|---|---|
| `minikube start` | Creates or starts the Minikube cluster |
| `--driver=docker` | Uses Docker as the infrastructure driver |
| `--cpus=2` | Allocates 2 CPUs to the Minikube node |
| `--memory=3072` | Configures approximately 3 GB of memory for the node |

Minikube will download the required base image and Kubernetes components during the first startup.

**Note:** First startup may take time because required container images need to be downloaded. Later startups are generally faster because images are cached.

---

## 8. Verify the Kubernetes Cluster

After Minikube successfully starts, execute the following commands.

### 8.1 Check Minikube status

```bash
minikube status
```

This displays the status of the Minikube host, kubelet and API Server.

### 8.2 Check Kubernetes contexts

```bash
kubectl config get-contexts
```

### 8.3 Check the current context

```bash
kubectl config current-context
```

Expected output for the default cluster:

```text
minikube
```

### 8.4 Check Kubernetes nodes

```bash
kubectl get nodes
```

Expected output format:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   v...
```

### 8.5 Check Pods in all namespaces

```bash
kubectl get pods -A
```

This displays Pods running across all Kubernetes namespaces, including system components.

### 8.6 Check cluster information

```bash
kubectl cluster-info
```

### 8.7 Check namespaces

```bash
kubectl get namespaces
```

### 8.8 Check API Server readiness

```bash
kubectl get --raw='/readyz?verbose'
```

A successful readiness check reports the API Server's health checks as successful.

---

## 9. Understand kubeconfig

When Minikube starts successfully, it configures kubectl to communicate with the cluster.

The default kubeconfig location on macOS is:

```text
~/.kube/config
```

To inspect available contexts:

```bash
kubectl config get-contexts
```

To switch to Minikube:

```bash
kubectl config use-context minikube
```

To inspect the current context:

```bash
kubectl config current-context
```

**Security warning:** Never commit kubeconfig credentials or certificates to a public GitHub repository.

---

## 10. Useful Minikube Commands

| Command | Purpose |
|---|---|
| `minikube start` | Start an existing cluster or create one |
| `minikube stop` | Stop the cluster |
| `minikube status` | Check cluster status |
| `minikube pause` | Pause Kubernetes resources |
| `minikube unpause` | Resume paused resources |
| `minikube delete` | Delete the cluster |
| `minikube dashboard` | Open Kubernetes Dashboard |
| `minikube ip` | Display Minikube node IP |
| `minikube logs` | Display Minikube logs |
| `minikube profile list` | List Minikube profiles |

### 10.1 Stop the cluster

```bash
minikube stop
```

This stops the local Kubernetes node and releases its running resources while preserving the cluster for later use.

### 10.2 Start the cluster again

```bash
minikube start
```

### 10.3 Delete the cluster

```bash
minikube delete
```

**Warning:** Deleting a cluster removes its local Kubernetes resources and cluster data. Do not use this as a normal shutdown command.

---

## 11. Access Applications Running in Minikube

After creating a Kubernetes Service, you may need to access the application from your Mac.

For example:

```bash
minikube service <service-name> --url
```

This provides a URL for accessing the selected Service.

For a LoadBalancer Service, you can use:

```bash
minikube tunnel
```

Keep the tunnel process running while you need that LoadBalancer access.

---

## 12. Troubleshooting

### Problem 1: Docker daemon is not running

Possible error:

```text
Cannot connect to the Docker daemon
```

Solution:

1. Open Docker Desktop.
2. Wait until Docker Engine is running.
3. Verify:

```bash
docker version
docker info
```

Then retry:

```bash
minikube start --driver=docker
```

### Problem 2: Minikube command not found

Check:

```bash
which minikube
```

Try:

```bash
brew reinstall minikube
```

If Homebrew cannot locate its binaries, check the PATH configuration for your Mac architecture.

### Problem 3: kubectl cannot connect to localhost:8080

Possible error:

```text
The connection to the server localhost:8080 was refused
```

Check whether the cluster exists:

```bash
minikube status
```

Check available contexts:

```bash
kubectl config get-contexts
```

If the cluster has not been created, start it:

```bash
minikube start --driver=docker
```

### Problem 4: Insufficient memory

If Minikube cannot start because of resource constraints:

1. Close unnecessary applications.
2. Check available memory.
3. Review Docker Desktop resource settings.
4. Reduce the Minikube memory allocation if appropriate.

Check memory:

```bash
sysctl -n hw.memsize
```

### Problem 5: Apple Silicon architecture issues

Check the machine architecture:

```bash
uname -m
```

Expected:

- `arm64` for Apple Silicon.
- `x86_64` for Intel.

Use images that support your target architecture whenever possible. Some older third-party images may not provide ARM64 variants.

### Problem 6: Multiple kubectl installations

Check:

```bash
which -a kubectl
```

Check Homebrew's installation:

```bash
brew list --versions kubectl
```

Make sure the intended kubectl executable appears first in your PATH.

---

## 13. Daily Workflow

A typical local Kubernetes workflow:

```text
Start Mac
    |
    v
Open Docker Desktop
    |
    v
Wait for Docker Engine
    |
    v
Open Terminal
    |
    v
minikube start
    |
    v
Practice Kubernetes
    |
    v
minikube stop
    |
    v
Continue normal work
```

You do not need to keep Minikube running 24×7 for local learning.

---

## 14. Installation Verification Checklist

After installation, verify the following:

- [ ] Homebrew installed successfully.
- [ ] Docker Desktop installed.
- [ ] Docker Engine is running.
- [ ] `docker version` works.
- [ ] Minikube installed successfully.
- [ ] `minikube version` works.
- [ ] kubectl installed successfully.
- [ ] `kubectl version --client` works.
- [ ] Minikube cluster started successfully.
- [ ] `minikube status` shows running components.
- [ ] `kubectl get nodes` shows a Ready node.
- [ ] `kubectl get pods -A` displays cluster Pods.
- [ ] `kubectl cluster-info` displays cluster information.

---

## 15. Official Documentation

Use official documentation for the latest installation instructions and compatibility information.

1. Minikube Start Guide:
   https://minikube.sigs.k8s.io/docs/start/

2. Minikube Docker Driver:
   https://minikube.sigs.k8s.io/docs/drivers/docker/

3. Homebrew:
   https://brew.sh/

4. Homebrew Minikube Formula:
   https://formulae.brew.sh/formula/minikube

5. Docker Desktop for Mac:
   https://docs.docker.com/desktop/setup/install/mac-install/

6. Kubernetes kubectl Installation for macOS:
   https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/

7. Kubernetes Documentation:
   https://kubernetes.io/docs/

---

**Goal:** Use Minikube as the local development environment, then apply the same Kubernetes concepts to self-managed clusters using kubeadm and managed cloud clusters using AWS EKS.