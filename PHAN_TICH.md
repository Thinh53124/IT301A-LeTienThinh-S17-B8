# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Với `[75, 99, 99, 129, 149]`, mã cũ chạy `range(len(prices))`, nên sau khi so
đủ bốn cặp hợp lệ, vòng lặp còn chạy tới `k = 4` và truy cập chỉ số 5.

| k | Cặp được so     | Điều kiện >= | count        |
|---|-----------------|--------------|--------------|
| 0 | (75, 99)        | Sai          | 0            |
| 1 | (99, 99)        | Đúng         | 1            |
| 2 | (99, 129)       | Sai          | 1            |
| 3 | (129, 149)      | Sai          | 1            |
| 4 | (149, không có) | Lỗi chỉ số   | Không trả về |

Lỗi `IndexError` xảy ra ở `k = 4`. Giá trị `count = 1` ở các bước trước không
được trả về vì lần truy cập cuối làm hàm dừng bằng ngoại lệ.

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành `range(len(prices) - 1)`, list trên có
`count = 1`: cặp `(99, 99)` bị đếm vì mã dùng `>=`. Khi đó `choose_algorithm`
gợi ý `Gần xếp xong: Insertion sort`. Điều kiện sai là dòng so sánh dùng `>=`;
đặc tả chỉ đếm khi giá trước lớn hơn giá sau, tức dùng `>`.

## 3. Lỗi với list một phần tử

Với `[120]`, sau khi bộ đếm được sửa, `bad = 0` và `len(prices) - 1 = 0`.
Trong mã cũ nhánh `bad == len(prices) - 1` đứng trước nhánh `bad == 0`, nên
nhánh đảo list khớp trước và trả `Xếp ngược: đảo list`. Đặt nhánh `bad == 0`
trước nhánh mọi cặp đều lệch sẽ giải quyết tự nhiên, không cần trường hợp riêng.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có ba lỗi logic độc lập:

| Lỗi                             | Biểu hiện / điều kiện sai     | Dữ liệu nhỏ nhất làm lộ      |
|---------------------------------|-------------------------------|------------------------------|
| Phạm vi vòng lặp vượt cuối list | Xét thêm k = n - 1            | [] gây IndexError tại k = 0  |
| Coi giá bằng nhau là lệch       | Dùng >= thay vì >             | [1, 1] (sau khi sửa phạm vi) |
| Thứ tự nhánh chọn sai           | Nhánh đảo đứng trước bad == 0 | [1] (sau khi sửa bộ đếm)     |

Các lỗi về so sánh và thứ tự nhánh bị che khuất khi chạy nguyên trạng, bởi lỗi
chỉ số làm chương trình dừng trước đó.

## 5. List xếp ngược

Với `n` phần tử xếp giảm dần, mỗi cặp kề nhau đều lệch, nên có `n - 1` cặp.
Đảo list một lần tốn tuyến tính thời gian. Bubble sort cơ bản cần
`n(n - 1) / 2` phép so sánh; với `n = 1.000` là `499.500` phép so sánh. Vì vậy,
đảo list là lựa chọn trực tiếp hơn cho list xếp ngược.

## 6. Chi phí đo trước

`count_out_of_order` so sánh hai giá trị đúng `n - 1` lần, có thời gian `O(n)`
và bộ nhớ phụ `O(1)`. Trên dữ liệu gần xếp xong, Insertion sort cũng thường cần
số phép so sánh cỡ `n`; đo trước rồi chạy Insertion sort tạo thêm một lượt
`n - 1` so sánh. Vì vậy, chỉ để xác nhận list gần xếp xong thì chi phí đo trước
không tạo lợi thế về bậc thời gian và có thể gần như thêm một lượt quét. Lượt
đo hữu ích hơn khi nó cho phép bỏ qua sắp xếp list đã xếp hoặc chọn đảo list
thay cho một thuật toán tốn hơn.

## 7. Một cặp lệch mà vẫn tốn nhiều

Ví dụ `[2, 3, 4, 5, 6, 1]` có đúng một cặp kề nhau lệch: `(6, 1)`. Với
Insertion sort chuẩn, các phần tử `3`, `4`, `5`, `6` mỗi phần tử cần một phép
so sánh với phần tử đứng trước; khi chèn `1`, nó được so với `6`, `5`, `4`,
`3`, `2`. Tổng cộng `4 + 5 = 9` phép so sánh với `n = 6`.

## 8. Bộ dữ liệu thử

| Dữ liệu                       | Kết quả mong đợi          | Kết quả thực tế sau khi sửa |
|-------------------------------|---------------------------|-----------------------------|
| []                            | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp   |
| [120]                         | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp   |
| [20, 20]                      | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp   |
| [20, 10]                      | 1 — Xếp ngược: đảo list   | 1 — Xếp ngược: đảo list     |
| [75, 99, 99, 129, 149]        | 0 — Đã xếp: không cần xếp | 0 — Đã xếp: không cần xếp   |
| [259, 99, 389, 149, 459, 129] | 3 — Xáo trộn: sorted()    | 3 — Xáo trộn: sorted()      |
