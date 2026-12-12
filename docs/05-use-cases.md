# 05. Use case và quyền sử dụng

[Về README](../README.md) · **Draft – Pending Discussion**

## Ba nhóm người dùng

| Vai trò | Có thể làm | Giới hạn |
|---|---|---|
| Sinh viên | Đăng vật tư, xem kho và AI, đăng nhu cầu nếu có F10, gửi phản hồi | Chỉ sửa hồ sơ sở hữu; không đổi quy tắc, vai trò hay quyết định duyệt |
| Giảng viên/người phụ trách | Xem vật tư theo quyền, kiểm duyệt, yêu cầu bổ sung, theo dõi dùng lại | Cần được xác nhận thẩm quyền; không vượt chặn bắt buộc |
| Quản trị viên | Quản lý người dùng, nguồn, luật, phản hồi, audit, báo cáo RAI | Vai trò admin không mặc nhiên là chuyên gia/người duyệt; không sửa lịch sử đã ghi |

```mermaid
flowchart LR
    SV[Sinh viên] --> UC1[Đăng ảnh hoặc văn bản]
    SV --> UC2[Tìm vật tư - gửi nhu cầu]
    SV --> UC3[Xem AI - nguồn - trạng thái]
    SV --> UC4[Báo cáo gợi ý sai]
    GV[Người phụ trách] --> UC5[Xem hàng chờ kiểm duyệt]
    UC5 --> UC6[Duyệt - từ chối - yêu cầu bổ sung]
    GV --> UC7[Theo dõi tái sử dụng]
    AD[Quản trị viên] --> UC8[Quản lý nguồn và luật có phiên bản]
    AD --> UC9[Quản lý quyền - phản hồi - audit]
    AD --> UC10[Báo cáo Responsible AI]
```

Sơ đồ dùng flowchart thay ký pháp use case đặc thù để GitHub hiển thị ổn định. Các mũi tên biểu diễn nhóm thao tác, không cấp quyền bỏ qua luật.

## UC-01: Đăng và phân tích vật tư

- **Tác nhân:** sinh viên đã đăng nhập. **Tiền điều kiện:** có quyền đưa vật tư vào hệ thống; đồng ý thông báo dữ liệu gửi API.
- **Luồng chính:** nhập mô tả/ảnh → bổ sung nguồn gốc/tình trạng/số lượng → kiểm tra dữ liệu → lưu phiên bản → phân tích sơ bộ → kiểm quy tắc → RAG và sinh phương án → kiểm đầu ra → chờ duyệt.
- **Ngoại lệ:** file không hợp lệ trả lỗi; PII chưa xử lý thì không gửi API; nguy hiểm thì chặn; thiếu thông tin thì hỏi; lỗi API thì đánh dấu lỗi có thể thử lại, không duyệt.
- **Hậu điều kiện:** lưu kết quả, nguồn, quy tắc và trạng thái đúng phiên bản. **Kiểm chứng:** TC-01 đến TC-05, TC-12 ở [15](15-testing-and-evaluation.md).

## UC-02: Kiểm duyệt phương án

- **Tác nhân:** người phụ trách có quyền duyệt. **Tiền điều kiện:** có phiên bản kết quả hợp lệ, nguồn xem được và không bị chặn bắt buộc nếu muốn phê duyệt.
- **Luồng chính:** mở hồ sơ → đọc đặc điểm, giả định, nguồn, luật → kiểm tra điều kiện thực tế trong khả năng chuyên môn → chọn quyết định → nhập lý do → backend kiểm quyền và phiên bản → lưu giao dịch + audit.
- **Ngoại lệ:** luật chặn thì chỉ ghi chuyển chuyên môn/từ chối; dữ liệu thay đổi thì hủy thao tác duyệt cũ; thiếu thẩm quyền thì 403; nguồn bị thu hồi thì yêu cầu đánh giá lại.
- **Hậu điều kiện:** người dùng thấy quyết định con người và lý do; bản AI cũ được giữ để truy vết. **Kiểm chứng:** TC-08, TC-10, TC-11, TC-14.

## UC-03: Yêu cầu nhận vật tư — Should Have

- **Tác nhân:** sinh viên, người phụ trách. **Tiền điều kiện:** vật tư và phương án phù hợp đã duyệt; số lượng còn khả dụng; có quyền bàn giao tài sản.
- **Luồng chính:** nêu nhu cầu → gửi yêu cầu → kiểm tiêu chí mục đích/số lượng/thời gian → người có thẩm quyền xác nhận → ghi bàn giao → xác nhận dùng lại riêng biệt.
- **Ngoại lệ:** hết hàng, yêu cầu trùng, rút phê duyệt, quyền sở hữu chưa rõ thì dừng. Tranh chấp nhu cầu được xử lý theo tiêu chí nhóm thống nhất, không do LLM tự xếp hạng con người.
- **Hậu điều kiện:** không vượt tồn; không tính bàn giao là đã dùng lại. **Kiểm chứng:** TC-06, TC-15.

## UC-04: Sửa nguồn/luật và xử lý phản hồi

Quản trị viên nhận báo cáo → đánh giá mức nghiêm trọng cùng người có chuyên môn khi cần → tạm ẩn phương án hoặc nguồn lỗi → sửa có phiên bản → chạy test → tái đánh giá hồ sơ bị ảnh hưởng → ghi kết quả xử lý. Không tự động học từ phản hồi, không ghi đè quyết định cũ. **Kiểm chứng:** TC-13, TC-14, TC-17.
