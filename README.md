# Kubernetes Assignments – Practical Learning Repository

## Overview

This repository contains hands-on Kubernetes assignments completed using:

* Kubernetes
* Minikube
* Docker Desktop
* kubectl
* Visual Studio Code

The purpose of these assignments was to understand core Kubernetes concepts through practical implementation, including deployments, scaling, configuration management, StatefulSets, ingress routing, and health monitoring.

---

# Environment Setup

## Tools Used

* Kubernetes
* Minikube
* Docker Desktop
* kubectl
* Visual Studio Code
* PowerShell (Windows)

---

# Assignment 1 – Deployments and ReplicaSets

## Objective

Understand how Deployments manage ReplicaSets for application scaling and updates.

## Tasks Completed

### 1. Created a Deployment with 3 Replicas

* Created an NGINX Deployment using YAML
* Configured 3 replicas
* Verified running pods

### 2. Scaled Deployment Up and Down

* Scaled replicas dynamically using kubectl
* Observed automatic pod creation and deletion

### 3. Performed Rolling Update

* Updated container image version
* Observed rolling replacement of pods without downtime

### 4. Rolled Back to Previous Version

* Used Kubernetes rollback mechanism
* Restored previous stable deployment version

### 5. Checked Deployment History

* Verified deployment revisions
* Understood rollout history and ReplicaSet revisions

## Concepts Learned

* Deployments
* ReplicaSets
* Desired State Management
* Rolling Updates
* Rollback Mechanism
* Scaling
* Self-healing

---

# Assignment 2 – ConfigMaps and Secrets

## Objective

Manage application configuration and sensitive data externally.

## Tasks Completed

### 1. Created ConfigMap

* Stored application configuration externally
* Used key-value pairs for configuration

### 2. Created Secret

* Stored database credentials securely
* Used Base64 encoded values

### 3. Used ConfigMap as Environment Variables

* Injected configuration into containers
* Verified environment variables inside pod

### 4. Mounted Secret as Volume

* Mounted Secret into pod filesystem
* Accessed credentials as files

### 5. Updated ConfigMap and Observed Changes

* Modified configuration values
* Recreated pod to apply updated environment variables

## Concepts Learned

* ConfigMaps
* Secrets
* Environment Variables
* Volume Mounts
* External Configuration Management

---

# Assignment 3 – StatefulSets and Stateful Applications

## Objective

Deploy stateful applications using StatefulSets with persistent storage and stable identities.

## Tasks Completed

### 1. Created StatefulSet with Multiple Replicas

* Created StatefulSet with ordered pod creation
* Verified stable pod names

### 2. Configured Persistent Storage

* Used volumeClaimTemplates
* Created Persistent Volume Claims (PVCs)

### 3. Understood Stable Network Identity

* Observed fixed pod naming pattern
* Verified predictable pod identities

### 4. Performed Scaling Operations

* Scaled StatefulSet replicas
* Observed ordered pod creation

### 5. Handled Ordered Pod Management

* Observed sequential pod startup
* Verified controlled pod recreation behavior

## Concepts Learned

* StatefulSets
* Persistent Storage
* Persistent Volume Claims (PVC)
* Stable Network Identity
* Ordered Pod Management

---

# Assignment 4 – Ingress Controllers and Rules

## Objective

Configure ingress controller and create routing rules for HTTP traffic.

## Tasks Completed

### 1. Enabled Ingress Addon in Minikube

* Configured NGINX ingress controller

### 2. Deployed Multiple Applications

* Created multiple NGINX deployments
* Created corresponding Kubernetes Services

### 3. Created Path-Based Routing

* Configured routing using URL paths
* Routed traffic to multiple services

### 4. Created Host-Based Routing

* Configured host-based ingress rules
* Understood domain-based routing

### 5. Tested Ingress and Service Routing

* Verified service accessibility using Minikube
* Understood Kubernetes networking flow

## Concepts Learned

* Ingress
* Ingress Controller
* Kubernetes Services
* Path-based Routing
* Host-based Routing
* Kubernetes Networking

---

# Assignment 5 – Health Checks and Probes

## Objective

Implement liveness and readiness probes for application reliability.

## Tasks Completed

### 1. Created Pod with Liveness Probe

* Configured HTTP health checks
* Verified Kubernetes health monitoring

### 2. Created Pod with Readiness Probe

* Configured readiness validation
* Understood traffic control behavior

### 3. Simulated Application Failure

* Intentionally modified application behavior
* Triggered probe failure

### 4. Observed Kubernetes Self-Healing

* Observed automatic container restart
* Verified self-healing capability

### 5. Understood Probe Types

* HTTP Probe
* TCP Probe
* Exec Probe

## Concepts Learned

* Liveness Probes
* Readiness Probes
* Health Monitoring
* Self-healing
* Kubernetes Reliability Features

---

# Kubernetes Commands Practiced

```bash
kubectl apply -f <file-name>
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get ingress
kubectl describe deployment <deployment-name>
kubectl scale deployment <deployment-name> --replicas=<count>
kubectl rollout undo deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl exec -it <pod-name> -- <command>
minikube start
minikube addons enable ingress
minikube service <service-name>
```

---

# Key Learnings

Through these assignments, the following Kubernetes concepts were explored practically:

* Container orchestration
* Deployments and ReplicaSets
* Scaling applications
* Rolling updates and rollback
* Stateful applications
* Persistent storage
* Kubernetes networking
* Ingress routing
* Configuration management
* Secrets handling
* Health checks and probes
* Self-healing systems

---

# Repository Structure

```text
KubernetesAssignment/
│
├── Assignment1/
├── Assignment2/
├── Assignment3/
├── Assignment4/
├── Assignment5/
└── README.md
```

---

# Author

Anusha C

Practical Kubernetes learning repository created as part of hands-on DevOps and container orchestration practice.
