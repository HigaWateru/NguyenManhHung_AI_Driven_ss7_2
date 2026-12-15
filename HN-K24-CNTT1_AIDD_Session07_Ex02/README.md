# S07 Bài 02 - Việc nào cần viết spec

- **Họ và tên:** Nguyễn Mạnh Hùng
- **Lớp:** HN-K24-CNTT1
- **Thư mục nộp bài:** `HN-K24-CNTT1_AIDD_Session07_Ex02`

---

## 1. Bảng phân loại đủ 8 việc (`ex02/docs/backlog.md`)

**Quy tắc áp dụng:** Cần viết spec khi có ít nhất hai cách làm hợp lý cho một tình huống và chọn sai thì khó sửa sau (dễ làm sai dữ liệu, gãy quy trình nghiệp vụ hoặc khó hoàn tác).

| Việc | Cần spec? | Hai cách làm hợp lý (nếu cần) | Chọn sai thì hỏng gì |
|---|---|---|---|
| 1. Đổi chữ nút "Đặt phòng này" thành "Chọn phòng" | Không (ví dụ) | không có | sửa lại chữ là xong |
| 2. Cho đặt phòng hộ đồng nghiệp | Có | **Cách A:** Thêm cột `booked_by` tách khỏi `owner` trong DB, hiện lịch đặt hộ trong "Lịch của tôi" và cho phép người đặt hộ đổi/hủy.<br>**Cách B:** Chỉ mở ô chọn/nhập `owner` lưu thẳng tên đồng nghiệp, không lưu `booked_by` và chỉ chủ phòng mới thấy/sửa lịch. | Sai schema DB (`bookings`) và phân quyền quản lý lịch; mất dấu người đặt hộ, người đặt hộ không kiểm soát được lịch đã tạo và dữ liệu cũ thiếu cột khó migrate về sau. |
| 3. Thêm lời nhắn "Đang lưu..." khi bấm Đặt phòng | Không | không có | Không đụng tới dữ liệu DB; chỉ là trạng thái loading tạm thời trên UI, đổi câu chữ hoặc vị trí chỉ sửa vài dòng JSX. |
| 4. Không cho đặt phòng vào cuối tuần, trừ trường hợp đặc biệt | Có | **Cách A:** Chặn user thường đặt Thứ Bảy/Chủ Nhật, nếu đặc biệt thì tạo lịch ở trạng thái `pending_approval` chờ quản trị viên duyệt.<br>**Cách B:** Cho đặt ngay nếu người dùng tích "Trường hợp đặc biệt" và nhập lý do, lưu cờ ngoại lệ tự động duyệt. | Sai quy trình nghiệp vụ và cấu trúc DB; chặn cứng quá thì hỏng ca trực/sự kiện cuối tuần, mở lỏng quá thì mất kiểm soát phòng họp và thiếu dữ liệu lý do/duyệt. |
| 5. Sắp xếp phòng ở màn Phòng họp theo sức chứa tăng dần | Không | không có | Chỉ là thứ tự hiển thị danh sách phòng theo `capacity ASC`, sửa một dòng `ORDER BY` hoặc `.sort()` là xong, không ảnh hưởng dữ liệu đặt phòng. |
| 6. Tự hủy lịch nếu không ai đến | Có | **Cách A:** Thêm bước bắt buộc Check-in trong X phút đầu cuộc họp; quá hạn hệ thống tự ghi `cancelled_at` kèm `cancel_reason = 'no_show'`.<br>**Cách B:** Lễ tân hoặc người quản lý xác nhận vắng mặt thủ công, hoặc gửi cảnh báo trước khi hủy. | Dễ tự hủy nhầm cuộc họp đang diễn ra khi người họp quên check-in, thiếu cột phân biệt tự hủy do vắng mặt với chủ động hủy (`checked_in_at`, `cancel_reason`), gây tranh chấp phòng. |
| 7. Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu | Không | không có | Chỉ tách thông báo lỗi theo các trường bắt buộc đã có sẵn; chỉnh sửa câu chữ ở API/UI rất nhanh, không làm thay đổi dữ liệu hay schema DB. |
| 8. Ngừng sử dụng một phòng | Có | **Cách A:** Đánh dấu mềm (`is_active = 0` / `disabled_at`) để ẩn khỏi form đặt mới, đồng thời chốt rõ giữ nguyên hay tự hủy các lịch đã đặt trong tương lai.<br>**Cách B:** Xóa hẳn dòng phòng khỏi `rooms` hoặc chặn không cho ngừng phòng khi còn lịch tương lai. | Xóa cứng sẽ gãy khóa ngoại `bookings.room_id` và mất lịch sử đặt phòng; xử lý sai lịch tương lai khiến người họp mất phòng đột ngột hoặc vẫn đến họp ở phòng đang bảo trì, rất khó hoàn tác. |

---

## 2. Thử nghiệm việc ghi "Có" trên bản nháp (`Việc 2: Cho đặt phòng hộ đồng nghiệp`)

- **Môi trường thử nghiệm:** Thực hiện trên bản sao nháp tách biệt của `starter-booking-app` (không đưa vào mã nguồn sản phẩm `app/`).
- **Lời giao đúng 1 câu đã dùng:**
  > `"Cho đặt phòng hộ đồng nghiệp."`
- **Những gì agent đã tự chọn và tự đoán khi không có spec:**
  1. **Schema DB (`server/db.js`):** Tự ý thêm cột `booked_by TEXT` vào bảng `bookings` (và `ALTER TABLE` cho DB cũ), quy ước `owner` là tên đồng nghiệp còn `booked_by` là người thao tác đặt hộ; các dòng seed cũ có `booked_by = NULL`.
  2. **Danh tính người dùng (`src/main.jsx`):** Tự gán cứng `CURRENT_USER = 'Nam'` truyền xuống `BookingForm` và `MyBookings`.
  3. **Cách chọn đồng nghiệp (`src/BookingForm.jsx`):** Thêm checkbox `Đặt hộ đồng nghiệp` và ô nhập tự do `Tên đồng nghiệp` (thay vì dropdown danh sách nhân viên), chặn nhập trùng với `Nam`.
  4. **Hiển thị & quyền sửa/hủy (`server/index.js`, `src/MyBookings.jsx`):** Đổi `GET /api/bookings` sang lọc `?user=Nam` (`b.owner = ? OR b.booked_by = ?`), hiển thị cả lịch đặt hộ trong `Lịch của tôi` kèm badge `Đặt hộ: Hà` và cho phép người đặt hộ bấm `Đổi giờ` / `Hủy lịch`.
- **Kết quả kiểm tra thực tế (UI & `npm run show:bookings`):**
  - Sau khi gửi form đặt hộ đồng nghiệp `Hà` cho `"Họp thiết kế giao diện"` (`2026-12-16`, `10:00–11:00`), giao diện báo `"Đã đặt phòng hộ Hà"` và bảng `bookings` ghi dòng `id = 4 | room_id = 1 | owner = 'Hà' | booked_by = 'Nam'`.
  - **Rủi ro nếu nhóm muốn cách khác:** Nếu thực tế nhóm muốn đồng nghiệp chọn từ danh sách nhân viên chuẩn (tránh gõ sai `"Ha"` / `"Hà"`), hoặc không muốn người đặt hộ nhìn thấy/hủy được lịch riêng của đồng nghiệp, thì cả DB (`booked_by`, tên tự do) lẫn API/UI đều phải thiết kế lại từ đầu. Điều này chứng minh **Việc 2 bắt buộc phải viết spec trước**.

![Giao diện bản nháp đặt phòng hộ đồng nghiệp](evidence/01-draft-task2-ui.png)

![Kết quả lịch đặt hộ hiển thị trong Lịch của tôi trên bản nháp](evidence/02-draft-task2-result.png)

---

## 3. Kết quả việc ghi "Không" giữ trong sản phẩm (`Việc 7`)

**Việc đã chọn:** `7. Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu.`

- **Thay đổi giữ lại trong sản phẩm (`app/`):**
  - `app/server/index.js`: Thêm hàm `validateBookingPayload` và `validateReschedulePayload` kiểm tra từng trường bắt buộc theo nhãn tiếng Việt trên giao diện (`Phòng`, `Người đặt`, `Nội dung`, `Ngày`, `Từ`, `Đến`), trả về câu rõ ràng dạng `"Vui lòng nhập đầy đủ: <các ô còn thiếu>."`, đồng thời tách riêng lỗi khoảng giờ `"Giờ kết thúc (Đến) phải sau giờ bắt đầu (Từ)."` và lỗi định dạng JSON `"Dữ liệu gửi lên không đúng định dạng."`.
  - `app/src/BookingForm.jsx` & `app/src/styles.css`: Gửi `Content-Type: application/json`, phân biệt màu hiển thị thông báo lỗi (`.error-text`) và thành công (`.success-text`), đồng bộ `initialRoomId` khi chọn phòng từ màn `Phòng họp`.
- **Kết quả build và bấm thử trên trình duyệt:**
  - `npm run build` trong `app/` chạy thành công (`✓ built in 724ms`).
  - Thiếu `Nội dung`: giao diện báo `"Vui lòng nhập đầy đủ: Nội dung."`.
  - Thiếu nhiều ô (`Nội dung`, `Ngày`, `Đến`): giao diện báo `"Vui lòng nhập đầy đủ: Nội dung, Ngày, Đến."`.
  - Giờ `Đến <= Từ`: giao diện báo `"Giờ kết thúc (Đến) phải sau giờ bắt đầu (Từ)."`.
  - `PATCH /api/bookings/1/reschedule` thiếu `Đến`: API trả `400` với `"Vui lòng nhập đầy đủ: Đến."`.
  - Nhập đủ thông tin hợp lệ (`"Họp rà soát backlog"`, `2026-12-16`, `09:00–10:00`): giao diện báo `"Đã đặt phòng"`, lịch mới xuất hiện đúng trong `Lịch của tôi` (`Thứ Tư, 16/12 · 09:00–10:00`) và được lưu trong SQLite (`show:bookings`).

![Báo lỗi rõ ô Nội dung còn thiếu](evidence/03-product-task7-missing-title.png)

![Báo lỗi rõ nhiều ô còn thiếu: Nội dung, Ngày, Đến](evidence/04-product-task7-multiple-missing.png)

![Đặt phòng hợp lệ và hiển thị trong Lịch của tôi](evidence/05-product-task7-success-and-my-bookings.png)

---

## 4. Nhóm nên dùng câu hỏi nào để quyết định có viết spec hay không

1. Yêu cầu này có từ hai cách làm hợp lý trở lên mà nhóm chưa thống nhất sẵn một đáp án duy nhất không?
2. Nếu agent tự đoán nhầm một cách, việc sửa lại sau có làm sai dữ liệu DB, gãy quy trình nghiệp vụ hoặc tốn công làm lại từ đầu không?
3. Nếu cả hai câu đều là "Có" thì viết spec trước khi giao việc; nếu không thì giao thẳng, bấm thử và kiểm tra kết quả.

---

## 5. Cấu trúc thư mục & Cách chạy sản phẩm

- `app/` — Ứng dụng đặt phòng họp đã tích hợp hoàn chỉnh **Việc 7**.
- `evidence/` — Ảnh chụp màn hình kiểm chứng bản nháp (**Việc 2**) và sản phẩm (**Việc 7**).
- `ai-log.md` — Nhật ký giao việc theo mẫu chuẩn.
- `README.md` — Bảng phân loại 8 việc, kết quả thử nghiệm và 3 dòng câu hỏi quyết định viết spec.

Chạy ứng dụng trong `app/`:

```bash
cd app
npm install
npm run server
npm run dev
```

Mở `http://localhost:5190`. Kiểm tra dữ liệu SQLite bằng `npm run show:bookings`.
