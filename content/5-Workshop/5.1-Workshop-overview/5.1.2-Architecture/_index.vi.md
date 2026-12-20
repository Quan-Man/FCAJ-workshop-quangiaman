---
title: "Kiến trúc giải pháp"
weight: 2
chapter: false
pre: "<b>5.1.2. </b>"
---

![Kiến trúc mục tiêu LostLink trên AWS](/fcj-workshop-quangiaman/static/images/2-Proposal/lostlink-architecture.png)

### Kiến trúc mục tiêu

Trong kiến trúc Serverless của LostLink, frontend gửi yêu cầu đến Amazon API Gateway (HTTP API), sau đó API Gateway chuyển tiếp yêu cầu đến AWS Lambda để xử lý nghiệp vụ. Lambda truy cập các tài nguyên thông qua IAM Execution Role. Khi dữ liệu trong Amazon DynamoDB thay đổi, DynamoDB Streams kích hoạt các Lambda xử lý AI, kết hợp Amazon Bedrock và Amazon S3 Vectors để phân tích hình ảnh, tạo embedding, tìm kiếm tương đồng và tự động đối sánh các bài đăng LOST và FOUND. Kết quả đối sánh được lưu vào DynamoDB, đồng thời thông báo được gửi đến người dùng theo thời gian thực thông qua Amazon API Gateway (WebSocket API).

Xem [vai trò của từng dịch vụ](../5.1.4-aws-services/) và [luồng xử lý báo cáo](../5.1.3-workflow/).

### AWS Region triển khai

- **Asia Pacific (Sydney) – `ap-southeast-2`:** Triển khai các tài nguyên chính của hệ thống, bao gồm Amazon S3, Amazon DynamoDB, AWS Lambda, Amazon Cognito, Amazon API Gateway, Amazon S3 Vectors, AWS Amplify và Amazon CloudWatch.
- **US East (N. Virginia) – `us-east-1`:** Endpoint Amazon Bedrock phục vụ phân tích hình ảnh và tạo vector embedding bằng Nova Lite và Nova Multimodal Embeddings.

AWS IAM hoạt động ở phạm vi toàn cục (Global), trong khi AWS Budgets quản lý ngân sách ở cấp tài khoản (Account-level).

Đăng nhập AWS Management Console. Trong danh sách Region, chọn **Asia Pacific (Sydney)** và xác nhận mã `ap-southeast-2`.

![Lựa chọn AWS Region Sydney](/fcj-workshop-quangiaman/static/images/5-workshop/5.1.2/evidence-01.png)
