# La Cà Tea & Coffee — thiết kế cơ sở dữ liệu

API Spring Boot quản lý cơ sở dữ liệu MySQL 8 cho một quán. Android và website nhân viên đọc, ghi cùng dữ liệu thực đơn, đơn hàng và thanh toán qua API. Thu ngân tra đơn Android theo mã công khai và ghi nhận tiền đúng một lần. Đơn xuất hiện trong hàng pha chế sau khi giao dịch thu tiền thành công.

**Giả định cần giảng viên xác nhận.** Thu tiền trước khi pha chế và chỉ cho sửa hoặc hủy trước khi thu. Để sửa đơn chưa thanh toán, thu ngân hủy đơn gốc và tạo đơn thay thế. Hai đơn có mã và lịch sử riêng. Thông tin quán đã công bố có trong [hồ sơ quán](../../../cafe-order/frontend/public/brand/cafe.json). Tên món, giá và mã trong ví dụ là dữ liệu thử.

## Quy ước lưu trữ

- Dùng InnoDB, `utf8mb4`, định danh snake_case và Spring Data JPA. Tên khóa ngoại, ràng buộc kiểm tra, khóa duy nhất và chỉ mục bắt đầu lần lượt bằng `fk_`, `ck_`, `uq_` và `ix_`, sau đó là tên bảng và mục đích. Dùng MySQL từ 8.0.16 để cơ sở dữ liệu thực thi `CHECK`. [Tài liệu MySQL](https://dev.mysql.com/doc/refman/8.0/en/create-table-check-constraints.html)
- Trong bảng mô tả, `id PK` là `BIGINT PRIMARY KEY AUTO_INCREMENT`. Khóa ngoại dùng đúng kiểu SQL của khóa cha. `ref(table)` trỏ đến khóa chính của bảng. Khóa chính ghép ghi rõ từng cột. Mọi cột đều `NOT NULL` trừ cột đánh dấu `?`.
- `money` là `DECIMAL(15,0) CHECK (value >= 0)`, tính bằng đồng nguyên và ánh xạ sang `BigDecimal` trong Java. `time` là `DATETIME(6)` theo UTC. Ghi UTC tại biên API và cấu hình thống nhất cho phiên cơ sở dữ liệu lẫn kết nối JPA. `flag` là `BOOLEAN` chỉ nhận 0 hoặc 1. Các tập giá trị `ENUM` dưới đây là tập đóng và được ánh xạ theo tên.
- Tạo chỉ mục riêng cho khóa ngoại nếu chưa được bao phủ bởi các cột đầu của chỉ mục hiện có. Dùng `ON DELETE RESTRICT` với bản ghi đang được tham chiếu. Dùng `is_active` để khóa tài khoản hoặc ngừng sử dụng mục trong thực đơn. Xử lý riêng việc xóa token FCM hết hiệu lực. Lưu lịch sử đơn, khoản thu, hóa đơn và chứng từ kho.
- Dữ liệu thực đơn và tài khoản theo dạng chuẩn ba. Bảng liên kết mô tả các lựa chọn hợp lệ. Đơn và hóa đơn lưu tên, giá trị tại thời điểm bán, kể cả khi thực đơn hoặc thông tin quán thay đổi.

## Quan hệ giữa các thực thể

```mermaid
erDiagram
  roles ||--o{ accounts : "cấp vai trò"
  accounts ||--o{ device_tokens : "đăng ký"
  categories ||--o{ menu_items : "phân nhóm"
  menu_items ||--o{ item_variants : "có lựa chọn"
  sizes ||--o{ item_variants : "xác định cỡ"
  menu_items ||--o{ item_toppings : "cho phép"
  toppings ||--o{ item_toppings : "là phần thêm"
  accounts ||--o{ orders : "tạo"
  accounts o|--o{ orders : "sở hữu"
  dining_tables o|--o{ orders : "phục vụ"
  promotions o|--o{ orders : "giảm giá"
  orders o|--o| orders : "thay thế"
  orders ||--|{ order_lines : "gồm"
  item_variants ||--o{ order_lines : "định giá cho"
  order_lines ||--o{ order_line_toppings : "gồm"
  toppings ||--o{ order_line_toppings : "được chọn trong"
  orders ||--|{ order_events : "ghi nhận"
  accounts ||--o{ order_events : "thực hiện"
  orders ||--o| payments : "được thanh toán qua"
  accounts ||--o{ payments : "thu"
  payments ||--|| invoices : "lập"
  accounts ||--o{ stock_documents : "ghi sổ"
  stock_documents ||--|{ stock_lines : "gồm"
  ingredients ||--o{ stock_lines : "được kê trên"
```

## Mô tả các bảng

### Tài khoản và thiết bị

| Bảng | Cột | Khóa, ràng buộc và chỉ mục |
| --- | --- | --- |
| `roles` | `code VARCHAR(16) PK` | Khởi tạo CUSTOMER, CASHIER, BARISTA, ADMIN. Mỗi tài khoản có một vai trò. |
| `accounts` | `id PK, role_code ref(roles), login VARCHAR(120), display_name VARCHAR(120), password_hash VARCHAR(255), is_active flag, created_at time` | Tên đăng nhập sau chuẩn hóa là duy nhất. Chỉ mục (role_code, is_active). Lưu mật khẩu dưới dạng mã băm của Spring Security. Khách và nhân viên dùng chung cơ chế xác thực, phân quyền theo vai trò. |
| `device_tokens` | `id PK, account_id ref(accounts), token VARBINARY(2048), updated_at time` | Dãy byte của token là duy nhất trên mọi tài khoản. Lập chỉ mục account_id. Khi đăng ký đã xác thực, nếu đổi tài khoản thì chuyển token sang tài khoản mới trong một giao dịch. Khi đăng xuất, xóa đúng cặp tài khoản/token. Loại token không hợp lệ theo phản hồi FCM. |

### Thực đơn, bàn và khuyến mãi

| Bảng | Cột | Khóa, ràng buộc và chỉ mục |
| --- | --- | --- |
| `categories` | `id PK, name VARCHAR(100), is_active flag` | Tên là duy nhất. |
| `menu_items` | `id PK, category_id ref(categories), name VARCHAR(140), description TEXT?, image_key VARCHAR(512)?, is_active flag, is_available flag` | Cặp (category_id, name) là duy nhất. Chỉ mục (category_id, is_active, is_available). Lưu đường dẫn ảnh hoặc khóa của nhà cung cấp. Khi tạm hết món, đặt is_available bằng 0. |
| `sizes` | `id PK, label VARCHAR(40), is_active flag` | Nhãn kích cỡ là duy nhất. Món chỉ có một giá dùng một cỡ tiêu chuẩn. |
| `item_variants` | `id PK, item_id ref(menu_items), size_id ref(sizes), price money, is_active flag` | Cặp (item_id, size_id) là duy nhất. Giá là toàn bộ giá một ly theo cỡ đó. |
| `toppings` | `id PK, name VARCHAR(100), price money, is_active flag` | Tên là duy nhất. Giá tính cho một phần thêm được chọn trên mỗi ly. |
| `item_toppings` | `item_id ref(menu_items), topping_id ref(toppings)` | Khóa chính (item_id, topping_id). Mỗi dòng cho phép dùng một phần thêm với một món cụ thể. |
| `dining_tables` | `id PK, code VARCHAR(20), is_active flag` | Mã bàn là duy nhất. Đơn dùng tại quán chọn một bàn đang hoạt động. Một bàn có thể phục vụ nhiều đơn. |
| `promotions` | `id PK, code VARCHAR(40), label VARCHAR(120), kind ENUM(FIXED,PERCENT), value DECIMAL(15,2), starts_at time, ends_at time, is_active flag` | Mã là duy nhất. Kiểm tra starts_at < ends_at và value > 0. PERCENT tối đa 100, FIXED tính bằng VND nguyên. Chỉ mục (is_active, starts_at). Giả định mỗi đơn dùng tối đa một khuyến mãi cho toàn đơn, kiểm tra tại lúc đặt theo khoảng [starts_at, ends_at). |

### Đơn hàng, khoản thu và hóa đơn

| Bảng | Cột | Khóa, ràng buộc và chỉ mục |
| --- | --- | --- |
| `orders` | `id PK, order_code VARCHAR(20), source ENUM(ANDROID,POS), created_by ref(accounts), customer_id ref(accounts)?, request_key BINARY(16), request_hash BINARY(32), service_mode ENUM(DINE_IN,TAKEAWAY), table_id ref(dining_tables)?, table_code_snapshot VARCHAR(20)?, replaces_order_id ref(orders)?, status ENUM(PLACED,PREPARING,READY,COMPLETED,CANCELLED), payment_status ENUM(UNPAID,PAID), promotion_id ref(promotions)?, promotion_label VARCHAR(120)?, subtotal money, discount money, total money, created_at time` | Ba ràng buộc duy nhất áp dụng riêng cho order_code, cặp (created_by, request_key) và replaces_order_id. Kiểm tra discount <= subtotal và total = subtotal - discount. Chỉ mục (customer_id, created_at, id) cho lịch sử và (status, payment_status, created_at, id) cho hàng pha chế. Xem thêm quy tắc bên dưới. |
| `order_lines` | `id PK, order_id ref(orders), variant_id ref(item_variants), item_name VARCHAR(140), size_label VARCHAR(40), base_unit_price money, quantity INT, note VARCHAR(255)?` | Kiểm tra quantity > 0. Chỉ mục (order_id, id). Các ly trên cùng dòng có lựa chọn giống nhau. Tách dòng khi khác phần thêm hoặc ghi chú. |
| `order_line_toppings` | `line_id ref(order_lines), topping_id ref(toppings), topping_name VARCHAR(100), unit_price money` | Khóa chính (line_id, topping_id). Mỗi loại phần thêm chỉ được chọn một lần trên mỗi ly thuộc dòng đó. |
| `order_events` | `id PK, order_id ref(orders), status ENUM(PLACED,PREPARING,READY,COMPLETED,CANCELLED), actor_id ref(accounts), occurred_at time, reason VARCHAR(255)?` | Cặp (order_id, status) là duy nhất vì vòng đời chỉ tiến về trước. Chỉ mục (order_id, id) dùng cho lịch sử. Lý do hủy phải có nội dung. |
| `payments` | `id PK, order_id ref(orders), cashier_id ref(accounts), amount money, paid_at time` | order_id là duy nhất để mỗi đơn chỉ có một lần thu đủ tiền. Chỉ mục (paid_at, id) cho doanh thu và (cashier_id, paid_at) cho báo cáo theo thu ngân. Mỗi dòng biểu thị một khoản thu đã xác nhận tại quầy. |
| `invoices` | `payment_id ref(payments) PK, invoice_no VARCHAR(30), shop_name VARCHAR(160), shop_address VARCHAR(255), cashier_name VARCHAR(120)` | invoice_no là duy nhất. Thời điểm lập và số tiền lấy từ khoản thu. Chi tiết món, phần thêm, bàn và giảm giá lấy từ dữ liệu bất biến của đơn liên kết. In lại dùng đúng số hóa đơn ban đầu. |

Áp dụng thêm các ràng buộc sau cho `orders`.

- Với ANDROID, customer_id phải có giá trị và bằng created_by. Với POS, thu ngân có thể để customer_id là null cho khách vãng lai. Dịch vụ kiểm tra vai trò đang hoạt động của người tạo và quyền sở hữu khi khách đọc đơn.
- DINE_IN yêu cầu đủ hai trường của bàn. TAKEAWAY yêu cầu cả hai là null. ID và nhãn khuyến mãi phải cùng có giá trị hoặc cùng null. Khi không áp dụng khuyến mãi, discount bằng 0.
- Đơn mới bắt đầu ở PLACED/UNPAID. PREPARING, READY và COMPLETED yêu cầu PAID. CANCELLED yêu cầu UNPAID. Phải khóa bản ghi và kiểm tra **bước chuyển từ trạng thái cũ**. Chỉ kiểm tra giá trị mới sẽ không bảo đảm đúng trình tự.

### Kho nguyên liệu cơ bản

| Bảng | Cột | Khóa, ràng buộc và chỉ mục |
| --- | --- | --- |
| `ingredients` | `id PK, name VARCHAR(120), base_unit VARCHAR(16), is_active flag` | Tên là duy nhất. Gán một đơn vị cơ sở như g, ml hoặc cái. Cố định đơn vị sau lần ghi sổ đầu tiên. |
| `stock_documents` | `id PK, document_no VARCHAR(30), kind ENUM(RECEIPT,ISSUE), posted_by ref(accounts), posted_at time, note VARCHAR(255)?` | document_no là duy nhất. Chỉ mục (posted_at, id). RECEIPT là phiếu nhập. ISSUE ghi lượng xuất dùng hoặc hao hụt thủ công. |
| `stock_lines` | `document_id ref(stock_documents), ingredient_id ref(ingredients), quantity DECIMAL(14,3)` | Khóa chính (document_id, ingredient_id). Kiểm tra quantity > 0. Chỉ mục (ingredient_id, document_id) dùng để tra sổ nguyên liệu. |

Tồn kho bằng tổng nhập trừ tổng xuất, theo đơn vị cơ sở của nguyên liệu. Ghi đầu phiếu và mọi dòng trong cùng giao dịch. Khi nhiều phiếu tác động cùng nguyên liệu, khóa theo thứ tự ID tăng dần và đọc sổ hiện tại trước khi cho xuất. Từ chối nếu số dư sau xuất sẽ âm. Khi điều chỉnh, lập phiếu bù mới. Kho cơ bản ghi nhận xuất thủ công.

## Ghi dữ liệu, gửi lại yêu cầu và phát thông báo

| Thao tác | Quy tắc giao dịch |
| --- | --- |
| Đặt món | Xác thực, yêu cầu ít nhất một dòng món, đọc nhất quán lựa chọn và khuyến mãi. Kiểm tra còn bán, số lượng dương và phần thêm hợp lệ. Tính lại giá trên máy chủ. Nếu khác báo giá đã gửi, trả báo giá mới để xác nhận. Ghi đơn, chi tiết từng món và phần thêm tại lúc bán cùng sự kiện PLACED trong một giao dịch. |
| Gửi lại yêu cầu tạo | POS hoặc Android lưu UUID request_key cho lần gửi. Băm nội dung đã chuẩn hóa bằng SHA-256. Cùng người tạo đã xác thực, khóa và mã băm thì trả đơn gốc, kể cả sau khi đổi thực đơn. Khác nội dung thì báo xung đột. Nếu hai yêu cầu tranh khóa duy nhất, hoàn tác giao dịch thua rồi đọc bản ghi thắng trong giao dịch mới. |
| Sửa hoặc hủy | Thu ngân khóa đơn và kiểm tra PLACED/UNPAID. Khi hủy, ghi CANCELLED và sự kiện cùng lúc. Khi sửa, tạo thêm đơn thay thế tham chiếu đơn gốc trong cùng giao dịch. Nếu đơn mới không hợp lệ, đơn gốc vẫn mở. Trả kết quả cũ cho yêu cầu thay đơn gửi lại với đúng khóa và nội dung. |
| Thu tiền tại quầy | Trong một giao dịch Spring, khóa đơn theo khóa chính bằng SELECT FOR UPDATE. Nếu đã trả và đúng tiền, trả hóa đơn đã lưu. Nếu lệch tiền, báo lỗi. Với khoản thu mới, yêu cầu PLACED/UNPAID, quyền thu ngân và amount = total. Ghi khoản thu, hóa đơn và cập nhật payment_status thành PAID. Một bước lỗi thì hoàn tác cả ba. Ràng buộc duy nhất trên order_id bảo vệ cả khi chèn đồng thời. |
| Pha chế và giao món | Nhân viên pha chế khóa đơn PLACED/PAID, chuyển thành PREPARING, sau đó báo READY. Sau khi bàn giao, thu ngân chuyển READY sang COMPLETED. Cập nhật đơn và ghi sự kiện có người thực hiện, thời gian trong cùng giao dịch. Nếu nhân viên thứ hai gửi thao tác dựa trên trạng thái cũ, trả trạng thái hiện tại. |
| Thông báo | Phát cập nhật STOMP theo quyền sau khi giao dịch thành công. ID sự kiện READY đã ghi dùng để nhận diện thông báo FCM của khách sở hữu đơn Android. Khi gửi lại, dùng cùng ID để ứng dụng loại thông báo trùng. Khi nối lại hoặc mở thông báo, đọc trạng thái qua REST. Dù gửi thông báo thất bại, hai ứng dụng vẫn truy cập được đơn đã lưu. |

Thành tiền từng dòng bằng số lượng nhân với tổng của đơn giá cơ bản và đơn giá các phần thêm. Cộng các dòng thành subtotal. Với khuyến mãi phần trăm, làm tròn giảm giá một lần trên toàn đơn đến đồng nguyên theo HALF_UP. Giới hạn cả hai loại giảm giá ở mức subtotal. Ghi discount và total trước khi kết thúc giao dịch. Khi thu tiền, dùng tổng đã lưu.

## Ví dụ và báo cáo

Khách đã đăng nhập trên Android đặt mang đi hai ly cà phê cỡ tiêu chuẩn. Mã công khai giả định là `LC-00042`. Bảng chỉ trình bày các trường liên quan.

| Bản ghi | Lúc đặt | Tại quầy và sau đó |
| --- | --- | --- |
| orders #42 | ANDROID, TAKEAWAY, PLACED/UNPAID, subtotal 60.000, discount 0, total 60.000 | PLACED/PAID vào hàng đợi, sau đó PREPARING → READY → COMPLETED. |
| order_lines | order_id 42, Cà phê, Tiêu chuẩn, quantity 2, base_unit_price 30.000, không có phần thêm | Khi đổi giá thực đơn rồi in lại, vẫn giữ tên và giá lúc đặt. |
| payments và invoices | Chưa có dòng cho đơn 42 | Một khoản thu 60.000 đồng và một hóa đơn, kể cả khi thu ngân xác nhận hai lần. |
| order_events | Một sự kiện PLACED | Mỗi lần chuyển trạng thái pha chế/bàn giao có một sự kiện. Thời điểm thu tiền lấy từ bản ghi khoản thu. |

**Doanh thu.** Biểu đồ Recharts và tệp Apache POI dùng cùng truy vấn khoản thu và khoảng thời gian. API đổi khoảng ngày kinh doanh theo Asia/Ho_Chi_Minh sang UTC một lần. Lấy từ đầu ngày đầu tiên đến trước đầu ngày ngay sau ngày cuối. Đơn đặt hôm qua nhưng trả tiền hôm nay thuộc doanh thu hôm nay.

```sql
SELECT COUNT(*) AS paid_orders, COALESCE(SUM(amount), 0) AS revenue_vnd
FROM payments
WHERE paid_at >= :from_utc AND paid_at < :until_utc;
```

Báo cáo ca lọc theo giờ của ca và cashier_id. Để xếp món bán chạy, nối khoản thu đã lọc với order_lines qua order_id và item_variants qua variant_id, nhóm theo item_id và cộng số lượng từng dòng. Tính riêng tổng tiền từ payments để nhiều dòng món hoặc phần thêm không làm nhân doanh thu. Tính năng gợi ý tùy chọn dùng lịch sử đã trả của chính khách, hoặc món bán chạy cho khách mới, chỉ lấy món đang bán.

## Lưu trữ trên Android, cập nhật cấu trúc và nghiệm thu

- Room lưu giỏ và bộ nhớ đệm thực đơn trên thiết bị. Gắn giỏ và khóa yêu cầu đang chờ với khách đang đăng nhập. Sau khi hết thời gian chờ, gửi lại đúng yêu cầu trước khi xóa giỏ. MySQL ghi đơn khi API chấp nhận thành công.
- Quy ước đề xuất: đặt SQL Flyway trong `backend/src/main/resources/db/migration/`, bắt đầu bằng `V1__create_catalog_and_accounts.sql`, tiếp theo là đơn/thanh toán và kho. Khởi tạo bốn mã vai trò trước khi thêm tài khoản. Dùng JPA để kiểm tra cấu trúc. Khi sửa, thêm bản cập nhật mới và thử nâng cấp trên bản sao đã phục hồi.
- Tách dữ liệu giả lập khỏi các bản cập nhật cho hệ thống thật. Đề bài yêu cầu 8 danh mục, 50 món có cỡ/phần thêm, 20 bàn, 200 khách và 500 đơn trải trên 30 ngày. Bao gồm khách vãng lai POS, đơn Android, đơn chưa trả/đã hủy, đơn giảm giá và khoản thu sát nửa đêm địa phương.
- Nghiệm thu: thu đồng thời trên đơn mẫu chỉ có một khoản thu, một hóa đơn và 60.000 đồng doanh thu. Hủy đồng thời với thu tiền chỉ có thể cho đơn đã hủy chưa trả hoặc đơn đã trả có hóa đơn. Hai người nhận pha chỉ tạo một sự kiện PREPARING. Ngừng bán món vẫn in được hóa đơn cũ. Màn hình và Excel cùng tổng khi lọc cùng kỳ.
