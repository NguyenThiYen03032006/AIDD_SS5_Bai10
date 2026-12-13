# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `1. Mục tiêu: So sánh cách chia việc theo hội thoại và chọn cách phù hợp. 2. Bối cảnh & Vấn đề: ex10/docs/chat-log.md là hội thoại dài của Nam: ba việc đan nhau, chưa commit, agent không biết "làm tiếp" cái gì. Nam nhờ bạn làm lại trên starter-booking-app. 3. Quy tắc nghiệp vụ: Yêu cầu của chị Linh trong log vẫn có hiệu lực. Mỗi việc phải kiểm và commit riêng được. 4. Yêu cầu bài toán: Tách ra: có những việc nào, mỗi việc đã chốt điều gì. Đề xuất ít nhất hai cách tổ chức hội thoại; so sánh theo: dễ kiểm, dễ bỏ một việc, số lần phải giải thích lại, nguy cơ lẫn việc. Chọn một cách, viết lời giao cho từng việc. Làm và commit một việc theo cách đã chọn; viết docs/handoff.md cho hai việc còn lại.` | Tách `starter-booking-app` bản sạch (`bc9308b`) vào `ex10` (`ebb1875`), phân tích 3 việc từ `docs/chat-log.md`, so sánh các cách tổ chức hội thoại và viết lời giao trong `docs/conversation-strategy.md`; triển khai Việc 1 (ô tìm theo nội dung ở `Lịch của tôi`) trong `src/MyBookings.jsx` và `src/styles.css`, commit riêng tại `23ed013`, viết `docs/handoff.md` cho Việc 2 và Việc 3. | Kiểm tra `npm run build` thành công; chạy `npm run server` + `npm run dev`, mở `http://localhost:5190/` kiểm tra từng màn và 4 trạng thái tìm kiếm trên `Lịch của tôi`, lưu ảnh vào `evidence/`; kiểm tra `git log --oneline` và `git show --stat 23ed013`. |
| 2 | `cần tạo dự án mới ư ?` | Giải thích không tạo dự án mới từ đầu mà dùng nền `starter-booking-app`; lý do tách bản sạch `bc9308b` sang `ex10` là tránh lẫn thay đổi chưa commit của Bài 7 đang có sẵn trong `starter-booking-app`. | Đối chiếu `README.md` của gói bài tập và `git status` của `starter-booking-app`, xác nhận đúng hiện trạng Bài 7 chưa commit. |
| 3 | `tiếp` | Khởi động lại server API và Vite, chạy kiểm tra trình duyệt cho Việc 1, lưu 3 ảnh minh chứng vào `evidence/`, commit riêng Việc 1 (`23ed013`), hoàn thiện `docs/handoff.md`, `docs/conversation-strategy.md` và `ai-log.md`. | Xem trực tiếp 3 ảnh trong `evidence/`, kiểm tra kết quả build (`npm run build`), `git log` và `git status`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch ở sản phẩm sau khi kiểm tra. (Ghi chú môi trường: thư mục `starter-booking-app` gốc đang chứa code Bài 7 chưa commit, nên đã tách bản sạch từ commit gốc `bc9308b` sang `ex10` thay vì sửa đè lên Bài 7.)
- Phát hiện bằng cách nào: Kiểm tra `git status` của `starter-booking-app` trước khi thực hiện và kiểm tra trực tiếp ứng dụng chạy ở `http://localhost:5190/` cùng `git show --stat 23ed013`.
- Đã xử lý và kiểm lại ra sao:
  - Chạy `npm run build` sau khi sửa Việc 1 -> build thành công không lỗi.
  - Kiểm tra trên trình duyệt tại `http://localhost:5190/`:
    - Tab `Phòng họp`: vẫn hiển thị 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`), chưa đếm số lịch (không bị lẫn Việc 2).
    - Tab `Đặt phòng`: `<h1>` vẫn là `"Đặt phòng họp"` (không bị lẫn Việc 3).
    - Tab `Lịch của tôi`: mặc định hiện đủ 2 lịch (`Họp nhóm tuần`, `Demo cho khách`) cùng ô `"Tìm theo nội dung"`; gõ `"demo"` (chữ thường) lọc ngay ra `"Demo cho khách"`; gõ `"HỌP"` (chữ hoa) lọc ngay ra `"Họp nhóm tuần"`; gõ `"khong co lich"` hiển thị đúng `"Không tìm thấy lịch phù hợp"` và vẫn giữ ô tìm kiếm để xóa/sửa từ khóa; xóa từ khóa thì cả 2 lịch hiện lại đầy đủ.
  - Kiểm tra `git show --stat 23ed013`: commit Việc 1 chỉ thay đổi `src/MyBookings.jsx` và `src/styles.css`.
