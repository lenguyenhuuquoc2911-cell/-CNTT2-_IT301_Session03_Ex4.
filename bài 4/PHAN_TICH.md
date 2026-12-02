# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Lựa chọn cách xem ('1' theo thứ tự trong bảng hoặc '2' xếp hạng doanh số giảm dần, kiểu str) | Cách 1 in từng nhân viên theo đúng thứ tự hiện có trong bảng kèm số thứ tự; cách 2 in danh sách xếp hạng doanh số giảm dần (nếu doanh số bằng nhau thì giữ người đứng trước trong bảng gốc) | Nếu bảng chưa có nhân viên nào thì in ngay: Chưa có nhân viên nào. Nhập menu phụ khác 1, 2 thì in: Lựa chọn không hợp lệ. |
| 2 (2 thao tác) | Lựa chọn thao tác ('1' cộng doanh số hoặc '2' xóa nhân viên, kiểu str). Chọn 1 nhập thêm mã nhân viên và doanh số đơn mới (str); chọn 2 nhập thêm mã nhân viên cần xóa (str) | Thao tác 1 cộng dồn doanh số mới và in: Đã cập nhật: <thông tin nhân viên>. Thao tác 2 xóa nhân viên khỏi bảng và in: Đã xóa <MÃ> - <Họ tên>. Còn <n> nhân viên. | Menu phụ nhập sai in Lựa chọn không hợp lệ. Bảng giữ nguyên và in Lỗi: <thông báo> tương ứng khi mã không tồn tại (Lỗi: Không có nhân viên <MÃ>) hoặc doanh số nhập không phải số nguyên dương như 0, số âm, số thập phân, chữ (Lỗi: Doanh số phải là số nguyên dương) |
| 3 | Không nhập thêm từ bàn phím, duyệt trực tiếp bảng nhân viên hiện có (list) | Duyệt một lượt tìm người có doanh số cao nhất và thấp nhất (bằng nhau lấy người đứng trước) rồi in 2 dòng: Cao nhất: <thông tin> và Thấp nhất: <thông tin> | Nếu bảng đang rỗng thì in: Chưa có nhân viên nào. |
| 4 (2 thống kê) | Lựa chọn thống kê ('1' đếm đạt KPI hoặc '2' tính doanh số trung bình, kiểu str); nếu chọn '1' thì nhập thêm ngưỡng KPI (str) | Cách 1 đếm số người có doanh số lớn hơn hoặc bằng ngưỡng KPI và in: Đạt KPI <ngưỡng> triệu: <đạt>/<tổng> nhân viên. Cách 2 tính trung bình cộng làm tròn 1 chữ số thập phân dùng dấu phẩy và in: Doanh số trung bình: <tb> triệu. | Nếu bảng đang rỗng thì in ngay: Chưa có nhân viên nào. (tránh lỗi chia cho 0). Menu phụ nhập sai in: Lựa chọn không hợp lệ. Ngưỡng KPI không phải số nguyên dương in: Lỗi: Ngưỡng KPI phải là số nguyên dương |
| Menu chính, menu phụ | Chuỗi lựa chọn nhập từ bàn phím (str) | Menu chính chọn 1 đến 4 thì mở chức năng tương ứng rồi lặp lại menu; chọn 5 thì in Đã chốt bảng doanh số. Tạm biệt! và dừng chương trình. Menu phụ chọn đúng số thì chạy chức năng con | Menu chính nhập chữ, số ngoài khoảng 1-5, số thập phân hoặc bấm Enter trống thì in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại; menu phụ nhập sai thì in Lựa chọn không hợp lệ. và quay về menu chính |

## 2. Luồng chương trình

- Bước 1: Khi bắt đầu chạy, chương trình gọi hàm make_staff() để lấy bản sao bảng 5 nhân viên mẫu ban đầu.
- Bước 2: Vào vòng lặp chính, hiển thị menu 5 chức năng của cửa hàng và đọc lựa chọn của người dùng (cắt bỏ khoảng trắng thừa hai đầu).
- Bước 3: Kiểm tra giá trị lựa chọn để rẽ nhánh xử lý:
  - Chọn 1: Gọi view_menu(staff). Nếu bảng rỗng thì in thông báo chưa có nhân viên và quay lại menu; ngược lại hiện menu phụ chọn xem theo thứ tự gốc hoặc xếp hạng, gọi print_rows(...) với danh sách tương ứng.
  - Chọn 2: Gọi update_menu(staff), hiện menu phụ chọn cộng doanh số hoặc xóa nhân viên. Đọc dữ liệu nhập và gọi add_sales(...) hoặc remove_staff(...) trong khối try...except ValueError; hợp lệ thì cập nhật bảng và báo thành công, sai dữ liệu thì bắt lỗi và in thông báo lỗi.
  - Chọn 3: Kiểm tra nếu bảng rỗng thì báo chưa có nhân viên; ngược lại gọi best_and_worst(staff) để lấy nhân viên cao nhất và thấp nhất trong một lượt duyệt rồi in kết quả ra màn hình.
  - Chọn 4: Gọi stats_menu(staff). Nếu bảng rỗng thì báo chưa có nhân viên; ngược lại hiện menu phụ chọn đếm KPI hoặc tính doanh số trung bình, gọi count_kpi(...) hoặc average_sales(...) và in kết quả tương ứng.
  - Chọn 5: In thông báo chốt bảng doanh số và dùng break thoát khỏi vòng lặp để kết thúc chương trình.
  - Nhập khác 1 đến 5: In thông báo lựa chọn không hợp lệ và quay lại Bước 2.

## 3. Xếp hạng: sort() hay sorted()

- So sánh hai cách:
  - Phương thức staff.sort() sắp xếp trực tiếp ngay trên danh sách gốc nên không tốn thêm bộ nhớ phụ cho danh sách mới (O(1)), nhưng lại làm thay đổi vĩnh viễn thứ tự chấm công ban đầu của nhân viên trong bảng.
  - Hàm sorted(staff, ...) giữ nguyên hoàn toàn thứ tự của danh sách gốc staff và trả về một danh sách mới đã sắp xếp, nên tốn thêm O(n) bộ nhớ phụ để lưu danh sách tham chiếu mới.
- Lựa chọn và lý do: Em chọn dùng hàm sorted() với khóa sắp xếp theo doanh số âm (-person[2]). Cách này đáp ứng đúng yêu cầu bắt buộc của đề bài là không làm xáo trộn thứ tự bảng gốc dùng để chấm công, đồng thời thuật toán Timsort của Python có tính ổn định nên những nhân viên có doanh số bằng nhau vẫn tự động giữ nguyên thứ tự đứng trước sau như trong bảng gốc.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) |

Nhận xét: Với chuỗi cửa hàng có hàng trăm nghìn nhân viên, cách duyệt một lượt chỉ cần đi qua danh sách đúng một lần với hai biến tạm lưu người cao nhất và thấp nhất nên vừa chạy nhanh hơn theo tuyến tính O(n), vừa không tốn thêm bộ nhớ phụ. Trong khi đó, cách sắp xếp lại toàn bộ bảng rồi mới lấy phần tử đầu và cuối phải tốn O(n log n) phép so sánh và tạo thêm bản sao danh sách tốn O(n) bộ nhớ.
```[cite: 18, 19]