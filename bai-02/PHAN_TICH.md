# Phân tích và thiết kế: sơ đồ ghế CGV

## 1. Input / Output
| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Bẫy |
|---|---|---|---|
| Xem sơ đồ | Chọn `1` | Sơ đồ ghế và `Còn trống a/n ghế` | Không |
| Đặt ghế | Chọn `2`, tên ghế | `Đã đặt ghế C5.` | Ghế sai, ngoài phòng, đã đặt |
| Hủy ghế | Chọn `3`, tên ghế | `Đã hủy ghế C5.` | Ghế sai, ngoài phòng, chưa đặt |
| Tìm khối | Chọn `4`, số người 1-10 | `Gợi ý: A5 đến A7` hoặc thông báo hết ghế | Số không hợp lệ |
| Thoát | Chọn `5` | `Chúc quý khách xem phim vui vẻ!` | Lựa chọn 1-5 sai |

## 2. Luồng chương trình
Tạo phòng mẫu; lặp menu; đọc lựa chọn; gọi hàm nghiệp vụ; bắt `ValueError` và in `Lỗi: <thông báo>`. Chọn 5 thì kết thúc.

## 3. Sơ đồ tham chiếu; kiểm chứng bằng is
`[["."] * 3] * 2` tạo hai phần tử cùng tham chiếu: hàng 0 và hàng 1 là cùng một list.
Cách mới `[["." for _ in range(cols)] for _ in range(rows)]` tạo một list độc lập cho từng hàng. Kiểm tra `hall[0] is hall[1]` phải sai.

## 4. Công thức chỉ số và Big-O
Tên ghế `C5`: hàng `ord("C") - ord("A") = 2`, ghế `5 - 1 = 4`.

| Thao tác | Big-O theo R, C |
|---|---|
| Đặt/hủy một ghế | O(1) |
| Đếm ghế trống | O(R*C) |
| Tìm khối k ghế | O(R*C) |
