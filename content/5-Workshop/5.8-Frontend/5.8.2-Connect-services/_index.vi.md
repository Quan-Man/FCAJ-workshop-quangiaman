---
title: "Cấu hình kết nối Cognito và Backend"
weight: 2
chapter: false
pre: "<b>5.8.2. </b>"
---
Frontend kết nối với Amazon Cognito để xác thực người dùng, HTTP API để xử lý các chức năng Backend và AI, và WebSocket API để nhận thông báo.

Cấu hình kết nối sử dụng các thông số đã thiết lập tại [mục 5.4 – Amazon Cognito](../../5.4-cognito/) và [mục 5.7 – Amazon API Gateway](../../5.7-api-gateway/), dựa trên các biến môi trường được khai báo trong file `.env.example`.

### 1. Environment Variables – Cognito

1. Tại thư mục gốc của repository LostLinkProject, sao chép file `.env.example` thành `.env.local`.
2. Mở file `.env.local`.
3. Cấu hình các biến môi trường Amazon Cognito theo bảng sau.

| **Environment Variable** | **Value** |
| --- | --- |
| `VITE_AWS_REGION` | `ap-southeast-2` |
| `VITE_COGNITO_USER_POOL_ID` | `ap-southeast-2_QQNI6E8eK` |
| `VITE_COGNITO_CLIENT_ID` | `3k3bvablebclrr59ht207qe8kq` |
| `VITE_COGNITO_DOMAIN` | `ap-southeast-2qqni6e8ek.auth.ap-southeast-2.amazoncognito.com` |

4. Lưu file cấu hình và tiếp tục thiết lập kết nối Backend.

### 2. HTTP API & WebSocket

Frontend sử dụng HTTP API để giao tiếp với Backend và AI, đồng thời sử dụng WebSocket API để nhận thông báo thời gian thực.

#### Cấu hình triển khai

| **Environment Variable** | **Value** |
| --- | --- |
| `VITE_MEMBER_API_BASE_URL` | `https://naj8o6ltee.execute-api.ap-southeast-2.amazonaws.com` |
| `VITE_AI_API_BASE_URL` | `https://74x5iqsyq4.execute-api.ap-southeast-2.amazonaws.com` |
| `VITE_WS_URL` | `wss://0697y83j2a.execute-api.ap-southeast-2.amazonaws.com/production` |
| `VITE_API_TIMEOUT` | `15000` |
| `VITE_API_BASE_URL` | Để trống |
| `VITE_USE_MOCK` | `false` |

Hai HTTP API sử dụng Stage `$default` và bật Auto Deploy. WebSocket API sử dụng Stage `production`.

#### Các bước thực hiện

1. Mở file `.env.local` tại thư mục gốc repository LostLinkProject.
2. Cấu hình Backend HTTP API Endpoint.
3. Cấu hình AI HTTP API Endpoint.
4. Cấu hình WebSocket Endpoint.
5. Thiết lập API Timeout là `15000`.
6. Cấu hình `VITE_USE_MOCK=false` để sử dụng API thực tế.
7. Lưu file cấu hình.

#### Cơ chế xác thực

Frontend sử dụng AWS Amplify SDK để lấy phiên xác thực người dùng. JWT được đính kèm trong header `Authorization: Bearer` khi API client gửi yêu cầu HTTP cần xác thực.

Đối với WebSocket, Frontend gọi API `/ui/ws-ticket` để nhận thông tin kết nối trước khi khởi tạo WebSocket Client.

#### Authentication URLs

| **Environment Variable** | **Value** |
| --- | --- |
| `VITE_AUTH_CALLBACK_URL` | `http://localhost:5173/` |
| `VITE_AUTH_LOGOUT_URL` | `http://localhost:5173/` |

Callback URL và Logout URL phải phù hợp với danh sách URL được cho phép trong Cognito App Client. Khi triển khai Frontend lên môi trường Hosting, cập nhật các URL tương ứng.

Kiểm thử kết nối Backend, xác thực và thông báo tại mục 5.9.

### Hình ảnh triển khai

#### Cấu hình kết nối API trong mã nguồn

![Cấu hình kết nối API của Frontend](/fcj-workshop-quangiaman/static/images/5-Workshop/5.8.2/frontend-api-config.png)
