# 03. Phạm vi đề xuất

[Về README](../README.md) · **Draft – Pending Discussion**

## Phạm vi hiện tại

Phase 1 chỉ tạo tài liệu, mockup, sơ đồ, mẫu kiểm thử và câu hỏi thảo luận. Không có ứng dụng nghiệp vụ, tài khoản thật, tích hợp LLM đang chạy, bộ quy tắc được thực thi hay số đo hiệu quả. Các cấu hình trong `.env.example` là mô tả cho giai đoạn sau.

## MVP dự kiến sau khi nhóm chốt

| Nhóm | Bao gồm | Giới hạn để giữ khả thi |
|---|---|---|
| Vật tư | Đăng ảnh hoặc văn bản, tìm/lọc kho, tình trạng, số lượng, lịch sử | Bắt đầu vật tư thông thường; ảnh và dữ liệu giả lập được phép |
| AI và RAG | Phân tích sơ bộ, câu hỏi bổ sung, gợi ý có nguồn | Một nhà cung cấp LLM; không huấn luyện; tập nguồn nhỏ được duyệt |
| An toàn | Quy tắc đầu vào/sau phân tích/đầu ra, mặc định dừng khi thiếu dữ liệu | Quy tắc Python rõ ràng, JSON/YAML cấu hình; không DSL tổng quát |
| Con người | Duyệt/từ chối/yêu cầu bổ sung; lý do bắt buộc | Ba vai trò; không duyệt phương án bị chặn |
| Quản trị tối thiểu | Nạp nguồn/quy tắc có phiên bản, vô hiệu hóa nguồn, người dùng mẫu | Chưa có trình quản trị phức tạp; thay đổi phải chạy lại test |
| Chứng minh Responsible AI | Phản hồi, audit, bảng đếm theo mẫu số, kiểm thử sáu nguyên tắc | Báo cáo tối giản; không điểm tin cậy tùy ý |

MVP vẫn cần đường đi nguy hiểm/thiếu dữ liệu/quyền riêng tư. Đây là kiểm soát bắt buộc của đề xuất, không cắt để ưu tiên giao diện.

## Should Have và Future

**Should Have:** đăng ký nhu cầu/nhận vật tư, ghi nhận bàn giao và dùng lại, báo cáo môi trường theo số lượng/khối lượng xác nhận, giao diện quản trị nguồn/quy tắc thuận tiện hơn. Nếu nhóm cắt kết nối nhu cầu, demo AI vẫn dùng nhu cầu giả lập gắn nhãn hoặc không cá nhân hóa.

**Future:** gợi ý khớp nhu cầu tự động có giải thích, thống kê dài hạn, quản lý vòng đời bàn ghế/thiết bị phức tạp. Chỉ mở rộng sau khi MVP và kiểm soát an toàn đạt tiêu chí được chốt.

## Ngoài phạm vi

Không marketplace công khai, thanh toán, vận chuyển, SSO trường, IoT, tự động thanh lý tài sản, tự huấn luyện model, tác nhân tự thực thi công việc, ứng dụng di động native hoặc phân phối tự động. Không Docker/Docker Compose/Kubernetes/microservices/Redis/Kafka/RabbitMQ/hạ tầng cloud. Không xác nhận vật tư nguy hiểm là có thể tái sử dụng.

## Điều kiện chốt phạm vi

Nhóm cần xác nhận thời gian, năng lực, quyền dùng nguồn/dữ liệu, vai trò duyệt, ngân sách và rubric môn học. MVP được chấp nhận khi luồng carton đi đến quyết định có truy vết; pin phồng bị chặn; thiếu thông tin và dữ liệu cá nhân dừng đúng chỗ; prompt injection không vượt quy tắc; có bộ đánh giá và bằng chứng thật. Các ngưỡng định lượng ở [15](15-testing-and-evaluation.md) vẫn cần thảo luận.

Mỗi yêu cầu thay đổi ghi lợi ích, ảnh hưởng an toàn, công sức dự kiến và quyết định D-xx; không mặc định yêu cầu mới thuộc MVP. [Danh sách chức năng](04-functional-requirements.md).
