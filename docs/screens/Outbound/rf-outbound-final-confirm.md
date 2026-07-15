# Outbound Final Confirm

## 1. Mục đích màn hình

**Outbound Final Confirm** là bước cuối của luồng xuất kho. Màn hình sử dụng dữ liệu đã được chuẩn bị tại Outbound 0503 để ghi kết quả lấy hàng vào danh sách HU Outbound.

Trong luồng này, Pick HU được dùng như HU đích nhận hàng, còn Source HU là HU nguồn chứa hàng.

## 2. Tóm tắt

Khi nhận diện đúng màn hình, chương trình đọc dữ liệu chờ từ **sessionStorage** — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại. Dữ liệu được kiểm tra, ghi vào danh sách Outbound rồi xóa khỏi bộ nhớ chờ. Sau cùng, chương trình dọn các danh sách HU đã quét.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải bước xác nhận cuối hay không.
2. Đọc dữ liệu chờ được tạo từ Outbound 0503.
3. Nếu dữ liệu không đọc được, xóa dữ liệu lỗi và hiển thị thông báo.
4. Kiểm tra Pick HU và Source HU:

   * Nếu thiếu một trong hai, xóa dữ liệu chờ và kết thúc.
   * Nếu đầy đủ, tiếp tục ghi danh sách.
5. Thêm mới hoặc cập nhật Source HU trong nhóm Pick HU tương ứng.
6. Cập nhật Pick HU hiện tại và đặt chế độ danh sách thành `OUTBOUND`.
7. Xóa dữ liệu chờ đã sử dụng.
8. Gọi hàm dọn các danh sách HU đã quét.

## 4. Dữ liệu đầu vào / đầu ra

| Loại            | Tên dữ liệu                        | Ý nghĩa                                                        |
| --------------- | ---------------------------------- | -------------------------------------------------------------- |
| Đầu vào         | `RF_OUTBOUND_0503_PENDING`         | Dữ liệu chờ gồm Pick HU, Source HU, Product, Batch và Quantity |
| Trường bắt buộc | `pickHu`                           | Pick HU, được dùng như HU đích                                 |
| Trường bắt buộc | `srcHu`                            | HU nguồn đã được quét tại màn hình 0503                        |
| Trường bổ sung  | `product`                          | Mã sản phẩm hoặc vật tư                                        |
| Trường bổ sung  | `batch`                            | Mã lô hàng                                                     |
| Trường bổ sung  | `quantity`                         | Số lượng kèm đơn vị tính nếu có                                |
| Đầu ra          | `RF_HU_SCANNED_LIST_PICK_<PickHU>` | Danh sách Outbound được chia theo từng Pick HU                 |
| Trạng thái      | `RF_CURRENT_PICK_HU`               | Pick HU hiện tại                                               |
| Trạng thái      | `RF_LIST_MODE`                     | Được đặt thành `OUTBOUND`                                      |
| Nhận diện       | `OUTBOUND_CONFIRM_DEST_HU`         | Ô dùng để nhận biết màn hình xác nhận cuối                     |

Dữ liệu chờ được lưu dưới dạng **JSON**, tức chuỗi chữ có cấu trúc để chứa nhiều trường thông tin liên quan.

## 5. Các hàm/chức năng chính

| Hàm                                  | Việc nó làm                                                     |
| ------------------------------------ | --------------------------------------------------------------- |
| `handlerOutboundFinalConfirm.test()` | Kiểm tra màn hình hiện tại có phải bước xác nhận cuối hay không |
| `handlerOutboundFinalConfirm.run()`  | Đọc dữ liệu chờ, ghi danh sách và dọn dữ liệu sau xác nhận      |
| `addOrUpdateOutboundHuToList()`      | Thêm mới hoặc cập nhật một Source HU trong nhóm Pick HU         |
| `getOutboundHuListKey()`             | Xác định nơi lưu danh sách theo Pick HU                         |
| `clearScannedHuLists()`              | Xóa các danh sách HU đã quét và trạng thái danh sách            |
| `exists(id)`                         | Kiểm tra một ô SAP có xuất hiện hay không                       |
| `traceOutboundListUpdate()`          | Ghi thông tin hỗ trợ tìm lỗi khi chế độ kiểm tra được bật       |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.

#### `handlerOutboundFinalConfirm.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra sự xuất hiện của `OUTBOUND_CONFIRM_DEST_HU`.
* Nếu ô tồn tại, hàm trả về `true`; nếu không, trả về `false`.
* Kết quả này quyết định `handlerOutboundFinalConfirm.run()` có được thực thi hay không.
* ID hiện tại vẫn là ID mẫu, nên cần thay bằng ID thật của màn hình xác nhận cuối.

#### `handlerOutboundFinalConfirm.run()`

* Được gọi sau khi `test()` nhận diện đúng màn hình.
* Hàm đọc và chuyển dữ liệu chờ từ JSON về dạng có thể sử dụng.
* Pick HU và Source HU là hai giá trị bắt buộc; Product, Batch và Quantity có thể để trống.
* Khi dữ liệu hợp lệ, hàm gọi `addOrUpdateOutboundHuToList()` để ghi kết quả.
* Sau đó, dữ liệu chờ được xóa để tránh xử lý lặp.
* Bước cuối gọi `clearScannedHuLists()` để dọn các danh sách HU đã quét.

#### `addOrUpdateOutboundHuToList()`

* Nhận Pick HU, Source HU, Product, Batch và Quantity từ bước xác nhận cuối.
* Danh sách được chọn theo Pick HU; trong mỗi danh sách, Source HU là giá trị dùng để nhận diện từng dòng.
* Nếu Source HU đã tồn tại, dòng cũ được cập nhật; nếu chưa có, một dòng mới được thêm.
* Các giá trị Product, Batch và Quantity chỉ ghi đè khi dữ liệu mới không trống.
* Hàm đồng thời cập nhật Pick HU hiện tại và chế độ danh sách Outbound.

#### `clearScannedHuLists()`

* Được gọi sau khi dữ liệu chờ đã được xử lý.
* Hàm xóa danh sách HU dùng chung, danh sách chưa xác định Pick HU và các danh sách theo từng Pick HU.
* `RF_LIST_MODE` cũng được xóa trong bước này.
* Khi chế độ tìm lỗi được bật, hàm ghi lại lý do dọn danh sách là `OUTBOUND_FINAL_CONFIRMED`.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerOutboundFinalConfirm.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerOutboundFinalConfirm.run()` được thực thi.
* `run()` đọc và kiểm tra dữ liệu chờ từ màn hình 0503.
* Khi Pick HU và Source HU hợp lệ, `addOrUpdateOutboundHuToList()` ghi kết quả vào danh sách.
* `getOutboundHuListKey()` xác định đúng danh sách tương ứng với Pick HU.
* Sau khi ghi thành công, `run()` xóa dữ liệu chờ.
* Cuối cùng, `clearScannedHuLists()` dọn các danh sách HU đã quét và ghi thông tin kiểm tra nếu được bật.
