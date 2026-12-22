
# Kubernetes Multi-Node Cluster Lab

A hands-on Kubernetes laboratory project demonstrating the creation of a three-node Kubernetes cluster using Kind, deployment of an NGINX application, and application scaling.

## Project Overview

This project demonstrates how to create and manage a multi-node Kubernetes cluster in a local Windows environment using Docker Desktop, Kind, and kubectl.

The cluster consists of:
- 1 Control-plane node
- 2 Worker nodes

An NGINX application is deployed and scaled from 3 replicas to 6 replicas to demonstrate Kubernetes workload management.

## Objectives

- Create a multi-node Kubernetes cluster using Kind.
- Understand the roles of control-plane and worker nodes.
- Inspect Kubernetes system components.
- Deploy an NGINX application.
- Scale the application from 3 to 6 replicas.
- Observe Pod distribution across cluster nodes.
- Inspect deployments and Kubernetes events.

## Technologies Used

| Technology | Purpose |
|---|---|
| Windows | Host operating system |
| WSL 2 | Linux environment support |
| Docker Desktop | Container runtime |
| Kind | Local Kubernetes cluster |
| Kubernetes | Container orchestration |
| kubectl | Cluster management |
| NGINX | Sample web application |
| YAML | Configuration files |

## Cluster Architecture

The cluster contains three nodes:

- **Control-plane:** Manages cluster operations.
- **Worker Node 1:** Runs application workloads.
- **Worker Node 2:** Runs application workloads.

![Kubernetes Cluster Architecture](architecture.png)

## Implementation and Screenshots

The following screenshots document the practical implementation of the experiment.

### 1. Kubernetes Cluster Nodes

Displays the three nodes created using Kind, including one control-plane and two worker nodes.

![Cluster Nodes](screenshots/01-cluster-nodes.png)

### 2. Kubernetes System Pods

Displays the system Pods running in the `kube-system` namespace.

![System Pods](screenshots/02-system-pods.png)

### 3. NGINX Deployment with 3 Replicas

Shows the initial NGINX application deployment with three replicas.

![NGINX 3 Replicas](screenshots/03-nginx-3-replicas.png)

### 4. Scaling NGINX to 6 Replicas

Demonstrates increasing the desired replica count from three to six.

![NGINX 6 Replicas](screenshots/04-nginx-6-replicas.png)

### 5. Six Running NGINX Pods

Displays the six NGINX Pods after scaling.

![Six Running Pods](screenshots/05-nginx-six-running-pods.png)

### 6. Deployment Details

Shows detailed information about the Kubernetes Deployment.

![Deployment Details](screenshots/06-deployment-details.png)

### 7. Pod Distribution

Displays how application Pods are distributed across the Kubernetes nodes.

![Pod Distribution](screenshots/07-pod-distribution.png)

### 8. Kubernetes Events

Displays Kubernetes events generated during cluster and application operations.

![Kubernetes Events](screenshots/08-kubernetes-events.png)

## Experiment Workflow

### Step 1: Verify the Environment

```bash
docker version
kubectl version --client
kind version
```

### Step 2: Create the Cluster

```bash
kind create cluster --config kind-config.yaml
```

Verify the nodes:

```bash
kubectl get nodes
```

### Step 3: Inspect System Pods

```bash
kubectl get pods -n kube-system -o wide
```

### Step 4: Deploy NGINX

```bash
kubectl create deployment web --image=nginx --replicas=3
```

Verify the deployment:

```bash
kubectl get deployments
kubectl get pods -o wide
```

### Step 5: Scale the Application

```bash
kubectl scale deployment web --replicas=6
```

Verify the Pods:

```bash
kubectl get pods -o wide
```

### Step 6: Inspect Cluster Activity

```bash
kubectl describe deployment web
kubectl get events
```

## Repository Structure

```text
CC3-kubernetes-multi-node-cluster-lab/
│
├── docs/
│   └── troubleshooting.md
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

## Results

The experiment demonstrates:

- Successful creation of a three-node Kubernetes cluster.
- Inspection of Kubernetes system components.
- Successful deployment of NGINX with three replicas.
- Scaling of the application to six replicas.
- Inspection of running Pods and their node distribution.
- Examination of Deployment details and Kubernetes events.

## Learning Outcomes

Through this experiment, the following concepts were explored:

- Kubernetes multi-node architecture.
- Control-plane and worker-node responsibilities.
- Containerized application deployment.
- Kubernetes Deployments and replica management.
- Horizontal scaling.
- Pod distribution and cluster monitoring.

## Additional Documentation

- [Experiment Report](experiment-report.md)
- [Command Reference](command-reference.md)
- [Troubleshooting Guide](docs/troubleshooting.md)

## Author

GitHub: [shettisrushti09-sketch](https://github.com/shettisrushti09-sketch)

---

**Academic Laboratory Project – Kubernetes Multi-Node Cluster Setup and Application Scaling**
