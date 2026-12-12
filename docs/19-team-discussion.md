# 19. Thảo luận nhóm và sổ quyết định

[Về README](../README.md) · **Draft – Pending Discussion**

Đây là nơi giữ câu hỏi, phản biện và bằng chứng thống nhất. **Chưa có quyết định nhóm được xác nhận.** Không tự điền tên thành viên, giao nhiệm vụ, chọn provider hoặc xem im lặng là đồng ý.

## Câu hỏi để cả nhóm góp ý

1. Đề tài có giải quyết được vấn đề thực tế không? Cần khảo sát ai và có bằng chứng nào?
2. Phạm vi hiện tại có phù hợp với thời gian làm đồ án không?
3. Những chức năng nào bắt buộc phải có để chứng minh AI và Responsible AI?
4. Những chức năng nào nên loại bỏ hoặc chuyển Future?
5. Nên sử dụng Gemini hay OpenAI? Model nào đáp ứng ảnh, tiếng Việt, schema và ngân sách?
6. Nguồn dữ liệu RAG lấy từ đâu? Ai xác nhận xuất xứ, quyền sử dụng và nội dung?
7. Quy tắc an toàn nào cần triển khai? Cơ sở chuyên môn và tình huống unknown là gì?
8. Ai có quyền kiểm duyệt kết quả AI? Quyền chuyên môn, tài sản và giới hạn trách nhiệm ra sao?
9. Có cần chức năng kết nối nhu cầu vật tư trong MVP không?
10. Thiết kế giao diện có phù hợp không? Luồng nào khó hiểu hoặc khó thao tác?
11. Làm sao chứng minh sáu nguyên tắc Responsible AI? Rubric chính thức của giảng viên là gì?
12. Làm sao xây dựng bộ dữ liệu kiểm thử? Ai xác nhận nhãn nguy hiểm và cách chia tập?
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
| D-02 | Phạm vi MVP | Giữ AI + nguồn + luật + duyệt + audit; xem F01–F17 | Pending Discussion | — |
| D-03 | Provider và model LLM | Gemini hoặc OpenAI, chọn sau pilot | Pending Discussion | — |
| D-04 | Embedding và cấu hình RAG | API hoặc local; nguồn/đoạn/top-k và split đánh giá | Pending Discussion | — |
| D-05 | Nguồn tri thức | Nguồn công khai được duyệt; quy định trường chưa có | Pending Discussion | — |
| D-06 | Bộ quy tắc và thẩm quyền chuyên môn | R01–R09, không override, quy trình sửa có phiên bản | Pending Discussion | — |
| D-07 | Vai trò kiểm duyệt | Người có thẩm quyền, tránh tự duyệt; admin không mặc nhiên chuyên môn | Pending Discussion | — |
| D-08 | Nhu cầu và phân bổ vật tư | F10 Should Have; tiêu chí công bằng và quyền tài sản | Pending Discussion | — |
| D-09 | UI/UX và accessibility | Duyệt luồng/mẫu, trạng thái, mobile và bàn phím | Pending Discussion | — |
| D-10 | Dữ liệu cá nhân và lưu giữ | Payload tối thiểu, thời hạn giữ/xóa, xử lý sự cố và provider policy | Pending Discussion | — |
| D-11 | Bộ test và Responsible AI | 100 mẫu dự kiến + tập đối kháng/cặp, rubric, ngưỡng; xác nhận rubric giảng viên | Pending Discussion | — |
| D-12 | Ngân sách/quota API | Tính sau pilot, giới hạn gọi/retry/token | Pending Discussion | — |
| D-13 | Stack và năng lực | React/FastAPI/SQLite/Chroma local; phiên bản tương thích | Pending Discussion | — |
| D-14 | Thời gian và lộ trình | Chốt mốc theo lịch môn học; Phase 5/6 chỉ sau thống nhất | Pending Discussion | — |
| D-15 | Tác động môi trường | Chỉ số xác nhận dùng lại, đơn vị, phương pháp; chưa CO₂ | Pending Discussion | — |
| D-16 | Quyền phát hành repository/tài liệu | Người dùng yêu cầu commit/push và chuyển public ngày 2026-12-12 tại `ptrungdev/reuse-campus-ai`. Giấy phép và quyền nguồn/ảnh vẫn cần thống nhất | Pending Discussion | Công khai repository theo yêu cầu người dùng không thay xác nhận tập thể về đề xuất và giấy phép |

## Cách ghi nhận quyết định sau này

Mỗi quyết định gồm bối cảnh, phương án, lý do, tác động phạm vi/an toàn/chi phí, cách nhóm xác nhận và ngày. Chỉ chuyển sang Accepted, Rejected hoặc Deferred khi có bằng chứng thảo luận thực tế; ngày/tên người xác nhận để trống đến lúc đó. Giữ lịch sử quyết định bị thay thế. Quyết định về giao việc thuộc Phase 5, không tự tạo bảng phân công trong hồ sơ đề xuất.

Góp ý qua [CONTRIBUTING](../CONTRIBUTING.md) và mẫu Issue/PR. Repository [ptrungdev/reuse-campus-ai](https://github.com/ptrungdev/reuse-campus-ai) đã được commit/push và chuyển public theo yêu cầu người dùng ngày 2026-12-12. Việc công khai không đồng nghĩa nhóm đã duyệt phạm vi, công nghệ hoặc giấy phép; các quyết định chưa xác nhận vẫn là Pending Discussion.
