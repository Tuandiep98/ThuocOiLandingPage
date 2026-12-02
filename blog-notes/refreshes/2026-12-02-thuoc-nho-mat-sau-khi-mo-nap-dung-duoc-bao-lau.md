# 2026-12-02 — làm mới: `thuoc-nho-mat-sau-khi-mo-nap-dung-duoc-bao-lau`

Chọn bài này vì đây là bài cũ nhất (`publishDate: 2026-10-20`) chưa có file trong
`blog-notes/refreshes/` và chưa có `updatedDate` — rà soát nhanh toàn bộ `src/content/blog/` (grep
tên thuốc/liều cụ thể đi kèm hàm lượng, cụm từ ngụ ý tác giả/biên soạn là bác sĩ hoặc dược sĩ) không
tìm thấy bài nào vi phạm guardrail rõ ràng, nên ưu tiên theo thứ tự 2 (bài cũ nhất chưa làm mới).
Nội dung bài đã đạt hầu hết yêu cầu từ trước (đoạn mở trả lời trực tiếp 60 từ, có `faqs` (4 câu), có
`sources` (2 bài Vinmec, đã kiểm tra lại cả hai URL vẫn trả về 200), có mục "Khi nào nên hỏi bác sĩ,
dược sĩ", phần nhắc tới app chỉ chiếm một mục nhỏ ở cuối, không quá 1/4 bài), nên lần làm mới này
tập trung vào phần duy nhất còn thiếu: thêm frontmatter `feature: "theo-doi-lieu-trinh"` (tính năng
Theo dõi liệu trình khớp với phần pitch cuối bài — đếm số lần đã nhỏ thực tế so với tổng số liều của
cả liệu trình — đúng quy tắc CLAUDE.md yêu cầu bài làm mới phải khai báo tường minh tính năng liên
quan nhất). Đặt `updatedDate: 2026-12-02`. Không thêm `sources` mới và không sửa nội dung thân bài
vì nội dung hiện tại đã chính xác, có căn cứ trong `src/data/site.ts` và không có vấn đề guardrail.

Backlog: không bổ sung file mới vì `blog-notes/backlog/` đã có 12 file, trên mức tối thiểu 10 file
theo yêu cầu.
