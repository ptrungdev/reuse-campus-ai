# 17. Đề xuất công nghệ và vận hành local

[Về README](../README.md) · **Draft – Pending Discussion**

Tất cả công nghệ là lựa chọn để nhóm thảo luận. Chưa khóa phiên bản, benchmark, nhà cung cấp hoặc chi phí; cần kiểm tương thích lúc Phase 4. Chọn cách ít thành phần, dễ demo, phù hợp năng lực nhóm.

| Lớp | Công nghệ | Lý do / cách dùng dự kiến |
|---|---|---|
| Giao diện | React + TypeScript + Vite | Dashboard nhiều màn hình, kiểu dữ liệu rõ, dev server local |
| UI | Tailwind CSS + shadcn/ui + Lucide Icons | Dùng component thống nhất, kiểm accessibility lại khi tùy chỉnh |
| Biểu đồ | Recharts | Chỉ thêm khi F15/F16 cần biểu đồ; luôn có số liệu/bảng đi kèm |
| Backend | Python 3 + FastAPI + Uvicorn | Một ứng dụng API modular; phù hợp thư viện AI Python |
| Schema / dữ liệu | Pydantic + SQLAlchemy | Validate input/output, ORM và transaction SQLite |
| AI | Gemini API hoặc OpenAI API | Đa phương thức và structured output theo model được chọn; không tự train |
| RAG | LangChain | Nối loader/splitter/embedding/retriever, không cần hệ agent |
| Vector | ChromaDB PersistentClient local | Lưu index trên máy; không Chroma Cloud/server riêng |
| Embedding | API hoặc model local hỗ trợ tiếng Việt | Chốt sau thử retrieval, chi phí, quyền dữ liệu và phần cứng |
| Lưu trữ | SQLite + Local File Storage | Không cần máy chủ database; kiểm quyền file và sao lưu local |
| Quy tắc | Điều kiện Python + cấu hình JSON hoặc YAML | Rõ ràng, test được, không eval mã từ cấu hình; nếu YAML dùng parser an toàn |
| Kiểm thử | Pytest + FastAPI TestClient | Unit rules/schema, integration permissions/state/audit; AI evaluation tách riêng |
| Quản lý môi trường | Python venv + requirements.txt; npm | Tạo khi triển khai; pin thư viện sau xác nhận tương thích |

Các khả năng công nghệ dựa trên tài liệu chính thức: [FastAPI](https://fastapi.tiangolo.com/), [Chroma client](https://docs.trychroma.com/reference/python/client), [LangChain retrieval](https://docs.langchain.com/oss/python/langchain/retrieval), [OpenAI structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs), [Gemini structured outputs](https://ai.google.dev/gemini-api/docs/structured-output). Đây không phải xác nhận toàn bộ stack đã tích hợp thành công.

## So sánh nhà cung cấp cần làm

| Tiêu chí | Gemini | OpenAI | Cách quyết định |
|---|---|---|---|
| Ảnh, tiếng Việt, schema của model chọn | Chưa thử | Chưa thử | Dùng cùng pilot dev, cùng rubric |
| Chất lượng gợi ý/citation, refusal | Chưa đo | Chưa đo | Đọc nguồn, kiểm lỗi và guardrails |
| Thời gian, quota, truy cập tài khoản | Chưa xác nhận | Chưa xác nhận | Kiểm tài khoản và lượt gọi thực tế |
| Chính sách dữ liệu | Cần đọc theo gói/API tại thời điểm chọn | Cần đọc theo endpoint/cấu hình tại thời điểm chọn | Không mặc định miễn phí hoặc không lưu dữ liệu |
| Chi phí | Chưa tính | Chưa tính | Model, ảnh, token, embedding, retry và ngân sách |

Không chọn dựa vào tên model hoặc gói miễn phí được nhớ từ trước. Không cần hỗ trợ hai provider đầy đủ trong MVP; thiết kế adapter nhỏ chỉ để tránh phụ thuộc sâu và thay mock trong kiểm thử. D-03/D-04 là Pending Discussion.

## Ước tính chi phí mà không bịa giá

Đề xuất công thức cho một lượt: chi phí phân tích ảnh/văn bản + chi phí tạo gợi ý (gồm context RAG) + embedding truy vấn; cộng embedding kho tri thức một lần/phiên bản và retry/lượt lặp đánh giá. Nếu nhà cung cấp tính ảnh theo token/độ phân giải, áp dụng đúng công thức của model; không đếm ảnh như văn bản miễn phí.

| Biến cần điền sau pilot | Giá trị |
|---|---|
| Provider/model, ngày và trang giá đã xác minh | — |
| Token input/output mỗi bước; số ảnh/kích thước | — |
| Giá input/output/embedding và đơn vị tính | — |
| Số lượt demo + test × số lần lặp, tỷ lệ retry | — |
| Chi phí dự kiến/tối đa, tiền tệ và ngân sách được nhóm duyệt | Pending Discussion |

Không có giá hay ngân sách giả định trong tài liệu. Xem [OpenAI API pricing](https://platform.openai.com/pricing/) và [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing/) khi chốt; xác minh lại vì giá có thể đổi. Backend cần giới hạn lượt, token, thời gian, retry và báo dừng khi hết ngân sách; không gửi khóa về trình duyệt.

## Quy ước chạy sau khi có ứng dụng

Frontend dự kiến chạy `npm run dev` tại `http://localhost:5173`; backend dự kiến dùng Uvicorn tại `http://localhost:8000`, Python venv và `requirements.txt`. Entry module/lệnh đầy đủ **chưa tồn tại**, chỉ viết hướng dẫn thực thi khi Phase 6 có code. SQLite/Chroma/file lưu trong `data/`/`storage/` bị Git bỏ qua; cấu hình mẫu ở [../.env.example](../.env.example). Không tạo requirements/package rỗng để giả lập ứng dụng đã chạy.

CORS chỉ cho origin dev được chốt; backend kiểm quyền, bind loopback cho demo local, không tự công khai máy ra mạng. Localhost vẫn cần Internet với LLM API hoặc embedding API. Model embedding local cần tải trọng số lần đầu và máy đủ tài nguyên; chạy LLM offline hoàn toàn không thuộc phạm vi đề xuất này.

**Không sử dụng:** Docker, Docker Compose, Kubernetes, microservices, Redis, Kafka, RabbitMQ, cloud infrastructure hoặc pipeline triển khai phức tạp. Không cần hosting/publish để hoàn thành đồ án local.
