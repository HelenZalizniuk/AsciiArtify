# Proof of Concept (PoC): Deploying ArgoCD on a Local k3d Cluster

## 1. Objective

Validate the technical feasibility of deploying **ArgoCD** (GitOps) on the local Kubernetes cluster (**k3d**) selected during the Concept phase for **AsciiArtify**, and configure team access to the ArgoCD Web UI.

## 2. Environment

- **Local Kubernetes tool:** `k3d` (cluster `asciiartify`)
- **GitOps tool:** `ArgoCD v3.6.7`
- **CLI:** `kubectl` (using `alias k=kubectl`)

## 3. Deployment Demo

[![asciicast](https://asciinema.org/a/EwnyWd8SOZWMS7mH.svg)](https://asciinema.org/a/EwnyWd8SOZWMS7mH)

## 4. Step-by-Step Guide

### 4.1. Create Namespace and Install ArgoCD

Because recent ArgoCD manifests include large CRDs (such as `applicationsets.argoproj.io`), apply them using `--server-side`:

```bash
k create namespace argocd
k apply -n argocd --server-side -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```

### 4.2. Verify Pods Status

Wait until all 7 ArgoCD pods reach `1/1 Running`:

```bash
k get pods -n argocd
```

### 4.3. Retrieve the Initial Admin Password

```bash
k -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### 4.4. Access the ArgoCD Web UI

Forward local port `8080` to port `443` of the `argocd-server` service:

```bash
k port-forward svc/argocd-server -n argocd 8080:443
```

Open **`https://localhost:8080`** (or `https://127.0.0.1:8080`) in your browser.

> **Note:** ArgoCD uses **HTTPS** with a self-signed certificate by default. Accept the browser security warning to proceed.

- **Username:** `admin`
- **Password:** output from step 4.3

*(For production setups, replace `port-forward` with an Ingress backed by a valid TLS certificate and change the default admin password.)*

## 5. Summary

- ArgoCD (`v3.6.7`) is deployed cleanly on the local `k3d` cluster (`asciiartify`) with all pods in `1/1 Running` state.
- Web UI access is verified under the `admin` account.
- The environment is ready for the **MVP** stage (GitOps repository integration and automated sync).