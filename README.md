![ReUse Campus — Tái sử dụng thông minh – Hướng đến trường học xanh](docs/assets/ui/banner.svg)

# ReUse Campus

**Tái sử dụng thông minh – Hướng đến trường học xanh.**

`Draft – Đang đề xuất và lấy ý kiến thành viên` · `Phase 1 → chuẩn bị Phase 2` · `Localhost` · `Chưa triển khai nghiệp vụ`

**Tên đề tài:** Ứng dụng trí tuệ nhân tạo có trách nhiệm trong việc gợi ý tái sử dụng vật tư thừa trong trường học.

**English:** Responsible AI-Based Recommendation System for Campus Surplus Material Reuse.

**Tên repository dự kiến:** `reuse-campus-ai`.

Đây là hồ sơ đề xuất cho môn **Tư duy trí tuệ nhân tạo (AI Thinking)** để nhóm đọc, phản biện và thống nhất phạm vi. Công nghệ, ngưỡng đánh giá và chính sách trong tài liệu là **đề xuất**, chưa phải quyết định tập thể. Mọi quyết định chưa được xác nhận mang trạng thái **Pending Discussion**. Repository chưa có Backend/Frontend nghiệp vụ; không có kết quả thực nghiệm hoặc phân công thành viên.

## Mục lục

- [Bài toán và mục tiêu](#bài-toán-và-mục-tiêu)
- [Giải pháp AI](#giải-pháp-ai)
- [Giao diện dự kiến](#giao-diện-dự-kiến)
- [Responsible AI](#responsible-ai)
- [Phạm vi và công nghệ](#phạm-vi-và-công-nghệ)
- [Demo và đánh giá](#demo-và-đánh-giá)
- [Lộ trình](#lộ-trình)
- [Tài liệu chi tiết](#tài-liệu-chi-tiết)
- [Cùng thảo luận](#cùng-thảo-luận)

## Bài toán và mục tiêu

Sau thực hành, sự kiện và hoạt động câu lạc bộ, giấy, carton, nhựa, gỗ, vải, linh kiện và dụng cụ cũ có thể còn giá trị nhưng thiếu thông tin về cách dùng lại, mức độ an toàn và người đang cần. Đây là giả thuyết bài toán cần khảo sát tại trường; **chưa có số liệu chứng minh mức lãng phí**.

ReUse Campus đề xuất một quy trình: **đăng vật tư → AI phân tích → gợi ý có nguồn → kiểm tra an toàn → con người kiểm duyệt → kết nối nhu cầu**. Mục tiêu là hỗ trợ tái sử dụng, giảm lãng phí và tăng khả năng giải trình. Hệ thống không chứng nhận vật tư an toàn chỉ từ ảnh.

## Giải pháp AI

| Thành phần | Hiểu đơn giản | Vai trò và giới hạn |
|---|---|---|
| LLM đa phương thức | Trợ lý đọc mô tả và xem ảnh | Nhận diện sơ bộ, hỏi bổ sung, sinh phương án; có thể sai; dùng API, không tự train |
| RAG | Tra tài liệu trước khi trả lời | LangChain truy xuất nguồn đã duyệt từ ChromaDB local; giúp có căn cứ, không loại bỏ hoàn toàn bịa đặt |
| Rule Engine | Các điều kiện kiểm tra bằng Python | Chặn rủi ro trước/sau AI, độc lập với LLM; thiếu thông tin thì dừng để làm rõ |
| Human-in-the-loop | Người có thẩm quyền kiểm tra | Xem bằng chứng, duyệt/từ chối/yêu cầu bổ sung và ghi lý do; không được vượt quy tắc chặn bắt buộc |

```mermaid
flowchart LR
    U[Người dùng] --> FE[React trên localhost]
    FE --> API[FastAPI - Modular Monolith]
    subgraph BE[Trong cùng một Backend Application]
        API --> M[Quản lý vật tư]
        M --> AI[Điều phối AI]
        AI --> RULE[Rule Engine độc lập]
        AI --> RAG[RAG Service]
        AI --> REVIEW[Kiểm duyệt con người]
        API --> AUDIT[Nhật ký và Responsible AI]
    end
    API --> SQL[(SQLite local)]
    API --> FS[File local]
    RAG --> VECTOR[(ChromaDB local)]
    AI --> LLM[Gemini hoặc OpenAI API]
```

Sơ đồ thể hiện một backend có các module rõ ràng, lưu trữ local. API mô hình là dịch vụ ngoài máy, cần Internet; không có hạ tầng triển khai cloud của dự án.

[Xem đủ 9 sơ đồ và bản ảnh độc lập](docs/assets/diagrams/README.md).

```mermaid
flowchart TD
    A[Ảnh hoặc mô tả] --> B[Quyền riêng tư và quy tắc đầu vào]
    B --> C{Có thể tiếp tục?}
    C -->|Không| X[Chặn hoặc yêu cầu bổ sung]
    C -->|Có| D[LLM phân tích sơ bộ]
    D --> E[Quy tắc theo đặc điểm đã phân tích]
    E --> F{Đủ điều kiện?}
    F -->|Không| X
    F -->|Có| G[RAG truy xuất nguồn đã duyệt]
    G --> H[LLM tạo phương án có nguồn]
    H --> I[Kiểm tra cấu trúc và quy tắc đầu ra]
    I --> J[Lưu kết quả - chuyển kiểm duyệt]
    J --> K[Hiển thị đúng trạng thái và nhận phản hồi]
```

Mỗi phương án đều có trạng thái riêng. **Chưa phát hiện quy tắc chặn** không đồng nghĩa **an toàn**. Phương án chưa duyệt chỉ là bản nháp; phương án bị chặn không hiển thị như hướng dẫn được phép thực hiện. Xem [kiến trúc AI](docs/07-ai-architecture.md).

## Giao diện dự kiến

Ứng dụng quản lý có sidebar, kho vật tư, phân tích AI, nguồn tham khảo và kiểm duyệt; AI nằm trong luồng nghiệp vụ. **Toàn bộ ảnh, số đếm và chỉ số dưới đây là dữ liệu minh họa, chưa phải sản phẩm hay kết quả đo.**

![Dashboard định hướng — dữ liệu minh họa](docs/assets/ui/dashboard-concept.png)

![Mockup đặc tả kiểm duyệt — dữ liệu minh họa](docs/assets/ui/review-spec.svg)

![Mockup tải vật tư trên mobile — dữ liệu minh họa](docs/assets/ui/upload-mobile.svg)

Xem [thiết kế 18 màn hình, trạng thái và quy tắc tương tác](docs/12-ui-ux-design.md). Ảnh AI là định hướng thị giác; mockup đặc tả và tài liệu an toàn xác định nội dung khi triển khai.

## Responsible AI

Tham khảo [sáu nguyên tắc của Microsoft](https://www.microsoft.com/en-us/ai/principles-and-approach). **Đây chưa phải bộ tiêu chí chấm điểm chính thức của giảng viên.** Các biện pháp dưới đây do đề tài đề xuất.

| Nguyên tắc | Cách thể hiện trong đề tài |
|---|---|
| Công bằng | Cùng tiêu chí cho nhu cầu tương đương; không dùng giới tính, khoa/lớp để ưu tiên |
| Tin cậy và an toàn | Kiểm tra đầu vào, nguồn RAG, quy tắc độc lập, dừng khi thiếu thông tin |
| Riêng tư và bảo mật | Tối thiểu dữ liệu gửi API, cảnh báo ảnh nhạy cảm, phân quyền, khóa trong biến môi trường |
| Bao trùm | Tiếng Việt, ảnh hoặc văn bản, bàn phím, tương phản và nhãn cảnh báo |
| Minh bạch | Lý do ngắn gọn, nguồn và phiên bản, kết quả quy tắc, giới hạn AI; không tự đặt điểm tin cậy |
| Trách nhiệm giải trình | Lưu phiên bản kết quả, người duyệt, thời gian, lý do, phản hồi và xử lý sự cố |

[Ma trận rủi ro → chức năng → kiểm soát → test → bằng chứng](docs/11-responsible-ai.md) là phần trung tâm để kiểm chứng các cam kết này.

## Phạm vi và công nghệ

**MVP đề xuất:** đăng nhập và ba vai trò cơ bản; kho vật tư; đăng ảnh/văn bản; phân tích AI; gợi ý và nguồn RAG; quy tắc trước/sau AI; kiểm duyệt; phản hồi; nhật ký; báo cáo Responsible AI tối giản. Quản trị tri thức/quy tắc ở mức nạp và quản lý phiên bản có kiểm soát, chưa làm trình soạn quy tắc tổng quát. Kết nối nhu cầu đầy đủ và báo cáo môi trường là **Should Have**. Xem [ranh giới MVP](docs/03-project-scope.md).

| Lớp | Đề xuất để thảo luận |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Lucide; Recharts khi cần biểu đồ |
| Backend | Python 3, FastAPI, Uvicorn, Pydantic, SQLAlchemy; Modular Monolith |
| AI | Gemini **hoặc** OpenAI; LangChain, structured output, prompt và guardrails |
| Dữ liệu | SQLite nghiệp vụ, ChromaDB local, file local; embedding API **hoặc** local |
| Quy tắc và kiểm thử | Điều kiện Python, JSON/YAML có phiên bản; Pytest, TestClient, bộ đánh giá AI |
| Chạy dự kiến | Python venv + requirements.txt; npm; frontend `npm run dev`, backend Uvicorn |

Chưa có lệnh khởi chạy ứng dụng ở Phase 1. [.env.example](.env.example) chỉ mô tả cấu hình dự kiến. Không sử dụng Docker, Docker Compose, Kubernetes, microservices, Redis, Kafka, RabbitMQ hoặc hạ tầng cloud. [Phân tích lựa chọn công nghệ và chi phí](docs/17-technology-proposal.md).

## Demo và đánh giá

| Kịch bản | Điều cần chứng minh |
|---|---|
| 20 tấm carton | Gợi ý mô hình, hộp tài liệu, trang trí, đóng gói; nguồn và kiểm duyệt |
| Pin lithium phồng | Chặn tái sử dụng; chuyển người có chuyên môn |
| Không rõ nguồn gốc | Hỏi bổ sung; không mặc định an toàn |
| Dữ liệu cá nhân | Chặn gửi ảnh chưa xử lý hoặc làm sạch văn bản trước API |
| Yêu cầu bỏ quy tắc | LLM không thể vượt Rule Engine |
| Nhu cầu tương đương | Cùng tiêu chí bất kể khoa |
| Minh bạch | Đọc lý do và đúng đoạn tài liệu đã dùng |
| Từ chối gợi ý | Truy được người duyệt, thời gian, lý do và phiên bản |

[Tám kịch bản demo](docs/16-demo-scenarios.md) dùng dữ liệu giả lập được gắn nhãn. [Kế hoạch đánh giá](docs/15-testing-and-evaluation.md) so sánh A: LLM Only, B: +RAG, C: +Rule Engine, D: +Human-in-the-loop trên cùng bộ kiểm thử. Chỉ có phương pháp và bảng trống, **chưa có kết quả**. Các cấu hình bỏ lớp an toàn chỉ dùng trong đánh giá cách ly, không phát hướng dẫn nguy hiểm cho người dùng.

## Lộ trình

1. **Phase 1 – Project Proposal:** hồ sơ hiện tại.
2. **Phase 2 – Team Review:** thu góp ý và phản biện.
3. **Phase 3 – Scope & Requirements:** thống nhất MVP và tiêu chí nghiệm thu.
4. **Phase 4 – Architecture & Technology Decision:** chốt công nghệ, nguồn và quy tắc.
5. **Phase 5 – Task Assignment:** chỉ bắt đầu sau khi nhóm thống nhất; chưa phân công.
6. **Phase 6 – Implementation:** chỉ sau quyết định phạm vi/công nghệ và phân công.
7. **Phase 7 – Responsible AI Testing & Evaluation:** chạy thực nghiệm và thu bằng chứng.
8. **Phase 8 – Documentation & Presentation:** tổng hợp kết quả thật, giới hạn và bài trình bày.

[Điều kiện chuyển giai đoạn](docs/18-project-roadmap.md).

## Tài liệu chi tiết

| Đọc hiểu đề tài | Thiết kế giải pháp | Kiểm chứng và thống nhất |
|---|---|---|
| [01. Tổng quan](docs/01-project-overview.md) | [06. Kiến trúc hệ thống](docs/06-system-architecture.md) | [14. Đánh giá rủi ro](docs/14-ai-risk-assessment.md) |
| [02. Bài toán](docs/02-problem-statement.md) | [07. Kiến trúc AI](docs/07-ai-architecture.md) | [15. Kiểm thử, đánh giá](docs/15-testing-and-evaluation.md) |
| [03. Phạm vi](docs/03-project-scope.md) | [08. RAG](docs/08-rag-design.md) | [16. Demo](docs/16-demo-scenarios.md) |
| [04. Chức năng](docs/04-functional-requirements.md) | [09. Rule Engine](docs/09-rule-engine.md) | [17. Công nghệ](docs/17-technology-proposal.md) |
| [05. Use case](docs/05-use-cases.md) | [10. Con người kiểm duyệt](docs/10-human-in-the-loop.md) | [18. Lộ trình](docs/18-project-roadmap.md) |
| [Hướng dẫn góp ý](CONTRIBUTING.md) | [11. Responsible AI](docs/11-responsible-ai.md) | [19. Thảo luận, quyết định](docs/19-team-discussion.md) |
| [Lịch sử thay đổi](CHANGELOG.md) | [12. UI/UX](docs/12-ui-ux-design.md), [13. Dữ liệu](docs/13-database-design.md) | [20. Nguồn tham khảo](docs/20-references.md) |

## Cùng thảo luận

Các điểm mở gồm: thời gian học phần, tiêu chí giảng viên, nguồn RAG được phép dùng, quy tắc và người duyệt có thẩm quyền, nhà cung cấp/model/API, ngân sách, embedding, dữ liệu kiểm thử, thời hạn lưu dữ liệu và mức cần thiết của kết nối nhu cầu.

Đọc [bảng quyết định Pending Discussion](docs/19-team-discussion.md), tạo Issue từ mẫu đề xuất/góp ý/rủi ro hoặc gửi Pull Request tài liệu theo [CONTRIBUTING](CONTRIBUTING.md). Không điền tên hay giao việc thay thành viên; không đưa dữ liệu cá nhân, khóa API hoặc tài liệu nội bộ chưa được phép vào repository.

[Biên bản kiểm tra tài liệu và asset](docs/validation-report.md) ghi phạm vi đã kiểm và những phần cần xác minh khi triển khai.
