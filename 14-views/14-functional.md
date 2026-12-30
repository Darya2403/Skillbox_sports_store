# 14a. Функциональное представление

> **Ракурс:** какие функции есть в системе, какие компоненты их реализуют,
> как компоненты связаны (функционально, без деталей данных и инфраструктуры).

## 14a.1. Диаграмма (PlantUML)

```plantuml
@startuml
skinparam componentStyle rectangle
skinparam packageStyle rectangle

actor "Спортсмен" as Athlete
actor "Маркетолог" as Marketing
actor "Поддержка" as Support

rectangle "Клиенты" {
  [Mobile App] as Mobile
  [Web App] as Web
  [Admin Web] as Admin
}

rectangle "Периметр" {
  [API Gateway\n(B2C)] as GW
  [Internal Gateway] as IGW
  [IoT Gateway] as IOTGW
}

rectangle "Platform" {
  [Identity] as ID
  [Profile] as PR
  [Search] as SR
  [Media] as MD
  [Analytics] as AN
  [Integration\n(ACL)] as INT
}

rectangle "Social" {
  [Social] as SOC
}

rectangle "Activity" {
  [Activity] as ACT
  [Gear] as GR
  [Training Plan] as TP
}

rectangle "Engagement" {
  [Gamification] as GAM
  [Notification] as NOT
  [Content & Promo] as CNT
}

Athlete --> Mobile
Athlete --> Web
Marketing --> Admin
Support --> Admin

Mobile --> GW
Web --> GW
Admin --> GW

GW --> ID : SSO
GW --> PR : профиль
GW --> SR : поиск
GW --> SOC : соцсеть
GW --> ACT : тренировки
GW --> GR : инвентарь
GW --> TP : планы
GW --> GAM : геймификация
GW --> CNT : контент
GW --> NOT : уведомления
GW --> MD : медиа
GW --> INT : интеграция

IOTGW --> ACT : телеметрия

SOC --> IGW
ACT --> IGW
GAM --> IGW
GR --> IGW
TP --> IGW
IGW --> AN : события

SOC --> NOT : уведомления
GAM --> NOT : уведомления
ACT --> GAM : достижения

INT --> MD : медиа
INT --> AN : конверсия

note right of GW
  Единая точка входа
  для клиентов: JWT,
  rate limiting, BFF.
end note

note right of IOTGW
  BLE / HealthKit →
  нормализация →
  Activity.
end note
@enduml
```

## 14a.2. Функциональные блоки

| Блок | Компоненты | Функции | FR |
|------|-----------|---------|-----|
| **Аутентификация** | Identity | SSO, MFA, сессии | FR-10.1 |
| **Профиль** | Profile | Профиль, приватность, согласия | FR-3.5, FR-11.4 |
| **Поиск** | Search | Люди, группы, маршруты | FR-3 |
| **Соцсеть** | Social | Группы, лента, UGC, модерация | FR-1 |
| **Тренировки** | Activity, IoT Gateway | Трекинг, история, сравнения, телеметрия | FR-2, FR-9 |
| **Инвентарь** | Gear | Учёт, износ, напоминания | FR-4 |
| **Планы** | Training Plan | Планы, расписание | FR-5 |
| **Геймификация** | Gamification | Достижения, лидерборды, челленджи | FR-7 |
| **Уведомления** | Notification | Push, email, in-app | FR-6 |
| **Контент** | Content & Promo | Новости, промо | FR-8, FR-11 |
| **Интеграция** | Integration (ACL) | Shopping, Sports Apps | FR-10 |
| **Медиа** | Media | Изображения, аватары | — |
| **Аналитика** | Analytics | События, отчёты | — |

## 14a.3. Ключевые функциональные потоки

| Поток | Компоненты | UC |
|-------|-----------|-----|
| **Тренировка** | Mobile → IoT Gateway → Activity → Gamification/Notification/Analytics | UC-1 |
| **Соревнование** | Activity → Kafka → Gamification → Redis → Notification | UC-2 |
| **Покупка** | Gear → Integration → Shopping → Integration → Gear/Analytics | UC-3 |
| **Соцсеть** | Search → Social → Kafka → Notification → Redis (лента) | UC-4 |
| **Поиск людей** | Search → Profile/Activity/Redis (geo) → Social/Notification | UC-5 |

## 14a.4. Связь с требованиями

- **FR-1..FR-11:** каждый функциональный блок закрывает свои FR.
- **UC-1..UC-5:** сценарии использования.
- **ADR:** ADR-001 (микросервисы), ADR-002 (коммуникации), ADR-006 (шлюзы).