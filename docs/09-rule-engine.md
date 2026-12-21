# 09. Quy tắc lọc và xếp hạng

- Lọc theo quyền xem, trạng thái đã duyệt, tình trạng phù hợp và số lượng khả dụng trong khoảng thời gian yêu cầu nếu đã biết. Hồ sơ hết hàng, hỏng hoặc đã bị thu hồi duyệt bị loại khỏi kết quả.
- Điều kiện bắt buộc đã biết và không đạt thì loại khỏi kết quả phù hợp. Thuộc tính vật tư chưa xác nhận thì giữ trạng thái cần xác nhận, đưa ngoài danh sách phù hợp. Nếu thiếu tiêu chí bắt buộc của nhu cầu thì hỏi người dùng.
- Xếp hạng các ứng viên vượt lọc bằng tiêu chí liên quan đến nhu cầu, như mức phù hợp mục đích, kích thước ưu tiên và số lượng. Trường hợp bằng điểm dùng khóa ổn định như mã hồ sơ. Nhóm cần chốt tiêu chí và lưu phiên bản trước khi đánh giá.
- Giới hạn tối đa 3 ứng viên. Mỗi lý do dựa trên giá trị lưu trong hồ sơ và có thể đối chiếu. Tên, khoa và lớp chỉ có thể phục vụ kiểm quyền khi cần.
- Tại bước xử lý yêu cầu, đối chiếu lại bản ghi hiện tại và số lượng trong một giao dịch. Lỗi dữ liệu hoặc phiên bản cũ phải có trạng thái rõ.

[Giám sát của cán bộ](10-human-in-the-loop.md).
