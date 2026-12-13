# Handoff: Hai việc còn lại từ `docs/chat-log.md`

## 1. Bối cảnh hiện tại của repository

- Repository đã tách từ bản sạch của `starter-booking-app` (`ebb1875`).
- **Việc 1** (*Tìm kiếm theo nội dung ở màn `Lịch của tôi`*) đã hoàn thành, kiểm tra thực tế trên trình duyệt và **commit riêng** tại commit `23ed013` (`feat(my-bookings): add case-insensitive title search`).
- Hai việc còn lại (**Việc 2** và **Việc 3**) chưa đụng chạm vào mã nguồn. Theo cách tổ chức đã chọn (**mỗi việc một hội thoại riêng**), mỗi việc dưới đây phải được thực hiện ở **một hội thoại mới độc lập**, kiểm tra riêng và commit riêng.

---

## 2. Việc 2: Màn `Phòng họp` hiển thị số lịch của mỗi phòng theo ngày chọn được

### Yêu cầu đã chốt (từ Nam và chị Linh)
- Nguồn trong `docs/chat-log.md`: dòng 3, 4, 5.
- Màn `Phòng họp` (`src/Rooms.jsx`) có bộ chọn ngày cho phép người dùng chọn ngày (`<input type="date">`).
- **Ngày mặc định là `14/12/2026`** (`2026-12-14`) — *yêu cầu của chị Linh*.
- Mỗi phòng hiển thị số lịch đặt của phòng đó trong ngày đang chọn (tự cập nhật khi đổi ngày).
- **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm** — *yêu cầu của chị Linh*.
- Giữ nguyên thông tin tên phòng, sức chứa và nút `"Đặt phòng này"`.

### Phạm vi file dự kiến & lưu ý kỹ thuật
- `server/index.js`:
  - Trong `chat-log.md`, agent cũ mới nói `"Đang sửa server/index.js để trả thêm số lịch"` nhưng trên bản sạch hiện tại `GET /api/rooms` vẫn chỉ trả `SELECT * FROM rooms`.
  - Gợi ý: hỗ trợ `GET /api/rooms?date=YYYY-MM-DD` (nếu có `date`, đếm số booking có `date = ? AND cancelled_at IS NULL` theo từng `room_id`, dùng `LEFT JOIN` + `GROUP BY` để phòng không có lịch vẫn trả `bookingCount: 0`; nếu không truyền `date`, mặc định `2026-12-14` hoặc vẫn giữ tương thích cho `BookingForm.jsx` đang gọi `fetch('/api/rooms')`).
- `src/Rooms.jsx` và `src/styles.css`:
  - Thêm state `selectedDate` khởi tạo `'2026-12-14'`.
  - Gọi lại `/api/rooms?date=${selectedDate}` khi `selectedDate` thay đổi (xử lý trạng thái loading/lỗi sạch sẽ, giữ tiếng Việt).
  - Hiển thị số lịch trên từng `.room-card` (ví dụ: `Số lịch ngày 14/12/2026: 1 lịch` hoặc `Số lịch trong ngày: 1`).
- **Không sửa** `src/MyBookings.jsx` hay `TITLES.book` trong `src/main.jsx`.

### Lời giao dùng cho hội thoại mới (copy nguyên văn)
```text
Làm trên repo ex10 (đã có commit Việc 1). Chỉ làm DUY NHẤT Việc 2 trong hội thoại này, không sửa MyBookings.jsx hay tiêu đề màn Đặt phòng.

Yêu cầu đã chốt:
1. Ở màn Phòng họp (src/Rooms.jsx), thêm ô chọn ngày (<input type="date">) với giá trị mặc định là 2026-12-14 (14/12/2026).
2. Hiển thị số lịch của mỗi phòng trong ngày đang chọn, tự cập nhật ngay khi người dùng đổi ngày.
3. Quy tắc bắt buộc của chị Linh: lịch đã hủy (cancelled_at IS NOT NULL) KHÔNG được đếm.
4. Sửa server/index.js (endpoint GET /api/rooms hỗ trợ query ?date=YYYY-MM-DD, vẫn tương thích với BookingForm.jsx khi gọi /api/rooms không có query) để trả thêm số lịch chưa hủy theo ngày cho từng phòng (phòng chưa có lịch trả 0).
5. Giữ nguyên nút "Đặt phòng này" và các thông tin hiện có của màn Phòng họp.

Kiểm tra & commit:
- Chạy `npm run build` không lỗi.
- Mở web với dữ liệu seed: ngày 14/12/2026 hiện Phòng Sen = 1, Phòng Trúc = 1, Phòng Mai = 0; đổi sang 15/12/2026 hiện Phòng Mai = 1, hai phòng kia = 0.
- Thử hủy 1 lịch ngày 14/12/2026 ở màn Lịch của tôi rồi quay lại màn Phòng họp, xác nhận số lịch giảm đi 1.
- Commit riêng các file của Việc 2 (server/index.js, src/Rooms.jsx, src/styles.css).
```

### Tiêu chí kiểm tra trước khi commit Việc 2
- [ ] `npm run build` thành công.
- [ ] Ngày mặc định khi mở màn `Phòng họp` là `2026-12-14` (`14/12/2026`).
- [ ] Số lịch trên dữ liệu seed đúng: `14/12/2026` (`Phòng Sen: 1`, `Phòng Trúc: 1`, `Phòng Mai: 0`), `15/12/2026` (`Phòng Sen: 0`, `Phòng Trúc: 0`, `Phòng Mai: 1`).
- [ ] Hủy một lịch thuộc ngày `2026-12-14` -> số lịch trên màn `Phòng họp` không tính lịch đã hủy.
- [ ] `BookingForm.jsx` vẫn tải danh sách phòng bình thường.
- [ ] `git diff` chỉ chạm đúng phạm vi Việc 2 và commit tách biệt.

---

## 3. Việc 3: Đổi tiêu đề màn `Đặt phòng` thành `'Đặt phòng mới'`

### Yêu cầu đã chốt
- Nguồn trong `docs/chat-log.md`: dòng 6 (`Nam: "Đổi tiêu đề màn Đặt phòng thành 'Đặt phòng mới' luôn."`).
- Đổi tiêu đề màn `Đặt phòng` (`<h1>` tương ứng với `TITLES.book` trong `src/main.jsx`, hiện đang là `'Đặt phòng họp'`) thành `'Đặt phòng mới'`.

### Phạm vi file dự kiến & lưu ý kỹ thuật
- `src/main.jsx`: cập nhật `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.
- Lưu ý phạm vi: giữ nguyên nút điều hướng `"Đặt phòng"` trên `.app-nav` và nút submit `"Đặt phòng"` trong `src/BookingForm.jsx` trừ khi người dùng yêu cầu đổi thêm.
- **Không sửa** `src/Rooms.jsx`, `src/MyBookings.jsx`, `server/index.js`.

### Lời giao dùng cho hội thoại mới (copy nguyên văn)
```text
Làm trên repo ex10. Chỉ làm DUY NHẤT Việc 3 trong hội thoại này, không sửa các màn khác.

Yêu cầu đã chốt:
1. Đổi tiêu đề (<h1>) của màn Đặt phòng trong src/main.jsx (TITLES.book, hiện đang là 'Đặt phòng họp') thành 'Đặt phòng mới'.
2. Giữ nguyên tiêu đề các màn Phòng họp, Lịch của tôi và nhãn nút điều hướng.

Kiểm tra & commit:
- Chạy `npm run build` không lỗi.
- Mở web, bấm sang tab "Đặt phòng", kiểm tra <h1> hiển thị đúng "Đặt phòng mới" và hai màn còn lại không đổi.
- Commit riêng src/main.jsx.
```

### Tiêu chí kiểm tra trước khi commit Việc 3
- [ ] `npm run build` thành công.
- [ ] Khi chọn tab `"Đặt phòng"`, `<h1>` hiển thị đúng `"Đặt phòng mới"`.
- [ ] Tab `"Phòng họp"` (`<h1>` = `"Phòng họp"`) và `"Lịch của tôi"` (`<h1>` = `"Lịch của tôi"`) giữ nguyên.
- [ ] `git diff` chỉ thay đổi đúng 1 dòng ở `src/main.jsx` và commit tách biệt.
