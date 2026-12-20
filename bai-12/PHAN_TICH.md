# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | `code: str`, `max_uses: int` | `str`: `"Đã thêm mã <CODE> (<max_uses> lượt)"` | - Bẫy 3 (chữ thường/khoảng trắng): chuẩn hóa bằng `normalize`.<br>- Bẫy 4 (đã tồn tại): `"Mã đã tồn tại: <CODE>"` (không ghi đè).<br>- Bẫy 4 (`max_uses < 1`): `"Số lượt không hợp lệ: <max_uses>"`. |
| `use` | `customer: str`, `code: str` | `str`: `"Áp dụng <CODE> cho <CUSTOMER> (còn <còn lại> lượt)"` | - Bẫy 3: chuẩn hóa cả `customer` và `code`.<br>- Mã không tồn tại: `"Mã không tồn tại: <CODE>"`.<br>- Bẫy 1 (đã dùng): `"<CUSTOMER> đã dùng mã <CODE>"`.<br>- Bẫy 2 (hết lượt): `"Mã <CODE> đã hết lượt"`. |
| `remaining` | `code: str` | `int`: số lượt còn lại (`>= 0`) | - Bẫy 3: chuẩn hóa `code`.<br>- Mã không tồn tại: `-1`. |

## 2. Chạy tay use của kịch bản

| Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | `1` | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã không tồn tại: TET2026` |

## 3. Thiết kế dữ liệu, khóa tuple

- Dùng **`self.remaining_uses = {}`** (`dict[str, int]`): ánh xạ `mã_chuẩn_hóa -> số_lượt_còn_lại`, giúp kiểm tra tồn tại, đọc và trừ lượt trong **O(1)** trung bình.
- Dùng **`self.used = set()`** (`set[tuple[str, str]]`): lưu các cặp `(customer_norm, code_norm)` đã áp dụng thành công, giúp kiểm tra trùng lặp trong **O(1)** trung bình.
- **Vì sao dùng `tuple`?** Vì phần tử của `set` bắt buộc phải **bất biến (immutable) và băm được (hashable)**. `tuple` gồm 2 chuỗi `str` thỏa mãn điều kiện này, còn `list` thì không băm được (sẽ gây lỗi `TypeError`).

## 4. Thứ tự kiểm tra

- Thứ tự bắt buộc trong `use`: **(1) Mã tồn tại → (2) Khách đã dùng mã này chưa → (3) Mã còn lượt không**.
- **Ví dụ khi đổi thứ tự (2) và (3):** Khi `XANH50` đã dùng hết lượt (`remaining == 0`) và `KH001` (người đã từng dùng `XANH50`) gọi lại `use("KH001", "XANH50")`:
  - **Đúng thứ tự** (*đã dùng* trước *hết lượt*): trả `"KH001 đã dùng mã XANH50"`.
  - **Đổi ngược thứ tự** (*hết lượt* trước *đã dùng*): trả `"Mã XANH50 đã hết lượt"`.

## 5. Chi phí nếu dùng list

- Nếu lưu danh sách khách đã dùng của một mã bằng `list`, mỗi lần kiểm tra `in` phải duyệt tuần tự tối đa 60.000 phần tử.
- Với 100.000 yêu cầu của 80.000 khách cho mã 60.000 lượt, tổng số phép so sánh vào khoảng:
  $$\frac{60.000 \times 60.000}{2} + 40.000 \times 60.000 \approx 4{,}2 \times 10^9 \text{ phép so sánh}$$
- Chi phí $O(n \cdot k)$ này rất chậm trong Python và không đạt yêu cầu hoàn thành trong 2 giây ở Bẫy 5.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Bẫy 1: `add_code("A", 2)`, `use("K1", "A")`, `use("K1", "A")` | `K1 đã dùng mã A`, `remaining("A") == 1` | Đạt |
| Bẫy 1 (mã khác): `add_code("B", 1)`, `use("K1", "B")` | `Áp dụng B cho K1 (còn 0 lượt)` | Đạt |
| Bẫy 2: `use("K2", "B")` (khi `B` còn 0 lượt) | `Mã B đã hết lượt`, `remaining("B") == 0` | Đạt |
| Bẫy 3: `use("  k1 ", " a ")` | `K1 đã dùng mã A` | Đạt |
| Bẫy 4 (trùng mã): `add_code("a ", 5)` | `Mã đã tồn tại: A`, số lượt không đổi | Đạt |
| Bẫy 4 (số lượt `< 1`): `add_code("C", 0)` | `Số lượt không hợp lệ: 0` | Đạt |
| Bẫy 5: 100.000 yêu cầu, 80.000 khách, 60.000 lượt | `< 2 giây`, đúng 60.000 lượt áp dụng | Đạt |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize(text)` | $O(\|text\|)$ (coi như $O(1)$ với mã ngắn) | $O(\|text\|)$ |
| `add_code(code, max_uses)` | $O(1)$ trung bình | $O(1)$ |
| `use(customer, code)` | $O(1)$ trung bình | $O(1)$ |
| `remaining(code)` | $O(1)$ trung bình | $O(1)$ |
