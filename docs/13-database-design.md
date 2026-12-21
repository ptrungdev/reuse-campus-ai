# 13. Thiết kế dữ liệu sơ bộ

- **users, units:** mã người dùng, mã đơn vị, vai trò và phạm vi quyền. Thông tin định danh chỉ lưu khi cần cho nghiệp vụ.
- **materials, material_revisions:** hồ sơ và phiên bản gồm loại, kích thước, tình trạng, số lượng, đơn vị đo, nơi lưu theo quyền, trạng thái duyệt, ngày xác nhận và người xác nhận.
- **needs:** người gửi, tiêu chí đã chuẩn hóa, thời gian cần và trường chưa rõ.
- **match_runs, match_items:** mã nhu cầu, phiên bản model, schema và tiêu chí; danh sách ứng viên, thứ tự, phiên bản hồ sơ, căn cứ và trường thiếu.
- **requests, decisions:** mã nhu cầu, vật tư được chọn, số lượng, thời gian, trạng thái, người quyết định và lý do.
- **reservations, handovers:** số lượng giữ theo yêu cầu, khoảng thời gian áp dụng, xác nhận bàn giao và xác nhận dùng lại nếu có.
- **audit_events:** hành động, đối tượng, người thực hiện, thời gian, phiên bản và lý do phù hợp quyền truy cập.

Lưu quyết định cùng sự kiện audit và thay đổi số lượng trong giao dịch phù hợp. Khi có xung đột giữa hai yêu cầu, kiểm lại số lượng trước khi cập nhật. Khi truy lại gợi ý, dùng phiên bản hồ sơ tại thời điểm xếp hạng. [Kiến trúc](06-system-architecture.md).
