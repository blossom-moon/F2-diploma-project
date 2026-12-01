# РОЗДІЛ 2. ОБҐРУНТУВАННЯ АРХІТЕКТУРНИХ РІШЕНЬ ТА ПРОЄКТУВАННЯ СИСТЕМИ

Вимоги до системи наведено у [специфікації вимог (SRS)](srs.md); архітектурні рішення зафіксовано в каталозі [adr/](adr/); контракт API — у файлі [openapi.yaml](./api/openapi.yaml).

## 2.1 Обґрунтування архітектурного стилю та патернів проєктування

### 2.1.1 Глобальний архітектурний стиль

Для системи обрано **модульний моноліт** (Modular Monolith) з подієвою взаємодією модулів через брокер повідомлень. Серверна частина розгортається як один контейнер Backend API (Java 21, Spring Boot 3), усередині якого виділено сім доменних модулів: `identity`, `catalog`, `listing`, `order`, `ticket`, `audit`, `notification` ([діаграма рівня 2](#diagram-level2)). Кожен модуль має власний пакет, власні таблиці та публічний інтерфейс; прямий доступ до репозиторіїв іншого модуля заборонено і перевіряється тестами архітектури ArchUnit у конвеєрі CI.

Вибір стилю визначено трьома групами вимог SRS:

- **Цілісність угоди ([SRS-NFR-INT-01](srs.md#srs-nfr-int-01)).** Резервування оголошення, створення замовлення і запис події виконуються в одній локальній транзакції PostgreSQL. У мікросервісній архітектурі ці операції належали б різним сервісам і потребували б патерна Saga з компенсуючими транзакціями та проміжними станами, видимими користувачу.
- **Затримка ([SRS-NFR-PERF-01](srs.md#srs-nfr-perf-01), [SRS-NFR-PERF-02](srs.md#srs-nfr-perf-02)).** Виклики між модулями є викликами методів у межах процесу JVM, тоді як кожен синхронний HTTP-виклик між сервісами додає мережеву затримку, серіалізацію та точку відмови. Бюджет p95 ≤ 400 мс для резервування витрачається на Redis і PostgreSQL, а не на міжсервісний транспорт.
- **Ресурси середовища ([SRS-NFR-INF-02](srs.md#srs-nfr-inf-02)).** Весь стек розгортається на одному VPS з 4 GB RAM. Окремий JVM-процес на кожен модуль разом із Keycloak, PostgreSQL, RabbitMQ і Prometheus перевищує ліміт пам'яті 3,5 GB.

Асинхронна частина (журнал аудиту, email-сповіщення) винесена з транзакції угоди через патерн Transactional Outbox і RabbitMQ ([ADR-001](adr/0001-choice-of-technology.md)). Збій SMTP-сервера або брокера не впливає на результат резервування чи оплати: подія залишається в таблиці `outbox_event` і доставляється після відновлення.

Обмеження стилю, прийняті свідомо: модулі масштабуються лише разом (горизонтальне масштабування — запуск кількох екземплярів усього Backend API за Nginx); помилка, що спричиняє вичерпання пам'яті, зупиняє всі модулі одночасно. Межі модулів збігаються з межами майбутніх сервісів: модулі `notification` і `audit` взаємодіють з рештою системи лише через події, тому можуть бути виділені в окремі контейнери без зміни контрактів.

### 2.1.2 Патерни мікрорівня

| Патерн | Де застосовано | Проблема, яку вирішує |
|---|---|---|
| Layered + Ports and Adapters | Кожен модуль: Inbound (контролери, фільтри) → Core (сервіси, доменна модель) → Outbound (адаптери) | Доменна логіка не залежить від Spring MVC, JPA, Redis і HTTP-клієнтів; адаптери замінюються без зміни ядра (Redis → fallback на PostgreSQL, [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03)) |
| Dependency Injection | Контейнер Spring впроваджує реалізації портів `ReservationLockPort`, `PaymentGatewayPort`, `DomainEventPublisher`, `PurchaseCertificateApi` | Слабка зв'язаність (Loose Coupling) сервісів з інфраструктурою; підміна реалізацій заглушками в модульних тестах |
| Repository | `OrderRepository`, `ListingRepository` (Spring Data JPA) | Ізоляція SQL від бізнес-логіки; параметризовані запити виключають SQL-ін'єкції |
| State (скінченний автомат) | `OrderStateMachine` | Зміна стану лише за дозволеними переходами ([SRS-FUN-16](srs.md#srs-fun-16)); недопустимий перехід — доменний виняток (HTTP 409) |
| Adapter / Strategy | `PaymentGatewayClient` реалізує `PaymentGatewayPort` | Заглушка платіжного провайдера замінюється реальним провайдером без зміни `OrderService` |
| Transactional Outbox + Idempotent Consumer | `OutboxWriter`, `OutboxRelay`, таблиця `processed_event` | Атомарність зміни стану і публікації події без розподілених транзакцій; повторна доставка не дублює записи |
| Circuit Breaker + Timeout + Retry | Resilience4j для `PaymentGatewayClient` і SMTP-клієнта: тайм-аут 2 с, розмикання при 50 % помилок у вікні 20 викликів, пауза 30 с | Запобігання каскадному збою: недоступний провайдер не утримує потоки Tomcat і з'єднання з БД |
| Optimistic Locking | Поле `version` у `listing` і `orders` | Виявлення конкурентної зміни без утримання блокувань у БД |

Патерн CQRS свідомо не застосовано: моделі читання і запису модуля `order` збігаються, а навантаження на читання каталогу обслуговується частковими індексами PostgreSQL ([план індексування](#data-indexes)). Окремі моделі читання потребували б синхронізації проєкцій і подвоювали б обсяг коду без вимоги в SRS.

### 2.1.3 Ризики архітектури та механізми їх компенсації

| Ризик | Наслідок | Компенсація |
|---|---|---|
| Єдина точка відмови: один VPS | Недоступність системи під час збою сервера | Щоденне резервне копіювання PostgreSQL (RPO ≤ 24 год, RTO ≤ 1 год, [SRS-NFR-REL-04](srs.md#srs-nfr-rel-04)); відновлення стеку командою `docker compose up` |
| Відмова Redis | Втрата розподілених блокувань і лічильників Token Bucket | Резервування продовжується з оптимістичним блокуванням і частковим унікальним індексом; лічильники — у локальних bucket'ах екземпляра |
| Відмова RabbitMQ | Затримка сповіщень і записів аудиту | Події накопичуються в `outbox_event` і публікуються після відновлення |
| Каскадний збій через синхронний виклик платіжного провайдера | Вичерпання пулу потоків і з'єднань | Circuit Breaker, тайм-аут 2 с, ідемпотентні повторні виклики |
| Eventual Consistency журналу аудиту | Запис аудиту з'являється з затримкою до 1 с після зміни стану | Допустимо: журнал не бере участі в бізнес-рішеннях; затримка обмежена [SRS-NFR-REL-01](srs.md#srs-nfr-rel-01) |
| Витрати інфраструктури (FinOps) | Зростання вартості при горизонтальному масштабуванні | Один VPS з фіксованою вартістю; масштабування — додавання екземплярів Backend API лише після перевищення порогів [SRS-NFR-PERF-01](srs.md#srs-nfr-perf-01) за даними Prometheus |

### 2.1.4 Архітектурні рішення (ADR)

| ID | Рішення | Статус |
|---|---|---|
| [ADR-001](adr/0001-choice-of-technology.md) | Вибір брокера повідомлень для подієвої взаємодії модулів: RabbitMQ | Approved |

## 2.2 Контекстне та контейнерне моделювання системи (C4 Model: рівні 1–2)

<a name="diagram-level1"></a>

### 2.2.1 Діаграма рівня 1 (System Context)

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    buyer(["<b>Покупець</b><br/>[Person]<br/>Переглядає каталог, резервує та оплачує квитки"])
    seller(["<b>Продавець</b><br/>[Person]<br/>Розміщує квитки для перепродажу"])
    admin(["<b>Адміністратор</b><br/>[Person]<br/>Модерує оголошення, керує блокуваннями"])

    platform["<b>Платформа перепродажу квитків</b><br/>[Software System]<br/>Розміщення, резервування, оплата з утриманням<br/>коштів, передача квитка покупцю"]

    gate["<b>Система контролю входу</b><br/>[System_Ext]<br/>Організатор-партнер: перевірка<br/>підтвердження покупки на вході"]
    pay["<b>Платіжний провайдер (заглушка)</b><br/>[System_Ext]<br/>Утримання, списання та повернення коштів"]
    smtp["<b>SMTP-сервер</b><br/>[System_Ext]<br/>Доставка email-сповіщень"]

    buyer -- "Каталог, резервування, оплата<br/>[HTTPS]" --> platform
    seller -- "Розміщення квитків<br/>[HTTPS]" --> platform
    admin -- "Модерація, журнал аудиту<br/>[HTTPS]" --> platform
    gate -- "Перевірка підпису QR-коду<br/>[REST / HTTPS]" --> platform
    platform -- "Утримання, списання, повернення коштів<br/>[REST / HTTPS]" --> pay
    platform -- "Email-сповіщення<br/>[SMTP / TLS]" --> smtp

    classDef person fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000
    classDef system fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000
    classDef container fill:#ffffff,stroke:#000000,stroke-width:1px,color:#000000
    classDef ext fill:#ffffff,stroke:#000000,stroke-width:1px,stroke-dasharray:5 5,color:#000000
    class buyer,seller,admin person
    class platform system
    class gate,pay,smtp ext
```

![Діаграма рівня 1 (System Context)](images/diagrams/c4-l1-context.png)

**Опис діаграми.** Платформа перепродажу квитків розглядається як єдина програмна система, межі якої визначено в [SRS, розділ 1.1](srs.md#11-призначення-та-межі-системи-scope).

| Елемент | Тип | Взаємодія | Протокол | Вимоги |
|---|---|---|---|---|
| Покупець | Person | Перегляд каталогу, резервування, оплата | HTTPS | [SRS-FUN-08](srs.md#srs-fun-08), [SRS-FUN-13](srs.md#srs-fun-13), [SRS-FUN-17](srs.md#srs-fun-17) |
| Продавець | Person | Розміщення квитків | HTTPS | [SRS-FUN-03](srs.md#srs-fun-03), [SRS-FUN-09](srs.md#srs-fun-09), [SRS-FUN-11](srs.md#srs-fun-11) |
| Адміністратор | Person | Модерація оголошень, керування блокуваннями, журнал аудиту | HTTPS | [SRS-FUN-07](srs.md#srs-fun-07), [SRS-FUN-12](srs.md#srs-fun-12), [SRS-FUN-22](srs.md#srs-fun-22) |
| Система контролю входу (організатор-партнер) | System_Ext | Перевірка підпису та статусу підтвердження покупки | REST / HTTPS | [SRS-FUN-20](srs.md#srs-fun-20) |
| Платіжний провайдер (заглушка) | System_Ext | Утримання, списання та повернення коштів | REST / HTTPS | [SRS-FUN-17](srs.md#srs-fun-17), [SRS-NFR-CMP-02](srs.md#srs-nfr-cmp-02) |
| SMTP-сервер | System_Ext | Доставка email-сповіщень | SMTP / TLS | [SRS-FUN-23](srs.md#srs-fun-23), [SRS-FUN-24](srs.md#srs-fun-24) |

<a name="diagram-level2"></a>

### 2.2.2 Діаграма рівня 2 (Container)

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    buyer(["<b>Покупець</b><br/>[Person]"])
    seller(["<b>Продавець</b><br/>[Person]"])
    admin(["<b>Адміністратор</b><br/>[Person]"])
    gate["<b>Система контролю входу</b><br/>[System_Ext]"]

    subgraph platform["Платформа перепродажу квитків [Software System]"]
        spa["<b>Web SPA</b><br/>[Container: React, TypeScript]<br/>Клієнтський застосунок у браузері"]
        proxy["<b>Reverse Proxy</b><br/>[Container: Nginx]<br/>TLS-термінація, маршрутизація,<br/>заголовки безпеки, статичні файли SPA"]
        api["<b>Backend API</b><br/>[Container: Java 21, Spring Boot 3]<br/>Модульний моноліт: identity, catalog,<br/>listing, order, ticket, audit, notification"]
        idp["<b>Identity Provider</b><br/>[Container: Keycloak]<br/>OIDC, RBAC, TOTP"]
        db[("<b>PostgreSQL</b><br/>[Container: PostgreSQL]<br/>БД app: доменні дані, outbox, журнал аудиту<br/>БД keycloak: користувачі, ролі, сесії")]
        redis[("<b>Redis</b><br/>[Container: Redis]<br/>Розподілені блокування,<br/>лічильники Token Bucket")]
        mq[["<b>RabbitMQ</b><br/>[Container: RabbitMQ]<br/>Черги подій, Dead Letter Queue"]]
        prom["<b>Prometheus</b><br/>[Container: Prometheus]<br/>Збір метрик"]
        graf["<b>Grafana</b><br/>[Container: Grafana]<br/>Дашборди метрик"]
    end

    pay["<b>Платіжний провайдер (заглушка)</b><br/>[System_Ext]"]
    smtp["<b>SMTP-сервер</b><br/>[System_Ext]"]

    buyer -- "Каталог, резервування, оплата<br/>[HTTPS]" --> spa
    seller -- "Розміщення квитків<br/>[HTTPS]" --> spa
    admin -- "Модерація, журнал аудиту<br/>[HTTPS]" --> spa
    spa -- "Виклики API, вхід OIDC<br/>[REST / HTTPS, JSON]" --> proxy
    gate -- "Перевірка підпису QR-коду<br/>[REST / HTTPS]" --> proxy
    proxy -- "/api/*<br/>[REST / HTTP]" --> api
    proxy -- "/auth/*<br/>[OIDC / HTTP]" --> idp
    proxy -- "/grafana/*<br/>[HTTP]" --> graf
    api -- "Ключі JWKS<br/>[HTTP]" --> idp
    api -- "Читання та запис даних<br/>[SQL / JDBC, TCP 5432]" --> db
    idp -- "Користувачі, ролі, сесії<br/>[SQL / JDBC, TCP 5432]" --> db
    api -- "Блокування, Token Bucket<br/>[RESP / TCP 6379]" --> redis
    api -- "Публікація та споживання подій<br/>[AMQP 0-9-1 / TCP 5672]" --> mq
    prom -- "Збір метрик /actuator/prometheus<br/>[HTTP, pull]" --> api
    graf -- "Запити метрик<br/>[PromQL / HTTP]" --> prom
    api -- "Утримання та списання коштів<br/>[REST / HTTPS]" --> pay
    api -- "Email-сповіщення<br/>[SMTP / TLS, 587]" --> smtp

    classDef person fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000
    classDef system fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000
    classDef container fill:#ffffff,stroke:#000000,stroke-width:1px,color:#000000
    classDef ext fill:#ffffff,stroke:#000000,stroke-width:1px,stroke-dasharray:5 5,color:#000000
    class buyer,seller,admin person
    class spa,proxy,api,idp,db,redis,mq,prom,graf container
    class gate,pay,smtp ext
    style platform fill:#ffffff,stroke:#000000,stroke-dasharray:6 4,color:#000000
```

![Діаграма рівня 2 (Container)](images/diagrams/c4-l2-containers.png)

**Опис контейнерів.**

| Контейнер | Технологія | Відповідальність | Трасування |
|---|---|---|---|
| Web SPA | React, TypeScript | Інтерфейс покупця, продавця та адміністратора; отримання токенів за OIDC Authorization Code Flow з PKCE | [SRS-FUN-01](srs.md#srs-fun-01), [SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01) |
| Reverse Proxy | Nginx | TLS-термінація, маршрутизація запитів, заголовки безпеки, видача статичних файлів SPA | [SRS-NFR-SEC-04](srs.md#srs-nfr-sec-04), [SRS-NFR-SEC-12](srs.md#srs-nfr-sec-12) |
| Backend API | Java 21, Spring Boot 3 | Модульний моноліт: модулі `identity`, `catalog`, `listing`, `order`, `ticket`, `audit`, `notification`; Transactional Outbox і споживачі подій | [SRS-FUN-02](srs.md#srs-fun-02) – [SRS-FUN-25](srs.md#srs-fun-25) |
| Identity Provider | Keycloak | Автентифікація OIDC, ролі RBAC, TOTP для ролі SELLER, видача JWT (RS256) | [SRS-FUN-01](srs.md#srs-fun-01), [SRS-FUN-03](srs.md#srs-fun-03), [SRS-NFR-SEC-02](srs.md#srs-nfr-sec-02), [SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03) |
| PostgreSQL | PostgreSQL | БД `app`: доменні дані, таблиця outbox, append-only журнал аудиту; БД `keycloak` | [SRS-FUN-22](srs.md#srs-fun-22), [SRS-NFR-CMP-03](srs.md#srs-nfr-cmp-03), [SRS-NFR-REL-04](srs.md#srs-nfr-rel-04) |
| Redis | Redis | Розподілені блокування резервів (TTL), лічильники Token Bucket | [SRS-FUN-04](srs.md#srs-fun-04), [SRS-FUN-05](srs.md#srs-fun-05), [SRS-FUN-13](srs.md#srs-fun-13), [SRS-NFR-INT-02](srs.md#srs-nfr-int-02) |
| RabbitMQ | RabbitMQ | Черги подій модулів `audit` і `notification`, Dead Letter Queue | [SRS-FUN-21](srs.md#srs-fun-21), [SRS-NFR-REL-01](srs.md#srs-nfr-rel-01), [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02); рішення [ADR-001](adr/0001-choice-of-technology.md) |
| Prometheus | Prometheus | Збір метрик Spring Boot Actuator з інтервалом 15 с | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |
| Grafana | Grafana | Дашборди латентності p95, частки HTTP 429 і 5xx | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01) |

**Протоколи взаємодії.**

| Зв'язок | Протокол | Призначення |
|---|---|---|
| Користувач → Web SPA | HTTPS | Завантаження клієнтського застосунку |
| Web SPA → Reverse Proxy | REST / HTTPS (JSON) | Виклики API та вхід за OIDC |
| Система контролю входу → Reverse Proxy | REST / HTTPS | Перевірка підпису QR-коду |
| Reverse Proxy → Backend API | REST / HTTP | Маршрут `/api/*` у внутрішній мережі Docker |
| Reverse Proxy → Identity Provider | OIDC / HTTP | Маршрут `/auth/*` |
| Reverse Proxy → Grafana | HTTP | Маршрут `/grafana/*` (доступ для ролі ADMIN) |
| Backend API → Identity Provider | HTTP | Отримання відкритих ключів JWKS для перевірки підпису JWT |
| Backend API, Identity Provider → PostgreSQL | SQL / JDBC (TCP 5432) | Читання та запис даних |
| Backend API → Redis | RESP / TCP 6379 | Операції `SET NX PX`, лічильники Token Bucket |
| Backend API → RabbitMQ | AMQP 0-9-1 / TCP 5672 | Публікація подій з outbox і споживання подій |
| Backend API → Платіжний провайдер | REST / HTTPS | Утримання, списання, повернення коштів |
| Backend API → SMTP-сервер | SMTP / TLS (587) | Email-сповіщення |
| Prometheus → Backend API | HTTP (pull) | Збір метрик `/actuator/prometheus` |
| Grafana → Prometheus | PromQL / HTTP | Запити метрик для дашбордів |

Контейнер Backend API реалізує вимоги безпеки [SRS-FUN-02](srs.md#srs-fun-02) та [SRS-FUN-04](srs.md#srs-fun-04) на рівні фільтрів запиту (див. [діаграму рівня 3](#diagram-level3)), а асинхронна взаємодія модулів базується на рішенні [ADR-001](adr/0001-choice-of-technology.md) щодо використання RabbitMQ.

## 2.3 Компонентне моделювання та опис серверного ядра (C4 Model: рівень 3)

<a name="diagram-level3"></a>

### 2.3.1 Діаграма рівня 3 (Component): Backend API, модуль `order`

Для декомпозиції обрано модуль `order` контейнера [Backend API](#diagram-level2): він містить логіку резервування в умовах конкурентного доступу, скінченний автомат станів замовлення та публікацію подій через Transactional Outbox.

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TB
    proxy["<b>Reverse Proxy</b><br/>[Container: Nginx]"]

    subgraph apiB["Backend API: модуль order"]
        subgraph inbound["Inbound"]
            rl["<b>RateLimitFilter</b><br/>[Component: Servlet Filter, Bucket4j]<br/>Token Bucket за IP та обліковим записом"]
            sec["<b>SecurityFilterChain</b><br/>[Component: Spring Security,<br/>OAuth2 Resource Server]<br/>Верифікація JWT, RBAC"]
            ctrl["<b>OrderController</b><br/>[Component: @RestController]<br/>Резервування, оплата, скасування"]
            val["<b>DTO Validation</b><br/>[Component: Jakarta Bean Validation]<br/>Валідація вхідних DTO"]
            err["<b>GlobalExceptionHandler</b><br/>[Component: @RestControllerAdvice]<br/>Problem Details (RFC 9457)"]
        end
        subgraph core["Core"]
            rsv["<b>ReservationService</b><br/>[Component: @Service]<br/>Резервування, квота, звільнення резерву"]
            ord["<b>OrderService</b><br/>[Component: @Service]<br/>Оплата, переходи станів, видача квитка"]
            dom["<b>Order Domain</b><br/>[Component: OrderStateMachine, QuotaPolicy]<br/>Дозволені переходи станів, квота"]
            job["<b>ReservationExpiryJob</b><br/>[Component: @Scheduled]<br/>Звільнення прострочених резервів"]
            ticket["<b>PurchaseCertificateService</b><br/>[Component: модуль ticket, JCA ECDSA]<br/>Підтвердження покупки, доступ до файлу квитка"]
            payout["<b>PayoutJob</b><br/>[Component: @Scheduled]<br/>Виплата продавцю після payoutDueAt"]
            recon["<b>PaymentReconciliationJob</b><br/>[Component: @Scheduled]<br/>Звірка операцій з невідомим результатом"]
        end
        subgraph outbound["Outbound"]
            lock["<b>RedisReservationLockAdapter</b><br/>[Component: Spring Data Redis]<br/>Реалізує ReservationLockPort"]
            repo["<b>OrderRepository</b><br/>[Component: Spring Data JPA]<br/>Оптимістичне блокування @Version"]
            outbox["<b>OutboxWriter</b><br/>[Component: Spring Data JPA]<br/>Реалізує DomainEventPublisher"]
            relay["<b>OutboxRelay</b><br/>[Component: @Scheduled, Spring AMQP]<br/>Публікація подій з outbox"]
            payc["<b>PaymentGatewayClient</b><br/>[Component: Spring RestClient]<br/>Реалізує PaymentGatewayPort"]
            obs["<b>Observability</b><br/>[Component: Micrometer, Logback JSON]<br/>Метрики, логи з correlation ID"]
        end
    end

    db[("<b>PostgreSQL</b><br/>[Container]")]
    redis[("<b>Redis</b><br/>[Container]")]
    mq[["<b>RabbitMQ</b><br/>[Container]"]]
    pay["<b>Платіжний провайдер (заглушка)</b><br/>[System_Ext]"]
    prom["<b>Prometheus</b><br/>[Container]"]

    proxy -- "HTTP-запит<br/>[REST / HTTP]" --> rl
    rl -- "Servlet Filter Chain" --> sec
    sec -- "Автентифікований запит<br/>[Spring MVC dispatch]" --> ctrl
    ctrl -- "@Valid" --> val
    ctrl -. "Винятки<br/>[@ExceptionHandler]" .-> err
    ctrl -- "Резервування<br/>[інтерфейс, DI]" --> rsv
    ctrl -- "Оплата, скасування<br/>[інтерфейс, DI]" --> ord
    job -- "Звільнення резервів<br/>[інтерфейс, DI]" --> rsv
    rsv -- "Перевірка квоти" --> dom
    ord -- "Перехід стану" --> dom
    ord -- "Підтвердження покупки<br/>[PurchaseCertificateApi, DI]" --> ticket
    payout -- "Виплата, перехід у COMPLETED<br/>[PaymentGatewayPort, DI]" --> payc
    recon -- "Повторний charge / refund<br/>[PaymentGatewayPort, DI]" --> payc
    rsv -- "Блокування оголошення<br/>[ReservationLockPort, DI]" --> lock
    rsv -- "Збереження резерву<br/>[OrderRepository, DI]" --> repo
    ord -- "Збереження замовлення<br/>[OrderRepository, DI]" --> repo
    ord -- "Подія зміни стану<br/>[DomainEventPublisher, DI]" --> outbox
    ord -- "Утримання, списання коштів<br/>[PaymentGatewayPort, DI]" --> payc
    lock -- "SET NX PX, DEL<br/>[RESP / TCP 6379]" --> redis
    repo -- "SQL<br/>[JDBC / TCP 5432]" --> db
    outbox -- "INSERT outbox<br/>[JDBC / TCP 5432]" --> db
    relay -- "Вибірка непублікованих подій<br/>[JDBC / TCP 5432]" --> db
    relay -- "Публікація подій<br/>[AMQP 0-9-1 / TCP 5672]" --> mq
    payc -- "Платіжне API<br/>[REST / HTTPS]" --> pay
    prom -- "/actuator/prometheus<br/>[HTTP, pull]" --> obs

    classDef person fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000
    classDef system fill:#ffffff,stroke:#000000,stroke-width:2px,color:#000000
    classDef container fill:#ffffff,stroke:#000000,stroke-width:1px,color:#000000
    classDef ext fill:#ffffff,stroke:#000000,stroke-width:1px,stroke-dasharray:5 5,color:#000000
    class rl,sec,ctrl,val,err,rsv,ord,dom,job,ticket,payout,recon,lock,repo,outbox,relay,payc,obs container
    class proxy,db,redis,mq,prom container
    class pay ext
    style apiB fill:#ffffff,stroke:#000000,stroke-dasharray:6 4,color:#000000
    style inbound fill:#ffffff,stroke:#666666,color:#000000
    style core fill:#ffffff,stroke:#666666,color:#000000
    style outbound fill:#ffffff,stroke:#666666,color:#000000
```

![Діаграма рівня 3 (Component), модуль order](images/diagrams/c4-l3-components.png)

### 2.3.2 Опис компонентів

**Вхідний шар (Inbound).**

| Компонент | Технологія | Роль | Трасування |
|---|---|---|---|
| RateLimitFilter | Servlet Filter, Bucket4j (Redis) | Обмеження частоти запитів за IP-адресою та обліковим записом; повертає HTTP 429 з Retry-After до виконання бізнес-логіки | [SRS-FUN-04](srs.md#srs-fun-04), [SRS-FUN-05](srs.md#srs-fun-05), [SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05), [SRS-NFR-SEC-06](srs.md#srs-nfr-sec-06) |
| SecurityFilterChain | Spring Security, OAuth2 Resource Server | Перевірка підпису та строку дії JWT за ключами JWKS, перевірка ролей | [SRS-FUN-02](srs.md#srs-fun-02), [SRS-NFR-SEC-02](srs.md#srs-nfr-sec-02) |
| OrderController | Spring MVC `@RestController` | Приймає REST-запити, перетворює DTO на команди, делегує сервісам; не має прямого доступу до репозиторіїв | [SRS-FUN-13](srs.md#srs-fun-13), [SRS-FUN-16](srs.md#srs-fun-16) |
| DTO Validation | Jakarta Bean Validation | Валідація вхідних DTO анотацією `@Valid` до виклику сервісів | [SRS-NFR-SEC-10](srs.md#srs-nfr-sec-10) |
| GlobalExceptionHandler | `@RestControllerAdvice` | Перетворює доменні винятки на відповіді Problem Details (RFC 9457): 409 — конфлікт резерву, 422 — перевищення квоти, 403 — відмова в доступі | [SRS-FUN-10](srs.md#srs-fun-10), [SRS-FUN-14](srs.md#srs-fun-14) |

**Шар бізнес-логіки (Core).**

| Компонент | Технологія | Роль | Трасування |
|---|---|---|---|
| ReservationService | Spring `@Service` | Перевіряє квоту, встановлює блокування через `ReservationLockPort`, створює резерв | [SRS-FUN-13](srs.md#srs-fun-13), [SRS-FUN-14](srs.md#srs-fun-14), [SRS-NFR-INT-01](srs.md#srs-nfr-int-01) |
| OrderService | Spring `@Service` | Керує оплатою через `PaymentGatewayPort`, переходами станів і видачею підтвердження покупки; публікує події через `DomainEventPublisher` | [SRS-FUN-16](srs.md#srs-fun-16), [SRS-FUN-17](srs.md#srs-fun-17), [SRS-FUN-21](srs.md#srs-fun-21) |
| Order Domain | `OrderStateMachine`, `QuotaPolicy` | Доменні правила без залежностей від фреймворку: дозволені переходи станів, квота на подію | [SRS-FUN-16](srs.md#srs-fun-16), [SRS-NFR-SEC-07](srs.md#srs-nfr-sec-07) |
| ReservationExpiryJob | Spring `@Scheduled` | Щохвилинно звільняє резерви з вичерпаним TTL | [SRS-FUN-15](srs.md#srs-fun-15), [SRS-NFR-INT-02](srs.md#srs-nfr-int-02) |
| PurchaseCertificateService | Модуль `ticket`, Java Cryptography Architecture | Формує підтвердження покупки з підписом ECDSA, відкликає підтвердження попереднього власника, надає розшифрований файл квитка власнику оплаченого замовлення; викликається через інтерфейс `PurchaseCertificateApi` | [SRS-FUN-18](srs.md#srs-fun-18), [SRS-FUN-19](srs.md#srs-fun-19), [SRS-NFR-SEC-09](srs.md#srs-nfr-sec-09) |
| PayoutJob | Spring `@Scheduled` | Кожні 5 хв виплачує кошти продавцям за замовленнями, строк виплати яких настав і для яких немає відкритого звернення (алгоритм 2.3.6) | [SRS-FUN-17](srs.md#srs-fun-17), [SRS-FUN-26](srs.md#srs-fun-26) |
| PaymentReconciliationJob | Spring `@Scheduled` | Кожні 30 с повторно запитує результат операцій оплати з невідомим результатом за тим самим ключем ідемпотентності та ініціює повернення коштів за операціями CHARGED без оплаченого замовлення ([UC-01, EF-01A, EF-01B](#uc-01)) | [SRS-FUN-17](srs.md#srs-fun-17), [SRS-NFR-REL-02](srs.md#srs-nfr-rel-02) |

**Шар інфраструктури (Outbound).**

| Компонент | Технологія | Роль | Трасування |
|---|---|---|---|
| RedisReservationLockAdapter | Spring Data Redis | Реалізує `ReservationLockPort`: атомарна операція `SET NX PX` з TTL | [SRS-FUN-13](srs.md#srs-fun-13), [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03) |
| OrderRepository | Spring Data JPA | Збереження замовлень з оптимістичним блокуванням (`@Version`) — другий рівень захисту від подвійного продажу | [SRS-NFR-INT-01](srs.md#srs-nfr-int-01), [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03) |
| OutboxWriter | Spring Data JPA | Реалізує `DomainEventPublisher`: записує подію в таблицю outbox у транзакції зміни стану | [SRS-FUN-21](srs.md#srs-fun-21) |
| OutboxRelay | Spring `@Scheduled`, Spring AMQP | Вибирає непубліковані події з outbox і публікує їх у RabbitMQ з інтервалом ≤ 1 с | [SRS-NFR-REL-01](srs.md#srs-nfr-rel-01); рішення [ADR-001](adr/0001-choice-of-technology.md) |
| PaymentGatewayClient | Spring RestClient | Реалізує `PaymentGatewayPort` для платіжного провайдера (заглушки) | [SRS-FUN-17](srs.md#srs-fun-17), [SRS-NFR-CMP-02](srs.md#srs-nfr-cmp-02) |
| Observability | Micrometer, Logback (JSON) | Метрики для Prometheus, структуровані логи з correlation ID | [SRS-NFR-OBS-01](srs.md#srs-nfr-obs-01), [SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02) |

**Принципи взаємодії компонентів.** Залежності спрямовані від вхідного шару до доменного ядра: сервіси бізнес-логіки залежать від інтерфейсів (`ReservationLockPort`, `PaymentGatewayPort`, `DomainEventPublisher`, `PurchaseCertificateApi`), а їхні реалізації впроваджуються контейнером Spring через Dependency Injection (принцип інверсії залежностей). Контролер не має прямого доступу до репозиторіїв. Подія зміни стану записується в outbox у тій самій транзакції, що й замовлення, тому відсутній подвійний запис (dual write) у БД і брокер.

### 2.3.3 Взаємодія рівнів серверного ядра

Запит до Backend API проходить три рівні, кожен з яких має власну відповідальність і не звертається до рівнів, розташованих вище.

**Inbound Layer (вхідний рівень).** Nginx термінує TLS і передає запит у внутрішню мережу Docker. Ланцюжок фільтрів Servlet виконується до виклику контролера в такому порядку:

1. `CorrelationIdFilter` присвоює запиту ідентифікатор кореляції (заголовок `X-Correlation-Id`, MDC Logback).
2. `RateLimitFilter` перевіряє Token Bucket за IP-адресою і обліковим записом ([алгоритм 2.3.5](#algorithm-rate-limit)); при перевищенні повертає HTTP 429 до автентифікації, тому перебір токенів також обмежений.
3. `SecurityFilterChain` (Spring Security OAuth2 Resource Server) перевіряє підпис JWT за ключами JWKS Keycloak, строк дії (`exp`), видавця (`iss`) і аудиторію (`aud`), перетворює `realm_access.roles` на `GrantedAuthority`.
4. Контролер (`@RestController`) приймає лише DTO (Java `record`) з анотаціями Jakarta Bean Validation; доменні сутності JPA в контролери не передаються. Анотація `@PreAuthorize` перевіряє роль на рівні методу.
5. `GlobalExceptionHandler` перетворює доменні винятки на відповіді Problem Details (RFC 9457) без стеку викликів і внутрішніх повідомлень.

**Core Layer (рівень бізнес-логіки).** Сервіси (`ReservationService`, `OrderService`, `ListingService`) отримують ідентифікатор користувача лише з об'єкта автентифікації, а не з тіла запиту. Кожна операція над замовленням чи оголошенням починається з перевірки власника (`order.buyerId = currentUser.id`). Доменна модель (`OrderStateMachine`, `QuotaPolicy`, `PricePolicy`) не залежить від Spring і JPA і тестується модульними тестами без контексту застосунку. Межа транзакції (`@Transactional`) встановлюється на методі сервісу: зміна стану і запис у `outbox_event` фіксуються разом.

**Outbound Layer (рівень інфраструктури).** Адаптери реалізують порти Core Layer: `OrderRepository` і `ListingRepository` (Spring Data JPA, параметризовані запити), `RedisReservationLockAdapter` (Spring Data Redis), `PaymentGatewayClient` (Spring RestClient з Resilience4j), `OutboxWriter` і `OutboxRelay` (Spring AMQP з підтвердженнями видавця), `TicketFileVault` (шифрування AES-256-GCM, Java Cryptography Architecture). Core Layer не імпортує класи цих бібліотек: заміна адаптера не змінює бізнес-логіку.

Алгоритми критичних вузлів (2.3.4–2.3.6) записано з такими позначеннями: `:=` — присвоювання; `=`, `≠`, `≤`, `≥` — порівняння; `AND`, `OR`, `NOT` — логічні операції; `X[i]` — i-й елемент масиву X; `|X|` — кількість елементів; `now` — поточний час сервера.

<a name="algorithm-reservation"></a>

### 2.3.4 Алгоритм резервування оголошення

**Призначення:** створення резерву з виключенням подвійного продажу ([SRS-FUN-13](srs.md#srs-fun-13), [SRS-FUN-14](srs.md#srs-fun-14), [SRS-NFR-INT-01](srs.md#srs-nfr-int-01), [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03)). Компонент: ReservationService ([діаграма рівня 3](#diagram-level3)).

**Вхідні дані:** `L_id` — ідентифікатор оголошення; `B_id` — ідентифікатор покупця з JWT; `K` — значення `Idempotency-Key`. **Параметри:** `T := 600` с; `Q := 4`.

1. `O := OrderRepo.findByIdempotencyKey(K)`. Якщо `O ≠ NULL AND O.buyerId = B_id`, повернути `O` (HTTP 201); якщо `O ≠ NULL AND O.buyerId ≠ B_id`, повернути HTTP 422.
2. `L := ListingRepo.findById(L_id)`. Якщо `L = NULL`, повернути HTTP 404; якщо `L.status ≠ ACTIVE`, повернути HTTP 409.
3. `E := L.ticket.event`. Якщо `E.startsAt ≤ now OR L.ticket.sellerId = B_id`, повернути HTTP 422.
4. `n := OrderRepo.countActive(B_id, E.id)`, де активні стани: CREATED, PAID, DISPUTED, COMPLETED. Якщо `n ≥ Q`, повернути HTTP 422.
5. `O_id := UUID()`; `lockOk := FALSE`; `redisUp := TRUE`.
6. `lockOk := Redis.SET(lock:listing:L_id, O_id, NX, PX := T · 1000)`; при помилці з'єднання (тайм-аут 50 мс) `redisUp := FALSE`.
7. Якщо `redisUp = TRUE AND lockOk = FALSE`, повернути HTTP 409.
8. `BEGIN`; `r := UPDATE listing SET status := RESERVED, version := version + 1 WHERE id = L_id AND version = L.version`.
9. Якщо `r = 0`: `ROLLBACK`; якщо `lockOk = TRUE`, `Redis.DEL(lock:listing:L_id)`; повернути HTTP 409.
10. `INSERT orders(id := O_id, status := CREATED, reservedUntil := now + T, eventId := E.id, idempotencyKey := K, amount := L.price)`; `INSERT outbox_event(OrderCreated)`; `COMMIT`.
11. Якщо `COMMIT` завершився помилкою: `ROLLBACK`; якщо `lockOk = TRUE`, `Redis.DEL(lock:listing:L_id)`; повернути HTTP 503. Інакше повернути `O` (HTTP 201).

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TD
    S([Початок]) --> I[/"Ввід: L_id, B_id, K; T := 600 с; Q := 4"/]
    I --> P1["O := OrderRepo.findByIdempotencyKey(K)"]
    P1 --> D1{"O ≠ NULL"}
    D1 -- Ні --> P2["L := ListingRepo.findById(L_id)"]
    D1 -- Так --> D1a{"O.buyerId = B_id"}
    D1a -- Так --> R0[/"Вивід: O, HTTP 201"/] --> X0(("1"))
    D1a -- Ні --> E0[/"Вивід: HTTP 422 (повторне використання K)"/] --> X1(("1"))
    P2 --> D2n{"L = NULL"}
    D2n -- Ні --> D2{"L.status ≠ ACTIVE"}
    D2n -- Так --> E1n[/"Вивід: HTTP 404"/] --> X2(("1"))
    D2 -- Ні --> P3["E := L.ticket.event"]
    D2 -- Так --> E1[/"Вивід: HTTP 409"/] --> X3(("1"))
    P3 --> D3{"E.startsAt ≤ now OR L.ticket.sellerId = B_id"}
    D3 -- Ні --> P4["n := OrderRepo.countActive(B_id, E.id)"]
    D3 -- Так --> E2[/"Вивід: HTTP 422"/] --> X4(("1"))
    P4 --> D4{"n ≥ Q"}
    D4 -- Ні --> P5["O_id := UUID(); lockOk := FALSE; redisUp := TRUE"]
    D4 -- Так --> E3[/"Вивід: HTTP 422 (квота)"/] --> X5(("1"))
    P5 --> P6["lockOk := Redis.SET(lock:listing:L_id, O_id, NX, PX := T·1000); при помилці redisUp := FALSE"]
    P6 --> D5{"redisUp = TRUE AND lockOk = FALSE"}
    D5 -- Ні --> P7["BEGIN; r := UPDATE listing SET status := RESERVED, version := version + 1 WHERE id = L_id AND version = L.version"]
    D5 -- Так --> E4[/"Вивід: HTTP 409"/] --> X6(("1"))
    P7 --> D6{"r = 0"}
    D6 -- Ні --> P9["INSERT orders(id := O_id, status := CREATED, reservedUntil := now + T, eventId := E.id, idempotencyKey := K); INSERT outbox(OrderCreated)"]
    D6 -- Так --> P8["ROLLBACK; IF lockOk = TRUE THEN Redis.DEL(lock:listing:L_id)"] --> E5[/"Вивід: HTTP 409"/] --> X7(("1"))
    P9 --> D7{"COMMIT = OK"}
    D7 -- Так --> R1[/"Вивід: O, HTTP 201"/]
    D7 -- Ні --> P10["ROLLBACK; IF lockOk = TRUE THEN Redis.DEL(lock:listing:L_id)"] --> E6[/"Вивід: HTTP 503"/] --> X8(("1"))
    R1 --> F([Кінець])
    Y(("1")) --> F
```

![Блок-схема алгоритму резервування](images/diagrams/alg-reserve.png)

**Обробка виняткових ситуацій:**

- **Недоступність Redis:** крок 6 не блокує резервування; цілісність забезпечують оптимістичне блокування (крок 8) і частковий унікальний індекс `ux_orders_active_listing`.
- **Паралельні запити з однаковим `K`:** друга вставка порушує `UNIQUE(idempotency_key)`; помилка перехоплюється, виконується повторне читання за кроком 1.
- **Збій після встановлення блокування:** блокування видаляється на кроках 9 і 11; у разі аварійного завершення процесу воно зникає після TTL.
- **Незавершена оплата:** резерв звільняє ReservationExpiryJob після `reservedUntil` ([SRS-FUN-15](srs.md#srs-fun-15)).

<a name="algorithm-rate-limit"></a>

### 2.3.5 Алгоритм обмеження частоти запитів і блокування облікового запису

**Призначення:** протидія автоматизованому трафіку ([SRS-FUN-04](srs.md#srs-fun-04) – [SRS-FUN-06](srs.md#srs-fun-06), [SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05) – [SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)). Компонент: RateLimitFilter.

**Вхідні дані:** `ip` — IP-адреса клієнта (з заголовка `X-Forwarded-For`, встановленого Nginx); `u` — ідентифікатор користувача або NULL; `c` — клас ендпоінта (GENERAL, RESERVE). **Параметри:** `C[1] := 40`, `R[1] := 20` с⁻¹; `C[2] := 5`, `R[2] := 5/60` с⁻¹; `V_max := 3`; `W := 600` с; `B := 900` с.

1. `t := Redis.TIME()` (єдиний годинник для всіх екземплярів).
2. Якщо `u ≠ NULL AND User[u].blockedUntil > t`, повернути HTTP 403.
3. `K[1] := rl:ip:ip`; `m := 1`. Якщо `c = RESERVE AND u ≠ NULL`, то `K[2] := rl:res:u`; `m := 2`.
4. Для `j := 1, …, m`:
   1. Якщо Redis недоступний, використати локальний bucket екземпляра і `rl_fallback_total := rl_fallback_total + 1`.
   2. `(tok[j], last[j]) := Redis.GET(K[j])`; якщо значення відсутнє, `tok[j] := C[j]`, `last[j] := t`.
   3. `tok[j] := MIN(C[j], tok[j] + (t − last[j]) · R[j])`; `last[j] := t`.
   4. Якщо `tok[j] < 1`: `retry := CEIL((1 − tok[j]) / R[j])`; якщо `j = 2`, `v := Redis.INCR(viol:u)`, якщо `v = 1`, `Redis.EXPIRE(viol:u, W)`; якщо `v ≥ V_max`, `User[u].status := BLOCKED`, `User[u].blockedUntil := t + B`, `INSERT audit_log(ACCOUNT_BLOCKED)`; повернути HTTP 429 з `Retry-After := retry`.
   5. Інакше `tok[j] := tok[j] − 1` і атомарно зберегти `(tok[j], last[j])` (Lua-скрипт Bucket4j).
5. Передати запит у SecurityFilterChain.

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TD
    S([Початок]) --> I[/"Ввід: ip, u, c; t := Redis.TIME()"/]
    I --> D0{"u ≠ NULL AND User[u].blockedUntil > t"}
    D0 -- Ні --> P1["K[1] := rl:ip:ip; C[1] := 40; R[1] := 20 с⁻¹; m := 1"]
    D0 -- Так --> E0[/"Вивід: HTTP 403"/] --> X0(("1"))
    P1 --> D1{"c = RESERVE AND u ≠ NULL"}
    D1 -- Ні --> P3["j := 1"]
    D1 -- Так --> P2["K[2] := rl:res:u; C[2] := 5; R[2] := 5/60 с⁻¹; m := 2"]
    P2 --> P3
    P3 --> D2{"j ≤ m"}
    D2 -- Так --> D3{"Redis доступний"}
    D2 -- Ні --> OK[/"Вивід: передача запиту в SecurityFilterChain"/] --> X1(("1"))
    D3 -- Так --> P5["(tok[j], last[j]) := Redis.GET(K[j]); IF NULL THEN tok[j] := C[j], last[j] := t"]
    D3 -- Ні --> P4["Використати локальний bucket екземпляра; rl_fallback_total := rl_fallback_total + 1"]
    P5 --> P6["tok[j] := MIN(C[j], tok[j] + (t − last[j]) · R[j]); last[j] := t"]
    P4 --> P6
    P6 --> D4{"tok[j] < 1"}
    D4 -- Так --> P8["retry := CEIL((1 − tok[j]) / R[j])"]
    D4 -- Ні --> P7["tok[j] := tok[j] − 1; зберегти (tok[j], last[j]) у Redis атомарно (Lua) або в локальному bucket; j := j + 1"]
    P7 --> D2
    P8 --> D5{"j = 2"}
    D5 -- Так --> P9["v := Redis.INCR(viol:u); IF v = 1 THEN Redis.EXPIRE(viol:u, 600)"]
    D5 -- Ні --> E1[/"Вивід: HTTP 429, Retry-After := retry"/]
    P9 --> D6{"v ≥ 3"}
    D6 -- Так --> P10["User[u].status := BLOCKED; User[u].blockedUntil := t + 900 с; INSERT audit_log(ACCOUNT_BLOCKED)"]
    D6 -- Ні --> E1
    P10 --> E1
    E1 --> F([Кінець])
    Y(("1")) --> F
```

![Блок-схема алгоритму обмеження частоти запитів](images/diagrams/alg-rate-limit.png)

**Обробка виняткових ситуацій:**

- **Недоступність Redis:** застосовуються локальні bucket'и кожного екземпляра з тими самими параметрами (fail-open з обмеженням); подія фіксується метрикою для Grafana.
- **Гонка паралельних запитів:** зчитування, поповнення і списання токена виконуються одним Lua-скриптом, тому два запити не можуть витратити той самий токен.
- **Розбіжність годинників екземплярів:** час береться з `Redis.TIME()`, а не з годинника екземпляра.
- **Підміна IP-адреси:** заголовок `X-Forwarded-For` приймається лише від Reverse Proxy (довірена мережа Docker).

<a name="algorithm-payout"></a>

### 2.3.6 Алгоритм виплати продавцю після завершення події

**Призначення:** розрахунок угоди за моделлю утримання коштів ([SRS-FUN-17](srs.md#srs-fun-17), [SRS-FUN-24](srs.md#srs-fun-24), [SRS-FUN-26](srs.md#srs-fun-26)). Компонент: PayoutJob.

**Параметри:** `Δ := 300` с — період запуску; `N := 100` — розмір пакета; `A_max := 5` — максимальна кількість спроб; тайм-аут виклику провайдера — 2 с.

1. `t := now`. Якщо CircuitBreaker платіжного провайдера в стані OPEN, завершити запуск.
2. `P := SELECT payout p JOIN orders o WHERE o.status = PAID AND o.payoutDueAt ≤ t AND p.status IN (PENDING, FAILED) AND p.nextAttemptAt ≤ t AND NOT EXISTS (dispute d WHERE d.orderId = o.id AND d.status = OPEN) ORDER BY o.payoutDueAt LIMIT N FOR UPDATE SKIP LOCKED`.
3. Якщо `|P| = 0`, завершити запуск. Інакше `i := 1`.
4. Поки `i ≤ |P|`:
   1. `res := Gateway.payout(P[i].orderId, P[i].amount, idempotencyKey := P[i].orderId)`.
   2. Якщо `res.status = SENT`: `P[i].status := SENT`; `Order[P[i].orderId].status := COMPLETED`; `INSERT outbox_event(OrderCompleted)`; `COMMIT`.
   3. Інакше `P[i].attempts := P[i].attempts + 1`; якщо `P[i].attempts ≥ A_max`, `P[i].status := FAILED`, `P[i].nextAttemptAt := NULL`, `INSERT audit_log(PAYOUT_FAILED)`; інакше `P[i].status := FAILED`, `P[i].nextAttemptAt := t + 2^P[i].attempts · 60` с.
   4. `i := i + 1`.

```mermaid
%%{init: {"flowchart": {"curve": "step"}}}%%
flowchart TD
    S([Початок: запуск кожні Δ := 300 с]) --> I[/"Ввід: t := now; N := 100; A_max := 5"/]
    I --> D0{"CircuitBreaker(Gateway) = OPEN"}
    D0 -- Ні --> P1["P := SELECT payout p JOIN orders o WHERE o.status = PAID AND o.payoutDueAt ≤ t AND p.status IN (PENDING, FAILED) AND p.nextAttemptAt ≤ t AND NOT EXISTS (OPEN dispute) LIMIT N FOR UPDATE SKIP LOCKED"]
    D0 -- Так --> X0(("1"))
    P1 --> D1{"|P| = 0"}
    D1 -- Ні --> P2["i := 1"]
    D1 -- Так --> X1(("1"))
    P2 --> D2{"i ≤ |P|"}
    D2 -- Так --> P3["res := Gateway.payout(P[i].orderId, P[i].amount, idempotencyKey := P[i].orderId), timeout := 2 с"]
    D2 -- Ні --> X2(("1"))
    P3 --> D3{"res.status = SENT"}
    D3 -- Ні --> P5["P[i].attempts := P[i].attempts + 1"]
    D3 -- Так --> P4["P[i].status := SENT; Order[P[i].orderId].status := COMPLETED; INSERT outbox(OrderCompleted); COMMIT"]
    P5 --> D4{"P[i].attempts ≥ A_max"}
    D4 -- Ні --> P7["P[i].status := FAILED; P[i].nextAttemptAt := t + 2^P[i].attempts · 60 с"]
    D4 -- Так --> P6["P[i].status := FAILED; P[i].nextAttemptAt := NULL; INSERT audit_log(PAYOUT_FAILED)"]
    P7 --> P8["i := i + 1"]
    P6 --> P8
    P4 --> P8
    P8 --> D2
    P8 ~~~ Y
    Y(("1")) --> F([Кінець])
```

![Блок-схема алгоритму відкладеної виплати](images/diagrams/alg-payout.png)

**Обробка виняткових ситуацій:**

- **Невідомий результат виклику (тайм-аут):** повторний виклик з тим самим `idempotencyKey` не створює другої виплати на боці провайдера.
- **Звернення, подане під час виплати:** рядок замовлення заблоковано `FOR UPDATE`, тому операція `createDispute` очікує завершення транзакції і після неї отримує стан COMPLETED (HTTP 409 — строк звернення минув).
- **Кілька екземплярів застосунку:** `SKIP LOCKED` виключає обробку однієї виплати двома екземплярами.
- **Тривала недоступність провайдера:** після 5 спроб виплата отримує `nextAttemptAt := NULL` і потребує дії адміністратора; запис потрапляє в журнал аудиту.

## 2.4 Контур безпеки програмного рішення (Application Security)

Контур безпеки спроєктовано за категоріями OWASP Top 10 і класифікацією OWASP Automated Threats. Для кожного механізму вказано компонент [діаграми рівня 3](#diagram-level3), що його реалізує.

### 2.4.1 Автентифікація та керування сесіями

- **Identity Provider:** Keycloak 26 (OpenID Connect). Паролі хешуються алгоритмом Argon2id (типовий алгоритм Keycloak починаючи з версії 25 у не-FIPS середовищі); політика паролів realm: довжина ≥ 12 символів, перевірка за списком скомпрометованих паролів, блокування після 5 невдалих спроб входу на 15 хв (Brute Force Detection Keycloak).
- **Потік автентифікації:** Authorization Code Flow з PKCE (S256); Implicit Flow і Resource Owner Password Credentials вимкнено ([SRS-NFR-SEC-01](srs.md#srs-nfr-sec-01)).
- **Токени:** access token — JWT з підписом RS256, строк дії 5 хв; refresh token — 30 хв з ротацією при кожному оновленні ([SRS-NFR-SEC-02](srs.md#srs-nfr-sec-02)). Web SPA зберігає токени лише в пам'яті (бібліотека `keycloak-js`), не в `localStorage`, що виключає їх викрадення через XSS зі сховища браузера.
- **Двофакторна автентифікація:** TOTP (RFC 6238) як обов'язкова дія (required action) для групи SELLER ([SRS-NFR-SEC-03](srs.md#srs-nfr-sec-03)); Backend API перевіряє claim `acr` у токені продавця перед операцією `createListing`.
- **Перевірка JWT на сервері:** SecurityFilterChain перевіряє підпис за JWKS (ключі кешуються на 10 хв), `exp`, `iss`, `aud`; токен з алгоритмом `none` або HS256 відхиляється.

### 2.4.2 Авторизація та контроль доступу до об'єктів

- **RBAC:** ролі BUYER, SELLER, ADMIN з Keycloak; `@PreAuthorize("hasRole('SELLER')")` на методах контролерів; ендпоінти `/admin/**` доступні лише ролі ADMIN ([SRS-FUN-02](srs.md#srs-fun-02)).
- **BOLA / IDOR:** доступ до замовлення, файлу квитка і підтвердження покупки перевіряється в сервісі умовою `order.buyerId = currentUser.id`; оголошення змінює лише `ticket.sellerId = currentUser.id` або ADMIN. Невідповідність повертає HTTP 404, щоб не розкривати факт існування ресурсу. Ідентифікатори — UUID, що виключає перебір послідовних номерів.
- **Mass Assignment:** контролери приймають DTO з явним переліком полів (`additionalProperties: false` у контракті); поля `status`, `buyerId`, `version`, `amount` не приймаються від клієнта і встановлюються сервером.
- **Партнери:** ключ `X-API-Key` зберігається як SHA-256 хеш у таблиці `partner`; партнер перевіряє лише підтвердження покупки для подій, де `event.partner_id` збігається з його ідентифікатором.

### 2.4.3 Валідація вхідних даних і захист від ін'єкцій

- **Синтаксична валідація:** Jakarta Bean Validation на DTO (`@NotNull`, `@Size`, `@Pattern`, `@Digits(integer = 8, fraction = 2)`); межі збігаються з обмеженнями контракту і схеми БД.
- **SQL-ін'єкції:** доступ до БД лише через Spring Data JPA і параметризовані запити JPQL; конкатенація рядків у запитах заборонена правилом SonarQube `java:S2077`.
- **Файли:** приймається лише `application/pdf` до 2 MB; тип перевіряється за сигнатурою файлу (`%PDF-`), а не лише за заголовком `Content-Type`; файл шифрується AES-256-GCM до запису в БД; ключ шифрування передається в контейнер як Docker secret.
- **XSS:** React екранує вивід за замовчуванням; API повертає `Content-Security-Policy: default-src 'self'`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` ([SRS-NFR-SEC-12](srs.md#srs-nfr-sec-12)).
- **CSRF:** не застосовується до API, оскільки автентифікація виконується заголовком `Authorization: Bearer`, а не cookie.

### 2.4.4 Захист від автоматизованих загроз і DoS

- Token Bucket за IP (20 запитів/с, ємність 40) і за обліковим записом для резервувань (5 на хвилину) ([алгоритм 2.3.5](#algorithm-rate-limit)); квота 4 квитки на подію; блокування облікового запису на 15 хв після 3 перевищень за 10 хв.
- Nginx: `client_max_body_size 64k` для JSON-маршрутів і `3m` для `POST /listings`; `limit_conn` 20 з'єднань на IP; тайм-аути `client_body_timeout 10s`.
- Пагінація з максимальним розміром сторінки 50 для всіх списків.

### 2.4.5 Захист даних і секретів

- **Канал:** TLS 1.2+ з HSTS (`max-age=31536000`) на Nginx ([SRS-NFR-SEC-04](srs.md#srs-nfr-sec-04)); внутрішній трафік — у закритій мережі Docker без публікації портів PostgreSQL, Redis, RabbitMQ назовні.
- **Дані в БД:** штрихкод — лише SHA-256 хеш; файл квитка — AES-256-GCM; дані платіжних карток не надходять у систему (передається токен платіжного методу) ([SRS-NFR-CMP-02](srs.md#srs-nfr-cmp-02)).
- **Ключі:** закритий ключ ECDSA P-256 і ключ AES передаються як Docker secrets (файли в `/run/secrets`), а не через змінні середовища і не зберігаються в Git; файл `.env` внесено до `.gitignore` ([SRS-NFR-SEC-09](srs.md#srs-nfr-sec-09), [SRS-NFR-SEC-11](srs.md#srs-nfr-sec-11)).
- **Мінімальні привілеї БД:** обліковий запис застосунку не має прав DDL і прав UPDATE/DELETE на `audit_log` ([SRS-NFR-CMP-03](srs.md#srs-nfr-cmp-03)); міграції Flyway виконуються окремим обліковим записом.

### 2.4.6 Журнал аудиту та виявлення інцидентів

До append-only таблиці `audit_log` записуються події: вхід адміністратора, блокування і розблокування облікового запису, перевищення лімітів, зміна стану замовлення, створення та розгляд звернення, невдала виплата, відмова в доступі до чужого ресурсу (HTTP 404 після перевірки власника). Логи застосунку у форматі JSON містять `correlationId` і не містять токенів, паролів і значень штрихкодів ([SRS-NFR-OBS-02](srs.md#srs-nfr-obs-02)). Grafana відображає частку відповідей 401, 403, 404 і 429; різке зростання частки є ознакою атаки перебором.

### 2.4.7 Безпека ланцюжка постачання (CI/CD)

У конвеєрі GitHub Actions для кожного Pull Request виконуються: SonarQube (SAST), OWASP Dependency-Check (SCA), Trivy (сканування Docker-образу і секретів у репозиторії), OWASP ZAP baseline (DAST) на тестовому розгортанні. Наявність вразливості рівня Critical або High блокує злиття ([SRS-NFR-SEC-10](srs.md#srs-nfr-sec-10)). Базові образи фіксуються за digest; Dependabot оновлює залежності.

<a name="api-contracts"></a>

## 2.5 Специфікація міжсервісних контрактів та топологія API-маршрутів

Контракти спроєктовано за підходом API-First Design у форматі OpenAPI 3.0.3. Деталізовану специфікацію ендпоінтів зафіксовано у файлі [openapi.yaml](./api/openapi.yaml); файл пройшов валідацію `openapi-spec-validator` і придатний для генерації серверних стабів Spring (`openapi-generator`, генератор `spring`) та клієнтського SDK TypeScript для Web SPA.

### 2.5.1 Інтерфейси між контейнерами

| Інтерфейс | Споживач → Постачальник | Протокол | Автентифікація |
|---|---|---|---|
| Public Catalog API (`/events`, `/events/{eventId}/listings`) | Web SPA → Backend API | REST / HTTPS, JSON | Не потрібна; обмеження частоти за IP |
| Seller API (`/listings`) | Web SPA → Backend API | REST / HTTPS, `multipart/form-data` | JWT Bearer, роль SELLER, TOTP |
| Buyer API (`/reservations`, `/orders/...`) | Web SPA → Backend API | REST / HTTPS, JSON | JWT Bearer, роль BUYER; перевірка власника замовлення |
| Admin API (`/admin/...`) | Web SPA → Backend API | REST / HTTPS, JSON | JWT Bearer, роль ADMIN |
| Partner Verification API (`/certificates/verifications`) | Система контролю входу → Backend API | REST / HTTPS, JSON | Ключ `X-API-Key` організатора-партнера |

### 2.5.2 Ключові рішення контракту

- **Безпека:** схема `bearerAuth` (JWT, RS256, Keycloak) застосована глобально; публічні операції каталогу явно мають `security: []`; для організаторів визначено окрему схему `partnerApiKey`.
- **Помилки:** усі відповіді 4xx/5xx мають тип `application/problem+json` (RFC 9457) з полем `correlationId` і масивом `errors` для помилок валідації полів. Задокументовано коди 400, 401, 402, 403, 404, 409, 413, 422, 429 (із заголовком `Retry-After`), 503.
- **Ідемпотентність:** операції `POST /reservations` і `POST /orders/{orderId}/payment` вимагають заголовок `Idempotency-Key` (UUID), який зберігається в `orders.idempotency_key` і передається платіжному провайдеру.
- **Гроші:** суми передаються рядком за шаблоном `^\d{1,8}\.\d{2}$`, що відповідає типу `NUMERIC(10,2)` у БД і виключає похибки чисел з плаваючою комою.
- **Стани:** переходи замовлення виражено підресурсами (`/payment`, `/cancellation`, `/disputes`), а не довільним оновленням поля `status`, що відповідає автомату станів [SRS-FUN-16](srs.md#srs-fun-16).
- **Захист від IDOR:** запит до замовлення іншого користувача повертає 404 (а не 403), щоб не розкривати факт існування ресурсу.
- **Пагінація:** параметри `page` (≥ 0) і `size` (1–50) для всіх списків.

### 2.5.3 Перелік операцій

| operationId | Метод і шлях | Успішна відповідь | Вимоги |
|---|---|---|---|
| listEvents | `GET /events` | 200 EventPage | [SRS-FUN-08](srs.md#srs-fun-08) |
| listEventListings | `GET /events/{eventId}/listings` | 200 ListingPage | [SRS-FUN-08](srs.md#srs-fun-08) |
| createListing | `POST /listings` | 201 Listing | [SRS-FUN-09](srs.md#srs-fun-09) – [SRS-FUN-11](srs.md#srs-fun-11) |
| deactivateListing | `DELETE /listings/{listingId}` | 204 | [SRS-FUN-12](srs.md#srs-fun-12) |
| createReservation | `POST /reservations` | 201 Order | [SRS-FUN-13](srs.md#srs-fun-13), [SRS-FUN-14](srs.md#srs-fun-14) |
| getOrder | `GET /orders/{orderId}` | 200 Order | [SRS-FUN-16](srs.md#srs-fun-16) |
| payOrder | `POST /orders/{orderId}/payment` | 200 Order | [SRS-FUN-17](srs.md#srs-fun-17) |
| cancelOrder | `POST /orders/{orderId}/cancellation` | 200 Order | [SRS-FUN-16](srs.md#srs-fun-16) |
| downloadTicketFile | `GET /orders/{orderId}/ticket-file` | 200 application/pdf | [SRS-FUN-18](srs.md#srs-fun-18) |
| getPurchaseCertificate | `GET /orders/{orderId}/certificate` | 200 PurchaseCertificate | [SRS-FUN-19](srs.md#srs-fun-19) |
| createDispute | `POST /orders/{orderId}/disputes` | 201 Dispute | [SRS-FUN-24](srs.md#srs-fun-24) |
| verifyCertificate | `POST /certificates/verifications` | 200 VerificationResult | [SRS-FUN-20](srs.md#srs-fun-20) |
| resolveDispute | `PATCH /admin/disputes/{disputeId}` | 200 Dispute | [SRS-FUN-26](srs.md#srs-fun-26) |
| unblockUser | `POST /admin/users/{userId}/unblock` | 204 | [SRS-FUN-07](srs.md#srs-fun-07) |
| anonymizeAccount | `DELETE /me` | 202 | [SRS-FUN-25](srs.md#srs-fun-25) |

<a name="api-topology"></a>

### 2.5.4 Карта інтерфейсних маршрутів системи

Базовий шлях: `https://tickets.example.com/api/v1`. Маршрути відповідають файлу [openapi.yaml](./api/openapi.yaml) один до одного.

**Таблиця 2.1 – Карта інтерфейсних маршрутів**

| ID маршруту | Метод | Шлях (URI) | Вхідні параметри / Payload | Призначення | Контейнер-обробник | Доступ |
|---|---|---|---|---|---|---|
| API-REQ-01 | GET | `/events` | query: `city` (string ≤ 100), `from`, `to` (date-time), `page` (int ≥ 0), `size` (int 1–50) | Каталог подій | Backend API, модуль `catalog` | Публічний |
| API-REQ-02 | GET | `/events/{eventId}/listings` | path: `eventId` (uuid); query: `page`, `size`, `sort` (enum) | Активні оголошення події | Backend API, `catalog` | Публічний |
| API-REQ-03 | POST | `/listings` | `multipart/form-data`: `eventId` (uuid), `section`, `row`, `seat` (string ≤ 20/10/10), `faceValue`, `price` (decimal string), `currency` (ISO 4217), `barcode` (string 6–128), `ticketFile` (PDF ≤ 2 MB) | Розміщення квитка | Backend API, `listing` | SELLER + TOTP |
| API-REQ-04 | DELETE | `/listings/{listingId}` | path: `listingId` (uuid) | Деактивація оголошення | Backend API, `listing` | Власник SELLER, ADMIN |
| API-REQ-05 | POST | `/reservations` | header: `Idempotency-Key` (uuid); JSON: `listingId` (uuid) | Резервування | Backend API, `order` | BUYER |
| API-REQ-06 | GET | `/orders/{orderId}` | path: `orderId` (uuid) | Стан замовлення | Backend API, `order` | Власник BUYER |
| API-REQ-07 | POST | `/orders/{orderId}/payment` | path: `orderId`; header: `Idempotency-Key`; JSON: `paymentMethodToken` (string 8–128) | Оплата | Backend API, `order` → Платіжний провайдер | Власник BUYER |
| API-REQ-08 | POST | `/orders/{orderId}/cancellation` | path: `orderId` (uuid) | Скасування резерву | Backend API, `order` | Власник BUYER |
| API-REQ-09 | GET | `/orders/{orderId}/ticket-file` | path: `orderId` (uuid) | Файл квитка (PDF) | Backend API, `ticket` | Власник BUYER, стан PAID/COMPLETED |
| API-REQ-10 | GET | `/orders/{orderId}/certificate` | path: `orderId` (uuid) | Підтвердження покупки | Backend API, `ticket` | Власник BUYER |
| API-REQ-11 | POST | `/orders/{orderId}/disputes` | path: `orderId`; JSON: `reason` (enum), `description` (string ≤ 2000) | Звернення | Backend API, `order` → `notification` | Власник BUYER, до `payoutDueAt` |
| API-REQ-12 | POST | `/certificates/verifications` | header: `X-API-Key`; JSON: `qrPayload` (≤ 1024), `signature` (≤ 256) | Перевірка підтвердження | Backend API, `ticket` | Організатор-партнер |
| API-REQ-13 | PATCH | `/admin/disputes/{disputeId}` | path: `disputeId` (uuid); JSON: `resolution` (enum) | Результат розгляду звернення | Backend API, `order` | ADMIN |
| API-REQ-14 | POST | `/admin/users/{userId}/unblock` | path: `userId` (uuid) | Розблокування облікового запису | Backend API, `identity` | ADMIN |
| API-REQ-15 | DELETE | `/me` | — | Знеособлення персональних даних | Backend API, `identity` | Автентифікований користувач |

Службові маршрути, що не входять до публічного API: `/auth/*` (Nginx → Keycloak, OIDC), `/actuator/prometheus` (доступний лише з внутрішньої мережі Docker для Prometheus; Nginx повертає 404 на зовнішні запити до `/actuator/*`).

### 2.5.5 Мережеві обмеження

| Обмеження | Значення | Де реалізовано |
|---|---|---|
| Max Body Size JSON | 64 KB | Nginx `client_max_body_size 64k` для `/api/` |
| Max Body Size файлу квитка | 2 MB файл, 3 MB запит | Nginx `client_max_body_size 3m` для `POST /api/v1/listings`; Spring `spring.servlet.multipart.max-file-size=2MB`, `max-request-size=3MB` |
| Пагінація | `size` ≤ 50, за замовчуванням 20 | Контракт; `PageableHandlerMethodArgumentResolver` з `maxPageSize = 50` |
| CORS | Origin `https://tickets.example.com`; методи GET, POST, PATCH, DELETE; заголовки `Authorization`, `Content-Type`, `Idempotency-Key`; `allowCredentials = false` | `CorsConfigurationSource` у Spring Security |
| Rate Limiting | 20 запитів/с на IP; 5 резервувань/хв на обліковий запис; 60 перевірок/хв на ключ партнера | RateLimitFilter (Bucket4j + Redis) |
| Конфіденційні дані в URL | Заборонено: токени, ключі, email не передаються в query-параметрах | Контракт; ключ партнера — лише заголовок `X-API-Key` |
| Тайм-аути | Nginx `proxy_read_timeout 15s`; виклик платіжного провайдера 2 с | Nginx, Resilience4j |

### 2.5.6 Наскрізні потоки даних (Data Flows)

**DF-01. Придбання квитка (резервування та оплата)**

1. Web SPA надсилає `POST /api/v1/reservations` (HTTPS, JSON `{"listingId": "<uuid>"}`, заголовки `Authorization: Bearer <JWT>`, `Idempotency-Key: <uuid>`).
2. Nginx термінує TLS, перевіряє розмір тіла (≤ 64 KB), додає `X-Forwarded-For` і передає запит у Backend API.
3. RateLimitFilter перевіряє bucket'и `rl:ip:{ip}` і `rl:res:{userId}` у Redis; при вичерпанні — HTTP 429 з `Retry-After`.
4. SecurityFilterChain перевіряє JWT (підпис за JWKS Keycloak, `exp`, `iss`, `aud`) і роль BUYER.
5. ReservationService виконує [алгоритм 2.3.4](#algorithm-reservation): квота, `SET NX PX` у Redis, `UPDATE listing ... WHERE version = ?`, `INSERT orders`, `INSERT outbox_event` в одній транзакції PostgreSQL.
6. Backend API повертає HTTP 201 з `Order` (стан CREATED, `reservedUntil`).
7. Web SPA надсилає `POST /api/v1/orders/{orderId}/payment` з `paymentMethodToken` і новим `Idempotency-Key`.
8. OrderService перевіряє власника замовлення і стан CREATED, викликає платіжного провайдера (`REST/HTTPS`, тайм-аут 2 с, Circuit Breaker) з ключем ідемпотентності.
9. Після відповіді CHARGED у транзакції: `orders.status := PAID`, `orders.payout_due_at := event.ends_at + 48 год`, `INSERT payment`, `INSERT payout (PENDING)`, `INSERT purchase_certificate` (підпис ECDSA), `INSERT outbox_event(OrderPaid)`; блокування `lock:listing:{listingId}` видаляється.
10. OutboxRelay публікує `OrderPaid` у RabbitMQ (AMQP); модуль `notification` надсилає email покупцю і продавцю (SMTP/TLS), модуль `audit` записує подію в `audit_log`.
11. Web SPA отримує HTTP 200 і запитує `GET /orders/{orderId}/ticket-file` для завантаження PDF.

**DF-02. Розміщення квитка**

1. Web SPA надсилає `POST /api/v1/listings` (`multipart/form-data`, файл PDF ≤ 2 MB) з JWT продавця.
2. Nginx відхиляє запит понад 3 MB (HTTP 413) до передачі в Backend API.
3. RateLimitFilter і SecurityFilterChain перевіряють ліміт, роль SELLER і claim `acr` (TOTP).
4. ListingService перевіряє сигнатуру файлу (`%PDF-`), обчислює `SHA-256(barcode)` і перевіряє унікальність за індексом `ux_ticket_barcode_hash` (дублікат — HTTP 409), перевіряє `price ≤ 1,2 · faceValue` (порушення — HTTP 422).
5. TicketFileVault шифрує файл AES-256-GCM; у транзакції виконуються `INSERT ticket`, `INSERT ticket_file`, `INSERT listing (ACTIVE)`, `INSERT outbox_event(ListingCreated)`.
6. Backend API повертає HTTP 201 із заголовком `Location: /api/v1/listings/{id}`; значення штрихкоду не логується і не повертається у відповіді.

**DF-03. Перевірка підтвердження покупки організатором-партнером**

1. Система контролю входу надсилає `POST /api/v1/certificates/verifications` із заголовком `X-API-Key` і тілом `{qrPayload, signature}`.
2. RateLimitFilter обмежує 60 запитів/хв на ключ; Backend API обчислює SHA-256 ключа і шукає активного партнера.
3. Модуль `ticket` перевіряє підпис ECDSA відкритим ключем платформи, `revoked_at IS NULL` і `event.partner_id = partner.id`.
4. Відповідь `{valid, revoked, eventId, seat}` не містить персональних даних покупця.

## 2.6 Моделювання користувацького досвіду та транзакційних сценаріїв (Use Cases)

### 2.6.1 Діаграма прецедентів

Діаграму прецедентів побудовано в нотації UML 2.5. Межа системи — «Платформа перепродажу квитків»; первинні актори розташовано ліворуч, вторинні (зовнішні системи) — праворуч.

![Діаграма прецедентів UML](images/use-case-diagram.png)

| Елемент | Тип | Зв'язки |
|---|---|---|
| Гість | Первинний актор | Асоціація: «Переглянути каталог подій і оголошень», «Увійти в систему (OIDC)» |
| Зареєстрований користувач | Первинний актор | Узагальнення → Гість; асоціація: «Знеособити персональні дані» |
| Покупець, Продавець, Адміністратор | Первинні актори | Узагальнення → Зареєстрований користувач |
| Планувальник (таймер) | Первинний актор | Асоціація: «Виплатити кошти продавцю» |
| Платіжний провайдер, SMTP-сервер, Система контролю входу партнера | Вторинні актори | Асоціації з «Придбати квиток», «Виплатити кошти продавцю», «Повернути кошти покупцю», «Надіслати email-сповіщення», «Перевірити підтвердження покупки» |
| «Придбати квиток» | Прецедент | `<<include>>` «Перевірити квоту і ліміт запитів», «Сформувати підтвердження покупки (ECDSA)», «Надіслати email-сповіщення» |
| «Розмістити квиток на перепродаж» | Прецедент | `<<include>>` «Перевірити унікальність штрихкоду» |
| «Заблокувати обліковий запис» | Прецедент | `<<extend>>` → «Перевірити квоту і ліміт запитів» (при 3 перевищеннях ліміту за 10 хв) |
| «Повернути кошти покупцю» | Прецедент | `<<extend>>` → «Придбати квиток» (EF-01B), «Розглянути звернення» (рішення RESOLVED_REFUND) |

<a name="uc-01"></a>

### 2.6.2 UC-01. Придбання квитка

| Атрибут | Значення |
|---|---|
| ID та назва | UC-01: Придбання квитка (резервування та оплата) |
| Первинний актор | Покупець (роль BUYER) |
| Вторинні актори | Платіжний провайдер (заглушка), SMTP-сервер |
| Короткий опис | Покупець резервує активне оголошення і оплачує його; кошти утримуються на рахунку платформи до `event.ends_at + 48 год`; покупець отримує файл квитка і підтвердження покупки |
| Вимоги | [SRS-FUN-13](srs.md#srs-fun-13) – [SRS-FUN-19](srs.md#srs-fun-19), [SRS-FUN-21](srs.md#srs-fun-21), [SRS-FUN-23](srs.md#srs-fun-23) |

**Preconditions.**

*Продуктові:*

1. Покупець автентифікований через Keycloak; access token дійсний, містить роль BUYER; `app_user.status = ACTIVE` і `blocked_until IS NULL OR blocked_until ≤ now`.
2. Оголошення має стан ACTIVE; подія має стан SCHEDULED і `starts_at > now`.
3. Продавець оголошення не є покупцем (`ticket.seller_id ≠ buyer_id`).
4. Кількість активних замовлень покупця на подію менша за 4.
5. У Web SPA відкрита сторінка оголошення.

*Інфраструктурні:*

1. PostgreSQL приймає з'єднання (health check `/actuator/health/db` = UP); пул HikariCP має вільні з'єднання.
2. Redis доступний (у разі недоступності сценарій виконується з fallback, див. [алгоритм 2.3.4](#algorithm-reservation)).
3. Ключі JWKS Keycloak завантажені в кеш Backend API.
4. Circuit Breaker платіжного провайдера в стані CLOSED або HALF_OPEN.
5. Закритий ключ ECDSA і ключ AES змонтовані як Docker secrets.

**Main Success Scenario (Happy Path).**

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | Покупець ініціює резервування оголошення | Web SPA генерує `Idempotency-Key` (UUID) і надсилає `POST /api/v1/reservations` з `listingId` і JWT |
| 2 | — | RateLimitFilter списує токени з `rl:ip:{ip}` і `rl:res:{userId}` (Lua-скрипт Redis); SecurityFilterChain перевіряє підпис JWT за JWKS, `exp`, роль BUYER |
| 3 | — | ReservationService: `SELECT ... FROM orders WHERE idempotency_key = ?` (порожньо); `SELECT` оголошення з квитком і подією; `SELECT count(*) FROM orders WHERE buyer_id = ? AND event_id = ? AND status IN (...)` (< 4) |
| 4 | — | Redis `SET lock:listing:{id} {orderId} NX PX 600000` = OK; транзакція PostgreSQL: `UPDATE listing SET status = 'RESERVED', version = version + 1 WHERE id = ? AND version = ?` (1 рядок), `INSERT INTO orders (... status = 'CREATED', reserved_until = now() + 10 min)`, `INSERT INTO outbox_event (OrderCreated)`, `COMMIT` |
| 5 | — | HTTP 201, тіло `Order` (CREATED, `reservedUntil`); Web SPA показує таймер резерву і форму оплати |
| 6 | Покупець підтверджує оплату обраним платіжним методом | Web SPA отримує `paymentMethodToken` від віджета провайдера і надсилає `POST /api/v1/orders/{orderId}/payment` з новим `Idempotency-Key` |
| 7 | — | OrderService: `SELECT ... FOR UPDATE` замовлення; перевірка `buyer_id = currentUser` і `status = CREATED AND reserved_until > now()` |
| 8 | — | `PaymentGatewayClient.charge(orderId, amount, idempotencyKey)` (REST/HTTPS, тайм-аут 2 с) повертає `CHARGED` і `providerRef` |
| 9 | — | Транзакція: `UPDATE orders SET status = 'PAID', payout_due_at = event.ends_at + 48 h`; `UPDATE listing SET status = 'SOLD'`; `UPDATE ticket SET status = 'SOLD'`; `INSERT payment (CHARGED)`; `INSERT payout (PENDING, amount)`; підпис ECDSA і `INSERT purchase_certificate`; відкликання попереднього підтвердження квитка (`UPDATE purchase_certificate SET revoked_at = now()`), якщо воно існує; `INSERT outbox_event (OrderPaid)`; `COMMIT`; Redis `DEL lock:listing:{id}` |
| 10 | — | HTTP 200, `Order` (PAID, `payoutDueAt`); OutboxRelay публікує `OrderPaid` у RabbitMQ; `notification` надсилає email покупцю і продавцю; `audit` записує подію |
| 11 | Покупець завантажує квиток | `GET /api/v1/orders/{orderId}/ticket-file`: перевірка власника і стану PAID; розшифрування AES-256-GCM; відповідь `application/pdf`, `Cache-Control: no-store` |

**Postconditions.**

1. `orders.status = PAID`, `payout_due_at` встановлено; `listing.status = SOLD`; `ticket.status = SOLD`.
2. `payment.status = CHARGED` з унікальним `provider_ref`; `payout.status = PENDING`.
3. Створено `purchase_certificate` з підписом ECDSA; попереднє підтвердження квитка (якщо було) має `revoked_at`.
4. Блокування `lock:listing:{id}` видалено; токени bucket'ів покупця списано.
5. У `outbox_event` дві події (OrderCreated, OrderPaid) з `published_at`; у `audit_log` відповідні записи; покупцю і продавцю надіслано email.

**Alternative Flows.**

| ID потоку | AF-01A |
|---|---|
| Старт із кроку | 3 |
| Умова-тригер | Кількість активних замовлень покупця на подію ≥ 4 |
| Повернення на крок | Сценарій завершується без резерву; покупець може повернутися до кроку 1 після скасування іншого резерву |

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | — | ReservationService кидає `QuotaExceededException`; Redis-блокування не встановлюється; транзакція не відкривається |
| 2 | — | HTTP 422, Problem `type = /problems/quota-exceeded`, `detail` містить ліміт 4 |
| 3 | Покупець переглядає власні активні резерви | Web SPA показує повідомлення про ліміт і перелік резервів зі станом CREATED з кнопкою скасування (`POST /orders/{id}/cancellation`) |

| ID потоку | AF-01B |
|---|---|
| Старт із кроку | 4 |
| Умова-тригер | Оголошення вже зарезервоване іншим покупцем (`SET NX` = NULL або `UPDATE ... WHERE version = ?` змінив 0 рядків) |
| Повернення на крок | 1 (з іншим оголошенням) |

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | — | ROLLBACK транзакції (якщо відкрита); видалення власного блокування, якщо його встановлено |
| 2 | — | HTTP 409, Problem `type = /problems/listing-unavailable` |
| 3 | Покупець обирає інше оголошення тієї самої події | Web SPA повторно запитує `GET /events/{eventId}/listings` і показує актуальний список; сценарій продовжується з кроку 1 |

| ID потоку | AF-01C |
|---|---|
| Старт із кроку | 8 |
| Умова-тригер | Платіжний провайдер відхилив оплату (недостатньо коштів, відмова банку): відповідь `DECLINED` |
| Повернення на крок | 6 |

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | — | Стан замовлення залишається CREATED; `INSERT payment (FAILED)` з кодом відмови провайдера; резерв не знімається до `reserved_until` |
| 2 | — | HTTP 402, Problem `type = /problems/payment-declined` |
| 3 | Покупець обирає інший платіжний метод | Повернення на крок 6 з новим `Idempotency-Key`; якщо `reserved_until` минув — HTTP 409, сценарій завершується |

**Exception Flows.**

| Exception Flow ID | EF-01A |
|---|---|
| Назва збою | Тайм-аут платіжного провайдера з невідомим результатом списання |
| Умова тригеру | Виклик `charge` на кроці 8 не отримав відповіді за 2 с (мережевий збій, перевантаження провайдера) |

| Крок | Дії для UI / Користувача | Технічні дії сервера та БД |
|---|---|---|
| 1 | Покупець бачить: «Оплата обробляється. Не повторюйте оплату, результат з'явиться протягом хвилини» | Транзакція не фіксується; стан CREATED зберігається; Resilience4j фіксує помилку для Circuit Breaker; HTTP 503 з `Retry-After: 10` |
| 2 | Web SPA опитує `GET /orders/{orderId}` кожні 10 с | Задача `PaymentReconciliationJob` (кожні 30 с) викликає `charge` повторно з тим самим `Idempotency-Key`; провайдер повертає результат першої операції без повторного списання |
| 3 | При результаті CHARGED покупець бачить стан PAID і кнопку завантаження квитка | Виконується крок 9 Happy Path |
| 4 | При результаті DECLINED або вичерпанні 3 спроб покупець бачить: «Оплату не виконано, кошти не списано» | Стан CREATED до `reserved_until`, потім CANCELLED; запис `PAYMENT_UNCERTAIN` в `audit_log` для ручної перевірки адміністратором |

| Exception Flow ID | EF-01B |
|---|---|
| Назва збою | Відмова PostgreSQL після успішного списання коштів |
| Умова тригеру | Провайдер повернув CHARGED на кроці 8, але `COMMIT` на кроці 9 завершився помилкою (втрата з'єднання з БД, перезапуск контейнера) |

| Крок | Дії для UI / Користувача | Технічні дії сервера та БД |
|---|---|---|
| 1 | Покупець бачить: «Оплату отримано, замовлення оформлюється. Не закривайте сторінку» | ROLLBACK; `providerRef` і `orderId` записуються в локальний журнал помилок застосунку (JSON-лог з `correlationId`); HTTP 503 |
| 2 | Web SPA повторює запит оплати з тим самим `Idempotency-Key` після відновлення сервісу | Провайдер повертає збережений результат CHARGED без повторного списання; крок 9 виконується повторно в новій транзакції |
| 3 | Якщо резерв минув або оголошення продане іншому покупцю: «Квиток недоступний. Кошти повернуто на вашу картку» | `PaymentReconciliationJob` виявляє операцію CHARGED без замовлення PAID, викликає `refund(providerRef)`, створює `payment (REFUNDED)`, замовлення переходить у CANCELLED, надсилається email |

<a name="uc-02"></a>

### 2.6.3 UC-02. Розміщення квитка на перепродаж

| Атрибут | Значення |
|---|---|
| ID та назва | UC-02: Розміщення квитка на перепродаж |
| Первинний актор | Продавець (роль SELLER) |
| Вторинні актори | — |
| Короткий опис | Продавець реєструє квиток, завантажує файл квитка і встановлює ціну; система перевіряє унікальність штрихкоду і обмеження ціни та публікує оголошення |
| Вимоги | [SRS-FUN-03](srs.md#srs-fun-03), [SRS-FUN-09](srs.md#srs-fun-09) – [SRS-FUN-11](srs.md#srs-fun-11) |

**Preconditions.**

*Продуктові:*

1. Продавець автентифікований з TOTP (claim `acr` відповідає двофакторному входу); роль SELLER; `app_user.status = ACTIVE`.
2. Подія існує, має стан SCHEDULED і `starts_at > now`.
3. Продавець має PDF-файл квитка (≤ 2 MB) і значення штрихкоду.
4. У Web SPA відкрита форма розміщення квитка.

*Інфраструктурні:*

1. PostgreSQL доступний; індекс `ux_ticket_barcode_hash` існує.
2. Ключ AES-256 змонтовано як Docker secret.
3. Nginx налаштовано з `client_max_body_size 3m` для маршруту розміщення.

**Main Success Scenario (Happy Path).**

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | Продавець обирає подію і вводить сектор, ряд, місце, номінальну вартість, ціну, штрихкод, додає PDF | Web SPA надсилає `POST /api/v1/listings` (`multipart/form-data`) з JWT |
| 2 | — | Nginx перевіряє розмір запиту (≤ 3 MB); RateLimitFilter і SecurityFilterChain перевіряють ліміт, роль SELLER і claim `acr` |
| 3 | — | Bean Validation DTO: довжини полів, формат сум `^\d{1,8}\.\d{2}$`, валюта ISO 4217; перевірка сигнатури файлу `%PDF-` і розміру ≤ 2 MB |
| 4 | — | `SELECT` події: стан SCHEDULED, `starts_at > now()`; `hash := SHA-256(normalize(barcode))`; `SELECT 1 FROM ticket WHERE barcode_hash = ?` (порожньо) |
| 5 | — | `PricePolicy`: `price ≤ 1,2 · face_value` |
| 6 | — | TicketFileVault: генерація IV (12 байт), шифрування AES-256-GCM; транзакція: `INSERT ticket (REGISTERED → LISTED)`, `INSERT ticket_file`, `INSERT listing (ACTIVE)`, `INSERT outbox_event (ListingCreated)`, `COMMIT` |
| 7 | — | HTTP 201, `Location: /api/v1/listings/{id}`, тіло `Listing` (без штрихкоду); Web SPA показує опубліковане оголошення |

**Postconditions.**

1. Існують записи `ticket` (LISTED, `barcode_hash`), `ticket_file` (зашифрований файл), `listing` (ACTIVE, `version = 0`).
2. Значення штрихкоду не збережено ні в БД, ні в логах.
3. Подія `ListingCreated` опублікована через outbox і записана в `audit_log`.
4. Оголошення відображається в `GET /events/{eventId}/listings`.

**Alternative Flows.**

| ID потоку | AF-02A |
|---|---|
| Старт із кроку | 4 |
| Умова-тригер | Хеш штрихкоду вже зареєстровано (дублікат квитка) |
| Повернення на крок | Сценарій завершується; продавець може повернутися до кроку 1 з іншим квитком |

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | — | Транзакція не відкривається; `INSERT audit_log (DUPLICATE_BARCODE_ATTEMPT, sellerId)` |
| 2 | — | HTTP 409, Problem `type = /problems/duplicate-ticket` |
| 3 | Продавець отримує повідомлення, що квиток уже розміщено | Web SPA пропонує подати звернення, якщо квиток розміщено без відома продавця |

| ID потоку | AF-02B |
|---|---|
| Старт із кроку | 5 |
| Умова-тригер | Ціна перевищує номінал більш ніж у 1,2 раза |
| Повернення на крок | 1 |

| Крок | Дія актора | Реакція та відповідь системи |
|---|---|---|
| 1 | — | HTTP 422, Problem `type = /problems/price-cap-exceeded`, `errors[0].field = price`, у `detail` — максимальна допустима ціна |
| 2 | Продавець змінює ціну | Повернення на крок 1 з виправленим значенням |

**Exception Flows.**

| Exception Flow ID | EF-02A |
|---|---|
| Назва збою | Відмова PostgreSQL під час збереження оголошення |
| Умова тригеру | Помилка `COMMIT` на кроці 6 (втрата з'єднання, вичерпання пулу) |

| Крок | Дії для UI / Користувача | Технічні дії сервера та БД |
|---|---|---|
| 1 | Продавець бачить: «Не вдалося зберегти оголошення. Дані не збережено, спробуйте пізніше» | ROLLBACK усіх вставок (`ticket`, `ticket_file`, `listing`, `outbox_event`); зашифрований буфер файлу видаляється з пам'яті; HTTP 503 з `Retry-After: 30` |
| 2 | Продавець повторює відправку форми | Оскільки транзакцію відкочено, хеш штрихкоду не зареєстровано, повторна спроба не отримує хибного 409 |

| Exception Flow ID | EF-02B |
|---|---|
| Назва збою | Недоступність Keycloak при валідації токена |
| Умова тригеру | Кеш JWKS порожній (перший запуск екземпляра) і Keycloak не відповідає |

| Крок | Дії для UI / Користувача | Технічні дії сервера та БД |
|---|---|---|
| 1 | Продавець бачить: «Сервіс автентифікації тимчасово недоступний» | SecurityFilterChain не може перевірити підпис; HTTP 503 (не 401, щоб клієнт не видаляв токен); жодних змін у БД |
| 2 | Після відновлення Keycloak продавець повторює запит | JWKS завантажується і кешується на 10 хв; сценарій виконується з кроку 1 |

## 2.7 Проєктування та документування моделей даних (ERD)

Шар збереження даних реалізовано в контейнері [PostgreSQL](#diagram-level2) (PostgreSQL 16, база `app`). Схему спроєктовано в третій нормальній формі (3NF) з одним контрольованим винятком: поле `orders.event_id` дублює зв'язок `listing → ticket → event` для перевірки квоти без трьох об'єднань ([SRS-FUN-14](srs.md#srs-fun-14)). Поле незмінне після створення замовлення, тому аномалії оновлення не виникають. Ролі користувачів зберігаються в Keycloak і в базі `app` не дублюються.

<a name="diagram-erd"></a>

### 2.7.1 Діаграма сутностей і зв'язків (ERD)

```mermaid
erDiagram
    APP_USER ||--o{ TICKET : "продає"
    APP_USER ||--o{ ORDERS : "купує"
    VENUE ||--o{ EVENT : "місце"
    EVENT ||--o{ TICKET : "містить"
    TICKET ||--|| TICKET_FILE : "файл"
    TICKET ||--o{ LISTING : "оголошення"
    LISTING ||--o{ ORDERS : "замовлення"
    EVENT ||--o{ ORDERS : "квота"
    ORDERS ||--o| PAYMENT : "оплата"
    ORDERS ||--o| PAYOUT : "виплата"
    ORDERS ||--o| PURCHASE_CERTIFICATE : "підтвердження"
    ORDERS ||--o| DISPUTE : "звернення"
    APP_USER ||--o{ DISPUTE : "подає"
    TICKET ||--o{ PURCHASE_CERTIFICATE : "сертифікат"
    APP_USER ||--o{ PURCHASE_CERTIFICATE : "власник"
    PARTNER ||--o{ EVENT : "організовує"

    APP_USER {
        uuid id PK
        uuid keycloak_sub UK "Keycloak subject"
        varchar email UK "VARCHAR(254)"
        varchar display_name "VARCHAR(100)"
        user_status status "ACTIVE, BLOCKED, ANONYMIZED"
        timestamptz blocked_until "NULL"
        timestamptz created_at
        timestamptz updated_at
    }
    VENUE {
        uuid id PK
        varchar name "VARCHAR(200)"
        varchar city "VARCHAR(100)"
        varchar address "VARCHAR(300)"
    }
    EVENT {
        uuid id PK
        uuid venue_id FK
        uuid partner_id FK "NULL: event without partner"
        varchar title "VARCHAR(200)"
        timestamptz starts_at
        timestamptz ends_at
        event_status status "SCHEDULED, CANCELLED, FINISHED"
        timestamptz created_at
        timestamptz updated_at
    }
    TICKET {
        uuid id PK
        uuid event_id FK
        uuid seller_id FK
        varchar section "VARCHAR(20)"
        varchar row_label "VARCHAR(10)"
        varchar seat_label "VARCHAR(10)"
        numeric face_value "NUMERIC(10,2)"
        char currency "CHAR(3) ISO 4217"
        char barcode_hash UK "CHAR(64) SHA-256 hex"
        ticket_status status "REGISTERED, LISTED, SOLD, VOID"
        timestamptz created_at
    }
    TICKET_FILE {
        uuid ticket_id PK, FK
        bytea ciphertext "AES-256-GCM"
        bytea iv "12 bytes"
        varchar content_type "application/pdf"
        integer size_bytes "max 2097152"
    }
    LISTING {
        uuid id PK
        uuid ticket_id FK
        numeric price "NUMERIC(10,2)"
        char currency "CHAR(3)"
        listing_status status "ACTIVE, RESERVED, SOLD, DEACTIVATED"
        integer version "optimistic lock"
        timestamptz created_at
        timestamptz updated_at
    }
    ORDERS {
        uuid id PK
        uuid listing_id FK
        uuid buyer_id FK
        uuid event_id FK "denormalized for quota"
        uuid idempotency_key UK
        numeric amount "NUMERIC(10,2)"
        char currency "CHAR(3)"
        order_status status "CREATED, PAID, DISPUTED, COMPLETED, CANCELLED, REFUNDED"
        timestamptz reserved_until
        timestamptz payout_due_at "event.ends_at + 48h"
        integer version "optimistic lock"
        timestamptz created_at
        timestamptz updated_at
    }
    PAYMENT {
        uuid id PK
        uuid order_id FK, UK
        varchar provider_ref UK "VARCHAR(64)"
        uuid idempotency_key UK "Idempotency-Key of payment"
        payment_status status "CHARGED, REFUNDED, FAILED"
        numeric amount "NUMERIC(10,2)"
        timestamptz created_at
        timestamptz updated_at
    }
    PAYOUT {
        uuid id PK
        uuid order_id FK, UK
        numeric amount "NUMERIC(10,2)"
        payout_status status "PENDING, SENT, FAILED"
        smallint attempts
        timestamptz next_attempt_at
        varchar provider_ref "VARCHAR(64) NULL"
        timestamptz created_at
        timestamptz updated_at
    }
    PURCHASE_CERTIFICATE {
        uuid id PK
        uuid order_id FK, UK
        uuid ticket_id FK
        uuid owner_id FK
        bytea signature "ECDSA P-256, DER"
        timestamptz issued_at
        timestamptz revoked_at "NULL"
    }
    DISPUTE {
        uuid id PK
        uuid order_id FK, UK
        uuid reporter_id FK
        dispute_reason reason "NOT_ADMITTED, INVALID_TICKET, OTHER"
        varchar description "VARCHAR(2000)"
        dispute_status status "OPEN, RESOLVED_REFUND, RESOLVED_REJECTED"
        timestamptz created_at
        timestamptz resolved_at "NULL"
    }
    OUTBOX_EVENT {
        uuid id PK
        varchar aggregate_type "VARCHAR(50)"
        uuid aggregate_id
        varchar event_type "VARCHAR(100)"
        jsonb payload
        smallint attempts
        timestamptz next_attempt_at
        timestamptz created_at
        timestamptz published_at "NULL"
    }
    PROCESSED_EVENT {
        varchar consumer PK "VARCHAR(50)"
        uuid event_id PK
        timestamptz processed_at
    }
    AUDIT_LOG {
        bigint id PK "GENERATED ALWAYS AS IDENTITY"
        uuid event_id UK
        uuid actor_id "no FK: survives anonymization"
        varchar action "VARCHAR(100)"
        varchar object_type "VARCHAR(50)"
        uuid object_id
        jsonb details
        timestamptz created_at
    }
    PARTNER {
        uuid id PK
        varchar name "VARCHAR(200)"
        char api_key_hash UK "CHAR(64) SHA-256 of X-API-Key"
        partner_status status "ACTIVE, REVOKED"
        timestamptz created_at
    }
```

![ERD бази даних app](images/diagrams/erd.png)

### 2.7.2 Специфікація таблиць

Загальні правила: первинні ключі — `UUID` (генерація на боці застосунку, UUIDv7 для впорядкованої вставки), окрім `audit_log`; усі мітки часу — `TIMESTAMPTZ` в UTC; грошові суми — `NUMERIC(10,2)` з кодом валюти `CHAR(3)` (ISO 4217); статуси — типи `ENUM` PostgreSQL.

**Таблиця 2.2 – app_user**

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| id | UUID | PK | Ідентифікатор користувача |
| keycloak_sub | UUID | UNIQUE, NOT NULL | Ідентифікатор `sub` з JWT Keycloak |
| email | VARCHAR(254) | UNIQUE, NOT NULL | Email (максимальна довжина за RFC 5321) |
| display_name | VARCHAR(100) | NOT NULL | Ім'я для відображення |
| status | user_status | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE, BLOCKED, ANONYMIZED ([SRS-FUN-06](srs.md#srs-fun-06), [SRS-FUN-25](srs.md#srs-fun-25)) |
| blocked_until | TIMESTAMPTZ | NULL | Кінець тимчасового блокування ([SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)) |
| created_at, updated_at | TIMESTAMPTZ | NOT NULL | Технічні мітки часу |

**Таблиця 2.3 – venue, event**

| Таблиця.Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| venue.id | UUID | PK | Місце проведення |
| venue.name, venue.city, venue.address | VARCHAR(200), VARCHAR(100), VARCHAR(300) | NOT NULL | Назва, місто, адреса |
| event.id | UUID | PK | Подія |
| event.venue_id | UUID | FK → venue.id, NOT NULL | Місце проведення |
| event.partner_id | UUID | FK → partner.id, NULL | Організатор-партнер, якщо подію підключено до перевірки підтверджень |
| event.title | VARCHAR(200) | NOT NULL | Назва події |
| event.starts_at, event.ends_at | TIMESTAMPTZ | NOT NULL, CHECK (ends_at > starts_at) | Час початку і завершення; `ends_at` визначає строк виплати |
| event.status | event_status | NOT NULL | SCHEDULED, CANCELLED, FINISHED |

**Таблиця 2.4 – ticket, ticket_file**

| Таблиця.Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| ticket.id | UUID | PK | Квиток |
| ticket.event_id | UUID | FK → event.id, NOT NULL | Подія |
| ticket.seller_id | UUID | FK → app_user.id, NOT NULL | Продавець |
| ticket.section, row_label, seat_label | VARCHAR(20), VARCHAR(10), VARCHAR(10) | NOT NULL | Місце в залі |
| ticket.face_value | NUMERIC(10,2) | NOT NULL, CHECK (face_value > 0) | Номінальна вартість |
| ticket.currency | CHAR(3) | NOT NULL | Код валюти |
| ticket.barcode_hash | CHAR(64) | UNIQUE, NOT NULL | SHA-256 від нормалізованого штрихкоду (hex); відкрите значення не зберігається ([SRS-FUN-09](srs.md#srs-fun-09), [SRS-FUN-10](srs.md#srs-fun-10)) |
| ticket.status | ticket_status | NOT NULL | REGISTERED, LISTED, SOLD, VOID |
| ticket_file.ticket_id | UUID | PK, FK → ticket.id | Зв'язок 1:1 з квитком |
| ticket_file.ciphertext | BYTEA | NOT NULL | Файл квитка, зашифрований AES-256-GCM; ключ зберігається поза БД |
| ticket_file.iv | BYTEA | NOT NULL, CHECK (length(iv) = 12) | Вектор ініціалізації |
| ticket_file.content_type, size_bytes | VARCHAR(50), INTEGER | NOT NULL, CHECK (size_bytes <= 2097152) | Лише `application/pdf`, не більше 2 MB |

**Таблиця 2.5 – listing, orders**

| Таблиця.Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| listing.id | UUID | PK | Оголошення |
| listing.ticket_id | UUID | FK → ticket.id, NOT NULL | Квиток; частковий унікальний індекс: одне активне оголошення на квиток |
| listing.price, currency | NUMERIC(10,2), CHAR(3) | NOT NULL, CHECK (price > 0) | Ціна перепродажу ([SRS-FUN-11](srs.md#srs-fun-11)) |
| listing.status | listing_status | NOT NULL | ACTIVE, RESERVED, SOLD, DEACTIVATED |
| listing.version | INTEGER | NOT NULL, DEFAULT 0 | Оптимістичне блокування (`@Version`) |
| orders.id | UUID | PK | Замовлення |
| orders.listing_id, buyer_id, event_id | UUID | FK, NOT NULL | Оголошення, покупець, подія (для квоти) |
| orders.idempotency_key | UUID | UNIQUE, NOT NULL | Значення заголовка `Idempotency-Key` |
| orders.amount, currency | NUMERIC(10,2), CHAR(3) | NOT NULL | Сума замовлення (фіксується в момент резервування) |
| orders.status | order_status | NOT NULL | CREATED, PAID, DISPUTED, COMPLETED, CANCELLED, REFUNDED ([SRS-FUN-16](srs.md#srs-fun-16)) |
| orders.reserved_until | TIMESTAMPTZ | NOT NULL | Кінець резерву (TTL 10 хв) |
| orders.payout_due_at | TIMESTAMPTZ | NULL | `event.ends_at + 48 год`, заповнюється при оплаті ([SRS-FUN-17](srs.md#srs-fun-17)) |
| orders.version | INTEGER | NOT NULL, DEFAULT 0 | Оптимістичне блокування |

**Таблиця 2.6 – payment, payout, purchase_certificate, dispute**

| Таблиця.Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| payment.order_id | UUID | FK, UNIQUE | Оплата покупця (1:0..1) |
| payment.provider_ref | VARCHAR(64) | UNIQUE | Ідентифікатор операції провайдера; дані карток не зберігаються ([SRS-NFR-CMP-02](srs.md#srs-nfr-cmp-02)) |
| payment.idempotency_key | UUID | UNIQUE, NOT NULL | Значення `Idempotency-Key` операції оплати |
| payment.status | payment_status | NOT NULL | CHARGED, REFUNDED, FAILED |
| payout.order_id | UUID | FK, UNIQUE | Виплата продавцю (1:0..1) |
| payout.amount | NUMERIC(10,2) | NOT NULL | Сума до виплати продавцю |
| payout.status, attempts, next_attempt_at | payout_status, SMALLINT, TIMESTAMPTZ | NOT NULL | PENDING, SENT, FAILED; лічильник і час наступної спроби (алгоритм 2.3.6) |
| purchase_certificate.order_id | UUID | FK, UNIQUE | Підтвердження покупки |
| purchase_certificate.ticket_id, owner_id | UUID | FK, NOT NULL | Квиток і власник |
| purchase_certificate.signature | BYTEA | NOT NULL | Підпис ECDSA P-256 у форматі DER ([SRS-NFR-SEC-09](srs.md#srs-nfr-sec-09)) |
| purchase_certificate.revoked_at | TIMESTAMPTZ | NULL | Час відкликання при повторному перепродажу ([SRS-FUN-19](srs.md#srs-fun-19)) |
| dispute.order_id | UUID | FK, UNIQUE | Звернення (одне на замовлення) |
| dispute.reason, status | dispute_reason, dispute_status | NOT NULL | NOT_ADMITTED, INVALID_TICKET, OTHER; OPEN, RESOLVED_REFUND, RESOLVED_REJECTED |
| dispute.description | VARCHAR(2000) | NULL | Опис проблеми |

**Таблиця 2.7 – службові таблиці**

| Таблиця.Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| outbox_event.id | UUID | PK | Ідентифікатор події (використовується споживачами для ідемпотентності) |
| outbox_event.aggregate_type, aggregate_id, event_type | VARCHAR(50), UUID, VARCHAR(100) | NOT NULL | Джерело і тип події |
| outbox_event.payload | JSONB | NOT NULL | Тіло події |
| outbox_event.attempts, next_attempt_at, published_at | SMALLINT, TIMESTAMPTZ, TIMESTAMPTZ | — | Стан публікації ([SRS-NFR-REL-01](srs.md#srs-nfr-rel-01)) |
| partner.id, name | UUID, VARCHAR(200) | PK, NOT NULL | Організатор-партнер ([SRS-FUN-20](srs.md#srs-fun-20)) |
| partner.api_key_hash | CHAR(64) | UNIQUE, NOT NULL | SHA-256 ключа `X-API-Key`; відкрите значення не зберігається |
| partner.status | partner_status | NOT NULL | ACTIVE, REVOKED |
| processed_event.(consumer, event_id) | VARCHAR(50), UUID | PK | Ідемпотентність споживачів RabbitMQ |
| audit_log.id | BIGINT | PK, GENERATED ALWAYS AS IDENTITY | Порядковий номер запису |
| audit_log.event_id | UUID | UNIQUE | Захист від повторного запису події |
| audit_log.actor_id | UUID | NULL, без FK | Ініціатор; відсутність FK зберігає записи після знеособлення ([SRS-FUN-25](srs.md#srs-fun-25)) |
| audit_log.action, object_type, object_id, details | VARCHAR(100), VARCHAR(50), UUID, JSONB | NOT NULL (крім details) | Зміст події; права UPDATE і DELETE відкликано ([SRS-NFR-CMP-03](srs.md#srs-nfr-cmp-03)) |

### 2.7.3 Ключі Redis

**Таблиця 2.8 – структура ключів Redis**

| Ключ | Значення | TTL | Призначення |
|---|---|---|---|
| `lock:listing:{listingId}` | `orderId` | 600 с | Розподілене блокування резерву ([SRS-FUN-13](srs.md#srs-fun-13)) |
| `rl:ip:{ip}` | `tokens`, `last` | 120 с | Token Bucket за IP-адресою ([SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05)) |
| `rl:res:{userId}` | `tokens`, `last` | 120 с | Token Bucket резервувань облікового запису ([SRS-NFR-SEC-06](srs.md#srs-nfr-sec-06)) |
| `viol:{userId}` | лічильник | 600 с | Кількість перевищень ліміту за вікно 10 хв ([SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)) |

<a name="data-indexes"></a>

### 2.7.4 План індексування

**Таблиця 2.9 – індекси PostgreSQL**

| Індекс | Тип | Поля / умова | Запит, що оптимізується |
|---|---|---|---|
| ux_ticket_barcode_hash | B-Tree, UNIQUE | `ticket(barcode_hash)` | Контроль дублікатів при розміщенні |
| ux_listing_active_ticket | B-Tree, UNIQUE, частковий | `listing(ticket_id) WHERE status IN ('ACTIVE','RESERVED')` | Одне активне оголошення на квиток |
| ix_ticket_event | B-Tree | `ticket(event_id)` | Вибірка квитків події для каталогу оголошень |
| ix_listing_active_price | B-Tree, частковий | `listing(ticket_id, price) WHERE status = 'ACTIVE'` | Активні оголошення з сортуванням за ціною ([SRS-NFR-PERF-01](srs.md#srs-nfr-perf-01)) |
| ix_event_starts_at | B-Tree | `event(starts_at)`, `event(venue_id)` | Каталог подій із фільтром за датою і містом |
| ux_orders_active_listing | B-Tree, UNIQUE, частковий | `orders(listing_id) WHERE status IN ('CREATED','PAID','DISPUTED','COMPLETED')` | Третій рівень захисту від подвійного продажу на рівні СУБД ([SRS-NFR-INT-01](srs.md#srs-nfr-int-01)) |
| ix_orders_quota | B-Tree, частковий | `orders(buyer_id, event_id) WHERE status IN ('CREATED','PAID','DISPUTED','COMPLETED')` | Перевірка квоти (алгоритм 2.3.4) |
| ix_orders_expiry | B-Tree, частковий | `orders(reserved_until) WHERE status = 'CREATED'` | Звільнення прострочених резервів |
| ix_payout_due | B-Tree, частковий | `payout(next_attempt_at) WHERE status IN ('PENDING','FAILED')` | Вибірка виплат (алгоритм 2.3.6) |
| ix_outbox_unpublished | B-Tree, частковий | `outbox_event(next_attempt_at) WHERE published_at IS NULL` | Вибірка непублікованих подій |
| ix_audit_object | B-Tree | `audit_log(object_type, object_id, created_at)` | Перегляд історії об'єкта адміністратором |

Часткові індекси містять лише рядки в робочих станах, тому їхній розмір не зростає разом з архівом завершених замовлень.

## 2.8 Інтеграційний аудит та висновок про готовність архітектури до реалізації

Перехресно перевірено три артефакти: схему даних ([2.7](#diagram-erd)), контракт [openapi.yaml](./api/openapi.yaml) ([2.5](#api-contracts)), алгоритми ([2.3](#algorithm-reservation)) і сценарії Use Cases ([2.6](#uc-01)), а також їх відповідність [SRS](srs.md) і [діаграмі рівня 3](#diagram-level3).

### 2.8.1 Виявлені розбіжності та їх усунення

| № | Тип | Розбіжність | Усунення |
|---|---|---|---|
| 1 | Logic-to-Data | [SRS-FUN-09](srs.md#srs-fun-09) вимагала зберігати штрихкод лише як хеш, тоді як операція `downloadTicketFile` передає покупцю файл квитка: даних для передачі в схемі не було | Додано таблицю `ticket_file` (AES-256-GCM); вимогу SRS-FUN-09 уточнено: хеш — для контролю дублікатів, зашифрований файл — для передачі |
| 2 | Logic-to-API/Data | [SRS-FUN-16](srs.md#srs-fun-16) – [SRS-FUN-18](srs.md#srs-fun-18) містили стан `TICKET_REISSUED` і анулювання QR-коду квитка. Платформа не має доступу до систем організатора і не може анулювати його штрихкод; стан відсутній в `order_status` і в API | Модель розрахунків змінено на утримання коштів до `event.ends_at + 48 год` (стани PAID, DISPUTED, COMPLETED, REFUNDED); QR-код з підписом ECDSA перевизначено як підтвердження покупки для організаторів-партнерів; оновлено SRS (версія 1.1) і діаграму рівня 3 (PurchaseCertificateService, PayoutJob); додано [SRS-FUN-26](srs.md#srs-fun-26) |
| 3 | API-to-Database | `POST /orders/{orderId}/payment` вимагає `Idempotency-Key`, але в таблиці `payment` поля для нього не було | Додано `payment.idempotency_key UUID UNIQUE` |
| 4 | Logic-to-Data | Алгоритм 2.3.6 використовує `P[i].amount`, але таблиця `payout` не містила суми | Додано `payout.amount NUMERIC(10,2)` |
| 5 | API-to-Database | Схема безпеки `partnerApiKey` не мала сховища ключів і зв'язку партнера з подіями | Додано таблицю `partner` (хеш ключа SHA-256) і `event.partner_id` |
| 6 | Logic-to-API | Алгоритм 2.3.4 повертав HTTP 409 для неіснуючого оголошення, контракт передбачає 404 | Алгоритм розділено на перевірки `L = NULL` (404) і `L.status ≠ ACTIVE` (409) |

### 2.8.2 Контрольний перелік узгодженості

| Перевірка | Результат |
|---|---|
| Ідентифікатори: `UUID` у БД ↔ `format: uuid` в API | Узгоджено для всіх сутностей |
| Гроші: `NUMERIC(10,2)` + `CHAR(3)` ↔ `Money.amount` (`^\d{1,8}\.\d{2}$`) + `currency` (`^[A-Z]{3}$`) | Узгоджено |
| Мітки часу: `TIMESTAMPTZ` ↔ `format: date-time` (RFC 3339) | Узгоджено |
| Довжини рядків: `VARCHAR(20/10/10)` місця, `VARCHAR(2000)` опису звернення ↔ `maxLength` в API | Узгоджено |
| Переліки станів: `order_status`, `listing_status`, `dispute_status` ↔ `enum` в API ↔ стани в алгоритмах і SRS-FUN-16 | Узгоджено після усунення розбіжності № 2 |
| Атрибути алгоритму 2.3.4 (`listing.version`, `orders.idempotency_key`, `orders.event_id`, `event.starts_at`, `ticket.seller_id`) | Присутні в схемі |
| Атрибути алгоритму 2.3.5 (`app_user.blocked_until`, `app_user.status`, ключі `rl:*`, `viol:*`) | Присутні в схемі та таблиці ключів Redis |
| Атрибути алгоритму 2.3.6 (`payout.*`, `orders.payout_due_at`, `dispute.status`) | Присутні після усунення розбіжності № 4 |
| HTTP-коди алгоритмів ↔ відповіді в контракті | Узгоджено після усунення розбіжності № 6 |

### 2.8.3 Висновок про готовність до реалізації (Production Readiness Report)

Критичних блокерів (showstoppers) не виявлено. Шість розбіжностей між схемою даних, контрактом API, алгоритмами та SRS усунено; після виправлень кожне поле контракту має відповідне поле в схемі даних з узгодженим типом і розмірністю, а кожен атрибут, використаний в алгоритмах, присутній у схемі. Специфікації придатні для генерації серверних стабів (OpenAPI Generator), міграцій Flyway зі схеми 2.7 і модульних тестів алгоритмів 2.3 за критеріями верифікації SRS.

Залишкові ризики, прийняті свідомо: розгортання на одному VPS без резервування вузлів ([ADR-001](adr/0001-choice-of-technology.md)); розгляд звернень виконується адміністратором вручну, система лише фіксує результат ([SRS-FUN-26](srs.md#srs-fun-26)).

## Висновки до розділу 2

У розділі обґрунтовано архітектуру захищеної платформи перепродажу квитків як модульного моноліту на Java 21 / Spring Boot 3 з подієвою взаємодією модулів через Transactional Outbox і RabbitMQ. Вибір стилю виведено з вимог SRS: атомарність резервування й оплати в одній транзакції PostgreSQL, бюджет затримки p95 ≤ 400 мс і ліміт пам'яті одного VPS. Структуру системи задокументовано в нотації C4 на трьох рівнях; ризики єдиної точки відмови, відмови Redis і RabbitMQ та каскадних збоїв компенсовано резервним копіюванням, fallback на оптимістичне блокування, накопиченням подій в outbox і Circuit Breaker. Для брокера повідомлень зафіксовано рішення ADR-001 з аналізом трьох альтернатив.

Спроєктовано шар даних із 15 таблиць у третій нормальній формі з обґрунтованою денормалізацією для перевірки квоти та планом із 11 індексів, контракт REST API з 15 операцій у форматі OpenAPI 3.0.3 зі схемами безпеки JWT і ключа партнера та моделлю помилок RFC 9457, а також три алгоритми критичних вузлів: резервування з трьома рівнями захисту від подвійного продажу, обмеження частоти запитів за алгоритмом Token Bucket з блокуванням облікового запису та виплату продавцю після завершення події. Контур безпеки охоплює автентифікацію OIDC з Argon2 і TOTP, контроль доступу до об'єктів, захист від Mass Assignment та ін'єкцій, шифрування файлів квитків AES-256-GCM, керування секретами і перевірки SAST, SCA, DAST у конвеєрі CI. Сценарії UC-01 і UC-02 специфіковано з передумовами, основними, альтернативними та виключними потоками, включно з компенсацією списання коштів при відмові бази даних.

Інтеграційний аудит виявив і усунув шість розбіжностей між схемою даних, контрактом, алгоритмами та SRS, зокрема нездійсненну вимогу анулювання штрихкоду організатора, яку замінено моделлю утримання коштів до завершення події. Специфікації узгоджено за типами, розмірностями та переліками станів і визнано готовими до реалізації: схема 2.7 є основою міграцій Flyway, контракт 2.5 — основою генерації серверних стабів, алгоритми 2.3 і сценарії 2.6 — основою модульних та інтеграційних тестів у Розділі 3.
