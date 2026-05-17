# Effective Mobile DevOps Test

Простое web-приложение, доступное через Nginx reverse proxy. Backend и Nginx запускаются в отдельных Docker-контейнерах.

## Структура

```text
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Архитектура

```text
Client -> localhost:80 -> nginx -> backend:8080
```

Backend доступен только внутри Docker-сети. На хост публикуется только порт `80` контейнера Nginx.

## Запуск

```bash
docker compose up -d --build
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ:

```text
Hello from Effective Mobile!
```

Проверить контейнеры:

```bash
docker compose ps
```

## Остановка

```bash
docker compose down
```

## Использованные технологии

- Python HTTP server
- Nginx
- Docker
- Docker Compose
