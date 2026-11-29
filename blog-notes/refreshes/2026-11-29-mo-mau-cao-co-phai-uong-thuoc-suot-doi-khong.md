# 2026-11-29 — làm mới: `mo-mau-cao-co-phai-uong-thuoc-suot-doi-khong`

Quét `src/content/blog/` cho vi phạm guardrail (tên thuốc/hoạt chất kèm liều hoặc chỉ định, lời
khuyên tự đổi liều, chẩn đoán, chủ đề cấm, số liệu bịa, ngụ ý bác sĩ/dược sĩ viết/duyệt) bằng các
mẫu tìm kiếm có chủ đích (mg, tên hoạt chất phổ biến, "cam kết"/"chữa khỏi", "tăng/giảm/gấp đôi liều",
"tự ý ngừng/đổi") — không tìm thấy vi phạm nào mới; các kết quả khớp đều là ngữ cảnh an toàn (tên
nguồn trích dẫn trong `sources`, hoặc câu khuyên không tự đổi liều). Vì vậy chuyển sang ưu tiên 2:
bài cũ nhất theo `publishDate` chưa có file trong `blog-notes/refreshes/` và chưa có `updatedDate` —
là bài `mo-mau-cao-co-phai-uong-thuoc-suot-doi-khong` (đăng 2026-10-17; bài `tang-huyet-ap-co-phai-uong-thuoc-suot-doi-khong`
già hơn đã được làm mới hôm 2026-11-28).

Bài này đã đạt hầu hết chuẩn hiện hành (đoạn mở trả lời trực tiếp ~56 từ, FAQ 4 câu, nguồn Vinmec đã
có từ trước và vẫn phù hợp nội dung, có mục "Khi nào nên hỏi bác sĩ, dược sĩ", 2 link nội bộ, chỉ 1
mục nhắc app) — không cần sửa nội dung thân bài. Thay đổi: thêm `feature: "theo-doi-lieu-trinh"`
(bài nói về theo dõi tỉ lệ liều đã uống và lịch tái khám/xét nghiệm đọc từ đơn — khớp đúng tính năng
Theo dõi liệu trình trong `site.ts`, tránh suy luận mặc định "nhắc uống thuốc" của
`src/lib/blog-feature.ts` khi bài không khai `feature` và văn bản không khớp regex nào), và set
`updatedDate: 2026-11-29`. Không thêm `sources` mới (2 nguồn Vinmec có từ trước vẫn đúng với nội
dung, không fetch lại).

Bổ sung backlog 2 mục mới (đã xác nhận nhu cầu tìm kiếm thật qua WebSearch trong phiên, không trùng
bài/backlog đã có): `uong-thuoc-bi-nghen-mac-o-co-hong-phai-lam-sao` (cụm Uống thuốc đúng cách — xử
lý an toàn khi viên thuốc mắc ở cổ/thực quản lúc nuốt, chưa bài nào nói về tình huống này) và
`quen-uong-thuoc-chong-dong-mau-lam-sao-nho-deu` (cụm Thói quen dùng thuốc mạn tính — theo mẫu các
bài "cách nhớ uống thuốc X mỗi ngày" đã có, cho người dùng thuốc chống đông). Nâng backlog từ 10 lên
12 file.
