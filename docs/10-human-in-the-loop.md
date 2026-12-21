# 10. Human Oversight và bàn giao

## Duyệt hồ sơ vật tư

Cán bộ được giao quyền xác nhận tài sản thuộc phạm vi quản lý của trường, tình trạng, số lượng, nơi lưu và thuộc tính quan trọng. Hồ sơ có thể ở nháp, chờ duyệt, đã duyệt hoặc thu hồi. Thay đổi tình trạng hoặc thuộc tính quan trọng tạo phiên bản mới để kiểm tra lại.

## Duyệt yêu cầu sử dụng

Người dùng gửi yêu cầu sau khi chọn vật tư. Cán bộ xem mục đích, thời gian, số lượng và trạng thái hiện tại rồi chấp nhận, từ chối hoặc yêu cầu bổ sung. Backend kiểm quyền, phiên bản và số lượng ngay khi chấp nhận. Nếu giữ vật tư cho yêu cầu đã chấp nhận, giao dịch phải cập nhật số lượng giữ cùng với quyết định để tránh cấp trùng. Ghi nhận bàn giao là bước riêng.

Quy trình xử lý yêu cầu:

```mermaid
flowchart TD
    A[Yêu cầu đã gửi] --> B[Cán bộ kiểm tra tình trạng và quyền]
    B --> C{Đủ điều kiện bàn giao?}
    C -->|Đủ| D[Chấp nhận và ghi số lượng giữ nếu áp dụng]
    C -->|Thiếu thông tin| E[Yêu cầu bổ sung]
    C -->|Không đủ| F[Từ chối và ghi lý do]
    D --> G[Ghi nhận bàn giao nếu thực hiện]
```

Nhật ký chứa mã yêu cầu, phiên bản hồ sơ, người thực hiện, thời gian, quyết định và lý do. Danh tính người được trường giao quyền sẽ được xác định qua quy trình của trường. [Thiết kế dữ liệu](13-database-design.md).
