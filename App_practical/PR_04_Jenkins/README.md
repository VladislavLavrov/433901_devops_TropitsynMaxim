# ПР 4. Сборка в Jenkins

В Jenkins создайте Pipeline from SCM. На ветке jenkins путь к файлу JenkinsLab/Jenkinsfile, в master — App_practical/PR_04_Jenkins/Jenkinsfile.

Конвейер собирает образ, запускает сервис web и проверяет его доступность. Для ручной проверки выполните docker compose up -d --build --wait из каталога с Dockerfile.
