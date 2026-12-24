# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Lựa chọn "1" (str) | Danh sách <stt>. <tên>: <số lượng> bưu phẩm | Không có |
| 2. Nhận bưu phẩm | Số bưu cục (str), Mã bưu phẩm (str), Giờ nhận (str) | Đã nhận <mã> tại bưu cục <tên> | Kiểm tra theo thứ tự: 1. Lỗi: Bưu cục phải từ 1 đến <k>; 2. Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số; 3. Lỗi: Mã bưu phẩm đã có: <mã>; 4. Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00; 5. Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>) |
| 3. Xem bảng kê chung | Lựa chọn "3" (str) | Các dòng <stt>. <giờ> \| <mã> và dòng Tổng <n> bưu phẩm, <c> phép so sánh | Không có bưu cục hoặc mọi bưu cục rỗng: in Tổng 0 bưu phẩm, 0 phép so sánh |
| 4. Xem trong khung giờ | Giờ bắt đầu (str), Giờ kết thúc (str) | Các dòng <stt>. <giờ> \| <mã> có giờ trong [start, end] | Sai định dạng giờ: Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00; start > end: Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc; Không có bưu phẩm: Không có bưu phẩm trong khung giờ này |
| 5. Thoát | Lựa chọn "5" (str) | Tạm biệt! và kết thúc chương trình | Lựa chọn khác "1".."5": Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo dữ liệu mẫu offices = make_offices().
2. Lặp vô hạn:
   - Gọi show_menu().
   - Đọc choice = input("Chọn chức năng (1-5): ").strip().
   - Nếu choice == "1": duyệt offices, in số thứ tự, tên bưu cục và độ dài danh sách bưu phẩm.
   - Nếu choice == "2": nhập office_text, code, time_text; gọi add_parcel(...) trong try...except ValueError để in kết quả hoặc Lỗi: <thông báo>.
   - Nếu choice == "3": gọi merge_all(offices); in danh sách bằng show_rows(rows) và dòng tổng hợp số bưu phẩm, số phép so sánh.
   - Nếu choice == "4": nhập start_text, end_text; gọi in_window(...) trong try...except ValueError; nếu rỗng thì in thông báo không có bưu phẩm, ngược lại gọi show_rows(rows).
   - Nếu choice == "5": in Tạm biệt! và break.
   - Ngược lại: in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

Giải thuật merge_all(offices):
1. Khởi tạo result = [] và total_comparisons = 0.
2. Duyệt lần lượt từng cặp (name, parcels) trong offices:
   - Gọi result, comparisons = merge_two(result, parcels).
   - Cộng dồn total_comparisons += comparisons.
3. Trả về (result, total_comparisons).

Lưu đồ (dạng văn bản):

```text
Bắt đầu merge_all(offices)
        |
        v
result = [], total_comparisons = 0
        |
        v
Còn bưu cục chưa xét trong offices? --(Không)--> Trả về (result, total_comparisons)
        | (Có)
        v
Lấy danh sách parcels của bưu cục tiếp theo
        |
        v
result, comparisons = merge_two(result, parcels)
total_comparisons += comparisons
        |
        +--> Quay lại kiểm tra vòng lặp
```

Chạy tay trên dữ liệu mẫu make_offices():
Dữ liệu ban đầu:
- Cầu Giấy: [("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]
- Hà Đông: [("07:10", "VP1002"), ("09:00", "VP1005")]
- Long Biên: [("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]

Quá trình trộn:
- Bước 1 (trộn [] với Cầu Giấy):
  - Vòng lặp while không chạy do left rỗng, chép thẳng Cầu Giấy sang result.
  - Kết quả: [VP1001 (07:10), VP1004 (08:40), VP1007 (10:05)].
  - Số phép so sánh bước này: 0 (tổng cộng dồn: 0).
- Bước 2 (trộn kết quả với Hà Đông):
  - So sánh 07:10 (VP1001) <= 07:10 (VP1002) -> chọn VP1001 (1).
  - So sánh 08:40 (VP1004) <= 07:10 (VP1002) -> chọn VP1002 (2).
  - So sánh 08:40 (VP1004) <= 09:00 (VP1005) -> chọn VP1004 (3).
  - So sánh 10:05 (VP1007) <= 09:00 (VP1005) -> chọn VP1005 (4).
  - Hà Đông hết, nối phần còn lại của left: VP1007.
  - Kết quả: [VP1001, VP1002, VP1004, VP1005, VP1007].
  - Số phép so sánh bước này: 4 (tổng cộng dồn: 4).
- Bước 3 (trộn kết quả với Long Biên):
  - 07:10 (VP1001) <= 06:55 (VP1003) -> chọn VP1003 (1).
  - 07:10 (VP1001) <= 08:40 (VP1006) -> chọn VP1001 (2).
  - 07:10 (VP1002) <= 08:40 (VP1006) -> chọn VP1002 (3).
  - 08:40 (VP1004) <= 08:40 (VP1006) -> chọn VP1004 (4).
  - 09:00 (VP1005) <= 08:40 (VP1006) -> chọn VP1006 (5).
  - 09:00 (VP1005) <= 11:30 (VP1008) -> chọn VP1005 (6).
  - 10:05 (VP1007) <= 11:30 (VP1008) -> chọn VP1007 (7).
  - left hết, nối phần còn lại của Long Biên: VP1008.
  - Kết quả: [VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008].
  - Số phép so sánh bước này: 7 (tổng cộng dồn: 4 + 7 = 11).

## 4. Quy định cùng giờ

Trong merge_all, các bưu cục được duyệt theo đúng thứ tự trong danh sách offices. Ở mỗi bước trộn merge_two(result, parcels), left là kết quả đã gom tất cả bưu cục đứng trước, còn right là bưu cục đứng sau. Điều kiện left[i][0] <= right[j][0] đảm bảo khi hai bưu phẩm có cùng giờ nhận, phần tử thuộc left (bưu cục đứng trước) luôn được đưa vào result trước, giữ tính ổn định và không làm xáo trộn thứ tự giữa các lần chạy.

## 5. Chi phí khi có k bưu cục

Giả sử có k bưu cục, mỗi bưu cục có m bưu phẩm. Khi trộn lần lượt:
- Lần 1: chép m phần tử.
- Lần 2: chép 2m phần tử.
- Lần 3: chép 3m phần tử.
- ...
- Lần k: chép k * m phần tử.

Tổng số phần tử được chép qua các lần trộn là:
m * (1 + 2 + ... + k) = m * k * (k + 1) / 2, xấp xỉ (k^2 * m) / 2.

Cách trộn tối ưu hơn: dùng phương pháp chia để trị (trộn theo từng cặp cân bằng như Merge Sort) hoặc dùng Min-Heap kích thước k để mỗi lần lấy phần tử nhỏ nhất tiếp theo. Khi đó độ phức tạp giảm từ O(k^2 * m) xuống còn O(k * m * log(k)).