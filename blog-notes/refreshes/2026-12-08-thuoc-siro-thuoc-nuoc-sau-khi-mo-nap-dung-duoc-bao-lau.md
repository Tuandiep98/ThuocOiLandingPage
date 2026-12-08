# 2026-12-08 — làm mới: `thuoc-siro-thuoc-nuoc-sau-khi-mo-nap-dung-duoc-bao-lau`

Chọn bài này vì đây là bài cũ nhất (xuất bản 2026-10-26) chưa có `updatedDate` và chưa có file
nào trong `blog-notes/refreshes/`, không có bài nào vi phạm guardrail CLAUDE.md ở vòng rà soát lần
này (đã grep toàn bộ `src/content/blog/*.md` tìm các cụm "cam kết/hiệu quả 100%/chữa khỏi", claim
bác sĩ/dược sĩ biên soạn, lời khuyên tự đổi liều, chủ đề cấm, liều trẻ em/phụ nữ mang thai, claim
ứng dụng kiểm tra tương tác thuốc — không thấy vi phạm thật, các câu khớp mẫu đều đã có hedge đúng
("chưa chữa khỏi hẳn", "không kiểm tra tương tác thuốc", v.v.)). Bài này vốn đã khá đạt chuẩn (đoạn
mở trả lời trực tiếp ~48 từ, đủ 4 FAQ, có nguồn Vinmec, có mục "khi nào hỏi bác sĩ, dược sĩ", mục
pitch ứng dụng chỉ chiếm một đoạn cuối), nên thay đổi chính là: thêm frontmatter `feature:
"nhac-uong-thuoc"` (trước đây thiếu, nay khai báo rõ để khối "Tính năng liên quan" không phải suy
đoán từ keyword), thêm `updatedDate: 2026-12-08`, và thêm một liên kết nội bộ tới bài
`/blog/thuoc-nho-mat-sau-khi-mo-nap-dung-duoc-bao-lau/` (câu hỏi tương tự với dạng thuốc nhỏ mắt)
bên cạnh hai liên kết đã có. Đã gọi lại WebFetch nguồn Vinmec hiện có (han-su-dung-cua-thuoc) để
xác nhận trang còn sống và vẫn ủng hộ nội dung bài (ví dụ thuốc bột pha dung dịch có hạn dùng sau
khi mở ngắn hơn hạn in trên hộp) — không thêm nguồn mới nào chưa xác minh. Đã bổ sung 2 file backlog
mới (`uong-thuoc-xong-co-nen-nam-ngay-khong.md` thuộc cụm Uống thuốc đúng cách, và
`the-bao-hiem-y-te-het-han-chua-gia-han-kip-co-duoc-huong-bhyt-khi-di-kham-khong.md` thuộc cụm Đơn
thuốc & giấy tờ y tế), nâng tổng số file backlog từ 9 lên 11. Ghi chú thêm (không sửa gì): file
backlog cũ `blog-notes/backlog/giay-ra-vien-dung-de-lam-gi-co-thoi-han-bao-lau.md` trùng đúng slug
với bài đã xuất bản `giay-ra-vien-dung-de-lam-gi-co-thoi-han-bao-lau.md` (2026-12-05) — có vẻ routine
viết bài sáng hôm đó quên `git rm` file backlog tương ứng; để lại nguyên vì ngoài phạm vi routine
bảo trì tối.
