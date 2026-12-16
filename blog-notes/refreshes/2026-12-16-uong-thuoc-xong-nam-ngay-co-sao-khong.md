# 2026-12-16 — làm mới: `uong-thuoc-xong-nam-ngay-co-sao-khong`

Chọn bài này vì đây là bài cũ nhất (`publishDate: 2026-11-03`) chưa có file nào trong
`blog-notes/refreshes/` và chưa có `updatedDate` — quét toàn bộ 124 bài trong `src/content/blog/`
theo các mẫu vi phạm guardrail (tên thuốc/hoạt chất kèm liều, lời khuyên tự đổi liều, chủ đề cấm,
nhận là bác sĩ/dược sĩ biên soạn, số liệu bịa) không phát hiện vi phạm nào, nên routine đi theo ưu
tiên 2. Bài vốn đã đạt gần hết yêu cầu định dạng (đoạn mở đầu trả lời trực tiếp ~55 từ, 4 FAQ, 3
nguồn Vinmec/Tâm Anh, mục "Khi nào nên hỏi bác sĩ, dược sĩ", mục nhắc app ở đúng một phần cuối).
Đã gọi lại (fetch) cả 3 nguồn trong `sources` để xác nhận vẫn đúng nội dung trích dẫn (tư thế ngồi/
đứng thẳng ít nhất 30 phút, uống kèm 150–250ml nước, người cao tuổi nhu động thực quản yếu hơn,
triệu chứng có thể xuất hiện sau 24–48 giờ) — không có thay đổi nào cần sửa. Thêm `updatedDate:
2026-12-16` và thêm một liên kết nội bộ mới tới bài `/blog/uong-thuoc-bi-nghen-mac-o-co-hong-phai-lam-sao/`
(xuất bản sau, 2026-12-01, chưa tồn tại khi viết bài gốc) ở mục dấu hiệu thuốc mắc lại, vì đây là
bài liên quan trực tiếp đến tình huống nghẹn ngay lúc uống. Không thêm `sources` mới vì không có gì
cần bổ sung. Đã bổ sung 3 file backlog mới (`an-uong-that-thuong-ngay-tet-co-can-doi-gio-uong-thuoc-khong`,
theo mùa Tết đang trong mùa; `don-thuoc-bao-hiem-y-te-co-mua-duoc-o-nha-thuoc-tu-nhan-ben-ngoai-khong`,
cụm đơn thuốc & giấy tờ y tế; `dau-nua-dau-man-tinh-uong-thuoc-du-phong-deu-dan-quen-lieu`, cụm
thói quen bệnh mạn tính) để nâng tổng số file backlog từ 10 lên 13, vì trong lúc rà soát phát hiện
2/10 file backlog hiện có thực chất đã trùng (không còn dùng được): `giay-ra-vien-dung-de-lam-gi-co-thoi-han-bao-lau.md`
trùng đúng slug một bài đã đăng ngày 2026-12-05 (có vẻ routine viết bài hôm đó quên `git rm` file
backlog), và `uong-thuoc-xong-co-nen-nam-ngay-khong.md` trùng ý định với chính bài được làm mới lần
này (đã đăng từ 2026-11-03). Routine bảo trì không được sửa/xoá file backlog đã có theo
`blog-notes/README.md`, nên hai file này vẫn còn nguyên — ghi chú lại đây để người dùng cân nhắc
dọn trong phiên làm việc trực tiếp.
