---
title: "Luồng hoạt động của hệ thống"
weight: 3
chapter: false
pre: "<b>5.1.3. </b>"
---

### Luồng đăng báo cáo

1. Người dùng xác thực bằng Cognito.
2. Frontend gửi thông tin LOST hoặc FOUND qua API.
3. Hình ảnh được lưu trong S3; thông tin báo cáo được lưu trong DynamoDB.
4. Luồng xử lý AI nhận sự kiện từ Streams, phân tích ảnh và tạo biểu diễn phục vụ tìm kiếm.
5. Kết quả đối sánh được trả về hoặc lưu để người dùng xem.

### Luồng tìm kiếm và thông báo

1. Người dùng nhập mô tả hoặc cung cấp hình ảnh.
2. Backend tìm kiếm các báo cáo tương đồng và xếp hạng theo ngữ cảnh, vị trí, thời gian theo thiết kế.
3. Khi có kết quả phù hợp, hệ thống dự kiến thông báo tới người dùng liên quan qua [WebSocket](../../5.7-api-gateway/5.7.1-api-gateway/#websocket).
4. Người dùng kiểm tra thông tin, xác nhận đồ vật và thực hiện quy trình nhận lại đồ thất lạc.
