# Phân tích lỗi: chèn đơn vào lịch lấy hàng

## 1. Chạy tay `upper_position(times, "09:00")`, mã hiện tại

Danh sách giờ ban đầu:

`["08:00", "08:30", "09:00", "09:00", "10:30"]`

`ket_qua` được khởi tạo bằng `len(times) = 5`.

| **Vòng** | **lo** | **hi** | **mid** | **times[mid]** | **ket_qua** | **Quyết định** |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 2 | `09:00 >= 09:00` đúng, lưu 2; chuyển trái: `hi = 1`. |
| 2 | 0 | 1 | 0 | 08:00 | 2 | `08:00 >= 09:00` sai; chuyển phải: `lo = 1`. |

Vòng lặp dừng vì `lo = 1`, `hi = 1`, điều kiện `lo < hi` sai. Hàm trả về **2**. Vị trí đúng phải là **4**, tức sau cả hai đơn đang có giờ 09:00.

## 2. Lỗi làm đơn mới chen lên trước

Dòng gây lỗi là:

```python
if times[mid] >= t:
```

Điều kiện `>=` tìm vị trí đầu tiên có phần tử **lớn hơn hoặc bằng** `t`, nên tương đương cách chèn của `bisect_left`. Vì vậy đơn mới bị chèn trước các đơn cùng giờ.

Muốn chèn sau tất cả phần tử bằng `t`, điều kiện phải là:

```python
if times[mid] > t:
```

Đây là cách tìm vị trí theo `bisect_right`.

## 3. Lỗi thứ hai (chỉ sửa dấu so sánh, đặt GH106)

Giả sử chỉ đổi `>=` thành `>` nhưng vẫn giữ `while lo < hi`. Với danh sách giờ ban đầu và `t = "09:00"`:

| **Vòng** | **lo** | **hi** | **mid** | **times[mid]** | **ket_qua** | **Quyết định** |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 5 | `09:00 > 09:00` sai; chuyển phải: `lo = 3`. |
| 2 | 3 | 4 | 3 | 09:00 | 5 | `09:00 > 09:00` sai; chuyển phải: `lo = 4`. |

Lúc này `lo = 4`, `hi = 4`, nên `lo < hi` sai và vòng lặp dừng. Phần tử `times[4] = "10:30"` **chưa được xét**. Hàm trả về **5**, nhưng kết quả đúng là **4**.

Do đó phải sửa cả điều kiện vòng lặp thành `while lo <= hi` để xét cả trường hợp đoạn tìm kiếm chỉ còn một phần tử.

## 4. Vì sao đơn 07:30 vẫn đúng

Với `t = "07:30"`, mọi giờ trong lịch ban đầu đều lớn hơn `t`. Mã cũ đi về phía trái mỗi khi gặp giờ lớn hơn hoặc bằng `t`, cuối cùng ghi nhận vị trí 0 tại phần tử `"08:00"`. Kết quả chèn là **0**, đúng với yêu cầu.

Trường hợp này không làm lộ rõ lỗi bỏ sót phần tử cuối vì vị trí cần tìm nằm ở đầu danh sách và đã được ghi nhận trong quá trình tìm kiếm. Một vài kiểm thử biên đúng không có nghĩa thuật toán đã đúng hoàn toàn.

## 5. Chạy tay bản đã sửa (t = "10:30")

Trước khi đặt GH109, danh sách giờ là:

`["07:30", "08:00", "08:30", "09:00", "09:00", "09:00", "10:30", "11:00"]`

`ket_qua` khởi tạo bằng 8.

| **Vòng** | **lo** | **hi** | **mid** | **times[mid]** | **ket_qua** | **Quyết định** |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | 09:00 | 8 | `09:00 > 10:30` sai; chuyển phải, `lo = 4`. |
| 2 | 4 | 7 | 5 | 09:00 | 8 | `09:00 > 10:30` sai; chuyển phải, `lo = 6`. |
| 3 | 6 | 7 | 6 | 10:30 | 8 | `10:30 > 10:30` sai; chuyển phải, `lo = 7`. |
| 4 | 7 | 7 | 7 | 11:00 | 7 | `11:00 > 10:30` đúng; lưu 7 và chuyển trái, `hi = 6`. |

Vòng lặp dừng khi `lo = 7`, `hi = 6`. Hàm trả về **7**. GH109 được chèn sau GH105 (10:30) và trước GH108 (11:00), đúng quy tắc.

## 6. Độ phức tạp của `book`

Gọi `n` là số đơn đang có trong lịch:

| **Thao tác** | **Độ phức tạp** | **Giải thích** |
|---|---|---|
| Tìm vị trí bằng `upper_position` | O(log n) | Mỗi vòng tìm kiếm nhị phân loại bỏ khoảng một nửa phạm vi. |
| Dựng list `times` | O(n) | Duyệt `slots` để lấy giờ của tất cả đơn. |
| `slots.insert(i, ...)` | O(n) | Các phần tử từ vị trí chèn trở về sau phải dịch chuyển. |
| Tổng thời gian `book` | **O(n)** | O(n) chi phối O(log n). |

Có thể duy trì một list `times` riêng song song với `slots` và cập nhật cả hai tại cùng vị trí mỗi khi thêm đơn. Cách này tránh phải tạo lại list giờ O(n) ở mỗi lần đặt. Tuy nhiên, thao tác chèn vào hai list vẫn có thể tốn O(n) do phải dịch chuyển phần tử.

## 7. Nếu đổi quy định

Nếu đơn đặt sau cùng giờ phải được lấy trước, cần chèn đơn mới **trước** các đơn cùng giờ. Đổi điều kiện:

```python
if times[mid] > t:
```

thành:

```python
if times[mid] >= t:
```

Đồng thời vẫn giữ `while lo <= hi` để không bỏ qua phần tử cuối. Khi đó hàm tìm vị trí đầu tiên có giờ lớn hơn hoặc bằng `t`, tương đương `bisect_left`.

## 8. Bộ dữ liệu thử

| **Dữ liệu** | **Kết quả mong đợi** | **Kết quả sau khi sửa** |
|---|---:|---:|
| Lịch rỗng: `[]`, chèn `09:00` | 0 | 0 – Đạt |
| Giờ trùng: `[08:00, 09:00, 09:00, 10:00]`, chèn `09:00` | 3 | 3 – Đạt |
| Sớm hơn mọi đơn: `[08:00, 09:00, 10:00]`, chèn `07:30` | 0 | 0 – Đạt |
| Muộn hơn mọi đơn: `[08:00, 09:00, 10:00]`, chèn `11:00` | 3 | 3 – Đạt |
| Trùng đơn cuối: `[08:00, 09:00, 10:30]`, chèn `10:30` | 3 | 3 – Đạt |

Các kết quả trên được kiểm tra bằng hàm `upper_position` sau khi sửa. Ngoài ra, bộ test gồm bốn test theo đề cũng được chạy lại và đều đạt.

## Kết luận

Hàm `upper_position()` ban đầu có hai lỗi: dùng `>=` nên tìm vị trí chèn trước phần tử bằng, và dùng `while lo < hi` nên bỏ qua phần tử cuối khi phạm vi tìm kiếm còn một phần tử. Em sửa thành `if times[mid] > t` và `while lo <= hi`. Sau khi sửa, hàm tìm đúng vị trí đầu tiên có giờ lớn hơn giờ cần đặt, bảo đảm đơn cùng giờ được lấy theo thứ tự đặt trước. Độ phức tạp tìm kiếm là O(log n), nhưng tổng độ phức tạp của `book()` vẫn là O(n) do dựng list giờ và chèn phần tử.
