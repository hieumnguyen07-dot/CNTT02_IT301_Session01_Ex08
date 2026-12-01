# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng
Mã hiện tại tính start = page * size = 3.
Trong newest_first, đơn mới nhất nằm ở chỉ số 0.
Công thức đúng: start = (page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
page = 0, mã cũ tính start = 0 * 3 = 0, nên lát cắt newest_first[0:3] vẫn lấy ra 3 đơn đầu tiên thay vì coi là trang không tồn tại.

Điều kiện cần kiểm tra: page < 1, size <= 0, len(orders) == 0, hoặc page > total_pages(len(orders), size) — nếu thỏa một trong các điều kiện này thì trả về [] ngay.

## 4. Bộ nhớ phụ của orders[::-1]
orders[::-1] tạo thêm một list mới đảo ngược toàn bộ danh sách đầu vào; với khách có 50.000 đơn, lát cắt này tạo thêm 50.000 phần tử.
Bộ nhớ phụ của get_page trước khi sửa là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
