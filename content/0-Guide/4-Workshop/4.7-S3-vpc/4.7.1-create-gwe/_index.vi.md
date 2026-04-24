---
title: "Hướng dẫn Workshop 4.7-S3-vpc.1"
date: 2026-04-22
weight: 1
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.7-S3-vpc.1 - Tạo gateway endpoint

## Mục tiêu hướng dẫn
- Tạo gateway endpoint để S3 được truy cập qua VPC đúng cách.
- Hiểu cấu hình nào thay đổi mạng nội bộ của môi trường.

## AWS cần bám
- VPC, gateway endpoint, route table, S3, IAM.
- Nếu muốn bám sát Lexi, có thể diễn giải gateway endpoint như một cách nghĩ về private access cho S3 bucket dùng để lưu artifact hoặc audio.

## Liên hệ với Lexi
- Giải thích bài học này giúp người viết hiểu thêm về thiết kế mạng an toàn cho Lexi.
- Có thể dùng để diễn giải cách một môi trường deploy nên kiểm soát đường đi tới tài nguyên AWS.
- Nên nhắc đúng mức rằng Lexi dùng S3 cho tài nguyên phụ trợ, nên hiểu gateway endpoint giúp hình dung cách bảo vệ `SpeakingAudioBucket` hoặc bucket tương tự.

## Khung viết bắt buộc
- Mục tiêu tạo endpoint.
- Chuẩn bị VPC và route table.
- Tạo gateway endpoint.
- Kiểm tra cấu hình sau khi tạo.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Tạo endpoint.
- Gắn route table.
- Xác minh cấu hình endpoint và policy liên quan.
- Nên chèn ảnh ngay sau lúc tạo endpoint hoặc gắn route table để minh họa thay đổi mạng nội bộ của S3.

## Cách viết cho đúng chất kỹ thuật
- Nêu rõ endpoint này phục vụ việc gì và vì sao phải tạo.
- Trình bày sự thay đổi ở network path thay vì chỉ mô tả thao tác.
- Viết theo hướng xác minh được, không chỉ nói “đã tạo xong”.
- Nên nhắc route table nào được gắn và ảnh/chứng cứ nào chứng minh endpoint đã sẵn sàng.