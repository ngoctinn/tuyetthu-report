---
title: "Workshop Lexi"
date: 2026-04-21
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}


# Xây dựng và tích hợp nền tảng Lexi

#### Tổng quan

Workshop này ghi lại chuỗi công việc đã dùng để ghép Lexi thành một hệ thống hoạt động được, từ backend, frontend, xác thực và phân quyền đến dọn dẹp và bàn giao. Mục tiêu không phải là trình bày một bài lab AWS chung chung mà là cho thấy mỗi bước đóng góp gì cho sản phẩm Lexi.

Workshop tập trung vào các phần chính của Lexi:
- `lexi-be` là backend AWS SAM cung cấp API và xác thực.
- `lexi-fe` là frontend Next.js hiển thị trải nghiệm người học.
- Amazon Cognito bảo vệ luồng đăng nhập và quyền truy cập.
- DynamoDB lưu dữ liệu hồ sơ người dùng.
- API Gateway và Lambda nối frontend với backend.

Trong workshop này, dự án được xem xét từ mức kiến trúc đến mức triển khai để phần mô tả trong báo cáo cuối cùng dễ hiểu và bám sát kết quả thật.

Workshop này đóng vai trò như một bản ghi triển khai cho Lexi, giúp người đọc thấy rõ hành trình từ setup, tích hợp đến bàn giao.

#### Nội dung

1. [Tổng quan workshop Lexi](5.1-Workshop-overview/)
2. [Chuẩn bị môi trường](5.2-Prerequisite/)
3. [Triển khai backend Lexi](5.3-Backend-deployment/)
4. [Tích hợp frontend Lexi](5.4-Frontend-integration/)
5. [Xác thực và phân quyền](5.5-Policy/)
6. [Dọn dẹp và bàn giao](5.6-Cleanup/)