# Inbound 0601

## 1. Mục đích màn hình

Màn hình **Inbound 0601** hỗ trợ xác nhận HU trong một bước của luồng nhập kho. Chương trình tự sao chép HU đang hiển thị từ trường VLENR sang ô kiểm tra NLENR, giúp người dùng không phải nhập hoặc quét lại.

Sau khi người dùng rời màn hình, chương trình tiếp tục hoàn tất việc lưu HU khi đã có đủ dữ liệu cần thiết.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 0601, chương trình điền HU vào ô kiểm tra nhưng không tự gửi Enter. Việc xác nhận trên SAP vẫn do người dùng thực hiện. Sau khi màn hình 0601 không còn hiển thị, phần xử lý hoàn tất sẽ kiểm tra dữ liệu đã chuẩn bị và lưu HU nếu có kết quả API hợp lệ.

> **API:** dịch vụ lấy thông tin HU từ hệ thống phía sau.

## 3. Luồng xử lý chính

```mermaid
flowchart TD
    START[Màn hình Inbound 0601 xuất hiện] --> TEST{Nhận diện đúng màn hình?}
    TEST -- Không --> STOP[Bỏ qua xử lý]
    TEST -- Có --> COPY[Đọc VLENR và điền vào ô kiểm tra NLENR]
    COPY --> WAIT[Người dùng kiểm tra và xác nhận trên SAP]
    WAIT --> LEFT{Đã rời màn hình 0601?}
    LEFT -- Không --> END[Chờ thao tác tiếp theo]
    LEFT -- Có --> CHECK{Đã có dữ liệu cần hoàn tất?}
    CHECK -- Không --> COMPLETE_FALSE[Kết thúc chưa lưu HU]
    CHECK -- Có --> FINALIZE[Lưu HU bằng dữ liệu đã có]
    FINALIZE --> COMPLETE_TRUE[Báo hoàn tất]
```

## 4. Dữ liệu đầu vào / đầu ra

| Loại             | Dữ liệu                | Ý nghĩa                                                |
| ---------------- | ---------------------- | ------------------------------------------------------ |
| Đầu vào màn hình | VLENR                  | HU đang được SAP hiển thị tại màn hình 0601            |
| Đầu ra màn hình  | Ô kiểm tra NLENR       | Nhận HU được sao chép từ VLENR                         |
| Đầu vào hoàn tất | Dữ liệu HU đã chuẩn bị | Thông tin dùng để lưu HU sau khi rời màn hình          |
| Đầu vào hoàn tất | Kết quả API            | Dữ liệu bổ sung của HU, nếu luồng có thực hiện tra cứu |
| Đầu ra xử lý     | HU đã lưu              | HU được ghi nhận cho các bước Inbound tiếp theo        |
| Kết quả gọi lại  | Trạng thái hoàn tất    | Cho phần gọi biết việc xử lý thành công hay chưa       |

> ⚠️ Cần xác minh lại với source code / BA: VLENR và NLENR đại diện chính xác cho HU nguồn, HU đích hay loại HU nào trong nghiệp vụ; đồng thời cần xác định dữ liệu được lưu ở danh sách hoặc bộ nhớ nào.

## 5. Các hàm/chức năng chính

| Hàm                                     | Việc nó làm                                                |
| --------------------------------------- | ---------------------------------------------------------- |
| `fillInbound0601NlenrVerif()`           | Sao chép VLENR sang ô kiểm tra NLENR                       |
| `finalizeInbound0601IfLeft(onComplete)` | Hoàn tất dữ liệu sau khi người dùng rời màn hình 0601      |
| `_finalizeInbound0601WithData(...)`     | Lưu HU khi đã có dữ liệu API                               |
| `handlerInbound0601.test()`             | Kiểm tra màn hình hiện tại có phải Inbound 0601 hay không  |
| `handlerInbound0601.run(onComplete)`    | Điền ô kiểm tra và trả kết quả xử lý mà không tự gửi Enter |

> **Handler:** nhóm hàm chịu trách nhiệm nhận diện và xử lý một màn hình cụ thể.
> **Hàm có tiền tố `_`:** hàm nội bộ, thường chỉ được gọi bởi phần xử lý chính của cùng màn hình.

#### `fillInbound0601NlenrVerif()`

* Được gọi khi màn hình 0601 đã được nhận diện.
* Hàm đọc HU từ VLENR và sao chép sang ô kiểm tra NLENR.
* Việc điền chỉ nên diễn ra khi ô nguồn, ô đích và giá trị HU đều có sẵn.
* Kết quả trả về có thể được dùng để cho biết việc sao chép đã thực hiện thành công hay chưa.
* Hàm chỉ chuẩn bị dữ liệu trên màn hình; bước xác nhận tiếp theo vẫn phụ thuộc vào thao tác của người dùng.

> ⚠️ Cần xác minh lại với source code / BA: hàm có đọc lại ô đích để kiểm tra kết quả hay có cách điền dự phòng khi ô bị khóa hay không.

#### `finalizeInbound0601IfLeft(onComplete)`

* Được gọi để kiểm tra và hoàn tất dữ liệu sau khi người dùng không còn ở màn hình 0601.
* Hàm có thể dùng trạng thái màn hình để tránh lưu HU quá sớm khi người dùng vẫn đang thao tác.
* Khi chưa có đủ dữ liệu, hàm kết thúc và trả trạng thái chưa hoàn tất qua `onComplete`.
* Khi dữ liệu đã sẵn sàng, hàm chuyển việc lưu cho `_finalizeInbound0601WithData(...)`.
* Cách tách này giúp phần điền ô và phần lưu kết quả được thực hiện ở hai thời điểm khác nhau.

#### `_finalizeInbound0601WithData(...)`

* Là hàm nội bộ dùng khi thông tin HU hoặc kết quả API đã có đầy đủ.
* Hàm nhận các dữ liệu cần thiết và thực hiện việc lưu HU cho luồng Inbound.
* Dữ liệu có thể được chuẩn hóa hoặc kiểm tra trước khi ghi nhận.
* Sau khi lưu, trạng thái hoàn tất được chuyển về hàm gọi để tiếp tục luồng.
* Hàm này không nên được gọi trực tiếp khi dữ liệu vẫn đang thiếu hoặc API chưa trả kết quả.

> ⚠️ Cần xác minh lại với source code / BA: HU được lưu vào danh sách Inbound, bộ nhớ tạm hay cả hai; đồng thời cần xác định những trường API nào là bắt buộc.

#### `handlerInbound0601.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm kiểm tra một hoặc nhiều dấu hiệu đặc trưng của Inbound 0601.
* Trả về `true` khi màn hình phù hợp và `false` khi không phù hợp.
* Kết quả quyết định `handlerInbound0601.run()` có được thực thi hay không.

> ⚠️ Cần xác minh lại với source code / BA: trường SAP nào được dùng để nhận diện màn hình 0601.

#### `handlerInbound0601.run(onComplete)`

* Được gọi sau khi `test()` xác nhận đúng màn hình.
* Hàm gọi `fillInbound0601NlenrVerif()` để sao chép HU sang ô kiểm tra.
* Sau khi xử lý, hàm trả trạng thái qua `onComplete` để phần điều phối biết kết quả.
* Hàm không tự gửi Enter, vì vậy người dùng vẫn kiểm soát thời điểm xác nhận trên SAP.
* Phần lưu HU hoàn chỉnh được thực hiện riêng sau khi người dùng rời màn hình.

### Cách các hàm phối hợp với nhau

* Phần điều phối gọi `handlerInbound0601.test()` để nhận diện màn hình.
* Nếu `test()` trả về `true`, `handlerInbound0601.run()` được thực thi.
* `run()` gọi `fillInbound0601NlenrVerif()` để điền HU vào ô kiểm tra.
* Người dùng thực hiện xác nhận trên SAP và chuyển sang bước tiếp theo.
* Khi không còn ở màn hình 0601, `finalizeInbound0601IfLeft()` được gọi.
* Nếu chưa đủ dữ liệu, hàm trả trạng thái chưa hoàn tất qua `onComplete`.
* Nếu đã có dữ liệu API phù hợp, `finalizeInbound0601IfLeft()` gọi `_finalizeInbound0601WithData(...)`.
* `_finalizeInbound0601WithData(...)` lưu HU và trả kết quả hoàn tất cho phần gọi.
