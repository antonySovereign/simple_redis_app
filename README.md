REST API сервис на Go для работы с Redis в качестве in-memory хранилища и системы кэширования.

Проект демонстрирует базовые принципы работы с Redis, использование TTL (time-to-live) и построение лёгкого HTTP API для управления данными.

---

## 🚀 Возможности

* Установка значений с TTL
* Получение данных по ключу
* Проверка времени жизни (TTL)
* Простое HTTP API
* Высокая скорость за счёт in-memory хранения

---

## 🧱 Технологии

* Go
* Redis
* net/http
* go-redis v9

---

## 📁 Структура проекта

```
simple_redis_app/
├── internal/
│   └── cache/
│       └── cache.go      # Работа с Redis
├── cmd/server/main.go    # Точка входа
├── go.mod
├── go.sum
└── README.md
```

---

## ⚙️ Запуск Redis

### Через Docker (рекомендуется)

```bash
docker run -d -p 6379:6379 redis
```

---

### Локальная установка

**macOS:**

```bash
brew install redis
brew services start redis
```

**Linux:**

```bash
sudo apt install redis-server
sudo systemctl start redis-server
```

---

### Проверка

```bash
redis-cli
ping
```

Ожидаемый ответ:

```
PONG
```

---

## ⚙️ Запуск проекта

```bash
git clone https://github.com/antonysovereign/simple_redis_app
cd redis_cache_service

go mod tidy
go run cmd/server/main.go
```

Сервер будет доступен по адресу:
http://localhost:8080

---

## 📡 API

### Установить значение

```http
GET /set?key={key}&value={value}
```

Пример:

```bash
curl "http://localhost:8080/set?key=username&value=John"
```

---

### Получить значение

```http
GET /get?key={key}
```

---

### Проверить TTL

```http
GET /ttl?key={key}
```

---

## 🧪 Примеры

```bash
# Установка значения
curl "http://localhost:8080/set?key=test&value=hello"

# Получение значения
curl "http://localhost:8080/get?key=test"

# Проверка TTL
curl "http://localhost:8080/ttl?key=test"
```

---

## 🧠 Реализация

Кэш инкапсулирован в структуре:

```go
type Cache struct {
    rdb *redis.Client
}
```

### Основные методы:

* `Set(key, value, ttl)` — сохранение значения
* `Get(key)` — получение значения
* `TTL(key)` — получение времени жизни

---

## ⚡ Особенности

* Используется TTL (по умолчанию ~10 секунд)
* Все данные хранятся в памяти
* Очень высокая скорость доступа
* Минимальная зависимость от внешних сервисов