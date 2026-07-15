# Inbound 0302

## 1. Mục đích màn hình

Màn hình **Inbound 0302** hỗ trợ xác nhận thông tin hàng hóa của một HU trong quá trình nhập kho. Chương trình điền Material, Quantity và Batch theo từng bước SAP yêu cầu, sau đó gửi Enter để tiếp tục quy trình.

> **HU (Handling Unit):** mã nhận diện của kiện hàng hoặc đơn vị đóng gói.
> **API:** dịch vụ lấy thông tin HU từ hệ thống phía sau.

## 2. Tóm tắt

Màn hình có thể dùng dữ liệu đã chuẩn bị từ bước trước hoặc tự gọi API khi người dùng đi thẳng vào 0302. Chương trình xác định bước hiện tại để điền Material trước, sau đó điền Quantity và Batch. Dữ liệu HU hợp lệ cũng được lưu vào danh sách nhập kho để các màn hình khác sử dụng.

## 3. Luồng xử lý chính

```mermaid
flowchart TD
    START[Màn hình 0302 xuất hiện] --> CHECK{Có ô HU?}
    CHECK -- Không --> STOP[Bỏ qua xử lý]
    CHECK -- Có --> READ[Đọc HU và bước đang chờ]

    READ --> MAT_STEP{Bước điền Material?}
    MAT_STEP -- Có --> MAT[Điền Material từ dữ liệu chờ]
    MAT --> SET_QTY[Chuyển sang bước điền Quantity]
    SET_QTY --> ENTER_MAT[Gửi Enter tại ô Material]

    MAT_STEP -- Không --> QTY_STEP{Bước điền Quantity?}
    QTY_STEP -- Có --> QTY[Điền Quantity và Batch]
    QTY --> ENTER_QTY[Gửi Enter tại ô Quantity]

    QTY_STEP -- Không --> HAS_HU{HU có dữ liệu?}
    HAS_HU -- Không --> END[Kết thúc]
    HAS_HU -- Có --> API[Gọi API lấy dữ liệu HU]
    API --> VALID{HU hợp lệ?}
    VALID -- Không --> ALERT[Hiển thị thông báo]
    VALID -- Có --> SAVE[Lưu HU và dữ liệu chờ]
    SAVE --> MAT_EMPTY{Material đang trống?}
    MAT_EMPTY -- Có --> FILL_MAT[Điền Material và chờ bước Quantity]
    MAT_EMPTY -- Không --> FILL_QTY[Điền Quantity và Batch ngay]
```

## 4. Dữ liệu đầu vào / đầu ra

| Loại           | Tên dữ liệu         | Ý nghĩa                                                  |
| -------------- | ------------------- | -------------------------------------------------------- |
| Đầu vào        | `HU_0302`           | HU đang được xử lý; đồng thời dùng để nhận diện màn hình |
| Đầu vào/đầu ra | `MAT_0302`          | Material cần xác nhận                                    |
| Đầu vào/đầu ra | `QTY_0302`          | Quantity cần xác nhận                                    |
| Đầu vào/đầu ra | `BATCH_0302`        | Batch, nếu màn hình có sử dụng                           |
| Dữ liệu tạm    | `PENDING`           | Material, Quantity và Batch đang chờ được điền           |
| Dữ liệu tạm    | `STEP`              | Bước tiếp theo: điền Material hoặc Quantity              |
| Dữ liệu tạm    | `CURRENT_HU`        | HU hiện tại                                              |
| Dữ liệu tạm    | `PACKMAT`, `HUTYPE` | Vật liệu đóng gói và loại HU lấy từ API                  |
| Đầu ra         | `HU_LIST`           | Danh sách HU đã xử lý trong luồng Inbound                |

Các dữ liệu tạm được lưu trong **sessionStorage** — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại. `PENDING` được lưu dưới dạng **JSON**, tức chuỗi chữ có cấu trúc để chứa nhiều giá trị liên quan.

## 5. Các hàm/chức năng chính

| Hàm                                | Việc nó làm                                               |
| ---------------------------------- | --------------------------------------------------------- |
| `getInboundApiResultByHuNoCache()` | Gọi API để lấy dữ liệu HU mới nhất                        |
| `handlerInbound0302.test()`        | Kiểm tra màn hình hiện tại có phải Inbound 0302 hay không |
| `handlerInbound0302.run()`         | Chọn nhánh xử lý theo bước đang chờ hoặc gọi API          |
| `_fillMaterialFromPending()`       | Điền Material từ dữ liệu chờ                              |
| `_fillQtyBatchFromPending()`       | Điền Quantity và Batch từ dữ liệu chờ                     |
| `_fallbackCallApi()`               | Lấy dữ liệu mới khi chưa có dữ liệu chờ                   |
| `exists(id)`                       | Kiểm tra một ô SAP có xuất hiện hay không                 |
| `getText(id)`                      | Đọc nội dung trong ô                                      |
| `setText(id, value)`               | Điền nội dung vào ô                                       |
| `focusAndEnter(id)`                | Đặt con trỏ vào ô và gửi Enter                            |
| `callHuApiAsync()`                 | Gọi API mà không làm đứng màn hình trong lúc chờ          |
| `isCancelValue()`                  | Kiểm tra HU có bị đánh dấu hủy hay không                  |
| `getQtyUomFromApiData()`           | Lấy Quantity và đơn vị tính từ dữ liệu API                |
| `addOrUpdateInboundHuToList()`     | Thêm hoặc cập nhật HU trong danh sách nhập kho            |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.

#### `getInboundApiResultByHuNoCache(huValue, onDone)`

* Nhận mã HU và phần xử lý cần chạy sau khi API trả kết quả.
* Mỗi lần gọi đều lấy dữ liệu mới, không dùng lại kết quả đã lưu trước đó.
* Hàm chuyển yêu cầu cho `callHuApiAsync()` và trả kết quả qua `onDone`.
* Kết quả gồm trạng thái yêu cầu, thông tin HU, lỗi nếu có và dấu hiệu cho biết dữ liệu không lấy từ bộ nhớ tạm.
* Hàm này được `_fallbackCallApi()` sử dụng khi màn hình chưa có dữ liệu chờ.

#### `handlerInbound0302.test()`

* Được phần điều phối gọi trước khi xử lý màn hình.
* Hàm kiểm tra sự xuất hiện của ô HU.
* Nếu ô tồn tại, hàm trả về `true`; nếu không, trả về `false`.
* Kết quả quyết định `handlerInbound0302.run()` có được thực thi hay không.

#### `handlerInbound0302.run(onComplete)`

* Là hàm chính quyết định màn hình đang cần điền Material, điền Quantity hoặc gọi API.
* Trước tiên, hàm đặt chế độ danh sách thành `INBOUND`, sau đó đọc HU và bước đang chờ.
* Nếu bước là `FILL_MAT_FROM_0301`, hàm gọi `_fillMaterialFromPending()`.
* Nếu bước là `FILL_QTY`, hàm gọi `_fillQtyBatchFromPending()`.
* Nếu không có bước chờ nhưng HU có dữ liệu, hàm gọi `_fallbackCallApi()`.
* Kết quả được trả qua `onComplete`: `true` khi đã xử lý một bước, `false` khi không thể tiếp tục.

#### `handlerInbound0302._fillMaterialFromPending(huValue0302)`

* Được gọi khi `STEP` yêu cầu điền Material từ dữ liệu đã chuẩn bị trước.
* Hàm đọc `PENDING`, lấy Material và điền vào ô tương ứng.
* Sau khi điền, bước tiếp theo được đổi thành `FILL_QTY`.
* Chương trình đặt con trỏ vào ô Material và gửi Enter để SAP chuyển sang bước Quantity.
* Nếu dữ liệu chờ bị thiếu hoặc không đọc được, bước hiện tại được dọn và người dùng nhận thông báo.

#### `handlerInbound0302._fillQtyBatchFromPending(huValue0302)`

* Được gọi khi SAP đã chuyển sang bước xác nhận Quantity.
* Hàm đọc Quantity và Batch từ `PENDING`.
* `STEP` và `PENDING` được xóa trước khi gửi Enter để tránh xử lý lặp lại sau khi SAP tải lại màn hình.
* Quantity luôn được điền khi có dữ liệu; Batch chỉ được điền khi ô Batch tồn tại.
* Sau cùng, chương trình gửi Enter tại ô Quantity để tiếp tục quy trình.

#### `handlerInbound0302._fallbackCallApi(huValue0302, onComplete)`

* Được gọi khi người dùng vào thẳng màn hình 0302 và chưa có dữ liệu chờ.
* Hàm lấy Material, Batch, Quantity, đơn vị tính, vật liệu đóng gói và loại HU từ API.
* Kết quả chỉ được sử dụng khi yêu cầu thành công, tìm thấy HU và HU chưa bị hủy.
* HU được thêm hoặc cập nhật trong danh sách nhập kho; thông tin cần thiết được lưu vào `PENDING`.
* Nếu ô Material đang trống, hàm điền Material trước và đặt bước tiếp theo là `FILL_QTY`.
* Nếu Material đã có, hàm điền thẳng Quantity và Batch rồi gửi Enter.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInbound0302.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerInbound0302.run()` được thực thi.
* `run()` đọc `STEP` để chọn `_fillMaterialFromPending()` hoặc `_fillQtyBatchFromPending()`.
* Nếu không có bước chờ và HU có dữ liệu, `run()` gọi `_fallbackCallApi()`.
* `_fallbackCallApi()` gọi `getInboundApiResultByHuNoCache()` để lấy dữ liệu mới.
* Kết quả API hợp lệ được lưu vào danh sách HU và `PENDING`.
* Material được điền trước nếu ô đang trống; Quantity và Batch được xử lý ở lần chạy kế tiếp.
* `focusAndEnter()` được gọi sau mỗi bước điền để SAP chuyển sang trạng thái tiếp theo.
