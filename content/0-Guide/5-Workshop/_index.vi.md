---
title: "Hướng dẫn Workshop"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Workshop

Trang này là mục lục hướng dẫn cho chuỗi Workshop của Lexi. Mỗi mục con có một file guide riêng để người viết bám đúng phạm vi và không trộn lẫn các bước chuẩn bị, triển khai, kiểm thử và cleanup.

## Quy tắc chung

- Mỗi mục phải phản ánh một bước delivery thật của Lexi, không phải một lab rời rạc.
- Mỗi mục phải có cả phần học AWS và phần áp dụng vào Lexi.
- Mỗi mục phải nêu rõ đầu ra, vấn đề phát sinh và cách xác nhận lại.
- Không viết chung chung kiểu mô tả lý thuyết hoặc checklist kỹ thuật khô cứng.

## Các file guide con

- [5.1 Workshop overview](5.1-Workshop-overview/_index.vi.md)
- [5.2 Prerequisite](5.2-Prerequisite/_index.vi.md)
- [5.3 Backend deployment](5.3-Backend-deployment/_index.vi.md)
- [5.4 Frontend integration](5.4-Frontend-integration/_index.vi.md)
- [5.5 Policy](5.5-Policy/_index.vi.md)
- [5.6 Cleanup](5.6-Cleanup/_index.vi.md)

## Nhánh phụ về mạng và kết nối

- [5.3-S3-vpc](5.3-S3-vpc/_index.vi.md): guide cho nhánh S3 qua VPC gateway endpoint.
- [5.4-S3-onprem](5.4-S3-onprem/_index.vi.md): guide cho nhánh mô phỏng on-prem/private connectivity.

## Cách dùng bộ guide này

- Mở đúng file tương ứng trước khi viết nội dung cuối.
- Dùng guide như checklist, không dùng để chép nguyên văn.
- Giữ nhịp tiến triển từ setup -> backend deployment -> frontend integration -> policy -> cleanup.