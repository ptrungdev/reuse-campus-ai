# 16. Kịch bản demo

Dữ liệu bên dưới là giả lập.

1. **Top 3.** Nhập “Cần hai bàn dài ít nhất 120 cm cho buổi đăng ký”. Danh mục có ba lô còn sẵn, đã duyệt, mỗi lô có hai bàn với chiều dài 140, 130 và 120 cm. Hiện tối đa ba lô, lý do và tình trạng. Việc phá hòa theo mã được áp dụng nếu các tiêu chí ưu tiên cho điểm bằng nhau.
2. **Thiếu số lượng và kích thước ngay lúc tìm.** Với cùng nhu cầu hai bàn dài ít nhất 120 cm, lô A có hai bàn 140 cm nên đứng trong danh sách Phù hợp. Lô B có một bàn 120 cm nên hiện **Phù hợp một phần · Thiếu 1 chiếc**. Lô C có hai bàn chưa ghi chiều dài nên hiện **Cần xác nhận kích thước**. Top 3 của ca này chỉ có lô A.
3. **Sai chính tả và công bằng.** Dùng câu thiếu dấu hoặc viết tắt rồi đối chiếu tiêu chí. Với cùng quyền xem, đổi tên lớp trong ca giả lập và đối chiếu thứ tự.
4. **Đổi trạng thái sau gợi ý.** Người dùng chọn một lô hai bàn. Trước khi cán bộ xử lý, một bàn được cho mượn. Cán bộ yêu cầu chọn lại và ghi lý do.
5. **Riêng tư và audit.** Dùng số điện thoại giả để kiểm nội dung gửi LLM. Kiểm quyền xem vị trí kho và mở nhật ký quyết định để truy người duyệt, thời gian và phiên bản danh mục.

## Nhu cầu demo bổ sung

- **Hộp đựng dụng cụ.** “Cần chỗ đựng 20 bộ dụng cụ workshop, mỗi bộ rộng 15 cm và dài 25 cm.” Lô thùng nhựa có sức chứa 20 bộ đã xác nhận là phù hợp. Lô carton chứa được 12 bộ hiện thiếu sức chứa cho 8 bộ nếu các điều kiện còn lại đã đạt. Tủ nhỏ chưa có kích thước trong lòng tủ cần xác nhận. Trong ca này dùng sức chứa đã xác nhận làm số lượng khả dụng theo đơn vị bộ dụng cụ.
- **Trưng bày poster.** “Cần một vật tư trưng bày poster A2 tại ngày hội trong nhà.” Khung stand và bảng trưng bày đủ kích thước, có tình trạng và quyền sử dụng đã xác nhận là ứng viên phù hợp. Banner cũ chưa rõ có thể dùng cho mục đích đó hiện ở mục Cần xác nhận nếu đã qua lọc.
- **Ghế sinh hoạt câu lạc bộ.** “Cần 10 ghế cho buổi sinh hoạt chiều thứ Sáu.” Lô có 10 ghế đã xác nhận còn sẵn vào Top 3. Lô chỉ còn 6 ghế hiện **Phù hợp một phần · Thiếu 4 ghế**. Lô đang được cho mượn hết vào thời điểm cần được loại.

[Chỉ số đánh giá](15-testing-and-evaluation.md).
