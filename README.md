# Kittygram

Учебное приложение для публикации фотографий котиков. Backend — Django REST Framework, frontend — React, gateway — Nginx, база — PostgreSQL.

## Запуск

1. Скопируйте `.env.example` в `.env` и замените пароль PostgreSQL и SECRET_KEY случайными значениями.
2. Выполните `docker compose up --build -d`.
3. Откройте http://localhost:9000/.
4. Для создания администратора выполните `docker compose exec backend python manage.py createsuperuser`.

При запуске бэкенда выполняются миграции и сборка статики. База данных, статика и медиа сохраняются в отдельных томах.

## GitHub Actions

При пуше в main запускаются проверки бэкенда и фронтенда, затем сборка трёх образов. Для публикации на Docker Hub добавьте в Settings → Secrets and variables → Actions секреты `DOCKER_USERNAME` и `DOCKER_PASSWORD` (токен доступа). Для уведомления в Telegram добавьте `TELEGRAM_TO` и `TELEGRAM_TOKEN`. Без секретов workflow выполняет сборку, но не публикует образы и не отправляет сообщение.

Для запуска опубликованных образов укажите DOCKERHUB_USERNAME в .env и выполните `docker compose -f docker-compose.production.yml pull`, затем `docker compose -f docker-compose.production.yml up -d`.

## Проверка

```bash
pip install -r backend/requirements.txt ruff==0.8.0
ruff check backend/
cd backend
python manage.py test
cd ../frontend
npm ci
CI=true npm test -- --watchAll=false --runInBand
npm run build
```

Для проверок опубликованного проекта создайте tests.yml по образцу tests.yml.example с реальными доменами Kittygram и Taski и вашим Docker Hub. Запустите pytest из корня проекта. Секреты и реальные настройки среды не входят в репозиторий.
