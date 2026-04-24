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
- Nhắc rõ cleanup các artefact phát sinh từ `lexi-be` và `lexi-fe` như `.aws-sam`, `.next`, stack tạm, test data trong DynamoDB hoặc file tạm trong S3 nếu có.

## Liên hệ với Lexi
- Nêu cách cleanup giúp giữ backend, frontend và report của Lexi ở trạng thái sẵn sàng nộp.
- Chỉ ra những gì cần giữ lại và những gì cần xóa bỏ.
- Hãy nói rõ trạng thái bàn giao cuối cùng phải khớp giữa `lexi-be`, `lexi-fe` và `lexi-report`, không chỉ dừng ở việc xóa tài nguyên tạm.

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
- Chèn ảnh ngay sau phần final verification hoặc sau khi dọn tài nguyên để minh họa trạng thái trước/sau và kết quả bàn giao.

## Cách viết cho đúng chất kỹ thuật
- Viết như một bước đóng chuỗi delivery.
- Phải nói rõ đã xác nhận gì và đã dọn gì.
- Tránh biến cleanup thành một đoạn tổng kết chung chung, vì mục tiêu chính là bàn giao.
- Chốt bằng trạng thái cuối của hệ thống để người đọc biết phần nào đã sẵn sàng nộp.
- Nếu còn tài nguyên giữ lại, phải nói rõ vì sao giữ; nếu đã xóa, phải nói rõ đã xóa gì và đã kiểm tra lại ra sao.
- Nếu chưa chốt được trạng thái cuối kèm bằng chứng, cleanup vẫn chưa đạt yêu cầu bàn giao.