# La Cà Tea & Coffee — quy ước phát triển backend

Áp dụng cho backend Java 17/Spring Boot 3 phục vụ Android, POS, pha chế và quản trị. Đọc kiến trúc để tìm mô-đun phụ trách, đặc tả API để biết hành vi mà ứng dụng nhìn thấy, và thiết kế cơ sở dữ liệu để biết các ràng buộc phải duy trì. [Kiến trúc backend](BE-ARCHITECTURE.md) · [Đặc tả API](../../../../cafe-order/share-docs/API_SPEC.md) · [Thiết kế cơ sở dữ liệu](../../../../cafe-order/share-docs/DATABASE.md)

## 1. Đặt mã trong mô-đun phụ trách nghiệp vụ

Tên gói viết thường dưới `vn.laca.cafe`. Ví dụ thu tiền tại quầy có cấu trúc sau, tính từ `backend/`.

```text
src/main/java/vn/laca/cafe/payment/
  web/PaymentController.java
  web/CollectPaymentRequest.java
  web/ReceiptResponse.java
  application/PaymentService.java
  domain/Payment.java
  domain/Invoice.java
  persistence/PaymentRepository.java
  persistence/InvoiceRepository.java
src/test/java/vn/laca/cafe/payment/
  web/PaymentControllerTest.java
  application/PaymentServiceTest.java
  persistence/PaymentRepositoryTest.java
  PaymentConcurrencyTest.java
```


- Dùng PascalCase cho kiểu Java, camelCase cho phương thức và trường, UPPER_SNAKE_CASE cho hằng và giá trị enum. Đặt tên thực thể ở dạng số ít. Giữ tên SQL trong thiết kế, ví dụ `Payment.cashierId` ánh xạ sang `payments.cashier_id`.
- Controller đọc đầu vào, kiểm tra dữ liệu và trả phản hồi HTTP qua DTO. Ánh xạ thực thể và kết quả truy vấn trước khi trả về controller để việc tuần tự hóa không kích hoạt truy vấn tải trễ.
- Truyền phụ thuộc qua hàm khởi tạo. Đặt ranh giới giao dịch ở phương thức dịch vụ ứng dụng công khai được gọi qua Spring bean. Dùng quyền truy cập nội bộ gói khi bên gọi cùng gói. Giữa các mô-đun chỉ công khai thao tác và kiểu giá trị cần dùng.
- Mô-đun thanh toán quản lý khoản thu và hóa đơn. Muốn khóa đơn hoặc đánh dấu đã trả, gọi dịch vụ đơn hàng trong giao dịch thu tiền. Báo cáo được nối bảng qua truy vấn chỉ đọc. Mỗi mô-đun tự gọi repository của mình khi ghi.
- Đặt cấu hình Spring Security, WebSocket, cơ sở dữ liệu và dịch vụ ngoài trong `config/`. Đặt danh tính đã xác thực, đồng hồ và ánh xạ lỗi HTTP trong `shared/`. Quy tắc làm tròn khuyến mãi hoặc điều kiện vào hàng pha chế thuộc mô-đun nghiệp vụ tương ứng.

## 2. Kiểm tra đầu vào và quyền thực hiện

Với `POST /api/v1/orders/{id}/payments`, nhận số tiền nguyên VND. Giá trị 0 hợp lệ khi tổng đã lưu của đơn bằng 0. Kiểu record sau dùng Jakarta Bean Validation và khớp cột tiền 15 chữ số.

```java
public record CollectPaymentRequest(
    @NotNull @PositiveOrZero @Digits(integer = 15, fraction = 0)
    BigDecimal amount
) {}
```


Gắn `@Valid` vào `@RequestBody` của controller. Cấu hình bộ đọc JSON nhận đúng kiểu số trong đặc tả và từ chối trường ghi ngoài quy định. Lấy ID thu ngân từ danh tính đã xác thực. So số tiền với tổng đã lưu bằng `BigDecimal.compareTo`. Khi so sánh và lưu, giữ kiểu tiền chính xác, tránh chuyển sang số thực dấu phẩy động.

Bật bảo mật ở mức phương thức của Spring. Giới hạn dịch vụ thu tiền cho CASHIER, ví dụ `@PreAuthorize("hasRole('CASHIER')")` với quyền `ROLE_CASHIER`. Kiểm tra chữ ký và hạn JWT, rồi lấy vai trò và tình trạng hoạt động hiện tại. Mỗi lần gửi lại đều phải kiểm tra quyền trước khi trả kết quả cũ. Truy vấn của CUSTOMER lọc theo ID khách lấy từ phiên đã xác thực. Áp dụng kiểm tra vai trò hoặc chủ sở hữu tương ứng khi cấp quyền đăng ký STOMP.

Trả đúng cấu trúc của từng API. ID BIGINT là chuỗi chữ số thập phân, số tiền là số nguyên JSON, thời gian dùng UTC, phân trang có dạng `{items,page,size,totalElements}`. Khi in lại, trả số hóa đơn, thu ngân, paidAt và giá từng dòng như lúc bán.

## 3. Thu tiền một lần khi có yêu cầu gửi lại

Đơn kiểm thử `LC-00042` gồm hai ly với tổng đã lưu 60.000 đồng. Các bước sau chạy trong một lần gọi dịch vụ thu tiền `@Transactional`. Mô-đun đơn hàng tham gia cùng giao dịch.

1. Khóa ghi bi quan trên đơn theo khóa chính. **Sau khi lấy khóa** mới kiểm tra khoản thu và trạng thái. Hủy đơn và thu tiền dùng chung khóa này.
2. So số tiền yêu cầu với tổng đã lưu. Nếu lệch, trả 409 PAYMENT_AMOUNT_MISMATCH. Nếu đã trả và đúng tiền, đọc hóa đơn gốc và trả 200, kể cả sau khi bàn giao.
3. Với khoản thu mới, yêu cầu PLACED/UNPAID. Ghi một khoản thu với thu ngân hiện tại và thời gian máy chủ, lập hóa đơn rồi đánh dấu PAID. Bảo đảm `payments.order_id` là duy nhất. Một bước ghi thất bại thì hoàn tác cả giao dịch.
4. Lần thu đầu đã ghi thành công trả 201. Phát PAYMENT_RECORDED tới bên đăng ký hợp lệ sau khi giao dịch thành công. Gửi lại chỉ trả kết quả cũ. Lỗi phát STOMP/FCM không thay đổi kết quả HTTP của lệnh đã ghi.

Tạo và thay đơn dùng quy tắc riêng: lưu UUID `Idempotency-Key` theo người tạo và so mã băm của nội dung chuẩn hóa trước khi tính lại giá. Nếu khớp, trả đơn đã có. Nếu khác, trả 409 IDEMPOTENCY_KEY_REUSED. Khi hai lần chèn xung đột, hoàn tác giao dịch thua trước khi mở giao dịch mới để đọc bản ghi đã thành công.

Lệnh pha chế khóa đơn và ghi sự kiện đổi trạng thái trong cùng giao dịch. Theo giả định hiện tại, nhân viên chỉ nhận pha đơn PLACED/PAID, thu ngân chỉ hủy hoặc thay đơn PLACED/UNPAID. ID sự kiện chuyển sang READY thành công dùng để loại thông báo FCM trùng.

## 4. Trả lỗi nhất quán và ghi nhật ký

Dùng `@RestControllerAdvice` ánh xạ ngoại lệ ứng dụng sang `{code,message,details}`. Cấu hình điểm xử lý lỗi xác thực và bộ xử lý từ chối truy cập của Spring Security trả cùng cấu trúc đối với lỗi trong chuỗi bộ lọc.

| Điều kiện | Phản hồi HTTP |
| --- | --- |
| Thiếu số tiền, số âm hoặc sai độ chính xác | 400 VALIDATION_FAILED, thông báo theo trường trong details.fields |
| Thiếu hoặc hết hạn JWT / tài khoản đã xác thực thiếu quyền | 401 UNAUTHENTICATED / 403 FORBIDDEN |
| Không tìm thấy đơn hoặc khách đọc đơn của người khác | 404 NOT_FOUND |
| Thu ngân thu tiền đơn đã hủy | 409 ORDER_STATE_CONFLICT, kèm orderId, status và paymentStatus |
| Số tiền đã thu hoặc gửi lên lệch tổng đã lưu | 409 PAYMENT_AMOUNT_MISMATCH |

Ghi mã liên kết yêu cầu, ID người thao tác, ID đơn và kết quả thu tiền. Phân biệt lập hóa đơn mới với trả lại hóa đơn cũ. Chỉ ghi nhận thao tác thành công sau khi giao dịch đã hoàn tất. Che tiêu đề xác thực, JWT, mật khẩu, token FCM và thông tin đăng nhập trong nhật ký ứng dụng lẫn proxy. Với lỗi ngoài dự kiến, trả thông báo máy chủ chung cho ứng dụng và giữ ngữ cảnh chẩn đoán trong nhật ký máy chủ.

## 5. Cấu hình lưu trữ và dịch vụ ngoài

- Dùng Spring profile và thuộc tính cấu hình có kiểu theo môi trường. Cấp thông tin đăng nhập cơ sở dữ liệu, khóa ký JWT và thông tin Firebase bằng cơ chế quản lý bí mật khi triển khai. Cấu hình nguồn truy cập được phép, URL ảnh công khai và thư mục ảnh bền vững theo môi trường.
- Đặt SQL Flyway có phiên bản trong `src/main/resources/db/migration/`. Khi đổi cấu trúc, thêm bản cập nhật mới, kiểm tra ánh xạ JPA lúc khởi động và chạy thử trên MySQL 8. Tách dữ liệu minh họa khỏi bản cập nhật dùng cho hệ thống thật.
- Truyền đồng hồ vào dịch vụ để kiểm thử được. Phiên cơ sở dữ liệu dùng UTC, ngày kinh doanh tính theo Asia/Ho_Chi_Minh. Báo cáo JSON và tệp Apache POI dùng cùng truy vấn khoản thu đã lọc. In lại hóa đơn từ dữ liệu lúc bán kể cả khi đã đổi giá.

## 6. Kiểm thử theo từng lớp

| Phạm vi | Dữ liệu và kết quả cần kiểm tra |
| --- | --- |
| Controller MVC | Dùng MockMvc cùng bộ lọc bảo mật. Gửi yêu cầu thiếu số tiền, tiền âm và yêu cầu với vai trò BARISTA. Kiểm tra mã HTTP, nội dung lỗi và dịch vụ thu tiền chưa được gọi. Kiểm tra 201 lần đầu và 200 khi gửi lại có cùng dữ liệu hóa đơn. |
| Dịch vụ ứng dụng | Dùng JUnit và đồng hồ cố định. Kiểm tra lệch tiền, thu đúng đơn tổng bằng 0, từ chối thu đơn đã hủy và gửi lại sau COMPLETED. Kết quả gửi lại giữ thu ngân và hóa đơn gốc. |
| Repository JPA | Chạy Flyway trên MySQL 8 tạm dùng cho kiểm thử. Kiểm tra ràng buộc mỗi đơn một khoản thu khi flush/commit, truy vấn hàng đợi đã trả và hai khoản thu ở hai bên mốc nửa đêm địa phương. Xác minh ngày báo cáo cho từng khoản. |
| Thu tiền đồng thời | Ghi xong đơn thử 60.000 đồng. Dùng hai kết nối của hai thu ngân khác nhau, cho cùng bắt đầu tại một điểm đồng bộ rồi đợi cả hai giao dịch. Phải có một 201, một 200 theo thứ tự bất kỳ, cùng số hóa đơn và thu ngân gốc, một khoản thu, một hóa đơn, trạng thái PAID, một phiếu trong hàng đợi và doanh thu tăng đúng 60.000 đồng. |
| Hoàn tác và phát thông báo | Chủ động làm lỗi bước lập hóa đơn sau khi ghi khoản thu. Từ giao dịch mới, kiểm tra UNPAID, chưa có khoản thu, hóa đơn hay sự kiện thu tiền nào được phát. Kiểm tra riêng lỗi FCM sau khi đã ghi READY và xác nhận REST vẫn trả READY. |

Kiểm thử khóa bằng bộ quản lý giao dịch thật và các kết nối cơ sở dữ liệu riêng. Ghi xong dữ liệu mẫu trước khi khởi chạy các luồng, rồi đọc trạng thái cuối trong giao dịch mới. Giả lập bộ gửi thông báo bên ngoài để đếm sự kiện đã ghi mà không cần thiết bị của khách.

## 7. Git và rà soát thay đổi

Dùng tên nhánh ngắn như `feature/counter-payment` hoặc `fix/payment-replay`. Tiêu đề commit dùng động từ và nêu phạm vi, ví dụ `fix(payment): dùng lại hóa đơn khi gửi lại yêu cầu thu tiền`.

Trong yêu cầu hợp nhất mã, nêu tính năng bị ảnh hưởng và thay đổi mà khách hoặc nhân viên sẽ thấy. Liên kết đặc tả hay bản cập nhật cơ sở dữ liệu đã sửa, ghi bài kiểm thử cùng kết quả. Nếu thay đổi về thanh toán, nêu kết quả khi hai thu ngân thao tác đồng thời. Cập nhật OpenAPI và các đặc tả dùng chung trong cùng thay đổi khi sửa đường dẫn, mã lỗi hay ràng buộc lưu trữ.
