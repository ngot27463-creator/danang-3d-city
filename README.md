# Da Nang 3D City — Interactive 3D Map & Architectural Model

Mô hình 3D tương tác chi tiết của thành phố Đà Nẵng, xây dựng bằng động cơ WebGL2/WebGL1 thuần tự chứa 100% trong một file HTML ([danang-3d-city.html](./danang-3d-city.html)), không phụ thuộc CDN bên ngoài.

## Điểm nổi bật

- **Đồ họa & địa hình**:
  - Động cơ WebGL2/WebGL1 tự chứa (`Uint16Array` batching `<= 65,535` đỉnh, không cấp phát GPU buffer mỗi khung hình), đổ bóng Blinn-Phong, phát sáng ban đêm (emissive) và mặt nước shader có hiệu ứng sóng & độ sâu bờ biển.
  - Địa hình phân tầng cao độ `180×150` mô phỏng sông Hàn, nhánh Cẩm Lệ, vịnh Đà Nẵng, biển Đông & bãi biển Mỹ Khê, bán đảo Sơn Trà, đồng bằng Ngũ Hành Sơn và khối núi Bà Nà; kèm mạng lưới đường phố, cụm tòa nhà đô thị/ven biển, cây xanh và thuyền du lịch.
- **Độ chính xác địa lý tương đối**:
  - Trật tự cầu Bắc–Nam trên sông Hàn: **Cầu Sông Hàn** → **Cầu Rồng** → **Cầu Trần Thị Lý**.
  - Phân bố vùng: Bãi Biển Mỹ Khê (Đông), Bán đảo Sơn Trà & Tượng Phật Linh Ứng (Đông Bắc), Ngũ Hành Sơn (Đông Nam), Bà Nà Hills & Cầu Vàng (Tây / Tây Nam).

## 12 địa danh kiến trúc chi tiết

1. **Cầu Rồng** — 5 nhịp vòm thép vàng, đầu rồng hướng Đông, đuôi sen, hiệu ứng phun lửa/nước và đèn LED ban đêm.
2. **Cầu Sông Hàn** — Trụ quay trung tâm và tháp dây văng chữ H.
3. **Cầu Trần Thị Lý** — Tháp nghiêng 12° chữ Y ngược tạo dáng cánh buồm.
4. **Nhà Thờ Con Gà** — Kiến trúc Gothic hồng phấn, cửa sổ hoa hồng, tháp chuông, thánh giá và gà trống đỉnh tháp.
5. **Ngũ Hành Sơn** — 5 ngọn núi đá vôi, cổng Tam Quan, chùa Tam Thai và tháp Xá Lợi 7 tầng.
6. **Cầu Vàng — Bà Nà Hills** — Hai bàn tay rêu phong nâng cầu cong 136°, Làng Pháp và tuyến cáp treo.
7. **Tượng Phật Linh Ứng** — Bậc thang nghi lễ, đài sen, tượng Quan Thế Âm, hào quang và chùa Linh Ứng trên bán đảo Sơn Trà.
8. **Bãi Biển Mỹ Khê** — Dù/ghế tắm nắng, chòi cứu hộ, rặng dừa và bọt sóng ven bờ.
9. **Chợ Hàn** — Khu chợ 2 tầng mái ngói và các sạp hàng.
10. **Sun World Asia Park** — Cổng Mặt Trời, tàu lượn và vòng quay Sun Wheel 24 nan cùng cabin xoay thời gian thực.
11. **Trung tâm Hành chính Đà Nẵng** — Tháp "trái bắp" kính xanh với 18 gân trắng vươn lên đỉnh hoa sen.
12. **Bảo tàng Điêu khắc Chăm** — Kiến trúc chữ U, mái bậc thang Champa và bệ tượng sa thạch.

## Điều khiển tương tác

- **Camera**: Kéo chuột trái để xoay, kéo chuột phải để di chuyển (pan), cuộn chuột để zoom (hỗ trợ cảm ứng xoay & pinch-zoom).
- **Chế độ hiển thị**: Chuyển **Ngày / Đêm**, bật/tắt **Nhãn địa danh**, **Hiệu ứng nước**, **Tự xoay**, nút **Toàn cảnh** và **La bàn** đồng bộ hướng camera.
- **Khám phá nhanh**: Nhấn vào bất kỳ địa danh nào trên thanh điều hướng để bay camera tới góc nhìn tối ưu và xem thẻ thông tin chi tiết.

## Cách chạy cục bộ

Mở trực tiếp [danang-3d-city.html](./danang-3d-city.html) bằng trình duyệt hỗ trợ WebGL, hoặc phục vụ qua máy chủ tĩnh cục bộ (ví dụ `npx serve .` hoặc `python -m http.server`).
