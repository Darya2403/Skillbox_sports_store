# 4. Концептуальная архитектура
## 4.1. Архитектурный стиль — коротко

**Микросервисы по доменам + событийная шина + CQRS там, где нужна скорость чтения.**

| Решение | Почему |
|---------|--------|
| **Микросервисы по доменам** (Social, Activity, Engagement, Platform) | Разная динамика изменений: Social и Activity меняются часто, Platform (Identity, Profile) — редко. Независимый деплой, автономия команд (ТЗ: многоязычный штат) |
| **Event-driven (Kafka)** | Социальные компоненты, тренировки, соревнования, аналитика — естественно событийные. Позволяет получать данные для BG-1/BG-3 без синхронных связей |
| **CQRS для лидербордов и ленты** | Read-модели (лидерборд, лента) строятся из событий и живут в Redis — чтение быстрое, запись не блокируется |
| **API Gateway (B2C) на периметре** | Единая точка входа для мобильного/веб-клиента: JWT, rate limiting, BFF-агрегация, A/B-роутинг |
| **Anti-corruption layer для интеграции** | Существующие приложения компании (Shopping, Sports) не меняем — интеграция через ACL (Integration Service) |
| **Multi-region (BG-4)** | Глобальный охват: несколько регионов, data residency (где требуется). Детали — Stage 2/3 |

**Альтернативы, которые отвергнуты** (подробно — в `10-architecture-options.md`):
- **Монолит** — не подходит: разная динамика изменений, многоязычный штат, независимые команды.
- **Чистый event-sourcing для всего** — избыточно: для Profile/Gear достаточно CRUD.
- **Один регион** — не подходит: BG-4 (глобальный охват, data residency).
- **Свой магазин внутри приложения** — не нужно: интеграция с существующим Shopping (BG-2).

---

## 4.2. C4 Level 1 — System Context

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

LAYOUT_WITH_LEGEND()
title Sports Companion — System Context (C4 L1)

Person(athlete, "Спортсмен", "Любитель бега и йоги, профессиональный атлет, ребёнок")
Person(marketing, "Маркетолог", "Промо, контент, региональные акции")
Person(support, "Поддержка", "Решение проблем пользователей")

System_Boundary(sc, "Sports Companion") {
  System(app, "Sports Companion App", "Социальный хаб: тренировки, сравнения, группы, соревнования, покупки")
}

System_Ext(shopping, "Shopping App", "Существующее приложение компании для покупки товаров")
System_Ext(sportsApps, "Sports Apps", "Узкоспециализированные приложения компании (бег, йога и др.)")
System_Ext(ble, "BLE-устройства", "Пульсометры, датчики кислорода, каденс")
System_Ext(health, "HealthKit / Google Fit", "Фитнес-функции телефона")
System_Ext(push, "Push-провайдеры", "APNs, FCM")
System_Ext(email, "Email-провайдер", "Дайджесты, важные уведомления")
System_Ext(cdn, "CDN", "Раздача медиа и статики")

Rel(athlete, app, "Тренируется, соревнуется, общается, покупает", "HTTPS / Mobile")
Rel(marketing, app, "Управляет промо и контентом", "HTTPS / Web")
Rel(support, app, "Поддерживает пользователей", "HTTPS / Web")

Rel(app, shopping, "SSO, контекст покупки", "HTTPS / REST")
Rel(app, sportsApps, "Обмен тренировками", "HTTPS / REST")
Rel(ble, app, "Телеметрия", "BLE")
Rel(app, health, "Чтение тренировок", "HealthKit / Google Fit")
Rel(app, push, "Push-уведомления", "HTTPS")
Rel(app, email, "Email-уведомления", "SMTP / HTTPS")
Rel(app, cdn, "Медиа, статика", "HTTPS")
@enduml
```

**Что показано:** система в центре, пользователи слева, внешние системы справа.
Ключевые интеграции: **Shopping App** (BG-2 — продажи), **BLE/Health** (FR-9 — телеметрия),
**Push/Email** (FR-6 — уведомления), **CDN** (медиа).

---

## 4.3. C4 Level 2 — Containers

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

LAYOUT_TOP_DOWN()
skinparam defaultFontSize 10
skinparam nodesep 25
skinparam ranksep 35
title Sports Companion — Containers (C4 L2)

Person(athlete, "Спортсмен", "Любитель / профессионал / ребёнок")
Person(marketing, "Маркетолог", "Промо, контент")
Person(support, "Поддержка", "Решение проблем")

System_Boundary(sc, "Sports Companion") {

  Container(mobile, "Mobile App", "iOS / Android", "Тренировки, соцсеть, покупки")
  Container(web, "Web App (PWA)", "React", "Веб-версия")
  Container(admin, "Admin Web", "React", "Маркетинг, поддержка")

  Container(gw, "API Gateway (B2C)", "Kong / Envoy", "JWT, rate limiting, BFF-агрегация, A/B")

  Container_Boundary(platform, "Platform Domain") {
    Container(identity, "Identity Service", "Keycloak / OAuth2", "SSO, OIDC, MFA, сессии")
    Container(profile, "Profile Service", "Go / Java", "Профиль, настройки приватности, согласия")
    Container(search, "Search Service", "Elasticsearch client", "Поиск людей, групп, маршрутов")
    Container(media, "Media Service", "Go / Java", "Изображения, аватары, S3")
    Container(analytics, "Analytics Service", "Kafka → ClickHouse", "Сбор событий, отчёты, A/B")
    Container(integration, "Integration Service (ACL)", "Go / Java", "Интеграция с Shopping / Sports Apps")
  }

  Container_Boundary(social, "Social Domain") {
    Container(social_svc, "Social Service", "Go / Java", "Группы, лента, комментарии, модерация")
  }

  Container_Boundary(activity, "Activity Domain") {
    Container(activity_svc, "Activity Service", "Go / Java", "Тренировки, история, сравнения")
    Container(iot, "IoT Telemetry Gateway", "MQTT / BLE bridge", "Приём телеметрии, нормализация, буфер")
    Container(gear, "Gear Service", "Go / Java", "Инвентарь, износ, напоминания")
    Container(plans, "Training Plan Service", "Go / Java", "Планы, расписание, адаптация")
  }

  Container_Boundary(engagement, "Engagement Domain") {
    Container(gamification, "Gamification Service", "Go / Java", "Достижения, лидерборды, челленджи")
    Container(notification, "Notification Service", "Go / Java", "Push, email, in-app")
    Container(content, "Content & Promo Service", "Go / Java", "Новости, региональные промо")
  }

  ContainerDb(pg, "PostgreSQL", "Relational", "Пользователи, группы, планы, инвентарь, челленджи")
  ContainerDb(ts, "TimescaleDB", "Time-series", "Тренировки, телеметрия")
  ContainerDb(redis, "Redis", "In-memory", "Кэш, лидерборды, сессии, geo")
  ContainerDb(ch, "ClickHouse", "OLAP", "Аналитика")
  ContainerDb(es, "Elasticsearch", "Search", "Поиск")
  ContainerDb(s3, "S3", "Object storage", "Медиа")
  ContainerQueue(kafka, "Kafka", "Event bus", "События доменов")
  ContainerQueue(rabbit, "RabbitMQ", "Command bus", "Команды")
}

System_Ext(shopping, "Shopping App", "Покупки")
System_Ext(sportsApps, "Sports Apps", "Спец. приложения")
System_Ext(ble, "BLE-устройства", "Пульс, кислород, каденс")
System_Ext(health, "HealthKit / Google Fit", "Фитнес-функции")
System_Ext(push, "Push-провайдеры", "APNs, FCM")
System_Ext(cdn, "CDN", "Медиа")

Rel(athlete, mobile, "Использует", "HTTPS")
Rel(athlete, web, "Использует", "HTTPS")
Rel(marketing, admin, "Управляет", "HTTPS")
Rel(support, admin, "Поддерживает", "HTTPS")

Rel(mobile, gw, "API", "HTTPS / JSON")
Rel(web, gw, "API", "HTTPS / JSON")
Rel(admin, gw, "API", "HTTPS / JSON")

Rel(gw, identity, "Аутентификация", "gRPC / HTTPS")
Rel(gw, social_svc, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, activity_svc, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, profile, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, gear, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, plans, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, gamification, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, content, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, search, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, notification, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, media, "Маршрутизация", "gRPC / HTTPS")
Rel(gw, integration, "Интеграция", "gRPC / HTTPS")

Rel(ble, iot, "Телеметрия", "BLE")
Rel(health, iot, "Тренировки", "HealthKit / Google Fit")
Rel(iot, activity_svc, "Нормализованные данные", "Kafka / gRPC")

Rel(social_svc, kafka, "События", "Kafka")
Rel(activity_svc, kafka, "События", "Kafka")
Rel(gamification, kafka, "События", "Kafka")
Rel(notification, kafka, "Подписка", "Kafka")
Rel(analytics, kafka, "Подписка", "Kafka")
Rel(content, kafka, "События", "Kafka")

Rel(social_svc, pg, "Чтение/запись", "SQL")
Rel(profile, pg, "Чтение/запись", "SQL")
Rel(plans, pg, "Чтение/запись", "SQL")
Rel(gear, pg, "Чтение/запись", "SQL")
Rel(gamification, pg, "Чтение/запись", "SQL")

Rel(activity_svc, ts, "Чтение/запись", "SQL")
Rel(iot, ts, "Чтение/запись", "SQL")

Rel(gamification, redis, "Лидерборды", "Redis")
Rel(social_svc, redis, "Кэш ленты", "Redis")
Rel(profile, redis, "Сессии, geo", "Redis")

Rel(search, es, "Индексация", "HTTPS")
Rel(analytics, ch, "Запись", "SQL")
Rel(media, s3, "Хранение", "HTTPS")

Rel(social_svc, rabbit, "Команды", "AMQP")
Rel(activity_svc, rabbit, "Команды", "AMQP")

Rel(integration, shopping, "SSO, контекст", "HTTPS")
Rel(integration, sportsApps, "Обмен", "HTTPS")

Rel(notification, push, "Push", "HTTPS")
Rel(media, cdn, "Раздача", "HTTPS")
Rel(gw, cdn, "Статика", "HTTPS")
@enduml
```

**Как читать диаграмму:**
- **Слева** — пользователи и клиенты (Mobile/Web/Admin).
- **В центре** — API Gateway и 4 домена (Platform, Social, Activity, Engagement).
- **Справа/снизу** — данные (PostgreSQL, TimescaleDB, Redis, ClickHouse, Elasticsearch, S3) и шины (Kafka, RabbitMQ).
- **Снаружи** — существующие приложения компании, устройства, провайдеры.

---

## 4.4. Контейнеры — описание

### Клиенты

| Контейнер | Технология | Ответственность | FR |
|-----------|-----------|-----------------|-----|
| **Mobile App** | iOS / Android (React Native / native) | Основной клиент: тренировки, соцсеть, покупки, BLE | FR-2, FR-3, FR-6, FR-7, FR-9 |
| **Web App (PWA)** | React | Веб-версия для десктопа | FR-1..FR-11 (частично) |
| **Admin Web** | React | Маркетинг (промо, контент), поддержка | FR-8, FR-11 |

### Периметр

| Контейнер | Технология | Ответственность | FR |
|-----------|-----------|-----------------|-----|
| **API Gateway (B2C)** | Kong / Envoy | JWT, rate limiting, BFF-агрегация, A/B-роутинг, маршрутизация | все |

### Platform Domain

| Контейнер | Технология | Ответственность | Владеет данными |
|-----------|-----------|-----------------|------------------|
| **Identity Service** | Keycloak / OAuth2 | SSO, OIDC, MFA, сессии | users, sessions (PG) |
| **Profile Service** | Go / Java | Профиль, настройки приватности, согласия | profiles, consents (PG) |
| **Search Service** | Elasticsearch client | Поиск людей, групп, маршрутов | индексы (ES) |
| **Media Service** | Go / Java | Изображения, аватары | media metadata (PG), файлы (S3) |
| **Analytics Service** | Kafka → ClickHouse | Сбор событий, отчёты, A/B | события (ClickHouse) |
| **Integration Service (ACL)** | Go / Java | Интеграция с Shopping / Sports Apps | контракты (PG) |

### Social Domain

| Контейнер | Технология | Ответственность | Владеет данными |
|-----------|-----------|-----------------|------------------|
| **Social Service** | Go / Java | Группы, лента, комментарии, модерация | groups, posts, comments (PG) |

### Activity Domain

| Контейнер | Технология | Ответственность | Владеет данными |
|-----------|-----------|-----------------|------------------|
| **Activity Service** | Go / Java | Тренировки, история, сравнения | activities (TimescaleDB) |
| **IoT Telemetry Gateway** | MQTT / BLE bridge | Приём телеметрии, нормализация, буфер | telemetry (TimescaleDB) |
| **Gear Service** | Go / Java | Инвентарь, износ, напоминания | gear (PG) |
| **Training Plan Service** | Go / Java | Планы, расписание, адаптация | plans (PG) |

### Engagement Domain

| Контейнер | Технология | Ответственность | Владеет данными |
|-----------|-----------|-----------------|------------------|
| **Gamification Service** | Go / Java | Достижения, лидерборды, челленджи | achievements, challenges (PG), leaderboards (Redis) |
| **Notification Service** | Go / Java | Push, email, in-app | notifications (PG) |
| **Content & Promo Service** | Go / Java | Новости, региональные промо | content, promos (PG) |

### Данные

| Хранилище | Что хранит | Кто владеет |
|-----------|-----------|-------------|
| **PostgreSQL** | Пользователи, группы, планы, инвентарь, челленджи | Identity, Profile, Social, Gear, Plans, Gamification |
| **TimescaleDB** | Тренировки, телеметрия (time-series) | Activity, IoT |
| **Redis** | Кэш, лидерборды, сессии, geo | Gamification, Social, Profile |
| **ClickHouse** | Аналитика (события) | Analytics |
| **Elasticsearch** | Поиск | Search |
| **S3** | Медиа | Media |
| **Kafka** | События доменов | все (шина) |
| **RabbitMQ** | Команды | Social, Activity (шина) |

---

## 4.5. Коммуникации: синхронные и асинхронные

| Паттерн | Где | Почему |
|---------|-----|--------|
| **Синхронный (gRPC / HTTPS)** | API Gateway → домены; домен → домен для команд | Нужен немедленный ответ (клиент ждёт) |
| **Асинхронный (Kafka)** | События доменов → подписчики (Analytics, Notification, Gamification) | Развязка по времени, много подписчиков, replay |
| **Асинхронный (RabbitMQ)** | Команды (например, Social → Notification «отправить push») | Точечная доставка одному обработчику, retry/DLQ |
| **CQRS (read-модели)** | Лидерборды (Redis), лента (Redis) | Быстрое чтение, запись не блокируется |
| **ACL (anti-corruption layer)** | Integration Service → Shopping / Sports Apps | Не менять существующие системы, изолировать их модели |

---

## 4.6. Как архитектура адресует бизнес-цели

| BG | Как архитектура помогает |
|----|--------------------------|
| **BG-1 (вовлечённость)** | Social Service + Activity Service + Gamification: группы, лента, сравнения, лидерборды. Event-driven — данные для мотивации в реальном времени |
| **BG-2 (продажи)** | Integration Service (ACL) + SSO + Gear Service: контекстные рекомендации, бесшовная покупка в Shopping App |
| **BG-3 (лояльность)** | Content & Promo Service + Social Service + Notification: комьюнити, контент, региональные промо |
| **BG-4 (глобальность)** | Multi-region (Stage 2/3), CDN, i18n, data residency; Kafka и Redis — масштабируемые |

## 4.7. Как архитектура адресует атрибуты качества

| QA (см. `08-quality-attributes.md`) | Как адресуется |
|--------------------------------------|----------------|
| **Масштабируемость** | Микросервисы по доменам, Kafka (партиционирование), Redis (лидерборды), multi-region, auto-scaling |
| **Безопасность** | Identity (SSO, MFA), RBAC/ABAC, шифрование (TLS, at-rest), consent management, data residency |
| **Наблюдаемость** | OpenTelemetry (трейсы), Prometheus (метрики), Loki (логи), Kafka-события (аудит), SIEM |
