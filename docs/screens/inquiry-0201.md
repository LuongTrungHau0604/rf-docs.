# Inquiry 0201

## 1. Mục đích màn hình

Màn hình **Inquiry 0201** dùng để tra cứu thông tin tồn kho theo HU. Chương trình gọi **API** — dịch vụ lấy dữ liệu từ hệ thống phía sau — rồi điền Quantity, đơn vị tính và Batch vào các ô SAP Screen Personas.

Ngoài ra, màn hình hiển thị thêm thông tin bên cạnh từng dòng Product và tự khôi phục dữ liệu nếu SAP làm mất giá trị sau khi cập nhật giao diện.

## 2. Tóm tắt

Khi nhận diện đúng màn hình, chương trình đọc HU, chuẩn hóa mã và gọi API tra cứu. Kết quả được dùng để điền các ô Personas, đồng thời tạo **overlay** — phần hiển thị bổ sung đặt trên giao diện SAP — cho các dòng Product đang nhìn thấy. Các lần kiểm tra và hiển thị lại được hẹn tự động để dữ liệu vẫn đúng sau khi SAP tải lại màn hình.

## 3. Luồng xử lý chính

1. Kiểm tra màn hình hiện tại có phải Inquiry 0201 hay không.
2. Tìm ô HU và đọc mã HU đang hiển thị.
3. Nếu HU trống hoặc thay đổi, dọn dữ liệu cũ và trạng thái của lần tra cứu trước.
4. Chuẩn hóa HU dạng số về độ dài 20 ký tự.
5. Gọi API bằng HU đã chuẩn hóa; thử lại bằng HU ban đầu khi cần.
6. Chuẩn bị dữ liệu Quantity, UOM và Batch từ kết quả API.
7. Điền dữ liệu vào các ô Personas và lưu thông tin cần dùng lại.
8. Tìm các dòng Product đang hiển thị, ghép với dữ liệu API và tạo phần hiển thị bổ sung.
9. Hẹn nhiều lần kiểm tra, điền lại và căn chỉnh vị trí sau khi SAP cập nhật.
10. Bỏ qua kết quả cũ nếu HU hoặc màn hình đã thay đổi.

## 4. Dữ liệu đầu vào / đầu ra

| Loại            | Dữ liệu                             | Ý nghĩa                                                         |
| --------------- | ----------------------------------- | --------------------------------------------------------------- |
| Đầu vào         | HU hiện tại                         | Mã HU dùng để tra cứu tồn kho                                   |
| Đầu vào API     | HU đã chuẩn hóa hoặc HU ban đầu     | Giá trị được gửi đến API                                        |
| Dữ liệu API     | Quantity                            | Số lượng tồn kho                                                |
| Dữ liệu API     | UOM                                 | Đơn vị tính của Quantity                                        |
| Dữ liệu API     | Batch                               | Mã lô hàng                                                      |
| Dữ liệu API     | Các dòng Product                    | Dùng để ghép với sản phẩm đang hiển thị trên SAP                |
| Đầu ra màn hình | Các ô Personas                      | Nhận Quantity, UOM và Batch                                     |
| Đầu ra bổ sung  | Overlay theo dòng Product           | Hiển thị Quantity và Batch cạnh sản phẩm tương ứng              |
| Dữ liệu tạm     | HU, kết quả API và trạng thái xử lý | Dùng để chống gọi lặp và khôi phục dữ liệu sau khi SAP cập nhật |

> **sessionStorage** là bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại.

> ⚠️ Cần xác minh lại với source code / BA: tên chính xác của các ô Personas, cấu trúc kết quả API, quy tắc ghép Product và những dữ liệu cụ thể được lưu tạm.

## 5. Các hàm/chức năng chính

| Hàm                                                                 | Việc nó làm                                                 |
| ------------------------------------------------------------------- | ----------------------------------------------------------- |
| `traceInquiry0201(tag, data)`                                       | Ghi lại quá trình xử lý Inquiry 0201                        |
| `setInquiry0201Text(id, value)`                                     | Điền dữ liệu vào ô Personas bằng cách mạnh hơn thông thường |
| `fillInquiry0201FromApiData(huValue, apiData)`                      | Điền Quantity, UOM và Batch từ dữ liệu API                  |
| `ensureInquiry0201Filled(reason)`                                   | Kiểm tra và khôi phục dữ liệu bị mất sau khi SAP cập nhật   |
| `scheduleInquiry0201EnsureFill(reason)`                             | Hẹn nhiều lần kiểm tra lại các ô đã điền                    |
| `clearInquiry0201Fields(huValue, reason)`                           | Xóa hoặc đưa các ô về trạng thái ban đầu                    |
| `getInquiry0201HuControl()`                                         | Tìm ô HU bằng ID đầy đủ hoặc phần cuối của ID               |
| `getInquiry0201HuText()`                                            | Đọc HU hiện tại                                             |
| `isInquiry0201Screen()`                                             | Kiểm tra màn hình hiện tại có phải Inquiry 0201 hay không   |
| `removeOldInquiry0201Overlay()`                                     | Xóa phần hiển thị bổ sung cũ                                |
| `getInquiry0201DisplayData(apiResult)`                              | Chuẩn bị kết quả API để hiển thị                            |
| `getInquiry0201DisplayRows(apiResult, sapRows)`                     | Ghép dữ liệu API với các dòng SAP                           |
| `getInquiry0201VisibleProductRows()`                                | Tìm các dòng Product đang nhìn thấy                         |
| `renderInquiry0201ProductOverlay(rows, displayData)`                | Hiển thị Quantity và Batch bên cạnh từng Product            |
| `scheduleInquiry0201ProductOverlayRerender(rows, displayData, tag)` | Hẹn hiển thị lại khi vị trí giao diện thay đổi              |
| `loadInquiry0201ProductOverlay(apiResult)`                          | Chuẩn bị và tạo phần hiển thị từ kết quả API                |
| `scheduleInquiry0201ProductOverlayLoad(apiResult, tag)`             | Hẹn lần hiển thị bổ sung đầu tiên                           |
| `normalizeInquiry0201HandlingUnitNumber(huValue)`                   | Chuẩn hóa HU dạng số về 20 ký tự                            |
| `callInquiry0201HuApiAsync(huValue, onDone)`                        | Gọi API theo HU đã chuẩn hóa và thử lại khi cần             |
| `scheduleInquiry0201AutoFillRetries()`                              | Thử chạy lại phần tự điền sau khi SAP cập nhật              |
| `handlerInquiry0201.test()`                                         | Kiểm tra màn hình Inquiry 0201                              |
| `handlerInquiry0201.run()`                                          | Điều phối dữ liệu tạm, API, việc điền ô và phần hiển thị    |

> **Handler:** nhóm hàm chịu trách nhiệm nhận diện và xử lý một màn hình cụ thể.
> **Async:** cách gọi API không làm màn hình bị đứng trong lúc chờ kết quả.

#### `fillInquiry0201FromApiData(huValue, apiData)`

* Được gọi sau khi API trả về dữ liệu hợp lệ cho HU hiện tại.
* Hàm lấy Quantity, UOM và Batch từ kết quả tra cứu rồi điền vào các ô Personas.
* `huValue` giúp liên kết dữ liệu nhận được với HU đã gửi yêu cầu.
* Việc điền có thể sử dụng `setInquiry0201Text()` để xử lý các ô khó ghi theo cách thông thường.
* Dữ liệu đã điền là cơ sở cho các lần kiểm tra khôi phục sau khi SAP cập nhật.

> ⚠️ Cần xác minh lại với source code / BA: các trường API bắt buộc và cách hiển thị khi Quantity, UOM hoặc Batch bị thiếu.

#### `ensureInquiry0201Filled(reason)`

* Kiểm tra các ô Quantity, UOM và Batch sau khi SAP tải lại hoặc thay đổi giao diện.
* Nếu giá trị đã điền bị mất, hàm sử dụng dữ liệu đã lưu để khôi phục.
* Tham số `reason` dùng để ghi nhận lý do kiểm tra, chẳng hạn sau khi API hoàn tất hoặc sau một lần refresh.
* Hàm chỉ nên khôi phục khi HU hiện tại vẫn khớp với dữ liệu đã tra cứu.
* Kết quả giúp người dùng không phải chờ hoặc thao tác lại khi SAP xóa nội dung trên màn hình.

#### `scheduleInquiry0201EnsureFill(reason)`

* Tạo các lần hẹn gọi `ensureInquiry0201Filled()` sau khi dữ liệu được điền.
* Cơ chế này phù hợp với trường hợp SAP cập nhật màn hình nhiều lần trong thời gian ngắn.
* Mỗi lần chạy cần kiểm tra lại màn hình và HU hiện tại trước khi khôi phục.
* Các lần hẹn cũ có thể được thay thế hoặc bỏ qua khi một lượt xử lý mới bắt đầu.
* Hàm này ảnh hưởng đến độ ổn định của dữ liệu hiển thị, không thay đổi nội dung API.

> ⚠️ Cần xác minh lại với source code / BA: số lần thử và khoảng thời gian giữa các lần kiểm tra.

#### `clearInquiry0201Fields(huValue, reason)`

* Được gọi khi HU bị xóa, HU thay đổi hoặc dữ liệu hiện tại không còn phù hợp.
* Hàm đưa các ô Personas về trạng thái ban đầu và xóa phần hiển thị cũ liên quan.
* `huValue` có thể dùng để xác định dữ liệu nào đang được dọn.
* `reason` hỗ trợ ghi lại nguyên nhân dọn dữ liệu trong phần theo dõi.
* Việc dọn giúp kết quả của HU trước không xuất hiện cùng HU mới.

#### `getInquiry0201DisplayData(apiResult)`

* Nhận toàn bộ kết quả API và chuyển thành dữ liệu phù hợp để hiển thị.
* Hàm có thể chuẩn hóa Quantity, UOM, Batch và danh sách Product trước khi dựng giao diện.
* Kết quả trả về được `loadInquiry0201ProductOverlay()` hoặc hàm ghép dòng sử dụng.
* Phần xử lý này tách dữ liệu API khỏi logic xác định vị trí trên màn hình.
* Khi API thiếu dữ liệu, hàm dự kiến trả về cấu trúc rỗng hoặc giá trị mặc định an toàn.

#### `getInquiry0201DisplayRows(apiResult, sapRows)`

* Ghép dữ liệu đã tra cứu với các dòng Product hiện có trên SAP.
* Hàm nhận kết quả API và danh sách dòng SAP đang nhìn thấy.
* Việc ghép nhiều khả năng dựa trên Product hoặc thông tin nhận diện tương đương.
* Kết quả là danh sách các dòng đủ dữ liệu để hiển thị Quantity và Batch.
* Danh sách này được chuyển cho `renderInquiry0201ProductOverlay()`.

> ⚠️ Cần xác minh lại với source code / BA: trường dùng làm khóa ghép và cách xử lý khi một Product xuất hiện nhiều dòng.

#### `getInquiry0201VisibleProductRows()`

* Quét màn hình để tìm các dòng Product đang hiển thị.
* Với mỗi dòng, hàm dự kiến lưu giá trị Product và thông tin vị trí cần thiết.
* Kết quả không phụ thuộc trực tiếp vào API mà phản ánh bố cục SAP tại thời điểm quét.
* Danh sách được dùng để ghép với dữ liệu API trước khi tạo overlay.
* Hàm có thể được chạy lại khi SAP thay đổi số dòng hoặc vị trí các trường.

#### `renderInquiry0201ProductOverlay(rows, displayData)`

* Tạo phần hiển thị Quantity và Batch bên cạnh các dòng Product phù hợp.
* Trước khi vẽ, hàm cần loại bỏ overlay cũ để tránh chồng nhiều lớp giao diện.
* `rows` cung cấp vị trí trên SAP, còn `displayData` cung cấp nội dung cần hiển thị.
* Hàm chỉ nên cập nhật khi người dùng vẫn ở Inquiry 0201.
* Kết quả giúp người dùng xem nhanh tồn kho theo từng Product mà không thay đổi màn hình SAP gốc.

#### `scheduleInquiry0201ProductOverlayRerender(rows, displayData, tag)`

* Hẹn hiển thị lại overlay khi vị trí các dòng SAP có thể chưa ổn định.
* Mỗi lần chạy dùng lại dữ liệu đã chuẩn bị thay vì gọi API mới.
* Tham số `tag` hỗ trợ phân biệt nguyên nhân hoặc giai đoạn hiển thị lại.
* Trước khi vẽ, hàm cần kiểm tra màn hình, HU và lượt xử lý còn hợp lệ.
* Các lần hiển thị cũ nên bị bỏ qua khi HU mới được tra cứu.

> ⚠️ Cần xác minh lại với source code / BA: số lần hiển thị lại và thời gian chờ cụ thể.

#### `loadInquiry0201ProductOverlay(apiResult)`

* Là hàm chính chuẩn bị phần hiển thị bổ sung sau khi API có kết quả.
* Hàm lấy các dòng Product đang nhìn thấy và chuẩn hóa dữ liệu API.
* Sau đó, dữ liệu được ghép thành các dòng phù hợp để hiển thị.
* Kết quả được chuyển cho `renderInquiry0201ProductOverlay()`.
* Hàm cũng có thể khởi động các lần căn chỉnh lại vị trí sau lần hiển thị đầu tiên.

#### `scheduleInquiry0201ProductOverlayLoad(apiResult, tag)`

* Hẹn lần tải overlay đầu tiên thay vì vẽ ngay khi API vừa trả kết quả.
* Khoảng chờ cho phép SAP hoàn tất việc tạo và sắp xếp các dòng Product.
* Khi đến thời điểm chạy, hàm kiểm tra kết quả API vẫn thuộc HU hiện tại.
* Nếu hợp lệ, hàm gọi `loadInquiry0201ProductOverlay()`.
* `tag` được dùng để theo dõi nguyên nhân tạo yêu cầu hiển thị.

#### `callInquiry0201HuApiAsync(huValue, onDone)`

* Nhận HU cần tra cứu và phần xử lý tiếp theo qua `onDone`.
* Hàm chuẩn hóa HU dạng số trước khi gửi yêu cầu tồn kho.
* Nếu kết quả không phù hợp và HU đã bị thay đổi khi chuẩn hóa, hàm có thể thử lại bằng HU ban đầu.
* Kết quả cuối cùng được chuyển cho `onDone` để điền ô và tạo overlay.
* Cách gọi bất đồng bộ giúp màn hình tiếp tục hoạt động trong lúc chờ API.

> ⚠️ Cần xác minh lại với source code / BA: điều kiện chính xác để thử lại bằng HU ban đầu và cách chọn kết quả cuối cùng.

#### `scheduleInquiry0201AutoFillRetries()`

* Hẹn chạy lại phần tự điền sau các lần SAP cập nhật màn hình.
* Hàm bổ sung cho `ensureInquiry0201Filled()` khi các ô Personas xuất hiện chậm hoặc bị tạo lại.
* Mỗi lần thử cần dùng dữ liệu của đúng HU hiện tại.
* Quá trình thử lại nên dừng khi dữ liệu đã được điền hoặc người dùng rời màn hình.
* Hàm không cần gọi lại API nếu kết quả phù hợp đã được lưu.

> ⚠️ Cần xác minh lại với source code / BA: hàm gọi trực tiếp `ensureInquiry0201Filled()` hay chạy lại một phần rộng hơn của luồng tự điền.

#### `handlerInquiry0201.test()`

* Được phần điều phối gọi trước khi chạy xử lý Inquiry 0201.
* Hàm kiểm tra các dấu hiệu đặc trưng của màn hình thông qua `isInquiry0201Screen()`.
* Trả về `true` khi màn hình phù hợp và `false` khi không phù hợp.
* Kết quả quyết định `handlerInquiry0201.run()` có được thực thi hay không.

#### `handlerInquiry0201.run()`

* Là hàm điều phối chính của màn hình Inquiry 0201.
* Hàm đọc HU, so sánh với trạng thái trước và dọn dữ liệu nếu HU đã thay đổi.
* Khi cần tra cứu, hàm quản lý trạng thái yêu cầu API để tránh gửi nhiều yêu cầu giống nhau.
* Sau khi có kết quả, hàm điền Quantity, UOM, Batch và lên lịch tạo overlay.
* Hàm đồng thời khởi động các lần kiểm tra, điền lại và hiển thị lại sau khi SAP cập nhật.
* Kết quả API cũ cần được bỏ qua nếu HU hiện tại không còn khớp.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInquiry0201.test()`, hàm này dùng `isInquiry0201Screen()` để nhận diện màn hình.
* Khi nhận diện thành công, `handlerInquiry0201.run()` dùng `getInquiry0201HuText()` để đọc HU hiện tại.
* `getInquiry0201HuText()` dựa vào `getInquiry0201HuControl()` để tìm đúng ô HU.
* Nếu HU trống hoặc thay đổi, `run()` gọi `clearInquiry0201Fields()` và `removeOldInquiry0201Overlay()`.
* Khi cần tra cứu, `run()` gọi `callInquiry0201HuApiAsync()`.
* Hàm API dùng `normalizeInquiry0201HandlingUnitNumber()` trước khi gửi yêu cầu và có thể thử lại bằng HU ban đầu.
* Khi API thành công, `fillInquiry0201FromApiData()` điền Quantity, UOM và Batch.
* `scheduleInquiry0201EnsureFill()` và `scheduleInquiry0201AutoFillRetries()` kiểm tra lại các ô sau khi SAP cập nhật.
* `scheduleInquiry0201ProductOverlayLoad()` gọi `loadInquiry0201ProductOverlay()` sau khi giao diện ổn định.
* `loadInquiry0201ProductOverlay()` phối hợp `getInquiry0201VisibleProductRows()`, `getInquiry0201DisplayData()` và `getInquiry0201DisplayRows()`.
* `renderInquiry0201ProductOverlay()` tạo phần hiển thị; `scheduleInquiry0201ProductOverlayRerender()` tiếp tục căn chỉnh nếu vị trí thay đổi.
* `traceInquiry0201()` ghi lại các bước quan trọng trong toàn bộ quá trình.
