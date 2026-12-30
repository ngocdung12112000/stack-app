# Hoàn thiện F04: trang category, lọc thuộc tính, từ khóa phổ biến

Ngày 2026-12-30. Spec gốc: [F04](../../features/F04-product-search.md). Trạng thái: **đã duyệt**.

## Mục tiêu

Người mua vào một category thì lọc được như ở `/search` (hãng, giá, sao, thuộc tính như RAM), và khi tìm không ra thì có gợi ý từ khóa phổ biến.

## Không làm lần này

- Gom bulk event trong consumer (500 message / 1 giây): dữ liệu còn nhỏ, làm retry/DLQ phức tạp.
- Lọc còn hàng (chờ F05), sắp theo bán chạy (chờ Phase 3).
- Thanh trượt giá, drawer trên mobile, highlight tên: giữ giao diện lọc hiện có.

## Cách đã chọn cho lọc thuộc tính

| Cách | Được | Mất |
|------|------|-----|
| **A (đã chọn):** web gửi danh sách thuộc tính cần đếm | Ít code, search không phụ thuộc catalog | API có thêm tham số `facet` ngoài spec |
| B: search tự lấy schema từ catalog | API đúng y spec | Search chậm hoặc lỗi theo catalog |

## Thiết kế

**API search** (chỉ thêm, không phá client cũ; api-client 0.7.0)
- `GET /api/v1/search/products` nhận thêm `facet=<key>` lặp lại, tối đa 10 key, mỗi key `[A-Za-z0-9_]{1,40}`; sai thì 400.
- `facets.attributes = { <key>: [{ value, count }] }`, tối đa 20 giá trị mỗi key. Như facet hãng: đếm theo mọi bộ lọc trừ bộ lọc của chính nó.
- `GET /api/v1/search/popular`: 10 từ khóa được tìm nhiều nhất trong 7 ngày.

**Từ khóa phổ biến** (Redis ZSET `search:popular:{yyyyMMdd}`, tự hết hạn sau 8 ngày)
- Chỉ đếm lần tìm có kết quả, trang 1, chưa chọn bộ lọc; chữ thường, bỏ khoảng trắng thừa, tối đa 100 ký tự.
- Redis lỗi thì tìm kiếm vẫn chạy bình thường; `popular` trả danh sách rỗng.
- Từ khóa người dùng gõ sẽ hiện cho người khác: bỏ qua chuỗi có `@` hoặc từ 6 chữ số liền (email, số điện thoại).

**Web**
- `/c/[slug]` giữ URL, breadcrumb, category con; danh sách sản phẩm và cột lọc dùng chung component với `/search`. Category cố định theo đường dẫn.
- Cột lọc thuộc tính lấy từ `attributeSchema` (`filterable = true`), hiện nhãn và đơn vị; kiểu bool hiện Yes/No.
- URL giữ trạng thái: `attr.<key>=<value>`, `brand`, `minPrice`, `maxPrice`, `rating`, `sort`, `page`.
- Trang rỗng của `/search` hiện từ khóa phổ biến. Ô ⌘K hiện tên category thay vì slug.

## Hệ quả cần biết

- Trang category phụ thuộc Elasticsearch. ES lỗi thì vẫn hiện tiêu đề, category con và một thông báo lỗi.
- Trang category hết cache 60 giây, dữ liệu mới theo index.
- Chỉ lọc theo schema của chính category đang xem. Category cha không khai báo thuộc tính thì không có bộ lọc thuộc tính.

## Thứ tự

Backend (PR, merge, publish client) rồi frontend. Infra không đổi. Test trước, theo AC-3 của F04. Cuối cùng cập nhật mục 4 và 10 của spec F04.
