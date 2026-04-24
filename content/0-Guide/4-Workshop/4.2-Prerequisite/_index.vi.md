---
title: "Hướng dẫn Workshop 4.2"
date: 2026-04-22
weight: 2
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.2 - Chuẩn bị

## Mục tiêu hướng dẫn
- Chuẩn bị môi trường làm việc và các công cụ cần cho toàn bộ workshop.
- Biến phần setup thành một bước có thể kiểm chứng được.

## AWS cần bám
- AWS CLI, AWS SAM CLI, credentials, CloudShell nếu có dùng, Git, Node.js 20+, pnpm, Hugo, Postman và Python 3.12 cho `lexi-be`.
- Có thể nhắc version hoặc cấu hình cụ thể nếu được kiểm tra trong thực tế.

## Liên hệ với Lexi
- Giải thích cách chuẩn bị môi trường giúp làm việc với `lexi-be`, `lexi-fe`.
- Nhấn mạnh rằng setup đúng là điều kiện để các bước deploy và integrate chạy được.
- Nếu nói về env hoặc toolchain, hãy phân biệt rõ phần nào phục vụ backend SAM, phần nào phục vụ frontend Next.js và phần nào phục vụ site Hugo.

## Khung viết bắt buộc
- Mục tiêu chuẩn bị.
- Công cụ và môi trường.
- Kiểm tra cấu hình.
- Vấn đề gặp phải.
- Kết quả sau chuẩn bị.

## Gợi ý nội dung nên mô tả
- Cài đặt hoặc xác minh công cụ.
- Kiểm tra credential, profile, environment variable.
- Clone repo, mở workspace, chạy thử lệnh cơ bản.
- Nên chèn ảnh ngay sau phần xác minh công cụ hoặc cấu hình để minh họa kết quả setup và trạng thái sẵn sàng.

## Cách viết cho đúng chất kỹ thuật
- Ghi cụ thể lệnh/công cụ nào được dùng và đã xác minh gì.
- Không viết kiểu “chuẩn bị môi trường” mà không có dấu hiệu kỹ thuật.
- Phần này nên cho thấy đây là nền cho các tuần triển khai tiếp theo.
- Nếu một công cụ hoặc version chưa xác minh được, phải ghi rõ là chưa đạt chuẩn để tránh nhầm với trạng thái sẵn sàng.