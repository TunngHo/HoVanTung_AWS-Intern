---
title: "Blog 1"
date: 2026-12-22
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# XÂY DỰNG WEB APPLICATION SERVERLESS VỚI AWS

Trong quá trình phát triển các ứng dụng Web hiện đại, việc xây dựng một hệ thống hoàn chỉnh không chỉ dừng lại ở thiết kế giao diện người dùng hay phát triển các API để xử lý dữ liệu. Một ứng dụng thực tế còn cần giải quyết nhiều vấn đề quan trọng như lưu trữ nội dung, phân phối dữ liệu, xác thực người dùng, bảo mật và khả năng mở rộng hệ thống.

Trước đây, những yêu cầu này thường được giải quyết bằng cách triển khai ứng dụng trên các máy chủ riêng biệt. Tuy nhiên, cùng với sự phát triển của Cloud Computing, các nhà phát triển hiện nay có thể tận dụng những dịch vụ được quản lý sẵn để xây dựng hệ thống mà không cần trực tiếp vận hành các máy chủ truyền thống.

Trong bài viết này, chúng ta sẽ tìm hiểu cách kết hợp **Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon Cognito và AWS IAM** để xây dựng kiến trúc Web Application theo mô hình Serverless trên AWS.

## 1. Tại sao nên lựa chọn kiến trúc Serverless?

Một trong những thách thức lớn trong quá trình phát triển Backend là duy trì môi trường thực thi, quản lý máy chủ và đảm bảo hệ thống có khả năng xử lý khi lượng truy cập ngày càng tăng.

Ví dụ, khi một ứng dụng có nhiều người dùng truy cập đồng thời, hệ thống cần có khả năng tiếp nhận yêu cầu, xử lý dữ liệu và trả về kết quả mà không làm ảnh hưởng đến trải nghiệm của người dùng.

Với kiến trúc truyền thống, nhà phát triển thường phải đảm nhiệm nhiều công việc như:

- Cấu hình và quản lý máy chủ.
- Cài đặt và duy trì môi trường thực thi ứng dụng.
- Quản lý kết nối cơ sở dữ liệu.
- Mở rộng tài nguyên khi lượng truy cập tăng.
- Bảo trì và cập nhật hệ thống.

AWS Serverless mang đến một phương pháp tiếp cận khác.

Thay vì trực tiếp quản lý toàn bộ hạ tầng máy chủ, nhà phát triển có thể tận dụng các dịch vụ như AWS Lambda, Amazon API Gateway và Amazon DynamoDB để xây dựng Backend.

Phương pháp này giúp giảm bớt khối lượng công việc liên quan đến vận hành hạ tầng, từ đó tập trung nhiều hơn vào việc phát triển logic nghiệp vụ và các chức năng của ứng dụng.

Tuy nhiên, Serverless không đồng nghĩa với việc hoàn toàn không cần quản lý hạ tầng. Nhà phát triển vẫn phải chịu trách nhiệm thiết kế kiến trúc, cấu hình tài nguyên, phân quyền truy cập và giám sát hoạt động của hệ thống.

## 2. Thiết kế kiến trúc tổng thể

Một Web Application theo mô hình Serverless có thể được xây dựng bằng cách kết hợp nhiều dịch vụ AWS, trong đó mỗi dịch vụ đảm nhiệm một nhóm chức năng cụ thể.

Kiến trúc này có thể được chia thành ba nhóm chính:

- **Frontend & Content Delivery:** Amazon S3 và Amazon CloudFront.
- **Backend & Data Processing:** Amazon API Gateway, AWS Lambda và Amazon DynamoDB.
- **Security & Authentication:** Amazon Cognito và AWS IAM.

Mỗi dịch vụ đảm nhiệm một vai trò riêng biệt nhưng có khả năng phối hợp với các thành phần khác để tạo thành một hệ thống ứng dụng hoàn chỉnh.

## 3. Các thành phần chính trong kiến trúc AWS

### 3.1. Amazon S3 và Amazon CloudFront – Lưu trữ và phân phối nội dung

**Amazon S3 – Simple Storage Service**

Amazon S3 là dịch vụ lưu trữ đối tượng (Object Storage) của AWS, cho phép lưu trữ và quản lý dữ liệu với khả năng mở rộng linh hoạt.

Trong kiến trúc Web Application, S3 thường được sử dụng để lưu trữ các tài nguyên Frontend như HTML, CSS, JavaScript, hình ảnh và những tệp tĩnh khác.

Thay vì phải duy trì một Web Server riêng để phục vụ các tài nguyên này, nhà phát triển có thể sử dụng S3 làm nơi lưu trữ nội dung và kết hợp với CloudFront để phân phối đến người dùng.

**Amazon CloudFront – Content Delivery Network**

CloudFront là dịch vụ Content Delivery Network (CDN), cho phép phân phối nội dung thông qua mạng lưới Edge Locations trên toàn cầu.

Khi người dùng truy cập website, CloudFront có thể phân phối nội dung từ những vị trí gần người dùng hơn thông qua cơ chế Caching.

Một số lợi ích chính bao gồm:

- Giảm độ trễ khi tải nội dung.
- Giảm số lượng yêu cầu trực tiếp đến Origin.
- Hỗ trợ HTTPS nhằm bảo vệ dữ liệu truyền tải.
- Cải thiện hiệu suất truy cập tại nhiều khu vực địa lý khác nhau.

Ngoài ra, CloudFront hỗ trợ Origin Access Control (OAC), cho phép CloudFront truy cập S3 Bucket riêng tư mà không cần công khai toàn bộ dữ liệu được lưu trữ.

Sự kết hợp giữa S3 và CloudFront giúp xây dựng một lớp lưu trữ và phân phối Frontend đơn giản, hiệu quả và có khả năng mở rộng.

### 3.2. Amazon API Gateway và AWS Lambda – Xây dựng Backend Serverless

**Amazon API Gateway**

API Gateway đóng vai trò là cổng tiếp nhận và định tuyến các HTTP Request từ Client đến Backend.

Khi người dùng thực hiện một thao tác trên ứng dụng, chẳng hạn như lấy danh sách dữ liệu hoặc cập nhật thông tin, yêu cầu sẽ được gửi đến API Gateway.

Dịch vụ này cung cấp nhiều khả năng như:

- Quản lý HTTP API và REST API.
- Định tuyến yêu cầu đến các Backend Function phù hợp.
- Tích hợp cơ chế xác thực và kiểm soát truy cập.
- Quản lý các API Endpoint.

**AWS Lambda**

Lambda là dịch vụ Serverless Compute cho phép thực thi mã nguồn mà không cần trực tiếp quản lý máy chủ.

Sau khi API Gateway tiếp nhận yêu cầu, Lambda sẽ thực thi chức năng xử lý tương ứng.

Một số nhiệm vụ phổ biến của Lambda bao gồm:

- Kiểm tra và xác thực dữ liệu đầu vào.
- Thực thi logic nghiệp vụ.
- Truy vấn hoặc cập nhật dữ liệu trong Database.
- Xử lý kết quả và trả Response về Client.

Một đặc điểm đáng chú ý của Lambda là các Function được kích hoạt khi có sự kiện hoặc yêu cầu phù hợp, thay vì phải duy trì một Backend Server hoạt động liên tục.

Điều này giúp giảm nhu cầu duy trì một môi trường thực thi luôn hoạt động.

Bên cạnh đó, việc chia Backend thành nhiều Lambda Function độc lập giúp hệ thống dễ bảo trì, quản lý và mở rộng từng chức năng riêng biệt.

### 3.3. Amazon DynamoDB – Quản lý và lưu trữ dữ liệu

**Amazon DynamoDB**

DynamoDB là dịch vụ cơ sở dữ liệu NoSQL được AWS quản lý hoàn toàn (Fully Managed NoSQL Database), hỗ trợ lưu trữ và truy xuất dữ liệu với hiệu năng cao và khả năng mở rộng linh hoạt.

Trong kiến trúc Serverless, DynamoDB thường được sử dụng làm Database chính để lưu trữ dữ liệu của ứng dụng.

Một số đặc điểm nổi bật bao gồm:

- Hỗ trợ mô hình dữ liệu Key-Value và Document.
- Không cần trực tiếp quản lý Database Server.
- Có khả năng mở rộng theo nhu cầu sử dụng.
- Tích hợp với AWS Lambda.
- Hỗ trợ nhiều cơ chế quản lý dung lượng đọc và ghi.

Một yếu tố quan trọng khi thiết kế DynamoDB là xác định Partition Key và Sort Key dựa trên các mẫu truy vấn dữ liệu (Access Patterns) của ứng dụng.

Ví dụ, nếu ứng dụng cần quản lý dữ liệu theo từng người dùng, có thể sử dụng `userId` làm Partition Key và `createdAt` làm Sort Key.

Việc thiết kế cấu trúc khóa hợp lý giúp tối ưu khả năng truy xuất dữ liệu, đồng thời hạn chế những thao tác truy vấn không hiệu quả.

### 3.4. Amazon Cognito – Xác thực và quản lý danh tính

**Amazon Cognito**

Cognito là dịch vụ cung cấp các chức năng quản lý danh tính và xác thực người dùng cho ứng dụng.

Đối với một ứng dụng có nhiều người dùng, việc xác minh danh tính là yêu cầu quan trọng nhằm bảo vệ những chức năng và dữ liệu không được phép truy cập công khai.

Amazon Cognito hỗ trợ:

- Đăng ký và đăng nhập tài khoản.
- Quản lý thông tin người dùng.
- Cấp phát Token xác thực.
- Tích hợp nhiều cơ chế đăng nhập.
- Hỗ trợ xác thực dựa trên JWT.

Thông thường, Cognito User Pools được sử dụng để quản lý tài khoản người dùng của ứng dụng.

Sau khi đăng nhập thành công, người dùng sẽ nhận được Token xác thực và sử dụng Token này trong những yêu cầu gửi đến các API cần xác thực.

API Gateway có thể kiểm tra Token thông qua Cognito Authorizer hoặc JWT Authorizer phù hợp trước khi chuyển tiếp yêu cầu đến Backend.

### 3.5. AWS IAM – Quản lý quyền truy cập tài nguyên

**AWS Identity and Access Management (IAM)**

IAM là dịch vụ của AWS giúp quản lý danh tính và quyền truy cập đối với các tài nguyên trong hệ sinh thái AWS.

Trong một kiến trúc có nhiều dịch vụ kết nối với nhau, việc kiểm soát quyền truy cập là yếu tố quan trọng để đảm bảo an toàn cho hệ thống.

Ví dụ:

- Lambda cần được cấp quyền đọc và ghi dữ liệu trong DynamoDB.
- CloudFront cần được cấp quyền truy cập S3 Origin thông qua OAC.
- Các thành phần triển khai cần có quyền phù hợp để tạo và quản lý những tài nguyên AWS tương ứng.

Một trong những nguyên tắc quan trọng khi sử dụng IAM là **Least Privilege (Đặc quyền tối thiểu)**.

Theo nguyên tắc này, mỗi thành phần chỉ nên được cấp những quyền thực sự cần thiết để hoàn thành nhiệm vụ được giao, tránh cấp quyền truy cập vượt quá phạm vi cần thiết.

Cần lưu ý rằng Cognito và IAM đảm nhiệm hai mục đích khác nhau: Cognito quản lý danh tính người dùng của ứng dụng, trong khi IAM kiểm soát quyền truy cập vào các tài nguyên AWS.

## 4. Luồng hoạt động của hệ thống

Sau khi tìm hiểu vai trò của từng dịch vụ, chúng ta có thể hình dung cách toàn bộ kiến trúc phối hợp với nhau trong quá trình người dùng truy cập và sử dụng ứng dụng.

**Bước 1: Người dùng truy cập Frontend**

Người dùng truy cập website thông qua Amazon CloudFront.

CloudFront phân phối các tài nguyên Frontend được lưu trữ trong Amazon S3 đến trình duyệt của người dùng.

**Bước 2: Xác thực danh tính người dùng**

Khi người dùng thực hiện đăng nhập, Amazon Cognito tiến hành xác thực thông tin tài khoản và cấp Token nếu quá trình xác thực thành công.

**Bước 3: Gửi HTTP Request**

Frontend gửi yêu cầu đến Amazon API Gateway. Đối với những API yêu cầu đăng nhập, Request sẽ đính kèm Token xác thực tương ứng.

**Bước 4: Kiểm tra và xử lý yêu cầu**

API Gateway kiểm tra Token thông qua Authorizer phù hợp. Nếu yêu cầu hợp lệ, API Gateway chuyển tiếp Request đến AWS Lambda để thực hiện xử lý.

**Bước 5: Truy xuất dữ liệu**

Lambda thực thi logic nghiệp vụ và sử dụng IAM Execution Role để truy cập DynamoDB với những quyền đã được cấp.

**Bước 6: Trả kết quả về Client**

Sau khi xử lý hoàn tất, Lambda trả kết quả về API Gateway. API Gateway tiếp tục gửi Response đến Frontend để hiển thị kết quả cho người dùng.

Thông qua quy trình này, các dịch vụ AWS có thể phối hợp để xử lý một yêu cầu hoàn chỉnh mà không cần duy trì một Backend Server truyền thống hoạt động liên tục.

## 5. Bảo mật và tối ưu kiến trúc

Bên cạnh khả năng triển khai và mở rộng, bảo mật là một trong những yếu tố quan trọng cần được xem xét ngay từ giai đoạn thiết kế kiến trúc.

Một số phương pháp bảo mật cần chú ý bao gồm:

- **S3 Security:** Hạn chế quyền truy cập công khai không cần thiết. Sử dụng CloudFront OAC để bảo vệ S3 Origin.
- **API Authentication:** Sử dụng Cognito và Authorizer để xác thực các yêu cầu truy cập những API được bảo vệ.
- **IAM Least Privilege:** Chỉ cấp những quyền cần thiết cho từng Lambda Function và các thành phần trong hệ thống.
- **HTTPS:** Sử dụng HTTPS để mã hóa dữ liệu trong quá trình truyền tải giữa Client và hệ thống.
- **Data Protection:** Thiết lập quyền truy cập phù hợp và tận dụng các cơ chế mã hóa dữ liệu được AWS hỗ trợ.

Ngoài ra, khi triển khai trong môi trường thực tế, nhà phát triển cần quan tâm đến nhiều yếu tố cấu hình khác như Lambda Timeout, Concurrency, DynamoDB Capacity, API Throttling và CloudFront Cache Policy.

Những cấu hình này ảnh hưởng trực tiếp đến hiệu năng, độ ổn định và chi phí vận hành của hệ thống.

## 6. Ưu điểm và hạn chế của kiến trúc Serverless

Mặc dù mang lại nhiều lợi ích trong quá trình phát triển và triển khai ứng dụng, kiến trúc Serverless vẫn tồn tại một số hạn chế cần được cân nhắc.

**Ưu điểm:**

- Giảm khối lượng công việc quản lý máy chủ.
- Có khả năng mở rộng linh hoạt theo nhu cầu sử dụng.
- Tích hợp tốt với hệ sinh thái dịch vụ AWS.
- Nhiều dịch vụ hỗ trợ mô hình tính phí theo mức độ sử dụng.
- Dễ dàng phân chia Backend thành các chức năng độc lập.

**Hạn chế:**

- Có thể phát sinh Cold Start trong một số trường hợp.
- Tồn tại các giới hạn về thời gian thực thi và hạn mức dịch vụ.
- Phụ thuộc vào hệ sinh thái AWS.
- Chi phí có thể khó dự đoán nếu kiến trúc không được thiết kế hợp lý.
- Đòi hỏi quá trình thiết kế, cấu hình và giám sát nhiều thành phần khác nhau.

Serverless không phải là giải pháp tối ưu cho mọi loại ứng dụng. Việc lựa chọn kiến trúc phù hợp cần dựa trên đặc điểm nghiệp vụ, yêu cầu hiệu năng, ngân sách và khả năng vận hành của hệ thống.

## Kết luận

Kiến trúc Serverless trên AWS mang đến một phương pháp tiếp cận linh hoạt trong việc xây dựng và triển khai các ứng dụng Web hiện đại.

Thông qua sự kết hợp giữa Amazon S3, CloudFront, API Gateway, Lambda và DynamoDB, nhà phát triển có thể xây dựng một hệ thống có khả năng lưu trữ, phân phối nội dung, xử lý logic nghiệp vụ và quản lý dữ liệu mà không cần trực tiếp vận hành các máy chủ truyền thống.

Bên cạnh đó, Amazon Cognito và AWS IAM cung cấp những cơ chế cần thiết để quản lý danh tính người dùng và kiểm soát quyền truy cập tài nguyên, góp phần xây dựng một kiến trúc an toàn hơn.

Tuy nhiên, giá trị của Serverless không chỉ nằm ở việc giảm bớt công việc quản lý hạ tầng. Quan trọng hơn, mô hình này thay đổi cách tiếp cận trong quá trình phát triển phần mềm: chuyển trọng tâm từ việc quản lý máy chủ sang thiết kế hệ thống, xây dựng logic nghiệp vụ và cải thiện trải nghiệm người dùng.

Bởi vì xây dựng một ứng dụng trên Cloud không đơn thuần là đưa mã nguồn lên AWS, mà còn là khả năng hiểu và kết hợp các dịch vụ để tạo ra một hệ thống hoàn chỉnh, an toàn, có khả năng mở rộng và phát triển lâu dài.