---
title: "Lưu trữ dữ liệu với DynamoDB"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---



Amazon DynamoDB lưu dữ liệu cho chế độ AWS của PlavSky. Theo tài liệu dự án, mô hình có các nhóm bản ghi tài khoản và nghiệp vụ, gồm lớp học, thành viên, câu hỏi, bài tập và bài nộp.

## Dữ liệu trong một luồng học tập

| Bản ghi | Nội dung khái quát |
|---|---|
| Tài khoản | Thông tin hiển thị và vai trò người dùng. |
| Lớp học | Thông tin lớp và giáo viên phụ trách. |
| Thành viên | Liên kết học sinh với lớp. |
| Bài tập | Nội dung, lớp nhận bài và câu hỏi. |
| Bài nộp | Câu trả lời, trạng thái và kết quả chấm. |

{{< static-image src="images/5-Workshop/5.5-dynamodb/learningflow.png" alt="PlavSky Learning Workflow" >}}

*Hình 5.5.1. Các bản ghi trong luồng học tập PlavSky.*

DynamoDB sử dụng khóa để xác định và truy xuất bản ghi. Mô hình dữ liệu cần phục vụ các truy vấn thường gặp như danh sách bài tập của lớp hoặc bài nộp của học sinh.

## Thực hành mô tả dữ liệu

1. Chọn một lớp học thử nghiệm và một bài tập của lớp.
2. Vẽ quan hệ giữa lớp, thành viên, bài tập và bài nộp.
3. Ghi lại dữ liệu cần đọc khi giáo viên mở danh sách bài nộp.
4. Đối chiếu với mô hình được mô tả trong tài liệu kỹ thuật PlavSky.

## Kết quả mong đợi

Sơ đồ dữ liệu thể hiện được học sinh thuộc lớp nào, bài tập dành cho lớp nào và bài nộp gắn với học sinh nào.

