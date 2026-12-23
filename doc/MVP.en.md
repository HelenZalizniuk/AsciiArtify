# MVP: Deploying "AsciiArtify" via ArgoCD (GitOps)

> 🇺🇦 [Українська версія](./MVP.md)

## 1. Goal

Following the successful PoC, the MVP stage implements continuous delivery (GitOps) for the **AsciiArtify** (`go-demo-app`) application using **ArgoCD** on a local **k3d** cluster (`asciiartify`).

---

## 2. GitOps & ArgoCD Configuration

1. **Forked Application Repository:**  
   Forked [`den-vasyliev/go-demo-app`](https://github.com/den-vasyliev/go-demo-app) → [`HelenZalizniuk/go-demo-app`](https://github.com/HelenZalizniuk/go-demo-app).
2. **ArgoCD Application (`v3.6.7`):**
   - **Application Name:** `demo`
   - **Project:** `default`
   - **Sync Policy:** `Automatic` (`ENABLE AUTO-SYNC`)
   - **Sync Options:** `Auto-Create Namespace`
   - **Repository URL:** `https://github.com/HelenZalizniuk/go-demo-app.git`
   - **Revision:** `HEAD`
   - **Path:** `helm`
   - **Cluster URL:** `https://kubernetes.default.svc`
   - **Namespace:** `demo`
3. **Deployment Status:**  
   All application workloads reached **`Healthy / Synced`**. Traffic is routed via the `ambassador` (`NodePort`) service.

---

## 3. Demo 1: Application Functionality Verification

Demonstrates running pods and services in the `demo` namespace, port-forwarding (`kubectl port-forward svc/ambassador -n demo 8082:80`), and receiving a live API response (`k8sdiy-api:599e1af`) via `curl`.

[![asciicast](https://asciinema.org/a/yJlu9x4abtiVURZa.svg)](https://asciinema.org/a/yJlu9x4abtiVURZa)

Direct link: [https://asciinema.org/a/yJlu9x4abtiVURZa](https://asciinema.org/a/yJlu9x4abtiVURZa)

---

## 4. Demo 2: ArgoCD Automatic Sync (GitOps)

Demonstrates the full GitOps cycle: updating `front.replicas` (`2` → `1`) in `helm/values.yaml` in `HelenZalizniuk/go-demo-app`, pushing the commit to `main`, and observing ArgoCD automatically reconcile `deployment/demo-front` in the `k3d` cluster without manual `kubectl apply`.

[![asciicast](https://asciinema.org/a/CXO1SdIyEEnwsFHM.svg)](https://asciinema.org/a/CXO1SdIyEEnwsFHM)

Direct link: [https://asciinema.org/a/CXO1SdIyEEnwsFHM](https://asciinema.org/a/CXO1SdIyEEnwsFHM)

---

## 5. Conclusion

- Implemented an end-to-end GitOps deployment workflow for **AsciiArtify** MVP using **ArgoCD** and **Helm**.
- Verified application availability and API responses across deployed microservices.
- Confirmed automated Git change detection and cluster state reconciliation.