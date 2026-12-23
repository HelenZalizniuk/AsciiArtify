# MVP: Розгортання «AsciiArtify» через ArgoCD (GitOps)

> 🇬🇧 [English version](./MVP.en.md)

## 1. Мета етапу

Після успішного завершення PoC було реалізовано етап MVP: налаштовано безперервну доставку (GitOps) для застосунку **AsciiArtify** (`go-demo-app`) за допомогою **ArgoCD** у локальному кластері **k3d** (`asciiartify`).

---

## 2. Налаштування GitOps та ArgoCD

1. **Fork репозиторію продукту:**  
   Створено форк [`den-vasyliev/go-demo-app`](https://github.com/den-vasyliev/go-demo-app) → [`HelenZalizniuk/go-demo-app`](https://github.com/HelenZalizniuk/go-demo-app).
2. **Створення застосунку в ArgoCD (`v3.6.7`):**
   - **Application Name:** `demo`
   - **Project:** `default`
   - **Sync Policy:** `Automatic` (`ENABLE AUTO-SYNC`)
   - **Sync Options:** `Auto-Create Namespace`
   - **Repository URL:** `https://github.com/HelenZalizniuk/go-demo-app.git`
   - **Revision:** `HEAD`
   - **Path:** `helm`
   - **Cluster URL:** `https://kubernetes.default.svc`
   - **Namespace:** `demo`
3. **Статус розгортання:**  
   Усі ресурси та поди застосунку перейшли у стан **`Healthy / Synced`**. Зовнішній трафік маршрутизується через сервіс `ambassador` (тип `NodePort`).

---

## 3. Демо 1: Перевірка функціоналу застосунку

Продемонстровано стан подів та сервісів у namespace `demo`, проброс порту (`kubectl port-forward svc/ambassador -n demo 8082:80`) та успішну відповідь API (`k8sdiy-api:599e1af`) через `curl`.

[![asciicast](https://asciinema.org/a/yJlu9x4abtiVURZa.svg)](https://asciinema.org/a/yJlu9x4abtiVURZa)

Пряме посилання: [https://asciinema.org/a/yJlu9x4abtiVURZa](https://asciinema.org/a/yJlu9x4abtiVURZa)

---

## 4. Демо 2: Автоматична синхронізація ArgoCD (GitOps)

Продемонстровано повний цикл GitOps: зміна кількості реплік `front.replicas` (`2` → `1`) у файлі `helm/values.yaml` у форку `HelenZalizniuk/go-demo-app`, `git commit` / `git push` у гілку `main` та автоматичне оновлення стану `deployment/demo-front` у кластері `k3d` силами ArgoCD без ручного `kubectl apply`.

[![asciicast](https://asciinema.org/a/CXO1SdIyEEnwsFHM.svg)](https://asciinema.org/a/CXO1SdIyEEnwsFHM)

Пряме посилання: [https://asciinema.org/a/CXO1SdIyEEnwsFHM](https://asciinema.org/a/CXO1SdIyEEnwsFHM)

---

## 5. Висновки

- Реалізовано повний GitOps-цикл розгортання MVP **AsciiArtify** за допомогою **ArgoCD** та **Helm**.
- Підтверджено коректну роботу розгорнутих сервісів (`demo-front`, `demo-api`, `demo-ascii`, `demo-img`, `demo-data`, `db`, `cache`, `nats`, `ambassador`).
- Підтверджено автоматичне відстеження змін у Git-репозиторії та синхронізацію стану Kubernetes-кластера.