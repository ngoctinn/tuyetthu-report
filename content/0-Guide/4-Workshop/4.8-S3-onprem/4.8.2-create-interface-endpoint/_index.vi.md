---
title: "Hướng dẫn Workshop 4.8-S3-onprem.2"
date: 2026-04-22
weight: 2
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.8-S3-onprem.2 - Tạo interface endpoint

## Mục tiêu hướng dẫn
- Tạo interface endpoint để dịch vụ AWS có thể được truy cập qua kết nối riêng.
- Hiểu private DNS và cách endpoint thay đổi luồng truy cập.

## AWS cần bám
- VPC, interface endpoint, private DNS, Route 53, security group, S3.
- Có thể diễn giải đây là kiểu kết nối riêng phù hợp để nghĩ về tài nguyên phụ trợ của Lexi như S3 bucket hoặc dịch vụ nội bộ.

## Liên hệ với Lexi
- Nêu bài học này giúp người viết hiểu cách thiết kế truy cập private cho các tài nguyên của Lexi.
- Phần này hỗ trợ tư duy bảo mật và phân tách môi trường.
- Nếu nhắc tài nguyên cụ thể, hãy nói đúng mức rằng Lexi cần hiểu private connectivity cho các tài nguyên như bucket/audio artifact chứ không phải public endpoint không kiểm soát.

## Khung viết bắt buộc
- Mục tiêu tạo endpoint.
- Chuẩn bị network.
- Tạo interface endpoint.
- Bật/kiểm tra private DNS.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Tạo endpoint.
- Cấu hình security group.
- Xác nhận DNS trỏ đúng.
- Nên chèn ảnh ngay sau khi tạo endpoint hoặc bật private DNS để minh họa kết nối riêng đã được thiết lập.

## Cách viết cho đúng chất kỹ thuật
- Hãy viết theo hướng xác minh thay vì chỉ liệt kê cấu hình.
- Nêu rõ service nào đang được expose qua endpoint.
- Cho thấy đây là một bước kiến trúc, không phải thao tác lẻ.
- Cần ghi luôn private DNS hoặc security group được dùng để chứng minh kết nối riêng đã được thiết lập.