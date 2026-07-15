# Inventory 5010

## 1. Mục đích màn hình

Màn hình **Inventory 5010** hỗ trợ người dùng kiểm kê bằng cách hiển thị Quantity và đơn vị tính bên cạnh từng HU đang có trên màn hình. Chương trình lấy thông tin này từ **API** — dịch vụ đọc dữ liệu HU từ hệ thống phía sau — mà không thay đổi dữ liệu kiểm kê trong SAP.

> **HU (Handling Unit):** mã nhận diện của kiện hàng hoặc đơn vị đóng gói.
> **UOM (Unit of Measure):** đơn vị tính, ví dụ `EA`, `BOX` hoặc `PC`.

## 2. Tóm tắt

Sau khi nhận diện màn hình 5010, chương trình chờ SAP hoàn tất việc sắp xếp giao diện rồi tìm các HU đang hiển thị. Mỗi HU được tạm hiển thị `0 DVT`, sau đó cập nhật bằng Quantity/UOM do API trả về. Phần thông tin bổ sung được tự điều chỉnh vị trí và được xóa khi người dùng rời màn hình.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Inventory 5010 hay không.
2. Chờ 800 ms để SAP ổn định vị trí các ô.
3. Tìm các HU đang hiển thị và vị trí tương ứng.
4. Hiển thị tạm `0 DVT` bên cạnh từng HU.
5. Gọi API riêng cho từng HU.
6. Cập nhật Quantity/UOM khi có kết quả hợp lệ.
7. Gom các kết quả API trả về gần nhau để giảm số lần vẽ lại.
8. Thử căn chỉnh lại vị trí sau 80, 250 và 600 ms.
9. Bỏ qua kết quả cũ hoặc xóa phần hiển thị nếu người dùng đã rời màn hình.

## 4. Dữ liệu đầu vào / đầu ra

| Loại             | Tên dữ liệu                           | Ý nghĩa                                       |
| ---------------- | ------------------------------------- | --------------------------------------------- |
| Nhận diện        | `INV_RFHU_5010`                       | Ô HU chính dùng để nhận biết màn hình 5010    |
| Đầu vào          | `HU_PREFIX_5010`                      | Các ô chứa HU trong danh sách kiểm kê         |
| Vị trí           | `HU_STATUS_PREFIX_5010`               | Điểm tham chiếu để đặt Quantity/UOM           |
| Đầu ra           | `quantity`, `uom`                     | Quantity và đơn vị tính hiển thị cạnh từng HU |
| Giá trị chờ      | `0 DVT`                               | Nội dung tạm khi API chưa có kết quả          |
| Dữ liệu kiểm tra | `RF_INV_5010_QTY_TRACE`               | Tối đa 80 bản ghi hỗ trợ tìm lỗi              |
| Vị trí đã lưu    | `RF_INV_5010_QTY_OVERLAY_POS_PDA`     | Vị trí gần nhất trên màn hình hẹp             |
| Vị trí đã lưu    | `RF_INV_5010_QTY_OVERLAY_POS_DESKTOP` | Vị trí gần nhất trên màn hình rộng            |

Phần Quantity/UOM là **overlay**, tức thành phần được đặt thêm lên giao diện nhưng không sửa màn hình SAP gốc.

## 5. Các hàm/chức năng chính

| Hàm                                         | Việc nó làm                                             |
| ------------------------------------------- | ------------------------------------------------------- |
| `isInventory5010Screen()`                   | Kiểm tra người dùng có đang ở màn hình 5010 hay không   |
| `getInventory5010VisibleHus()`              | Tìm các HU đang hiển thị và vị trí của chúng            |
| `renderInventory5010QtyOverlay()`           | Hiển thị Quantity/UOM cạnh từng HU                      |
| `requestInventory5010QtyOverlayRender()`    | Gom nhiều yêu cầu cập nhật thành một lần hiển thị       |
| `scheduleInventory5010QtyOverlayRerender()` | Hẹn các lần căn chỉnh lại vị trí                        |
| `loadInventory5010QtyOverlay()`             | Điều phối việc tìm HU, gọi API và cập nhật kết quả      |
| `scheduleInventory5010QtyOverlayLoad()`     | Chờ SAP ổn định trước khi bắt đầu tải                   |
| `handlerInventory5010QtyOverlay.test()`     | Kiểm tra handler có phù hợp với màn hình hiện tại không |
| `handlerInventory5010QtyOverlay.run()`      | Khởi động luồng hiển thị Quantity/UOM                   |
| `removeOldQtyOverlay()`                     | Xóa các ô Quantity/UOM cũ                               |
| `removeOldInvDebugPanel()`                  | Xóa bảng kiểm tra Inventory cũ                          |
| `traceInventory5010Qty()`                   | Ghi lại quá trình quét HU, gọi API và hiển thị          |
| `callHuApiAsync()`                          | Gọi API mà không làm đứng màn hình trong lúc chờ        |
| `formatQty()`                               | Chuyển Quantity sang dạng dễ đọc                        |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.
> **Render:** tạo hoặc cập nhật phần hiển thị trên màn hình.

#### `isInventory5010Screen()`

* Được gọi trước khi bắt đầu tải dữ liệu và trước mỗi lần cập nhật giao diện.
* Hàm kiểm tra các ô đặc trưng của Inventory 5010.
* Trả về `true` khi tìm thấy ít nhất một dấu hiệu phù hợp.
* Kết quả giúp ngăn dữ liệu của 5010 xuất hiện trên màn hình khác.

#### `getInventory5010VisibleHus()`

* Tìm HU từ các ô SAP và từ nội dung đang hiển thị trên trang.
* Mỗi HU chỉ được thêm một lần, kể cả khi được tìm thấy từ nhiều nguồn.
* Với từng HU, hàm lưu mã HU, ID ô và điểm tham chiếu vị trí.
* Quantity và UOM ban đầu được đặt thành `0` và `DVT`.
* Danh sách kết quả được chuyển cho phần hiển thị và phần gọi API.

#### `renderInventory5010QtyOverlay(rows)`

* Nhận danh sách HU kèm Quantity/UOM và tạo phần hiển thị tương ứng.
* Trước khi vẽ, hàm xóa các ô cũ và kiểm tra người dùng vẫn đang ở màn hình 5010.
* Vị trí được ưu tiên theo ô trạng thái, ô HU hoặc vị trí tốt gần nhất đã lưu.
* Kích thước và khoảng cách được điều chỉnh theo màn hình PDA hoặc Desktop.
* Hàm không hiển thị một dòng nếu chưa xác định được vị trí phù hợp.

#### `requestInventory5010QtyOverlayRender(rows, tag, delayMs, loadSeq)`

* Được gọi khi một hoặc nhiều kết quả API vừa cập nhật danh sách HU.
* Hàm hủy yêu cầu hiển thị trước và chỉ giữ yêu cầu mới nhất.
* Sau khoảng chờ, chương trình kiểm tra lần tải còn hợp lệ và người dùng vẫn ở 5010.
* Nếu hợp lệ, hàm gọi `renderInventory5010QtyOverlay()`.
* Cơ chế này giúp tránh vẽ lại liên tục khi nhiều API trả kết quả gần nhau.

#### `scheduleInventory5010QtyOverlayRerender(rows, tag)`

* Hẹn hiển thị lại sau 80, 250 và 600 ms.
* Mục đích là căn lại Quantity/UOM khi SAP thay đổi vị trí các ô chậm.
* Các lần hẹn cũ được hủy trước khi tạo lịch mới.
* Mỗi lần chạy đều kiểm tra màn hình và số nhận diện của lần tải.
* Nếu người dùng đã rời 5010, phần hiển thị cũ được xóa.

#### `loadInventory5010QtyOverlay()`

* Là hàm chính điều phối quá trình tải Quantity/UOM.
* Hàm tìm các HU, hiển thị `0 DVT` và gọi API riêng cho từng HU.
* Khi API trả kết quả hợp lệ, Quantity được định dạng và UOM được cập nhật vào đúng dòng.
* Nếu API lỗi hoặc không tìm thấy HU, giá trị tạm được giữ nguyên.
* Hàm bỏ qua kết quả nếu một lần tải mới đã bắt đầu hoặc người dùng không còn ở màn hình 5010.
* Trả về `true` khi đã tìm thấy HU và bắt đầu tải dữ liệu.

#### `scheduleInventory5010QtyOverlayLoad()`

* Được gọi khi handler bắt đầu xử lý màn hình.
* Hàm chờ 800 ms để SAP hoàn tất việc tải và sắp xếp giao diện.
* Mỗi lần gọi được gắn một số nhận diện riêng.
* Sau thời gian chờ, chỉ lần tải mới nhất được phép tiếp tục.
* Khi đủ điều kiện, hàm gọi `loadInventory5010QtyOverlay()`.

#### `handlerInventory5010QtyOverlay.test()`

* Được phần điều phối gọi để kiểm tra màn hình hiện tại.
* Hàm chuyển việc nhận diện cho `isInventory5010Screen()`.
* Trả về `true` khi màn hình phù hợp.
* Kết quả quyết định `handlerInventory5010QtyOverlay.run()` có được thực thi hay không.

#### `handlerInventory5010QtyOverlay.run()`

* Được gọi sau khi `test()` xác nhận đúng màn hình.
* Hàm không gọi API ngay mà gọi `scheduleInventory5010QtyOverlayLoad()`.
* Việc chờ trước khi tải giúp giảm nguy cơ tìm sai vị trí HU.
* Các bước quét HU, gọi API và hiển thị được thực hiện sau khoảng chờ.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInventory5010QtyOverlay.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerInventory5010QtyOverlay.run()` được thực thi.
* `run()` gọi `scheduleInventory5010QtyOverlayLoad()` và chờ SAP ổn định.
* Sau thời gian chờ, `loadInventory5010QtyOverlay()` gọi `getInventory5010VisibleHus()`.
* Danh sách HU được chuyển cho `renderInventory5010QtyOverlay()` để hiển thị `0 DVT`.
* `loadInventory5010QtyOverlay()` gọi `callHuApiAsync()` cho từng HU.
* Khi có kết quả, `requestInventory5010QtyOverlayRender()` gom các cập nhật và vẽ lại.
* `scheduleInventory5010QtyOverlayRerender()` tiếp tục căn chỉnh vị trí trong các lần thử ngắn.
* `removeOldQtyOverlay()` được dùng trước khi vẽ lại hoặc khi người dùng rời màn hình.
