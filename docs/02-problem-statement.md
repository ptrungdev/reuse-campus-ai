# 02. Phát biểu bài toán

[Về README](../README.md) · **Draft – Pending Discussion**

## Bối cảnh và khoảng trống

Sau thực hành, hội thảo, sự kiện, câu lạc bộ và sinh hoạt sinh viên có thể còn giấy/carton, chai/hộp nhựa, gỗ, vải, kim loại, băng rôn, đồ trang trí, linh kiện, dụng cụ học tập, bàn ghế cũ. Không phải vật tư dư nào cũng là rác, và cũng không phải vật tư nhìn nguyên vẹn nào cũng có thể dùng lại an toàn.

Đề tài đặt giả thuyết rằng vật tư còn giá trị bị bỏ vì không biết cách dùng lại, không gặp đúng người cần, thiếu hướng dẫn, khó đánh giá an toàn và thiếu nơi quản lý. **Chưa khảo sát trường cụ thể; không có tỷ lệ lãng phí, số lượng vật tư hoặc quy định trường được xác nhận.**

| Vấn đề | Hệ quả dự kiến | Hướng giải quyết đề xuất |
|---|---|---|
| Không biết dùng lại thế nào | Bỏ vật tư có thể còn giá trị | AI gợi ý theo mục đích và điều kiện |
| Thiếu hướng dẫn tin cậy | Làm theo mẹo thiếu căn cứ | Nguồn RAG được duyệt và dẫn đoạn cụ thể |
| Không rõ tình trạng/nguồn gốc | Bỏ sót hóa chất, điện, nấm mốc | Hỏi bổ sung, quy tắc dừng và chuyên môn |
| Thiếu nơi tổng hợp | Người cần không biết nguồn cung | Kho và nhu cầu nội bộ mức đơn giản |
| Không rõ ai chịu trách nhiệm | Không truy được sai sót | Quyền duyệt, nhật ký và xử lý phản hồi |

## Câu hỏi nghiên cứu

Khi cùng một bộ tình huống được xử lý bằng LLM Only, bổ sung RAG, quy tắc và kiểm duyệt có làm tăng tính phù hợp, độ đúng nguồn, khả năng giải thích và kiểm soát gợi ý nguy hiểm hay không? Mỗi lợi ích có đánh đổi thời gian, chi phí và công sức kiểm duyệt như thế nào?

## Cần khảo sát trước triển khai

Phỏng vấn tự nguyện các nhóm sử dụng về loại vật tư thường dư, cách xử lý hiện tại, khó khăn, nhu cầu và quyền quyết định. Chỉ thu dữ liệu cần thiết, xin phép khi chụp ảnh, tránh ghi tên/MSSV. Kiểm tra trực tiếp một số tình huống được phép với người phụ trách; không cầm, tháo hoặc thử nghiệm vật tư nguy hiểm để làm demo.

| Nội dung cần ghi | Mẫu ghi nhận chưa có dữ liệu |
|---|---|
| Nguồn bối cảnh | Đơn vị/vai trò được hỏi: — |
| Vật tư và tần suất | Loại, đơn vị đo, khoảng thời gian: — |
| Khó khăn hiện tại | Mô tả đã ẩn danh: — |
| Nguồn hướng dẫn hợp lệ | Tên tài liệu, phiên bản, người cho phép: — |
| Quyền kiểm duyệt | Vai trò và giới hạn thẩm quyền: — |

## Ranh giới giải pháp

Ảnh không xác định chắc chắn thành phần hóa học, nhiễm bẩn hoặc độ bền. Hệ thống không thay chuyên gia an toàn, không hướng dẫn sửa pin, xử lý hóa chất hay tái sử dụng đồ hỏng có rủi ro. Việc bàn giao tài sản trường còn phụ thuộc quyền sở hữu và sự cho phép; ứng dụng không tự tạo quyền thanh lý hoặc chuyển tài sản.

Tiêu chí thành công là có bằng chứng kiểm thử và quy trình kiểm soát phù hợp phạm vi, không phải số lượng tính năng hoặc tuyên bố tuyệt đối AI an toàn. Xem [rủi ro](14-ai-risk-assessment.md).
