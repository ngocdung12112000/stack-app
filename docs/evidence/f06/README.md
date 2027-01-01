# F06 Shopping cart: test evidence (2027-01-01, local compose)

Storefront build on :3000, gateway and services from `docker compose`. Test data only.

| File | What it shows | Criterion |
|------|---------------|-----------|
| 01-khach-them-vao-gio.jpg | A guest adds an item; the header shows 1 | US-06.1 |
| 02-ngan-gio-hang.jpg | Cart drawer | US-06.2 |
| 03-trang-gio-hang-AC1-giu-sau-tai-lai.jpg | Quantity 2 kept after a full page load | AC-1 |
| 04-AC2-gop-gio-khi-dang-ky.jpg | The guest cart is there after registering | AC-2 |
| 05-AC4-canh-bao-doi-gia.jpg | Price changed in the admin app, the cart says so | AC-4 |
| 06-AC3-giam-so-luong-khi-con-1.jpg | One left in stock: quantity reduced | AC-3 |
| 07-AC3-het-hang.jpg | Out of stock: kept in the cart, not counted | AC-3 |
| 08-xoa-mon-gio-trong.jpg | Item removed, empty cart | US-06.2 |
| 09-grafana-dashboard-gio-hang.jpg | Cart dashboard fed by real traffic; promtool tests of the alerts pass | monitoring |
| api-checks.txt | API checks through the gateway, including a Redis restart | AC-1, AC-2 |

Not covered here: merging into a user cart that already has the same SKU (larger quantity wins) is
covered by the API checks and integration tests. AC-5 (clear after payment) needs Phase 3.
