# Proof of Concept (PoC): Розгортання ArgoCD на локальному кластері k3d

## 1. Мета PoC

Перевірити технічну можливість розгортання GitOps-системи **ArgoCD** на локальному кластері Kubernetes (**k3d**), обраному на етапі Concept для проєкту **AsciiArtify**, та налаштувати безпечний доступ команди до графічного інтерфейсу (Web UI).

## 2. Середовище

- **Інструмент локального Kubernetes:** `k3d` (кластер `asciiartify`)
- **Інструмент GitOps:** `ArgoCD v3.6.7`
- **CLI:** `kubectl` (з аліасом `alias k=kubectl`)

## 3. Демонстрація розгортання

[![asciicast](https://asciinema.org/a/EwnyWd8SOZWMS7mH.svg)](https://asciinema.org/a/EwnyWd8SOZWMS7mH)

## 4. Покрокова інструкція

### 4.1. Створення namespace та встановлення ArgoCD

Оскільки сучасні маніфести ArgoCD містять великі CRD (зокрема `applicationsets.argoproj.io`), застосовуємо їх із прапорцем `--server-side`:

```bash
k create namespace argocd
k apply -n argocd --server-side -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```

### 4.2. Перевірка стану подів

Очікуємо, поки всі 7 компонентів ArgoCD перейдуть у статус `1/1 Running`:

```bash
k get pods -n argocd
```

Результат:
- `argocd-application-controller-0` — `1/1 Running`
- `argocd-applicationset-controller` — `1/1 Running`
- `argocd-dex-server` — `1/1 Running`
- `argocd-notifications-controller` — `1/1 Running`
- `argocd-redis` — `1/1 Running`
- `argocd-repo-server` — `1/1 Running`
- `argocd-server` — `1/1 Running`

### 4.3. Отримання початкового пароля адміністратора

```bash
k -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

### 4.4. Налаштування доступу до Web UI

Для локального доступу використовуємо `port-forward` із локального порту `8080` на порт `443` сервісу `argocd-server`:

```bash
k port-forward svc/argocd-server -n argocd 8080:443
```

Після цього відкриваємо в браузері: **`https://localhost:8080`** (або `https://127.0.0.1:8080`).

> **Важливо:** ArgoCD за замовчуванням працює через **HTTPS** із самопідписаним сертифікатом, тому при першому переході необхідно прийняти попередження безпеки браузера.

- **Username:** `admin`
- **Password:** значення, отримане на кроці 4.3

*(Для продуктивного середовища замість `port-forward` рекомендовано використовувати Ingress із валідним TLS-сертифікатом та змінити початковий пароль адміністратора.)*

## 5. Висновки

- ArgoCD успішно розгорнуто на локальному кластері `k3d` (`asciiartify`) без помилок.
- Усі компоненти системи працюють стабільно (`1/1 Running`).
- Доступ до графічного інтерфейсу `ArgoCD v3.6.7` перевірено під обліковим записом `admin`.
- Інфраструктура готова до наступного етапу — **MVP** (підключення Git-репозиторію та автоматична синхронізація застосунку).