# Nhật ký giữ - sửa - loại bỏ: trang Mũ Xinh Đi Học

Họ tên: Phạm Trung Hiếu
Lớp: D25TXCN07-B

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.product-grid { display: flex; flex-wrap: wrap; gap: 16px; }` (`css/style.css`, dòng 110–114) | Giữ | Lưới là hộp linh hoạt có xuống dòng, khoảng cách đặt ở hộp cha như yêu cầu | Chế độ thiết bị: 390 px một thẻ/dòng; 768 px hai thẻ/dòng; 1280 px ba thẻ/dòng; khoảng cách đo được 16 px |
| `img { max-width: 100%; height: auto; }` (`css/style.css`, dòng 27–30) và `width="480" height="360"` trên 6 thẻ `<img>` (`index.html`) | Giữ | Ảnh co giãn theo hộp chứa và giữ đúng tỷ lệ 4:3, không méo hay tràn ngang | `kiem_tra.py` đạt mục ảnh giữ chỗ và co giãn; DevTools ở 390 px không có thanh cuộn ngang |
| `<button class="menu-button" type="button">Menu</button>` (`index.html`, dòng 15) và `.menu-button` (`css/style.css`, dòng 47–58, 181–183) | Loại bỏ | Không dùng JavaScript nên bấm nút Menu ở điện thoại không có tác dụng; yêu cầu đòi menu luôn hiện | `kiem_tra.py` báo lỗi `<button>` phải có `type="submit"` hoặc `type="reset"`; bấm ở 390 px không phản hồi |
| `.main-nav { display: none; }` (`css/style.css`, dòng 60–62) và `.main-nav { display: block; }` trong `@media (min-width: 768px)` (dòng 177–179) | Sửa | Đổi thành `display: block;` ở quy tắc gốc và xóa khai báo thừa trong khối 768 px để menu 4 liên kết luôn hiện trên điện thoại | Trước sửa: ở 390 px Computed `display: none`; sau sửa: `display: block`, hiện đủ 4 liên kết xếp dọc |
| `.filter-panel { display: block; }` trong `@media (min-width: 768px)` (`css/style.css`, dòng 185–187) | Sửa | Chuyển sang khối `@media (min-width: 1024px)` vì yêu cầu ghi khung lọc vẫn ẩn ở 768 px và chỉ hiện từ 1024 px | Trước sửa: ở 768 px Computed `display: block`; sau sửa: ở 768 px `display: none`, ở 1024 px và 1280 px `display: block`, rộng 220 px |
| `.add-link { padding: 4px 10px; }` (`css/style.css`, dòng 130–139) | Sửa | Tăng lên `padding: 11px 10px;` để vùng chạm nút "Thêm vào giỏ" đạt chiều cao tối thiểu 44 px | Trước sửa: đo ở 390 px cao ~30,4 px; sau sửa: cao ~44,4 px (`11 + 11 + 22,4`) |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools | So với yêu cầu |
|---|---|---|---|---|
| Nút `menu-button` cần JS và `type="button"` (`index.html`, dòng 15; `css/style.css`, dòng 47–58) | thấy | không | thấy | thấy |
| `.main-nav` bị ẩn (`display: none`) ở điện thoại (`css/style.css`, dòng 60–62) | không | không | thấy | thấy |
| `.filter-panel` hiện sớm ở 768 px (`css/style.css`, dòng 185–187) | không | không | thấy | thấy |
| Nút `.add-link` thấp hơn 44 px (`css/style.css`, dòng 132) | không | không | thấy | thấy |

## Việc dùng AI

- Tôi đã hỏi: Nhờ phân tích các lỗi trong `index.html`, `css/style.css` so với `yeu_cau_gui_ai.md` và gợi ý nội dung nhật ký.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ việc bỏ nút `menu-button`, bật `.main-nav` ở quy tắc gốc, chuyển `.filter-panel { display: block; }` sang `@media (min-width: 1024px)` và tăng `padding` của `.add-link` lên `11px 10px`. Đã kiểm chứng lại bằng `python kiem_tra.py`, W3C Validator và DevTools ở 390, 768, 1024, 1280 px.
- Đề xuất tôi loại, và vì sao: Không có.
