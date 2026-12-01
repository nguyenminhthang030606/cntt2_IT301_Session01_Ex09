# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| parse_hour | text: str | int từ 0 đến 23 | Thừa khoảng trắng vẫn trả về giờ đúng. Sai định dạng hoặc ngoài khoảng trả về None, không gây lỗi. |
| count_by_hour(times) | times: list[str] | tuple gồm list 24 số nguyên và số dòng lỗi | Danh sách rỗng hoặc toàn dòng lỗi trả về list 24 số 0 và số dòng lỗi tương ứng. |
| peak_hour_message(times) | times: list[str] | Chuỗi thông báo giờ cao điểm, số đơn và số dòng lỗi | Bằng nhau chọn giờ sớm hơn. Giờ 1 chữ số thêm số 0 phía trước. Không có đơn hợp lệ báo chưa có đơn hợp lệ kèm số dòng lỗi. |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Một ngày chỉ có cố định 24 khung giờ từ 0 đến 23. Ta chỉ cần đếm số lượng đơn của từng giờ chứ không cần lưu từng đơn hàng, nên 24 ô đếm là đủ với bộ nhớ O(1).

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 1 |
| 20 | 3 |
| 21 | 1 |

## 3. Các bước kiểm tra trong parse_hour

1. Xóa khoảng trắng hai đầu bằng strip().
2. Kiểm tra độ dài bằng 5 và ký tự thứ 3 là dấu :.
3. Kiểm tra 2 ký tự giờ và 2 ký tự phút đều là chữ số.
4. Ép kiểu giờ và phút sang số nguyên.
5. Kiểm tra giờ từ 0 đến 23 và phút từ 0 đến 59.

Phải kiểm tra độ dài và dấu : trước khi gọi int() để tránh lỗi ValueError làm dừng chương trình hoặc cắt sai vị trí khi gặp chuỗi rỗng, chuỗi thiếu ký tự hay chứa chữ cái.

## 4. Mã giả của peak_hour_message

counts, invalid = count_by_hour(times)
peak_hour = 0
max_orders = 0

for hour from 0 to 23:
    if counts[hour] > max_orders:
        max_orders = counts[hour]
        peak_hour = hour

if max_orders == 0:
    return "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid} dòng lỗi."
return "Giờ cao điểm: {peak_hour:02d}:00 - {peak_hour:02d}:59 ({max_orders} đơn). Bỏ qua {invalid} dòng lỗi."

Dùng điều kiện > thay vì >= để luôn giữ khung giờ sớm hơn khi có hai giờ bằng nhau.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| parse_hour | O(1) | O(1) |
| count_by_hour | O(n) | O(1) |
| peak_hour_message | O(n) | O(1) |


## 6. Thêm khung giờ vắng nhất

Cần thêm: Trong vòng lặp duyệt 24 ô đếm, thêm biến quiet_hour và min_orders. Với mỗi giờ có counts[h] > 0, nếu counts[h] < min_orders thì cập nhật lại.
Độ phức tạp: Không thay đổi, thời gian vẫn là O(n) và bộ nhớ phụ vẫn là O(1).