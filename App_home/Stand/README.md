# Домашняя работа. Стенд автономных проверок

docker compose up -d --build --wait web запускает стенд без базы. Интерфейс: http://localhost:5616. Для проверки с MariaDB используйте compose.ci.yaml и переменные STAND_DB_PASSWORD и STAND_DB_ROOT_PASSWORD.

GitHub Actions собирает образ, поднимает временный стенд с MariaDB и проверяет сохранение журнала после пересоздания веб-контейнера.
