# 20. Tài liệu tham khảo và quản lý xuất xứ

[Về README](../README.md) · **Draft – Pending Discussion**

Các nguồn dưới đây có thật, là trang chính thức được mở đối chiếu khi soạn hồ sơ ngày **2026-12-11**. Liên kết có thể thay đổi/redirect; cần xác minh lại khi triển khai. Đọc được nguồn không đồng nghĩa có quyền sao chép toàn bộ vào RAG. Đây là danh mục tham khảo, **chưa phải kho tri thức đã nạp và duyệt**.

| ID | Nguồn / tổ chức | Dùng cho nội dung nào | Giới hạn |
|---|---|---|---|
| REF-01 | [Responsible AI Principles and Approach – Microsoft](https://www.microsoft.com/en-us/ai/principles-and-approach) | Sáu nguyên tắc khung cho [11](11-responsible-ai.md) | Không phải rubric chính thức của học phần hoặc chứng nhận dự án |
| REF-02 | [Structured model outputs – OpenAI](https://developers.openai.com/api/docs/guides/structured-outputs) | Đầu ra theo schema, vẫn cần xử lý refusal/lỗi và luật nghiệp vụ | Kiểm khả năng model/schema lúc chọn; không bảo đảm nội dung đúng |
| REF-03 | [Images and vision – OpenAI](https://developers.openai.com/api/docs/guides/images-vision) | Khả năng nhận đầu vào ảnh và giới hạn | Không suy ra chứng nhận vật tư an toàn |
| REF-04 | [Structured outputs – Google Gemini API](https://ai.google.dev/gemini-api/docs/structured-output) | JSON Schema/Pydantic, lựa chọn structured output | Model/API thay đổi; xác minh lại, không chốt phiên bản trong đề xuất |
| REF-05 | [Retrieval – LangChain](https://docs.langchain.com/oss/python/langchain/retrieval) | Khái niệm tìm tài liệu và đưa ngữ cảnh | Điều hướng trang có thể redirect; không bắt buộc dùng kiến trúc agent trên trang |
| REF-06 | [Python Client – Chroma](https://docs.trychroma.com/reference/python/client) | PersistentClient lưu local phục vụ phát triển/kiểm thử | Không dùng hướng dẫn cloud/server cho đề tài |
| REF-07 | [FastAPI – tài liệu chính thức](https://fastapi.tiangolo.com/) | Đề xuất API Python và định hướng validation | Chưa xác nhận toàn bộ phiên bản stack tương thích |
| REF-08 | [How to Meet WCAG – W3C WAI](https://www.w3.org/WAI/WCAG22/quickref/) | Mục tiêu tương phản, bàn phím, nhãn và responsive | Cần kiểm ứng dụng thực tế; mockup không chứng minh đạt WCAG |
| REF-09 | [Used Lithium-Ion Batteries – US EPA](https://www.epa.gov/recycle/used-lithium-ion-batteries) | Tham khảo rủi ro pin và nguyên tắc không bỏ pin vào rác/tái chế thông thường | Nguồn Hoa Kỳ, không là quy định trường/Việt Nam; R01 là chính sách chặn đề xuất, xử lý cụ thể cần chuyên môn địa phương |
| REF-10 | [OpenAI API pricing](https://platform.openai.com/pricing/) | Nơi đối chiếu giá khi chốt model/ngân sách | Không chép giá hiện hành thành cam kết dài hạn; chưa tính chi phí |
| REF-11 | [Gemini Developer API pricing](https://ai.google.dev/gemini-api/docs/pricing/) | Nơi đối chiếu giá/gói khi chốt | Không mặc định miễn phí, quota hoặc chính sách dữ liệu giống mọi gói |
| REF-12 | [Lewis và cộng sự (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | Nền tảng học thuật kết hợp truy xuất với sinh ngôn ngữ; NeurIPS 2020, arXiv:2005.11401 | Không tái hiện training hoặc áp dụng kết quả bài báo như kết quả của đề tài |

## Nguồn dữ liệu cần thu thập cho MVP

Xin danh mục kiểm kê từ đơn vị quản lý tài sản. Cán bộ lớp và giảng viên cung cấp nhu cầu thực tế hoặc thông tin vật tư ban đầu. Cán bộ quản lý xác nhận tình trạng, nơi lưu và quyền sử dụng hồ sơ. Chỉ dùng dữ liệu được phép hoặc bộ giả lập có nhãn demo. Các tài liệu kỹ thuật về RAG bên trên phục vụ phần mở rộng.

## Những nguồn chưa có

Chưa có văn bản trường về phân loại/xử lý vật tư, thẩm quyền bàn giao/kiểm duyệt, dữ liệu kho/nhu cầu thực tế, thống kê rác thải, ảnh tham chiếu UI đính kèm, rubric giảng viên và hướng dẫn carton độc lập được duyệt. Không gắn tên trường, số văn bản, điều khoản hay số liệu cho những nội dung này.

[DEMO-KB-001](assets/diagrams/demo-kb-001.md) là mẫu do hồ sơ tạo ra để minh họa citation, không phải nguồn tham khảo bên ngoài, không chứng minh chất lượng gợi ý. Mockup/hình AI không phải bằng chứng vật tư thực tế. Các con số đề xuất về dataset là kế hoạch của nhóm cần thảo luận, không là kết quả từ nguồn công bố.

## Mẫu đăng ký nguồn cho RAG

| Trường | Giá trị chưa điền |
|---|---|
| Tên / tác giả hoặc tổ chức / URL hoặc file | — |
| Phiên bản / ngày ban hành / ngày truy cập / checksum | — |
| Quyền sử dụng / giới hạn sao chép / phạm vi truy cập | — |
| Đoạn liên quan / trang / điều kiện áp dụng | — |
| Thật hay demo / có chứa dữ liệu cá nhân không | — |
| Tình trạng xác minh / vai trò xác nhận | Pending Discussion |
| Ngày cần rà soát lại / nguồn thay thế | — |

Chỉ nạp nguồn sau kiểm quyền dùng và duyệt nội dung. Nếu nguồn mâu thuẫn hoặc hết hiệu lực, không tự chọn đoạn thuận lợi để gợi ý; chuyển người phụ trách và lưu lịch sử thay đổi. Xem [08 – RAG](08-rag-design.md).
