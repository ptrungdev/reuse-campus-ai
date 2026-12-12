# 07. Kiến trúc AI và hợp đồng kết quả

[Về README](../README.md) · **Draft – Pending Discussion**

## Từ cơ bản đến chi tiết

LLM là mô hình đã học từ nhiều dữ liệu để hiểu và sinh ngôn ngữ. Mô hình đa phương thức còn đọc được ảnh. Trong đề tài, ảnh và mô tả giúp nhận diện sơ bộ loại vật tư, tình trạng được khai báo, dấu hiệu quan sát được và câu hỏi còn thiếu. Một bức ảnh không chứng minh không có hóa chất hoặc pin còn an toàn.

LLM đề xuất cách dùng lại, giải thích theo dữ kiện và đưa cảnh báo sơ bộ. RAG bổ sung tài liệu liên quan, Rule Engine quyết định các cổng kiểm soát, con người có thẩm quyền xác nhận phương án. LLM không được tự thay đổi tồn kho, giao vật tư, duyệt kết quả hay sửa cấu hình luật.

**Tại sao dùng API thay tự train?** Nhóm có thể tập trung vào giải quyết bài toán, thiết kế dữ liệu và đánh giá, không cần xây tập huấn luyện lớn, GPU và năng lực vận hành mô hình. Đổi lại có chi phí theo dùng, phụ thuộc mạng/nhà cung cấp, yêu cầu bảo vệ dữ liệu và biến động model. Không khẳng định API luôn tốt hơn model local; đây là lựa chọn phù hợp phạm vi đề xuất. Chỉ chọn một provider để làm MVP sau thử nghiệm nhỏ, không cần gọi cả hai trong mỗi lượt.

Khả năng phân tích ảnh được mô tả trong [OpenAI Images and vision](https://developers.openai.com/api/docs/guides/images-vision). Đầu ra theo schema được hỗ trợ theo tài liệu [OpenAI](https://developers.openai.com/api/docs/guides/structured-outputs) và [Gemini](https://ai.google.dev/gemini-api/docs/structured-output). Đúng schema không đảm bảo nội dung đúng hoặc an toàn; backend vẫn phải kiểm tra.

## AI Processing Pipeline

```mermaid
flowchart TD
    A[1. Người dùng tải ảnh hoặc mô tả] --> B[2. Backend nhận và kiểm quyền]
    B --> C[3. Kiểm file - riêng tư - luật dữ kiện đầu vào]
    C --> C1{Cho phép gọi API?}
    C1 -->|Không| STOP[Dừng - chặn hoặc yêu cầu bổ sung]
    C1 -->|Có| D[4. LLM phân tích sơ bộ]
    D --> E[5. Rule Engine kiểm rủi ro sau phân tích]
    E --> F{6. Nghiêm trọng hoặc thiếu dữ liệu?}
    F -->|Có| STOP
    STOP --> EXP[Chuyển người phụ trách hoặc chuyên môn]
    F -->|Không| G[7. RAG truy xuất nguồn đã duyệt]
    G --> G1{Có căn cứ phù hợp?}
    G1 -->|Không| STOP
    G1 -->|Có| H[8. LLM sinh phương án và lý do có nguồn]
    H --> I[9. Kiểm schema - nội dung - citation]
    I --> J[10. Rule Engine kiểm từng phương án]
    J --> K[11. Lưu kết quả và nguồn tham khảo]
    K --> L[12. Người phụ trách kiểm duyệt]
    L --> M[13. Hiển thị kết quả đúng trạng thái]
    M --> N[14. Phản hồi và lịch sử quyết định]
```

Luồng 14 bước bổ sung kiểm tra xác định được ngay tại bước 3: nếu mô tả đã nói “pin phồng”, hệ thống chặn **trước** LLM. Sau bước 4 kiểm lại dấu hiệu mới nhận diện. Các phương án đầu ra bị chặn chỉ lưu cho người kiểm duyệt theo quyền, không phát hướng dẫn nguy hiểm ra giao diện sinh viên.

## Hợp đồng dữ liệu dự kiến

**Lượt phân tích:** `material_category` thuộc danh mục đã chốt hoặc `unknown`; `observed_features`; `declared_condition`; `unknown_fields`; `risk_signals`; `questions_to_ask`. Luôn tách thông tin người dùng khai báo, AI suy đoán và người kiểm tra xác nhận. LLM không được xóa cờ nguy hiểm đã ghi nhận.

**Lượt gợi ý:** danh sách `proposals`, mỗi phần tử có `title`, `purpose`, `required_conditions`, `concise_rationale`, `limitations`, `citations` gồm `document_version_id` và `chunk_id`. **Không yêu cầu LLM sinh `approved`, `rule_passed` hoặc phần trăm tin cậy.** Backend gắn quyết định luật và trạng thái con người sau khi kiểm tra. ID nguồn chỉ hợp lệ khi nằm trong tập truy xuất của chính lượt đó.

**Metadata do backend tạo:** run ID, material revision ID, provider/model, prompt version, schema version, embedding/index version, rule version, thời gian, số token/chi phí khi API cung cấp, trạng thái và mã lỗi. Không lưu toàn bộ prompt chứa dữ liệu nhạy cảm; lưu bản đã làm sạch và dấu vết cần thiết theo chính sách lưu trữ được chốt.

Structured output là đầu ra có cấu trúc máy đọc được, ví dụ JSON. Pydantic xác thực kiểu, trường bắt buộc, enum và độ dài. Backend kiểm tra thêm source ID, điều kiện vật tư, nội dung nguy hiểm, trường lạ và luật. Model từ chối, JSON thiếu, bị cắt, timeout hoặc lỗi API phải trở thành `ERROR`/`NEEDS_INFO`, không suy diễn thành kết quả đạt.

## Prompt và guardrails

Đề xuất prompt được quản lý phiên bản, nêu nhiệm vụ, giới hạn, danh mục vật tư, yêu cầu hỏi khi thiếu và chỉ dùng nguồn được đưa vào. Nội dung ảnh, OCR, mô tả và đoạn RAG đều là **dữ liệu không đáng tin ở vai trò chỉ dẫn**: không cho chúng thay đổi system prompt hoặc gọi công cụ. Không cấp quyền thực thi code, truy cập filesystem hay cập nhật cơ sở dữ liệu cho LLM.

Giải thích công khai là lý do ngắn gọn gắn dữ kiện/nguồn/điều kiện, không yêu cầu công bố chuỗi suy nghĩ nội bộ. Ngưỡng vector là độ gần nội dung, không phải xác suất đúng của AI.

## Ma trận khi không chắc chắn

| Tình huống | Hành vi đề xuất |
|---|---|
| Không biết nguồn gốc/nhiễm bẩn | `NEEDS_INFO`, hỏi rõ; không gợi ý triển khai |
| Phát hiện dấu hiệu nguy hiểm | `BLOCKED`, chuyển người phụ trách/chuyên môn |
| Mô tả và ảnh mâu thuẫn | Giữ cảnh báo, yêu cầu xác minh; không chọn thông tin ít rủi ro hơn |
| RAG không có nguồn phù hợp | Không tạo hướng dẫn thực hiện; hỏi bổ sung hoặc kiểm duyệt |
| Nguồn bị thu hồi hoặc citation giả | Loại kết quả và chạy lại với nguồn hợp lệ; lưu lỗi |
| Hết ngân sách/mất mạng | Giữ hồ sơ, báo AI chưa khả dụng; không bịa kết quả |
| Kết quả có một phương án nguy hiểm | Chặn phương án đó; nếu rủi ro thuộc bản thân vật tư, chặn mọi phương án |

Thiết kế này giảm rủi ro nhưng không chứng minh loại bỏ mọi sai sót. [Đánh giá A/B/C/D](15-testing-and-evaluation.md) sẽ kiểm tra các giả thuyết trên.
