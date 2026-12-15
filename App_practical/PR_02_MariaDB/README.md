# ПР 2. Калькулятор и MariaDB

Из папки проекта в Linux или WSL: bash scripts/init-server-env.sh, затем docker compose up -d --build --wait.

Калькулятор: http://localhost:5316. Успешные операции записываются в таблицу DataInputVariants. Готовность базы: /health/ready. Пароли создаются в локальном .env.
