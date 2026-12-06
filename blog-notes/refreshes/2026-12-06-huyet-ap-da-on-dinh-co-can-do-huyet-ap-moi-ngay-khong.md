# 2026-12-06 — làm mới: `huyet-ap-da-on-dinh-co-can-do-huyet-ap-moi-ngay-khong`

Chọn bài này vì đây là bài cũ nhất (`publishDate: 2026-10-24`) chưa có `updatedDate` và chưa có file
trong `blog-notes/refreshes/`, không nằm trong nhóm vi phạm guardrail (đã rà soát toàn bộ
`src/content/blog/` bằng các cụm từ cấm trước khi chọn, không thấy vi phạm nào cần ưu tiên hơn).
Nội dung bài vốn đã khá đầy đủ (câu trả lời trực tiếp mở đầu, FAQ, mục "khi nào nên hỏi bác sĩ,
dược sĩ", 1 nguồn Vinmec, 2 link nội bộ) nên thay đổi chính là: thêm `feature: theo-doi-lieu-trinh`
(tính năng theo dõi liệu trình/tiến trình đúng với nội dung bài — ghi lại chỉ số, ngày tái khám —
hơn là tính năng nhắc giờ uống mặc định mà `featureForPost` sẽ chọn nếu không khai báo tường minh)
và set `updatedDate: 2026-12-06`. Đã dùng WebFetch xác nhận lại nguồn Vinmec hiện có vẫn hỗ trợ đúng
nội dung đã trích trong bài (tần suất đo khác nhau giữa người khỏe mạnh và người đang điều trị tăng
huyết áp) — không thêm nguồn mới vì tìm kiếm trong phiên không xác nhận được văn bản chính thức nào
của Bộ Y tế nêu số lần đo cụ thể mỗi ngày. Không sửa `publishDate`, `keyword`, `segment`,
`ctaTitle`/`ctaDescription`. Bổ sung backlog: 2 file mới —
`don-thuoc-bi-ghi-sai-ten-thuoc-lieu-dung-phai-lam-sao.md` (cụm Đơn thuốc & giấy tờ y tế) và
`tai-kham-benh-man-tinh-dinh-ky-bao-lau-mot-lan.md` (cụm Thói quen dùng thuốc cho bệnh mạn tính) —
nâng tổng số file trong `blog-notes/backlog/` từ 9 lên 11.
