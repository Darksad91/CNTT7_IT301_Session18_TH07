# Phân tích và thiết kế: hợp nhất đơn flash sale Shopee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem đơn 2 máy chủ** | Chọn `1` (`str`) | In danh sách đơn của `Máy chủ A` và `Máy chủ B` theo thứ tự gốc | Không sửa dữ liệu gốc của hai máy chủ (Bẫy 3) |
| **2. Chọn giải pháp** | Chọn `2`, rồi nhập `1` hoặc `2` (`str`, có thể có khoảng trắng) | `Đang dùng giải pháp <1\|2>` | Nhập khác `1`/`2` (vd `3`, chữ): `Lỗi: Giải pháp phải là 1 hoặc 2` |
| **3. Xem danh sách hợp nhất** | Chọn `3` (`str`) | In danh sách đã gộp + `Giải pháp <g>: <n> đơn, <c> phép so sánh` | Cùng thời điểm -> đơn máy chủ A trước (Bẫy 1); một hoặc hai máy chủ rỗng -> trả list mới, không lỗi (Bẫy 2, 3) |
| **4. Phân bổ hàng** | Chọn `4`, nhập số lượng tồn kho (`str` biểu diễn `int` từ `1..100000`) | Từng dòng `<mã> nhận <k> sp` và `Giao cho <n> đơn` | Hết hàng giữa đơn -> đơn cuối nhận phần còn lại, các đơn sau không giao (Bẫy 4); nhập `0`, số âm, `>100000`, chữ, rỗng -> `Lỗi: Số hàng phải là số nguyên từ 1 đến 100000` |
| **5. Đo so sánh** | Chọn `5` (`str`) | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms) \| so sánh 1 \| so sánh 2` với `n = 2000, 4000, 8000` | Dữ liệu lớn 200.000 đơn chạy với giải pháp 2 hoàn thành dưới 2 giây, không dùng `sort()`/`sorted()` (Bẫy 5) |
| **6. Thoát / Nhập sai menu** | Chọn `6` hoặc chuỗi khác `1..6` (`str`) | Chọn `6`: `Tạm biệt!` và thoát | Nhập ngoài `1..6`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` và lặp lại menu |

---

## 2. Luồng chương trình

```text
1. Khởi tạo server_a, server_b = make_servers()
2. Đặt giải pháp mặc định: current_which = "2", merge_fn = merge_v2
3. Lặp vô hạn:
   - In menu (1..6) và đọc choice
   - Nếu choice == "1": in server_a, server_b
   - Nếu choice == "2": in menu phụ, đọc which; gọi choose(which) -> cập nhật merge_fn hoặc in "Lỗi: ..."
   - Nếu choice == "3": gọi merge_fn(server_a, server_b) -> in kết quả và số phép so sánh
   - Nếu choice == "4": hợp nhất bằng merge_fn, đọc số hàng -> gọi allocate(...) -> in các đơn nhận hoặc in "Lỗi: ..."
   - Nếu choice == "5": gọi benchmark() -> in bảng so sánh theo từng n
   - Nếu choice == "6": in "Tạm biệt!" rồi thoát vòng lặp
   - Khác: in thông báo lựa chọn không hợp lệ
```

---

## 3. Hai giải pháp: ý tưởng, hình, mã giả

### Ý tưởng
- **Giải pháp 1 (`merge_v1`) — Nối rồi Merge Sort:** Nối `server_a + server_b` thành một list mới rồi chạy thuật toán Merge Sort tự viết (chia đôi đệ quy đến mảng 1 phần tử rồi trộn lại).
- **Giải pháp 2 (`merge_v2`) — Trộn trực tiếp hai danh sách đã xếp (Two Pointers):** Vì `server_a` và `server_b` đã tăng dần theo thời điểm, chỉ cần dùng 2 chỉ số `i, j` đi một lượt từ đầu đến cuối hai danh sách, luôn chọn phần tử có thời điểm nhỏ hơn (hoặc từ `A` nếu bằng nhau).

### Minh họa hợp nhất 8 đơn mẫu

Dữ liệu mẫu:
- `A = [01(SP10001), 03(SP10004), 03(SP10005), 07(SP10008)]`
- `B = [02(SP10002), 03(SP10003), 05(SP10006), 06(SP10007)]`

```text
Giải pháp 1 (Nối A+B rồi chia để trị - 15 phép so sánh):
[01, 03A4, 03A5, 07, 02, 03B3, 05, 06]
   ├── Chia: [01, 03A4, 03A5, 07] (4 so sánh nội bộ)
   └── Chia: [02, 03B3, 05, 06]   (4 so sánh nội bộ)
   └── Trộn cuối 2 nửa (7 so sánh) -> [01, 02, 03A4, 03A5, 03B3, 05, 06, 07]

Giải pháp 2 (Trộn 1 lượt hai con trỏ i, j - 7 phép so sánh):
i=0(01) vs j=0(02) -> chọn 01 (A) | so sánh: 1
i=1(03) vs j=0(02) -> chọn 02 (B) | so sánh: 2
i=1(03) vs j=1(03) -> chọn 03A4   | so sánh: 3 (<= ưu tiên A)
i=2(03) vs j=1(03) -> chọn 03A5   | so sánh: 4 (<= ưu tiên A)
i=3(07) vs j=1(03) -> chọn 03B3   | so sánh: 5
i=3(07) vs j=2(05) -> chọn 05 (B) | so sánh: 6
i=3(07) vs j=3(06) -> chọn 06 (B) | so sánh: 7
j hết -> chép phần còn lại của A: 07 (SP10008) -> xong!
```

### Mã giả

```text
Hàm merge_two(left, right):
    kq = [], cmp = 0, i = 0, j = 0
    Khi i < len(left) và j < len(right):
        cmp += 1
        Nếu left[i].time <= right[j].time:
            thêm left[i] vào kq; i += 1
        Ngược lại:
            thêm right[j] vào kq; j += 1
    Nối phần dư của left[i:] và right[j:] vào kq
    Trả về (kq, cmp)

Hàm merge_v1(A, B):
    Trả về merge_sort(list(A) + list(B))   # chia đôi đệ quy rồi gọi merge_two

Hàm merge_v2(A, B):
    Trả về merge_two(A, B)
```

---

## 4. Số phép so sánh; tính ổn định của giải pháp 1

- **Trên dữ liệu mẫu (8 đơn):**
  - `merge_v1`: **15** phép so sánh (chia đôi tốn 4 + 4 cho hai nửa 4 phần tử, cộng 7 phép ở lượt trộn cuối).
  - `merge_v2`: **7** phép so sánh (chỉ thực hiện đúng lượt trộn cuối; phần tử cuối `10:00:07` không cần so khi B đã hết).
- **Theo kích thước $n$ (mỗi máy chủ $n/2$ đơn):**
  - `merge_v1`: $\approx n \log_2 n$ phép so sánh, độ phức tạp **$O(n \log n)$** (xếp lại cả những đoạn vốn đã có thứ tự).
  - `merge_v2`: tối đa $n - 1$ phép so sánh (ít nhất $\frac{n}{2}$), độ phức tạp **$O(n)$**.
- **Vì sao giải pháp 1 giữ đúng quy định "cùng thời điểm thì máy chủ A trước":**
  1. **Thứ tự nối:** Ghép `server_a` đứng trước `server_b` nên mọi đơn của A luôn có chỉ số ban đầu nhỏ hơn đơn của B.
  2. **Tính ổn định (stability):** Khi trộn hai mảng con trong `merge_two`, ta dùng điều kiện `<=` (`left[i][0] <= right[j][0]`) để luôn lấy phần tử bên trái trước khi bằng nhau. Nhờ đó, thứ tự tương đối ban đầu (A trước B, và thứ tự nội bộ trong từng máy chủ) được bảo toàn hoàn toàn.

---

## 5. So sánh 5 tiêu chí và số đo

| Tiêu chí | Giải pháp 1 (`merge_v1`) | Giải pháp 2 (`merge_v2`) |
|---|---|---|
| **Tốc độ** | Chậm hơn rõ rệt: $O(n \log n)$ | Rất nhanh: $O(n)$, đi đúng 1 lượt |
| **Bộ nhớ** | Tốn thêm bộ nhớ phụ cho đệ quy và các lát cắt `items[:mid]` | Tiết kiệm: chỉ tạo 1 list kết quả kích thước $n$ ($O(n)$) |
| **Độ dễ đọc** | Cần hiểu chia để trị & đệ quy Merge sort | Ngắn gọn, trực quan với 2 con trỏ |
| **Dễ bảo trì** | Dài hơn (gồm cả hàm chia và hàm trộn) | Dễ sửa và kiểm thử vì chỉ có 1 vòng lặp |
| **Phù hợp bối cảnh** | Dư thừa khi dữ liệu hai máy chủ đã xếp sẵn | Phù hợp tuyệt đối vì tận dụng được tính chất đã sắp xếp |

**Số đo thực tế (chức năng 5):**
- Phiên bản Python, máy đo: **Python 3.15.2** trên **Windows**

| $n$ | Giải pháp 1 (ms) | Giải pháp 2 (ms) | So sánh 1 | So sánh 2 |
|---:|---:|---:|---:|---:|
| 2000 | 11.2 | 0.7 | 11795 | 1931 |
| 4000 | 23.3 | 3.6 | 25699 | 3971 |
| 8000 | 53.3 | 4.9 | 55451 | 7995 |

*(Ghi chú: ở $n = 8000$, số phép so sánh của giải pháp 2 chỉ bằng $7995 / 55451 \approx 14.4\%$ so với giải pháp 1).*

---

## 6. Lựa chọn

- **Chọn Giải pháp 2 (`merge_v2`)** làm mặc định cho hệ thống Shopee Flash Sale vì:
  1. Cho kết quả giống hệt Giải pháp 1 (đúng quy tắc ưu tiên máy chủ A khi cùng thời điểm).
  2. Giảm độ phức tạp từ $O(n \log n)$ xuống $O(n)$ — với 200.000 đơn chỉ mất dưới 2 giây và ít tốn bộ nhớ hơn.
- **Khi nào Giải pháp 1 vẫn cần:** Khi dữ liệu từ một hoặc cả hai máy chủ **chưa được sắp xếp** theo thời điểm (ví dụ: log đơn bị trễ mạng, ghi không theo thứ tự thời gian, hoặc cần gộp từ nguồn dữ liệu thô chưa sort). Khi đó chỉ trộn một lượt (`merge_v2`) sẽ cho kết quả sai, buộc phải sắp xếp lại toàn bộ bằng `merge_v1`.
