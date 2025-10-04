Требования: 
- Docker
- Docker-compose

Для запуска локально использовать `.env.local` копировать в `.env` файл.

**Запуск:**
```sh
# Сборка образов
make build

# Запуск контейнеры
make up

# Проверить статус
make ps

# Посмотреть логи
make logs

# Остановить и удалить контйнеры
make down
```

### Подключение 
**Postgresql**
```bash
# Изнутри контейнера .env переменная 
DATABASE_URL=postgresql://admin:SecurePassword123@booking-postgres:5432/spbstu_room_booking
# С хоста
DATABASE_URL=postgresql://admin:SecurePassword123@localhost:5432/spbstu_room_booking
```
**Redis**
```sh
# .env переменная 
REDIS_URL=redis://:SecureRedisPass456@booking-redis:6379/0
# С хоста
REDIS_URL=redis://:SecureRedisPass456@localhost:6379/0
```
**Nats**
```sh
# .env переменная 
NATS_URL=nats://booking-nats:4222
# С хоста
NATS_URL=nats://localhost:4222
```

