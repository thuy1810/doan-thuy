# Danh sách công việc triển khai

Cột **Cần xong trước** ghi số thứ tự của các việc phụ thuộc. Đánh dấu hoàn thành khi đã đạt tiêu chí nghiệm thu. Sau khi mỗi thành phần có cấu hình dự án, dùng lệnh biên dịch và kiểm thử được khai báo trong cấu hình đó.

| Xong | STT | Công việc | Cần xong trước | Cách nghiệm thu |
| --- | --- | --- | --- | --- |
| [ ] | 01 | Xác nhận quy định thu tiền và sửa đơn | — | Ghi quyết định của quán hoặc giảng viên và cập nhật các đặc tả liên quan. |
| [ ] | 02 | Viết tài liệu kiến trúc và quy ước Android | — | Đối chiếu đăng nhập, giỏ nháp, UUID chờ xác nhận, theo dõi đơn và mở đơn từ thông báo với đặc tả API và yêu cầu Android. |
| [ ] | 03 | Khởi tạo Spring Boot, MySQL và Flyway | — | Khởi tạo từ cơ sở dữ liệu trống, khởi động lại và kiểm tra lịch sử cập nhật cấu trúc vẫn đầy đủ. |
| [ ] | 04 | Cung cấp một món mẫu có kích cỡ và phần thêm qua API | 03 | Đọc danh mục và chi tiết món từ API đang chạy. |
| [ ] | 05 | Khởi tạo web React/Vite và ứng dụng Kotlin/Compose | 02, 04 | Cả hai ứng dụng hiển thị cùng một món từ API bằng nhãn tiếng Việt. |
| [ ] | 06 | Đăng ký, đăng nhập và điều hướng theo vai trò | 03, 05 | Khách đăng ký và đăng nhập trên Android. Từng vai trò nhân viên vào đúng màn hình web. API từ chối khách gọi chức năng nhân viên. |
| [ ] | 07 | Báo giá dùng chung và lưu giỏ hàng Android | 04, 06 | Mở lại giỏ từ Room. Kiểm tra tổng tiền theo kích cỡ, phần thêm và khuyến mãi cho cả đơn tại bàn và mang đi. |
| [ ] | 08 | Đặt món trên Android, xem mã đơn và lịch sử | 01, 07 | Giả lập mất phản hồi, gửi lại cùng khóa và nội dung thì chỉ có một đơn. Đổi giá trước khi đặt thì khách phải xác nhận lại. Kiểm tra khách chỉ đọc được đơn của mình. |
| [ ] | 09 | Tra cứu chính xác mã đơn trên web thu ngân | 08 | Tìm thấy đơn hai ly tổng 60.000 đồng ở trạng thái PLACED/UNPAID. Mã không khớp trả về danh sách trống. |
| [ ] | 10 | Tạo đơn tại quầy cho khách vãng lai | 07, 09 | Chọn món như trên Android, so sánh báo giá và từng dòng món đã lưu. |
| [ ] | 11 | Thu tiền và in hóa đơn | 09 | Hai thu ngân xác nhận đồng thời chỉ tạo một khoản thu và một hóa đơn, cả hai nhận cùng số hóa đơn. Từ chối số tiền sai. |
| [ ] | 12 | Hủy hoặc thay đơn chưa thanh toán | 10, 11 | Gửi lại yêu cầu thay đơn chỉ tạo một đơn mới. Khi sửa đơn đồng thời với thu tiền, chỉ một thao tác thành công trên đơn gốc. |
| [ ] | 13 | Pha chế và bàn giao đơn đã thanh toán | 11 | Kiểm tra hàng đợi chỉ nhận đơn đã thu tiền, hai nhân viên cùng nhận pha chỉ một người thành công. Báo READY, bàn giao và kiểm tra COMPLETED trong lịch sử của khách. |
| [ ] | 14 | Phát sự kiện STOMP sau khi giao dịch đã ghi thành công | 12, 13 | Ngắt kết nối trong lúc đơn đổi trạng thái. Kết nối lại, đăng ký nhận tin rồi đọc REST. Kiểm tra trạng thái hiện tại và việc từ chối đăng ký sai quyền. |
| [ ] | 15 | Báo món sẵn sàng qua FCM | 13 | Thiết bị của chủ đơn nhận thông báo và mở đúng đơn. Kiểm tra tách biệt tài khoản, gỡ token khi đăng xuất và đọc được REST khi gửi thông báo thất bại. |
| [ ] | 16 | Quản lý thực đơn, giá theo cỡ, phần thêm và ảnh | 04, 06, 11 | Đổi giá và tình trạng còn bán trên web quản trị, kiểm tra trên Android rồi in lại hóa đơn cũ theo giá đã lưu. |
| [ ] | 17 | Quản lý bàn, khuyến mãi và nhân viên | 06, 07 | Chọn bàn đang hoạt động, áp dụng khuyến mãi đủ điều kiện và kiểm tra tài khoản nhân viên đã khóa mất quyền truy cập. |
| [ ] | 18 | Lập phiếu nhập và xuất nguyên liệu | 03, 06 | Đối chiếu số dư đã ghi sổ. Thử xuất vượt tồn và kiểm tra mọi dòng của phiếu đều chưa làm thay đổi số dư. |
| [ ] | 19 | Báo cáo doanh thu, món bán chạy và xuất Excel | 11 | Tạo đơn đã trả và chưa trả ở hai phía mốc nửa đêm. Lọc theo thời điểm thu và thu ngân, đếm lượng đồ uống đã bán, đối chiếu tổng trên màn hình với Excel. |
| [ ] | 20 | Đóng gói và chạy thử toàn hệ thống | 01–19 | Triển khai từ cơ sở dữ liệu trống. Bán qua Android và POS, đối chiếu OpenAPI và Postman với API, khởi động lại và kiểm tra dữ liệu cùng ảnh món. |

## Các mốc trình diễn

- [ ] Sau việc 05, cho thấy hai ứng dụng đọc cùng thực đơn.
- [ ] Sau việc 09, ngắt phản hồi khi đặt món trên Android, gửi lại và tra đúng một đơn tại POS.
- [ ] Sau việc 13, trình diễn thu tiền, pha chế và bàn giao.
- [ ] Sau việc 15, trình diễn khôi phục kết nối và nhận thông báo món sẵn sàng.
- [ ] Sau việc 19, đối soát hóa đơn, báo cáo ngày và tệp Excel.
- [ ] Sau việc 20, chạy lại toàn bộ kịch bản trên bản đã đóng gói.
