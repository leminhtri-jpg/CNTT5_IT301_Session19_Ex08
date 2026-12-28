# Phân tích lỗi: chèn đơn vào lịch lấy hàng

## 1. Chạy tay upper_position(times, "09:00"), mã hiện tại

Gọi `S` là lịch ban đầu của tài xế. Các vị trí được đếm từ 0.

| Chỉ số | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Giờ | 08:00 | 08:30 | 09:00 | 09:00 | 10:30 |
| Mã đơn | GH101 | GH102 | GH103 | GH104 | GH105 |

Đầu tiên, `lo = 0`, `hi = 4` và `ket_qua = 5`. Bảng dưới ghi hai biên ở đầu vòng và sự thay đổi của `ket_qua` trong vòng đó.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 09:00 | 5 → 2 | Giờ bằng `t` nên `>=` đúng. Lưu 2 và đặt `hi = 1`. |
| 2 | 0 | 1 | 0 | 08:00 | 2 → 2 | Giờ nhỏ hơn `t` nên đặt `lo = 1`. |

Đến đây `lo = hi = 1` nên `lo < hi` sai. Hàm trả **2**. Khi đó `book` chèn GH106 trước GH103 và GH104. Vị trí đúng là **4**, sau hai đơn 09:00 và trước GH105 lúc 10:30.

## 2. Lỗi làm đơn mới chen lên trước

Dòng 8 viết `if times[mid] >= t:`. Khi gặp 09:00 bằng giờ cần chèn, hàm lưu vị trí đó rồi tiếp tục tìm bên trái. Đây là cách chọn ứng viên của `bisect_left`, tức tìm giờ đầu tiên lớn hơn hoặc bằng `t`. Do vòng lặp còn bỏ sót một ô, mã cũ có thể sai ngay cả khi dùng để tìm vị trí chèn bên trái.

Quy định của GHN yêu cầu chèn bên phải nhóm cùng giờ, tương ứng với `bisect_right`. Sửa dòng 8 thành `if times[mid] > t:`. Chỉ khi giờ đang xét muộn hơn `t` mới lưu `mid` làm ứng viên. Nếu hai giờ bằng nhau thì phải đi sang phải bằng `lo = mid + 1`.

## 3. Lỗi thứ hai (chỉ sửa dấu so sánh, đặt GH106)

Giữ nguyên `while lo < hi` và chỉ đổi `>=` thành `>`. Chạy lại từ lịch `S` với `t = "09:00"`.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 4 | 2 | 09:00 | 5 → 5 | Giờ bằng `t` nên đặt `lo = 3`. |
| 2 | 3 | 4 | 3 | 09:00 | 5 → 5 | Giờ bằng `t` nên đặt `lo = 4`. |

Sau vòng 2, `lo = hi = 4`. Điều kiện `4 < 4` sai nên hàm bỏ sót `times[4] = "10:30"`. Biến `ket_qua` vẫn mang giá trị khởi tạo **5**, khiến GH106 đứng sau GH105.

Lỗi thứ hai nằm ở dòng 6. Đoạn `[lo, hi]` tính cả hai đầu nên khi `lo == hi` vẫn còn đúng một phần tử. Sửa thành `while lo <= hi:`. Vòng 3 sẽ xét `mid = 4`, gặp 10:30 muộn hơn 09:00, ghi `ket_qua = 4` rồi đặt `hi = 3`. Lúc này `lo > hi`, hàm trả **4**.

## 4. Vì sao đơn 07:30 vẫn đúng

Trong kịch bản chạy mã gốc, sau khi thêm GH106, lịch có 6 đơn. Không đơn nào có giờ 07:30, nên hai phép so sánh `>=` và `>` cho cùng kết quả ở những ô đã xét.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | 09:00 | 6 → 2 | 09:00 muộn hơn 07:30, đặt `hi = 1`. |
| 2 | 0 | 1 | 0 | 08:00 | 2 → 0 | 08:00 muộn hơn 07:30, đặt `hi = -1`. |

Hàm đã xét ô 0 khi đoạn còn hai ô và lưu đúng vị trí **0**. Sau đó đoạn rỗng ngay nên lỗi bỏ qua đoạn một phần tử cũng chưa lộ ra. Nếu lịch chỉ có một đơn 08:00, mã cũ sẽ bỏ qua vòng lặp và trả 1 khi chèn 07:30.

## 5. Chạy tay bản đã sửa (t = "10:30")

Sau ba lần đặt đúng, GH106 vào vị trí 4, GH107 vào vị trí 0 và GH108 vào vị trí 7. Ngay trước khi thêm GH109, lịch có 8 đơn.

| Chỉ số | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Giờ | 07:30 | 08:00 | 08:30 | 09:00 | 09:00 | 09:00 | 10:30 | 11:00 |
| Mã đơn | GH107 | GH101 | GH102 | GH103 | GH104 | GH106 | GH105 | GH108 |

Khởi tạo `ket_qua = 8`. Vòng lặp dùng `lo <= hi` và điều kiện chọn ứng viên là `times[mid] > t`.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 7 | 3 | 09:00 | 8 → 8 | Giờ sớm hơn, đặt `lo = 4`. |
| 2 | 4 | 7 | 5 | 09:00 | 8 → 8 | Giờ sớm hơn, đặt `lo = 6`. |
| 3 | 6 | 7 | 6 | 10:30 | 8 → 8 | Giờ bằng nhau, đi qua GH105 bằng cách đặt `lo = 7`. |
| 4 | 7 | 7 | 7 | 11:00 | 8 → 7 | Giờ muộn hơn, lưu 7 và đặt `hi = 6`. |

`lo = 7 > hi = 6` nên hàm trả **7**. GH109 đứng sau GH105 cùng giờ và trước GH108 lúc 11:00. Thứ tự cuối cùng là GH107, GH101, GH102, GH103, GH104, GH106, GH105, GH109, GH108.

## 6. Độ phức tạp của book

Gọi `n` là số đơn trước khi chèn và `i` là vị trí chèn. Mỗi giờ có dạng `HH:MM` nên thời gian so sánh hai giờ là hằng số.

| Thao tác | Thời gian | Giải thích |
|---|---|---|
| Dựng `times` | `O(n)` | Duyệt đủ `n` đơn và lấy giờ của từng đơn. |
| Gọi `upper_position` | `O(log n)` | Mỗi vòng loại khoảng một nửa đoạn còn lại. Hàm chỉ dùng `O(1)` bộ nhớ phụ. |
| Gọi `slots.insert(i, (time, code))` | `O(n)` trong trường hợp xấu nhất | Có `n - i` phần tử cần dịch sang phải. Chèn ở đầu phải dịch cả `n` phần tử, chèn cuối không cần dịch phần tử nào. |

Tổng thời gian của `book` là **O(n)**. Ngay cả khi chèn cuối, hàm vẫn duyệt đủ `n` đơn để dựng danh sách giờ. Bộ nhớ phụ là **O(n)** cho `times`.

Một cách cải tiến là tìm kiếm nhị phân trực tiếp trên `slots`, dùng `slots[mid][0]` để so giờ tại mỗi bước. Như vậy có thể bỏ bước tạo `times` và giảm bộ nhớ phụ cho việc tìm vị trí xuống `O(1)`. Việc dịch phần tử khi chèn vẫn có thể tốn `O(n)`. Bản nộp giữ nguyên `book` theo đề.

## 7. Nếu đổi quy định

Nếu đơn mới được ưu tiên trước các đơn cũ cùng giờ, chỉ cần đổi dòng 8 của bản đã sửa thành `if times[mid] >= t:` và giữ `while lo <= hi:`. Khi gặp giờ bằng `t`, hàm sẽ lưu vị trí đó rồi tìm tiếp bên trái. Trên lịch ban đầu, GH106 sẽ vào vị trí 2, trước GH103 và GH104.

## 8. Bộ dữ liệu thử

Mỗi dòng là một lần gọi `book` độc lập trên một bản chép của lịch đầu vào. `S` là lịch 5 đơn ở mục 1, `S[:1]` gồm một đơn đầu và `S[:2]` gồm hai đơn đầu. Hai cột kết quả ghi **vị trí chèn** rồi đến **thứ tự mã đơn sau khi chèn**. Để bảng gọn, mã đơn được viết bằng ba chữ số cuối, ví dụ `101` là `GH101`.

| Trường hợp | Lịch đầu vào | Giờ và mã mới | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|---|
| 1. Lịch rỗng | `[]` | `09:00`, `GH100` | `0` · 100 | `0` · 100 |
| 2. Trùng giờ ở giữa | `S` | `09:00`, `GH106` | `4` · 101 → 102 → 103 → 104 → 106 → 105 | `4` · 101 → 102 → 103 → 104 → 106 → 105 |
| 3. Sớm hơn mọi đơn | `S[:1]` | `07:30`, `GH107` | `0` · 107 → 101 | `0` · 107 → 101 |
| 4. Muộn hơn mọi đơn | `S[:2]` | `11:00`, `GH108` | `2` · 101 → 102 → 108 | `2` · 101 → 102 → 108 |
| 5. Trùng giờ đơn cuối | `S` | `10:30`, `GH109` | `5` · 101 → 102 → 103 → 104 → 105 → 109 | `5` · 101 → 102 → 103 → 104 → 105 → 109 |

Ở bộ thử 5, GH105 là đơn cuối của lịch ban đầu nên GH109 được thêm vào vị trí **5**. Trong kịch bản liên tiếp ở mục 5, lịch đã có 8 đơn nên vị trí chèn là **7**.

Cả 5 bộ thử đều khớp vị trí và thứ tự mã dự kiến. Chạy `python lich_lay_hang.py` cho bốn vị trí `4, 0, 7, 7` và đúng thứ tự 9 đơn. Chạy `pytest -q` với tệp kiểm thử gốc cho kết quả `4 passed`.
