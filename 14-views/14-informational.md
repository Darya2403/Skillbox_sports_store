# 14b. Информационное представление

> **Ракурс:** какие данные есть в системе, где хранятся (схемы БД), как
> данные текут между компонентами.

## 14b.1. Диаграмма (PlantUML)

```plantuml
@startuml
skinparam componentStyle rectangle
skinparam packageStyle rectangle

rectangle "Домены" {
  [Identity] as ID
  [Profile] as PR
  [Social] as SOC
  [Activity] as ACT
  [Gear] as GR
  [Plans] as TP
  [Gamification] as GAM
  [Notification] as NOT
  [Content] as CNT
  [Search] as SR
  [Analytics] as AN
  [Media] as MD
}

database "PostgreSQL" as PG {
  [users / sessions] as PG1
  [profiles / consents] as PG2
  [groups / posts / comments] as PG3
  [gear / plans] as PG4
  [achievements / challenges] as PG5
  [notifications] as PG6
  [content / promos] as PG7
  [media metadata] as PG8
}

database "TimescaleDB" as TS {
  [activities] as TS1
  [telemetry] as TS2
}

database "Redis" as RD {
  [leaderboards] as RD1
  [feed cache] as RD2
  [sessions / geo] as RD3
}

database "ClickHouse" as CH {
  [events] as CH1
  [experiments] as CH2
}

database "Elasticsearch" as ES {
  [people index] as ES1
  [groups index] as ES2
  [routes index] as ES3
}

database "S3" as S3 {
  [media files] as S31
}

queue "Kafka" as K
queue "RabbitMQ" as R

ID --> PG1
PR --> PG2
SOC --> PG3
GR --> PG4
TP --> PG4
GAM --> PG5
NOT --> PG6
CNT --> PG7
MD --> PG8

ACT --> TS1
ACT --> TS2

GAM --> RD1
SOC --> RD2
PR --> RD3

AN --> CH1
AN --> CH2

SR --> ES1
SR --> ES2
SR --> ES3

MD --> S31

SOC --> K
ACT --> K
GAM --> K
NOT --> K
AN --> K

SOC --> R : команды
ACT --> R : команды

note right of K
  События доменов:
  WorkoutCompleted,
  GroupJoined, PostCreated,
  OrderCompleted и т.д.
end note

note right of PG
  ACID-данные:
  пользователи, группы,
  планы, инвентарь,
  челленджи.
end note
@enduml
```

## 14b.2. Схемы БД — ключевые таблицы

### PostgreSQL (реляционные данные)

| Таблица | Поля | Владелец |
|---------|------|----------|
| `users` | `id`, `email`, `password_hash`, `status`, `created_at` | Identity |
| `sessions` | `id`, `user_id`, `refresh_token`, `expires_at` | Identity |
| `profiles` | `id`, `user_id`, `display_name`, `privacy_settings` (JSON), `interests` | Profile |
| `consents` | `id`, `user_id`, `type`, `granted_at` | Profile |
| `groups` | `id`, `owner_id`, `name`, `type` (public/private), `sport` | Social |
| `group_members` | `group_id`, `user_id`, `role` | Social |
| `posts` | `id`, `group_id`, `author_id`, `content`, `created_at` | Social |
| `comments` | `id`, `post_id`, `author_id`, `content` | Social |
| `reports` | `id`, `target_type`, `target_id`, `reason`, `status` | Social |
| `gear` | `id`, `user_id`, `type`, `model`, `purchase_date`, `mileage` | Gear |
| `training_plans` | `id`, `user_id`, `goal`, `schedule` (JSON) | Plans |
| `achievements` | `id`, `user_id`, `type`, `earned_at` | Gamification |
| `challenges` | `id`, `name`, `type`, `start_at`, `end_at` | Gamification |
| `notifications` | `id`, `user_id`, `type`, `payload` (JSON), `read_at` | Notification |
| `content` | `id`, `type`, `title`, `body`, `region` | Content & Promo |
| `promos` | `id`, `title`, `region`, `start_at`, `end_at` | Content & Promo |
| `media` | `id`, `owner_id`, `url`, `type` | Media |

### TimescaleDB (time-series)

| Таблица | Поля | Владелец |
|---------|------|----------|
| `activities` | `id`, `user_id`, `type`, `started_at`, `duration`, `distance`, `avg_pace`, `avg_hr`, `metrics` (JSON) | Activity |
| `telemetry` | `id`, `activity_id`, `timestamp`, `hr`, `oxygen`, `cadence`, `gps` (JSON) | Activity / IoT |

**Retention:** `telemetry` — 90 дней (агрегаты — 1 год); `activities` — 1 год.

### Redis (in-memory)

| Ключ | Что | TTL | Владелец |
|------|-----|-----|----------|
| `leaderboard:{scope}:{id}` | ZSET — лидерборд | 1 час | Gamification |
| `feed:{group_id}` | LIST — лента группы | 5 мин | Social |
| `session:{id}` | STRING — сессия | 15 мин | Identity |
| `geo:{region}` | GEO — геолокация | 1 мин | Profile/Activity |

### ClickHouse (OLAP)

| Таблица | Поля | Владелец |
|---------|------|----------|
| `events` | `event_id`, `event_type`, `user_id`, `aggregate_id`, `occurred_at`, `payload` (JSON), `experiment_id`, `experiment_variant` | Analytics |
| `experiments` | `experiment_id`, `name`, `started_at`, `ended_at`, `target_segment`, `variants` | Analytics |

### Elasticsearch (поиск)

| Индекс | Документ | Владелец |
|--------|----------|----------|
| `people` | Пользователь (интересы, уровень, гео) | Search |
| `groups` | Группа (название, спорт, регион) | Search |
| `routes` | Маршрут (гео-точки, дистанция) | Search |

### S3 (медиа)

| Бакет | Что | Владелец |
|-------|-----|----------|
| `media` | Изображения, аватары | Media |

## 14b.3. Потоки данных

| Поток | Откуда → Куда | Тип | Связь с ADR |
|-------|---------------|-----|-------------|
| **Тренировка** | Mobile → IoT Gateway → Activity → TimescaleDB | Sync + async | ADR-002, ADR-004 |
| **Событие тренировки** | Activity → Kafka → Gamification / Notification / Analytics | Async | ADR-002, ADR-003 |
| **Лидерборд** | Gamification → Redis | Async (CQRS) | ADR-003 |
| **Лента** | Social → Redis | Async (CQRS) | ADR-003 |
| **Поиск** | Profile/Social/Activity → Kafka → Search → ES | Async | ADR-011 |
| **Аналитика** | Все сервисы → Kafka → Analytics → ClickHouse | Async | ADR-003, ADR-013 |
| **Интеграция** | Gear → Integration → Shopping → Integration → Gear/Analytics | Sync + async | ADR-008 |

## 14b.4. Принципы работы с данными

- **Каждый сервис владеет своими данными.** Нет общей БД между сервисами.
- **ACID для критичных данных** (PostgreSQL) — пользователи, группы, планы, инвентарь.
- **Time-series — TimescaleDB** (retention, сжатие).
- **OLAP — ClickHouse** (агрегаты, отчёты).
- **Кэш/read-модели — Redis** (CQRS, ADR-003).
- **Поиск — Elasticsearch** (полнотекст, гео, ADR-011).
- **Медиа — S3** (объектное хранилище, CDN).
- **PII не логируется** (QA-2, NFR-4.9).

## 14b.5. Связь с требованиями

- **ADR-004:** polyglot persistence (выбор хранилищ).
- **ADR-003:** CQRS (Redis).
- **QA-2:** шифрование, data residency (NFR-4.7).
- **NFR-2.3:** рост данных 10× — retention, шардирование.