# 04. Yêu cầu chức năng

## Bắt buộc trong MVP

- **F02–F03 — Danh mục và tiếp nhận.** Tạo hồ sơ vật tư của trường có tình trạng, số lượng, nơi lưu và thuộc tính liên quan. Trạng thái ban đầu là chờ duyệt.
- **F04 — Hiểu nhu cầu.** LLM chuyển câu tiếng Việt thành tiêu chí có cấu trúc. Hỏi lại khi thiếu điều kiện bắt buộc của nhu cầu.
- **F05–F06 — Xếp hạng và giải thích.** Chọn tối đa ba hồ sơ đã duyệt và đáp ứng đầy đủ, nêu căn cứ từ danh mục. Các hồ sơ thiếu số lượng hoặc thiếu thông tin bắt buộc có nhãn và nhóm riêng.
- **F08 — Quy tắc độc lập.** Backend kiểm quyền, trạng thái duyệt, khả dụng và các ràng buộc bắt buộc.
- **F09 — Xác nhận của cán bộ.** Duyệt hồ sơ danh mục rồi xử lý từng yêu cầu sử dụng đã gửi.
- **F10 — Ghép nhu cầu và yêu cầu sử dụng.** Luồng chính từ nhập nhu cầu đến chọn vật tư, gửi yêu cầu, xác nhận trước bàn giao và ghi nhận bàn giao nếu thực hiện.
- **F14–F15 — Nhật ký và đánh giá.** Truy được phiên bản danh mục, căn cứ ghép, quyết định và bằng chứng kiểm thử.
- **F17 — Phân quyền.** Backend kiểm quyền xem hồ sơ, vị trí kho và xử lý quyết định.

## Tối giản hoặc mở rộng

F01 dùng trang tổng quan đơn giản nếu cần. F12 lưu phiên bản điều kiện ghép trong mã hoặc cấu hình. F13 có thể dùng một nút báo lỗi gắn mã kết quả. F07 và F11 về nguồn RAG tùy chọn. F16 về báo cáo môi trường nâng cao thuộc phần mở rộng. Demo có thể đếm riêng vật tư được bàn giao và vật tư xác nhận dùng lại.

[Phạm vi](03-project-scope.md).
