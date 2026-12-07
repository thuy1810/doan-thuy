# Kế hoạch triển khai La Cà Tea & Coffee

Mục tiêu là hoàn thành một lượt bán hàng tại quán, từ lúc khách đặt món trên Android đến lúc nhân viên giao đồ uống và quản lý đối soát doanh thu. Dự án hiện có sáu tài liệu đặc tả cùng bộ nhận diện của quán. Khi triển khai, dùng [đặc tả API](../share-docs/API_SPEC.md), [thiết kế cơ sở dữ liệu](../share-docs/DATABASE.md) và tài liệu kiến trúc của từng thành phần làm căn cứ. [Danh sách công việc](todo.md) ghi rõ việc nào cần làm trước và cách nghiệm thu.

| Mốc | Công việc | Kết quả cần trình diễn |
| --- | --- | --- |
| 1. Dựng nền dự án | Xác nhận quy trình vận hành, hoàn thiện tài liệu Android, khởi tạo API, MySQL và hai ứng dụng. | Flyway khởi tạo được cơ sở dữ liệu trống. Web và Android đọc cùng một món mẫu. |
| 2. Đặt và tra cứu đơn | Làm xác thực, báo giá từ máy chủ, lưu giỏ trên Android, gửi đơn và tra cứu tại quầy. | Khách đặt hai ly giá 30.000 đồng/ly rồi gửi lại sau khi mất phản hồi. Thu ngân tra được đúng một đơn chưa thanh toán, tổng 60.000 đồng. |
| 3. Bán hàng tại quầy | Tạo đơn cho khách đến quầy, sửa đơn chưa thanh toán, thu tiền, in hóa đơn, pha chế và bàn giao. | Hai thu ngân cùng xác nhận vẫn nhận cùng một hóa đơn. Khi giao món xong, khách thấy đơn đã hoàn tất. |
| 4. Cập nhật trạng thái | Phân quyền nhận sự kiện STOMP, khôi phục khi kết nối lại và gửi thông báo khi món sẵn sàng qua FCM. | Màn hình nhân viên lấy lại đúng trạng thái sau khi mất mạng. Khách mở được đơn hiện tại từ thông báo. |
| 5. Quản trị và đối soát | Quản lý thực đơn, nhân viên, khuyến mãi, bàn và kho. Lập báo cáo doanh thu, món bán chạy và xuất Excel. | Quản lý đổi giá món, tra lại hóa đơn trước khi đổi giá và đối chiếu số tiền đã thu với tệp Excel. |
| 6. Đóng gói và trình diễn | Đóng gói API, web và MySQL bằng Docker, rồi kết nối ứng dụng Android với hệ thống đã triển khai. | Cài mới và bán hàng được qua cả hai kênh. Sau khi khởi động lại, giao dịch và ảnh món vẫn còn. |

## Quyết định và điều kiện triển khai

- Xác nhận với quán hoặc giảng viên hai quy định: có phải thu đủ tiền trước khi pha chế và có dừng sửa đơn ngay khi thu tiền hay không. Chốt trước khi lập trình các bước chuyển trạng thái. Có thể làm phần khởi tạo, thực đơn và đăng nhập trong thời gian chờ.
- Hai kênh bán hàng dùng chung cách báo giá trên máy chủ. Thêm tệp cập nhật cấu trúc cơ sở dữ liệu theo từng tính năng. Lưu tên và giá tại thời điểm bán để in lại được hóa đơn sau khi thực đơn thay đổi.
- Kiểm tra trên MySQL rằng nhiều yêu cầu thu tiền đồng thời vẫn chỉ tạo một giao dịch. Hoàn tất bước này trước khi xây hàng đợi pha chế và báo cáo. Dùng số nguyên VND và ngày kinh doanh theo múi giờ của quán để đối soát.
- Hoàn thành luồng REST trước khi thêm STOMP và FCM. Để kiểm tra thông báo đẩy thực tế, cần một dự án Firebase cùng thiết bị đã đăng ký hoặc máy giả lập tương thích.
- Giá món trong ví dụ là dữ liệu kiểm thử. Gợi ý món cho khách là tính năng tùy chọn sau khi nghiệm thu các chức năng chính.

Các mốc được sắp theo thứ tự phụ thuộc. Lịch thực hiện sẽ căn cứ vào hạn nộp và thời gian của nhóm.
