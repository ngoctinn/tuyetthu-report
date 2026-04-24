---
title: "Hướng dẫn Workshop"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Workshop

Trang này là mục lục hướng dẫn cho chuỗi Workshop của Lexi. Mỗi mục con có một file guide riêng để người viết bám đúng phạm vi và không trộn lẫn các bước chuẩn bị, triển khai, kiểm thử và cleanup. Chuỗi này phản ánh đúng delivery thật của Lexi: setup, backend deployment, frontend integration, policy, cleanup và các bước xác nhận sau mỗi mốc.

## Quy tắc chung

- Mỗi mục phải phản ánh một bước delivery thật của Lexi, không phải một lab rời rạc.
- Mỗi mục phải có cả phần học AWS và phần áp dụng vào Lexi.
- Mỗi mục phải nêu rõ đầu ra, vấn đề phát sinh và cách xác nhận lại.
- Mỗi mục phải nêu đúng tài nguyên hoặc luồng liên quan của Lexi như REST API, WebSocket của speaking session, Cognito, DynamoDB single-table, S3 hoặc luồng public/auth/protected app shell.
- Không viết chung chung kiểu mô tả lý thuyết hoặc checklist kỹ thuật khô cứng.
- Ảnh minh họa phải đặt ngay sau bước hoặc kết quả cần xác nhận, nhất là ở các đoạn test, lỗi phát sinh, và trạng thái cuối.

## Các file guide con

- [4.1 Workshop overview](4.1-Workshop-overview/_index.vi.md)
- [4.2 Prerequisite](4.2-Prerequisite/_index.vi.md)
- [4.3 Backend deployment](4.3-Backend-deployment/_index.vi.md)
- [4.4 Frontend integration](4.4-Frontend-integration/_index.vi.md)
- [4.5 Policy](4.5-Policy/_index.vi.md)
- [4.6 Cleanup](4.6-Cleanup/_index.vi.md)

## Nhánh phụ về mạng và kết nối

- [4.7-S3-vpc](4.7-S3-vpc/_index.vi.md): guide cho nhánh S3 qua VPC gateway endpoint.
- [4.8-S3-onprem](4.8-S3-onprem/_index.vi.md): guide cho nhánh mô phỏng on-prem/private connectivity.

## Cách dùng bộ guide này

- Mở đúng file tương ứng trước khi viết nội dung cuối.
- Dùng guide như checklist, không dùng để chép nguyên văn.
- Giữ nhịp tiến triển từ setup -> backend deployment -> frontend integration -> policy -> cleanup.
- Khi nêu output, ưu tiên các giá trị thật của Lexi như `ApiUrl`, `WebSocketUrl`, `UserPoolId` và `UserPoolClientId`.
- Mỗi bước phải ghi rõ checkpoint cần kiểm chứng, ảnh hoặc log cần chèn, trạng thái cuối của bước đó, và nếu chưa có bằng chứng thì chưa được xem là hoàn tất.
- Nếu một bước chưa có checkpoint, ảnh, log hoặc output xác nhận thì chưa được xem là hoàn tất.
- Mỗi mục con phải đọc như một mốc delivery đã kiểm chứng xong, không phải mô tả ý tưởng hay ghi chú học tập.