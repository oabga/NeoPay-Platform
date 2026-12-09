# NeoWallet Core — Những gì KHÔNG thể / không nên làm, và cách thay thế

> Trả lời câu hỏi: "Có chuyển tiền thật được không? Phải đăng ký gì?"
> Thông tin pháp lý dưới đây là tóm tắt để định hướng project, **không phải tư
> vấn pháp lý**. Tra cứu lại văn bản gốc trước khi dựa vào cho việc gì quan trọng
> (có dự thảo sửa đổi NĐ 52/2024 năm 2026, mức yêu cầu có thể thay đổi).

---

## 1. Tóm tắt nhanh

| Việc | Cá nhân làm được không? | Thay thế trong project |
|---|---|---|
| Giữ tiền thật của người khác trong ví | **Không** — cần giấy phép NHNN | Tiền giả lập, `bank-simulator` |
| Chuyển tiền thật giữa người dùng | **Không** | P2P trong ledger với tiền giả |
| Kết nối trực tiếp NAPAS / ngân hàng (ISO 8583/20022) | **Không** — cần là thành viên/đối tác ngân hàng | `bank-simulator` có webhook + sao kê CSV |
| Tích hợp cổng thanh toán thật ở **môi trường sandbox** | **Có** (đa số cho đăng ký test miễn phí) | Adapter VNPAY/SePay sandbox — stretch, optional |
| Nhận tiền thật vào tài khoản ngân hàng cá nhân của chính bạn qua QR | Về kỹ thuật có, nhưng **không được dùng để làm ví cho người khác** | Chỉ demo, không đưa vào luồng chính |
| eKYC thật (đọc chip CCCD, so khớp khuôn mặt) | Không — cần hợp đồng nhà cung cấp, xử lý dữ liệu sinh trắc | KYC giả lập (UC-04) |
| Gửi SMS OTP thật | Có nhưng tốn tiền, cần brandname | OTP qua email (Mailpit) |
| Lưu số thẻ ngân hàng thật | **Không** (chuẩn PCI DSS) | Không bao giờ nhận số thẻ; PSP giả lập lo phần "thẻ" |
| Load test 15.000 TPS như bài viết | Không trên laptop | Đo thật bằng k6, ghi đúng kết quả |
| Deploy cloud miễn phí lâu dài với 9 service + Kafka | Không (tốn tiền) | Local Docker/K8s; cloud ngắn hạn có budget alert |

---

## 2. Vì sao không làm ví tiền thật được

- Ví điện tử là **dịch vụ trung gian thanh toán**, phải được **Ngân hàng Nhà nước
  cấp giấy phép** theo **Nghị định 52/2024/NĐ-CP** (hiệu lực 01/7/2024, thay NĐ
  101/2012 và NĐ 80/2016) và Thông tư 40/2024/TT-NHNN hướng dẫn.
- Điều kiện chính (theo các bản tóm tắt NĐ 52/2024): là **doanh nghiệp**, vốn
  điều lệ thực góp **tối thiểu 50 tỷ đồng** cho dịch vụ ví điện tử, có phương án
  kỹ thuật và hạ tầng an toàn thông tin (**cấp độ 4**), nhân sự đủ điều kiện,
  quy trình quản lý rủi ro, phòng chống rửa tiền.
- Ví phải **liên kết với tài khoản ngân hàng** của chính chủ, tiền của khách được
  giữ ở tài khoản đảm bảo thanh toán tại ngân hàng.
- Liên quan khác: **Luật Phòng, chống rửa tiền 2022** (KYC, báo cáo giao dịch
  đáng ngờ), **Nghị định 13/2023/NĐ-CP** về bảo vệ dữ liệu cá nhân (và luật dữ
  liệu cá nhân mới hơn — kiểm tra), **PCI DSS** nếu đụng tới dữ liệu thẻ.

→ Kết luận: một cá nhân **không thể** và **không nên** vận hành ví giữ tiền thật
của người khác. Project này là **mô phỏng có chất lượng production** — đúng như
cách nói trong CV: *"production-grade simulation"*.

> Hay hỏi trong phỏng vấn: "Ở công ty thật, những gì project bạn đang giả lập
> sẽ được thay bằng gì?" → trả lời được mục 1 là điểm cộng.

---

## 3. Những thứ "gần thật" bạn được phép làm (stretch, optional)

| Lựa chọn | Mô tả | Cần đăng ký | Lưu ý |
|---|---|---|---|
| **VNPAY sandbox** | Cổng thanh toán, có trang thanh toán test, IPN (webhook), tài khoản/thẻ test do VNPAY cấp | Đăng ký merchant test trên trang sandbox của VNPAY (miễn phí, nhận `vnp_TmnCode`, `vnp_HashSecret` qua email) | Xác nhận lại link trên trang chính thức VNPAY; IPN cần URL public → dùng ngrok/Cloudflare Tunnel |
| **SePay sandbox** | Cổng thanh toán + webhook biến động số dư, có môi trường sandbox | Tài khoản SePay | Đọc kỹ điều khoản trước khi chuyển sang môi trường thật |
| **MoMo / ZaloPay test env** | Môi trường test cho developer | Tài khoản developer; một số yêu cầu thông tin doanh nghiệp | Kiểm tra điều kiện cá nhân có đăng ký được không |
| **VietQR (sinh mã QR chuyển khoản)** | Sinh QR theo chuẩn NAPAS để demo "QR payment" | Không cần cho việc sinh QR theo chuẩn | Chỉ dùng cho QR nội bộ giả lập hoặc demo; không thu tiền người khác |

Cách làm đúng kiến trúc: tạo interface `PaymentProvider` trong payment-service,
`bank-simulator` là implementation mặc định, `VnpaySandboxProvider` là
implementation thứ hai bật bằng profile. → Thể hiện được **Ports & Adapters**
trong CV mà không phụ thuộc bên thứ ba.

Quy tắc an toàn khi dùng sandbox:
- Chỉ dùng **key sandbox**, lưu trong `.env` (đã `.gitignore`), **không commit**.
- Không bao giờ dùng thẻ/tài khoản thật của bạn để test.
- Nếu public demo: ghi rõ "Demo — không dùng tiền thật", không dùng logo/tên
  ngân hàng hay ví thật để tránh giống giả mạo.

---

## 4. Giới hạn hạ tầng & chi phí

| Hạng mục | Thực tế | Khuyến nghị |
|---|---|---|
| RAM laptop | Toàn bộ stack ~8–12 GB | ≥ 16 GB; dùng Compose profiles; `-Xmx256m` mỗi service |
| Windows | Docker Desktop cần WSL2; Testcontainers cần Docker chạy | Bật WSL2, cấp đủ RAM cho Docker trong `.wslconfig` |
| Staging/production luôn bật | Cần 1 máy chạy 24/7 | Oracle Cloud Always Free (VM ARM, 0đ, cần thẻ xác minh, có lúc hết capacity) hoặc VPS 5–15 USD/tháng — xem `RELEASE_PLAN.md` mục 2 |
| AWS EKS | Riêng control plane đã tính phí theo giờ (vài chục USD/tháng) + node + RDS + MSK | Không dùng EKS cho project cá nhân. Chọn: 1 EC2 + k3s/Compose, hoặc ECS Fargate chạy vài giờ để demo rồi tắt |
| Amazon MSK (Kafka) | Đắt | Chạy Kafka trong container trên EC2, hoặc Redpanda/Confluent free tier |
| Free tier | Giới hạn, dễ vượt | **Bật AWS Budgets alert (ví dụ 5–10 USD) trước khi tạo bất cứ tài nguyên nào**, xóa tài nguyên sau demo |
| Domain + HTTPS | Domain tốn ~vài USD/năm; cert miễn phí (Let's Encrypt) | Optional; có thể chỉ cần video demo + README |
| Webhook từ sandbox thật vào localhost | Không gọi vào được máy bạn | ngrok hoặc Cloudflare Tunnel |

---

## 5. Giới hạn về kiến thức / thời gian (thẳng thắn)

- Microservices nhân độ khó lên nhiều lần (network lỗi, dữ liệu phân tán, debug
  khó). Vì vậy `CHECKLIST.md` cho **làm ít service trước** (identity, ledger,
  payment, bank-simulator), chạy được end-to-end rồi mới thêm service.
- Không có người review/QA/on-call như công ty thật → bù bằng test tự động,
  chaos test thủ công (kill container), và ghi lại "lessons learned" trong README.
- Không có traffic thật → số liệu hiệu năng phải tự đo bằng k6 và ghi trung thực.

---

## Nguồn tham khảo
- [VnEconomy — Tổ chức cung ứng ví điện tử phải có vốn tối thiểu 50 tỷ đồng](https://vneconomy.vn/to-chuc-cung-ung-vi-dien-tu-phai-co-von-toi-thieu-50-ty-dong.htm)
- [Thư viện Pháp luật — Decree 52/2024/ND-CP](https://thuvienphapluat.vn/van-ban/Tien-te-Ngan-hang/Decree-52-2024-ND-CP-regulations-on-cashless-payments-613117.aspx?tab=1)
- [LuatVietnam — Nghị định 52/2024/NĐ-CP](https://luatvietnam.vn/tai-chinh/nghi-dinh-52-2024-nd-cp-cua-chinh-phu-quy-dinh-ve-thanh-toan-khong-dung-tien-mat-336447-d1.html)
- [Deloitte VN — Tax alert Decree 52](https://www2.deloitte.com/content/dam/Deloitte/vn/Documents/tax/vn-tax-alert-decree-52-non-cash-payment-vi.pdf)
- [Viblo — Tích hợp cổng thanh toán VNPAY](https://viblo.asia/p/tich-hop-cong-thanh-toan-vnpay-voi-laravel-Az45bGD6KxY)
- [SePay — Payment Gateway Sandbox](https://developer.sepay.vn/en/cong-thanh-toan/sandbox)
