# Отчёт по выполненным исправлениям и доработкам
Контактные данные TG - 17:27(@let_it_beATLES)


## Общая информация
В рамках задания были выполнены 2 исправления багов и 1 доработка/фича в проекте мобильного приложения и backend-части.
Были отредактированы файлы:
- service.go
- bookings.go
- bookings.go
- PhoneInputCore.kt
- AuthStore.kt
- BookingModels.kt
- BookingDto.kt
- BookingMappers.kt
- BookingFormScreen.kt

В папке "EDITS" содержатся мини-отчеты по каждому из 3х изменений и скрины для демонстрации, что конкретно было изменено в файлах:

- task-001-auth-phone-input.md
- task-002-booking-response.md
- task-003-booking-flow.md


# Выполненные задачи

Список реализованных правок и фич:

1. [task-001-auth-phone-input.md](task-001-auth-phone-input.md) — улучшена валидация и подсказки в потоке авторизации.
2. [task-002-booking-response.md](task-002-booking-response.md) — добавлены поля первой брони и напоминаний в ответ API.
3. [task-003-booking-flow.md](task-003-booking-flow.md) — улучшен UI сценария успешной записи.


## 1. Исправление бага: авторизация и ввод телефона
### Симптом
Пользователь сталкивался с неудобной валидацией на этапе входа: ввод номера телефона и кода не давал понятной обратной связи, что снижало удобство авторизации.

### Что было сделано
- Улучшена нормализация номера телефона для форматов с `7` и `8`.
- Добавлены более понятные подсказки для неполного ввода номера.
- Улучшена валидация кода: пользователь теперь получает точное сообщение о том, что нужно ввести 4–6 цифр.
- Поведение ввода стало более предсказуемым и соответствующим ожиданиям мобильного сценария.

### Затронутые файлы
- [client/shared/src/commonMain/kotlin/com/volna/app/core/phone/PhoneInputCore.kt](../..//client/shared/src/commonMain/kotlin/com/volna/app/core/phone/PhoneInputCore.kt)
- [client/shared/src/commonMain/kotlin/com/volna/app/auth/presentation/AuthStore.kt](../..//client/shared/src/commonMain/kotlin/com/volna/app/auth/presentation/AuthStore.kt)

## 2. Исправление бага: ответ создания брони
### Симптом
После успешного оформления брони клиент не получал часть данных, которые требуются для дальнейшего пользовательского сценария: информация о первой броне и параметры напоминаний не передавалась в ответе API.

### Что было сделано
- В backend в ответ создания брони добавлены поля:
  - `is_first_booking`
  - `reminder_hours`
- Логика создания брони теперь помечает первую успешную бронь клиента.
- Для новых броней возвращаются стандартные напоминания по умолчанию.
- Клиентский слой сохранит новые поля и передаст их в UI.

### Затронутые файлы
- [backend/internal/service/booking/service.go](../../backend/internal/service/booking/service.go)
- [backend/internal/storage/postgres/bookings.go](../../backend/internal/storage/postgres/bookings.go)
- [backend/internal/http/handlers/bookings.go](../../backend/internal/http/handlers/bookings.go)
- [client/shared/src/commonMain/kotlin/com/volna/app/domain/model/BookingModels.kt](../../client/shared/src/commonMain/kotlin/com/volna/app/domain/model/BookingModels.kt)
- [client/shared/src/commonMain/kotlin/com/volna/app/booking/data/BookingDto.kt](../../client/shared/src/commonMain/kotlin/com/volna/app/booking/data/BookingDto.kt)
- [client/shared/src/commonMain/kotlin/com/volna/app/booking/data/BookingMappers.kt](../../client/shared/src/commonMain/kotlin/com/volna/app/booking/data/BookingMappers.kt)

## 3. Фича: улучшение сценария успешной записи
### Цель
Сделать экран успешной записи более информативным и полезным для пользователя после оформления брони.

### Что было сделано
- На экране успешной записи появилась подсказка для первой брони.
- Если сервер прислал параметры напоминаний, они отображаются пользователю.
- Экран стал лучше соответствовать пользовательскому сценарию и требованиям спецификации.

### Затронутые файлы
- [client/shared/src/commonMain/kotlin/com/volna/app/booking/presentation/BookingFormScreen.kt](../../client/shared/src/commonMain/kotlin/com/volna/app/booking/presentation/BookingFormScreen.kt)

