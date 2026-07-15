# Outbound 0301

## 1. Mục đích màn hình

Màn hình **Outbound 0301** hỗ trợ xác nhận vị trí đích trong luồng xuất kho. Chương trình tự chép **Destination Bin** và **Pick HU** sang các ô kiểm tra, giúp người dùng không phải nhập lại dữ liệu SAP đã hiển thị.

Pick HU tại bước này được lưu để màn hình 0430 sử dụng như **Destination HU**, tức HU đích nhận hàng.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 0301, chương trình điền hai ô kiểm tra và đọc Pick HU từ ô nguồn. Nếu Pick HU có giá trị, dữ liệu được lưu trong **sessionStorage** — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại. Màn hình 0430 sẽ đọc lại Pick HU này và điền vào ô RFHU.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Outbound 0301 hay không.
2. Chép Destination Bin sang ô kiểm tra tương ứng.
3. Chép Pick HU sang ô kiểm tra tương ứng.
4. Đọc Pick HU trực tiếp từ ô nguồn.
5. Nếu Pick HU trống, kết thúc xử lý.
6. Nếu Pick HU có dữ liệu:

   * Lưu Pick HU hiện tại.
   * Lưu Pick HU cho màn hình 0430.
   * Đặt chế độ danh sách là `OUTBOUND`.
   * Ghi thông tin kiểm tra nếu chế độ tìm lỗi đang bật.

## 4. Dữ liệu đầu vào / đầu ra

| Loại             | Tên dữ liệu                    | Ý nghĩa                                     |
| ---------------- | ------------------------------ | ------------------------------------------- |
| Đầu vào          | `OUTBOUND_0301_NLPLA`          | Destination Bin do SAP hiển thị             |
| Đầu vào          | `OUTBOUND_0301_PICKHU`         | Pick HU do SAP hiển thị                     |
| Đầu ra màn hình  | `OUTBOUND_0301_NLPLA_VERIF`    | Ô kiểm tra Destination Bin                  |
| Đầu ra màn hình  | `OUTBOUND_0301_PICKHU_VERIF`   | Ô kiểm tra Pick HU                          |
| Dữ liệu tạm      | `RF_CURRENT_PICK_HU`           | Pick HU hiện tại của luồng Outbound         |
| Dữ liệu tạm      | `RF_OUTBOUND_SCREEN10_DEST_HU` | Pick HU dành cho màn hình 0430              |
| Dữ liệu tạm      | `RF_LIST_MODE`                 | Xác định danh sách đang ở chế độ `OUTBOUND` |
| Dữ liệu kiểm tra | `RF_OUTBOUND_LIST_TRACE`       | Lưu thông tin hỗ trợ tìm lỗi khi được bật   |

## 5. Các hàm/chức năng chính

| Hàm                               | Việc nó làm                                                    |
| --------------------------------- | -------------------------------------------------------------- |
| `fillOutbound0301ConfirmFields()` | Chép Destination Bin và Pick HU sang các ô kiểm tra            |
| `handlerOutbound0301.test()`      | Kiểm tra màn hình hiện tại có phải Outbound 0301 hay không     |
| `handlerOutbound0301.run()`       | Điều phối việc điền dữ liệu và lưu Pick HU                     |
| `copyField()`                     | Chép một giá trị từ ô nguồn sang ô kiểm tra và đọc lại kết quả |
| `exists(id)`                      | Kiểm tra một ô SAP có xuất hiện hay không                      |
| `getText(id)`                     | Đọc nội dung trong một ô                                       |
| `unlockBeforeSet(id)`             | Tạm mở ô trước khi điền                                        |
| `setText(id, value)`              | Điền giá trị vào ô                                             |
| `traceOutboundListUpdate()`       | Ghi thông tin hỗ trợ tìm lỗi                                   |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.

#### `fillOutbound0301ConfirmFields()`

* Được gọi khi màn hình 0301 đã được nhận diện.
* Lần lượt xử lý Destination Bin và Pick HU.
* Với mỗi cặp ô, hàm kiểm tra ô nguồn, ô đích và giá trị nguồn trước khi điền.
* Sau khi điền, chương trình đọc lại ô đích để xác nhận giá trị đã được ghi đúng.
* Hai cặp ô hoạt động độc lập; một cặp thất bại không ngăn cặp còn lại được xử lý.
* Hàm trả về `true` nếu có ít nhất một cặp ô được điền thành công.

#### `handlerOutbound0301.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra bốn ô đặc trưng của Outbound 0301.
* Chỉ cần một trong các ô này xuất hiện, hàm trả về `true`.
* Kết quả được dùng để quyết định có gọi `handlerOutbound0301.run()` hay không.

#### `handlerOutbound0301.run()`

* Được gọi sau khi `test()` xác nhận đúng màn hình.
* Trước tiên, hàm gọi `fillOutbound0301ConfirmFields()` để điền các ô kiểm tra.
* Sau đó, Pick HU được đọc trực tiếp từ ô nguồn, không phụ thuộc vào kết quả điền ô kiểm tra.
* Nếu Pick HU trống, hàm kết thúc mà không lưu thêm dữ liệu.
* Nếu Pick HU có giá trị, hàm lưu dữ liệu cho luồng hiện tại và cho màn hình 0430.
* Khi chế độ tìm lỗi được bật, hàm ghi lại Pick HU và các giá trị trên màn hình để hỗ trợ kiểm tra.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerOutbound0301.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerOutbound0301.run()` được thực thi.
* `run()` gọi `fillOutbound0301ConfirmFields()` để điền Destination Bin và Pick HU.
* Bên trong hàm điền, `copyField()` xử lý từng cặp ô bằng các hàm `exists()`, `getText()`, `unlockBeforeSet()` và `setText()`.
* Sau khi điền, `run()` đọc Pick HU từ ô nguồn và chỉ lưu dữ liệu khi giá trị không trống.
* `traceOutboundListUpdate()` chỉ được dùng ở bước cuối khi chế độ kiểm tra đang bật.
