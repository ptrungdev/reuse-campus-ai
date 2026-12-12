# 12. Thiết kế UI/UX

[Về README](../README.md) · **Draft – Pending Discussion**

## Định hướng và quy ước

Modern SaaS Dashboard, nền trắng/xám sáng, điểm nhấn emerald và xanh rêu. Sidebar cho nghiệp vụ; AI là bước trong quy trình vật tư, không là giao diện chatbot. Phiên làm việc này chưa nhận ảnh tham chiếu đính kèm, nên thiết kế dựa trên yêu cầu văn bản; nhóm có thể đối chiếu và sửa khi có ảnh.

**Mọi dữ liệu, hình vật tư, số đếm và biểu đồ trong các mockup đều là minh họa. Không có chỉ số thực nghiệm.** Ảnh PNG tạo bởi AI dùng để thảo luận hình thức; câu chữ, navigation hoặc sắc thái “an toàn” trong ảnh có thể chưa chuẩn. Mockup SVG đặc tả và các tài liệu [07](07-ai-architecture.md), [09](09-rule-engine.md), [10](10-human-in-the-loop.md) là căn cứ cho trạng thái và kiểm soát. Không triển khai theo lời AI khẳng định an toàn trong ảnh concept.

| Thành phần | Đề xuất |
|---|---|
| Màu | Emerald `#047857` cho nút chính, xanh đậm `#064E3B` sidebar, nền `#F4F7F5`, chữ `#16352B`, phụ `#52645B` |
| Trạng thái | Có chữ + icon: Chờ duyệt, Cần bổ sung, Đã chặn, Đã duyệt; không chỉ dựa màu |
| Font | Ưu tiên Be Vietnam Pro hoặc Inter khi có font local hợp lệ; fallback Segoe UI/Arial hỗ trợ tiếng Việt; không bắt buộc tải font Internet |
| Bố cục | Khoảng cách cơ sở 8px; sidebar khoảng 224–248px trên desktop; card có khoảng thở, không dùng quá nhiều gradient |
| Icon | Lucide khi triển khai; nét nhất quán, nhãn văn bản cho nút quan trọng |
| Responsive | Desktop 2 cột, tablet thu sidebar, mobile 1 cột và menu điều hướng; bảng có dạng thẻ hoặc vùng cuộn có nhãn |
| Accessibility | Mục tiêu WCAG 2.2 AA cho luồng chính, chữ thường 4.5:1, focus rõ, điều hướng bàn phím, alt và thông báo lỗi gắn trường; chưa phải chứng nhận |

## Danh mục 18 màn hình

| # / màn hình | Nội dung và hành động chính | Trạng thái cần thể hiện | Ưu tiên |
|---|---|---|---|
| 1. Đăng nhập | Logo, email/tên đăng nhập, mật khẩu, thông báo môi trường demo | Lỗi đăng nhập chung không lộ tài khoản, đang xử lý | MVP |
| 2. Dashboard | Số đếm theo quyền, vật tư gần đây, hàng chờ/cảnh báo, đường dẫn thao tác | Chưa có dữ liệu, bộ lọc thời gian, nhãn demo | MVP tối giản |
| 3. Kho vật tư | Tìm kiếm, lọc loại/trạng thái, grid hoặc table, số lượng và điều kiện | Rỗng, hết hàng, hồ sơ chưa duyệt, lỗi tải | MVP |
| 4. Đăng tải | Ảnh tùy chọn hoặc văn bản, số lượng/đơn vị, nguồn gốc, tình trạng, xem dữ liệu gửi API | Thiếu trường, ảnh có PII, file lỗi, lưu nháp | MVP |
| 5. AI phân tích | Các bước đã hoàn thành, loại dự kiến, dữ kiện khai báo/AI, câu hỏi | Đang chạy, timeout, unknown, dừng vì nguy hiểm | MVP |
| 6. Gợi ý tái sử dụng | Các card phương án, điều kiện, nhãn AI draft, nguồn/luật | Chờ duyệt, cần bổ sung, không có nguồn | MVP |
| 7. Chi tiết phương án | Mục đích, điều kiện, giới hạn, lịch sử và quyết định | Duyệt/từ chối/rút phê duyệt tách riêng | MVP |
| 8. Giải thích AI | Drawer/section lý do gắn đặc điểm, giả định, giới hạn | Không có giải thích hợp lệ, nguồn không hỗ trợ | MVP, tích hợp #7 |
| 9. Nguồn RAG | Drawer nguồn, đoạn trích, trang/mục, version, thật/demo | Nguồn thu hồi, không có quyền, không truy xuất được | MVP, tích hợp #7 |
| 10. Cảnh báo nguy hiểm | Loại rủi ro, mã luật, dừng dùng lại, liên hệ người phụ trách | BLOCKED; không có CTA thực hiện/tái sử dụng | MVP |
| 11. Hàng chờ duyệt | Lọc mức rủi ro/trạng thái, phiên bản và thời gian | Empty, phiên bản mới, cần chuyên môn | MVP |
| 12. Chi tiết kiểm duyệt | Ảnh, AI, nguồn, luật, lý do bắt buộc, ba quyết định | Luật chặn vô hiệu phê duyệt; API vẫn kiểm quyền | MVP |
| 13. Đăng ký nhu cầu | Mục đích, số lượng/đơn vị, thời gian cần, theo dõi yêu cầu | Hết vật tư, trùng yêu cầu, chờ bàn giao | Should Have |
| 14. Quản lý tri thức | Danh sách nguồn, xuất xứ/quyền, version, nạp/duyệt/vô hiệu hóa | Chưa duyệt, index lỗi, nguồn demo tách biệt | MVP tối thiểu; UI đầy đủ Should Have |
| 15. Quản lý quy tắc | Danh mục ID/điều kiện/mức độ/version, kết quả test trước kích hoạt | Pending review, test lỗi, thay đổi ảnh hưởng hồ sơ | MVP tối thiểu; editor Future |
| 16. Responsible AI Dashboard | Chỉ số có tử/mẫu, kỳ/bộ test, lỗi, liên kết bằng chứng | Chưa chạy, thiếu mẫu, số đo thực tế khác demo | MVP tối giản |
| 17. Tác động môi trường | Số lượng/khối lượng xác nhận dùng lại, phương pháp, đơn vị | Chưa có xác nhận; không tự sinh CO₂ | Should Have |
| 18. Lịch sử hoạt động | Timeline actor/role/time/reason/version, bộ lọc theo quyền | Log ẩn danh khi xuất; không có nút sửa lịch sử | MVP |

## Bộ mockup ưu tiên

![Dashboard concept — dữ liệu minh họa](assets/ui/dashboard-concept.png)

Ảnh concept có hình vật tư do AI tạo, không phải ảnh vật tư thực tế. Các số 24/08/03/12 chỉ minh họa bố cục.

![Đăng nhập — dữ liệu minh họa](assets/ui/login.svg)

![Kho vật tư — dữ liệu minh họa](assets/ui/inventory.svg)

![Form đăng tải — dữ liệu minh họa](assets/ui/upload.svg)

![Phân tích và gợi ý — dữ liệu minh họa](assets/ui/analysis.svg)

![Kiểm duyệt chính xác về trạng thái — dữ liệu minh họa](assets/ui/review-spec.svg)

![Cảnh báo pin — dữ liệu minh họa](assets/ui/safety.svg)

![Responsible AI — dữ liệu minh họa, chưa chạy đánh giá](assets/ui/responsible-ai.svg)

![Mobile đăng vật tư — dữ liệu minh họa](assets/ui/upload-mobile.svg)

Ảnh [kiểm duyệt concept](assets/ui/review-concept.png) cung cấp hướng hình thức bổ sung. Cụm từ AI khẳng định “an toàn” trong concept không được dùng làm thông báo chính thức; thay bằng “chưa phát hiện quy tắc chặn trên dữ liệu hiện có; cần người có thẩm quyền xác nhận”.

## Luồng tương tác MVP

Sinh viên mở kho → đăng vật tư → kiểm tra riêng tư → phân tích → xem phương án/giải thích/nguồn/luật → chờ duyệt. Người phụ trách mở hàng chờ → xem đúng phiên bản → ghi lý do → quyết định. Hai luồng dùng cùng material revision và run ID, tránh duyệt một màn hình cũ.

Form cho phép **ảnh hoặc mô tả đủ thông tin**, không bắt buộc cả hai; số lượng/đơn vị và nguồn gốc/tình trạng vẫn cần. Người không biết nguồn gốc chọn “Chưa rõ”, hệ thống chuyển NEEDS_INFO. Nút phân tích không được dùng để lách bước xem dữ liệu gửi API. Ảnh nghi có PII dừng cho tới khi người dùng xử lý hoặc chọn nhập văn bản; tự động phát hiện không bảo đảm phát hiện hết.

Kết quả hiển thị lý do, nguồn, luật ở cạnh phương án. Nút “Xem nguồn” mở đúng chunk/version. Phê duyệt chỉ hiện cho vai trò đủ quyền khi điều kiện đạt; BLOCKED hiện nguyên nhân và chỉ có hành động chuyển người phụ trách. Từ chối/yêu cầu bổ sung phải ghi lý do. Không dùng animation hoặc nút “Thử lại” khiến người dùng tưởng quy tắc chặn là lỗi kỹ thuật.

## Kiểm tra thiết kế

Mở SVG/PNG trực tiếp trên GitHub bằng đường dẫn tương đối. SVG là ảnh đặc tả, không có sự kiện, đăng nhập thật hoặc gọi API. Mockup không chứng minh bàn phím/responsive ở ứng dụng đã đạt: phải kiểm lại TC-09 khi triển khai. Tất cả biểu đồ của F15/F16 cần bảng dữ liệu kèm đơn vị và mẫu số, không dùng điểm tin cậy AI tùy ý.

Nguồn asset và prompt tạo PNG được lưu ở [asset-notes](assets/ui/asset-notes.md). Các file trong thư mục này là tài liệu thiết kế, không phải frontend ứng dụng.
