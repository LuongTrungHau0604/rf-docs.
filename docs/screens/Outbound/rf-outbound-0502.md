# Outbound 0502

## 1. Mục đích màn hình

Màn hình **Outbound 0502** nằm trong luồng lấy hàng xuất kho. Chương trình tự chép **Source Bin** và **Source HU** sang các ô kiểm tra, đồng thời chuẩn bị Product và Batch để các màn hình sau sử dụng.

> **Source Bin:** vị trí kho lấy hàng.
> **Source HU:** HU nguồn đang chứa hàng.
> **HU (Handling Unit):** mã nhận diện của kiện hàng hoặc đơn vị đóng gói.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 0502, chương trình điền Source Bin và Source HU vào các ô xác nhận. Sau đó, Source HU được dùng để gọi **API** — dịch vụ lấy dữ liệu từ hệ thống phía sau — nhằm tìm Product và Batch. Kết quả hợp lệ được lưu trong **sessionStorage**, tức bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Outbound 0502 hay không.
2. Chép Source Bin sang ô kiểm tra Source Bin.
3. Chép Source HU sang ô kiểm tra Source HU.
4. Đọc Source HU từ màn hình.
5. Nếu Source HU trống hoặc không có ô tương ứng, kết thúc phần lấy dữ liệu.
6. Gọi API theo Source HU.
7. Kiểm tra kết quả:

   * Yêu cầu thành công.
   * Tìm thấy HU.
   * HU không bị đánh dấu hủy.
8. Lưu Source HU, Product và Batch để các bước Outbound tiếp theo sử dụng.

## 4. Dữ liệu đầu vào / đầu ra

| Loại            | Tên dữ liệu                      | Ý nghĩa                                  |
| --------------- | -------------------------------- | ---------------------------------------- |
| Đầu vào         | `VLPLA_0502`                     | Source Bin do SAP hiển thị               |
| Đầu vào         | `VLENR_0502`                     | Source HU do SAP hiển thị                |
| Đầu ra màn hình | `VLPLA_VERIF_0502`               | Ô kiểm tra Source Bin                    |
| Đầu ra màn hình | `VLENR_VERIF_0502`               | Ô kiểm tra Source HU                     |
| Dữ liệu tạm     | `RF_CURRENT_SRC_HU`              | Source HU hiện tại                       |
| Dữ liệu tạm     | `RF_CURRENT_PRODUCT`             | Product lấy từ API                       |
| Dữ liệu tạm     | `RF_CURRENT_BATCH`               | Batch lấy từ API                         |
| Dữ liệu hỗ trợ  | `RF_OUTBOUND_API_BY_SRC_HU_<HU>` | Tên dữ liệu được tạo theo từng Source HU |

## 5. Các hàm/chức năng chính

| Hàm                                     | Việc nó làm                                                |
| --------------------------------------- | ---------------------------------------------------------- |
| `fillOutbound0502ConfirmFields()`       | Chép Source Bin và Source HU sang các ô kiểm tra           |
| `loadOutbound0502ProductBatchFromApi()` | Đọc Source HU, gọi API và lưu Product/Batch                |
| `handlerOutbound0502.test()`            | Kiểm tra màn hình hiện tại có phải Outbound 0502 hay không |
| `handlerOutbound0502.run()`             | Điều phối việc điền ô và lấy dữ liệu API                   |
| `copyField()`                           | Kiểm tra ô nguồn, ô đích và chép một giá trị               |
| `exists(id)`                            | Kiểm tra một ô SAP có xuất hiện hay không                  |
| `getText(id)`                           | Đọc nội dung trong một ô                                   |
| `unlockBeforeSet(id)`                   | Tạm mở ô trước khi điền                                    |
| `setText(id, value)`                    | Điền giá trị vào ô                                         |
| `isCancelValue(value)`                  | Kiểm tra HU có bị đánh dấu hủy hay không                   |
| `callHuApiAsync()`                      | Gọi API và nhận kết quả sau khi hệ thống phản hồi          |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.

#### `fillOutbound0502ConfirmFields()`

* Được gọi khi màn hình 0502 đã được nhận diện.
* Hàm xử lý riêng hai cặp ô: Source Bin và Source HU.
* Trước khi chép, chương trình kiểm tra ô nguồn, ô đích và giá trị nguồn có sẵn hay không.
* Hai cặp ô hoạt động độc lập; một cặp bị thiếu không ngăn cặp còn lại được điền.
* Hàm trả về `true` nếu có ít nhất một cặp ô được xử lý thành công.

#### `loadOutbound0502ProductBatchFromApi()`

* Được gọi sau khi phần điền các ô kiểm tra hoàn tất.
* Hàm đọc Source HU và dùng giá trị này để tìm Product, Batch và trạng thái hủy của HU.
* Nếu không tìm thấy HU, API lỗi hoặc HU đã bị hủy, hàm trả về `false`.
* Khi dữ liệu hợp lệ, Source HU, Product và Batch được lưu để màn hình 0503 có thể dùng lại.
* Trong mã hiện tại, hàm đang gọi `callHuApi()`, nhưng phần core chỉ khai báo `callHuApiAsync()`. Vì vậy, chức năng lấy Product và Batch chỉ hoạt động đầy đủ sau khi hai phần này được thống nhất.

#### `handlerOutbound0502.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra bốn ô đặc trưng gồm Source Bin, Source HU và hai ô kiểm tra tương ứng.
* Chỉ cần một trong các ô xuất hiện, hàm trả về `true`.
* Kết quả này quyết định `handlerOutbound0502.run()` có được gọi hay không.

#### `handlerOutbound0502.run()`

* Được gọi khi `test()` xác nhận đúng màn hình.
* Trước tiên, hàm gọi `fillOutbound0502ConfirmFields()` để điền Source Bin và Source HU.
* Sau đó, hàm gọi `loadOutbound0502ProductBatchFromApi()` để bắt đầu lấy Product và Batch.
* Hai phần được gọi theo thứ tự nhưng kết quả trả về không được sử dụng tiếp.
* Nếu phần API phát sinh lỗi, phần sao chép trước đó vẫn có thể đã hoàn tất.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerOutbound0502.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerOutbound0502.run()` được thực thi.
* `run()` gọi `fillOutbound0502ConfirmFields()` trước.
* Bên trong hàm điền, `copyField()` sử dụng `exists()`, `getText()`, `unlockBeforeSet()` và `setText()`.
* Sau khi điền, `run()` gọi `loadOutbound0502ProductBatchFromApi()`.
* Hàm tải dữ liệu đọc Source HU, kiểm tra kết quả API bằng `isCancelValue()` và chỉ lưu dữ liệu khi HU hợp lệ.
* `callHuApiAsync()` là hàm API đang có trong core và cần được dùng thống nhất với phần tải Product/Batch.
