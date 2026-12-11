# Nhu cầu & Lựa chọn Phương án Thiết kế — Màn hình "Tổng quan"

## 1. Bối cảnh & Vấn đề

Ứng dụng `meeting-room-booking` hiện có 3 màn hình:
- **Phòng họp**: Chỉ hiển thị tên phòng và sức chứa, không cho biết phòng đang có lịch nào hay đang trống.
- **Đặt phòng**: Form tạo lịch mới, người dùng chỉ biết phòng bận sau khi bấm gửi và nhận lỗi trùng giờ (`409`).
- **Lịch của tôi**: Chỉ lọc theo `owner=Nam` và ẩn hoàn toàn các lịch đã hủy (`cancelled_at IS NOT NULL`).

Người dùng phàn nàn: **"Tôi không nhìn được tình hình chung."**

## 2. Định nghĩa nhu cầu

### Ai dùng?
1. **Nhân viên văn phòng (người đặt phòng, ví dụ: Nam, Hà)**: Cần xem nhanh tình trạng sử dụng tất cả phòng họp trước khi đặt hoặc đổi giờ.
2. **Quản lý hành chính / Điều phối phòng họp**: Cần nắm bức tranh tổng thể về mức độ sử dụng phòng, phòng nào cao điểm, và theo dõi lịch sử hủy/đổi giờ để điều phối hợp lý.

### Cần quyết định gì trên màn hình này?
1. **Chọn nhanh phòng còn trống**: Nhìn thấy ngay phòng nào đang trống hoặc còn khung giờ trống trong ngày cần họp và bấm **Đặt phòng này** ngay lập tức.
2. **Đánh giá mức độ tải theo phòng**: Biết tổng số cuộc họp đang hoạt động, phòng nào bận nhất trong phạm vi đang xem.
3. **Theo dõi biến động lịch mà không mất thông tin**: Nắm được cả số lượng lẫn chi tiết các lịch **đã hủy / đã đổi giờ** (thay vì bị xóa khỏi hệ thống hoặc ẩn không dấu vết).

## 3. Quy tắc nghiệp vụ bắt buộc (Không làm mất thông tin)

1. **Không xóa cứng dữ liệu (Soft-delete / Append-only)**: Tuyệt đối không dùng `DELETE FROM bookings` hay `DELETE FROM rooms`. Mọi thao tác hủy hoặc đổi giờ đều giữ nguyên bản ghi cũ với dấu thời gian `cancelled_at`.
2. **Không giấu thông tin đã hủy trên màn Tổng quan**:
   - Thẻ KPI luôn hiển thị rõ số lượng **Lịch đã hủy / đổi** trong phạm vi lọc.
   - Danh sách **Toàn bộ lịch đặt phòng** hỗ trợ tùy chọn **"Hiện lịch đã hủy"** (mặc định **bật** để người dùng nhìn thấy đầy đủ bức tranh), hiển thị nhãn trạng thái phân biệt rõ `Đang hoạt động` và `Đã hủy` (kèm thời điểm hủy).

## 4. Phác thảo 2 phương án màn hình

### Phương án A — Bảng lưới theo khung giờ (Time-slot Matrix Table)
- **Ảnh phác thảo**: `option-a-wireframe.png`
- **Mô tả**: Hiển thị một bảng 2 chiều với các hàng là khung giờ `08:00` – `17:00` và các cột là từng phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`). Người dùng chọn 1 ngày duy nhất để xem lưới giờ.
- **Ưu điểm**: Nhìn trực quan các khoảng trống theo trục dọc thời gian khi số lượng cuộc họp dày đặc trong 1 ngày.
- **Nhược điểm**:
  - Sử dụng bảng (`<table>`) chật hẹp trong khung `max-width: 860px` của dự án, dễ tràn ngang trên màn hình nhỏ.
  - Khi một khung giờ từng bị hủy rồi có người khác đặt đè lên, ô lưới chỉ vẽ được 1 khối -> **che khuất hoặc làm mất thông tin lịch đã hủy**.
  - Trái với ngôn ngữ thiết kế dạng thẻ (`card`) đang dùng nhất quán ở các màn `Phòng họp` và `Lịch của tôi`.

### Phương án B — Bảng điều khiển dạng thẻ: KPI + Tình trạng theo phòng + Toàn bộ lịch (ĐƯỢC CHỌN)
- **Ảnh thiết kế**: `option-b-selected.png`
- **Mô tả**: Gồm 4 khối rõ ràng xếp dọc trong khung `max-width: 860px`:
  1. **Thanh bộ lọc**:
     - Lọc theo ngày: nút nhanh **`Tất cả ngày`** (mặc định) + các nút ngày có lịch hoặc ô chọn `<input type="date">` để xem riêng 1 ngày.
     - Checkbox **`Hiện lịch đã hủy`** (mặc định được chọn) để kiểm soát việc hiển thị các thẻ lịch đã hủy trong danh sách phía dưới.
  2. **4 thẻ KPI tóm tắt** (lưới 4 cột, tự co 2 cột trên màn nhỏ):
     - `Tổng số phòng`
     - `Lịch đang hoạt động`
     - `Lịch đã hủy / đổi`
     - `Phòng bận nhất` (tên phòng nhiều lịch hoạt động nhất, hoặc `Chưa có` nếu không có lịch hoạt động)
  3. **Khu vực "Tình trạng theo phòng"** (lưới thẻ phòng tương tự màn `Phòng họp`):
     - Tên phòng, sức chứa (`Sức chứa: X người`), badge trạng thái (`Đang trống` nếu 0 lịch hoạt động, `Có lịch` nếu >= 1 lịch hoạt động).
     - Tóm tắt số lịch hoạt động và tổng thời lượng đã đặt (ví dụ: `1 lịch · 60 phút`).
     - Liệt kê ngắn các khung giờ đang hoạt động của phòng (`Thứ Hai, 14/12 · 09:00–10:00 · Họp nhóm tuần (Nam)`), hoặc dòng `Chưa có lịch trong phạm vi này`.
     - Nút chính màu `#b3121b` **`Đặt phòng này`** chuyển thẳng sang màn `Đặt phòng` và điền sẵn phòng tương ứng.
  4. **Khu vực "Toàn bộ lịch đặt phòng"** (danh sách thẻ dọc tương tự màn `Lịch của tôi`):
     - Hiển thị lịch của **mọi người đặt (`owner`)**, sắp xếp theo `date ASC, startTime ASC`.
     - Mỗi thẻ gồm: Tiêu đề cuộc họp, Tên phòng, Người đặt (`Người đặt: Nam`), Ngày giờ theo chuẩn `Thứ Hai, 14/12 · 09:00–10:00`, và badge trạng thái:
       - `Đang hoạt động` (nền xanh nhạt `#dafbe1`, chữ `#1a7f37`)
       - `Đã hủy` (nền xám nhạt `#f0f2f5`, chữ `#59636e`, viền `#d0d7de`, kèm dòng nhỏ ghi thời điểm hủy)
     - Nếu không có lịch nào khớp bộ lọc: hiện khối `.empty-state` với lời nhắn rõ ràng và nút **`Đặt phòng`**.

## 5. Lý do chọn Phương án B

| Tiêu chí | Phương án A (Bảng lưới giờ) | Phương án B (Dashboard thẻ) |
|---|---|---|
| Đồng nhất giao diện hiện tại | Thấp (dùng bảng, khác hẳn thẻ ở 3 màn cũ) | **Cao** (giữ nguyên hệ thẻ, màu `#b3121b`, bo góc `8px`/`12px`) |
| Quy tắc không mất thông tin | Kém (lịch hủy dễ bị đè/ẩn trên lưới giờ) | **Tốt** (KPI riêng + thẻ gắn nhãn `Đã hủy` tách bạch) |
| Xem tình hình nhiều ngày cùng lúc | Không (chỉ xem được từng ngày lẻ) | **Có** (hỗ trợ cả `Tất cả ngày` và lọc từng ngày) |
| Hỗ trợ hành động nhanh | Hạn chế | **Cao** (nút `Đặt phòng này` ngay trên mỗi thẻ phòng) |

**Kết luận**: Chọn **Phương án B** để triển khai màn hình **Tổng quan** (đặt làm tab đầu tiên trên thanh điều hướng chính).
