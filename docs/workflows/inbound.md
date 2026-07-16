# Inbound Workflow

## 1. Mục đích

Inbound workflow hỗ trợ xử lý HU từ bước nhập Material, Quantity và Batch đến các bước hiển thị HU, khai báo thông tin đóng gói và xác nhận HU. Luồng chính gồm bốn màn hình: **Inbound 0302, 0702, 0703 và 0601**.

Tài liệu này chỉ mô tả mối liên hệ giữa các màn hình; logic chi tiết được trình bày trong file riêng của từng màn hình.

## 2. Luồng màn hình

```mermaid
flowchart LR
    A[Inbound 0302] --> B[Inbound 0702]
    B --> C[Inbound 0703]
    C --> D[Inbound 0601]
```

> Thứ tự trên được suy ra từ cách dữ liệu được truyền giữa các handler hiện tại. Trình tự thực tế có thể thay đổi theo cấu hình SAP RF và nghiệp vụ của kho.

## 3. Tóm tắt từng màn hình

| Màn hình     | Tóm tắt việc chính                                                                                 | File chi tiết                        |
| ------------ | -------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Inbound 0302 | Đọc HU, lấy thông tin Material, Quantity, Batch và chuẩn bị dữ liệu cần dùng ở các bước tiếp theo. | `screens/inbound/rf-inbound-0302.md` |
| Inbound 0702 | Hiển thị HU hiện tại để người dùng đối chiếu trong quá trình nhập kho.                             | `screens/inbound/rf-inbound-0702.md` |
| Inbound 0703 | Điền vật liệu đóng gói và loại HU đã được chuẩn bị từ bước trước, sau đó tiếp tục quy trình SAP.   | `screens/inbound/rf-inbound-0703.md` |
| Inbound 0601 | Sao chép HU nguồn sang ô xác nhận để người dùng hoàn tất bước xử lý trên SAP.                      | `screens/inbound/rf-inbound-0601.md` |

## 4. Dữ liệu xuyên suốt luồng

`sessionStorage` là vùng lưu tạm của trình duyệt, giúp dữ liệu được giữ lại khi SAP chuyển hoặc cập nhật màn hình.

| Dữ liệu                   | Được tạo/cập nhật tại                  | Được sử dụng tại                           | Vai trò                                                 |
| ------------------------- | -------------------------------------- | ------------------------------------------ | ------------------------------------------------------- |
| `RF_CURRENT_HU`           | Inbound 0302                           | Inbound 0702 và các bước Inbound liên quan | Giữ HU đang được xử lý                                  |
| `RF_HU_PACKMAT`           | Inbound 0302                           | Inbound 0703                               | Chuyển Packaging Material sang bước đóng gói            |
| `RF_HU_HUTYPE`            | Inbound 0302                           | Inbound 0703                               | Chuyển HU Type sang bước đóng gói                       |
| `RF_INBOUND_0601_PENDING` | Một bước hoặc event trước khi rời 0601 | Phần hoàn tất sau Inbound 0601             | Cung cấp dữ liệu để ghi nhận HU sau khi chuyển màn hình |

> `RF_INBOUND_0601_PENDING` chưa được tạo trực tiếp bởi handler 0601 hiện tại. Cần xác minh event hoặc phần xử lý nào chịu trách nhiệm tạo dữ liệu này.

## 5. Rủi ro cấp workflow

* Nếu Inbound 0302 không lưu `RF_CURRENT_HU`, màn hình 0702 có thể không có HU để hiển thị.
* Nếu Packaging Material hoặc HU Type không được chuẩn bị trước, màn hình 0703 không có đủ dữ liệu để tự điền.
* Dữ liệu đóng gói phải được giữ qua các lần SAP refresh tại 0703 và chỉ được xóa sau khi đã rời màn hình.
* Luồng hoàn tất sau 0601 chỉ hoạt động khi `RF_INBOUND_0601_PENDING` được một event hoặc phần xử lý khác tạo đúng thời điểm.
* Khi người dùng vào trực tiếp một màn hình giữa luồng, cần kiểm tra context từ các bước trước có tồn tại hay không để tránh dùng dữ liệu cũ.

## 6. Hình ảnh hướng dẫn thao tác

### Bước 1: Kiểm tra thông tin đăng nhập

Xác nhận **Warehouse Number**, **Resource** và **Default Device** trước khi bắt đầu quy trình.

![Màn hình Inbound](../assets/images/00-inbound.png)

### Bước 2: Chọn nhóm quy trình Inbound

Chọn **03 Inbound Processes**.

![Màn hình Inbound](../assets/images/01-inbound.png)

### Bước 3: Chọn chức năng Receiving

Chọn **02 Receiving of Handling Units**.

![Chọn Receiving of Handling Units](../assets/images/02-inbound.png)

### Bước 4: Chọn nhận HU theo Delivery

Chọn **01 Rec. HU by Delivery**.

![Chọn nhận HU theo Delivery](../assets/images/03-inbound.png)

### Bước 5: Nhập Delivery

Quét hoặc nhập mã **Delivery**.

![Nhập Delivery](../assets/images/04-inbound.png)

### Bước 6: Kiểm tra thông tin Inbound

Kiểm tra thông tin Delivery trước khi tiếp tục.

![Kiểm tra thông tin Inbound](../assets/images/05-inbound.png)

### Bước 7: Quét HU

Quét hoặc nhập mã **HU**.

![Quét HU](../assets/images/06-inbound.png)

### Bước 8: Nhập thông tin HU

Nhập sản phẩm, số lượng và Batch, sau đó chọn **Pack**.

![Nhập thông tin HU](../assets/images/07-inbound.png)

### Bước 9: Điền quy cách đóng gói

Kiểm tra Packaging Material và HU Type, sau đó chọn **Next**.

![Điền quy cách đóng gói](../assets/images/08-inbound.png)

### Bước 10: Kiểm tra thông tin Inbound và HU

Kiểm tra lại thông tin Inbound và HU, sau đó chọn **Pack** để tiếp tục.

![Kiểm tra thông tin Inbound và HU](../assets/images/09-inbound.png)

### Bước 11: Ghi nhận Goods Receipt

Chọn **PGr** và kiểm tra trạng thái **GR Posted**.

![Ghi nhận Goods Receipt](../assets/images/10-inbound.png)

### Bước 12: Tạo Warehouse Task

Chọn **CrWT** và kiểm tra trạng thái **WT Created**.

![Tạo Warehouse Task](../assets/images/11-inbound.png)

### Bước 13: Nhập Destination Bin

Nhập vị trí đích vào ô **Dest.Bin** để tiếp tục putaway.

![Nhập Destination Bin](../assets/images/12-inbound.png)
