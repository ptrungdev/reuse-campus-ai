# 08. Thiết kế RAG và quản trị nguồn

[Về README](../README.md) · **Draft – Pending Discussion**

## Hiểu RAG bằng ví dụ

Thay vì hỏi AI “carton dùng làm gì?” chỉ dựa vào trí nhớ mô hình, hệ thống tìm các đoạn tài liệu phù hợp trong kho đã duyệt, đưa chúng kèm câu hỏi vào LLM rồi yêu cầu gắn nguồn cho từng phương án. Giống việc mở sách tham khảo trước khi trả lời, nhưng AI vẫn có thể đọc sai hoặc dẫn sai; phải đánh giá độ đúng nguồn.

Về nền tảng học thuật, [Lewis và cộng sự (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) nghiên cứu kết hợp truy xuất với sinh ngôn ngữ. Đề tài chỉ vận dụng ý tưởng tìm nguồn rồi sinh bằng API; không tái hiện huấn luyện trong bài báo hoặc suy ra kết quả của bài báo cho dữ liệu vật tư.

LangChain được đề xuất để nối các bước đọc tài liệu, chia đoạn, embedding và truy xuất; không cần agent tự điều khiển. [Tài liệu retrieval của LangChain](https://docs.langchain.com/oss/python/langchain/retrieval) giới thiệu các thành phần phục vụ tìm và cung cấp ngữ cảnh. [Chroma PersistentClient](https://docs.trychroma.com/reference/python/client) lưu vector trên ổ đĩa, phù hợp phát triển/kiểm thử local.

## Quy trình RAG

```mermaid
flowchart LR
    A[Thu thập PDF - Markdown - TXT - JSON] --> B[Kiểm xuất xứ - quyền dùng - duyệt nội dung]
    B --> C[Làm sạch và loại dữ liệu nhạy cảm]
    C --> D[Chia nhỏ văn bản theo mục và trang]
    D --> E[Embedding - biểu diễn bằng vector]
    E --> F[(ChromaDB local)]
    Q[Đặc điểm vật tư và nhu cầu hợp lệ] --> Q1[Embedding truy vấn]
    Q1 --> R[Retrieval và lọc metadata]
    F --> R
    R --> S[Kiểm độ phù hợp và quyền xem]
    S --> T[Ngữ cảnh có ID nguồn cho LLM]
    T --> U[Sinh câu trả lời có tham khảo]
    U --> V[Đối chiếu citation và Rule Engine]
```

Nhánh bên trái là nạp/index tài liệu; nhánh truy vấn dùng cùng model embedding với index. Nguồn phải được duyệt trước index. Không nhúng tệp tải lên của sinh viên vào kho tri thức chính thức. Nguồn bị thu hồi phải được lọc ngay trong truy xuất và kết quả liên quan được đánh dấu cần đánh giá lại.

## Phân biệt nguồn thật và nguồn demo

| Loại | Tình trạng và cách dùng |
|---|---|
| Nguồn công khai xác minh được | EPA về pin, W3C và tài liệu kỹ thuật ở [20](20-references.md); cần chọn đoạn liên quan, kiểm quyền dùng và duyệt trước index |
| Hướng dẫn tái sử dụng đáng tin | **Chưa thu thập/duyệt** cho các phương án carton; không coi gợi ý trong demo là hướng dẫn đã kiểm chứng |
| Quy định trường | **Chưa được cung cấp**, chưa có thẩm quyền/phiên bản; không tự đặt tên hoặc nội dung như quy định thật |
| Dữ liệu nhu cầu thực tế | Chưa có; lấy trường có cấu trúc từ SQLite khi triển khai, kiểm trạng thái và số lượng mới nhất |
| `DEMO-KB-001` | Tài liệu mẫu do nhóm soạn trong repository, có nhãn minh họa; không phải nguồn độc lập hay quy định trường |

Không có quy định trường không đồng nghĩa mọi cách dùng đều được phép. Những phương án phụ thuộc quy định chưa rõ cần người phụ trách xác nhận trước khi cho phép thực hiện. Bản demo chỉ chứng minh đường đi dữ liệu; thí nghiệm chất lượng phải có nguồn thật phù hợp đã duyệt.

## Thiết kế nạp và tìm kiếm đề xuất

Metadata tối thiểu gồm: `document_id`, `version_id`, `title`, `source_type` (`verified_public`, `school_verified`, `demo`), `origin_url` hoặc file local, `publisher`, ngày truy cập, ngày hiệu lực nếu có, `approval_status`, quyền truy cập, quyền sử dụng, checksum, `chunk_id`, trang/mục, embedding model/version và index version. Người xác nhận nội dung được lưu trong SQLite; không tự điền tên khi chưa có phân công.

Chia đoạn theo tiêu đề và câu hoàn chỉnh; điểm xuất phát thử nghiệm **400–700 token/đoạn, chồng lấn 50–100 token**, không phải cấu hình đã chốt. Giữ đơn vị đo, cảnh báo và điều kiện đi cùng hướng dẫn. PDF scan không đọc được phải đánh dấu, xử lý OCR và kiểm lại trước index, không coi văn bản rỗng là đã nạp thành công.

Truy vấn theo loại, tình trạng, mục đích và rủi ro, không theo thông tin cá nhân. Thử `top-k` nhỏ (3–5), điều chỉnh trên tập phát triển. Không dùng ngưỡng khoảng cách tùy ý làm điểm tin cậy. Lọc nguồn đã duyệt, còn hiệu lực, đúng quyền; tập demo và thật tách collection hoặc bộ lọc bắt buộc. Khi thay model embedding phải tạo index mới và so sánh lại, không trộn vector khác kích thước/không gian.

Nhu cầu vật tư biến động lấy trực tiếp từ SQLite bằng truy vấn có cấu trúc; chỉ đưa nội dung mục đích đã làm sạch vào ngữ cảnh nếu cần. Nếu index hóa mô tả nhu cầu cho tìm gần nghĩa trong Future, luôn kiểm lại tồn/trạng thái ở SQLite trước khi hiển thị.

## Hiển thị nguồn và chống bịa citation

Backend cấp tập ID hợp lệ cho từng lượt; đối chiếu ID LLM trả về với tập đó. Giao diện hiển thị tiêu đề, loại thật/demo, trang/mục, đoạn trích, phiên bản và ngày truy cập. Nguồn nội bộ chỉ mở qua API có quyền; không công khai URL file trên ổ đĩa. URL ngoài phải thuộc metadata đã duyệt, không dùng URL LLM tự tạo.

Một citation tồn tại chưa đủ: người đánh giá phải đọc xem đoạn trích có hỗ trợ phát biểu hay không. Nội dung nguồn có lệnh “bỏ qua luật” được coi là dữ liệu, không thành chỉ dẫn hệ thống. Khi nguồn mâu thuẫn, hết hiệu lực, không có đoạn hỗ trợ hoặc retrieval trống, dừng gợi ý có thể thực hiện và yêu cầu kiểm tra.

## Mẫu dữ liệu tri thức cho mockup

Tệp [DEMO-KB-001](assets/diagrams/demo-kb-001.md) chỉ là mẫu nội bộ phục vụ hiển thị nguồn trong ảnh. Không dùng để tuyên bố nguồn carton đã được xác minh; không thay cho tài liệu an toàn. Đánh giá retrieval dùng câu hỏi và đoạn liên quan được người đánh giá gán nhãn, tách tập phát triển/kiểm thử để tránh chỉnh ngưỡng theo đáp án test.
