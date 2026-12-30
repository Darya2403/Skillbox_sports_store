# Architecture Decision Records (ADR)
## Что такое ADR
ADR (Architecture Decision Record) — короткий документ, фиксирующий одно
архитектурное решение: **что** решили, **почему**, **какие альтернативы**
рассмотрели и **какие последствия** (положительные и отрицательные).

## Индекс ADR

| ID | Решение | Файл | Связь с QA |
|----|---------|------|------------|
| **ADR-001** | Микросервисы по доменам | [ADR-001-microservices.md](ADR-001-microservices.md) | QA-1 |
| **ADR-002** | Гибридные коммуникации (sync + async) | [ADR-002-communications.md](ADR-002-communications.md) | QA-1, QA-3 |
| **ADR-003** | Event-driven + CQRS | [ADR-003-event-driven-cqrs.md](ADR-003-event-driven-cqrs.md) | QA-1 |
| **ADR-004** | Polyglot persistence | [ADR-004-polyglot-persistence.md](ADR-004-polyglot-persistence.md) | QA-1, QA-2 |
| **ADR-005** | Multi-region | [ADR-005-multi-region.md](ADR-005-multi-region.md) | QA-1, QA-2 |
| **ADR-006** | API Gateway (B2C + Internal + IoT) | [ADR-006-api-gateway.md](ADR-006-api-gateway.md) | QA-1, QA-2, QA-3 |
| **ADR-007** | Chassis + SideCar | [ADR-007-chassis-sidecar.md](ADR-007-chassis-sidecar.md) | QA-3, QA-2 |
| **ADR-008** | Anti-corruption layer (ACL) | [ADR-008-acl.md](ADR-008-acl.md) | QA-2 |
| **ADR-009** | Identity (Keycloak / OAuth2 + SSO) | [ADR-009-identity.md](ADR-009-identity.md) | QA-2 |
| **ADR-010** | Mobile (native + общий доменный слой) | [ADR-010-mobile.md](ADR-010-mobile.md) | — |
| **ADR-011** | Search (Elasticsearch) | [ADR-011-search.md](ADR-011-search.md) | QA-1 |
| **ADR-012** | Feature Flags | [ADR-012-feature-flags.md](ADR-012-feature-flags.md) | QA-1 |
| **ADR-013** | Observability (OpenTelemetry) | [ADR-013-observability.md](ADR-013-observability.md) | QA-3 |
| **ADR-014** | Multi-cloud | [ADR-014-multi-cloud.md](ADR-014-multi-cloud.md) | QA-1 |

