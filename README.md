# XFILIATE — Website bàn giao

Landing page tĩnh cho XFILIATE, tối ưu cho desktop và mobile. Dự án không cần cài đặt package hay build tool.

## Mở và chạy

- Mở trực tiếp `index.html` bằng trình duyệt để xem bản offline.
- Để preview qua local server, mở thư mục dự án bằng một web server bất kỳ rồi truy cập `index.html`.

## Cấu trúc chính

- `index.html`: Toàn bộ giao diện, CSS và JavaScript tương tác.
- `assets/`: Hình ảnh, video nền, icon Liquid Glass, font Việt hoá và logo đối tác.
- `assets/fonts/`: Font Ubuntu Việt hoá và SVN Monument dùng trong nhận diện.
- `assets/partners/`: Logo thương hiệu dùng ở phần Đối tác chiến lược.
- `assets/icons-liquid/`: Bộ icon Liquid Glass.
- `scripts/generate-social-preview.mjs`: Script tạo ảnh preview khi chia sẻ liên kết.
- `option-a/`: Bản Option A được lưu lại để tham khảo.

## Lưu ý khi phát triển tiếp

- Website hiện dùng đường dẫn tương đối (`assets/...`), vì vậy cần giữ nguyên cấu trúc thư mục khi triển khai.
- Hero có video `assets/hero-bg.mp4`; nên giữ file này cùng thư mục assets để tránh mất nền.
- Các hiệu ứng chuột, chat support, carousel/logo marquee và responsive đều nằm trực tiếp trong `index.html`.
- Khi thay hình ảnh, ưu tiên giữ tên file hoặc cập nhật lại đường dẫn trong `index.html`.
