# Финальное задание. 11 спринт

# 1. Сборка образа:

```bash
docker build -f docker/Dockerfile -t YOUR_DOCKER_ID/tracker-app:v1 .
```

# 2. Запуск контейнера:

```bash
docker run -d -p 8080:8080 --name tracker-container YOUR_DOCKER_ID/tracker-app:v1
```

# 3. Проверка:

```bash
docker ps
docker logs tracker-container
```
