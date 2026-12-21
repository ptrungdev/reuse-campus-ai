# 09. Quy tắc lọc và xếp hạng

- Lọc theo quyền xem, trạng thái đã duyệt, tình trạng phù hợp và còn ít nhất một đơn vị khả dụng trong khoảng thời gian yêu cầu nếu đã biết. Hồ sơ hết hàng, hỏng hoặc đã bị thu hồi duyệt bị loại khỏi kết quả.
- Phân nhóm hồ sơ đã qua bộ lọc. **Phù hợp** khi đáp ứng đủ số lượng và các điều kiện bắt buộc. **Phù hợp một phần** khi còn sẵn một phần số lượng yêu cầu và đạt mọi điều kiện bắt buộc khác đã xác nhận. Hiện số đang có và số còn thiếu. **Cần xác nhận** khi chưa biết một thuộc tính bắt buộc của vật tư, kể cả khi đã biết thiếu số lượng. Nếu một thuộc tính bắt buộc khác số lượng đã biết và không đạt, loại hồ sơ khỏi cả ba nhóm. Nếu thiếu tiêu chí của nhu cầu, hỏi người dùng.
- Xếp hạng các ứng viên vượt lọc bằng tiêu chí liên quan đến nhu cầu, như mức phù hợp mục đích, kích thước ưu tiên và số lượng. Trường hợp bằng điểm dùng khóa ổn định như mã hồ sơ. Nhóm cần chốt tiêu chí và lưu phiên bản trước khi đánh giá.
- Giới hạn Top 3 trong nhóm Phù hợp. Hai nhóm còn lại có lý do và trường thiếu riêng. Nút gửi yêu cầu cho nhu cầu hiện tại chỉ có ở nhóm Phù hợp. Người dùng có thể sửa nhu cầu rồi tìm lại nếu muốn dùng số lượng ít hơn. Mỗi lý do dựa trên giá trị lưu trong hồ sơ và có thể đối chiếu. Tên, khoa và lớp chỉ có thể phục vụ kiểm quyền khi cần.
- Tại bước xử lý yêu cầu, đối chiếu lại bản ghi hiện tại và số lượng trong một giao dịch. Lỗi dữ liệu hoặc phiên bản cũ phải có trạng thái rõ.

[Giám sát của cán bộ](10-human-in-the-loop.md).
