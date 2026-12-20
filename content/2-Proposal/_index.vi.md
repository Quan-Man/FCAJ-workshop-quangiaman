---
title: "Proposal"
date: 2026-12-07
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LostLink: Hệ thống hỗ trợ tìm lại đồ thất lạc

## Giải pháp serverless trên AWS kết hợp tìm kiếm bằng văn bản và hình ảnh

### 1. Tóm tắt đề xuất

LostLink hỗ trợ người dùng trong khu vực trường đại học đăng tin mất đồ (LOST), đăng tin nhặt được đồ (FOUND) và tìm các bài đăng có khả năng liên quan. Người dùng có thể nhập mô tả, tải ảnh hoặc kết hợp cả hai để tìm kiếm. Khi phát hiện một cặp LOST-FOUND phù hợp, hệ thống gửi thông báo trong ứng dụng để hai bên chủ động liên hệ và xác minh.

Giải pháp xây dựng một ứng dụng serverless trên AWS, từ xác thực, lưu bài đăng và ảnh đến tạo embedding, truy vấn vector, ghép cặp tự động và gửi thông báo qua WebSocket thuộc phạm vi trường đại học.

### 2. Phát biểu bài toán

#### Vấn đề

Tin tìm đồ và tin nhặt được đồ thường nằm rải rác trong các nhóm chat hoặc bài đăng mạng xã hội. Người mất đồ và người nhặt được có thể mô tả cùng một vật theo hai cách khác nhau, chẳng hạn "tai nghe không dây trắng" và "Airpod trắng". Việc tìm theo từ khóa dễ bỏ sót trường hợp này; đọc từng bài để đối chiếu cũng tốn thời gian, nhất là khi người đăng chỉ có ảnh hoặc mô tả ngắn.

#### Giải pháp

LostLink tập trung các bài đăng vào một ứng dụng. Ảnh, mô tả và thông tin do người dùng nhập được xử lý để hỗ trợ tìm kiếm theo ngữ nghĩa. Khi ghép tự động, hệ thống tìm ứng viên theo chiều LOST(vật bị mất) → FOUND(vật được tìm thấy) hoặc FOUND → LOST, kết hợp độ tương đồng cả về mặt hình ảnh và văn bản cùng các thong tin liên quan như khu vực và thời điểm. Chỉ những cặp đủ điều kiện mới được ghi nhận. Nếu không có kết quả phù hợp, ứng dụng có thể trả về danh sách rỗng thay vì buộc phải gợi ý một vật không liên quan.

#### Lợi ích và hiệu quả đầu tư

Người dùng có một nơi để đăng tin, theo dõi và tìm bài liên quan mà không phải dò nhiều nhóm. Hệ thống nhận diện độ tương đồng giúp ưu tiên các bài viết có liên quan đến thông tin người mất đồ cần tìm kiếm ngay cả khi hai bài nói về cùng một vật. Nhóm đánh giá lợi ích qua khả năng tìm được bài đúng, loại được kết quả không liên quan và thời gian từ lúc đăng đến khi có gợi ý. Chưa có dữ liệu thực tế để quy đổi thành lợi tức đầu tư hoặc thời gian hoàn vốn.

### 3. Kiến trúc giải pháp

![Kiến trúc hệ thống LostLink trên AWS](/fcj-workshop-quangiaman/static/images/2-Proposal/lostlink-architecture.png)

Các dịch vụ của hệ thống được triển khai tại **Asia Pacific (Sydney), `ap-southeast-2`**. Riêng các yêu cầu tạo embedding và suy luận bằng mô hình AI được gửi đến Amazon Bedrock tại **US East (N. Virginia), `us-east-1`**.

#### Các dịch vụ AWS sử dụng

| Dịch vụ | Vai trò trong LostLink |
| --- | --- |
| AWS Amplify Hosting | Triển khai và phục vụ giao diện React + TypeScript. |
| Amazon Cognito | Đăng nhập và cấp JWT cho người dùng. |
| Amazon API Gateway HTTP API | Tiếp nhận yêu cầu nghiệp vụ và tìm kiếm; xác thực các route bảo vệ trước khi chuyển đến Lambda. |
| AWS Lambda | Xử lý bài đăng, phân tích ảnh, tìm kiếm, ghép cặp và gửi thông báo. |
| Amazon DynamoDB và DynamoDB Streams | Lưu dữ liệu nghiệp vụ, kết quả ghép, lịch sử thông báo và kết nối; phát sự kiện khi dữ liệu thay đổi. |
| Amazon S3 và S3 Vectors | S3 lưu ảnh vật phẩm; S3 Vectors lưu và truy vấn vector 1.024 chiều. |
| Amazon Bedrock | Nova Lite tạo mô tả và phân loại ảnh; Nova 2 Multimodal Embeddings tạo vector từ văn bản và ảnh. |
| AWS IAM và Amazon CloudWatch | Giới hạn quyền theo vai trò; theo dõi log, lỗi và thời gian xử lý. |

#### Thiết kế các luồng chính

1. **Đăng tin:** Người dùng đăng nhập, chọn loại tin LOST hoặc FOUND, nhập thông tin và tải ảnh nếu có. API nghiệp vụ lưu bài đăng vào DynamoDB; ảnh được lưu ở S3.
2. **Xử lý AI:** Thay đổi dữ liệu khởi động luồng xử lý qua DynamoDB Streams. Lambda đọc nội dung và ảnh, gọi Nova Lite khi có ảnh, tạo embedding bằng Nova 2 Multimodal Embeddings và ghi vector vào S3 Vectors. Trạng thái xử lý đi theo `PENDING → PROCESSING → READY`, hoặc chuyển sang `FAILED` khi xử lý không thành công.
3. **Tìm kiếm và ghép cặp:** Tìm kiếm theo yêu cầu hỗ trợ văn bản, ảnh hoặc cả hai. Ghép cặp tự động tìm bài đăng thuộc loại đối diện, lọc bài không còn mở hoặc chưa sẵn sàng, rồi xếp hạng ứng viên. Ngưỡng tương đồng giúp loại kết quả yếu; khu vực và thời điểm bổ sung ngữ cảnh cho ghép cặp.
4. **Thông báo:** Khi một cặp phù hợp được ghi nhận, luồng thông báo lưu lịch sử vào DynamoDB và gửi cập nhật cho phiên đang kết nối qua **API Gateway WebSocket**. Nếu người dùng không trực tuyến, họ vẫn có thể xem lịch sử khi mở lại ứng dụng.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. **Xây nền tảng:** Thiết kế API, mô hình bài đăng và quyền truy cập; cấu hình Cognito, DynamoDB, S3 và triển khai frontend lên Amplify.
2. **Tích hợp AI:** Thử nghiệm phân loại ảnh và tạo embedding; đưa Processing Lambda vào luồng sự kiện, sau đó nối API tìm kiếm với giao diện.
3. **Hoàn thiện ghép cặp và thông báo:** Bổ sung lọc theo loại tin, trạng thái và ngưỡng; lưu cặp phù hợp, lịch sử thông báo và gửi cập nhật WebSocket.
4. **Kiểm thử và đóng gói workshop:** Kiểm tra từ lúc đăng tin đến tìm kiếm và nhận thông báo, đối chiếu log với hành vi trên giao diện, cập nhật dự toán và chuẩn bị kịch bản demo.

#### Yêu cầu kỹ thuật

- Tài khoản AWS có quyền truy cập các dịch vụ cần thiết; kiểm tra quyền gọi đúng model Bedrock tại `us-east-1` trước workshop.
- Giao diện React + TypeScript; xác thực và phân quyền ở API. Người dùng chỉ được sửa hoặc đóng bài đăng của mình.
- Dùng IAM Role với quyền tối thiểu cho từng Lambda. Với các bước triển khai bằng GitHub Actions, dùng OIDC để nhận quyền AWS thay vì lưu access key dài hạn.
- Lọc sự kiện và kiểm tra trạng thái để tránh tạo vector hoặc gửi thông báo lặp khi Lambda nhận lại cùng sự kiện. Theo dõi lỗi và thời gian xử lý qua CloudWatch.

### 5. Tiến độ và mốc bàn giao

| Mốc | Nội dung chính | Đầu ra cần có |
| --- | --- | --- |
| Tuần 8 | Chốt đề tài, use case, kiến trúc, chi phí sơ bộ và phân công. | Sơ đồ kiến trúc và phạm vi workshop. |
| Tuần 9 | Tìm hiểu dịch vụ AWS và thiết lập môi trường theo từng phần việc. | Môi trường phát triển, cấu hình ban đầu và các thử nghiệm riêng. |
| Tuần 10 | Rà thiết kế theo góp ý, chuyển hướng CI/CD sang GitHub Actions và tích hợp từng luồng chính. | Frontend, API nghiệp vụ và luồng AI có thể kiểm thử. |
| Tuần 11 | Kiểm thử tích hợp, chốt kịch bản trình diễn và hoàn thiện tài liệu. | Demo LostLink, hướng dẫn workshop, sơ đồ và dự toán. |

### 6. Dự toán ngân sách

Có thể xem chi phí chi tiết trên [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=1f38ed74715abaa498c9fa6958c5e8660f3b7f75).

#### Chi phí hạ tầng
*Các giá trị được tạo ra để tính toán chi phí của hệ thống theo ước tính riêng của nhóm*

| Hạng mục | Cấu hình | USD/tháng |
| --- | --- | ---: |
| AWS Amplify | 10 phút build, 10 GB truyền dữ liệu | 1,60 |
| AWS Lambda | 150.000 request/tháng | 0,55 |
| Amazon Bedrock | Nova Lite, Geo Cross-Region Inference | 0,22 |
| Amazon Bedrock | Nova 2 Multimodal Embeddings, 1.000 ảnh và 200.000 token/tháng | 0,09 |
| Amazon CloudWatch | 0,3 GB log/tháng | 0,20 |
| Amazon API Gateway | 100.000 HTTP request, 10.000 WebSocket message/tháng | 0,19 |
| Amazon S3 và S3 Vectors | 2 GB lưu trữ, 1 vector index, 11.000 truy vấn/tháng | 0,11 |
| Amazon DynamoDB | Bảng Standard, kích thước item trung bình 1 KB | 0,04 |
| Amazon Cognito | 1.000 người dùng hoạt động/tháng | 0,00 |
| **Tổng** | | **3,00** |

**Tổng chi phí dự kiến:** 3,00 USD/tháng, tương đương 36,00 USD/12 tháng (chưa bao gồm thuế).

*Trong đó: Chi phí Nova 2 Multimodal Embeddings được tính riêng theo [bảng giá chính thức của Amazon Bedrock](https://aws.amazon.com/bedrock/pricing/) tại `us-east-1`. Chi phí Nova Lite trong AWS Pricing Calculator chưa được cập nhật theo khu vực triển khai thực tế.*


### 7. Đánh giá rủi ro

#### Ma trận rủi ro và biện pháp giảm thiểu

| Rủi ro | Khả năng | Ảnh hưởng | Biện pháp |
| --- | --- | --- | --- |
| Ghép nhầm các vật có hình dáng hoặc mô tả giống nhau | Trung bình | Cao | Dùng ngưỡng, đối chiếu khu vực và thời điểm; cho phép trả về rỗng và để người dùng xác minh. |
| Stream gửi lại sự kiện hoặc xử lý trùng | Trung bình | Trung bình | Lọc sự kiện, kiểm tra trạng thái trước khi xử lý và dùng khóa ghi chống trùng cho cặp ghép và thông báo. |
| Bedrock bị giới hạn quyền hoặc quota | Trung bình | Cao | Kiểm tra model, vùng và quyền trước demo; ghi lỗi và giới hạn số lần thử lại. |
| WebSocket mất kết nối | Trung bình | Trung bình | Lưu lịch sử trước khi gửi; hiển thị lại lịch sử qua API khi người dùng mở ứng dụng. |
| Chi phí tăng do build, log hoặc lượt gọi AI | Trung bình | Trung bình | Theo dõi mức sử dụng, đặt cảnh báo ngân sách và rà các tài nguyên lab không còn dùng. |

#### Phương án dự phòng

Nếu Bedrock tạm thời không khả dụng, vẫn cho người dùng đăng tin và duyệt danh sách kèm thông báo tính năng AI đang bảo trì. Nếu WebSocket không gửi được, giữ thông báo trong lịch sử để người dùng xem lại.

### 8. Kết quả kỳ vọng

#### Kết quả kỹ thuật

- Người dùng đăng nhập, tạo bài LOST/FOUND, tải ảnh và tra cứu bài đăng từ giao diện triển khai trên Amplify.
- Tìm kiếm trả được bài liên quan khi văn bản và hình ảnh mô tả cùng một vật; đầu vào không liên quan không bị ép trả kết quả.
- Luồng ghép cặp xử lý được cả hai chiều; một cặp phù hợp tạo thông báo có lịch sử và có thể cập nhật trên phiên đang kết nối.
- Workshop có tiêu chí kiểm thử rõ ràng: tạo bài mới, kiểm tra trạng thái xử lý, thử truy vấn đúng và truy vấn không liên quan, kiểm tra thông báo giữa hai tài khoản và thử xử lý lại sự kiện để phát hiện trùng lặp.

#### Giá trị lâu dài

LostLink cung cấp kiến trúc hệ thống có thể tái sử dụng cho các bài toán tìm kiếm ảnh-văn bản và xử lý sự kiện trên AWS, có thể mở rộng bộ dữ liệu đánh giá, đo tỷ lệ tìm thấy bài đúng ở Top-K và hiệu chỉnh ngưỡng dựa trên kết quả thực nghiệm trước khi mở rộng phạm vi người dùng.