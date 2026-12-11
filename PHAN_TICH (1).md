# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem quầy thuốc | Không cần nhập | In danh sách thuốc, vị trí, mã, tên, số hộp và số ô đang sử dụng size/capacity, số lần chép copie | Quầy trống thì thông báo quầy chưa có thuốc (theo docstring của đề) |
| 2. Nhập thuốc | Mã thuốc (str), tên thuốc (str), số hộp (int) | Mã đã tồn tại: Đã cộng thêm <mã>: còn <n> hộp. Mã mới: Đã thêm mới <mã>: còn <n> hộp. | Mã sai dạng, tên trống hoặc số hộp không phải số nguyên dương: thông báo lỗi tương ứng |
| 3. Tra cứu thuốc | Mã thuốc (str) | Tìm thấy: Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã) | Không tìm thấy: Không có thuốc này (so sánh <k> mã) |
| 4. Bán thuốc | Mã thuốc (str), số hộp cần bán (int) | Bán thành công, cập nhật số hộp còn lại và thông báo kết quả | Mã không tồn tại, số hộp không hợp lệ hoặc số lượng bán lớn hơn số hộp hiện có: thông báo lỗi tương ứng |
| 5. Thoát | Không cần nhập | In lời chào tạm biệt và kết thúc chương trình. | Không có |

## 2. Luồng chương trình
Các bước thực hiện:
1. Khởi tạo quầy thuốc bằng make_shelf()
2. Hiển thị menu gồm 5 chức năng
3. Nhận lựa chọn của người dùng
4. Kiểm tra lựa chọn:
   - Nếu chọn 1: Duyệt danh sách thuốc và hiển thị thông tin
   - Nếu chọn 2: Nhập thông tin thuốc, kiểm tra mã bằng find(). Nếu mã đã tồn tại thì cộng số hộp, nếu chưa có thì gọi append() để thêm thuốc
   - Nếu chọn 3: Nhập mã thuốc, gọi find() để tìm và hiển thị kết quả cùng số lần so sánh
   - Nếu chọn 4: Tìm thuốc, kiểm tra số lượng tồn kho rồi cập nhật số hộp
   - Nếu chọn 5: Thông báo thoát và kết thúc chương trình
5. Nếu lựa chọn không hợp lệ, in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hiển thị lại menu
6. Lặp lại cho đến khi người dùng chọn thoát

Mã giả:
Bắt đầu
    Tạo quầy thuốc bằng make_shelf()

    Lặp lại:
        Hiển thị menu
        Nhập lựa chọn

        Nếu lựa chọn = 1:
            Hiển thị danh sách thuốc

        Nếu lựa chọn = 2:
            Nhập mã, tên, số hộp
            Tìm thuốc theo mã
            Nếu đã tồn tại:
                Cộng số hộp
            Ngược lại:
                Thêm thuốc mới

        Nếu lựa chọn = 3:
            Nhập mã thuốc
            Tìm thuốc và hiển thị kết quả

        Nếu lựa chọn = 4:
            Nhập mã và số hộp cần bán
            Kiểm tra tồn kho
            Nếu hợp lệ:
                Trừ số hộp

        Nếu lựa chọn = 5:
            Thông báo thoát
            Kết thúc vòng lặp

        Nếu lựa chọn không hợp lệ:
            In thông báo lỗi

Kết thúc

## 3. Mảng động khi thêm 1 đến 9 thuốc

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 | 
| 3 | 3 | 4 | 3 | 
| 4 | 4 | 4 | 3 | 
| 5 | 5 | 8 | 7 | 
| 6 | 6 | 8 | 7 | 
| 7 | 7 | 8 | 7 | 
| 8 | 8 | 8 | 7 | 
| 9 | 9 | 16 | 15 | 

Tổng số lần chép khi thêm n thuốc:
Với cách tăng gấp đôi capacity, tổng số phần tử phải chép khi thêm n thuốc là:
1+2+4+8+...+ 2^k

Trong đó các số hạng là những lần danh sách phải mở rộng
Tổng số lần chép nhỏ hơn 2n, vì vậy:
Copies(n) < 2n


## 4. Tìm theo mã và Big-O

| Thao tác | Big-O | Lý do |
|---|---|---|
| append() không đổi vùng lưu trữ | O(1) | Ghi thuốc vào ô trống tiếp theo |
| append() có đổi vùng lưu trữ | O(n) | Tạo vùng mới và chép n phần tử cũ sang. |
| append() trung bình | O(1) | Chỉ thỉnh thoảng mới phải mở rộng và chép dữ liệu |
| find() | O(n) | Duyệt lần lượt từng thuốc để so sánh mã |
| items() | O(n) | Duyệt qua các phần tử đang sử dụng và tạo danh sách kết quả |

Số lần so sánh của find():
Giả sử quầy có 5 thuốc: LC101, LC102, LC103, LC104, LC105

| Trường hợp tìm kiếm |	Số lần so sánh | Giải thích |
|---|---|---|
| Mã ở đầu (LC101) | 1 | Tìm thấy ngay phần tử đầu tiên. |
| Mã ở cuối (LC105) | 5 | Phải so sánh lần lượt cả 5 thuốc |
| Mã không tồn tại (LC999) | 5 | Phải duyệt hết danh sách mới kết luận không tìm thấy |