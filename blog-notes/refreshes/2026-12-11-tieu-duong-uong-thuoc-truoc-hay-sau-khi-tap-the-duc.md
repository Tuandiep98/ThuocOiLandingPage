# 2026-12-11 — làm mới: `tieu-duong-uong-thuoc-truoc-hay-sau-khi-tap-the-duc`

Quét toàn bộ `src/content/blog/` cho vi phạm guardrail (tên thuốc/hoạt chất kèm liều hoặc chỉ định,
lời khuyên tự đổi liều, chẩn đoán, chủ đề cấm, số liệu bịa, ngụ ý bác sĩ/dược sĩ viết/duyệt) bằng các
mẫu tìm kiếm có chủ đích (`mg`, "hướng thần"/"an thần"/"phá thai"/"giảm cân"/"cường dương",
"cam kết"/"hiệu quả 100"/"chữa khỏi") — không tìm thấy vi phạm mới; mọi kết quả khớp đều là ngữ cảnh
an toàn (câu hỏi FAQ "có chữa khỏi hẳn không" trả lời là không rồi dẫn về theo dõi lâu dài, hoặc nhắc
tên nhóm thuốc chung như "thuốc an thần" trong bài về tương tác rượu/trà-cà phê chứ không hướng dẫn
liều). Vì vậy chuyển sang ưu tiên 2: bài cũ nhất theo `publishDate` chưa có file trong
`blog-notes/refreshes/` và chưa có `updatedDate` — là bài `tieu-duong-uong-thuoc-truoc-hay-sau-khi-tap-the-duc`
(đăng 2026-10-29; mọi bài đăng trước ngày này đã có `updatedDate` hoặc đã có file làm mới).

Bài này đã đạt hầu hết chuẩn hiện hành (đoạn mở trả lời trực tiếp ~59 từ, FAQ 4 câu, 4 nguồn Vinmec/
Tâm Anh có từ trước — đã kiểm tra lại cả 4 URL trong phiên này, tất cả vẫn trả về 200 và còn đúng nội
dung trích dẫn, nên giữ nguyên, không fetch nguồn mới vì không tìm được trang chính thức (moh.gov.vn/
who.int) nói riêng về tập thể dục và hạ đường huyết để thay thế — các kết quả tìm được chỉ là báo/
nhà thuốc dẫn lại hướng dẫn Bộ Y tế, không phải trang gốc, nên không đưa vào `sources`; có mục "Khi
nào nên hỏi bác sĩ, dược sĩ"; 2 link nội bộ còn đúng slug; chỉ 1 mục nhắc app, nội dung khớp
`site.ts`). Thay đổi nội dung: thêm một gạch đầu dòng trong mục "Thói quen giúp tập an toàn hơn" —
nhắc đo lại đường huyết trước khi ngủ sau buổi tập nặng/kéo dài, nối tiếp claim đã có nguồn Vinmec
("tác động giảm đường huyết có thể kéo dài khoảng 24 giờ") thành một hành động cụ thể hơn là chỉ nêu
sự kiện. Set `updatedDate: 2026-12-11`.

Không bổ sung backlog mới — `blog-notes/backlog/` hiện có 11 file, đã trên mức tối thiểu 10.
