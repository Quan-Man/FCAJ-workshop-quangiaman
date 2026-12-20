---
title: "Tạo App Client"
weight: 2
chapter: false
pre: "<b>5.4.2. </b>"
---
### Cấu hình triển khai

App Client được sử dụng để kết nối ứng dụng web LostLink với Amazon Cognito, phục vụ quá trình đăng nhập và xác thực người dùng.

| **Thông số** | **Giá trị** |
| --- | --- |
| App Client name | `lostlink-web-client` |
| App Client ID | `3k3bvablebclrr59ht207qe8kq` |
| Client Secret | Disabled |
| Identity Provider | Cognito User Pool |
| OAuth 2.0 grant type | Authorization code grant |
| OpenID Connect scopes | `email`, `openid` |
| Token revocation | Enabled |
| Prevent user existence errors | Enabled |

#### Authentication Flows

- `ALLOW_USER_AUTH`
- `ALLOW_USER_SRP_AUTH`
- `ALLOW_REFRESH_TOKEN_AUTH`

#### Token Configuration

| **Thông số** | **Giá trị** |
| --- | --- |
| Access token expiration | 60 phút |
| ID token expiration | 60 phút |
| Refresh token expiration | 5 ngày |
| Authentication session duration | 3 phút |
### Các bước thực hiện

1. Truy cập Amazon Cognito và chọn `lostlink-user-pool`.
2. Tại App clients, chọn Create app client.
3. Chọn loại ứng dụng phù hợp với Single-page application (SPA).
4. Nhập App Client name: `lostlink-web-client`.
5. Không tạo Client Secret.
6. Cấu hình Authentication Flows theo thông số triển khai.
7. Cấu hình thời hạn của các Token.
8. Bật Token revocation và Prevent user existence errors.
9. Hoàn tất tạo App Client và ghi lại App Client ID.

### Cấu hình triển khai

#### Allowed callback URLs

| **URL** | **Mục đích** |
| --- | --- |
| `http://localhost:5173/` | Phát triển Frontend trên máy local |
| `https://lostlink-frontend.amplify.app/` | Frontend trên AWS Amplify |
| `https://oauth.pstmn.io/v1/callback` | Kiểm thử OAuth bằng Postman |

#### Allowed sign-out URLs

- `http://localhost:5173/`
- `https://lostlink-frontend.amplify.app/`

#### OAuth Configuration

| **Thông số** | **Giá trị** |
| --- | --- |
| Identity provider | Cognito User Pool |
| OAuth grant type | Authorization code grant |
| OpenID Connect scopes | `openid`, `email` |
### Hình ảnh triển khai

#### Cấu hình tạo App Client

![Cấu hình tạo App Client](/fcj-workshop-quangiaman/static/images/5-Workshop/5.4.2/cognito-create-app-client.png)

#### Cấu hình Authentication Flows và Token

![Cấu hình Authentication Flows và Token](/fcj-workshop-quangiaman/static/images/5-Workshop/5.4.2/cognito-app-client-configuration.png)

#### Kết quả tạo App Client

![App Client của LostLink](/fcj-workshop-quangiaman/static/images/5-Workshop/5.4.2/cognito-app-client-overview.png)
