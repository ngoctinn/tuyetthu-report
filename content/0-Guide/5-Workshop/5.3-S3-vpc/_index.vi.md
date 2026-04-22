---
title: "Hướng dẫn Workshop 5.3-S3-vpc"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Workshop 5.3-S3-vpc - S3 qua VPC

## Mục tiêu hướng dẫn
- Hiểu cách truy cập S3 qua VPC bằng mô hình gateway endpoint.
- Nhìn workshop này như một bài học về mạng và kiểm soát đường đi của traffic.

## Các file guide con

- [5.3.1 Create gateway endpoint](5.3.1-create-gwe/_index.vi.md)
- [5.3.2 Test gateway endpoint](5.3.2-test-gwe/_index.vi.md)

## AWS cần bám
- VPC, route table, gateway endpoint, S3, IAM, CLI hoặc công cụ test access.

## Liên hệ với Lexi
- Nêu bài học này giúp người viết hiểu cách Lexi nên nghĩ về private access và deployment network.
- Đây là nhánh hỗ trợ tư duy kiến trúc, không phải luồng người dùng chính.

## Khung viết bắt buộc
- Mục tiêu nhánh.
- Setup mạng.
- Tạo gateway endpoint.
- Test truy cập S3.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Chuẩn bị VPC và route table.
- Tạo gateway endpoint cho S3.
- Kiểm tra traffic/permission truy cập S3.

## Cách viết cho đúng chất kỹ thuật
- Nhấn vào đường đi của request và cách endpoint thay đổi network path.
- Đừng viết như một cấu hình đơn lẻ; hãy cho thấy nó là một bài học về private access.
- Gắn với Lexi ở mức tư duy hạ tầng và bảo mật.