# Inquiry 0301

## 1. Mục đích màn hình

Màn hình **Inquiry 0301** hỗ trợ tra cứu tồn kho theo Storage Bin. Chương trình đọc các dòng Material và Quantity đang hiển thị, gọi **API** — dịch vụ lấy dữ liệu từ hệ thống phía sau — rồi ghép Batch phù hợp với từng dòng.

Batch được hiển thị bằng **overlay**, tức phần thông tin bổ sung đặt trên giao diện mà không thay đổi dữ liệu SAP gốc.

## 2. Tóm tắt

Khi nhận diện đúng màn hình, chương trình đọc Bin hiện tại và các dòng Material đang nhìn thấy. Dữ liệu API theo Bin được chuẩn hóa, đối chiếu với Product và Quantity trên SAP, sau đó Batch tương ứng được hiển thị cạnh từng dòng. Phần hiển thị được kiểm tra và căn chỉnh lại khi SAP thay đổi bố cục, người dùng cuộn trang hoặc thay đổi kích thước cửa sổ.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Inquiry 0301 hay không.
2. Đọc Storage Bin hiện tại.
3. Tìm các dòng Material và Quantity đang nhìn thấy trên SAP.
4. Đánh số thứ tự khi cùng một Product xuất hiện nhiều lần.
5. Gọi API tồn kho theo Bin.
6. Chuẩn hóa Product và Quantity từ hai nguồn.
7. Ghép từng dòng SAP với bản ghi API tương ứng để xác định Batch.
8. Chờ vị trí màn hình ổn định rồi hiển thị Batch cạnh từng dòng.
9. Kiểm tra lại vị trí sau khi hiển thị.
10. Căn chỉnh lại khi giao diện thay đổi; xóa overlay khi người dùng rời màn hình.

## 4. Dữ liệu đầu vào / đầu ra

| Loại           | Dữ liệu                       | Ý nghĩa                                  |
| -------------- | ----------------------------- | ---------------------------------------- |
| Đầu vào        | Storage Bin hiện tại          | Vị trí kho được dùng để tra cứu API      |
| Đầu vào SAP    | Material/Product              | Sản phẩm trên từng dòng đang hiển thị    |
| Đầu vào SAP    | Quantity                      | Số lượng dùng để phân biệt và ghép dòng  |
| Dữ liệu API    | Product                       | Giá trị đối chiếu với Material trên SAP  |
| Dữ liệu API    | Quantity                      | Giá trị hỗ trợ chọn đúng bản ghi         |
| Dữ liệu API    | Batch                         | Thông tin cần hiển thị cho từng dòng     |
| Dữ liệu vị trí | Vị trí và kích thước dòng SAP | Dùng để đặt overlay đúng chỗ             |
| Đầu ra         | Batch theo từng dòng Material | Thông tin bổ sung hiển thị trên màn hình |
| Dữ liệu tạm    | Kết quả ghép gần nhất         | Dùng để hiển thị lại khi vị trí thay đổi |

> ⚠️ Cần xác minh lại với source code / BA: cấu trúc chính xác của kết quả API, trường dùng làm khóa ghép, cách xử lý khi một Product có nhiều Batch và nội dung hiển thị khi không tìm thấy bản ghi phù hợp.

## 5. Các hàm/chức năng chính

| Hàm                                                           | Việc nó làm                                           |
| ------------------------------------------------------------- | ----------------------------------------------------- |
| `traceInquiry0301(tag, data)`                                 | Ghi lại quá trình xử lý Inquiry 0301                  |
| `getSapControlId(control)`                                    | Lấy ID của thành phần SAP từ các thuộc tính có thể có |
| `getSapChildren(control)`                                     | Lấy các thành phần con bên trong một thành phần SAP   |
| `findSapControlBySuffix(suffix)`                              | Tìm thành phần SAP bằng phần cuối của ID              |
| `getControlTextValue(control)`                                | Đọc nội dung của thành phần SAP                       |
| `getControlMetric(control, names, fallbackValue)`             | Đọc vị trí hoặc kích thước, có giá trị dự phòng       |
| `getDomRectForSapControl(control)`                            | Lấy vị trí thực tế của thành phần trên trang          |
| `getControlPosition(control)`                                 | Chuẩn hóa thông tin vị trí của thành phần             |
| `findInquiry0301Control(exactId, suffix, traceTag)`           | Tìm thành phần 0301 bằng ID đầy đủ hoặc phần cuối ID  |
| `assignInquiry0301RowOccurrences(rows)`                       | Đánh số các lần cùng một Product xuất hiện            |
| `getInquiry0301DomMaterialRows()`                             | Lấy các dòng Material từ giao diện HTML               |
| `addInquiry0301SessionMaterialRow(...)`                       | Thêm một dòng Material đọc được vào danh sách xử lý   |
| `getCurrentBin(wnd)`                                          | Đọc Storage Bin hiện tại                              |
| `getVisibleMaterialRows(wnd)`                                 | Lấy các dòng Material và Quantity đang nhìn thấy      |
| `fetchBatchData(bin, onDone)`                                 | Gọi API tồn kho theo Bin                              |
| `normalizeProductForMatch(value)`                             | Chuẩn hóa Product trước khi so sánh                   |
| `normalizeQtyForMatch(value)`                                 | Chuẩn hóa Quantity trước khi so sánh                  |
| `isInquiry0301QtyEquivalent(uiQty, apiQty)`                   | Kiểm tra hai giá trị Quantity có tương đương không    |
| `mapMaterialToBatch(rows, apiData)`                           | Ghép các dòng SAP với Batch từ API                    |
| `cleanupInquiry0301BatchOverlay()`                            | Xóa phần Batch đã hiển thị trước đó                   |
| `isInquiry0301Screen()`                                       | Kiểm tra màn hình hiện tại có phải Inquiry 0301 không |
| `cleanupInquiry0301OverlayIfLeft()`                           | Xóa overlay khi người dùng rời màn hình               |
| `getInquiry0301VisibleRectForNode(node, expectedText)`        | Tìm vùng thực sự đang nhìn thấy của phần tử HTML      |
| `findInquiry0301DomNodeById(exactId, suffix)`                 | Tìm phần tử HTML theo ID đầy đủ hoặc phần cuối ID     |
| `getInquiry0301TextAnchor(text, occurrenceIndex, modePrefix)` | Tìm vị trí theo nội dung và lần xuất hiện             |
| `getInquiry0301OverlayAnchor(row)`                            | Chọn vị trí phù hợp để hiển thị Batch                 |
| `renderOverlay(mappedRows)`                                   | Hiển thị Batch cho các dòng đã ghép                   |
| `scheduleInquiry0301PostRenderCheck()`                        | Kiểm tra lại vị trí sau khi hiển thị                  |
| `scheduleInquiry0301StableRender(mappedRows, reason)`         | Chờ bố cục ổn định rồi mới hiển thị                   |
| `scheduleInquiry0301OverlayRerender(reason)`                  | Hiển thị lại bằng dữ liệu gần nhất                    |
| `bindInquiry0301OverlayResponsiveEvents()`                    | Cập nhật vị trí khi cuộn hoặc đổi kích thước màn hình |
| `handlerInquiry0301.test()`                                   | Kiểm tra màn hình Inquiry 0301                        |
| `handlerInquiry0301.run()`                                    | Đọc Bin, gọi API, ghép Batch và hiển thị kết quả      |

> **DOM (Document Object Model):** cấu trúc HTML đang được trình duyệt hiển thị.
> **Handler:** nhóm hàm chịu trách nhiệm nhận diện và xử lý một màn hình cụ thể.

#### `getInquiry0301DomMaterialRows()`

* Quét DOM để tìm các dòng Material đang thực sự xuất hiện trên giao diện.
* Hàm dự kiến đọc nội dung Product, Quantity và thông tin vị trí của từng dòng.
* Các dòng hợp lệ được đưa vào danh sách chung thông qua `addInquiry0301SessionMaterialRow(...)`.
* Kết quả này bổ sung cho việc đọc trực tiếp từ thành phần SAP khi ID không đầy đủ hoặc khó truy cập.
* Danh sách thu được được dùng trong bước đối chiếu với dữ liệu API.

#### `getCurrentBin(wnd)`

* Đọc Storage Bin đang được hiển thị trên màn hình 0301.
* Tham số `wnd` nhiều khả năng đại diện cho vùng hoặc cửa sổ SAP cần tìm dữ liệu.
* Kết quả Bin được chuyển cho `fetchBatchData()` để thực hiện tra cứu.
* Nếu không đọc được Bin, luồng gọi API không có đủ thông tin để tiếp tục.

> ⚠️ Cần xác minh lại với source code / BA: hàm trả chuỗi rỗng, `null` hay một trạng thái riêng khi không tìm thấy Bin.

#### `getVisibleMaterialRows(wnd)`

* Lấy danh sách Material và Quantity đang nhìn thấy trên màn hình.
* Hàm có thể kết hợp dữ liệu đọc từ thành phần SAP với dữ liệu tìm được trong DOM.
* Các Product trùng nhau được đánh số thứ tự để phân biệt từng lần xuất hiện.
* Mỗi dòng dự kiến chứa nội dung cần ghép và thông tin vị trí để đặt Batch.
* Kết quả được chuyển cho `mapMaterialToBatch()` sau khi API trả dữ liệu.

#### `fetchBatchData(bin, onDone)`

* Nhận Storage Bin và gọi API tồn kho theo vị trí đó.
* Kết quả được trả về qua `onDone` sau khi yêu cầu hoàn tất.
* Hàm không trực tiếp hiển thị dữ liệu mà chỉ cung cấp nguồn thông tin Batch.
* Kết quả API tiếp tục được chuyển sang bước chuẩn hóa và ghép dòng.
* Nếu Bin thay đổi trong lúc chờ, phần gọi cần bảo đảm không sử dụng kết quả của yêu cầu cũ.

#### `mapMaterialToBatch(rows, apiData)`

* Nhận các dòng đang hiển thị trên SAP và dữ liệu tồn kho từ API.
* Product được chuẩn hóa bằng `normalizeProductForMatch()` trước khi đối chiếu.
* Quantity được chuẩn hóa và kiểm tra tương đương để phân biệt các dòng Product giống nhau.
* Hàm trả về danh sách đã gắn Batch phù hợp cho từng dòng.
* Kết quả này là đầu vào trực tiếp của phần hiển thị overlay.

> ⚠️ Cần xác minh lại với source code / BA: thứ tự ưu tiên khi nhiều bản ghi API cùng khớp Product và Quantity, cũng như cách xử lý Batch trống.

#### `cleanupInquiry0301BatchOverlay()`

* Xóa các phần Batch đã được tạo từ lần hiển thị trước.
* Hàm được gọi trước khi vẽ dữ liệu mới để tránh các lớp thông tin chồng lên nhau.
* Việc dọn cũng cần thực hiện khi không còn dòng phù hợp hoặc dữ liệu hiện tại đã thay đổi.
* Hàm chỉ tác động đến phần giao diện bổ sung, không thay đổi dữ liệu SAP.

#### `isInquiry0301Screen()`

* Kiểm tra các dấu hiệu đặc trưng để xác định màn hình Inquiry 0301.
* Hàm có thể sử dụng ID đầy đủ hoặc phần cuối ID để phù hợp với cấu trúc SAP thay đổi.
* Trả về `true` khi màn hình phù hợp và `false` khi không phù hợp.
* Kết quả được dùng trước khi gọi API, hiển thị và căn chỉnh overlay.

> ⚠️ Cần xác minh lại với source code / BA: thành phần cụ thể nào được dùng làm dấu hiệu nhận diện chính.

#### `cleanupInquiry0301OverlayIfLeft()`

* Kiểm tra người dùng còn ở Inquiry 0301 hay đã chuyển sang màn hình khác.
* Khi đã rời màn hình, hàm gọi phần dọn overlay để xóa Batch cũ.
* Việc này ngăn thông tin của 0301 xuất hiện sai trên màn hình kế tiếp.
* Hàm có thể được gọi sau mỗi lần SAP cập nhật giao diện.

#### `renderOverlay(mappedRows)`

* Nhận danh sách các dòng đã được ghép Batch và tạo phần hiển thị tương ứng.
* Trước khi hiển thị, hàm chọn vị trí phù hợp cho từng dòng bằng `getInquiry0301OverlayAnchor()`.
* Khi không tìm được vị trí chắc chắn, dòng đó có thể được bỏ qua và chờ lần hiển thị lại.
* Batch được đặt cạnh đúng lần xuất hiện của Product trên màn hình.
* Kết quả hiển thị được kiểm tra lại bởi `scheduleInquiry0301PostRenderCheck()`.

#### `scheduleInquiry0301PostRenderCheck()`

* Hẹn một lần kiểm tra sau khi overlay đã được tạo.
* Hàm xác nhận vị trí hiển thị vẫn phù hợp sau khi SAP tiếp tục sắp xếp bố cục.
* Nếu vị trí bị thay đổi, chương trình có thể yêu cầu hiển thị lại từ dữ liệu gần nhất.
* Việc kiểm tra này không cần gọi API lại.

> ⚠️ Cần xác minh lại với source code / BA: điều kiện xác định overlay đã lệch và thời gian chờ trước khi kiểm tra.

#### `scheduleInquiry0301StableRender(mappedRows, reason)`

* Nhận danh sách đã ghép và hẹn hiển thị sau khi giao diện ổn định hơn.
* Tham số `reason` dùng để ghi nhận nguyên nhân tạo lần hiển thị.
* Trước khi vẽ, hàm cần kiểm tra người dùng vẫn ở 0301 và dữ liệu vẫn thuộc Bin hiện tại.
* Khi đủ điều kiện, hàm gọi `renderOverlay(mappedRows)`.
* Cơ chế này giúp giảm tình trạng Batch bị đặt sai vị trí khi SAP đang tải lại.

#### `scheduleInquiry0301OverlayRerender(reason)`

* Hẹn hiển thị lại bằng danh sách đã ghép gần nhất.
* Hàm được dùng khi vị trí thay đổi nhưng dữ liệu API chưa cần lấy lại.
* Trước khi chạy, chương trình cần kiểm tra màn hình và dữ liệu hiện tại còn hợp lệ.
* `reason` hỗ trợ theo dõi nguyên nhân hiển thị lại trong phần trace.
* Kết quả giúp overlay bám đúng dòng sau khi giao diện thay đổi.

#### `bindInquiry0301OverlayResponsiveEvents()`

* Gắn xử lý cho các sự kiện làm thay đổi vị trí giao diện, như cuộn trang hoặc đổi kích thước cửa sổ.
* Khi có sự kiện phù hợp, hàm yêu cầu căn chỉnh hoặc hiển thị lại overlay.
* Dữ liệu ghép gần nhất được tái sử dụng nên không cần gọi API cho mỗi lần cuộn.
* Việc gắn sự kiện chỉ nên thực hiện một lần để tránh nhiều xử lý trùng nhau.

#### `handlerInquiry0301.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm chuyển việc nhận diện cho `isInquiry0301Screen()`.
* Trả về `true` khi màn hình phù hợp và `false` khi không phù hợp.
* Kết quả quyết định `handlerInquiry0301.run()` có được thực thi hay không.

#### `handlerInquiry0301.run()`

* Là hàm điều phối chính của Inquiry 0301.
* Hàm đọc Bin và lấy các dòng Material/Quantity đang nhìn thấy.
* Khi có đủ dữ liệu, hàm gọi `fetchBatchData()` để lấy thông tin tồn kho theo Bin.
* Kết quả API được chuyển cho `mapMaterialToBatch()` để ghép Batch với từng dòng SAP.
* Danh sách đã ghép được chuyển sang `scheduleInquiry0301StableRender()` để hiển thị khi bố cục ổn định.
* Hàm cũng khởi tạo việc theo dõi thay đổi vị trí và dọn dữ liệu khi người dùng rời màn hình.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInquiry0301.test()`, hàm này dùng `isInquiry0301Screen()` để nhận diện màn hình.
* Khi nhận diện thành công, `handlerInquiry0301.run()` gọi `getCurrentBin()` để đọc Storage Bin.
* `run()` gọi `getVisibleMaterialRows()` để thu thập Product, Quantity và vị trí các dòng.
* `getVisibleMaterialRows()` có thể dùng `getInquiry0301DomMaterialRows()` và các hàm tìm thành phần SAP để bổ sung dữ liệu.
* `assignInquiry0301RowOccurrences()` phân biệt các lần cùng một Product xuất hiện.
* Khi có Bin và danh sách dòng, `run()` gọi `fetchBatchData()`.
* Kết quả API được chuyển cho `mapMaterialToBatch()`.
* `mapMaterialToBatch()` dùng các hàm chuẩn hóa Product và Quantity để chọn Batch phù hợp.
* Danh sách đã ghép được chuyển cho `scheduleInquiry0301StableRender()`.
* Khi giao diện ổn định, `renderOverlay()` chọn vị trí và hiển thị Batch.
* `scheduleInquiry0301PostRenderCheck()` kiểm tra lại kết quả sau khi hiển thị.
* `bindInquiry0301OverlayResponsiveEvents()` gọi `scheduleInquiry0301OverlayRerender()` khi người dùng cuộn hoặc đổi kích thước màn hình.
* `cleanupInquiry0301OverlayIfLeft()` gọi `cleanupInquiry0301BatchOverlay()` khi người dùng rời Inquiry 0301.
* `traceInquiry0301()` ghi lại các bước quan trọng trong toàn bộ quá trình.
