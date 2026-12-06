# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1.1 Kiểm tra một mã | `raw_code` (`str`, có thể chứa dấu cách, gạch ngang, chữ thường) | `Mã <MÃ> hợp lệ.` hoặc `Mã <MÃ> sai chữ số kiểm tra.` | Sai dạng (thiếu/thừa số, không bắt đầu `JT`, có chữ trong phần số, rỗng): `Lỗi: Mã vận đơn phải gồm JT và 10 chữ số` |
| 1.2 Tính chữ số kiểm tra | `body` (`str`, 9 chữ số đầu) | `Mã đầy đủ: JT<10 chữ số>` | Không đủ/thừa 9 chữ số hoặc có ký tự không phải số: `Lỗi: Cần đúng 9 chữ số` |
| 1 (Menu phụ sai) | `sub_choice` (`str` khác `"1"`, `"2"`) | — | `Lựa chọn không hợp lệ.` |
| 2. Nhận đơn | `code_text` (`str`), `receiver_name` (`str`) | `Đã nhận <MÃ> cho <TÊN>. Có <n> đơn.` | Sai dạng: `Lỗi: Mã vận đơn phải gồm JT và 10 chữ số`; sai Luhn: `Lỗi: Mã vận đơn sai chữ số kiểm tra`; trùng mã: `Lỗi: Mã <MÃ> đã được nhận`; thiếu tên: `Lỗi: Người nhận không được để trống` |
| 3. Kiểm tra lô mã của đối tác | `raw_batch` (`str`, các mã cách nhau bởi dấu phẩy) | `Hợp lệ <a>/<n> mã.` và (nếu có mã sai) `Mã sai: <mã 1>, <mã 2>, ...` | Lô rỗng: in `Hợp lệ 0/0 mã.`, không in dòng `Mã sai`; lô toàn mã đúng: không in dòng `Mã sai` |
| 4. Xem đơn đã nhận | Không cần nhập | Liệt kê từng đơn theo dạng `<stt>. <MÃ> \| <TÊN>` | — |
| 5. Thoát | Chọn `"5"` | `Đã đóng ca nhận hàng. Tạm biệt!` và kết thúc chương trình | Menu chính nhập sai (không phải `1`–`5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
Khởi tạo parcels = make_parcels()
Lặp vô hạn:
    Hiển thị menu chính (1..5)
    Đọc choice = input().strip()
    Bọc xử lý trong try ... except ValueError as error -> in "Lỗi: <error>":
        Nếu choice == "1":
            In menu phụ (1: Kiểm tra một mã, 2: Tính chữ số kiểm tra)
            Đọc sub_choice
            Nếu sub_choice == "1":
                Đọc mã -> code = normalize(raw_code)
                Nếu is_valid(code): in "Mã <code> hợp lệ."
                Ngược lại: in "Mã <code> sai chữ số kiểm tra."
            Nếu sub_choice == "2":
                Đọc 9 chữ số đầu -> digit = check_digit(body)
                In "Mã đầy đủ: JT<cleaned_body><digit>"
            Ngược lại:
                In "Lựa chọn không hợp lệ."
        Nếu choice == "2":
            Đọc mã và tên người nhận
            parcel = receive(parcels, code_text, receiver_name)
            In "Đã nhận <mã> cho <tên>. Có <số đơn> đơn."
        Nếu choice == "3":
            Đọc chuỗi lô mã -> tách theo dấu phẩy (rỗng -> list rỗng)
            bad_codes = invalid_codes(codes)
            In "Hợp lệ <số mã đúng>/<tổng số mã> mã."
            Nếu bad_codes không rỗng: in "Mã sai: <danh sách cách nhau bởi ', '>"
        Nếu choice == "4":
            Duyệt parcels và in "<stt>. <mã> | <tên>"
        Nếu choice == "5":
            In "Đã đóng ca nhận hàng. Tạm biệt!" và thoát vòng lặp
        Ngược lại:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `clean(text)` | `text == ""` → trả về `""` | Xét ký tự đầu `text[0]`; nếu là `" "` hoặc `"-"` thì bỏ qua, ngược lại đổi sang chữ hoa `text[0].upper()`; ghép với `clean(text[1:])` | Mỗi lần gọi cắt bớt 1 ký tự đầu nên `len(text)` giảm đi 1, chắc chắn đạt `0` (`""`). |
| `luhn_sum(digits, double)` | `digits == ""` → trả về `0` | Lấy chữ số cuối `int(digits[-1])`; nếu `double` là `True` thì nhân đôi (nếu `> 9` thì trừ `9`); cộng với `luhn_sum(digits[:-1], not double)` | Mỗi lần gọi cắt bớt 1 chữ số cuối nên `len(digits)` giảm đi 1, chắc chắn đạt `0` (`""`). |
| `invalid_codes(codes)` | `codes == []` → trả về `[]` | Lấy `first = codes[0].strip()`, tính `rest = invalid_codes(codes[1:])`; nếu `first` đúng dạng (`normalize`) và hợp lệ (`is_valid`) thì trả về `rest`, ngược lại trả về `[first] + rest` | Mỗi lần gọi bỏ phần tử đầu tiên nên `len(codes)` giảm đi 1, chắc chắn đạt `0` (`[]`). |

Chạy tay `luhn_sum("8402193752", False)`:

| Tầng | Chuỗi `digits` | Chữ số xét (`digits[-1]`) | Gấp đôi? (`double`) | Giá trị cộng |
|---|---|---|---|---|
| 1 | `"8402193752"` | `2` | `False` | `2` |
| 2 | `"840219375"` | `5` | `True` | `5 × 2 - 9 = 1` |
| 3 | `"84021937"` | `7` | `False` | `7` |
| 4 | `"8402193"` | `3` | `True` | `3 × 2 = 6` |
| 5 | `"840219"` | `9` | `False` | `9` |
| 6 | `"84021"` | `1` | `True` | `1 × 2 = 2` |
| 7 | `"8402"` | `2` | `False` | `2` |
| 8 | `"840"` | `0` | `True` | `0 × 2 = 0` |
| 9 | `"84"` | `4` | `False` | `4` |
| 10 | `"8"` | `8` | `True` | `8 × 2 - 9 = 7` |
| 11 (cơ sở) | `""` | — | `False` | `0` |

Tổng cộng khi quay lui: `2 + 1 + 7 + 6 + 9 + 2 + 2 + 0 + 4 + 7 + 0 = 40`. Vì `40 % 10 == 0` nên mã `JT8402193752` hợp lệ.

## 4. Chi phí chép chuỗi khi cắt `text[1:]`

Trong Python, chuỗi (`str`) là bất biến nên mỗi phép cắt `text[1:]` tạo một chuỗi mới và sao chép toàn bộ các ký tự còn lại. Với chuỗi đầu vào dài $n$ ký tự:

- Lời gọi thứ 1 cắt `text[1:]` phải chép $n - 1$ ký tự.
- Lời gọi thứ 2 cắt `text[1:]` phải chép $n - 2$ ký tự.
- ...
- Lời gọi thứ $n - 1$ chép $1$ ký tự; lời gọi thứ $n$ chép $0$ ký tự (chuỗi rỗng).

Tổng số ký tự phải chép chỉ riêng từ phép cắt `text[1:]` là:

$$(n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2}$$

Do đó độ phức tạp thời gian và bộ nhớ (khi tính cả việc nối chuỗi khi quay lui) là `O(n^2)`.
