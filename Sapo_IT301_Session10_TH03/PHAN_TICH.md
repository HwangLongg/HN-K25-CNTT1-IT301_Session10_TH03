# Phân tích và thiết kế: mẫu in Sapo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả khi hợp lệ | Trường hợp sai |
|---|---|---|---|
| 1. Xem mẫu | Phím `1` | Liệt kê các mẫu theo số thứ tự | Chưa có mẫu thì không có dòng mẫu nào |
| 2. Thêm mẫu | Phím `2`, chuỗi mẫu (1–200 ký tự sau khi `strip()`) | `Đã thêm mẫu <n>.` và lưu vào danh sách | Rỗng/quá dài: `Lỗi: Mẫu in phải có từ 1 đến 200 ký tự`; sai ngoặc/nháy: `Lỗi: <chi tiết>` và không lưu |
| 3. Kiểm tra | Phím `3`, chế độ `1` hoặc `2`, chuỗi mẫu | Chế độ 1: `Hợp lệ`; chế độ 2: `Hợp lệ` nếu đúng | Chế độ 1: `Không hợp lệ`; chế độ 2: vị trí và lý do; chọn sai chế độ: `Lựa chọn không hợp lệ.` |
| 4. Thoát | Phím `4` | `Đã lưu các mẫu in. Tạm biệt!` | Không có |
| Menu sai | Phím khác 1–4 | Không có | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

**Những bẫy cần kiểm tra:**

- `([)]`: không hợp lệ ở vị trí 3 vì `)` không khớp với `[` ở vị trí 2.
- `"{" "}"`: hợp lệ vì tất cả dấu ngoặc nằm trong nháy kép.
- `Lời cảm ơn "hẹn gặp lại`: lỗi nháy kép chưa đóng ở vị trí 12.
- `a)(`: phải báo dấu `)` không có dấu mở ở vị trí 2, ngay khi đọc tới đó.
- `{[(`: hết chuỗi còn ngoặc mở, báo dấu `(` ở vị trí 3 vì là dấu mở gần cuối nhất.
- Chuỗi rỗng, toàn khoảng trắng hoặc dài hơn 200 ký tự bị chặn tại `clean()` khi thêm/kiểm tra bằng menu.

## 2. Luồng chương trình

1. Tạo danh sách mẫu bằng `make_templates()` và in menu.
2. Chọn `1`: duyệt danh sách mẫu, in số thứ tự và nội dung.
3. Chọn `2`: nhập mẫu → `clean()` → `check_template()` → chỉ thêm nếu không có lỗi.
4. Chọn `3`: chọn kiểu kiểm tra; nếu sai lựa chọn thì báo lỗi rồi quay lại menu. Nếu đúng, nhập và làm sạch mẫu. Kiểu `1` dùng `is_balanced()` để báo đúng/sai; kiểu `2` dùng `check_template()` để báo lỗi cụ thể.
5. Chọn `4`: in lời chào và kết thúc. Chọn sai: in thông báo và tiếp tục vòng lặp. Lỗi dữ liệu bắt bằng `ValueError`, không làm dừng chương trình.

**Cách `check_template()` hoạt động:**

- Duyệt từng ký tự, đánh số vị trí bắt đầu bằng 1.
- Dùng `quote_pos` để nhớ vị trí nháy kép chưa đóng. Trong nháy kép thì bỏ qua các ngoặc.
- Gặp ngoặc mở ngoài nháy kép: `push((dấu, vị trí))` vào `LinkedStack`.
- Gặp ngoặc đóng: nếu stack rỗng, báo **đóng thừa**; nếu ngoặc ở đỉnh khác loại, báo **không khớp**. Cả hai đều trả lỗi ngay, không xét các ký tự sau.
- Hết chuỗi: nếu nháy kép chưa đóng thì báo vị trí nháy kép; nếu còn ngoặc mở thì dùng `peek()` để báo dấu mở gần cuối nhất; nếu không còn lỗi thì trả `None`.

## 3. Chạy tay `check_template`

Trong bảng, stack viết theo **đáy → đỉnh**; mỗi phần tử ghi `(dấu, vị trí)`.

| Mẫu | Ký tự (vị trí) | Ngăn xếp (đáy → đỉnh) | Kết luận |
|---|---|---|---|
| `Giảm (10%]` | `(` (6) | `[(, 6)]` | Đẩy dấu mở vào stack |
| `Giảm (10%]` | `]` (10) | Rỗng (đã lấy `(` ra để so) | Lỗi: `]` không khớp `(` ở vị trí 6; trả ngay |
| `([)]` | `(` (1) | `[(, 1)]` | Đẩy dấu mở |
| `([)]` | `[` (2) | `[(, 1), ([, 2)]` | Đẩy tiếp dấu mở |
| `([)]` | `)` (3) | Còn `[(, 1)]` sau khi lấy `[` | Lỗi: `)` không khớp `[` ở vị trí 2; trả ngay |

Dấu ngoặc trong hai ví dụ không xuất hiện trong nháy kép nên đều được kiểm tra.

## 4. Big-O, bộ nhớ

- Không thể chỉ đếm số dấu mở và đóng. Ví dụ `([)]` có đủ 2 dấu mở và 2 dấu đóng nhưng đóng **sai thứ tự**. Chỉ đếm tổng còn bỏ qua cả chuyện khác loại ngoặc.
- Gọi `n` là độ dài mẫu, mỗi ký tự được đọc tối đa một lần; `push`, `pop`, `peek`, `is_empty` của `LinkedStack` đều **O(1)**. Vậy kiểm tra một mẫu mất **O(n)** thời gian.
- Bộ nhớ phụ nhiều nhất **O(n)** khi có nhiều dấu mở liên tiếp không nằm trong nháy kép, ví dụ `((((` hoặc `{[(`. Mỗi dấu mở tạo một node lưu dấu và vị trí. Trường hợp không có ngoặc thì stack tốn **O(1)**.
- Khi thêm mẫu vào danh sách, `clean` và `check_template` mất **O(n)** thời gian; `is_balanced` chỉ gọi lại `check_template` nên cũng **O(n)**.
