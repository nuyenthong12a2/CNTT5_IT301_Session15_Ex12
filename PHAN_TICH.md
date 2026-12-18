# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | `code: str`, `max_uses: int` | `"Đã thêm mã XANH50 (2 lượt)"` | Bẫy 3+4: mã có sẵn (kể cả viết khác kiểu) -> `"Mã đã tồn tại: XANH50"`, không đổi lượt. Bẫy 4: `max_uses < 1` -> `"Số lượt không hợp lệ: 0"` |
| `use` | `customer: str`, `code: str` | `"Áp dụng XANH50 cho KH001 (còn 1 lượt)"` | Bẫy 1: `"KH001 đã dùng mã XANH50"`, không trừ lượt. Bẫy 2: `"Mã XANH50 đã hết lượt"`, lượt không âm. Bẫy 3: `kh001`/`xanh50` được chuẩn hóa thành `KH001`/`XANH50`. Mã không có: `"Mã không tồn tại: TET2026"` |
| `remaining` | `code: str` | `int` số lượt còn lại | Mã không có (kể cả viết khác kiểu thì vẫn tra đúng mã) -> `-1` |

## 2. Chạy tay use của kịch bản

(Đoạn chạy thử có 5 lệnh `use`, trong đó có một lệnh viết khác kiểu.)

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---|---|---|
| use("KH001", "XANH50") | 1 | {(KH001, XANH50)} | Áp dụng XANH50 cho KH001 (còn 1 lượt) |
| use("kh001", " xanh50") | 1 | không đổi | KH001 đã dùng mã XANH50 |
| use("KH002", "XANH50") | 0 | thêm (KH002, XANH50) | Áp dụng XANH50 cho KH002 (còn 0 lượt) |
| use("KH003", "XANH50") | 0 | không đổi | Mã XANH50 đã hết lượt |
| use("KH003", "TET2026") | 0 | không đổi | Mã không tồn tại: TET2026 |

## 3. Thiết kế dữ liệu, khóa tuple

Cần lưu hai thứ:
- `dict` mã -> số lượt còn lại: trả lời "mã còn mấy lượt" trong O(1) trung bình.
- `set` các cặp `(khách, mã)` đã dùng: trả lời "khách đã dùng mã này chưa" trong O(1) trung bình.

Cặp là tuple vì tuple bất biến nên băm được, dùng làm phần tử của set (list thì không băm được). Tuple cũng đúng bản chất bài toán: danh tính nằm ở cặp (khách, mã), nên cùng khách dùng mã khác vẫn được (Bẫy 1). Dùng `normalize` trước khi tạo cặp để giải quyết Bẫy 3.

## 4. Thứ tự kiểm tra

Thứ tự bắt buộc: tồn tại -> đã dùng -> hết lượt. Ví dụ: XANH50 đã hết lượt và KH001 đã dùng mã này. Yêu cầu `use("KH001", "XANH50")`:
- Đúng thứ tự: báo "KH001 đã dùng mã XANH50".
- Nếu kiểm tra "hết lượt" trước "đã dùng": báo "Mã XANH50 đã hết lượt".

Cùng một yêu cầu cho thông báo khác nhau, nên thứ tự phải theo đặc tả.

## 5. Chi phí nếu dùng list

Nếu mỗi mã lưu list khách đã dùng, mỗi `use` phải duyệt list để kiểm tra "đã dùng". Với 60.000 lần áp dụng, lần thứ i tốn khoảng i phép so sánh, tổng khoảng 60.000²/2 = 1,8 tỷ. 40.000 yêu cầu bị từ chối cũng có thể phải duyệt gần hết list (tới 60.000 phép mỗi yêu cầu, thêm khoảng 2,4 tỷ), nên tổng cỡ hàng tỷ phép so sánh, vượt xa giới hạn 2 giây. Dùng set thì mỗi yêu cầu O(1), tổng khoảng 100.000 bước. Đo thực tế: 0,1 giây.

## 6. Bộ dữ liệu thử

Kịch bản riêng (GIAM10, 2 lượt): A, A, B, A, C dùng lần lượt.

| Đầu vào | Kết quả mong đợi (tính tay trước) | Kết quả chạy thật | Bẫy |
|---|---|---|---|
| add_code("XANH50", 2), rồi add_code("xanh50 ", 5) | "Đã thêm mã XANH50 (2 lượt)", rồi "Mã đã tồn tại: XANH50"; remaining = 2 | khớp | 3, 4 |
| add_code("SANBAY", 0) | "Số lượt không hợp lệ: 0"; remaining("SANBAY") = -1 | khớp | 4 |
| use("KH001","XANH50") hai lần | lần 1: còn 1 lượt; lần 2: "KH001 đã dùng mã XANH50", lượt vẫn 1 | khớp | 1 |
| use("KH001","XANH50") rồi use("KH001","GIAM10") | cả hai áp dụng thành công | khớp | 1 |
| use("kh001"," xanh50") sau khi KH001 đã dùng | "KH001 đã dùng mã XANH50" | khớp | 3 |
| XANH50 hết lượt, KH003 dùng | "Mã XANH50 đã hết lượt"; remaining = 0 (không âm) | khớp | 2 |
| mã 60.000 lượt, 100.000 yêu cầu của 80.000 khách | đúng 60.000 lần áp dụng, remaining = 0 | 60.000 lần, remaining = 0, 0,1 giây | 2, 5 |
| Kịch bản riêng A, A, B, A, C | A: còn 1; A: đã dùng; B: còn 0; A: đã dùng; C: hết lượt | khớp từng dòng | 1, 2 |

## 7. Độ phức tạp

n = số mã, m = số cặp đã dùng.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize` | O(L), L = độ dài chuỗi (coi là hằng số) | O(L) |
| `add_code` | O(1) trung bình: tra khóa và gán dict | O(1) mỗi mã mới |
| `use` | O(1) trung bình: hai lần tra dict/set và một lần thêm vào set | O(1) mỗi lần áp dụng thành công |
| `remaining` | O(1) trung bình: một lần `get` | O(1) |
| Toàn bộ trạng thái | | O(n + m) |

"Trung bình" vì bảng băm có thể va chạm, nhưng với dữ liệu thông thường thì mỗi thao tác coi như hằng số.