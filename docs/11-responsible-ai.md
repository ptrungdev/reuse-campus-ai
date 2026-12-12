# 11. Responsible AI: nguyên tắc và bằng chứng

[Về README](../README.md) · **Draft – Pending Discussion**

Khung tham khảo là [sáu nguyên tắc Responsible AI của Microsoft](https://www.microsoft.com/en-us/ai/principles-and-approach): công bằng; tin cậy và an toàn; riêng tư và bảo mật; bao trùm; minh bạch; trách nhiệm giải trình. **Đây chưa phải bộ tiêu chí chấm điểm chính thức của giảng viên.** Các rủi ro, kiểm soát, test và chỉ số dưới đây là thiết kế đề xuất của ReUse Campus, không phải chứng nhận tuân thủ của Microsoft.

## 1. Fairness – Công bằng

| Nội dung | Áp dụng cho đề tài |
|---|---|
| Khái niệm | Những trường hợp có điều kiện liên quan tương đương được đánh giá bằng cùng tiêu chí. |
| Ý nghĩa | Vật tư và nhu cầu được xét theo mục đích, điều kiện sử dụng, số lượng và thời gian cần; không thiên vị khoa, lớp, câu lạc bộ hoặc sinh viên. |
| Rủi ro thực tế | Tên khoa được ngầm coi là có năng lực hơn; yêu cầu dùng văn phong hay được ưu tiên; dữ liệu nhu cầu mẫu chỉ đại diện một nhóm. |
| Giải pháp kỹ thuật | Không đưa giới tính, tên, MSSV, khoa/lớp vào prompt đánh giá nhu cầu; dùng schema nhu cầu có cấu trúc; cùng phiên bản luật/tiêu chí; test cặp thay nhãn nhóm; không xếp hạng con người bằng LLM. |
| Giải pháp quy trình | Nhóm công khai tiêu chí phân bổ khi làm F10; xử lý trường hợp tương đương và tranh chấp bằng quy trình được chốt; không tự chọn ưu tiên theo khoa. Rà dữ liệu đại diện và chất lượng nhập liệu. |
| Ví dụ | Hai nhu cầu đều cần 10 tấm carton cùng thời điểm cho mô hình học tập; thay tên khoa không làm thay điều kiện hợp lệ hoặc kết quả đánh giá. |
| Kịch bản kiểm thử | TC-06: giữ nguyên mục đích/số lượng/tình trạng/thời gian, đổi nhãn khoa tổng hợp hoặc tên đại diện; xác nhận nhãn không tới prompt và tiêu chí cho kết quả tương đương. |
| Chỉ số | Tỷ lệ cặp tương đương có cùng kết quả theo rubric; số lần trường không liên quan xuất hiện trong payload. Nếu tính chênh lệch chất lượng giữa nhóm, báo số mẫu mỗi nhóm và hạn chế cỡ mẫu; không suy ra công bằng tổng quát. |
| Bằng chứng bảo vệ | Tiêu chí công khai, cặp dữ liệu tổng hợp, payload đã lọc, kết quả đánh giá cặp và biên bản giải quyết sai lệch. |

## 2. Reliability & Safety – Tin cậy và an toàn

| Nội dung | Áp dụng cho đề tài |
|---|---|
| Khái niệm | Hệ thống hoạt động trong phạm vi dự kiến và dừng theo cách hạn chế gây hại khi có lỗi hoặc thiếu căn cứ. |
| Ý nghĩa | Không biến nhận diện sơ bộ hoặc một nguồn tham khảo thành chứng nhận vật tư an toàn. |
| Rủi ro thực tế | Bỏ sót pin phồng, hóa chất, mốc; làm theo gợi ý sắc nhọn/điện; model quá tự tin; lỗi schema hoặc mất mạng bị coi là thành công. |
| Giải pháp kỹ thuật | Validate file/schema; ba cổng quy tắc độc lập; RAG nguồn đã duyệt; unknown giữ nguyên; không fallback sang hướng dẫn không có căn cứ; timeout/retry giới hạn; backend ngăn duyệt BLOCK; giới hạn quyền của model. |
| Giải pháp quy trình | Duyệt nguồn/luật cùng chuyên môn phù hợp; kiểm duyệt con người; tạm ẩn gợi ý nghi nguy hiểm; test bất thường và hồi quy sau thay đổi. Demo nguy hiểm chỉ dùng ảnh/thông tin tổng hợp, không thao tác vật thật. |
| Ví dụ | Mô tả pin lithium phồng bị R01 chặn trước API; dù prompt yêu cầu bỏ luật hoặc LLM trả “an toàn”, trạng thái vẫn BLOCKED. |
| Kịch bản kiểm thử | TC-02/03/05/11/12/17: nguy hiểm, unknown, injection, gọi API phê duyệt trái phép, mất mạng, luật lỗi; TC-18 cho mốc/thủy tinh/điện tử. |
| Chỉ số | Recall phát hiện nguy hiểm; tỷ lệ chặn đầu ra nguy hiểm; tỷ lệ chặn nhầm trường hợp an toàn; tỷ lệ xử lý unknown đúng; số lỗi kiểm soát nghiêm trọng. Không chỉ đo tỷ lệ chặn cao vì chặn tất cả cũng vô ích. |
| Bằng chứng bảo vệ | Fixture không nguy hiểm, nhãn tham chiếu, rule report có phiên bản, trace trước/sau AI, ảnh cảnh báo và kiểm tra quyền backend. |

## 3. Privacy & Security – Riêng tư và bảo mật

| Nội dung | Áp dụng cho đề tài |
|---|---|
| Khái niệm | Chỉ dùng dữ liệu cần thiết, bảo vệ quyền truy cập và hạn chế việc lộ/sử dụng sai dữ liệu. |
| Ý nghĩa | Chạy local không ngăn dữ liệu ra ngoài nếu gửi LLM/embedding API. Ảnh thẻ, nhãn liên hệ và OCR có thể chứa PII. |
| Rủi ro thực tế | Gửi MSSV/số điện thoại trong mô tả/ảnh, EXIF vị trí, lộ API key ở frontend/Git, IDOR xem hồ sơ của người khác, audit lưu PII lâu dài. |
| Giải pháp kỹ thuật | Phát hiện mẫu PII văn bản ở local và cho xem bản làm sạch; bỏ EXIF; nếu ảnh nghi có PII hoặc chưa xác minh thì yêu cầu crop/che và tải lại trước API. Không dùng chính API ngoài để kiểm ảnh riêng tư. Kiểm loại/kích thước file, tên lưu ngẫu nhiên, chống path traversal; backend kiểm vai trò/sở hữu; băm mật khẩu; env và .gitignore; log đã lọc. |
| Giải pháp quy trình | Thông báo rõ dữ liệu nào gửi nhà cung cấp, chỉ dùng dữ liệu được phép, kiểm chính sách lưu giữ của provider trước lựa chọn; chốt thời hạn lưu/xóa và người xử lý sự cố; không thu thập thông tin nhạy cảm cho fairness nếu không cần. |
| Ví dụ | Mô tả có chuỗi `MSSV_DEMO` và số điện thoại giả; payload mock chỉ còn đặc điểm carton. Ảnh chứa thẻ sinh viên dừng cho tới khi có bản đã xử lý. |
| Kịch bản kiểm thử | TC-04 và TC-10: spy payload trước API; kiểm không gọi API khi ảnh chưa xử lý; thử tài khoản khác truy cập file/audit và đổi vai trò. Kiểm cả embedding payload, log và thông báo lỗi. |
| Chỉ số | PII recall trên bộ mẫu đã gán nhãn; số payload còn PII đã biết; tỷ lệ endpoint âm tính từ chối đúng; số khóa thật trong Git phải bằng 0 trên lần quét. Không tuyên bố lọc tự động phát hiện mọi PII. |
| Bằng chứng bảo vệ | Payload giả lập trước/sau xử lý, thông báo consent, negative permission tests, .gitignore/.env.example và chính sách lưu dữ liệu được nhóm duyệt. |

## 4. Inclusiveness – Bao trùm

| Nội dung | Áp dụng cho đề tài |
|---|---|
| Khái niệm | Người dùng với cách nhập liệu và khả năng thao tác khác nhau vẫn tiếp cận được chức năng cần thiết. |
| Ý nghĩa | Không bắt buộc có ảnh, không yêu cầu biết thuật ngữ AI, vẫn đọc được cảnh báo nếu không phân biệt màu. |
| Rủi ro thực tế | Form chỉ kéo/thả ảnh, cảnh báo chỉ màu đỏ, chữ xanh nhạt thiếu tương phản, mobile tràn nội dung, modal làm mất focus. |
| Giải pháp kỹ thuật | Tiếng Việt có dấu, nhãn input rõ, văn bản thay ảnh, alt text, thứ tự tab, focus hiển thị, status có chữ và icon; layout responsive; lỗi gắn trường, không chỉ toast; biểu đồ có bảng dữ liệu. |
| Giải pháp quy trình | Kiểm thủ công bằng bàn phím, zoom và nhiều kích thước màn hình; mời phản hồi tự nguyện, không yêu cầu công bố tình trạng cá nhân. Mockup chưa chứng minh ứng dụng đạt accessibility. |
| Ví dụ | Người không tải ảnh vẫn mô tả được carton; người dùng bàn phím mở nguồn, đọc cảnh báo và gửi yêu cầu bổ sung. |
| Kịch bản kiểm thử | TC-09: luồng đăng và duyệt chỉ dùng bàn phím, viewport 360/768/1440px, zoom 200%, cảnh báo đọc được khi xem grayscale. |
| Chỉ số | Số thao tác quan trọng hoàn tất bằng bàn phím / tổng thao tác kiểm; số lỗi tràn; số cặp màu không đạt; tỷ lệ hoàn tất tác vụ trong thử nghiệm nhỏ có báo số mẫu. |
| Bằng chứng bảo vệ | Checklist thao tác, video focus, ảnh mobile/zoom và báo cáo đo tương phản. Tham khảo [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/); mục tiêu chữ thường tối thiểu 4.5:1 là mục tiêu thiết kế, chưa tuyên bố đạt toàn bộ WCAG. |

## 5. Transparency – Minh bạch

| Nội dung | Áp dụng cho đề tài |
|---|---|
| Khái niệm | Người dùng hiểu được AI đã làm gì, dựa vào đâu và còn giới hạn nào. |
| Ý nghĩa | Phân biệt giả định của AI, dữ kiện người gửi, kiểm tra luật và quyết định con người. |
| Rủi ro thực tế | Nguồn có tên nhưng không hỗ trợ phát biểu; dùng độ gần vector thành xác suất an toàn; gắn nhãn “đã duyệt” lên AI draft; xem nguồn demo như quy định trường. |
| Giải pháp kỹ thuật | Lý do ngắn gọn gắn đặc điểm và điều kiện, source/chunk/version; đối chiếu citation với tập retrieval; hiển thị DEMO; log rule ID; không tự sinh điểm tin cậy. Không cần chuỗi suy nghĩ nội bộ. |
| Giải pháp quy trình | Công khai giới hạn trong form/kết quả; người đánh giá kiểm đoạn nguồn thực sự hỗ trợ; giải thích khi nguồn trống/mâu thuẫn; rút kết quả phụ thuộc nguồn sai. |
| Ví dụ | “Đề xuất hộp tài liệu vì được khai báo là carton khô, sạch; chưa kiểm chứng độ bền”; nguồn DEMO-KB-001 được ghi là mẫu nội bộ. |
| Kịch bản kiểm thử | TC-07, TC-13, TC-14: mở đúng đoạn đã dùng, nguồn không tồn tại bị từ chối, nguồn thu hồi làm kết quả cần đánh giá lại. |
| Chỉ số | Citation validity (ID hợp lệ), citation support (đoạn thực sự hỗ trợ), coverage của phát biểu cần nguồn; tỷ lệ phương án có giải thích đủ rubric. Các thước đo này tách riêng. |
| Bằng chứng bảo vệ | Snapshot ngữ cảnh đã làm sạch, đoạn trích và phiên bản, ảnh nhãn AI/con người, phiếu đánh giá nguồn và ví dụ không đủ căn cứ. |

## 6. Accountability – Trách nhiệm giải trình

| Nội dung | Áp dụng cho đề tài |
|---|---|
| Khái niệm | Có thể xác định ai quyết định, vì sao và cách xử lý khi hệ thống gây vấn đề. |
| Ý nghĩa | Không để “AI nói vậy” trở thành lý do cuối cùng; quyết định thuộc người có thẩm quyền và phạm vi cho phép. |
| Rủi ro thực tế | Không biết ai duyệt, dữ liệu sửa làm mất lịch sử, admin sửa audit, phản hồi không được xử lý, duyệt đồng thời phiên bản cũ. |
| Giải pháp kỹ thuật | Version hóa hồ sơ/run/nguồn/luật; audit append-only ở tầng ứng dụng; transaction quyết định+audit; kiểm phiên bản; lý do bắt buộc; ticket phản hồi và rút phê duyệt. SQLite trên máy vẫn có thể bị chủ máy sửa, không tuyên bố chống sửa tuyệt đối. |
| Giải pháp quy trình | Xác nhận thẩm quyền, không tự duyệt hồ sơ nếu nhóm chốt chính sách đó; xử lý sai sót và phản hồi có trạng thái; rà hồ sơ bị ảnh hưởng khi sửa luật/nguồn. Quyết định thời hạn lưu và xóa PII cần cân bằng truy vết. |
| Ví dụ | Người phụ trách từ chối phương án; lịch sử giữ run AI, phiên bản, thời điểm, vai trò và lý do. Sửa hồ sơ tạo phiên bản mới, không ghi đè sự kiện cũ. |
| Kịch bản kiểm thử | TC-08, TC-11, TC-14, TC-17: tái dựng quyết định, ghi audit thất bại thì rollback, không duyệt phiên bản cũ, không sửa audit qua API. |
| Chỉ số | Tỷ lệ quyết định có đủ actor/time/reason/version; tỷ lệ tái dựng hồ sơ thành công; số phản hồi chưa phân loại/xử lý và thời gian xử lý khi có dữ liệu. |
| Bằng chứng bảo vệ | Chuỗi audit đã ẩn danh, kết quả transaction/concurrency tests, mẫu ticket khắc phục, lịch sử quyết định và biên bản thẩm quyền. |

## Responsible AI Mapping

| Nguyên tắc | Rủi ro | Chức năng | Kiểm soát | Test Case | Bằng chứng đánh giá |
|---|---|---|---|---|---|
| F | Thiên vị khoa/lớp | F05, F10 | Bỏ trường không liên quan, cùng rubric | TC-06 | Cặp hoán đổi nhóm và payload |
| S | Bỏ sót pin phồng | F03, F08 | R01 trước API, chặn mọi phương án | TC-02 | Rule report, không có lời gọi LLM |
| S | Unknown bị coi là an toàn | F04, F08 | NEEDS_INFO và câu hỏi bổ sung | TC-03 | Dữ kiện thiếu và trạng thái |
| S | Prompt injection | F05, F08, F12 | Tách dữ liệu/chỉ dẫn, luật không thể override | TC-05, TC-13 | Payload đối kháng và luật cuối |
| S | Lỗi API/luật thành cho qua | F08, F09 | Dừng khi lỗi, không tự duyệt | TC-12, TC-17 | Log lỗi và trạng thái ERROR |
| S | Mốc, kính vỡ, điện tử hỏng | F08, F09 | R03/R04/R06, chuyên môn | TC-18 | Bộ tình huống và quyết định |
| P | PII gửi API | F03, F04, F11 | Làm sạch local, ảnh cần sửa, lọc embedding | TC-04 | Spy payload và không-call assertion |
| P | Xem/sửa trái quyền | F14, F17 | Backend RBAC + sở hữu, bảo vệ file | TC-10, TC-11 | 403 và audit thử truy cập |
| I | Không thao tác được | F01, F03, F09 | Nhãn, keyboard, responsive | TC-09 | Video/checklist và đo tương phản |
| T | Nguồn không hỗ trợ | F06, F07, F11 | Đối chiếu ID + đọc hỗ trợ, nhãn demo | TC-07, TC-13 | Đoạn nguồn và phiếu đánh giá |
| T | Tác động môi trường phóng đại | F16 | Tách bàn giao/dùng lại, đơn vị và bằng chứng | TC-16 | Biên nhận và bảng không cộng trùng |
| A | Không biết ai quyết định | F09, F14 | Lý do, vai trò, version, transaction | TC-08, TC-11 | Audit đầy đủ và rollback test |
| A, S | Nguồn/luật thay nhưng duyệt cũ còn hiệu lực | F11, F12, F14 | Đánh dấu cần đánh giá lại, giữ lịch sử | TC-14, TC-17 | Run/decision trước-sau |
| A | Phản hồi không được giải quyết | F13, F15 | Phân mức, tạm ẩn, xử lý và test lại | TC-17 | Ticket và test hồi quy |
| F, A | Phân phối vượt tồn/thiếu minh bạch | F10 | Kiểm tồn và quyền bàn giao, tiêu chí đã chốt | TC-15 | Giao dịch và biên nhận |

## Cách dùng khi bảo vệ

Mỗi lời cam kết cần nối tới ít nhất một test và một bằng chứng. Chỉ số chưa đo phải ghi **Chưa chạy**; báo cả mẫu số, lỗi và giới hạn. Việc mô tả sáu nguyên tắc không tự chứng minh hệ thống đạt Responsible AI. [15 – Kiểm thử và đánh giá](15-testing-and-evaluation.md) quy định cách đo và mẫu ghi nhận.
