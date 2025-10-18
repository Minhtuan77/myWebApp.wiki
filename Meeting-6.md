**User Story: Kết nối Aiven**

Tại sao dùng Aiven?

Managed Service: Không cần quản lý server database, Aiven tự động backup, scale và bảo mật.

Scalability: Dễ dàng nâng cấp plan khi ứng dụng phát triển.

Security: Hỗ trợ SSL, encryption, và tuân thủ GDPR.

Integration: Tích hợp dễ dàng với Laravel qua PDO.

**Quy trình kết nối chi tiết:**

**1.Tạo instance MySQL trên Aiven:**

Đăng nhập Aiven console (https://console.aiven.io/).

Chọn "Create a new service" > MySQL.

Chọn plan (ví dụ: Startup-4 cho development, Business-4 cho production).

Chọn region gần nhất (ví dụ: eu-west-1 cho Europe).

Đặt tên service (ví dụ: web-booking-travel-db).

Click "Create service". Aiven sẽ provision trong vài phút.

**2.Lấy thông tin kết nối:**

Sau khi tạo, vào tab "Overview" của service.

Sao chép thông tin:

Host: Ví dụ web-booking-travel-db-1234.aivencloud.com

Port: 3306 (mặc định)

Port: 3306 (mặc định)

Username: Ví dụ avnadmin

Password: Sao chép từ "Service password" (hoặc tạo mới).

Database name: Ví dụ defaultdb hoặc custom.

**3.Cập nhật file .env:**

Trong dự án, tạo hoặc chỉnh sửa .env (cho local) hoặc .env.production (cho Railway).

Thêm cấu hình:

<img width="526" height="98" alt="anh10" src="https://github.com/user-attachments/assets/14bc0983-8245-4561-846f-d92cdcdc9030" />


**4.Trong terminal, chạy:**

php artisan migrate

Laravel sẽ kết nối Aiven qua PDO, tạo các bảng từ file migration (Users, Tours, Bookings, v.v.).

Nếu có lỗi SSL, Aiven hỗ trợ tự động; thêm DB_SSL_MODE=require nếu cần.

**5.Kiểm tra kết nối:**

Chạy php artisan tinker và test query:

DB::select('SELECT 1');

Hoặc truy cập ứng dụng và kiểm tra data từ database.

**Lưu ý bảo mật:**

Sử dụng password mạnh, rotate định kỳ.

Enable SSL mode trong Aiven settings.

Trong production, sử dụng environment variables của Railway để tránh hardcode.

Trong dự án, Aiven đảm bảo database production bền vững, không phụ thuộc local, và hỗ trợ high availability.

Sau khi kết nối thành công trên Aiven, cơ sở dữ liệu đã khởi tạo sẽ được hiển thị ở trạng thái Running:

<img width="758" height="383" alt="anh11" src="https://github.com/user-attachments/assets/09f4b089-a595-4d36-bcd4-70f2b59476c0" />

