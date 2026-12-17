
# Mảng hai chiều MxN – Nhập, xuất và tính tổng các phần tử bằng vòng lặp While

## Thông tin bài tập
- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 09/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán
- Nhập số dòng m và số cột n.
- Nhập giá trị các phần tử trong mảng hai chiều MxN.
- Xuất toàn bộ các phần tử dưới dạng ma trận.
- Tính tổng tất cả các phần tử trong mảng hai chiều.
- Xuất kết quả tổng ra màn hình.
- Sử dụng vòng lặp `while` để nhập, xuất và tính tổng.

## Kiến thức áp dụng
- Mảng hai chiều (Two-dimensional Array).
- Vòng lặp `while` lồng nhau (Nested Loop).
- Hàm nhập dữ liệu `scanf()`.
- Hàm xuất dữ liệu `printf()`.
- Truy cập phần tử thông qua chỉ số `a[i][j]`.
- Phép tăng biến đếm `i++`, `j++`.
- Biến tích lũy `tong` (Accumulator).
- Phép cộng dồn (Accumulation).
- Định dạng xuất dữ liệu bằng `%5d`.

## Thuật toán
1. Khởi tạo biến `tong = 0`.
2. Nhập số dòng m và số cột n.
3. Khởi tạo biến đếm i = 0.
4. Sử dụng hai vòng lặp `while` lồng nhau để nhập mảng.
5. Khởi tạo lại biến đếm i = 0.
6. Sử dụng hai vòng lặp `while` lồng nhau để xuất mảng.
7. Khởi tạo lại biến đếm i = 0.
8. Duyệt qua tất cả các phần tử trong mảng.
9. Cộng dồn từng phần tử vào biến `tong`.
10. Xuất kết quả tổng ra màn hình.
11. Kết thúc chương trình.

## Độ phức tạp thuật toán
- Thời gian nhập mảng: O(m × n).
- Thời gian xuất mảng: O(m × n).
- Thời gian tính tổng: O(m × n).
- Tổng độ phức tạp thời gian: O(m × n).
- Độ phức tạp bộ nhớ phụ: O(1).

## Lưu ý và cải tiến

Cần khởi tạo biến `tong = 0` trước khi thực hiện
phép cộng dồn để đảm bảo kết quả chính xác.

Cần khởi tạo lại biến `i = 0` trước mỗi giai đoạn
nhập, xuất và tính tổng.

Cần khởi tạo lại biến `j = 0` bên trong vòng lặp
`while` ngoài để duyệt đầy đủ các cột trên mỗi dòng.

```c
i = 0;
while (i < m)
{
    j = 0;
    while (j < n)
    {
        tong = tong + a[i][j];
        j++;
    }
    i++;
}
```

Có thể viết ngắn gọn phép cộng dồn:

```c
tong += a[i][j];
```

Cần sử dụng `i++` và `j++` để cập nhật biến đếm,
tránh xảy ra vòng lặp vô hạn (Infinite Loop).

Loại bỏ câu lệnh `printf("\n");` trong phần tính tổng
vì không cần thiết và tạo ra các dòng trống dư thừa.

Sử dụng `%5d` để căn chỉnh các phần tử trong ma trận
đều nhau và dễ quan sát hơn.

Do mảng được khai báo với kích thước `a[10][20]`,
cần đảm bảo:

- 1 <= m <= 10.
- 1 <= n <= 20.

Nên bổ sung kiểm tra kích thước mảng và dữ liệu đầu vào
để tránh truy cập vượt quá phạm vi bộ nhớ.

Có thể sử dụng kiểu dữ liệu `long long` cho biến `tong`
để hạn chế nguy cơ tràn số khi tính tổng các giá trị lớn.
