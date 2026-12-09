# NeoWallet Core — Kiến trúc hệ thống (Microservices)

> **Quyết định (2026-12-09):** đổi từ modular monolith sang **microservices**
> ngay từ đầu, theo hướng sát thực tế. File này là nguồn chính cho kiến trúc.
> Nghiệp vụ & luồng chi tiết: `BUSINESS_SPEC.md`. Việc cần làm: `CHECKLIST.md`.
> Giới hạn pháp lý/thực tế: `LIMITATIONS.md`.
>
> Tài liệu tham khảo đã review: *"Designing a Digital Wallet System"* (Arvind
> Kumar, Medium, 03/2026). Mục 9 ghi lại những gì lấy từ bài và những gì cố ý
> làm khác.

---

## 1. Nguyên tắc kiến trúc (đọc trước khi code bất cứ thứ gì)

1. **Tiền chỉ nằm ở một nơi: `ledger-service`.** Mọi số dư, bút toán đều do
   ledger sở hữu. Chuyển tiền A→B nằm gọn trong **một DB transaction** của
   ledger → ACID thật, không cần saga cho phần tiền nội bộ. Đây là cách các
   core banking/ví thật làm; chia số dư ra nhiều service là lỗi thiết kế kinh điển.
2. **Saga chỉ dùng cho phần đi ra ngoài ledger**: kiểm tra rủi ro, giữ hạn mức,
   gọi cổng thanh toán/ngân hàng (giả lập). Điều phối kiểu **orchestration**
   tại `payment-service` (state machine lưu trong DB).
3. **Database-per-service.** Không service nào đọc DB của service khác. Cần dữ
   liệu → gọi API hoặc tự dựng bản sao (read model) từ event.
4. **Idempotency ở mọi ranh giới**: client → payment (Idempotency-Key),
   payment → ledger (journal key = paymentId), PSP webhook (eventId),
   Kafka consumer (bảng `processed_event`).
5. **Transactional outbox** cho mọi event: event ghi cùng transaction với dữ
   liệu nghiệp vụ, relay đẩy lên Kafka sau. Không bao giờ "commit xong rồi
   publish" trực tiếp.
6. **Tiền là `long` đơn vị nhỏ nhất** (VND: đồng) + mã tiền tệ. Không `double`,
   không `DECIMAL(15,2)`.
7. **Ledger append-only.** Không UPDATE/DELETE bút toán. Sửa sai = bút toán đảo.
8. **Không gọi hệ thống bên ngoài khi đang giữ DB transaction/lock.**

---

## 2. Sơ đồ tổng thể

```mermaid
flowchart LR
    C[Client\nSwagger/Postman/Web] --> GW[api-gateway\nSpring Cloud Gateway\nJWT check, rate limit]

    GW --> ID[identity-service]
    GW --> PAY[payment-service\norchestrator]
    GW --> LED[ledger-service\nwallet + ledger]
    GW --> RISK[risk-service]
    GW --> REC[reconciliation-service]
    GW --> AUD[audit-service]

    PAY -- REST sync --> RISK
    PAY -- REST sync --> LED
    PAY -- REST --> PSP[bank-simulator\nPSP + bank giả lập]
    PSP -- webhook HMAC --> PAY

    ID & PAY & LED & RISK -- outbox --> K[(Kafka)]
    K --> NOTI[notification-service]
    K --> AUD
    K --> REC
    K --> RISK
    K --> LED
    NOTI -- task queue --> MQ[(RabbitMQ\nretry + DLQ)]
    MQ --> NOTI
    NOTI --> MAIL[Mailpit\nemail giả]

    RISK --- R[(Redis)]
    GW --- R
```

Mỗi service có **schema/DB Postgres riêng** (local: 1 container Postgres, nhiều database).

---

## 3. Danh sách service

| Service | Port | Trách nhiệm | Dữ liệu sở hữu | Ghi chú |
|---|---|---|---|---|
| `api-gateway` | 8080 | Routing, verify JWT (JWKS), rate limit theo user/IP, gắn `X-Request-Id`, CORS | — (Redis cho rate limit) | Spring Cloud Gateway |
| `identity-service` | 8081 | Đăng ký, đăng nhập, refresh token, đổi mật khẩu, PIN giao dịch, role, KYC level (giả lập), khóa user | `identity_db`: users, credentials, refresh_tokens, kyc_profiles | Tự phát JWT RS256 + endpoint `/.well-known/jwks.json` |
| `ledger-service` | 8082 | Ví (account), số dư, journal/posting double-entry, freeze/unfreeze ví, lịch sử giao dịch, kiểm tra cân sổ hằng đêm | `ledger_db`: accounts, journals, postings, outbox, processed_event | **Trái tim hệ thống** |
| `payment-service` | 8083 | API nạp/rút/chuyển, Idempotency-Key, saga state machine, nhận webhook PSP, job xử lý giao dịch treo | `payment_db`: payments, payment_steps, idempotency_records, outbox | Orchestrator |
| `risk-service` | 8084 | Fraud rule, hạn mức theo KYC, giữ/nhả hạn mức (reservation), hàng đợi review | `risk_db`: rules, decisions, reviews; Redis: velocity counters, limit reservations | Đọc KYC level từ event identity |
| `notification-service` | 8085 | Nhận event → tạo task gửi → gửi email/in-app/webhook, retry + DLQ | `notification_db`: templates, notifications, webhook_endpoints | Kafka in, RabbitMQ nội bộ |
| `audit-service` | 8086 | Lưu audit log append-only (ai làm gì, lúc nào), hash-chain chống sửa | `audit_db` | Chỉ ADMIN đọc |
| `reconciliation-service` | 8087 | Import CSV sao kê từ bank-simulator, so khớp với payment, báo cáo lệch | `recon_db`: statements, statement_lines, recon_results | Read model payment từ Kafka |
| `bank-simulator` | 8090 | Giả lập PSP (checkout nạp tiền) + ngân hàng (chi hộ/rút), độ trễ, lỗi ngẫu nhiên, webhook ký HMAC, xuất CSV sao kê | `banksim_db` | Thay cho cổng thanh toán thật (xem `LIMITATIONS.md`) |

Admin không phải service riêng: các endpoint `/admin/**` nằm ở từng service,
bảo vệ bằng role `ADMIN`/`SUPPORT`/`RISK`. Admin portal (frontend) là stretch.

**Hạ tầng:** PostgreSQL 18 (5432), Kafka KRaft (9092), RabbitMQ (5672/15672),
Redis (6379), Mailpit (8025), Prometheus (9090), Grafana (3000), Tempo, Loki.
Keycloak (8180) chỉ ở giai đoạn stretch.

---

## 4. Giao tiếp giữa các service

| Kiểu | Dùng khi | Công nghệ |
|---|---|---|
| **Sync REST** | Cần kết quả ngay trên luồng của user: payment → risk (assess), payment → ledger (post journal), payment → bank-simulator | Spring `RestClient` / HTTP Interface + **Resilience4j** (timeout, retry chỉ cho call idempotent, circuit breaker) |
| **Async event (Kafka)** | Thông báo "đã xảy ra": UserRegistered, PaymentSucceeded, JournalPosted, WalletFrozen… Fan-out cho nhiều consumer | Spring Kafka, outbox relay, JSON có `schemaVersion` |
| **Task queue (RabbitMQ)** | Công việc cần retry có độ trễ, DLQ: gửi email, gửi webhook | Spring AMQP, TTL + dead-letter exchange |
| **Webhook vào** | PSP/bank báo kết quả | HMAC-SHA256 signature + timestamp chống replay |

### Kafka topics (key = id thực thể để giữ thứ tự)

| Topic | Producer | Event | Consumer |
|---|---|---|---|
| `identity.user.v1` | identity | `UserRegistered`, `UserLocked`, `KycLevelChanged` | ledger (tạo ví), risk, audit, notification |
| `payment.payment.v1` | payment | `PaymentCreated`, `PaymentSucceeded`, `PaymentFailed`, `PaymentPendingReview` | notification, audit, reconciliation, risk |
| `ledger.journal.v1` | ledger | `JournalPosted`, `WalletFrozen`, `WalletUnfrozen`, `BalanceMismatchDetected` | audit, notification |
| `risk.decision.v1` | risk | `RiskReviewOpened`, `RiskReviewResolved` | payment (tiếp tục saga), audit |

Header bắt buộc: `eventId`, `eventType`, `occurredAt`, `traceparent`.

---

## 5. Mô hình ledger (ledger-service)

### Account
- Loại `USER_WALLET` (1 ví / user / tiền tệ), `SYSTEM`.
- Tài khoản hệ thống: `EXTERNAL_FUNDING` (tiền vào từ PSP), `WITHDRAWAL_CLEARING`
  (tiền đang trên đường ra ngân hàng), `EXTERNAL_PAYOUT` (tiền đã ra), `FEE_REVENUE`.
- Cột: `id (uuid v7)`, `owner_user_id`, `type`, `currency`, `balance bigint`,
  `status (ACTIVE/FROZEN/CLOSED)`, `version`, `created_at`.
- `CHECK (balance >= 0)` cho `USER_WALLET`.

### Journal & Posting
- `journal`: `id`, `journal_key` (**UNIQUE** — = paymentId), `type`, `created_at`.
- `posting`: `id`, `journal_id`, `account_id`, `amount bigint` (có dấu),
  `balance_after`, `created_at`.
- Bất biến: tổng `amount` mỗi journal = 0; `account.balance` = tổng posting;
  tổng mọi balance toàn hệ thống = 0.

### Quy trình post journal (1 transaction)
1. `INSERT journal` — nếu trùng `journal_key` → trả kết quả cũ (idempotent).
2. `SELECT … FROM account WHERE id IN (…) ORDER BY id FOR UPDATE`.
3. Kiểm tra status (FROZEN → lỗi), số dư đủ.
4. `INSERT posting` × n, `UPDATE account SET balance = …`.
5. `INSERT outbox (JournalPosted)`.
6. Commit.

Job hằng đêm: so `balance` với `SUM(posting)` → lệch thì phát
`BalanceMismatchDetected` + alert critical.

---

## 6. Saga trong payment-service

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> RISK_CHECK
    RISK_CHECK --> REJECTED: risk REJECT
    RISK_CHECK --> PENDING_REVIEW: risk REVIEW
    PENDING_REVIEW --> REJECTED: admin từ chối
    PENDING_REVIEW --> LEDGER_POSTING: admin duyệt
    RISK_CHECK --> LEDGER_POSTING: APPROVE (đã giữ hạn mức)
    LEDGER_POSTING --> SUCCEEDED: transfer
    LEDGER_POSTING --> AWAITING_EXTERNAL: withdraw (tiền đã vào CLEARING)
    LEDGER_POSTING --> FAILED: không đủ tiền / ví bị khóa → nhả hạn mức
    AWAITING_EXTERNAL --> SUCCEEDED: bank OK → CLEARING→PAYOUT
    AWAITING_EXTERNAL --> REVERSED: bank lỗi → CLEARING→ví, nhả hạn mức
    REJECTED --> [*]
    SUCCEEDED --> [*]
    FAILED --> [*]
    REVERSED --> [*]
```

- Mỗi bước lưu vào `payment_steps` trước khi gọi đi → crash giữa chừng thì job
  **recovery** (mỗi 30s, `FOR UPDATE SKIP LOCKED`) chạy lại bước dở dang.
- Gọi ledger bị timeout → **không** đánh FAILED; retry với cùng `journal_key`
  (an toàn vì idempotent) hoặc `GET /journals/{key}`.
- Nạp tiền (top-up) có luồng riêng: `CREATED → AWAITING_PAYMENT → SUCCEEDED/FAILED/EXPIRED`
  (chi tiết trong `BUSINESS_SPEC.md`).

---

## 7. Bảo mật

- **Xác thực:** identity phát access token JWT RS256 (15 phút) + refresh token
  (7 ngày, lưu hash, rotate mỗi lần dùng, phát hiện reuse → thu hồi cả family).
- **Mỗi service là resource server** tự verify JWT qua JWKS (không chỉ tin gateway — zero trust).
- **Phân quyền:** `USER`, `SUPPORT`, `RISK`, `ADMIN`. User chỉ thao tác ví của chính mình
  (kiểm tra `sub` == owner trong ledger/payment).
- **PIN giao dịch** 6 số (hash BCrypt/Argon2), sai 5 lần → khóa PIN 30 phút.
- **Service-to-service:** forward token của user; job nội bộ dùng client-credentials
  token do identity phát (scope `internal`).
- Webhook: HMAC-SHA256 + timestamp ±5 phút + lưu eventId chống replay.
- Secret qua biến môi trường / `.env` (không commit); prod: AWS Secrets Manager.
- Rate limit ở gateway (Redis token bucket): ví dụ 10 req/s/user, 5 req/phút cho `/auth/login`.
- Dữ liệu nhạy cảm (số TK ngân hàng): mã hóa AES-GCM ở tầng ứng dụng, chỉ hiển thị 4 số cuối.

---

## 8. Observability

- **Metrics:** Micrometer → Prometheus → Grafana. Bắt buộc: tỷ lệ thành công giao dịch,
  latency p95/p99, số payment kẹt > 5 phút, lag Kafka consumer, DLQ size, lock wait.
- **Alert critical:** `BalanceMismatchDetected`, tổng balance hệ thống ≠ 0,
  success rate < 99%, DLQ > 0 trong 10 phút.
- **Tracing:** Micrometer Tracing + OpenTelemetry → Tempo; `traceparent` truyền qua HTTP và header Kafka.
- **Logging:** JSON (Logback/ECS format) → Loki, luôn có `traceId`, `userId`, `paymentId`.
  Không log token, PIN, số TK đầy đủ.
- **Health:** Actuator liveness/readiness (dùng cho Docker/K8s).

---

## 9. So với bài viết tham khảo

### Lấy từ bài
- Thao tác số dư ACID: lock row → kiểm tra → cập nhật → ghi ledger → commit.
- Khóa 2 ví theo thứ tự cố định để tránh deadlock.
- Không bao giờ dùng số dư cache để duyệt giao dịch trừ tiền.
- Top-up là state machine, callback idempotent, chỉ cộng tiền 1 lần.
- Rút tiền thất bại → bút toán bù (compensation).
- Tách service theo chức năng (wallet/top-up/transfer/withdraw/limit/compliance)
  → gom lại thành ledger/payment/risk cho hợp lý.
- Bộ metric + alert "balance discrepancy", SLO.
- Phân vùng bảng posting theo tháng (stretch).

### Cố ý làm khác
| Bài viết | Vấn đề | NeoWallet |
|---|---|---|
| Ledger 1 dòng/ví, không có tài khoản đối ứng | Không phải double-entry, nạp tiền "tự sinh" ra tiền | Double-entry với tài khoản hệ thống |
| Redis distributed lock + DB lock | Thừa; lock TTL không an toàn (GC pause, không fencing) | Chỉ lock DB trong ledger-service (tiền ở 1 DB nên đủ) |
| Idempotency key do server sinh, lưu Redis 24h | Retry sinh key mới → vô dụng; không atomic với giao dịch | Client gửi key; lưu Postgres UNIQUE cùng transaction |
| `DECIMAL(15,2)`, id `VARCHAR`, cú pháp MySQL | VND không có số lẻ; chậm; sai DB | `bigint` minor unit, UUID v7, Postgres + Flyway |
| "Gửi notify async sau khi thành công" | Mất event khi crash | Transactional outbox |
| Đếm hạn mức bằng cột `current_usage` | Race, quên reset | Reservation nguyên tử trong Redis (Lua) + đối chiếu từ event |
| Số TK ngân hàng lưu plain text | Rủi ro dữ liệu cá nhân | Mã hóa + mask |
| Sharding, read replica, 15k TPS, chi phí $20k/tháng | Không cần ở quy mô này | Viết mục "How it scales" trong README |

---

## 10. Công nghệ

| Hạng mục | Lựa chọn |
|---|---|
| Ngôn ngữ | **Java 25 LTS** (record, sealed + pattern matching, virtual threads) |
| Framework | **Spring Boot 4.x**, Spring Cloud (bản tương thích Boot 4 — xem bảng compatibility trên spring.io) |
| Build | Maven multi-module (parent pom + `services/*` + `libs/*`) |
| API | REST, springdoc-openapi, RFC 9457 Problem Details cho lỗi |
| Data | PostgreSQL 18 (có sẵn `uuidv7()`), Spring Data JPA, Flyway; jOOQ cho report (optional) |
| Messaging | Kafka (event), RabbitMQ (task queue) |
| Cache/limit | Redis (rate limit, velocity, reservation), Caffeine (cache local cho config/rule) |
| Resilience | Resilience4j |
| Security | Spring Security, OAuth2 Resource Server, Nimbus JOSE (JWT), Argon2/BCrypt |
| Test | JUnit 5, Mockito, AssertJ, **Testcontainers**, Awaitility, WireMock, Spring Cloud Contract hoặc Pact (contract test), ArchUnit |
| Observability | Micrometer, Prometheus, Grafana, OpenTelemetry, Tempo, Loki |
| Load test | k6 hoặc Gatling |
| Container | Docker, Docker Compose; Kubernetes (kind/k3d local) + Helm; image `eclipse-temurin:25-jre` |
| CI/CD | GitHub Actions → GHCR; (stretch) ArgoCD |
| Môi trường & cloud | local → CI → staging → production (xem `RELEASE_PLAN.md`); VM Oracle Cloud Always Free/VPS + k3s; AWS chỉ cho đợt demo, có budget alert |
| Frontend (stretch) | React + TypeScript, Next.js, TailwindCSS + shadcn/ui, TanStack Query, Zustand, React Hook Form + Zod |

---

## 11. Cấu trúc dự án

### 11.1 Quy ước đặt tên

| Thứ | Quy ước | Ví dụ |
|---|---|---|
| groupId | `com.oabga.neopay` (chung cho mọi module) | |
| artifactId | chữ thường, gạch ngang; trùng tên thư mục | `ledger-service`, `common-web` |
| Version | Chung 1 version cho cả repo, kế thừa từ parent | `0.1.0-SNAPSHOT` |
| Base package service | `com.oabga.neopay.<tên ngắn>` | `com.oabga.neopay.ledger` |
| Base package lib | `com.oabga.neopay.common.<tên>` | `com.oabga.neopay.common.web` |
| Class main | `<Tên>Application` | `LedgerApplication` |
| Database | `<tên ngắn>_db`, user DB riêng | `ledger_db` / user `ledger` |
| Kafka topic | `<service>.<aggregate>.v<n>` | `payment.payment.v1` |
| Flyway | `V<n>__<mô_tả>.sql`, không sửa file đã chạy | `V1__create_account.sql` |
| Test | Unit: `*Test`; integration (Testcontainers): `*IT` | `TransferConcurrencyIT` |

### 11.2 Cây thư mục repo

```
NeoPay-Platform/
├── pom.xml                         # parent: Boot 4.2 parent, Java 25, Spring Cloud BOM, enforcer
├── mvnw, mvnw.cmd, .mvn/wrapper/   # Maven Wrapper (mvn wrapper:wrapper)
├── CLAUDE.md
├── README.md
├── .gitignore  .gitattributes  .editorconfig
├── .env.example                    # mẫu biến môi trường (.env thật không commit)
├── .github/workflows/ci.yml        # mvn -B verify
│
├── libs/                           # CHỈ code kỹ thuật dùng chung, không logic nghiệp vụ
│   ├── common-money/               # record Money(long amount, Currency currency)
│   ├── common-web/                 # Problem Details, X-Request-Id filter, JWT resource-server config
│   ├── common-outbox/              # bảng outbox + relay poller (Stage 1)
│   └── event-contracts/            # record event + schemaVersion (chỉ data, không logic)
│
├── services/
│   ├── api-gateway/                # Stage 1
│   ├── identity-service/           # Stage 1
│   ├── ledger-service/             # Stage 2
│   ├── payment-service/            # Stage 3
│   ├── bank-simulator/             # Stage 3
│   ├── notification-service/       # Stage 4
│   ├── audit-service/              # Stage 4
│   ├── risk-service/               # Stage 5
│   └── reconciliation-service/     # Stage 6
│
├── infra/
│   ├── docker-compose.yml          # postgres, kafka, redis, mailpit (rabbitmq từ Stage 4)
│   ├── docker-compose.apps.yml     # toàn hệ thống ở local (Stage 8)
│   ├── docker-compose.obs.yml      # prometheus, grafana, tempo, loki (Stage 7)
│   ├── postgres/init.sql           # CREATE DATABASE + USER cho từng service
│   └── grafana/dashboards/
├── deploy/                         # manifest/Helm cho staging (Stage 3.5) & production (Stage 8)
├── loadtest/                       # k6 scripts (Stage 7)
└── docs/
    └── adr/                        # 0001-money-lives-only-in-ledger.md, ...
```

Chỉ tạo thư mục khi tới Stage cần nó. Mỗi module mới phải được thêm vào
`<modules>` của parent pom.

### 11.3 Cấu trúc bên trong 1 service (ví dụ ledger-service)

```
services/ledger-service/
├── pom.xml                                  # parent = neopay-platform, chỉ khai báo dependency cần dùng
├── Dockerfile                               # Stage 3.5
└── src/
    ├── main/java/com/oabga/neopay/ledger/
    │   ├── LedgerApplication.java
    │   ├── api/                             # tầng HTTP: chỉ nhận/trả, không chứa nghiệp vụ
    │   │   ├── WalletController.java
    │   │   ├── internal/JournalController.java   # /internal/** cho service khác gọi
    │   │   ├── admin/AdminWalletController.java  # /admin/**
    │   │   └── dto/                         # request/response là record
    │   ├── application/                     # use case, ranh giới @Transactional
    │   │   ├── PostJournalService.java
    │   │   └── WalletQueryService.java
    │   ├── domain/                          # entity, value object, quy tắc nghiệp vụ, exception nghiệp vụ
    │   │   ├── Account.java  Journal.java  Posting.java
    │   │   ├── AccountStatus.java
    │   │   └── InsufficientFundsException.java
    │   └── infrastructure/                  # mọi thứ "nói chuyện với bên ngoài"
    │       ├── persistence/                 # Spring Data repository, query khóa FOR UPDATE
    │       ├── messaging/                   # Kafka consumer/producer, outbox relay
    │       ├── client/                      # RestClient gọi service khác (nếu có)
    │       └── config/                      # @Configuration: security, kafka, jackson...
    ├── main/resources/
    │   ├── application.yml                  # cấu hình chung, đọc secret từ biến môi trường
    │   ├── application-local.yml            # chạy trên máy (localhost:5432...)
    │   └── db/migration/V1__....sql         # Flyway
    └── test/java/com/oabga/neopay/ledger/
        ├── domain/AccountTest.java          # unit test, không Spring
        ├── application/PostJournalServiceIT.java     # Testcontainers Postgres
        └── TransferConcurrencyIT.java       # test bất biến + đồng thời
```

Quy tắc phụ thuộc giữa các tầng (sau này kiểm bằng ArchUnit):

```
api ──► application ──► domain ◄── infrastructure
```

- `domain` không import `api`, `infrastructure`, Spring Web, Kafka.
- `api` không gọi thẳng repository, phải đi qua `application`.
- **Thực dụng:** cho phép annotation JPA (`@Entity`) nằm trong `domain`, để không
  phải viết 2 bộ model + mapper. Đây là "hexagonal-lite", đủ sạch cho project
  cỡ này, và là trade-off nói được khi phỏng vấn.

### 11.4 Cấu hình & profile

| Profile | Dùng khi | Nguồn cấu hình |
|---|---|---|
| (mặc định) | Docker / K8s | Biến môi trường (`DB_URL`, `DB_PASSWORD`, `KAFKA_BOOTSTRAP`...) |
| `local` | Chạy service trong IntelliJ, hạ tầng trong Docker | `application-local.yml` + `.env` |
| test | Integration test | Testcontainers + `@ServiceConnection` (không hard-code port) |

Không bao giờ ghi mật khẩu thật vào `application*.yml`. Chỉ ghi `${DB_PASSWORD}`.

### 11.5 Quản lý dependency

- Version do **parent pom** quản lý (Spring Boot BOM + Spring Cloud BOM). Module
  con **không ghi version** cho thư viện đã được quản lý.
- Thư viện ngoài BOM (springdoc, ...) khai báo version **1 lần** trong
  `<dependencyManagement>` của parent, qua `<properties>`.
- Lib dùng chung (`libs/*`) chỉ phụ thuộc thứ tối thiểu; service không phụ
  thuộc lẫn nhau (service A **không bao giờ** là dependency Maven của service B).

---

## 12. Lưu ý thực tế khi chạy trên laptop Windows

- 9 JVM + Kafka + Postgres + RabbitMQ + Redis + Grafana stack ≈ 8–12 GB RAM.
  Cần **≥16 GB RAM**, Docker Desktop dùng WSL2.
- Giới hạn heap mỗi service (`-Xmx256m`), dùng Compose **profiles** để chỉ bật
  những service đang làm.
- Có thể chạy service đang code trong IntelliJ, còn lại chạy trong Docker.
