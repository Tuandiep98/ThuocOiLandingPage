# 2026-12-07 — làm mới: `uong-thuoc-ma-khong-co-nuoc-nuot-khan-co-hai-khong`

Chọn bài này vì đây là bài cũ nhất (publishDate 2026-10-25) chưa có file trong `blog-notes/refreshes/`
và chưa có `updatedDate`, không có bài nào vi phạm guardrail cần sửa trước. Nội dung bài đã khá đầy
đủ (câu trả lời trực tiếp 56 từ ở đầu, có `faqs`, có `sources` đã xác minh, có mục "Khi nào nên hỏi
bác sĩ, dược sĩ", có 2 link nội bộ) nên thay đổi chính là: thêm `feature: nhac-uong-thuoc` (bài còn
thiếu field này) và `updatedDate: 2026-12-07`; sửa đoạn giới thiệu app (CTA) vì câu cũ ngụ ý thông
báo nhắc uống thuốc hiển thị tên thuốc/cách dùng ngay trên thông báo — điều này không khớp với
`featurePages` (`nhac-uong-thuoc`) trong `src/data/site.ts`, nơi nói rõ thông báo trên màn hình khoá
chỉ hiện nội dung chung để bảo vệ quyền riêng tư, chi tiết chỉ hiện khi mở ứng dụng (ở màn hình xác
nhận sau khi quét đơn). Đã sửa lại để đúng với thực tế sản phẩm. Không thêm `sources` mới; nguồn
Vinmec hiện có đã được tải lại và xác nhận vẫn đúng nội dung trích dẫn (lượng nước tối thiểu 150 ml,
lý tưởng 250 ml; giữ tư thế thẳng ít nhất 30 phút) trong phiên này. `blog-notes/backlog/` đã có đủ
10 file nên không thêm file backlog mới trong lần làm mới này.
