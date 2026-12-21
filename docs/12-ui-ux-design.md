# 12. Giao diện MVP

- **Danh mục.** Cán bộ nhập loại, số lượng, tình trạng, nơi lưu và kích thước nếu có. Người có quyền thấy hồ sơ chờ duyệt và lịch sử.
- **Tìm vật tư.** Ô nhập nhu cầu và form tiêu chí. Hiện tối đa ba kết quả phù hợp với lý do, số lượng, thuộc tính liên quan và mục riêng cho hồ sơ cần xác nhận. Có trạng thái rỗng và nút gửi yêu cầu.
- **Theo dõi yêu cầu.** Người gửi xem vật tư đã chọn, tình trạng xử lý và lý do. Cán bộ thấy trạng thái hiện tại của vật tư và các nút chấp nhận, từ chối, bổ sung theo quyền.
- **Nhật ký và đánh giá.** Xem lịch sử theo quyền và bảng bằng chứng Responsible AI với số mẫu và kết quả thực tế khi có.

## Luồng màn hình

```mermaid
flowchart LR
    A[Nhập nhu cầu] --> B{Đủ tiêu chí?}
    B -->|Cần bổ sung| A
    B -->|Đủ| C[Xem tối đa 3 gợi ý và lý do]
    C --> D[Chọn vật tư và gửi yêu cầu]
    D --> E[Cán bộ kiểm tra lại hồ sơ]
    E --> F[Xem quyết định và lý do]
```

Ở màn hình kết quả, mỗi thẻ hiển thị mã vật tư, số lượng, tình trạng, thuộc tính đáp ứng và thông tin cần xác nhận. Ví dụ, với yêu cầu hai bàn dài tối thiểu 120 cm, thẻ phù hợp ghi **Bàn gấp 140 cm · Còn 2 chiếc**. Hồ sơ chưa có chiều dài hiện trong mục **Cần xác nhận**, kèm trường cần bổ sung. Sau khi gửi, màn hình theo dõi hiện trạng thái chờ cán bộ xử lý và quyết định khi có.

Giữ nhãn chữ, điều hướng bàn phím và bố cục thích ứng. Các ảnh trong [thư mục asset UI](assets/ui/asset-notes.md) là mockup lịch sử từ phương án phân tích ảnh vật tư. [Demo hiện hành](16-demo-scenarios.md).
