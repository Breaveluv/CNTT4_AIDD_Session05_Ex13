# Tài liệu thiết kế màn hình "Tổng quan" (Overview)

Thư mục này chứa toàn bộ tài liệu nhu cầu, phác thảo 2 phương án giao diện, kiến trúc dữ liệu, đặc tả API và luồng dữ liệu cho màn hình mới **Tổng quan** của ứng dụng đặt phòng họp (`meeting-room-booking`).

## Danh mục tài liệu

1. [overview-requirements.md](./overview-requirements.md) — Định nghĩa nhu cầu người dùng (ai dùng, cần quyết định gì), so sánh 2 phương án màn hình (Phương án A vs Phương án B), và lý do chọn Phương án B.
2. [architecture.md](./architecture.md) — Sơ đồ dữ liệu (Mermaid ERD), đặc tả API (`GET /api/overview`), và sơ đồ luồng dữ liệu (Mermaid Sequence & Flowchart).
3. `option-a-wireframe.png` — Ảnh phác thảo Phương án A (Bảng lưới khung giờ — không chọn).
4. `option-b-selected.png` — Ảnh thiết kế chi tiết Phương án B (Bảng điều khiển thẻ KPI + Tình trạng phòng + Toàn bộ lịch — **phương án được chọn để triển khai**).
