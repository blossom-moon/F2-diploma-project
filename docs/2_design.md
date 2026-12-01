# РОЗДІЛ 2. ПРОЄКТУВАННЯ СИСТЕМИ

Вимоги до системи наведено у [специфікації вимог (SRS)](srs.md); архітектурні рішення зафіксовано в каталозі [adr/](adr/); контракт API — у файлі [openapi.yaml](./api/openapi.yaml).

## 2.1 Контекстне та контейнерне моделювання системи (C4 Model)

<a name="diagram-level1"></a>
### 2.1.1 Діаграма рівня 1 (System Context)

```mermaid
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
### 2.1.2 Діаграма рівня 2 (Container)

```mermaid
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

## 2.2 Компонентне моделювання критичного сервісу системи

<a name="diagram-level3"></a>
### 2.2.1 Діаграма рівня 3 (Component): Backend API, модуль `order`

Для декомпозиції обрано модуль `order` контейнера [Backend API](#diagram-level2): він містить логіку резервування в умовах конкурентного доступу, скінченний автомат станів замовлення та публікацію подій через Transactional Outbox.

```mermaid
flowchart TB
    proxy["<b>Reverse Proxy</b><br/>[Container: Nginx]"]

    subgraph apiB["Backend API [Container: Java 21, Spring Boot 3] — модуль order"]
        subgraph inbound["Вхідний шар (Inbound)"]
            rl["<b>RateLimitFilter</b><br/>[Component: Servlet Filter, Bucket4j]<br/>Token Bucket за IP та обліковим записом"]
            sec["<b>SecurityFilterChain</b><br/>[Component: Spring Security,<br/>OAuth2 Resource Server]<br/>Верифікація JWT, RBAC"]
            ctrl["<b>OrderController</b><br/>[Component: @RestController]<br/>Резервування, оплата, скасування"]
            val["<b>DTO Validation</b><br/>[Component: Jakarta Bean Validation]<br/>Валідація вхідних DTO"]
            err["<b>GlobalExceptionHandler</b><br/>[Component: @RestControllerAdvice]<br/>Problem Details (RFC 9457)"]
        end
        subgraph core["Шар бізнес-логіки (Core)"]
            rsv["<b>ReservationService</b><br/>[Component: @Service]<br/>Резервування, квота, звільнення резерву"]
            ord["<b>OrderService</b><br/>[Component: @Service]<br/>Оплата, переходи станів, видача квитка"]
            dom["<b>Order Domain</b><br/>[Component: OrderStateMachine, QuotaPolicy]<br/>Дозволені переходи станів, квота"]
            job["<b>ReservationExpiryJob</b><br/>[Component: @Scheduled]<br/>Звільнення прострочених резервів"]
            ticket["<b>PurchaseCertificateService</b><br/>[Component: модуль ticket, JCA ECDSA]<br/>Підтвердження покупки, доступ до файлу квитка"]
            payout["<b>PayoutJob</b><br/>[Component: @Scheduled]<br/>Виплата продавцю після payoutDueAt"]
        end
        subgraph outbound["Шар інфраструктури (Outbound)"]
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
    class rl,sec,ctrl,val,err,rsv,ord,dom,job,ticket,payout,lock,repo,outbox,relay,payc,obs container
    class proxy,db,redis,mq,prom container
    class pay ext
    style apiB fill:#ffffff,stroke:#000000,stroke-dasharray:6 4,color:#000000
    style inbound fill:#ffffff,stroke:#666666,color:#000000
    style core fill:#ffffff,stroke:#666666,color:#000000
    style outbound fill:#ffffff,stroke:#666666,color:#000000
```

### 2.2.2 Опис компонентів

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
| PayoutJob | Spring `@Scheduled` | Кожні 5 хв виплачує кошти продавцям за замовленнями, строк виплати яких настав і для яких немає відкритого звернення (алгоритм 2.6.3) | [SRS-FUN-17](srs.md#srs-fun-17), [SRS-FUN-26](srs.md#srs-fun-26) |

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

## 2.3 Документування архітектурних рішень (Architecture Decision Records)

| ID | Рішення | Статус |
|---|---|---|
| [ADR-001](adr/0001-choice-of-technology.md) | Вибір брокера повідомлень для подієвої взаємодії модулів: RabbitMQ | Approved |

## 2.4 Проєктування та моделювання баз даних

Шар збереження даних реалізовано в контейнері [PostgreSQL](#diagram-level2) (PostgreSQL 16, база `app`). Схему спроєктовано в третій нормальній формі (3NF) з одним контрольованим винятком: поле `orders.event_id` дублює зв'язок `listing → ticket → event` для перевірки квоти без трьох об'єднань ([SRS-FUN-14](srs.md#srs-fun-14)). Поле незмінне після створення замовлення, тому аномалії оновлення не виникають. Ролі користувачів зберігаються в Keycloak і в базі `app` не дублюються.

<a name="diagram-erd"></a>
### 2.4.1 Діаграма сутностей і зв'язків (ERD)

```mermaid
erDiagram
    APP_USER ||--o{ TICKET : "sells"
    APP_USER ||--o{ ORDERS : "buys"
    VENUE ||--o{ EVENT : "hosts"
    EVENT ||--o{ TICKET : "includes"
    TICKET ||--|| TICKET_FILE : "stores"
    TICKET ||--o{ LISTING : "is listed as"
    LISTING ||--o{ ORDERS : "is ordered via"
    EVENT ||--o{ ORDERS : "quota scope"
    ORDERS ||--o| PAYMENT : "is charged by"
    ORDERS ||--o| PAYOUT : "is settled by"
    ORDERS ||--o| PURCHASE_CERTIFICATE : "is confirmed by"
    ORDERS ||--o| DISPUTE : "is disputed by"
    APP_USER ||--o{ DISPUTE : "reports"
    TICKET ||--o{ PURCHASE_CERTIFICATE : "is certified by"
    APP_USER ||--o{ PURCHASE_CERTIFICATE : "owns"
    PARTNER ||--o{ EVENT : "organizes"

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

### 2.4.2 Специфікація таблиць

Загальні правила: первинні ключі — `UUID` (генерація на боці застосунку, UUIDv7 для впорядкованої вставки), окрім `audit_log`; усі мітки часу — `TIMESTAMPTZ` в UTC; грошові суми — `NUMERIC(10,2)` з кодом валюти `CHAR(3)` (ISO 4217); статуси — типи `ENUM` PostgreSQL.

**Таблиця 2.1 – app_user**

| Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| id | UUID | PK | Ідентифікатор користувача |
| keycloak_sub | UUID | UNIQUE, NOT NULL | Ідентифікатор `sub` з JWT Keycloak |
| email | VARCHAR(254) | UNIQUE, NOT NULL | Email (максимальна довжина за RFC 5321) |
| display_name | VARCHAR(100) | NOT NULL | Ім'я для відображення |
| status | user_status | NOT NULL, DEFAULT 'ACTIVE' | ACTIVE, BLOCKED, ANONYMIZED ([SRS-FUN-06](srs.md#srs-fun-06), [SRS-FUN-25](srs.md#srs-fun-25)) |
| blocked_until | TIMESTAMPTZ | NULL | Кінець тимчасового блокування ([SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)) |
| created_at, updated_at | TIMESTAMPTZ | NOT NULL | Технічні мітки часу |

**Таблиця 2.2 – venue, event**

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

**Таблиця 2.3 – ticket, ticket_file**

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

**Таблиця 2.4 – listing, orders**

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

**Таблиця 2.5 – payment, payout, purchase_certificate, dispute**

| Таблиця.Поле | Тип | Обмеження | Опис |
|---|---|---|---|
| payment.order_id | UUID | FK, UNIQUE | Оплата покупця (1:0..1) |
| payment.provider_ref | VARCHAR(64) | UNIQUE | Ідентифікатор операції провайдера; дані карток не зберігаються ([SRS-NFR-CMP-02](srs.md#srs-nfr-cmp-02)) |
| payment.idempotency_key | UUID | UNIQUE, NOT NULL | Значення `Idempotency-Key` операції оплати |
| payment.status | payment_status | NOT NULL | CHARGED, REFUNDED, FAILED |
| payout.order_id | UUID | FK, UNIQUE | Виплата продавцю (1:0..1) |
| payout.amount | NUMERIC(10,2) | NOT NULL | Сума до виплати продавцю |
| payout.status, attempts, next_attempt_at | payout_status, SMALLINT, TIMESTAMPTZ | NOT NULL | PENDING, SENT, FAILED; лічильник і час наступної спроби (алгоритм 2.6.3) |
| purchase_certificate.order_id | UUID | FK, UNIQUE | Підтвердження покупки |
| purchase_certificate.ticket_id, owner_id | UUID | FK, NOT NULL | Квиток і власник |
| purchase_certificate.signature | BYTEA | NOT NULL | Підпис ECDSA P-256 у форматі DER ([SRS-NFR-SEC-09](srs.md#srs-nfr-sec-09)) |
| purchase_certificate.revoked_at | TIMESTAMPTZ | NULL | Час відкликання при повторному перепродажу ([SRS-FUN-19](srs.md#srs-fun-19)) |
| dispute.order_id | UUID | FK, UNIQUE | Звернення (одне на замовлення) |
| dispute.reason, status | dispute_reason, dispute_status | NOT NULL | NOT_ADMITTED, INVALID_TICKET, OTHER; OPEN, RESOLVED_REFUND, RESOLVED_REJECTED |
| dispute.description | VARCHAR(2000) | NULL | Опис проблеми |

**Таблиця 2.6 – службові таблиці**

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

### 2.4.3 Ключі Redis

**Таблиця 2.7 – структура ключів Redis**

| Ключ | Значення | TTL | Призначення |
|---|---|---|---|
| `lock:listing:{listingId}` | `orderId` | 600 с | Розподілене блокування резерву ([SRS-FUN-13](srs.md#srs-fun-13)) |
| `rl:ip:{ip}` | `tokens`, `last` | 120 с | Token Bucket за IP-адресою ([SRS-NFR-SEC-05](srs.md#srs-nfr-sec-05)) |
| `rl:res:{userId}` | `tokens`, `last` | 120 с | Token Bucket резервувань облікового запису ([SRS-NFR-SEC-06](srs.md#srs-nfr-sec-06)) |
| `viol:{userId}` | лічильник | 600 с | Кількість перевищень ліміту за вікно 10 хв ([SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)) |

### 2.4.4 План індексування

**Таблиця 2.8 – індекси PostgreSQL**

| Індекс | Тип | Поля / умова | Запит, що оптимізується |
|---|---|---|---|
| ux_ticket_barcode_hash | B-Tree, UNIQUE | `ticket(barcode_hash)` | Контроль дублікатів при розміщенні |
| ux_listing_active_ticket | B-Tree, UNIQUE, частковий | `listing(ticket_id) WHERE status IN ('ACTIVE','RESERVED')` | Одне активне оголошення на квиток |
| ix_ticket_event | B-Tree | `ticket(event_id)` | Вибірка квитків події для каталогу оголошень |
| ix_listing_active_price | B-Tree, частковий | `listing(ticket_id, price) WHERE status = 'ACTIVE'` | Активні оголошення з сортуванням за ціною ([SRS-NFR-PERF-01](srs.md#srs-nfr-perf-01)) |
| ix_event_starts_at | B-Tree | `event(starts_at)`, `event(venue_id)` | Каталог подій із фільтром за датою і містом |
| ux_orders_active_listing | B-Tree, UNIQUE, частковий | `orders(listing_id) WHERE status IN ('CREATED','PAID','DISPUTED','COMPLETED')` | Третій рівень захисту від подвійного продажу на рівні СУБД ([SRS-NFR-INT-01](srs.md#srs-nfr-int-01)) |
| ix_orders_quota | B-Tree, частковий | `orders(buyer_id, event_id) WHERE status IN ('CREATED','PAID','DISPUTED','COMPLETED')` | Перевірка квоти (алгоритм 2.6.1) |
| ix_orders_expiry | B-Tree, частковий | `orders(reserved_until) WHERE status = 'CREATED'` | Звільнення прострочених резервів |
| ix_payout_due | B-Tree, частковий | `payout(next_attempt_at) WHERE status IN ('PENDING','FAILED')` | Вибірка виплат (алгоритм 2.6.3) |
| ix_outbox_unpublished | B-Tree, частковий | `outbox_event(next_attempt_at) WHERE published_at IS NULL` | Вибірка непублікованих подій |
| ix_audit_object | B-Tree | `audit_log(object_type, object_id, created_at)` | Перегляд історії об'єкта адміністратором |

Часткові індекси містять лише рядки в робочих станах, тому їхній розмір не зростає разом з архівом завершених замовлень.

## 2.5 Специфікація міжсервісних контрактів (API)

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

## 2.6 Моделювання логіки критичних вузлів

Позначення: `:=` — присвоювання; `=`, `≠`, `≤`, `≥` — порівняння; `AND`, `OR`, `NOT` — логічні операції; `X[i]` — i-й елемент масиву X; `|X|` — кількість елементів; `now` — поточний час сервера.

<a name="algorithm-reservation"></a>
### 2.6.1 Алгоритм резервування оголошення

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
flowchart TD
    S([Початок]) --> I[/"Ввід: L_id, B_id, K; T := 600 с; Q := 4"/]
    I --> P1["O := OrderRepo.findByIdempotencyKey(K)"]
    P1 --> D1{"O ≠ NULL"}
    D1 -- Так --> D1a{"O.buyerId = B_id"}
    D1a -- Так --> R0[/"Вивід: O, HTTP 201"/]
    D1a -- Ні --> E0[/"Вивід: HTTP 422 (повторне використання K)"/]
    D1 -- Ні --> P2["L := ListingRepo.findById(L_id)"]
    P2 --> D2n{"L = NULL"}
    D2n -- Так --> E1n[/"Вивід: HTTP 404"/]
    D2n -- Ні --> D2{"L.status ≠ ACTIVE"}
    D2 -- Так --> E1[/"Вивід: HTTP 409"/]
    D2 -- Ні --> P3["E := L.ticket.event"]
    P3 --> D3{"E.startsAt ≤ now OR L.ticket.sellerId = B_id"}
    D3 -- Так --> E2[/"Вивід: HTTP 422"/]
    D3 -- Ні --> P4["n := OrderRepo.countActive(B_id, E.id)"]
    P4 --> D4{"n ≥ Q"}
    D4 -- Так --> E3[/"Вивід: HTTP 422 (квота)"/]
    D4 -- Ні --> P5["O_id := UUID(); lockOk := FALSE; redisUp := TRUE"]
    P5 --> P6["lockOk := Redis.SET(lock:listing:L_id, O_id, NX, PX := T·1000); при помилці redisUp := FALSE"]
    P6 --> D5{"redisUp = TRUE AND lockOk = FALSE"}
    D5 -- Так --> E4[/"Вивід: HTTP 409"/]
    D5 -- Ні --> P7["BEGIN; r := UPDATE listing SET status := RESERVED, version := version + 1 WHERE id = L_id AND version = L.version"]
    P7 --> D6{"r = 0"}
    D6 -- Так --> P8["ROLLBACK; IF lockOk = TRUE THEN Redis.DEL(lock:listing:L_id)"]
    P8 --> E5[/"Вивід: HTTP 409"/]
    D6 -- Ні --> P9["INSERT orders(id := O_id, status := CREATED, reservedUntil := now + T, eventId := E.id, idempotencyKey := K); INSERT outbox(OrderCreated)"]
    P9 --> D7{"COMMIT = OK"}
    D7 -- Ні --> P10["ROLLBACK; IF lockOk = TRUE THEN Redis.DEL(lock:listing:L_id)"]
    P10 --> E6[/"Вивід: HTTP 503"/]
    D7 -- Так --> R1[/"Вивід: O, HTTP 201"/]
    R0 --> F([Кінець])
    R1 --> F
    E0 --> F
    E1 --> F
    E1n --> F
    E2 --> F
    E3 --> F
    E4 --> F
    E5 --> F
    E6 --> F
```

**Обробка виняткових ситуацій:**

- **Недоступність Redis:** крок 6 не блокує резервування; цілісність забезпечують оптимістичне блокування (крок 8) і частковий унікальний індекс `ux_orders_active_listing`.
- **Паралельні запити з однаковим `K`:** друга вставка порушує `UNIQUE(idempotency_key)`; помилка перехоплюється, виконується повторне читання за кроком 1.
- **Збій після встановлення блокування:** блокування видаляється на кроках 9 і 11; у разі аварійного завершення процесу воно зникає після TTL.
- **Незавершена оплата:** резерв звільняє ReservationExpiryJob після `reservedUntil` ([SRS-FUN-15](srs.md#srs-fun-15)).

<a name="algorithm-rate-limit"></a>
### 2.6.2 Алгоритм обмеження частоти запитів і блокування облікового запису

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
flowchart TD
    S([Початок]) --> I[/"Ввід: ip, u, c; t := Redis.TIME()"/]
    I --> D0{"u ≠ NULL AND User[u].blockedUntil > t"}
    D0 -- Так --> E0[/"Вивід: HTTP 403"/]
    D0 -- Ні --> P1["K[1] := rl:ip:ip; C[1] := 40; R[1] := 20 с⁻¹; m := 1"]
    P1 --> D1{"c = RESERVE AND u ≠ NULL"}
    D1 -- Так --> P2["K[2] := rl:res:u; C[2] := 5; R[2] := 5/60 с⁻¹; m := 2"]
    D1 -- Ні --> P3["j := 1"]
    P2 --> P3
    P3 --> D2{"j ≤ m"}
    D2 -- Ні --> OK[/"Передача запиту в SecurityFilterChain"/]
    D2 -- Так --> D3{"Redis доступний"}
    D3 -- Ні --> P4["Використати локальний bucket екземпляра; rl_fallback_total := rl_fallback_total + 1"]
    D3 -- Так --> P5["(tok[j], last[j]) := Redis.GET(K[j]); IF NULL THEN tok[j] := C[j], last[j] := t"]
    P4 --> P6
    P5 --> P6["tok[j] := MIN(C[j], tok[j] + (t − last[j]) · R[j]); last[j] := t"]
    P6 --> D4{"tok[j] < 1"}
    D4 -- Ні --> P7["tok[j] := tok[j] − 1; зберегти (tok[j], last[j]) у Redis атомарно (Lua) або в локальному bucket; j := j + 1"]
    P7 --> D2
    D4 -- Так --> P8["retry := CEIL((1 − tok[j]) / R[j])"]
    P8 --> D5{"j = 2"}
    D5 -- Ні --> E1[/"Вивід: HTTP 429, Retry-After := retry"/]
    D5 -- Так --> P9["v := Redis.INCR(viol:u); IF v = 1 THEN Redis.EXPIRE(viol:u, 600)"]
    P9 --> D6{"v ≥ 3"}
    D6 -- Ні --> E1
    D6 -- Так --> P10["User[u].status := BLOCKED; User[u].blockedUntil := t + 900 с; INSERT audit_log(ACCOUNT_BLOCKED)"]
    P10 --> E1
    OK --> F([Кінець])
    E0 --> F
    E1 --> F
```

**Обробка виняткових ситуацій:**

- **Недоступність Redis:** застосовуються локальні bucket'и кожного екземпляра з тими самими параметрами (fail-open з обмеженням); подія фіксується метрикою для Grafana.
- **Гонка паралельних запитів:** зчитування, поповнення і списання токена виконуються одним Lua-скриптом, тому два запити не можуть витратити той самий токен.
- **Розбіжність годинників екземплярів:** час береться з `Redis.TIME()`, а не з годинника екземпляра.
- **Підміна IP-адреси:** заголовок `X-Forwarded-For` приймається лише від Reverse Proxy (довірена мережа Docker).

<a name="algorithm-payout"></a>
### 2.6.3 Алгоритм виплати продавцю після завершення події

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
flowchart TD
    S([Початок: запуск кожні Δ := 300 с]) --> I[/"Ввід: t := now; N := 100; A_max := 5"/]
    I --> D0{"CircuitBreaker(Gateway) = OPEN"}
    D0 -- Так --> F([Кінець])
    D0 -- Ні --> P1["P := SELECT payout p JOIN orders o WHERE o.status = PAID AND o.payoutDueAt ≤ t AND p.status IN (PENDING, FAILED) AND p.nextAttemptAt ≤ t AND NOT EXISTS (OPEN dispute) LIMIT N FOR UPDATE SKIP LOCKED"]
    P1 --> D1{"|P| = 0"}
    D1 -- Так --> F
    D1 -- Ні --> P2["i := 1"]
    P2 --> D2{"i ≤ |P|"}
    D2 -- Ні --> F
    D2 -- Так --> P3["res := Gateway.payout(P[i].orderId, P[i].amount, idempotencyKey := P[i].orderId), timeout := 2 с"]
    P3 --> D3{"res.status = SENT"}
    D3 -- Так --> P4["P[i].status := SENT; Order[P[i].orderId].status := COMPLETED; INSERT outbox(OrderCompleted); COMMIT"]
    D3 -- Ні --> P5["P[i].attempts := P[i].attempts + 1"]
    P5 --> D4{"P[i].attempts ≥ A_max"}
    D4 -- Так --> P6["P[i].status := FAILED; P[i].nextAttemptAt := NULL; INSERT audit_log(PAYOUT_FAILED)"]
    D4 -- Ні --> P7["P[i].status := FAILED; P[i].nextAttemptAt := t + 2^P[i].attempts · 60 с"]
    P4 --> P8["i := i + 1"]
    P6 --> P8
    P7 --> P8
    P8 --> D2
```

**Обробка виняткових ситуацій:**

- **Невідомий результат виклику (тайм-аут):** повторний виклик з тим самим `idempotencyKey` не створює другої виплати на боці провайдера.
- **Звернення, подане під час виплати:** рядок замовлення заблоковано `FOR UPDATE`, тому операція `createDispute` очікує завершення транзакції і після неї отримує стан COMPLETED (HTTP 409 — строк звернення минув).
- **Кілька екземплярів застосунку:** `SKIP LOCKED` виключає обробку однієї виплати двома екземплярами.
- **Тривала недоступність провайдера:** після 5 спроб виплата отримує `nextAttemptAt := NULL` і потребує дії адміністратора; запис потрапляє в журнал аудиту.

## 2.7 Інтеграційний аудит та верифікація цілісності доменів

Перехресно перевірено три артефакти: схему даних ([2.4](#diagram-erd)), контракт [openapi.yaml](./api/openapi.yaml) ([2.5](#25-специфікація-міжсервісних-контрактів-api)) та алгоритми ([2.6](#algorithm-reservation)), а також їх відповідність [SRS](srs.md) і [діаграмі рівня 3](#diagram-level3).

### 2.7.1 Виявлені розбіжності та їх усунення

| № | Тип | Розбіжність | Усунення |
|---|---|---|---|
| 1 | Logic-to-Data | [SRS-FUN-09](srs.md#srs-fun-09) вимагала зберігати штрихкод лише як хеш, тоді як операція `downloadTicketFile` передає покупцю файл квитка: даних для передачі в схемі не було | Додано таблицю `ticket_file` (AES-256-GCM); вимогу SRS-FUN-09 уточнено: хеш — для контролю дублікатів, зашифрований файл — для передачі |
| 2 | Logic-to-API/Data | [SRS-FUN-16](srs.md#srs-fun-16) – [SRS-FUN-18](srs.md#srs-fun-18) містили стан `TICKET_REISSUED` і анулювання QR-коду квитка. Платформа не має доступу до систем організатора і не може анулювати його штрихкод; стан відсутній в `order_status` і в API | Модель розрахунків змінено на утримання коштів до `event.ends_at + 48 год` (стани PAID, DISPUTED, COMPLETED, REFUNDED); QR-код з підписом ECDSA перевизначено як підтвердження покупки для організаторів-партнерів; оновлено SRS (версія 1.1) і діаграму рівня 3 (PurchaseCertificateService, PayoutJob); додано [SRS-FUN-26](srs.md#srs-fun-26) |
| 3 | API-to-Database | `POST /orders/{orderId}/payment` вимагає `Idempotency-Key`, але в таблиці `payment` поля для нього не було | Додано `payment.idempotency_key UUID UNIQUE` |
| 4 | Logic-to-Data | Алгоритм 2.6.3 використовує `P[i].amount`, але таблиця `payout` не містила суми | Додано `payout.amount NUMERIC(10,2)` |
| 5 | API-to-Database | Схема безпеки `partnerApiKey` не мала сховища ключів і зв'язку партнера з подіями | Додано таблицю `partner` (хеш ключа SHA-256) і `event.partner_id` |
| 6 | Logic-to-API | Алгоритм 2.6.1 повертав HTTP 409 для неіснуючого оголошення, контракт передбачає 404 | Алгоритм розділено на перевірки `L = NULL` (404) і `L.status ≠ ACTIVE` (409) |

### 2.7.2 Контрольний перелік узгодженості

| Перевірка | Результат |
|---|---|
| Ідентифікатори: `UUID` у БД ↔ `format: uuid` в API | Узгоджено для всіх сутностей |
| Гроші: `NUMERIC(10,2)` + `CHAR(3)` ↔ `Money.amount` (`^\d{1,8}\.\d{2}$`) + `currency` (`^[A-Z]{3}$`) | Узгоджено |
| Мітки часу: `TIMESTAMPTZ` ↔ `format: date-time` (RFC 3339) | Узгоджено |
| Довжини рядків: `VARCHAR(20/10/10)` місця, `VARCHAR(2000)` опису звернення ↔ `maxLength` в API | Узгоджено |
| Переліки станів: `order_status`, `listing_status`, `dispute_status` ↔ `enum` в API ↔ стани в алгоритмах і SRS-FUN-16 | Узгоджено після усунення розбіжності № 2 |
| Атрибути алгоритму 2.6.1 (`listing.version`, `orders.idempotency_key`, `orders.event_id`, `event.starts_at`, `ticket.seller_id`) | Присутні в схемі |
| Атрибути алгоритму 2.6.2 (`app_user.blocked_until`, `app_user.status`, ключі `rl:*`, `viol:*`) | Присутні в схемі та таблиці ключів Redis |
| Атрибути алгоритму 2.6.3 (`payout.*`, `orders.payout_due_at`, `dispute.status`) | Присутні після усунення розбіжності № 4 |
| HTTP-коди алгоритмів ↔ відповіді в контракті | Узгоджено після усунення розбіжності № 6 |

### 2.7.3 Висновок про готовність до реалізації (Production Readiness Report)

Критичних блокерів (showstoppers) не виявлено. Шість розбіжностей між схемою даних, контрактом API, алгоритмами та SRS усунено; після виправлень кожне поле контракту має відповідне поле в схемі даних з узгодженим типом і розмірністю, а кожен атрибут, використаний в алгоритмах, присутній у схемі. Специфікації придатні для генерації серверних стабів (OpenAPI Generator), міграцій Flyway зі схеми 2.4 і модульних тестів алгоритмів 2.6 за критеріями верифікації SRS.

Залишкові ризики, прийняті свідомо: розгортання на одному VPS без резервування вузлів ([ADR-001](adr/0001-choice-of-technology.md)); розгляд звернень виконується адміністратором вручну, система лише фіксує результат ([SRS-FUN-26](srs.md#srs-fun-26)).
