# 2026-12-04 — làm mới: `gout-co-can-uong-thuoc-suot-doi-khong`

Chọn bài này vì đây là bài cũ nhất (đăng 2026-10-22) chưa có file trong `blog-notes/refreshes/` và
chưa có `updatedDate`. Trước khi chọn, đã rà toàn bộ 112 bài trong `src/content/blog/` tìm vi phạm
guardrail (tên thuốc/hoạt chất kèm liều, lời khuyên tự tăng/giảm/ngừng/bỏ liều, chẩn đoán) —
không phát hiện vi phạm nào; các câu khớp mẫu "tự ý ngừng/tăng/giảm liều" đều là lời khuyên đúng
hướng (không được tự ý làm vậy, phải hỏi bác sĩ), nên ưu tiên 2 (bài cũ nhất chưa làm mới) được áp
dụng.

Đọc lại toàn bài cho thấy bài đã đạt hầu hết yêu cầu hiện tại: đoạn mở trả lời trực tiếp ~45 từ,
4 FAQ, 3 nguồn Vinmec đã có sẵn từ trước (không cần xác minh lại), mục "Khi nào nên hỏi bác sĩ,
dược sĩ", 3 link nội bộ tới các bài liên quan, không vi phạm guardrail, phần nhắc đến app chỉ một
đoạn ("Theo dõi đều để buổi tái khám...") và đúng với mô tả tính năng theo dõi liệu trình trong
`site.ts` (số liều đã uống/tổng liều, ngày tái khám đọc từ đơn vào lịch tuần). Thay đổi chính của
lần làm mới này: bổ sung frontmatter `feature: "theo-doi-lieu-trinh"` (trước đó thiếu, trang tính
năng liên quan cuối bài sẽ rơi về mặc định "Nhắc uống thuốc" theo luật từ khoá trong
`src/lib/blog-feature.ts`, trong khi nội dung bài thực chất nói về theo dõi tiến trình/tái khám —
`theo-doi-lieu-trinh` khớp đúng hơn và khớp với `ctaTitle`/`ctaDescription` đã có sẵn trong bài).
Đặt `updatedDate: 2026-12-04`. Không sửa nội dung thân bài, không đổi `publishDate`/`keyword`/
`segment`/slug/`ctaTitle`/`ctaDescription`. Không thêm nguồn mới (3 nguồn Vinmec cũ vẫn khớp nội
dung). Không thêm file backlog mới vì `blog-notes/backlog/` đã có 10 file (đủ mức tối thiểu 10).
