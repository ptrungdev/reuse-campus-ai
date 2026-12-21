# 14. Rủi ro và kiểm soát dự kiến

- **Hiểu sai nhu cầu.** Kiểm schema, đơn vị, cho sửa tiêu chí và hỏi lại khi thiếu.
- **Coi dữ kiện thiếu là phù hợp.** Tách hồ sơ thiếu số lượng hoặc thiếu thuộc tính bắt buộc khỏi Top 3 và hiện lý do tương ứng.
- **Gợi ý vật tư hết, hỏng hoặc chưa duyệt.** Lọc ở backend và kiểm lại khi cán bộ xử lý yêu cầu.
- **Thiên lệch theo đơn vị.** Bỏ tên hoặc khoa khỏi điểm ghép, kiểm cặp tương đương và báo riêng chênh lệch nguồn cung.
- **Lộ dữ liệu hoặc chỉ dẫn ngoài phạm vi.** Giảm dữ liệu gửi API, kiểm quyền, giới hạn đầu ra LLM theo schema và giữ quyết định ở backend.
- **Giải thích sai.** Tạo lý do từ thuộc tính đã lưu và lưu phiên bản để đối chiếu.
- **Cấp trùng hoặc duyệt trên hồ sơ cũ.** Kiểm quyền, trạng thái, phiên bản và số lượng trong giao dịch.
- **Báo cáo tác động sai.** Tách số lượng đã bàn giao, đã xác nhận dùng lại và ước tính. Giữ đơn vị đo theo từng loại.

Nếu phát hiện ca lọt quyền hoặc chấp nhận vật tư sai trạng thái, ghi bằng chứng đã ẩn thông tin, rà soát yêu cầu liên quan và kiểm lại sau khi sửa. [Kế hoạch kiểm thử](15-testing-and-evaluation.md).
