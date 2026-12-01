1. Hàm total_revenue
Với n đơn, các dòng được tính bước như sau:
| Dòng lệnh                 | Số lần chạy | Số bước |
| total = 0                 | 1           | 1       |
| total += order["amount"]  | n           | n       |
| return total, steps       | 1           | 1       |
| Tổng                      |             | n + 2   |
steps += 1 nằm ngoài vòng lặp nên chỉ chạy 1 lần dù có 10 hay 1.000 đơn,chỉ ghi nhận được một bước thay vì số lần chạy của dòng cộng doanh thu.Cần đặt phần cập nhật steps.

2. Hàm count_big_orders
Với n đơn và k đơn lớn: Dòng if chạy n lan vì được kiểm tra cho mọi đơn
Dòng count += 1 chạy k lần, chỉ khi truee
Khởi tạo count = 0 và dòng return mỗi dòng chạy một lần
-> số bước là f(n, k) = n + k + 2. Các lệnh dùng để cập nhật biến steps không được tính theo quy ước đề bài

3. Điều kiện và độ phức tạp
O(n + 2) thành O(n)
O(2n + 2) thành O(n)