# La Cà Tea & Coffee — quy ước phát triển website nhân viên

Áp dụng cho website React/Vite của thu ngân, nhân viên pha chế và quản lý. Viết nhãn cho nhân viên bằng tiếng Việt. Trong mã, dùng đúng tên trường và giá trị enum tiếng Anh của API. Đơn hai ly LC-00042 là dữ liệu kiểm thử. [Kiến trúc web](FE-ARCHITECTURE.md) · [Đặc tả API](../../../../cafe-order/share-docs/API_SPEC.md)

## Phân chia tính năng và đặt tên

Tổ chức mã TypeScript dự kiến trong `src/features/` theo công việc của nhân viên. Đặt trang, thành phần giao diện, hook, dịch vụ và bài kiểm thử của cùng quy trình gần nhau.

| Tính năng | Trang | Thành phần | Hook | Dịch vụ |
| --- | --- | --- | --- | --- |
| pos | PosOrderPage.tsx | CollectPaymentDialog.tsx | useCollectPayment.ts | posOrders.ts |
| preparation | PreparationPage.tsx | KitchenTicketCard.tsx | usePreparationQueue.ts | kitchenTickets.ts |
| admin | RevenuePage.tsx | RevenueFilters.tsx | useRevenueReport.ts | reports.ts |

- Dùng PascalCase cho thành phần và kiểu dữ liệu, camelCase cho hàm và dịch vụ, tiền tố `use` cho hook. Đặt tên hàm theo thao tác của nhân viên, như `collectPayment` hoặc `markReady`.
- Xuất trang định tuyến và thao tác cần chia sẻ qua `index.ts` của tính năng. Nhập phần kết nối, phiên và định dạng dùng chung từ `shared/`. Giữ thành phần, bộ nhớ đệm nội bộ và hook riêng trong từng tính năng.
- Hàm dịch vụ gọi API. Hook quản lý trạng thái chờ, hủy yêu cầu đọc, đánh dấu dữ liệu cần tải lại và phục hồi sau lỗi. Thành phần hiển thị dữ liệu và phát lệnh. Dùng cùng điều kiện về quyền và trạng thái khi hiển thị nút lẫn khi xử lý thao tác.

## Biểu mẫu, bảng và trạng thái yêu cầu

| Tình huống | Cách giao diện xử lý |
| --- | --- |
| Nhập và kiểm tra dữ liệu | Dùng Ant Design Form với nhãn nhìn thấy được. Bắt buộc chọn bàn khi DINE_IN, xóa tableId khi TAKEAWAY. Gắn lỗi 400 VALIDATION_FAILED trong details.fields vào đúng trường. Giữ dữ liệu người dùng nhập khi có lỗi mạng hoặc lỗi kiểm tra. |
| Danh sách từ máy chủ | Dùng Ant Design Table, lấy ID tài nguyên làm rowKey. Chuyển số trang bắt đầu từ 1 của bảng sang số trang bắt đầu từ 0 của API. Về trang đầu khi đổi bộ lọc. Bỏ qua phản hồi cũ khi đổi từ khóa hoặc trang. |
| Đang chờ, trống và ngoại tuyến | Báo đang tải lần đầu. Khi đọc thành công nhưng danh sách trống, có thể hiện “Chưa có đơn chờ pha chế”. Nếu tải lại thất bại, giữ dữ liệu đã xác nhận, đánh dấu dữ liệu cũ và cho thử lại. Khi thao tác ghi hết thời gian chờ, báo rõ kết quả chưa xác định. |
| Thao tác ghi | Hiện trạng thái chờ trên đúng đơn và thao tác. Chặn ngay lần nhấn tiếp theo khi yêu cầu đang gửi. Chỉ đổi trạng thái thanh toán hoặc pha chế sau khi API trả kết quả. Khi kết nối lại, nhân viên chủ động quyết định gửi lại thao tác. |
| Khả năng tiếp cận | Dùng chữ cho tổng tiền và thao tác trên phiếu. Mỗi màu trạng thái có nhãn tiếng Việt. Hỗ trợ chọn bằng bàn phím, xác nhận hộp thoại và trả tiêu điểm về nút đã mở hộp thoại. Số lượng, kích cỡ, phần thêm và ghi chú phải dễ đọc tại quầy pha chế. |

### Ví dụ thu 60.000 đồng

1. CASHIER mở đơn LC-00042 ở PLACED/UNPAID. POS hiển thị tổng tiền đã lưu. Hộp thoại ghi “Đã nhận 60.000 ₫” để thu ngân xác nhận sau khi nhận tiền.
2. Nút gọi `useCollectPayment`. Hook kiểm tra vai trò và trạng thái, khóa gửi cho đơn này rồi gọi `collectPayment(order.id, order.total)`. Dịch vụ gửi `POST /orders/42/payments` dưới `/api/v1`, với JSON `{"amount":60000}` và bearer token của phiên. Máy chủ xác định thu ngân.
3. Cả 201 và 200 đều trả hóa đơn hợp lệ. Hiện số hóa đơn, thu ngân, thời gian và số tiền từ máy chủ. Tải lại chi tiết đơn và danh sách bị ảnh hưởng. “In lại hóa đơn” gọi `GET /orders/42/invoice`.
4. Nếu mất kết nối sau khi gửi, hiện “Đang kiểm tra kết quả thu tiền”. Đọc lại đơn và hóa đơn. Nếu đã có hóa đơn, hiển thị ngay. Nếu xác nhận được đơn còn chưa trả, cho thu ngân chủ động gửi lại đúng đơn và số tiền. Trong lúc chưa rõ kết quả, giữ đơn trên màn hình và tránh yêu cầu khách đưa tiền lần hai.
5. Khi gặp 409 PAYMENT_AMOUNT_MISMATCH hoặc ORDER_STATE_CONFLICT, đọc lại đơn và hiển thị thao tác còn hợp lệ. Giao diện khóa nút để tránh nhấn lặp. Giao dịch và ràng buộc duy nhất tại backend xử lý trường hợp hai thu ngân ở hai phiên khác nhau.

### Phiên đăng nhập và đăng ký nhận tin

Dùng HTTP client chung để gửi thông tin xác thực, giải mã lỗi và nhận tệp. Giữ ID ở dạng chuỗi, VND ở dạng số nguyên, định dạng thời gian theo Asia/Ho_Chi_Minh. Khi gặp 401, kết thúc phiên hết hạn và về trang đăng nhập. Với 403, đọc lại tài khoản hoặc hiện thông báo từ chối truy cập. Ẩn thao tác ngoài quyền và kiểm tra quyền cả khi mở đường dẫn trực tiếp. Backend kiểm tra quyền độc lập.

Gắn đăng ký STOMP với vai trò và màn hình đang dùng. Đăng ký sau CONNECT thành công, đăng ký lại và đọc dữ liệu mới qua REST khi nối lại. Khi rời màn hình, hủy đăng ký, gỡ bộ lắng nghe kết nối lại và hủy các yêu cầu đọc đang chờ. Khi đăng xuất, đóng kết nối và xóa dữ liệu giao diện theo tài khoản. Bỏ qua phản hồi đến muộn của tài khoản cũ. [Quy trình kết nối và đồng bộ](FE-ARCHITECTURE.md)

## Kiểm thử và quy trình Git

| Phạm vi | Kết quả mong đợi |
| --- | --- |
| Thành phần và dịch vụ POS | Nhấn xác nhận hai lần chỉ gửi một yêu cầu đang xử lý. Phản hồi 201 và 200 khi gửi lại hiển thị cùng hóa đơn. Giả lập hết thời gian chờ sau khi máy chủ đã ghi, rồi tìm lại hóa đơn qua API. |
| Pha chế với hai phiên | Một thẻ trình duyệt nhận phiếu đã thanh toán. Thẻ còn lại nhận 409 khi cùng nhận pha, tải lại hai cột và hiển thị trạng thái đã xác nhận. Phiếu READY rời hàng đang pha. |
| Điều hướng theo vai trò | CASHIER mở trực tiếp đường dẫn quản trị thấy thông báo từ chối. BARISTA được nhận pha và báo xong. Thao tác thu tiền và bàn giao dành cho thu ngân. Khi lỗi phân quyền, màn hình bảo vệ không hiển thị dữ liệu. |
| Vòng đời đăng ký | Mở, rời, mở lại màn hình rồi kết nối lại. Gửi sự kiện trùng khi đang đọc. Kiểm tra chỉ có một đăng ký hoạt động và dữ liệu cuối cùng khớp REST. |
| Báo cáo quản trị | Với một khoản thu 60.000 đồng, kiểm tra biểu đồ, số đơn đã trả và Excel dùng cùng bộ lọc ngày/thu ngân và chỉ ghi một khoản thu. |

Kiểm thử thành phần theo hành vi nhìn thấy được, kiểm thử dịch vụ theo URL, nội dung yêu cầu và cách ánh xạ phản hồi. Chạy luồng nhiều vai trò với backend kiểm thử trước khi bàn giao thay đổi về đơn hàng. Dùng tên nhánh như `feature/pos-collection` và tiêu đề commit nêu phạm vi như `fix(pos): khôi phục hóa đơn sau khi hết thời gian chờ`. Trong yêu cầu hợp nhất mã (PR), nêu vai trò và đường dẫn bị ảnh hưởng, liên kết đặc tả đã sửa, ghi các bài kiểm thử đã chạy và đính kèm ảnh cho thay đổi trên giao diện.
