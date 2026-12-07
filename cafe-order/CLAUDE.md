# La Cà Tea & Coffee — ngữ cảnh dự án

Xây dựng hệ thống đặt món và quản lý bán hàng cho một quán tại **Cổng làng Xuân Phương, Phú Bình, Thái Nguyên**. Khách đặt món trên Android. Thu ngân, nhân viên pha chế và quản lý dùng chung một website. Hai ứng dụng dùng chung API Spring Boot. **Viết toàn bộ tài liệu dự án, trao đổi và nội dung giao diện bằng tiếng Việt.** Dùng tên đã công bố và hình ảnh của quán. Giữ nguyên định danh kỹ thuật trong mã, API và cơ sở dữ liệu. Giá món trong đặc tả là dữ liệu kiểm thử. [Hồ sơ quán](frontend/public/brand/cafe.json)

## Bắt đầu một phiên làm việc

Làm việc trong `cafe-order/`. Các đường dẫn trong tài liệu này tính từ thư mục đó. Khi bàn giao, dự án đã có sáu tài liệu đặc tả và bộ nhận diện. Mã ứng dụng, cấu hình biên dịch và bộ kiểm thử chạy được còn phải triển khai. Kiểm tra cây thư mục để biết tình trạng hiện tại. Khi thành phần đã có cấu hình dự án, dùng lệnh biên dịch và kiểm thử khai báo tại đó.

| Nội dung công việc | Tài liệu cần đọc |
| --- | --- |
| Mô hình dữ liệu, cập nhật cấu trúc, tiền, kho, báo cáo | [Thiết kế cơ sở dữ liệu](share-docs/DATABASE.md) |
| REST, lỗi, phân quyền, gửi lại yêu cầu, STOMP, FCM | [Đặc tả API](share-docs/API_SPEC.md) |
| Phân chia mô-đun và giao dịch phía máy chủ | [Kiến trúc backend](backend/docs/BE-ARCHITECTURE.md) và [quy ước backend](backend/docs/BE-PROJECT-RULES.md) |
| Màn hình thu ngân, pha chế và quản trị | [Kiến trúc web](frontend/docs/FE-ARCHITECTURE.md) và [quy ước web](frontend/docs/FE-PROJECT-RULES.md) |
| Tài liệu Android | Đặc tả API và mục 7–8 trong [bộ yêu cầu viết tài liệu](../prompt-raw.md). Hai tệp dự kiến là `android/docs/ANDROID-PROJECT-RULES.md` và `android/docs/ANDROID-ARCHITECTURE.md`. |

Đọc [bản mô tả đề tài](../master-prompt.md) để nắm phạm vi và giả định thiết kế. Tài liệu trong dự án này là căn cứ chính thức của La Cà. Thư mục bên cạnh `Fullstack-docs/` chứa mẫu tham khảo và một số bản đồng bộ. Làm theo yêu cầu hiện tại của người dùng, đọc đặc tả liên quan và kiểm tra triển khai thực tế. Khi đổi một quy ước dùng chung, cập nhật cả tài liệu quy định quy ước đó lẫn các thành phần sử dụng.

## Các thành phần

- **Backend** dùng Java 17, Spring Boot 3, Spring Web, Spring Data JPA, Bean Validation, Spring Security với JWT, MySQL 8 và Flyway. Chia ứng dụng nguyên khối thành các mô-đun theo nghiệp vụ. Dùng Spring WebSocket/STOMP cho cập nhật trực tiếp, Swagger/OpenAPI cho REST, Apache POI để xuất Excel và vùng lưu trữ bền vững trên máy chủ cho ảnh món. Dự kiến triển khai bằng Docker.
- **Website nhân viên** dùng React, Vite, Ant Design và Recharts. TypeScript là phương án đề xuất. CASHIER tạo đơn tại quầy (POS), tra đơn Android theo mã, thu tiền và giao món. BARISTA nhận đơn đã thanh toán và báo pha xong. ADMIN quản lý món, kích cỡ, phần thêm, ảnh, bàn, khuyến mãi, nhân viên, kho nguyên liệu và báo cáo.
- **Ứng dụng Android** dùng Kotlin, Jetpack Compose, MVVM, Retrofit/OkHttp, Hilt và Room. CUSTOMER chọn dùng tại bàn hoặc mang đi, đặt món và đọc lịch sử của mình. Room lưu giỏ nháp và khóa của yêu cầu chờ xác nhận. FCM báo chủ đơn khi món sẵn sàng. Gợi ý theo lịch sử đã thanh toán hoặc món bán chạy là tính năng tùy chọn.

## Quy tắc nghiệp vụ dùng chung

1. Android và POS dùng cùng cách báo giá trên máy chủ và vòng đời đơn. Lưu tên món, kích cỡ, phần thêm và giá tại thời điểm đặt. Nếu báo giá đổi, người dùng phải xác nhận lại. Khi gửi lại cùng một yêu cầu tạo hoặc thay đơn, dùng đúng UUID và nội dung đã gửi.
2. Đơn mới có trạng thái `PLACED/UNPAID`. Khách thanh toán đủ tại quầy. Khi thu ngân xác nhận, một giao dịch phải ghi đồng thời khoản thu, hóa đơn và trạng thái `PAID`. Nếu hai thu ngân cùng xác nhận đơn hai ly giá 30.000 đồng/ly, cả hai phải nhận cùng hóa đơn và doanh thu chỉ tăng 60.000 đồng.
3. **Giả định cần xác nhận với quán hoặc giảng viên:** thu đủ tiền trước khi pha chế và dừng sửa đơn sau khi thanh toán. Thu ngân có thể hủy hoặc thay đơn `PLACED/UNPAID`. Nhân viên pha chế nhận đơn `PLACED/PAID`, chuyển sang `PREPARING`, sau đó báo `READY`. Thu ngân xác nhận `COMPLETED` khi bàn giao.
4. Mọi thao tác ghi đi qua REST dưới `/api/v1`. Sau khi giao dịch đã ghi thành công, phát cập nhật STOMP theo quyền qua `/ws`. Chỉ gửi thông báo READY đến thiết bị đã đăng ký của chủ đơn. Khi kết nối lại hoặc mở thông báo, ứng dụng đọc trạng thái qua REST. Máy chủ kiểm tra vai trò và quyền sở hữu trên thao tác đọc, ghi và đăng ký nhận tin.
5. Lưu thời gian theo UTC và tiền theo số nguyên VND. Báo cáo doanh thu và Excel dùng cùng tập khoản thu, lọc theo `payments.paid_at` và ngày kinh doanh tại `Asia/Ho_Chi_Minh`. Món bán chạy tính theo số ly đã thanh toán. Kho cơ bản dùng phiếu nhập và xuất thủ công.

## Chọn hướng dẫn theo công việc

Bộ hướng dẫn nằm trong [thư mục kỹ năng](../agent-skills-main/agent-skills-main/skills). Với mỗi tên bên dưới, mở `../agent-skills-main/agent-skills-main/skills/<name>/SKILL.md` trước khi áp dụng. Nếu môi trường chưa đăng ký lệnh tương ứng, đọc trực tiếp tệp. Khi công việc liên quan nhiều chuyên môn, dùng [hướng dẫn chọn kỹ năng](../agent-skills-main/agent-skills-main/skills/using-agent-skills/SKILL.md).

| Công việc | Kỹ năng và cách áp dụng |
| --- | --- |
| Viết và sửa tài liệu kỹ thuật | Dùng `documentation-and-adrs` để ghi nhận quyết định và phát hiện đặc tả lệch nhau. Dùng `context-engineering` khi cập nhật tài liệu hướng dẫn phiên làm việc này. |
| Đặc tả hoặc triển khai tính năng | Dùng `spec-driven-development` khi thiếu đặc tả, `planning-and-task-breakdown` khi cần chia việc lớn và `incremental-implementation` cho một luồng có thể kiểm tra như báo giá → đặt món → tra đơn. |
| Thiết kế REST, sự kiện hoặc DTO dùng chung | Dùng `api-and-interface-design`. Đối chiếu mã trạng thái, quyền, kiểu dữ liệu truyền qua mạng và cách xử lý khi gửi lại với đặc tả API. |
| Xây dựng hoặc sửa giao diện web nhân viên | Dùng `design-taste-frontend` cho thiết kế và `frontend-ui-engineering` cho thành phần giao diện, thao tác bàn phím, trạng thái tải/lỗi và bố cục thích ứng. Áp dụng quy trình bên dưới. |
| Lập trình Android hoặc backend | Dùng `incremental-implementation` và `test-driven-development` cho hành vi đang thay đổi. Dùng `source-driven-development` để tra tài liệu chính thức khi chưa quen API của thư viện. |
| Chẩn đoán, kiểm tra và rà soát | Dùng `debugging-and-error-recovery` để tái hiện và khoanh vùng lỗi, `browser-testing-with-devtools` để kiểm tra web khi có DevTools MCP, `code-review-and-quality` để rà phần thay đổi. Dùng `security-and-hardening` khi sửa quyền nhân viên, xử lý JWT hoặc quyền đọc dữ liệu khách. |

### Thiết kế giao diện web nhân viên

Trên máy này, hướng dẫn nằm ở `C:/Users/PV/.codex/skills/design-taste-frontend/SKILL.md`. Trên máy khác, tìm `design-taste-frontend` trong danh mục đã cài. Mở hướng dẫn khi thiết kế, lập trình, chỉnh giao diện hoặc rà soát web.

Bắt đầu từ vai trò nhân viên và thao tác chính của họ. Áp dụng quy tắc chữ, khoảng cách, tương phản và tương tác qua Ant Design. Tại POS, đặt mã đơn, tổng tiền đã lưu và nút thu tiền ở cùng một vùng nhìn thấy. Trên phiếu pha chế, trình bày số lượng, phần thêm và ghi chú để nhân viên đọc được ngay. Dùng hình ảnh của quán và nhãn tiếng Việt. Chỉ dùng bố cục giới thiệu hoặc quảng bá khi có yêu cầu làm trang công khai.

Khi giao diện đã chạy được, kiểm tra trang Vite thực tế với vai trò và dữ liệu mẫu phù hợp. Kiểm tra ở màn hình rộng và hẹp, vị trí nhận tiêu điểm bàn phím, thao tác đang chờ ghi và khôi phục sau khi kết nối lại. Ghi rõ phần đã kiểm tra và phần còn thiếu. Khi được yêu cầu viết tài liệu, bàn giao đúng tài liệu được yêu cầu.
