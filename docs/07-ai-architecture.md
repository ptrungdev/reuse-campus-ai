# 07. Hiểu nhu cầu và xếp hạng

1. Nhận câu tiếng Việt, lọc thông tin cá nhân trước API.
2. LLM trả cấu trúc gồm mục đích, loại vật tư dự kiến, số lượng, đơn vị, kích thước bắt buộc, ngày hoặc khoảng thời gian và câu hỏi còn thiếu.
3. Backend kiểm schema, đơn vị và giá trị. Trường không suy ra được giữ trạng thái chưa rõ. Khi thiếu điều kiện cần để ghép, hiển thị câu hỏi bổ sung.
4. Truy SQLite để lấy ứng viên đã duyệt và đúng quyền. Áp dụng [quy tắc ghép](09-rule-engine.md).
5. Trả tối đa ba ứng viên đã xác nhận phù hợp. Trong các hồ sơ đã duyệt, đúng quyền và còn sẵn, hồ sơ đủ thuộc tính nhưng thiếu số lượng vào mục Phù hợp một phần. Hồ sơ thiếu thuộc tính bắt buộc vào mục Cần xác nhận. Hai mục đều nằm ngoài Top 3.
6. Sinh lý do từ thuộc tính danh mục bằng mẫu, ví dụ bàn dài 140 cm đạt yêu cầu tối thiểu 120 cm. Lưu mã hồ sơ, phiên bản danh mục và phiên bản tiêu chí.

Khi LLM hết thời gian chờ hoặc trả dữ liệu sai, báo lỗi và cho người dùng nhập tiêu chí bằng form. Khi không có kết quả, nêu điều kiện cần bổ sung hoặc đề nghị điều chỉnh nhu cầu. Quyền duyệt và trạng thái tài sản thuộc backend và cán bộ. [Đánh giá](15-testing-and-evaluation.md).
