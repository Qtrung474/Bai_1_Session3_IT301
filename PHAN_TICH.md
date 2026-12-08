# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In từng đơn kèm số thứ tự và dòng Tổng: <số đơn> đơn, thu hộ <tổng tiền> | Danh sách trống in: Danh sách đơn đang trống. |
| 2 | Mã đơn (str), người nhận (str), quận (str), tiền thu hộ (str đổi sang int) | Đã thêm đơn <MÃ>. Hiện có <n> đơn. | Lỗi: Mã đơn không được để trống / Lỗi: Mã đơn <MÃ> đã tồn tại / Lỗi: Người nhận không được để trống / Lỗi: Quận không được để trống / Lỗi: Tiền thu hộ phải là số nguyên không âm (danh sách giữ nguyên) |
| 3 | Mã đơn (str) | Tìm thấy: <thông tin đơn> (đã so sánh <k> mã). | Mã gõ thường hoặc thừa dấu cách vẫn tìm được; không có in: Không tìm thấy đơn <MÃ> (đã so sánh <n> mã). |
| 4 | Tên quận (str) | Quận <tên> có <k> đơn. | Tên quận trống in: Lỗi: Quận không được để trống (quận không có đơn thì báo 0 đơn) |
| Menu | Lựa chọn 1-5 (str) | Chạy đúng chức năng tương ứng; chọn 5 in Đã lưu ca làm việc. Tạm biệt! rồi dừng | Gõ chữ, số ngoài 1-5, số thập phân hoặc Enter trống in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo danh sách đơn ban đầu từ make_orders().
2. Lặp vô hạn (while True):
   - Hiện menu 5 chức năng và nhập lựa chọn từ người dùng.
   - Nếu chọn 1: gọi show_orders() để in danh sách đơn và tổng tiền thu hộ.
   - Nếu chọn 2: nhập 4 thông tin đơn mới, gọi add_order(). Nếu hợp lệ thì in thông báo đã thêm; nếu bị ValueError thì bắt lỗi và in "Lỗi: <thông báo>", không sửa danh sách.
   - Nếu chọn 3: nhập mã đơn, gọi find_order() duyệt tuần tự từ đầu đến cuối, dừng ngay khi khớp mã và in kết quả kèm số lần so sánh.
   - Nếu chọn 4: nhập tên quận, nếu rỗng thì báo lỗi, ngược lại gọi count_by_district() và in số đơn của quận đó.
   - Nếu chọn 5: in "Đã lưu ca làm việc. Tạm biệt!" rồi break để thoát.
   - Các trường hợp nhập sai khác: in thông báo lựa chọn không hợp lệ rồi quay lại đầu vòng lặp.

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1 (mã GH1001) | 1 |
| Mã ở cuối | 5 (mã GH1005) | n |
| Mã không có | 5 (mã GH9999) | n |

Với n đơn, trường hợp tốt nhất cần 1 lần so sánh (mã nằm ngay đầu danh sách), trường hợp xấu nhất cần n lần so sánh (mã ở cuối danh sách hoặc không có trong danh sách).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách đơn và tổng tiền thu hộ | O(n) | Duyệt qua toàn bộ n đơn để in và tính tổng tiền thu hộ |
| 2. Thêm đơn mới | O(n) | Cần duyệt tối đa n đơn để kiểm tra mã trùng trước khi thêm vào cuối danh sách |
| 3. Tra cứu đơn theo mã | O(n) | Tìm kiếm tuần tự từ đầu đến cuối, xấu nhất phải so sánh cả n mã |
| 4. Đếm đơn theo quận | O(n) | Duyệt hết cả n đơn để so sánh quận và cộng dồn số lượng |
