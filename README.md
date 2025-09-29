### jwt_auth.js

## 1. Register
Đăng ký thành công
![Register Success](./public/results/register.png)

Đăng ký không thành công (ko nhập email)
![Register Fail](./public/results/register_email.png)

Đăng ký không thành công (trùng)
![Register Fail](./public/results/register_dup.png)

## 2. Login
Đúng email/password 
![Login Success](./public/results/jwt_login_success.png)

Sai email  
![Login Fail Email](./public/results/login_fail.png)

Sai password 
![Login Fail Password](./public/results/login_pass.png)

## 3. Profile (Protected Route)
Không gửi `Authorization` 
![No Token](./public/results/profile_deny.png)

Gửi token sai/expired 
![Invalid Token](./public/results/profile_fail.png)

Gửi đúng token hợp lệ  
![Profile Success](./public/results/profile.png)
