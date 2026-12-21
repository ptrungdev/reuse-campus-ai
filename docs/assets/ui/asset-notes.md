> **Mockup lịch sử.** Các hình trong thư mục này minh họa bản đề xuất trước. Xem [giao diện MVP hiện hành](../../12-ui-ux-design.md).

# Nguồn và quy ước asset UI

**Tất cả là mockup/dữ liệu minh họa, chưa triển khai và chưa có kết quả thực nghiệm.**

- `dashboard-concept.png` và `review-concept.png`: tạo mới bằng công cụ `image_gen` tích hợp ngày 2026-12-11, không dùng ảnh tham chiếu vì phiên này không có tệp đính kèm. Ảnh vật tư trong ảnh UI cũng do AI tạo, không phải vật tư thật.
- Banner và các SVG: thiết kế vector trực tiếp cho hồ sơ, chữ có thể đối chiếu với đặc tả; không có JavaScript, font tải ngoài hoặc ảnh liên kết ngoài. Icon là nét vector minh họa, khi triển khai đề xuất Lucide.
- Không có logo trường, dữ liệu cá nhân, tài khoản thật hoặc số đo môi trường. Các số lượng và trạng thái chỉ để minh họa bố cục.
- PNG là concept thị giác: câu chữ hoặc navigation có thể sai lệch. Đặc biệt không dùng lời AI khẳng định “an toàn” trong ảnh làm kết luận chính thức; trạng thái theo `review-spec.svg` và tài liệu 07/09/10.
- Các SVG desktop dùng khung 1440px; `upload-mobile.svg` dùng khung 390px để thảo luận mobile, không chứng minh ứng dụng responsive đã được kiểm thử.

## Prompt tạo Dashboard (built-in image_gen)

```text
Use case: ui-mockup. Asset type: GitHub project proposal screen mockup. Primary request: a polished high-fidelity desktop dashboard screen for ReUse Campus, a Vietnamese campus surplus material reuse application. Wide 1536x1024 style, straight-on UI screenshot, no device frame. White and light gray background, emerald green sidebar, moss accents, clean modern SaaS, large readable Vietnamese labels. Left sidebar brand ReUse Campus, navigation Tổng quan, Kho vật tư, Đăng tải vật tư, Kiểm duyệt, Responsible AI, Lịch sử. Main title Tổng quan, visible top badge DRAFT and clear permanent banner DỮ LIỆU MINH HỌA – CHƯA CÓ KẾT QUẢ THỰC NGHIỆM. Four metric cards 24 Vật tư minh họa, 08 Chờ kiểm duyệt, 03 Cảnh báo, 12 Đã phê duyệt. Photorealistic thumbnails of cardboard sheets and plastic bottles, inventory table statuses. Right panel AI + RAG + Rule Engine + Con người with check steps, safety panel pin lithium bị phồng: ĐÃ CHẶN. No percentages for AI confidence, no CO2 claims, no personal names. Professional typography supports Vietnamese, generous whitespace, clear hierarchy, neat consistent line icons, accessible contrast. This is a workflow management application, not a chatbot.
```

## Prompt tạo màn kiểm duyệt (built-in image_gen)

```text
Use case: ui-mockup. Asset type: GitHub project proposal key MVP review screen. Primary request: high-fidelity desktop Vietnamese SaaS screen for ReUse Campus review of 20 clean cardboard sheets. Straight-on interface, wide 1536x1024, no device. Emerald sidebar brand and navigation, white gray canvas, professional eco dashboard. Permanent banner DỮ LIỆU MINH HỌA – ĐỀ XUẤT CHƯA TRIỂN KHAI. Title Kiểm duyệt phương án, status Chờ kiểm duyệt. Two-column balanced content. Left large realistic photo 20 cardboard sheets, material summary Bìa carton / 20 tấm / Theo khai báo: khô, sạch; proposed reuse cards Mô hình học tập, Hộp đựng tài liệu, Vật liệu trang trí, Đóng gói. Right stacked cards: Vì sao AI đề xuất, Nguồn RAG with DEMO-KB-001 – Tài liệu mẫu nội bộ, text Không phải quy định của trường; Rule Engine with Không phát hiện quy tắc chặn trên dữ liệu hiện có and Cần con người xác nhận; a reason textarea Lý do quyết định; bottom buttons Phê duyệt, Từ chối, Yêu cầu bổ sung. A safety notice AI hỗ trợ; người có thẩm quyền quyết định. Include visually distinct AI draft and human decision sections. No confidence scores, no real personal data. Crisp typography supporting Vietnamese, coherent icons, clean whitespace, strong visual hierarchy.
```

Đây là prompt kỹ thuật tiếng Anh để tái tạo asset; nội dung tài liệu phân tích và giao diện dự kiến dùng tiếng Việt. Không dùng CLI/API riêng để tạo ảnh, không cần khóa API trong repository. Ảnh cuối đã được sao chép vào chính thư mục này để các liên kết GitHub không phụ thuộc vị trí máy tạo ảnh.
