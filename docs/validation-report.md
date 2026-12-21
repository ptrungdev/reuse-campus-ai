> **Biên bản lịch sử.** Nội dung bên dưới chỉ ghi nhận lần rà soát hồ sơ ngày 2026-12-11. Hướng MVP hiện hành nằm trong [README](../README.md).

# Biên bản kiểm tra hồ sơ đề xuất

**Ngày kiểm tra: 2026-12-11. Phạm vi: tài liệu và asset Phase 1.** Đây là kết quả kiểm tra cấu trúc tài liệu, không phải kết quả thực nghiệm AI hoặc kiểm thử ứng dụng nghiệp vụ.

| Hạng mục | Kết quả |
|---|---|
| Cấu trúc | Có README, CONTRIBUTING, CHANGELOG, .gitignore, .env.example, đủ 20 tài liệu đánh số, ba mẫu Issue và một mẫu PR |
| Nội dung | Có phân tích 17 chức năng; sáu nguyên tắc và ma trận RAI; tám demo; kế hoạch so sánh A/B/C/D; 18 test case đề xuất |
| Trạng thái | Draft, Phase 1 chuẩn bị Phase 2; 16 quyết định D-01–D-16 đều Pending Discussion, chưa điền tên hoặc phân công |
| Liên kết nội bộ | Đã kiểm sự tồn tại của tệp/ảnh và anchor Markdown; không phát hiện đích thiếu |
| UI | Hai PNG tạo bằng image_gen; tám SVG màn hình và một SVG banner. Đã mở xem ảnh và bản render SVG; không phát hiện chữ tràn khỏi khung SVG |
| Mermaid | 11 khối trong Markdown đã parse và render bằng Mermaid 11.17.2 trong Edge headless; xuất đủ chín loại sơ đồ độc lập dạng MMD/SVG |
| SVG sơ đồ | Dùng nhãn SVG thuần, không foreignObject, nền trắng; đã xem ảnh kiến trúc và ERD, các bản còn lại được render kiểm tra |
| Mã hóa | Markdown/MMD/SVG lưu UTF-8; đã sửa lỗi mã hóa phát hiện khi tạo SVG và kiểm lại tiếng Việt |
| Công nghệ | React/FastAPI Modular Monolith, SQLite/Chroma/file local nhất quán; embedding API hoặc local và LLM provider còn mở; không đưa hạ tầng bị loại trừ vào giải pháp |
| Bí mật và dữ liệu | Không phát hiện mẫu khóa API phổ biến; .env.example không có khóa; .gitignore chặn .env và kho dữ liệu local. Đây không phải kiểm toán bảo mật toàn diện |
| Git | Khởi tạo cục bộ nhánh main; không tạo remote, không push hoặc commit. Không có thư mục frontend/backend nghiệp vụ |

## Giới hạn của lần kiểm tra

Chưa xem trực tiếp repository trên GitHub vì chưa xuất bản; đã kiểm cú pháp/render bằng Mermaid và các asset local. Tương phản, bàn phím, quyền truy cập, an toàn AI, chất lượng RAG và latency ứng dụng phải kiểm khi có code và dữ liệu đánh giá. Các test TC-01–TC-18 mới là thiết kế; **chưa chạy và chưa đạt/chưa trượt**.

Ảnh concept AI có câu chữ/navigation cần chuẩn hóa trước triển khai, đã ghi rõ trong [UI/UX](12-ui-ux-design.md). Mockup SVG đặc tả ưu tiên nội dung/trạng thái đúng. Chưa có ảnh tham chiếu đính kèm, nguồn carton độc lập được duyệt, quy định trường, khảo sát thực tế hoặc rubric giảng viên.

## Những việc nhóm cần chốt

[Sổ quyết định](19-team-discussion.md) giữ toàn bộ 16 điểm mở: bài toán thực tế; MVP; LLM; embedding/RAG; nguồn; quy tắc; thẩm quyền; nhu cầu/phân bổ; UI; riêng tư/lưu giữ; dataset/rubric/ngưỡng; ngân sách; stack; thời gian; tác động môi trường; quyền phát hành/giấy phép. Không coi biên bản kiểm tra này là xác nhận các quyết định đó.

[Về README](../README.md) · [Danh mục sơ đồ](assets/diagrams/README.md)
