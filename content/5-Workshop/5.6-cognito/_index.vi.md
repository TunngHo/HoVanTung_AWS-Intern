---
title: "Tài khoản người dùng với Cognito"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---



Amazon Cognito cung cấp trải nghiệm đăng nhập trong chế độ AWS của PlavSky. Sau khi đăng nhập, ứng dụng tải hồ sơ người dùng để hiển thị không gian phù hợp với vai trò Student, Teacher, Parent hoặc Admin.

{{< static-image src="images/5-Workshop/5.6-cognito/cognitoo.png" alt="PlavSky user account flow" >}}

*Hình 5.6.1. Luồng trải nghiệm tài khoản PlavSky với Cognito.*

## Luồng trải nghiệm

1. Người dùng mở trang đăng nhập PlavSky.
2. Trong chế độ AWS, ứng dụng sử dụng Cognito cho quá trình đăng nhập.
3. Frontend tải hồ sơ từ backend.
4. Giao diện hiển thị các trang tương ứng với vai trò, chẳng hạn lộ trình học hoặc quản lý lớp.

## Thực hành quan sát

Trong môi trường thử nghiệm đã được cung cấp, đăng nhập bằng một tài khoản có sẵn. Ghi lại vai trò, trang tổng quan và các chức năng hiển thị. Nếu có tài khoản thử nghiệm khác, chuyển tài khoản để so sánh hai giao diện.

## Lưu ý

Bản demo có cơ chế tài khoản cục bộ riêng. Muốn quan sát luồng Cognito cần dùng môi trường AWS đã được cấu hình cho PlavSky.

