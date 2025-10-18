
# Kubernetes Pod Project

## Overview

A **Pod** in Kubernetes is the smallest deployable unit that can be created and managed within a cluster. It encapsulates one or more **containers** that share storage, networking, and runtime specifications. Pods serve as the fundamental building blocks for deploying and running containerized applications in Kubernetes.

In this project, you will learn how to:
- Create and manage Pods in Kubernetes (using **Minikube**)
- Deploy and inspect containers running inside Pods
- Understand the relationship between **Pods** and **Containers**
- Use `kubectl` commands to interact with your Kubernetes cluster

---

## Prerequisites

Before starting, ensure the following are installed on your system:

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Docker](https://docs.docker.com/get-docker/) (used by Minikube to run containers)

Verify installation:

```bash
minikube version
kubectl version --client
docker version
````

Start a local Kubernetes cluster:

```bash
minikube start
```

---

## Understanding Pods

### Definition and Purpose

A **Pod** in Kubernetes acts as a wrapper for one or more containers that need to work together.
They share:

* The same **network namespace** (IP address and ports)
* The same **storage volumes**
* The same **lifecycle**

Pods make communication between tightly coupled containers simple and efficient.

Example use cases:

* Running a web server and a sidecar logging container together.
* Hosting a main application with a helper process (e.g., proxy, data puller).

---

## Creating a Pod

Create a file named **`pod.yaml`** with the following content:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      ports:
        - containerPort: 80
```

Deploy the Pod to Minikube:

```bash
kubectl apply -f pod.yaml
```

Verify Pod creation:

```bash
kubectl get pods
```

Expected output:

```
NAME         READY   STATUS    RESTARTS   AGE
nginx-pod    1/1     Running   0          1m
```

---

## Managing Pods

### List All Pods

To view all Pods across all namespaces:

```bash
kubectl get po -A
```

### Inspect a Pod

To get detailed information about a specific Pod:

```bash
kubectl describe pod <pod-name>
```

This command provides:

* Container details (name, image, ports)
* Events and status conditions
* Networking and volume information

Example:

```bash
kubectl describe pod nginx-pod
```

---

### Delete a Pod

To remove a Pod from the cluster:

```bash
kubectl delete pod <pod-name>
```

Example:

```bash
kubectl delete pod nginx-pod
```

Confirm deletion:

```bash
kubectl get pods
```

---

## Containers in Kubernetes

### Definition and Purpose

A **container** is a lightweight, standalone, and executable package that includes everything needed to run an application — code, runtime, system tools, libraries, and settings.

In Kubernetes:

* Containers run **inside Pods**
* Kubernetes manages the lifecycle of these containers through Pods
* Containers in the same Pod share resources and communicate using `localhost`

---

## Integrating Containers into Pods

Containers are defined within the Pod specification (YAML file). Each container entry includes:

* **Name**
* **Image**
* **Ports**
* (Optional) Environment variables, volume mounts, etc.

Example: A Pod running two containers

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  containers:
    - name: app-container
      image: nginx
      ports:
        - containerPort: 80
    - name: log-agent
      image: busybox
      command: ['sh', '-c', 'while true; do echo Logging from BusyBox; sleep 5; done']
```

Apply it:

```bash
kubectl apply -f multi-container-pod.yaml
```

Check running containers:

```bash
kubectl get pods
kubectl describe pod multi-container-pod
```

Access container logs:

```bash
kubectl logs <pod-name> -c <container-name>
```

Example:

```bash
kubectl logs multi-container-pod -c log-agent
```

---

## Cleaning Up

When done, stop and delete your Minikube cluster:

```bash
minikube stop
minikube delete
```

---

## Summary

| Concept       | Description                                                                      |
| ------------- | -------------------------------------------------------------------------------- |
| **Pod**       | The smallest deployable unit in Kubernetes. Encapsulates one or more containers. |
| **Container** | A lightweight package that runs applications. Hosted inside a Pod.               |
| **kubectl**   | The command-line interface for managing Kubernetes clusters and resources.       |
| **Minikube**  | A local Kubernetes environment for development and testing.                      |

```
kubernetes-pod-project/
├── pod.yaml
├── multi-container-pod.yaml
├── README.md
```

---

## Next Steps

After understanding Pods, explore:

* **Deployments** – for managing multiple replicas of Pods
* **Services** – for exposing Pods to external traffic
* **ConfigMaps & Secrets** – for managing configurations securely

---

> *Tip:* You can visualize your Pods using the Kubernetes dashboard:
>
> ```bash
> minikube dashboard
> ```
>
> It provides a GUI view of all running Pods, Deployments, and Services.

