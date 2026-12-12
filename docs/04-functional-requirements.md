# 04. Yêu cầu chức năng

[Về README](../README.md) · **Draft – Pending Discussion**

Mức **MVP** là tối thiểu để chứng minh AI và kiểm soát; **Should Have** là mở rộng nếu đủ thời gian; **Future** là sau đồ án hoặc sau MVP. Phân mức đều chưa được nhóm duyệt. Ký hiệu nguyên tắc: F = Công bằng, S = Tin cậy/an toàn, P = Riêng tư/bảo mật, I = Bao trùm, T = Minh bạch, A = Trách nhiệm giải trình.

| ID / chức năng / mục đích | Người dùng | Luồng hoạt động | Đầu vào → đầu ra | Sử dụng AI | RAI / ưu tiên |
|---|---|---|---|---|---|
| F01 Dashboard: nắm việc cần xử lý | Cả ba vai trò theo quyền | Đăng nhập → lọc thời gian → xem số đếm → mở chi tiết | Vật tư/trạng thái được phép xem → bảng tổng quan | Không; chỉ tổng hợp | T, I, P / MVP tối giản |
| F02 Kho vật tư: tìm và quản lý nguồn cung | Sinh viên, người phụ trách | Tìm/lọc → xem → cập nhật bản sở hữu hoặc được giao quyền | Loại, tình trạng, số lượng, quyền sở hữu → danh sách/chi tiết | Không | F, P, T / MVP |
| F03 Đăng tải: ghi nhận ảnh hoặc mô tả | Sinh viên | Nhập → kiểm tra file/PII → sửa nếu cần → lưu → gửi phân tích | Ảnh tùy chọn, mô tả, nguồn gốc, số lượng, tình trạng → hồ sơ hoặc lỗi cần sửa | Không ở bước tiếp nhận; kiểm tra local | P, I, S / MVP |
| F04 Phân loại: nhận diện sơ bộ | Sinh viên, người phụ trách | Qua cổng đầu vào → LLM → kiểm schema → hiển thị giả định/câu hỏi | Dữ liệu đã làm sạch → loại dự kiến, dấu hiệu, thông tin thiếu | Có, đa phương thức API | S, T / MVP |
| F05 Gợi ý: đề xuất cách dùng lại | Sinh viên, người phụ trách | Quy tắc sau phân tích → RAG → LLM → quy tắc đầu ra → chờ duyệt | Đặc điểm, nhu cầu hợp lệ, đoạn nguồn → phương án và điều kiện | Có, LLM + RAG | F, S, T / MVP |
| F06 Giải thích: hiểu căn cứ | Cả ba theo quyền | Mở phương án → xem đặc điểm liên quan, giả định, giới hạn | Kết quả AI/nguồn/luật → lý do ngắn gọn có thể kiểm tra | Có khi sinh lý do; không công bố suy nghĩ nội bộ model | T, I / MVP |
| F07 Nguồn RAG: kiểm tra bằng chứng | Sinh viên, người phụ trách | Chọn source ID → xem đoạn, trang, phiên bản, loại nguồn | Citation đã đối chiếu danh mục → trích đoạn và liên kết hợp lệ | Không khi hiển thị | T, A / MVP |
| F08 An toàn: ngăn phương án nguy hiểm | Hệ thống, người phụ trách | Rule Engine kiểm đầu vào/sau phân tích/từng đầu ra → tổng hợp mức chặn | Dữ kiện, unknown, phiên bản luật → mã luật, lý do, trạng thái | Không; độc lập LLM | S, A / MVP |
| F09 Kiểm duyệt: quyết định có thẩm quyền | Giảng viên/người phụ trách | Mở hàng chờ → xem AI/nguồn/luật → ghi lý do → duyệt/từ chối/hỏi thêm | Phương án, phiên bản, vai trò, lý do → quyết định lưu audit | Không | A, S, T / MVP |
| F10 Nhu cầu và nhận: kết nối cung cầu | Sinh viên, người phụ trách | Đăng nhu cầu → tìm vật tư được duyệt → yêu cầu → xác nhận bàn giao | Mục đích, số lượng, thời gian cần → yêu cầu/biên nhận | Không trong bản đơn giản; matching AI là Future | F, P, A / Should Have |
| F11 Cơ sở tri thức: kiểm soát nguồn | Quản trị viên; người phụ trách xác nhận nội dung | Nạp → kiểm xuất xứ/quyền → duyệt → index → vô hiệu hóa khi lỗi | PDF/MD/TXT/JSON và metadata → nguồn có phiên bản, index | Embedding cho index; không để LLM tự duyệt nguồn | S, T, P / MVP tối thiểu; UI đầy đủ Should Have |
| F12 Quy tắc: duy trì chính sách | Quản trị viên; nội dung cần chuyên môn | Đề xuất đổi → rà soát → chạy test hồi quy → kích hoạt phiên bản | JSON/YAML có lược đồ, cơ sở quy tắc → phiên bản/biên bản thay đổi | Không; cấm thực thi mã tùy ý từ cấu hình | S, A / MVP tối thiểu; editor tổng quát Future |
| F13 Phản hồi AI: tiếp nhận sai sót | Sinh viên, người phụ trách, quản trị viên | Báo cáo → phân mức → xử lý → ghi phản hồi khắc phục | Mã kết quả, vấn đề, minh chứng đã ẩn danh → ticket và trạng thái | Không; không tự học từ phản hồi | A, F, P / MVP đơn giản |
| F14 Nhật ký: truy vết quyết định | Người phụ trách, quản trị viên; sinh viên xem hồ sơ mình | Lọc → xem chuỗi phiên bản/sự kiện → xuất đã ẩn danh khi được phép | Sự kiện tác động, actor, thời gian, lý do → lịch sử | Không | A, P, T / MVP |
| F15 Báo cáo Responsible AI: kiểm chứng kiểm soát | Người phụ trách, quản trị viên | Chọn bộ test/kỳ → xem tử số, mẫu số, lỗi và bằng chứng | Kết quả đánh giá, audit → bảng theo sáu nguyên tắc | Không; chỉ tính số đo | F, S, P, I, T, A / MVP tối giản |
| F16 Tác động môi trường: theo dõi dùng lại | Cả ba theo quyền | Xác nhận bàn giao/dùng lại → tổng hợp theo đơn vị → xem giới hạn | Số lượng, khối lượng có đo, trạng thái → báo cáo đã xác nhận/ước tính tách riêng | Không | T, A / Should Have |
| F17 Người dùng/phân quyền: kiểm soát truy cập | Quản trị viên; người dùng đăng nhập | Xác thực → kiểm vai trò và sở hữu ở backend → cho phép hoặc từ chối | Tài khoản demo có mật khẩu băm, vai trò → phiên/403/audit | Không | P, A / MVP cơ bản |

## Quy tắc xuyên suốt

Mọi endpoint nhạy cảm kiểm quyền phía backend; ẩn nút trên frontend không đủ bảo vệ. Không gửi tên, MSSV, khoa/lớp vào prompt đánh giá nhu cầu. Cùng điều kiện vật tư phải dùng cùng phiên bản quy tắc. Không được nhận vật tư dựa vào phương án đang chờ duyệt, đã bị từ chối hoặc bị chặn.

Các lỗi file, timeout, thiếu nguồn, sai schema, model từ chối và lỗi quy tắc đều có trạng thái rõ ràng; không tự chuyển sang được duyệt. Mỗi lần sửa dữ kiện tạo phiên bản mới và làm mất hiệu lực quyết định áp dụng cho phiên bản cũ. Xem [quy tắc](09-rule-engine.md), [kiểm duyệt](10-human-in-the-loop.md) và [test](15-testing-and-evaluation.md).
