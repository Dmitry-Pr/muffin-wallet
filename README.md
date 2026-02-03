# Отчёт по настройке логов и трейсинга muffin-wallet

## Описание выполненной работы

Настроен сбор логов и распределённого трейсинга для muffin-wallet и muffin-currency в Kubernetes (minikube). Логи собираются в Loki, трейсы — в Zipkin. Дашборд в Grafana с поиском по traceId и уровню логов.

## Архитектура решения

1. **Приложение muffin-wallet** развернуто в Kubernetes через Helm chart
2. **Loki** — агрегация логов
3. **Grafana Alloy** — сбор логов из подов Kubernetes, отправка в Loki
4. **Zipkin** — трейсинг
5. **Grafana** — дашборды (логи + трейсы)

## Инструкция по запуску

Задайте абсолютные пути к проектам (подставьте свои пути):
```bash
export MUFFIN_WALLET_DIR=/path/to/muffin-wallet
export MUFFIN_CURRENCY_DIR=/path/to/muffin-currency
```

### 1. Запуск PostgreSQL, Loki, Zipkin, Grafana

```bash
docker-compose up -d
```

### 2. Запуск кластера Kubernetes (minikube)

```bash
minikube start --cpus 4 --memory 4096 --driver=docker
minikube addons enable ingress
```

### 3. Сборка образов

```bash
eval $(minikube docker-env)
```

**muffin-wallet** (из корня проекта muffin-wallet):
```bash
./gradlew :muffin-wallet-server:jibBuildTar
docker load < muffin-wallet-server/build/jib-image.tar
docker tag ghcr.io/dmitry-pr/muffin-wallet:latest muffin-wallet:local
```

**muffin-currency** (из корня проекта muffin-currency):
```bash
cd $MUFFIN_CURRENCY_DIR
docker build -t muffin-currency:local .
```

### 4. Развертывание приложений

```bash
helmfile -f helmfile.local.yaml.gotmpl apply
kubectl apply -f logs/alloy-daemonset.yaml
```

Проверка:
```bash
kubectl get pods
```

### 5. Настройка доступа

```bash
echo "127.0.0.1 metrics.muffin-wallet.local" | sudo tee -a /etc/hosts
sudo minikube tunnel   # в отдельном терминале
```

## Проверка работоспособности

- Loki: `curl http://localhost:3100/ready`
- Zipkin: `curl http://localhost:9411/health`
- Grafana: http://localhost:3000 (admin/admin)
- Дашборд **Логи muffin-wallet** в Grafana

## Генерация трафика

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