# 13. Базовая архитектура

## 13.1. Ограничения, которые формируют архитектуру

| Ограничение | Источник | Как влияет на архитектуру |
|-------------|----------|---------------------------|
| **Многоязычный штат** | ТЗ | Микросервисы (ADR-001), Chassis/SideCar (ADR-007), OpenTelemetry (ADR-013) |
| **Нет единого облачного провайдера** | ТЗ | Multi-cloud на открытых стандартах (ADR-014) |
| **Пользователи по всему миру** | ТЗ, BG-4 | Multi-region (ADR-005), CDN, i18n |
| **Массовые соревнования (≥ 1 млн)** | ТЗ, NFR-2.2 | Kafka (партиционирование), CQRS (ADR-003), auto-scaling |
| **Особое внимание охране данных** | ТЗ, QA-2 | Шифрование, RBAC, consent, data residency (ADR-005, ADR-009) |
| **Не все требования одинаково важны** | ТЗ | Приоритизация (MoSCoW), roadmap |
| **90% систем в облаках** | ТЗ | k8s, Helm, Terraform; on-prem только для IoT (edge) |

## 13.2. Как архитектура адресует бизнес-цели

| BG | Компоненты (C4 L2) | ADR | UC |
|----|---------------------|-----|-----|
| **BG-1 (вовлечённость)** | Social, Activity, Gamification, Notification, IoT Gateway | ADR-001, ADR-002, ADR-003 | UC-1, UC-2, UC-4, UC-5 |
| **BG-2 (продажи)** | Gear, Integration (ACL), Identity (SSO), Media | ADR-008, ADR-009 | UC-3 |
| **BG-3 (лояльность)** | Content & Promo, Social, Notification, Gamification | ADR-003, ADR-012 | UC-4 |
| **BG-4 (глобальность)** | Multi-region, CDN, Content & Promo, Search | ADR-005, ADR-011, ADR-014 | UC-2, UC-5 |

## 13.3. Как архитектура адресует атрибуты качества

### QA-1. Масштабируемость

| Механизм | Компоненты | ADR | NFR |
|----------|-----------|-----|-----|
| Микросервисы по доменам | Все домены | ADR-001 | NFR-2.1 |
| Kafka с партиционированием | Kafka | ADR-002 | NFR-2.6 |
| CQRS (Redis) | Gamification, Social | ADR-003 | NFR-1.4, NFR-1.5 |
| Auto-scaling (HPA) | k8s | — | NFR-2.4 |
| Multi-region | Региональные кластеры | ADR-005 | NFR-2.5 |
| TimescaleDB / ClickHouse | Activity, Analytics | ADR-004 | NFR-2.3 |

### QA-2. Безопасность

| Механизм | Компоненты | ADR | NFR |
|----------|-----------|-----|-----|
| SSO, MFA | Identity (Keycloak) | ADR-009 | NFR-4.3 |
| RBAC/ABAC, ownership | Все сервисы | — | NFR-4.4 |
| Шифрование at-rest/in-transit | БД, TLS | — | NFR-4.1, NFR-4.2 |
| Consent management | Profile | — | NFR-4.5 |
| Data residency | Региональные кластеры | ADR-005 | NFR-4.7 |
| Аудит-логи (SIEM) | Observability | ADR-013 | NFR-4.8 |
| Маскирование PII | OTel Collector | ADR-013 | NFR-4.9 |
| mTLS | Service mesh (SideCar) | ADR-007 | NFR-4.1 |
| API Gateway (периметр) | B2C Gateway | ADR-006 | NFR-4.10 |

### QA-3. Наблюдаемость

| Механизм | Компоненты | ADR | NFR |
|----------|-----------|-----|-----|
| OpenTelemetry SDK | Все сервисы (Chassis) | ADR-013, ADR-007 | NFR-5.1 |
| Prometheus + Thanos | Observability | ADR-013 | NFR-5.5 |
| Loki (логи) | Observability | ADR-013 | NFR-5.4 |
| Tempo (трейсы) | Observability | ADR-013 | NFR-5.6 |
| Alertmanager (SLO) | Observability | ADR-013 | NFR-5.2, NFR-5.3 |
| Бизнес-метрики (Kafka → ClickHouse) | Analytics | ADR-003, ADR-013 | NFR-5.7 |
| SIEM (аудит) | Observability | ADR-013 | NFR-4.8 |

## 13.4. Компоненты и их ответственность (сводка)

| Компонент | Домен | Ответственность | Ключевые ADR | Ключевые FR |
|-----------|-------|-----------------|--------------|-------------|
| API Gateway (B2C) | Периметр | JWT, rate limiting, BFF, A/B | ADR-006 | все |
| Internal API Gateway | Периметр | mTLS, Network Policies, retry/CB | ADR-006, ADR-007 | — |
| IoT Telemetry Gateway | Периметр (edge) | MQTT/BLE, нормализация, буфер | ADR-006, ADR-010 | FR-9 |
| Identity Service | Platform | SSO, MFA, сессии | ADR-009 | FR-10.1 |
| Profile Service | Platform | Профиль, приватность, согласия | — | FR-3.5, FR-11.4 |
| Search Service | Platform | Поиск людей, групп, маршрутов | ADR-011 | FR-3 |
| Media Service | Platform | Изображения, аватары | ADR-004 | — |
| Analytics Service | Platform | Сбор событий, отчёты, A/B | ADR-003, ADR-013 | — |
| Integration Service (ACL) | Platform | Интеграция с Shopping/Sports Apps | ADR-008 | FR-10 |
| Social Service | Social | Группы, лента, UGC, модерация | ADR-003 | FR-1 |
| Activity Service | Activity | Тренировки, история, сравнения | ADR-003, ADR-004 | FR-2 |
| Gear Service | Activity | Инвентарь, износ, напоминания | — | FR-4 |
| Training Plan Service | Activity | Планы, расписание, адаптация | — | FR-5 |
| Gamification Service | Engagement | Достижения, лидерборды, челленджи | ADR-003 | FR-7 |
| Notification Service | Engagement | Push, email, in-app | ADR-002 | FR-6 |
| Content & Promo Service | Engagement | Новости, региональные промо | — | FR-8, FR-11.2 |

## 13.5. Потоки данных (упрощённо)

```
Клиент → API Gateway (B2C) → Домен (синхронно, gRPC)
Домен → Kafka (события) → подписчики (Analytics, Notification, Gamification)
Домен → RabbitMQ (команды) → точечный обработчик
IoT → IoT Gateway (BLE/MQTT) → Activity (Kafka/gRPC)
Домен → БД (PostgreSQL / TimescaleDB / Redis / ClickHouse / ES / S3)
```

**Принцип:** синхронно — только там, где клиент ждёт ответ; всё остальное —
асинхронно (ADR-002).

## 13.6. Ключевые архитектурные решения (сводка ADR)

| ADR | Решение | Влияние |
|-----|---------|---------|
| ADR-001 | Микросервисы по доменам | Основа всей архитектуры |
| ADR-002 | Гибридные коммуникации | Синхронно + асинхронно |
| ADR-003 | Event-driven + CQRS | События, лидерборды, лента |
| ADR-004 | Polyglot persistence | 6 хранилищ |
| ADR-005 | Multi-region | Региональные кластеры |
| ADR-006 | API Gateway × 3 | Периметр, internal, IoT |
| ADR-007 | Chassis + SideCar | Cross-cutting |
| ADR-008 | ACL | Интеграция с Shopping |
| ADR-009 | Keycloak / SSO | Аутентификация |
| ADR-010 | Native mobile | BLE/HealthKit |
| ADR-011 | Elasticsearch | Поиск |
| ADR-012 | Feature Flags | A/B, эксперименты |
| ADR-013 | OpenTelemetry | Наблюдаемость |
| ADR-014 | Multi-cloud | Открытые стандарты |

## 13.7. Что НЕ входит в базовую архитектуру (и почему)

- **Детали развёртывания** (k8s, ноды, ЦОД) — это инфраструктурное представление (`14-views/14-infrastructure.md`).
- **Схемы БД** (таблицы, индексы) — это информационное представление (`14-views/14-informational.md`).
- **Concurrency** (потоки, блокировки, очереди) — это представление многозадачности (`14-views/14-concurrency.md`).
- **Безопасность** (аутентификация, авторизация, шифрование) — это представление безопасности (`14-views/14-security.md`).

## 13.8. Связь с другими артефактами

| Артефакт | Как связан |
|----------|------------|
| `04-conceptual-architecture.md` | Компоненты (C4 L2) — основа |
| `adr/` | Решения, которые формируют архитектуру |
| `12-use-cases.md` | Сценарии, которые архитектура поддерживает |
| `14-views/` | Детализация (5 представлений) |
| `08-quality-attributes.md` | QA, которые адресуются (13.3) |
| `09-nfr.md` | НФТ, которые адресуются (13.3) |