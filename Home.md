# Руководство по разработке сервисов DevHub (DDD/CQRS/TDD)

> Этот документ — стартовая точка для нового разработчика. После прочтения ты сможешь поднять проект, понять принципы, быстро добавлять фичи и не лезть в чужие слои.

---

## Архитектурные принципы

- **DDD (Domain-Driven Design)** — домен в центре. Бизнес-правила — только в `domain`.
- **CQRS** — команды (изменяют состояние) и запросы (читают) разделены на уровне application слоя и веб-эндпоинтов.
- **TDD** — начинаем с тестов. Юнит-тесты для домена/сервисов, интеграционные для REST (MockMvc), инфраструктура — отдельно.
- **Чистая архитектура** — зависимости направлены внутрь: `web → application → domain` (и `infrastructure` рядом как адаптер).
- **Hexagonal/Ports & Adapters** — domain общается с внешним миром через интерфейсы (порты), реализация портов — в infra.

---

## Слои и их ответственность

### `domain`
- **Что здесь:** Entities/Aggregates (`Project`, `ProjectMember`), Value Objects (`ProjectId`), доменные события, фабрики (`ProjectFactory`), билдеры, исключения.
- **Нельзя:** зависеть от Spring/JPA/HTTP/БД.
- **Правила и инварианты** живут здесь.

### `application`
- **Что здесь:** use-cases (сервисы/handler’ы), **Assembler/Orchestrator**, транзакционные границы.
- **Нельзя:** бизнес-логики (только оркестрация), JPA, HTTP/DTO.
- **CQRS:** 
  - Команды: `CreateProjectCommand`, `UpdateProjectCommand`.
  - Запросы: `ListProjectsQuery`, `FindProjectQuery`.
- **Assembler** тянет все нужные доменные сущности из репозиториев и вызывает фабрику/билдер.

### `infrastructure`
- **Что здесь:** JPA-сущности, Spring Data репозитории, адаптеры доменных репозиториев, мапперы Domain↔JPA, интеграции.
- **Нельзя:** доменных правил.

### `web`
- **Что здесь:** REST-контроллеры, DTO запросов/ответов, мапперы WebDTO↔Commands/Responses, валидация.
- **Нельзя:** доменной логики, JPA-сущностей.

---

## Пакетная структура

```
ru.devhub.web
├── domain
│ ├── project/...
│ └── user/...
├── application
│ ├── project/...
│ └── user/...
├── infrastructure
│ ├── jpa/...
│ └── security/...
└── web
  ├── project/...
  └── reference/...
```


---

## Паттерны и подходы

### Aggregates & Factories
- **Factory:** сборка агрегата + доменная валидация.
- **Builder:** удобная сборка/обновление.

### Application Assembler
- Получает команду, тянет сущности, переводит строковый статус в enum, формирует коллекции, вызывает фабрику.

### Repositories (Ports)
- В `domain` — интерфейсы.
- В `infrastructure` — адаптеры и Spring Data.

### MapStruct
- **web.mapper:** DTO ↔ Commands/Responses.
- **infra.mapper:** JPA ↔ Domain.

### Исключения
- Только **кастомные** (`ProjectNotFoundException`, `ProjectAccessDeniedException`).

### Транзакции
- Граница — в application-сервисе.
- Запросы — без транзакций.

### JPA
- `@ManyToMany` через join-таблицу.
- Enum — (`@Enumerated(EnumType.STRING)`).

### REST
- Контроллеры тонкие.
- `id` — только в path.
- DTO list/detail/create/update — раздельные.

---

## Требования к коду

- **DI:** конструктором.
- **Null-safety:** коллекции пустые, не `null`.
- **Имена:** ясные, консистентные.
- **Иммутабельность:** `final` поля, без сеттеров.
- **Логи:** только вне domain.
- **SQL миграции:** всегда через Flyway/Liquibase.

---

## Тестирование (TDD)

- **Domain:** юнит-тесты фабрик, билдера, инвариантов.
- **Application:** юнит-тесты сервисов и assembler’ов с in-memory репо.
- **Web:** MockMvc — тесты эндпоинтов.
- **Infra mappers:** тесты мапперов.
- **Негативные кейсы:** not found, invalid status, access denied.
- **Правило:** фича не готова без тестов.

---

## Чек-лист нового use-case

1. **Domain:** обновить агрегат/VO/инварианты.
2. **Application:** добавить Command/Query, Service, Assembler.
3. **Infrastructure:** миграции, JPA-сущности/репо, мапперы.
4. **Web:** DTO, маппер, контроллер.
5. **Тесты:** domain → application → web → infra.
6. **Ошибки:** кастомные exception + handler.

---

## Антипаттерны

- Репозитории в domain/factory.
- JPA/DTO в domain/application.
- Логика в контроллерах или адаптерах.
- Дублирование id ресурса в body.
- Запросы в БД из мапперов web-слоя.

---

## Полезные материалы
### Книги
- Eric Evans — *Domain-Driven Design*
- Vaughn Vernon — *Implementing Domain-Driven Design*
- Gregor Hohpe — *Ports and Adapters*
- Martin Fowler — *CQRS*, *Repository*, *Aggregate*
- MapStruct Reference Guide

###  Ресурсы Baeldung по архитектуре и DDD/CQRS

- **DDD в Java**:
  - [Domain-Driven Design в Java: основы](https://www.baeldung.com/java-domain-driven-design) — введение в основные принципы DDD, агрегаты, value-объекты и слойнную архитектуру.
  - [Структурирование проектов по DDD и компоненты слоёв](https://www.baeldung.com/category/domain-driven-design/) — подборка статей Baeldung по DDD-подходу.

- **CQRS и паттерны Command/Query**:
  - [CQRS с Java: основы](https://www.baeldung.com/cqrs) — объяснение разделения команд и запросов, подход к организации слоёв.
  - [Посмотреть серию статей по CQRS](https://www.baeldung.com/category/cqrs/) — дополнительные практические примеры и глубина.

- **MapStruct и маппинг между слоями**:
  - [Введение в MapStruct в контексте Spring](https://www.baeldung.com/mapstruct) — базовая настройка, примеры мапперов и интеграция.
  - [MapStruct: кастомные методы и маппинг коллекций](https://www.baeldung.com/mapstruct-custom-map-methods) — как обрабатывать сложные случаи (value-objects, коллекции, default-методы).

- **Чистая архитектура / Hexagonal**:
  - [Clean Architecture на примере Java](https://www.baeldung.com/java-clean-architecture) — объяснение границ слоёв и dependency rule.
  - [Ports And Adapters (Hexagonal Architecture)](https://www.baeldung.com/hexagonal-architecture) — как проектировать вход и выход из домена через порты/адаптеры.

- **Spring Data и репозитории**:
  - [Spring Data JPA: руководство](https://www.baeldung.com/the-persistence-layer-with-spring-data-and-jpa) — работа с репозиториями, настраиваемые запросы, `@Repository`.
  - [Transient vs Persistent объекты в JPA](https://www.baeldung.com/jpa-transient-persistent-detached) — понятие состояний сущности и как Hibernate их обрабатывает.


---

## Onboarding для нового разработчика

1. Подними проект, прогони миграции.
2. Пройди путь запроса: контроллер → маппер → команда → сервис → assembler → домен → репозиторий.
3. Напиши юнит-тест на фабрику/билдер.
4. Добавь read-only запрос.
5. Сделай первую фичу по правилам: тесты → код → рефакторинг.

---

## UX/Frontend заметки

- **List DTO** — компактные, derived-поля (`membersCount`, `technologyNames`).
- **Create/Update Response** — сразу полная карточка.
- **Статусы/типы** — строками, маппинг в application.
