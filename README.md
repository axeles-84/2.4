# 🚀 Задание 2.4 — Helm: несколько версий приложения в разных namespace

> Практическая работа по Kubernetes и Helm  
> Репозиторий: [github.com/axeles-84/2.4](https://github.com/axeles-84/2.4)  
> Среда: MicroK8s · Helm 3.x

---

## 📋 Содержание

- [🟢 Задание 1 — Helm-чарт для приложения](#-задание-1--helm-чарт-для-приложения)
- [🔵 Задание 2 — Несколько версий в разных namespace](#-задание-2--несколько-версий-в-разных-namespace)
- [🧠 Выводы](#-выводы)
- [📂 Структура репозитория](#-структура-репозитория)
- [⚙️ Быстрый старт](#️-быстрый-старт)

---

## 🟢 Задание 1 — Helm-чарт для приложения

**Цель:** упаковать приложение (nginx + multitool) в Helm-чарт, где каждый компонент — отдельный Deployment, а версия образа меняется через переменные чарта.

### 📦 Структура чарта

```text
web-app/
├── Chart.yaml
├── values.yaml          # значения по умолчанию
├── values-v1.yaml       # версия 1 (nginx 1.25) — для app1
├── values-v2.yaml       # версия 2 (nginx 1.27) — для app1
├── values-v3.yaml       # версия 3 (nginx 1.29) — для app2
├── values-prod.yaml     # пример prod-окружения
└── templates/
    ├── nginx.yaml       # Deployment + Service для nginx
    └── multitool.yaml   # Deployment для multitool
```

### 🔑 Ключевые решения

| Требование | Как реализовано |
|---|---|
| Каждый компонент — отдельный Deployment | `templates/nginx.yaml` и `templates/multitool.yaml` — два независимых объекта |
| Версия образа меняется через переменные | `nginx.tag` и `multitool.tag` в `values.yaml`; переопределение через `-f values-v*.yaml` или `--set` |
| Деплой в разные окружения | Отдельные values-файлы под каждую версию/окружение |

### 📄 Ключевые фрагменты

**`values.yaml` — базовые значения:**

```yaml
nginx:
  image: nginx
  tag: "1.25"          # ← версия nginx

multitool:
  image: wbitt/network-multitool
  tag: "latest"        # ← версия multitool
```

**`templates/nginx.yaml` — подстановка образа:**

```yaml
image: "{{ .Values.nginx.image }}:{{ .Values.nginx.tag }}"
```

### ✅ Проверка чарта

```bash
helm lint web-app
# → 1 chart(s) linted, 0 chart(s) failed

helm template web-v1 web-app -f web-app/values-v1.yaml | grep image:
# → image: "nginx:1.25"
```

**Скриншот 1 — структура чарта и линтер:**

![Скриншот 1 — структура и линтер](1.PNG)

---

## 🔵 Задание 2 — Несколько версий в разных namespace

**Цель:** запустить три копии приложения — две версии в `app1`, одну в `app2`.

### 🗂 Namespace и релизы

| Namespace | Релиз | Values-файл | Версия nginx |
|---|---|---|---|
| `app1` | `web-v1` | `values-v1.yaml` | `1.25` |
| `app1` | `web-v2` | `values-v2.yaml` | `1.27` |
| `app2` | `web-v3` | `values-v3.yaml` | `1.29` |

### 🛠 Установка

```bash
# Создать namespace
kubectl create namespace app1
kubectl create namespace app2

# Установить три релиза
helm install web-v1 ./web-app -f ./web-app/values-v1.yaml -n app1
helm install web-v2 ./web-app -f ./web-app/values-v2.yaml -n app1
helm install web-v3 ./web-app -f ./web-app/values-v3.yaml -n app2
```

> Имена релизов (`web-v1`, `web-v2`) должны быть **уникальны** — они используются в именах ресурсов (`{{ .Release.Name }}-nginx`), поэтому два релиза в одном namespace не конфликтуют.

### 🔍 Проверка

**Список релизов:**

```bash
helm list -A
```

Ожидаемо:

```text
NAME     NAMESPACE   STATUS     CHART
web-v1   app1        deployed   web-app-0.1.0
web-v2   app1        deployed   web-app-0.1.0
web-v3   app2        deployed   web-app-0.1.0
```

**Скриншот 2 — список Helm-релизов:**

![Скриншот 2 — helm list -A](2.PNG)

**Поды в app1 — 4 пода (2 релиза × 2 компонента):**

```bash
kubectl get pods -n app1
```

**Скриншот 3 — поды в namespace app1:**

![Скриншот 3 — поды в app1](3.PNG)

**Поды в app2 — 2 пода (1 релиз × 2 компонента):**

```bash
kubectl get pods -n app2
```

**Скриншот 4 — поды в namespace app2:**

![Скриншот 4 — поды в app2](4.PNG)

**Версии образов — ключевой скриншот:**

```bash
kubectl get deploy -A -o custom-columns=\
'NAMESPACE:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image'
```

Ожидаемо:

```text
NAMESPACE   NAME              IMAGE
app1        web-v1-nginx      nginx:1.25
app1        web-v1-multitool  wbitt/network-multitool:latest
app1        web-v2-nginx      nginx:1.27
app1        web-v2-multitool  wbitt/network-multitool:latest
app2        web-v3-nginx      nginx:1.29
app2        web-v3-multitool  wbitt/network-multitool:latest
```

**Скриншот 5 — версии образов в разных namespace:**

![Скриншот 5 — версии образов](5.PNG)

---

## 🧠 Выводы

| Задание | Ключевой инсайт |
|---|---|
| Helm-чарт | Версия образа вынесена в `values.yaml`; для разных окружений достаточно `-f values-*.yaml` |
| Разные namespace | Имена релизов должны быть уникальны; namespace изолируют ресурсы, позволяя запускать одинаковые компоненты с разными версиями |
| Проверка версий | `kubectl get deploy -A -o custom-columns=...` — самый наглядный способ показать, что каждая копия работает со своим тегом |

---

## 📂 Структура репозитория

```text
.
├── web-app/                  # Helm-чарт
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── values-v1.yaml
│   ├── values-v2.yaml
│   ├── values-v3.yaml
│   ├── values-prod.yaml
│   └── templates/
│       ├── nginx.yaml
│       └── multitool.yaml
├── 1.PNG                     # Задание 1: структура / линтер
├── 2.PNG                     # Задание 2: helm list
├── 3.PNG                     # Задание 2: поды в app1
├── 4.PNG                     # Задание 2: поды в app2
├── 5.PNG                     # Задание 2: версии образов
└── README.md
```

---

## ⚙️ Быстрый старт

```bash
# 1. Проверить чарт
helm lint web-app
helm template web-v1 web-app -f web-app/values-v1.yaml

# 2. Создать namespace
kubectl create namespace app1
kubectl create namespace app2

# 3. Установить три версии
helm install web-v1 web-app -f web-app/values-v1.yaml -n app1
helm install web-v2 web-app -f web-app/values-v2.yaml -n app1
helm install web-v3 web-app -f web-app/values-v3.yaml -n app2

# 4. Проверить
helm list -A
kubectl get pods -n app1
kubectl get pods -n app2
kubectl get deploy -A -o custom-columns='NAMESPACE:.metadata.namespace,NAME:.metadata.name,IMAGE:.spec.template.spec.containers[0].image'

# 5. Очистка (когда закончите)
helm uninstall web-v1 -n app1
helm uninstall web-v2 -n app1
helm uninstall web-v3 -n app2
kubectl delete namespace app1 app2
```
