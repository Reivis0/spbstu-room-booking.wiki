 > [!Warning]
 > Сервис отвечает за расчет свободного для бронирования времени, валидацию попыток бронирования и получения списка занятых слотов. Реализован асинхронно.

## Основные компоненты
- Протокол: gRPC
- База данных: PostgreSQL (асинхронный клиент libpq) 
- Кэш: Redis (асинхронный клиент hiredis + libevent)
- Брокер сообщений: Nats (публикация событий)

## API Эндпоинты

1.  **ComputeIntervals**
Расчет доступных слотов для бронирования в указанный день.

- **Request (`IntervalRequest`):**
    - `room_id` (string): Идентификатор комнаты.
    - `date` (string): Дата в формате ISO (YYYY-MM-DD).
    - `start_time` (string, опц.): Начало желаемого диапазона (по дефолту 09:00).
    - `end_time` (string, опц.): Конец желаемого диапазона (по дефолту 21:00).
- **Response (`IntervalResponse`):**
    - `available_slots`: Список объектов, содержащих `start_time` и `end_time` (свободные интервалы).
- **Логика обработки:**
    1. **Проверка кэша (Redis):** Ищет ключ `roomservice:intervals:{room_id}:{date}`. Если найден — возвращает готовый JSON-ответ.
    2. **Запрос в БД (PostgreSQL):** Если кэша нет, запрашивает все _подтвержденные_ и _ожидающие_ бронирования для комнаты на эту дату.
    3. **Алгоритм:** Вычитает из рабочего диапазона (9:00–21:00) занятые интервалы, формируя сетку свободных слотов.
    4. **Сохранение в кэш:** Результат сохраняется в Redis с TTL 15 минут.
    5. **NATS:** Публикует событие `events.schedule_refreshed` с payload `{"event": "schedule_refreshed", ...}`.
#### Пример
###### Request
```
{
	"room_id": "ROOM-101",
	"date": "2025-10-11",
	"start_time": "10:00",
	"end_time": "12:00"
}
```
###### Response
```
{
	"available_slots": [
		{
			"start_time": "10:00",
			"end_time": "11:00"
		},
		{
			"start_time": "11:00",
			"end_time": "12:00"
		}
	]
}
```
---

2. **Validate**
Проверяет возможность создания конкретного бронирования (валидация данных и конфликтов).

- **Request** (`ValidateRequest`):**
    - `room_id` (string): Идентификатор комнаты.
    - `date` (string): Дата.
    - `start_time` (string): Время начала.
    - `end_time` (string): Время конца.
- **Response (`ValidateResponse`):**
    - `is_valid` (bool): Итоговый результат (можно бронировать или нет).
    - `details` (ValidationDetails): Детали проверки:
        - `working_hours_valid`: Попадает ли в рабочие часы (09:00-21:00).
        - `duration_valid`: Длительность >= 60 минут.
        - `no_conflicts`: Нет ли пересечений с другими бронями.
    - `conflicts`: Список конфликтующих бронирований (если есть).
- **Логика обработки:**
    1. **Статическая валидация:** Проверка формата времени, рабочих часов и минимальной длительности (без обращения к БД).
    2. **Проверка в БД (PostgreSQL):** Если первичная валидация прошла, выполняется SQL-запрос на поиск пересечений (`getConflictsByInterval`).
    3. **Результат:** Возвращает статус валидации. _Кэширование не используется._
#### Пример
###### Request
```
{
	"room_id": "ROOM-101",
	"date": "2025-10-11",
	"start_time": "10:00",
	"end_time": "12:00"
}
```
###### Response
```
{
	"conflicts": [],
	"is_valid": true,
	"details": {
		"duration_valid": true,
		"working_hours_valid": true,
		"no_conflicts": true
	}
}
```
###### Request
```
{
	"room_id": "ROOM-101",
	"date": "2025-10-11",
	"start_time": "08:00",
	"end_time": "12:00"
}
```
###### Response
```
{
	"conflicts": [],
	"is_valid": false,
	"details": {
		"duration_valid": true,
		"working_hours_valid": false,
		"no_conflicts": false
	}
}
```
---

3. **OcupiedIntervals**
Возвращает список всех занятых слотов (существующих бронирований) для отображения расписания.

- **Request (`OccupiedIntervalsRequest`):**
    - `room_id` (string): Идентификатор комнаты.
    - `date` (string): Дата.
- **Response (`OccupiedIntervalsResponse`):**
    - `intervals`: Список занятых слотов. Каждый слот содержит:
        - `booking_id`
        - `start_time` / `end_time`
        - `user_id`
        - `note` (заметка)
- **Логика обработки:**
    1. **Проверка кэша (Redis):** Ищет ключ `roomservice:occupated:{room_id}:{date}`.
    2. **Запрос в БД (PostgreSQL):** Если кэша нет, загружает список бронирований.
    3. **Сохранение в кэш:** Сериализует ответ в JSON и сохраняет в Redis с TTL 15 минут.
#### Пример
###### Request
```
{
	"room_id": "ROOM-101",
	"date": "2025-10-11"
}
```
###### Response
```
{
	 "intervals": []
}
```
---

## Общая схема работы (Flow)
1. **Start:** Сервер запускается на порту `50051`, поднимаются пулы соединений к Redis, Postgres и NATS.
2. **Incoming Request:** gRPC запрос попадает в `ServerCompletionQueue`.
3. **State Machine:** Для каждого запроса создается объект `CallData` (машина состояний: `CREATE` -> `PROCESS` -> `FINISH`).
4. **Async Chain:**
    - Поток не блокируется на I/O операциях.
    - Используются колбэки (`IRedisCallback`, `IBookingsByRoomDateCb`) для передачи управления при получении данных от БД или кэша.
5. **Logging:** Все ключевые этапы и ошибки логируются через `LOG_...` в файл `logs/logs.log` и консоль.