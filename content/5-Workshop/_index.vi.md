---
title: "Workshop"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


# Xây dựng và tích hợp nền tảng Lexi

#### Tổng quan

Workshop này ghi lại phần thực hành khi xây dựng dự án Lexi trong kỳ thực tập. Mục tiêu là kết nối các thành phần backend và frontend, kiểm tra nền tảng serverless trên AWS và đảm bảo luồng ứng dụng hoạt động xuyên suốt từ đầu đến cuối.

Workshop tập trung vào các phần chính của Lexi:
- `lexi-be` là backend AWS SAM
- `lexi-fe` là frontend Next.js
- Amazon Cognito để xác thực người dùng
- DynamoDB để lưu dữ liệu hồ sơ
- API Gateway và Lambda để truy cập backend

Trong workshop này, dự án được xem xét từ mức kiến trúc đến mức triển khai để phần mô tả trong báo cáo cuối cùng dễ hiểu và có tính liên kết với project thật.

Workshop này được đưa vào báo cáo như một bài lab AWS hỗ trợ cho quá trình thực tập. Nó giúp củng cố các kiến thức về networking và bảo mật trên AWS, những kiến thức hữu ích khi làm việc với dự án Lexi.

#### Nội dung

1. [Tổng quan workshop](5.1-Workshop-overview/)
2. [Thiết lập dự án](5.2-Prerequiste/)
3. [Kiến trúc backend](5.3-S3-vpc/)
4. [Tích hợp frontend](5.4-S3-onprem/)
5. [Xác thực và truy cập dữ liệu](5.5-Policy/)
6. [Dọn dẹp và ghi chú báo cáo](5.6-Cleanup/)