# NeoWallet Core — Checklist việc cần làm

> Đánh dấu `[x]` khi xong. Mỗi Stage có **Definition of Done (DoD)** — chưa đạt
> DoD thì chưa sang Stage sau. Làm ít service trước, chạy end-to-end rồi mới thêm.
> Tham chiếu: `ARCHITECTURE.md` (kỹ thuật), `BUSINESS_SPEC.md` (UC-xx, BR-xx),
> `LIMITATIONS.md` (giới hạn), `RELEASE_PLAN.md` (môi trường, tag, ước tính giờ,
> lịch), `GIT_WORKFLOW.md` (branch/PR). Mỗi Stage kết thúc bằng **1 release có tag**.

## Tiến độ tổng

| ✓ | Stage | Học được gì | Service mới | Giờ KH | Tag |
|---|---|---|---|---|---|
| [ ] | −1 Chuẩn bị | Môi trường, tài khoản, kiến thức nền | — | 12 | — |
| [ ] | 0 Khung dự án | Maven multi-module, Docker Compose, Flyway, CI | (khung) | 30 | `v0.1.0` |
| [ ] | 1 Identity | Spring Security, JWT/JWKS, gateway, outbox, Kafka producer | identity, api-gateway | 55 | `v0.2.0` |
| [ ] | 2 Ledger — **lõi** | Double-entry, ACID, lock, deadlock, Testcontainers, consumer idempotent | ledger | 70 | `v0.3.0` |
| [ ] | 3 Payment | Idempotency, saga, Resilience4j, webhook HMAC, recovery job | payment, bank-simulator | 95 | `v0.4.0-alpha.1` |
| [ ] | 3.5 Staging & Alpha → 🎯 MVP lõi | Docker image, CD, môi trường staging, smoke test, rollback | — | 30 | `v0.4.0` |
| [ ] | 4 Event-driven | Fan-out, RabbitMQ retry/DLQ, audit hash chain | notification, audit | 50 | `v0.5.0` |
| [ ] | 5 Risk | Rule engine, Redis Lua, reservation/compensation | risk | 55 | `v0.6.0` |
| [ ] | 6 Admin & recon → 🎯 Feature complete | Batch import, đối soát, RBAC | reconciliation | 40 | `v0.7.0` |
| [ ] | 7 Observability | Metrics/log/trace, SLO, contract test, ArchUnit, k6 | — | 55 | `v1.0.0-beta.1` |
| [ ] | Beta (2 tuần) | Làm việc với người dùng thử, phân loại bug | — | 20 | `v1.0.0-beta.N` |
| [ ] | 8 Production & GA → 🎯 GA | Helm/K8s, production, go/no-go, feature flag | — | 50 | `v1.0.0-rc.N` → `v1.0.0` |
| [ ] | Hoàn thiện CV | README, ADR, video, bài viết | — | 20 | — |
| [ ] | 9 Stretch | Keycloak, Debezium, multi-currency, QR, VNPAY sandbox, frontend | tùy chọn | 155–235 | `v1.1.0`… |

Testing không phải Stage riêng: Stage nào cũng tự có test. Cách verify chung:
`docker compose -f infra/docker-compose.yml up -d` → chạy service (IntelliJ hoặc
`mvn -pl services/<name> spring-boot:run`) → `mvn verify` (cần Docker).

---

## Stage −1 — Chuẩn bị môi trường & tài khoản

### Máy
- [x] JDK 25 (đã có `25.0.5`)
- [x] Sửa `pom.xml` thành parent pom Java 25 (Boot 4.2.0, Spring Cloud 2026.0.0)
- [x] Maven 3.9+ (đã có 3.9.16)
- [ ] IntelliJ IDEA, plugin: Docker, Database Tools, .env files
- [ ] Bật **WSL2** + **Docker Desktop**; cấu hình `.wslconfig` cho Docker ≥ 8 GB RAM
- [ ] Cấu hình git theo `GIT_WORKFLOW.md` mục 2.1 (`core.autocrlf false`, `pull.rebase`...)
- [ ] Cài GitHub CLI: `winget install GitHub.cli` → `gh auth login`
- [ ] Cài đặt repo GitHub theo `GIT_WORKFLOW.md` mục 2.2–2.4 (squash only, ruleset `main`, secret scanning, labels, milestones, Project có Iteration 2 tuần, template PR/Issue)
- [ ] Postman hoặc Bruno; DBeaver (hoặc dùng IntelliJ Database)
- [ ] k6 (load test, dùng từ Stage 7)

### Tài khoản (miễn phí)
- [ ] GitHub (repo public cho CV) + bật GitHub Actions
- [ ] GHCR (đi kèm GitHub) để lưu Docker image
- [ ] (Stage 8) AWS — **bật Budgets alert trước tiên**, bật MFA cho root
- [ ] (Optional) VNPAY sandbox / SePay sandbox — xem `LIMITATIONS.md` mục 3
- [ ] (Optional) ngrok hoặc Cloudflare Tunnel — nhận webhook sandbox thật

### Kiến thức cần đọc trước (mỗi mục 1–2 giờ)
- [ ] Double-entry bookkeeping cơ bản (debit/credit, tài khoản đối ứng)
- [ ] ACID, isolation level trong Postgres, `SELECT … FOR UPDATE`, deadlock
- [ ] Microservices: database-per-service, sync vs async, saga, outbox
- [ ] Docker & Docker Compose cơ bản

---

## Stage 0 — Khung dự án & hạ tầng local

- [x] Parent `pom.xml` (packaging `pom`): Java 25, Spring Boot 4.2 parent, Spring Cloud BOM, enforcer
- [ ] Maven Wrapper: `mvn wrapper:wrapper` (commit `mvnw`, `mvnw.cmd`, `.mvn/`)
- [ ] `.gitattributes`, `.editorconfig`
- [ ] Tạo module: `libs/common-money`, `libs/common-web`, `services/identity-service` (khung). Service khác tạo ở Stage của nó (ARCHITECTURE 11.2)
- [ ] `infra/docker-compose.yml`: PostgreSQL 18, Kafka (KRaft), Redis, Mailpit (RabbitMQ thêm ở Stage 4)
- [ ] `infra/postgres/init.sql`: tạo `identity_db`, `ledger_db`, `payment_db`, `banksim_db` + user riêng mỗi DB
- [ ] identity-service khung: Actuator health, springdoc Swagger UI, Flyway, profile `local`
- [ ] `common-web`: Problem Details (RFC 9457), filter `X-Request-Id`, format log JSON
- [ ] `common-money`: `record Money(long amount, Currency currency)` + test
- [x] `.gitignore` có `.env`, `target/`
- [ ] Tạo `.env.example`
- [ ] GitHub Actions: `./mvnw -B verify` trên mỗi push/PR; bật check bắt buộc trong ruleset
- [ ] README: mô tả, sơ đồ, cách chạy

**DoD:** `docker compose up` + chạy identity-service → `/actuator/health` = UP; CI xanh. **Release `v0.1.0`.**

---

## Stage 1 — identity-service + api-gateway

- [ ] Entity User, Flyway migration, `status`, `kycLevel`, `roles`
- [ ] UC-01 Đăng ký (hash Argon2/BCrypt, validation) — chưa cần email xác thực (thêm ở Stage 4)
- [ ] UC-02 Login → JWT RS256 access token; refresh token lưu hash + rotate + phát hiện reuse
- [ ] Endpoint JWKS `/.well-known/jwks.json`
- [ ] UC-03 PIN giao dịch + `POST /internal/pin/verify`
- [ ] Role `USER/SUPPORT/RISK/ADMIN`; seed 1 admin qua Flyway (mật khẩu đọc từ env)
- [ ] Outbox table + relay → Kafka `identity.user.v1` (`UserRegistered`)
- [ ] api-gateway: route `/api/v1/auth/**`, `/api/v1/users/**`; verify JWT; rate limit login bằng Redis
- [ ] Test: unit (service), integration (Testcontainers Postgres), test security (401/403)

**DoD:** Đăng ký → login qua gateway → gọi `/users/me` có token thành công, không token bị 401; event `UserRegistered` xuất hiện trên Kafka. **Release `v0.2.0`.**

---

## Stage 2 — ledger-service (phần quan trọng nhất)

- [ ] Thiết kế bảng `account`, `journal`, `posting`, `outbox`, `processed_event` (viết ra giấy trước, review với Claude)
- [ ] Seed tài khoản hệ thống: `EXTERNAL_FUNDING`, `WITHDRAWAL_CLEARING`, `EXTERNAL_PAYOUT`, `FEE_REVENUE`
- [ ] Consumer `UserRegistered` → tạo ví (idempotent theo userId, bảng `processed_event`)
- [ ] `POST /internal/journals` (key UNIQUE, lock theo thứ tự id, kiểm tra status & số dư, ghi posting, outbox `JournalPosted`)
- [ ] `GET /internal/journals/{key}`
- [ ] UC-05 `GET /wallets/me`, lịch sử với **keyset pagination**
- [ ] Freeze/unfreeze ví (admin) — BR-03
- [ ] Job kiểm tra cân sổ (balance = Σ posting; tổng hệ thống = 0)
- [ ] **Test bất biến** (Testcontainers):
  - [ ] Mọi journal có Σ amount = 0
  - [ ] Gửi cùng `journal_key` 2 lần → chỉ 1 journal
  - [ ] 100 thread chuyển qua lại giữa 2–5 ví đồng thời → không âm, không lệch, không deadlock treo
  - [ ] Ví FROZEN không bị trừ
- [ ] So sánh & ghi lại (README/blog): pessimistic lock vs optimistic `@Version` vs `UPDATE … WHERE balance >= x`

**DoD:** Tất cả test bất biến xanh; giải thích được bằng lời vì sao không có race condition. **Release `v0.3.0`.**

---

## Stage 3 — payment-service + bank-simulator (luồng tiền end-to-end)

- [ ] payment: bảng `payments`, `payment_steps`, `idempotency_records`, `outbox`
- [ ] Idempotency-Key (BR-02): lưu cùng transaction, hash body, 400/422 đúng spec
- [ ] UC-07 Chuyển tiền (chưa có risk: tạm thời APPROVE luôn) + verify PIN qua identity
- [ ] Gọi ledger bằng `RestClient` + Resilience4j (timeout 2s, retry vì idempotent, circuit breaker)
- [ ] Xử lý timeout ledger → retry cùng key / query journal (không đánh FAILED bừa)
- [ ] bank-simulator: checkout page đơn giản (nút Thành công/Thất bại), webhook ký HMAC, cấu hình độ trễ + tỷ lệ lỗi
- [ ] UC-06 Nạp tiền: `AWAITING_PAYMENT`, webhook verify HMAC + chống replay, job hết hạn 15'
- [ ] UC-08 Rút tiền: journal vào CLEARING → payout → settle hoặc đảo; job hỏi trạng thái
- [ ] Job recovery payment treo (`FOR UPDATE SKIP LOCKED`)
- [ ] Gateway route `/api/v1/payments/**`, `/api/v1/wallets/**`
- [ ] Test: WireMock cho bank-simulator/ledger; integration test toàn luồng bằng Testcontainers
- [ ] **Chaos test thủ công:** kill payment-service giữa chừng → khởi động lại → giao dịch tự hoàn tất/đảo, sổ vẫn cân

**DoD:** Qua Swagger/Postman: đăng ký 2 user → nạp → chuyển → rút (cả case lỗi) → số dư & lịch sử đúng; gửi lại request cùng Idempotency-Key không tạo giao dịch mới. **Tag `v0.4.0-alpha.1`.**

---

## Stage 3.5 — Môi trường staging & Alpha

- [ ] Dockerfile multi-stage cho các service hiện có (`eclipse-temurin:25-jre`, user non-root, layered jar)
- [ ] Chọn & tạo VM staging (Oracle Cloud Always Free / VPS — `RELEASE_PLAN.md` mục 2); cài k3s hoặc Docker Compose; firewall; HTTPS
- [ ] GitHub Environments `staging` (+ secrets riêng)
- [ ] CD: merge `main` → build image `sha-<commit>` → push GHCR → deploy staging tự động
- [ ] Profile `staging`; cấu hình chỉ qua biến môi trường (build once, deploy many)
- [ ] Smoke test script chạy sau mỗi deploy (health + 1 giao dịch nhỏ)
- [ ] Diễn tập rollback: deploy image cũ thành công
- [ ] Trang staging ghi rõ "Demo — tiền giả"

**DoD:** Merge 1 PR → vài phút sau staging chạy bản mới, smoke test xanh; rollback được. **Release `v0.4.0`.**

> 🎯 **Mốc MVP lõi** — đến đây đã có thể đưa lên GitHub & CV bản đầu (có link staging).

---

## Stage 4 — Event-driven: notification-service + audit-service

- [ ] Thêm RabbitMQ vào Compose
- [ ] notification: consume Kafka → bản ghi idempotent → task RabbitMQ → gửi email qua Mailpit
- [ ] Retry 1m/5m/30m bằng TTL + DLX; DLQ; endpoint admin xem/gửi lại DLQ
- [ ] Email xác thực đăng ký (hoàn tất UC-01), bảng thông báo UC-09, in-app `GET /notifications`
- [ ] audit-service: consume mọi topic, bản ghi append-only + hash chain, API verify (UC-14)
- [ ] Event `AdminActionPerformed` từ các endpoint admin
- [ ] Test: Awaitility cho luồng async; test consumer nhận trùng event không xử lý 2 lần

**DoD:** Tắt notification-service → chuyển tiền vẫn chạy; bật lại → email gửi bù đầy đủ, không trùng. **Release `v0.5.0`** (staging).

---

## Stage 5 — risk-service, KYC, hạn mức

- [ ] UC-04 KYC giả lập ở identity, event `KycLevelChanged`
- [ ] risk: read model user (createdAt, kycLevel) từ Kafka
- [ ] Hạn mức theo bảng 3.1: reservation trong Redis bằng Lua script (reserve/confirm/release)
- [ ] Fraud rules FR-01…FR-06 (velocity counter Redis, sliding window)
- [ ] Payment saga gọi risk: `APPROVE/REVIEW/REJECT`; nhả reservation khi FAILED/REVERSED
- [ ] UC-10 Hàng đợi review + `RiskReviewResolved` → payment tiếp tục saga; hết hạn 24h
- [ ] UC-11 Auto-freeze; khóa user (identity) vs freeze ví (ledger)
- [ ] Rule & hạn mức cấu hình được (DB + cache Caffeine)
- [ ] Test: 2 giao dịch đồng thời không vượt hạn mức; từng rule có test riêng

**DoD:** Demo được: user L0 bị chặn chuyển; giao dịch 60 triệu vào review, admin duyệt → thành công; spam 11 giao dịch/phút → bị chặn. **Release `v0.6.0`** (staging).

---

## Stage 6 — Admin & reconciliation

- [ ] Endpoint admin còn thiếu (UC-12) ở các service, phân quyền đúng role
- [ ] bank-simulator xuất CSV sao kê hằng ngày (có thể cố tình làm lệch 1–2 dòng để test)
- [ ] reconciliation-service: read model payment từ Kafka, import CSV (Spring Batch hoặc tự viết), so khớp 5 trạng thái (UC-13), báo cáo + export
- [ ] Đối soát nội bộ ledger + cảnh báo CLEARING tồn > 24h
- [ ] Test với file CSV mẫu nhiều trường hợp lệch

**DoD:** Chạy recon trên file có lỗi cố ý → báo cáo phát hiện đúng từng loại. **Release `v0.7.0`** (staging).

> 🎯 **Feature complete (MVP đầy đủ)**: UC-01 → UC-14 trong `BUSINESS_SPEC.md`.

---

## Stage 7 — Observability & chất lượng

- [ ] `docker-compose.obs.yml`: Prometheus, Grafana, Tempo, Loki
- [ ] Metrics nghiệp vụ (success rate, payment kẹt, DLQ size, lock wait) + dashboard Grafana (export JSON vào repo)
- [ ] Alert rules: balance mismatch, success rate < 99%, DLQ > 0
- [ ] Tracing xuyên service + qua Kafka header; ảnh chụp trace 1 giao dịch cho README
- [ ] Contract test (Spring Cloud Contract hoặc Pact) giữa payment ↔ ledger, payment ↔ risk
- [ ] ArchUnit: không import chéo package nghiệp vụ, libs không chứa logic nghiệp vụ
- [ ] k6 load test: chuyển tiền đồng thời; ghi **kết quả thật** (TPS, p95) + phần cứng vào README
- [ ] Coverage report (JaCoCo), mục tiêu ≥ 70% cho ledger/payment

**DoD:** Một giao dịch nhìn thấy được trọn vẹn trên Grafana (metric, log, trace) ở staging; load test có số liệu. **Tag `v1.0.0-beta.1`** → mở Beta.

---

## Beta (2 tuần lịch)

- [ ] Kịch bản test cho người dùng thử + Issue template "Bug report", label `beta`, `severity:*`
- [ ] Mời 2–5 người dùng thử trên staging
- [ ] Phân loại & sửa bug → `v1.0.0-beta.2`, `beta.3`…
- [ ] Theo dõi Grafana trong thời gian beta (5xx, payment kẹt, DLQ)

**DoD:** Không còn bug `critical/high` mở trong 1 tuần.

---

## Stage 8 — Production, Release Candidate & GA

- [ ] `docker-compose.apps.yml`: chạy toàn hệ thống 1 lệnh ở local
- [ ] Helm chart cho các service; probes, resource limits, ConfigMap/Secret (thử trên kind/k3d trước)
- [ ] Môi trường `production` (namespace/VM riêng, secret riêng, backup DB tự động)
- [ ] GitHub Environment `production` + Required reviewers; deploy chỉ từ tag `v*`, không build lại image
- [ ] Scan image (Trivy) trong pipeline
- [ ] Feature flag cơ bản (tắt được endpoint ghi giao dịch khi sự cố)
- [ ] (Optional) ArgoCD GitOps
- [ ] (Optional) Demo trên AWS: Budgets alert → deploy → demo → **xóa tài nguyên**
- [ ] Code freeze → `v1.0.0-rc.1` → staging ≥ 48h → go/no-go theo `RELEASE_PLAN.md` mục 6.3
- [ ] Diễn tập rollback trên production (trước khi công khai)
- [ ] Phát hành **`v1.0.0`**, smoke test, theo dõi 30 phút
- [ ] Quay video demo 3–5 phút

**DoD:** `v1.0.0` chạy ở production; người lạ clone repo, chạy 1 lệnh, làm theo README là demo được ở local.

---

## Stage 9 — Stretch (làm sau, nhưng là đích đến)

- [ ] Keycloak thay identity tự viết (giữ bản tự viết trong branch/tài liệu để so sánh)
- [ ] Debezium CDC thay outbox poller
- [ ] Multi-currency + tài khoản `FX_POSITION`
- [ ] Phí rút tiền (`FEE_REVENUE`)
- [ ] QR payment giả lập
- [ ] Webhook ra ngoài cho merchant/dev
- [ ] Merchant payment + settlement T+1
- [ ] Adapter VNPAY sandbox (`PaymentProvider` thứ 2)
- [ ] Partition bảng posting theo tháng
- [ ] Frontend React + Next.js (user app + admin portal)
- [ ] README mục "How it would scale" (sharding theo walletId, CQRS read model, multi-region)

---

## Hoàn thiện cho CV (làm dần, kiểm tra cuối)

- [ ] README: vấn đề → kiến trúc (sơ đồ) → quyết định thiết kế & trade-off → cách chạy → kết quả test/load test → giới hạn
- [ ] Thư mục `docs/adr/`: mỗi quyết định lớn 1 file ADR (vd: "Tiền chỉ nằm ở ledger-service", "Outbox thay vì publish trực tiếp")
- [ ] Không có secret trong lịch sử git (`gitleaks` scan)
- [ ] Commit message rõ ràng, có PR cho từng tính năng
- [ ] 1 bài blog/LinkedIn: "Thiết kế ledger double-entry & xử lý concurrency"
- [ ] Chuẩn bị trả lời: Vì sao microservices? Vì sao tiền chỉ ở 1 service? Xử lý thế nào khi ledger timeout? Idempotency 2 tầng? Outbox giải quyết gì? Thật thì thay bank-simulator bằng gì?
