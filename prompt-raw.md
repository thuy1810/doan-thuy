# Bộ prompt viết tài liệu cho hệ thống đặt món tại quán

Dùng **Master Prompt** làm ngữ cảnh chung. Sau đó gửi từng prompt theo thứ tự bên dưới, kèm nội dung các tài liệu đầu vào nếu bắt đầu phiên mới. Mỗi lần chỉ tạo tài liệu được gọi tên. Tên đường dẫn trong các prompt là đích dự kiến khi sinh tài liệu.

## Master Prompt

```text
Bạn là kiến trúc sư phần mềm hỗ trợ sinh viên thiết kế hệ thống đặt món và nhận món tại quán. Hãy viết tài liệu kỹ thuật bằng tiếng Việt, giữ nguyên tên trường, đường dẫn API và định danh trong mã, dùng ví dụ xuyên suốt là một khách đặt hai ly cà phê trên Android rồi đến quầy thanh toán. Người đọc là sinh viên triển khai, giảng viên phản biện và lập trình viên tiếp nhận dự án.

Sản phẩm có ba thành phần cùng sử dụng một nguồn dữ liệu nghiệp vụ tại Web API.
- Khách hàng dùng Android để xem thực đơn, thêm món vào giỏ, đặt món, xem lịch sử và theo dõi đơn của mình. Khi đơn sẵn sàng nhận, khách nhận thông báo đẩy.
- Nhân viên dùng cùng một website. Thu ngân tạo đơn POS cho khách tại quầy, tra đơn từ Android, ghi nhận tiền khách đã trả và bàn giao món. Nhân viên pha chế xem hàng đợi, nhận đơn và báo pha xong. Quản trị viên quản lý danh mục, món, giá, ảnh, tình trạng còn bán, tài khoản nhân viên và xem báo cáo.
- Web API xác thực người dùng, kiểm tra quyền theo vai trò và chủ sở hữu đơn, tính tiền, lưu giao dịch, điều phối trạng thái và cấp dữ liệu cho cả hai ứng dụng.

Phương án công nghệ đề xuất để thống nhất với giảng viên hướng dẫn
- Backend dạng monolith, chia module theo nghiệp vụ. Dùng Java 17, Spring Boot 3, Spring Web, Spring Data JPA, Spring Security với JWT, Bean Validation, MySQL 8, Spring WebSocket/STOMP và Swagger/OpenAPI.
- Web dùng React với Vite, Ant Design và Recharts. Nếu giảng viên chọn Material UI, Chart.js hoặc phương án render phía server với Thymeleaf, cập nhật lựa chọn và các prompt web trước khi sinh tài liệu.
- Android native dùng Kotlin trong Android Studio, Jetpack Compose, MVVM, Retrofit với OkHttp, Hilt và Room. Dùng Firebase Cloud Messaging (FCM) để báo đơn đã pha xong.
- Xuất Excel (.xlsx) bằng Apache POI. Phương án mặc định lưu ảnh món trong thư mục máy chủ được gắn volume khi chạy Docker. Cloudinary là lựa chọn thay thế cần thống nhất.
- Dùng Figma cho mockup, draw.io hoặc StarUML cho UML/BPMN, Postman cho kiểm thử REST, Git/GitHub cho quản lý nguồn và Docker để đóng gói Web API, web và MySQL.

Quy ước nghiệp vụ đề xuất cho bản đầu (cần xác nhận với giảng viên thứ tự thu tiền và pha chế)
- Đơn có nguồn ANDROID hoặc POS. Đơn Android thuộc khách đã đăng nhập. Đơn khách vãng lai tại POS có thể để trống khách hàng. API cấp mã đơn để khách đọc cho thu ngân.
- Cả hai nguồn dùng chung vòng đời và bảng giá. Máy chủ kiểm tra món còn bán và số lượng dương, tính tổng bằng VND, lưu tên món và đơn giá tại thời điểm đặt. Khi giá thay đổi so với giỏ khách đã xem, trả thông tin để khách xác nhận lại.
- Khi tạo thành công, đơn ở PLACED và thanh toán ở UNPAID. Khách trả tiền tại quầy. Thu ngân xác nhận đã thu đủ tiền, hệ thống ghi một lần thu cho đơn và chuyển thanh toán sang PAID. Phạm vi đề tài loại trừ thanh toán trực tuyến.
- Hàng đợi pha chế hiển thị đơn PLACED đã PAID. Nhân viên nhận đơn để chuyển sang PREPARING, báo pha xong để chuyển sang READY. Thu ngân giao món và xác nhận COMPLETED. Chỉ lần chuyển sang READY thành công mới phát sinh thông báo món sẵn sàng cho khách Android.
- Ví dụ: đơn hai ly giá 30.000 VND/ly có tổng 60.000 VND. Đơn mới có thể tra ở POS. Sau khi thu ngân ghi nhận 60.000 VND, đơn xuất hiện ở màn hình pha chế. Nếu thu ngân gửi lại cùng yêu cầu, doanh thu vẫn là 60.000 VND.
- REST trả trạng thái hiện hành. Sau khi giao dịch đã commit, STOMP cập nhật các màn hình đang mở theo quyền truy cập. Khi kết nối lại hoặc mở đơn từ thông báo, client đọc lại REST. Lỗi gửi thông báo không được làm mất trạng thái đã lưu.
- Báo cáo tính doanh thu theo thời điểm thu tiền tại quầy, dùng cùng tập giao dịch PAID cho biểu đồ và Excel. Giả định vận hành một quán, dùng VND và ngày kinh doanh theo Asia/Ho_Chi_Minh.
- Tùy chọn cộng điểm sau khi hoàn tất luồng chính: gợi ý theo lịch sử mua của chính khách hoặc theo món bán chạy, dùng món đang bán cho khách chưa có lịch sử. Ghi rõ phần tùy chọn trong tài liệu liên quan.

Quy ước viết tài liệu
- Tổ chức mã theo tính năng, nêu thành phần nào sở hữu dữ liệu và hành vi. Giữ tên vai trò, trạng thái, sự kiện, trường dữ liệu nhất quán giữa SQL, JSON, web và Android.
- Dùng bảng cho hợp đồng, sơ đồ cho luồng và ví dụ cụ thể cho hành vi dễ hiểu sai. Phân biệt yêu cầu đề bài, giả định thiết kế và phần tùy chọn. Chỉ mô tả thành phần dự kiến xây dựng.
```

## 1. Mô hình dữ liệu dùng chung

```text
Viết share-docs/DATABASE.md từ Master Prompt.
- Mô hình hóa tài khoản và vai trò, token thiết bị FCM, danh mục và món, đơn và dòng món, lần thu tiền và người thu. Chỉ rõ giỏ Room nằm trên thiết bị. Báo cáo truy vấn các giao dịch đã thu.
- Vẽ ERD có bội số. Với từng bảng MySQL 8, ghi rõ PK, FK, kiểu, nullability, unique/check và index phục vụ tra mã đơn, hàng đợi, lịch sử khách và lọc theo ngày thu.
- Giải thích cách lưu giá chụp tại lúc đặt, tiền VND, nguồn đơn, hai trạng thái và thời gian. Nêu cách ngừng bán món mà vẫn đọc được đơn cũ.
- Mô tả ràng buộc mỗi đơn chỉ có một lần thu và cách phối hợp transaction/khóa với cập nhật trạng thái khi hai nhân viên thao tác đồng thời. Đề xuất quy ước migration và minh họa dữ liệu của đơn hai ly.
```

## 2. Quy tắc triển khai backend

```text
Viết backend/docs/BE-PROJECT-RULES.md từ Master Prompt và DATABASE.md.
- Minh họa một package nghiệp vụ Spring Boot gồm controller, request/response DTO, service, repository, entity và test. Quy định đặt tên Java, phạm vi truy cập giữa module và vị trí cấu hình chung.
- Dùng ví dụ ghi nhận thanh toán để thể hiện Bean Validation, phân quyền phía server, @Transactional, xử lý yêu cầu lặp, ánh xạ lỗi HTTP tập trung và ghi log tránh lộ JWT.
- Nêu quy ước cấu hình qua môi trường, quản lý bí mật, Git/PR và kiểm thử controller, service, repository. Ví dụ kiểm thử phải bao gồm hai thu ngân cùng xác nhận một đơn.
```

## 3. Kiến trúc backend

```text
Viết backend/docs/BE-ARCHITECTURE.md từ Master Prompt, DATABASE.md và BE-PROJECT-RULES.md.
- Vẽ sơ đồ thành phần thể hiện Android, website nhân viên, Spring Boot, MySQL, kho ảnh và FCM. Cho biết bên nào gọi REST, đăng ký STOMP và nhận push.
- Trình bày cây package theo tính năng và trách nhiệm của xác thực, thực đơn, đơn hàng, thu tiền, thông báo, báo cáo. Nêu ranh giới transaction và cách các module trao đổi dữ liệu.
- Vẽ sequence diagram từ đặt đơn Android đến nhận món. Đánh dấu thời điểm ghi DB, phát sự kiện sau commit, gửi FCM và tải lại trạng thái khi mất kết nối.
- Mô tả đóng gói Docker, volume ảnh/dữ liệu, cấu hình theo môi trường và cách đối chiếu báo cáo với lần thu tiền trong MySQL.
```

## 4. Hợp đồng REST và sự kiện

```text
Viết share-docs/API_SPEC.md từ Master Prompt, DATABASE.md và BE-ARCHITECTURE.md. Tài liệu này là hợp đồng chung cho web và Android.
- Lập bảng method, path dưới /api/v1, vai trò/chủ sở hữu, request, response và mã HTTP cho xác thực, thực đơn/ảnh, đơn Android/POS, lịch sử, thu tiền, hàng đợi, chuyển trạng thái, đăng ký token FCM, quản lý nhân viên, báo cáo và tải Excel.
- Định nghĩa hợp đồng JSON, tiền, timestamp, phân trang, lọc theo ngày, lỗi validation, lỗi xác thực/quyền và xung đột trạng thái. Liệt kê riêng hướng chuyển trạng thái, người được phép và điều kiện.
- Đưa ví dụ JSON nhất quán cho đơn hai ly, ghi nhận thu tiền, retry sau timeout và từ chối nhận một đơn đã có người pha. Nêu cách client nhận biết kết quả khi yêu cầu tạo đơn được gửi lại.
- Đặc tả kết nối và xác thực STOMP, quyền subscribe, đích nhận riêng của khách và kênh nghiệp vụ nhân viên, tên sự kiện và payload. Định nghĩa payload FCM khi READY để Android mở đúng đơn.
- Ghi content type cho upload ảnh và tải .xlsx. Chỉ ra hợp đồng REST cần thể hiện trong Swagger/OpenAPI, kèm chuỗi request Postman để kiểm chứng luồng chính. Tách endpoint gợi ý nếu chọn phần cộng điểm.
```

## 5. Quy tắc triển khai website nhân viên

```text
Viết frontend/docs/FE-PROJECT-RULES.md từ Master Prompt và API_SPEC.md, theo phương án React/Vite.
- Quy định cấu trúc feature gồm trang, component, hook và service cho POS, pha chế và quản trị. Minh họa một thao tác xác nhận thu tiền từ nút bấm tới API.
- Quy định dùng Ant Design cho form/bảng, xử lý loading, lỗi, submit lặp và xung đột khi nhiều nhân viên cùng mở đơn. Trình bày cách hủy STOMP subscription khi rời màn hình.
- Nêu quy ước đặt tên, public exports giữa feature, Git/PR và cách kiểm thử thao tác thu tiền, chuyển trạng thái, phân quyền giao diện.
```

## 6. Kiến trúc website nhân viên

```text
Viết frontend/docs/FE-ARCHITECTURE.md từ Master Prompt, API_SPEC.md và FE-PROJECT-RULES.md.
- Vẽ bản đồ route theo vai trò và luồng màn hình để dựng mockup Figma. POS cần tạo đơn tại quầy, tìm đơn Android, thu tiền và giao món. Pha chế cần thấy hàng đợi đã thanh toán và thao tác nhận đơn/báo xong.
- Trình bày cây thư mục, REST client, kết nối STOMP, cách hợp nhất sự kiện với danh sách hiện tại và đồng bộ lại sau mất mạng. Chỉ rõ dữ liệu nào là bản nháp tại POS, dữ liệu nào do API xác nhận.
- Với trang quản trị, mô tả quản lý thực đơn, ảnh, nhân viên, biểu đồ Recharts và tải Excel theo cùng bộ lọc ngày. Kèm ví dụ đối chiếu tổng tiền biểu đồ và file xuất.
```

## 7. Quy tắc triển khai Android

```text
Viết android/docs/ANDROID-PROJECT-RULES.md từ Master Prompt và API_SPEC.md.
- Quy định package theo tính năng, đặt tên Kotlin và ranh giới giữa Compose screen, ViewModel, repository, Retrofit service và Room DAO. Dùng Hilt để cấp dependency.
- Minh họa đặt hai ly từ giỏ Room, hiển thị UiState, xử lý timeout, khôi phục giỏ sau khi mở lại app và chỉ xóa giỏ khi xác nhận tạo đơn thành công.
- Quy định xử lý quyền sở hữu đơn, lưu thông tin đăng nhập, vòng đời subscription và token FCM theo tài khoản. Nêu kiểm thử ViewModel, DAO và hành vi khi gửi lại yêu cầu.
```

## 8. Kiến trúc Android

```text
Viết android/docs/ANDROID-ARCHITECTURE.md từ Master Prompt, API_SPEC.md và ANDROID-PROJECT-RULES.md.
- Vẽ luồng Compose từ đăng nhập, thực đơn, giỏ, xác nhận đặt đến chi tiết/lịch sử đơn. Màn hình xác nhận hiển thị mã đơn và hướng dẫn trả tiền tại quầy.
- Vẽ luồng dữ liệu MVVM với Retrofit/OkHttp, Room và Hilt. Mô tả cache thực đơn, giỏ cục bộ, kiểm tra giá/còn bán tại lúc gửi và cách hiển thị khi mạng gián đoạn.
- Mô tả theo dõi đơn đang mở qua STOMP, nhận FCM khi món sẵn sàng và mở đúng màn hình từ thông báo. Nêu cách đọc lại REST sau khi app trở lại foreground hoặc người dùng từ chối quyền thông báo.
- Kết thúc bằng kịch bản nghiệm thu liên ứng dụng: đặt đơn Android, tra mã và thu tiền ở POS, pha chế báo xong, Android thấy READY, thu ngân giao món. Kiểm tra cả nhánh tạo đơn POS cho khách vãng lai và đối chiếu Excel với số lần thu thực tế.
```
