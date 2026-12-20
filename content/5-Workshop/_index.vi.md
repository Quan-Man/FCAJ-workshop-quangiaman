---
title: "Workshop"
weight: 5
chapter: false
pre: "<b>5. </b>"
---

## LostLink – Mạng lưới tìm kiếm đồ thất lạc thông minh ứng dụng AI đa phương thức trên AWS

### Tổng quan

Việc tìm kiếm đồ vật thất lạc bằng các phương pháp truyền thống thường gặp khó khăn do thông tin nằm rải rác ở nhiều nơi, khác biệt trong cách mô tả đồ vật và hạn chế trong việc kết nối người đánh mất với người nhặt được.

Workshop hướng dẫn xây dựng LostLink – hệ thống tìm kiếm và kết nối đồ thất lạc thông minh trên AWS, ứng dụng trí tuệ nhân tạo đa phương thức (Multimodal AI) kết hợp kiến trúc Serverless. Hệ thống hướng tới hỗ trợ đăng tin LOST/FOUND, tìm kiếm bằng văn bản hoặc hình ảnh, tự động đối sánh và thông báo khi có kết quả phù hợp.

### Mục tiêu

- Chuẩn bị môi trường AWS tại Sydney và quản lý chi phí.
- Thiết lập S3, DynamoDB, IAM và Cognito.
- Triển khai Lambda, HTTP API và các chức năng Backend.
- Tích hợp pipeline Multimodal AI, tìm kiếm và automatic matching.
- Tích hợp WebSocket để gửi thông báo theo thời gian thực đến người dùng khi phát hiện kết quả đối sánh phù hợp.
- Triển khai Frontend trên Amplify, kiểm thử, giám sát và dọn dẹp tài nguyên.

### Nội dung

1. [Tổng quan hệ thống](5.1-workshop-overview/)
2. [Thiết lập tài nguyên lưu trữ và cơ sở dữ liệu](5.2-storage-and-database/)
3. [Tạo và cấu hình IAM Execution Roles](5.3-iam/)
4. [Thiết lập xác thực với Amazon Cognito](5.4-cognito/)
5. [Tạo và cấu hình Lambda Functions](5.5-lambda/)
6. [Xây dựng hệ thống Multimodal AI](5.6-multimodal-ai/)
7. [Thiết lập Amazon API Gateway](5.7-api-gateway/)
8. [Xây dựng và triển khai Frontend](5.8-frontend/)
9. [Giám sát và kiểm thử hệ thống](5.9-monitoring-and-testing/)
10. [Dọn dẹp tài nguyên](5.10-cleanup/)
