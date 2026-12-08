# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output
| Chức năng | Dữ liệu nhập | Kết quả hợp lệ | Bẫy |
|---|---|---|---|
| Xem đơn | Chọn `1` | Danh sách từng đơn và `Tổng: n đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| Nhận đơn | Mã PC + 4 chữ số, số tiền | `Đã nhận đơn PC1007.` | Mã sai; tiền không phải số nguyên dương |
| Hủy đơn | Mã đơn | `Đã hủy k đơn.` | Không có đơn đang chờ |
| Dọn danh sách | Thao tác 1-3 | Bỏ/gộp/đảo với thông báo tương ứng | Thao tác phụ sai |
| Thoát | Chọn `5` | `Đã chốt danh sách đơn. Tạm biệt!` | Menu chính sai |

## 2. Luồng chương trình
Tạo bản sao danh sách mẫu; lặp menu chính; gọi hàm nghiệp vụ; bắt `ValueError` để in `Lỗi: <thông báo>`. Menu phụ chỉ thực hiện khi chọn 1-3.

## 3. Chạy tay compact
Danh sách mẫu gồm: 1001(MOI), 1002(HUY), 1003(MOI), 1003(MOI), 1004(HUY), 1005(MOI), 1005(MOI), 1005(MOI), 1006(MOI).
Đọc lần lượt từ trái sang phải, chỉ ghi khi gặp đơn MOI vào vị trí ghi hiện tại; giữ thứ tự MOI.

| Chỉ số đọc | Chỉ số ghi | Trạng thái danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 (1001) | 0 | 1001,1002,1003,1003,1004,1005,1005,1005,1006 | 0 |
| 1 (1002) | 1 | Không ghi | 0 |
| 2 (1003) | 1 | 1001,1003,1003,1003,1004,1005,1005,1005,1006 | 1 |
| 3 (1003) | 2 | 1001,1003,1003,1003,1004,1005,1005,1005,1006 | 1 |
| 4 (1004) | 3 | Không ghi | 1 |
| 5 (1005) | 3 | 1001,1003,1003,1005,1004,1005,1005,1005,1006 | 2 |
| 6 (1005) | 4 | 1001,1003,1003,1005,1005,1005,1005,1005,1006 | 3 |
| 7 (1005) | 5 | 1001,1003,1003,1005,1005,1005,1005,1005,1006 | 4 |
| 8 (1006) | 6 | 1001,1003,1003,1005,1005,1005,1006,1005,1006 | 5 |
Kết quả cuối 7 đơn hiệu lực: `1001,1003,1003,1005,1005,1005,1006`, hai đơn HUY ở cuối.

## 4. remove trong vòng lặp và dồn tại chỗ
| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Mỗi lần xóa có thể dịch phần đuôi; tổng có thể là O(n^2) | O(n^2) |
| Dồn tại chỗ | Mỗi phần tử được đọc/gán ít lần; cuối cắt một lần | O(n) |
`del orders[k:]` cắt phần đuôi một lần sau khi đã biết số phần tử còn lại nên không lặp dịch từng phần tử.
