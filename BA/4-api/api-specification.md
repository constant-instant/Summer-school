# API для мобильного приложения «Картинг-центр Апекс"

## Обзор

Это документация API для клиентского мобильного приложения, которое работает с существующим бэкендом картинг-центра. API описывает:

- получение расписания и данных о слотах;
- работу с бронированиями;
- чтение конфигураций трасс и маршалов;
- регистрацию push-токенов и поведенческих событий;
- аналитику пользовательских взаимодействий.

## Общие принципы

### Что берёт бэкенд, а что остаётся локально на фронте

- **Через API** обязательно получаем:
  - доступные слоты (`Slot`) и их параметры;
  - ограничения по доступным картам и шлемам;
  - цены и разбиение цены по компонентам;
  - данные трасс и маршалов;
  - статус слота, отмены центра и причины отмены;
  - существующие бронирования Клиента.

- **Локально** хранится временный «корзинный» выбор пользователя:
  - выбранный слот и группа;
  - выбор экипировки для каждого места;
  - поле «комментарий к брони»;
  - выбранный способ оплаты для записи (если он не влияет на доступность на сервере).

> Комментарий и способ оплаты не нужно отправлять отдельным запросом на изменение — их лучше передавать в едином запросе создания брони.

### Какие изменения требуют запроса к API

- изменение количества мест в брони;
- выбор экипировки / прокат шлема;
- подтверждение брони (создание заказа);
- отмена брони;
- регистрация устройства для push-уведомлений;
- получение актуального расписания при фильтрации дат.

### Что можно держать локально

- фильтры на экране расписания (например, дата, тип трассы);
- предварительный комментарий к заказу, пока пользователь не нажал «оформить»;
- временный выбор способа оплаты и способа экипировки до подачи формы.

## Формат запросов

- Все запросы используют `application/json`.
- Аутентификация: `Authorization: Bearer <token>`.
- Время передаётся в UTC в формате ISO 8601.

---

## Сущности и структуры данных

### Client (Клиент)

```json
{
  "id": "uuid",
  "phone": "+79001234567",
  "display_name": "Артём",
  "is_new_client": true,
  "created_at": "2026-07-01T12:00:00Z",
  "last_login_at": "2026-07-02T08:30:00Z"
}
```

### TrackConfig (Конфигурация трассы)

```json
{
  "id": "uuid",
  "name": "Короткая трасса",
  "difficulty_level": "beginner",
  "max_group_size": 8,
  "duration_minutes": 20,
  "image_url": "https://.../track-short.jpg",
  "description": "Удобная трасса для новичков, до 8 человек."
}
```

### Marshal (Маршал)

```json
{
  "id": "uuid",
  "full_name": "Иван Петров",
  "photo_url": "https://.../marshal-ivan.jpg"
}
```

### Slot (Заезд)

```json
{
  "id": "uuid",
  "start_at": "2026-07-10T16:00:00Z",
  "track_config": {
    "id": "uuid",
    "name": "Короткая трасса",
    "difficulty_level": "beginner",
    "max_group_size": 8,
    "duration_minutes": 20
  },
  "marshal": {
    "id": "uuid",
    "full_name": "Иван Петров",
    "photo_url": "https://.../marshal-ivan.jpg"
  },
  "total_karts": 14,
  "available_karts": 5,
  "has_speed_limit_karts": true,
  "available_helmets": 3,
  "status": "active",
  "cancellation_reason": null,
  "location": "Трасса №1",
  "image_url": "https://.../slot-1.jpg",
  "base_price": 2200,
  "price_components": [
    {"type": "base", "name": "Стоимость слота", "amount": 2000},
    {"type": "service", "name": "Сервисный сбор", "amount": 100},
    {"type": "helmet_rental", "name": "Прокат шлема", "amount": 100}
  ],
  "total_price": 2200
}
```

> `price_components` добавлено наряду с `total_price`, чтобы не отдавать только итог. Это важно для клиентского интерфейса, где на макете видно несколько строк стоимости.

### Booking (Бронь)

```json
{
  "id": "uuid",
  "client_id": "uuid",
  "slot": { ... },
  "group_size": 3,
  "status": "confirmed",
  "total_price": 6600,
  "price_components": [
    {"type": "base", "name": "Стоимость слота", "amount": 6000},
    {"type": "service", "name": "Сервисный сбор", "amount": 300},
    {"type": "helmet_rental", "name": "Прокат шлема", "amount": 300}
  ],
  "seats": [
    {"id": "uuid", "gear_choice": "own"},
    {"id": "uuid", "gear_choice": "rental"},
    {"id": "uuid", "gear_choice": "own"}
  ],
  "comment": "Пожалуйста, комплект экипировки для одного новичка",
  "payment_method": "offline_cash",
  "idempotency_key": "client-generated-key-123",
  "created_at": "2026-07-02T09:00:00Z",
  "cancelled_at": null
}
```

### AnalyticsEvent (Аналитика поведенческих событий)

```json
{
  "event_type": "slot_view",
  "screen": "schedule",
  "element_id": "slot-uuid",
  "action": "click",
  "timestamp": "2026-07-02T09:05:00Z",
  "client_id": "uuid",
  "session_id": "session-123",
  "metadata": {
    "platform": "android",
    "app_version": "1.0.0",
    "locale": "ru-RU"
  }
}
```

---

## Endpoints

### 1. Аутентификация и профиль

#### POST /auth/login

Вход по номеру телефона. Возвращает `otp_token` для подтверждения.

Request:

```json
{
  "phone": "+79001234567"
}
```

Response:

```json
{
  "otp_token": "temporary-token-123",
  "expires_in": 300
}
```

#### POST /auth/verify

Подтверждение пароля/кода. Возвращает `access_token`.

Request:

```json
{
  "otp_token": "temporary-token-123",
  "code": "123456"
}
```

Response:

```json
{
  "access_token": "jwt-token",
  "expires_in": 3600,
  "client": { ... }
}
```

#### GET /clients/me

Получить профиль текущего клиента.

Response: `Client`.

---

### 2. Расписание и справочники

#### GET /track-configs

Возвращает список конфигураций трасс.

Response:

```json
[
  { ... },
  { ... }
]
```

#### GET /marshals

Список маршалов.

Response:

```json
[
  { ... },
  { ... }
]
```

#### GET /slots

Получить список доступных слотов.

Query-параметры:

- `start_at` — начало диапазона, UTC ISO 8601;
- `end_at` — конец диапазона, UTC ISO 8601;
- `track_config_id` — фильтр по конфигурации;
- `status` — `active`, `weather_risk`, `cancelled_by_center`;
- `only_available` — `true` / `false`.

Response:

```json
{
  "items": [ { ... } ],
  "pagination": {
    "limit": 50,
    "offset": 0,
    "total": 34
  }
}
```

> Важно: `GET /slots` должен отдавать всю необходимую информацию для показа карточки, включая `image_url`, `track_config.name`, `marshal.full_name`, `available_karts`, `available_helmets`, `has_speed_limit_karts`.

#### GET /slots/{slot_id}

Подробный слот. Возвращает полный объект `Slot`.

---

### 3. Бронирования

#### GET /bookings

Список бронирований текущего клиента.

Query-параметры:

- `status` — фильтр по статусу;
- `from` / `to` — диапазон дат.

Response:

```json
{
  "items": [ { ... } ]
}
```

#### GET /bookings/{booking_id}

Детали конкретной брони.

Response: `Booking`.

#### POST /bookings

Создание брони.

Request:

```json
{
  "slot_id": "uuid",
  "group_size": 3,
  "seats": [
    { "gear_choice": "own" },
    { "gear_choice": "rental" },
    { "gear_choice": "own" }
  ],
  "comment": "Пожалуйста, комплект экипировки для одного новичка",
  "payment_method": "offline_cash",
  "idempotency_key": "client-key-123"
}
```

Response: `Booking`.

> Примечание: `comment` и `payment_method` включаются в запрос создания. Это снижает количество запросов и устраняет необходимость отдельного PATCH-запроса для этих полей.

#### DELETE /bookings/{booking_id}

Отмена брони.

Query-параметры:

- `reason` — необязательный текст.

Response: 204 No Content.

> Примечание: метод `DELETE` подходящ в этом случае, потому что отмена брони — удаление активной записи. Тело запроса не требуется.

---

### 4. Помощь и настройки клиента

#### GET /booking-rules

Возвращает актуальные правила бронирования и отмены.

Response:

```json
{
  "max_group_size_per_track": {
    "beginner": 8,
    "advanced": 12
  },
  "max_group_size_per_booking": 5,
  "cancel_window_minutes": 120,
  "helmet_rental_limit_per_slot": 10
}
```

#### GET /payment-options

Список способов оплаты, актуальных для клиента.

Response:

```json
[
  {"id": "offline_cash", "name": "Наличными на месте"},
  {"id": "offline_transfer", "name": "Перевод на карту"}
]
```

#### POST /devices/push-tokens

Регистрация push-токена для уведомлений.

Request:

```json
{
  "token": "fcm-token-123",
  "platform": "android"
}
```

Response:

```json
{ "id": "uuid" }
```

#### DELETE /devices/push-tokens/{token_id}

Удалить токен при выходе пользователя или отключении уведомлений.

Response: 204 No Content.

---

### 5. Аналитика поведения пользователя

#### POST /analytics/events

Сбор событий пользовательского поведения. Нужен для анализа взаимодействия с приложением и оптимизации UI.

Request:

```json
{
  "events": [
    {
      "event_type": "slot_filter",
      "screen": "schedule",
      "element_id": "filter-date",
      "action": "select",
      "timestamp": "2026-07-02T09:10:00Z",
      "client_id": "uuid",
      "session_id": "session-123",
      "metadata": {
        "platform": "ios",
        "app_version": "1.0.0",
        "locale": "ru-RU",
        "filter_start_at": "2026-07-10T00:00:00Z",
        "filter_end_at": "2026-07-16T23:59:59Z"
      }
    }
  ]
}
```

Поддерживаемые `event_type`:

- `slot_view`
- `slot_select`
- `slot_filter`
- `booking_start`
- `booking_step_complete`
- `booking_complete`
- `booking_cancel`
- `change_group_size`
- `change_gear_choice`
- `open_slot_details`
- `open_booking_history`

> Аналитика должна записывать, какой элемент изменяет состояние, а не только факт открытия экрана. Например, клик по кнопке «+1 место» в корзине или выбор «прокат шлема» — это поведенческие события, которые помогают понять слабые места интерфейса.

---

## Специальные замечания по архитектуре API

### Разграничение `GET` и `POST`

- `GET` используется только для чтения данных.
- `POST` используется для создания брони, регистрации токена и отправки событий аналитики.
- `DELETE` применяется для отмены брони и удаления push-токена.

### Почему `comment` и `payment_method` не отдельные запросы

Комментарий к брони и выбор способа оплаты не меняют доступность слота и не влияют на расчёт свободных карт. Поэтому:

- их оставляют в локальном состоянии до момента оформления;
- отправляют в `POST /bookings` разом;
- исключают лишние запросы, если пользователь передумал или отменил оформления.

### Почему `DELETE /bookings/{booking_id}` без тела

Метод `DELETE` — лучшее средство для отмены заказа, потому что действие смыслово удаляет активную бронь. `booking_id` передаётся в URL, тело не требуется. Если нужен `reason`, он может идти в query-параметре или заголовке.

### Почему `rental_duration` не привязываем к каждому месту

В карточке брони срок заезда определяется слотом, а не отдельным человеком. Поэтому редактирование длительности должно быть логически привязано к слоту, если такая функция появится, а не к отдельным местам брони.

### Что обязательно должно быть в ответе на `GET /slots`

- `available_karts`
- `available_helmets`
- `has_speed_limit_karts`
- `price_components`
- `image_url`
- `track_config.name`
- `marshal.full_name`
- `status`
- `cancellation_reason`

Это позволяет фронту показывать карточку слота с полной информацией и избегает лишних дополнительных запросов.

---

## Пример рабочего сценария клиента

1. Пользователь открывает экран расписания.
2. Фронт делает `GET /slots?start_at=2026-07-02T00:00:00Z&end_at=2026-07-09T23:59:59Z`.
3. Пользователь фильтрует по типу трассы — фронт делает `GET /slots?...&track_config_id=...`.
4. Пользователь открывает детали слота — фронт делает `GET /slots/{slot_id}`.
5. Пользователь выбирает группу, указывает экипировку и комментирует заказ — все данные хранятся локально.
6. Пользователь нажимает «Оформить» — фронт делает `POST /bookings`.
7. При отмене брони фронт делает `DELETE /bookings/{booking_id}`.
8. Каждое нажатие на кнопки, изменение фильтров и отправка брони отправляются в `POST /analytics/events` партиями.

---

## Файлы в папке `5api`

- `README.md` — эта документация;
- `openapi.yaml` — машинно-читаемая спецификация API.
