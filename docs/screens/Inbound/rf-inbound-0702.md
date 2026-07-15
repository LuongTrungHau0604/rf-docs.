# Inbound 0702

## 1. Mục đích màn hình

Màn hình **Inbound 0702** dùng để hiển thị HU hiện tại trong một bước của luồng nhập kho. Chương trình đưa mã HU lên ô chữ được bổ sung bằng SAP Screen Personas và khóa ô này để người dùng không thay đổi nội dung.

> **HU (Handling Unit):** mã nhận diện của kiện hàng hoặc đơn vị đóng gói.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 0702, chương trình lấy HU hiện tại và hiển thị lên ô chữ của Personas. Sau khi điền, ô được chuyển sang trạng thái chỉ đọc hoặc không thể chỉnh sửa. Màn hình nhờ đó cung cấp thông tin HU để người dùng đối chiếu trong bước nhập kho hiện tại.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Inbound 0702 hay không.
2. Nếu không đúng màn hình, bỏ qua phần xử lý.
3. Nếu đúng màn hình, lấy HU hiện tại của luồng Inbound.
4. Tìm ô chữ được tạo trên SAP Screen Personas.
5. Hiển thị mã HU lên ô chữ.
6. Khóa ô sau khi điền để tránh nội dung bị thay đổi.

## 4. Dữ liệu đầu vào / đầu ra

| Loại              | Dữ liệu                | Ý nghĩa                                           |
| ----------------- | ---------------------- | ------------------------------------------------- |
| Đầu vào           | HU hiện tại            | Mã HU đang được xử lý trong luồng Inbound         |
| Đầu vào           | Dấu hiệu màn hình 0702 | Dùng để xác định handler có được chạy hay không   |
| Đầu ra giao diện  | Ô chữ của Personas     | Hiển thị HU cho người dùng đối chiếu              |
| Trạng thái đầu ra | Ô đã khóa              | Ngăn người dùng sửa nội dung HU đã hiển thị       |
| Kết quả nhận diện | `true` hoặc `false`    | Cho biết màn hình hiện tại có phải 0702 hay không |

> ⚠️ Cần xác minh lại với source code / BA: HU hiện tại được đọc trực tiếp từ màn hình, từ bước trước hay từ `sessionStorage` — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại. Cũng cần xác định ô SAP nào được dùng để nhận diện màn hình và loại ô Personas nhận dữ liệu.

## 5. Các hàm/chức năng chính

| Hàm                         | Việc nó làm                                                |
| --------------------------- | ---------------------------------------------------------- |
| `handlerInbound0702.test()` | Kiểm tra màn hình hiện tại có phải Inbound 0702 hay không  |
| `handlerInbound0702.run()`  | Hiển thị HU hiện tại trên ô chữ của Personas và khóa ô lại |

> **Handler:** nhóm hàm chịu trách nhiệm nhận diện và xử lý một màn hình cụ thể.

#### `handlerInbound0702.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra một hoặc nhiều dấu hiệu đặc trưng của Inbound 0702.
* Trả về `true` khi màn hình phù hợp và `false` khi không phù hợp.
* Kết quả quyết định `handlerInbound0702.run()` có được thực thi hay không.

> ⚠️ Cần xác minh lại với source code / BA: trường hoặc thành phần giao diện cụ thể được dùng để nhận diện màn hình 0702.

#### `handlerInbound0702.run()`

* Được gọi sau khi `test()` xác nhận đúng màn hình.
* Hàm lấy HU hiện tại và đưa giá trị này lên ô chữ được tạo bằng Personas.
* Sau khi hiển thị, ô được khóa để giữ nguyên nội dung.
* Hàm không có tham số hoặc giá trị trả về được thể hiện trong danh sách đã cung cấp.
* Kết quả của hàm ảnh hưởng trực tiếp đến thông tin HU mà người dùng nhìn thấy trên màn hình 0702.

> ⚠️ Cần xác minh lại với source code / BA: cách xử lý khi HU trống, khi ô Personas chưa xuất hiện hoặc khi ô đã hiển thị đúng HU từ lần chạy trước.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInbound0702.test()` để nhận diện màn hình.
* Nếu `test()` trả về `false`, phần xử lý của 0702 bị bỏ qua.
* Nếu `test()` trả về `true`, `handlerInbound0702.run()` được thực thi.
* `run()` lấy HU hiện tại và điền vào ô chữ của Personas.
* Sau khi điền, `run()` khóa ô để người dùng chỉ xem và đối chiếu thông tin.
