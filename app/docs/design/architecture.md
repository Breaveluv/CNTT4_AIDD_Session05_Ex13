# Kiến trúc Dữ liệu, API & Luồng Dữ liệu — Màn hình "Tổng quan"

## 1. Sơ đồ dữ liệu (Mermaid ERD)

Hệ thống giữ nguyên 2 bảng SQLite hiện có trong `server/db.js` để đảm bảo tương thích ngược hoàn toàn và tuân thủ quy tắc **không xóa cứng dữ liệu** (`cancelled_at` lưu dấu thời gian ISO khi lịch bị hủy hoặc bị thay thế bởi thao tác đổi giờ).

```mermaid
erDiagram
    ROOMS ||--o{ BOOKINGS : "has"
    ROOMS {
        INTEGER id PK "Mã phòng"
        TEXT name "Tên phòng (vd: Phòng Sen)"
        INTEGER capacity "Sức chứa (số người)"
    }
    BOOKINGS {
        INTEGER id PK "Mã lịch đặt"
        INTEGER room_id FK "Tham chiếu rooms.id"
        TEXT owner "Người đặt phòng (vd: Nam, Hà)"
        TEXT title "Nội dung cuộc họp"
        TEXT date "Ngày họp (YYYY-MM-DD)"
        TEXT start_time "Giờ bắt đầu (HH:MM)"
        TEXT end_time "Giờ kết thúc (HH:MM)"
        TEXT cancelled_at "NULL nếu đang hoạt động; ISO timestamp nếu đã hủy/đổi giờ"
    }
```

### Quy tắc toàn vẹn & Không mất thông tin
- Không bao giờ chạy `DELETE` trên bảng `bookings` hoặc `rooms`.
- Khi hủy (`PATCH /api/bookings/:id/cancel`): chỉ `UPDATE bookings SET cancelled_at = <ISO>`.
- Khi đổi giờ (`PATCH /api/bookings/:id/reschedule`): đánh dấu bản ghi cũ `cancelled_at = <ISO>` và `INSERT` bản ghi mới trong cùng transaction.
- API tổng quan (`GET /api/overview`) **đọc cả bản ghi hoạt động và bản ghi đã hủy** để thống kê và trả về đầy đủ dữ liệu cho người dùng.

---

## 2. Đặc tả API

### `GET /api/overview`

Trả về toàn bộ số liệu tổng quan phòng họp và danh sách lịch đặt (bao gồm cả lịch đã hủy để không làm mất thông tin).

#### Query Parameters
| Tham số | Kiểu | Bắt buộc | Mô tả |
|---|---|---|---|
| `date` | `string` (`YYYY-MM-DD`) | Không | Nếu truyền và hợp lệ (`^\d{4}-\d{2}-\d{2}$`), lọc các lịch theo đúng ngày đó. Nếu bỏ trống, tổng hợp trên **tất cả các ngày**. |

#### Response `200 OK`
```json
{
  "date": null,
  "availableDates": ["2026-12-14", "2026-12-15"],
  "summary": {
    "totalRooms": 3,
    "activeBookingsCount": 3,
    "cancelledBookingsCount": 1,
    "totalBookedMinutes": 210,
    "busiestRoom": {
      "id": 1,
      "name": "Phòng Sen",
      "activeCount": 1
    }
  },
  "rooms": [
    {
      "id": 1,
      "name": "Phòng Sen",
      "capacity": 6,
      "activeCount": 1,
      "cancelledCount": 0,
      "bookedMinutes": 60,
      "status": "busy",
      "activeBookings": [
        {
          "id": 1,
          "roomId": 1,
          "roomName": "Phòng Sen",
          "owner": "Nam",
          "title": "Họp nhóm tuần",
          "date": "2026-12-14",
          "startTime": "09:00",
          "endTime": "10:00",
          "cancelledAt": null
        }
      ]
    }
  ],
  "bookings": [
    {
      "id": 1,
      "roomId": 1,
      "roomName": "Phòng Sen",
      "owner": "Nam",
      "title": "Họp nhóm tuần",
      "date": "2026-12-14",
      "startTime": "09:00",
      "endTime": "10:00",
      "cancelledAt": null
    }
  ]
}
```

#### Quy tắc tính toán phía Server
- `availableDates`: danh sách các giá trị `DISTINCT date` có trong bảng `bookings` (kể cả đã hủy), sắp xếp `ASC`.
- `summary.activeBookingsCount`: số bản ghi khớp `date` (nếu có) có `cancelled_at IS NULL`.
- `summary.cancelledBookingsCount`: số bản ghi khớp `date` (nếu có) có `cancelled_at IS NOT NULL`.
- `summary.totalBookedMinutes`: tổng số phút của các lịch **đang hoạt động** (`end_time - start_time`).
- `summary.busiestRoom`: phòng có `activeCount` lớn nhất (> 0). Nếu hòa, lấy phòng có `bookedMinutes` lớn hơn, rồi `id` nhỏ hơn. Nếu không có lịch hoạt động nào, trả về `null`.
- `rooms[].status`: `"busy"` nếu `activeCount > 0`, ngược lại `"free"`.
- `bookings`: tất cả bản ghi (gồm cả `cancelledAt !== null`) khớp `date`, sắp xếp `date ASC, start_time ASC, id ASC`.

#### Response lỗi
- `400 Bad Request`: Khi `date` không đúng định dạng `YYYY-MM-DD`: `{"error": "Ngày lọc không hợp lệ"}`.

---

## 3. Luồng dữ liệu (Mermaid Sequence & Flowchart)

### Luồng tải và lọc màn hình Tổng quan

```mermaid
sequenceDiagram
    actor User as Người dùng
    participant UI as Overview.jsx (React)
    participant API as server/index.js (HTTP :5191)
    participant DB as SQLite (server/data.db)

    User->>UI: Mở tab "Tổng quan" (hoặc đổi ngày lọc)
    UI->>API: GET /api/overview (hoặc ?date=YYYY-MM-DD)
    API->>API: Kiểm tra định dạng tham số date
    alt date không hợp lệ
        API-->>UI: 400 { error: "Ngày lọc không hợp lệ" }
        UI-->>User: Hiển thị thông báo lỗi (.error-text)
    else hợp lệ
        API->>DB: SELECT * FROM rooms ORDER BY id ASC
        API->>DB: SELECT bookings JOIN rooms (cả active & cancelled_at)
        DB-->>API: Danh sách phòng & toàn bộ lịch
        API->>API: Tính KPI summary, roomStatus, availableDates
        API-->>UI: 200 JSON { date, availableDates, summary, rooms, bookings }
        UI-->>User: Render 4 thẻ KPI, lưới Tình trạng phòng, danh sách Toàn bộ lịch
    end
```

### Luồng tương tác từ Tổng quan sang Đặt phòng & Kiểm chứng không mất dữ liệu

```mermaid
flowchart TD
    A["Người dùng xem màn Tổng quan"] --> B{"Quyết định cần làm"}
    B -->|"Thấy phòng trống"| C["Bấm 'Đặt phòng này' trên thẻ phòng"]
    C --> D["App chuyển sang màn 'Đặt phòng' với roomId được chọn sẵn"]
    D --> E["POST /api/bookings tạo lịch mới"]
    E --> F["Quay lại 'Tổng quan' -> KPI & Tình trạng phòng tự cập nhật"]

    B -->|"Lọc theo ngày"| G["Chọn ngày cụ thể hoặc 'Tất cả ngày'"]
    G --> H["Gọi GET /api/overview?date=..."]

    B -->|"Kiểm tra lịch đã hủy"| I["Bật / tắt checkbox 'Hiện lịch đã hủy'"]
    I --> J["Danh sách lọc hiển thị phía client; KPI 'Lịch đã hủy / đổi' luôn giữ nguyên số liệu"]
```
