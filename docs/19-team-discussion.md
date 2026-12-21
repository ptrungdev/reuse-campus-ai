# 19. Thảo luận nhóm và sổ quyết định

[Về README](../README.md) · **Draft – Pending Discussion**

Đây là nơi giữ câu hỏi, phản biện và bằng chứng thống nhất. **Chưa có quyết định nhóm được xác nhận.** Không tự điền tên thành viên, giao nhiệm vụ, chọn provider hoặc xem im lặng là đồng ý.

## Câu hỏi để cả nhóm góp ý

1. Đề tài có giải quyết được vấn đề thực tế không? Cần khảo sát ai và có bằng chứng nào?
2. Phạm vi hiện tại có phù hợp với thời gian làm đồ án không?
3. Những chức năng nào bắt buộc phải có để chứng minh AI và Responsible AI?
4. Những chức năng nào nên loại bỏ hoặc chuyển Future?
5. Nên sử dụng Gemini hay OpenAI? Model nào trích tiêu chí tiếng Việt theo schema trong ngân sách?
6. Danh mục và nhu cầu lấy từ đâu? Ai xác nhận quyền sử dụng dữ liệu và tình trạng vật tư?
7. Tiêu chí nào bắt buộc khi ghép? Hiển thị thuộc tính chưa xác nhận và vật tư chưa duyệt thế nào?
8. Ai có quyền duyệt hồ sơ và ai xác nhận yêu cầu trước điều chuyển?
9. Dùng tiêu chí nào để xếp hạng tối đa ba vật tư và xử lý trường hợp không đủ ứng viên?
10. Thiết kế giao diện có phù hợp không? Luồng nào khó hiểu hoặc khó thao tác?
11. Làm sao chứng minh sáu nguyên tắc Responsible AI? Rubric chính thức của giảng viên là gì?
12. Làm sao xây dựng bộ dữ liệu kiểm thử? Ai chấm cặp nhu cầu–vật tư, chia tập và xác nhận cách đo Precision@3?
13. Chi phí sử dụng AI API như thế nào? Giới hạn ngân sách, số lượt và retry bao nhiêu?
14. Công nghệ hiện tại có phù hợp với năng lực của nhóm không?
15. Có cần thay đổi hoặc bổ sung tính năng nào không? Ảnh hưởng đến phạm vi và kiểm soát là gì?

## Mẫu góp ý

| Trường | Nội dung để thành viên tự điền |
|---|---|
| Họ tên | — |
| Nội dung góp ý | — |
| Lý do / bằng chứng | — |
| Giải pháp đề xuất | — |
| Mức độ ưu tiên | MVP / Should Have / Future hoặc Cao / Trung bình / Thấp tùy loại góp ý |
| Trạng thái thảo luận | Pending Discussion |
| Tài liệu / chức năng / quyết định liên quan | — |

## Bảng quyết định cần thống nhất

| ID | Vấn đề | Phương án đang đề xuất / cần làm rõ | Trạng thái | Cơ sở xác nhận của nhóm |
|---|---|---|---|---|
| D-01 | Xác nhận bài toán và đề tài | Khảo sát thực tế trường; tên đề tài theo hồ sơ | Pending Discussion | — |
| D-02 | Phạm vi MVP | Hồ sơ lấy ghép nhu cầu Top 3 làm luồng chính; nhóm cần xác nhận tiêu chí nghiệm thu | Pending Discussion | — |
| D-03 | Provider và model LLM | Gemini hoặc OpenAI, chọn sau pilot | Pending Discussion | — |
| D-04 | Embedding và cấu hình RAG | RAG là phần mở rộng; xác nhận nguồn và retrieval nếu triển khai | Pending Discussion | — |
| D-05 | Nguồn danh mục và nhu cầu | Cán bộ lớp, giảng viên cung cấp thông tin; người quản lý tài sản xác nhận hồ sơ | Pending Discussion | — |
| D-06 | Bộ quy tắc và thẩm quyền chuyên môn | Chốt tiêu chí lọc/xếp hạng, dữ kiện bắt buộc và cách xử lý thuộc tính chưa rõ | Pending Discussion | — |
| D-07 | Vai trò kiểm duyệt | Xác định quyền duyệt hồ sơ vật tư và quyền xác nhận yêu cầu trước bàn giao | Pending Discussion | — |
| D-08 | Nhu cầu và phân bổ vật tư | F10 là luồng chính của hồ sơ đề xuất; xác nhận tiêu chí ghép và quyền điều chuyển | Pending Discussion | — |
| D-09 | UI/UX và accessibility | Duyệt luồng/mẫu, trạng thái, mobile và bàn phím | Pending Discussion | — |
| D-10 | Dữ liệu cá nhân và lưu giữ | Payload tối thiểu, thời hạn giữ/xóa, xử lý sự cố và provider policy | Pending Discussion | — |
| D-11 | Bộ test và Responsible AI | Chốt số mẫu, cách chấm cặp ghép, Precision@3 và tiêu chí học phần | Pending Discussion | — |
| D-12 | Ngân sách/quota API | Tính sau pilot, giới hạn gọi/retry/token | Pending Discussion | — |
| D-13 | Stack và năng lực | React/FastAPI/SQLite local và một LLM API; Chroma nếu mở rộng RAG | Pending Discussion | — |
| D-14 | Thời gian và lộ trình | Chốt mốc theo lịch môn học; Phase 5/6 chỉ sau thống nhất | Pending Discussion | — |
| D-15 | Tác động môi trường | Chỉ số xác nhận dùng lại, đơn vị, phương pháp; chưa CO₂ | Pending Discussion | — |
| D-16 | Quyền phát hành repository/tài liệu | Người dùng yêu cầu commit/push và chuyển public ngày 2026-12-12 tại `ptrungdev/reuse-campus-ai`. Giấy phép và quyền nguồn/ảnh vẫn cần thống nhất | Pending Discussion | Công khai repository theo yêu cầu người dùng không thay xác nhận tập thể về đề xuất và giấy phép |

## Cách ghi nhận quyết định sau này

Mỗi quyết định gồm bối cảnh, phương án, lý do, tác động phạm vi/an toàn/chi phí, cách nhóm xác nhận và ngày. Chỉ chuyển sang Accepted, Rejected hoặc Deferred khi có bằng chứng thảo luận thực tế; ngày/tên người xác nhận để trống đến lúc đó. Giữ lịch sử quyết định bị thay thế. Quyết định về giao việc thuộc Phase 5, không tự tạo bảng phân công trong hồ sơ đề xuất.

Góp ý qua [CONTRIBUTING](../CONTRIBUTING.md) và mẫu Issue/PR. Repository [ptrungdev/reuse-campus-ai](https://github.com/ptrungdev/reuse-campus-ai) đã được commit/push và chuyển public theo yêu cầu người dùng ngày 2026-12-12. Việc công khai không đồng nghĩa nhóm đã duyệt phạm vi, công nghệ hoặc giấy phép; các quyết định chưa xác nhận vẫn là Pending Discussion.
