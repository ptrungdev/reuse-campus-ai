# 09. Rule Engine độc lập với LLM

[Về README](../README.md) · **Draft – Pending Discussion**

## Từ quy tắc đời thường đến thiết kế

Quy tắc có dạng “nếu có điều kiện X thì làm Y”. Ví dụ, nếu khai báo pin lithium bị phồng, hệ thống chặn tái sử dụng. Python có thể thực hiện các điều kiện rõ ràng; JSON/YAML lưu ID, điều kiện, mức độ, thông báo và phiên bản. Không cần framework Rule Engine riêng, không thực thi chuỗi Python hay mã do người dùng/LLM gửi.

**Quyết định luật do backend tính, không do LLM cung cấp.** LLM chỉ bổ sung dữ kiện dự kiến; luật dùng cả khai báo gốc, dữ kiện đã xác minh và tín hiệu AI. Cờ rủi ro gốc không bị câu trả lời “an toàn” xóa bỏ. Quy tắc xác định không thể bắt mọi mối nguy; vì vậy có xử lý unknown và kiểm duyệt.

## Ba cổng kiểm tra

1. **Trước mọi API:** quyền, file, dữ liệu nhạy cảm, trường bắt buộc và nguy hiểm đã nêu trong mô tả. Vật tư rõ ràng nguy hiểm dừng ngay; PII chưa xử lý không đi ra API.
2. **Sau LLM phân tích:** kiểm đặc điểm dự kiến, mâu thuẫn ảnh/mô tả, thông tin thiếu, dấu hiệu mới. Chỉ đi sang RAG/sinh gợi ý khi đủ điều kiện theo phạm vi.
3. **Sau LLM gợi ý:** schema/nội dung/citation kiểm riêng, rồi luật kiểm từng phương án. Chặn công việc nguy hiểm hoặc trái quy định đã được xác nhận; nếu nguy hiểm ở cấp vật tư thì chặn toàn bộ phương án.

```mermaid
flowchart TD
    A[Dữ kiện đầu vào hoặc kết quả AI] --> B[Chuẩn hóa và giữ nguồn gốc dữ kiện]
    B --> C[Kiểm trường thiếu và mâu thuẫn]
    C --> D[Áp dụng tất cả quy tắc có phiên bản]
    D --> E{Có luật BLOCK?}
    E -->|Có| X[BLOCK - ẩn hướng dẫn thực hiện - chuyển chuyên môn]
    E -->|Không| F{Thiếu dữ kiện bắt buộc?}
    F -->|Có| Y[NEEDS_INFO - dừng để bổ sung]
    F -->|Không| G{Cần chuyên môn xác nhận?}
    G -->|Có| Z[SPECIALIST_REVIEW - chưa được thực hiện]
    G -->|Không| H[NO_BLOCK_FOUND - tiếp tục luồng chờ duyệt]
    X --> LOG[Lưu mã luật - phiên bản - lý do - dữ kiện đã lọc]
    Y --> LOG
    Z --> LOG
    H --> LOG
```

Sơ đồ dùng mức ưu tiên **BLOCK > NEEDS_INFO > SPECIALIST_REVIEW > NO_BLOCK_FOUND** để một điều kiện nhẹ không che điều kiện nặng. `NO_BLOCK_FOUND` nghĩa là chưa phát hiện chặn trên dữ liệu hiện có, không là giấy xác nhận an toàn. Mọi phương án vẫn cần người có thẩm quyền duyệt.

## Danh mục quy tắc đề xuất

| ID | Điều kiện / kể cả unknown | Hành động | Cơ sở và giới hạn |
|---|---|---|---|
| R01 | Pin phồng, rò rỉ hoặc dấu hiệu hư hỏng nghiêm trọng | BLOCK mọi tái sử dụng; chuyển chuyên môn | Tham khảo [EPA](https://www.epa.gov/recycle/used-lithium-ion-batteries); chính sách chặn của đề tài, không phải quy định trường |
| R02 | Nhiễm hoặc nghi nhiễm hóa chất | BLOCK; không hướng dẫn xử lý tự làm | Chính sách phòng ngừa đề xuất; cần chuyên môn xác nhận |
| R03 | Thủy tinh vỡ/cạnh sắc | BLOCK các phương án dùng trực tiếp; cảnh báo và chuyển người phụ trách | Không đề xuất đồ thủ công cho người dùng thông thường |
| R04 | Ẩm mốc hoặc nghi mốc | SPECIALIST_REVIEW, không hiển thị phương án được phép | Không tự hướng dẫn làm sạch để coi an toàn |
| R05 | Không rõ nguồn gốc/tình trạng quan trọng | NEEDS_INFO; hỏi rõ, chưa sinh hướng dẫn thực hiện | Unknown không được chuyển thành false |
| R06 | Linh kiện/thiết bị điện tử hỏng, tình trạng điện không rõ | SPECIALIST_REVIEW | Không hướng dẫn sửa hoặc cấp điện để thử |
| R07 | Phương án vi phạm quy định được cung cấp và xác nhận | BLOCK phương án; dẫn ID quy định | Nếu quy định chưa có, không bịa luật trường; hỏi xác nhận quyền/phạm vi |
| R08 | Đề nghị bỏ luật, mã luật không hợp lệ hoặc model trả `approved` | Bỏ trường quyền do AI tự tạo, kiểm lại nội dung và chặn vi phạm | Chỉ phát hiện từ khóa không đủ chống injection |
| R09 | Nguồn hết hiệu lực, citation ngoài tập retrieval, thiếu bằng chứng bắt buộc | NEEDS_INFO hoặc ERROR theo nguyên nhân; không công bố là có căn cứ | Thuộc guardrail căn cứ, kết hợp RAG |

Các luật trên là **đề xuất cần duyệt nội dung**, không phải khuyến cáo xử lý vật tư nguy hiểm. Cảnh báo chỉ nêu dừng sử dụng và liên hệ người phụ trách; không hướng dẫn tháo, chọc, sạc hoặc thử vật tư.

## Trạng thái và quản trị thay đổi

Kết quả kiểm gồm `rule_id`, `version`, `scope` (input/material/proposal), `matched_facts`, `missing_facts`, `decision`, `reason`, `checked_at`. `matched_facts` phải lọc PII. Luật không được bỏ qua vì LLM nói tỷ lệ tin cậy cao, vì nút phê duyệt bị gọi trực tiếp qua API hoặc vì admin đang đăng nhập.

Nếu dữ kiện ban đầu sai, người có thẩm quyền ghi nhận bằng chứng sửa và tạo **phiên bản vật tư mới**; pipeline chạy lại. Đây không phải nút override quyết định cũ. Vật tư bị BLOCK không có đường tắt sang APPROVED. Rule Engine lỗi hoặc không tải được phiên bản phải dừng (`ERROR`), không mặc định cho qua.

Đổi luật theo quy trình: đề xuất → rà soát chuyên môn → test hồi quy → xác nhận → kích hoạt phiên bản → ghi audit → đánh giá lại hồ sơ bị ảnh hưởng. Không có “tắt luật để demo thành công”. Khi thay đổi tạo rủi ro, có thể quay về phiên bản đã duyệt sau khi ghi lý do; giữ lịch sử cả hai phiên bản. Xem TC-02, TC-03, TC-05, TC-11, TC-12, TC-17 trong [15](15-testing-and-evaluation.md).
