# --- Этап 1: Сборка приложения на базе golang:1.22-alpine как builder ---
FROM golang:1.22-alpine AS builder

# Устанавливаем gcc и musl-dev для сборки CGO
RUN apk add --no-cache gcc musl-dev

WORKDIR /build

# Сначала копируем файлы зависимостей для эффективного кэширования слоев Docker.
# Кэш этого шага сбросится только при изменении go.mod или go.sum,
# что избавит от долгого скачивания библиотек из сети при каждой сборке кода.
COPY src/go.mod src/go.sum ./
RUN go mod download

# Копируем остальной исходный код (изменения здесь не затронут слой с зависимостями)
COPY src/ .

# ВНИМАНИЕ НА ФЛАГИ: 
# musl-линковка, для полной автономии бинарника
RUN CGO_ENABLED=1 GOOS=linux go build \
    -ldflags "-linkmode external -extldflags '-static'" \
    -o tracker-app main.go parcel.go

# --- Этап 2: Финальный scratch образ ---
    # считаю scratch безопаснее + экономия места
FROM scratch

# Заходим в корень контейнера
WORKDIR /

# Копируем скомпилированный бинарник из builder-этапа
COPY --from=builder /build/tracker-app .

# Копируем базу данных из папки db/ на хосте прямо в корень рядом с бинарником
COPY db/tracker.db .

EXPOSE 8080

CMD ["/tracker-app"]