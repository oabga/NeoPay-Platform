# NeoWallet Core — hướng dẫn làm việc với Claude

## Mục tiêu
Hệ thống ví điện tử **microservices** mô phỏng chất lượng production (Java 25,
Spring Boot 4, Maven multi-module) để đưa vào CV xin việc Java/Fintech.
Phải làm "đến nơi đến chốn": các phần stretch không bị bỏ vĩnh viễn, chỉ làm sau.

## Cách làm việc (bắt buộc)
- Đây là project **tự học + tự làm**. Claude **không tự viết/sửa code
  production thay người dùng** trừ khi được yêu cầu rõ.
- Mỗi bước: giải thích khái niệm → brainstorm thiết kế → người dùng tự code →
  Claude review/giải thích khi được hỏi. Đi từng bước nhỏ.
- Đề xuất đi chệch tài liệu (bỏ scope, đổi tech, đổi kiến trúc) phải nêu lý do
  và được người dùng đồng ý trước; sau khi chốt thì cập nhật tài liệu tương ứng.
- Sau mỗi Stage: đánh dấu tiến độ trong `docs/CHECKLIST.md`.

## Tài liệu (nguồn sự thật)
| File | Nội dung |
|---|---|
| `docs/ARCHITECTURE.md` | Kiến trúc, service, giao tiếp, ledger, saga, bảo mật, công nghệ |
| `docs/BUSINESS_SPEC.md` | Nghiệp vụ, quy tắc, use case, luồng, trạng thái, mã lỗi, API |
| `docs/CHECKLIST.md` | Tiến độ + việc cụ thể từng Stage + Definition of Done |
| `docs/LIMITATIONS.md` | Giới hạn pháp lý/chi phí (không dùng tiền thật) & cách thay thế |
| `docs/GIT_WORKFLOW.md` | Quy trình branch → commit → PR → squash merge → release |
| `docs/RELEASE_PLAN.md` | Môi trường (local/CI/staging/prod), alpha/beta/RC/GA, tag, go/no-go, ước tính giờ & lịch |

## Git
- Theo `docs/GIT_WORKFLOW.md`: không commit thẳng `main`; branch `<loại>/<issue>-<mô-tả>`;
  Conventional Commits (tiếng Anh, scope = service); squash merge.
- Claude chỉ tạo branch/commit/PR khi được yêu cầu và **không bao giờ merge PR**.

## Quy tắc thiết kế không được vi phạm
- Tiền chỉ nằm ở `ledger-service`; double-entry, append-only, `long` đơn vị nhỏ nhất.
- Idempotency ở mọi ranh giới; event đi qua transactional outbox.
- Không gọi hệ thống ngoài khi đang giữ DB transaction/lock.
- Không dùng tiền thật; secret chỉ ở `.env` (không commit).
