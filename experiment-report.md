# ☸️ Kubernetes Multi-Node Cluster Lab on Windows

A hands-on Kubernetes laboratory project demonstrating how to create a three-node Kubernetes cluster on Windows, deploy an NGINX web application, scale application replicas, and understand Kubernetes self-healing using Kind, Docker Desktop, and kubectl.

![Kubernetes Architecture](architecture.png)

## 📌 Project Overview

This experiment demonstrates the setup and management of a local multi-node Kubernetes cluster using **Kind (Kubernetes IN Docker)**.

The cluster consists of:

- **1 Control Plane Node** – manages and coordinates the Kubernetes cluster.
- **2 Worker Nodes** – run application workloads.
- **NGINX Deployment** – initially runs 3 Pods and is scaled to 6 Pods.

The experiment also demonstrates Kubernetes self-healing by deliberately deleting a Pod and observing Kubernetes create a replacement automatically.

## 🎯 Objectives

- Install and configure Kubernetes tools on Windows.
- Create a multi-node Kubernetes cluster using Kind.
- Understand the roles of control-plane and worker nodes.
- Inspect Kubernetes system components.
- Deploy an NGINX application using a Deployment.
- Scale the application from 3 replicas to 6 replicas.
- Observe Pod distribution across worker nodes.
- Demonstrate Kubernetes self-healing.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Windows 10/11 | Host operating system |
| WSL 2 | Linux environment support |
| Docker Desktop | Runs Kubernetes nodes as containers |
| Kind | Creates the local Kubernetes cluster |
| kubectl | Manages Kubernetes resources |
| Kubernetes | Container orchestration |
| NGINX | Sample web server application |
| PowerShell | Executes commands |
| YAML | Cluster configuration |

---

## 🏗️ Cluster Architecture

The Kubernetes cluster contains three nodes:

```text
                  Windows Laptop
                        |
                 Docker Desktop
                     (WSL 2)
                        |
                Kubernetes Cluster
                        |
             +----------------------+
             |   Control Plane      |
             |  kind-control-plane  |
             +----------------------+
                   /         \
                  /           \
        +----------------+  +----------------+
        |  Worker Node 1 |  |  Worker Node 2 |
        |  kind-worker   |  | kind-worker2   |
        +----------------+  +----------------+
              |                    |
          NGINX Pods           NGINX Pods
```

Kind runs each Kubernetes node as a Docker container.

### Architecture Diagram

![Kubernetes Cluster Architecture](architecture.png)

---

# 🚀 Experiment Implementation

The experiment consists of six parts, following the lab manual.

## Part 1: Install the Required Tools

The following tools are installed:

1. WSL 2
2. Docker Desktop
3. kubectl
4. Kind

**Install WSL 2:**

```powershell
wsl --install
```

**Install kubectl:**

```powershell
winget install -e --id Kubernetes.kubectl
```

**Install Kind:**

```powershell
winget install -e --id Kubernetes.kind
```

Docker Desktop is installed separately and configured to use WSL 2.

## Part 2: Verify the Tools

Verify that Docker, kubectl, and Kind are installed and working.

```powershell
docker version
docker run hello-world
kubectl version --client
kind version
```

The Docker test should display:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

## Part 3: Create the Cluster Configuration

Create a working directory:

```powershell
mkdir k8s-lab
cd k8s-lab
```

Create the configuration file:

```powershell
notepad kind-config.yaml
```

Add the following configuration:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

This configuration defines one control-plane node and two worker nodes.

Check that the file exists:

```powershell
Get-ChildItem
```

## Part 4: Build the Three-Node Kubernetes Cluster

Create the cluster:

```powershell
kind create cluster --config kind-config.yaml
```

Check the cluster connection:

```powershell
kubectl cluster-info --context kind-kind
```

Verify the nodes:

```powershell
kubectl get nodes
```

All three nodes should show a `Ready` status.

Check the Docker containers:

```powershell
docker ps
```

Inspect Kubernetes system Pods:

```powershell
kubectl get pods -n kube-system -o wide
```

This displays Kubernetes components such as the API server, scheduler, etcd, and controller manager.

## Part 5: Deploy the NGINX Web Application

Create an NGINX Deployment with three replicas:

```powershell
kubectl create deployment web --image=nginx --replicas=3
```

Check the Deployment:

```powershell
kubectl get deployments
```

Check the Pods and their node assignments:

```powershell
kubectl get pods -o wide
```

Inspect an individual Pod:

```powershell
kubectl describe pod <pod-name>
```

Replace `<pod-name>` with an actual Pod name.

## Part 6: Scale the Pods and Test Self-Healing

### Scale from 3 Pods to 6 Pods

```powershell
kubectl scale deployment web --replicas=6
```

Verify the six Pods:

```powershell
kubectl get pods -o wide
```

The six NGINX Pods should be running and distributed across the worker nodes.

### Delete One Pod

Choose one of the NGINX Pods and delete it:

```powershell
kubectl delete pod <pod-name>
```

### Verify Kubernetes Self-Healing

```powershell
kubectl get pods
```

Kubernetes automatically creates a replacement Pod to maintain the desired replica count of six.

This demonstrates the self-healing capability of Kubernetes.

---

# 📸 Screenshots and Execution Evidence

The following screenshots document the cluster setup, Kubernetes resources, NGINX deployment, and scaling results.

## 1. Three-Node Cluster Verification

![Cluster Nodes](screenshots/01-cluster-nodes.png)

*The control-plane node and two worker nodes.*

## 2. Kubernetes System Pods

![System Pods](screenshots/02-system-pods.png)

*Kubernetes system components running in the kube-system namespace.*

## 3. NGINX Deployment – 3 Replicas

![NGINX 3 Replicas](screenshots/03-nginx-3-replicas.png)

*Initial NGINX Deployment with three replicas.*

## 4. NGINX Deployment – 6 Replicas

![NGINX 6 Replicas](screenshots/04-nginx-6-replicas.png)

*Scaling the NGINX Deployment from three to six replicas.*

## 5. Six Running NGINX Pods

![Six Running Pods](screenshots/05-nginx-six-running-pods.png)

*Verification of six NGINX Pods.*

## 6. Deployment Details

![Deployment Details](screenshots/06-deployment-details.png)

*Deployment configuration and status information.*

## 7. Pod Distribution Across Worker Nodes

![Pod Distribution](screenshots/07-pod-distribution.png)

*Pod placement across the Kubernetes worker nodes.*

## 8. Kubernetes Events

![Kubernetes Events](screenshots/08-kubernetes-events.png)

*Kubernetes events and cluster activity.*

---

# 📊 Results

The experiment demonstrates:

1. Successful installation and verification of the required tools.
2. Creation of a three-node Kubernetes cluster using Kind.
3. Successful verification of all three Kubernetes nodes.
4. Inspection of Kubernetes system components.
5. Deployment of NGINX with three replicas.
6. Scaling of the NGINX Deployment from three to six replicas.
7. Understanding of Pod distribution across worker nodes.
8. Kubernetes self-healing through automatic Pod replacement.

# 📚 Learning Outcomes

Through this experiment, the following concepts were understood:

- Kubernetes cluster architecture.
- Control-plane and worker-node responsibilities.
- Local Kubernetes cluster creation using Kind.
- Container management using Docker Desktop.
- Kubernetes resource management using kubectl.
- NGINX application deployment.
- Replica scaling.
- Pod scheduling and distribution.
- Kubernetes self-healing.

# 📁 Repository Structure

```text
CC3-kubernetes-multi-node-cluster-lab/
│
├── docs/
│
├── screenshots/
│   ├── 01-cluster-nodes.png
│   ├── 02-system-pods.png
│   ├── 03-nginx-3-replicas.png
│   ├── 04-nginx-6-replicas.png
│   ├── 05-nginx-six-running-pods.png
│   ├── 06-deployment-details.png
│   ├── 07-pod-distribution.png
│   └── 08-kubernetes-events.png
│
├── architecture.png
├── command-reference.md
├── experiment-report.md
├── kind-config.yaml
├── web-deployment.yaml
└── README.md
```

# 📄 Additional Documentation

- **[Experiment Report](experiment-report.md)** – Detailed experiment documentation.
- **[Command Reference](command-reference.md)** – Commands used during the lab.
- **[Cluster Architecture](architecture.png)** – Kubernetes cluster architecture diagram.

## 👩‍💻 Project Information

**Project:** Kubernetes Multi-Node Cluster Lab  
**Platform:** Windows  
**Cluster Tool:** Kind  
**Container Runtime:** Docker Desktop  
**Application:** NGINX

---

*Academic laboratory project demonstrating Kubernetes cluster setup, application deployment, scaling, and self-healing.*
