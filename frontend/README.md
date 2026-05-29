# Kittygram

## Описание
Социальная сеть для котиков. Пользователи могут добавлять своих котиков, указывать их цвет, год рождения и достижения.

## Технологии
- Django
- Django REST Framework
- React
- PostgreSQL
- Docker
- Nginx
- GitHub Actions

## Как развернуть проект

1. Клонируйте репозиторий
2. Создайте файл `.env` с переменными:
   - SECRET_KEY
   - DB_NAME
   - DB_USER
   - DB_PASSWORD
   - DB_HOST=db
   - DB_PORT=5432
3. Запустите `docker-compose up -d`
4. Выполните миграции: `docker-compose exec backend python manage.py migrate`
5. Создайте суперпользователя: `docker-compose exec backend python manage.py createsuperuser`