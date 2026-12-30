# 14e. Представление безопасности

> **Ракурс:** как система защищает данные и ресурсы: аутентификация, авторизация,
> шифрование, управление угрозами. Связь с QA-2 (безопасность) и ТЗ («особое
> внимание охране пользовательских данных»).

## 14e.1. Диаграмма (PlantUML)

```plantuml
@startuml
skinparam componentStyle rectangle
skinparam packageStyle rectangle

actor "Пользователь" as User
actor "Злоумышленник" as Attacker

rectangle "Периметр" {
  [WAF] as WAF
  [API Gateway\n(JWT, rate limiting)] as GW
}

rectangle "Identity" {
  [Keycloak\n(SSO, MFA)] as KC
}

rectangle "Домены" {
  [Profile\n(consent, privacy)] as PR
  [Activity\n(мед. данные)] as ACT
  [Social\n(UGC, модерация)] as SOC
  [Search\n(гео)] as SR
  [Integration\n(ACL, SSO)] as INT
}

rectangle "Данные" {
  database "PostgreSQL\n(шифрование at-rest)" as PG
  database "TimescaleDB\n(шифрование at-rest)" as TS
  database "Redis\n(сессии, TTL)" as RD
  database "S3\n(шифрование, presigned)" as S3
  database "Vault / KMS\n(ключи)" as Vault
}

rectangle "Наблюдаемость" {
  [SIEM\n(аудит-логи)] as SIEM
  [OTel Collector\n(PII-masking)] as OTel
}

User --> WAF
Attacker --> WAF : атака
WAF --> GW : только валидный трафик
GW --> KC : аутентификация
GW --> PR : mTLS + JWT
GW --> ACT : mTLS + JWT
GW --> SOC : mTLS + JWT
GW --> SR : mTLS + JWT
GW --> INT : mTLS + JWT

PR --> PG : шифрование
ACT --> TS : шифрование
SOC --> PG : шифрование
RD --> Vault : ключи
PG --> Vault : ключи
TS --> Vault : ключи

GW --> SIEM : audit log
KC --> SIEM : audit log
PR --> SIEM : audit log
SOC --> SIEM : audit log

GW --> OTel : трейсы\n(PII-masking)
PR --> OTel
ACT --> OTel
SOC --> OTel

note right of WAF
  Защита от:
  SQLi / XSS / DDoS /
  rate limiting / CAPTCHA.
end note

note right of KC
  SSO, OIDC, MFA,
  сессии (access 15 мин,
  refresh 7 дней),
  HttpOnly + Secure +
  SameSite=Strict.
end note

note bottom of PG
  Шифрование at-rest (TDE)
  + PII на уровне приложения
  (AES-256-GCM, ключи в Vault).
end note

note bottom of SIEM
  Аудит-логи: кто, что,
  когда. WORM, retention
  ≥ 1 год. Изолированный
  контур.
end note
@enduml
```

## 14e.2. Аутентификация и авторизация

| Механизм | Где | Как |
|----------|-----|-----|
| **SSO / OIDC** | Identity (Keycloak) | Единая аутентификация между приложениями (FR-10.1) |
| **MFA** | Identity | Для чувствительных операций (NFR-4.3) |
| **JWT** | API Gateway | Access 15 мин, refresh 7 дней |
| **Сессии** | Identity | HttpOnly + Secure + SameSite=Strict; ротация refresh |
| **RBAC / ABAC** | Все сервисы | Роли и атрибуты; принцип наименьших привилегий (NFR-4.4) |
| **Ownership** | Profile, Activity, Social | Проверка `owner_id == jwt.sub` на каждом запросе |
| **mTLS** | Service mesh | Между сервисами (NFR-4.1) |

**Принцип:** аутентификация — «кто ты», авторизация — «что тебе можно».
На каждом запросе — проверка прав и ownership (защита от IDOR, 12.5).

## 14e.3. Шифрование

| Тип | Где | Как |
|-----|-----|-----|
| **In-transit** | Все соединения | TLS 1.3 (внешние), mTLS (внутренние) (NFR-4.1) |
| **At-rest (БД)** | PostgreSQL, TimescaleDB | TDE + шифрование PII на уровне приложения (AES-256-GCM, ключи в Vault) (NFR-4.2) |
| **At-rest (S3)** | Медиа | Шифрование + presigned URLs с коротким TTL |
| **Ключи** | Vault / KMS | Ротация, аудит |
| **Секреты** | Vault / External Secrets | Не в Git (ADR-007) |
| **PII в логах** | OTel Collector | Маскирование на ingestion (NFR-4.9) |

## 14e.4. Управление угрозами (OWASP TOP 10)

| Угроза | Защита |
|--------|--------|
| **A01: Broken Access Control** | RBAC/ABAC, ownership, mTLS, Network Policies |
| **A02: Cryptographic Failures** | TLS 1.3, AES-256, KMS/Vault |
| **A03: Injection** | Параметризованные запросы, валидация, WAF |
| **A04: Insecure Design** | Модель угроз, ADR, архитектурный комитет |
| **A05: Security Misconfiguration** | Network Policies, hardened images, secrets в Vault |
| **A06: Vulnerable Components** | SCA (Dependabot/Snyk), обновления (NFR-4.11) |
| **A07: Authentication Failures** | MFA, rate limiting + CAPTCHA, сессии |
| **A08: Integrity Failures** | JSON Schema, Schema Registry, не принимать pickle |
| **A09: Logging Failures** | SIEM, аудит-логи, алерты |
| **A10: SSRF** | Whitelist доменов, запрет внутренних IP |

**XXE:** не принимать XML на внешних API (JSON); если XML — отключить DTD и
внешние сущности.

## 14e.5. Приватность и data residency

| Механизм | Где | Как |
|----------|-----|-----|
| **Consent management** | Profile | Пользователь управляет согласиями (гео, активность, профиль) (NFR-4.5) |
| **Приватность профиля** | Profile | Настройки видимости; поиск не показывает скрытое (FR-3.5) |
| **Data residency** | Региональные кластеры | Данные — в регионе пользователя (NFR-4.7) |
| **Право на удаление** | Все сервисы | Каскадное удаление за ≤ 30 дней (NFR-4.6) |
| **Аудит доступа** | SIEM | Кто, что, когда (NFR-4.8) |
| **Маскирование PII** | OTel Collector | PII не в логах (NFR-4.9) |

## 14e.6. Аудит и мониторинг безопасности

| Механизм | Где | Что |
|----------|-----|-----|
| **Audit-логи** | SIEM | Логины, доступ к данным, изменения (WORM, ≥ 1 год) |
| **Алерты** | SIEM / Alertmanager | Аномалии (много 403, разные IP, перебор) |
| **DLP** | OTel Collector / Fluent Bit | PII не попадает в логи |
| **SCA** | CI/CD | CVE в зависимостях (NFR-4.11) |
| **Пентесты** | Регулярно | Проверка защиты |

## 14e.7. Связь с требованиями

- **QA-2 (безопасность):** все механизмы выше.
- **ТЗ:** «особое внимание охране пользовательских данных».
- **NFR-4.1..NFR-4.12:** шифрование, аутентификация, авторизация, consent,
  data residency, аудит, маскирование, rate limiting, CVE, сегментация.
- **ADR-005:** data residency (multi-region).
- **ADR-006:** API Gateway (периметр).
- **ADR-007:** mTLS (SideCar).
- **ADR-009:** Keycloak / SSO / MFA.
- **ADR-013:** SIEM, PII-masking.
- **R-11 (утечка PII):** митигация через шифрование, RBAC, аудит.
- **R-04 (регуляторные):** data residency, consent, удаление.
- **R-15 (CVE):** SCA, обновления.