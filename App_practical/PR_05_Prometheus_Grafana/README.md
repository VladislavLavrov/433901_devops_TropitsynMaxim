# ПР 5. Prometheus и Grafana

Для общего Prometheus: docker compose up -d --build --wait. В prometheus/prometheus.yml укажите адрес калькулятора, доступный серверу Prometheus. В дашборде и правилах оповещений укажите тот же instance.

Для локальной конфигурации в Linux или WSL: bash scripts/init-local-env.sh, затем docker compose -f compose.local.yaml up -d --build --wait. Калькулятор: http://localhost:5316, Prometheus: http://localhost:19016, Grafana: http://localhost:13016. Пароль Grafana создаётся в .env. Тестовые запросы: scripts/generate-traffic.sh.
