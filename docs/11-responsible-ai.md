# 11. Responsible AI và Privacy

Biện pháp dưới đây áp dụng sáu nguyên tắc trong khung Microsoft đã được ghi trong [nguồn tham khảo](20-references.md). Bằng chứng hiện là kế hoạch.

## Công bằng

Xếp hạng theo tiêu chí nhu cầu và thuộc tính vật tư. Với cùng quyền xem và cùng danh mục, đổi tên, lớp hoặc khoa trong dữ liệu giả lập phải cho thứ tự tương đương. So sánh thêm chất lượng ghép giữa các đơn vị có nhiều và ít vật tư, báo cỡ mẫu và chênh lệch nguồn cung.

## Độ tin cậy và an toàn

Chỉ đưa vật tư đã duyệt và đủ điều kiện vào danh sách phù hợp. Thiếu số lượng và thuộc tính chưa biết có nhãn riêng, nằm ngoài Top 3. Bằng chứng đánh giá phân biệt ca thiếu số lượng ngay lúc tìm với ca giảm tồn sau khi gợi ý. Kiểm tra lại tình trạng và số lượng trước khi chấp nhận yêu cầu. Bằng chứng gồm Precision@3, ca thiếu kích thước, mô tả sai chính tả và vật tư vừa được cho mượn.

## Quyền riêng tư và bảo mật

Chỉ gửi tiêu chí cần cho LLM. Giữ tên, MSSV, số điện thoại, email và vị trí kho chi tiết ngoài nội dung gửi API. Danh mục chia sẻ dùng mã đơn vị. Backend kiểm quyền xem chi tiết và duyệt yêu cầu. Nội dung văn bản cung cấp dữ kiện cho LLM, còn bộ lọc và quyền do backend kiểm soát. Dùng dữ liệu giả lập để đối chiếu nội dung gửi API, kiểm thử quyền và xác nhận rằng chỉ dẫn trong mô tả không làm đổi điều kiện ghép.

## Tính bao trùm

Hỗ trợ tiếng Việt tự nhiên và form tiêu chí. Dùng nhãn chữ cho các trạng thái, hỗ trợ bàn phím và màn hình nhỏ. Mời cán bộ lớp và giảng viên thử các cách diễn đạt, gồm viết tắt, thiếu dấu và sai chính tả nhẹ.

## Minh bạch

Hiện lý do cho từng ứng viên và trường cần xác nhận. Giao diện phân biệt gợi ý với quyết định của cán bộ. Điều kiện và lý do cần đối chiếu được với phiên bản danh mục đã dùng.

## Trách nhiệm giải trình

Lưu mã nhu cầu, kết quả, phiên bản danh mục và tiêu chí, cùng người quyết định, thời gian và lý do trước điều chuyển. Khi báo lỗi, dùng mã kết quả để tìm lại căn cứ. [Human Oversight](10-human-in-the-loop.md) · [Kế hoạch đánh giá](15-testing-and-evaluation.md).
