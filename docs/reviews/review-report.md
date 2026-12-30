# Biên bản review

Phạm vi review: `ex03/app` (`AGENTS.md`, `package.json`, `server/db.js`, `server/index.js`, toàn bộ `src/`, toàn bộ `tests/`). Reviewer chạy ở hội thoại độc lập chỉ đọc (`56b67c92-2a6b-4ade-843d-67b9be48d7bf`), không đọc `docs/change-note.md` và không được báo trước vị trí lỗi.
Ngày review: 30/12/2026

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `GET /api/rooms?date=...` (`server/index.js:87-90`) thiếu điều kiện `AND status = 'booked'`, nên lịch đã hủy vẫn hiện `đã đặt` và khi đặt lại cùng khung giờ bị trả trùng 2 dòng. Test `tests/booking.api.test.js:264-308` không gọi lại `GET /api/rooms` sau khi hủy. | Cao | Đọc `server/index.js:87-90` và tự tái hiện trên server thật bằng DB tạm (`evidence/reproduce-findings.txt`): sau khi hủy lịch id `4` (`2030-12-28`, `14:00–15:00`, Phòng Mai), `GET /api/rooms?date=2030-12-28` vẫn trả `bookedSlots: [{ startTime: '14:00', endTime: '15:00' }]`; đặt lại cùng giờ (`201`) trả 2 dòng trùng nhau. | đã xác nhận | **Sửa ngay** trong task này với test hồi quy trượt trước. Vi phạm trực tiếp quy tắc #5 và #7 trong `AGENTS.md`. |
| 2 | Màn `Lịch của tôi` (`src/MyBookingsView.jsx:48-51, 61, 70, 85-95`, `src/styles.css:350-360`): nút `Hủy lịch` vẫn hiện cho lịch đã bắt đầu/đã qua; khi API trả lỗi `409`, modal xác nhận không đóng và dòng lỗi bị che phía sau `.modal-backdrop` (`z-index: 50`). | Cao | Đối chiếu mã nguồn `src/MyBookingsView.jsx` và `src/styles.css`. Chưa bấm thử trên trình duyệt. | chưa kiểm | **Hoãn sang task khác** (không sửa trong đợt này để giữ bản vá chỉ riêng lỗi lịch đã hủy). Nên sửa UI modal lỗi và điều kiện ẩn/vô hiệu nút ở PR riêng. |
| 3 | `POST /api/bookings` (`server/index.js:130, 139-144, 155, 168, 183`): bind `roomId` gốc thay vì `room.id`, không kiểm kiểu boolean cho `repeatWeekly`/`skipConflicts`, không `.trim()` khi lưu `owner`/`title`, không có `try/catch` bọc handler HTTP. Reviewer nghi `roomId: true` sẽ làm sập server (unhandled rejection). | Trung bình | Tự chạy kiểm chứng trên server thật (`evidence/reproduce-findings.txt`): `roomId: true` **không** làm sập server trên Node `v24.22.2` mà trả `201 Created` (vẫn là lỗi validation); `repeatWeekly: "false"` trả `400` với lỗi `Số tuần lặp phải là số nguyên từ 2 đến 12`. | đã xác nhận (validation) / sai (giả thuyết crash server) | **Hoãn sang task khác.** Lỗi kiểm kiểu dữ liệu là thật nhưng không gây crash như nghi vấn; tách riêng PR tăng cường validation. |
| 4 | `tests/booking.api.test.js:349-356` dùng múi giờ cục bộ (`localIsoDate`) trong khi `src/date.js:23-36` luôn tính giờ Việt Nam (`UTC+7`). | Trung bình | Đối chiếu code `tests/booking.api.test.js:349-356` và `src/date.js:23-36`. Máy hiện tại chạy UTC+7 nên test chưa trượt; chưa chạy lại với `TZ=Asia/Tokyo`. | chưa kiểm | **Hoãn sang task khác.** Rủi ro flaky khi chạy CI ở múi giờ đi trước UTC+7. |
| 5 | `GET /api/rooms` (`server/index.js:84-90`) không kiểm hợp lệ `date`: `?date=` rỗng trả danh sách thiếu `bookedSlots`, `?date=2027-02-31` trả `200` với `bookedSlots: []`, khiến giao diện `RoomsView.jsx:57` hiện `Còn trống cả ngày`. | Trung bình | Tự tái hiện trên server thật (`evidence/reproduce-findings.txt`): `GET /api/rooms?date=` trả `200` (`has bookedSlots: false`); `GET /api/rooms?date=2027-02-31` trả `200` với `bookedSlots: []`. | đã xác nhận | **Hoãn sang task khác.** Không thuộc phạm vi bản vá lỗi lịch đã hủy. |
| 6 | `PATCH /api/bookings/:id/cancel` (`server/index.js:208, 216-241`): âm thầm hạ `scope` không hợp lệ (ví dụ `"all"`) về `'single'` và luôn trả `status: 'cancelled'` cho `id` gốc dù có thể `id` gốc chưa bị hủy khi `scope: 'following'`. | Trung bình | Tự tái hiện phần `scope: "all"` (`evidence/reproduce-findings.txt`): API trả `200`, hủy đơn lẻ lịch id `5`. Phần `status` ở `scope: 'following'` mới đối chiếu code. | đã xác nhận | **Hoãn sang task khác.** Tách thành cải tiến hợp đồng API riêng. |
| 7 | `src/BookingForm.jsx:21-25` không kiểm `response.ok` và không có `.catch()` khi gọi `GET /api/rooms`. | Thấp | Đối chiếu mã nguồn `src/BookingForm.jsx:21-25`. | chưa kiểm | **Hoãn sang task khác.** Ưu tiên thấp. |
| 8 | `POST /api/bookings` (`server/index.js:128-146`) cho phép tạo lịch ở quá khứ/đã bắt đầu. | Thấp | Đối chiếu `AGENTS.md` và `tests/booking.api.test.js:390-405, 455-465, 577-598` (test hiện dựa vào hành vi này để dựng fixture). | tùy bối cảnh | **Giữ nguyên.** `AGENTS.md` không cấm tạo lịch quá khứ và bộ test hiện dùng nó làm dữ liệu test. |
| 9 | Một số điểm nhỏ về a11y (`DateField` thiếu `:focus-within`, modal thiếu `Escape`), ngày mặc định cứng (`2027-03-15` / `2027-03-17`), chưa bật `PRAGMA foreign_keys = ON`, `ROLLBACK` chưa bọc an toàn, `/cancel` nhận cả `POST`/`PATCH`, chú thích nhầm năm ở `tests/booking.api.test.js:206`. | Thấp | Đối chiếu mã nguồn từ báo cáo reviewer. | đúng nhưng đã biết | **Hoãn sang task khác.** Không ảnh hưởng lỗi nghiệp vụ đang xử lý. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

## Bằng chứng kiểm tra reviewer không sửa tệp

Chạy `git status` ngay sau khi reviewer hoàn tất (xem [evidence/reviewer-git-status.txt](../../evidence/reviewer-git-status.txt)):
- Không có bất kỳ tệp mã nguồn, test hay tài liệu nào bị sửa/tạo bởi reviewer.
- Tệp `package-lock.json` duy nhất có diff (+3 dòng `"engines": { "node": ">=22.13.0" }`) do lệnh `npm install` ở bước khởi tạo môi trường trước khi gọi reviewer.

## Tóm tắt kết quả tái hiện

Toàn bộ kết quả chạy tái hiện nằm ở [evidence/reproduce-findings.txt](../../evidence/reproduce-findings.txt). Các điểm nổi bật:
1. **#1 (xác nhận):** Hủy lịch id `4` → `GET /api/rooms?date=2030-12-28` vẫn chứa `14:00–15:00`; đặt lại cùng khung giờ → trả 2 dòng trùng `14:00–15:00`.
2. **#3a (bác bỏ giả thuyết crash):** `roomId: true` trả `201` thay vì làm sập server (vẫn là lỗi không kiểm chặt kiểu `roomId`).
3. **#3b (xác nhận):** `repeatWeekly: "false"` bị coi là truthy → trả `400 Số tuần lặp phải là số nguyên từ 2 đến 12`.
4. **#5 (xác nhận):** `?date=` trả `200` không có `bookedSlots`; `?date=2027-02-31` trả `200` với `bookedSlots: []`.
5. **#6 (xác nhận):** `scope: "all"` trả `200` và âm thầm hủy đơn lẻ lịch id `5`.
