# 🛒 Ecommerce Website - Backend RESTful API

Hệ thống Backend RESTful API dành cho ứng dụng thương mại điện tử (E-Commerce), xây dựng dựa trên **Spring Boot 3** và **Java 21**, hỗ trợ xác thực & phân quyền bảo mật qua **JWT (JSON Web Token)**, tương tác cơ sở dữ liệu với **Spring Data JPA** và hỗ trợ đóng gói ứng dụng bằng **Docker**.

---

## 📐 Cấu trúc dự án (Project Structure)

```text
backend/
├── src/
│   ├── main/
│   │   ├── java/com/example/BanHang/
│   │   │   ├── configuration/     # Cấu hình Security, CORS, JWT, App Init
│   │   │   ├── controller/        # REST Controllers xử lý API Endpoints
│   │   │   ├── dto/               # Data Transfer Objects (Request/Response)
│   │   │   ├── entity/            # JPA Entities (User, Product, Order, Cart,...)
│   │   │   ├── enums/             # Các hằng số (Role, Status,...)
│   │   │   ├── exception/         # Xử lý lỗi toàn cục (Global Exception Handler)
│   │   │   ├── mapper/            # MapStruct Mappers (Entity <-> DTO)
│   │   │   ├── repository/        # Spring Data JPA Repositories
│   │   │   └── service/           # Business Logic Layer
│   │   └── resources/
│   │       ├── application.yml    # File cấu hình chính của ứng dụng
│   │       └── static / templates
├── Dockerfile                     # Docker build configuration (Multi-stage build)
├── pom.xml                        # Maven dependencies & build plugins
└── README.md
```

---

## 🛠️ Công nghệ & Thư viện (Tech Stack)

- **Ngôn ngữ**: Java 21
- **Framework**: Spring Boot 3.5.5
- **Modules**:
  - `spring-boot-starter-web`: Xây dựng RESTful APIs
  - `spring-boot-starter-data-jpa`: Tương tác ORM / Database
  - `spring-boot-starter-validation`: Validate dữ liệu đầu vào (DTOs)
  - `spring-boot-starter-oauth2-resource-server`: Xác thực JWT Token
  - `spring-security-crypto`: Mã hóa mật khẩu (BCrypt)
- **Cơ sở dữ liệu**:
  - **SQL Server** (Mặc định chính)
  - **MySQL** / **H2 Database** (Hỗ trợ cấu hình)
- **Công cụ hỗ trợ**:
  - **Lombok**: Giảm boiler-plate code (Getters/Setters/Constructors)
  - **MapStruct 1.5.5**: Ánh xạ đối tượng Entity & DTO hiệu năng cao
- **Đóng gói & Triển khai**: Maven, Docker (Amazon Corretto 21)

---

## ⚙️ Cấu hình hệ thống (Configuration)

Cấu hình chính nằm tại file [src/main/resources/application.yml](file:///e:/SPRING%20BOOT%20PROJECTS/EcommerceWebsite/backend/src/main/resources/application.yml).

### 1. Server & Context Path
- **Port**: `8080`
- **Context Path**: `/identity` *(Mọi API Endpoint đều có tiền tố `/identity`)*

### 2. Biến môi trường (Environment Variables)

Bạn có thể truyền các biến môi trường sau hoặc sử dụng giá trị mặc định:

| Biến môi trường | Giá trị mặc định | Mô tả |
| :--- | :--- | :--- |
| `DBMS_CONNECTION` | `jdbc:sqlserver://localhost:1433;databaseName=dbBanHang;encrypt=true;trustServerCertificate=true` | Chuỗi kết nối Database |
| `DBMS_USERNAME` | `sa` | Tài khoản kết nối DB |
| `DBMS_PASSWORD` | `12345` | Mật khẩu kết nối DB |
| `JWT_SIGNERKEY` | *(Secret Key chuỗi ngẫu nhiên)* | Key bí mật dùng mã hóa & ký JWT |

---

## 🚀 Hướng dẫn chạy ứng dụng (Getting Started)

### Yêu cầu hệ thống
- **JDK 21** trở lên.
- **Maven 3.8+** (hoặc sử dụng `mvnw` đi kèm).
- **SQL Server** (đã tạo sẵn database tên `dbBanHang` hoặc cập nhật trong `application.yml`).

### Option 1: Chạy trực tiếp qua Maven

1. Di chuyển vào thư mục backend:
   ```bash
   cd backend
   ```

2. Biên dịch và khởi chạy dự án:
   - Trên Windows:
     ```cmd
     mvnw.cmd spring-boot:run
     ```
   - Trên Linux/macOS:
     ```bash
     ./mvnw spring-boot:run
     ```

3. Ứng dụng sẽ khởi chạy tại URL:  
   `http://localhost:8080/identity`

---

### Option 2: Chạy bằng Docker

Dự án hỗ trợ Dockerize với **Multi-stage build** tối ưu dung lượng Image.

1. Build Docker Image:
   ```bash
   docker build -t ecommerce-backend .
   ```

2. Run Docker Container:
   ```bash
   docker run -d -p 8080:8080 \
     -e DBMS_CONNECTION="jdbc:sqlserver://host.docker.internal:1433;databaseName=dbBanHang;encrypt=true;trustServerCertificate=true" \
     -e DBMS_USERNAME="sa" \
     -e DBMS_PASSWORD="YourPassword" \
     --name ecommerce-backend-app ecommerce-backend
   ```

---

## 🔑 Danh sách API chính (Key API Endpoints)

> **Lưu ý**: Tất cả API đều bắt đầu với tiền tố `/identity`. Các API cần bảo mật yêu cầu gắn Header:  
> `Authorization: Bearer <your_jwt_token>`

### 1. Authentication (`/identity/auth`)
- `POST /identity/auth/token`: Đăng nhập lấy Token (`AuthenticationRequest`).
- `POST /identity/auth/introspect`: Kiểm tra tính hợp lệ của Token.
- `POST /identity/auth/refresh`: Làm mới Access Token khi hết hạn.
- `POST /identity/auth/logout`: Đăng xuất (Vô hiệu hóa Token).

### 2. User Management (`/identity/users`)
- `POST /identity/users`: Đăng ký tài khoản người dùng mới (Public).
- `GET /identity/users`: Lấy danh sách người dùng (Yêu cầu quyền ADMIN).
- `GET /identity/users/myInfo`: Lấy thông tin tài khoản đang đăng nhập.
- `GET /identity/users/{userId}`: Lấy thông tin chi tiết người dùng theo ID.
- `PUT /identity/users/{userId}`: Cập nhật thông tin người dùng.
- `DELETE /identity/users/{userId}`: Xóa người dùng.

### 3. Products & Categories (`/identity/products`, `/identity/category`)
- `GET /identity/products`: Lấy danh sách sản phẩm (Public).
- `GET /identity/products/{productId}`: Xem thông tin chi tiết 1 sản phẩm (Public).
- `POST /identity/products`: Thêm mới sản phẩm.
- `PUT /identity/products/{productId}`: Cập nhật thông tin sản phẩm.
- `DELETE /identity/products/{productId}`: Xóa sản phẩm.
- `GET /identity/category`: Lấy danh mục sản phẩm (Public).

### 4. Cart & Cart Items (`/identity/cart`, `/identity/cart-items`)
- `GET /identity/cart`: Xem giỏ hàng cá nhân.
- `POST /identity/cart-items`: Thêm sản phẩm vào giỏ hàng.
- `PUT /identity/cart-items/{id}`: Cập nhật số lượng sản phẩm trong giỏ.
- `DELETE /identity/cart-items/{id}`: Xóa sản phẩm khỏi giỏ.

### 5. Orders & Checkout (`/identity/orders`, `/identity/checkout`)
- `POST /identity/checkout`: Tạo đơn hàng từ giỏ hàng.
- `GET /identity/orders`: Danh sách đơn hàng của người dùng / quản lý.
- `GET /identity/orders/{orderId}`: Chi tiết đơn hàng.

---

## 🔒 Phân quyền & Xử lý Lỗi (Security & Exception Handling)

- **Mã hóa Mật khẩu**: Mật khẩu người dùng được băm an toàn bằng `BCryptPasswordEncoder`.
- **Bảo mật Endpoint**: Phân quyền chi tiết ở cấp độ Controller / Method với `@PreAuthorize` và Spring Security Rule.
- **Global Exception Handling**:
  - Mọi lỗi đều được bắt bởi `GlobalExceptionHandler` và trả về định dạng JSON chuẩn `ApiResponse<T>` với các mã lỗi định danh trong `ErrorCode`.

---

## 📝 Đóng góp & Phát triển (Contributing)

Nếu bạn gặp vấn đề hoặc muốn đóng góp tính năng mới, vui lòng tạo Issue hoặc Submit Pull Request.
