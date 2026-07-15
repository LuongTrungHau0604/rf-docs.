# RF_00_Core_UNIT.js — Cách tổ chức tổng thể

## 1. Mục đích tài liệu

`RF_00_Core_UNIT.js` là file xử lý trung tâm của ứng dụng RF chạy trên SAP Screen Personas. File nhận biết màn hình hiện tại, làm việc với các thành phần SAP, gọi dữ liệu bên ngoài và chọn phần xử lý phù hợp.

Tài liệu này mô tả:

* Cách file được khởi tạo và tổ chức.
* Cách đọc, điền và khóa các ô SAP.
* Cách gọi API và quản lý kết quả trả về.
* Cách lưu dữ liệu qua nhiều lần SAP cập nhật màn hình.
* Cách nhận diện và điều phối các màn hình.
* Cách tạo phần hiển thị bổ sung trên giao diện.
* Các quy tắc cần tuân theo khi mở rộng mã nguồn.

Tài liệu đóng vai trò **bản đồ chung**, không lặp lại logic chi tiết của từng màn hình. Nội dung đó được đặt trong các file riêng, ví dụ:

* `screens/inbound/rf-inbound-0302.md`
* `screens/outbound/rf-outbound-0503.md`
* `screens/inventory/rf-inventory-5010.md`
* `screens/inquiry/rf-inquiry-0201.md`

Cách tách này giúp người đọc hiểu kiến trúc chung trước, sau đó chỉ mở tài liệu của màn hình đang cần kiểm tra.

---

## 2. Kiến trúc và trách nhiệm tổng thể

```mermaid
flowchart TD
    EVENT[Sự kiện trên SAP Personas] --> ENTRY[Điểm bắt đầu xử lý]
    ENTRY --> BASE[Dọn dữ liệu cũ và hoàn tất việc còn chờ]
    BASE --> DISPATCHER[Bộ chọn màn hình]
    DISPATCHER --> DETECTOR[Nhận biết màn hình hiện tại]
    DETECTOR --> HANDLER[Bộ xử lý của màn hình]

    HANDLER --> SAP[Đọc và điền dữ liệu SAP]
    HANDLER --> STATE[Dữ liệu tạm và danh sách HU]
    HANDLER --> API[Lấy dữ liệu từ API]
    HANDLER --> UI[Hiển thị thông tin bổ sung]

    API --> ASYNC[Kiểm tra yêu cầu cũ và hẹn chạy lại]
    UI --> ASYNC
```

| Phần                 | Trách nhiệm                                                           |
| -------------------- | --------------------------------------------------------------------- |
| Khởi tạo và cấu hình | Tạo `window.RF_APP`, lưu cấu hình, URL API, tên dữ liệu tạm và ID SAP |
| Làm việc với SAP     | Kiểm tra, đọc, điền, mở khóa, khóa ô và gửi Enter                     |
| API                  | Lấy thông tin HU hoặc tồn kho từ hệ thống phía sau                    |
| Trạng thái           | Giữ HU hiện tại, dữ liệu chờ, bước xử lý và danh sách HU              |
| Dispatcher           | Chọn handler phù hợp với màn hình hiện tại                            |
| Handler              | Thực hiện logic riêng của từng màn hình                               |
| Overlay              | Hiển thị thông tin bổ sung ngoài giao diện SAP gốc                    |
| Dọn dẹp và thử lại   | Xóa dữ liệu cũ, hoàn tất việc còn chờ và chạy lại khi SAP tải chậm    |

Trong file có hai nhóm mã:

* **Phần dùng chung:** được nhiều màn hình sử dụng.
* **Phần riêng của màn hình:** được mô tả trong file tài liệu tương ứng.

---

## 3. Vì sao mã nguồn được đặt trong `window.RF_APP`?

SAP Screen Personas hoạt động theo mô hình mỗi sự kiện gọi một đoạn script riêng. Vì vậy, mã nguồn không được chia thành các module JavaScript hiện đại bằng `import` hoặc `export`.

Toàn bộ biến và hàm được gom vào:

```javascript
window.RF_APP
```

`window.RF_APP` là vùng chứa chung của ứng dụng RF.

Ví dụ:

```javascript
window.RF_APP.exists = function (id) {
    // Kiểm tra một thành phần SAP có tồn tại hay không.
};

window.RF_APP.handlerInbound0302 = {
    name: 'Inbound-0302',

    test: function () {
        // Kiểm tra có đúng màn hình Inbound 0302 hay không.
    },

    run: function () {
        // Chạy phần xử lý của màn hình Inbound 0302.
    }
};
```

Nhờ đó, các sự kiện tải màn hình, SAP refresh, đổi kích thước hoặc bấm nút đều có thể gọi chung những hàm đã được khai báo trong `RF_APP`.

---

## 4. Cấu hình và định nghĩa trung tâm

### 4.1. Trạng thái khởi tạo và cấu hình tìm lỗi

`window.RF_APP.initialized` cho biết file trung tâm đã được khởi tạo hay chưa.

`window.RF_APP.DEBUG` chứa các công tắc ghi thông tin kiểm tra:

| Công tắc                         | Phạm vi theo dõi                  |
| -------------------------------- | --------------------------------- |
| `INBOUND_0601_ALERT`             | Inbound 0601                      |
| `INBOUND_0301_ALERT`             | Các bước Inbound liên quan        |
| `OUTBOUND_LIST_TRACE`            | Cập nhật danh sách HU Outbound    |
| `OUTBOUND_0503_PICKHU_API_TRACE` | API Pick HU tại Outbound 0503     |
| `INV_5010_QTY_TRACE`             | Quantity/UOM tại Inventory 5010   |
| `INQUIRY_0201_TRACE`             | Inquiry 0201                      |
| `INQUIRY_0301_TRACE`             | Inquiry 0301                      |
| `ADHOC_0103_TRACE`               | Adhoc 0103                        |
| `API_TRACE`                      | Các lần gọi API nói chung         |
| `PERF`                           | Thời gian chạy của các phần xử lý |

### 4.2. Địa chỉ API

| Tên biến                 | Mục đích                                       |
| ------------------------ | ---------------------------------------------- |
| `BASE_URL`               | API HU `ZNHAN_WM`, thường tìm theo `BarcodeID` |
| `PHYSICAL_STOCK_API_URL` | API tồn kho `PhysStockBatch`, dùng cho Inquiry |

### 4.3. Tên dữ liệu trong `sessionStorage`

`window.RF_APP.KEYS` tập trung tên dữ liệu cần giữ trong phiên làm việc.

| Tên                         | Nội dung                                                  |
| --------------------------- | --------------------------------------------------------- |
| `PENDING`                   | Dữ liệu đang chờ màn hình tiếp theo sử dụng               |
| `STEP`                      | Bước xử lý hiện tại                                       |
| `CURRENT_HU`                | HU Inbound hiện tại                                       |
| `PACKMAT`                   | Packaging Material                                        |
| `HUTYPE`                    | HU Type                                                   |
| `HU_LIST`                   | Danh sách HU Inbound                                      |
| `CURRENT_PICK_HU`           | Pick HU hoặc Destination HU hiện tại                      |
| `OUTBOUND_HU_LIST_PREFIX`   | Tiền tố danh sách Outbound theo Pick HU                   |
| `OUTBOUND_HU_LIST_DEFAULT`  | Danh sách Outbound khi chưa có Pick HU                    |
| `LIST_MODE`                 | Chế độ `INBOUND` hoặc `OUTBOUND`                          |
| `INBOUND_HU_DATA_PREFIX`    | Tiền tố dữ liệu HU Inbound; hiện chưa được sử dụng đầy đủ |
| `INBOUND_0601_PENDING`      | Dữ liệu chờ hoàn tất sau màn hình 0601                    |
| `OUTBOUND_0503_PENDING`     | Dữ liệu chờ xác nhận sau Outbound 0503                    |
| `OUTBOUND_SCREEN10_DEST_HU` | Destination HU chuyển từ 0301 sang 0430                   |

### 4.4. ID của thành phần SAP

`window.RF_APP.IDS` tập trung ID của các ô, nút và dòng chữ trên SAP.

Các ID được chia theo nhóm:

* Nút Personas.
* Inbound.
* Outbound.
* Inventory.
* Inquiry.
* Adhoc.

Tài liệu chung chỉ mô tả vai trò của `IDS`. ID cụ thể được ghi trong tài liệu của từng màn hình.

---

## 5. Điều gì xảy ra sau mỗi lần SAP cập nhật màn hình?

Điểm bắt đầu chính là:

```javascript
window.RF_APP.runFullAfterRefresh()
```

Trình tự xử lý:

```mermaid
sequenceDiagram
    participant SAP as SAP WebGUI
    participant Entry as runFullAfterRefresh
    participant Base as runBaseAfterRefresh
    participant Dispatcher as Bộ chọn màn hình
    participant Handler as Bộ xử lý màn hình
    participant Retry as Hẹn chạy lại

    SAP->>Entry: Màn hình vừa được cập nhật
    Entry->>Base: Dọn dữ liệu cũ và hoàn tất việc còn chờ
    Base->>Base: Xóa phần hiển thị cũ nếu đã rời màn hình
    Base->>Base: Hoàn tất Inbound 0601 nếu còn dữ liệu chờ
    Base->>Base: Xóa danh sách HU tại màn hình bắt đầu phù hợp
    Entry->>Dispatcher: Tìm màn hình hiện tại
    Dispatcher->>Handler: Chạy test()
    Handler-->>Dispatcher: Đúng màn hình
    Dispatcher->>Handler: Chạy run()
    Entry->>Retry: Hẹn thử lại cho Inquiry 0201 nếu cần
```

`runBaseAfterRefresh()` hiện thực hiện các việc chính:

* Xóa bảng thông tin tìm lỗi của Inventory.
* Xóa Quantity/UOM khi không còn ở Inventory 5010.
* Xóa overlay của Inquiry 0301 sau khi rời màn hình.
* Xóa Pack Material và HU Type của Inbound 0703 sau khi rời màn hình.
* Hoàn tất dữ liệu Inbound 0601 còn chờ.
* Xóa danh sách HU khi quay lại màn hình bắt đầu.
* Đo thời gian chạy khi `DEBUG.PERF` được bật.

Thứ tự này bảo đảm dữ liệu của màn hình cũ được xử lý trước khi handler của màn hình mới chạy.

---

## 6. Cấu trúc của một bộ xử lý màn hình

Một handler thường có dạng:

```javascript
window.RF_APP.someHandler = {
    name: 'Tên-handler',

    test: function () {
        // Trả về true khi đang ở đúng màn hình.
    },

    run: function () {
        // Chạy phần xử lý của màn hình.
    }
};
```

### 6.1. `name`

Tên dùng trong trace, thông báo kiểm tra hoặc lỗi.

### 6.2. `test()`

Dùng để nhận biết màn hình thông qua một hoặc nhiều ID đặc trưng.

`test()` nên:

* Chỉ kiểm tra, không thay đổi dữ liệu.
* Không gọi API.
* Không gửi Enter.
* Trả kết quả nhanh.
* Không nhận diện quá rộng để tránh chạy nhầm.

### 6.3. `run()`

Được gọi sau khi `test()` trả về `true`.

`run()` có thể:

* Đọc hoặc điền dữ liệu SAP.
* Lưu trạng thái tạm.
* Gọi API.
* Tạo overlay.
* Hẹn xử lý lại khi giao diện chưa sẵn sàng.

### 6.4. Thứ tự handler

Dispatcher dừng tại handler đầu tiên có `test()` trả về `true`. Vì vậy, thứ tự trong `SCREEN_HANDLERS_FULL` ảnh hưởng trực tiếp đến kết quả xử lý.

Riêng `handler5100` đang được kiểm tra trước danh sách chính nên Inventory 5100 có mức ưu tiên cao hơn vị trí của nó trong mảng.

---

## 7. Nơi lưu và vòng đời dữ liệu

| Nơi lưu          | Dùng cho                                                 | Ví dụ                                                 |
| ---------------- | -------------------------------------------------------- | ----------------------------------------------------- |
| `window.RF_APP`  | Cấu hình, hàm và trạng thái chỉ cần trong trang hiện tại | Timer, dữ liệu overlay gần nhất, số thứ tự lần render |
| `sessionStorage` | Dữ liệu cần giữ qua nhiều lần SAP refresh                | HU hiện tại, bước xử lý, dữ liệu chờ, danh sách HU    |
| HTML/DOM         | Các overlay hiển thị ngoài giao diện SAP gốc             | Quantity/UOM, Batch theo dòng Product                 |
| Biến cục bộ      | Dữ liệu chỉ cần trong một lần gọi hàm                    | Kết quả trung gian, dữ liệu trong callback            |

Một số trạng thái chỉ tồn tại trong trang hiện tại:

```text
_inquiry0201ExpectedFill
_inquiry0201EnsureTimers
_inquiry0201RetryTimers
_adhoc0103CopyTimers
__INQUIRY_0301_LAST_MAPPED_ROWS
__INQUIRY_0301_LAST_API_DATA
__INQUIRY_0301_LAST_BIN
__INQUIRY_0301_RENDER_SEQ
```

Quy tắc chung:

* Dữ liệu cần qua nhiều lần SAP refresh phải dùng `sessionStorage`.
* Overlay phải được xóa khi người dùng rời màn hình.
* Dữ liệu chờ phải được dọn sau khi đã xử lý.
* Không dùng biến cục bộ cho trạng thái cần giữ lâu hơn một lần chạy.

---

## 8. API và kiểm soát kết quả trả về

### 8.1. API HU

`callHuApiAsync()` gọi API HU theo `BarcodeID`.

Kết quả chung có dạng:

```javascript
{
    ok: false,
    found: false,
    fromCache: false,
    status: '',
    url: '',
    responseText: '',
    data: null,
    error: '',
    durationMs: 0
}
```

| Thuộc tính     | Ý nghĩa                                    |
| -------------- | ------------------------------------------ |
| `ok`           | Yêu cầu thực hiện thành công hay không     |
| `found`        | Có tìm thấy dữ liệu hay không              |
| `fromCache`    | Kết quả có đến từ dữ liệu đã lưu hay không |
| `status`       | Trạng thái API                             |
| `url`          | Địa chỉ đã gọi                             |
| `responseText` | Phản hồi dạng chữ                          |
| `data`         | Dữ liệu đã xử lý                           |
| `error`        | Nội dung lỗi                               |
| `durationMs`   | Thời gian xử lý                            |

### 8.2. API tồn kho

Các hàm Inquiry sử dụng API tồn kho để lấy:

* Product.
* Batch.
* Quantity.
* UOM.

Hai điểm gọi chính hiện nay là:

* `fetchBatchData()`: tra cứu theo Storage Bin.
* `callInquiry0201HuApiAsync()`: tra cứu theo HU.

### 8.3. Kiểm tra kết quả cũ

Trước khi đưa dữ liệu API lên màn hình, cần kiểm tra:

1. Người dùng còn ở đúng màn hình.
2. HU hoặc Bin vẫn giống lúc gửi yêu cầu.
3. Kết quả thuộc lần gọi mới nhất.
4. Dữ liệu trả về hợp lệ và chưa bị hủy.
5. Overlay hoặc dữ liệu cũ đã được thay thế đúng cách.

Các kiểm tra này ngăn kết quả của HU hoặc Bin trước ghi đè lên màn hình hiện tại.

### 8.4. Hẹn xử lý lại

Inventory và Inquiry thường phải chờ SAP hoàn tất việc tạo và sắp xếp các thành phần.

Khi thêm một lần hẹn mới:

* Hủy lịch cũ nếu đã có.
* Kiểm tra lại màn hình trước khi chạy.
* Dùng số thứ tự để bỏ qua lượt xử lý cũ.
* Không cập nhật giao diện sau khi người dùng đã rời màn hình.

---

## 9. Các hàm dùng chung quan trọng

| Nhóm                 | Hàm tiêu biểu                                                                                  | Vai trò                                         |
| -------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Chu kỳ refresh       | `runBaseAfterRefresh()`                                                                        | Dọn dữ liệu và hoàn tất việc còn chờ            |
| Đọc/ghi SAP          | `exists()`, `getText()`, `setText()`, `setTextEvenReadonly()`                                  | Làm việc an toàn với các SAP control            |
| Điều khiển ô         | `unlockBeforeSet()`, `setReadOnly()`, `hardLockField()`                                        | Mở hoặc khóa ô                                  |
| Sao chép và xác nhận | `copyAndHardLockField()`, `focusAndEnter()`                                                    | Điền dữ liệu, khóa ô hoặc gửi Enter             |
| Đọc dữ liệu an toàn  | `readTextIfExists()`, `getFirstRealText()`                                                     | Đọc dữ liệu khi ID có thể chưa xuất hiện        |
| Kiểm tra dữ liệu     | `isCancelValue()`, `isEmptyOrZero()`, `isRealHu()`                                             | Loại bỏ dữ liệu không hợp lệ                    |
| Định dạng            | `formatQty()`, `shortText()`, `getQtyUomFromApiData()`                                         | Chuẩn hóa dữ liệu trước khi hiển thị            |
| Gọi API              | `callHuApiAsync()`, `getInboundApiResultByHu()`                                                | Lấy thông tin HU                                |
| Danh sách Outbound   | `getOutboundHuListKey()`, `addOrUpdateOutboundHuToList()`, `addOrUpdateOutboundDestHuToList()` | Chọn, thêm hoặc cập nhật danh sách theo Pick HU |
| Danh sách Inbound    | `addOrUpdateInboundHuToList()`, `addOrUpdateInboundHuToFinalList()`                            | Lưu HU Inbound                                  |
| Dọn danh sách        | `clearScannedHuLists()`, `clearScannedHuListsIfOnResetScreen()`                                | Xóa dữ liệu HU ở đúng thời điểm                 |
| Kiểm tra danh sách   | `hasScannedHuListData()`, `isListHuResetScreen()`                                              | Xác định có cần dọn dữ liệu hay không           |
| Theo dõi             | `debugAlert()`, `traceOutboundListUpdate()`                                                    | Ghi thông tin hỗ trợ tìm lỗi                    |

Chi tiết các hàm chỉ phục vụ một màn hình được đặt trong tài liệu của màn hình đó.

---

## 10. Danh sách màn hình và tài liệu chi tiết

| Màn hình               | Mô tả                                                                          | File chi tiết                                   |
| ---------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------- |
| Inbound 0302           | Điền Material, Quantity và Batch từ dữ liệu chờ hoặc gọi API dự phòng          | `screens/inbound/rf-inbound-0302.md`            |
| Inbound 0601           | Sao chép HU sang ô kiểm tra và hoàn tất lưu dữ liệu sau khi rời màn hình       | `screens/inbound/rf-inbound-0601.md`            |
| Inbound 0702           | Hiển thị HU hiện tại trên ô Personas và khóa ô                                 | `screens/inbound/rf-inbound-0702.md`            |
| Inbound 0703           | Điền Pack Material, HU Type, gửi Enter và dọn dữ liệu sau khi rời màn hình     | `screens/inbound/rf-inbound-0703.md`            |
| Outbound 0200          | Lưu Pick HU hiện tại và chuyển danh sách sang chế độ Outbound                  | `screens/outbound/rf-outbound-0200.md`          |
| Outbound 0301          | Điền Destination Bin, Pick HU và chuyển Destination HU sang bước tiếp theo     | `screens/outbound/rf-outbound-0301.md`          |
| Outbound 0430          | Điền Destination HU đã lưu vào ô RFHU                                          | `screens/outbound/rf-outbound-0430.md`          |
| Outbound 0502          | Điền Source Bin, Source HU và chuẩn bị Product/Batch                           | `screens/outbound/rf-outbound-0502.md`          |
| Outbound 0503          | Điền các ô kiểm tra, lưu Destination HU và tạo dữ liệu chờ                     | `screens/outbound/rf-outbound-0503.md`          |
| Outbound Final Confirm | Đọc dữ liệu chờ từ 0503 và hoàn tất danh sách Outbound                         | `screens/outbound/rf-outbound-final-confirm.md` |
| Inventory 5010         | Hiển thị Quantity/UOM cạnh các HU bằng overlay                                 | `screens/inventory/rf-inventory-5010.md`        |
| Inventory 5100         | Điền Material, Batch và khóa các ô kiểm tra                                    | `screens/inventory/rf-inventory-5100.md`        |
| Inquiry 0201           | Tra cứu theo HU, điền Quantity/UOM/Batch và hiển thị dữ liệu theo Product      | `screens/inquiry/rf-inquiry-0201.md`            |
| Inquiry 0301           | Tra cứu theo Storage Bin, ghép Batch với Material/Quantity và hiển thị overlay | `screens/inquiry/rf-inquiry-0301.md`            |
| Adhoc 0103             | Sao chép Source HU sang Destination HU và thử lại khi SAP tải chậm             | `screens/adhoc/rf-adhoc-0103.md`                |

---

## 11. Bộ chọn màn hình và các điểm bắt đầu

| Tên                         | Vai trò                                           |
| --------------------------- | ------------------------------------------------- |
| `SCREEN_HANDLERS_GROUP_1`   | Danh sách handler rút gọn từ giai đoạn thử nghiệm |
| `runScreenHandlersGroup1()` | Chạy danh sách rút gọn                            |
| `runGroup1AfterRefresh()`   | Dọn dữ liệu chung rồi chạy danh sách rút gọn      |
| `SCREEN_HANDLERS_FULL`      | Danh sách handler đầy đủ                          |
| `runScreenHandlersFull()`   | Chọn và chạy handler chính                        |
| `runFullAfterRefresh()`     | Điểm bắt đầu sau mỗi lần SAP refresh              |

Thứ tự hiện tại trong `SCREEN_HANDLERS_FULL`:

1. `handlerInbound0601`
2. `handlerInbound0702`
3. `handlerInbound0703`
4. `handlerInbound0302`
5. `handlerOutbound0301`
6. `handlerOutboundScreen10`
7. `handlerOutbound0200`
8. `handlerOutbound0502`
9. `handlerOutbound0503`
10. `handlerOutboundFinalConfirm`
11. `handlerAdhoc0103`
12. `handlerInquiry0301`
13. `handlerInquiry0201`
14. `handlerInventory5010QtyOverlay`
15. `handler5100`

> `runScreenHandlersFull()` kiểm tra `handler5100` riêng trước khi duyệt danh sách trên. Vì vậy, Inventory 5100 được ưu tiên trên thực tế.

---

## 12. Cách chia tài liệu

Cấu trúc đề xuất:

```text
docs/
├── rf-00-core-unit.md
├── shared/
│   ├── rf-api-and-data-contracts.md
│   ├── rf-session-storage.md
│   ├── rf-list-hu.md
│   └── rf-overlay-guidelines.md
└── screens/
    ├── inbound/
    ├── outbound/
    ├── inventory/
    ├── inquiry/
    └── adhoc/
```

| Thư mục                                                     | Nội dung                                                     |
| ----------------------------------------------------------- | ------------------------------------------------------------ |
| `shared/`                                                   | API, dữ liệu tạm, danh sách HU và quy tắc overlay dùng chung |
| `screens/`                                                  | Tài liệu riêng của từng màn hình                             |
| `inbound/`, `outbound/`, `inventory/`, `inquiry/`, `adhoc/` | Nhóm theo nghiệp vụ                                          |

Mẫu viết tài liệu màn hình nên được tách thành file `screens/_template.md`; tài liệu kiến trúc chỉ cần dẫn tới file mẫu này.

---

## 13. Quy tắc khi thêm hoặc sửa màn hình

### 13.1. Khi thêm màn hình mới

1. Thêm các ID cần dùng vào `IDS`.
2. Tạo hàm nhận diện màn hình.
3. Tạo handler gồm `name`, `test()` và `run()`.
4. Đặt các hàm riêng gần handler tương ứng.
5. Thêm handler vào `SCREEN_HANDLERS_FULL`.
6. Xác định thứ tự ưu tiên với các màn hình khác.
7. Bổ sung bước dọn overlay, timer hoặc dữ liệu tạm nếu có.
8. Tạo file tài liệu riêng.
9. Cập nhật bảng màn hình trong tài liệu kiến trúc.

### 13.2. Khi sửa API

* Ghi rõ API và điều kiện tìm kiếm.
* Kiểm tra lỗi, dữ liệu rỗng và trạng thái hủy.
* Đối chiếu lại màn hình, HU hoặc Bin trước khi dùng kết quả.
* Không để yêu cầu cũ ghi đè yêu cầu mới.
* Dọn hoặc thay thế trạng thái API đang chạy.

### 13.3. Khi sửa dữ liệu tạm

* Khai báo tên dùng chung trong `KEYS`.
* Ghi rõ màn hình tạo, đọc và xóa dữ liệu.
* Xóa dữ liệu chờ ngay sau khi dùng xong.
* Không dùng dữ liệu của HU trước cho HU mới.
* Tránh viết trực tiếp cùng một tên khóa ở nhiều nơi.

### 13.4. Khi sửa overlay hoặc timer

* Luôn có hàm xóa overlay cũ.
* Dùng tên nhận diện riêng cho từng màn hình.
* Cập nhật vị trí khi cuộn hoặc đổi kích thước.
* Hủy timer cũ trước khi tạo timer mới.
* Kiểm tra lại màn hình trước mỗi lần chạy.
* Ưu tiên lấy vị trí từ SAP control hoặc DOM thay vì dùng tọa độ cố định.

### 13.5. Kiểm tra sau khi sửa

Kiểm tra cú pháp:

```powershell
node --check RF_00_Core_UNIT.js
```

Lệnh này chỉ phát hiện lỗi cú pháp. Cần kiểm tra thêm:

* Hàm được gọi nhưng chưa được khai báo.
* Handler nhận diện đúng màn hình.
* Không handler nào nhận nhầm màn hình khác.
* Dữ liệu được điền đúng ô.
* Không gửi Enter ngoài ý muốn.
* Dữ liệu chờ được tạo và xóa đúng lúc.
* Kết quả API cũ không xuất hiện trên màn hình mới.
* Overlay không bị tạo lặp và được xóa khi rời màn hình.
* Danh sách HU không giữ dữ liệu của lượt trước.

Hai tên hàm hiện cần chú ý đặc biệt:

```text
getCachedInboundApiData
callHuApi
```

---

## 14. Những điểm còn chưa đồng nhất trong mã nguồn

Các điểm dưới đây được phát hiện khi đối chiếu với mã nguồn hiện tại. Cần xác nhận trước khi viết tài liệu chi tiết cho màn hình liên quan.

### 14.1. `getCachedInboundApiData()` đang được gọi nhưng chưa có phần chạy thực tế

`finalizeInbound0601IfLeft()` gọi:

```javascript
window.RF_APP.getCachedInboundApiData(huValue)
```

Tuy nhiên, phần khai báo của `getCachedInboundApiData()` hiện đang bị đặt trong comment nên không được chạy.

Điều này có thể làm chương trình báo lỗi khi đi vào nhánh xử lý đó.

Cần chọn một trong hai cách:

* Khôi phục `cacheInboundApiData()` và `getCachedInboundApiData()`.
* Hoặc bỏ phần đọc dữ liệu tạm này và luôn dùng `getInboundApiResultByHu()`.

### 14.2. `loadOutbound0502ProductBatchFromApi()` gọi `callHuApi()` nhưng file chỉ có `callHuApiAsync()`

Mã nguồn hiện có đoạn:

```javascript
window.RF_APP.callHuApi(sourceHu, cacheKey)
```

Tuy nhiên, file không có hàm `callHuApi()` đang hoạt động.

Cần:

* Chuyển phần này sang dùng `callHuApiAsync()`.
* Hoặc bổ sung một hàm `callHuApi()` phù hợp.

### 14.3. ID của màn hình Outbound Final Confirm vẫn là giá trị tạm

`OUTBOUND_CONFIRM_DEST_HU` hiện chứa `XXXX`.

Cần thay bằng ID thật để việc nhận biết màn hình ổn định.

### 14.4. Cách lưu dữ liệu tạm của Inbound chưa thống nhất

`INBOUND_HU_DATA_PREFIX` vẫn còn trong `KEYS`, nhưng hai hàm dùng để lưu và đọc dữ liệu này đang bị comment.

Trước khi viết tài liệu chi tiết cho Inbound cần quyết định:

* Tiếp tục dùng cách lưu dữ liệu này.
* Hay bỏ hoàn toàn để tránh hai cách xử lý song song.

### 14.5. Một số phần giải thích trong comment cũ không còn đúng hoàn toàn

File đã được chỉnh sửa qua nhiều giai đoạn. Vì vậy, một số comment trong mã nguồn có thể mô tả cách hoạt động cũ.

Khi viết tài liệu màn hình, nên lấy **đoạn mã đang thực sự được chạy** làm nguồn chính, không chỉ dựa vào comment.

---

## 15. Tóm tắt

`RF_00_Core_UNIT.js` là file điều phối chính của ứng dụng RF.

File kết nối năm phần:

1. Sự kiện từ SAP Screen Personas.
2. Các ô và nút trên màn hình SAP.
3. API dùng để lấy dữ liệu.
4. Bộ nhớ tạm `sessionStorage`.
5. Phần HTML hiển thị thêm trên màn hình.

Tài liệu này nên được duy trì như:

* Bản mô tả cách hệ thống được tổ chức.
* Danh sách các phần dùng chung quan trọng.
* Bản đồ dẫn tới tài liệu chi tiết của từng màn hình.

Mỗi khi mã nguồn thay đổi, cần đồng thời:

* Cập nhật bảng màn hình trong tài liệu này.
* Cập nhật tài liệu của màn hình bị ảnh hưởng.
* Cập nhật tên dữ liệu tạm hoặc hợp đồng API nếu có thay đổi.
* Kiểm tra lại thứ tự ưu tiên của các handler.
* Ghi rõ những phần chưa hoàn tất hoặc vẫn đang dùng giá trị tạm.

---

## Phụ lục A. Thuật ngữ đặc thù

| Thuật ngữ        | Cách hiểu                                                   |
| ---------------- | ----------------------------------------------------------- |
| Core             | File trung tâm chứa phần điều phối và xử lý dùng chung      |
| Namespace        | Vùng chứa chung để gom biến và hàm của ứng dụng             |
| SAP control      | Thành phần trên màn hình SAP như ô nhập, nút hoặc dòng chữ  |
| Handler          | Bộ xử lý dành cho một màn hình                              |
| Dispatcher       | Phần chọn handler cần chạy                                  |
| Overlay          | Lớp thông tin được hiển thị thêm trên giao diện SAP         |
| `sessionStorage` | Bộ nhớ tạm còn tồn tại trong phiên làm việc của trình duyệt |
| DOM              | Cấu trúc HTML mà trình duyệt đang hiển thị                  |
