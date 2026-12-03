# Phân tích lỗi: điểm thưởng chuỗi ngày điểm danh

## 1. Ba câu hỏi kiểm tra cho streak_points (mã hiện tại)

| Câu hỏi | Trả lời | Đúng / Sai | Dòng lệnh |
|---|---|---|---|
| 1. Cơ sở trả đúng chưa? | Chưa. Điều kiện cơ sở vừa đặt sai mốc (`n == 1` trả `0` thay vì `100` điểm cho ngày đầu tiên), vừa bỏ sót đầu vào hợp lệ nhỏ nhất là `n = 0` (chưa điểm danh ngày nào). | **Sai** | Dòng `if n == 1:` và `return 0` (dòng 7–8 của `diem_thuong.py`) |
| 2. Phần ghép đúng chưa? | Chưa. Mã hiện tại chỉ cộng thêm `+ n` thay vì điểm thưởng của ngày thứ `n` là `100 * n`. | **Sai** | Dòng `return streak_points(n - 1) + n` (dòng 9 của `diem_thuong.py`) |
| 3. Có tiến về cơ sở không? | Với `n >= 1`, `n - 1` giảm dần về `1` (Đúng); nhưng với đầu vào hợp lệ `n = 0`, `n - 1` lùi sang `-1, -2, ...` đi xa dần mốc `1` nên không bao giờ chạm cơ sở. | **Sai** (với `n = 0`) | Dòng `if n == 1:` kết hợp `streak_points(n - 1)` (dòng 7 và dòng 9) |

## 2. Chạy tay streak_points(3)

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| `streak_points(3)` | `streak_points(2) + 3` | `2 + 3 = 5` |
| `streak_points(2)` | `streak_points(1) + 2` | `0 + 2 = 2` |
| `streak_points(1)` | *(gặp điều kiện cơ sở `n == 1`, dừng gọi tiếp)* | `0` |

- **Vì sao ra 5?** Ngày thứ 1 chạm điều kiện cơ sở sai (`n == 1` trả về `0` thay vì `100` điểm, làm hụt toàn bộ điểm ngày đầu), còn ngày thứ 2 và ngày thứ 3 chỉ cộng số thứ tự ngày (`+ 2` và `+ 3`) thay vì `200` và `300`. Do đó kết quả bị tính thành `0 + 2 + 3 = 5` (tương tự chuỗi 7 ngày ra `0 + 2 + 3 + 4 + 5 + 6 + 7 = 27`).

## 3. streak_points(0) và cách sửa trường hợp cơ sở

- **Lời gọi tiếp theo khi chạy `streak_points(0)`:** Vì `0 != 1` không thỏa `if n == 1:`, hàm thực hiện lời gọi tiếp theo là `streak_points(-1)`, sau đó gọi tiếp `streak_points(-2)`, `streak_points(-3)`, ...
- **Vì sao không bao giờ gặp trường hợp cơ sở?** Tham số `n` giảm liên tục xuống các số nguyên âm ngày càng nhỏ hơn `0`, trong khi điều kiện dừng duy nhất lại nằm ở số dương `n == 1`. Chuỗi lời gọi đi ngược hướng hoàn toàn với mốc dừng nên chạy vô hạn cho tới khi tràn ngăn xếp lời gọi (`RecursionError`).
- **Cách sửa trường hợp cơ sở:** Đổi điều kiện cơ sở về đúng đầu vào hợp lệ nhỏ nhất là `n == 0`:
  ```python
  if n == 0:
      return 0
  ```
  Khi đó `streak_points(0)` trả ngay `0`, còn `streak_points(1)` sẽ gọi `streak_points(0) + 100 * 1 = 0 + 100 = 100` (đúng cho cả 0 ngày lẫn 1 ngày).

## 4. Phần ghép đúng

- **Chỗ sai của `+ n`:** Theo nghiệp vụ, ngày thứ `k` trong chuỗi được thưởng `100 × k` điểm, nên ngày thứ `n` phải đóng góp `100 * n` điểm chứ không phải `n` điểm.
- **Viết lại phần ghép:**
  ```python
  return streak_points(n - 1) + 100 * n
  ```

## 5. Ba câu hỏi kiểm tra cho count_digits

1. **Trường hợp cơ sở trả đúng chưa?** **Sai** (ở dòng `if n < 10: return 0`). Mọi số tiền nguyên dương có một chữ số (`1 <= n <= 9`, ví dụ `7`) đều có **1 chữ số**, nên trường hợp cơ sở `n < 10` bắt buộc phải trả về **`1`** chứ không phải `0` (trả `0` làm kết quả của mọi số đều bị hụt mất 1 chữ số).
2. **Phần ghép từ bài toán nhỏ hơn đúng chưa?** **Đúng** (`return 1 + count_digits(n // 10)`). Với số có từ 2 chữ số trở lên (`n >= 10`), phép chia nguyên `n // 10` tách bỏ đúng 1 chữ số hàng đơn vị ở cuối, nên tổng số chữ số bằng `1` cộng với số chữ số của `n // 10`.
3. **Mỗi lần gọi có tiến về cơ sở không?** **Đúng.** Với mọi số nguyên dương `n >= 10`, `1 <= n // 10 < n`, giá trị `n` giảm ít nhất 10 lần sau mỗi bước và chắc chắn rơi vào miền cơ sở `n < 10` sau hữu hạn lần gọi.

## 6. Số lần gọi đệ quy và Big-O

- **Số lần gọi đệ quy của `streak_points(n)` với chuỗi `n` ngày (`n >= 0`):**
  - Từ `streak_points(n)`, hàm thực hiện **`n` lời gọi đệ quy con** lần lượt với tham số `n - 1, n - 2, ..., 1, 0` (nếu tính cả lời gọi ban đầu `streak_points(n)` thì có tất cả `n + 1` lần hàm được kích hoạt trên Call Stack).
- **Độ phức tạp thời gian:** Mỗi tầng chỉ thực hiện phép trừ, nhân, cộng trong $O(1)$, có $n + 1$ tầng kích hoạt nên Big-O thời gian là **$O(n)$** (và bộ nhớ ngăn xếp lời gọi cũng là $O(n)$).

## 7. Bộ dữ liệu thử

| Hàm | Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| `streak_points` | `0` *(đầu vào hợp lệ nhỏ nhất - chưa điểm danh)* | `0` | `0` |
| `streak_points` | `1` *(biên ngay trên cơ sở - ngày đầu tiên)* | `100` | `100` |
| `streak_points` | `7` *(chuỗi 7 ngày liên tiếp)* | `2800` | `2800` |
| `count_digits` | `1` *(đầu vào nguyên dương nhỏ nhất - 1 chữ số)* | `1` | `1` |
| `count_digits` | `10` *(biên chuyển sang 2 chữ số)* | `2` | `2` |
| `count_digits` | `1250000` *(số tiền nhiều chữ số trên sao kê)* | `7` | `7` |
