# ReUse Campus

**Gợi ý tái sử dụng vật tư thừa trong trường học** · Môn Tư duy trí tuệ nhân tạo

Hồ sơ đề xuất MVP · Chưa triển khai ứng dụng · Phân công sẽ thực hiện sau.

## Bài toán

Cán bộ lớp và giảng viên có thể cần bàn ghế, hộp đựng hoặc vật tư sự kiện cho một hoạt động. ReUse Campus giúp họ tìm phương án từ vật tư sẵn có của nhà trường. Cán bộ lớp và giảng viên cung cấp nhu cầu hoặc thông tin ban đầu về vật tư. Cán bộ quản lý xác nhận hồ sơ tài sản, gồm tình trạng, số lượng và nơi lưu. Nhóm chưa có số liệu khảo sát hay danh mục thật được phép sử dụng.

## Luồng MVP

1. Cán bộ được giao quyền ghi nhận và duyệt hồ sơ vật tư vào danh mục.
2. Người dùng nhập nhu cầu thực tế bằng tiếng Việt. LLM trích loại vật tư, mục đích, số lượng, thời gian và điều kiện như kích thước tối thiểu.
3. Backend lọc và xếp hạng **tối đa 3 vật tư cụ thể từ danh mục đã duyệt**. Mỗi kết quả có lý do dựa trên danh mục. Hiện riêng các hồ sơ thiếu số lượng hoặc còn thuộc tính cần xác nhận. Nếu chỉ có một hoặc hai ứng viên đáp ứng đầy đủ, trả đúng số đó.
4. Người dùng chọn một ứng viên và gửi yêu cầu. Cán bộ kiểm tra tình trạng, quyền bàn giao và số lượng còn sẵn rồi chấp nhận, từ chối hoặc yêu cầu bổ sung.
5. Ứng dụng lưu phiên bản danh mục, căn cứ xếp hạng và quyết định của cán bộ.

Ví dụ, lớp cần hai bàn dài ít nhất 120 cm. Lô có hai bàn 140 cm được xếp vào **Phù hợp**. Lô chỉ còn một bàn 120 cm hiện ở **Phù hợp một phần · Thiếu 1 chiếc**. Lô chưa ghi chiều dài hiện ở **Cần xác nhận kích thước**. Chỉ lô đầu tiên được tính vào Top 3.

## Responsible AI và đánh giá

Áp dụng sáu nguyên tắc Microsoft theo [thiết kế Responsible AI](docs/11-responsible-ai.md). Kế hoạch đánh giá gồm Precision@3, ca thiếu kích thước, lỗi chính tả, so sánh giữa đơn vị có nhiều và ít vật tư, kiểm tra riêng tư, giải thích dựa trên danh mục và truy vết người xác nhận trước bàn giao. Các kết quả hiện chưa được đo.

## Công nghệ và phạm vi

Dự kiến chạy local bằng React, FastAPI, SQLite và một LLM API. SQLite là nơi kiểm tra danh mục và tình trạng hiện tại. RAG tra tài liệu, nhận diện ảnh và ghép nhiều vật tư thành một phương án là phần mở rộng.

Xem [mockup tìm vật tư và xác nhận yêu cầu](docs/12-ui-ux-design.md#mockup-giao-diện-mới). Các sơ đồ độc lập trong thư mục assets lưu phương án trước đây.

## Tài liệu

- [Tổng quan](docs/01-project-overview.md) · [Bài toán và khảo sát](docs/02-problem-statement.md) · [Phạm vi MVP](docs/03-project-scope.md) · [Yêu cầu chức năng](docs/04-functional-requirements.md) · [Vai trò](docs/05-use-cases.md)
- [Kiến trúc](docs/06-system-architecture.md) · [LLM và xếp hạng](docs/07-ai-architecture.md) · [Dữ liệu và RAG](docs/08-rag-design.md) · [Quy tắc ghép](docs/09-rule-engine.md) · [Giám sát của con người](docs/10-human-in-the-loop.md)
- [Responsible AI và quyền riêng tư](docs/11-responsible-ai.md) · [Giao diện](docs/12-ui-ux-design.md) · [Thiết kế dữ liệu](docs/13-database-design.md) · [Rủi ro](docs/14-ai-risk-assessment.md) · [Đánh giá](docs/15-testing-and-evaluation.md) · [Demo](docs/16-demo-scenarios.md)
- [Công nghệ](docs/17-technology-proposal.md) · [Lộ trình](docs/18-project-roadmap.md) · [Thảo luận nhóm](docs/19-team-discussion.md) · [Nguồn tham khảo](docs/20-references.md)
