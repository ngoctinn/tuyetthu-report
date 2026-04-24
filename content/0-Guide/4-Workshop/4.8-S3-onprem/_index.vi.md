---
title: "Hướng dẫn Workshop 4.8-S3-onprem"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.8-S3-onprem - Mô phỏng on-prem

## Mục tiêu hướng dẫn
- Mô phỏng truy cập dịch vụ AWS từ môi trường on-prem/private network.
- Hiểu cách DNS, endpoint và network boundary phối hợp với nhau.

## Các file guide con

- [4.8.1 Prepare environment](4.8.1-prepare/_index.vi.md)
- [4.8.2 Create interface endpoint](4.8.2-create-interface-endpoint/_index.vi.md)
- [4.8.3 Test endpoint](4.8.3-test-endpoint/_index.vi.md)
- [4.8.4 DNS simulation](4.8.4-dns-simulation/_index.vi.md)

## AWS cần bám
- VPC, interface endpoint, private DNS, Route 53, S3, security group, client host/EC2.

## Liên hệ với Lexi
- Nêu đây là nhánh giúp người viết hiểu thêm về private connectivity và cách nghĩ về deployment network cho Lexi.
- Phần này hỗ trợ tư duy kiến trúc hơn là chức năng người dùng.
- Khi viết, có thể liên hệ nhánh này với cách Lexi sẽ bảo vệ truy cập tới tài nguyên nội bộ hoặc tài nguyên S3 thay vì chỉ phơi public endpoint.

## Khung viết bắt buộc
- Mục tiêu nhánh.
- Chuẩn bị môi trường mô phỏng.
- Tạo interface endpoint.
- Kiểm thử endpoint.
- DNS simulation.
- Kết quả.

## Gợi ý nội dung nên mô tả
- Chuẩn bị host test hoặc môi trường mô phỏng.
- Tạo endpoint và private DNS.
- Kiểm thử truy cập, thay đổi DNS, so sánh kết quả.
- Nên chèn ảnh ngay sau phần cấu hình DNS hoặc bài test truy cập để so sánh trực quan trước và sau khi bật private connectivity.

## Cách viết cho đúng chất kỹ thuật
- Nhấn vào cách private connectivity hoạt động chứ không chỉ cấu hình.
- Giải thích vì sao DNS quan trọng trong nhánh này.
- Gắn bài học với tư duy thiết kế hạ tầng của Lexi.
- Nên nêu trước/sau của private DNS hoặc name resolution để người đọc thấy tác động thực tế.