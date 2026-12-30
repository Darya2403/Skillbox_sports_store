# 4. Концептуальная архитектура
## 4.1. Архитектурный стиль — коротко

**Микросервисы по доменам + событийная шина + CQRS там, где нужна скорость чтения.**

| Решение | Почему | ADR |
|---------|--------|-----|
| **Микросервисы по доменам** (Platform, Social, Activity, Engagement) | Разная динамика изменений: Social и Activity меняются часто, Platform (Identity, Profile) — редко. Независимый деплой, автономия команд (ТЗ: многоязычный штат) | ADR-001 |
| **Event-driven (Kafka)** | Социальные компоненты, тренировки, соревнования, аналитика — естественно событийные. Позволяет получать данные для BG-1/BG-3 без синхронных связей | ADR-002, ADR-003 |
| **CQRS для лидербордов и ленты** | Read-модели (лидерборд, лента) строятся из событий и живут в Redis — чтение быстрое, запись не блокируется | ADR-003 |
| **API Gateway (B2C) на периметре** | Единая точка входа для мобильного/веб-клиента: JWT, rate limiting, BFF-агрегация, A/B-роутинг | ADR-006 |
| **Anti-corruption layer для интеграции** | Существующие приложения компании (Shopping, Sports) не меняем — интеграция через ACL (Integration Service) | ADR-008 |
| **Multi-region (BG-4)** | Глобальный охват: несколько регионов, data residency (где требуется) | ADR-005 |
| **Polyglot persistence** | Разные типы данных — в подходящих хранилищах (PG, TimescaleDB, Redis, ClickHouse, ES, S3) | ADR-004 |
| **Chassis + SideCar** | Cross-cutting (observability, security) — единый стандарт для многоязычного штата | ADR-007 |
| **Identity (Keycloak / OAuth2)** | SSO, MFA, сессии | ADR-009 |
| **Search (Elasticsearch)** | Полнотекст, гео-поиск, масштабируемость | ADR-011 |
| **Feature Flags** | A/B-эксперименты, быстрая проверка гипотез | ADR-012 |
| **Observability (OpenTelemetry)** | Единый стандарт для всех языков | ADR-013 |
| **Multi-cloud** | ТЗ: нет одного провайдера; открытые стандарты | ADR-014 |
| **Native mobile** | BLE/HealthKit, производительность | ADR-010 |

**Альтернативы, которые отвергнуты** (подробно — в `10-architecture-options.md` и ADR):
- **Монолит** — не подходит: разная динамика изменений, многоязычный штат, независимые команды (см. ADR-001).
- **Чистый event-sourcing для всего** — избыточно: для Profile/Gear достаточно CRUD (см. ADR-003).
- **Один регион** — не подходит: BG-4 (глобальный охват, data residency) (см. ADR-005).
- **Свой магазин внутри приложения** — не нужно: интеграция с существующим Shopping (BG-2) (см. ADR-008).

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
Ключевые интеграции: **Shopping App** (BG-2 — продажи, см. ADR-008), **BLE/Health**
(FR-9 — телеметрия, см. ADR-010), **Push/Email** (FR-6 — уведомления), **CDN** (медиа).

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
- **В центре** — API Gateway (см. ADR-006) и 4 домена (Platform, Social, Activity, Engagement — см. ADR-001).
- **Справа/снизу** — данные (PostgreSQL, TimescaleDB, Redis, ClickHouse, Elasticsearch, S3 — см. ADR-004) и шины (Kafka — см. ADR-002, RabbitMQ — см. ADR-002).
- **Снаружи** — существующие приложения компании (см. ADR-008), устройства (см. ADR-010), провайдеры.

---

## 4.4. Контейнеры — описание

### Клиенты

| Контейнер | Технология | Ответственность | FR | ADR |
|-----------|-----------|-----------------|-----|-----|
| **Mobile App** | iOS / Android (native) | Основной клиент: тренировки, соцсеть, покупки, BLE | FR-2, FR-3, FR-6, FR-7, FR-9 | ADR-010 |
| **Web App (PWA)** | React | Веб-версия для десктопа | FR-1..FR-11 (частично) | — |
| **Admin Web** | React | Маркетинг (промо, контент), поддержка | FR-8, FR-11 | — |

### Периметр

| Контейнер | Технология | Ответственность | FR | ADR |
|-----------|-----------|-----------------|-----|-----|
| **API Gateway (B2C)** | Kong / Envoy | JWT, rate limiting, BFF-агрегация, A/B-роутинг, маршрутизация | все | ADR-006 |

### Platform Domain

| Контейнер | Технология | Ответственность | Владеет данными | ADR |
|-----------|-----------|-----------------|------------------|-----|
| **Identity Service** | Keycloak / OAuth2 | SSO, OIDC, MFA, сессии | users, sessions (PG) | ADR-009 |
| **Profile Service** | Go / Java | Профиль, настройки приватности, согласия | profiles, consents (PG) | — |
| **Search Service** | Elasticsearch client | Поиск людей, групп, маршрутов | индексы (ES) | ADR-011 |
| **Media Service** | Go / Java | Изображения, аватары | media metadata (PG), файлы (S3) | ADR-004 |
| **Analytics Service** | Kafka → ClickHouse | Сбор событий, отчёты, A/B | события (ClickHouse) | ADR-003, ADR-013 |
| **Integration Service (ACL)** | Go / Java | Интеграция с Shopping / Sports Apps | контракты (PG) | ADR-008 |

### Social Domain

| Контейнер | Технология | Ответственность | Владеет данными | ADR |
|-----------|-----------|-----------------|------------------|-----|
| **Social Service** | Go / Java | Группы, лента, комментарии, модерация | groups, posts, comments (PG) | ADR-003 |

### Activity Domain

| Контейнер | Технология | Ответственность | Владеет данными | ADR |
|-----------|-----------|-----------------|------------------|-----|
| **Activity Service** | Go / Java | Тренировки, история, сравнения | activities (TimescaleDB) | ADR-003, ADR-004 |
| **IoT Telemetry Gateway** | MQTT / BLE bridge | Приём телеметрии, нормализация, буфер | telemetry (TimescaleDB) | ADR-006, ADR-010 |
| **Gear Service** | Go / Java | Инвентарь, износ, напоминания | gear (PG) | — |
| **Training Plan Service** | Go / Java | Планы, расписание, адаптация | plans (PG) | — |

### Engagement Domain

| Контейнер | Технология | Ответственность | Владеет данными | ADR |
|-----------|-----------|-----------------|------------------|-----|
| **Gamification Service** | Go / Java | Достижения, лидерборды, челленджи | achievements, challenges (PG), leaderboards (Redis) | ADR-003 |
| **Notification Service** | Go / Java | Push, email, in-app | notifications (PG) | ADR-002 |
| **Content & Promo Service** | Go / Java | Новости, региональные промо | content, promos (PG) | — |

### Данные

| Хранилище | Что хранит | Кто владеет | ADR |
|-----------|-----------|-------------|-----|
| **PostgreSQL** | Пользователи, группы, планы, инвентарь, челленджи | Identity, Profile, Social, Gear, Plans, Gamification | ADR-004 |
| **TimescaleDB** | Тренировки, телеметрия (time-series) | Activity, IoT | ADR-004 |
| **Redis** | Кэш, лидерборды, сессии, geo | Gamification, Social, Profile | ADR-003, ADR-004 |
| **ClickHouse** | Аналитика (события) | Analytics | ADR-003, ADR-004 |
| **Elasticsearch** | Поиск | Search | ADR-004, ADR-011 |
| **S3** | Медиа | Media | ADR-004 |
| **Kafka** | События доменов | все (шина) | ADR-002, ADR-003 |
| **RabbitMQ** | Команды | Social, Activity (шина) | ADR-002 |

---

## 4.5. Коммуникации: синхронные и асинхронные

| Паттерн | Где | Почему | ADR |
|---------|-----|--------|-----|
| **Синхронный (gRPC / HTTPS)** | API Gateway → домены; домен → домен для команд | Нужен немедленный ответ (клиент ждёт) | ADR-002 |
| **Асинхронный (Kafka)** | События доменов → подписчики (Analytics, Notification, Gamification) | Развязка по времени, много подписчиков, replay | ADR-002, ADR-003 |
| **Асинхронный (RabbitMQ)** | Команды (например, Social → Notification «отправить push») | Точечная доставка одному обработчику, retry/DLQ | ADR-002 |
| **CQRS (read-модели)** | Лидерборды (Redis), лента (Redis) | Быстрое чтение, запись не блокируется | ADR-003 |
| **ACL (anti-corruption layer)** | Integration Service → Shopping / Sports Apps | Не менять существующие системы, изолировать их модели | ADR-008 |

---

## 4.6. Как архитектура адресует бизнес-цели

| BG | Как архитектура помогает | ADR |
|----|--------------------------|-----|
| **BG-1 (вовлечённость)** | Social Service + Activity Service + Gamification: группы, лента, сравнения, лидерборды. Event-driven — данные для мотивации в реальном времени | ADR-001, ADR-002, ADR-003 |
| **BG-2 (продажи)** | Integration Service (ACL) + SSO + Gear Service: контекстные рекомендации, бесшовная покупка в Shopping App | ADR-008, ADR-009 |
| **BG-3 (лояльность)** | Content & Promo Service + Social Service + Notification: комьюнити, контент, региональные промо | ADR-003, ADR-012 |
| **BG-4 (глобальность)** | Multi-region, CDN, i18n, data residency; Kafka и Redis — масштабируемые | ADR-005, ADR-011, ADR-014 |

## 4.7. Как архитектура адресует атрибуты качества

| QA (см. `08-quality-attributes.md`) | Как адресуется | ADR |
|--------------------------------------|----------------|-----|
| **Масштабируемость** | Микросервисы по доменам, Kafka (партиционирование), Redis (лидерборды), multi-region, auto-scaling | ADR-001, ADR-002, ADR-003, ADR-005 |
| **Безопасность** | Identity (SSO, MFA), RBAC/ABAC, шифрование (TLS, at-rest), consent management, data residency | ADR-005, ADR-006, ADR-007, ADR-009, ADR-013 |
| **Наблюдаемость** | OpenTelemetry (трейсы), Prometheus (метрики), Loki (логи), Kafka-события (аудит), SIEM | ADR-007, ADR-013 |

---

## 4.8. Что сознательно НЕ показано на L2 (и почему)

- **Детали развёртывания** (k8s, ноды, ЦОД) — это Stage 2/3 (инфраструктурное представление, `14-views/14-infrastructure.md`).
- **Внутренняя структура сервисов** (классы, модули) — это Stage 2 (`13-base-architecture.md`).
- **Схемы БД** (таблицы, индексы) — это Stage 2 (информационное представление, `14-views/14-informational.md`).
- **Мониторинг/логи/трейсы** — это Stage 2 (наблюдаемость, `14-views/14-*.md`), хотя на L2 видно, что Analytics и Kafka — основа для событий.
- **Multi-region** — на L2 показан один кластер; регионы — Stage 2/3 (инфраструктурное представление, `14-views/14-infrastructure.md`).

---

## 4.9. Связь с другими артефактами

| Артефакт | Как связан |
|----------|------------|
| `01-business-goals.md` | BG-1..BG-4 — источники архитектурных решений (4.6) |
| `02-functional-requirements.md` | FR — что реализуют контейнеры (4.4) |
| `03-stakeholders.md` | Интересы стейкхолдеров (многоязычный штат, Security/DPO, DevOps) |
| `05-risks.md` | Риски, которые митигируются архитектурой |
| `06-roadmap.md` | Компоненты распределены по фазам |
| `07-critical-scenarios.md` | CS-1..CS-5 — сценарии, которые архитектура поддерживает |
| `08-quality-attributes.md` | QA-1..QA-3 — как адресуется (4.7) |
| `09-nfr.md` | НФТ — конкретизация QA |
| `10-architecture-options.md` | Альтернативы, которые отвергнуты (4.1) |
| `adr/README.md` | ADR-001..ADR-014 — обоснование решений (4.1, 4.4, 4.5, 4.6, 4.7) |
| `12-use-cases.md` | UC-1..UC-5 — детализация CS |
| `13-base-architecture.md` | Сборка компонентов + ADR + требований |
| `14-views/` | 5 представлений (детализация) |