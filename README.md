# Отчёт по настройке мониторинга Prometheus для muffin-wallet

## Описание выполненной работы

Настроен мониторинг производительности приложения `muffin-wallet` в Kubernetes (minikube) с использованием Prometheus. Реализован сбор метрик приложения, включая количество запросов в секунду, процент ошибок, 99-й персентиль времени ответа и количество подключений к базе данных PostgreSQL.

## Архитектура решения

1. **Приложение muffin-wallet** развернуто в Kubernetes через Helm chart
2. **Prometheus** развернут в docker-compose, скрейпит метрики **через Ingress**
3. **Метрики приложения** собираются через Spring Boot Actuator (`/actuator/prometheus`)

## Инструкция по запуску

### 1. Запуск базы данных PostgreSQL

```bash
cd local-env
docker-compose up -d
```

### 2. Запуск кластера Kubernetes (minikube)

```bash
minikube start --cpus 4 --memory 4096 --driver=docker
minikube addons enable metrics-server
minikube addons enable ingress
```

### 3. Развертывание приложения muffin-wallet

```bash
helmfile -f helmfile.local.yaml apply
```

Проверка:
```bash
kubectl get pods -l app=muffin-wallet
kubectl get svc | grep muffin-wallet
```

Должны быть созданы:
- Под `muffin-wallet-xxx` (приложение)
- Сервис `muffin-wallet-metrics` (ClusterIP)
- Ingress `muffin-wallet-metrics` для доступа к метрикам

### 4. Установка Ingress Controller

Проверьте, что ingress controller запущен:
```bash
kubectl get pods -n ingress-nginx
```

### 5. Настройка доступа к Ingress

Добавьте запись в `/etc/hosts`:
```bash
echo "127.0.0.1 metrics.muffin-wallet.local" | sudo tee -a /etc/hosts
```

Запустите minikube tunnel (в отдельном терминале):
```bash
sudo minikube tunnel
```

### 6. Запуск Prometheus

Prometheus скрейпит Ingress по `host.docker.internal:80`. В Ingress добавлено правило для этого хоста.

```bash
cd prometheus
docker-compose up -d
cd ..
```

### 7. Проверка работоспособности

**Проверка метрик приложения через Ingress:**
```bash
curl http://metrics.muffin-wallet.local/actuator/prometheus | head -20
```

**Проверка Prometheus:**
- Откройте `http://localhost:9090`
- Перейдите в **Status → Targets**
- Убедитесь, что target `muffin-wallet` имеет статус **UP**

## PromQL запросы для требуемых метрик

Все запросы находятся в файле `prometheus/promql-queries.md`.

### 1. Количество запросов в секунду по каждому методу REST API

```promql
sum(rate(http_server_requests_seconds_count{application="muffin-wallet"}[1m])) by (method, uri)
```

<img width="1913" height="893" alt="image" src="https://github.com/user-attachments/assets/236ca95c-37b4-4ee4-8ff0-b8f2eaaef1b5" />


### 2. Количество ошибок в логах приложения

```promql
sum(rate(http_server_requests_seconds_count{application="muffin-wallet", status=~"4..|5.."}[1m])) by (status, method, uri)
```

<img width="1910" height="853" alt="image" src="https://github.com/user-attachments/assets/4f875be7-79e0-4bae-a438-0eddb066b74c" />


### 3. 99-й персентиль времени ответа HTTP

```promql
histogram_quantile(0.99, 
  sum(rate(http_server_requests_seconds_bucket{application="muffin-wallet"}[1m])) by (le, method, uri)
) * 1000
```

<img width="1914" height="925" alt="image" src="https://github.com/user-attachments/assets/05147f33-9c63-41d9-99de-7e45b40026d4" />


### 4. Количество активных соединений к базе данных PostgreSQL

```promql
hikaricp_connections_active{application="muffin-wallet", pool="HikariPool-1"}
```

<img width="1918" height="791" alt="image" src="https://github.com/user-attachments/assets/21b831b5-28e9-45b4-808b-5ebc2f96e0ad" />


## Проверка метрик

1. Откройте Prometheus UI: `http://localhost:9090`
2. В разделе **Graph** выполните PromQL запросы из `promql-queries.md`
3. Запустите генерацию трафика (см. ниже) — без него метрики по запросам, ошибкам и перцентилям будут пустыми.

## Генерация трафика

Запустите в отдельном терминале. Трафик идёт через Ingress (`metrics.muffin-wallet.local`). В цикле чередуются успешные запросы и запросы, дающие **404**, **400**, **500** — так Prometheus соберёт и ошибки в логах, и перцентили.

**Сначала создайте два кошелька и подставьте их `id` в `FROM_ID` и `TO_ID`:**

```bash
# Создать кошельки, запомнить id из ответа
curl -X POST http://metrics.muffin-wallet.local/v1/muffin-wallets \
  -H "Content-Type: application/json" \
  -d '{"type": "CHOKOLATE", "owner_name": "Jack"}'
curl -X POST http://metrics.muffin-wallet.local/v1/muffin-wallets \
  -H "Content-Type: application/json" \
  -d '{"type": "CHOKOLATE", "owner_name": "Jill"}'
```

**Постоянная генерация трафика (успехи + 404, 400, 500):**

```bash
FROM_ID="602a9d5b-2517-4583-a81d-e3f55d4e609f"
TO_ID="accd25af-b5ec-4b32-aacb-82a65c13d121"
BASE="http://metrics.muffin-wallet.local"

while true; do
  curl -s -o /dev/null "$BASE/v1/muffin-wallets"
  curl -s -o /dev/null "$BASE/v1/muffin-wallets?owner_name=Jack"
  curl -s -o /dev/null -X POST "$BASE/v1/muffin-wallet/$FROM_ID/transaction" \
    -H "Content-Type: application/json" \
    -d "{\"to_muffin_wallet_id\": \"$TO_ID\", \"amount\": 10}"
  curl -s -o /dev/null "$BASE/v1/muffin-wallet/00000000-0000-0000-0000-000000000000"   # 404
  curl -s -o /dev/null "$BASE/v1/muffin-wallet/not-a-uuid"                               # 400
  curl -s -o /dev/null -X POST "$BASE/v1/muffin-wallets" \
    -H "Content-Type: application/json" \
    -d '{"owner_name": "Owner"}'                                                          # 500
  sleep 1
done
```
