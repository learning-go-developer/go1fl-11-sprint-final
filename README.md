# Финальное задание. 11 спринт — Контейнеризация приложения

> **Примечание:** Папки `src/` (исходный код трекера посылок на Go) и `db/` (предустановленная база данных SQLite) предоставлены авторами курса в качестве исходных материалов задания. Моей задачей в рамках работы являлась настройка Docker-окружения.

## Структура проекта

```text
.
├── db/              # [Предоставлено заданием] Файл базы данных tracker.db
├── src/             # [Предоставлено заданием] Исходный код приложения на Go
├── docker/
│   └── Dockerfile   # [Моя работа] Оптимизированный Multi-stage Dockerfile
└── README.md        # [Моя работа] Документация к запуску
```

### 1. Сборка образа:

```bash
docker build -f docker/Dockerfile -t YOUR_DOCKER_ID/tracker-app:v1 .
```

### 2. Запуск контейнера:

```bash
docker run -d -p 8080:8080 --name tracker-container YOUR_DOCKER_ID/tracker-app:v1
```

### 3. Проверка:

```bash
docker ps
docker logs tracker-container
```
