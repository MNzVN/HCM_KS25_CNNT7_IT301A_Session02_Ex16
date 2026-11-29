# Phân tích và thiết kế: đối soát đơn hàng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `same_orders_v1(ours, carrier)` | Hai list[str] chứa mã đơn | bool: True nếu khớp, False nếu lệch | Bẫy 1: True nếu khớp sau chuẩn hóa; 2: False; 3: False; 4: True; 5: đúng kết quả và không sửa list |
| `same_orders_v2(ours, carrier)` | Hai list[str] chứa mã đơn | bool: True nếu khớp, False nếu lệch | Giống v1 |
| `reconcile_message(ours, carrier)` | Hai list[str] chứa mã đơn | str: `Khớp n đơn.` hoặc thông báo lệch | Bẫy 1: `Khớp 5 đơn.` với ví dụ; 2: `Lệch: có mã đơn không khớp.`; 3: `Lệch: số đơn khác nhau (5 và 4).` với ví dụ; 4: `Chưa có đơn để đối soát.`; 5: kết quả đúng trong 3 giây, không sửa list |

## 2. Giải pháp 1

Ý tưởng: Kiểm tra độ dài rồi tạo hai danh sách đã chuẩn hóa. Duyệt từng mã trong danh sách thứ nhất, dùng count() để đếm số lần xuất hiện trong cả hai danh sách; nếu có số lần khác nhau thì trả về False, nếu không thì trả về True.

Minh họa trên ví dụ ở mục 1:

- Shopee: [DH9001, DH9002, DH9003, DH9004, DH9005].
- Vận chuyển sau chuẩn hóa: [DH9003, DH9001, DH9005, DH9002, DH9004].
- Mỗi mã DH9001 đến DH9005 đều xuất hiện đúng một lần ở mỗi bên nên trả về True.

Mã giả:

```text
Nếu độ dài ours khác độ dài carrier: trả về False
A = danh sách mã ours sau chuẩn hóa
B = danh sách mã carrier sau chuẩn hóa
Với mỗi code trong A:
    Nếu số lần code xuất hiện trong A khác trong B:
        trả về False
Trả về True
```

## 3. Giải pháp 2

Ý tưởng: Kiểm tra độ dài rồi chuẩn hóa và sắp xếp hai danh sách mới bằng sorted(). So sánh hai danh sách đã sắp xếp; chúng bằng nhau khi và chỉ khi mỗi mã có cùng số lần xuất hiện ở hai bên.

Minh họa trên ví dụ ở mục 1:

- Sau chuẩn hóa và sắp xếp, cả hai bên đều có [DH9001, DH9002, DH9003, DH9004, DH9005].
- Hai danh sách bằng nhau nên trả về True. Hai danh sách gốc không thay đổi.

Mã giả:

```text
Nếu độ dài ours khác độ dài carrier: trả về False
A = sắp xếp các mã ours sau chuẩn hóa
B = sắp xếp các mã carrier sau chuẩn hóa
Trả về kết quả A == B
```

## 4. Đo thời gian bằng timeit

| n | Giải pháp 1 (giây) | Giải pháp 2 (giây) |
|---|---|---|
| 1,000 | 0.019781 | 0.000248 |
| 2,000 | 0.083326 | 0.000549 |
| 4,000 | 0.334347 | 0.001335 |

Phiên bản Python và máy đo: Python 3.13.5, môi trường Linux chạy trên Intel Xeon Platinum 8573C (môi trường thực thi của ChatGPT, không phải máy cá nhân).

Phương pháp đo: tạo n mã khác nhau, sao chép rồi xáo trộn bằng random.Random(42).shuffle(), chuyển mã bên vận chuyển thành chữ thường và thêm khoảng trắng. Dữ liệu được tạo ngoài phần tính giờ. Dùng timeit.repeat với repeat=3; giải pháp 1 chạy một lần mỗi lượt, giải pháp 2 chạy 10 lần mỗi lượt rồi chia cho 10. Lấy kết quả nhỏ nhất của ba lượt, tính theo giây/lần gọi. Hai bên khớp nên không thể kết thúc sớm do phát hiện sai mã. Với sắp xếp, đây là dữ liệu xáo trộn để khảo sát hiệu năng, không phải chứng minh trường hợp xấu nhất tuyệt đối của Timsort.

Số liệu đo trên hai hàm thử nghiệm thực hiện đúng mã giả trên, chưa phải các hàm trong doi_soat.py của bài nộp. Cần đo lại trên máy cá nhân sau khi tự triển khai.

## 5. So sánh

Giả sử n là số đơn mỗi bên khi hai danh sách có cùng độ dài và độ dài mã được xem là giới hạn cố định.

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(n²): n lượt, mỗi lượt đếm trên hai list O(n) | O(n log n) trường hợp xấu nhất; chuẩn hóa và so sánh O(n) |
| Bộ nhớ phụ (Big-O) | O(n): hai list chuẩn hóa | O(n): hai list mới và bộ nhớ sắp xếp |
| Kết quả đo | Khi n tăng gấp đôi, thời gian tăng khoảng 4 lần; 4000 đơn mất khoảng 0.334347 giây | 4000 đơn mất khoảng 0.001335 giây, nhanh hơn đáng kể |
| Dễ đọc, dễ bảo trì | Dễ hiểu nhưng đếm lặp lại | Ngắn gọn, dùng sorted() và phép so sánh list |
| Phù hợp với bối cảnh | Không phù hợp cho 50000 đơn vì thời gian tăng nhanh | Phù hợp hơn vì nhanh, giữ nguyên dữ liệu và xử lý đúng mã trùng |

Giải pháp được chọn và lý do: Chọn giải pháp 2 cho reconcile_message vì thời gian O(n log n) thấp hơn O(n²), trong khi cả hai đều dùng O(n) bộ nhớ phụ. Thử nghiệm bổ sung với 50000 mã mỗi bên, bên vận chuyển được xáo trộn, cho thời gian khoảng 0.021628 giây cho hàm đối soát thử nghiệm, thấp hơn giới hạn 3 giây trên máy đo. Hàm thông báo cần kiểm tra khác độ dài trước, sau đó kiểm tra hai list rỗng, rồi gọi giải pháp 2 để quyết định thông báo khớp hoặc lệch mã.

## 6. Chạy tay

Dữ liệu: ours = [DH9001, DH9001, DH9002], carrier = [DH9001, DH9002, DH9002].

| Bước | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| 1 | Kiểm tra độ dài: 3 = 3, tiếp tục | Kiểm tra độ dài: 3 = 3, tiếp tục |
| 2 | Chuẩn hóa hai list, nội dung không đổi | Chuẩn hóa hai list, nội dung không đổi |
| 3 | Xét DH9001: ours.count = 2, carrier.count = 1 | Sắp xếp: A = [DH9001, DH9001, DH9002]; B = [DH9001, DH9002, DH9002] |
| 4 | 2 khác 1, trả về False ngay | So sánh vị trí 0: DH9001 = DH9001; vị trí 1: DH9001 khác DH9002 |
| 5 | Đã kết thúc | Trả về False |
