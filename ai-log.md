# Nhật ký giao việc — Session 05 Bài 01

## Đối chiếu 5 quyết định thiết kế (`docs/design-decisions.md`)

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là (`docs/design-decisions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Kiểu danh sách | Bảng (`<table class="booking-table">`) | Thẻ (`.booking-list` và `.booking-card`), không dùng bảng | `evidence/01-before.png`, `evidence/02-after-cards.png` |
| 2 | Định dạng ngày và giờ | Ngày `2026-12-14`, giờ `09:00 - 10:00` (gạch nối thường có khoảng trắng) | Ngày dạng `"Thứ Hai, 14/12"`, giờ dạng `"09:00–10:00"` (en-dash `–`, không khoảng trắng) | `evidence/01-before.png`, `evidence/02-after-cards.png` |
| 3 | Màu chính và bo góc nút | Nút hủy `.btn-cancel` dùng màu `#1d4ed8` (xanh dương) và `border-radius: 2px` | Màu chính `#b3121b`, nút bo góc `8px` | `evidence/01-before.png`, `evidence/02-after-cards.png`, `evidence/03-after-confirm-inline.png` |
| 4 | Xác nhận hủy lịch | Bấm nút `"Hủy"` là gọi API hủy ngay, không có xác nhận trên thẻ | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"` (kèm `"Giữ lại"`), không dùng hộp `confirm()` | `evidence/01-before.png`, `evidence/03-after-confirm-inline.png` |
| 5 | Trạng thái không có lịch | Chỉ hiện chữ `"Không có dữ liệu."`, không có nút điều hướng | Hiện lời nhắn `"Bạn chưa có lịch đặt phòng nào."` và nút `"Đặt phòng"` | `evidence/04-after-empty-state.png` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Mở `ex01/app`, đối chiếu màn "Lịch của tôi" (`src/MyBookings.jsx`, `src/styles.css`) với đủ 5 quyết định trong `docs/design-decisions.md` và sửa đúng chỗ lệch; sau đó kiểm từng quyết định kể cả trạng thái không còn lịch nào. | Agent đã đối chiếu đủ 5 mục trong `docs/design-decisions.md`, cập nhật `src/MyBookings.jsx` (thêm hàm `formatDate`, đổi từ `<table>` sang `.booking-list`/`.booking-card`, thêm state `confirmingId` cho nút `"Chắc chắn hủy"`/`"Giữ lại"`, dùng `.empty-state` với lời nhắn và nút `"Đặt phòng"` gọi `onBookRoom`) và xóa `.booking-table`/`.btn-cancel` ghi đè trong `src/styles.css`. | Chạy `npm run build` (thành công), chạy `npm run server` + `npm run dev` tại `http://localhost:5190`, mở màn `"Lịch của tôi"`, bấm `"Hủy lịch"` để kiểm xác nhận trên thẻ (không có `confirm()`), bấm `"Chắc chắn hủy"` cả 2 lịch để kiểm màn trống với nút `"Đặt phòng"`, và chụp 4 ảnh trong `evidence/`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch sau khi sửa — cả 5 quyết định trong `docs/design-decisions.md` đều khớp.
- Phát hiện bằng cách nào: Mở trực tiếp `http://localhost:5190` và bấm kiểm từng mục trên giao diện thực tế (trước khi sửa và sau khi sửa).
- Đã xử lý và kiểm lại ra sao: Đã kiểm đủ 5 quyết định trên `http://localhost:5190`: (1) hiển thị bằng `.booking-card`, (2) ngày `"Thứ Hai, 14/12"` · giờ `"09:00–10:00"`, (3) nút chính màu `#b3121b` và `border-radius: 8px`, (4) bấm `"Hủy lịch"` hiện `"Chắc chắn hủy"` và `"Giữ lại"` ngay trên thẻ không bật `confirm()`, (5) hủy hết 2 lịch thì hiện `"Bạn chưa có lịch đặt phòng nào."` cùng nút `"Đặt phòng"`. Ảnh lưu tại `evidence/01-before.png` đến `evidence/04-after-empty-state.png`.
