# 14c. Представление многозадачности (concurrency)

> **Ракурс:** как система работает с параллельными запросами, потоками,
> блокировками, очередями. Где возможны гонки (race conditions), как они
> предотвращаются.

## 14c.1. Диаграмма (PlantUML)

```plantuml
@startuml
skinparam componentStyle rectangle
skinparam packageStyle rectangle

rectangle "Клиенты" {
  [Mobile App] as Mobile
  [Web App] as Web
}

rectangle "Периметр" {
  [API Gateway] as GW
}

rectangle "Activity" {
  [Activity Service] as ACT
  [IoT Gateway] as IOT
}

rectangle "Gamification" {
  [Gamification Service] as GAM
}

rectangle "Social" {
  [Social Service] as SOC
}

rectangle "Data" {
  database "PostgreSQL" as PG
  database "TimescaleDB" as TS
  database "Redis" as RD
  queue "Kafka" as K
  queue "RabbitMQ" as R
}

Mobile --> GW : параллельные запросы
Web --> GW : параллельные запросы
GW --> ACT : sync (gRPC)
GW --> SOC : sync (gRPC)
GW --> GAM : sync (gRPC)

IOT --> ACT : телеметрия (батчи)

ACT --> TS : запись тренировок\n(append-only)
ACT --> K : WorkoutCompleted\n(партиционирование\nпо user_id)
ACT --> R : команды\n(retry/DLQ)

GAM --> RD : лидерборд\n(атомарные ZADD)
GAM --> K : события

SOC --> PG : посты/комментарии\n(транзакции)
SOC --> RD : лента\n(кэш)

K --> GAM : консьюмер\n(consumer group)
K --> SOC : консьюмер\n(consumer group)

note right of ACT
  Идемпотентность:
  Inbox по eventId /
  commandId.
  Блокировки: оптимистичные
  (version) для тренировок.
end note

note right of GAM
  Лидерборд:
  атомарные операции Redis
  (ZADD, ZRANK) — без гонок.
  CQRS: запись в Kafka,
  чтение из Redis.
end note

note right of SOC
  Посты: транзакции
  PostgreSQL (ACID).
  Лента: кэш Redis,
  инвалидация по событию.
end note

note bottom of K
  Партиционирование:
  по user_id / aggregate_id.
  Гарантия порядка
  в пределах партиции.
  At-least-once →
  Inbox дедупликация.
end note
@enduml
```

## 14c.2. Ключевые сценарии concurrency

### C-1. Одновременная запись тренировок (много пользователей)

**Ситуация:** тысячи пользователей завершают тренировки одновременно
(массовое соревнование, UC-2).

**Как обрабатывается:**
- **Activity Service** — stateless, горизонтально масштабируется (HPA).
- **TimescaleDB** — append-only запись (нет блокировок между тренировками).
- **Kafka** — партиционирование по `user_id` / `aggregate_id`; порядок в пределах
  партиции; параллельная обработка разными консьюмерами.
- **Gamification** — лидерборд в Redis: атомарные операции `ZADD` / `ZRANK`
  (без гонок).
- **Идемпотентность** — Inbox по `eventId` (дедупликация при at-least-once).

**Гонки:** нет — запись тренировок не конкурирует за одни и те же строки;
лидерборд — атомарные операции Redis.

---

### C-2. Одновременное обновление лидерборда (CQRS)

**Ситуация:** много событий `WorkoutCompleted` обновляют один и тот же лидерборд.

**Как обрабатывается:**
- **Kafka** — партиционирование по `region` / `leaderboard_id`; порядок в пределах
  партиции.
- **Gamification** — консьюмер читает события, обновляет Redis атомарно
  (`ZADD`).
- **Redis** — single-threaded, атомарные операции; гонок нет.
- **Read-модель** — чтение из Redis (NFR-1.4 ≤ 200 мс).

**Гонки:** нет — атомарные операции Redis + порядок в партиции Kafka.

---

### C-3. Одновременная публикация постов в группе

**Ситуация:** много пользователей пишут посты в одну группу.

**Как обрабатывается:**
- **Social Service** — PostgreSQL, транзакции (ACID).
- **Лента** — Redis (кэш); инвалидация по событию `PostCreated`.
- **Идемпотентность** — Inbox по `eventId`.

**Гонки:** возможны при обновлении кэша ленты (race между записью в PG и
инвалидацией Redis). **Митигация:** инвалидация по событию (eventual consistency,
NFR-3.5: SLO ≤ 1 с); при расхождении — rebuild из PG.

---

### C-4. Одновременное резервирование / покупка (интеграция с Shopping)

**Ситуация:** два пользователя одновременно покупают последний товар.

**Как обрабатывается:**
- **Shopping App** — источник истины; резервирование атомарное (Row-Level Lock
  в PostgreSQL, как в 7.6).
- **Integration Service (ACL)** — не дублирует логику резервирования; передаёт
  запрос в Shopping.
- **Идемпотентность** — `idempotencyKey` для повторных запросов.

**Гонки:** обрабатываются в Shopping App (атомарный UPDATE с условием);
Sports Companion не вмешивается.

---

### C-5. Обработка телеметрии IoT (батчи, оффлайн)

**Ситуация:** устройство шлёт телеметрию батчами; при оффлайне — буферизует.

**Как обрабатывается:**
- **IoT Gateway** — принимает батчи, нормализует, пишет в TimescaleDB
  (append-only).
- **Идемпотентность** — `batchId` / `deviceId + timestamp`; дубликаты
  отбрасываются.
- **Backpressure** — при переполнении буфера — сигнал устройству (FR-9.4).

**Гонки:** нет — append-only запись; дубликаты дедуплицируются.

---

## 14c.3. Механизмы синхронизации

| Механизм | Где | Зачем |
|----------|-----|-------|
| **Оптимистичные блокировки (version)** | Activity (тренировки), Gear | Предотвращение lost update |
| **Пессимистичные блокировки (Row-Level Lock)** | Shopping (резервирование, 7.6) | Атомарное резервирование |
| **Атомарные операции Redis** | Gamification (лидерборды) | Без гонок |
| **Транзакции PostgreSQL (ACID)** | Social, Profile, Plans | Целостность |
| **Kafka-партиционирование** | Все события | Порядок в пределах партиции |
| **Inbox (дедупликация)** | Все консьюмеры | Идемпотентность |
| **Outbox (гарантия доставки)** | Все продюсеры | Потеря событий (R-09) |
| **Идемпотентность команд** | Activity, Gear, Integration | Повторные запросы |
| **Backpressure** | IoT Gateway | Переполнение буфера |
| **Rate limiting** | API Gateway | Защита от перегрузки |

## 14c.4. Очереди и их семантика

| Очередь | Тип | Семантика | Где |
|---------|-----|-----------|-----|
| **Kafka `*.events`** | Log | At-least-once, порядок в партиции, replay | События доменов |
| **RabbitMQ `commands.*`** | Queue | At-least-once, retry/DLQ | Команды (точечная доставка) |
| **DLQ** | Queue | «Отравленные» сообщения | Kafka DLQ / RabbitMQ DLX |

**Правило:** команда — в RabbitMQ (один обработчик); событие — в Kafka (много
подписчиков). См. ADR-002.

## 14c.5. Связь с требованиями

- **QA-1 (масштабируемость):** горизонтальное масштабирование, Kafka-партиционирование.
- **NFR-3.5:** eventual consistency ≤ 1 с.
- **NFR-2.2:** массовые соревнования (≥ 1 млн) — concurrency-механизмы.
- **R-08 (eventual consistency):** митигация через SLO, UX.
- **R-09 (потеря/дублирование событий):** Outbox/Inbox, DLQ.
- **ADR-002:** гибридные коммуникации.
- **ADR-003:** event-driven + CQRS.