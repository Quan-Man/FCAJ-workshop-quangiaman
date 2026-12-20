---
title: "Dọn dẹp tài nguyên"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

### Dọn dẹp tài nguyên

Chúc mừng bạn đã hoàn thành workshop LostLink - Intelligent Lost & Found System!

Trong workshop này, bạn đã xây dựng một hệ thống hỗ trợ tìm kiếm và nhận lại vật phẩm thất lạc dựa trên kiến trúc AWS Serverless kết hợp với trí tuệ nhân tạo đa phương thức.

Thông qua các bài thực hành, bạn đã:

- Sử dụng Amazon Cognito để xác thực người dùng và phân quyền Admin/User.
- Sử dụng Amazon API Gateway và AWS Lambda để xây dựng Backend API.
- Sử dụng Amazon DynamoDB để quản lý bài đăng, yêu cầu nhận đồ, kết quả ghép cặp và thông báo.
- Sử dụng Amazon S3 để lưu trữ hình ảnh vật phẩm.
- Tích hợp Amazon Bedrock để phân tích hình ảnh và tạo vector embedding.
- Sử dụng Amazon S3 Vectors để thực hiện tìm kiếm tương đồng.
- Sử dụng DynamoDB Streams để tự động kích hoạt AI Processing và Automatic Matching.
- Triển khai Persistent Notification và Realtime Notification thông qua API Gateway WebSocket.
- Triển khai ứng dụng web với AWS Amplify Hosting.

Sau khi hoàn thành workshop, thực hiện các bước dưới đây để giải phóng tài nguyên và hạn chế phát sinh chi phí không cần thiết.

{{% notice warning %}}
Việc xóa tài nguyên có thể làm mất dữ liệu vĩnh viễn. Hãy sao lưu dữ liệu cần thiết và đảm bảo rằng hệ thống không còn được sử dụng trước khi thực hiện.

Chỉ xóa các tài nguyên thuộc workshop LostLink. Không xóa tài nguyên dùng chung của các thành viên hoặc tài nguyên thuộc những dự án khác.
{{% /notice %}}

### 1. Xóa ứng dụng AWS Amplify

- Truy cập AWS Amplify Console.
- Chọn ứng dụng LostLink đã triển khai.
- Điều hướng đến App settings → General settings.

![Trang Amplify](../../../images/5-Workshop/5.10-Resource-cleanup/AmplifyScreen.png)

- Chọn Delete app.
![Delete](../../../images/5-Workshop/5.10-Resource-cleanup/DeleteAmplify.png)
- Xác nhận thao tác xóa ứng dụng.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2018-59-20.png)
### 2. Xóa Amazon API Gateway

- Truy cập Amazon API Gateway Console.
- Xác định các API được tạo cho hệ thống LostLink:
  - Business HTTP API.
  - AI HTTP API.
  - Admin HTTP API.
  - Notification WebSocket API.

![1](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-01-41.png)

- Chọn từng API thuộc workshop.
- Chọn Actions → Delete.

![2](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-01-41.png)
- Xác nhận xóa API.

![3](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-02-09.png)
- Xóa thành công
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-03-15.png)
### 3. Xóa các Trigger và Event Source Mapping

- Truy cập AWS Lambda Console.
- Chọn lần lượt Lambda Function sau để thực hiện xóa:
  - lost-link-report-sync
  - lost-link-processing-v2
  - lost-link-automatic-matching
  - lost-link-ws-notification

- Điều hướng đến Configuration → Triggers.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-05-34.png)

- Xóa các DynamoDB Stream trigger được cấu hình cho từng Lambda.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-05-54.png)
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-06-10.png)
### 4. Xóa AWS Lambda Functions

- Truy cập AWS Lambda Console.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-14-32.png)
- Xác định các Lambda Function được sử dụng trong hệ thống LostLink.

Các nhóm chức năng bao gồm:

- Quản lý bài đăng và hình ảnh.
- Quản lý người dùng và phân quyền.
- Quản lý yêu cầu nhận đồ và bàn giao.
- Đồng bộ dữ liệu.
- AI Processing.
- Multimodal Search.
- Automatic Matching.
- Persistent Notification.
- Realtime Notification.

- Chọn các Lambda Function riêng của workshop có tiền tố lost-link- hoặc lostlink-app-.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-15-23.png)
- Chọn Actions → Delete.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-15-43.png)
- Xác nhận xóa các Lambda Function đã chọn.
![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-16-26.png)
### 5. Xóa các bảng Amazon DynamoDB

- Truy cập Amazon DynamoDB Console.
- Chọn Tables.
- Xác định các bảng dữ liệu được tạo cho LostLink:

| Tên bảng | Chức năng |
| --- | --- |
| lostfound-app-Reports | Quản lý bài đăng vật phẩm |
| lostfound-app-Claims | Quản lý yêu cầu nhận đồ |
| lostfound-app-Matches | Quản lý xác nhận bàn giao |
| lostfound-app-Activity | Quản lý lịch sử hoạt động |
| lost-link-reports-lab | Quản lý dữ liệu bài đăng thử nghiệm |
| lost-link-ai-processing-lab | Lưu kết quả xử lý AI |
| lost-link-matches-lab | Lưu kết quả ghép cặp AI |
| lost-link-notifications | Lưu lịch sử thông báo |
| lost-link-ws-connections-lab | Quản lý kết nối WebSocket |

- Chọn từng bảng cần xóa.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-18-10.png)

- Chọn Delete table.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-18-58.png)

- Nhập thông tin xác nhận và hoàn tất thao tác.


### 6. Xóa Amazon S3 Vector Index và Vector Bucket

- Truy cập Amazon S3 Console.
- Điều hướng đến Vector buckets.
- Chọn vector bucket lost-link-vectors.
- Kiểm tra danh sách vector index được tạo trong workshop.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-20-48.png)

- Xóa các vector index, bao gồm các index phục vụ thử nghiệm và tìm kiếm đa phương thức.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-21-20.png)

- Sau khi toàn bộ index trong bucket đã được xóa, tiến hành xóa vector bucket.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-24-02.png)

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-25-22.png)

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-25-53.png)

### 7. Xóa Amazon S3 Buckets

- Truy cập Amazon S3 Console.
- Xác định các bucket được sử dụng để lưu trữ hình ảnh và dữ liệu xử lý AI:
  - lost-link-data
  - lostfound-app-images-143795941068
- Chọn bucket cần giải phóng.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-26-50.png)

- Chọn Empty để xóa dữ liệu bên trong bucket.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-27-10.png)

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-27-22.png)

- Sau khi bucket đã được làm trống, chọn Delete.
- Nhập tên bucket để xác nhận xóa.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-27-58.png)

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-28-16.png)

### 8. Xóa Amazon Cognito

- Truy cập Amazon Cognito Console.
- Chọn User pools.
- Chọn lostlink-user-pool.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-33-10.png)

- Xác nhận xóa User Pool.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-33-56.png)

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-34-00.png)

### 9. Xóa AWS IAM Roles và Policies

- Truy cập AWS Identity and Access Management Console.
- Chọn Roles.
- Xác định các IAM Role riêng được tạo cho Lambda, API Gateway, đồng bộ dữ liệu và CI/CD của LostLink.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-34-17.png)

- Xóa các Role.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-36-01.png)


### 10. Xóa Amazon CloudWatch Logs

- Truy cập Amazon CloudWatch Console.
- Điều hướng đến Logs → Log groups.
- Xác định các Log Group của LostLink:
  - /aws/lambda/lost-link-processing-v2
  - /aws/lambda/lost-link-automatic-matching
  - /aws/lambda/lost-link-report-sync
  - /aws/lambda/lost-link-ws-notification
  - /aws/lambda/lostlink-app-api

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-38-57.png)

- Chọn Action → Delete log group.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-39-19.png)

- Xóa các Log Group, Alarm và Dashboard riêng của workshop nếu không còn sử dụng.

![](../../../images/5-Workshop/5.10-Resource-cleanup/Screenshot%20From%202026-12-20%2019-39-46.png)

### Kết thúc:
Sau khi hoàn thành các bước trên, các tài nguyên của workshop LostLink sẽ được giải phóng, giúp hạn chế chi phí lưu trữ và vận hành phát sinh sau khi kết thúc workshop.

