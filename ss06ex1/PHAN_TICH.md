 PHÂN TÍCH LỖI - FareTable
 1. Lỗi trong phương thức last()

Với bảng có 4 mức giá, size() trả về 4.

Mã cũ gọi:

    return self.get(self.size())

Tức là gọi get(4).

Chỉ số hợp lệ của bảng 4 phần tử là từ 0 đến 3. Vì vậy chỉ số 4 không hợp lệ.

Nguyên nhân: size() trả về số lượng phần tử, không phải chỉ số phần tử cuối cùng.

Cách sửa:

    return self.get(self.size() - 1)

 2. Lỗi trong phương thức _check()

Điều kiện cũ:

    if i < 0 or i > self.size():

Điều kiện này cho qua các chỉ số từ 0 đến size().

Trong khi chỉ số hợp lệ phải từ 0 đến size() - 1.

Chỉ số bị cho qua sai là i = size().

Ngoài ra, chỉ số âm bị kiểm tra nhưng chỉ số bằng size() không bị chặn.

Khi get(size()) được gọi, Python list phát sinh lỗi:

    IndexError: list index out of range

Đây là lỗi do truy cập danh sách vượt phạm vi, không phải thông báo lỗi do lớp FareTable quy định.

Cách sửa:

    if i < 0 or i >= self.size():
        raise IndexError("Chỉ số ngoài phạm vi bảng giá")

 3. Lỗi trong phương thức set()

Mã cũ sử dụng:

    self._data.insert(i, value)

insert() có tác dụng chèn phần tử mới vào danh sách, không phải thay thế phần tử.

Ban đầu:

    [12000, 10000, 9000, 8000]

Sau khi gọi set(1, 11000), kết quả là:

    [12000, 11000, 10000, 9000, 8000]

size() tăng từ 4 lên 5.

Thao tác insert() gây ra lỗi này.

Khi chèn tại vị trí 1, có 3 tham chiếu phần tử cũ phải dịch sang phải.

Độ phức tạp trong trường hợp này là O(n).

Cách sửa:

    self._data[i] = value

Phép gán thay thế phần tử tại vị trí i mà không làm thay đổi số lượng phần tử.
 4. Độ phức tạp Big-O sau khi sửa

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| get(i) | O(1) | Truy cập phần tử theo chỉ số |
| set(i, value) | O(1) | Gán giá trị tại vị trí có sẵn |
| size() | O(1) | Lấy độ dài danh sách |
| last() | O(1) | Truy cập phần tử cuối cùng |

 5. Vì sao không nên truy cập trực tiếp _data?

Các màn hình khác không nên sử dụng:

    table._data[-1]

Mặc dù cách này có thể lấy được phần tử cuối, nhưng nó vi phạm nguyên tắc đóng gói dữ liệu.

Các thành phần bên ngoài nên sử dụng phương thức last() thay vì truy cập trực tiếp dữ liệu nội bộ.

Lợi ích:
- Không phụ thuộc vào cấu trúc dữ liệu bên trong.
- Có thể thay đổi cách triển khai mà không ảnh hưởng các thành phần khác.
- Tuân thủ đặc tả ADT.
- Dễ bảo trì và kiểm thử chương trình.

6. Bốn bộ dữ liệu kiểm thử
Trường hợp 1: Bảng có 1 mức giá

Dữ liệu:

    table = FareTable([12000])

Gọi:

    table.last()

Kết quả mong đợi:

    12000

Trường hợp 2: Chỉ số bằng size()

Dữ liệu:

    table = FareTable([12000, 10000, 9000, 8000])

Gọi:

    table.get(4)

Kết quả mong đợi:

    IndexError: Chỉ số ngoài phạm vi bảng giá
 Trường hợp 3: Chỉ số âm

Dữ liệu:

    table = FareTable([12000, 10000, 9000, 8000])

Gọi:

    table.get(-1)

Kết quả mong đợi:

    IndexError: Chỉ số ngoài phạm vi bảng giá

trường hợp 4: Sửa giá mức cuối

Dữ liệu:

    table = FareTable([12000, 10000, 9000, 8000])

Gọi:

    table.set(3, 7500)

Kết quả mong đợi:

    [12000, 10000, 9000, 7500]

    size() = 4

Số lượng mức giá không thay đổi.
