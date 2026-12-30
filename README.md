# Sports Companion — архитектура приложения

Архитектурное решение для приложения-компаньона транснациональной компании,
производящей спортивные товары и инвентарь.

## О чём проект

Приложение стимулирует людей по всему миру соревноваться с собой и другими,
повышая вовлечённость в здоровый образ жизни. Компания уже имеет приложения
для покупки товаров и узкоспециализированные спортивные приложения — новое
приложение должно стать социальным хабом и точкой входа в экосистему бренда.

Ключевые особенности:
- пользователи по всему миру (включая «дикие» места без нативных пользователей);
- массовые соревнования (≥ 1 млн одновременных участников);
- IoT-устройства (пульс, кислород, каденс) и фитнес-функции телефона;
- особое внимание охране пользовательских данных;
- 90% систем компании — в облаках, без единого провайдера (multi-cloud).

## Навигация

### Stage 1 — Утверждение концепта (артефакты 1–10)

| # | Артефакт | Файл |
|---|----------|------|
| 1 | Бизнес-цели | [01-business-goals.md](01-business-goals.md) |
| 2 | Функциональные требования | [02-functional-requirements.md](02-functional-requirements.md) |
| 3 | Стейкхолдеры | [03-stakeholders.md](03-stakeholders.md) |
| 4 | Концептуальная архитектура | [04-conceptual-architecture.md](04-conceptual-architecture.md) |
| 5 | Риски реализации | [05-risks.md](05-risks.md) |
| 6 | План поэтапной разработки | [06-roadmap.md](06-roadmap.md) |
| 7 | Критические бизнес-сценарии | [07-critical-scenarios.md](07-critical-scenarios.md) |
| 8 | Атрибуты качества | [08-quality-attributes.md](08-quality-attributes.md) |
| 9 | Нефункциональные требования | [09-nfr.md](09-nfr.md) |
| 10 | Архитектурные опции | [10-architecture-options.md](10-architecture-options.md) |

### Stage 2 — Защита плана реализации (артефакты 11–14)

| # | Артефакт | Файл |
|---|----------|------|
| 11 | Список ADR | [adr/README.md](adr/README.md) |
| 12 | Сценарии использования | [12-use-cases.md](12-use-cases.md) |
| 13 | Базовая архитектура | [13-base-architecture.md](13-base-architecture.md) |
| 14 | Основные представления | [14-views/README.md](14-views/README.md) |

**ADR (14 решений):**

| ID | Решение | Файл |
|----|---------|------|
| ADR-001 | Микросервисы по доменам | [adr/ADR-001-microservices.md](adr/ADR-001-microservices.md) |
| ADR-002 | Гибридные коммуникации | [adr/ADR-002-communications.md](adr/ADR-002-communications.md) |
| ADR-003 | Event-driven + CQRS | [adr/ADR-003-event-driven-cqrs.md](adr/ADR-003-event-driven-cqrs.md) |
| ADR-004 | Polyglot persistence | [adr/ADR-004-polyglot-persistence.md](adr/ADR-004-polyglot-persistence.md) |
| ADR-005 | Multi-region | [adr/ADR-005-multi-region.md](adr/ADR-005-multi-region.md) |
| ADR-006 | API Gateway × 3 | [adr/ADR-006-api-gateway.md](adr/ADR-006-api-gateway.md) |
| ADR-007 | Chassis + SideCar | [adr/ADR-007-chassis-sidecar.md](adr/ADR-007-chassis-sidecar.md) |
| ADR-008 | Anti-corruption layer | [adr/ADR-008-acl.md](adr/ADR-008-acl.md) |
| ADR-009 | Identity (Keycloak / SSO) | [adr/ADR-009-identity.md](adr/ADR-009-identity.md) |
| ADR-010 | Mobile (native) | [adr/ADR-010-mobile.md](adr/ADR-010-mobile.md) |
| ADR-011 | Search (Elasticsearch) | [adr/ADR-011-search.md](adr/ADR-011-search.md) |
| ADR-012 | Feature Flags | [adr/ADR-012-feature-flags.md](adr/ADR-012-feature-flags.md) |
| ADR-013 | Observability (OpenTelemetry) | [adr/ADR-013-observability.md](adr/ADR-013-observability.md) |
| ADR-014 | Multi-cloud | [adr/ADR-014-multi-cloud.md](adr/ADR-014-multi-cloud.md) |

**Представления (5 ракурсов):**

| # | Представление | Файл |
|---|---------------|------|
| 14a | Функциональное | [14-views/14-functional.md](14-views/14-functional.md) |
| 14b | Информационное | [14-views/14-informational.md](14-views/14-informational.md) |
| 14c | Многозадачность (concurrency) | [14-views/14-concurrency.md](14-views/14-concurrency.md) |
| 14d | Инфраструктурное | [14-views/14-infrastructure.md](14-views/14-infrastructure.md) |
| 14e | Безопасность | [14-views/14-security.md](14-views/14-security.md) |

### Stage 3 — Анализ рисков и стоимости (артефакты 15–16)

_будет добавлено: анализ рисков архитектуры, стоимость владения, презентация._

## Диаграммы

### Stage 1

- [C4 Level 1 — System Context](diagrams/c4-context.png)
- [C4 Level 2 — Containers](diagrams/c4-containers.png)

Исходный PlantUML-код — в [04-conceptual-architecture.md](04-conceptual-architecture.md).

### Stage 2

- [Функциональное представление](diagrams/14-functional.png)
- [Информационное представление](diagrams/14-informational.png)
- [Concurrency](diagrams/14-concurrency.png)
- [Инфраструктурное представление](diagrams/14-infrastructure.png)
- [Безопасность](diagrams/14-security.png)

Исходный PlantUML-код — в соответствующих файлах `14-views/14-*.md`.