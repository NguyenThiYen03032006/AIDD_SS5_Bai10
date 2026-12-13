# Phân tích `chat-log.md`, so sánh cách tổ chức hội thoại và lời giao từng việc

## 1. Tách việc từ `docs/chat-log.md`

Hội thoại dài của Nam có **3 việc độc lập** đang bị đan xen, chưa kiểm tra trên web và chưa commit:

| Việc | Nguồn trong log | Những điều đã chốt (kể cả yêu cầu của chị Linh) | Trạng thái trong log cũ |
|---|---|---|---|
| **Việc 1: Tìm theo nội dung ở màn `Lịch của tôi`** | Dòng 1, 2, 7, 8 | - Thêm ô tìm kiếm theo nội dung (`title`) ở màn `Lịch của tôi`.<br>- Lọc ngay khi gõ (live filter).<br>- Không phân biệt chữ hoa / chữ thường (dòng 7).<br>- **(Chị Linh - dòng 8)** Tìm không ra lịch nào thì hiện đúng thông báo `'Không tìm thấy lịch phù hợp'` (phân biệt với trạng thái tài khoản chưa có lịch đặt nào). | Agent mới nói đã thêm ô lọc ngay khi gõ ở bước 2; Nam chưa mở web kiểm; chưa xử lý hoa/thường và câu thông báo khi không khớp. |
| **Việc 2: Hiện số lịch mỗi phòng theo ngày trên màn `Phòng họp`** | Dòng 3, 4, 5 | - Màn `Phòng họp` có ô chọn ngày.<br>- **(Chị Linh - dòng 4)** Ngày mặc định là `14/12/2026` (`2026-12-14`).<br>- Hiển thị số lịch của từng phòng trong ngày đang chọn.<br>- **(Chị Linh - dòng 4)** Lịch đã hủy (`cancelled_at IS NOT NULL`) **không được đếm**. | Agent đang sửa dở `server/index.js` ở bước 5, chưa rõ xong backend hay chưa, chưa làm UI ở `src/Rooms.jsx`, chưa kiểm. |
| **Việc 3: Đổi tiêu đề màn `Đặt phòng`** | Dòng 6 | - Đổi tiêu đề màn Đặt phòng (`<h1>` trong `TITLES.book` ở `src/main.jsx`, hiện là `'Đặt phòng họp'`) thành `'Đặt phòng mới'`. | Agent chưa làm, bị chìm giữa luồng chat. |

---

## 2. Đề xuất và so sánh các cách tổ chức hội thoại

Xét 3 cách tổ chức hội thoại khi giao việc cho AI coding agent:

1. **Cách đối chứng (Cách Nam đã làm): 1 hội thoại chung, đan xen nhiều việc, chưa kiểm/commit đã đưa việc mới**
2. **Cách A: 1 hội thoại chung nhưng làm tuần tự từng việc (xong -> kiểm web -> commit riêng rồi mới sang việc tiếp theo)**
3. **Cách B: Mỗi việc một hội thoại mới độc lập (`1 Việc = 1 Hội thoại`), kèm `docs/handoff.md` để bàn giao phần chưa làm**

| Tiêu chí so sánh | Cách cũ (đan xen nhiều việc trong 1 chat) | Cách A (1 chat tuần tự, commit giữa các việc) | Cách B (Mỗi việc 1 hội thoại riêng + `handoff.md`) |
|---|---|---|---|
| **Dễ kiểm** | **Kém** — nhiều thay đổi chồng chéo, khó biết bug thuộc việc nào; Nam chưa kịp kiểm việc 1 đã nhảy sang việc 2, 3. | **Khá** — kiểm xong việc trước mới sang việc sau, nhưng lịch sử chat dài dần làm khó rà lại điều kiện đã chốt. | **Rất cao** — mỗi hội thoại chỉ sửa đúng phạm vi 1 việc, test và `git diff` tách bạch hoàn toàn. |
| **Dễ bỏ một việc** | **Rất khó** — code và ngữ cảnh 3 việc dính chung trong working tree chưa commit, bỏ 1 việc phải bóc tay từng đoạn. | **Trung bình** — bỏ việc chưa tới lượt thì dễ, nhưng nếu lỡ nhắc trước đó trong chat thì ngữ cảnh vẫn còn nhiễu. | **Rất cao** — muốn bỏ hoặc hoãn việc nào chỉ cần không mở hội thoại cho việc đó (hoặc bỏ 1 commit/branch riêng), hai việc kia không ảnh hưởng. |
| **Số lần phải giải thích lại** | **Nhiều** — hội thoại càng dài agent càng quên yêu cầu xen ngang (như yêu cầu của chị Linh), phải nhắc lại hoặc trả lời câu hỏi kiểu `"Bạn muốn làm tiếp phần nào?"`. | **Trung bình–Tăng dần** — ít ở việc đầu, nhưng càng về các việc sau ngữ cảnh càng dài, dễ phải nhắc lại quy ước repo/ràng buộc. | **Thấp (1 lần/việc)** — đầu mỗi hội thoại chỉ cần dán đúng 1 lời giao đầy đủ từ `handoff.md`, không phải giải thích lại giữa chừng. |
| **Nguy cơ lẫn việc** | **Rất cao** — agent dễ sửa nhầm file hoặc gộp thay đổi của việc này sang việc kia. | **Trung bình** — ngữ cảnh của việc cũ vẫn nằm trong lịch sử chat nên vẫn có nguy cơ agent tham chiếu nhầm. | **Rất thấp (gần như bằng 0)** — bộ nhớ mỗi hội thoại được cách ly hoàn toàn. |

---

## 3. Cách được chọn

**Chọn Cách B: Mỗi việc một hội thoại riêng (`1 Việc = 1 Hội thoại`), kiểm tra và commit riêng cho từng việc.**

- **Lý do**: Phù hợp nhất với quy tắc *"mỗi việc phải kiểm và commit riêng được"* và loại bỏ triệt để tình trạng đứt mạch như câu `"Làm tiếp đi"` -> `"Bạn muốn làm tiếp phần nào?"` trong `chat-log.md`. Khi cần bàn giao hai việc còn lại, chỉ cần lưu các điểm đã chốt vào `docs/handoff.md` để bất kỳ ai mở hội thoại mới đều giao việc được ngay mà không thiếu yêu cầu của chị Linh.
- **Việc được chọn làm và commit trước**: **Việc 1** (Tìm kiếm theo nội dung ở màn `Lịch của tôi`). Hai việc còn lại (**Việc 2** và **Việc 3**) được bàn giao chi tiết trong `docs/handoff.md`.

---

## 4. Lời giao chuẩn cho từng việc (theo Cách B)

### Lời giao Việc 1 (Tìm kiếm trên màn `Lịch của tôi`)
> Làm trên dự án `starter-booking-app` (chỉ làm **duy nhất** việc này, không sửa màn `Phòng họp`, màn `Đặt phòng` hay `server/index.js`).
>
> **Yêu cầu đã chốt:**
> 1. Ở màn `Lịch của tôi` (`src/MyBookings.jsx`), thêm ô tìm kiếm theo nội dung (`booking.title`).
> 2. Lọc danh sách ngay khi người dùng gõ (live filtering), **không phân biệt chữ hoa chữ thường** (kể cả tiếng Việt có dấu).
> 3. Nếu người dùng có lịch đặt nhưng từ khóa tìm kiếm không khớp lịch nào, giữ nguyên ô tìm kiếm và hiển thị đúng thông báo: `Không tìm thấy lịch phù hợp` (không nhầm với trạng thái khi chưa có lịch đặt nào: `"Bạn chưa có lịch đặt phòng nào."`).
> 4. Tái sử dụng style nhất quán với `src/styles.css`, giữ nguyên toàn bộ chức năng `Đổi giờ` và `Hủy lịch`.
>
> **Kiểm tra & bàn giao:**
> - Chạy `npm run build` không lỗi.
> - Mở web kiểm tra 3 trường hợp: hiện đủ lịch khi ô tìm trống, gõ chữ thường (vd: `demo`) và chữ hoa (vd: `HỌP`) lọc đúng ngay lập tức, gõ từ khóa không tồn tại hiện `Không tìm thấy lịch phù hợp`.
> - Chỉ commit các file thuộc việc này với commit message rõ ràng.

### Lời giao Việc 2 (Số lịch mỗi phòng theo ngày trên màn `Phòng họp`)
> Mở một hội thoại mới trên repo đã có commit của Việc 1. Chỉ làm **duy nhất** việc này, không sửa `MyBookings.jsx` hay tiêu đề màn `Đặt phòng`.
>
> **Yêu cầu đã chốt:**
> 1. Trên màn `Phòng họp` (`src/Rooms.jsx`), thêm bộ chọn ngày (`<input type="date">`), **ngày mặc định là `14/12/2026`** (`2026-12-14`).
> 2. Mỗi thẻ phòng hiển thị số lịch đặt của phòng đó trong ngày đang chọn (cập nhật ngay khi người dùng đổi ngày).
> 3. **Quy tắc của chị Linh:** Lịch đã hủy (`cancelled_at IS NOT NULL`) **không được đếm**.
> 4. Cập nhật backend (`server/index.js`, ví dụ mở rộng `GET /api/rooms?date=YYYY-MM-DD` hoặc endpoint phù hợp mà vẫn giữ tương thích nếu gọi `/api/rooms` không truyền `date`) để trả về số lịch chưa hủy theo ngày, hoặc tính chuẩn từ API theo ngày chọn.
> 5. Giữ nguyên nút `"Đặt phòng này"` và giao diện hiện có của màn `Phòng họp`.
>
> **Kiểm tra & bàn giao:**
> - Chạy `npm run build` không lỗi.
> - Kiểm tra với dữ liệu seed: ngày mặc định `2026-12-14` phải đếm `Phòng Sen: 1`, `Phòng Trúc: 1`, `Phòng Mai: 0`; ngày `2026-12-15` phải đếm `Phòng Mai: 1`, hai phòng còn lại `0`.
> - Hủy thử một lịch ngày `2026-12-14` ở màn `Lịch của tôi`, quay lại `Phòng họp` kiểm tra số lịch của phòng đó giảm đi 1 (lịch đã hủy không được đếm).
> - Chỉ commit riêng thay đổi của Việc 2.

### Lời giao Việc 3 (Đổi tiêu đề màn `Đặt phòng`)
> Mở một hội thoại mới trên repo hiện tại. Chỉ làm **duy nhất** việc này, không sửa các màn khác.
>
> **Yêu cầu đã chốt:**
> 1. Đổi tiêu đề (`<h1>`) của màn `Đặt phòng` trong `src/main.jsx` (`TITLES.book`, hiện đang là `'Đặt phòng họp'`) thành `'Đặt phòng mới'`.
> 2. Không thay đổi tiêu đề của màn `Phòng họp`, `Lịch của tôi`, và giữ nguyên nhãn nút điều hướng nếu không có yêu cầu khác.
>
> **Kiểm tra & bàn giao:**
> - Chạy `npm run build` không lỗi.
> - Mở web, chuyển sang tab `Đặt phòng` và xác nhận thẻ `<h1>` hiển thị đúng `'Đặt phòng mới'`, hai màn còn lại giữ nguyên tiêu đề cũ.
> - Commit riêng thay đổi của Việc 3.
