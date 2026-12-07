# La Cà Tea & Coffee — kiến trúc website nhân viên

Một ứng dụng React/Vite phục vụ ba vai trò. Thu ngân thu tiền và giao món. Nhân viên pha chế xử lý phiếu đã thanh toán. Quản lý phụ trách thực đơn, nhân viên, kho và báo cáo. Ant Design cung cấp thành phần giao diện, Recharts vẽ biểu đồ doanh thu. Các đường dẫn và thư mục dưới đây là thiết kế dự kiến. [Đặc tả API](../../../../cafe-order/share-docs/API_SPEC.md) · [Quy ước web](FE-PROJECT-RULES.md)

## Điều hướng và luồng màn hình

```mermaid
flowchart TD
    Login["/login"] --> Role{"Vai trò sau đăng nhập"}
    Role -->|CASHIER| POS["/pos · Thu ngân"]
    POS --> Draft["Tạo đơn tại quầy và xem báo giá"]
    Draft --> Order["/pos/orders/:id · Chi tiết đơn"]
    POS --> Lookup["Tra đơn Android theo mã"]
    Lookup --> Order
    Order --> Receipt["Thu tiền và in hóa đơn"]
    Order --> Handover["Xác nhận bàn giao khi READY"]
    Role -->|BARISTA| Prep["/preparation · Pha chế"]
    Prep --> Waiting["Đã thanh toán, chờ pha"]
    Waiting --> Making["Đang pha chế"]
    Making --> Ready["Báo món sẵn sàng"]
    Role -->|ADMIN| Reports["/admin/reports · Doanh thu và Excel"]
    Reports --> Admin["Thực đơn, bàn, khuyến mãi, nhân viên và kho"]
```

| Đường dẫn trên web | Nội dung và thao tác cần thể hiện trong Figma |
| --- | --- |
| /login | Tên đăng nhập, mật khẩu, trạng thái đang gửi và lỗi ngay tại trường nhập. Mở màn hình tương ứng với vai trò API trả về. CUSTOMER không có màn hình nhân viên. |
| /pos | Cho phép tạo đơn tại quầy hoặc tìm đơn có sẵn. Khi tạo đơn, hiển thị tìm món, chọn cỡ và phần thêm, các dòng món và báo giá. Khi tra đơn, nhập mã công khai và chọn kết quả. Có danh sách READY/PAID để bàn giao. |
| /pos/orders/:id | Hiển thị mã đơn, nguồn, hình thức phục vụ/bàn, lựa chọn đồ uống, tổng tiền đã lưu và hai nhãn riêng cho thanh toán, pha chế. PLACED/UNPAID cho phép thu tiền, hủy hoặc thay đơn. PAID cho xem hóa đơn đã lưu. READY/PAID có nút “Đã giao món”. |
| /preparation | Chia phiếu đã thanh toán thành hai cột PLACED và PREPARING, đơn cũ trước. Mỗi phiếu có mã đơn, bàn hoặc mang đi, tên món, số lượng, kích cỡ, phần thêm và ghi chú. Hai thao tác là “Nhận pha” và “Báo món đã xong”. |
| /admin/menu | Bảng danh mục và món, giá theo cỡ, phần thêm cho phép, tình trạng còn bán và xem trước ảnh. Hiển thị thay đổi đã lưu và cho thử lại nếu tải ảnh thất bại. |
| /admin/tables, /admin/promotions, /admin/staff | Liệt kê và sửa mã bàn, thời hạn khuyến mãi, vai trò và trạng thái hoạt động của nhân viên. Cho phép tra cả bản ghi đã ngừng dùng. |
| /admin/inventory | Quản lý nguyên liệu, số dư và chứng từ. Kiểm tra số lượng trước khi ghi phiếu nhập/xuất. Khi gặp INSUFFICIENT_STOCK, giữ biểu mẫu đang mở và đọc lại số dư liên quan. |
| /admin/reports | Khoảng ngày kinh doanh, bộ lọc thu ngân tùy chọn, doanh thu đã thu, số đơn đã thanh toán, biểu đồ ngày, món bán chạy và tải Excel. |

Trong Figma, dùng cùng mã đơn cho hộp thoại thu tiền, phiếu pha chế và màn hình bàn giao. Vẽ cả tình huống tra mã không thấy, hết phiên, hàng đợi chưa cập nhật và tìm lại hóa đơn sau mất kết nối. Lấy tên và hình ảnh từ hồ sơ quán. Khi in lại, lấy tiêu đề hóa đơn từ phản hồi API của hóa đơn đã lập. [Hồ sơ quán](../../../../cafe-order/frontend/public/brand/cafe.json)

## Cấu trúc mã nguồn và nơi quản lý trạng thái

```text
frontend/
  public/brand/             Hồ sơ và hình ảnh quán
  src/app/                  Điểm khởi chạy Vite, bộ định tuyến, provider và khung giao diện theo vai trò
  src/shared/api/           HTTP client gửi bearer token, kiểu lỗi và phân trang
  src/shared/realtime/      Kết nối STOMP và quản lý đăng ký nhận tin
  src/shared/ui/            Hiển thị trạng thái đơn, số tiền và ngày giờ
  src/features/auth/        Đăng nhập, phiên và xác định vai trò
  src/features/pos/         Giỏ nháp, tra đơn, thu tiền, hóa đơn và bàn giao
  src/features/preparation/ Hàng đợi đã thanh toán và thao tác trên phiếu
  src/features/admin/       Thực đơn, nhân viên, kho và báo cáo
```

Trang của từng tính năng kết nối thành phần giao diện với hook và hàm dịch vụ. Provider của phiên cung cấp tài khoản hiện tại và access token trong bộ nhớ cho các kết nối dùng chung. Khi đăng nhập lại, chỉ thu ngân đã gửi yêu cầu tạo đơn mới được tiếp tục yêu cầu đó. Kiểm tra quyền trước khi tải dữ liệu. Khi mở trực tiếp đường dẫn nhân viên trên trình duyệt, máy chủ phải trả về điểm vào của ứng dụng một trang (SPA).

| Dữ liệu | Nơi quản lý và thời gian lưu |
| --- | --- |
| Giỏ nháp tại quầy | Thu ngân sửa món theo cỡ, mã phần thêm, ghi chú, số lượng, khuyến mãi và bàn ngay trên máy. Lưu nội dung yêu cầu tạo đơn đang chờ cùng UUID vào vùng lưu trữ phiên theo thu ngân để có thể tải lại trang. Xóa sau khi xác nhận đã tạo đơn hoặc khi người dùng chủ động bỏ bản nháp chưa gửi. Xóa dữ liệu tại máy quầy khi đăng xuất. |
| Đơn đã ghi, hóa đơn và hàng đợi | REST cung cấp dữ liệu chính thức. Phân biệt yêu cầu đọc theo phiên, ID tài nguyên hoặc bộ lọc và trang. Sau khi ghi, cập nhật chi tiết tương ứng và đánh dấu các danh sách liên quan cần đọc lại. |
| Điều hướng và hiển thị | URL chứa ID đơn và bộ lọc báo cáo đang áp dụng. Thành phần giao diện giữ trạng thái tạm của hộp thoại, lựa chọn và biểu mẫu. Tách bộ lọc đang sửa khỏi bộ lọc của báo cáo đang hiển thị. |

## Quy trình qua REST

Mọi đường dẫn bên dưới tính từ `/api/v1`. HTTP client dùng chung gắn bearer token, đọc lỗi `{code,message,details}`, hỗ trợ JSON, tải lên multipart và tải tệp nhị phân. Dịch vụ từng tính năng định nghĩa DTO và tham số của các API tương ứng. ID tài nguyên luôn là chuỗi chữ số trong cả định tuyến và yêu cầu.

- **Tạo đơn tại quầy.** Tải thực đơn và lựa chọn hợp lệ, gửi giỏ đến `POST /orders/quote`. Sau khi xác nhận, gửi lựa chọn và expectedQuote đến `POST /orders` cùng Idempotency-Key đã lưu. Nếu hết thời gian chờ, giữ đúng nội dung và khóa để gửi lại. Phản hồi 201 lần đầu và 200 khi gửi lại đều mở đơn được trả về. Với PRICE_CHANGED, hiện báo giá mới để xác nhận và dùng khóa mới. Với khách vãng lai, customerId có thể là null.
- **Tra đơn, thu tiền và giao món.** Tìm bằng orderCode chính xác qua `GET /orders`, đọc `GET /orders/{id}`. Thu đúng tổng tiền đã lưu qua `POST /orders/{id}/payments` và in hóa đơn từ phản hồi. Hủy đơn cần lý do. Thay đơn dùng một lệnh nguyên tử `POST /orders/{id}/replacement`. Sau khi giao món READY, thu ngân gọi `POST /orders/{id}/complete`.
- **Pha chế.** Gọi `GET /preparation/orders` riêng cho PLACED và PREPARING, giữ phân trang từng cột. Gọi `POST /orders/{id}/start` hoặc `POST /orders/{id}/ready`. Đọc lại cả hai cột sau khi thành công hoặc xung đột. Máy chủ gửi thông báo cho khách khi đã ghi trạng thái READY.
- **Quản lý thực đơn.** Sửa chi tiết món, giá theo kích cỡ và mã phần thêm qua API quản trị. Gửi JPEG, PNG hoặc WebP tối đa 5 MiB trong trường multipart file tới `PUT /admin/items/{id}/image`. Thành công thì dùng imageUrl trả về. Với lỗi 413 hoặc 415, giữ ảnh cũ và hướng dẫn sửa tệp tải lên.

## STOMP và khôi phục kết nối

Kết nối `/ws` với bearer token trong trường Authorization của khung STOMP CONNECT. POS đăng ký `/topic/pos/orders`, màn hình pha chế đăng ký `/topic/preparation/orders`. Màn hình quản trị cập nhật qua REST. Ứng dụng Android phụ trách đăng ký thiết bị FCM.

1. Đăng ký nhận tin trước, rồi đọc chi tiết hoặc trang REST đang hiển thị. Sự kiện báo dữ liệu có thể đã cũ. Nội dung sự kiện thiếu các dòng món, ghi chú và phân trang để dựng toàn bộ phiếu.
2. Gộp các eventId trùng trong phiên. Đọc lại chi tiết và danh sách bị ảnh hưởng, kể cả hàng đợi mà đơn vừa rời đi. Nếu sự kiện đến trong khi đang đọc, lên lịch đọc tiếp khi yêu cầu hiện tại kết thúc. Chỉ áp dụng kết quả còn khớp phiên, bộ lọc và lượt yêu cầu hiện tại.
3. Khi ngắt kết nối, hiện “Mất kết nối cập nhật”, giữ dữ liệu đã xác nhận và cho tải lại qua REST. Khi kết nối lại, đăng ký lại một lần và tải các màn hình đang mở dù chưa có sự kiện mới. Khi rời màn hình, gỡ đăng ký và bộ lắng nghe. Khi đổi tài khoản, đóng kết nối cũ và xóa dữ liệu đệm.

## Báo cáo và đối soát Excel

Dùng chung một bộ lọc gồm hai ngày from/to (bao gồm cả hai đầu) theo Asia/Ho_Chi_Minh và cashierId tùy chọn. Gửi bộ lọc đến `GET /admin/reports/revenue`, `GET /admin/reports/best-sellers` và `GET /admin/reports/revenue.xlsx`. Món bán chạy có thêm phân trang. Recharts dùng mảng days trả về, kể cả ngày giá trị bằng 0. Hiển thị paidOrders và revenueVnd từ máy chủ. Tải Excel bằng đúng bộ lọc đã áp dụng và giải phóng URL tạm sau khi tải.

Ví dụ kiểm thử độc lập ngày 07/12/2026: đơn LC-00042 có hai ly giá 30.000 đồng/ly. Nếu đây là khoản thu duy nhất trong ngày thì biểu đồ và Excel đều ghi **một đơn đã thanh toán, doanh thu 60.000 đồng** và số lượng món bán chạy là **hai ly**. Gửi lại yêu cầu thu tiền vẫn cho cùng kết quả. Nếu có khoản thu mới giữa lúc tải biểu đồ và xuất Excel, tải lại biểu đồ trước khi đối chiếu.
