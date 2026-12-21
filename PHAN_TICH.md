# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Dữ liệu: `[75, 99, 99, 129, 149]`.

| k | Cặp | Kết quả so sánh với `>=` | count |
|---|---|---|---:|
| 0 | 75 và 99 | `75 >= 99` là Sai | 0 |
| 1 | 99 và 99 | `99 >= 99` là Đúng | 1 |
| 2 | 99 và 129 | `99 >= 129` là Sai | 1 |
| 3 | 129 và 149 | `129 >= 149` là Sai | 1 |
| 4 | 149 và `prices[5]` | Truy cập vượt chỉ số, phát sinh `IndexError` | Không trả kết quả |

Lỗi xảy ra tại `k = 4`. List có 5 phần tử nên chỉ có 4 cặp kề nhau, với chỉ số cặp hợp lệ từ 0 đến 3. Vòng lặp `range(len(prices))` chạy thừa một lượt.

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi thành `range(len(prices) - 1)`, list `[75, 99, 99, 129, 149]` được duyệt đủ 4 cặp nhưng kết quả đếm là 1 vì `99 >= 99` là Đúng.

Khi đó `choose_algorithm` nhận `bad = 1`, không bằng `len(prices) - 1 = 4`, không bằng 0 và thỏa `bad <= 2`, nên trả về `Gần xếp xong: Insertion sort`.

Dòng gây lỗi là:

```python
if prices[k] >= prices[k + 1]:
```

Phải đổi `>=` thành `>` vì hai giá bằng nhau không phải cặp sai thứ tự.

## 3. Lỗi với list một phần tử

Với `[120]`, sau khi sửa vòng lặp, `bad = 0` và `len(prices) - 1 = 0`. Điều kiện `bad == len(prices) - 1` đúng nên nếu kiểm tra nhánh đảo list trước, hàm trả về `Xếp ngược: đảo list`.

Cần kiểm tra `bad == 0` trước điều kiện đảo list. Cách này xử lý cả list rỗng và list một phần tử mà không cần thêm trường hợp riêng.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có 3 lỗi:

| Lỗi | Dòng hoặc điều kiện sai | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| Vòng lặp chạy quá một cặp, gây `IndexError` | `range(len(prices))` | `[1]`: tại `k = 0` đã truy cập `prices[1]` ngoài phạm vi |
| Giá bằng nhau bị tính là lệch | `prices[k] >= prices[k + 1]` | `[1, 1]`: đếm thành 1 thay vì 0 |
| List một phần tử bị nhận là xếp ngược | Kiểm tra `bad == len(prices) - 1` trước `bad == 0` | `[1]`: cả hai vế đều bằng 0 nên nhánh đảo list được chọn trước |

## 5. List xếp ngược

Với list giảm dần nghiêm ngặt có `n` phần tử, mọi cặp kề nhau đều sai thứ tự. Vì có `n - 1` cặp kề nhau nên số cặp lệch là `n - 1`.

Có thể đảo list trực tiếp thay vì chạy Bubble sort. Bubble sort với `n` phần tử cần:

```text
n * (n - 1) / 2
```

phép so sánh theo các lượt đầy đủ. Với `n = 1.000`:

```text
1.000 * 999 / 2 = 499.500 phép so sánh
```

Đảo list chỉ cần đi qua khoảng một nửa list để đổi các cặp đầu-cuối, có độ phức tạp `O(n)` và không cần so sánh giá trị.

## 6. Chi phí đo trước

`count_out_of_order` so sánh từng cặp kề nhau đúng một lần, tức `n - 1` phép so sánh với `n >= 1` (list rỗng có 0 phép so sánh). Thời gian là `O(n)`, bộ nhớ phụ `O(1)`.

Insertion sort trên list gần xếp xong thường có chi phí gần `O(n)`, nhưng việc đếm trước cũng thêm một lượt `n - 1` phép so sánh. Ví dụ list `[2, 3, 4, 5, 6, 1]` có đúng một cặp kề nhau lệch nhưng Insertion sort vẫn cần 9 phép so sánh phần tử. Vì vậy bước đo trước có thể hữu ích để nhận ra list đã xếp hoặc xếp ngược, nhưng không miễn phí và không bảo đảm rằng list có ít cặp kề nhau lệch sẽ luôn rất rẻ khi Insertion sort.

## 7. Một cặp lệch mà vẫn tốn nhiều

Dùng list 6 phần tử:

```text
[2, 3, 4, 5, 6, 1]
```

Chỉ có một cặp kề nhau sai thứ tự: `(6, 1)`.

Insertion sort thực hiện:

- Chèn 3, 4, 5, 6 vào phần đầu đã tăng dần: mỗi lượt 1 phép so sánh, tổng 4.
- Chèn 1 ở cuối: lần lượt so sánh với 6, 5, 4, 3, 2, tổng 5.

Tổng cộng `4 + 5 = 9` phép so sánh giá trị.

## 8. Bộ dữ liệu thử

Các kết quả mong đợi được tính theo số cặp `prices[k] > prices[k + 1]`. Kết quả sau khi sửa được chạy trực tiếp bằng hai hàm trong `chon_cach_xep.py`.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `0` / `Đã xếp: không cần xếp` | `0` / `Đã xếp: không cần xếp` |
| `[120]` | `0` / `Đã xếp: không cần xếp` | `0` / `Đã xếp: không cần xếp` |
| `[99, 99]` | `0` / `Đã xếp: không cần xếp` | `0` / `Đã xếp: không cần xếp` |
| `[20, 10]` | `1` / Xếp ngược: đảo list` | `1` / Xếp ngược: đảo list` |
| `[75, 99, 99, 129, 149]` | `0` / `Đã xếp: không cần xếp` | `0` / `Đã xếp: không cần xếp` |
| `[259, 99, 389, 149, 459, 129]` | `3` / Xáo trộn: sorted()` | `3` / Xáo trộn: sorted()` |
