# Kubernetes on Amazon EKS (EKS)

## Overview

This repository contains hands-on Kubernetes manifests and examples built on **Amazon Elastic Kubernetes Service (EKS)**. It covers Kubernetes fundamentals, workload management, networking, configuration management, storage management, and deployment strategies through practical YAML examples.

The project is designed to provide a complete learning path from creating an EKS cluster to deploying production-style workloads on Kubernetes.

---

# Architecture

```text
                    Developer
                        │
                        ▼
                   GitHub Repository
                        │
                        ▼
                  EC2 Workstation
                        │
        ┌───────────────┴───────────────┐
        │                               │
        ▼                               ▼
   Docker Build                  Kubernetes Manifests
        │
        ▼
     Amazon ECR
        │
        ▼
     Amazon EKS
        │
        ▼
   Worker Node Group
        │
        ▼
        Pods
```

---

# Repository Structure

```text
k8-resources/
│
├── 01-namespace.yaml
├── 02-pod.yaml
├── 03-multi-container.yaml
├── 04-labels.yaml
├── 05-annotations.yaml
├── 06-resources.yaml
├── 07-env.yaml
├── 08-configmap.yaml
├── 09-pod-configmap.yaml
├── 10-secrets.yaml
├── 11-pod-secret.yaml
├── 12-service.yaml
├── 13-service-test.yaml
├── 14-service-nodeport.yaml
├── 15-service-loadbalancer.yaml
├── 16-replicaset.yaml
├── 17-deployment.yaml
│
└── volumes/
    │
    ├── 01-empty-dir.yaml
    ├── 02-host-path.yaml
    ├── 03-ebs-static.yaml
    ├── 04-ebs-storageclass.yaml
    ├── 05-ebs-dynamic.yaml
    ├── 06-efs-static.yaml
    ├── 07-efs-storageclass.yaml
    └── 08-efs-dynamic.yaml
```

---

# Features

* Amazon EKS Cluster Setup
* Kubernetes YAML Manifests
* Namespace Management
* Pod & Multi-Container Pods
* Labels & Annotations
* Environment Variables
* ConfigMaps
* Secrets
* Resource Requests & Limits
* ClusterIP Services
* NodePort Services
* LoadBalancer Services
* ReplicaSets
* Deployments
* Rolling Updates
* Rollbacks
* Service Discovery
* Pod-to-Pod Communication
* Kubernetes Volume Management
* Persistent Storage Integration
* AWS EBS Storage
* AWS EFS Storage

---

# Kubernetes Volumes

Kubernetes Volumes provide storage capabilities for containers and Pods. They allow containers to share data, maintain application state, and connect Kubernetes workloads with external storage systems.

This repository demonstrates both temporary storage and persistent cloud storage solutions.

---

## Ephemeral Volumes

Ephemeral volumes exist only during the lifetime of a Pod. When the Pod is deleted, the stored data is removed.

Used for:

* Temporary application data
* Sharing data between containers
* Sidecar container patterns
* Log processing workflows

Examples:

* emptyDir
* hostPath

---

## emptyDir Volume

`emptyDir` creates temporary storage at the Pod level.

Multiple containers inside the same Pod can access the same volume.

Example:

```text
                 Pod
                  |
        ┌─────────┴─────────┐
        │                   │
   NGINX Container     Sidecar Container
        │                   │
        └────── emptyDir ───┘
```

Common use cases:

* Sharing logs between containers
* Sidecar log collectors
* Temporary workspace

---

## HostPath Volume

`hostPath` mounts a directory from the Kubernetes worker node filesystem into a Pod.

Commonly used for:

* Node monitoring agents
* Log collection
* System-level applications

Example:

```text
Worker Node

 /var/log
    |
    ▼
DaemonSet Pod
    |
 Fluentd / Log Collector
```

---

# Persistent Storage

Persistent storage allows application data to survive even when Pods are deleted or recreated.

Kubernetes uses:

```text
Pod
 |
PVC
 |
PV
 |
Storage Backend
```

Components:

* PersistentVolume (PV)
* PersistentVolumeClaim (PVC)
* StorageClass

---

# AWS EBS Storage

Amazon Elastic Block Store (EBS) provides block-level storage for Kubernetes workloads.

Characteristics:

* Low latency storage
* Suitable for databases and stateful applications
* Attached within the same Availability Zone
* High performance storage

Implemented examples:

* EBS Static Provisioning
* EBS Dynamic Provisioning

Architecture:

```text
Pod
 |
PVC
 |
PV
 |
AWS EBS Volume
```

---

# AWS EFS Storage

Amazon Elastic File System (EFS) provides shared filesystem storage for Kubernetes workloads.

Characteristics:

* Multiple Pods can access the same filesystem
* Uses NFS protocol
* Automatically scales storage
* Suitable for shared application files

Implemented examples:

* EFS Static Provisioning
* EFS Dynamic Provisioning

Architecture:

```text
        Pod 1
          |
        Pod 2
          |
        Pod 3
          |
          ▼
        PVC
          |
          ▼
        AWS EFS
```

---

# Storage Provisioning

## Static Provisioning

Storage is created manually before Kubernetes uses it.

Flow:

```text
AWS Storage
      |
      ▼
PersistentVolume
      |
      ▼
PersistentVolumeClaim
      |
      ▼
Pod
```

---

## Dynamic Provisioning

Kubernetes automatically creates storage using StorageClass.

Flow:

```text
Pod
 |
PVC
 |
StorageClass
 |
CSI Driver
 |
AWS Storage
```

---

# CSI Drivers Used

CSI drivers allow Kubernetes to communicate with AWS storage services.

Used drivers:

* Amazon EBS CSI Driver
* Amazon EFS CSI Driver

---

# Prerequisites

* AWS Account
* Docker
* AWS CLI
* kubectl
* eksctl
* Git

---

# Create EKS Cluster

```bash
eksctl create cluster --config-file=eks.yaml
```

Verify:

```bash
kubectl get nodes
```

---

# Deploy Resources

Apply Kubernetes manifests:

```bash
kubectl apply -f <manifest-file>.yaml
```

Examples:

```bash
kubectl apply -f 01-namespace.yaml

kubectl apply -f 02-pod.yaml

kubectl apply -f 12-service.yaml
```

---

# Useful Commands

## List Resources

```bash
kubectl get pods

kubectl get svc

kubectl get deployment

kubectl get rs

kubectl get ns
```

## Describe Resources

```bash
kubectl describe pod <pod-name>

kubectl describe svc <service-name>
```

## Access Container

```bash
kubectl exec -it <pod-name> -- bash
```

## Deployment Rollback

```bash
kubectl rollout history deployment/nginx

kubectl rollout undo deployment/nginx
```

---

# Learning Outcomes

This repository demonstrates:

* Kubernetes Architecture
* Amazon EKS
* Kubernetes Resources
* YAML Manifest Creation
* Networking
* Service Discovery
* Configuration Management
* Secret Management
* Container Storage
* Persistent Volumes
* Cloud Storage Integration
* Application Deployment
* Rolling Updates
* Rollbacks

---

# Best Practices

* Keep application containers stateless.
* Use ConfigMaps for application configuration.
* Store sensitive data using Secrets.
* Use Deployments instead of standalone Pods.
* Use Services for Pod communication.
* Use centralized logging solutions such as ELK.
* Use Persistent Storage for stateful applications.
* Avoid unnecessary hostPath usage.
* Prefer StorageClasses for dynamic cloud storage provisioning.

---

# Technologies Used

* Kubernetes
* Amazon EKS
* Docker
* Amazon ECR
* AWS CLI
* kubectl
* eksctl
* Amazon EBS
* Amazon EFS
* YAML

---

# Author

**Prasanna**

AWS | Kubernetes | Docker | Terraform | Jenkins | DevOps
