# Inventory 5100

## 1. Mục đích màn hình

Màn hình **Inventory 5100** được sử dụng trong quá trình kiểm kê hàng hóa. Chương trình tự chép Material và Batch do SAP hiển thị sang các ô kiểm tra tương ứng, sau đó khóa các ô này để tránh người dùng sửa nhầm.

Material và Batch được xử lý độc lập; thiếu một giá trị không ảnh hưởng đến giá trị còn lại.

## 2. Tóm tắt

Khi nhận diện đúng màn hình 5100, chương trình kiểm tra giá trị nguồn và ô kiểm tra của Material, Batch. Nếu giá trị nguồn có dữ liệu và khác nội dung hiện tại, chương trình điền lại rồi khóa ô kiểm tra. Giá trị đã chép cũng được lưu trong **sessionStorage** — bộ nhớ tạm của trình duyệt trong phiên SAP hiện tại.

## 3. Luồng xử lý chính

1. Kiểm tra các dấu hiệu của màn hình Inventory 5100.
2. Nếu đúng màn hình, xử lý Material:

   * Kiểm tra ô nguồn và ô kiểm tra.
   * Bỏ qua nếu nguồn trống hoặc ô kiểm tra đã có đúng giá trị.
   * Nếu khác nhau, điền Material và khóa ô kiểm tra.
3. Xử lý Batch theo cùng quy tắc.
4. Lưu giá trị Material và Batch đã chép vào bộ nhớ tạm.
5. Kết thúc và để người dùng tiếp tục xác nhận theo quy trình SAP.

## 4. Dữ liệu đầu vào / đầu ra

| Loại        | Tên dữ liệu                    | Ý nghĩa                                                  |
| ----------- | ------------------------------ | -------------------------------------------------------- |
| Nhận diện   | `LGPLA_SEL_5100`               | Vị trí kho đang được chọn; dấu hiệu ưu tiên của màn hình |
| Nhận diện   | `QUAN_5100`                    | Quantity, chỉ dùng hỗ trợ nhận diện                      |
| Đầu vào     | `MATNR_SEL_5100`               | Material do SAP hiển thị                                 |
| Đầu ra      | `MATNR_VERIF_5100`             | Ô kiểm tra nhận Material và được khóa                    |
| Đầu vào     | `CHARG_CHAR_5100`              | Batch do SAP hiển thị                                    |
| Đầu ra      | `CHARG_VERIF_5100`             | Ô kiểm tra nhận Batch và được khóa                       |
| Dữ liệu tạm | `RF_INV_5100_MATNR_LOCK_VALUE` | Material gần nhất đã được chép                           |
| Dữ liệu tạm | `RF_INV_5100_CHARG_LOCK_VALUE` | Batch gần nhất đã được chép                              |

## 5. Các hàm/chức năng chính

| Hàm                          | Việc nó làm                                                |
| ---------------------------- | ---------------------------------------------------------- |
| `isInventory5100ScreenRaw()` | Tìm các dấu hiệu có thể xuất hiện trên màn hình 5100       |
| `isInventory5100Screen()`    | Cung cấp kết quả nhận diện chính thức                      |
| `handler5100.test()`         | Cho phần điều phối biết handler 5100 có nên chạy hay không |
| `handler5100.run()`          | Chép Material và Batch rồi khóa các ô kiểm tra             |
| `copyAndLockIfChanged()`     | Chỉ xử lý khi giá trị nguồn có dữ liệu và khác ô đích      |
| `copyAndHardLockField()`     | Lưu giá trị, điền vào ô đích và khóa ô                     |
| `exists(id)`                 | Kiểm tra một ô SAP có xuất hiện hay không                  |
| `getText(id)`                | Đọc nội dung trong ô                                       |
| `unlockBeforeSet(id)`        | Tạm mở ô trước khi điền                                    |
| `setText(id, value)`         | Điền giá trị vào ô                                         |
| `hardLockField(id)`          | Đặt ô về trạng thái không thể sửa                          |

> **Handler:** nhóm hàm dùng để nhận diện và xử lý một màn hình cụ thể.

#### `isInventory5100ScreenRaw()`

* Kiểm tra nhiều ô có thể xuất hiện trên Inventory 5100, gồm vị trí kho, Quantity, Material, Batch và các ô kiểm tra.
* Chỉ cần một trong các ô này tồn tại, hàm trả về `true`.
* Cách kiểm tra nhiều dấu hiệu giúp nhận diện màn hình ngay cả khi SAP chưa tải đầy đủ giao diện.
* Kết quả được `isInventory5100Screen()` sử dụng làm phương án kiểm tra bổ sung.

#### `isInventory5100Screen()`

* Là hàm nhận diện chính thức được các phần khác gọi.
* Hàm ưu tiên kiểm tra ô vị trí kho trước.
* Nếu không tìm thấy ô này, chương trình gọi `isInventory5100ScreenRaw()` để kiểm tra các dấu hiệu còn lại.
* Hàm trả về `true` hoặc `false` để xác định có đang ở Inventory 5100 hay không.

#### `handler5100.test()`

* Được phần điều phối gọi trước khi chạy xử lý màn hình.
* Hàm chuyển việc nhận diện cho `isInventory5100Screen()`.
* Nếu kết quả là `true`, `handler5100.run()` được thực thi.
* Nếu kết quả là `false`, phần điều phối tiếp tục kiểm tra các màn hình khác.

#### `handler5100.run()`

* Được gọi sau khi màn hình 5100 đã được nhận diện.
* Hàm xử lý riêng hai cặp Material và Batch thông qua `copyAndLockIfChanged()`.
* Mỗi cặp chỉ được điền khi ô nguồn, ô đích đều tồn tại, nguồn có dữ liệu và ô đích chưa có cùng giá trị.
* Khi cần cập nhật, `copyAndHardLockField()` lưu giá trị, tạm mở ô, điền dữ liệu rồi khóa lại.
* Material và Batch được xử lý độc lập nên một cặp bị thiếu không ngăn cặp còn lại.
* Hàm không cần trả kết quả cho phần điều phối sau khi hoàn tất.

### Cách các hàm phối hợp với nhau

* Phần điều phối ưu tiên kiểm tra Inventory 5100 trước các handler khác.
* `handler5100.test()` gọi `isInventory5100Screen()`.
* `isInventory5100Screen()` kiểm tra ô ưu tiên, sau đó dùng `isInventory5100ScreenRaw()` nếu cần.
* Khi nhận diện thành công, phần điều phối gọi `handler5100.run()` và dừng tìm handler khác.
* `run()` gọi `copyAndLockIfChanged()` lần lượt cho Material và Batch.
* Nếu giá trị cần cập nhật, `copyAndLockIfChanged()` gọi `copyAndHardLockField()`.
* `copyAndHardLockField()` lưu dữ liệu, dùng `unlockBeforeSet()` và `setText()` để điền, sau đó gọi `hardLockField()` để khóa ô.
