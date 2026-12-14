# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| `1. Xem lộ trình` | Không cần nhập thêm | In nối tiếp `1. <điểm 1> -> 2. <điểm 2> -> ...` | Lộ trình rỗng → `Lộ trình hiện đang trống.` |
| `2. Chèn điểm dừng` | `pos` (`int` qua `read_pos`), `name` (`str`) | Chèn `name` đã `strip()` vào vị trí `pos`; in `Đã chèn vào vị trí <pos> (dịch <shifts> điểm).` | `pos` không phải số nguyên → `Lỗi: Vị trí phải là số nguyên`; `pos < 1` hoặc `pos > len + 1` → `Lỗi: Vị trí phải từ 1 đến <len + 1>`; tên rỗng hoặc dài hơn 40 ký tự → `Lỗi: Tên điểm dừng phải có từ 1 đến 40 ký tự` |
| `3. Xóa điểm dừng` | `pos` (`int` qua `read_pos`) | Xóa điểm ở vị trí `pos`, dịch trái các điểm sau và `pop()` ô cuối; in `Đã xóa <tên> (dịch <shifts> điểm).` | `pos` không phải số nguyên → `Lỗi: Vị trí phải là số nguyên`; `pos < 1` hoặc `pos > len` (gồm cả lộ trình rỗng với `len = 0`) → `Lỗi: Vị trí phải từ 1 đến <len>` |
| `4.1. Đảo ngược lộ trình` | Chọn `1` trong menu phụ (`str`) | Đảo ngược toàn bộ tại chỗ bằng hai chỉ số; in `Đã đảo ngược (<swaps> lần đổi chỗ).` | Lộ trình rỗng hoặc 1 điểm → đổi chỗ `0` lần |
| `4.2. Xoay lộ trình từ điểm k` | Chọn `2` trong menu phụ, `k` (`int` qua `read_pos`) | Xoay tại chỗ bằng 3 lần đảo đoạn để điểm thứ `k` lên đầu; in `Đã xoay (<swaps> lần đổi chỗ).` | `k` không phải số nguyên → `Lỗi: Vị trí phải là số nguyên`; `k < 1` hoặc `k > len` → `Lỗi: Vị trí phải từ 1 đến <len>` |
| `5. Thoát` / chọn sai | `choice` (`str`) | Nhập `5` → `Chúc tài xế giao hàng thuận lợi!` rồi kết thúc | Menu phụ nhập khác `1-2` → `Lựa chọn không hợp lệ.`; menu chính nhập khác `1-5` → `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `route = make_route()` với 5 điểm mẫu (`Kho Quận 1`, `Chợ Bến Thành`, `Nhà thờ Đức Bà`, `Landmark 81`, `Thảo Điền`).
2. Vòng lặp `while True` gọi `show_menu()` và đọc `choice`.
3. Trong khối `try ... except ValueError as err`:
   - Nhánh `1`: in lộ trình đánh số từ `1` nối bằng ` -> `.
   - Nhánh `2`: gọi `read_pos` đọc `pos`, đọc tiếp `name` rồi mới gọi `insert_stop(route, pos, name)` để chèn thủ công bằng cách `append(None)` và dịch phải từ cuối về `pos - 1`.
   - Nhánh `3`: gọi `read_pos` đọc `pos`, gọi `remove_stop(route, pos)` để dịch trái từ `pos` về cuối rồi `route.pop()`.
   - Nhánh `4`: in menu phụ cho chọn đảo ngược (`reverse_route`) hoặc xoay (`rotate_route`) thực hiện tại chỗ bằng `reverse_range`.
   - Nhánh `5`: in lời chúc và thoát vòng lặp.
4. Mọi lỗi nhập liệu hay chỉ số ngoài biên đều ném `ValueError` và được `main()` in dạng `Lỗi: <thông báo>`.

## 3. Số điểm phải dịch

Xét danh sách có $n$ điểm dừng (với mẫu `SAMPLE` thì $n = 5$):

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
| --- | --- | --- | --- | --- |
| Chèn | Dịch $n$ điểm (với `SAMPLE`: $5$ điểm) | Dịch $n - (\text{pos} - 1)$ điểm (với `SAMPLE`, chèn vị trí 3: $3$ điểm) | Chèn ở vị trí $n + 1$: dịch $0$ điểm | $O(n)$ thời gian, $O(1)$ bộ nhớ phụ |
| Xóa | Dịch $n - 1$ điểm (với `SAMPLE`: $4$ điểm) | Dịch $n - \text{pos}$ điểm (với `SAMPLE`, xóa vị trí 3: $2$ điểm) | Xóa ở vị trí $n$: dịch $0$ điểm | $O(n)$ thời gian, $O(1)$ bộ nhớ phụ |

## 4. Xoay bằng ba lần đảo

Áp dụng trên `SAMPLE = ["Kho Quận 1", "Chợ Bến Thành", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` ($n = 5$) với $k = 3$ (muốn bắt đầu từ `"Nhà thờ Đức Bà"`, tức đảo hai đoạn `route[0..1]` và `route[2..4]` rồi đảo cả `route[0..4]`):

| Bước | Lộ trình sau bước |
| --- | --- |
| Đảo đoạn đầu | `["Chợ Bến Thành", "Kho Quận 1", "Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền"]` (1 lần đổi chỗ) |
| Đảo đoạn sau | `["Chợ Bến Thành", "Kho Quận 1", "Thảo Điền", "Landmark 81", "Nhà thờ Đức Bà"]` (1 lần đổi chỗ) |
| Đảo cả list | `["Nhà thờ Đức Bà", "Landmark 81", "Thảo Điền", "Kho Quận 1", "Chợ Bến Thành"]` (2 lần đổi chỗ) |

Số lần đổi chỗ, bộ nhớ phụ: Với `SAMPLE` và $k = 3$, tổng số lần đổi chỗ là $1 + 1 + 2 = 4$. Tổng quát cho mảng $n$ phần tử xoay tại $k > 1$, tổng số lần đổi chỗ là $\lfloor (k - 1)/2 \rfloor + \lfloor (n - k + 1)/2 \rfloor + \lfloor n/2 \rfloor \le n$ (thời gian $O(n)$) và hoàn toàn tại chỗ nên bộ nhớ phụ là $O(1)$ (với `k = 1` không cần đảo, `0` lần đổi chỗ).
