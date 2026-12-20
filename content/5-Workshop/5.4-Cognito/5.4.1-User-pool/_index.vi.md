---
title: "Tạo Cognito User Pool"
weight: 1
chapter: false
pre: "<b>5.4.1. </b>"
---
### Cấu hình triển khai

LostLink sử dụng Amazon Cognito User Pool để quản lý đăng ký, đăng nhập, xác minh tài khoản và phân quyền người dùng.

| **Thông số** | **Giá trị** |
| --- | --- |
| User Pool name | `lostlink-user-pool` |
| User Pool ID | `ap-southeast-2_QQNI6E8eK` |
| AWS Region | Asia Pacific (Sydney) – `ap-southeast-2` |
| Feature plan | Essentials |
| Sign-in identifier | Email |
| Sign-in method | Password |
| Case sensitivity | Disabled |
| Self-service sign-up | Enabled |
| Required attribute | Email |
| Automatic verification | Email |
| Verification method | Confirmation code |
| Email provider | Send email with Cognito |
| Multi-factor authentication (MFA) | No MFA |
| Account recovery | Email ưu tiên, SMS nếu có số điện thoại đã xác minh |

#### Password Policy

| **Thông số** | **Giá trị** |
| --- | --- |
| Minimum password length | 8 ký tự |
| Require uppercase letters | Enabled |
| Require lowercase letters | Enabled |
| Require numbers | Enabled |
| Require special characters | Enabled |
| Temporary password expiration | 7 ngày |

### Các bước thực hiện

1. Truy cập Amazon Cognito và chọn User pools.
2. Chọn Create user pool.
3. Cấu hình phương thức đăng nhập bằng Email.
4. Bật tính năng Self-service sign-up.
5. Chọn Email là thuộc tính bắt buộc khi đăng ký.
6. Lựa chọn Essentials feature plan.
7. Cấu hình Password Policy theo bảng thông số.
8. Tại Multi-factor authentication, chọn No MFA.
9. Cấu hình xác minh tài khoản bằng mã xác nhận gửi qua Email.
10. Cấu hình Account recovery, ưu tiên Email.
11. Chọn Send email with Cognito.
12. Đặt User Pool name là `lostlink-user-pool`.
13. Hoàn tất tạo User Pool và ghi lại User Pool ID.
### Hình ảnh triển khai

#### Cognito User Pool của LostLink

![Cognito User Pool của LostLink](/fcj-workshop-quangiaman/static/images/5-workshop/5.4.1/cognito-user-pool-overview.png)