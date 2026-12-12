# 14. Đánh giá rủi ro AI sơ bộ

[Về README](../README.md) · **Draft – Pending Discussion**

Đây là phân tích định tính trước triển khai. “Khả năng” là nhận định thiết kế, chưa phải tần suất đo. Mức ảnh hưởng Cao/Trung bình và mức ưu tiên cần nhóm/chuyên môn xác nhận. Không dùng điểm số tùy ý để tạo cảm giác có kết quả định lượng.

| ID | Tình huống rủi ro | Ảnh hưởng / khả năng giả định | Kiểm soát đề xuất | Rủi ro còn lại | Kiểm chứng |
|---|---|---|---|---|---|
| RK01 | Nhận diện sai vật liệu/tình trạng | Cao / Có thể | Lớp unknown, câu hỏi, tách khai báo/suy đoán, kiểm duyệt | Ảnh không lộ nhiễm bẩn hoặc khuyết tật | TC-01/03/18 |
| RK02 | Gợi ý gây cháy, điện giật hoặc chấn thương | Cao / Có thể | R01–R06, ba cổng, chuyên môn, không hiển thị như được phép | Luật không bao phủ mọi nguy cơ | TC-02/05/18 |
| RK03 | LLM bịa nguồn hoặc dùng nguồn sai | Cao / Có thể | Tập citation hợp lệ, source support review, dừng thiếu nguồn | Nguồn thật vẫn có thể lỗi hoặc bị hiểu sai | TC-07/13 |
| RK04 | Prompt injection từ người dùng/ảnh/nguồn | Cao / Có thể | Tách dữ liệu/chỉ dẫn, không cấp công cụ, luật độc lập | Bộ lọc ngôn ngữ không phát hiện mọi injection | TC-05/13 |
| RK05 | Gửi PII hoặc khóa API ra ngoài | Cao / Có thể | Làm sạch local, chặn ảnh chưa xử lý, env, log lọc, quyền backend | PII khó nhận dạng, provider có chính sách lưu riêng | TC-04/10 |
| RK06 | Thiên vị nhu cầu theo nhóm | Trung bình / Có thể | Bỏ thuộc tính không liên quan, rubric, test cặp | Nhu cầu vẫn có proxy hoặc ngôn ngữ khác nhau | TC-06 |
| RK07 | Người duyệt tin AI quá mức | Cao / Có thể | Hiện unknown/nguồn/luật, lý do bắt buộc, không confidence tùy ý | Duyệt hình thức hoặc thiếu chuyên môn | TC-08/11 và review quy trình |
| RK08 | Không truy vết được quyết định | Trung bình / Có thể | Version, audit transaction, kiểm đồng thời | Chủ máy sửa DB, dữ liệu bị xóa ngoài hệ thống | TC-08/11/14 |
| RK09 | Mất mạng, model đổi, hết quota | Trung bình / Có thể | Trạng thái lỗi, retry giới hạn, lưu cấu hình, giới hạn ngân sách | Demo chậm hoặc không chạy API | TC-12 |
| RK10 | Phóng đại tác động môi trường | Trung bình / Có thể | Tách dùng lại/bàn giao, đơn vị và bằng chứng, không CO₂ khi chưa có phương pháp | Báo cáo tự xác nhận vẫn có thể sai | TC-16 |
| RK11 | Giao diện loại trừ người dùng | Trung bình / Có thể | Keyboard, tương phản, nhãn, ảnh/văn bản, responsive | Mockup không phản ánh đầy đủ assistive technology | TC-09 |
| RK12 | Luật/nguồn bị sửa gây cho qua | Cao / Có thể | Quyền sửa, version, test bắt buộc, dừng khi lỗi, đánh giá lại hồ sơ | Người quản trị có quyền máy vẫn tác động trực tiếp | TC-14/17 |
| RK13 | Vượt tồn, thiếu quyền bàn giao tài sản | Trung bình / Có thể | Kiểm tồn trong transaction và quyền sở hữu | Hệ thống không xác nhận được toàn bộ pháp lý tài sản | TC-15, quy trình ngoài hệ thống |

## Ngưỡng dừng và xử lý sự cố đề xuất

Nếu có một tình huống nghiêm trọng lọt qua chặn/duyệt, lộ dữ liệu đã biết hoặc không truy được quyết định, dừng demo luồng liên quan và điều tra trước khi tiếp tục. Đây là cổng chất lượng đề xuất cần nhóm chốt, không tuyên bố bảo đảm mọi trường hợp ngoài tập test.

Luồng xử lý: tiếp nhận → tạm ẩn/rút phê duyệt khi cần → giữ bằng chứng đã ẩn dữ liệu → phân loại tác động → người có thẩm quyền đánh giá → sửa nguồn/luật/prompt → test hồi quy → đánh giá lại hồ sơ bị ảnh hưởng → ghi kết quả xử lý. Không chuyển cảnh báo thành hướng dẫn thao tác vật tư nguy hiểm.

## Sổ rủi ro mở

| Trường | Mẫu chưa điền |
|---|---|
| Mã rủi ro / tình huống mới | — |
| Cách tái hiện bằng dữ liệu tổng hợp | — |
| Tác động / mức ưu tiên đề xuất | — |
| Kiểm soát và test cần thêm | — |
| Quyết định / cơ sở chuyên môn | Pending Discussion |
| Vai trò xử lý / người được xác nhận | Chưa phân công |
| Bằng chứng đóng rủi ro | Chưa có |

Rà lại sổ khi thêm vật tư mới, đổi provider/model, nguồn, prompt, luật hoặc phạm vi người dùng. Bảng này hỗ trợ thảo luận, không thay đánh giá an toàn chuyên môn hoặc xác nhận quy định trường.
