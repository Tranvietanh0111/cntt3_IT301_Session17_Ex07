# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Sáu chuyến theo giá:

`FT101(250), FT108(290), FT102(310), FT103(250), FT110(275), FT105(290)`

Cây chia:

- `[101,108,102]` và `[103,110,105]`
- Chia tiếp: `[101] [108,102]` và `[103] [110,105]`
- Chia tiếp: `[108] [102]` và `[110] [105]`

Các lần trộn hiện tại:

- `[108] + [102]` -> `[108,102]`
- `[110] + [105]` -> `[110,105]`
- `[101] + [108,102]` -> `[101,108,102]`
- `[103] + [110,105]` -> `[103,110,105]`
- `[101,108,102] + [103,110,105]` -> `[103,101,110,105,108,102]`

## 2. Lần trộn đưa FT103 lên trước

Ở lần trộn cuối, so sánh `FT101(250)` với `FT103(250)`.

Mã hiện tại dùng:

```python
if key(left[i]) < key(right[j]):
```

Hai giá bằng nhau nên `250 < 250` là sai, mã chạy `else` và lấy `FT103` ở bên phải lên trước.

## 3. Tính ổn định và dấu so sánh

Ổn định nghĩa là: hai phần tử có cùng khóa thì giữ nguyên thứ tự ban đầu.

Trong vòng trộn, khi hai khóa bằng nhau, phải lấy phần tử bên trái trước. Vì vậy dấu so sánh cần là `<=`:

```python
if key(left[i]) <= key(right[j]):
```

Mã hiện tại dùng `<`, nên khi bằng nhau nó lấy bên phải. Điều này làm mất tính ổn định.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Nếu mọi giá khác nhau thì không có hai khóa bằng nhau.

So sánh `<` luôn đúng với phần tử bên trái nhỏ hơn, hoặc sai với phần tử bên trái lớn hơn. Không có trường hợp bằng nhau để khiến `else` lấy bên phải.

## 5. Lát cắt với k âm và cách sửa

Với `k = -1`, `ranked[:k]` là `ranked[:-1]`: bỏ phần tử cuối, không phải list rỗng.

Với `k = 0`, `ranked[:0]` là `[]`.

Cách sửa:

```python
if k <= 0:
    return []
```

Đặt trước khi lát cắt `ranked[:k]`.

## 6. Dùng sorted thay thế

`sorted(trips, key=lambda t: t[1])` giữ tính ổn định.

Khi hai giá bằng nhau, Python giữ thứ tự ban đầu của `trips`. Vì `trips` đã theo thứ tự giờ trong ngày, chuyến sớm sẽ đứng trước.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

`cheapest` dùng merge sort nên thời gian là `O(n log n)`.

Bộ nhớ phụ khoảng `O(n)` vì merge sort tạo các list mới.

Nếu `k` rất nhỏ, có thể dùng heap/top-k để chỉ tốn `O(n log k)` thời gian và `O(k)` bộ nhớ. Đây là ý tưởng, không cần viết trong bài này.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `k = 0`, 6 chuyến | `[]` | `[]` |
| `k = 10`, 6 chuyến | 6 chuyến | `['FT101','FT103','FT110','FT108','FT105','FT102']` |
| `list rỗng`, `k = 2` | `[]` | `[]` |
| 3 chuyến cùng giá: `A(05:30), B(09:15), C(10:00)`, `k = 3` | `['A','B','C']` | `['A','B','C']` |
