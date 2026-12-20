---
title: "Cấu hình DynamoDB Streams và Lambda trigger"
weight: 2
chapter: false
aliases:
  - "/vi/5-workshop/5.6-multimodal-ai/5.6-multimodal-ai/5.6.2-dynamodb-streams/"
pre: "<b>5.6.2. </b>"
---

DynamoDB Streams dự kiến cung cấp sự kiện thay đổi dữ liệu để xử lý báo cáo mới hoặc cập nhật.

### Các bước thực hiện

#### 1. Truy cập Amazon DynamoDB.
![Giao diện mở DynamoDB](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/OpenDynamoDB.png)

Xác định bảng `lost-link-ai-processing-lab` làm nguồn dữ liệu vì bảng này lưu trạng thái xử lý AI của từng báo cáo.

#### 2. Mở phần cấu hình Streams bằng cách chọn **Turn on** trong Exports and stream.
![TurnOnDynamoStreams](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/ExportAndStream.png)
Thiết lập theo dõi thay đổi trên chính bảng xử lý AI để các cập nhật trạng thái có thể trở thành sự kiện.

#### 3. Bật DynamoDB Streams.
![TurnOnStream](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/TurnOnScreen.png)
Thông báo thành công sẽ được hiển thị
![SuccessNotification](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/StreamTurnedOn.png)

Ghi nhận thay đổi của bản ghi và đưa dữ liệu sau thay đổi vào `NewImage`, để bước lọc có thể đọc trạng thái mới.

#### 4. Truy cập Processing Lambda.
![Lambda Screen](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/LambdaAddTrigger.png)

#### 5. Chọn DynamoDB -> Add trigger.
![Thêm trigger](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/AddTrigger.png)

#### 6. Cấu hình trigger.
![Cấu hình trigger](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/ConfigTrigger.png)

Trigger được cấu hình để hàm chọn đúng stream của bảng `lost-link-ai-processing-lab` khi nhận sự kiện từ bảng theo dõi AI.

#### 7. Cấu hình Event Filtering

```json
{
  "dynamodb": {
    "NewImage": {
      "processing_status": {
        "S": ["PENDING"]
      }
    }
  }
}
```
![Thêm điều kiện trạng thái](../../../../images/5-workshop/5.6-Multimodal-AI/5.6.2-DynamoDB-streams/AddFilterEvent.png)

#### Kết quả sau khi cấu hình

DynamoDB Streams ghi nhận thay đổi trên bảng lost-link-ai-processing-lab. Bộ lọc chỉ chuyển sự kiện có trạng thái mới là PENDING đến Lambda lost-link-processing-v2 để xử lý AI. Các cập nhật sang PROCESSING, READY hoặc FAILED không kích hoạt lại Lambda.

Để kiểm tra, tạo một báo cáo thử có ảnh và trạng thái PENDING, sau đó xem log trên CloudWatch và xác nhận báo cáo chuyển sang READY nếu xử lý thành công.
