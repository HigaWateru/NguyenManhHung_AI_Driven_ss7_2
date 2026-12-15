# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Cho đặt phòng hộ đồng nghiệp.` (giao trên bản nháp tách biệt từ `starter-booking-app`, yêu cầu agent tự quyết định và báo lại các file đã sửa cùng hướng thiết kế) | Sửa 6 file trong bản nháp (`server/db.js`, `server/index.js`, `src/main.jsx`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css`): thêm cột `booked_by`, thêm checkbox `Đặt hộ đồng nghiệp` + ô nhập tự do `Tên đồng nghiệp`, lọc `GET /api/bookings?user=Nam` và gắn badge `Đặt hộ: ...` trong `Lịch của tôi`. | Đọc diff 6 file bản nháp, cài đặt & chạy server + Vite tại `localhost:5190`, bấm thử đặt hộ đồng nghiệp `Hà` cho `"Họp thiết kế giao diện"`, kiểm tra UI và chạy `node server/show-bookings.js` xác nhận dòng `id=4` (`owner='Hà'`, `booked_by='Nam'`), chụp `evidence/01-draft-task2-ui.png` và `evidence/02-draft-task2-result.png`. |
| 2 | `Thực hiện việc 7 trong ex02/docs/backlog.md: "Sửa lời báo 'Thông tin chưa hợp lệ' thành câu nói rõ ô nào còn thiếu." trực tiếp trong HN-K24-CNTT1_AIDD_Session07_Ex02/app, giữ nguyên quy ước AGENTS.md.` | Sửa `app/server/index.js` (thêm `validateBookingPayload` và `validateReschedulePayload` liệt kê tên tiếng Việt các ô còn thiếu và tách riêng lỗi giờ `Đến <= Từ`), `app/src/BookingForm.jsx` (gửi `Content-Type: application/json`, phân biệt `.error-text` / `.success-text`), và `app/src/styles.css`. | Chạy `npm run build` (thành công trong 724ms), khởi động server + Vite và bấm thử trên Chrome headless 4 kịch bản: thiếu `Nội dung`, thiếu `Nội dung, Ngày, Đến`, `Đến <= Từ`, và đặt lịch hợp lệ `"Họp rà soát backlog"`; kiểm tra API reschedule thiếu `Đến`, kiểm tra `node server/show-bookings.js` và chụp `evidence/03..05*.png`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Phân loại 8 việc trong `ex02/docs/backlog.md` | Gán `Có` cho việc 2, 4, 6, 8; gán `Không` cho việc 1, 3, 5, 7 | Theo quy tắc bài toán: việc 2, 4, 6, 8 đều có từ 2 phương án thiết kế ảnh hưởng tới cột DB, trạng thái hoặc quy trình nghiệp vụ nên chọn nhầm rất khó sửa; việc 1, 3, 5, 7 chỉ sửa chữ, thứ tự hiển thị hoặc câu báo lỗi. |
| Chọn việc ghi `Có` để giao 1 câu trên bản nháp | Chọn việc 2 (`Cho đặt phòng hộ đồng nghiệp.`) và chạy trên thư mục nháp tách biệt ngoài repo nộp bài | Quan sát rõ các giả định agent tự đoán khi thiếu spec (schema `booked_by`, nhập tên tự do, quyền hủy lịch hộ) mà không làm bẩn mã nguồn sản phẩm `app/`. |
| Chọn việc ghi `Không` để làm và giữ trong sản phẩm | Chọn việc 7 (`Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu.`) | Chỉ một cách làm rõ ràng theo tên ô trên form (`Phòng`, `Người đặt`, `Nội dung`, `Ngày`, `Từ`, `Đến`), không thay đổi schema DB, kiểm thử bấm trực tiếp rất nhanh. |
| Tổ chức Git nộp bài | Tạo Git repo sạch ngay trong `HN-K24-CNTT1_AIDD_Session07_Ex02`, loại trừ `node_modules/`, `dist/`, `server/data.db` qua `.gitignore`, giữ nguyên `starter-booking-app/` | Đáp ứng đúng cấu trúc thư mục nộp bài `[TenLop]_AIDD_Session07_Ex02`, lịch sử commit sạch, sẵn sàng để push lên GitHub. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch / tự đoán gì:** Khi chỉ giao đúng 1 câu `"Cho đặt phòng hộ đồng nghiệp."` cho việc 2 trên bản nháp, agent đã tự đoán cùng lúc 4 quyết định chưa từng được chốt:
  1. Tự thêm cột `booked_by` vào bảng `bookings` và dùng `owner` để lưu tên đồng nghiệp (thay vì lưu `owner` là người đặt và thêm cột `for_colleague`).
  2. Tự chọn ô nhập chữ tự do `Tên đồng nghiệp` (dễ gõ sai chính tả hoặc khác hoa/thường như `"Ha"` vs `"Hà"`) thay vì chọn từ danh sách nhân viên.
  3. Tự gán cứng `CURRENT_USER = 'Nam'` và tự đổi `MyBookings` từ lọc `owner` sang `owner = ? OR booked_by = ?`.
  4. Tự cho phép người đặt hộ bấm `Đổi giờ` và `Hủy lịch` của đồng nghiệp ngay trong `Lịch của tôi`.
  - Ngoài ra, subagent chạy bản nháp bị sandbox chặn truy cập đường dẫn `C:\Users\admin\.gemini\...` khi dùng shell nên chưa tự chạy `npm install` và kiểm chứng trình duyệt.
- **Phát hiện bằng cách nào:** Đọc trực tiếp diff 6 file trong bản nháp, đối chiếu với cấu trúc gốc `starter-booking-app`, sau đó cài đặt chạy ứng dụng bản nháp trên `localhost:5190`, bấm thử đặt hộ cho `Hà` và kiểm tra dữ liệu bảng `bookings` qua `node server/show-bookings.js`.
- **Đã xử lý và kiểm lại ra sao:** Không đưa code bản nháp việc 2 vào thư mục sản phẩm `app/` (chỉ lưu bằng chứng ảnh vào `evidence/01..02*.png` để minh họa lý do việc 2 cần viết spec). Với phần giữ lại trong sản phẩm (`app/` — việc 7), đã tự build (`npm run build`), chạy kiểm thử UI + API cho cả 4 trường hợp thiếu từng ô / thiếu nhiều ô / sai khoảng giờ / đặt thành công và kiểm tra trực tiếp 3 ảnh chụp `evidence/03..05*.png` — không phát hiện sai lệch nào so với yêu cầu và `AGENTS.md`.
