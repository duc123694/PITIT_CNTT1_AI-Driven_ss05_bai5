# Bàn giao các việc còn lại (Bài 10 — Tách hội thoại dài của Nam)

## 1. Bối cảnh & Nguyên tắc làm việc
- **Nguồn yêu cầu:** `ex10/docs/chat-log.md` (3 việc bị đan xen trong một hội thoại dài của Nam).
- **Dự án đích:** `starter-booking-app` (đã khởi tạo git cục bộ để mỗi việc được kiểm và commit riêng).
- **Cách tổ chức đã chọn:** **1 việc = 1 hội thoại riêng = 1 commit riêng**. Làm xong, kiểm đủ tiêu chí, commit sạch rồi mới mở hội thoại mới cho việc tiếp theo.
- **Quy tắc nghiệp vụ bắt buộc:**
  - Mọi yêu cầu của **chị Linh** trong `chat-log.md` vẫn giữ nguyên hiệu lực.
  - Không gộp nhiều việc vào cùng một commit; không sửa ngoài phạm vi file của từng việc.

---

## 2. Đã xong & đã commit (Việc 1)
- **Việc 1 — Tìm kiếm theo nội dung ở màn "Lịch của tôi"**
  - **Commit:** `000ad48` (`feat(my-bookings): add case-insensitive title search with empty state`) trong `starter-booking-app`.
  - **File đã sửa:** `src/MyBookings.jsx`, `src/styles.css`.
  - **Đã đáp ứng:**
    - Ô tìm kiếm theo nội dung (`booking.title`), lọc ngay khi gõ.
    - Không phân biệt chữ hoa/chữ thường (`toLocaleLowerCase('vi')`).
    - Khi không khớp lịch nào, hiển thị đúng thông báo chị Linh yêu cầu: **`Không tìm thấy lịch phù hợp`** (vẫn giữ nguyên trạng thái `"Bạn chưa có lịch đặt phòng nào."` khi danh sách gốc rỗng).
    - `npm run build` thành công, không sửa backend/DB.

---

## 3. Việc còn lại 1 (Việc 2) — Hiện số lịch của mỗi phòng theo ngày ở màn "Phòng họp"

### Những gì đã chốt
1. Màn **Phòng họp** (`src/Rooms.jsx`) có bộ chọn ngày (`<input type="date">`).
2. Mỗi thẻ phòng hiển thị **số lịch đặt của phòng đó trong ngày đang chọn** (ví dụ: `Số lịch ngày 14/12/2026: 1` hoặc `1 lịch trong ngày`).
3. **Yêu cầu bắt buộc của chị Linh:**
   - **Ngày mặc định là `14/12/2026`** (giá trị ISO: `2026-12-14`).
   - **Lịch đã hủy không được đếm** (chỉ đếm các bản ghi có `cancelled_at IS NULL`).

### Phạm vi file dự kiến
- `server/index.js`: Mở rộng `GET /api/rooms` hỗ trợ query `?date=YYYY-MM-DD` (nếu không truyền hoặc truyền hợp lệ thì tính `bookingCount` cho từng phòng bằng `LEFT JOIN` / `COUNT` với điều kiện `b.date = ? AND b.cancelled_at IS NULL`; vẫn giữ đủ các trường `id, name, capacity` để không làm hỏng màn `BookingForm` và `MyBookings`).
- `src/Rooms.jsx`: Thêm state `selectedDate` mặc định `'2026-12-14'`, gọi `GET /api/rooms?date=${selectedDate}` mỗi khi đổi ngày, hiển thị số lịch của từng phòng.
- `src/styles.css`: Thêm style gọn cho thanh chọn ngày và dòng hiển thị số lịch trên `.room-card`.

### Tiêu chí kiểm thử trước khi commit
- Mở màn **Phòng họp**: ô chọn ngày mặc định là `2026-12-14` (`14/12/2026`).
- Với dữ liệu seed ban đầu (`npm run show:bookings`):
  - Ngày `2026-12-14`: **Phòng Sen = 1**, **Phòng Trúc = 1**, **Phòng Mai = 0**.
  - Đổi sang ngày `2026-12-15`: **Phòng Sen = 0**, **Phòng Trúc = 0**, **Phòng Mai = 1**.
  - Đổi sang ngày không có lịch (ví dụ `2026-12-20`): cả 3 phòng đều `0`.
- **Kiểm chứng quy tắc chị Linh (không đếm lịch đã hủy):** Hủy một lịch ngày `2026-12-14` (ví dụ `PATCH /api/bookings/1/cancel` hoặc hủy trên màn Lịch của tôi), quay lại màn Phòng họp ngày `2026-12-14` → **Phòng Sen phải giảm từ 1 xuống 0**.
- Kiểm tra `GET /api/rooms` không truyền `?date` vẫn trả danh sách phòng hợp lệ cho `BookingForm` và `MyBookings`.
- Chạy `npm run build` sạch lỗi, kiểm `git diff` chỉ chạm 3 file trong phạm vi, rồi commit riêng (gợi ý: `feat(rooms): show active booking count per room by date`).

### Lời giao việc mẫu (dùng cho Hội thoại mới #2)
> Làm duy nhất **Việc 2** trên `starter-booking-app`: hiển thị số lịch của mỗi phòng theo ngày chọn được ở màn **Phòng họp**.
> - Quy tắc bắt buộc (của chị Linh): ngày mặc định là **`14/12/2026`** (`2026-12-14`); **lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm**.
> - Phạm vi: chỉ sửa `server/index.js`, `src/Rooms.jsx`, `src/styles.css`; không đổi màn `Đặt phòng` hay `Lịch của tôi`.
> - Xong thì kiểm thử các ngày `2026-12-14`, `2026-12-15`, và trường hợp có lịch đã hủy, chạy `npm run build`, rồi commit riêng 1 commit cho việc này.

---

## 4. Việc còn lại 2 (Việc 3) — Đổi tiêu đề màn "Đặt phòng" thành "Đặt phòng mới"

### Những gì đã chốt
1. Đổi tiêu đề (`<h1>`) của màn **Đặt phòng** từ `'Đặt phòng họp'` thành **`'Đặt phòng mới'`**.
2. Giữ nguyên tiêu đề các màn khác (`Phòng họp`, `Lịch của tôi`) và chưa đổi nhãn nút điều hướng nếu không có yêu cầu thêm.

### Phạm vi file dự kiến
- `src/main.jsx`: Sửa `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.

### Tiêu chí kiểm thử trước khi commit
- Chuyển sang tab **Đặt phòng** (hoặc bấm `Đặt phòng này` từ màn Phòng họp): tiêu đề `<h1>` hiển thị đúng **`Đặt phòng mới`**.
- Hai tab còn lại (`Phòng họp`, `Lịch của tôi`) giữ nguyên tiêu đề.
- Chạy `npm run build` thành công, kiểm `git diff` chỉ thay đúng 1 dòng ở `src/main.jsx`, rồi commit riêng (gợi ý: `feat(booking): rename booking screen title to Dat phong moi`).

### Lời giao việc mẫu (dùng cho Hội thoại mới #3)
> Làm duy nhất **Việc 3** trên `starter-booking-app`: đổi tiêu đề màn **Đặt phòng** trong `src/main.jsx` (`TITLES.book`) thành **`Đặt phòng mới`**.
> - Không sửa thêm màn hình hay file nào khác.
> - Chạy `npm run build` kiểm tra, xem `git diff` rồi commit riêng 1 commit cho việc này.

---

## 5. Lệnh chạy nhanh trên `starter-booking-app`
```powershell
npm run server         # Chạy API tại http://localhost:5191
npm run dev            # Chạy frontend tại http://localhost:5190
npm run build          # Kiểm tra build production
npm run show:bookings  # Xem dữ liệu hiện tại trong server/data.db
```
