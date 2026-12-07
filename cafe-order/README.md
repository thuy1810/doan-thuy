# Ứng dụng đặt món và quản lý bán hàng cho quán cà phê

## La Cà Tea & Coffee

![Ảnh đại diện theo mùa của La Cà Tea & Coffee trên Facebook](frontend/public/brand/la-ca-facebook.jpg)

**La Cà Tea & Coffee By ACE** công bố địa chỉ tại **Cổng làng Xuân Phương, Phú Bình, Thái Nguyên**. [Trang Facebook của quán](https://www.facebook.com/profile.php?id=61595325506424)

[Hồ sơ quán](frontend/public/brand/cafe.json) chứa tên hiển thị tiếng Việt, địa chỉ, mô tả ảnh và liên kết liên hệ để dùng trên giao diện.

Tên đề tài: **Xây dựng ứng dụng đặt món và quản lý bán hàng cho quán cà phê**.

| Thư mục | Trách nhiệm |
| --- | --- |
| `backend/` | API Spring Boot 3 và MySQL 8. Quản lý thực đơn, đơn hàng, hóa đơn và các khoản thu tại quầy. |
| `frontend/` | Website React/Vite dành cho thu ngân, nhân viên pha chế và quản lý. |
| `android/` | Ứng dụng Kotlin và Jetpack Compose để khách xem thực đơn, đặt món và theo dõi tiến độ pha chế. |
| `share-docs/` | Mô hình dữ liệu và đặc tả API dùng chung cho hai ứng dụng. |

Đề tài bao gồm phục vụ tại bàn và mang đi, chọn kích cỡ và phần thêm, quản lý bàn, khuyến mãi và kho nguyên liệu cơ bản. Cả hai ứng dụng dùng chung một Web API.

[Bản mô tả đề tài](../master-prompt.md) quy định công nghệ và quy ước kỹ thuật. [Bộ yêu cầu viết tài liệu](../prompt-raw.md) mô tả từng tài liệu cần bàn giao. Trước khi triển khai quy trình đơn hàng, cần xác nhận với giảng viên thời điểm thu tiền so với thời điểm bắt đầu pha chế.
