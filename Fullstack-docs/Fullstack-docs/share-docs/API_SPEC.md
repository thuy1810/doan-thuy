# Đặc tả API mẫu

Mẫu tham khảo cho hệ thống bán sản phẩm và giao hàng. Đồ án La Cà dùng [đặc tả API đặt món tại quán](../../../cafe-order/share-docs/API_SPEC.md).

## Tổng quan

| Thông số | Giá trị |
|---------|-------|
| Đường dẫn gốc | `/api/v1` |
| Quy ước phiên bản | Theo đường dẫn URL (`/api/v1/`, `/api/v2/`) |
| Content-Type | `application/json` |
| Mã hóa | UTF-8 |

---

## Xác thực

### Quy trình cấp token

```
┌─────────┐     POST /auth/login      ┌─────────┐
│ Ứng dụng│ ──────────────────────────▶│ Máy chủ │
│         │◀────────────────────────── │         │
└─────────┘  access_token (thân phản hồi)       └─────────┘
             refresh_token (cookie httpOnly)
```

| Token | Thời hạn | Nơi lưu |
|-------|----------|---------|
| Token truy cập | 15 phút | Bộ nhớ ứng dụng hoặc localStorage |
| Token làm mới | 7 ngày | cookie httpOnly |

### Định dạng tiêu đề

```
Authorization: Bearer <access_token>
```

### Quyền truy cập đường dẫn

- **Công khai** gồm đăng nhập, đăng ký, danh sách sản phẩm và danh mục
- **Cần xác thực** đối với các API còn lại, yêu cầu JWT hợp lệ
- **Quản trị** yêu cầu vai trò quản trị viên cho các đường dẫn dưới `/admin/*`

### Lỗi xác thực

| Mã | Trạng thái | Mô tả |
|------|--------|-------------|
| AUTH_001 | 401 | Thông tin đăng nhập sai |
| AUTH_002 | 401 | Token hết hạn |
| AUTH_003 | 401 | Token không hợp lệ |
| AUTH_004 | 403 | Không đủ quyền |
| AUTH_005 | 409 | Email đã tồn tại |

---

## Quy ước gửi yêu cầu

### Phân trang

```
GET /products?page=2&limit=20
```

| Tham số | Kiểu | Mặc định | Tối đa |
|-------|------|---------|-----|
| page | số | 1 | - |
| limit | số | 10 | 100 |

### Sắp xếp

```
GET /products?sort=created_at&order=desc
```

### Lọc dữ liệu

```
GET /products?category_id=5&is_active=true
GET /products?min_price=100&max_price=500
GET /orders?status=pending,confirmed
```

### Tải tệp lên

```
Content-Type: multipart/form-data
Trường file cho một tệp, files cho nhiều tệp
Dung lượng tối đa 5 MB/tệp
Định dạng cho phép: image/jpeg, image/png, image/webp
```

---

## Định dạng phản hồi

### Thành công với một bản ghi

```json
{
  "success": true,
  "data": { "id": 1, "name": "Sản phẩm" },
  "message": "Đã tạo thành công"
}
```

### Thành công với danh sách phân trang

```json
{
  "success": true,
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 100,
    "totalPages": 10
  }
}
```

### Lỗi

```json
{
  "success": false,
  "error": {
    "code": "PROD_001",
    "message": "Không tìm thấy sản phẩm",
    "details": {}
  }
}
```

---

## Mã lỗi

| Mã | Trạng thái | Mô tả |
|------|--------|-------------|
| **Xác thực** |||
| AUTH_001 | 401 | Thông tin đăng nhập sai |
| AUTH_002 | 401 | Token hết hạn |
| AUTH_003 | 401 | Token không hợp lệ |
| AUTH_004 | 403 | Không đủ quyền |
| AUTH_005 | 409 | Email đã tồn tại |
| **Sản phẩm** |||
| PROD_001 | 404 | Không tìm thấy sản phẩm |
| PROD_002 | 404 | Không tìm thấy biến thể |
| PROD_003 | 400 | Không đủ tồn kho |
| **Giỏ hàng** |||
| CART_001 | 404 | Không tìm thấy giỏ hàng |
| CART_002 | 400 | Giỏ hàng trống |
| **Đơn hàng** |||
| ORD_001 | 404 | Không tìm thấy đơn |
| ORD_002 | 400 | Không thể hủy vì đơn đã gửi đi |
| **Đánh giá** |||
| REV_001 | 400 | Đã đánh giá |
| REV_002 | 403 | Cần mua hàng trước khi đánh giá |
| **Hệ thống** |||
| SYS_001 | 500 | Lỗi máy chủ nội bộ |
| SYS_002 | 400 | Lỗi kiểm tra dữ liệu |

---

## API theo tính năng

### Xác thực

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| POST | `/auth/register` | Đăng ký người dùng mới | Công khai |
| POST | `/auth/login` | Đăng nhập và nhận token | Công khai |
| POST | `/auth/refresh` | Làm mới token truy cập | Công khai* |
| POST | `/auth/logout` | Đăng xuất và thu hồi token | Đăng nhập |
| GET | `/auth/me` | Lấy người dùng hiện tại | Đăng nhập |
| PATCH | `/auth/me` | Cập nhật hồ sơ | Đăng nhập |
| PATCH | `/auth/change-password` | Đổi mật khẩu | Đăng nhập |

*Dùng token làm mới từ cookie httpOnly

### Hồ sơ người dùng

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| GET | `/addresses` | Liệt kê địa chỉ | Đăng nhập |
| POST | `/addresses` | Tạo địa chỉ | Đăng nhập |
| GET | `/addresses/:id` | Xem địa chỉ | Đăng nhập |
| PATCH | `/addresses/:id` | Cập nhật địa chỉ | Đăng nhập |
| DELETE | `/addresses/:id` | Xóa địa chỉ | Đăng nhập |
| PATCH | `/addresses/:id/default` | Đặt làm mặc định | Đăng nhập |

### Sản phẩm

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| GET | `/categories` | Liệt kê cây danh mục | Công khai |
| GET | `/categories/:slug` | Xem danh mục và sản phẩm | Công khai |
| GET | `/products` | Liệt kê sản phẩm | Công khai |
| GET | `/products/:slug` | Xem sản phẩm và các biến thể | Công khai |
| GET | `/products/:id/variants` | Liệt kê biến thể | Công khai |
| GET | `/variants/:id` | Xem chi tiết biến thể | Công khai |

**API quản trị**

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| POST | `/admin/categories` | Tạo danh mục | Quản trị |
| PATCH | `/admin/categories/:id` | Cập nhật danh mục | Quản trị |
| DELETE | `/admin/categories/:id` | Xóa danh mục | Quản trị |
| POST | `/admin/products` | Tạo sản phẩm | Quản trị |
| PATCH | `/admin/products/:id` | Cập nhật sản phẩm | Quản trị |
| DELETE | `/admin/products/:id` | Đánh dấu đã xóa | Quản trị |
| POST | `/admin/products/:id/variants` | Tạo biến thể | Quản trị |
| PATCH | `/admin/variants/:id` | Cập nhật biến thể | Quản trị |
| POST | `/admin/products/:id/images` | Tải ảnh lên | Quản trị |
| DELETE | `/admin/images/:id` | Xóa ảnh | Quản trị |

### Giỏ hàng

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| GET | `/cart` | Xem giỏ hàng | Công khai* |
| POST | `/cart/items` | Thêm sản phẩm | Công khai* |
| PATCH | `/cart/items/:id` | Cập nhật số lượng | Công khai* |
| DELETE | `/cart/items/:id` | Bỏ sản phẩm | Công khai* |
| DELETE | `/cart` | Xóa toàn bộ giỏ | Công khai* |
| POST | `/cart/merge` | Gộp giỏ của khách vãng lai | Đăng nhập |

*Khách vãng lai dùng cookie session_id. Người đã đăng nhập dùng user_id.

### Đơn hàng

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| GET | `/orders` | Liệt kê đơn của người dùng | Đăng nhập |
| GET | `/orders/:id` | Xem chi tiết đơn | Đăng nhập |
| POST | `/orders/checkout` | Tạo đơn | Đăng nhập |
| PATCH | `/orders/:id/cancel` | Hủy đơn | Đăng nhập |

**API quản trị**

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| GET | `/admin/orders` | Liệt kê toàn bộ đơn | Quản trị |
| PATCH | `/admin/orders/:id/status` | Cập nhật trạng thái | Quản trị |
| PATCH | `/admin/orders/:id/payment` | Cập nhật thanh toán | Quản trị |

### Đánh giá

| Phương thức | Đường dẫn | Mô tả | Quyền |
|--------|------|-------------|------|
| GET | `/products/:id/reviews` | Liệt kê đánh giá | Công khai |
| POST | `/products/:id/reviews` | Tạo đánh giá | Đăng nhập |
| PATCH | `/reviews/:id` | Cập nhật đánh giá | Đăng nhập |
| DELETE | `/reviews/:id` | Xóa đánh giá | Đăng nhập |
| DELETE | `/admin/reviews/:id` | Quản trị viên xóa đánh giá | Quản trị |

---

## Chi tiết từng API

### POST /auth/register

```json
// Yêu cầu
{
  "email": "user@example.com",
  "password": "securePassword123",
  "fullName": "Nguyễn Văn A",
  "phone": "0901234567"
}

// Phản hồi 201
{
  "success": true,
  "data": {
    "id": 1,
    "email": "user@example.com",
    "fullName": "Nguyễn Văn A",
    "role": "customer"
  },
  "message": "Đăng ký thành công"
}
```

| Mã lỗi | Trạng thái | Điều kiện |
|-------|--------|-----------|
| AUTH_005 | 409 | Email đã tồn tại |
| SYS_002 | 400 | Email sai định dạng |

---

### POST /auth/login

```json
// Yêu cầu
{
  "email": "user@example.com",
  "password": "securePassword123"
}

// Phản hồi 200
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGc...",
    "user": {
      "id": 1,
      "email": "user@example.com",
      "fullName": "Nguyễn Văn A",
      "role": "customer"
    }
  }
}
// + Set-Cookie: refreshToken=xxx; HttpOnly; Secure
```

---

### POST /orders/checkout

```json
// Yêu cầu
{
  "addressId": 5,
  "paymentMethod": "cod",
  "note": "Gọi trước khi giao"
}

// Phản hồi 201
{
  "success": true,
  "data": {
    "id": 100,
    "status": "pending",
    "paymentMethod": "cod",
    "paymentStatus": "unpaid",
    "shippingFee": 30000,
    "totalAmount": 530000,
    "shippingAddress": {
      "fullName": "Nguyễn Văn A",
      "phone": "0901234567",
      "addressLine": "123 đường ABC",
      "city": "Hồ Chí Minh"
    },
    "items": [
      {
        "productName": "Áo thun nam",
        "sku": "ATN-WHITE-L",
        "price": 250000,
        "quantity": 2,
        "thumbnailUrl": "https://..."
      }
    ],
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

**Xử lý nghiệp vụ**

1. Kiểm tra tồn kho của mọi sản phẩm
2. Lưu thông tin sản phẩm tại thời điểm đặt → `order_items`
3. Lưu địa chỉ tại thời điểm đặt → `shipping_address` (JSON)
4. Trừ tồn kho trong `product_variants`
5. Xóa toàn bộ giỏ
6. Thực hiện trong giao dịch cơ sở dữ liệu

| Mã lỗi | Trạng thái | Điều kiện |
|-------|--------|-----------|
| CART_002 | 400 | Giỏ hàng trống |
| PROD_003 | 400 | Không đủ tồn kho |
| USER_001 | 404 | Không tìm thấy địa chỉ |

---

### POST /products/:id/reviews

```json
// Yêu cầu
{
  "orderId": 100,
  "rating": 5,
  "comment": "Sản phẩm rất tốt!"
}

// Phản hồi 201
{
  "success": true,
  "data": {
    "id": 50,
    "rating": 5,
    "comment": "Sản phẩm rất tốt!",
    "createdAt": "2024-01-20T15:00:00Z",
    "user": {
      "id": 1,
      "fullName": "Nguyễn Văn A"
    }
  }
}
```

| Mã lỗi | Trạng thái | Điều kiện |
|-------|--------|-----------|
| REV_002 | 403 | Chưa mua sản phẩm |
| REV_001 | 400 | Đã đánh giá |
| ORD_001 | 404 | Không tìm thấy đơn |

---

## Lưu ý triển khai bằng NestJS

```typescript
// Khai báo mô tả cho Swagger
@ApiTags('orders')
@ApiOperation({ summary: 'Tạo đơn từ giỏ hàng' })
@ApiResponse({ status: 201, type: OrderResponseDto })

// Bộ điều khiển
@Post('checkout')
@UseGuards(JwtAuthGuard)
async checkout(
  @CurrentUser() user: User,
  @Body() dto: CreateOrderDto,
): Promise<OrderResponseDto> {
  return this.checkoutService.execute(user.id, dto);
}

// Giới hạn tần suất gọi API xác thực
@Throttle({ default: { limit: 5, ttl: 60000 } })
@Post('login')
async login(@Body() dto: LoginDto) {}
```
