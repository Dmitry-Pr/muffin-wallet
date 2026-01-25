# PromQL запросы для мониторинга muffin-wallet

## 1. Количество запросов в секунду по каждому методу REST API

```promql
sum(rate(http_server_requests_seconds_count{application="muffin-wallet"}[1m])) by (method, uri)
```

## 2. Количество ошибок в логах приложения

```promql
sum(rate(http_server_requests_seconds_count{application="muffin-wallet", status=~"4..|5.."}[1m])) by (status, method, uri)
```

## 3. 99-й персентиль времени ответа HTTP

```promql
histogram_quantile(0.99, 
  sum(rate(http_server_requests_seconds_bucket{application="muffin-wallet"}[1m])) by (le, method, uri)
) * 1000
```

## 4. Количество активных соединений к базе данных PostgreSQL

```promql
hikaricp_connections_active{application="muffin-wallet", pool="HikariPool-1"}
```
