# 06. Kiến trúc hệ thống

Đề xuất một frontend React và một backend FastAPI. Các module trong backend phụ trách danh mục, nhu cầu, tích hợp LLM, xếp hạng, yêu cầu sử dụng và nhật ký. SQLite lưu dữ liệu nghiệp vụ và lịch sử.

```mermaid
flowchart LR
    UI[Giao diện tiếng Việt] --> API[FastAPI]
    API --> LLM[LLM trích tiêu chí đã lọc]
    API --> Rank[Bộ lọc và xếp hạng]
    Rank --> DB[(SQLite)]
    API --> Review[Xử lý yêu cầu]
    Review --> DB
```

Backend xác thực người gọi và kiểm quyền với từng hồ sơ. Bộ xếp hạng đọc bản danh mục đang hiệu lực. Khi xử lý yêu cầu, backend kiểm lại trạng thái và số lượng trong giao dịch cập nhật. LLM chỉ nhận dữ liệu tối thiểu cần để hiểu nhu cầu. [Kiến trúc AI](07-ai-architecture.md).
