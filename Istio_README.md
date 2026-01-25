# Muffin Wallet Project

Микросервисная архитектура с использованием Spring Boot, Kubernetes и Istio Service Mesh.
Проект демонстрирует реализацию безопасного взаимодействия сервисов (mTLS), управление трафиком, отказоустойчивость (Resilience) и наблюдаемость (Observability).

## Предварительные требования (Prerequisites)

*   **Docker** (должен быть запущен)
*   **Minikube** (локальный кластер Kubernetes)
*   **Helm** и **Helmfile** (менеджеры пакетов)
*   **Istioctl** (CLI для управления Istio)

---

## Пошаговая инструкция по запуску

### 1. Настройка кластера (Cluster Setup)

Запускаем локальный кластер с достаточным количеством ресурсов для работы Java-приложений и Service Mesh.

```bash
minikube start --cpus 4 --memory 4096 --driver=docker
minikube addons enable metrics-server
# Опционально: открыть веб-интерфейс кластера
# minikube dashboard 
```

### 2. Установка Istio (Service Mesh)

Устанавливаем Istio в профиле `demo` (включает Ingress/Egress шлюзы) и включаем автоматическое внедрение прокси-контейнеров (Envoy).

```bash
# Установка control plane Istio
istioctl install --set profile=demo -y

# Включение sidecar-injection для namespace default
kubectl label namespace default istio-injection=enabled

# Установка аддонов для мониторинга (Prometheus, Kiali, Jaeger)
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/addons/kiali.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/addons/jaeger.yaml
```

### 3. Деплой приложений (Deployment)

Разворачиваем микросервисы `muffin-wallet` и `muffin-currency` через Helmfile, а также применяем конфигурации Istio.

```bash
# Установка приложений
helmfile -f helmfile.yaml apply

# Применение сетевых политик и настроек Istio
kubectl apply -f k8s-istio/
```

### 4. Настройка доступа и Трафика

Для доступа к Ingress Gateway с хост-машины необходимо поднять сетевой туннель.

**В отдельном терминале:**
```bash
sudo minikube tunnel
```

**Добавьте запись в `/etc/hosts`:**
```text
127.0.0.1 wallet.example.com
```

**Генерация нагрузки:**
Запустите этот скрипт, чтобы наполнить систему трафиком для визуализации в Kiali/Jaeger.

```bash
while true; do
  curl -s -o /dev/null -w "%{http_code}\n" -X 'POST' \
    'http://wallet.example.com/v1/muffin-wallet/bd3e7887-147f-4aae-8370-51a3618e5f6b/transaction' \
    -H 'accept: application/json' \
    -H 'Content-Type: application/json' \
    -d '{ "to_muffin_wallet_id": "26470cae-f273-469f-bcd1-71f667b48cbc", "amount": 10 }'
  sleep 1
done
```

### 5. Проверка безопасности (Security Check)

Демонстрация работы **AuthorizationPolicy**. Мы создаем под "хакера" с чужим ServiceAccount и пытаемся получить доступ к защищенному сервису валют.

```bash
# 1. Создаем под "хакера" (ServiceAccount: hacker-sa)
kubectl apply -f k8s-istio/06-hacker-test.yaml

# 2. Пытаемся сделать запрос (Ожидается HTTP 403 Forbidden)
kubectl exec -it hacker-pod -- curl -v "http://muffin-currency:8083/rate?from=PLAIN&to=CHOKOLATE"

# 3. Удаляем тестовый под
kubectl delete -f k8s-istio/06-hacker-test.yaml
```

### 6. Observability (Дашборды)

```bash
istioctl dashboard kiali      # Визуализация топологии и mTLS
istioctl dashboard jaeger     # Распределенный трейсинг (Tracing)
istioctl dashboard prometheus # Метрики
```

**Полезные PromQL запросы для Prometheus:**

*   **RPS (Запросов в сек):**
    `rate(istio_requests_total{destination_service_name="muffin-wallet"}[1m])`
*   **Success Rate (%):**
    `sum(rate(istio_requests_total{response_code!~"5.*", destination_service_name="muffin-wallet"}[1m])) / sum(rate(istio_requests_total{destination_service_name="muffin-wallet"}[1m])) * 100`
*   **Latency (95-й перцентиль):**
    `histogram_quantile(0.95, sum(rate(istio_request_duration_milliseconds_bucket{destination_service_name="muffin-wallet"}[1m])) by (le))`

---

## Техническая документация

В этом разделе описано назначение команд и конфигурационных файлов Istio.

### Разбор команд

*   `minikube addons enable metrics-server`: Включает сбор метрик CPU/RAM, необходимых для HPA и мониторинга ресурсов.
*   `kubectl label namespace default istio-injection=enabled`: Ключевая команда для Service Mesh. Она говорит Istio автоматически внедрять контейнер `istio-proxy` (Envoy) во все поды, создаваемые в namespace `default`. Без этого Service Mesh не работает.
*   `sudo minikube tunnel`: Создает сетевой маршрут к ClusterIP сервисам и LoadBalancer'ам (Ingress Gateway) внутри Minikube, делая их доступными по IP `127.0.0.1`.

### Разбор манифестов Istio (папка `k8s-istio`)

#### 1. `01-external-db.yaml` (ServiceEntry)
Позволяет сервисам внутри Mesh обращаться к внешней базе данных.
*   `kind: ServiceEntry`: Регистрирует внешний сервис во внутреннем реестре Istio.
*   `hosts: ["host.minikube.internal"]`: DNS-имя хоста базы данных.
*   `location: MESH_EXTERNAL`: Указывает, что сервис находится вне кластера.

#### 2. `02-ingress.yaml` (Gateway & VirtualService)
Управляет входящим трафиком (North-South traffic).
*   **Gateway**: Открывает порт 80 на LoadBalancer'е Istio и слушает хост `wallet.example.com`.
*   **VirtualService**: Маршрутизирует запросы, пришедшие на Gateway, в конкретный Kubernetes Service `muffin-wallet` на порт 80.

#### 3. `03-resilience.yaml` (Resilience & Retries)
Обеспечивает надежность взаимодействия между кошельком и сервисом валют.
*   **VirtualService**:
    *   `timeout: 2s`: Прерывает запрос, если сервис валют отвечает дольше 2 секунд (Fail Fast).
    *   `retries`: Автоматически повторяет запрос до 3 раз в случае сетевых ошибок или кодов 5xx.
*   **DestinationRule** (Circuit Breaker):
    *   `connectionPool`: Ограничивает количество одновременных соединений и запросов (`maxPendingRequests: 100`), защищая сервис от перегрузки (DDoS или всплесков трафика).

#### 4. `04-security.yaml` (Security)
Реализует принципы Zero Trust.
*   **PeerAuthentication**:
    *   `mtls: mode: STRICT`: Принудительно включает взаимное TLS-шифрование для всего трафика в namespace. Трафик без шифрования отвергается.
*   **AuthorizationPolicy**:
    *   `action: ALLOW`: Разрешает доступ к `muffin-currency` **только** тем сервисам, у которых ServiceAccount равен `default` (то есть нашему кошельку). Любые другие источники (например, `hacker-sa`) получают 403 Forbidden.

#### 5. `05-tracing.yaml` (Telemetry)
Настройка наблюдаемости.
*   `kind: Telemetry`:
    *   `randomSamplingPercentage: 100.00`: Принудительно заставляет Istio отправлять трейсы для 100% запросов в Jaeger (по умолчанию собирается лишь малый процент).