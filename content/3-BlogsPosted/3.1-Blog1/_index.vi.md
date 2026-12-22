---
title: "Blog 1"
date: 2026-12-14
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Tại sao AWS Lambda đôi khi phản hồi chậm? Chuyện “mở quầy” mang tên Cold Start

Bạn vừa làm xong website tìm đồ thất lạc cho trường. Bấm “Xem tin mới nhất”, trang web khựng một nhịp rồi mới hiện danh sách. Bấm tải lại, lần này kết quả về nhanh đến mức bạn bắt đầu nghi ngờ cú click đầu tiên của mình. Vẫn mấy bài đăng tìm ví, tìm chìa khóa ấy. Code cũng chưa sửa dòng nào. Vậy mấy trăm mili giây ban nãy đã đi đâu?

Một khả năng là lần gọi đầu gặp Cold Start. Đây là hiện tượng khá thú vị của AWS Lambda, vì muốn hiểu nó, mình phải nhìn vào quãng thời gian trước cả khi dòng code xử lý yêu cầu đầu tiên được chạy.

## 1. Cold Start và Warm Start khác nhau thế nào?

Hãy tưởng tượng bạn ghé quầy cà phê trước cổng trường lúc 6 giờ sáng và gọi một ly bạc xỉu. Chị chủ nhận đơn, bật máy, lấy ly, chuẩn bị dụng cụ rồi mới bắt đầu pha. Bạn đứng chờ trọn combo “khai trương ngày mới”. Năm phút sau, đứa bạn cùng lớp ghé qua, gọi đúng món ấy mà nhận nước nhanh hơn hẳn. Hai ly cùng công thức, cùng người pha. Chỉ có bạn là đến đúng giờ mở quầy.

Lambda cũng có một khâu “mở quầy” như vậy. Khi bạn triển khai một hàm lên AWS Lambda, AWS lo phần máy chủ và có thể tự tăng số môi trường xử lý khi nhiều yêu cầu đến cùng lúc. Mỗi môi trường thực thi, hay execution environment, là nơi Lambda nạp mã nguồn, khởi động runtime như Python hoặc Node.js và chuẩn bị những gì hàm cần để chạy. Nếu yêu cầu đến lúc chưa có môi trường nào sẵn sàng, Lambda phải làm các việc đó trước khi gọi handler. Handler chính là phần code nhận sự kiện và xử lý công việc bạn giao, chẳng hạn đọc bảng `Reports` trong DynamoDB rồi trả về mười tin thất lạc mới nhất. Khoảng chờ phát sinh vì phải chuẩn bị môi trường mới là điều người ta thường nhắc đến khi nói về Cold Start.

Xử lý xong một yêu cầu, Lambda có thể giữ lại môi trường để dùng tiếp. Nếu yêu cầu sau đến khi môi trường đó còn sẵn và đang rảnh, các thư viện đã được nạp, các đối tượng đã khởi tạo vẫn có thể dùng lại, còn handler có thể bắt tay ngay vào việc. Đó là Warm Start. Danh sách bài đăng vẫn được truy vấn theo yêu cầu mới. Thứ được dùng lại ở đây là “cái quầy”, nên bạn vẫn nhận được ly bạc xỉu pha cho mình, chứ không phải ly còn dư của khách trước.

## 2. Vòng đời của Lambda và chuyện “mở quầy” giữa giờ cao điểm

Từ đó mới có một chuyện hơi ngược trực giác. Bạn lần đầu mở website vẫn có thể gặp Warm Start nhờ một người khác vừa truy cập trước mình. Ngược lại, dù đã mở web cả buổi, bạn vẫn có thể gặp Cold Start. Chẳng hạn, ai đó vừa đăng tin nhặt được một chiếc ví ở thư viện rồi chia sẻ đường dẫn vào nhóm trường. Mấy chục người cùng bấm xem. Những môi trường có sẵn còn đang xử lý các yêu cầu trước, nên Lambda phải tạo thêm môi trường để đón lượt truy cập mới. Hóa ra quầy cà phê có thể phải “mở quầy” ngay giữa giờ đông khách, đơn giản vì một quầy pha không xuể.

![sơ đồ vòng đời của Lambda](cold-start-blog.png )

Nếu từng nhìn sơ đồ vòng đời của Lambda, bạn sẽ gặp ba cái tên là **Init, Invoke và Shutdown**. 

* Ở giai đoạn Init, Lambda khởi tạo các thành phần mở rộng nếu có, khởi động runtime và chạy phần code khởi tạo nằm ngoài handler. 

* Sang Invoke, handler nhận sự kiện và làm việc. Một môi trường có thể trải qua nhiều lượt Invoke, giống như một quầy có thể pha nhiều ly sau một lần mở cửa. 

* Cuối cùng là Shutdown, khi Lambda kết thúc môi trường đó. AWS không cam kết giữ môi trường “ấm” trong một khoảng thời gian cố định, nên chuyện “hôm qua mình đợi mười phút, gọi lại vẫn nhanh” chỉ kể được câu chuyện của hôm qua.

## 3. Đo Cold Start bằng CloudWatch Logs

**Thế làm sao biết lần này Lambda thật sự bận mở quầy, hay thủ phạm là câu truy vấn dữ liệu đang thong thả tận hưởng cuộc sống?**

Bạn có thể mở hàm Lambda trong AWS Console, vào mục Monitor, chọn View CloudWatch logs rồi tìm dòng `REPORT` của lượt gọi cần xem. Với một hàm chạy theo nhu cầu thông thường, có hai trường đáng chú ý. `Init Duration` cho biết thời gian khởi tạo mà Lambda ghi nhận. `Duration` cho biết thời gian thực thi của lượt gọi, trong đó có cả lúc handler chờ dịch vụ khác trả kết quả. Chẳng hạn, nếu handler phải đợi DynamoDB trả danh sách bài đăng, khoảng chờ đó cũng góp mặt trong Duration.

Lấy một ví dụ minh họa cho dễ hình dung. Lượt gọi đầu ghi nhận Init Duration là 350 ms và Duration là 50 ms. Cộng hai phần quan sát được, ta có khoảng 400 ms. Lượt tiếp theo dùng lại môi trường, phần xử lý vẫn mất 50 ms. Nếu chỉ nhìn mỗi Duration, bạn sẽ thấy hai con số giống hệt nhau. Nhưng khi tính cả khâu chuẩn bị, lượt đầu mất thời gian gấp tám lần lượt sau. Trong tình huống này, ngồi tối ưu câu truy vấn để tiết kiệm thêm 5 ms nghe cũng năng suất đấy, nhưng 350 ms đang nằm ở đầu bên kia của câu chuyện.

Dĩ nhiên, đó là số liệu giả định. Muốn biết người dùng thật sự chờ bao lâu, hãy đo thêm từ lúc họ bấm nút đến lúc danh sách xuất hiện. CloudWatch cho bạn biết chuyện gì diễn ra bên phía Lambda, còn người ngồi trước màn hình phải chờ cả đường truyền, API Gateway và trình duyệt hiển thị kết quả. Hãy thu thập nhiều lượt gọi, nhất là cả lúc vắng lẫn lúc đông. Nếu p50 là 100 ms, khoảng một nửa số yêu cầu hoàn thành trong 100 ms hoặc nhanh hơn. Nếu p95 lên đến 800 ms, phần lớn người dùng vẫn thấy web khá nhanh, nhưng một nhóm sẽ gặp những lần chờ lâu hơn đáng kể. Đối chiếu các lượt chậm ấy với Init Duration sẽ giúp bạn biết có đáng đi tối ưu Cold Start hay nên quay về xem lại truy vấn.

## 4. Ba cách giảm ảnh hưởng của Cold Start

* **Tối ưu mã nguồn và phần khởi tạo**

Nếu log cho thấy khâu khởi tạo thật sự chiếm nhiều thời gian, nơi đáng mở đầu tiên lại khá quen thuộc. Đó là tệp code chứa handler. Hãy đọc từ trên xuống và để ý xem hàm đang nạp thư viện gì, tạo đối tượng nào, hay tải dữ liệu gì trước khi xử lý yêu cầu. Một API chỉ có nhiệm vụ liệt kê bài đăng mà lần khởi tạo nào cũng nạp cả thư viện chỉnh ảnh thì hơi giống mang nồi chiên không dầu tới lớp chỉ để ăn bánh mì. Bỏ dependency thừa và dời những tác vụ nặng chỉ phục vụ một nhánh hiếm dùng ra khỏi phần khởi tạo chung có thể giúp môi trường sẵn sàng sớm hơn.

Tuy vậy, có những thứ đặt bên ngoài handler lại rất hợp lý. Ví dụ, nếu lượt gọi nào cũng cần DynamoDB, bạn có thể tạo AWS SDK client một lần ở ngoài handler để các lượt sau dùng lại. Chi phí tạo client vẫn xuất hiện khi môi trường mới khởi tạo, nhưng bạn đỡ phải trả lại chi phí ấy cho từng lượt gọi. Còn mã bài đăng, bộ lọc tìm kiếm hay thông tin người đang gửi yêu cầu thì nên được xử lý riêng trong từng lượt. Cứ hình dung máy pha có thể dùng chung cả buổi, còn tờ đơn “ít sữa, nhiều đá” thì phải thuộc đúng khách.

* **Dùng Provisioned Concurrency để mở quầy trước giờ cao điểm**

Khi API cần phản hồi ổn định vào một khung giờ cụ thể, AWS có một lựa chọn tên là **Provisioned Concurrency**. Giả sử đúng 8 giờ sáng, trường cho phép sinh viên tra cứu danh sách đồ đã được bàn giao về phòng công tác sinh viên. Bạn có thể cấu hình để Lambda chuẩn bị sẵn một số môi trường trước thời điểm ấy. Khách vừa tới là đã có người đứng quầy. Nếu cả năm môi trường chuẩn bị sẵn đều đang bận, yêu cầu thứ sáu đến cùng lúc vẫn có thể phải dùng môi trường mới và gặp Cold Start. Và tất nhiên, mở quầy trước thì có chi phí giữ quầy, kể cả những phút chưa có ai gọi món. Biết khi nào đông và thường có bao nhiêu yêu cầu đồng thời sẽ giúp bạn chọn con số hợp lý hơn nhiều so với chiến thuật “bật đại cho chắc”.

* **Dùng Lambda SnapStart để khôi phục môi trường từ điểm lưu**

Một lựa chọn khác là **Lambda SnapStart**. Khi bạn xuất bản một phiên bản hàm có bật tính năng này, Lambda thực hiện phần khởi tạo rồi lưu lại trạng thái đã chuẩn bị dưới dạng snapshot. Lúc cần môi trường mới, Lambda có thể khôi phục từ trạng thái đó. Nếu từng chơi game có phần hướng dẫn dài mười phút, bạn sẽ hiểu ngay niềm vui của việc có điểm lưu ngay sau đoạn NPC dạy cách… đi bộ. Khôi phục vẫn cần thời gian, nhưng có thể giảm đáng kể phần việc phải làm lại. SnapStart chỉ hỗ trợ một số runtime và cấu hình nhất định, nên hãy kiểm tra hàm của mình có phù hợp rồi đo lại trên chính ứng dụng đang chạy.

## 5. Có cần loại bỏ Cold Start bằng mọi giá?

Đến đây, câu hỏi đáng tiền nhất có lẽ là liệu có cần làm mọi cách để xóa sổ Cold Start hay không. Với website tìm đồ thất lạc, người đang bấm “Xem tin mới nhất” phải nhìn màn hình và đợi, nên vài trăm mili giây lặp lại ở giờ cao điểm có thể đáng để tối ưu. Trong khi đó, nếu người dùng đã đăng tin thành công và hệ thống đang tạo ảnh thu nhỏ ở phía sau, cùng khoảng trễ ấy có thể chẳng làm ai bận tâm. Còn với một tác vụ ETL chạy vài phút mỗi đêm để tổng hợp báo cáo, điều người phụ trách quan tâm có khi chỉ là sáng mai mở máy đã thấy số liệu đầy đủ chưa.

Vậy nên, trước khi quyết định chi thêm tiền để Lambda luôn sẵn sàng, hãy bắt đầu bằng một câu hỏi rất đời thường. Ai đang chờ kết quả, và họ có thể chờ bao lâu? Nếu sinh viên đang đứng trước phòng bảo vệ, cần mở ngay bài đăng để đối chiếu chiếc ví vừa tìm được, vài trăm mili giây ấy đáng để xem kỹ. Còn nếu báo cáo chạy lúc hai giờ sáng vẫn hoàn thành đúng hạn, cứ cho Lambda thong thả mở quầy. Giờ đó cả trường còn đang ngủ, ngân sách đồ án cũng xứng đáng được ngủ ngon.

## Tài liệu tham khảo và hướng dẫn thực hành

* [Vòng đời môi trường thực thi Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
* [Xem log của hàm Lambda trong CloudWatch](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs-view.html)
* [Thực hành tối ưu mã nguồn Lambda](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
* [Cấu hình Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
* [Cách hoạt động và giới hạn của SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
* [AWS Lambda pricing](https://aws.amazon.com/lambda/pricing/)

## Bài viết trên Facebook

* https://www.facebook.com/share/p/1AEvyYcxEB/
![alt text](facebook-blog.png)
