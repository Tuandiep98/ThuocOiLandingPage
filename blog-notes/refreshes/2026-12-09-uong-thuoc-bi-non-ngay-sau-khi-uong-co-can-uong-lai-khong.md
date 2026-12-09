# 2026-12-09 — làm mới: `uong-thuoc-bi-non-ngay-sau-khi-uong-co-can-uong-lai-khong`

Chọn bài này theo đúng thứ tự ưu tiên của CLAUDE.md: không phát hiện bài nào vi phạm guardrail ở
vòng rà soát toàn bộ `src/content/blog/*.md` lần này (grep tên thuốc/liều mg cụ thể, cụm "tự ý
ngừng/giảm/tăng liều", claim bác sĩ/dược sĩ biên soạn bài, chủ đề cấm — tất cả các kết quả khớp mẫu
đều là trích dẫn nguồn ngoài hoặc lời khuyên đúng hướng "không tự ngừng thuốc", không phải vi phạm
thật), nên chọn bài cũ nhất (xuất bản 2026-10-27) chưa có `updatedDate` và chưa có file trong
`blog-notes/refreshes/`.

Bài này vốn đã khá đạt chuẩn: đoạn mở trả lời trực tiếp trong ~55 từ, đủ 4 FAQ, có mục "Khi nào nên
hỏi bác sĩ, dược sĩ hoặc đi khám", phần pitch ứng dụng chỉ chiếm một đoạn cuối (có nguồn gốc từ
`site.ts`, tính năng `theo-doi-lieu-trinh` — ghi nhận liều đã uống và xuất báo cáo PDF/CSV), và đã
có 1 nguồn Vinmec cùng 2 liên kết nội bộ. Thay đổi trong lần làm mới này:

- Thêm `updatedDate: 2026-12-09`.
- Đọc lại (fetch) nguồn Vinmec hiện có để xác nhận nội dung vẫn khớp — bài gốc của Vinmec có nêu
  tên một số thuốc cụ thể kèm mốc thời gian (ví dụ azithromycin, digoxin...) nhưng bài trên site đã
  chủ động không nêu tên thuốc cụ thể nào, đúng guardrail.
- Thêm nguồn thứ hai đã fetch và xác nhận trong phiên này: "Dấu hiệu cơ thể bạn đang mất nước" —
  Vinmec (`https://www.vinmec.com/vie/bai-viet/dau-hieu-co-ban-dang-mat-nuoc-vi`).
- Sửa lại câu liệt kê dấu hiệu mất nước trong mục "Khi nào nên hỏi bác sĩ..." để khớp đúng với nội
  dung đã xác nhận ở nguồn mới (đi tiểu rất ít/nước tiểu sậm màu, khô miệng, đau đầu, chóng mặt) —
  nguồn không nêu "rất khát" hay "môi khô" như câu cũ, nên đã bỏ hai chi tiết chưa xác minh được đó.

Backlog: thêm 3 file mới vào `blog-notes/backlog/` (đã xác nhận nhu cầu tìm kiếm qua WebSearch cho
cả ba, không trùng ý định với bài hoặc mục backlog đã có):
`ket-qua-xet-nghiem-mau-co-gia-tri-bao-lau-truoc-khi-tai-kham.md`,
`quen-uong-thuoc-sat-bo-mau-thieu-mau-thieu-sat-co-can-uong-bu-khong.md`,
`trao-nguoc-da-day-man-tinh-quen-uong-thuoc-co-sao-khong.md`. Không sửa, không xoá file backlog nào
đã có.
