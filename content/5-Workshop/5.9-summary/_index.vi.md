---
title: "Kiểm thử và tổng kết"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

# 5.9. Kiểm thử và tổng kết

Mục này tổng hợp cách kiểm tra luồng PlavSky đã trình bày trong workshop. Bắt đầu bằng kiểm thử chức năng trên bản demo, sau đó đối chiếu luồng AWS khi có môi trường triển khai.

## Kiểm thử chức năng

| Bước | Thao tác | Kết quả mong đợi |
|---|---|---|
| 1 | Student mở bài học và hoàn thành quiz. | Kết quả quiz và tiến độ được hiển thị. |
| 2 | Teacher tạo lớp và xuất bản bài tập. | Bài tập xuất hiện với lớp được chọn. |
| 3 | Student trong lớp nộp bài. | Bài nộp được ghi nhận. |
| 4 | Teacher xem và chấm bài. | Kết quả chấm được cập nhật. |
| 5 | Parent đã kết nối mở trang tiến độ. | Thông tin học sinh được hiển thị. |

## Chạy kiểm thử cục bộ

Mở terminal tại thư mục PlavSky chứa `package.json`. Sau khi cài thư viện, có thể chạy các bài kiểm thử chức năng tiêu biểu.

```powershell
npx vitest run tests/unit/student-learning-workflow.test.js tests/unit/grading-progress.test.js
npm run test:e2e -- tests/student-flows.spec.ts
```

Vitest kiểm tra các luồng học tập và tiến độ ở mức đơn vị. Playwright kiểm tra luồng người dùng trong trình duyệt. Ghi lại kết quả thực tế và các lỗi nếu có.

## Đối chiếu kiến trúc AWS

Trong môi trường AWS đã triển khai, chọn một bài nộp thử nghiệm và đối chiếu các thành phần đã học.

- React gửi yêu cầu đến API Gateway và Lambda xử lý nghiệp vụ.
- DynamoDB lưu bản ghi liên quan đến bài nộp.
- Cognito phục vụ trải nghiệm đăng nhập.
- S3 và CloudFront phân phối frontend theo phương án hosting.
- SQS và EventBridge hỗ trợ luồng thông báo theo thiết kế.
- AWS SAM mô tả hạ tầng trong `backend/template.yaml`.

Các kiểm thử cục bộ chưa xác nhận những dịch vụ AWS đang hoạt động trên môi trường thực tế.

## Tổng kết

Workshop đã trình bày giao diện React, backend serverless, lưu trữ, tài khoản, hosting, thông báo và vai trò của AWS SAM. Khi hoàn thành báo cáo, đính kèm kết quả kiểm thử đã chạy và ghi rõ môi trường sử dụng.
