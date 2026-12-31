---
title: "Thông báo với SQS và EventBridge"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---



Tài liệu PlavSky mô tả cơ chế thông báo bất đồng bộ cho các hoạt động như xuất bản bài tập. Amazon SQS hỗ trợ hàng đợi xử lý công việc. Amazon EventBridge hỗ trợ trao đổi và điều phối sự kiện theo thiết kế kiến trúc.

{{< static-image src="images/5-Workshop/5.8-notifications/noti.drawio.png" alt="PlavSky assignment notification flow" >}}

*Hình 5.8.1. Luồng xử lý thông báo bài tập của PlavSky.*

Sơ đồ mô tả luồng thông báo từ lúc giáo viên xuất bản bài tập đến khi học sinh xem thông báo. Giáo viên thao tác trên frontend và gửi yêu cầu đến backend. Backend Lambda ghi nhận bài tập và bản ghi outbox trong DynamoDB.

Theo thiết kế tham chiếu, EventBridge lập lịch xử lý outbox và SQS lưu hàng đợi thông điệp cho notification worker. Worker xử lý thông điệp rồi lưu thông báo cho học sinh liên quan trong DynamoDB. Khi học sinh mở danh sách thông báo, frontend yêu cầu dữ liệu từ backend và hiển thị kết quả trả về.

Mũi tên kích hoạt theo lịch biểu thị bước xử lý dự kiến. DynamoDB không trực tiếp gọi EventBridge. Luồng sự kiện thực tế vẫn cần được xác nhận trên AWS Staging.

## Luồng tham chiếu

1. Giáo viên xuất bản bài tập cho một lớp.
2. Backend ghi nhận công việc thông báo.
3. Thành phần xử lý thông báo phân phối thông tin đến các học sinh liên quan.
4. Học sinh mở ứng dụng để xem thông báo.

Mã nguồn có `backend/src/notificationOutboxWorker.js` cho phần xử lý outbox. Cách kết nối cụ thể giữa các dịch vụ sự kiện cần đối chiếu với môi trường triển khai.

{{< static-image src="images/5-Workshop/5.8-notifications/noticode.jpg" alt="Mã xử lý thông báo bài tập" >}}

*Hình 5.8.2. Mã nguồn xử lý thông báo bài tập.*

## Thực hành

Trong môi trường có luồng thông báo hoạt động, xuất bản một bài tập thử nghiệm, chuyển sang tài khoản học sinh trong lớp và mở danh sách thông báo. Ghi nhận nội dung và thời điểm xuất hiện.

## Kết quả mong đợi

Thông báo bài tập xuất hiện cho học sinh liên quan. Nếu đang dùng demo, kết quả chỉ phản ánh cơ chế dữ liệu demo.

