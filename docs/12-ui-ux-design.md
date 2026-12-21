# 12. Giao diện MVP

- **Danh mục.** Cán bộ nhập loại, số lượng, tình trạng, nơi lưu và kích thước nếu có. Người có quyền thấy hồ sơ chờ duyệt và lịch sử.
- **Tìm vật tư.** Ô nhập nhu cầu và form tiêu chí. Hiện tối đa ba kết quả phù hợp với lý do, số lượng và thuộc tính liên quan. Hồ sơ thiếu số lượng vào mục Phù hợp một phần. Hồ sơ thiếu thuộc tính bắt buộc vào mục Cần xác nhận. Có trạng thái rỗng và nút gửi yêu cầu.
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

Ở màn hình kết quả, mỗi thẻ hiển thị mã vật tư, số lượng, tình trạng, thuộc tính đáp ứng và thông tin cần xác nhận. Ví dụ, với yêu cầu hai bàn dài tối thiểu 120 cm, thẻ phù hợp ghi **Bàn gấp 140 cm · Còn 2 chiếc**. Lô bàn 120 cm chỉ còn một chiếc hiện ở mục **Phù hợp một phần** với dòng **Còn 1 chiếc · Thiếu 1 chiếc**. Hồ sơ chưa có chiều dài hiện ở mục **Cần xác nhận**. Hai mục này chưa có nút gửi yêu cầu cho nhu cầu hiện tại. Sau khi gửi, màn hình theo dõi hiện trạng thái chờ cán bộ xử lý và quyết định khi có.

Giữ nhãn chữ, điều hướng bàn phím và bố cục thích ứng. [Demo hiện hành](16-demo-scenarios.md).

## Mockup giao diện mới

Hai màn hình dưới đây dùng dữ liệu giả lập để minh họa một yêu cầu mượn hai bàn cho buổi đăng ký.

### Tìm vật tư

Mockup minh họa lúc cả hai lô đáp ứng kích thước và số lượng. [Kịch bản 2](16-demo-scenarios.md) mô tả biến thể trong đó lô 120 cm chỉ còn một chiếc ngay khi tìm kiếm. Hồ sơ chưa có kích thước nằm riêng ở mục **Cần xác nhận**.

![Màn hình tìm vật tư có hai lựa chọn phù hợp và một hồ sơ cần xác nhận kích thước](assets/ui/material-matching-mvp.png)

### Cán bộ xác nhận yêu cầu

Sau khi người dùng chọn bàn gấp 140 cm, một chiếc đã được cho mượn. Màn hình báo thiếu một chiếc, vô hiệu hóa nút **Chấp nhận** và cho cán bộ ghi lý do xử lý.

![Màn hình xác nhận yêu cầu báo thiếu một bàn và vô hiệu hóa nút Chấp nhận](assets/ui/request-review-mvp.png)

[Nguồn và prompt tạo ảnh](assets/ui/asset-notes.md).
