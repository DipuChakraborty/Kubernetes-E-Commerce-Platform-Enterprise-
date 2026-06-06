# Kubernetes NFS Persistent Volume Enterprise Showcase (E-Commerce Platform)

## Overview
This project demonstrates a production-style e-commerce platform deployed on a multi-node Kubernetes cluster using persistent storage (NFS), Kubernetes networking, and GitOps-style infrastructure organization.

It simulates real-world DevOps scenarios: stateful workloads, storage binding, cluster troubleshooting, and service exposure.

---

## Architecture

- Kubernetes Multi-Node Cluster (Master + Workers)
- containerd Runtime
- NFS-backed Persistent Volumes
- PostgreSQL Stateful Storage
- NGINX-based Application Layer
- NodePort / Cluster Networking

### Flow
User → Service (NodePort) → Pod (NGINX App) → PVC → PV → NFS Server

---

## Tech Stack

- Kubernetes v1.35+
- Linux (Ubuntu 24.04)
- NFS Server
- PostgreSQL
- kubectl / kubeadm
- containerd

---

## Features

- Persistent storage using NFS
- Stateful workload handling (PostgreSQL)
- Multi-node scheduling
- Pod-to-volume binding
- Namespace-based isolation
- Real-world troubleshooting scenarios

---

## Repository Structure

```bash
.
├── manifests/                 # Kubernetes YAML files
│   ├── pv.yaml
│   ├── pvc.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│
├── screenshots/              # UI / kubectl outputs
├── diagrams/                 # Architecture diagrams
├── troubleshooting/          # Debug logs & fixes
├── docs/                     # Technical documentation
└── README.md
________________________________________
Deployment Steps
1. Initialize Cluster
kubeadm init --apiserver-advertise-address=<MASTER_IP> --pod-network-cidr=10.244.0.0/16
2. Apply Networking Plugin
kubectl apply -f flannel.yaml
3. Deploy Storage (NFS PV)
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
4. Deploy Application
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
5. Verify
kubectl get pods -A
kubectl get pv,pvc
kubectl get svc
________________________________________
Key Learnings
•	Kubernetes storage lifecycle (PV ↔ PVC binding) 
•	Node scheduling behavior 
•	API server authentication issues 
•	kubelet runtime debugging 
•	Real-world cluster failure recovery 
________________________________________
Common Issues Solved
•	API server connection refused 
•	RBAC permission misconfiguration 
•	NFS mount failures 
•	Pod scheduling errors 
•	kubelet runtime sandbox errors 
________________________________________
Author
Dipu Chakraborty
