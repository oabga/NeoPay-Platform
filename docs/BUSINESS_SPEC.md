# NeoWallet Core — Đặc tả nghiệp vụ & luồng xử lý

> Mô tả **hệ thống làm gì** (nghiệp vụ, quy tắc, luồng, trạng thái, lỗi) và
> **dùng công nghệ gì ở từng bước**. Kiến trúc kỹ thuật: `ARCHITECTURE.md`.
> Các con số hạn mức/phí trong file này là **giá trị giả định cho project**,
> không phải quy định pháp luật (xem `LIMITATIONS.md`).

---

## 1. Thuật ngữ

| Thuật ngữ | Nghĩa |
|---|---|
| Ví (wallet) | Tài khoản `USER_WALLET` trong ledger, 1 user / 1 ví VND (multi-currency là stretch) |
| Payment | Một yêu cầu nghiệp vụ của user: nạp, rút, chuyển. Do payment-service quản lý |
| Journal | Một bút toán kế toán trong ledger, gồm ≥ 2 posting có tổng = 0 |
| Posting | Một dòng ghi nợ/có vào 1 account |
| Idempotency-Key | Chuỗi UUID client tự sinh cho mỗi thao tác tạo giao dịch; gửi lại cùng key → nhận lại kết quả cũ |
| PSP | Payment Service Provider (cổng thanh toán) — ở đây là `bank-simulator` |
| KYC | Xác minh danh tính (giả lập) |
| Hạn mức (limit) | Giới hạn số tiền theo ngày/tháng phụ thuộc KYC level |
| Reservation | "Giữ chỗ" hạn mức khi giao dịch đang chạy, nhả ra nếu thất bại |

## 2. Tác nhân (actors)

| Actor | Mô tả |
|---|---|
| User | Người dùng cuối |
| Support | Nhân viên CSKH: xem user, ví, giao dịch; khóa user tạm thời |
| Risk analyst | Duyệt/từ chối giao dịch bị đánh dấu review; freeze ví |
| Admin | Toàn quyền, quản lý role, cấu hình rule/hạn mức, chạy reconciliation |
| PSP / Bank (giả lập) | Xử lý nạp tiền, chi hộ rút tiền, gửi webhook, xuất sao kê |
| System (job) | Recovery payment treo, hết hạn top-up, kiểm tra cân sổ, reset counter |

## 3. Quy tắc nghiệp vụ chung

| Mã | Quy tắc |
|---|---|
| BR-01 | Số tiền là số nguyên dương VND, tối thiểu 10.000đ, tối đa 1 giao dịch theo KYC level |
| BR-02 | Mọi API tạo giao dịch **bắt buộc** header `Idempotency-Key` (UUID). Thiếu → 400. Cùng key khác body → 422 |
| BR-03 | Ví `FROZEN` không được trừ tiền; được nhận tiền (cấu hình được) |
| BR-04 | User bị `LOCKED` không đăng nhập được; ví vẫn giữ nguyên số dư |
| BR-05 | Số dư ví không bao giờ âm |
| BR-06 | Giao dịch trừ tiền (chuyển, rút) yêu cầu PIN giao dịch |
| BR-07 | Không chuyển cho chính mình; người nhận phải tồn tại và ví ACTIVE |
| BR-08 | Bút toán không bao giờ sửa/xóa; hoàn tiền = bút toán đảo |
| BR-09 | Mọi thao tác admin/support/risk đều ghi audit log |
| BR-10 | Tổng balance toàn hệ thống (gồm tài khoản hệ thống) luôn = 0 |

### 3.1 KYC level & hạn mức (giả định)

| Level | Điều kiện | Số dư tối đa | Chuyển+rút / ngày | Chuyển+rút / tháng | Tối đa / giao dịch |
|---|---|---|---|---|---|
| L0 | Mới đăng ký, xác thực email | 5.000.000 | 0 (chỉ nạp & nhận) | 0 | — |
| L1 | KYC cơ bản (nhập CCCD giả lập + ngày sinh) | 20.000.000 | 10.000.000 | 50.000.000 | 5.000.000 |
| L2 | KYC đầy đủ (support duyệt hồ sơ giả lập) | 100.000.000 | 50.000.000 | 100.000.000 | 50.000.000 |

### 3.2 Fraud rules (risk-service)

| Mã | Rule | Hành động |
|---|---|---|
| FR-01 | Số tiền ≥ 50.000.000 | REVIEW |
| FR-02 | ≥ 10 giao dịch trừ tiền trong 1 phút | REJECT + tạm khóa giao dịch 15 phút |
| FR-03 | Tài khoản tạo < 24h chuyển tổng > 10.000.000 | REVIEW |
| FR-04 | Chuyển cho ≥ 5 người nhận mới trong 1 giờ | REVIEW |
| FR-05 | Nạp vào rồi rút ra ≥ 90% trong vòng 1 giờ | REVIEW |
| FR-06 | Vượt hạn mức KYC | REJECT (`LIMIT_EXCEEDED`) |

Kết quả: `APPROVE` / `REVIEW` / `REJECT` + `riskScore` + danh sách rule bị kích hoạt.

### 3.3 Phí (stretch)
- Chuyển ví–ví: miễn phí.
- Rút về ngân hàng: 3.300đ/giao dịch → posting vào `FEE_REVENUE`.
- Nạp tiền: miễn phí.

---

## 4. Use case & luồng xử lý

Ký hiệu công nghệ: **[REST]** gọi đồng bộ, **[Kafka]** event, **[MQ]** RabbitMQ,
**[TX]** một DB transaction, **[Redis]**.

### UC-01 Đăng ký
1. User `POST /api/v1/auth/register` (email, password, họ tên, SĐT).
2. identity: validate (Jakarta Validation), email chưa tồn tại, hash password (Argon2/BCrypt).
3. **[TX]** insert user (`kycLevel=L0`, `status=PENDING_EMAIL`) + outbox `UserRegistered`.
4. **[Kafka]** `UserRegistered` →
   - ledger: tạo ví `USER_WALLET` (idempotent theo userId).
   - notification: gửi email xác thực (link token 24h) **[MQ]** → Mailpit.
   - risk: lưu `createdAt`, KYC level vào read model.
5. User bấm link → `status=ACTIVE`.

Lỗi: `EMAIL_ALREADY_EXISTS` (409), `WEAK_PASSWORD` (400).

### UC-02 Đăng nhập / refresh / đăng xuất
- `POST /auth/login` → access token (15') + refresh token (7 ngày). Sai mật khẩu 5 lần → khóa 15 phút.
- `POST /auth/refresh` → rotate refresh token; dùng lại token cũ → thu hồi toàn bộ phiên.
- `POST /auth/logout` → thu hồi refresh token.
- Rate limit ở gateway: 5 lần/phút/IP cho login.

### UC-03 Thiết lập / đổi PIN giao dịch
- `PUT /api/v1/users/me/pin` (cần mật khẩu). PIN lưu hash. Sai 5 lần → khóa PIN 30'.
- payment-service xác minh PIN qua **[REST]** `POST /internal/pin/verify` của identity.

### UC-04 Nâng KYC (giả lập)
- L0→L1: `POST /api/v1/kyc/basic` (số CCCD giả, ngày sinh ≥ 18 tuổi) → tự động duyệt.
- L1→L2: `POST /api/v1/kyc/full` (upload ảnh giả) → `PENDING`, Support duyệt.
- **[Kafka]** `KycLevelChanged` → risk cập nhật hạn mức, notification báo user.

### UC-05 Xem số dư & lịch sử
- `GET /api/v1/wallets/me` → ledger đọc từ DB (có thể cache Caffeine/Redis 5s **chỉ để hiển thị**).
- `GET /api/v1/wallets/me/transactions?cursor=…&limit=20&type=&from=&to=` → **keyset pagination**
  trên posting (không dùng OFFSET vì bảng lớn).

### UC-06 Nạp tiền (top-up)

```mermaid
sequenceDiagram
    actor U as User
    participant P as payment-service
    participant R as risk-service
    participant B as bank-simulator
    participant L as ledger-service
    participant K as Kafka
    U->>P: POST /payments/top-ups (amount, Idempotency-Key)
    P->>P: [TX] lưu idempotency + payment CREATED
    P->>R: [REST] check balance limit (số dư sau nạp ≤ hạn mức)
    P->>B: [REST] tạo checkout session
    B-->>P: checkoutUrl, pspRef
    P-->>U: 201 {paymentId, status=AWAITING_PAYMENT, checkoutUrl}
    U->>B: mở checkoutUrl, bấm "Thanh toán" (thành công/thất bại giả lập)
    B->>P: webhook payment.succeeded (HMAC)
    P->>P: verify chữ ký, chống replay theo eventId
    P->>L: [REST] POST /journals (key=paymentId): EXTERNAL_FUNDING -x, ví +x
    L-->>P: posted
    P->>P: [TX] SUCCEEDED + outbox PaymentSucceeded
    P-)K: PaymentSucceeded → notification, audit, recon
```

- Trạng thái: `CREATED → AWAITING_PAYMENT → SUCCEEDED | FAILED | EXPIRED`.
- Không có webhook sau 15 phút → job hỏi `GET /checkout/{pspRef}`; vẫn chưa có → `EXPIRED`.
- Webhook đến 2 lần → lần 2 trả 200, không cộng tiền lần nữa.
- Webhook đến sau khi `EXPIRED` nhưng PSP báo đã trừ tiền → vẫn cộng tiền (tiền thật đã vào) + ghi nhận để recon.

### UC-07 Chuyển tiền ví–ví (P2P)

```mermaid
sequenceDiagram
    actor U as User A
    participant P as payment-service
    participant I as identity-service
    participant R as risk-service
    participant L as ledger-service
    participant K as Kafka
    U->>P: POST /payments/transfers (toPhone/toWalletId, amount, pin, note, Idempotency-Key)
    P->>P: [TX] idempotency check + payment CREATED
    P->>I: [REST] verify PIN
    P->>R: [REST] assess + reserve limit
    alt REJECT
        R-->>P: REJECT → payment REJECTED
    else REVIEW
        R-->>P: REVIEW → PENDING_REVIEW (chờ Risk analyst, UC-10)
    else APPROVE
        P->>L: [REST] POST /journals key=paymentId: ví A -x, ví B +x
        L->>L: [TX] lock 2 account ORDER BY id FOR UPDATE, kiểm tra, ghi posting, outbox
        alt thành công
            L-->>P: posted → [TX] SUCCEEDED + outbox
            P->>R: [REST] confirm reservation
        else INSUFFICIENT_FUNDS / WALLET_FROZEN
            L-->>P: 409 → FAILED, release reservation
        else timeout
            P->>L: retry cùng key / GET /journals/{key}
        end
    end
    P-)K: PaymentSucceeded/Failed → notification (cả A và B), audit
```

- Response trả **ngay** trạng thái cuối nếu xong trong 3s; nếu không trả `202 PROCESSING`,
  client poll `GET /payments/{id}`.

### UC-08 Rút tiền về ngân hàng (giả lập)
1. `POST /payments/withdrawals` (amount, bankAccountId đã lưu, pin, Idempotency-Key).
2. PIN → risk assess + reserve → nếu APPROVE:
3. **[REST]** ledger journal #1: ví −(x+fee), `WITHDRAWAL_CLEARING` +x, `FEE_REVENUE` +fee.
4. Payment `AWAITING_EXTERNAL` → **[REST]** bank-simulator `POST /payouts` (ngoài transaction).
5. Bank webhook:
   - thành công → journal #2: `CLEARING` −x, `EXTERNAL_PAYOUT` +x → `SUCCEEDED`.
   - thất bại → journal đảo: `CLEARING` −x, ví +x (+ hoàn phí) → `REVERSED`, nhả hạn mức.
6. Không có phản hồi sau 30' → job hỏi trạng thái; sau 24h → chuyển cho Support xử lý tay + alert.

Quản lý tài khoản ngân hàng nhận: `POST /users/me/bank-accounts` (tên NH, số TK giả — lưu mã hóa, hiển thị 4 số cuối).

### UC-09 Notification
| Event | Kênh | Người nhận |
|---|---|---|
| UserRegistered | Email | User |
| PaymentSucceeded (top-up/withdraw) | Email + in-app | User |
| PaymentSucceeded (transfer) | In-app (+ email nếu ≥ 1.000.000) | Người gửi & người nhận |
| PaymentFailed / Reversed | Email + in-app | User |
| PaymentPendingReview | In-app | User; Risk analyst |
| WalletFrozen / UserLocked | Email | User |

Luồng: **[Kafka]** event → notification tạo bản ghi (idempotent theo eventId) → **[MQ]** task
→ worker gửi → lỗi thì retry 1m/5m/30m → quá 3 lần vào **DLQ** → admin xem/gửi lại.
In-app: `GET /api/v1/notifications` (stretch: SSE/WebSocket realtime).

### UC-10 Duyệt giao dịch rủi ro
- `GET /admin/risk/reviews?status=OPEN` (role RISK).
- `POST /admin/risk/reviews/{id}/approve|reject` (+ lý do) → **[Kafka]** `RiskReviewResolved`
  → payment tiếp tục saga (`LEDGER_POSTING`) hoặc `REJECTED`.
- Review quá 24h không xử lý → tự động REJECT, nhả hạn mức.

### UC-11 Khóa user / freeze ví
| Thao tác | Ai | Service | Ảnh hưởng |
|---|---|---|---|
| Khóa user (`LOCKED`) | Support, Admin | identity | Không login, thu hồi refresh token. Ví giữ nguyên |
| Freeze ví (`FROZEN`) | Risk, Admin | ledger | Không trừ tiền; vẫn nhận tiền |
| Tự động freeze | risk (FR-02 lặp lại 3 lần/ngày) | ledger | Như trên, tạo review |

Đều cần lý do, ghi audit, gửi notification.

### UC-12 Admin tra cứu
- Tìm user theo email/SĐT/id; xem ví, số dư, lịch sử; xem payment + từng bước saga; xem audit log.
- Dữ liệu nằm ở nhiều service → gateway route theo path; (stretch) admin BFF gom dữ liệu.

### UC-13 Reconciliation (đối soát)
1. bank-simulator sinh file CSV sao kê hằng ngày: `pspRef, type, amount, status, time`.
2. Admin `POST /admin/recon/statements` (upload) hoặc job 01:00 tự lấy.
3. reconciliation-service so với read model payment (dựng từ **[Kafka]**) theo `pspRef`:
   - `MATCHED` — khớp.
   - `MISSING_IN_CORE` — bank có, mình không có (webhook mất?) → tạo case.
   - `MISSING_IN_PARTNER` — mình SUCCEEDED, bank không có → nghiêm trọng.
   - `AMOUNT_MISMATCH`, `STATUS_MISMATCH`.
4. Báo cáo `GET /admin/recon/runs/{id}`; xuất CSV kết quả.
5. Đối soát nội bộ (ledger job): balance vs tổng posting, tổng hệ thống = 0, số dư
   `WITHDRAWAL_CLEARING` tồn > 24h.

### UC-14 Audit log
- Consume mọi event + event `AdminActionPerformed`.
- Bản ghi: `who, role, action, target, before/after (rút gọn), ip, traceId, time, prevHash, hash`.
- Không có API sửa/xóa. Endpoint verify chuỗi hash.

### UC-15 Stretch
- **Multi-currency:** mỗi user nhiều ví theo tiền tệ; đổi tiền = journal 4 posting qua tài khoản `FX_POSITION`, tỷ giá giả lập.
- **QR payment:** user tạo QR (payload chứa walletId + amount + chữ ký) → người khác quét → UC-07.
- **Webhook ra ngoài:** merchant/dev đăng ký URL, nhận event ký HMAC, retry.
- **Merchant payment:** ví merchant, phí MDR, settlement T+1 qua bank-simulator.
- **Dashboard báo cáo:** volume theo ngày, top user, tỷ lệ lỗi (Grafana hoặc frontend).

---

## 5. Trạng thái (tổng hợp)

| Thực thể | Trạng thái |
|---|---|
| User | `PENDING_EMAIL → ACTIVE ⇄ LOCKED`, `CLOSED` |
| Wallet | `ACTIVE ⇄ FROZEN`, `CLOSED` (chỉ đóng khi số dư = 0) |
| Top-up | `CREATED → AWAITING_PAYMENT → SUCCEEDED / FAILED / EXPIRED` |
| Transfer | `CREATED → RISK_CHECK → (PENDING_REVIEW) → LEDGER_POSTING → SUCCEEDED / FAILED / REJECTED` |
| Withdrawal | `… → LEDGER_POSTING → AWAITING_EXTERNAL → SUCCEEDED / REVERSED` |
| Risk review | `OPEN → APPROVED / REJECTED / EXPIRED` |
| Notification | `PENDING → SENT / FAILED → DEAD` |

## 6. Mã lỗi (Problem Details `type` / `code`)

| Code | HTTP | Ý nghĩa |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Input sai |
| `IDEMPOTENCY_KEY_REQUIRED` | 400 | Thiếu header |
| `IDEMPOTENCY_KEY_REUSED` | 422 | Cùng key, khác body |
| `UNAUTHORIZED` / `FORBIDDEN` | 401/403 | |
| `INVALID_PIN` / `PIN_LOCKED` | 403 | |
| `WALLET_NOT_FOUND` / `RECIPIENT_NOT_FOUND` | 404 | |
| `INSUFFICIENT_FUNDS` | 409 | |
| `WALLET_FROZEN` / `USER_LOCKED` | 409 | |
| `LIMIT_EXCEEDED` | 409 | Vượt hạn mức KYC |
| `RISK_REJECTED` | 409 | |
| `KYC_REQUIRED` | 409 | L0 thực hiện chuyển/rút |
| `RATE_LIMITED` | 429 | |
| `UPSTREAM_UNAVAILABLE` | 503 | Circuit breaker mở |

## 7. API tổng quan (qua gateway `:8080`)

| Method & path | Service |
|---|---|
| `POST /api/v1/auth/{register,login,refresh,logout}` | identity |
| `GET/PUT /api/v1/users/me`, `PUT /api/v1/users/me/pin`, `POST /api/v1/kyc/{basic,full}` | identity |
| `GET /api/v1/wallets/me`, `GET /api/v1/wallets/me/transactions` | ledger |
| `POST /api/v1/payments/{top-ups,transfers,withdrawals}`, `GET /api/v1/payments/{id}` | payment |
| `POST /api/v1/webhooks/psp` | payment (không qua JWT, verify HMAC) |
| `GET/POST /api/v1/users/me/bank-accounts` | payment |
| `GET /api/v1/notifications` | notification |
| `/admin/users/**` | identity |
| `/admin/wallets/**`, `/admin/ledger/**` | ledger |
| `/admin/payments/**` | payment |
| `/admin/risk/**` | risk |
| `/admin/recon/**` | reconciliation |
| `/admin/audit/**` | audit |

## 8. Yêu cầu phi chức năng (mục tiêu cho project)

| Hạng mục | Mục tiêu |
|---|---|
| Đúng đắn | 0 lệch số dư; 100 giao dịch đồng thời trên 1 ví vẫn cân sổ (test tự động) |
| Latency (local) | Xem số dư p95 < 100ms; chuyển tiền p95 < 500ms |
| Throughput | Đo bằng k6 và ghi kết quả thật vào README (không bịa con số) |
| Khả dụng | Một service phụ (notification, audit, recon) chết → chuyển tiền vẫn chạy |
| Phục hồi | Kill payment-service giữa saga → khởi động lại tự hoàn tất/đảo giao dịch |
| Bảo mật | OWASP API Top 10 cơ bản; không lộ token/PIN/số TK trong log |
