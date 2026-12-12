# 10. Con người tham gia kiểm soát AI

[Về README](../README.md) · **Draft – Pending Discussion**

Human-in-the-loop nghĩa là con người có bước kiểm tra và quyết định thật trong luồng, không chỉ nhận thông báo sau khi AI đã tự thực hiện. Người phụ trách có thẩm quyền chịu trách nhiệm xác nhận trong phạm vi được giao. Danh tính/vai trò thực tế chưa được nhóm hoặc trường xác nhận, không tự điền tên.

## Thông tin cần có trước quyết định

Người kiểm duyệt xem ảnh/mô tả theo quyền, nguồn gốc và tình trạng đã khai, giả định/unknown của AI, phương án, lý do, giới hạn, đoạn RAG cùng phiên bản, các luật đã khớp, phản hồi liên quan và lịch sử quyết định. Giao diện tách **bản nháp do AI tạo**, **kết quả quy tắc** và **quyết định con người**.

```mermaid
flowchart TD
    A[Kết quả AI và quy tắc] --> B{BLOCK bắt buộc?}
    B -->|Có| C[Chuyển chuyên môn - không có quyền phê duyệt]
    B -->|Không| D{Thiếu thông tin hoặc cần chuyên môn?}
    D -->|Có| E[Yêu cầu bổ sung hoặc chuyển chuyên môn]
    D -->|Không| F[Hàng chờ kiểm duyệt]
    F --> G[Xem nguồn - luật - điều kiện thực tế]
    G --> H{Quyết định của người có thẩm quyền}
    H -->|Phê duyệt| I[Kiểm lại quyền - phiên bản - luật]
    H -->|Từ chối| J[Ghi lý do từ chối]
    H -->|Bổ sung| E
    I --> K[Lưu quyết định và audit cùng giao dịch]
    J --> K
    E --> L[Người gửi bổ sung thành phiên bản mới]
    L --> M[Chạy lại pipeline - không kế thừa phê duyệt cũ]
    C --> K
    K --> N[Thông báo trạng thái - cho phép phản hồi]
```

Các nhánh không duyệt vẫn lưu lịch sử. “Chuyển chuyên môn” là trạng thái đang chờ, không phải xử lý nguy hiểm đã hoàn tất. Người dùng thông thường và admin không được quyền vượt chặn an toàn bắt buộc.

## Máy trạng thái đề xuất

| Trạng thái hồ sơ/lượt chạy | Nghĩa | Chuyển tiếp hợp lệ |
|---|---|---|
| DRAFT | Chưa gửi phân tích | PROCESSING sau kiểm dữ liệu |
| PROCESSING | Đang chạy pipeline | NEEDS_INFO, BLOCKED, SPECIALIST_REVIEW, PENDING_REVIEW, ERROR |
| NEEDS_INFO | Thiếu căn cứ | Phiên bản mới khi bổ sung, rồi PROCESSING |
| BLOCKED | Quy tắc bắt buộc ngăn thực hiện | Ghi chuyển chuyên môn/từ chối; nếu sửa dữ kiện phải tạo phiên bản mới và kiểm lại |
| SPECIALIST_REVIEW | Cần người có chuyên môn | NEEDS_INFO, REJECTED; chỉ đánh giá lại sau xác minh hợp lệ và pipeline mới |
| PENDING_REVIEW | Phương án chưa có quyết định con người | APPROVED, REJECTED, NEEDS_INFO khi đúng quyền và phiên bản |
| APPROVED | Phương án được người có thẩm quyền duyệt | REVOKED khi phát hiện vấn đề hoặc thay dữ liệu/nguồn/luật |
| REJECTED / REVOKED | Từ chối / rút quyết định cũ | Chỉ đánh giá lại bằng phiên bản mới; giữ quyết định cũ |
| ERROR | Pipeline lỗi, không có kết quả được phép | Chạy lại bằng run ID mới, không tự duyệt |

Trạng thái chính thức áp dụng **mỗi phương án**; hồ sơ tổng hợp hiển thị có bao nhiêu phương án được duyệt/bị chặn/chờ. Không dùng một nhãn APPROVED cấp vật tư để ngầm duyệt mọi phương án. Rủi ro nghiêm trọng cấp vật tư chặn tất cả phương án. Bàn giao/dùng lại là trạng thái nghiệp vụ riêng, không ghi đè trạng thái kiểm duyệt.

## Quyết định, phản hồi và trách nhiệm

Mỗi quyết định cần ID phương án và phiên bản, ID người thực hiện, vai trò/thẩm quyền tại thời điểm đó, thời gian, quyết định và lý do. Phê duyệt phải nêu điều kiện/phạm vi; từ chối hoặc hỏi bổ sung cũng phải có lý do. Backend ghi quyết định và audit trong cùng transaction; lỗi ghi audit phải làm quyết định thất bại thay vì để mất truy vết. Kiểm phiên bản để hai cửa sổ hoặc hai người không duyệt dữ liệu đã cũ.

Đề xuất tránh tự duyệt hồ sơ mình đăng; quyền chuyên môn và xử lý tranh chấp cần nhóm thống nhất. Cần xác nhận ngoài hệ thống về quyền sở hữu/bàn giao và an toàn trong trường hợp phù hợp. Hệ thống không chuyển mọi trách nhiệm sang sinh viên bằng một checkbox.

Phản hồi đi qua Open → Triaged → In Progress → Resolved hoặc Reopened. Gợi ý nguy hiểm được ưu tiên tạm ẩn/rút phê duyệt, rà các hồ sơ ảnh hưởng, sửa nguồn/luật/prompt có phiên bản và test lại. Không tự dùng phản hồi chưa xác nhận làm dữ liệu huấn luyện hoặc tri thức đã duyệt. [Ma trận bằng chứng](11-responsible-ai.md) và [thiết kế dữ liệu](13-database-design.md).
