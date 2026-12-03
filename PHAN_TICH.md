# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức

Với bảng `[12000, 10000, 9000, 8000]`, `size()` trả về 4. Mã cũ gọi `get(self.size())`, tức `get(4)`, nhưng chỉ số hợp lệ chỉ là 0, 1, 2, 3. Vì vậy truy cập phần tử thứ năm gây lỗi. Cách sửa là `return self.get(self.size() - 1)`, tương ứng `get(3)` và trả về 8000.

## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

Mã cũ dùng `i < 0 or i > self.size()`. Với bảng có 4 mức, điều kiện này chấp nhận các chỉ số từ 0 đến 4, trong khi đặc tả chỉ cho phép từ 0 đến 3. Chỉ số 4 bị cho qua sai do dùng `>` thay vì `>=`. Khi `get(4)` chạy, `_check` không phát hiện lỗi, sau đó Python tự ném `IndexError: list index out of range` khi truy cập `_data[4]`, thay vì thông báo tùy chỉnh của ADT.

Cách sửa: `if i < 0 or i >= self.size(): raise IndexError("Chỉ số ngoài phạm vi bảng giá")`.

| Chỉ số | Đặc tả | _check của mã hiện tại |
|---|---|---|
| -1 | Không hợp lệ, ném IndexError tùy chỉnh | Chặn đúng |
| 3 | Hợp lệ | Cho qua đúng |
| 4 (= size()) | Không hợp lệ, ném IndexError tùy chỉnh | Cho qua sai |

## 3. _data và size() sau set(1, 11000) của mã cũ

`list.insert(1, 11000)` chèn một phần tử mới tại chỉ số 1 chứ không thay thế giá cũ. Vì vậy, nếu gọi riêng `set(1, 11000)` trên bảng ban đầu (bỏ qua việc `last()` làm chương trình dừng), kết quả là:

- `_data = [12000, 11000, 10000, 9000, 8000]`
- `size() = 5`, tăng từ 4 lên 5.

Có 3 tham chiếu của các phần tử cũ ở chỉ số 1, 2 và 3 bị dịch sang phải (10000, 9000, 8000); chi phí chèn ở vị trí i là `O(n - i)` và trong trường hợp xấu nhất là `O(n)`. Cách sửa là phép gán `self._data[i] = value`, không dịch tham chiếu và không đổi độ dài.

## 4. Big-O sau khi sửa

| Thao tác | Big-O | Giải thích |
|---|---|---|
| `get(i)` | `O(1)` | Kiểm tra chỉ số và truy cập trực tiếp một phần tử |
| `set(i, value)` | `O(1)` | Kiểm tra chỉ số và gán tại chỗ |
| `size()` | `O(1)` | `len(list)` trả về độ dài đã lưu |
| `last()` | `O(1)` | Lấy `size() - 1` rồi gọi `get` |

## 5. Vì sao không đọc thẳng _data

Các màn hình nên sử dụng `table.last()` thay vì `table._data[-1]` vì `_data` là chi tiết triển khai nội bộ. Việc đọc trực tiếp vi phạm tính đóng gói, làm các màn hình phụ thuộc vào cách lưu trữ hiện tại, khó bảo trì nếu sau này thay list bằng cấu trúc khác. Ngoài ra, truy cập trực tiếp bỏ qua kiểm tra và quy tắc thông báo lỗi thống nhất của ADT. Dùng `last()` giúp mọi nơi tuân thủ cùng một đặc tả và chỉ cần sửa tại một chỗ.

## 6. Bốn bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `FareTable([15000])`: gọi `get(0)`, `size()`, `last()` | 15000, 1, 15000 | Đạt |
| `FareTable([12000, 10000, 9000, 8000])`: gọi `get(4)` và `set(4, 1000)` | Cả hai đều báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đạt |
| `FareTable([12000, 10000, 9000, 8000])`: gọi `get(-1)` và `set(-1, 1000)` | Cả hai đều báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` | Đạt |
| `FareTable([12000, 10000, 9000, 8000])`: gọi `set(3, 7500)` | `_data = [12000, 10000, 9000, 7500]`, `size() = 4`, `last() = 7500` | Đạt |

**Kết luận:** sửa điều kiện biên trong `_check`, thay `insert` bằng phép gán chỉ số và lấy mức cuối qua `size() - 1` giúp lớp `FareTable` đáp ứng ADT và không làm xê dịch các mức giá.
