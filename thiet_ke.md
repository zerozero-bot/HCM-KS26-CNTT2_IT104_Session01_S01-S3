# Kế hoạch trang (điền trước khi viết mã)
 
## Dàn ý
 
- Tiêu đề lớn nhất: Chi tiêu chung phòng ký túc xá 101 tháng 11
  - Mục lớn 1: Quy ước góp quỹ của phòng
    - Mục con (nếu có): không có
  - Mục lớn 2: Các khoản đã chi
  - Mục lớn 3: không có
 
## Lưới ô: Bảng chi tiêu
 
Ghi chữ của từng ô; ô gộp ghi rõ rộng mấy cột hoặc cao mấy hàng.
 
| Cột 1 | Cột 2 | Cột 3 | Số cột hàng chiếm |
|---|---|---|---|
| Khoản chi | Người ứng | Số tiền | 3 |
| Tiền điện | Duy (ô gộp, cao 2 hàng) | 420.000 đồng | 3 |
| Tiền nước | (ô "Duy" trải xuống) | 90.000 đồng | 3 (2 thẻ + 1 ô trải xuống) |
| Mạng internet | Quân | 200.000 đồng | 3 |
| Gạo | Đức (ô gộp, cao 2 hàng) | 150.000 đồng | 3 |
| Nước lọc | (ô "Đức" trải xuống) | 40.000 đồng | 3 (2 thẻ + 1 ô trải xuống) |
| Tổng cộng | 900.000 đồng (ô gộp, rộng 2 cột: cột 2 và 3) | | 3 |
| Mỗi người góp | 300.000 đồng (ô gộp, rộng 2 cột: cột 2 và 3) | | 3 |
 
## Bảng tự kiểm (ít nhất 4 dòng)
 
| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Mọi hàng chiếm đúng 3 cột (kể cả hàng có ô trải xuống) | Thẻ Elements, trình kiểm W3C | Cả 8 hàng đều chiếm 3 cột; W3C không báo cảnh báo về số cột |
| Mã HTML hợp lệ | Trình kiểm W3C | Lần 1: 1 lỗi "Stray end tag tbody" do đặt tfoot nằm trong tbody. Lần 2 (sau khi sửa): [điền sau khi chạy lại] |
| Tổng cộng và số tiền mỗi người khớp quy ước chia đều | Máy tính | Tổng đúng: 420.000 + 90.000 + 200.000 + 150.000 + 40.000 = 900.000. Mỗi người lệch: quy ước chia cho 8 người thì 900.000 ÷ 8 = 112.500, nhưng bảng ghi 300.000 (kết quả chia cho 3) |
| Hiển thị ở 390 px | Chế độ thiết bị của F12 | Không có thanh cuộn ngang, nội dung vừa khít bề rộng |
