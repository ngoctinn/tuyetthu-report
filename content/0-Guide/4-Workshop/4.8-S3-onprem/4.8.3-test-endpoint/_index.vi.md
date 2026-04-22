---
title: "Hướng dẫn Workshop 5.4-S3-onprem.3"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Workshop 5.4-S3-onprem.3 - Kiểm thử endpoint

## Mục tiêu hướng dẫn
- Kiểm chứng endpoint đã được tạo có hoạt động đúng trong luồng truy cập private không.
- Phân biệt cấu hình đúng với kết quả truy cập thành công thật.

## AWS cần bám
- Interface endpoint, VPC, S3, DNS, CLI/curl, CloudWatch nếu cần debug.

## Liên hệ với Lexi
- Nêu kỹ năng kiểm tra endpoint giúp người viết biết cách xác minh hạ tầng của Lexi khi deploy.
- Đây là bài học về tính đúng của đường đi mạng và quyền truy cập.

## Khung viết bắt buộc
- Mục tiêu test.
- Thao tác kiểm thử.
- Kết quả truy cập.
- Vấn đề nếu có.
- Kết luận.

## Gợi ý nội dung nên mô tả
- Gửi request từ host test.
- Kiểm tra phản hồi của dịch vụ.
- So sánh trường hợp thành công và thất bại.

## Cách viết cho đúng chất kỹ thuật
- Ghi rõ cách test và dấu hiệu endpoint hoạt động.
- Nêu lỗi cụ thể nếu không truy cập được.
- Không chỉ nói về thành công, phải có bằng chứng xác minh.