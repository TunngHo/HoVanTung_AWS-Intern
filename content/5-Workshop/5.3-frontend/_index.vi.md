---
title: "Frontend với React và Vite"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---



Frontend PlavSky là ứng dụng một trang sử dụng React, React Router và Vite. Các trang được tổ chức theo chức năng, gồm lộ trình học, thực hành, quiz, lớp học, bài tập và các khu vực theo vai trò.

## Cấu trúc chính

`src/pages/` chứa các trang chức năng. Ví dụ dưới đây là một giao diện trang của PlavSky.

{{< static-image src="images/5-Workshop/5.3-frontend/pagee.jpg" alt="Ví dụ trang PlavSky" >}}

`src/components/` chứa các thành phần giao diện có thể dùng lại, chẳng hạn thành phần giao diện trợ lý Mejin.

{{< static-image src="images/5-Workshop/5.3-frontend/compo.jpg" alt="Thành phần giao diện Mejin" >}}

`src/context/` quản lý trạng thái dùng chung.

{{< static-image src="images/5-Workshop/5.3-frontend/contextt.jpg" alt="Ví dụ trạng thái giao diện" >}}

`src/repositories/` và `src/services/` hỗ trợ trao đổi dữ liệu và API.

{{< static-image src="images/5-Workshop/5.3-frontend/apii.jpg" alt="Ví dụ lớp trao đổi dữ liệu" >}}

`src/App.jsx` khai báo các đường dẫn của ứng dụng.

{{< static-image src="images/5-Workshop/5.3-frontend/Apppp.jpg" alt="Các route trong App.jsx" >}}

## Thực hành chạy giao diện

1. Mở terminal tại thư mục PlavSky chứa `package.json`.
2. Cài thư viện và khởi động Vite.

```powershell
npm install
npm run dev
```

3. Mở địa chỉ Local do Vite hiển thị.
4. Trong chế độ demo, mở Learning Paths, Practice và Quizzes để quan sát các màn hình.

## Kết quả mong đợi

Giao diện hiển thị các trang tương ứng. Chế độ demo lưu dữ liệu trên trình duyệt. Khi dùng chế độ AWS, ứng dụng trao đổi dữ liệu với backend đã được triển khai.

