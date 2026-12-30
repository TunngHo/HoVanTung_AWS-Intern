---
title: "Blog 3"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# Cách Amazon S3 và Amazon CloudFront phối hợp để triển khai Static Website an toàn

## 1. Giới thiệu

Khi xây dựng một website, nhà phát triển không chỉ cần quan tâm đến giao diện frontend mà còn phải xem xét nhiều yếu tố khác như nơi lưu trữ các tệp website, cách người dùng truy cập, cách phân phối nội dung hiệu quả và cách bảo vệ website khỏi những truy cập trái phép.

Amazon Web Services (AWS) cung cấp nhiều dịch vụ điện toán đám mây giúp nhà phát triển giải quyết những yêu cầu này. Trong đó, hai dịch vụ quan trọng là Amazon Simple Storage Service (Amazon S3) và Amazon CloudFront.

Amazon S3 cung cấp khả năng lưu trữ dữ liệu dạng đối tượng (Object Storage), trong khi Amazon CloudFront đóng vai trò là Mạng phân phối nội dung (Content Delivery Network – CDN), giúp phân phối nội dung đến người dùng thông qua hệ thống các điểm phân phối trên toàn cầu.

Khi kết hợp hai dịch vụ này, nhà phát triển có thể xây dựng giải pháp lưu trữ website tĩnh an toàn, có khả năng mở rộng và hoạt động hiệu quả mà không cần quản lý các máy chủ web truyền thống.

Trong bài viết này, chúng ta sẽ tìm hiểu Amazon S3 và Amazon CloudFront là gì, cách hai dịch vụ giao tiếp với nhau và cách chúng phối hợp để triển khai một website tĩnh an toàn.

## 2. Amazon S3 là gì?

Amazon Simple Storage Service (Amazon S3) là dịch vụ lưu trữ dữ liệu dạng đối tượng do AWS cung cấp. Dịch vụ này cho phép người dùng lưu trữ và truy xuất nhiều loại dữ liệu khác nhau, bao gồm tài liệu, hình ảnh, video, tệp ứng dụng và tài nguyên website.

Trong lĩnh vực triển khai website, Amazon S3 có thể được sử dụng để lưu trữ các tệp tĩnh như:

- **HTML:** Xác định cấu trúc của website.
- **CSS:** Kiểm soát giao diện và bố cục website.
- **JavaScript:** Cung cấp các chức năng tương tác.
- **Hình ảnh và biểu tượng:** Hiển thị nội dung trực quan.
- **Các tài nguyên tĩnh khác:** Font chữ, video và tệp tải xuống.

Ví dụ, khi nhà phát triển xây dựng một ứng dụng frontend, quá trình build sẽ tạo ra các tệp cần thiết để triển khai lên một S3 Bucket.

S3 Bucket đóng vai trò như một vùng chứa để lưu trữ các đối tượng dữ liệu này. Nhà phát triển có thể tổ chức tệp, thiết lập quyền truy cập và quản lý tài nguyên website thông qua AWS Management Console, AWS CLI hoặc các công cụ AWS khác.

### Tại sao nên sử dụng Amazon S3?

- Cung cấp khả năng lưu trữ có thể mở rộng.
- Đảm bảo độ bền dữ liệu cao.
- Dễ dàng tích hợp với các dịch vụ AWS khác.
- Không cần duy trì máy chủ lưu trữ truyền thống.

Tuy nhiên, chỉ lưu trữ website trên S3 chưa tự động cung cấp đầy đủ các khả năng bảo mật và phân phối nội dung cần thiết cho một website thực tế. Đây là lúc Amazon CloudFront phát huy vai trò.

## 3. Amazon CloudFront là gì?

Amazon CloudFront là dịch vụ Mạng phân phối nội dung (Content Delivery Network – CDN) do AWS cung cấp.

CDN phân phối nội dung website thông qua mạng lưới các điểm phân phối được đặt tại nhiều vị trí địa lý khác nhau. Nhờ đó, người dùng có thể nhận nội dung từ một vị trí gần họ hơn.

CloudFront sử dụng mạng lưới Edge Locations trên toàn cầu để lưu bộ nhớ đệm (Cache) và phân phối nội dung, bao gồm HTML, hình ảnh, CSS, JavaScript và video.

### CloudFront hoạt động như thế nào?

CloudFront chủ yếu sử dụng cơ chế Caching để cải thiện tốc độ phân phối nội dung.

Có hai khái niệm quan trọng:

**1. Cache Hit**

Cache Hit xảy ra khi nội dung mà người dùng yêu cầu đã có sẵn và vẫn còn hiệu lực trong bộ nhớ đệm của CloudFront.

Thay vì phải truy xuất lại tệp từ S3 Bucket, CloudFront trả nội dung đã lưu trong Cache trực tiếp đến người dùng.

**2. Cache Miss**

Cache Miss xảy ra khi nội dung được yêu cầu chưa có trong Cache hoặc nội dung đã lưu không còn hiệu lực.

Trong trường hợp này, CloudFront sẽ lấy đối tượng được yêu cầu từ Origin đã cấu hình, chẳng hạn như Amazon S3 Bucket. Sau đó, CloudFront có thể lưu nội dung vào Cache để phục vụ các yêu cầu tiếp theo.

### Lợi ích của Amazon CloudFront

- Giảm độ trễ khi phân phối nội dung.
- Giảm số lượng request gửi trực tiếp đến Origin.
- Cải thiện hiệu suất website thông qua Caching.
- Hỗ trợ kết nối HTTPS với người dùng.
- Tích hợp với các dịch vụ bảo mật khác của AWS.

CloudFront giúp cải thiện hiệu suất website đồng thời giảm tải cho S3 Origin.

## 4. Amazon S3 và CloudFront phối hợp với nhau như thế nào?

Amazon S3 và CloudFront đảm nhận những nhiệm vụ khác nhau nhưng bổ trợ cho nhau.

Amazon S3 chịu trách nhiệm lưu trữ các tệp website, trong khi CloudFront chịu trách nhiệm phân phối những tệp này đến người dùng.

### Tổng quan kiến trúc

```text
          User / Web Browser
                  |
             HTTPS Request
                  |
                  v
           Amazon CloudFront
              (CDN / Cache)
                  |
              Cache Miss
                  |
                  v
         Origin Access Control
                 (OAC)
                  |
       Authenticated Request
                  |
                  v
             Amazon S3 Bucket
             (Website Files)
```

### Giải thích luồng hoạt động

**Bước 1: Người dùng truy cập website**

Người dùng nhập địa chỉ website vào trình duyệt web.

Yêu cầu được chuyển đến CloudFront Distribution được liên kết với website.

**Bước 2: CloudFront tiếp nhận yêu cầu**

CloudFront nhận request và kiểm tra xem nội dung được yêu cầu đã có sẵn trong Cache hay chưa.

**Bước 3: CloudFront kiểm tra Cache**

Có hai trường hợp có thể xảy ra:

- Nếu tệp được yêu cầu đã có trong Cache và vẫn còn hiệu lực, CloudFront trả trực tiếp nội dung cho người dùng (Cache Hit).
- Nếu tệp chưa có trong Cache, CloudFront sẽ lấy nội dung từ S3 Origin (Cache Miss).

**Bước 4: CloudFront truy xuất nội dung từ S3**

Khi xảy ra Cache Miss, CloudFront gửi một yêu cầu đã được xác thực đến S3 Bucket thông qua Origin Access Control.

S3 kiểm tra quyền được thiết lập trong Bucket Policy trước khi cho phép truy cập vào đối tượng được yêu cầu.

**Bước 5: S3 trả về các tệp được yêu cầu**

Sau khi quyền truy cập được xác nhận, S3 trả các tệp website được yêu cầu về CloudFront.

**Bước 6: CloudFront phân phối nội dung**

CloudFront có thể lưu nội dung nhận được vào Cache và phân phối đến trình duyệt của người dùng.

Khi những người dùng tiếp theo yêu cầu cùng một nội dung từ Edge Location và đối tượng đã lưu vẫn còn hiệu lực, CloudFront có thể trả nội dung trực tiếp mà không cần truy xuất lại từ S3.

Quy trình này giúp giảm độ trễ và giảm số lượng request gửi đến Origin.

## 5. Tìm hiểu Origin Access Control (OAC)

Bảo mật là một trong những yếu tố quan trọng khi triển khai website trên nền tảng đám mây.

Nếu một S3 Bucket được cấu hình cho phép truy cập công khai không giới hạn, người dùng có thể truy cập trực tiếp các đối tượng thông qua đường dẫn S3.

Để tăng cường bảo mật, AWS cung cấp một tính năng có tên Origin Access Control (OAC) dành cho CloudFront.

OAC cho phép CloudFront gửi các yêu cầu đã được xác thực đến S3 Bucket Origin.

Thay vì cho phép người dùng truy cập trực tiếp S3 Bucket, nhà phát triển có thể cấu hình Bucket chỉ chấp nhận các yêu cầu từ CloudFront Distribution được chỉ định.

### OAC cải thiện bảo mật như thế nào?

- Giữ S3 Bucket ở trạng thái riêng tư (Private).
- Cho phép CloudFront Distribution truy cập các tệp website cần thiết.
- Hạn chế việc truy cập công khai trực tiếp đến S3 Origin.
- Hỗ trợ các yêu cầu được ký xác thực giữa CloudFront và S3.

Để thiết lập một kiến trúc bảo mật thông thường, nhà phát triển nên:

1. Giữ tính năng S3 Block Public Access ở trạng thái bật.
2. Cấu hình Origin Access Control cho CloudFront Distribution.
3. Cấu hình S3 Bucket Policy để cho phép CloudFront Service Principal đọc các đối tượng cần thiết.
4. Giới hạn quyền truy cập cho đúng CloudFront Distribution được chỉ định.
5. Cấu hình HTTPS cho kết nối từ người dùng.

Khi OAC được cấu hình ở chế độ luôn ký các request (Always Sign Requests), quá trình giao tiếp giữa CloudFront và S3 Bucket sẽ sử dụng HTTPS.

**Lưu ý kỹ thuật quan trọng:**

OAC được hỗ trợ khi sử dụng S3 Bucket Origin thông thường (S3 REST API endpoint). OAC không được hỗ trợ nếu S3 Origin được cấu hình dưới dạng S3 Static Website Endpoint.

Do đó, khi thiết kế một S3 Origin riêng tư được bảo vệ bằng OAC, nhà phát triển cần lựa chọn S3 Bucket Origin thông thường thay vì S3 Website Endpoint.

Đây là điểm khác biệt quan trọng khi lựa chọn kiến trúc hosting phù hợp.

## 6. Quy trình triển khai website (Website Deployment Process)

Sau khi hiểu cách S3 và CloudFront phối hợp, bước tiếp theo là tìm hiểu cách nhà phát triển triển khai website bằng kiến trúc này.

Một quy trình triển khai thông thường bao gồm các bước sau:

**Bước 1: Phát triển website**

Nhà phát triển xây dựng ứng dụng frontend bằng các công nghệ như HTML, CSS, JavaScript, React hoặc Vue.js.

**Bước 2: Build ứng dụng**

Ứng dụng được build thành các tệp dành cho môi trường production. Những tệp này chứa các tài nguyên cần thiết để website hiển thị và hoạt động.

**Bước 3: Upload tệp lên Amazon S3**

Nhà phát triển tải các tệp build lên S3 Bucket.

**Bước 4: Cấu hình Amazon CloudFront**

Một CloudFront Distribution được thiết lập với S3 Bucket làm Origin.

Origin Access Control được gắn vào Origin để kiểm soát quyền truy cập đến S3 Bucket.

**Bước 5: Truy cập website**

Người dùng truy cập website thông qua CloudFront Distribution bằng giao thức HTTPS.

**Bước 6: Cập nhật website**

Khi nhà phát triển phát hành phiên bản mới, các tệp đã cập nhật sẽ được tải lên S3.

Nếu CloudFront vẫn đang lưu phiên bản cũ trong Cache, nhà phát triển có thể cần thực hiện Cache Invalidation đối với các đối tượng liên quan hoặc sử dụng tên tệp có phiên bản mới để đảm bảo người dùng nhận được nội dung đã cập nhật.

Phương pháp triển khai này cho phép nhà phát triển cập nhật nội dung website mà không cần quản lý máy chủ web truyền thống.

## 7. Ưu điểm và hạn chế

### Ưu điểm

**1. Cải thiện hiệu suất**

CloudFront lưu nội dung website tại các Edge Locations, giúp người dùng nhận nội dung với độ trễ thấp hơn.

**2. Tăng cường bảo mật**

OAC cho phép nhà phát triển giữ S3 Bucket ở trạng thái riêng tư trong khi vẫn cung cấp quyền truy cập website thông qua CloudFront.

**3. Khả năng mở rộng**

S3 cung cấp khả năng lưu trữ đối tượng có thể mở rộng, trong khi CloudFront phân phối nội dung thông qua mạng lưới toàn cầu.

**4. Đơn giản hóa việc quản lý hạ tầng**

Nhà phát triển không cần duy trì máy chủ web truyền thống chỉ để phân phối các tệp tĩnh.

**5. Tích hợp với các dịch vụ AWS khác**

Cả hai dịch vụ đều có thể tích hợp với những dịch vụ AWS khác để hỗ trợ giám sát, bảo mật, tự động hóa và quy trình triển khai.

### Hạn chế

Mặc dù có nhiều ưu điểm, kiến trúc này vẫn tồn tại một số hạn chế:

- Chủ yếu được thiết kế để phục vụ nội dung website tĩnh.
- Bản thân kiến trúc không thực thi được mã ứng dụng phía máy chủ (Server-side Code).
- Các chức năng động cần xử lý backend sẽ cần thêm dịch vụ như AWS Lambda và Amazon API Gateway.
- Cần quản lý cấu hình Cache của CloudFront cẩn thận để tránh phân phối nội dung đã lỗi thời.
- AWS tính phí dựa trên dung lượng lưu trữ, số lượng request, dữ liệu truyền tải và các tài nguyên khác tùy theo dịch vụ và cấu hình sử dụng.

Đối với các ứng dụng cần xác thực người dùng, thao tác cơ sở dữ liệu hoặc xử lý theo thời gian thực, cần bổ sung các thành phần backend phù hợp.

## 8. Kết luận

Amazon S3 và Amazon CloudFront là hai dịch vụ AWS quan trọng có thể phối hợp để cung cấp một giải pháp hosting website tĩnh an toàn và hiệu quả.

S3 đảm nhận vai trò lưu trữ các tệp website, trong khi CloudFront phân phối những tệp này đến người dùng thông qua mạng lưới phân phối nội dung.

Bằng cách kết hợp Caching, HTTPS và Origin Access Control, nhà phát triển có thể cải thiện hiệu suất website đồng thời bảo vệ S3 Origin khỏi việc truy cập công khai trực tiếp.

Hiểu cách hai dịch vụ này giao tiếp với nhau là một bước quan trọng đối với các nhà phát triển muốn làm việc với kiến trúc AWS Cloud và quy trình triển khai website hiện đại.

Khi công nghệ điện toán đám mây ngày càng phát triển, việc biết cách kết hợp hiệu quả các dịch vụ AWS sẽ giúp nhà phát triển xây dựng những ứng dụng có khả năng mở rộng, bảo mật và đáng tin cậy hơn.

## Tài liệu tham khảo

1. AWS Documentation – Get Started with a Secure Static Website  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/getting-started-secure-static-website-cloudformation-template.html

2. AWS Documentation – Restrict Access to an Amazon S3 Origin  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html

3. AWS Documentation – Caching and Availability  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ConfiguringCaching.html

4. AWS Documentation – Require HTTPS for Communication with an S3 Origin  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-https-cloudfront-to-s3-origin.html

5. AWS Documentation – Add, Remove, or Replace Content in CloudFront  
   https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/AddRemoveReplaceObjects.html

   Blog Link:https://www.facebook.com/groups/660548818043427/user/100034406808567/
![alt text](943701885_1929499741540234_222610715575587650_n.jpg) ![alt text](943670173_1929499761540232_4663777435564576049_n.jpg) ![alt text](982030076_1929499791540229_8935264972523891037_n.jpg)