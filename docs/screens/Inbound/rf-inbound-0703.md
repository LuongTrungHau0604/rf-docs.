# Inbound 0703

## 1. Mục đích màn hình

Màn hình **Inbound 0703** hỗ trợ khai báo thông tin đóng gói trong luồng nhập kho. Chương trình tự điền **Pack Material** và **HU Type**, sau đó gửi Enter để SAP tiếp tục xử lý.

> **Pack Material:** mã vật liệu đóng gói, chẳng hạn loại pallet hoặc thùng.
> **HU Type:** loại HU, dùng để phân loại đơn vị đóng gói.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 0703, chương trình lấy Pack Material và HU Type đã được chuẩn bị từ bước trước, điền vào các ô tương ứng rồi gửi Enter. Dữ liệu này nhiều khả năng được lưu tạm trong **sessionStorage** — bộ nhớ của trình duyệt trong phiên SAP hiện tại. Sau khi người dùng rời màn hình, chương trình xóa các giá trị tạm để tránh dùng lại cho lượt nhập kho tiếp theo.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Inbound 0703 hay không.
2. Nếu không đúng màn hình, bỏ qua phần xử lý.
3. Nếu đúng màn hình, đọc Pack Material và HU Type đã được chuẩn bị.
4. Điền hai giá trị vào các ô SAP tương ứng.
5. Gửi Enter để SAP tiếp tục sang bước kế tiếp.
6. Khi người dùng rời màn hình 0703, xóa Pack Material và HU Type đã lưu tạm.

## 4. Dữ liệu đầu vào / đầu ra

| Loại             | Dữ liệu                      | Ý nghĩa                                         |
| ---------------- | ---------------------------- | ----------------------------------------------- |
| Đầu vào          | Pack Material                | Vật liệu đóng gói cần sử dụng cho HU            |
| Đầu vào          | HU Type                      | Loại HU cần áp dụng                             |
| Đầu vào          | Dấu hiệu màn hình 0703       | Dùng để xác định handler có được chạy hay không |
| Đầu ra màn hình  | Ô Pack Material              | Nhận giá trị vật liệu đóng gói                  |
| Đầu ra màn hình  | Ô HU Type                    | Nhận loại HU                                    |
| Hành động đầu ra | Enter                        | Yêu cầu SAP tiếp tục xử lý                      |
| Dữ liệu được dọn | Pack Material và HU Type tạm | Bị xóa sau khi người dùng rời màn hình          |

> ⚠️ Cần xác minh lại với source code / BA: nguồn tạo Pack Material và HU Type, nơi lưu tạm, tên các ô SAP và điều kiện xác định người dùng đã rời màn hình.

## 5. Các hàm/chức năng chính

| Hàm                                  | Việc nó làm                                                  |
| ------------------------------------ | ------------------------------------------------------------ |
| `cleanupInbound0703PackDataIfLeft()` | Xóa Pack Material và HU Type sau khi người dùng rời màn hình |
| `handlerInbound0703.test()`          | Kiểm tra màn hình hiện tại có phải Inbound 0703 hay không    |
| `handlerInbound0703.run()`           | Điền Pack Material, HU Type và gửi Enter                     |

> **Handler:** nhóm hàm chịu trách nhiệm nhận diện và xử lý một màn hình cụ thể.

#### `cleanupInbound0703PackDataIfLeft()`

* Được gọi để kiểm tra người dùng còn ở màn hình 0703 hay đã chuyển sang bước khác.
* Nếu vẫn ở 0703, dữ liệu tạm được giữ để phần điền có thể tiếp tục sử dụng.
* Khi đã rời màn hình, hàm xóa Pack Material và HU Type đã lưu.
* Việc dọn dữ liệu giúp lượt nhập kho sau không nhận nhầm thông tin đóng gói của lượt trước.
* Tên hàm không cho thấy có giá trị trả về; mục tiêu chính là cập nhật trạng thái dữ liệu tạm.

> ⚠️ Cần xác minh lại với source code / BA: hàm được gọi sau mỗi lần SAP cập nhật màn hình hay chỉ tại một bước điều phối cụ thể.

#### `handlerInbound0703.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra một hoặc nhiều dấu hiệu đặc trưng của Inbound 0703.
* Trả về `true` khi màn hình phù hợp và `false` khi không phù hợp.
* Kết quả quyết định `handlerInbound0703.run()` có được thực thi hay không.

> ⚠️ Cần xác minh lại với source code / BA: ô hoặc điều kiện cụ thể được dùng để nhận diện màn hình 0703.

#### `handlerInbound0703.run()`

* Được gọi sau khi `test()` xác nhận đúng màn hình.
* Hàm đọc Pack Material và HU Type đã được chuẩn bị trước đó.
* Hai giá trị được điền vào các ô tương ứng trên màn hình 0703.
* Sau khi điền, hàm gửi Enter để SAP tiếp tục quy trình.
* Không có tham số hoặc giá trị trả về được thể hiện trong danh sách hàm đã cung cấp.
* Kết quả của hàm ảnh hưởng trực tiếp đến bước xử lý tiếp theo của luồng Inbound.

> ⚠️ Cần xác minh lại với source code / BA: cách xử lý khi một trong hai giá trị bị thiếu, khi ô chưa xuất hiện hoặc khi việc điền không thành công.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInbound0703.test()` để nhận diện màn hình.
* Nếu `test()` trả về `false`, phần xử lý của 0703 bị bỏ qua.
* Nếu `test()` trả về `true`, `handlerInbound0703.run()` được thực thi.
* `run()` lấy Pack Material và HU Type đã lưu, điền vào màn hình rồi gửi Enter.
* Sau khi SAP chuyển sang bước khác, `cleanupInbound0703PackDataIfLeft()` kiểm tra trạng thái màn hình.
* Khi người dùng đã rời 0703, hàm dọn xóa hai giá trị tạm để kết thúc lượt xử lý.
