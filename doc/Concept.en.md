# Concept: Selecting a Local Kubernetes Cluster for AsciiArtify

## 1. Introduction

**AsciiArtify** is a startup building a service that converts images into ASCII art using Machine Learning. Since the team plans to deploy and scale the product on Kubernetes, the development and Proof of Concept (PoC) phase requires a reliable, lightweight tool for running a local Kubernetes cluster.

This document compares three popular local Kubernetes solutions:
- **minikube** - a classic tool for running a single-node Kubernetes cluster (inside a VM or container) for local development and testing.
- **kind (Kubernetes IN Docker)** - a tool that runs Kubernetes nodes as Docker containers, originally designed for testing Kubernetes itself and CI/CD pipelines.
- **k3d** - a lightweight wrapper for running **k3s** (Rancher/SUSE) clusters inside Docker containers.

It also evaluates Docker Desktop licensing risks and the open-source alternative **Podman**.

---

## 2. Key Features & Comparison Matrix

| Criterion | minikube | kind | k3d |
| :--- | :--- | :--- | :--- |
| **Architecture** | VM or container (Docker/Podman) | Docker/Podman containers (kubeadm) | Docker/Podman containers (k3s) |
| **Supported OS** | Linux, macOS, Windows | Linux, macOS, Windows | Linux, macOS, Windows |
| **Supported Architectures** | amd64, arm64, arm | amd64, arm64 | amd64, arm64, arm |
| **Startup Speed** | Moderate (30-90 s) | Fast (15-30 s) | Very fast (5-15 s) |
| **Resource Footprint (RAM/CPU)** | High (especially with VM) | Medium | Low (optimized k3s) |
| **Multi-node Clusters** | Supported (limited) | Native support | Native support |
| **Built-in LoadBalancer / Ingress** | Via addons (`ingress`, `tunnel`) | Requires manual setup | Built-in Traefik + ServiceLB |
| **Podman Support** | Native (`--driver=podman`) | Experimental | Limited (relies on Docker socket) |
| **Extras / Addons** | Rich set (Dashboard, Metrics, Registry) | Minimalist (vanilla k8s) | Built-in local registry, easy image import |
| **CI/CD Automation** | Heavier in CI | Very good | Excellent (ideal for fast PoCs) |

---

## 3. Docker Licensing Risks & Podman Alternative

Since 2022, **Docker Desktop** requires a paid subscription for larger organizations (>250 employees or >$10M annual revenue).
- **Current stage:** For AsciiArtify (2 developers), Docker Desktop remains free.
- **Scaling risk:** As the company grows, commercial licensing costs will apply.
- **Mitigation:** **Docker Engine** on Linux/WSL2 remains open-source under the Apache 2.0 license regardless of company size. **Podman** is another viable daemonless, rootless, Docker CLI-compatible alternative.

---

## 4. Pros and Cons

### minikube
- **Pros:** Extensive documentation, large community, built-in addons (dashboard, metrics-server, ingress), native Podman support.
- **Cons:** Higher resource usage, slower startup time, less convenient for spinning up and tearing down multi-node clusters frequently.

### kind
- **Pros:** Closest to upstream Kubernetes (`kubeadm`), very stable in CI/CD, declarative multi-node cluster configuration via YAML.
- **Cons:** No built-in Ingress/LoadBalancer out of the box; slightly steeper networking setup for local dev.

### k3d
- **Pros:** Near-instant startup (seconds), minimal memory footprint, built-in Traefik Ingress and ServiceLB, effortless multi-node setup and local image registry.
- **Cons:** Based on k3s (lightweight distribution without some legacy drivers), which may introduce minor differences compared to full-blown cloud Kubernetes clusters.

---

## 5. Demo (k3d + Hello World)

Recorded session demonstrating `k3d` cluster creation and deploying a sample `Hello World` (nginx) application:

[![asciicast](https://asciinema.org/a/Pvg51pnhEtEU8LQ9.svg)](https://asciinema.org/a/Pvg51pnhEtEU8LQ9)

Commands executed in the demo:
```bash
# Create a k3d cluster with port mapping 8081 -> 80
k3d cluster create asciiartify -p "8081:80@loadbalancer"

# Verify nodes
kubectl get nodes

# Deploy a sample Hello World application (nginx)
kubectl create deployment hello-world --image=nginx:alpine
kubectl expose deployment hello-world --port=80 --type=ClusterIP
kubectl get pods,svc
```

---

## 6. Conclusions & Recommendations

For **AsciiArtify**, **`k3d`** is the recommended tool for local development and the PoC phase:
1. **Low barrier to entry** for a development team without dedicated DevOps experience.
2. **Fast startup and low resource usage**, making it easy to recreate clusters on developer laptops.
3. **Ready for upcoming phases (ArgoCD PoC and MVP)** thanks to built-in Ingress/LoadBalancer and straightforward port forwarding.
4. To avoid future licensing risks, the team should run on **Docker Engine** (Linux/WSL2) and keep container workflows compatible with **Podman**.