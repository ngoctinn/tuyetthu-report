---
title: "Hướng dẫn Workshop 4.7-S3-vpc"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.7-S3-vpc - S3 qua VPC

## Mục tiêu hướng dẫn
- Hiểu cách truy cập S3 qua VPC bằng mô hình gateway endpoint.
- Nhìn workshop này như một bài học về mạng và kiểm soát đường đi của traffic.

## Các file guide con

- [4.7.1 Create gateway endpoint](4.7.1-create-gwe/_index.vi.md)
- [4.7.2 Test gateway endpoint](4.7.2-test-gwe/_index.vi.md)

## AWS cần bám
- VPC, route table, gateway endpoint, S3, IAM, CLI hoặc công cụ test access.

## Liên hệ với Lexi
- Nêu bài học này giúp người viết hiểu cách Lexi nên nghĩ về private access và deployment network.
- Đây là nhánh hỗ trợ tư duy kiến trúc, không phải luồng người dùng chính.
- Có thể liên hệ nó với cách Lexi giữ một số tài nguyên như bucket audio hoặc asset ở vùng truy cập được kiểm soát tốt hơn thay vì mở public không cần thiết.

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
- Nên chèn ảnh ngay sau sơ đồ network hoặc bước kiểm thử endpoint để thể hiện đường đi private access của S3.

## Cách viết cho đúng chất kỹ thuật
- Nhấn vào đường đi của request và cách endpoint thay đổi network path.
- Đừng viết như một cấu hình đơn lẻ; hãy cho thấy nó là một bài học về private access.
- Gắn với Lexi ở mức tư duy hạ tầng và bảo mật.
- Nên mô tả luôn đường đi của request để người đọc thấy vì sao gateway endpoint làm đổi network path.