# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|1 |Không có |Danh sách lịch sử hóa đơn và điểm |Khi danh sách rỗng,tổng điểm 0,in "Chưa có hóa đơn nào" |
|2|Số tiền hóa đơn (number)|Thêm thành công in "Đã thêm hóa đơn <số tiền>.Điểm mới: <>|
|3|Ngưỡng hóa đơn(number)|In ra Có <k> hóa đơn từ <ngưỡng> trở lên|Số ngưỡng hóa đơn nhập vào sai báo lỗi :Số tiền phải là số nguyên từ 1.000 đến 5.000.000;ngưỡng không phải số nguyên dương: Lỗi: Ngưỡng phải là số nguyên dương.|
|4|Không có|In Hóa đơn lớn nhất:<tiền>|Không có hóa đơn nào in "Chưa có hóa đơn"
## 2. Luồng chương trình
Khởi tạo dữ liệu bằng SAMPLE_BILLS (hoặc []) -> Vòng lặp hiển thị menu -> Kiểm tra lựa chọn và xử lý:
Chọn 1: Nếu rỗng in Chưa có hóa đơn nào.; ngược lại in danh sách hóa đơn kèm số thứ tự, gọi total_points(bills) và tier(p) rồi in Điểm: <p> - Hạng: <hạng>.
Chọn 2: Nhập số tiền -> kiểm tra số nguyên trong khoảng 1.000–5.000.000; nếu hợp lệ thì thêm vào cuối danh sách, tính lại điểm bằng total_points(bills) và in Đã thêm hóa đơn <tiền>. Điểm mới: <p>. (nếu sai in thông báo lỗi).
Chọn 3: Nhập ngưỡng -> kiểm tra số nguyên dương; nếu hợp lệ gọi count_big(bills, threshold) và in Có <k> hóa đơn từ <ngưỡng> trở lên. (nếu sai in thông báo lỗi).
Chọn 4: Gọi largest(bills) -> nếu None in Chưa có hóa đơn nào.; ngược lại in Hóa đơn lớn nhất: tiền.
Chọn 5: In Cảm ơn quý khách. Hẹn gặp lại! và thoát chương trình.
Nhập sai lựa chọn (ngoài 1–5): In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và quay lại vòng lặp menu.
## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points |List rỗng trả về 0 |lấy điểm của phần tử đầu công vs kết quả tính phần còn lại |Mỗi lần gọi bỏ đi 1 phần tử,đến khi list rỗng |
| count_big |List rỗng trả về 0. | Kiểm tra phần tử ban đầu có lớn hơn hoặc bằng ngưỡng 0.Nếu có coognj 1,sau đó gọi đệ quy với phần còn lại|Mỗi lần gọi bỏ đi một phần tử, đến khi list rỗng. |
| largest |List rỗng trả về None. Nếu còn một phần tử thì trả về phần tử đó |List rỗng trả về None. Nếu còn một phần tử thì trả về phần tử đó |Mỗi lần gọi bỏ đi một phần tử, đến khi list còn một phần tử hoặc rỗng. |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
Lần 1: 45000 // 10000 + total_points([120000, 59000])
Lần 2: 120000 // 10000 + total_points([59000])
Lần 3: 59000 // 10000 + total_points([])
Trường hợp cơ sở: total_points([]) = 0
## 4. Hội viên có 5.000 hóa đơn
Khi có 5.000 hóa đơn, các hàm đệ quy phải gọi lại chính nó nhiều lần. Điều này có thể vượt quá giới hạn độ sâu đệ quy của Python và gây lỗi RecursionError.

Vì vậy, chương trình có thể không tính được với danh sách quá lớn, dù cách viết đệ quy đúng.