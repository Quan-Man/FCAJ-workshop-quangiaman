---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " 4.3. "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam”

**Tên sự kiện:** Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam.

**Thời gian tham dự:** 08:30 – 12:00, ngày 02/10/2026.

**Địa điểm:** Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh.

**Đơn vị tổ chức:** AWS First Cloud AI Journey (FCAJ), phối hợp cùng Amazon.

**Vai trò tham gia:** Người tham dự (Attendee).

### Mục Đích Của Sự Kiện

Một đoạn mã do AI viết có thể chạy đúng ngay trong lần thử đầu tiên. Nếu ngày mai đoạn mã đó trả thông tin cho nhầm người, ai phải giải thích chuyện gì đã xảy ra? Tôi mang câu hỏi này về sau buổi trò chuyện với **Dr. Werner Vogels**, Giám đốc Công nghệ của Amazon. Nó gắn trực tiếp với công việc của tôi khi viết API và quản lý dữ liệu người dùng.

Buổi Fireside Chat tạo cơ hội để sinh viên và kỹ sư tìm hiểu cách xây dựng, vận hành các hệ thống quy mô lớn, đồng thời trao đổi về tương lai của điện toán đám mây, AI và nghề kỹ sư phần mềm. Tôi quan tâm đến cách một kỹ sư lựa chọn công nghệ, giải thích quyết định cho đồng đội và chịu trách nhiệm khi sản phẩm đã có người sử dụng.

### Danh Sách Diễn Giả

- **Dr. Werner Vogels** – Chief Technology Officer (CTO), Amazon. Khách mời chính được giới thiệu trên trang sự kiện.
- **My Nguyen** – Senior Prototyping Architect, AWS Vietnam.

### Nội Dung Nổi Bật

#### Từ cách sử dụng dữ liệu đến lựa chọn cơ sở dữ liệu

Một câu chuyện đáng chú ý Là cách đội ngũ Amazon xem lại những thao tác mà hệ thống thực hiện thường xuyên khi gặp giới hạn về khả năng phục vụ. Việc lấy giỏ hàng theo mã là một ví dụ dễ hình dung. Khi đã biết khóa và cần đọc đúng một đối tượng, đường truy cập dữ liệu có thể đơn giản hơn nhiều so với một truy vấn phân tích phải kết hợp nhiều nguồn.

Tôi liên hệ với cách học cơ sở dữ liệu ở trường. Sơ đồ thực thể cho biết một yêu cầu nhận đồ thuộc bài đăng nào. Để chọn được khóa phù hợp, tôi còn phải biết lúc mở màn hình, người dùng đã có mã bài, mã yêu cầu hay chỉ có danh tính đăng nhập. Cùng một mối quan hệ có thể cần những cách truy vấn khác nhau.

#### Độ tin cậy dưới góc nhìn của người đang chờ

Một hệ thống có thể phản hồi nhanh trong đa số trường hợp, nhưng người đang đứng tại phòng bảo vệ để đối chiếu chiếc ví lại gặp đúng lần gọi chậm. Với người đó, con số trung bình của cả ngày ít có ý nghĩa. Tôi cần biết yêu cầu đã qua những dịch vụ nào và đã mất thời gian ở đâu.

#### AI, kiểm chứng và trách nhiệm kỹ thuật

Tôi chia việc kiểm tra thành các mức theo rủi ro. Với đoạn mã định dạng ngày, tôi có thể bắt đầu bằng vài ví dụ đầu vào. Với đoạn mã cấp quyền xem bằng chứng nhận đồ, tôi cần xem kỹ nguồn danh tính, điều kiện từ chối và phản hồi khi dữ liệu không đầy đủ. Phần trao đổi về suy luận tự động và kiểm chứng hình thức cũng khiến tôi muốn tìm hiểu cách biểu diễn những quy tắc quan trọng sao cho máy có thể kiểm tra được.

#### Làm việc trong nhóm nhỏ

Hai khái niệm tôi ghi lại là *Two-Pizza Teams* và *Disagree and Commit*. Điều tôi rút ra cho nhóm sinh viên là cần nói rõ ai chịu trách nhiệm cho từng phần, tạo cơ hội phản biện khi còn lựa chọn và ghi lại quyết định cuối cùng. Khi giao diện và backend đã thống nhất cách xử lý một lỗi, hai bên có thể viết ca kiểm thử dựa trên cùng một quy ước.

### Những Gì Học Được

Tôi hiểu rõ hơn ý nghĩa của việc phát triển năng lực theo hình chữ T. Chiều sâu tôi muốn theo đuổi là dữ liệu và backend. Chiều rộng cần thiết gồm giao tiếp với người dùng, cách giao diện gửi yêu cầu, cơ chế xác thực, giám sát và chi phí vận hành. Khi một bức ảnh không xuất hiện, người dùng chỉ thấy một lỗi. Tôi cần đủ hiểu biết về các phần còn lại để xác định vấn đề nằm ở khâu gửi tệp, xác nhận hay đọc lại dữ liệu.

Với định hướng Data Engineering, tôi cũng tự đặt lại tiêu chí hoàn thành một pipeline. Ngoài việc tác vụ chạy xong, tôi muốn biết dữ liệu có đến đúng hạn, có bị trùng khi chạy lại và có còn phù hợp với báo cáo hoặc mô hình học máy sử dụng ở phía sau hay không.

### Ứng Dụng Vào Công Việc

Khi viết [bài chia sẻ về Cold Start của AWS Lambda](https://www.facebook.com/share/p/1AEvyYcxEB/), tôi cũng thấy giá trị của việc tách một lần chờ thành từng giai đoạn. Lúc đọc nhật ký của một lần gọi chậm, tôi sẽ xem riêng thời gian khởi tạo và thời gian chạy hàm trước khi quyết định nên tối ưu phần nào.

### Trải nghiệm trong event

#### Lắng nghe một quyết định kỹ thuật trong bối cảnh của nó

Tôi ấn tượng với cách một câu chuyện về cơ sở dữ liệu có thể dẫn đến câu hỏi về khách hàng, chi phí và cách tổ chức đội ngũ. Khi đọc tài liệu, tôi thường bắt đầu bằng danh sách tính năng của một dịch vụ. Sau buổi trò chuyện, tôi muốn thử bắt đầu từ một câu ngắn hơn. Nếu bước này thất bại, người dùng sẽ phải làm lại những gì?

#### Góc nhìn về nghề nghiệp

Phần trao đổi về AI khiến tôi nhìn lại điều mình cần rèn luyện khi còn là sinh viên. Tôi có thể dùng công cụ để tạo nhanh một bộ dữ liệu thử, nhưng phải tự giải thích tại sao bộ dữ liệu ấy đủ để phát hiện lỗi. Khả năng đưa ra một ví dụ khiến giải pháp ban đầu thất bại là kỹ năng tôi muốn luyện cùng với khả năng viết mã.

### Bài học rút ra

Điều tôi muốn giữ lại từ buổi trò chuyện là thói quen chịu trách nhiệm đến bước cuối cùng. Với mỗi chức năng mình phụ trách, tôi sẽ ghi lại điều kiện thành công, một tình huống gián đoạn và cách kiểm tra dữ liệu sau khi thử lại. Với ứng dụng tìm đồ thất lạc, giá trị của việc đó rất gần gũi. Người vừa đánh mất đồ không phải kể lại từ đầu chỉ vì mạng chập chờn khi gửi một tấm ảnh.

### Một số hình ảnh khi tham gia sự kiện

![Ảnhh Minh chứng 1](fireside.jpg)