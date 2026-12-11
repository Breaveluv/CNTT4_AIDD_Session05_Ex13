# Quy ước dự án — Meeting Room Booking

Tài liệu này là nguồn quy ước duy nhất để các agent xây dựng và bảo trì ứng dụng `meeting-room-booking`.

## 1. Cấu trúc & Công nghệ
- Frontend: React 19 + Vite 7 (`src/`), cổng dev `5190`, proxy `/api` sang backend `5191`.
- Backend: Node.js HTTP server (`server/index.js`) + `node:sqlite` (`server/db.js`, tệp `server/data.db`).
- Không cài thêm thư viện ngoài nếu không thật sự cần thiết; giữ code gọn, dễ đọc.

## 2. Quy tắc dữ liệu bắt buộc (Không được làm mất thông tin)
- **Tuyệt đối không dùng `DELETE`** trên bảng `bookings` hoặc `rooms`.
- Hủy lịch chỉ cập nhật `cancelled_at = new Date().toISOString()`.
- Đổi giờ phải đánh dấu bản ghi cũ `cancelled_at` và chèn bản ghi mới trong transaction.
- Màn hình **Tổng quan** và endpoint `GET /api/overview` **phải đọc và trả về cả lịch đang hoạt động lẫn lịch đã hủy (`cancelledAt`)**, không được lọc bỏ dữ liệu đã hủy ở tầng truy vấn.
- Trên giao diện **Tổng quan**, thẻ KPI phải luôn hiển thị số `Lịch đã hủy / đổi`, và danh sách lịch phải có tùy chọn `Hiện lịch đã hủy` (mặc định bật) gắn nhãn phân biệt rõ `Đang hoạt động` và `Đã hủy`.

## 3. Quy ước giao diện (UI & Design System)
- Khung nội dung căn giữa `max-width: 860px`, nền trang `#f6f8fa` (`--bg`), chữ chính `#1f2328` (`--text`), chữ phụ `#59636e` (`--muted`), viền `#e2e4e9` (`--border`).
- Màu nhấn chính: `#b3121b` (`--primary`), hover `#910e15` (`--primary-hover`).
- Bo góc: nút `8px`, thẻ `12px`.
- Hiển thị dữ liệu bằng **thẻ (`card`)**, không dùng `<table>`.
- Định dạng ngày tiếng Việt: `Thứ Hai, 14/12`; định dạng giờ: `09:00–10:00` (dấu en-dash `–`).
- Trạng thái rỗng phải có thông báo rõ ràng trong `.empty-state` kèm nút hành động `Đặt phòng`.
- Trạng thái tải (`Đang tải...`) và lỗi (`.error-text`) phải được xử lý đầy đủ, không dùng `alert()` hay `confirm()`.

## 4. Điều hướng & Màn hình
- Thanh điều hướng chính (`.app-nav`) gồm 4 tab theo đúng thứ tự:
  1. `Tổng quan` (màn hình mặc định khi mở ứng dụng, tiêu đề `h1`: `Tổng quan`)
  2. `Phòng họp`
  3. `Đặt phòng`
  4. `Lịch của tôi`
- Bấm `Đặt phòng này` trên thẻ phòng ở màn `Tổng quan` hoặc `Phòng họp` đều chuyển sang màn `Đặt phòng` và điền sẵn `roomId` của phòng đó.

## 5. Thiết kế chi tiết & Kiểm tra trước khi hoàn thành
- Mọi chi tiết về nhu cầu, bố cục, API `GET /api/overview` và luồng dữ liệu nằm trong `docs/design/` (`README.md`, `overview-requirements.md`, `architecture.md`, `option-b-selected.png`).
- Trước khi báo xong, bắt buộc chạy `npm run build` thành công không lỗi và kiểm tra không làm hỏng 3 màn hình hiện có (`Phòng họp`, `Đặt phòng`, `Lịch của tôi`).
- Không tự ý `git commit`.
