# Outbound 0503

## 1. Mục đích màn hình

Màn hình **Outbound 0503** là bước gom dữ liệu trước khi hoàn tất một lượt lấy hàng xuất kho. Chương trình tự điền Source Bin, Material, Batch, Quantity và Pick HU vào các ô kiểm tra, sau đó lưu thông tin để danh sách HU và bước xác nhận cuối sử dụng.

Tại màn hình này, **Pick HU được dùng như Destination HU**, tức HU đích nhận hàng. Source HU được người dùng quét hoặc nhập sau khi màn hình đã sẵn sàng.

## 2. Tóm tắt

Chương trình điền các ô kiểm tra, đọc dữ liệu hiện tại và chỉ cập nhật khi màn hình có thay đổi. Destination HU có thể được đưa vào danh sách sớm trước khi Source HU được quét. Khi đã có cả Pick HU và Source HU, chương trình tạo dữ liệu chờ cho bước xác nhận cuối.

Dữ liệu được lưu trong **sessionStorage** — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Outbound 0503 hay không.
2. Chép Source Bin, Material, Batch, Quantity và Pick HU sang các ô kiểm tra.
3. Đọc Source HU, Pick HU, Product, Batch, Quantity và đơn vị tính.
4. So sánh dữ liệu hiện tại với lần xử lý gần nhất.
5. Nếu dữ liệu thay đổi:

   * Lưu các giá trị hiện có.
   * Cập nhật Destination HU vào danh sách hiển thị sớm.
   * Gọi API kiểm tra Pick HU khi chế độ tìm lỗi được bật.
6. Nếu có cả Pick HU và Source HU, tạo dữ liệu chờ cho bước xác nhận cuối.
7. Đặt chế độ danh sách thành `OUTBOUND`.

## 4. Dữ liệu đầu vào / đầu ra

| Loại             | Tên dữ liệu                                                | Ý nghĩa                                                |
| ---------------- | ---------------------------------------------------------- | ------------------------------------------------------ |
| Đầu vào          | `VLPLA_0503`                                               | Source Bin do SAP hiển thị                             |
| Đầu vào          | `MATNR_0503`                                               | Material hoặc mã vật tư                                |
| Đầu vào          | `RFBATCH_0503`                                             | Batch của hàng hóa                                     |
| Đầu vào          | `VSOLA_CHR_0503`                                           | Quantity do SAP hiển thị                               |
| Đầu vào          | `ALTME_0503`                                               | Đơn vị tính của Quantity                               |
| Đầu vào          | `PICKHU_0503`                                              | Pick HU, được dùng như Destination HU                  |
| Đầu vào          | `SRC_HU_0503`                                              | Source HU do người dùng quét                           |
| Đầu ra màn hình  | Các ô `*_VERIF_0503`                                       | Nhận Source Bin, Material, Batch, Quantity và Pick HU  |
| Dữ liệu tạm      | `RF_OUTBOUND_0503_LAST_STATE`                              | Trạng thái gần nhất, dùng để tránh xử lý lặp           |
| Dữ liệu tạm      | `RF_CURRENT_PICK_HU`, `RF_CURRENT_SRC_HU`                  | Destination HU và Source HU hiện tại                   |
| Dữ liệu tạm      | `RF_CURRENT_PRODUCT`, `RF_CURRENT_BATCH`, `RF_CURRENT_QTY` | Thông tin hàng hóa dùng cho các bước sau               |
| Dữ liệu chờ      | `RF_OUTBOUND_0503_PENDING`                                 | Pick HU, Source HU và thông tin hàng chờ xác nhận cuối |
| Danh sách sớm    | `RF_HU_SCANNED_LIST_PICK_UNKNOWN`                          | Lưu Destination HU trước khi có đầy đủ Source HU       |
| Dữ liệu kiểm tra | `RF_OUTBOUND_0503_PICKHU_API_TRACE`                        | Lưu kết quả API khi chế độ tìm lỗi được bật            |

## 5. Các hàm/chức năng chính

| Hàm                                 | Việc nó làm                                                |
| ----------------------------------- | ---------------------------------------------------------- |
| `traceOutbound0503PickHuApi()`      | Gọi API theo Pick HU và lưu kết quả phục vụ tìm lỗi        |
| `fillOutbound0503ConfirmFields()`   | Chép năm thông tin SAP sang các ô kiểm tra                 |
| `handlerOutbound0503.test()`        | Kiểm tra màn hình hiện tại có phải Outbound 0503 hay không |
| `handlerOutbound0503.run()`         | Đọc, lưu và chuẩn bị dữ liệu cho bước xác nhận cuối        |
| `copyField()`                       | Chép một giá trị và kiểm tra lại kết quả                   |
| `setSessionIfChanged()`             | Chỉ ghi dữ liệu khi giá trị mới khác giá trị cũ            |
| `exists(id)`                        | Kiểm tra một ô SAP có xuất hiện hay không                  |
| `getText(id)`                       | Đọc nội dung trong ô                                       |
| `unlockBeforeSet(id)`               | Tạm mở ô trước khi điền                                    |
| `setText(id, value)`                | Điền dữ liệu theo cách thông thường                        |
| `setTextEvenReadonly()`             | Thử điền khi ô đang bị SAP khóa nhẹ                        |
| `addOrUpdateOutboundDestHuToList()` | Thêm hoặc cập nhật Destination HU trong danh sách sớm      |
| `callHuApiAsync()`                  | Gọi API mà không làm đứng màn hình trong lúc chờ           |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.
> **API:** dịch vụ lấy dữ liệu từ hệ thống phía sau; tại 0503, kết quả API chỉ phục vụ tìm lỗi, không thay đổi dữ liệu nghiệp vụ.

#### `traceOutbound0503PickHuApi(pickHu, fieldId)`

* Chỉ được gọi khi chế độ kiểm tra API của màn hình 0503 đang bật và Pick HU có dữ liệu.
* Hàm gọi API theo Pick HU rồi lưu trạng thái phản hồi, thời gian xử lý, Quantity, đơn vị tính và lỗi nếu có.
* Kết quả của từng Pick HU được giữ tạm trong 5 phút để tránh gọi lại liên tục.
* Danh sách kiểm tra chỉ giữ tối đa 50 kết quả gần nhất.
* Hàm không trả dữ liệu về luồng nghiệp vụ và không thay đổi Product, Batch hoặc Quantity trên màn hình.

#### `fillOutbound0503ConfirmFields()`

* Được gọi khi màn hình 0503 đã được nhận diện.
* Hàm chép Source Bin, Material, Batch, Pick HU và Quantity sang các ô kiểm tra tương ứng.
* Mỗi cặp ô chỉ được xử lý khi ô nguồn, ô đích và giá trị nguồn đều tồn tại.
* Nếu ô đích đã đúng giá trị, hàm bỏ qua; nếu lần điền đầu thất bại, chương trình thử cách điền dự phòng.
* Source HU không được điền bởi hàm này mà phải do người dùng quét.
* Hàm trả về `true` khi có ít nhất một ô được điền thành công.

#### `handlerOutbound0503.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra sự xuất hiện của Source HU, Product, Batch hoặc Pick HU.
* Chỉ cần một trong các ô này tồn tại, hàm trả về `true`.
* Kết quả quyết định `handlerOutbound0503.run()` có được gọi hay không.

#### `handlerOutbound0503.run()`

* Được gọi sau khi `test()` xác nhận đúng màn hình.
* Hàm điền các ô kiểm tra, sau đó đọc toàn bộ dữ liệu hiện tại và ghép Quantity với đơn vị tính.
* Trạng thái màn hình được so sánh với lần trước để tránh cập nhật danh sách hoặc gọi API nhiều lần khi dữ liệu không đổi.
* Destination HU được đưa vào danh sách sớm khi có ít nhất Product, Batch hoặc Quantity.
* Khi có cả Pick HU và Source HU, hàm tạo dữ liệu chờ gồm Product, Batch và Quantity hiện tại hoặc giá trị đã lưu trước đó.
* Dữ liệu chờ được bước xác nhận cuối đọc để tạo dòng Outbound đầy đủ.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerOutbound0503.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerOutbound0503.run()` được thực thi.
* `run()` gọi `fillOutbound0503ConfirmFields()` trước khi đọc dữ liệu trên màn hình.
* `fillOutbound0503ConfirmFields()` dùng `copyField()` và các hàm điền dữ liệu để xử lý từng ô độc lập.
* `run()` dùng `setSessionIfChanged()` để hạn chế ghi lại cùng một giá trị.
* Khi trạng thái thay đổi và có Pick HU, `addOrUpdateOutboundDestHuToList()` cập nhật danh sách hiển thị sớm.
* `traceOutbound0503PickHuApi()` chỉ được gọi khi trạng thái thay đổi và chế độ tìm lỗi đang bật.
* Dữ liệu chờ chỉ được tạo khi cả Pick HU và Source HU đã có giá trị.
