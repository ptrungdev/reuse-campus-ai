# 01. Tổng quan dự án

[Về README](../README.md) · **Draft – Pending Discussion**

| Thuộc tính | Nội dung |
|---|---|
| Dự án / repository | ReUse Campus / `reuse-campus-ai` |
| Slogan | Tái sử dụng thông minh – Hướng đến trường học xanh |
| Đề tài | Ứng dụng trí tuệ nhân tạo có trách nhiệm trong việc gợi ý tái sử dụng vật tư thừa trong trường học |
| Tiếng Anh | Responsible AI-Based Recommendation System for Campus Surplus Material Reuse |
| Học phần | Tư duy trí tuệ nhân tạo (AI Thinking) |
| Trạng thái | Draft – Đang đề xuất và lấy ý kiến thành viên |
| Giai đoạn | Phase 1; chuẩn bị Phase 2 |
| Môi trường dự kiến | Localhost; API bên ngoài cần Internet |

## Ý tưởng cốt lõi

Đưa vật tư dư vào một quy trình có thể theo dõi: mô tả vật tư, tìm kiến thức có nguồn, tạo phương án dùng lại, kiểm soát rủi ro và yêu cầu người có thẩm quyền xác nhận. AI hỗ trợ người dùng hiểu lựa chọn; hệ thống không tự chứng nhận an toàn hoặc tự quyết định phân phối vật tư.

Giá trị học thuật nằm ở việc chuyển nguyên tắc Responsible AI thành biện pháp có thể kiểm thử: quy tắc độc lập, nguồn có thể truy vết, công bằng theo cặp tình huống, bảo vệ dữ liệu trước API và lịch sử quyết định. Chất lượng sẽ được đo bằng thực nghiệm, không khẳng định trước.

## Mục tiêu và dấu hiệu có thể kiểm chứng

| Mục tiêu | Bằng chứng dự kiến |
|---|---|
| Nhận diện và phân loại | Nhãn AI so với bộ nhãn tham chiếu, gồm lớp không xác định |
| Đánh giá khả năng dùng lại | Điều kiện còn thiếu, dấu hiệu rủi ro và trạng thái cần kiểm tra |
| Gợi ý phù hợp | Rubric người đánh giá và các phương án có căn cứ |
| Giải thích và dẫn nguồn | Lý do ngắn gọn gắn đặc điểm vật tư, source ID và đoạn trích |
| Kiểm soát nguy hiểm | Test quy tắc trước/sau AI, test bỏ qua quy tắc |
| Kết nối nhu cầu | Đề xuất chức năng Should Have, không dùng dữ liệu nhạy cảm để xếp ưu tiên |
| Con người kiểm duyệt | Quyết định, người có thẩm quyền, thời gian, lý do và phiên bản |
| Tác động bền vững | Theo dõi bàn giao/xác nhận dùng lại; chưa quy đổi CO₂ khi thiếu phương pháp |

## Ai được lợi?

Sinh viên có thêm thông tin dùng lại và nơi tìm vật tư. Người phụ trách có bộ bằng chứng để kiểm tra. Quản trị viên theo dõi nguồn tri thức, quy tắc, phản hồi và rủi ro. Lợi ích giảm rác thải là kỳ vọng cần xác minh qua số liệu thực tế.

## Thuật ngữ nhanh

**LLM** là mô hình ngôn ngữ lớn; loại đa phương thức nhận thêm ảnh. **RAG** là tìm tài liệu liên quan rồi đưa vào ngữ cảnh trả lời. **Embedding** biến văn bản thành dãy số để tìm nội dung gần nghĩa. **Vector database** lưu và tìm các dãy số đó. **Guardrails** là các bước kiểm tra trước/sau mô hình. **Human-in-the-loop** là con người nằm trong quy trình kiểm soát. **MVP** là phiên bản tối thiểu đủ kiểm chứng ý tưởng. **Modular Monolith** là một ứng dụng backend gồm nhiều module nội bộ.

Các giả định cần xác nhận: nguồn vật tư thực tế, đơn vị có thẩm quyền, quyền dùng tài liệu/ảnh, thời gian học phần, rubric giảng viên và ngân sách API. Xem [bài toán](02-problem-statement.md), [phạm vi](03-project-scope.md), [thảo luận](19-team-discussion.md).
