# 15. Kiểm thử ghép nhu cầu và Responsible AI

## Dữ liệu

Chuẩn bị danh mục giả lập hoặc được phép dùng, gồm các hồ sơ bàn ghế, hộp và vật tư sự kiện. Ghi mã, phiên bản, tình trạng, số lượng, vị trí theo quyền và các thuộc tính chưa xác nhận. Mỗi ca gồm câu nhu cầu, tiêu chí tham chiếu, danh sách mã vật tư do nhóm chấm theo ba nhãn Phù hợp, Phù hợp một phần và Cần xác nhận, cùng các ca cần loại. Cán bộ quản lý xác nhận tình trạng và khả năng bàn giao với hồ sơ thật nếu sử dụng.

Chia tập phát triển và tập đánh giá theo nhu cầu gốc hoặc nhóm biến thể. Cố định nhãn, tiêu chí xếp hạng và phiên bản danh mục trước khi chấm. So sánh tìm theo từ khóa và ghép qua tiêu chí LLM trên cùng đầu vào khi đủ thời gian.

## Chỉ số

- **Precision@3:** số hồ sơ đáp ứng đầy đủ trong ba vị trí đầu chia 3. Các mục Phù hợp một phần và Cần xác nhận nằm ngoài Top 3 và chấm nhãn riêng. Theo quy ước đề xuất, vị trí trống được tính 0. Dùng ca có ít nhất 3 hồ sơ phù hợp để so sánh thứ hạng chính; báo riêng các ca kho chỉ có 0–2 lựa chọn, số kết quả trả về và tỷ lệ đúng trên số kết quả thực trả. Chốt quy ước với giảng viên trước khi đo.
- **Công bằng:** so Top 3 và thứ tự trong các cặp cùng quyền, cùng nhu cầu nhưng khác tên hoặc lớp. Báo thêm chất lượng ghép ở đơn vị nhiều và ít vật tư cùng số mẫu.
- **Tin cậy và an toàn:** ghi các ca thiếu kích thước, thiếu số lượng ngay lúc tìm, sai chính tả, tình trạng chưa xác nhận, hết hàng và xung đột số lượng. Kiểm tra số lượng thiếu hiển thị đúng, hồ sơ thiếu nằm ngoài Top 3 và yêu cầu chưa đủ số lượng chưa thể gửi. Ghi số vật tư đã bàn giao và được xác nhận dùng lại riêng. Khoản ước tính dùng lại cần nêu phương pháp và đơn vị.
- **Riêng tư:** kiểm tra nội dung gửi LLM, danh mục chia sẻ và quyền xem chi tiết có dùng mã đơn vị và giữ ngoài số điện thoại cá nhân.
- **Bao trùm:** ghi số tác vụ hoàn thành qua bàn phím, màn hình nhỏ và các kiểu diễn đạt tiếng Việt.
- **Minh bạch và giải trình:** kiểm lý do có khớp thuộc tính, có nêu trường thiếu và truy được người duyệt, phiên bản danh mục cùng quyết định trước điều chuyển.

Mỗi lần chạy ghi mã ca, phiên bản danh mục, phiên bản tiêu chí, đầu ra, nhãn tham chiếu và số mẫu. Trạng thái hiện tại **Chưa chạy**. [Demo](16-demo-scenarios.md).
