# La Cà Tea & Coffee — kiến trúc backend

Ứng dụng Android và website nhân viên dùng chung một ứng dụng Java 17/Spring Boot 3 và một cơ sở dữ liệu MySQL 8. Khi thu ngân xác nhận đã nhận tiền, hệ thống phải ghi khoản thu, lập hóa đơn và cho phép đơn vào hàng pha chế trong cùng một giao dịch. Vì vậy, phương án cho một quán là **ứng dụng nguyên khối chia theo mô-đun nghiệp vụ**.

Tài liệu mô tả thiết kế dự kiến. Đường dẫn công khai, quyền truy cập, nội dung sự kiện và ràng buộc lưu trữ được quy định trong các đặc tả dùng chung. [Đặc tả API](../../../../cafe-order/share-docs/API_SPEC.md) · [Thiết kế cơ sở dữ liệu](../../../../cafe-order/share-docs/DATABASE.md)

## Thành phần và kết nối

```mermaid
flowchart LR
    Android["Android của khách · giỏ hàng lưu trong Room"]
    Staff["Web React · thu ngân, pha chế, quản trị"]
    Spring["Spring Boot · REST và STOMP"]
    DB[("MySQL 8 · InnoDB")]
    Images[("Vùng lưu ảnh món")]
    FCM["Firebase Cloud Messaging"]
    Android -->|"REST /api/v1 · đăng ký STOMP qua /ws"| Spring
    Staff -->|"REST /api/v1 · đăng ký STOMP qua /ws"| Spring
    Spring -->|"Cập nhật sau khi ghi thành công"| Android
    Spring -->|"Cập nhật sau khi ghi thành công"| Staff
    Spring -->|"Giao dịch JPA và truy vấn báo cáo"| DB
    Spring -->|"Lưu và cung cấp ảnh món"| Images
    Spring -->|"Thông báo READY"| FCM
    FCM -->|"Gửi đến thiết bị đã đăng ký"| Android
```

REST xử lý lệnh và yêu cầu đọc, kể cả đọc trạng thái hiện tại khi ứng dụng kết nối lại. Android giữ giỏ nháp và khóa gửi đơn trong Room đến khi API xác nhận. POS dùng cùng dịch vụ tính giá và đặt món cho khách tại quầy. Swagger UI tại `/swagger-ui/index.html` hiển thị mô tả REST từ `/v3/api-docs`.

## Cấu trúc gói Java và trách nhiệm

Thư mục nguồn dự kiến là `backend/src/main/java/vn/laca/cafe/`. Spring bắt đầu quét từ lớp ứng dụng ở gốc này.

```text
CafeApplication.java
config/                   Cấu hình bảo mật, WebSocket, lưu trữ và dịch vụ ngoài
shared/                   Danh tính đã xác thực, đồng hồ và ánh xạ lỗi HTTP
account/                  Đăng nhập, đăng ký khách, quản lý nhân viên và vai trò
catalog/                  Thực đơn, ảnh, bàn, khuyến mãi và báo giá
order/                    Tạo đơn, điều chỉnh, pha chế và bàn giao
  web/                    Controller REST và DTO yêu cầu/phản hồi
  application/            PlaceOrder, lệnh đổi trạng thái và truy vấn đơn
  domain/                 Đơn, dòng món và điều kiện chuyển trạng thái
  persistence/            Repository JPA, khóa và truy vấn chỉ đọc
payment/                  Thu tiền tại quầy, lập và in lại hóa đơn
inventory/                Nhập, xuất và số dư nguyên liệu
notification/             Đăng ký thiết bị, phát STOMP và gửi FCM
reporting/                Doanh thu đã thu, món bán chạy và xuất Excel
```

Mỗi mô-đun chịu trách nhiệm về thao tác ghi của mình. Các mô-đun khác có thể dùng cách chia lớp như order khi cần. Controller kiểm tra đầu vào và ánh xạ DTO. Dịch vụ ứng dụng kiểm tra quyền và mở giao dịch. Repository đọc hoặc khóa bản ghi và trả dữ liệu cần cho nghiệp vụ.

| Mô-đun | Dữ liệu phụ trách | Cách mô-đun khác sử dụng |
| --- | --- | --- |
| Tài khoản | `roles`, `accounts` | Xác định tài khoản đang hoạt động, vai trò và tên thu ngân. REST và STOMP dùng cùng danh tính. |
| Thực đơn | `categories`, `menu_items`, `sizes`, `item_variants`, `toppings`, `item_toppings`, `dining_tables`, `promotions` | Tính giá cho các lựa chọn, bàn và khuyến mãi hợp lệ. Báo giá và tạo đơn gọi cùng dịch vụ tính tiền. |
| Đơn hàng | `orders`, `order_lines`, `order_line_toppings`, `order_events` | Cung cấp dữ liệu bất biến tại lúc bán, thao tác khóa đơn và đánh dấu đã trả. Truy vấn pha chế trả phiếu đã thanh toán theo thứ tự đặt. |
| Thanh toán | `payments`, `invoices` | Phối hợp với dịch vụ đơn hàng để thu tiền trong một giao dịch. In lại từ khoản thu, hóa đơn và chi tiết đơn gốc. |
| Kho | `ingredients`, `stock_documents`, `stock_lines` | Tính số dư từ phiếu nhập và phiếu xuất thủ công đã ghi sổ. Pha chế không tự trừ nguyên liệu. |
| Thông báo | `device_tokens` | Nhận sự kiện đơn và khoản thu đã ghi thành công, xác định nơi nhận hợp lệ rồi gửi qua STOMP hoặc FCM. |
| Báo cáo | Các truy vấn chỉ đọc trên khoản thu, dòng món và món theo cỡ | Cung cấp cùng kết quả cho phản hồi JSON và tệp Excel. |

Lệnh liên mô-đun gọi dịch vụ ứng dụng công khai, truyền ID và đối tượng giá trị. Ví dụ, dịch vụ thanh toán gọi dịch vụ đơn để khóa đơn và đánh dấu đã trả trong giao dịch hiện tại. Mô-đun đơn tự quyết định điều kiện nhận pha. Báo cáo có thể kết hợp nhiều bảng để đọc, còn quyền ghi vẫn thuộc mô-đun phụ trách.

## Xử lý yêu cầu và phạm vi giao dịch

Spring Security kiểm tra chữ ký JWT, hạn dùng, vai trò hiện tại và trạng thái tài khoản. Với CUSTOMER, truy vấn đơn phải lọc theo ID khách lấy từ danh tính đã xác thực. Mã đơn công khai dùng cho nhân viên tra cứu. Khách biết mã đơn vẫn phải qua kiểm tra quyền sở hữu. Bộ xử lý ngoại lệ trả lỗi HTTP theo dạng `{code,message,details}`.

| Nghiệp vụ | Giao dịch và cách xử lý lỗi |
| --- | --- |
| Đặt món | Kiểm tra quyền. Tra theo người tạo và Idempotency-Key trước khi tính lại giá. Cùng nội dung thì trả đơn gốc, khác nội dung thì trả 409. Với yêu cầu mới, kiểm tra lựa chọn và báo giá đã xác nhận rồi ghi đơn, tên/giá của từng dòng món và phần thêm, cùng sự kiện PLACED. Nếu hai yêu cầu tranh cùng khóa, hoàn tác giao dịch thua rồi đọc bản ghi thắng trong giao dịch mới. |
| Thu tiền tại quầy | CASHIER gọi dịch vụ thanh toán. Trong một phương thức `@Transactional`, khóa đơn theo khóa chính, kiểm tra PLACED/UNPAID và tổng đã lưu, ghi khoản thu, lập hóa đơn và đánh dấu PAID. Ràng buộc duy nhất trên payments.order_id ngăn thu trùng. Yêu cầu gửi lại hợp lệ trả hóa đơn cũ cùng thu ngân và thời gian gốc. |
| Pha chế hoặc giao món | Khóa đơn, kiểm tra người thao tác và trạng thái, cập nhật đơn và ghi sự kiện trong cùng giao dịch. BARISTA xử lý PLACED/PAID → PREPARING → READY. CASHIER xử lý READY → COMPLETED. Lần nhận pha cạnh tranh đến sau gặp 409 ORDER_STATE_CONFLICT. |
| Hủy hoặc thay đơn | CASHIER khóa đơn PLACED/UNPAID. Ghi lý do và sự kiện hủy. Khi thay đơn, tạo đơn mới liên kết trong cùng giao dịch. Thay thất bại thì đơn gốc vẫn mở. Hủy và thu tiền dùng cùng khóa trên đơn. |
| Ghi sổ kho | ADMIN ghi chứng từ và mọi dòng cùng lúc. Khóa nguyên liệu theo ID tăng dần, kiểm tra số dư hiện tại trước khi xuất. Nếu tồn sẽ âm, hoàn tác cả chứng từ. |

**Giả định cần quán xác nhận.** Bắt đầu pha sau khi thu đủ tiền tại quầy. Chỉ cho sửa hoặc hủy khi đơn còn PLACED/UNPAID. Trạng thái đơn và trạng thái thanh toán được lưu ở hai trường riêng.

## Ví dụ hai ly cà phê từ Android đến bàn giao

Đơn thử LC-00042 gồm hai ly giá 30.000 đồng/ly. Các đường dẫn REST trong sơ đồ lược bỏ tiền tố chung `/api/v1`.

```mermaid
sequenceDiagram
    participant A as Android
    participant S as Spring Boot
    participant D as MySQL
    participant P as Thu ngân (POS)
    participant B as Nhân viên pha chế
    participant F as FCM
    A->>S: POST /orders/quote cho hai ly
    S-->>A: Báo giá 60.000 đồng
    A->>S: POST /orders kèm expectedQuote và Idempotency-Key
    S->>D: Ghi PLACED/UNPAID, chi tiết lúc đặt và sự kiện
    S-->>A: 201, mã đơn LC-00042
    S-->>P: STOMP ORDER_PLACED sau khi ghi
    P->>S: Tra LC-00042 và gọi POST /orders/42/payments
    S->>D: Khóa đơn, ghi khoản thu, hóa đơn và PAID
    S-->>P: Hóa đơn 60.000 đồng
    S-->>B: STOMP PAYMENT_RECORDED sau khi ghi
    B->>S: GET /preparation/orders rồi POST /orders/42/start
    S->>D: Ghi PREPARING và sự kiện tương ứng
    B->>S: POST /orders/42/ready
    S->>D: Ghi READY và sự kiện tương ứng
    S-->>A: STOMP ORDER_STATUS_CHANGED sau khi ghi
    S-->>P: STOMP ORDER_STATUS_CHANGED sau khi ghi
    S->>F: ORDER_READY kèm ID sự kiện đã lưu
    F-->>A: Thông báo để mở đơn 42
    A->>S: GET /orders/42 khi mở thông báo hoặc kết nối lại
    S-->>A: Trạng thái đơn và thanh toán hiện tại
    P->>S: POST /orders/42/complete sau khi giao món
    S->>D: Ghi COMPLETED và sự kiện tương ứng
    S-->>P: Đơn đã hoàn tất
```

### Phân quyền nhận tin và khôi phục kết nối

Xác thực khung STOMP CONNECT tại `/ws`, gắn tài khoản làm danh tính của phiên và kiểm tra quyền từng SUBSCRIBE. Khách nhận cập nhật của chính mình qua `/user/queue/orders`. Thu ngân đăng ký `/topic/pos/orders`. Pha chế đăng ký `/topic/preparation/orders`, nơi đơn xuất hiện sau khi giao dịch thu tiền thành công. Đóng phiên hết hạn và từ chối lệnh ghi của ứng dụng vào đích của bộ chuyển tin.

Dùng bộ lắng nghe giao dịch Spring ở giai đoạn `AFTER_COMMIT` để chuyển sự kiện đã ghi sang mô-đun thông báo. Dùng ID sự kiện đơn hoặc khoản thu đã lưu để tạo ID sự kiện ổn định. Chỉ lên lịch báo khách sau khi chuyển sang READY thành công. Kiểm tra chủ thiết bị lúc gửi, bỏ qua khách chưa đăng ký thiết bị. Giao dịch đã hoàn tác không tạo thông báo.

Với một phiên bản máy chủ, việc phát STOMP và FCM có thể bị gián đoạn. Nếu tiến trình dừng giữa lúc ghi và lúc phát, thông báo có thể bị mất. Khi kết nối mới hoặc kết nối lại, ứng dụng đăng ký trước, rồi đọc trạng thái qua REST theo quyền. Gộp sự kiện trùng ID. Ghi ID sự kiện để chẩn đoán lỗi gửi. Lỗi gửi phải độc lập với lệnh đã ghi và hóa đơn.

## Báo cáo và đối soát

Với báo cáo ADMIN, đổi khoảng ngày địa phương (gồm cả hai ngày) theo Asia/Ho_Chi_Minh sang khoảng UTC gồm đầu và loại cuối. Lọc `payments.paid_at` trong khoảng đó, thêm bộ lọc thu ngân nếu có. Màn hình JSON và tệp Apache POI dùng chung dịch vụ báo cáo. Đếm số đơn đã trả và cộng tiền từ các dòng khoản thu. Truy vấn món bán chạy riêng bằng cách nối dòng món của đơn đã trả và cộng số lượng theo món.

Nếu trong kỳ chỉ thu đơn LC-00042 thì MySQL, màn hình và Excel đều phải ghi **một khoản thu 60.000 đồng**. Thu ngân thứ hai gửi đúng số tiền sẽ nhận hóa đơn đầu tiên. Tổng tiền lấy từ khoản thu đã lưu nên vẫn đúng sau khi đổi công thức, đổi giá hoặc khi món có nhiều phần thêm.

## Đóng gói và cấu hình vận hành

| Thành phần | Phương án triển khai |
| --- | --- |
| Điểm truy cập công khai | Docker Compose chạy Nginx, JAR Spring Boot trong container Java 17 và MySQL 8. Nginx phục vụ bản React đã biên dịch qua HTTPS, chuyển tiếp API cùng đường dẫn Swagger và các tiêu đề nâng cấp WebSocket cho /ws. Android dùng cùng địa chỉ API công khai. |
| Cơ sở dữ liệu | Gắn vùng dữ liệu MySQL có tên. Chạy Flyway từ `backend/src/main/resources/db/migration/` trước khi nhận lưu lượng, rồi kiểm tra ánh xạ JPA. Đưa đơn mẫu vào cấu hình phát triển/kiểm thử. Sao lưu MySQL và kiểm tra phục hồi bằng số đơn, số hóa đơn. |
| Ảnh món | Gắn vùng lưu bền vững riêng vào container API. Giải mã và kiểm tra ảnh, lưu bằng khóa do hệ thống sinh rồi ghi khóa mới vào món. Cung cấp URL công khai qua proxy. Sau khi giao dịch thành công, xóa tệp cũ nếu hết tham chiếu. Nếu cập nhật cơ sở dữ liệu thất bại thì ảnh cũ vẫn truy cập được. Sao lưu vùng ảnh cùng thực đơn. |
| Môi trường | Dùng Spring profile cho máy phát triển, kiểm thử và triển khai. Cấp thông tin kết nối dữ liệu, khóa ký JWT, nguồn web được phép, thư mục/URL ảnh và thông tin Firebase lúc chạy. Phiên cơ sở dữ liệu dùng UTC, ranh giới ngày báo cáo dùng Asia/Ho_Chi_Minh. Giữ bí mật ngoài kho mã và nhật ký. |
| Dịch vụ phụ thuộc | Một phiên bản API dùng bộ chuyển tin STOMP trong tiến trình Spring. MySQL chỉ mở trong mạng triển khai. Hệ thống sẵn sàng khi kết nối được cơ sở dữ liệu và chạy xong Flyway. Khi FCM gián đoạn, việc bán hàng và pha chế vẫn tiếp tục. |

Kiểm tra ba tình huống trên MySQL: hai lần thu đồng thời chỉ có một hóa đơn, hai người nhận pha chỉ có một sự kiện PREPARING, và Android ngắt kết nối trước READY vẫn lấy lại được trạng thái mới nhất qua REST.
