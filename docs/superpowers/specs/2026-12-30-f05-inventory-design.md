# F05 Inventory (phần Phase 2): bản thiết kế

Ngày 2026-12-30. Spec gốc: [F05](../../features/F05-inventory.md). Trạng thái: **đã duyệt**.

## Mục tiêu

Mỗi SKU có số tồn kho. Admin chỉnh được và xem được ai đổi gì. Người mua thấy còn hàng hay hết. Search lọc được theo "còn hàng".

## Không làm lần này (Phase 3)

Giữ hàng / trả hàng / hết hạn giữ (`reserve`, `commit`, `release`), Redis lock, sự kiện đơn hàng, script k6 chống bán quá, AC-1 đến AC-3. Cảnh báo ở giỏ hàng chờ F06. Import CSV bỏ qua.

## Cách search biết còn hàng

| Cách | Được | Mất |
|---|---|---|
| **A. Search nghe sự kiện kho** (đã chọn) | Catalog không biết gì về kho | Search phụ thuộc inventory khi ghi index |
| B. Đi vòng qua catalog | Search và reindex gần như giữ nguyên | Đổi phiên bản sản phẩm, admin đang sửa có thể bị 412 |

Chi tiết cách A:

- Sự kiện kho chỉ là tín hiệu "có gì đó đã đổi". Search không tin số trong sự kiện mà **hỏi inventory số hiện tại** qua gRPC `CheckStock`. Nhờ vậy sự kiện đến trùng hay sai thứ tự đều không sao.
- `inStock` = có ít nhất một biến thể đang bán còn `available > 0`.
- Khi có sự kiện sản phẩm và khi reindex: search hỏi inventory trước rồi mới ghi document.
- Khi có `stock-changed`: search đọc document theo `productId`, tính lại `inStock`, ghi lại với `version_type=external_gte` và cùng phiên bản. Nếu trong lúc đó sản phẩm đã lên phiên bản mới thì lần ghi này bị từ chối và được thử lại. **Không phải đổi cách so phiên bản hiện có** (nhẹ hơn điều mình nói lúc đưa ra hai cách).
- Đang reindex thì ghi vào cả hai index, như consumer hiện tại.
- Inventory không trả lời được: consumer thử lại rồi vào DLQ; reindex thất bại và giữ index cũ.

Vì vậy `inventory.stock-changed.v1` có thêm `productId` (cập nhật [04](../../04-messaging-and-events.md)).

## Service `inventory`

4 project Clean Architecture, EF Core + MySQL `inventory_db`, outbox/inbox như identity.

**Bảng:** `warehouses` (seed `MAIN`), `stock_items` (sku, product_id, warehouse, on_hand, reserved = 0, low_stock_threshold, row_version), `stock_movements` (chỉ thêm: delta, on_hand sau đó, lý do, ghi chú, người làm, thời điểm).

**Chỉnh kho:** dùng `row_version`; đụng nhau thì thử lại vài lần. `on_hand` không được nhỏ hơn `reserved` (409). Mỗi lần đổi ghi một dòng sổ, và phát `stock-changed` nếu `available` đổi. Tụt qua ngưỡng thì phát `low-stock` một lần.

**Nguồn SKU:** nghe `catalog.product-created/updated`, tạo dòng kho `on_hand = 0` cho SKU mới. Sản phẩm có từ trước không còn trên topic, nên có `POST /api/v1/admin/inventory/sync` đọc export của catalog (cái reindex đang dùng). Ở môi trường Development, sync nhận thêm số tồn ban đầu cho SKU mới để có dữ liệu demo.

**API:** đúng bảng ở spec §4 (trừ import), cộng thêm `sync`. `availability` nhận tối đa 100 SKU, cache Redis 5 giây, chỉ trả số lượng khi còn ≤ 5 (InStock thì `available = null`, tránh lộ tồn kho).

**gRPC:** `CheckStock` chạy cổng riêng (HTTP/2), chỉ trong mạng nội bộ, không qua gateway.

**Quyền:** thêm `inventory:read` vào seed của identity (hiện mới có `inventory:write`) cho Admin và Support.

## Frontend

- Trang sản phẩm: nhãn theo biến thể đang chọn, lấy qua route handler của web (trình duyệt không gọi gateway). Lỗi thì ẩn nhãn, không chặn trang.
- Search và category: thêm lọc "Còn hàng".
- Admin: bảng tồn kho (tìm kiếm, tab sắp hết), hộp thoại chỉnh kho, sổ biến động.

## Thứ tự làm (mỗi bước một đợt PR)

1. **Service inventory:** backend (bảng, API, sự kiện, gRPC, test) và infra local (schema MySQL, user, topic).
2. **Search:** hỏi inventory, nghe `stock-changed`; publish api-client.
3. **Frontend:** nhãn, lọc, trang admin.
4. **Infra còn lại:** manifest K8s, dashboard, cảnh báo.

## Kiểm tra

Unit và integration (MySQL, Kafka, Redis bằng Testcontainers): AC-4 (409), AC-5 (sổ), AC-6 (`low-stock` một lần), hai admin chỉnh cùng lúc không mất số, sự kiện kho làm đổi `inStock` mà không đè phiên bản sản phẩm mới hơn. Cuối đợt 3: thử trên trình duyệt, chỉnh kho về 0 thì trang sản phẩm và bộ lọc đổi theo.
