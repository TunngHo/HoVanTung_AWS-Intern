---
title: "Kiến trúc hệ thống trên AWS"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---



Kiến trúc tham chiếu tách giao diện web, xử lý nghiệp vụ và lưu trữ dữ liệu. Trình duyệt tải giao diện React, sau đó gửi yêu cầu dữ liệu đến API. Lambda xử lý yêu cầu và đọc hoặc ghi dữ liệu trong DynamoDB.

{{< static-image src="images/5-Workshop/5.3-frontend/AWS-Arrchitecture2.png" alt="Kiến trúc AWS tham chiếu của PlavSky" >}}

Sơ đồ gồm hai phần chính là luồng chính và các thành phần hỗ trợ.

*Hình 5.2 – Kiến trúc hệ thống Serverless trên AWS của PlavSky (thiết kế tham chiếu).*

## Các thành phần

| Thành phần | Vai trò |
|---|---|
| S3 và CloudFront | Lưu và phân phối tệp frontend theo thiết kế hosting. |
| API Gateway | Tiếp nhận yêu cầu HTTP của ứng dụng. |
| Lambda | Xử lý các nghiệp vụ học tập, lớp học và bài tập. |
| DynamoDB | Lưu tài khoản và các bản ghi nghiệp vụ. |
| Cognito | Cung cấp dịch vụ đăng nhập trong chế độ AWS. |
| SQS và EventBridge | Hỗ trợ xử lý thông báo và sự kiện theo thiết kế. |
| CloudWatch | Theo dõi log và chỉ số vận hành. |
| IAM | Quản lý vai trò và quyền của các thành phần AWS. |
| AWS SAM | Mô tả hạ tầng serverless bằng template và hỗ trợ quá trình build, triển khai. |


## Hình ảnh các thành phần trên AWS

Các ảnh console dưới đây minh họa tài nguyên và trạng thái quan sát được tại thời điểm chụp.

### 01. Tài nguyên stack CloudFormation

Danh sách tài nguyên có các hàng đợi thông báo, quy tắc theo lịch và cảnh báo. Các mục nhìn thấy có trạng thái CREATE_COMPLETE.

{{< static-image src="images/5-Workshop/5.2-components/01-cloudformation.jpg" alt="Tài nguyên stack CloudFormation" >}}

*Hình 5.2.1 – Tài nguyên stack CloudFormation.*

### 02. Amazon EventBridge

Console hiển thị event bus mặc định. Ảnh này chưa thể hiện lịch xử lý thông báo.

{{< static-image src="images/5-Workshop/5.2-components/02-eventbridge.jpg" alt="Amazon EventBridge" >}}

*Hình 5.2.2 – Amazon EventBridge.*

### 03. Amazon SQS

Danh sách gồm hàng đợi outbox thông báo và hàng đợi thư lỗi. Tại thời điểm chụp, cả hai hiển thị không có tin nhắn sẵn sàng.

{{< static-image src="images/5-Workshop/5.2-components/03-sqs.jpg" alt="Amazon SQS" >}}

*Hình 5.2.3 – Amazon SQS.*

### 04. Amazon CloudWatch

Trang tổng quan hiển thị một cảnh báo SQS ở trạng thái OK trong khoảng thời gian đang xem.

{{< static-image src="images/5-Workshop/5.2-components/04-cloudwatch.jpg" alt="Amazon CloudWatch" >}}

*Hình 5.2.4 – Amazon CloudWatch.*

### 05. Amazon API Gateway

Danh sách hiển thị một HTTP API theo vùng có tên plavsky003.

{{< static-image src="images/5-Workshop/5.2-components/05-api-gateway.jpg" alt="Amazon API Gateway" >}}

*Hình 5.2.5 – Amazon API Gateway.*

### 06. Trang tổng quan AWS Lambda

Trang tổng quan theo vùng hiển thị hai hàm sự kiện và biểu đồ lỗi, lượt gọi, số lần thực thi đồng thời.

{{< static-image src="images/5-Workshop/5.2-components/06-lambda-dashboard.jpg" alt="Trang tổng quan AWS Lambda" >}}

*Hình 5.2.6 – Trang tổng quan AWS Lambda.*

### 07. Các hàm AWS Lambda

Danh sách thể hiện hàm API của PlavSky và hàm xử lý outbox thông báo.

{{< static-image src="images/5-Workshop/5.2-components/07-lambda-functions.jpg" alt="Các hàm AWS Lambda" >}}

*Hình 5.2.7 – Các hàm AWS Lambda.*

### 08. Amazon S3

Danh sách có các bucket mang tên frontend PlavSky và một bucket do SAM quản lý. Chỉ từ danh sách chưa xác định được bucket đang phục vụ trang web.

{{< static-image src="images/5-Workshop/5.2-components/08-s3.jpg" alt="Amazon S3" >}}

*Hình 5.2.8 – Amazon S3.*

### 09. Amazon CloudFront

Danh sách hiển thị một distribution đang bật trong thiết kế hosting PlavSky.

{{< static-image src="images/5-Workshop/5.2-components/09-cloudfront.jpg" alt="Amazon CloudFront" >}}

*Hình 5.2.9 – Amazon CloudFront.*

### 10. Các bảng Amazon DynamoDB

Danh sách có bốn bảng đang hoạt động, gồm các bảng tài khoản và bản ghi với khóa PK và SK.

{{< static-image src="images/5-Workshop/5.2-components/10-dynamodb-tables.jpg" alt="Các bảng Amazon DynamoDB" >}}

*Hình 5.2.10 – Các bảng Amazon DynamoDB.*

### 11. Trang tổng quan Amazon DynamoDB

Tóm tắt theo vùng ghi nhận bốn bảng và 18 chỉ mục tại thời điểm chụp.

{{< static-image src="images/5-Workshop/5.2-components/11-dynamodb-dashboard.jpg" alt="Trang tổng quan Amazon DynamoDB" >}}

*Hình 5.2.11 – Trang tổng quan Amazon DynamoDB.*

### 12. Console AWS IAM

Ảnh hiển thị danh sách người dùng IAM. Thông tin định danh đã được che trong ảnh báo cáo.

{{< static-image src="images/5-Workshop/5.2-components/12-iam.jpg" alt="Console AWS IAM" >}}

*Hình 5.2.12 – Console AWS IAM.*

### 13. Amazon Cognito

User pool PlavSkyUsers hiển thị sáu bản ghi với các trạng thái xác nhận và tài khoản khác nhau. Thông tin cá nhân đã được che.

{{< static-image src="images/5-Workshop/5.2-components/13-cognito.jpg" alt="Amazon Cognito" >}}

*Hình 5.2.13 – Amazon Cognito.*

## Luồng nộp bài

1. Học sinh nhập câu trả lời trên giao diện.
2. Frontend gửi bài nộp qua API Gateway.
3. Lambda xử lý bài nộp và cập nhật bản ghi trong DynamoDB.
4. Giao diện hiển thị kết quả trả về. Giáo viên có thể mở danh sách bài nộp để xem xét.

Sơ đồ là kiến trúc tham chiếu. Cách phân phối frontend và luồng sự kiện cần đối chiếu với môi trường AWS được triển khai.

