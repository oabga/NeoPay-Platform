# NeoWallet Core — Quy trình phát hành, các mốc & ước tính thời gian

> Doanh nghiệp không chỉ "code xong là xong": code đi qua **môi trường**
> (dev → staging → production), qua **giai đoạn sản phẩm** (alpha → beta → GA),
> mỗi lần phát hành có **tag phiên bản**, **cổng kiểm soát** (go/no-go) và
> **kế hoạch rollback**. File này áp dụng các bước đó cho project một người làm.
>
> Liên quan: `CHECKLIST.md` (việc cụ thể từng Stage), `GIT_WORKFLOW.md`
> (branch/PR/tag), `ARCHITECTURE.md` (hạ tầng), `LIMITATIONS.md` (chi phí).

---

## 1. Bức tranh tổng thể

```mermaid
flowchart LR
    A[Code trên branch] -->|PR + CI xanh| B[main]
    B -->|tự động CD| S[(staging)]
    S -->|tag vX.Y.Z-rc.N\n+ go/no-go| P[(production)]
    S -.alpha / beta\nngười dùng thử.-> S
    P -->|lỗi nặng| R[rollback image cũ]
```

| Khái niệm | Trả lời câu hỏi | Ví dụ trong project |
|---|---|---|
| **Môi trường** | Code đang chạy *ở đâu*? | local, CI, staging, production |
| **Giai đoạn sản phẩm** | Sản phẩm *chín* tới mức nào? | pre-alpha → alpha → beta → RC → GA |
| **Phiên bản (tag)** | Đây là *bản nào*? | `v0.4.0`, `v1.0.0-beta.2`, `v1.0.0` |
| **Cổng kiểm soát** | Đã *đủ điều kiện* để đi tiếp chưa? | DoD của Stage, release checklist |

---

## 2. Môi trường

| Môi trường | Mục đích | Chạy ở đâu | Deploy khi nào | Dữ liệu | Có từ |
|---|---|---|---|---|---|
| **local** | Viết code, debug | Laptop: Docker Compose + IntelliJ | Thủ công | Seed giả, xóa thoải mái | Stage 0 |
| **CI** | Kiểm tra tự động mỗi PR | GitHub Actions + Testcontainers | Mỗi push/PR | Tạo rồi hủy trong mỗi lần chạy | Stage 0 |
| **staging** | Bản sao gần giống production: test tích hợp thật, alpha/beta, UAT | 1 VM cloud chạy k3s (hoặc Docker Compose), namespace `staging` | **Tự động** mỗi khi merge vào `main` | Dữ liệu demo, reset được | Stage 3.5 |
| **production** | Bản demo công khai cho nhà tuyển dụng | Cùng VM, namespace `prod` (hoặc AWS khi demo) | Khi có tag release + **bạn bấm duyệt** | Sạch, chỉ dữ liệu demo, **không reset tùy tiện** | Stage 8 |

> Doanh nghiệp lớn thường có thêm **dev/integration** (giữa CI và staging) và
> **UAT/pre-prod** riêng. Một người làm thì gộp vào staging là hợp lý; ghi rõ
> điều này trong README là đủ.

### Đặt staging/production ở đâu (rẻ)
| Lựa chọn | Chi phí | Ghi chú |
|---|---|---|
| **Oracle Cloud Always Free** (VM ARM Ampere) | 0đ | Cấu hình free đủ chạy cả hệ thống; cần thẻ để xác minh khi đăng ký (bạn tự làm); đôi khi hết capacity ở region |
| VPS rẻ (Hetzner, DigitalOcean…) | ~5–15 USD/tháng | Ổn định, đơn giản |
| AWS (EC2 + k3s / ECS) | Theo giờ | Dùng cho đợt demo ngắn, **bật Budgets alert trước** |
| Fallback: k3d trên laptop, 2 namespace | 0đ | Không deploy tự động từ GitHub được; vẫn học được quy trình |

### GitHub Environments
Tạo 2 environment `staging` và `production` trong Settings → Environments:
- Mỗi environment có **secret riêng** (DB password, JWT key, kubeconfig).
- `production`: bật **Required reviewers** = chính bạn, nên mỗi lần deploy phải
  bấm *Approve*. Đây là "change approval" thu nhỏ.
- Chỉ cho deploy `production` từ **tag** `v*`.

### Cấu hình theo môi trường
- Một image Docker duy nhất cho mọi môi trường (**build once, deploy many**).
  Khác nhau chỉ ở biến môi trường/Secret.
- Spring profile: `local`, `staging`, `prod`. Không đóng gói cấu hình môi trường vào image.
- Mỗi môi trường có DB, Kafka topic, secret **riêng**, không dùng chung.

---

## 3. Giai đoạn sản phẩm

| Giai đoạn | Nghĩa | Ai dùng | Tag | Trong project |
|---|---|---|---|---|
| **Pre-alpha** | Đang xây, chưa chạy trọn luồng | Chỉ bạn, ở local | `v0.1.0`…`v0.3.0` | Stage 0–2 |
| **Alpha** | Luồng chính chạy được end-to-end, còn thiếu nhiều | Bạn, trên staging | `v0.4.0-alpha.N` → `v0.4.0` … `v0.7.0` | Stage 3.5–6 |
| **Beta** | Đủ tính năng MVP, có monitoring; tìm bug với người thật | 2–5 bạn bè/đồng nghiệp, trên staging | `v1.0.0-beta.N` | Sau Stage 7, kéo dài ~2 tuần |
| **RC** (Release Candidate) | Đóng băng tính năng, chỉ sửa bug | Bạn, staging → production | `v1.0.0-rc.N` | Stage 8 |
| **GA** (General Availability) | Bản chính thức | Công khai (CV, nhà tuyển dụng) | `v1.0.0` | Cuối Stage 8 |
| **Maintenance** | Sửa lỗi, thêm tính năng nhỏ | — | `v1.0.1`, `v1.1.0`… | Stage 9 (stretch) |

### Beta cho một người làm thế nào
1. Deploy `v1.0.0-beta.1` lên staging, ghi rõ trên trang: "Bản thử nghiệm, tiền giả".
2. Mời 2–5 người. Gửi họ **kịch bản test** (đăng ký → KYC → nạp → chuyển → rút → xem lịch sử) và các tình huống phá (gửi 2 lần, số âm, chuyển cho chính mình…).
3. Thu phản hồi bằng **GitHub Issues** (template "Bug report"), gắn label `beta`.
4. Theo dõi Grafana: lỗi 5xx, payment kẹt, DLQ.
5. Sửa bug → `v1.0.0-beta.2`… Khi **không còn bug nghiêm trọng mở trong 1 tuần** → sang RC.

---

## 4. Phiên bản & tag (Semantic Versioning)

```
v MAJOR . MINOR . PATCH [-prerelease]
  │       │       │       └─ alpha.N / beta.N / rc.N
  │       │       └─ sửa lỗi, không đổi API
  │       └─ thêm tính năng, tương thích ngược (mỗi Stage = 1 minor)
  └─ thay đổi phá vỡ API (0 = đang phát triển, 1 = GA)
```

| Tag | Khi nào | Deploy tới |
|---|---|---|
| `v0.1.0` | Xong Stage 0 | — |
| `v0.2.0` | Xong Stage 1 | — |
| `v0.3.0` | Xong Stage 2 | — |
| `v0.4.0-alpha.1` | Xong Stage 3, lần đầu lên staging | staging |
| `v0.4.0` | Xong Stage 3.5 (staging ổn định) — **🎯 MVP lõi** | staging |
| `v0.5.0` | Xong Stage 4 | staging |
| `v0.6.0` | Xong Stage 5 | staging |
| `v0.7.0` | Xong Stage 6 — **🎯 MVP đầy đủ, feature complete** | staging |
| `v1.0.0-beta.1` | Xong Stage 7 (có observability) → mở beta | staging |
| `v1.0.0-beta.N` | Mỗi đợt sửa bug beta | staging |
| `v1.0.0-rc.1` | Code freeze, production sẵn sàng | staging → production |
| `v1.0.0` | Go/no-go đạt — **🎯 GA** | production |
| `v1.0.1` | Hotfix | production |
| `v1.1.0`, `v1.2.0`… | Mỗi tính năng stretch | staging → production |

Quy tắc:
- Tag luôn đặt trên commit của `main` đã qua CI (annotated tag `git tag -a`).
- **Không bao giờ xóa/di chuyển tag đã push.** Sai thì phát hành bản mới.
- Version trong `pom.xml` = version tag (bỏ `-SNAPSHOT` lúc release, tăng lên `-SNAPSHOT` kế tiếp ngay sau).
- Docker image tag = version (`ghcr.io/oabga/ledger-service:1.0.0`) + `sha-<commit>`. **Không deploy `latest`.**
- Mỗi tag có **GitHub Release**, release notes tự sinh từ PR; pre-release đánh dấu *Pre-release*.

---

## 5. Pipeline CI/CD

| Sự kiện | Việc chạy | Kết quả |
|---|---|---|
| Push / PR | Build, unit + integration test, (Stage 7+) coverage, ArchUnit | Check bắt buộc để merge |
| Merge vào `main` | + build image `sha-<commit>`, scan (Trivy), push GHCR → **deploy staging** → smoke test | staging luôn chạy bản `main` mới nhất |
| Push tag `v*-rc.*` / `v*` | Gắn tag version cho image đã build (không build lại) → chờ **Approve** → deploy production → smoke test | production cập nhật |
| Hằng tuần | Dependabot, scan image | PR cập nhật dependency |

**Smoke test** = script nhỏ (k6 hoặc bash + curl) chạy sau mỗi deploy: health của
mọi service, đăng ký → nạp → chuyển 1 giao dịch nhỏ → kiểm tra số dư. Fail →
pipeline đỏ → rollback.

---

## 6. Cổng kiểm soát (Quality Gates)

### 6.1 Definition of Ready (trước khi bắt đầu 1 Issue)
- [ ] Có acceptance criteria rõ ràng
- [ ] Biết thuộc use case/BR nào trong `BUSINESS_SPEC.md`
- [ ] Nếu đổi thiết kế → đã cập nhật docs/ADR trước
- [ ] Ước tính ≤ 1–2 ngày làm; lớn hơn thì tách

### 6.2 Definition of Done (mỗi PR)
- [ ] CI xanh; có test cho logic mới
- [ ] Đã tự review "Files changed"
- [ ] Docs/OpenAPI cập nhật
- [ ] Migration chỉ thêm, không sửa file cũ; tương thích ngược (mục 7)
- [ ] Không secret, log không lộ dữ liệu nhạy cảm

### 6.3 Release checklist (go/no-go) — trước khi tag RC/GA
- [ ] Tất cả Issue của milestone đã đóng hoặc dời sang milestone sau (có lý do)
- [ ] Không còn bug label `severity:critical`/`high` đang mở
- [ ] Staging chạy bản này ≥ 48 giờ, smoke test xanh, không có alert critical
- [ ] Test bất biến ledger + chaos test (kill service giữa saga) pass trên staging
- [ ] Đã thử **rollback** trên staging ít nhất 1 lần
- [ ] Release notes + CHANGELOG + README cập nhật
- [ ] Backup DB production trước khi migrate
- [ ] Ghi lại quyết định **GO/NO-GO** vào GitHub Release (1–2 dòng lý do)

### 6.4 Sau khi phát hành
- [ ] Smoke test production xanh
- [ ] Theo dõi Grafana 30 phút đầu (error rate, latency, payment kẹt, DLQ)
- [ ] Đóng milestone; tạo milestone kế tiếp

---

## 7. Database migration an toàn (expand → contract)

Production không được "down" để đổi schema. Mọi thay đổi phá vỡ chia làm nhiều release:

| Bước | Release | Ví dụ đổi tên cột `note` → `description` |
|---|---|---|
| Expand | N | Thêm cột `description`, code ghi **cả hai** cột |
| Migrate | N | Job copy dữ liệu cũ sang cột mới |
| Switch | N+1 | Code chỉ đọc/ghi `description` |
| Contract | N+2 | Xóa cột `note` |

Vì vậy **rollback code** luôn an toàn (schema cũ vẫn tương thích), còn
**migration chỉ đi tiến** (forward-only, không viết "down migration").

---

## 8. Rollback, hotfix, sự cố

| Tình huống | Làm gì |
|---|---|
| Deploy xong smoke test fail | Pipeline tự deploy lại image của release trước |
| Lỗi phát hiện sau vài giờ | `helm rollback` / deploy lại tag cũ → Issue `severity:high` → sửa → `vX.Y.Z+1` |
| Cần hotfix khi `main` đã có code chưa release | Tạo `release/1.0.x` từ tag `v1.0.0` → cherry-pick commit sửa → tag `v1.0.1` → merge/cherry-pick ngược vào `main` |
| Sự cố (sổ lệch, mất tiền giả, lộ secret) | Freeze ghi giao dịch (feature flag tắt endpoint), điều tra, sửa, viết **postmortem** `docs/postmortems/YYYY-MM-DD-<tên>.md`: timeline, nguyên nhân gốc, cách phòng ngừa. Không đổ lỗi cho ai |

**Feature flag** (Stage 8+): bật/tắt tính năng bằng cấu hình (Spring property,
stretch: OpenFeature/Unleash), giúp merge code chưa xong vào `main` mà không lộ cho người dùng.

---

## 9. Nhịp làm việc (Scrum thu nhỏ cho 1 người)

| Hoạt động | Tần suất | Thời lượng | Nội dung |
|---|---|---|---|
| Sprint | 2 tuần | — | Dùng *Iteration* trong GitHub Projects |
| Sprint planning | Đầu sprint | 30–45' | Kéo Issue từ backlog, ước tính giờ, không nhận quá năng lực tuần |
| Daily log | Mỗi buổi làm | 5' | 3 dòng vào Project/notes: hôm qua, hôm nay, vướng gì |
| Sprint review | Cuối sprint | 30' | Tự demo, **quay video ngắn** (dùng lại cho CV/LinkedIn) |
| Retrospective | Cuối sprint | 15' | Cái gì tốt / chưa tốt / thử gì sprint sau. So sánh giờ ước tính và giờ thực tế |
| Release | Cuối mỗi Stage | 1–2 giờ | Checklist mục 6, tag, release notes |

Ghi lại **giờ thực tế** mỗi Issue (custom field "Hours" trong Projects). Sau 2–3
sprint, dùng số này **chỉnh lại ước tính** ở mục 10–11.

---

## 10. Ước tính thời gian từng đầu việc

> Ước tính cho người **đang học** các công nghệ này (đã gồm thời gian đọc tài
> liệu, thử sai, viết test, PR). Khoảng **thấp–cao**; cột *KH* (kế hoạch) đã cộng
> ~20% dự phòng. Đơn vị: giờ.

### Stage −1 — Chuẩn bị (KH 12h)
| Việc | Giờ |
|---|---|
| Cài IntelliJ plugin, WSL2, Docker Desktop, `.wslconfig`, `gh`, Postman/Bruno | 2–3 |
| Cấu hình git + GitHub (ruleset, labels, milestones, Project, template) | 2–3 |
| Đọc nền: double-entry, ACID/locking, microservices/saga/outbox, Docker | 5–7 |

### Stage 0 — Khung dự án (KH 30h)
| Việc | Giờ |
|---|---|
| Maven Wrapper, `.gitattributes`, `.editorconfig`, `.env.example` | 1–2 |
| `libs/common-money` + test | 2–3 |
| `libs/common-web` (Problem Details, request-id, log JSON) | 5–7 |
| `identity-service` khung: Actuator, Swagger, Flyway, profile `local` | 4–6 |
| `infra/docker-compose.yml` + `init.sql` | 4–6 |
| GitHub Actions CI | 2–3 |
| README ban đầu + release `v0.1.0` | 2 |

### Stage 1 — Identity + Gateway (KH 55h)
| Việc | Giờ |
|---|---|
| Entity/migration User, đăng ký + validation | 5–7 |
| Spring Security, JWT RS256, JWKS | 8–12 |
| Refresh token rotate + phát hiện reuse | 5–7 |
| PIN giao dịch + internal verify | 3–4 |
| Role + seed admin | 2–3 |
| Outbox + relay → Kafka (lần đầu làm) | 6–8 |
| api-gateway: route, verify JWT, rate limit Redis | 5–7 |
| Test (unit, IT, security) + release `v0.2.0` | 6–8 |

### Stage 2 — Ledger (KH 70h)
| Việc | Giờ |
|---|---|
| Thiết kế bảng trên giấy + review | 4–6 |
| Migration + entity + seed tài khoản hệ thống | 4–6 |
| Consumer tạo ví idempotent | 4–6 |
| Post journal (lock thứ tự, kiểm tra, posting, outbox) | 10–14 |
| Truy vấn số dư + lịch sử keyset pagination | 4–6 |
| Freeze/unfreeze | 2–3 |
| Job kiểm tra cân sổ | 3–4 |
| Test bất biến + test 100 thread | 10–14 |
| So sánh 3 cách lock + viết bài | 4–6 + release `v0.3.0` |

### Stage 3 — Payment + Bank simulator (KH 95h)
| Việc | Giờ |
|---|---|
| Bảng payment/steps/idempotency/outbox | 4–6 |
| Idempotency-Key đầy đủ | 5–7 |
| Chuyển tiền + PIN + gọi ledger với Resilience4j | 10–14 |
| Xử lý timeout/retry cùng key | 4–6 |
| bank-simulator (checkout, webhook HMAC, độ trễ/lỗi) | 10–14 |
| Nạp tiền (webhook, chống replay, hết hạn) | 8–10 |
| Rút tiền (clearing, payout, settle/đảo, job hỏi trạng thái) | 10–14 |
| Job recovery `SKIP LOCKED` | 4–6 |
| Gateway routes | 1–2 |
| Test WireMock + IT toàn luồng + chaos test | 10–14 → tag `v0.4.0-alpha.1` |

### Stage 3.5 — Staging & Alpha (KH 30h)
| Việc | Giờ |
|---|---|
| Dockerfile multi-stage cho 5 service | 4–6 |
| Tạo VM (Oracle free/VPS), cài k3s hoặc Docker Compose, firewall, HTTPS | 6–8 |
| GitHub Environments + secrets; CD: build image → GHCR → deploy staging | 6–8 |
| Smoke test script + rollback thử | 3–5 |
| Sửa lỗi phát sinh khi lên môi trường thật | 3–5 → release `v0.4.0` |

### Stage 4 — Notification + Audit (KH 50h)
| Việc | Giờ |
|---|---|
| RabbitMQ + notification consumer idempotent | 6–8 |
| Retry TTL/DLX, DLQ + API admin | 6–8 |
| Email xác thực, template, in-app | 6–8 |
| audit-service + hash chain + verify | 8–10 |
| `AdminActionPerformed` | 2–3 |
| Test async (Awaitility, event trùng) | 5–7 → `v0.5.0` |

### Stage 5 — Risk, KYC, hạn mức (KH 55h)
| Việc | Giờ |
|---|---|
| KYC giả lập + event | 4–6 |
| Read model user ở risk | 3–4 |
| Reservation hạn mức Redis Lua | 8–10 |
| Fraud rules FR-01…06 | 8–12 |
| Tích hợp saga (approve/review/reject, release) | 6–8 |
| Hàng đợi review + hết hạn | 4–6 |
| Auto-freeze, khóa user | 3–4 |
| Rule cấu hình được + test | 5–7 → `v0.6.0` |

### Stage 6 — Admin & Reconciliation (KH 40h)
| Việc | Giờ |
|---|---|
| Endpoint admin còn thiếu + RBAC | 6–8 |
| bank-simulator xuất CSV | 3–4 |
| reconciliation-service (read model, import, so khớp, báo cáo) | 12–16 |
| Đối soát nội bộ + cảnh báo CLEARING | 3–4 |
| Test với file lệch | 4–6 → `v0.7.0` |

### Stage 7 — Observability & chất lượng (KH 55h)
| Việc | Giờ |
|---|---|
| Prometheus/Grafana/Tempo/Loki (local + staging) | 6–8 |
| Metrics nghiệp vụ + dashboard | 6–8 |
| Alert rules | 3–4 |
| Tracing qua HTTP + Kafka | 4–6 |
| Contract test | 6–8 |
| ArchUnit | 2–3 |
| k6 load test + ghi kết quả | 5–7 |
| JaCoCo + bổ sung test thiếu | 5–7 → `v1.0.0-beta.1` |

### Beta (2 tuần lịch, KH 20h)
| Việc | Giờ |
|---|---|
| Kịch bản test cho người dùng thử, template bug | 2–3 |
| Hỗ trợ, phân loại, sửa bug, `beta.N` | 12–18 |

### Stage 8 — Production & GA (KH 50h)
| Việc | Giờ |
|---|---|
| Helm chart cho các service (thay Compose trên VM nếu muốn) | 10–14 |
| Môi trường production: namespace/secret/backup DB | 5–7 |
| Pipeline deploy theo tag + approve | 4–6 |
| Feature flag cơ bản | 2–3 |
| Code freeze, `rc.1`, go/no-go, rollback drill | 5–7 |
| Phát hành `v1.0.0`, theo dõi, video demo 3–5 phút | 5–7 |

### Hoàn thiện CV (KH 20h)
README hoàn chỉnh, ADR, gitleaks, bài blog/LinkedIn, chuẩn bị câu hỏi phỏng vấn.

### Stage 9 — Stretch (sau GA, mỗi mục 1 minor release)
| Việc | Giờ |
|---|---|
| Phí rút tiền | 6–8 |
| QR payment giả lập | 10–14 |
| Webhook ra ngoài | 12–16 |
| Multi-currency + FX | 16–24 |
| Merchant payment + settlement | 16–24 |
| Adapter VNPAY sandbox | 10–14 |
| Keycloak | 12–16 |
| Debezium CDC | 8–12 |
| Partition posting | 4–6 |
| Frontend user + admin (React/Next.js) | 60–100 |
| **Tổng stretch** | **~155–235** |

---

## 11. Tổng thời gian dự kiến

| Phần | Giờ kế hoạch |
|---|---|
| Stage −1 → 3 (tới alpha) | 262 |
| Stage 3.5 → 6 (tới feature complete) | 175 |
| Stage 7 + Beta + Stage 8 (tới GA) | 125 |
| Hoàn thiện CV | 20 |
| **Tổng tới `v1.0.0` GA** | **~580 giờ** |
| Stretch (Stage 9) | +155–235 giờ |

| Nhịp làm | Tới MVP lõi `v0.4.0` | Tới GA `v1.0.0` | + Stretch |
|---|---|---|---|
| 10 giờ/tuần (đi làm/đi học nặng) | ~7 tháng | ~14–15 tháng | +4–6 tháng |
| **20 giờ/tuần (khuyến nghị)** | **~4 tháng** | **~8 tháng** | +2–3 tháng |
| 40 giờ/tuần (full-time) | ~2 tháng | ~4 tháng | +1–1,5 tháng |

Lưu ý thực tế: người mới thường **ước tính thấp hơn thực tế 1,5–2 lần** ở 2–3
Stage đầu, sau đó nhanh dần. Đừng nản nếu Stage 1–2 bị trễ; hãy ghi giờ thật
và chỉnh lịch ở retrospective.

---

## 12. Lịch dự kiến (20 giờ/tuần, bắt đầu thứ Hai 14/12/2026)

| Tuần | Từ – đến | Stage / Mốc | Tag |
|---|---|---|---|
| 1 | 14/12 – 20/12/2026 | Stage −1 Chuẩn bị | — |
| 2–3 | 21/12/2026 – 03/01/2027 | Stage 0 Khung dự án (dịp lễ, có thể chậm) | `v0.1.0` |
| 4–6 | 04/01 – 24/01 | Stage 1 Identity + Gateway | `v0.2.0` |
| 7 | 25/01 – 31/01 | Stage 2 Ledger (phần 1) | |
| 8 | 01/02 – 07/02 | **Nghỉ Tết** (mùng 1 Tết Đinh Mùi: 06/02/2027) | |
| 9–11 | 08/02 – 28/02 | Stage 2 Ledger (phần 2) | `v0.3.0` |
| 12–16 | 01/03 – 04/04 | Stage 3 Payment + Bank simulator | `v0.4.0-alpha.1` |
| 17–18 | 05/04 – 18/04 | Stage 3.5 Staging & Alpha — **🎯 MVP lõi**, có thể đưa vào CV | `v0.4.0` |
| 19–21 | 19/04 – 09/05 | Stage 4 Notification + Audit | `v0.5.0` |
| 22–24 | 10/05 – 30/05 | Stage 5 Risk, KYC, hạn mức | `v0.6.0` |
| 25–26 | 31/05 – 13/06 | Stage 6 Admin & Recon — **🎯 Feature complete** | `v0.7.0` |
| 27–29 | 14/06 – 04/07 | Stage 7 Observability | `v1.0.0-beta.1` |
| 30–31 | 05/07 – 18/07 | **Beta** với người dùng thử | `beta.2…` |
| 32–34 | 19/07 – 08/08 | Stage 8 Production, RC, go/no-go | `v1.0.0-rc.1` → **`v1.0.0`** |
| 35 | 09/08 – 15/08/2027 | Hoàn thiện CV, video, bài viết — **🎯 GA** | |
| 36+ | từ 16/08/2027 | Stage 9 Stretch (~2–3 tháng) | `v1.1.0`… |

Mốc tự kiểm tra tiến độ: nếu tới **cuối tháng 4/2027** chưa có `v0.4.0` thì
dừng lại ở retrospective, xem lại năng lực/tuần và cắt bớt phạm vi stretch.
**Không cắt** Stage 2–3 hoặc test.
