# F06 Giỏ hàng: bản thiết kế

Ngày 2027-01-01. Spec gốc: [F06](../../features/F06-shopping-cart.md). Trạng thái: **đã duyệt và đã làm** (2027-01-01); xem mục "Khi làm thì khác" ở cuối.

## Mục tiêu

Khách và người đã đăng nhập bỏ hàng vào giỏ, sửa, xóa; giỏ còn đó khi quay lại; đăng nhập thì giỏ khách gộp vào giỏ tài khoản; đổi giá, hết hàng, gỡ sản phẩm thì người mua được báo.

## Không làm lần này

Mã giảm giá và `discountPreview` (F12). Xóa giỏ sau khi thanh toán, AC-5 (Phase 3). Sự kiện `cart.item-added/removed` cho phân tích (Phase 6). Manifest K8s (Phase 5).

## Giỏ lấy thông tin sản phẩm bằng cách nào

| Cách | Được | Mất |
|---|---|---|
| **A. gRPC `GetSkus` của catalog** (đã chọn) | Đúng spec, giá mới, Phase 3 dùng lại | Sửa catalog, mở thêm cổng; catalog chết thì không thêm được |
| B. REST nội bộ của catalog | Ít việc hơn | Phase 3 vẫn cần gRPC |
| C. Giỏ giữ bản sao từ sự kiện | Thêm vào giỏ không phụ thuộc catalog | Nhiều code, dữ liệu trễ |

## Catalog: thêm gRPC

`contracts/protos/catalog.proto`, `CatalogQuery.GetSkus(skus[])`, tối đa 100. Mỗi SKU: productId, slug, tên, nhãn biến thể, ảnh, giá, tiền tệ, version, `purchasable` (sản phẩm published và biến thể đang bán). SKU không tồn tại thì không có trong kết quả. Cổng HTTP/2 riêng, chỉ nội bộ (như inventory): máy 5011, container 8081.

## Service `cart`

4 project Clean Architecture. Chỉ dùng Redis, không có SQL. REST cổng 5005, qua gateway `/api/v1/carts/**` (anonymous, có token thì dùng).

**Khóa Redis**

```
cart:{cartId}              HASH  sku -> JSON dòng hàng
cart:meta:{cartId}         HASH  currency, updatedAt
cart:product:{productId}   SET   cartId đang có sản phẩm này
```

TTL khách 7 ngày, tài khoản 30 ngày, gia hạn mỗi lần ghi. Thêm và gộp ghi bằng `MULTI` kèm điều kiện phiên bản (BR-04 cho phép), nên bấm đồng thời không mất dữ liệu.

**Giỏ của ai**
- Có token: giỏ là `u-{userId}`, lấy từ token. `X-Cart-Id` bị bỏ qua.
- Không token: `X-Cart-Id` phải là ULID. Dạng khác (kể cả `u-...`) bị từ chối, để không đọc được giỏ của người khác.
- `POST /carts/merge` bắt buộc đăng nhập, `guestCartId` phải là ULID. Trùng SKU lấy số lượng lớn hơn; quá 50 dòng thì bỏ dòng khách thêm sau cùng; xong xóa giỏ khách.

**Thêm và sửa số lượng:** tối đa 50 dòng, mỗi dòng tối đa 10. Hỏi catalog (`purchasable`) rồi inventory (`CheckStock`); thiếu hàng trả 409 `CART_INSUFFICIENT_STOCK` kèm `available`. Inventory không trả lời: vẫn cho thêm, kèm cảnh báo. Catalog không trả lời: 503, không thêm.

**Đọc giỏ và cảnh báo**
- `PRICE_CHANGED`: `unitPrice` khác `priceAtAdd`. Chỉ đánh dấu đã xem khi gọi `?acknowledge=true` (ngăn giỏ và trang giỏ), để số đếm trên header không "nuốt" cảnh báo.
- `OUT_OF_STOCK`, `QUANTITY_REDUCED`: đọc giỏ thì hỏi `CheckStock` (timeout ngắn, lỗi thì bỏ qua cảnh báo). Còn ít hơn số trong giỏ thì giảm số lượng; còn 0 thì giữ dòng và báo hết.
- `UNAVAILABLE`: sản phẩm bị gỡ hoặc biến thể ngừng bán. Không tính vào tổng.

**Sự kiện:** nghe `catalog.product-events`, group `cart`, dùng `product-updated` (giá, tên, ảnh, còn bán) và `product-deleted`. Mỗi dòng nhớ `version`, sự kiện cũ hơn bị bỏ qua, nên xử lý lặp cũng không sao. Lỗi thì retry rồi DLQ như các service khác.

## Frontend (web)

- `proxy.ts` đặt cookie httpOnly `cid` (ULID) nếu chưa có; trình duyệt không gọi gateway trực tiếp.
- Nút "Add to cart" gọi Server Action, toast có "View cart". Số đếm trên header cập nhật ngay (`useOptimistic`).
- Ngăn giỏ (`Sheet`) và trang `/cart`: đổi số lượng, xóa, tạm tính, cảnh báo. Nút "Checkout" tắt, ghi "sắp có".
- Sau khi đăng nhập (cả đăng ký) gọi merge. Merge lỗi không chặn đăng nhập. Đăng xuất thì đổi `cid` mới.

## Chỗ khác spec (mình tự quyết, bạn xem lại)

1. Chỉ mục ngược theo **productId** thay vì SKU, vì `product-deleted` chỉ có productId.
2. Bỏ `cart:user:{userId}`: id giỏ tài khoản đã suy ra được từ userId.
3. Không nghe `price-changed`: `product-updated` đã chứa giá mới.
4. Đọc giỏ có gọi inventory, nên mục tiêu "chỉ Redis, p95 < 30ms" chỉ đúng cho phần còn lại. Muốn giữ đúng spec thì phải nghe sự kiện kho và lưu số tồn trong giỏ.

Cập nhật spec F06 theo bốn điểm này khi làm.

## Thứ tự làm (mỗi bước một đợt PR)

1. **Catalog gRPC:** proto, server, test, compose.
2. **Service cart:** API, Redis, consumer, gateway, compose; bật AOF cho Redis ở infra (hiện chưa bật).
3. **Frontend:** publish api-client, cookie, ngăn giỏ, `/cart`, merge khi đăng nhập.
4. **Giám sát:** scrape, metric `stackshop_cart_operations_total{op}`, dashboard, cảnh báo.

## Kiểm tra

Unit và integration (Redis, Kafka bằng Testcontainers; gRPC giả): AC-2 (gộp), AC-3 (409), AC-4 (đổi giá), giỏ người khác không đọc được, sự kiện cũ không đè giá mới, hai lần thêm cùng lúc không mất số. Cuối bước 3 thử trên trình duyệt: AC-1 (đóng rồi mở lại), đổi giá trong admin thì giỏ báo.

## Khi làm thì khác

- Deadline gRPC: catalog 2 giây (1 giây bị quá hạn ở lần gọi đầu khi mở kết nối), inventory 1 giây. Chưa có circuit breaker.
- Cookie `cid` do server đặt ở lần thay đổi giỏ đầu tiên, không đặt trong `proxy.ts`: khách chỉ xem thì không có cookie.
- Không dùng toast và `useOptimistic`: nút thêm hiện "Added to your cart. View cart", số trên header đổi theo phản hồi của server.
- Đăng xuất không cần đổi `cid`: gộp thành công đã xóa cookie. Nếu gộp lỗi thì cookie được giữ để lần đăng nhập sau thử lại (giỏ khách đó vẫn hiện sau khi đăng xuất).
- `proxy.ts` làm mới token cho người đã đăng nhập khi mở `/cart`. Ở trang khác, token hết hạn thì trình duyệt gọi `/api/auth/refresh` rồi thử lại, không tải lại trang.
