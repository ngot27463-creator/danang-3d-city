# Da Nang 3D City — Interactive 3D Map & Architectural Model

Mô hình 3D tương tác thành phố Đà Nẵng xây dựng bằng WebGL tự chứa trong một file HTML (`danang-3d-city.html`), không phụ thuộc CDN bên ngoài.

## 12 địa danh chính

- Cầu Rồng
- Cầu Sông Hàn
- Cầu Trần Thị Lý
- Nhà Thờ Con Gà (Nhà thờ Chính Tòa Đà Nẵng)
- Ngũ Hành Sơn
- Cầu Vàng — Bà Nà Hills
- Tượng Phật Linh Ứng (Bán đảo Sơn Trà)
- Bãi Biển Mỹ Khê
- Chợ Hàn
- Sun World Asia Park (Sun Wheel)
- Trung tâm Hành chính Đà Nẵng
- Bảo tàng Điêu khắc Chăm

## Tính năng tương tác

- Điều khiển camera 3D: xoay (chuột trái), di chuyển (chuột phải), phóng to/thu nhỏ (cuộn chuột) và hỗ trợ cảm ứng.
- Chuyển đổi chế độ **Ngày / Đêm**, bật/tắt **Nhãn địa danh**, **Hiệu ứng nước**, **Tự xoay**.
- La bàn định hướng đồng bộ với góc camera.
- Thanh chọn nhanh 12 địa danh để bay camera tới từng vị trí kèm thẻ thông tin.

## Cách chạy cục bộ

Mở trực tiếp [danang-3d-city.html](./danang-3d-city.html) trong trình duyệt hỗ trợ WebGL, hoặc phục vụ thư mục qua một máy chủ tĩnh bất kỳ (ví dụ `python -m http.server` / `npx serve`).
