# Trang giới thiệu lớp học (site độc lập)

Cấu trúc:
- `index.html` — nội dung trang
- `css/style.css` — toàn bộ giao diện (màu, font, bố cục)
- `fonts/` — font Gustavo (tự host, có dấu tiếng Việt)
- `favicon.svg` — biểu tượng tab

Cần sửa trong `index.html`:
1. Instagram: tìm `USERNAME` (2 chỗ) → tên Instagram của bạn (không có @).
1. Số WhatsApp: tìm `84000000000` (4 chỗ) → số của bạn, dạng quốc tế, không có dấu + hay số 0 đầu. Ví dụ `84901234567`.
2. Phần About me: tên, đoạn giới thiệu, ảnh (bỏ ảnh vào thư mục `images/`, rồi thay dòng `<div class="photo">…</div>` bằng `<div class="photo"><img src="images/hanh.jpg" alt="Hạnh"></div>`).
3. Thẻ lớp học (Small group / Private / Pair): số buổi, số người, học phí.

Chạy thử: mở `index.html` trực tiếp, hoặc `python3 -m http.server` trong thư mục này.
Đưa lên mạng: tải cả thư mục lên Netlify / Cloudflare Pages / GitHub Pages, không cần build.
