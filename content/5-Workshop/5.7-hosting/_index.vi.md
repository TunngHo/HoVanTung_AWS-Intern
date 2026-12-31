---
title: "Frontend với S3 và CloudFront"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---



Theo kiến trúc hosting tham chiếu, Amazon S3 lưu các tệp frontend đã build và Amazon CloudFront phân phối nội dung đến trình duyệt. Đây là phương án triển khai cần đối chiếu với môi trường thực tế của PlavSky.

## Tạo bản build

1. Mở terminal tại thư mục PlavSky.
2. Chạy lệnh tạo bản build.

```powershell
npm run build
```

3. Xem thư mục `dist/` và các tệp đầu ra.
4. Có thể xem trước bản build cục bộ bằng `npm run preview`.

## Kiến trúc hosting tham chiếu

{{< static-image src="images/5-Workshop/5.3-frontend/alo.png" alt="Kiến trúc hosting PlavSky" >}}

*Hình 5.7.1. Kiến trúc hosting frontend dự kiến.*

## Luồng triển khai frontend

{{< static-image src="images/5-Workshop/5.7-hosting/developer.png" alt="Luồng triển khai của nhà phát triển" >}}

*Hình 5.7.2. Luồng triển khai frontend dự kiến.*

Nhà phát triển cập nhật mã nguồn trong Git. Theo phương án dự kiến, pipeline tạo bản build frontend, chuyển các tệp đầu ra đến S3 và cập nhật nội dung phân phối qua CloudFront. Sau đó, nhóm kiểm tra trang web đã tải bản mới. Tài liệu hiện chưa xác nhận pipeline này đã hoạt động trên AWS.

## Luồng yêu cầu từ trình duyệt

{{< static-image src="images/5-Workshop/5.7-hosting/browser.png" alt="Luồng yêu cầu trình duyệt" >}}

*Hình 5.7.3. Luồng phân phối nội dung đến trình duyệt.*

Khi trình duyệt mở trang PlavSky, DNS phân giải tên miền để trình duyệt kết nối đến CloudFront. Nếu nội dung còn trong cache tại edge, CloudFront trả nội dung đã lưu. Nếu chưa có, CloudFront lấy tệp từ S3 origin, lưu cache khi phù hợp và trả về trình duyệt. Route 53 trong hình là ví dụ dịch vụ DNS nếu dùng tên miền tương ứng.

Luồng này minh họa phân phối tệp frontend. Các yêu cầu dữ liệu của ứng dụng đi qua API như mô tả ở mục 5.4.

## Kết quả mong đợi

Bản build tạo ra các tệp HTML, JavaScript và CSS. Khi có môi trường hosting tương ứng, người dùng có thể mở địa chỉ web và truy cập các trang PlavSky.

