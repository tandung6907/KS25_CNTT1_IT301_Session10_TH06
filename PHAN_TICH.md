# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem màn hình | Chọn `1` | Mỗi đơn một dòng `MÃ \| món`, rồi `Đang hiện k/6 đơn` | Không nhập thêm. Màn hình mẫu lúc đầu có 5 đơn nên in `Đang hiện 5/6 đơn` |
| 2. Thêm đơn | Chọn `2`, rồi tên món (chuỗi) | `Đã thêm JB006: Cơm gà sốt cay.` Mã tăng dần `JB` + 3 số. Khoảng trắng hai đầu được bỏ | Bẫy 1: đã đủ 6 đơn thì thêm dòng `JB001 rời màn hình.` (đúng đơn cũ nhất). Bẫy 2: vừa làm xong một đơn, còn chỗ, thì không in dòng rời màn hình. Bẫy 4: tên trống, toàn dấu cách, hoặc dài hơn 40 ký tự → `Lỗi: Tên món phải có từ 1 đến 40 ký tự` (không cấp mã mới) |
| 3. Bếp làm xong | Chọn `3`, rồi mã đơn (chuỗi) | `Đã xong JB004: Gà giòn 1 miếng.` Gõ thường hoặc thừa dấu cách vẫn đúng (`jb004`) | Bẫy 4: mã không còn trên màn hình → `Lỗi: Đơn JB001 không có trên màn hình` |
| 4. Đo ba cách | Chọn `4` | Bảng mili giây của `del items[0]`, cắt lát, `deque` với N = 1000, 2000, 4000 (mỗi cách thêm 20.000 số) | Bẫy 3 (hàm giữ N phần tử): thêm ít hơn N số thì cả ba cách giữ hết, đúng thứ tự |
| 5. Thoát | Chọn `5` | `Bếp đóng ca. Tạm biệt!` | Chọn khác 1–5 (ví dụ `x`) → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` Lỗi dữ liệu chỉ in `Lỗi: ...`, chương trình không dừng |

## 2. Luồng chương trình

1. Tạo màn hình mẫu: 5 đơn JB001–JB005, deque tối đa 6 chỗ.
2. In menu, đọc một số.
3. `1`: in từng đơn đang có và `Đang hiện k/6 đơn`.
4. `2`: đọc món, gọi `add_order`. Hợp lệ thì in đơn mới; nếu deque đã đầy thì in đơn bị đẩy ra. Tên sai thì in `Lỗi: ...`.
5. `3`: đọc mã, gọi `finish`. Có đơn thì xóa và in `Đã xong ...`. Không có thì in `Lỗi: ...`.
6. `4`: đo ba cách với N = 1000, 2000, 4000 rồi in bảng.
7. `5`: in lời tạm biệt và thoát. Số khác: báo lựa chọn không hợp lệ.
8. Trừ khi chọn thoát, quay lại bước 2.

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| del items[0] | O(N) khi list đã đủ N (xóa đầu phải dồn cả list) | O(m × N) |
| cắt lát | O(N) (mỗi lần chép tối đa N phần tử sang list mới) | O(m × N) |
| deque(maxlen) | O(1) (thêm cuối và bỏ đầu đều nhanh, không phụ thuộc N) | O(m) |

Cắt lát cùng bậc O(N) với `del items[0]` nhưng chậm hơn vì vừa cấp phát list mới vừa chép. `deque` gần như không đổi khi N tăng.

Phiên bản Python 3.14.6, máy đo: Windows 10.

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---|---|---|
| 1.000 | 14.3 | 78.6 | 1.0 |
| 2.000 | 29.7 | 127.4 | 1.0 |
| 4.000 | 48.2 | 205.2 | 1.3 |

N gấp đôi:

- `del items[0]`: tăng khoảng 2 lần (14.3 → 29.7 → 48.2).
- Cắt lát: tăng khoảng 1,6 lần (78.6 → 127.4 → 205.2).
- `deque`: khoảng 1 lần, gần như không đổi (1.0 → 1.0 → 1.3).

## 4. finish và kết luận

`finish` dùng `remove` trên deque: phải tìm đúng đơn rồi dồn các phần tử phía sau, nên mỗi lần xóa là O(N). Màn hình chỉ có 6 đơn, O(6) rất nhỏ, nên cách này ổn.

Nếu N = 100.000, mỗi lần xóa một đơn ở giữa hàng mất cỡ trăm nghìn bước. Màn hình bếp không cần hàng lớn như vậy. Phần báo cáo chỉ việc giữ N sự kiện mới nhất (thêm vào cuối, không xóa giữa chừng), nên `deque(maxlen=N)` vẫn là O(1) mỗi lần thêm.

Jollibee nên dùng `deque(maxlen)`. Màn hình 6 đơn tự đẩy đơn cũ và vẫn xóa được đơn bất kỳ. Báo cáo hàng nghìn sự kiện thì deque không chậm thêm khi N tăng, còn hai cách dùng list thì chậm theo N.
