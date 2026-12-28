# Phản biện mã đếm đơn theo khung giờ

## 1. Bộ dữ liệu thử

Đếm tay các giờ thỏa `start <= giờ < end` trước khi chạy. Hai bản sửa được đối chiếu với kết quả này.

| STT | Times, start, end | Dự đoán đúng | Mã AI | Lỗi lộ ra | Sau khi sửa v1 / v2 |
|---:|---|---:|---:|---|---|
| 1 | [09:00], 08:00, 10:00 | 1 | 0 | Biên cuối list | 1 / 1 |
| 2 | [09:00], 10:00, 11:00 | 0 | 0 | Hai vị trí sai triệt tiêu nhau | 0 / 0 |
| 3 | [08:00, 09:00, 10:00], 08:00, 09:00 | 1 | 2 | Tính cả giờ kết thúc | 1 / 1 |
| 4 | [08:00, 09:00, 10:00], 09:00, 10:00 | 1 | 1 | Trùng kết quả đúng | 1 / 1 |
| 5 | [07:00, 08:00, 09:00, 10:00], 10:00, 07:00 | 0 | -2 | Khung ngược | 0 / 0 |
| 6 | [], 08:00, 10:00 | 0 | 0 | List rỗng | 0 / 0 |
| 7 | [09:00, 09:00], 08:00, 09:00 | 0 | 1 | Biên và giờ trùng | 0 / 0 |

Kịch bản mẫu có các giờ 07:05, 07:30, 08:45, 09:15, 10:40. Khung 07:00–09:00 có 3 đơn. Khung 09:00–11:00 có 2 đơn. Khung 07:30–09:15 có 2 đơn vì bỏ 09:15.

Chạy 1.000 list ngẫu nhiên với `random.Random(15)`, độ dài từ 0 đến 19, giờ theo phút trong ngày và khung chọn ngẫu nhiên. Đối chiếu với `sum(start <= t < end for t in times)`. Mã AI sai 424/1.000 lần. Hai bản sửa sai 0/1.000 lần.

## 2. Phân tích lỗi

### Lỗi 1 — Cận phải

Hai hàm dùng `hi = len(a) - 1` cùng vòng lặp `lo < hi`. Vị trí kết quả cần nằm trong đoạn từ 0 đến len(a), kể cả vị trí sau phần tử cuối. Bất biến của cách tìm nửa mở là vùng chưa xét `[lo, hi)`, nên hi ban đầu phải bằng len(a).

Với `a = ["09:00"]`, `x = "10:00"` trong lower hoặc upper

| Lo | Hi | Mid | Xử lý |
|---:|---:|---|---|
| 0 | 0 | Không tính | Vòng lặp dừng, trả 0, trong khi phải là 1 |

### Lỗi 2 — Dùng upper cho giờ kết thúc

Lệnh `upper(times, end) - lower(times, start)` tính cả giờ bằng end nếu upper hoạt động đúng. Khung [start, end) cần số giờ nhỏ hơn end, vì vậy dùng lower cho cả hai cận.

Ví dụ `a = ["09:00", "10:00"]`, start 08:00, end 09:00

| Hàm | Lo | Hi | Mid | Xử lý của mã AI |
|---|---:|---:|---|---|
| upper(end) | 0 | 1 | 0 | 09:00 <= 09:00, lo = 1 |
| upper(end) | 1 | 1 | Không tính | Trả 1 |
| lower(start) | 0 | 1 | 0 | 09:00 không nhỏ hơn 08:00, hi = 0 |
| lower(start) | 0 | 0 | Không tính | Trả 0 |

Hiệu bằng 1, trong khi không có đơn nào trong khung.

### Lỗi 3 — Khung ngược

Phép trừ hai vị trí không có kiểm tra `start > end`, nên có thể cho số âm. Thêm điều kiện `start >= end` thì trả 0.

Ví dụ `a = ["08:00", "09:00"]`, start 10:00, end 07:00

| Hàm | Lo | Hi | Mid | Xử lý của mã AI |
|---|---:|---:|---|---|
| upper(end) | 0 | 1 | 0 | 08:00 > 07:00, hi = 0 |
| upper(end) | 0 | 0 | Không tính | Trả 0 |
| lower(start) | 0 | 1 | 0 | 08:00 < 10:00, lo = 1 |
| lower(start) | 1 | 1 | Không tính | Trả 1 |

Mã AI trả -1, kết quả đúng là 0.

## 3. Đánh giá lời giải thích của AI

- Hai hàm có dạng tìm nhị phân, nhưng khẳng định chuẩn với `lo < hi` chưa đúng vì cận phải khởi tạo sai.
- Ba test đều xanh là nhận xét đúng về ba test có sẵn. Chúng chưa thử khung sau đơn cuối, giờ bằng end hoặc khung ngược.
- Lấy số đơn không quá end trừ số đơn trước start là sai với quy ước nửa mở. Giờ bằng end phải thuộc khung tiếp theo.
- Bỏ xử lý khung ngược là sai vì đề yêu cầu trả 0.

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần mã | Quyết định | Lý do |
|---|---|---|
| Tính mid và thu hẹp đoạn | Giữ | Đúng khi dùng cận phải nửa mở |
| Khởi tạo hi | Sửa | Dùng len(a) để trả được vị trí sau cuối |
| upper | Giữ và sửa cận | Hàm vẫn đếm số phần tử <= x theo đúng mô tả |
| Dùng upper(end) trong count_between | Loại bỏ | Giờ kết thúc không thuộc khung |
| Hiệu hai vị trí | Sửa | Dùng lower(end) - lower(start), trả 0 khi start >= end |

## 5. Giải pháp thứ hai

Dùng `bisect_left` trong thư viện chuẩn Python. Hai vị trí chèn trước các phần tử bằng start và end cho số đơn trong khung nửa mở khi lấy hiệu. Kiểm tra khung ngược trước khi trừ.

## 6. So sánh hai giải pháp

| Tiêu chí | Tìm nhị phân tự viết | bisect_left |
|---|---|---|
| Thời gian | O(log n) mỗi khung | O(log n) mỗi khung |
| Bộ nhớ phụ | O(1) | O(1) |
| Đo 100.000 đơn, 10.000 khung | 0,037703 giây | 0,007374 giây |
| Dễ đọc, bảo trì | Cần kiểm tra bất biến và cận | Ngắn gọn, dùng thư viện chuẩn |
| Phù hợp bối cảnh | Dùng để học và kiểm tra thuật toán | Phù hợp báo cáo nhiều khung |

Đo bằng `timeit.repeat`, mỗi lần chạy 10.000 khung, lấy giá trị nhỏ nhất trong 3 lần. Python 3.14.4 trên Windows 11. Danh sách giờ tăng dần có các phút lặp lại, khung chọn ngẫu nhiên. Tạo dữ liệu trước khi tính giờ.

Chọn v2 cho báo cáo vì thời gian đo thấp hơn và ít mã cần bảo trì. Bản tự viết vẫn cho cùng kết quả trên các bộ đã kiểm tra. Chạy pytest đạt 3/3 test có sẵn.
