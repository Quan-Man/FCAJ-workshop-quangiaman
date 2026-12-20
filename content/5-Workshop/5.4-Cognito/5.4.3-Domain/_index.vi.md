---
title: "Thiết lập Cognito Domain"
weight: 3
chapter: false
pre: "<b>5.4.3. </b>"
---

### Cấu hình triển khai

Cognito Domain cung cấp địa chỉ truy cập giao diện đăng nhập và hỗ trợ xác thực người dùng thông qua OAuth 2.0.

| **Thông số** | **Giá trị** |
| --- | --- |
| User Pool | `lostlink-user-pool` |
| Domain type | Amazon Cognito domain |
| Domain prefix | `ap-southeast-2qqni6e8ek` |
| AWS Region | `ap-southeast-2` |
| Custom Domain | Không sử dụng |
| Branding version | Managed login (Version 2) |
| Status | Active |

**Cognito Domain URL:**

`https://ap-southeast-2qqni6e8ek.auth.ap-southeast-2.amazoncognito.com`
### Các bước thực hiện

1. Truy cập Amazon Cognito và chọn `lostlink-user-pool`.
2. Tại mục Branding, chọn Domain.
3. Chọn tạo Amazon Cognito domain.
4. Nhập Domain prefix.
5. Chọn Managed login.
6. Lưu cấu hình Domain.
7. Kiểm tra Domain URL và trạng thái hoạt động.
### Hình ảnh triển khai

![Cấu hình Cognito Domain](/fcj-workshop-quangiaman/static/images/5-workshop/5.4.3/cognito-domain-configuration.png)