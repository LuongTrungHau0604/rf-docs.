# Outbound Workflow

## 1. Mục đích

Outbound workflow hỗ trợ xử lý HU từ bước xác nhận Destination/Pick HU đến khi ghi nhận Source HU vào danh sách xuất kho. Luồng chính gồm sáu màn hình: **Outbound 0301, 0430, 0200, 0502, 0503 và Final Confirm**.

Tài liệu này chỉ mô tả cách các màn hình nối với nhau; logic chi tiết được trình bày trong file riêng của từng màn hình.

## 2. Luồng màn hình

```mermaid
flowchart LR
    A[Outbound 0301] --> B[Outbound 0430]
    B --> C[Outbound 0200]
    C --> D[Outbound 0502]
    D --> E[Outbound 0503]
    E --> F[Outbound Final Confirm]
```

> Thứ tự trên phản ánh luồng kỹ thuật hiện tại. Trình tự thực tế có thể thay đổi theo cấu hình SAP RF; dispatcher chỉ chạy handler đầu tiên nhận diện đúng màn hình.

## 3. Tóm tắt từng màn hình

| Màn hình               | Tóm tắt việc chính                                                                                        | File chi tiết                                   |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| Outbound 0301          | Điền Destination Bin và Pick HU vào các ô xác nhận, đồng thời lưu Destination HU để màn hình sau sử dụng. | `screens/outbound/rf-outbound-0301.md`          |
| Outbound 0430          | Nhận Destination HU đã lưu từ bước trước và điền lại vào màn hình SAP.                                    | `screens/outbound/rf-outbound-0430.md`          |
| Outbound 0200          | Ghi nhận Pick HU hiện tại để làm ngữ cảnh cho các bước xuất kho tiếp theo.                                | `screens/outbound/rf-outbound-0200.md`          |
| Outbound 0502          | Xác nhận Source Bin và Source HU, đồng thời chuẩn bị Product và Batch cho bước kế tiếp.                   | `screens/outbound/rf-outbound-0502.md`          |
| Outbound 0503          | Điền các thông tin xác nhận, cập nhật Destination HU và chuẩn bị dữ liệu chờ cho bước xác nhận cuối.      | `screens/outbound/rf-outbound-0503.md`          |
| Outbound Final Confirm | Đọc dữ liệu chờ từ 0503 và ghi nhận Source HU vào danh sách của Pick HU tương ứng.                        | `screens/outbound/rf-outbound-final-confirm.md` |

## 4. Dữ liệu xuyên suốt luồng

`sessionStorage` là vùng lưu tạm của trình duyệt, giúp dữ liệu được giữ lại khi SAP chuyển hoặc cập nhật màn hình.

| Dữ liệu                        | Được tạo/cập nhật tại          | Được sử dụng tại                             | Vai trò                                                    |
| ------------------------------ | ------------------------------ | -------------------------------------------- | ---------------------------------------------------------- |
| `RF_CURRENT_PICK_HU`           | Outbound 0301 hoặc 0200        | Outbound 0503, Final Confirm và danh sách HU | Giữ Pick HU/Destination HU hiện tại                        |
| `RF_OUTBOUND_SCREEN10_DEST_HU` | Outbound 0301                  | Outbound 0430                                | Chuyển Destination HU sang màn hình kế tiếp                |
| `RF_CURRENT_SRC_HU`            | Outbound 0502 hoặc 0503        | Outbound 0503 và Final Confirm               | Giữ Source HU đang được xử lý                              |
| `RF_CURRENT_PRODUCT`           | Outbound 0502 hoặc 0503        | Outbound 0503 và Final Confirm               | Chuyển Product sang bước xác nhận                          |
| `RF_CURRENT_BATCH`             | Outbound 0502 hoặc 0503        | Outbound 0503 và Final Confirm               | Chuyển Batch sang bước xác nhận                            |
| `RF_CURRENT_QTY`               | Outbound 0503                  | Final Confirm                                | Giữ Quantity/UOM cần ghi nhận                              |
| `RF_OUTBOUND_0503_PENDING`     | Outbound 0503                  | Outbound Final Confirm                       | Gói dữ liệu chờ gồm Pick HU, Source HU và thông tin hàng   |
| `RF_HU_SCANNED_LIST_PICK_{HU}` | Outbound 0503 và Final Confirm | Danh sách HU Outbound                        | Lưu các dòng Destination HU và Source HU theo từng Pick HU |
| `RF_LIST_MODE`                 | Các bước Outbound              | Phần hiển thị danh sách HU                   | Xác định danh sách đang ở chế độ Outbound                  |

## 5. Rủi ro cấp workflow

* Nếu Outbound 0301 không lưu Destination HU, màn hình 0430 không có dữ liệu để điền.
* Nếu Pick HU bị thay đổi giữa 0301, 0200 và 0503, Source HU có thể được ghi vào sai danh sách.
* Nếu Outbound 0502 chưa chuẩn bị Product hoặc Batch trước khi chuyển sang 0503, dữ liệu chờ cho Final Confirm có thể thiếu thông tin.
* Outbound Final Confirm chỉ hoàn tất được khi 0503 đã tạo dữ liệu chờ có cả Pick HU và Source HU.
* ID nhận diện Final Confirm hiện cần được thay bằng ID thật; nếu không, dữ liệu chờ có thể không bao giờ được ghi nhận.
* Việc đổi phần gọi API tại 0502 sang xử lý bất đồng bộ phải bảo đảm dữ liệu hoàn tất trước khi 0503 sử dụng.
* Thao tác xóa toàn bộ danh sách sau Final Confirm cần được xác nhận với luồng nghiệp vụ, vì có thể làm mất dữ liệu vừa ghi nhận hoặc dữ liệu của các Pick HU khác.
