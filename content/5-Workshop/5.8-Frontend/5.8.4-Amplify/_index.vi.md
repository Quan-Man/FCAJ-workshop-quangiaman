---
title: "Triển khai Frontend trên AWS Amplify"
weight: 4
chapter: false
pre: "<b>5.8.4. </b>"
---

LostLink sử dụng AWS Amplify Gen 3 để tự động build và triển khai Frontend từ GitHub Repository. Khi mã nguồn được cập nhật trên nhánh `main`, Amplify tự động tạo deployment mới cho môi trường production.

### 1. Tạo Amplify Application

#### Cấu hình triển khai

| **Thông số** | **Giá trị** |
| --- | --- |
| Application name | `lostlink-frontend` |
| AWS Region | Asia Pacific (Sydney) – `ap-southeast-2` |
| Source provider | GitHub |
| Repository | [QuocDat485/LostLinkProject](https://github.com/QuocDat485/LostLinkProject) |
| Branch | `main` |
| Root directory | `./` |
| Install command | `npm install` |
| Build command | `npm run build` |
| Output directory | `dist` |
| Environment | `production` |
| Deploy on push | Enabled |
| Deploy on PR | Disabled |
| Deploy on fork PR | Disabled |
| Auto-promote | Enabled |
| Rollout | Instant |
| Permissions | Scoped |
| Firewall | Secured by default |

#### Các bước thực hiện

1. Truy cập AWS Amplify Gen 3 tại Region Asia Pacific (Sydney).
2. Chọn Create app.
3. Chọn Deploy from GitHub.
4. Cấp quyền cho Amplify truy cập repository LostLinkProject.
5. Chọn repository `QuocDat485/LostLinkProject`.
6. Tại Branch, chọn `main`.
7. Tại App name, nhập `lostlink-frontend`.
8. Tại Root directory, nhập `./`.
9. Cấu hình các thông số Build:
   - Install command: `npm install`.
   - Build command: `npm run build`.
   - Output directory: `dist`.
10. Thiết lập Environment Variables dành cho môi trường production theo bảng cấu hình tại [mục 5.8.2](../5.8.2-connect-services/).
11. Chọn Create and Deploy để tạo ứng dụng và triển khai Frontend.
12. Chờ quá trình cài đặt dependencies, build và deployment hoàn tất.

### 2. Cấu hình triển khai tự động

1. Truy cập Application `lostlink-frontend`.
2. Chọn môi trường `production`.
3. Mở phần Settings của môi trường.
4. Kiểm tra và cấu hình các thông số theo bảng triển khai:
   - Git branches: `main`.
   - Deploy on push: Enabled.
   - Deploy on PR: Disabled.
   - Deploy on fork PR: Disabled.
   - Auto-promote: Enabled.
   - Rollout: Instant.
5. Lưu cấu hình nếu có thay đổi.

Với cơ chế Deploy on push, AWS Amplify tự động triển khai mã nguồn khi có thay đổi trên nhánh `main`. Auto-promote đưa deployment thành công lên môi trường production.

### 3. Kiểm tra kết quả triển khai

1. Truy cập Application `lostlink-frontend`.
2. Chọn môi trường `production`.
3. Kiểm tra danh sách Deployments.
4. Kiểm tra Deployment Status và Active Deployment.
5. Kiểm tra commit của phiên bản đang được triển khai.
6. Sao chép Production URL và truy cập website LostLink.

#### Kết quả triển khai

| **Thông số** | **Giá trị** |
| --- | --- |
| Application name | `lostlink-frontend` |
| Environment | `production` |
| Branch | `main` |
| Commit | `0de4fdb7f23b08fe149d08f2084d2e6f445864ff` |
| Active Deployment ID | `rb6pmi0vja` |
| Deployment status | `SUCCEEDED` |
| Thời điểm tạo Deployment | 05:29, ngày 20/12/2026 (UTC+7) |
| Production URL | [LostLink](https://lostlink-frontend.amplify.app) |
| Deployment URL | [Active Deployment](https://rb6pmi0vja--lostlink-frontend.amplify.app) |

Lịch sử triển khai ghi nhận 15 deployments có trạng thái `SUCCEEDED`. Deployment `rb6pmi0vja` đang được sử dụng để phục vụ môi trường production tại thời điểm kiểm tra.

Sau khi hoàn thành triển khai Frontend, tiếp tục kiểm thử và giám sát hệ thống tại mục 5.9.

### Hình ảnh triển khai

#### Cấu hình Amplify Application

![Cấu hình Amplify Application](/fcj-workshop-quangiaman/static/images/5-workshop/5.8.4/amplify-app-configuration.png)

#### Cấu hình môi trường Production

![Cấu hình Production Environment](/fcj-workshop-quangiaman/static/images/5-workshop/5.8.4/amplify-production-settings.png)

#### Kết quả triển khai Frontend

![Kết quả triển khai Frontend](/fcj-workshop-quangiaman/static/images/5-workshop/5.8.4/amplify-deployment-success.png)