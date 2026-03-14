# Kubernetes Homelab Platform

A production-style Kubernetes platform built on bare-metal infrastructure to simulate a real DevOps / platform engineering environment.

![Kubernetes](https://img.shields.io/badge/Kubernetes-Platform-blue)
![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-orange)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20Grafana-green)
![Logging](https://img.shields.io/badge/Logging-Loki-purple)

---

## Cluster Topology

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
k8s-platform/
├── bootstrap/
│   └── root-app/
├── argocd/
│   └── applications/
└── platform/
    ├── ingress-nginx/
    ├── cert-manager/
    ├── monitoring/
    └── logging/
```

Platform is managed using an **app-of-apps** pattern via Argo CD.

---

## Screenshots

_Coming soon — Argo CD, Grafana, Loki, Lens_

---

## Docs

See [`/docs`](./docs) for architecture diagrams, networking notes, and observability details.