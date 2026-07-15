# RF SAP Personas Scripts

## Giới thiệu

Bộ tài liệu này mô tả kiến trúc, luồng xử lý và hướng dẫn bảo trì các SAP Personas script của hệ thống RF.

## Các file chính

| File | Vai trò |
|---|---|
| `RF_00_Core_UNIT.js` | Core script chứa utility, API, screen handler và dispatcher |
| `List_Hu.js` | Hiển thị và quản lý danh sách Handling Unit |
| `save_button.js` | Event script của nút Save |
| `HU_GET_DATA.js` | Event script lấy dữ liệu Handling Unit |

## Mô hình tổng quát

```mermaid
flowchart LR
    A[SAP Personas Event] --> B[Event Script]
    B --> C[RF_00_Core_UNIT.js]
    C --> D[Screen Detection]
    D --> E[Screen Handler]
    E --> F[API / Session Storage / UI]
```

## Mục tiêu của tài liệu

- Giúp xác định nhanh code của từng màn hình.
- Mô tả event nào gọi vào core script.
- Ghi lại API, session key và side effect.
- Cung cấp checklist kiểm thử khi sửa code.
- Giảm rủi ro ảnh hưởng đến màn hình khác.
