---
title: "Guide Worklog Tuần 8"
date: 2026-04-22
weight: 8
draft: true
chapter: false
---

# Hướng dẫn Worklog Tuần 8

## Mục tiêu hướng dẫn
- Chốt deployment cuối, cleanup và bàn giao.
- Kết thúc worklog bằng trạng thái sẵn sàng nộp đã được xác nhận.

## AWS cần bám
- Deployment review, CloudWatch kiểm tra cuối, dọn tài nguyên tạm, kiểm tra IAM/cấu hình còn sót, xác nhận trạng thái cuối.
- Có thể nhắc rõ các output cuối như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, cũng như những artefact cần dọn như `.aws-sam` hoặc `.next` nếu đã tạo trong quá trình làm việc.

## Cần liên hệ với Lexi
- Chốt phiên bản cuối của backend, frontend và report.
- Nêu rõ hệ thống đã sẵn sàng nộp/bàn giao như thế nào.
- Nhắc rằng phần cuối cùng phải khớp giữa `lexi-be`, `lexi-fe` và `lexi-report`, không chỉ riêng backend hay frontend.

## Khung viết bắt buộc
- Mục tiêu tuần.
- Final verification.
- Cleanup.
- Handover readiness.
- Kết quả.
- Bài học.
- Định hướng sau kỳ thực tập.

## Gợi ý nội dung nên mô tả
- Kiểm tra lại build/deploy, dọn cấu hình thừa, rà lỗi link/tài liệu.
- Lưu ảnh chụp trạng thái cuối và ghi nhận đầu ra cuối cùng.
- Nếu có tài nguyên tạm trong DynamoDB hoặc S3, phải nói rõ đã xử lý như thế nào trước khi bàn giao.
- Xác nhận không còn tài nguyên hoặc cấu hình nào bị bỏ sót.

## Cách viết cho đúng chất kỹ thuật
- Không viết chung chung về “tổng kết”.
- Phải nêu rõ đã xác nhận gì, đã dọn gì, còn rủi ro nào nếu có.
- Tuần 8 là điểm đóng chuỗi học tập và triển khai, nên ngôn ngữ phải cho thấy sự hoàn tất.
- Phần kết quả phải chốt trạng thái bàn giao và cleanup, không chỉ tổng kết hoạt động.