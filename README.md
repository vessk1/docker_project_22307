# Docker Compose Project

## Структура

- backend/ - Flask API
- frontend/ - Nginx frontend
- compose.yml - Docker Compose конфигурация

## Стартиране

```bash
docker compose up --build
```

Frontend:
http://localhost:8080

## Компоненти

### Backend
Flask API на порт 5000.

### Frontend
Nginx сървира статичен сайт и проксира /api към backend.

### Database
PostgreSQL контейнер.

## Комуникация

Frontend -> Backend чрез Docker network.
Backend -> Database чрез hostname `db`.
