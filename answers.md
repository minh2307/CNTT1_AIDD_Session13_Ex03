# Tổng hợp kết quả Bài 03 (Session 13)

## 1. Lời giao review đủ 4 điều

Lời giao nguyên văn (lưu tại [evidence/review-prompt.txt](evidence/review-prompt.txt)) được gửi cho một hội thoại độc lập chỉ đọc (`research` subagent `56b67c92-2a6b-4ade-843d-67b9be48d7bf`) và **không tiết lộ** lỗi nằm ở đâu, không cho đọc `docs/change-note.md`:

| Thành phần | Nội dung trong lời giao |
|---|---|
| Đọc cái gì | `AGENTS.md`, `package.json`, `server/db.js`, `server/index.js`, toàn bộ `src/` và `tests/`. |
| Tìm cái gì | Sai lệch logic nghiệp vụ so với 10 quy tắc `AGENTS.md`, lỗi biên/validation/ngoại lệ/API contract, khoảng trống trong bộ test, sai khác UI. |
| Báo thế nào | Báo cáo tiếng Việt gồm danh sách phát hiện (mã, mức độ, `tệp:dòng`, bằng chứng, tác động & cách tái hiện; tối thiểu 3 phát hiện cụ thể) và mục "Chưa kiểm / Giới hạn". |
| Không làm gì | Không sửa/tạo/xóa tệp, không vá trực tiếp, không chạy lệnh làm đổi git/CSDL/gói cài đặt, không đoán mò, không đọc tệp ngoài phạm vi. |

## 2. Kiểm chứng reviewer không sửa tệp

Chạy `git status` ngay sau khi reviewer hoàn tất — kết quả lưu tại [evidence/reviewer-git-status.txt](evidence/reviewer-git-status.txt):
- Không có tệp mã nguồn, test hay tài liệu nào bị reviewer sửa/tạo.
- Thay đổi duy nhất ở `package-lock.json` (+3 dòng `"engines": { "node": ">=22.13.0" }`) phát sinh từ lệnh `npm install` ở bước khởi tạo môi trường trước khi gọi reviewer.

## 3. Biên bản review & Tái hiện phát hiện

- Biên bản đầy đủ (9 phát hiện theo đúng mẫu `templates/review-report.md`): [docs/reviews/review-report.md](docs/reviews/review-report.md).
- Kết quả tự tái hiện trên server thật bằng DB tạm: [evidence/reproduce-findings.txt](evidence/reproduce-findings.txt):
  - **#1 (xác nhận):** Sau khi hủy lịch id `4`, `GET /api/rooms?date=2030-12-28` vẫn trả `14:00–15:00`; đặt lại cùng khung giờ trả 2 dòng trùng `14:00–15:00`.
  - **#3a (bác bỏ nghi vấn crash):** `roomId: true` trả `201` thay vì làm sập server.
  - **#3b (xác nhận):** `repeatWeekly: "false"` trả `400 Số tuần lặp phải là số nguyên từ 2 đến 12`.
  - **#5 (xác nhận):** `?date=` trả `200` không có `bookedSlots`; `?date=2027-02-31` trả `200` với `bookedSlots: []`.
  - **#6 (xác nhận):** `scope: "all"` trả `200` và hủy đơn lẻ lịch id `5`.

## 4. Sửa riêng lỗi lịch đã hủy theo TDD (test trượt trước)

| Bước | Thay đổi / Lệnh kiểm | Bằng chứng |
|---|---|---|
| Test trượt trước (Red) | Thêm kiểm tra `GET /api/rooms?date=2030-12-28` sau khi hủy (`bookedSlots` phải rỗng) và sau khi đặt lại (chỉ 1 slot) trong `tests/booking.api.test.js:289-313`. Chạy `npm test` → 26 pass, 1 fail (`EXIT_CODE=1`). | [evidence/test-before-fix.txt](evidence/test-before-fix.txt) |
| Bản vá tối thiểu (Green) | Sửa đúng 1 dòng ở `server/index.js:87`: thêm `AND status = 'booked'` vào truy vấn `GET /api/rooms`. Chạy `npm test` → 27/27 pass. | [evidence/test-after-fix.txt](evidence/test-after-fix.txt) |
| Kiểm chứng lại API thật | Gọi lại chuỗi tạo → hủy → `GET /api/rooms` (`bookedSlots: []`) → đặt lại → `GET /api/rooms` (đúng 1 slot `14:00–15:00`). | [evidence/verify-after-fix.txt](evidence/verify-after-fix.txt) |
