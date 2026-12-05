# 2026-12-05 — làm mới: `thuoc-vien-sui-pha-xong-de-duoc-bao-lau`

Chọn bài này vì là bài cũ nhất (đăng 2026-10-23) chưa có file trong `blog-notes/refreshes/` và
chưa có `updatedDate`. Nội dung bài đã đạt hầu hết yêu cầu từ trước (đoạn trả lời trực tiếp 40–60
từ ngay đầu bài, đủ 4 câu hỏi `faqs`, có mục "Khi nào nên hỏi bác sĩ, dược sĩ", 2 link nội bộ, phần
nhắc đến app chỉ nằm ở một mục cuối bài, không vi phạm guardrail nào khi đọc lại toàn bài) — không
cần sửa nội dung thân bài. Thay đổi trong lần làm mới này:

- Thêm `feature: "nhac-uong-thuoc"` vào frontmatter (bài cũ chưa khai báo tường minh; khớp với quy
  tắc suy luận theo từ khoá trong `src/lib/blog-feature.ts` vì không khớp các cụm gia đình/đơn
  thuốc/tái khám).
- Thêm `updatedDate: 2026-12-05`.
- Đã tìm nguồn chính thức (WebSearch) để xác minh thêm việc "không pha viên sủi trước để dành" và
  cách bảo quản — không tìm được nguồn tiếng Việt thuộc Bộ Y tế/Cục Quản lý Dược/WHO/bệnh viện lớn
  xác nhận trực tiếp nội dung này trong phiên (chỉ ra các trang nhà thuốc thương mại và tài liệu
  NHS Anh, không thuộc danh sách nguồn được phép), nên **không thêm `sources`** — giữ đúng nguyên
  tắc chỉ dùng nguồn đã xác minh trong phiên.
- Không thêm file backlog mới: `blog-notes/backlog/` đã có đủ 10 file, đạt mức tối thiểu yêu cầu.

`npx astro check` và `npm run build` đều sạch (0 lỗi) với stub Supabase tạm trên 127.0.0.1:8765 vì
`SUPABASE_URL` không được set sẵn trong phiên này (chỉ có `SUPABASE_ANON_KEY`).
