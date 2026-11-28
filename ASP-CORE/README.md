# MINH CINEMA – ASP.NET Core MVC

## 1. Thông tin sinh viên

- Họ và tên: Nguyễn Đặng Ngọc Minh
- MSSV: 31241020263
- Môn học: Phát triển ứng dụng TMĐT
- Giảng viên: TS. Nguyễn Mạnh Tuấn
- Bài tập: Bài tập cá nhân ASP.NET Core MVC

## 2. Giới thiệu dự án

MINH CINEMA là website cửa hàng phim trực tuyến được xây dựng bằng ASP.NET Core MVC.

Website cho phép người dùng xem danh sách phim, tìm hiểu thông tin sản phẩm, thêm phim vào giỏ hàng, nhập thông tin giao hàng và hoàn tất đơn hàng.

Dự án được thực hiện nhằm vận dụng các kiến thức về mô hình MVC, quản lý cơ sở dữ liệu, xác thực người dùng, quản lý sản phẩm và triển khai ứng dụng web trong môn Phát triển ứng dụng TMĐT.

## 3. Công nghệ sử dụng

- ASP.NET Core MVC (.NET 10)
- Ngôn ngữ lập trình C#
- Entity Framework Core
- Microsoft SQL Server
- ASP.NET Core Identity
- Razor View Engine
- HTML, CSS, JavaScript
- Bootstrap
- Session
- SMTP Gmail
- Visual Studio Code
- SQL Server Management Studio (SSMS)
- Git và GitHub
- Somee Hosting

## 4. Các chức năng chính

### 4.1. Quản lý tài khoản

- Đăng ký tài khoản.
- Đăng nhập và đăng xuất.
- Quản lý thông tin tài khoản bằng ASP.NET Core Identity.

### 4.2. Quản lý sản phẩm và thể loại

- Hiển thị danh sách phim.
- Xem thông tin chi tiết phim.
- Thêm, chỉnh sửa và xóa sản phẩm.
- Quản lý thể loại phim.
- Kiểm tra tính hợp lệ của dữ liệu.
- Thiết lập quan hệ giữa sản phẩm và thể loại.

### 4.3. Quản lý hình ảnh

- Upload hình ảnh sản phẩm.
- Lưu đường dẫn hình ảnh vào cơ sở dữ liệu.
- Hiển thị hình ảnh trên website.
- Sử dụng hình ảnh mặc định khi chưa có ảnh sản phẩm.
- Cập nhật hình ảnh khi chỉnh sửa sản phẩm.

### 4.4. Giỏ hàng

- Thêm sản phẩm vào giỏ hàng.
- Tăng số lượng khi thêm lại sản phẩm.
- Xóa sản phẩm khỏi giỏ hàng.
- Hiển thị số lượng, đơn giá và tổng tiền.
- Lưu thông tin giỏ hàng bằng Session.

### 4.5. Checkout và đơn hàng

- Nhập thông tin khách hàng và địa chỉ giao hàng.
- Kiểm tra thông tin đặt hàng.
- Lưu hóa đơn và chi tiết hóa đơn vào cơ sở dữ liệu.
- Lưu thông tin giao hàng.
- Gửi email xác nhận đơn hàng.
- Hiển thị trang xác nhận đặt hàng thành công.

### 4.6. Giao diện website

- Thiết kế giao diện theo chủ đề điện ảnh MINH CINEMA.
- Sử dụng tông màu đỏ, đen và vàng.
- Hiển thị danh sách phim dưới dạng thẻ sản phẩm.
- Hỗ trợ bố cục responsive.
- Hiển thị thông tin nhận diện sinh viên tại footer.

## 5. Thiết kế cơ sở dữ liệu

Các bảng dữ liệu chính:

| Bảng | Chức năng |
|---|---|
| Movies | Lưu thông tin sản phẩm phim |
| Genres | Lưu thông tin thể loại |
| HoaDons | Lưu thông tin hóa đơn |
| ChiTietHoaDons | Lưu chi tiết sản phẩm trong hóa đơn |
| ShippingDetails | Lưu thông tin giao hàng |
| AspNetUsers | Lưu thông tin tài khoản người dùng |

Cơ sở dữ liệu được quản lý bằng SQL Server và Entity Framework Core Migrations.

## 6. Cấu trúc thư mục

    ASP-CORE/
    ├── README.md
    ├── .gitignore
    ├── SourceCode/
    │   └── MvcMovie_Core/
    │       └── 31241020263_NguyenDangNgocMinh/
    │           ├── Areas/
    │           ├── Controllers/
    │           ├── Data/
    │           ├── Extension/
    │           ├── Migrations/
    │           ├── Models/
    │           ├── Properties/
    │           ├── Validation/
    │           ├── Views/
    │           ├── wwwroot/
    │           ├── Program.cs
    │           ├── appsettings.example.json
    │           └── 31241020263_NguyenDangNgocMinh.csproj
    └── Report/
        ├── BaiTap_CaNhan_ASP_CORE_LMS.docx
        └── images/

## 7. Hướng dẫn cài đặt và chạy dự án

### Bước 1: Chuẩn bị môi trường

Cài đặt:

- .NET SDK 10
- Visual Studio Code
- SQL Server
- SQL Server Management Studio

### Bước 2: Mở thư mục dự án

Mở Terminal tại thư mục ASP-CORE và chạy:

    cd SourceCode/MvcMovie_Core/31241020263_NguyenDangNgocMinh

### Bước 3: Cấu hình cơ sở dữ liệu

Sao chép file appsettings.example.json thành appsettings.json.

Thay thế các giá trị mẫu trong DefaultConnection bằng thông tin SQL Server phù hợp với môi trường thực hiện.

Cấu hình Email Address và Gmail App Password nếu sử dụng chức năng gửi email xác nhận đơn hàng.

Không sử dụng hoặc công khai thông tin đăng nhập thật trên GitHub.

### Bước 4: Khôi phục thư viện

    dotnet restore

### Bước 5: Cập nhật cơ sở dữ liệu

Sử dụng cơ sở dữ liệu riêng có quyền truy cập phù hợp.

    dotnet ef database update

Nếu chưa có công cụ dotnet-ef, cần cài đặt phiên bản tương thích với Entity Framework Core 10.

### Bước 6: Chạy ứng dụng

    dotnet run

Truy cập địa chỉ localhost được hiển thị trong Terminal.

## 8. Triển khai website

Website được triển khai trên Somee Hosting.

Lệnh publish:

    dotnet publish -c Release -o ./publish

Bản publish được tối ưu dung lượng bằng cách loại bỏ các tệp triển khai dành cho Linux và macOS không sử dụng trên hosting Windows.

Địa chỉ website:

http://uehptudw31241020263.somee.com

## 9. Bảo mật thông tin

Các thông tin nhạy cảm như mật khẩu SQL Server, chuỗi kết nối thực tế và Gmail App Password không được đưa lên GitHub.

File appsettings.example.json được cung cấp để hướng dẫn cấu hình ứng dụng.

Các thư mục bin, obj, publish và các tệp triển khai tạm thời được loại khỏi repository bằng .gitignore.

## 10. Hướng phát triển

- Phân quyền quản trị viên và khách hàng.
- Bổ sung chức năng tìm kiếm và lọc sản phẩm.
- Phát triển chức năng quản lý lịch sử đơn hàng.
- Tích hợp phương thức thanh toán trực tuyến.
- Nâng cao bảo mật và tối ưu hiệu năng website.

## 11. Báo cáo và ảnh minh chứng

Báo cáo kết quả thực hiện và các ảnh minh chứng được lưu trong thư mục Report.

---

MINH CINEMA

Bài tập cá nhân môn Phát triển ứng dụng TMĐT.