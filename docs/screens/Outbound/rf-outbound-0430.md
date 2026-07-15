# Outbound Screen 0430

## 1. Mục đích màn hình

Màn hình **Outbound 0430** là bước tiếp theo sau Outbound 0301 trong luồng xuất kho. Chương trình lấy **Destination HU** đã lưu ở bước trước và tự điền vào ô `RFHU`, giúp người dùng không phải nhập hoặc quét lại.

> **Destination HU:** HU đích nhận hàng.
> **HU (Handling Unit):** mã nhận diện của kiện hàng hoặc đơn vị đóng gói.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 0430, chương trình đọc Destination HU từ **sessionStorage** — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại. Nếu có đủ dữ liệu và ô `RFHU` đã xuất hiện, HU được điền vào màn hình. Sau khi điền, chương trình đọc lại để kiểm tra và thử cách khác nếu ô chưa nhận đúng giá trị.

## 3. Luồng xử lý chính

1. Kiểm tra ô `RFHU` có xuất hiện để nhận diện màn hình 0430.
2. Đọc Destination HU đã được lưu từ màn hình 0301.
3. Nếu thiếu ô `RFHU` hoặc thiếu Destination HU, kết thúc xử lý.
4. Ghi lại giá trị hiện tại của ô nếu chế độ tìm lỗi đang bật.
5. Tạm mở ô và điền Destination HU theo cách thông thường.
6. Đọc lại ô để kiểm tra kết quả.
7. Nếu giá trị chưa đúng, thử lại bằng cách dành cho ô đang bị SAP khóa nhẹ.
8. Ghi lại kết quả cuối và trả về trạng thái thành công hoặc thất bại.

## 4. Dữ liệu đầu vào / đầu ra

| Loại             | Tên dữ liệu                    | Ý nghĩa                                                       |
| ---------------- | ------------------------------ | ------------------------------------------------------------- |
| Đầu vào          | `RF_OUTBOUND_SCREEN10_DEST_HU` | Destination HU được lưu từ màn hình 0301                      |
| Đầu ra           | `OUTBOUND_SCREEN10_RFHU`       | Ô nhận Destination HU trên màn hình 0430                      |
| Dữ liệu kiểm tra | `RF_OUTBOUND_LIST_TRACE`       | Lưu giá trị trước và sau khi điền khi chế độ tìm lỗi được bật |

## 5. Các hàm/chức năng chính

| Hàm                              | Việc nó làm                                                |
| -------------------------------- | ---------------------------------------------------------- |
| `fillOutboundScreen10DestHu()`   | Đọc Destination HU, điền vào `RFHU` và kiểm tra kết quả    |
| `handlerOutboundScreen10.test()` | Kiểm tra màn hình hiện tại có phải Outbound 0430 hay không |
| `handlerOutboundScreen10.run()`  | Gọi phần xử lý điền Destination HU                         |
| `exists(id)`                     | Kiểm tra một ô SAP có xuất hiện hay không                  |
| `getText(id)`                    | Đọc nội dung hiện tại trong ô                              |
| `unlockBeforeSet(id)`            | Tạm mở ô trước khi điền                                    |
| `setText(id, value)`             | Điền giá trị theo cách thông thường                        |
| `setTextEvenReadonly(id, value)` | Thử điền khi ô đang bị SAP khóa nhẹ                        |
| `traceOutboundListUpdate()`      | Ghi thông tin hỗ trợ tìm lỗi                               |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.

#### `fillOutboundScreen10DestHu()`

* Được gọi sau khi màn hình 0430 đã được nhận diện.
* Hàm đọc Destination HU đã lưu và kiểm tra ô `RFHU` có tồn tại hay không.
* Nếu thiếu một trong hai dữ liệu, hàm trả về `false` và dừng xử lý.
* Khi đủ điều kiện, hàm điền HU, đọc lại ô và thử cách điền dự phòng nếu cần.
* Hàm trả về `true` khi ô `RFHU` chứa đúng Destination HU sau cùng.
* Kết quả trước và sau khi điền có thể được ghi lại để hỗ trợ tìm lỗi.

#### `handlerOutboundScreen10.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra sự xuất hiện của ô `RFHU`, là dấu hiệu nhận diện màn hình 0430.
* Nếu ô tồn tại, hàm trả về `true`; nếu không, trả về `false`.
* Kết quả này quyết định `handlerOutboundScreen10.run()` có được gọi hay không.

#### `handlerOutboundScreen10.run()`

* Được gọi khi `test()` xác nhận đúng màn hình.
* Hàm chỉ gọi `fillOutboundScreen10DestHu()` để thực hiện việc điền HU.
* Không có thêm bước xử lý nào khác sau khi hàm điền kết thúc.
* Kết quả `true` hoặc `false` của hàm điền hiện không được sử dụng tiếp.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerOutboundScreen10.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerOutboundScreen10.run()` được thực thi.
* `run()` gọi `fillOutboundScreen10DestHu()`.
* Hàm điền dùng `exists()` và `getText()` để kiểm tra dữ liệu hiện tại.
* Khi đủ điều kiện, hàm gọi `unlockBeforeSet()` rồi `setText()`.
* Nếu lần điền đầu chưa đạt kết quả, `setTextEvenReadonly()` được gọi để thử lại.
* `traceOutboundListUpdate()` ghi thông tin trước và sau khi điền khi chế độ tìm lỗi được bật.
