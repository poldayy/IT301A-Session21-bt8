# PHÂN TÍCH LỖI CHÈN ĐƠN VÀO LỊCH LẤY HÀNG GHN

## 1. Chạy tay mã hiện tại với t = "09:00"

List giờ: `["08:00", "08:30", "09:00", "09:00", "10:30"]`.
Ban đầu `ket_qua = 5`. Các giá trị lo, hi trong bảng là trước khi cập nhật; ket_qua là sau khi cập nhật.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Cập nhật |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 2 | hi = 1 |
| 2 | 0 | 1 | 0 | 08:00 | 2 | lo = 1 |

Dừng khi lo = hi = 1 vì điều kiện lo < hi sai. Hàm trả 2, đúng phải là 4.

## 2. Lỗi điều kiện so sánh

`if times[mid] >= t:` coi phần tử bằng t là ứng viên chèn, khiến đơn mới đứng trước đơn cũ cùng giờ. Đây là ý tưởng của bisect_left, nhưng do lỗi vòng lặp nên chưa phải một cài đặt bisect_left chính xác. Đổi thành `if times[mid] > t:` để tìm vị trí chèn sau.

## 3. Chỉ sửa điều kiện so sánh

Giữ nguyên `while lo < hi`, đổi điều kiện so sánh thành `>`.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Cập nhật |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 5 | lo = 3 |
| 2 | 3 | 4 | 3 | 09:00 | 5 | lo = 4 |

Dừng khi lo = hi = 4. Phần tử 10:30 tại chỉ số 4 chưa được xét. Hàm trả 5 thay vì 4, khiến đơn 09:00 nằm sau đơn 10:30. Lỗi thứ hai là `while lo < hi`; phải sửa thành `while lo <= hi`.

## 4. Vì sao đơn 07:30 vẫn đúng?

Trên lịch sau lần chèn GH106 bằng mã cũ, list giờ là [08:00, 08:30, 09:00, 09:00, 09:00, 10:30]. Mọi giờ đều lớn hơn 07:30 nên điều kiện >= và > cho cùng kết quả. Vòng đầu xét mid = 2, ghi ket_qua = 2, hi = 1. Vòng tiếp xét mid = 0, ghi ket_qua = 0, hi = -1. Hàm trả 0. Đây là trường hợp tình cờ đúng, không chứng minh thuật toán đúng với mọi dữ liệu.

## 5. Chạy tay bản đã sửa với t = "10:30"

Trước lần đặt GH109, list giờ là [07:30, 08:00, 08:30, 09:00, 09:00, 09:00, 10:30, 11:00]. Ban đầu ket_qua = 8.

| Vòng | lo | hi | mid | times[mid] | ket_qua | Cập nhật |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | 09:00 | 8 | lo = 4 |
| 2 | 4 | 7 | 5 | 09:00 | 8 | lo = 6 |
| 3 | 6 | 7 | 6 | 10:30 | 8 | lo = 7 |
| 4 | 7 | 7 | 7 | 11:00 | 7 | hi = 6 |

Dừng khi lo = 7 > hi = 6. Trả 7, chèn GH109 sau GH105 và trước GH108.

## 6. Độ phức tạp

- Dựng list giờ: O(n) thời gian và O(n) bộ nhớ phụ.
- Tìm vị trí bằng upper_position: O(log n) thời gian (với n >= 2), O(1) bộ nhớ phụ.
- Chèn vào list: O(n) thời gian trong trường hợp xấu nhất do dịch phần tử; chèn cuối có chi phí O(1) trung bình khấu hao.
- Tổng book: O(n) thời gian và O(n) bộ nhớ phụ.
- Đề xuất: tìm kiếm nhị phân trực tiếp trên slots, so sánh slots[mid][0] với time, không cần tạo list giờ. Khi đó bộ nhớ phụ của thuật toán giảm xuống O(1), nhưng thời gian chèn vẫn O(n) trong trường hợp xấu nhất. Chỉ đề xuất, không thay đổi book trong bài nộp.

## 7. Nếu đơn đặt sau được lấy trước khi cùng giờ

Đổi `if times[mid] > t:` thành `if times[mid] >= t:` và giữ `while lo <= hi`. Khi đó hàm tìm vị trí đầu tiên có giờ lớn hơn hoặc bằng t, tương ứng bisect_left. Đây chỉ là phương án nếu nghiệp vụ thay đổi, không áp dụng vào mã nộp hiện tại.

## 8. Kiểm thử thực tế

Mỗi lịch dưới đây được tạo mới độc lập, các đơn cũ mang mã A, B, C, D theo thứ tự; đơn mới mang mã X.

| Trường hợp | List giờ ban đầu | Giờ mới | Vị trí mong đợi | Vị trí thực tế | Thứ tự mã mong đợi và thực tế | Kết quả |
|---|---|---|---:|---:|---|---|
| Lịch rỗng | [] | 09:00 | 0 | 0 | X | PASS |
| Giờ trùng | [08:00, 09:00, 09:00, 10:30] | 09:00 | 3 | 3 | A, B, C, X, D | PASS |
| Sớm hơn mọi đơn | [08:00, 09:00] | 07:30 | 0 | 0 | X, A, B | PASS |
| Muộn hơn mọi đơn | [08:00, 09:00] | 11:00 | 2 | 2 | A, B, X | PASS |
| Trùng đơn cuối | [08:00, 10:30, 10:30] | 10:30 | 3 | 3 | A, B, C, X | PASS |

Đã chạy Python với assert kiểm tra cả vị trí trả về và toàn bộ lịch sau khi chèn. Cả 5 trường hợp đều đạt.

Kết quả chạy `python lich_lay_hang.py`:

```text
Đặt GH106 lúc 09:00 -> vị trí 4
Đặt GH107 lúc 07:30 -> vị trí 0
Đặt GH108 lúc 11:00 -> vị trí 7
Đặt GH109 lúc 10:30 -> vị trí 7
Thứ tự lấy hàng: GH107, GH101, GH102, GH103, GH104, GH106, GH105, GH109, GH108
```

Kết quả khớp đề bài. Chưa có 4 test gốc của đề nên chưa xác nhận kết quả pytest của bộ test gốc.
