# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Chọn `1`; tiêu chí `1`, `2` hoặc `3` (`str`) | Danh sách `1..n` dạng `<STT>. <Mã> \| <Giờ> \| P<Phòng> \| <Phim> \| <Ghế> ghế` trên bản sao | Bẫy 1 (cùng 42 ghế): `S03` (09:15) -> `S06` (19:30, P1) -> `S01` (19:30, P3). Bẫy 2 (cùng giờ): phòng nhỏ trước (`S02` P1 trước `S03` P2). Bẫy 3: lịch gốc không đổi. Tiêu chí sai: `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`. |
| 2. Đặt vé | Chọn `2`, `code`, `seats_text` (`str`) | `Đã đặt vé suất <MÃ>, còn <n> ghế` (mã không phân biệt hoa thường) | Bẫy 4: mã không có -> `Lỗi: Không có suất <MÃ>`; suất 0 ghế -> `Lỗi: Suất <MÃ> đã hết vé`; số vé ngoài `1..ghế trống` -> `Lỗi: Số vé phải từ 1 đến <ghế trống>`. |
| 3. Xem suất còn vé | Chọn `3` (`str`) | Các suất có `ghế > 0`, xếp theo tiêu chí `1` | Suất về `0` ghế không còn xuất hiện trong danh sách; nếu hết mọi suất thì báo `Không còn suất nào có vé`. |
| 4. Thoát | Chọn `4` (`str`) | `Tạm biệt!` và kết thúc | Chọn ngoài `1..4`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `shows = make_shows()`.
2. Lặp: gọi `show_menu()`, đọc `choice = input("Chọn chức năng (1-4): ").strip()`:
   - `"1"`: in 3 tiêu chí, đọc `criterion`, gọi `sort_shows(shows, criterion)` và `show_rows(...)`; bắt `ValueError` in `Lỗi: <thông báo>`.
   - `"2"`: nhập `code`, `seats_text`, gọi `book(shows, code, seats_text)`, in `Đã đặt vé suất <mã>, còn <n> ghế`; bắt `ValueError` in `Lỗi: <thông báo>`.
   - `"3"`: gọi `still_open(shows)` rồi `show_rows(...)`.
   - `"4"`: in `Tạm biệt!` và `break`.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

| Mã suất | Dữ liệu | Khóa `(-ghế, giờ, phòng)` | Thứ tự sau `sorted` |
|---|---|---|---|
| `S02` | `09:15, P1, 120 ghế` | `(-120, '09:15', 1)` | 1 |
| `S05` | `14:00, P2, 80 ghế` | `(-80, '14:00', 2)` | 2 |
| `S03` | `09:15, P2, 42 ghế` | `(-42, '09:15', 2)` | 3 |
| `S06` | `19:30, P1, 42 ghế` | `(-42, '19:30', 1)` | 4 |
| `S01` | `19:30, P3, 42 ghế` | `(-42, '19:30', 3)` | 5 |
| `S04` | `21:50, P1, 0 ghế` | `(0, '21:50', 1)` | 6 |


## 4. Vì sao reverse=True sai

Nếu dùng khóa `(s[4], s[2], s[3])` với `reverse=True`, Python đảo ngược **toàn bộ** thứ tự từ điển của tuple nên cả `giờ` và `phòng` đều bị xếp **giảm dần**.

Ở nhóm cùng `42` ghế, kết quả bị sai thành: `S01 (19:30, P3)` -> `S06 (19:30, P1)` -> `S03 (09:15, P2)` (giờ muộn `19:30` đứng trước `09:15`, và `P3` đứng trước `P1`), ngược với thứ tự đúng `S03 -> S06 -> S01`.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows`:** thời gian $\text{O}(n \log n)$ (thuật toán Timsort của `sorted`), bộ nhớ phụ $\text{O}(n)$ do tạo list mới; 20.000 suất xếp xong dễ dàng trong dưới 2 giây.
- **`sorted()` trả về list mới còn `list.sort()` trả về `None`:** `sorted()` là hàm tổng quát nhận mọi iterable và tạo một danh sách mới đã sắp xếp nên giữ nguyên dữ liệu gốc; còn `list.sort()` là phương thức sắp xếp **tại chỗ** (in-place) trực tiếp trên list hiện có để tiết kiệm bộ nhớ, và theo quy ước Python các thao tác biến đổi tại chỗ trả về `None`.
