# Trang giới thiệu lớp học (site độc lập)

Cấu trúc:
- `index.html` — nội dung trang
- `css/style.css` — toàn bộ giao diện (màu, font, bố cục)
- `fonts/` — font Gustavo (tự host, có dấu tiếng Việt)
- `favicon.svg` — biểu tượng tab

Cần sửa trong `index.html`:
1. Số WhatsApp: tìm `84000000000` (3 chỗ) → số của bạn, dạng quốc tế, không có dấu + hay số 0 đầu. Ví dụ `84901234567`.
2. Link kênh WhatsApp: thay `https://whatsapp.com/channel/XXXXXXXX`.
3. Phần About me: tên, đoạn giới thiệu, "X years teaching", ảnh (thay khối `.photo` bằng `<img src="images/ten-anh.jpg" alt="...">`).
4. Thẻ lớp học (Small group / Private / Pair): số buổi, số người, học phí.

Chạy thử: mở `index.html` trực tiếp, hoặc `python3 -m http.server` trong thư mục này.
Đưa lên mạng: tải cả thư mục lên Netlify / Cloudflare Pages / GitHub Pages, không cần build.
