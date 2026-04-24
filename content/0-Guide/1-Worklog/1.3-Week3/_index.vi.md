---
title: "Guide Worklog Tuần 3"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Worklog Tuần 3

## Mục tiêu hướng dẫn
- Hoàn tất bước chuyển sang hạ tầng và kiến trúc.
- Bắt đầu cho thấy sự tiến triển từ học cơ bản sang hiểu hệ thống có thể triển khai.

## AWS cần bám
- EC2, S3, VPC, subnet, security group, route table, internet gateway.
- Sơ đồ kiến trúc và các bài thực hành liên quan trong AWS Cloud Journey.

## Cần liên hệ với Lexi
- Giải thích hạ tầng này liên hệ thế nào đến nơi chạy backend/frontend và nơi lưu dữ liệu của Lexi.
- Phải cho thấy Lexi đã có cách tổ chức tài nguyên rõ hơn, thay vì chỉ dừng ở mức mô hình thử nghiệm.
- Có thể vẽ hoặc mô tả lại `lexi-be` như một cụm serverless gồm API Gateway, Lambda, Cognito, DynamoDB và S3, còn `lexi-fe` là Next.js App Router tách riêng khỏi hạ tầng backend.

## Khung viết bắt buộc
- Mục tiêu tuần.
- AWS theory.
- Lab thực hành.
- Áp dụng cho kiến trúc Lexi.
- Kết quả.
- Khó khăn.
- Định hướng tuần tiếp theo.

## Gợi ý nội dung nên mô tả
- Dựng instance, kiểm tra kết nối mạng, cấu hình security group.
- Quan sát luồng tài nguyên trong lab và liên hệ sang môi trường của Lexi.
- Chỉ ra sự khác biệt giữa một backend chạy trên EC2 và cách Lexi chọn đi theo hướng serverless để giảm phần phải quản trị.
- Ghi lại cách mỗi service giúp hình dung kiến trúc thật.

## Cách viết cho đúng chất kỹ thuật
- Dùng động từ cụ thể: tạo, kết nối, truy cập, kiểm tra, so sánh.
- Tránh viết theo kiểu mô tả khái niệm tổng quát.
- Phải thể hiện tuần này là bước chuyển sang tư duy hạ tầng và kiến trúc.
- Nếu có lỗi môi trường hoặc hành vi quyền truy cập, phải ghi rõ cách phát hiện và cách đã sửa.