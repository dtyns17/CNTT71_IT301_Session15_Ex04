# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng `dem += 1` đang đếm gì?

| Hàm | Vị trí bộ đếm trong mã cũ | Thực ra đang đếm |
|---|---|---|
| Selection Sort | Sau vòng lặp trong, mỗi lượt vòng ngoài tăng 1 | Số lượt vòng ngoài (n - 1), không phải phép so sánh dữ liệu |
| Bubble Sort | Bên trong `if a[j] > a[j + 1]` | Số lần đổi chỗ; bỏ qua so sánh không đổi chỗ |
| Insertion Sort | Bên trong `while`, sau khi điều kiện so sánh đúng | Số lần dịch phần tử; bỏ qua phép so sánh cuối cùng trả về False |

Bộ đếm đúng phải tăng ngay trước mỗi phép so sánh hai phần tử dữ liệu.

## 2. Selection Sort trên list đã xếp

Dữ liệu: `[12, 18, 25, 31, 40]`, n = 5.

| Lượt i | Các j được duyệt | Số so sánh |
|---:|---|---:|
| 0 | 1, 2, 3, 4 | 4 |
| 1 | 2, 3, 4 | 3 |
| 2 | 3, 4 | 2 |
| 3 | 4 | 1 |
| Tổng | | **10** |

Vòng trong chạy 4, 3, 2, 1 lần; tổng là 10 = 5 × 4 / 2. Mã cũ chỉ tăng bộ đếm một lần mỗi lượt vòng ngoài nên báo 4.

## 3. Bubble Sort trên list gần xếp xong

Dữ liệu: `[12, 25, 18, 31, 40]`.

| Lượt | Các cặp được so theo thứ tự | Cặp đổi chỗ | List sau lượt |
|---|---|---|---|
| 1 | (12,25), (25,18), (25,31), (31,40) | (25,18) | [12,18,25,31,40] |
| 2 | (12,18), (18,25), (25,31) | Không có | [12,18,25,31,40] |

Lượt 1 có 4 so sánh; lượt 2 có 3 so sánh rồi cờ swapped vẫn False. Tổng thật **7**; mã cũ chỉ đếm một lần đổi chỗ nên báo **1**.

## 4. Insertion Sort trên list gần xếp xong

| Lượt i | key | Phép so sánh dữ liệu | Lý do vòng dịch dừng |
|---:|---:|---|---|
| 1 | 25 | 12 > 25 → False | So sánh dữ liệu False ngay lần đầu |
| 2 | 18 | 25 > 18 → True; 12 > 18 → False | Dịch 25, sau đó so sánh 12 > 18 False |
| 3 | 31 | 25 > 31 → False | So sánh dữ liệu False ngay lần đầu |
| 4 | 40 | 31 > 40 → False | So sánh dữ liệu False ngay lần đầu |

Tổng **5** phép so sánh. Mã cũ chỉ đếm lần dịch nên báo **1**. Lần so sánh làm vòng dịch dừng vẫn phải được đếm. Khi `j < 0`, vòng dừng do hết phần tử bên trái và không có phép so sánh dữ liệu ở lượt kiểm tra đó.

## 5. Vì sao dòng xếp ngược của Bubble và Insertion trùng số đúng?

Với list xếp ngược, mọi phép so sánh kề nhau của Bubble đều dẫn đến đổi chỗ. Do đó số lần đổi chỗ bằng số phép so sánh, bằng n(n - 1)/2.

Trong Insertion trên list xếp ngược, mọi phép so sánh dữ liệu đều đúng và dẫn đến dịch phần tử. Vòng dịch chỉ dừng khi j < 0, không có phép so sánh dữ liệu cuối cùng trả về False. Vì vậy số lần dịch tình cờ bằng số phép so sánh. Kết quả đúng ở trường hợp này không chứng minh vị trí bộ đếm đúng.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Loại dữ liệu | Selection | Bubble | Insertion | Gợi ý |
|---|---:|---:|---:|---|
| Đã xếp | 10 | 4 | 4 | Bubble hoặc Insertion |
| Gần xếp xong | 10 | 7 | 5 | Insertion trong ví dụ này |
| Xáo trộn | 10 | 9 | 8 | Insertion trong ví dụ này; nên đo dữ liệu thực tế |
| Xếp ngược | 10 | 10 | 10 | Hòa về số so sánh; Selection có ít lần đổi chỗ hơn |

Không có thuật toán tốt nhất cho mọi đầu vào. Insertion phù hợp với list nhỏ/gần xếp xong; Bubble có thể dừng sớm khi list đã xếp; Selection có số so sánh cố định và ít lần đổi chỗ. Với dữ liệu lớn nên cân nhắc thuật toán O(n log n).

## 7. Đếm thêm điều kiện j >= 0

Trong Insertion Sort, nếu đếm cả điều kiện `j >= 0`, số lần kiểm tra điều kiện này là S + (n - 1), trong đó S là tổng số lần dịch. Nếu cộng vào số so sánh dữ liệu C, tổng mới là C + S + (n - 1).

- n = 100 đã xếp: C = 99, S = 0, kiểm tra biên = 99, tổng = **198**.
- n = 100 xếp ngược: C = 4950, S = 4950, kiểm tra biên = 5049, tổng = **14949**.

Cộng điều kiện vòng lặp làm thay đổi số đếm và hằng số, nhưng không đổi bậc tăng trưởng trường hợp xấu nhất O(n²). Khi n gấp đôi, số đếm trường hợp xấu nhất tăng xấp xỉ 4 lần (không nhất thiết đúng tuyệt đối do số hạng tuyến tính).

## 8. Bốn bộ dữ liệu thử và số đếm mong đợi

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| Rỗng `[]` (n=0) | 0 | 0 | 0 |
| Một phần tử `[7]` (n=1) | 0 | 0 | 0 |
| 100 phần tử đã xếp `list(range(100))` | 4950 | 99 | 99 |
| 100 phần tử xếp ngược `list(range(100, 0, -1))` | 4950 | 4950 | 4950 |

Selection luôn có n(n - 1)/2 phép so sánh. Bubble có cờ dừng sớm; Insertion cần n - 1 phép so sánh khi đã xếp và n(n - 1)/2 khi xếp ngược.
