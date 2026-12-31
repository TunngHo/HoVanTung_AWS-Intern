---
title: "Backend với Lambda và API Gateway"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---



Trong kiến trúc AWS, API Gateway cung cấp HTTP API cho frontend. AWS Lambda chạy mã xử lý nghiệp vụ theo yêu cầu. Mã backend của PlavSky được tổ chức trong `backend/src/`, với điểm tiếp nhận tại `handler.js` và các nhóm nghiệp vụ trong `domains/`.

## Luồng xử lý

1. Frontend gọi API khi người dùng mở hoặc cập nhật dữ liệu.
2. API Gateway chuyển yêu cầu đến Lambda.
3. Lambda chuyển yêu cầu đến nhóm nghiệp vụ phù hợp, chẳng hạn lớp học hoặc bài tập.
4. Nghiệp vụ đọc hoặc ghi dữ liệu rồi trả kết quả cho frontend.

{{< static-image src="images/5-Workshop/5.4-backend/backendflow.png" alt="PlavSky Backend API Request Flow" >}}

*Hình 5.4.1. Luồng yêu cầu API backend của PlavSky.*

Sơ đồ minh họa cách PlavSky xử lý yêu cầu API trong chế độ AWS. Khi học sinh nộp bài, frontend React gửi yêu cầu HTTP đến Amazon API Gateway. API Gateway chuyển yêu cầu đến AWS Lambda để xử lý bài nộp và logic nghiệp vụ.

Lambda lưu dữ liệu bài nộp vào Amazon DynamoDB. Sau khi hoàn tất, backend trả phản hồi qua API Gateway về frontend. Giao diện hiển thị kết quả để học sinh xác nhận trạng thái nộp bài.

Kiến trúc serverless tách giao diện, xử lý yêu cầu và lưu trữ dữ liệu thành các thành phần riêng. PlavSky sử dụng các thành phần này cho việc tải bài học, quản lý lớp, nộp bài và hiển thị tiến độ.

## Ví dụ bài tập

Khi giáo viên xuất bản bài tập, backend xử lý thông tin lớp và câu hỏi. Khi học sinh nộp bài, backend ghi nhận bài nộp và xử lý phần có thể chấm tự động. Câu trả lời cần đánh giá thủ công được giáo viên xem xét sau.

## Đối chiếu

Mở `backend/src/domains/` và tìm nhóm chức năng bài tập. So sánh với `AssignmentPages.jsx` để nhận diện dữ liệu người dùng nhập và kết quả hiển thị.

`backend/src/domains/`

{{< static-image src="images/5-Workshop/5.3-frontend/domainn.jpg" alt="Thư mục nghiệp vụ backend" >}}

`AssignmentPages.jsx`

{{< static-image src="images/5-Workshop/5.3-frontend/AssigmentPages.jpg" alt="Giao diện Assignments" >}}

## Mô tả hạ tầng bằng AWS SAM

Dự án có template tại `backend/template.yaml`. AWS SAM giúp mô tả các thành phần serverless bằng mã hạ tầng và hỗ trợ quá trình build, triển khai. Khi đọc template, hãy đối chiếu các thành phần Lambda, API và dữ liệu với sơ đồ ở mục 5.2.

Trong workshop, mở template và thư mục `backend/src/` để phân biệt phần mô tả hạ tầng với mã xử lý nghiệp vụ. Kết quả mong đợi là nhận diện được nơi mô tả tài nguyên và nơi thực thi logic ứng dụng.

## Kết quả mong đợi

Người đọc xác định được phần giao diện, điểm tiếp nhận API và nhóm xử lý nghiệp vụ trong luồng bài tập.

