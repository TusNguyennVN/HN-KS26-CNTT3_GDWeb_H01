# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Nguyễn Ngọc Tú
- **Lớp:**HN-KS26-CNTT3
- **Link repository:**https://github.com/TusNguyennVN/HN-KS26-CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://claude.ai/share/bb46e23d-b078-47a3-af80-2043abf88399

## 4.7. Responsive mobile-first
 
> Chấm trực tiếp trên file luami/css/style.css.
 
- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px
 
## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)
 
| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng ảnh bị cố định cao 300px nên méo, sai tỉ lệ. Ví dụ ở 390px banner thành 351x300px (đúng tỉ lệ phải là 351x117px), nhìn bị kéo cao. | Đổi thành `img { max-width: 100%; height: auto; }` |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị px nên trình duyệt bỏ qua cả khối. Từ 768px trở lên header vẫn xếp dọc; từ 768px đến 1023px mỗi hàng vẫn chỉ có 1 thẻ thay vì 2. | Thêm đơn vị: `@media (min-width: 768px)` |
| 3 | Khối `@media (min-width: 1024px)` đặt trước khối `@media (min-width: 768)` | Khi đã sửa lỗi 2, từ 1024px cả hai khối đều đúng điều kiện, khối 768px viết sau nên ghi đè `flex-basis: 31%` bằng `48%`. Ở 1280px chỉ có 2 thẻ mỗi hàng thay vì 3. | Đặt khối 768px trước, khối 1024px sau (truy vấn nhỏ trước, lớn sau) |
 
## 4.9. Kiểm chứng bằng DevTools
 
### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)
 
| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Không |
| 768px | 2 | 331.77 | Không |
| 1280px | 3 | 357.11 | Không |
 
Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:
 
Số đo cuối cùng khớp yêu cầu Mục 4.7. Trước khi sửa, cả 6 thẻ nằm trên một hàng và trang bị cuộn ngang, nguyên nhân là `.card-list` thiếu `flex-wrap: wrap` và ảnh chưa có `max-width: 100%`.