# HomelabBelow is the same draft fully formatted in Markdown so you can paste it directly into README.md in VS Code.

I also slightly polished it to make it cleaner for GitHub rendering, since Markdown formatting matters a lot for presentation.

⸻


# Kubernetes Homelab Platform

A production-style Kubernetes platform built on bare-metal infrastructure to simulate a real DevOps / platform engineering environment.

This homelab is used to design, deploy, and operate a GitOps-managed Kubernetes cluster with full observability, TLS automation, and private networking. The goal of the project is to demonstrate platform engineering practices rather than simply running containers.

The cluster is intentionally designed to mirror patterns commonly used in modern cloud infrastructure, including GitOps workflows, infrastructure observability, and automated service exposure.

---

# Architecture Overview

The environment consists of a small bare-metal Kubernetes cluster running on Linux servers.

## Cluster Topology

Control Plane
└ Dell Latitude Laptop (Ubuntu Server)

Worker Nodes
├ Dell PowerEdge R610
└ Dell PowerEdge R610

Client Access
└ MacBook (kubectl + Lens)

Remote access to the cluster is handled through **Tailscale private networking**, allowing management and service access from outside the home network.

## Platform Services

GitOps
└ Argo CD

Ingress
└ ingress-nginx

TLS
└ cert-manager (internal CA)

Observability
├ Prometheus
├ Grafana
├ Loki
└ Alloy

Networking
└ Tailscale

---

# Platform Design Goals

The cluster is designed around several principles commonly used in real platform engineering environments.

## GitOps-first deployment model

All platform components are deployed and managed through Git using **Argo CD**.

Cluster state is defined declaratively and synchronized automatically.

### Benefits

- Reproducible infrastructure
- Change history through Git
- Safe rollbacks
- Clear separation of desired vs actual state

---

## Full observability stack

The platform includes a complete observability pipeline.

### Metrics

- Prometheus
- kube-prometheus-stack

### Visualization

- Grafana dashboards

### Logging

- Loki log aggregation
- Alloy log collection

This allows monitoring of:

- Node health
- Kubernetes workloads
- Cluster resource usage
- Application logs

---

## Automated TLS for internal services

TLS certificates are issued automatically through **cert-manager** using an internal certificate authority.

This allows services like:

grafana.homelab
argocd.homelab

to run with valid HTTPS certificates without manual certificate management.

---

## Private networking instead of public exposure

The cluster is not exposed to the public internet.

Instead, access is handled through **Tailscale**, creating a private network between:

- cluster nodes
- laptop management machine
- mobile devices if needed

This approach simplifies security while still enabling remote management.

---

# GitOps Repository Structure

Platform configuration is managed in a dedicated repository:

k8s-platform

This repository contains all Kubernetes manifests and Helm values required to deploy the platform services.

Example structure:

k8s-platform
├ bootstrap
│ └ root-app
│
├ argocd
│ └ applications
│
├ platform
│ ├ ingress-nginx
│ ├ cert-manager
│ ├ monitoring
│ └ logging

The cluster is bootstrapped using an **app-of-apps pattern**:

platform-root
├ ingress-nginx
├ cert-manager
├ monitoring
└ logging

This allows the entire platform to be recreated from Git with minimal manual steps.

---

# Why Bare Metal Instead of Cloud

The cluster runs on physical servers instead of cloud infrastructure for several reasons:

1. Full control over networking and cluster behavior  
2. Hands-on experience with Kubernetes node management  
3. Ability to experiment without cloud costs  
4. Exposure to real hardware failure scenarios  

Bare metal also requires solving problems typically hidden by managed Kubernetes services.

Examples include:

- Node networking
- Ingress exposure
- TLS infrastructure
- Cluster bootstrapping

---

# Key Technical Decisions

## kubeadm instead of managed Kubernetes

The cluster was created with **kubeadm** to better understand Kubernetes control plane components and node bootstrapping.

This provides direct experience with:

- Control plane initialization
- Worker node joining
- Cluster networking configuration
- Kubernetes upgrade workflows

---

## GitOps with Argo CD

Argo CD was chosen to manage the cluster state instead of imperative `kubectl` deployments.

This introduces a workflow similar to modern platform teams where infrastructure changes occur through pull requests rather than direct cluster modification.

---

## ingress-nginx for service exposure

ingress-nginx is used to route traffic to services inside the cluster.

Ingress controllers are responsible for:

- Routing HTTP traffic
- TLS termination
- Exposing services through hostnames

---

## Observability as a first-class component

Monitoring and logging were installed early in the build rather than added later.

This mirrors real production environments where observability is critical for operating distributed systems.

---

# Example Services

Current services exposed through the ingress controller:

Grafana
Argo CD

Each service receives:

- Internal DNS hostname
- TLS certificate
- Ingress routing

---

# Operational Workflows

## Deploying a platform service

	1.	Create or update manifests in k8s-platform repo
	2.	Push change to GitHub
	3.	Argo CD detects repository change
	4.	Argo CD synchronizes cluster state

---

## Debugging workloads

Common debugging tools:

kubectl logs
kubectl describe
Grafana dashboards
Loki log queries

---

## Monitoring system health

Grafana cluster dashboards
Prometheus alerts
Node metrics

---

# Example Platform Capabilities

This platform demonstrates experience with:

- Kubernetes cluster administration
- GitOps workflows
- Infrastructure observability
- Automated TLS management
- Ingress routing
- Distributed logging systems
- Private networking and remote cluster access

---

# Future Improvements

Planned improvements to the platform include:

- Internal DNS service
- Automated DNS record management
- Additional workloads deployed through GitOps
- CI pipelines for validating Kubernetes manifests
- Multi-environment configuration (dev / staging)

---

# Documentation

Additional technical documentation can be found in the repository:

/docs

This includes:

- Architecture diagrams
- Cluster networking explanation
- Observability stack details
- Troubleshooting notes

---

# Screenshots

Screenshots will be added to demonstrate:

- Argo CD application dashboard
- Grafana monitoring dashboards
- Loki log queries
- Lens cluster overview

---

# Why This Project Exists

This project exists to simulate the responsibilities of a DevOps or platform engineer in a controlled environment.

Instead of focusing on application development, the emphasis is on building and operating the **infrastructure platform that applications run on**.

---

# Contact

LinkedIn  
Portfolio  
Email


⸻

Small tip before you commit this

Add this right under the title, it makes GitHub repos look much better:

![Kubernetes](https://img.shields.io/badge/Kubernetes-Platform-blue)
![GitOps](https://img.shields.io/badge/GitOps-ArgoCD-orange)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20Grafana-green)
![Logging](https://img.shields.io/badge/Logging-Loki-purple)


⸻

If you’d like, I can also show you the one README section that instantly makes homelab repos look FAANG-tier (almost nobody includes it, but real platform teams do).