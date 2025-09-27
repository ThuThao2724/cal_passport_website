# Câu 4 – Local Passport Website

## 📌 Mô tả
Ứng dụng Node.js/Express sử dụng **passport-local** để xác thực người dùng với giao diện web (EJS).  
- Người dùng có thể đăng ký (Register), đăng nhập (Login).  
- Sau khi login thành công, Passport tạo session và lưu trong MongoDB.  
- Session ID được lưu trong cookie `connect.sid` ở browser.  
- Người dùng đã đăng nhập có thể truy cập `/auth/profile`.  

---

## 🚀 Cách chạy

1. Cài dependencies:
      npm install express mongoose express-session passport passport-local ejs bcryptjs

3. Chạy MongoDB (nếu chưa):

mongod --dbpath C:\data\db


Chạy server:

node app.js


Server mặc định chạy ở:

http://localhost:3000

🗂️ Cấu trúc thư mục
local_passport_website/
│
├── app.js
├── config/
│   └── passport.js
├── models/
│   └── User.js
├── routes/
│   └── auth.js
└── views/
    ├── index.ejs
    ├── register.ejs
    ├── login.ejs
    └── profile.ejs

🔑 Các trang / route
1. Home

GET /

Hiển thị trang home với link đến Register và Login.

2. Đăng ký (Register)

GET /auth/register → form đăng ký

POST /auth/register → tạo user mới trong MongoDB

Sau khi đăng ký thành công → redirect sang /auth/login

3. Đăng nhập (Login)

GET /auth/login → form login

POST /auth/login → kiểm tra username + password

Thành công → redirect sang /auth/profile

Thất bại → quay lại /auth/login

4. Profile (Protected)

GET /auth/profile

Chỉ xem được nếu đã đăng nhập

Hiển thị thông tin user từ session:

Hello <username>, you are authenticated!

5. Đăng xuất (Logout)

GET /auth/logout

Xóa session → redirect về /auth/login

🧪 Kiểm tra bằng MongoDB
use passportAuth
db.users.find().pretty()
db.sessions.find().pretty()

📷 Quy trình test trên browser

Truy cập http://localhost:3000 → Home

Register → tạo user mới

Login → login thành công, session lưu vào DB

Profile → hiển thị username

Logout → session bị xóa, redirect về login
   ```bash
