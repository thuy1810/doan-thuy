# La Cà Tea & Coffee — đặc tả API phiên bản 1

Ứng dụng Android viết bằng Kotlin và website nhân viên viết bằng React dùng chung API Spring Boot. Ví dụ xuyên suốt mô tả hai ly cà phê từ giỏ hàng Android đến hóa đơn in tại quầy. Tên món, giá và ID trong ví dụ là dữ liệu kiểm thử. Mô hình lưu trữ và phạm vi giao dịch được quy định trong [thiết kế cơ sở dữ liệu](DATABASE.md).

**Giả định cần xác nhận với quán.** Thu ngân thu đủ tiền trước khi pha chế. Chỉ đơn mới đặt và chưa thanh toán mới được hủy hoặc thay thế. Trong toàn bộ API, đơn hàng và thanh toán có hai trường trạng thái riêng.

## Quy ước HTTP

| Nội dung | Quy ước |
| --- | --- |
| Địa chỉ và định dạng | Các đường dẫn REST bên dưới tính từ `/api/v1`. Gửi `application/json` mã hóa UTF-8, trừ khi API có quy định riêng. Phản hồi thành công chứa trực tiếp tài nguyên. Phản hồi 204 có thân rỗng. |
| Định danh | ID lưu bằng BIGINT được truyền dưới dạng **chuỗi chữ số thập phân** trong JSON và tham số đường dẫn. Xử lý mã đơn công khai và số hóa đơn như chuỗi nguyên vẹn. Tên trường dùng camelCase, giá trị enum viết hoa. |
| Tiền và thời gian | Giá, giảm giá và tổng tiền là số nguyên VND. Số lượng tồn kho và giá trị khuyến mãi là chuỗi biểu diễn số thập phân. Thời điểm dùng ISO 8601 theo UTC với hậu tố Z. Ngày kinh doanh dùng YYYY-MM-DD theo Asia/Ho_Chi_Minh. |
| Phân trang | Danh sách trả `{items, page, size, totalElements}`. page bắt đầu từ 0, mặc định 0. size mặc định 20, từ 1 đến 100. Lịch sử xếp mới trước, hàng đợi xếp theo lúc đặt cũ trước, thực đơn theo tên, danh sách khác theo ID trừ khi có quy định riêng. Nếu bằng nhau, xếp theo ID. Mảng lồng và chuỗi số liệu báo cáo không phân trang. |
| Đầu vào và lỗi | Trường bỏ qua khi PATCH giữ giá trị cũ. Chỉ trường được ghi rõ mới nhận null. Từ chối trường ghi ngoài đặc tả, kể cả role do ứng dụng gửi lúc đăng ký hoặc status khi tạo đơn. Lỗi có dạng `{code,message,details}`, details là đối tượng. Ứng dụng xử lý theo code. |
| Xác thực | Gửi `Authorization: Bearer <accessToken>` với REST cần bảo vệ. Kiểm tra chữ ký và hạn JWT, rồi kiểm tra tài khoản còn hoạt động và vai trò hiện tại. Khi hết hạn, đăng nhập lại. Khi đăng xuất, hủy đăng ký token FCM của thiết bị trong lúc phiên còn xác thực, sau đó xóa access token cục bộ. |
| Phân quyền | Có bốn vai trò CUSTOMER, CASHIER, BARISTA và ADMIN. “Chủ đơn” là CUSTOMER đã xác thực có ID bằng customerId của đơn. ADMIN đọc dữ liệu quản trị. Thu tiền và giao món cần CASHIER. Pha chế cần BARISTA. |

| HTTP | Mã lỗi và ý nghĩa |
| --- | --- |
| 400 | VALIDATION_FAILED khi trường sai định dạng, thiếu khóa tạo đơn, phân trang hoặc khoảng ngày sai, hoặc ID phần thêm lặp. `details.fields` ánh xạ đường dẫn trường sang thông báo. |
| 401 / 403 | UNAUTHENTICATED khi thiếu, sai hoặc hết hạn thông tin xác thực. FORBIDDEN khi tài khoản bị khóa hoặc tài khoản đã xác thực không được thực hiện thao tác. Đăng nhập sai trả thông báo 401 chung. |
| 404 | NOT_FOUND khi tài nguyên không tồn tại hoặc khách đọc đơn/hóa đơn của khách khác. |
| 409 | PRICE_CHANGED, ITEM_UNAVAILABLE, PROMOTION_UNAVAILABLE, ORDER_STATE_CONFLICT, PAYMENT_AMOUNT_MISMATCH, IDEMPOTENCY_KEY_REUSED, DUPLICATE_VALUE hoặc INSUFFICIENT_STOCK. Phần chi tiết nêu tài nguyên hay trường liên quan. |
| 413 / 415 | FILE_TOO_LARGE hoặc UNSUPPORTED_MEDIA_TYPE khi tải ảnh vượt dung lượng hoặc sai định dạng. |

## Tài khoản, thiết bị và thực đơn cho khách

| Phương thức và đường dẫn | Quyền | Yêu cầu | Phản hồi thành công |
| --- | --- | --- | --- |
| POST /auth/register | Công khai | login, displayName, password | 201 Account, hệ thống gán vai trò CUSTOMER |
| POST /auth/login | Công khai | login, password | 200 {accessToken, tokenType: "Bearer", expiresAt, account} |
| GET /me | Đã đăng nhập | — | 200 Account {id, login, displayName, role, isActive} |
| PUT /me/device-tokens | CUSTOMER | {token} | 204. Đăng ký hoặc chuyển token cho tài khoản hiện tại khi đăng nhập hoặc khi FCM đổi token. |
| POST /me/device-tokens/unregister | CUSTOMER | {token} | 204 kể cả khi token đã gỡ. Chỉ gỡ liên kết của tài khoản hiện tại. |
| GET /menu/categories | Công khai | page, size | 200, danh sách phân trang {id, name} |
| GET /menu/items | Công khai | categoryId và search tùy chọn, page, size | 200, danh sách phân trang {id, categoryId, name, imageUrl, isAvailable, fromPrice} |
| GET /menu/items/{id} | Công khai | — | 200, món có description, variants [{id, sizeId, sizeLabel, price}] và các phần thêm được phép trong toppings [{id, name, price}] |
| GET /menu/tables | CUSTOMER, CASHIER | page, size | 200, danh sách phân trang các bàn đang hoạt động {id, code} |
| GET /menu/promotions | Công khai | page, size | 200, danh sách phân trang khuyến mãi đang hiệu lực {id, code, label, kind, value, startsAt, endsAt} |

Ẩn danh mục, món, cỡ và phần thêm đã ngừng sử dụng khỏi thực đơn của khách. Món tạm hết có thể vẫn hiển thị với isAvailable bằng false. fromPrice là giá thấp nhất trong các cỡ còn bán, hoặc null nếu không còn cỡ nào. imageUrl là URL đọc được hoặc null. Room giữ giỏ trên thiết bị đến khi máy chủ chấp nhận yêu cầu đặt món.

## Đặt món, bán tại quầy, pha chế và hóa đơn

| Phương thức và đường dẫn | Quyền | Nội dung hoặc bộ lọc | Phản hồi thành công |
| --- | --- | --- | --- |
| POST /orders/quote | CUSTOMER, CASHIER | Selection | 200 Quote để hiển thị và xác nhận |
| POST /orders | CUSTOMER, CASHIER | Selection kèm expectedQuote và tiêu đề Idempotency-Key | 201 Order khi ghi lần đầu, 200 Order khi gửi lại đúng yêu cầu |
| GET /me/orders | CUSTOMER | page, size, status tùy chọn | 200, danh sách OrderSummary của chính khách, có phân trang |
| GET /orders | CASHIER, ADMIN | orderCode chính xác, source, status, paymentStatus, page, size (đều tùy chọn) | 200, danh sách OrderSummary phân trang, trống nếu mã không khớp |
| GET /orders/{id} | Chủ đơn, CASHIER, ADMIN | — | 200 Order |
| GET /orders/{id}/events | Chủ đơn, CASHIER, ADMIN | page, size | 200, lịch sử pha chế theo ID sự kiện tăng dần, mỗi mục {id, status, occurredAt}. Thời điểm thu tiền ghi trên hóa đơn. |
| GET /preparation/orders | BARISTA | status=PLACED hoặc PREPARING, page, size (mặc định status là PLACED) | 200, danh sách KitchenTicket đã trả tiền, có phân trang |
| GET /preparation/orders/{id} | BARISTA | — | 200 KitchenTicket đã trả tiền, 404 nếu chưa trả |
| POST /orders/{id}/payments | CASHIER | {amount} | 201 Receipt khi ghi khoản thu, 200 với cùng Receipt khi gửi lại đúng yêu cầu |
| GET /orders/{id}/invoice | Chủ đơn, CASHIER, ADMIN | — | 200 Receipt, 404 trước khi thu tiền |
| POST /orders/{id}/start | BARISTA | Thân rỗng | 200 KitchenTicket |
| POST /orders/{id}/ready | BARISTA | Thân rỗng | 200 KitchenTicket |
| POST /orders/{id}/complete | CASHIER | Thân rỗng | 200 Order |
| POST /orders/{id}/cancel | CASHIER | {reason} | 200 Order đã hủy |
| POST /orders/{id}/replacement | CASHIER | {reason, selection, expectedQuote}, tiêu đề Idempotency-Key | 201 Order thay thế, 200 khi gửi lại đúng yêu cầu |

**Lựa chọn món (Selection).** Gửi serviceMode (DINE_IN hoặc TAKEAWAY), tableId, promotionCode và mảng lines có ít nhất một dòng. Mỗi dòng có variantId, quantity là số nguyên dương, mảng toppingIds không trùng và note tùy chọn tối đa 255 ký tự. Dùng tại quán cần tableId, mang đi cần tableId bằng null. promotionCode có thể null. CUSTOMER tạo đơn ANDROID cho chính khách đã đăng nhập. CASHIER tạo đơn POS với customerId tùy chọn, mặc định null cho khách vãng lai. Khi thay đơn, giữ khách của đơn gốc và ghi nguồn đơn mới là POS do thu ngân tạo. reason phải có nội dung, tối đa 255 ký tự.

**Báo giá (Quote).** Máy chủ kiểm tra tổ hợp lựa chọn, tình trạng còn bán và điều kiện khuyến mãi. Phản hồi chứa lines theo thứ tự đã gửi, mỗi dòng có variantId, baseUnitPrice, toppings [{toppingId, unitPrice}], quantity và lineTotal. Toàn đơn có subtotal, discount và total. Ứng dụng gửi lại nguyên đối tượng trong expectedQuote. Máy chủ tính lại từng thành phần lúc đặt. Nếu lệch, trả 409 PRICE_CHANGED kèm details.currentQuote để xác nhận lại. Nếu lựa chọn đã ngừng bán, trả mã 409 tương ứng. Phần thêm tính cho từng ly. Làm tròn giảm giá phần trăm một lần trên toàn đơn, mức giảm tối đa bằng subtotal.

**Cấu trúc phản hồi.** OrderSummary gồm id, orderCode, source, serviceMode, status, paymentStatus, total và createdAt. Order bổ sung customerId, tableCode, promotionLabel, replacesOrderId (có thể null), subtotal, discount và lines. Mỗi dòng có itemName, sizeLabel, variantId, quantity, baseUnitPrice, toppings [{toppingId, name, unitPrice}], note và lineTotal. KitchenTicket cung cấp id, orderCode, serviceMode, tableCode, status, createdAt, các lựa chọn món cùng số lượng và ghi chú. Receipt có invoiceNo, orderId, orderCode, shopName, shopAddress, cashierName, paidAt, amount, serviceMode, tableCode, promotionLabel, lines, subtotal, discount và total. In hóa đơn từ các giá trị đã ghi tại thời điểm bán.

| Thao tác | Trạng thái yêu cầu | Kết quả sau khi ghi |
| --- | --- | --- |
| Đặt món | Lựa chọn hợp lệ đã xác nhận | PLACED / UNPAID |
| Thu tiền | PLACED / UNPAID, số tiền bằng tổng đã lưu | PLACED / PAID, một khoản thu và một hóa đơn |
| Nhận pha → báo xong → bàn giao | Lần lượt PLACED / PAID, PREPARING / PAID, READY / PAID | Lần lượt PREPARING, READY, COMPLETED. Thanh toán giữ PAID. |
| Hủy hoặc thay đơn | PLACED / UNPAID | CANCELLED / UNPAID. Khi thay, tạo đơn PLACED / UNPAID riêng trong cùng giao dịch. |

Kiểm tra quyền trước khi đọc hoặc trả lại kết quả cũ. Xử lý tuần tự các lệnh ghi cạnh tranh trên cùng đơn. Nếu trạng thái đã đổi, trả 409 cùng status và paymentStatus hiện tại. Gửi lại yêu cầu thu đúng tổng đã lưu trả hóa đơn gốc kể cả sau khi bắt đầu pha. Khác số tiền luôn trả 409 PAYMENT_AMOUNT_MISMATCH.

### Ví dụ hai ly cà phê từ Android đến quầy

1. Khách chọn hai ly cà phê cỡ tiêu chuẩn giá 30.000 đồng/ly. Với POST /orders/quote, gửi lựa chọn bên dưới và bỏ trường expectedQuote. Với POST /orders, gửi cả nội dung và tiêu đề `Idempotency-Key: f7cf0a3d-0a02-45c2-a445-b9533e7daf34`.

```json
{
  "serviceMode": "TAKEAWAY", "tableId": null, "promotionCode": null,
  "lines": [{"variantId": "11", "quantity": 2, "toppingIds": [], "note": null}],
  "expectedQuote": {
    "lines": [{"variantId": "11", "baseUnitPrice": 30000, "toppings": [], "quantity": 2, "lineTotal": 60000}],
    "subtotal": 60000, "discount": 0, "total": 60000
  }
}
```

2. Khi tạo thành công, API trả 201 và tiêu đề Location trỏ đến đơn vừa tạo. Ví dụ phản hồi:

```json
{
  "id": "42", "orderCode": "LC-00042", "source": "ANDROID", "customerId": "17",
  "serviceMode": "TAKEAWAY", "tableCode": null, "promotionLabel": null, "replacesOrderId": null,
  "status": "PLACED", "paymentStatus": "UNPAID", "createdAt": "2026-12-07T02:00:00Z",
  "lines": [{"itemName": "Cà phê", "sizeLabel": "Tiêu chuẩn", "variantId": "11", "quantity": 2,
             "baseUnitPrice": 30000, "toppings": [], "note": null, "lineTotal": 60000}],
  "subtotal": 60000, "discount": 0, "total": 60000
}
```

Nếu Android hết thời gian chờ, gửi lại đúng nội dung và UUID bằng cùng tài khoản. Nếu yêu cầu đã được ghi, API trả 200 với cùng ID, mã đơn và trạng thái hiện tại. Nếu lần đầu chưa ghi, lần gửi lại có thể tạo đơn và trả 201. Cả hai trường hợp đều cho phép Android xóa giỏ đang chờ. Kiểm tra yêu cầu đã xử lý trước khi tính lại giá. Phân khóa theo người tạo, gắn nội dung chuẩn hóa với thao tác và ID đơn gốc khi thay đơn. Nếu khác, trả 409 IDEMPOTENCY_KEY_REUSED. Khi khách sửa hoặc xác nhận lại lựa chọn, dùng UUID mới.

3. Thu ngân tra LC-00042 rồi gửi nội dung sau đến POST /orders/42/payments.

```json
{"amount": 60000}
```

Lần thu đầu trả hóa đơn bên dưới với mã 201. Lần gửi lại trả cùng hóa đơn với mã 200, gồm thu ngân ban đầu và paidAt gốc.

```json
{
  "invoiceNo": "LC-HD-0042", "orderId": "42", "orderCode": "LC-00042",
  "shopName": "La Cà Tea & Coffee", "shopAddress": "Cổng làng Xuân Phương, Phú Bình, Thái Nguyên",
  "cashierName": "Thu ngân mẫu", "paidAt": "2026-12-07T02:05:00Z", "amount": 60000,
  "serviceMode": "TAKEAWAY", "tableCode": null, "promotionLabel": null,
  "lines": [{"itemName": "Cà phê", "sizeLabel": "Tiêu chuẩn", "variantId": "11", "quantity": 2,
             "baseUnitPrice": 30000, "toppings": [], "note": null, "lineTotal": 60000}],
  "subtotal": 60000, "discount": 0, "total": 60000
}
```

4. Khi một nhân viên đã nhận pha, lần POST /orders/42/start thứ hai trả 409. Tải lại hàng đợi và hiển thị trạng thái hiện tại.

```json
{"code":"ORDER_STATE_CONFLICT","message":"Đơn này đang được pha chế.","details":{"orderId":"42","status":"PREPARING","paymentStatus":"PAID"}}
```

## Quản trị, kho và báo cáo

Tất cả API trong mục này yêu cầu ADMIN. Đường dẫn từng tài nguyên ở bảng đầu có dạng `/admin/{resource}`. GET danh sách trả 200 kèm một trang dữ liệu, kể cả bản ghi ngừng hoạt động. GET /{id} trả 200 kèm một bản ghi. POST vào danh sách trả 201 kèm bản ghi mới. PATCH /{id} trả 200 kèm bản ghi đã cập nhật. Kết quả đọc có id. Tài nguyên mới có trường isActive mặc định true. Quản trị viên dùng PATCH để ngừng sử dụng bản ghi.

| Tài nguyên | Trường khi POST | Trường và quy tắc khi PATCH |
| --- | --- | --- |
| categories | name | name, isActive |
| sizes | label | label, isActive |
| toppings | name, price | name, price, isActive |
| items | categoryId, name, description (có thể null), isAvailable | Các trường như POST, thêm isActive. Kết quả đọc có thêm imageUrl. |
| tables | code | code, isActive |
| promotions | code, label, kind (FIXED hoặc PERCENT), value, startsAt, endsAt | Các trường như POST, thêm isActive. Kiểm tra khoảng hiệu lực gồm đầu, loại cuối và giới hạn giảm giá trong DATABASE.md. |
| staff | login, displayName, password, role (CASHIER, BARISTA hoặc ADMIN) | displayName, role, isActive. Phản hồi dùng Account. |
| ingredients | name, baseUnit | name, isActive. Mọi dòng chứng từ dùng đơn vị cơ sở của nguyên liệu. |

| Phương thức và đường dẫn | Yêu cầu | Phản hồi thành công |
| --- | --- | --- |
| GET /admin/items/{id}/variants | — | 200, danh sách phân trang {id, itemId, sizeId, price, isActive} |
| POST /admin/items/{id}/variants | {sizeId, price} | 201, lựa chọn mới. Cặp món và cỡ là duy nhất. |
| PATCH /admin/items/{id}/variants/{variantId} | price hoặc isActive hoặc cả hai | 200, lựa chọn đã cập nhật |
| GET /admin/items/{id}/toppings | — | 200 {toppingIds} |
| PUT /admin/items/{id}/toppings | {toppingIds} | 200, toàn bộ phần thêm được phép. Danh sách trống xóa mọi lựa chọn. |
| PUT /admin/items/{id}/image | multipart/form-data, trường nhị phân file, ảnh JPEG/PNG/WebP tối đa 5 MiB | 200 {imageUrl}. Kiểm tra định dạng sau giải mã và kích thước trước khi thay. |
| GET /admin/stock/documents | kind, page, size | 200, danh sách phân trang thông tin đầu phiếu |
| GET /admin/stock/documents/{id} | — | 200, thông tin đầu phiếu cùng các dòng |
| POST /admin/stock/documents | {documentNo, kind, note, lines:[{ingredientId,quantity}]} | 201, chứng từ có id, postedAt và postedBy. documentNo duy nhất, loại RECEIPT hoặc ISSUE, các nguyên liệu khác nhau và số lượng dương. Nếu tồn sẽ âm, trả 409. Ghi tất cả các dòng trong một giao dịch. |
| GET /admin/stock/balances | ingredientId tùy chọn, page, size | 200, danh sách phân trang {ingredientId, name, baseUnit, onHand} |
| GET /admin/reports/revenue | from, to, cashierId tùy chọn | 200 {from,to,paidOrders,revenueVnd,days:[{date,paidOrders,revenueVnd}]} |
| GET /admin/reports/best-sellers | from, to, cashierId tùy chọn, page, size | 200, danh sách phân trang {itemId,name,quantitySold}, xếp số lượng giảm dần rồi theo itemId |
| GET /admin/reports/revenue.xlsx | Cùng bộ lọc với báo cáo doanh thu | 200, tệp Excel nhị phân, Content-Disposition dạng attachment và kiểu MIME application/vnd.openxmlformats-officedocument.spreadsheetml.sheet |

Hai tham số ngày đều bắt buộc và bao gồm cả ngày đầu lẫn ngày cuối. Đổi sang UTC từ đầu ngày **from** đến trước đầu ngày kế tiếp **to**. Nhóm theo thời điểm thu paidAt. Biểu đồ và Excel dùng cùng số đơn đã trả và tổng khoản thu, ngày trống có giá trị 0. Xếp món theo số lượng ở các dòng đã thanh toán. Mỗi lượt bán chỉ tính doanh thu một lần dù có nhiều dòng hoặc nhiều phần thêm.

**Gợi ý món (tùy chọn).** GET /me/recommendations (quyền CUSTOMER, tham số page và size) trả 200 với danh sách phân trang các món còn đặt được, xếp theo lịch sử đã trả của khách. Khách chưa có lịch sử sẽ thấy món bán chạy.

## Cập nhật trực tiếp và thông báo Android

Kết nối STOMP tới `/ws` trên máy chủ API (dùng WSS khi triển khai). Gửi bearer token trong trường Authorization của khung STOMP CONNECT. Gắn tài khoản đã xác thực làm danh tính phiên, kiểm tra quyền từng SUBSCRIBE và đóng phiên hết hạn. Ứng dụng dùng REST cho mọi thao tác ghi. Từ chối khung SEND từ ứng dụng đến đích của bộ chuyển tin và yêu cầu đăng ký hàng đợi của người khác.

| Đích đăng ký | Vai trò | Sự kiện sau khi giao dịch đã ghi |
| --- | --- | --- |
| /user/queue/orders | CUSTOMER | ORDER_PLACED, PAYMENT_RECORDED, ORDER_STATUS_CHANGED của chính khách |
| /topic/pos/orders | CASHIER | Đặt đơn, thu tiền và đổi trạng thái, kể cả giao món và hủy |
| /topic/preparation/orders | BARISTA | Đơn đã trả vào hàng đợi và các cập nhật pha chế/bàn giao tiếp theo |

Sự kiện có eventId, type, orderId, orderCode, status, paymentStatus và occurredAt. Tạo ID ổn định từ ID sự kiện đơn hoặc khoản thu đã lưu, có tiền tố theo loại. Khi thay đơn, phát sự kiện hủy đơn gốc và đặt đơn mới. Ví dụ sau khi đã ghi READY:

```json
{"eventId":"order-event:104","type":"ORDER_STATUS_CHANGED","orderId":"42","orderCode":"LC-00042","status":"READY","paymentStatus":"PAID","occurredAt":"2026-12-07T02:12:00Z"}
```

Khi kết nối lần đầu hoặc kết nối lại, đăng ký rồi đọc danh sách hoặc chi tiết hiện tại qua REST. Sự kiện báo dữ liệu cần tải lại. Gộp ID trùng và làm mới đúng màn hình. Khi đã ghi READY, gửi thông điệp FCM dưới đây đến từng thiết bị đã đăng ký của chủ đơn Android. Mọi giá trị trong data đều là chuỗi. Dùng eventId để loại cảnh báo trùng. Khi khách mở thông báo, mở chi tiết và gọi GET /orders/42 với tài khoản hiện tại. Khi thông báo chậm hoặc thất bại, REST và hóa đơn vẫn truy cập được.

```json
{"data":{"type":"ORDER_READY","eventId":"order-event:104","orderId":"42","orderCode":"LC-00042","status":"READY"}}
```

## Nghiệm thu OpenAPI và Postman

Spring Boot công bố mô tả REST tại /v3/api-docs và Swagger UI tại /swagger-ui/index.html. Mô tả xác thực bearer, quyền theo vai trò/chủ sở hữu cho từng thao tác, tiêu đề UUID, tham số đường dẫn/truy vấn, trường bắt buộc và trường nhận null, giá trị enum, DTO, lỗi, kiểu nội dung nhị phân và ví dụ ở trên. Ghi các đích STOMP và cấu trúc dữ liệu FCM bên cạnh đặc tả REST.

Trong Postman, đặt biến baseUrl (gồm /api/v1), một access token cho mỗi vai trò, variantId, khóa tạo đơn đã lưu, orderId và orderCode. Dùng bộ dữ liệu thử độc lập với giá như ví dụ.

1. Đăng nhập từng vai trò. Với CUSTOMER, đọc thực đơn, báo giá hai ly, tạo đơn rồi lưu ID và mã. Gửi lại cùng UUID và nội dung, kiểm tra cùng ID. Đổi số lượng nhưng giữ khóa thì phải nhận 409 IDEMPOTENCY_KEY_REUSED.
2. Với CASHIER, tra đơn theo mã. Với BARISTA, kiểm tra đơn chưa xuất hiện trong hàng đã trả. Đọc đơn theo ID bằng khách khác phải trả 404. Khách thử thu tiền phải nhận 403.
3. Gửi yêu cầu thu 60.000 đồng hai lần. Lần đầu trả 201, lần sau trả 200, cùng số hóa đơn. Đọc hóa đơn, đối chiếu các dòng món, thu ngân và tổng tiền. Kiểm tra đơn đã vào hàng pha chế.
4. Nhận pha bằng BARISTA, gửi lại lệnh nhận để kiểm tra 409 như ví dụ. Báo READY. Kiểm tra kênh STOMP của khách và thiết bị Android thử đã đăng ký qua PUT /me/device-tokens. Dùng CASHIER để bàn giao. Kết nối lại và xác minh REST trả COMPLETED/PAID.
5. Với ADMIN, đối chiếu JSON doanh thu và Excel theo ngày thu tiền. Đơn này chỉ thêm một khoản thu 60.000 đồng, số lượng món bán chạy tăng hai ly.
6. Chạy lại với khách vãng lai POS. Thử DINE_IN có bàn, TAKEAWAY truyền bàn không hợp lệ. Dùng các đơn chưa trả riêng để thử hủy và thay nguyên tử. Sau khi thu tiền, cả hai lệnh phải trả 409. Thay giá món giữa hai bước báo giá và đặt rồi kiểm tra yêu cầu xác nhận lại.
