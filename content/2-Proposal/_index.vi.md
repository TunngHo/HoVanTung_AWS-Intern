---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
# PlavSky – Nền tảng học lập trình và khoa học máy tính
## Giải pháp AWS Serverless cho học tập, đánh giá và theo dõi tiến độ


### 1. Tóm tắt điều hành

#### Tổng quan dự án

PlavSky là nền tảng học tập và đánh giá trực tuyến dành cho lập trình và khoa học máy tính. Dự án hướng đến môi trường tương tác với bài thực hành, quy trình đánh giá, theo dõi tiến độ và hỗ trợ học tập bằng AI.

Nền tảng có bốn không gian theo vai trò Student, Teacher, Parent và Admin. Mejin AI Tutor hỗ trợ học theo ngữ cảnh, với các biện pháp kiểm soát phía máy chủ.

Tại thời điểm đề xuất, dự án đã hoàn thành phần lớn việc triển khai và hoàn thiện kỹ thuật cục bộ. Giao diện, luồng theo vai trò, hợp đồng backend và mô tả hạ tầng AWS đã trải qua nhiều lượt kiểm tra tự động.

Việc triển khai và kiểm thử tích hợp trên AWS thực tế vẫn đang chờ cung cấp tài khoản phù hợp.

#### Mục đích đề xuất

Đề xuất ghi nhận hiện trạng kỹ thuật, các quyết định kiến trúc, bằng chứng kiểm thử và kế hoạch chuyển từ môi trường cục bộ sang AWS Staging.

Mục tiêu trước mắt là thiết lập môi trường đám mây thử nghiệm riêng để đánh giá tích hợp dịch vụ AWS, độ tin cậy và hoạt động vận hành trước khi cân nhắc phát hành rộng hơn.

#### Trạng thái tổng thể

Định nghĩa trạng thái

LOCAL VERIFIED – Đã triển khai và kiểm tra thành công trong môi trường phát triển cục bộ.

STAGING PENDING – Đã chuẩn bị phần triển khai và cấu hình, còn chờ kiểm chứng trên AWS thực tế.

| Thông tin tài liệu | Chi tiết |
| --- | --- |
| Tên dự án | PlavSky |
| Loại dự án | Nền tảng học lập trình và khoa học máy tính |
| Nhóm PPSE thực hiện | Hạ Nguyễn Quốc Trung / Hồ Văn Tùng / Nguyễn Bảo Minh |
| Kho mã nguồn | PlavSky-submain03 |
| Nhánh | main |
| Đối tượng đọc | Người hướng dẫn OJT / Giám sát kỹ thuật |
| Loại tài liệu | Đề xuất dự án kỹ thuật |
| Ngày tài liệu | 28 tháng 12 năm 2026 |
| Chế độ chạy mặc định | VITE_APP_DATA_MODE=demo |
| Trạng thái hiện tại | ĐÃ XÁC MINH CỤC BỘ |
| Trạng thái triển khai đám mây | CHỜ STAGING – Cung cấp tài khoản AWS |

| Hạng mục | Trạng thái |
| --- | --- |
| Frontend và bốn không gian vai trò | ĐÃ XÁC MINH CỤC BỘ |
| Tách bản build demo/AWS | ĐÃ XÁC MINH CỤC BỘ |
| Kiểm thử đơn vị và hợp đồng | ĐÃ XÁC MINH CỤC BỘ |
| Kiểm thử E2E Playwright | ĐÃ XÁC MINH CỤC BỘ |
| Mô tả hạ tầng AWS SAM | ĐÃ XÁC MINH CỤC BỘ |
| Mô tả hạ tầng S3 và CloudFront | ĐÃ XÁC MINH CỤC BỘ |
| Triển khai GSI và Outbox DynamoDB | ĐÃ XÁC MINH CỤC BỘ |
| Triển khai AWS thực tế | CHỜ STAGING |
| Xác minh Cognito trên môi trường thực tế | CHỜ STAGING |
| Tích hợp API Gateway và Lambda thực tế | CHỜ STAGING |
| Tích hợp DynamoDB và SQS thực tế | CHỜ STAGING |

#### Phạm vi hệ thống

#### Trạng thái triển khai

Bốn không gian theo vai trò đã được triển khai và kiểm thử cục bộ. Các luồng chính được tổ chức theo phạm vi sử dụng của từng vai trò.

Backend quản lý dữ liệu ứng dụng, thông báo bất đồng bộ và tích hợp Mejin.

Hạ tầng AWS được mô tả bằng template AWS SAM và đã qua bước kiểm tra, build hạ tầng cục bộ.

#### Phạm vi xác minh

Kiểm tra cục bộ và triển khai thành công trên đám mây là hai mốc riêng biệt.

| Mô-đun | Trách nhiệm chính |
| --- | --- |
| Không gian Student | Học tập, bài thực hành code, bài tập, theo dõi tiến độ |
| Không gian Teacher | Quản lý lớp, giao bài, đánh giá |
| Không gian Parent | Tiến độ học sinh và kết nối phụ huynh–giáo viên |
| Không gian Admin | Quản trị và điều hành nền tảng |
| Mejin AI Tutor | Hỗ trợ học tập bằng AI theo ngữ cảnh |
| Dịch vụ backend | Đăng nhập, API, logic nghiệp vụ, lưu trữ |
| Hạ tầng AWS | Hosting, xử lý serverless, lưu trữ, nhắn tin, giám sát |

| Nội dung | Cục bộ | AWS Staging |
| --- | --- | --- |
| Build frontend | Đã xác minh | Đang chờ |
| Kiểm tra/build SAM | Đã xác minh | Chờ triển khai |
| Thực thi Lambda | Đã kiểm tra hợp đồng/cú pháp cục bộ | Chờ thực thi thực tế |
| Đăng nhập Cognito | Đã chuẩn bị tích hợp | Đang chờ |
| Chỉ mục DynamoDB | Đã định nghĩa và kiểm thử cục bộ | Chờ trạng thái thực tế |
| SQS/DLQ | Đã định nghĩa và kiểm thử cục bộ | Đang chờ |
| CloudFront/S3 | Đã mô tả hạ tầng | Đang chờ |
| Giám sát CloudWatch | Đã chuẩn bị cấu hình | Chờ xác minh thực tế |

### 2. Tuyên bố vấn đề

#### Bối cảnh

Việc học lập trình cần thực hành tương tác, đánh giá và theo dõi tiến độ bên cạnh tài liệu lý thuyết. Giáo viên cần công cụ quản lý lớp và bài tập, còn phụ huynh cần theo dõi kết quả của học sinh đã kết nối.

PlavSky đáp ứng các nhu cầu này bằng nền tảng tích hợp luồng học tập, bài thực hành lập trình, đánh giá và trợ lý AI.

Về kỹ thuật, dự án sử dụng kiến trúc mô-đun và serverless để giảm phụ thuộc vào hạ tầng truyền thống, hỗ trợ mở rộng và đơn giản hóa vận hành.

#### Mục tiêu

#### Mục tiêu chức năng

Tạo môi trường học chuyên biệt cho lập trình và khoa học máy tính.

Cung cấp nội dung học lập trình và khoa học máy tính.

Hỗ trợ quản lý lớp học và bài tập.

Hỗ trợ đánh giá và theo dõi tiến độ học sinh.

Hỗ trợ trao đổi giữa phụ huynh và giáo viên.

Tích hợp trợ lý AI hỗ trợ học theo ngữ cảnh.

#### Mục tiêu kỹ thuật

Xây dựng frontend và backend serverless dễ bảo trì.

Cung cấp tài khoản và không gian làm việc theo vai trò.

Cải thiện tốc độ phản hồi và hiệu quả truy vấn dữ liệu.

Triển khai xử lý thông báo bất đồng bộ đáng tin cậy.

Tách cấu hình demo cục bộ và triển khai AWS.

Chuẩn bị quy trình triển khai AWS Staging có thể lặp lại.

#### Mục tiêu vận hành

Duy trì môi trường demo cục bộ độc lập.

Theo dõi chi phí sử dụng AWS.

Xây dựng tài liệu giám sát và khôi phục vận hành.

Chuẩn bị tài liệu mô tả và bàn giao kỹ thuật.

### 3. Kiến trúc giải pháp

![Kiến trúc giải pháp PlavSky](../images/2-Proposal/solutionarchitecture.png)

*Hình 3 – Luồng truy cập người dùng và triển khai của nhà phát triển (thiết kế tham chiếu).*

#### Tổng quan kiến trúc

PlavSky sử dụng kiến trúc serverless trên AWS, tách các thành phần theo trách nhiệm.

Các lớp chính gồm

Lớp giao diện frontend.

Tài khoản và không gian theo vai trò.

Lớp API và logic ứng dụng.

Lớp lưu trữ dữ liệu.

Lớp xử lý bất đồng bộ.

Lớp giám sát và quan sát vận hành.

#### Chế độ demo cục bộ

Môi trường: VITE_APP_DATA_MODE=demo

Thư mục build: dist/

Sử dụng kho dữ liệu và trạng thái nội bộ.

Không cần tài khoản AWS.

Dành cho phát triển, trình diễn và kiểm thử hồi quy.

#### Chế độ AWS

Lệnh build: npm run build:aws

Thư mục build: dist-aws/

Sử dụng cấu hình tích hợp AWS.

#### Hosting tĩnh trên AWS

Thiết kế dùng S3 lưu tệp frontend và CloudFront phân phối nội dung. Hosting thực tế vẫn chờ xác minh trên Staging.

Cấu hình Lambda

Runtime: nodejs22.x

Kiến trúc: arm64

| Dịch vụ AWS | Trách nhiệm kỹ thuật |
| --- | --- |
| API Gateway | Điểm tiếp nhận HTTP API và giới hạn lưu lượng |
| AWS Lambda | Logic nghiệp vụ ứng dụng |
| Amazon Cognito | Danh tính và đăng nhập người dùng |
| Amazon DynamoDB | Lưu bản ghi ứng dụng |
| Amazon SQS | Phân phối thông điệp bất đồng bộ |
| Amazon EventBridge | Kích hoạt luồng theo lịch |
| Amazon CloudWatch | Log, chỉ số và cảnh báo |
| Amazon S3 | Lưu frontend tĩnh |
| Amazon CloudFront | Phân phối nội dung |

#### Kiến trúc dữ liệu DynamoDB

Bảng chính

PlavSkyRecords

Ba chỉ mục phụ toàn cục đã được triển khai

#### Kiến trúc xử lý thông báo

PlavSky sử dụng mẫu outbox giao dịch.

Luồng xử lý

Khi xuất bản bài tập, hệ thống tạo bản ghi outbox trong cùng giao dịch.

EventBridge kích hoạt xử lý khi được bật.

SQS tiếp nhận thông điệp xử lý.

Lambda NotificationOutboxWorker xử lý thông điệp trong hàng đợi.

Thông điệp lỗi được thử lại với khoảng chờ tăng dần.

Thông điệp vượt quá năm lần nhận được chuyển đến hàng đợi lỗi DLQ.

Cảnh báo CloudWatch hỗ trợ theo dõi vận hành.

Theo đề xuất, lịch EventBridge vẫn chờ xác minh trên Staging.

#### Các quyết định kỹ thuật chính

#### Kiến trúc hai chế độ

Quyết định: giữ demo làm chế độ mặc định và tách quy trình build AWS.

Bản demo cục bộ hỗ trợ phát triển và kiểm thử hồi quy độc lập với AWS.

Lý do

Phát triển cục bộ không phụ thuộc AWS.

Hoạt động demo thông thường không phát sinh chi phí đám mây.

Duy trì khả năng kiểm thử hồi quy độc lập.

### 4. Triển khai kỹ thuật

#### Các cải tiến chính

Tải lịch sử nộp bài khi cần.

Loại bỏ yêu cầu trùng lặp đồng thời.

Lưu cache trong năm phút.

Làm mới cache sau khi chấm bài.

Chuẩn hóa trạng thái tải, rỗng, lỗi và thử lại.

Hỗ trợ tìm kiếm toàn cục bằng bàn phím.

Hỗ trợ tiếng Việt và tiếng Anh.

Cải thiện xử lý tương tác frontend.

#### Độ tin cậy và khả năng mở rộng backend

Ba GSI của DynamoDB hỗ trợ truy vấn quản trị.

Outbox thông báo theo giao dịch.

Cơ chế thử lại và giãn khoảng chờ.

Hàng đợi lỗi DLQ của SQS.

Phân trang có giới hạn ở trang tổng quan Parent.

Các cải tiến đã được kiểm thử cục bộ. Hiệu năng dưới tải thực tế còn cần xác minh trên Staging.

#### Kết quả kiểm thử tự động

Đề xuất ghi nhận một lượt kiểm thử hồi quy Playwright đã hoàn thành.

#### Đánh giá giao diện bốn vai trò

Đánh giá giao diện bao gồm các tiêu chí sau.

Máy tính và thiết bị di động.

Giao diện sáng và tối.

Hỗ trợ tiếng Việt và tiếng Anh.

Kết quả được báo cáo: 0 phát hiện.

#### Xác minh build

| Hạng mục kiểm thử | Kết quả | Phạm vi xác minh |
| --- | --- | --- |
| Kiểm thử đơn vị và hợp đồng | 173/173 PASS | 26 tệp kiểm thử |
| Playwright E2E | 203 PASS | 29 tệp spec |
| E2E bỏ qua có chủ đích | 122 SKIP | Tổng 325 ca kiểm thử |
| E2E thất bại | 0 FAIL | Không có kiểm thử thất bại |
| Đánh giá giao diện bốn vai trò | 0 phát hiện | Bốn không gian vai trò |
| Build demo | PASS | 141 mô-đun |
| Build AWS | PASS | 139 mô-đun |
| Kiểm tra SAM | PASS | sam validate --lint |
| Build SAM | PASS | 2 hàm Lambda |
| Cú pháp backend | PASS | 25 tệp JavaScript |

| Vai trò | Số route đã đánh giá |
| --- | --- |
| Student | 17 |
| Teacher | 9 |
| Parent | 8 |
| Admin | 11 |
| Tổng | 45 |

#### Mục tiêu triển khai

Giai đoạn tiếp theo hướng đến triển khai PlavSky trong môi trường AWS thử nghiệm riêng để kiểm tra tích hợp và đánh giá vận hành.

Môi trường này dành cho thử nghiệm và không sử dụng dữ liệu người dùng thật.

Đề xuất sử dụng phương án triển khai hai giai đoạn.

Staging chỉ được xác nhận sau khi các kiểm tra sau đạt yêu cầu.

Truy cập HTTPS qua CloudFront.

Liên kết trực tiếp đến các trang SPA hoạt động đúng.

Tải lại trình duyệt không gây lỗi 404 ngoài dự kiến.

Ba GSI của DynamoDB đạt trạng thái ACTIVE.

Thao tác đọc và ghi dữ liệu hoạt động như mong đợi.

Truy vấn quản trị sử dụng các chỉ mục dự kiến.

Xử lý outbox thông báo thành công.

Có thể quan sát log và cảnh báo CloudWatch.

Chế độ demo mặc định tiếp tục hoạt động.

Lệnh npm run build thành công.

Lệnh npm run build:aws thành công.

Kiểm thử đơn vị và hợp đồng đạt yêu cầu.

Kiểm thử hồi quy E2E bằng Playwright đạt yêu cầu.

Giao diện của bốn vai trò hoạt động nhất quán.

#### Nghiệm thu Staging

Đánh giá điều hướng frontend, phản hồi API, dữ liệu, thông báo và giám sát trong môi trường thử nghiệm đã triển khai. Lưu bằng chứng trước khi đánh dấu STAGING VERIFIED.

### 5. Tiến độ và các mốc

#### Các giai đoạn dự kiến

Ngày cụ thể sẽ được xác định sau khi có môi trường AWS.

| Giai đoạn | Hoạt động | Sản phẩm bàn giao |
| --- | --- | --- |
| 1 | Chuẩn bị AWS Staging | Môi trường Staging có thể truy cập |
| 2 | Triển khai hạ tầng SAM | Stack CloudFormation |
| 3 | Tích hợp frontend, Cognito và API | Ứng dụng đám mây hoạt động |
| 4 | Xác minh DynamoDB và thông báo | Bằng chứng kiểm thử dữ liệu và thông điệp |
| 5 | Kiểm thử hồi quy và đánh giá tổng thể | Báo cáo xác minh |
| 6 | Tài liệu và bàn giao | Hướng dẫn triển khai và vận hành |

#### Sản phẩm bàn giao

| Sản phẩm | Mô tả |
| --- | --- |
| Ứng dụng PlavSky | Nền tảng học tập bốn vai trò |
| Template AWS SAM | Mô tả hạ tầng |
| Dịch vụ backend | Logic ứng dụng serverless |
| Tích hợp Mejin | Backend cho AI Tutor và các biện pháp kiểm soát |
| Bộ kiểm thử tự động | Kiểm thử đơn vị, hợp đồng và E2E |
| Hướng dẫn triển khai | Hướng dẫn triển khai AWS Staging |
| Báo cáo xác minh | Bằng chứng kiểm thử cục bộ và Staging |
| Hướng dẫn khôi phục | Quy trình khôi phục và quay lại phiên bản trước |

### 6. Ước tính ngân sách

#### Dự toán chi phí

Bản xuất AWS Pricing Calculator ngày **30/12/2026** ước tính chi phí hạ tầng PlavSky ở mức **14,37 USD/tháng**, **0,00 USD chi phí ban đầu** và **172,44 USD trong 12 tháng**. Chi phí 12 tháng giả định mức sử dụng mỗi tháng không đổi.

Bản dự toán sử dụng khu vực Châu Á – Thái Bình Dương (Sydney), phù hợp với khu vực trong ảnh dự án.

[Tải bản xuất AWS Pricing Calculator](../images/2-Proposal/estimation.pdf)

#### Hình ảnh bản dự toán

![Bản dự toán AWS, trang 1](../images/2-Proposal/estimation-page-1.png)

*Hình 6.1 – Tổng quan chi phí và chi tiết dịch vụ AWS, trang 1.*

![Bản dự toán AWS, trang 2](../images/2-Proposal/estimation-page-2.png)

*Hình 6.2 – Chi tiết SQS, EventBridge và ghi chú của bản dự toán, trang 2.*

#### Chi phí hạ tầng

| Dịch vụ | Mô tả và giả định sử dụng trong dự toán | USD/tháng |
| --- | --- | ---: |
| Amazon S3 | Lưu tệp frontend và tài nguyên. Dự toán gồm 2 GB S3 Standard, 500 yêu cầu PUT/COPY/POST/LIST và 500 yêu cầu GET/khác. S3 Select quét và trả về mỗi loại 2 GB. Dữ liệu truyền vào và ra đều là 2 GB. | 0,24 |
| Amazon CloudWatch | Theo dõi log và lỗi của Lambda và API Gateway. Dự toán gồm 20 chỉ số, 1 GB log Standard, 70 sự kiện/span OpenTelemetry trên thiết bị di động hoặc span mỗi lượt truy cập, với tỷ lệ lấy mẫu 1. Các loại log và dữ liệu chuyển tiếp khác được liệt kê ở mức 0 GB. | 6,67 |
| Amazon API Gateway | Xử lý yêu cầu cho bài học lập trình, quiz và tiến độ học tập. Dự toán gồm 0,1 triệu yêu cầu HTTP API/tháng, kích thước trung bình 34 KB. Không chọn bộ nhớ đệm. | 0,13 |
| AWS Lambda | Xử lý bài nộp quiz, tính điểm và theo dõi tiến độ. Bản xuất ghi 100.000 lượt gọi buffered/tháng trên x86 với 512 MB lưu trữ tạm. PDF chưa hiển thị đầy đủ giả định về thời gian chạy và bộ nhớ. | 0,00 |
| Amazon DynamoDB | Lưu quiz, tài khoản, câu hỏi, kết quả và tiến độ. Dự toán dùng bảng Standard, bản ghi trung bình 1 KB và 3,5 GB lưu trữ. Bản xuất còn ghi 20.000 yêu cầu Streams GetRecords, 10 GB sao lưu theo yêu cầu, 5 GB lưu trữ khôi phục theo thời điểm, 10 GB khôi phục bảng, 2 GB xuất toàn bộ, 2 GB xuất tăng dần và 1 GB nhập dữ liệu. | 5,73 |
| Amazon CloudFront | Phân phối nội dung website học tập. Dự toán gồm 100.000 yêu cầu HTTPS, 10 GB truyền ra Internet và 1 GB truyền đến origin. | 1,38 |
| Amazon Cognito | Hỗ trợ đăng ký và đăng nhập. Dự toán ghi 100 người dùng hoạt động hằng tháng và 100 yêu cầu token. Các tính năng bảo mật nâng cao được tắt trong bản dự toán. | 0,22 |
| Amazon SQS | Xếp hàng thông điệp để xử lý thông báo bất đồng bộ. Bản xuất liệt kê hàng đợi Standard, chưa hiển thị số lượng yêu cầu. | 0,00 |
| Amazon EventBridge | Lên lịch kích hoạt định kỳ quá trình xử lý thông báo. Bản xuất ghi payload 1 KB, chưa hiển thị số lượt kích hoạt. | 0,00 |
| **Tổng** | **Chi phí ước tính hằng tháng** | **14,37** |

Số tiền trên được lấy theo PDF. Mức 0,00 USD có thể do làm tròn hoặc hạn mức áp dụng. PDF chưa hiển thị mọi tham số tính phí. Chi phí thực tế phụ thuộc mức sử dụng, khu vực, điều kiện giá và thuế. Dịch vụ AI, nhắn tin và các dịch vụ bổ sung chưa được tính nếu không được liệt kê riêng.

#### Cảnh báo ngân sách

Đề xuất liệt kê các ngưỡng cảnh báo ban đầu 5, 10 và 20 USD. Các ngưỡng này không giới hạn chi tiêu. Cần xem lại ngưỡng theo dự toán khu vực đã điều chỉnh và mức sử dụng thực tế.

### 7. Đánh giá rủi ro

| Rủi ro | Mức độ | Hướng xử lý dự kiến |
| --- | --- | --- |
| Chưa có tài khoản AWS | Cao | Duy trì demo cục bộ và đề nghị môi trường Staging được phê duyệt. |
| Chưa xác minh hiệu năng tải thực tế | Trung bình | Đánh giá tải có kiểm soát trên Staging. |
| Rủi ro chi phí dịch vụ AI | Trung bình | Theo dõi mức sử dụng và ngân sách. |
| Lỗi xử lý thông báo | Thấp | Theo dõi trạng thái xử lý và thông điệp lỗi. |
| Khác biệt cấu hình | Trung bình | Đối chiếu bản build và kết quả chức năng giữa các môi trường. |

#### Phương án dự phòng

Nếu Staging chưa sẵn sàng, tiếp tục dùng bản demo cục bộ. Tạm dừng bản phát hành lỗi và đánh giá khả năng khôi phục từ phiên bản đã xác nhận.

### 8. Kết quả mong đợi

#### Kết quả mong đợi

Sau giai đoạn AWS Staging dự kiến, PlavSky hướng đến các kết quả sau

Môi trường AWS Staging đã triển khai và có thể truy cập.

Hosting frontend qua S3 và CloudFront được xác minh.

Chức năng đăng nhập Cognito và quyền truy cập API được xác minh.

Tích hợp API Gateway và Lambda được xác minh.

Các chỉ mục và thao tác dữ liệu DynamoDB được xác minh.

Hoạt động của outbox, SQS và DLQ được xác minh.

Giám sát vận hành qua CloudWatch.

Có tài liệu triển khai, quản lý chi phí và khôi phục.

Nhóm đề nghị hỗ trợ đánh giá kiến trúc, cung cấp Staging, giám sát triển khai và đánh giá kỹ thuật cuối kỳ.

PlavSky đã hoàn thành phần lớn quá trình phát triển và kiểm tra kỹ thuật cục bộ. Dự án có bốn không gian theo vai trò, backend, tích hợp AI, xử lý thông báo bất đồng bộ và mô tả hạ tầng bằng SAM.

Kết quả 173/173 kiểm thử đơn vị, 203 lượt E2E đạt, 0 phát hiện khi đánh giá giao diện cùng kết quả build AWS và kiểm tra hạ tầng thành công là bằng chứng cho hiện trạng triển khai.

Tích hợp AWS thực tế vẫn đang chờ môi trường Staging riêng.

Bước tiếp theo là ưu tiên tích hợp dịch vụ AWS thực tế, xác minh và kiểm thử vận hành trước khi cân nhắc phát hành production.

Dự án đề nghị được đánh giá kỹ thuật và hỗ trợ cung cấp AWS Staging để tiếp tục giai đoạn xác minh.

