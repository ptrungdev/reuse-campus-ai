# 06. Kiến trúc hệ thống

[Về README](../README.md) · **Draft – Pending Discussion**

## Modular Monolith là gì?

Đề xuất một ứng dụng FastAPI duy nhất. Bên trong có module quản lý vật tư, AI, RAG, quy tắc và kiểm duyệt; chúng gọi nhau qua hàm/dịch vụ nội bộ, không qua hàng đợi hay các server nghiệp vụ riêng. Cách này giữ ranh giới trách nhiệm nhưng dễ chạy local và gỡ lỗi cho đồ án.

```mermaid
flowchart TB
    U[Sinh viên - người phụ trách - quản trị viên] --> FE[Frontend Application - React]
    FE --> API[FastAPI Backend - xác thực và phân quyền]
    subgraph MONO[Một Backend Application trên localhost]
        API --> MM[Material Management]
        API --> HR[Human Review Service]
        API --> KM[Knowledge Management]
        API --> RM[Responsible AI Monitoring]
        MM --> AI[AI Recommendation Service]
        AI --> RAG[RAG Service - LangChain]
        AI --> RE[Rule Engine - Python]
        AI --> HR
        MM --> AL[Audit Log]
        HR --> AL
        KM --> AL
        RE --> AL
    end
    MM --> DB[(SQLite Database)]
    HR --> DB
    AL --> DB
    RM --> DB
    KM --> DB
    RAG --> CV[(ChromaDB Vector Store local)]
    KM --> CV
    MM --> LF[Local File Storage]
    KM --> LF
    AI --> LLM[LLM API bên ngoài]
    RAG --> EMB[Embedding API hoặc model local]
```

Frontend gọi API backend; khóa mô hình chỉ ở backend. SQLite lưu nghiệp vụ và audit, ChromaDB lưu vector và metadata tìm kiếm, file local giữ ảnh/tài liệu theo quyền. Hai kho có ID tham chiếu, không cần một cơ sở dữ liệu phân tán. API mô hình/embedding là ranh giới dữ liệu ra ngoài máy; local embedding chỉ tránh gửi văn bản lúc embedding, không biến LLM API thành offline.

## Trách nhiệm và phụ thuộc

| Thành phần | Chịu trách nhiệm | Không được làm |
|---|---|---|
| Material Management | Hồ sơ/phiên bản/tồn/trạng thái vật tư | Tự phê duyệt kết quả AI |
| AI Recommendation | Điều phối pipeline, timeout, schema, lưu lượt chạy | Ghi đè luật hoặc tự sửa nguồn |
| RAG Service | Truy xuất nguồn đã duyệt, lọc quyền và phiên bản | Dùng mọi file do người dùng gửi làm nguồn tin cậy |
| Rule Engine | Kiểm điều kiện tất định, unknown, quyết định chặn | Phụ thuộc kết luận “an toàn” của LLM |
| Human Review | Kiểm quyền, phiên bản và quyết định có lý do | Phê duyệt phương án đang BLOCK |
| Knowledge Management | Xuất xứ, quyền dùng, phiên bản, vô hiệu hóa | Xuất bản nguồn chưa được xác nhận |
| RAI Monitoring | Tổng hợp số đo và bằng chứng | Tạo điểm chất lượng không có dữ liệu |
| Audit Log | Thêm sự kiện truy vết trong cùng giao dịch nghiệp vụ | Lưu khóa, prompt thô có PII hoặc cho UI sửa sự kiện |

## Sequence Diagram: luồng có thể tiếp tục

```mermaid
sequenceDiagram
    actor SV as Sinh viên
    participant FE as Frontend
    participant API as FastAPI
    participant RULE as Rule Engine
    participant LLM as LLM API
    participant RAG as RAG Service
    participant DB as SQLite và Audit
    actor GV as Người phụ trách
    SV->>FE: Gửi ảnh hoặc mô tả
    FE->>API: Tạo phiên bản hồ sơ
    API->>API: Kiểm quyền, file, riêng tư
    API->>RULE: Kiểm đầu vào đã làm sạch
    RULE-->>API: Quyết định và thông tin thiếu
    alt Bị chặn hoặc cần bổ sung
        API->>DB: Lưu trạng thái và mã luật
        API-->>FE: Cảnh báo hoặc yêu cầu bổ sung
    else Có thể phân tích
        API->>LLM: Dữ liệu tối thiểu - phân tích sơ bộ
        LLM-->>API: Dữ kiện dự kiến và unknown
        API->>RULE: Kiểm sau phân tích
        alt Đủ điều kiện sinh gợi ý
            API->>RAG: Truy xuất theo vật tư và nhu cầu
            RAG-->>API: Các đoạn nguồn được duyệt
            API->>LLM: Sinh phương án trong ngữ cảnh
            LLM-->>API: Kết quả có cấu trúc
            API->>API: Kiểm schema và citation
            API->>RULE: Kiểm từng phương án đầu ra
            API->>DB: Lưu phiên bản, nguồn, luật và audit
            API-->>FE: Bản nháp và trạng thái
            GV->>API: Duyệt hoặc từ chối kèm lý do
            API->>API: Kiểm quyền, luật và phiên bản hiện tại
            API->>DB: Lưu quyết định và audit cùng giao dịch
            API-->>FE: Quyết định con người
        else Rủi ro hoặc thiếu căn cứ
            API->>DB: Lưu BLOCK hoặc NEEDS_INFO
            API-->>FE: Dừng và chuyển người phụ trách
        end
    end
```

Sơ đồ phân biệt hai lần gọi LLM. Khi RAG không có căn cứ, backend dừng hoặc chỉ hỏi bổ sung theo [07](07-ai-architecture.md); không tự fallback sang gợi ý được phép. Lỗi API có nhánh lỗi riêng trong thiết kế trạng thái, không coi như kết quả thành công.

## Data Flow Diagram: dữ liệu đi đâu?

```mermaid
flowchart LR
    E1[Người gửi vật tư] -->|Ảnh và mô tả| P1[Tiếp nhận và kiểm riêng tư]
    P1 -->|File local có quyền truy cập| D1[(Kho file)]
    P1 -->|Dữ liệu đã làm sạch| P2[Điều phối AI và quy tắc]
    P2 -->|Nội dung tối thiểu| E2[LLM API]
    E2 -->|Phân tích và bản nháp| P2
    D2[(Nguồn đã duyệt và vector)] -->|Đoạn nguồn cùng metadata| P2
    P2 -->|Kết quả - nguồn - luật| D3[(SQLite)]
    D3 -->|Hồ sơ theo quyền| P3[Kiểm duyệt]
    E3[Người có thẩm quyền] -->|Quyết định và lý do| P3
    P3 -->|Quyết định có phiên bản| D3
    P2 -->|Sự kiện đã lọc dữ liệu| D4[(Audit trong SQLite)]
    P3 -->|Người - thời gian - lý do| D4
    D3 -->|Trạng thái và lý do được phép xem| E1
```

Đây là DFD khái niệm: D3 và D4 là hai nhóm bảng trong cùng SQLite, không phải hai dịch vụ. Nguồn/vector được nạp bởi quản trị viên, không lấy tự động từ file tải lên. Nếu dùng embedding API, các đoạn nguồn đã làm sạch cũng đi ra nhà cung cấp; phải thông báo và kiểm quyền sử dụng.

## Vận hành local dự kiến

Frontend `localhost:5173`, backend `localhost:8000`, SQLite và ChromaDB PersistentClient lưu trên ổ đĩa; không chạy Chroma server riêng. Backend Uvicorn trong Python venv, npm quản lý frontend. Chưa tạo entrypoint, requirements hoặc package nghiệp vụ tại Phase 1. Khi triển khai cần chốt phiên bản thư viện, đường dẫn và lệnh thực tế trong [17](17-technology-proposal.md).

Đề xuất giới hạn thời gian/chi phí mỗi lượt, retry có giới hạn cho lỗi tạm thời và không lặp yêu cầu vô hạn. Có thể đồng bộ tuần tự hoặc dùng tác vụ trong tiến trình tùy thời gian demo; nếu tác vụ mất khi khởi động lại thì ghi trạng thái gián đoạn và cho chạy lại có ID mới. Không thêm worker/hàng đợi ngoài. Chroma lỗi không ngăn xem nhật ký hoặc quyết định cũ; thiếu index thì dừng gợi ý mới.
