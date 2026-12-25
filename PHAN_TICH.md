# Phân tích lỗi: kiểm tra bảng xếp hạng chuyến

## 1. Chạy tay mã hiện tại

Vòng lặp hiện tại dùng `range(len(ranking))`, và trả về ngay khi gặp điều kiện sai đầu tiên.

**Máy chủ A (`dung`, 4 chuyến):**

| k | Cặp được so | Kiểm tra hiện tại `a[1] >= b[1]` | Kết quả |
|---:|---|---|---|
| 0 | FT101 (250) và FT103 (250) | `250 >= 250` là đúng | Trả `Sai ở vị trí 1: FT101 đứng trước FT103`; dừng, không xét cặp sau |

**Tuyến một chuyến:** `len(ranking) == 1`, nên `range(1)` cho `k = 0`. `a = ranking[0]` hợp lệ nhưng lấy `b = ranking[1]` gây `IndexError`; chưa có cặp nào được so.

## 2. Lỗi báo sai bảng đúng

Dòng `if a[1] >= b[1]:` coi giá bằng nhau là lỗi. Quy tắc yêu cầu giá chỉ phải tăng nghiêm ngặt giữa hai chuyến; nếu giá bằng nhau thì phải xét giờ. Bằng nhau ở cả giá và giờ cũng hợp lệ.

## 3. Lỗi IndexError

Dòng `a, b = ranking[k], ranking[k + 1]` gây lỗi khi `k` là chỉ số phần tử cuối. Vòng lặp chạy `len(ranking)` lần, trong khi danh sách chỉ có `len(ranking) - 1` cặp kề nhau.

Ở bảng B, điều kiện trả về sai ngay tại `k = 0`; ở bảng C, trả về sai tại `k = 1`. Việc `return` sớm ngăn vòng lặp chạm tới chỉ số vượt cuối, vì vậy các bảng này không phát sinh `IndexError` với mã hiện tại.

## 4. Điều kiện còn thiếu

Chỉ đổi `>=` thành `>` không đủ. Ở bảng B, `250 > 250` là sai nên cặp vi phạm giờ bị bỏ qua; các cặp kế tiếp cũng không vi phạm theo riêng giá. Với vòng lặp cũ, cuối cùng hàm còn gây `IndexError` thay vì trả kết quả. Điều kiện thiếu là khi giá bằng nhau phải so giờ khởi hành.

## 5. Điều kiện đúng hai cách

So sánh tuple `(giá, giờ)` tận dụng thứ tự từ điển: giá được xét trước, và chỉ khi giá bằng nhau mới xét giờ.

```python
if (a[1], a[0]) > (b[1], b[0]):
    # cặp vi phạm
```

Tương đương bằng `if` lồng nhau:

```python
if a[1] > b[1]:
    # cặp vi phạm
elif a[1] == b[1]:
    if a[0] > b[0]:
        # cặp vi phạm
```

Chạy tay trên bảng B với cả hai cách:

| k | Cặp | Cách tuple `(giá, giờ)` | Cách `if` lồng nhau |
|---:|---|---|---|
| 0 | FT103 `(250, "09:15")` và FT101 `(250, "05:30")` | `(250, "09:15") > (250, "05:30")` là đúng | Giá bằng nhau; `"09:15" > "05:30"` là đúng |

Cả hai cách đều nhận diện cặp đầu tiên sai và trả `Sai ở vị trí 1: FT103 đứng trước FT101`.

## 6. Lỗi và loại bảng bị ảnh hưởng

| Lỗi | Ảnh hưởng |
|---|---|
| Dùng `>=` chỉ so giá | Báo sai bảng đúng có hai giá bằng nhau (A); phát hiện bảng sai giờ B không đúng theo nguyên nhân. Không tự phát hiện bảng sai giờ nếu chỉ đổi thành `>`; bảng sai giá C vẫn được phát hiện khi so tới cặp sai. |
| Duyệt `range(len(ranking))` | Bảng rỗng không vào vòng lặp nên trả đúng; bảng một chuyến gây `IndexError`. Với bảng nhiều chuyến, chỉ gây lỗi nếu không có vi phạm nào được trả về trước khi đến lượt cuối. |
| Dừng khi gặp cặp sai đầu tiên | Đúng yêu cầu, miễn là điều kiện sai đã chính xác. |

## 7. Độ phức tạp, so với xếp lại

Với `n` chuyến có nhiều nhất `n - 1` cặp kề nhau. Vì vậy kiểm tra trực tiếp có thời gian `O(n)` và bộ nhớ phụ `O(1)` (dừng sớm nếu gặp cặp sai).

Xếp lại bằng `sorted` rồi so hai list cần `O(n log n)` thời gian để sắp xếp và `O(n)` bộ nhớ phụ cho list đã sắp xếp. Cách đó còn không cần thiết vì đặc tả chỉ yêu cầu phát hiện cặp kề nhau sai, không yêu cầu tạo bảng mới.

## 8. Bộ dữ liệu thử

Đã chạy bốn trường hợp dưới đây với hàm sau khi sửa:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Bảng rỗng `[]` | `Đúng thứ tự` | `Đúng thứ tự` |
| Hai chuyến cùng giá và giờ `[("07:00", 310, "FT102"), ("07:00", 310, "FT112")]` | `Đúng thứ tự` | `Đúng thứ tự` |
| Sai ở cuối `[("05:30", 250, "FT101"), ("06:30", 275, "FT110"), ("09:15", 250, "FT103")]` | `Sai ở vị trí 2: FT110 đứng trước FT103` | `Sai ở vị trí 2: FT110 đứng trước FT103` |
| Sai ở đầu `[("09:15", 250, "FT103"), ("05:30", 250, "FT101"), ("10:00", 275, "FT110")]` | `Sai ở vị trí 1: FT103 đứng trước FT101` | `Sai ở vị trí 1: FT103 đứng trước FT101` |
