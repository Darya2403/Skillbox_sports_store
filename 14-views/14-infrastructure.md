# 14d. Инфраструктурное представление

> **Ракурс:** где физически работают компоненты: регионы, ЦОД, k8s-кластеры,
> сеть, деплой, масштабирование. Как инфраструктура обеспечивает отказоустойчивость
> и multi-region (ADR-005).

## 14d.1. Диаграмма (PlantUML)

```plantuml
@startuml
skinparam componentStyle rectangle
skinparam packageStyle rectangle

actor "Пользователи\n(Global)" as Users

rectangle "Global" {
  [GeoDNS / Global LB] as GLB
  [CI/CD: Git → ArgoCD] as CICD
  [Vault HA] as Vault
  [Monitoring / Grafana] as Mon
}

rectangle "Region A (primary)" {
  rectangle "k8s A" {
    [API Gateway] as GWA
    [Orders / Catalog /\nWarehouse / Delivery] as SVCA
    [Social / Activity /\nGamification] as SVCA2
  }
  database "PostgreSQL\nprimary" as PGP
  database "TimescaleDB\nprimary" as TSP
  database "Redis" as RDA
  queue "Kafka\nbroker" as KA
  queue "RabbitMQ\nquorum" as RMA
}

rectangle "Region B" {
  rectangle "k8s B" {
    [API Gateway] as GWB
    [Services] as SVCB
  }
  database "PostgreSQL\nreplica" as PGRB
  database "TimescaleDB\nreplica" as TSRB
  database "Redis" as RDB
  queue "Kafka\nbroker" as KB
  queue "RabbitMQ\nquorum" as RMB
}

rectangle "Region C" {
  rectangle "k8s C" {
    [API Gateway] as GWC
    [Services] as SVCC
  }
  database "PostgreSQL\nreplica" as PGRC
  database "TimescaleDB\nreplica" as TSRC
  database "Redis" as RDC
  queue "Kafka\nbroker" as KC
  queue "RabbitMQ\nquorum" as RMC
}

Users --> GLB
GLB --> GWA
GLB --> GWB
GLB --> GWC

CICD --> GWA : ArgoCD sync
CICD --> GWB : ArgoCD sync
CICD --> GWC : ArgoCD sync

Vault --> GWA
Vault --> GWB
Vault --> GWC

GWA --> Mon
GWB --> Mon
GWC --> Mon

note right of GLB
  GeoDNS + health checks:
  при отказе региона —
  трафик на живой
  (RTO ≤ 15 мин,
  NFR-3.3).
end note

note bottom of PGP
  Patroni: 1 primary +
  2 реплики (по одной в
  регионе). Sync replication
  → RPO ≤ 5 мин (NFR-3.4).
end note

note bottom of KA
  Kafka: 3 broker
  (1/регион), RF=3,
  min.insync=2.
end note
@enduml
```

## 14d.2. Регионы и ЦОД

| Регион | Роль | Что размещено |
|--------|------|---------------|
| **Region A (primary)** | Основной | Все сервисы, PostgreSQL primary, TimescaleDB primary, Kafka broker, RabbitMQ quorum, Redis |
| **Region B** | Резервный | Все сервисы (реплики), PostgreSQL replica, TimescaleDB replica, Kafka broker, RabbitMQ quorum, Redis |
| **Region C** | Резервный | Все сервисы (реплики), PostgreSQL replica, TimescaleDB replica, Kafka broker, RabbitMQ quorum, Redis |

**Принцип:** нечётное число регионов (3) — кворум (etcd, Patroni, Kafka).
При отказе одного региона кластер жив (2 из 3).

**Data residency (NFR-4.7):** данные пользователя — в его регионе. Глобальные
сервисы (Analytics, Content & Promo) — могут быть в нескольких регионах.

## 14d.3. Kubernetes и деплой

| Компонент | Что | Зачем |
|-----------|-----|-------|
| **k8s** | Оркестрация контейнеров | Стандарт, авто-scaling, self-healing |
| **Helm** | Упаковка | Версионирование, шаблоны |
| **ArgoCD** | GitOps | Деплой из Git, аудит, откат |
| **Argo Rollouts / Flagger** | Canary / blue-green | Постепенный выкат, авто-откат по метрикам |
| **HPA / VPA** | Auto-scaling | По метрикам (RPS, CPU, лаг Kafka) |
| **Istio / Linkerd** | Service mesh | mTLS, retry, CB, canary (ADR-007) |
| **External Secrets Operator** | Секреты | Секреты в Vault, в Git — ссылки |
| **Network Policies** | Сеть | Только разрешённые пары «сервис → сервис» |

**Принцип build once:** один Docker-образ проходит CI → staging → canary → prod
без пересборки (immutable).

## 14d.4. Сеть и сегментация

| Сегмент | Что | Правила |
|---------|-----|---------|
| **DMZ** | API Gateway (B2C), WAF, LB | Только 443 из интернета |
| **Private (app)** | Сервисы доменов | Только из DMZ и своей подсети |
| **Data** | PostgreSQL, TimescaleDB, Redis, Kafka, RabbitMQ, ClickHouse, ES, S3 | Только из Private |
| **Management** | Vault, monitoring, bastion, CI/CD | Только из корпоративной сети / VPN |

**Принцип:** внутренние API не доступны из интернета; mTLS между сервисами;
Network Policies в k8s.

## 14d.5. Отказоустойчивость и DRP

| Механизм | Что | Целевое значение |
|----------|-----|------------------|
| **GeoDNS / Global LB** | Переключение регионов | RTO ≤ 15 мин (NFR-3.3) |
| **Patroni (PostgreSQL)** | Failover primary → replica | RTO ≤ 15 мин, RPO ≤ 5 мин |
| **Kafka (RF=3, min.insync=2)** | Отказ 1 брокера | Кластер жив |
| **RabbitMQ (quorum)** | Отказ 1 ноды | Очереди живы |
| **Redis (кластер)** | Отказ 1 ноды | Кластер жив |
| **TimescaleDB (реплики)** | Отказ primary | Failover |
| **DRP** | План восстановления, учения GameDay | Раз в квартал |
| **Бэкапы** | Full ежедневно + WAL (PITR), retention 30 дней | RPO ≤ 5 мин |

**Порядок восстановления по критичности (Tier):**

| Tier | Сервисы | RTO |
|------|---------|-----|
| **Tier 0** | API Gateway, Identity, Kafka, PostgreSQL | ≤ 5–15 мин |
| **Tier 1** | Activity, Social, Gamification | ≤ 15–30 мин |
| **Tier 2** | Notification, Content, Search | ≤ 4 ч |
| **Tier 3** | Analytics, Media | ≤ 24 ч |

## 14d.6. Multi-cloud

| Что | Как |
|-----|-----|
| **Оркестрация** | Kubernetes (открытый стандарт) |
| **Упаковка** | Helm, Docker |
| **IaC** | Terraform |
| **Observability** | OpenTelemetry (ADR-013) |
| **Service mesh** | Istio / Linkerd |
| **Выбор провайдера** | Под задачу (ТЗ: нет одного провайдера) |

**Принцип:** абстракции над облачными API; не привязываться к проприетарным
сервисам (ADR-014).

## 14d.7. Связь с требованиями

- **BG-4 (глобальность):** multi-region.
- **QA-1 (масштабируемость):** HPA, Kafka-партиционирование, регионы.
- **NFR-3.1:** доступность 99.9% (SLO).
- **NFR-3.3, NFR-3.4:** RTO ≤ 15 мин, RPO ≤ 5 мин.
- **NFR-4.7:** data residency.
- **ADR-005:** multi-region.
- **ADR-014:** multi-cloud.
- **R-12 (multi-region: кворум):** 3 региона, мониторинг etcd.