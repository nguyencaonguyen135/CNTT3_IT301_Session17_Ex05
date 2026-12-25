# Phân tích lỗi: màn hình thứ tự giao

## 1. Chạy tay mã hiện tại

| Lượt | codes_out | minutes_out |
|---|---|---|
| Ban đầu | `["LZ501","LZ502","LZ503","LZ504","LZ505"]` | `[42,18,35,12,27]` |
| i=0, chọn phút 12 tại vị trí 3 | `["LZ501","LZ502","LZ503","LZ504","LZ505"]` (chưa đổi) | `[12,18,35,42,27]` |
| i=1, không đổi | `["LZ501","LZ502","LZ503","LZ504","LZ505"]` (chưa đổi) | `[12,18,35,42,27]` |
| i=2, chọn phút 27 tại vị trí 4 | `["LZ501","LZ502","LZ503","LZ504","LZ505"]` (chưa đổi) | `[12,18,27,42,35]` |
| i=3, chọn phút 35 tại vị trí 4 | `["LZ501","LZ502","LZ503","LZ504","LZ505"]` (chưa đổi) | `[12,18,27,35,42]` |

Trong mã hiện tại, `codes_out` luôn giữ thứ tự cũ `LZ501` đến `LZ505`; còn `minutes_out` xếp thành `[12,18,27,35,42]`. Do đó `LZ504` vẫn đứng ở vị trí 3 dù thực tế có 12 phút, còn `LZ501` nằm ở vị trí 0 nhưng giờ ghép với phút 12.

## 2. Lỗi sửa dữ liệu gốc

Dòng `minutes_out = minutes` làm `minutes_out` trỏ vào chính list gốc nên lệnh đổi chỗ Selection sort sửa `minutes` gốc. `codes_out = codes.copy()` đã tạo list mới, nên `codes` gốc không bị đổi.

## 3. Lỗi mã không đi cùng thời gian

Chỉ đổi chỗ `minutes_out[i], minutes_out[min_index]`; không đổi `codes_out` ở hai vị trí tương ứng. Vì vậy mã không theo thời gian mới. Mỗi lượt tìm `min_index` ở dòng 9-12, dòng đổi chỗ cần thêm `codes_out[i], codes_out[min_index] = codes_out[min_index], codes_out[i]`.

## 4. Lỗi khi không có đơn

Chương trình dừng ở `summary`, không phải ở `delivery_board`: `delivery_board([], [])` trả về hai list rỗng; `summary` truy cập `sorted_codes[0]` và `sorted_minutes[-1]` rồi phát sinh `IndexError`. Cần kiểm tra rỗng trước khi truy cập.

## 5. Danh sách lỗi và dữ liệu nhỏ nhất làm lộ lỗi

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| `minutes` gốc bị xếp lại | `minutes_out = minutes` và lệnh đổi chỗ | Một đơn bất kỳ không làm lộ; dùng `["A","B"]`, `[20,10]` |
| Mã không đi cùng thời gian | Thiếu đổi chỗ `codes_out` | `["A","B"]`, `[20,10]` vì kết quả mã vẫn `["A","B"]` nhưng phút `[10,20]` |
| `summary([], [])` dừng | `sorted_codes[0]` trong `summary` | `[]`, `[]` |

## 6. Bộ nhớ phụ sau khi sửa

Sau khi sửa cần thêm hai bộ nhớ phụ cỡ n: `codes_out` và `minutes_out` là bản sao của hai list đầu vào. Tổng là `O(n)` phần tử; chấp nhận được vì dữ liệu có 2.000 đơn và bài yêu cầu không sửa input, cần trả về hai list mới.

## 7. Số phép so sánh và đổi chỗ với 2.000 đơn

Selection sort thực hiện `(2000 - 1) + ... + 1 = 2000*1999/2 = 1.999.000` phép so sánh. Tối đa 1999 lần đổi chỗ; mỗi lần đổi chỗ được tính một lần khi đổi đồng thời cả hai list.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Rỗng: `[]`, `[]` | `delivery_board` trả `([], [])`; `summary` trả `Không có đơn` | Cả hai đúng |
| Một đơn: `["A"]`, `[15]` | `(["A"], [15])`; `Gần nhất: A (15 phút) \| Xa nhất: A (15 phút)` | Cả hai đúng |
| Hai đơn cùng thời gian: `["A","B"]`, `[10,10]` | `(["A","B"], [10,10])`; `Gần nhất: A (10 phút) \| Xa nhất: B (10 phút)` | Cả hai đúng |
| Gần nhất ở cuối: `["A","B","C"]`, `[30,20,10]` | `(["C","B","A"], [10,20,30])`; `Gần nhất: C (10 phút) \| Xa nhất: A (30 phút)` | Cả hai đúng |
| Đã xếp sẵn: `["A","B","C"]`, `[10,20,30]` | `(["A","B","C"], [10,20,30])`; `Gần nhất: A (10 phút) \| Xa nhất: C (30 phút)` | Cả hai đúng |
