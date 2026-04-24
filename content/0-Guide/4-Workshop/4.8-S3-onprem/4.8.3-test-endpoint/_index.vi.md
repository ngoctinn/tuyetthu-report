---
title: "Hướng dẫn Workshop 4.8-S3-onprem.3"
date: 2026-04-22
weight: 3
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.8-S3-onprem.3 - Kiểm thử endpoint

## Mục tiêu hướng dẫn
- Kiểm chứng endpoint đã được tạo có hoạt động đúng trong luồng truy cập private không.
- Phân biệt cấu hình đúng với kết quả truy cập thành công thật.

## AWS cần bám
- Interface endpoint, VPC, S3, DNS, CLI/curl, CloudWatch nếu cần debug.
- Hãy mô tả kết quả test như một lần kiểm chứng đường đi private cho tài nguyên S3 mà Lexi có thể dùng cho file phụ trợ hoặc artifact.

## Liên hệ với Lexi
- Nêu kỹ năng kiểm tra endpoint giúp người viết biết cách xác minh hạ tầng của Lexi khi deploy.
- Đây là bài học về tính đúng của đường đi mạng và quyền truy cập.
- Có thể nhắc đây là tư duy kiểm chứng hữu ích nếu Lexi cần bảo vệ bucket hoặc dịch vụ nội bộ trong môi trường deploy thật.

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
- Nên chèn ảnh ngay sau lần test từ host mô phỏng để thể hiện phản hồi và dấu hiệu endpoint hoạt động đúng.

## Cách viết cho đúng chất kỹ thuật
- Ghi rõ cách test và dấu hiệu endpoint hoạt động.
- Nêu lỗi cụ thể nếu không truy cập được.
- Không chỉ nói về thành công, phải có bằng chứng xác minh.
- Nên so sánh rõ trường hợp thành công và thất bại để thấy endpoint hoạt động thật.