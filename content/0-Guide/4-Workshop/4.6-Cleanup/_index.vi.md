---
title: "Hướng dẫn Workshop 4.6"
date: 2026-04-22
weight: 6
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.6 - Dọn dẹp

## Mục tiêu hướng dẫn
- Chốt trạng thái cuối, dọn tài nguyên và chuẩn bị bàn giao.
- Biến cleanup thành một phần có mục đích, không phải việc làm thêm sau cùng.

## AWS cần bám
- CloudWatch, deployment review, teardown/cleanup commands, IAM/config review, git cleanup nếu có.

## Liên hệ với Lexi
- Nêu cách cleanup giúp giữ backend, frontend và report của Lexi ở trạng thái sẵn sàng nộp.
- Chỉ ra những gì cần giữ lại và những gì cần xóa bỏ.

## Khung viết bắt buộc
- Final verification.
- Cleanup steps.
- Handover readiness.
- Kết quả cuối.
- Ghi chú sau workshop.

## Gợi ý nội dung nên mô tả
- Kiểm tra build/deploy lần cuối.
- Dọn tài nguyên tạm, cấu hình thừa, file không còn dùng.
- Rà lỗi link, hình ảnh, tài liệu, trạng thái cuối của hệ thống.

## Cách viết cho đúng chất kỹ thuật
- Viết như một bước đóng chuỗi delivery.
- Phải nói rõ đã xác nhận gì và đã dọn gì.
- Tránh biến cleanup thành một đoạn tổng kết chung chung, vì mục tiêu chính là bàn giao.