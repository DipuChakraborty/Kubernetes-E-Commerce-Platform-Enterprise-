KUBERNETES PROJECT INTERVIEW PREPARATION
========================================

Q1: What did you build?
A: A multi-node Kubernetes-based e-commerce platform with persistent storage using NFS.

Q2: Why Kubernetes?
A: To demonstrate container orchestration, scaling, and production-grade deployment patterns.

Q3: How is storage handled?
A: Using PersistentVolumes backed by NFS and bound to PersistentVolumeClaims.

Q4: What happens when a pod restarts?
A: Data persists because storage is decoupled from pod lifecycle.

Q5: What was the hardest issue?
A: API server access issues and RBAC misconfigurations during cluster setup.

Q6: How did you debug it?
A:
- Checked kubelet logs
- Verified API server health
- Inspected RBAC roles
- Validated kubeconfig context

Q7: What makes this project "production-like"?
A:
- Multi-node architecture
- Stateful workloads
- External storage integration
- Real troubleshooting scenarios

Q8: What would you improve?
A:
- Add Helm charts
- Add CI/CD pipeline (GitHub Actions)
- Add monitoring (Prometheus + Grafana)
- Add ingress controller
