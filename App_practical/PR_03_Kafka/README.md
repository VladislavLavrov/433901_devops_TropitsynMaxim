# ПР 3. Kafka и MariaDB

Из папки проекта в Linux или WSL: bash scripts/init-server-env.sh, затем docker compose -f compose.yaml -f compose.local.yaml up -d --build --wait.

Калькулятор: http://localhost:5316. Тема Kafka: tropitsyn16-calculations. Для общего брокера укажите KAFKA_BOOTSTRAP_SERVERS в локальном .env и запускайте только compose.yaml.
