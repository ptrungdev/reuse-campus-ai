# 13. Thiết kế dữ liệu sơ bộ

[Về README](../README.md) · **Draft – Pending Discussion**

SQLite lưu dữ liệu nghiệp vụ; ChromaDB lưu embedding/chunk metadata; ảnh và tài liệu ở file local qua ID có kiểm quyền. Đây là mô hình đề xuất, chưa có migration, bảng thật hoặc dữ liệu người dùng.

```mermaid
erDiagram
    USER ||--o{ MATERIAL : submits
    MATERIAL ||--|{ MATERIAL_REVISION : has
    MATERIAL_REVISION ||--o{ AI_RUN : analyzed_by
    AI_RUN ||--o{ PROPOSAL : generates
    AI_RUN ||--o{ RULE_CHECK : records
    PROPOSAL |o--o{ RULE_CHECK : checked_by
    RULE_VERSION ||--o{ RULE_CHECK : applied_as
    PROPOSAL ||--o{ CITATION : uses
    KNOWLEDGE_VERSION ||--o{ CITATION : supports
    PROPOSAL ||--o{ REVIEW_DECISION : reviewed_as
    USER ||--o{ REVIEW_DECISION : decides
    USER ||--o{ DEMAND : requests
    MATERIAL ||--o{ TRANSFER : allocated_in
    DEMAND ||--o{ TRANSFER : fulfilled_by
    PROPOSAL ||--o{ TRANSFER : authorizes
    USER ||--o{ FEEDBACK : reports
    AI_RUN ||--o{ FEEDBACK : receives
    USER |o--o{ AUDIT_EVENT : performs
    USER {
        string id PK
        string login_name UK
        string password_hash
        string role
        boolean active
    }
    MATERIAL {
        string id PK
        string owner_id FK
        string current_revision_id
        string stock_status
    }
    MATERIAL_REVISION {
        string id PK
        string material_id FK
        int revision_number
        string description_sanitized
        string file_reference
        string declared_condition
        string origin_status
        float quantity
        string unit
        datetime created_at
    }
    AI_RUN {
        string id PK
        string material_revision_id FK
        string provider_model
        string prompt_schema_version
        string embedding_index_version
        string status
        string analysis_sanitized
        datetime created_at
    }
    PROPOSAL {
        string id PK
        string ai_run_id FK
        string title
        string conditions
        string concise_rationale
        string status
    }
    RULE_VERSION {
        string id PK
        string rule_id
        string version
        string config_checksum
        string approval_status
    }
    RULE_CHECK {
        string id PK
        string ai_run_id FK
        string proposal_id FK
        string rule_version_id FK
        string stage
        string decision_reason
        datetime checked_at
    }
    KNOWLEDGE_VERSION {
        string id PK
        string document_id
        string source_type
        string title_origin
        string version_checksum
        string approval_status
        string access_scope
    }
    CITATION {
        string id PK
        string proposal_id FK
        string knowledge_version_id FK
        string chunk_id
        string page_section
        string excerpt_snapshot
    }
    REVIEW_DECISION {
        string id PK
        string proposal_id FK
        string reviewer_id FK
        string reviewer_role_snapshot
        string decision_reason
        datetime decided_at
    }
    DEMAND {
        string id PK
        string requester_id FK
        string purpose
        float quantity
        string unit
        string status
    }
    TRANSFER {
        string id PK
        string material_id FK
        string demand_id FK
        string proposal_id FK
        float quantity
        string handover_evidence
        string reuse_confirmation
    }
    FEEDBACK {
        string id PK
        string reporter_id FK
        string ai_run_id FK
        string issue_sanitized
        string status_resolution
    }
    AUDIT_EVENT {
        string id PK
        string actor_id FK
        string actor_role_snapshot
        string entity_type_id
        string action_reason
        string correlation_id
        datetime occurred_at
    }
```

ERD thể hiện một vật tư có nhiều phiên bản, mỗi phiên bản có nhiều lượt AI, mỗi lượt có nhiều phương án. Citation trỏ phiên bản tài liệu và chunk. Rule check luôn gắn lượt chạy; `proposal_id` có thể rỗng ở bước trước khi có phương án. `DEMAND` và `TRANSFER` chỉ triển khai nếu nhóm giữ F10 (Should Have); chưa cần trong lõi đánh giá AI.

## Ràng buộc và tính nhất quán

ID ổn định dùng liên kết; tổ hợp material ID + revision number là duy nhất. Tồn/số lượng không âm, đơn vị không cộng lẫn, không chuyển vượt tồn. `current_revision_id` phải thuộc cùng vật tư. Ràng buộc foreign key SQLite phải được bật trong triển khai; SQLAlchemy quản lý transaction, không coi ORM tự đảm bảo mọi luật nghiệp vụ.

Mỗi quyết định thuộc một proposal/run/revision cụ thể, không thuộc nhãn vật tư chung. Backend kiểm vai trò, trạng thái luật và phiên bản hiện hành ngay trong giao dịch. Thay dữ kiện hoặc mất hiệu lực nguồn/luật tạo sự kiện và rút/đánh dấu cần đánh giá lại phê duyệt liên quan; không xóa lịch sử để làm sạch báo cáo.

Audit có actor hệ thống hoặc người dùng; `actor_id` được phép rỗng cho tác vụ hệ thống nhưng phải ghi loại actor và correlation ID. API chỉ cho thêm/đọc theo quyền, không sửa/xóa sự kiện. Chủ máy vẫn có thể sửa SQLite, nên không tuyên bố nhật ký bất biến ở cấp hạ tầng.

## File, vector và dữ liệu nhạy cảm

File được lưu bằng tên do backend tạo và tham chiếu ID, không dùng đường dẫn người gửi cung cấp; kiểm quyền khi tải. Không đưa PII vào embedding/metadata hoặc log. Đề xuất dùng bản ảnh đã loại EXIF và đã được người dùng xử lý thông tin riêng tư; ảnh gốc chưa xử lý không lưu dài hạn. Thời gian giữ/xóa, bản nào cần làm bằng chứng và quyền xóa là D-10 Pending Discussion.

ChromaDB chỉ chứa chunk nguồn đã duyệt, embedding và metadata cần tìm. SQLite giữ trạng thái phê duyệt nguồn làm bản ghi chuẩn. Khi index và SQLite lệch trạng thái, phải lọc theo SQLite hoặc dừng truy xuất; không dùng nguồn đã thu hồi. Citation lưu snapshot đoạn dùng ở thời điểm chạy (trong giới hạn quyền sử dụng) để truy vết khi tài liệu thay đổi.

Tách dữ liệu demo và thật bằng cờ `data_mode`/collection và bộ lọc bắt buộc khi triển khai. Không tạo tài khoản có mật khẩu mặc định trong tài liệu; nếu dùng demo, sinh cấu hình local riêng và không commit. [Luồng dữ liệu](06-system-architecture.md), [vòng đời nguồn](08-rag-design.md).
