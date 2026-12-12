# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
|---|---|---|---|
| 1 | 0 | 1 → 1 | 0 |
| 2 | 1 | 1 → 2 | 1 |
| 3 | 2 | 2 → 4 | 2 |
| 4 | 3 | 4 → 4 | 0 |
| 5 | 4 | 4 → 8 | 4 |
| 6 | 5 | 8 → 8 | 0 |
| 7 | 6 | 8 → 8 | 0 |
| 8 | 7 | 8 → 8 | 0 |
| 9 | 8 | 8 → 16 | 8 |
| 10 | 9 | 16 → 16 | 0 |

dòng đếm sai: dòng copies += 1 trong hàm simulate_append phải sửa thành copies += size

## 2. Tổng số tham chiếu đã chép với n = 2^k; O1 khấu hao

với n = 2^k tổng số tham chiếu đã chép là 1 + 2 + 4 + đến 2^k-1 bằng 2^k - 1 tức là n - 1
chi phí trung bình mỗi lần append là tổng n phép ghi cộng n - 1 phép chép rồi chia cho n xấp xỉ 2 phép tính nên độ phức tạp là O1 khấu hao

## 3. Chi phí của log = log + [event]

mỗi lần cộng sẽ tạo một list mới và chép toàn bộ tham chiếu hiện có nên khi list đang có k phần tử thì phải chép k tham chiếu
tổng cho 100000 sự kiện là 0 + 1 + 2 + đến 99999 bằng 4999950000 khoảng 5 tỷ tham chiếu độ phức tạp là On^2

## 4. Thời gian đo được

| Số sự kiện | Thời gian giây |
|---|---|
| 5.000 | 0.06 |
| 10.000 | 0.25 |
| 20.000 | 1.02 |

phiên bản Python và máy đo: python 3.12 windows 11 chip core i5 ram 16gb

## 5. sys.getsizeof đo phần nào

hàm sys.getsizeof chỉ đo kích thước phần khung của list và mảng chứa các con trỏ tham chiếu chứ không đo kích thước thực của chuỗi bên trong
vì mỗi phần tử trong list chỉ là một con trỏ 8 byte nên dù chuỗi dài 1000 ký tự thì list chứa 1 phần tử vẫn tốn dung lượng rất nhỏ khoảng 64 byte

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| simulate_append | n = 5 | 8, 7 | 8, 7 |
| simulate_append | n = 10 | 16, 15 | 16, 15 |
| build_log | [GB1, GB2, GB3] | [GB1, GB2, GB3] | [GB1, GB2, GB3] |
| log_bytes | [] | 56 | 56 |
| log_bytes | [abc] | 108 | 108 |


