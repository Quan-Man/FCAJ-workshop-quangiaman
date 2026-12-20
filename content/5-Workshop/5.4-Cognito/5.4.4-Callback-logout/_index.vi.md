---
title: "Cấu hình Callback URL và Logout URL"
weight: 4
chapter: false
pre: "<b>5.4.4. </b>"
---
### Cấu hình triển khai

#### Allowed callback URLs

- `http://localhost:5173/`
- `https://lostlink-frontend.amplify.app/`
- `https://oauth.pstmn.io/v1/callback`

#### Allowed sign-out URLs

- `http://localhost:5173/`
- `https://lostlink-frontend.amplify.app/`

#### OAuth Configuration

| **Thông số** | **Giá trị** |
| --- | --- |
| OAuth 2.0 | Enabled |
| OAuth grant type | Authorization code grant |
| OpenID Connect scopes | `openid`, `email` |
| Identity provider | Cognito User Pool |
| Client Secret | Disabled |
### Các bước thực hiện

1. Truy cập Amazon Cognito và chọn `lostlink-user-pool`.
2. Chọn App clients → `lostlink-web-client`.
3. Tại phần Login pages, chọn Edit.
4. Cấu hình Allowed callback URLs:
   - `http://localhost:5173/`
   - `https://lostlink-frontend.amplify.app/`
   - `https://oauth.pstmn.io/v1/callback`
5. Cấu hình Allowed sign-out URLs:
   - `http://localhost:5173/`
   - `https://lostlink-frontend.amplify.app/`
6. Tại Identity providers, chọn Cognito User Pool.
7. Tại OAuth 2.0 grant types, chọn Authorization code grant.
8. Tại OpenID Connect scopes, chọn `openid` và `email`.
9. Chọn Save changes để lưu cấu hình.

### Hình ảnh triển khai

#### Cấu hình Callback URL và Logout URL

![Cấu hình Callback URL và Logout URL](/fcj-workshop-quangiaman/static/images/5-Workshop/5.4.4/cognito-callback-logout-urls.png)