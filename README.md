# Homelab K8s Cluster

## Project Summary

This project simulates the responsibilities of a **DevOps / Platform Engineer** by designing 
and operating a production-style Kubernetes cluster on bare-metal hardware.

Key capabilities demonstrated:

- Bare-metal Kubernetes cluster built with **kubeadm**
- **GitOps deployment model** using Argo CD with app-of-apps pattern
- Full **observability stack** (Prometheus, Grafana, Loki + Alloy)
- **Automated TLS** with cert-manager and internal CA
- **Ingress routing** with ingress-nginx
- **Private cluster access** via Tailscale

## Repository

Platform manifests and Helm values are managed in the GitOps repository:

[k8s-platform](https://github.com/kingricky111/k8s-platform)

![Kubernetes](https://img.shields.io/badge/Homelab-K8s_Cluster-blue)
![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-orange)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20Grafana-green)
![Logging](https://img.shields.io/badge/Logging-Loki-purple)

---

## Cluster Topology
Bare-metal Kubernetes cluster built with kubeadm.

<img src="assets/cluster-diagram.png" width="600" alt="Cluster Diagram" />

---

## Platform Services


| Category | Tool |
|----------|------|
| GitOps | Argo CD |
| Ingress | ingress-nginx |
| Security | cert-manager (internal CA) |
| Metrics | Prometheus |
| Dashboards | Grafana |
| Logging | Loki + Alloy |
| Networking | Tailscale |


---

## Repository Structure
```
k8s-platform
│
├── bootstrap
│   └── root-app
│        └── platform-root.yaml
│
├── argocd
│   └── applications
│        ├── cert-manager.yaml
│        ├── kube-prometheus-stack.yaml
│        ├── loki.yaml
│        └── alloy.yaml
│
├── platform
│   ├── cert-manager
│   ├── monitoring
│   └── logging
│
└── docs
```

Platform is managed using an **app-of-apps** pattern via Argo CD.

---

## Screenshots

### Argo CD — All platform services synced and healthy
9 applications deployed and managed through GitOps via app-of-apps pattern.
![Argo CD Dashboard](assets/argocd-dashboard.png)

### Grafana — Kubernetes workload metrics
Real-time CPU and memory monitoring powered by Prometheus.
![Grafana Dashboard](assets/grafana-dashboard.png)

---

