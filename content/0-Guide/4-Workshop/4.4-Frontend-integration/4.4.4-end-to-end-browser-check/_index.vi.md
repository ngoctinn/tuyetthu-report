---
title: "Hướng dẫn Workshop 4.4.4"
date: 2026-04-22
weight: 4
draft: true
chapter: false
---

# Hướng dẫn Workshop 4.4.4 - Kiểm tra trình duyệt end-to-end

## Mục tiêu hướng dẫn
- Kiểm tra toàn bộ luồng người dùng trong trình duyệt.
- Xác nhận trạng thái hoàn thiện của Lexi từ góc nhìn sử dụng thật.

## AWS cần bám
- Cognito, backend outputs, CloudWatch nếu cần debug, browser devtools.

## Liên hệ với Lexi
- Nêu rõ người dùng đi qua public pages, đăng nhập, vào app shell, xem dashboard/profile và hoàn tất luồng.
- Giải thích vì sao đây là bằng chứng cuối cho tích hợp frontend/backend.
- Có thể nhắc rõ các điểm xác nhận như auth state, route protection và việc dữ liệu profile/onboarding đã hiện đúng trên giao diện.

## Khung viết bắt buộc
- Mục tiêu kiểm thử.
- Kịch bản người dùng.
- Quan sát trên trình duyệt.
- Vấn đề phát hiện.
- Kết quả cuối.

## Gợi ý nội dung nên mô tả
- Mở app trên trình duyệt.
- Đăng nhập và điều hướng qua các trang chính.
- Kiểm tra hiển thị, trạng thái auth và phản hồi dữ liệu.
- Nếu có speaking session hoặc các màn hình khác, chỉ nhắc khi đã được xác minh thật trong trình duyệt, không suy diễn thêm.
- Ghi lại những lỗi nhỏ nếu có.
- Nên chèn ảnh ngay sau luồng người dùng chính hoặc lúc xác nhận màn hình cuối để minh họa bằng chứng end-to-end.

## Cách viết cho đúng chất kỹ thuật
- Viết theo kịch bản end-to-end, không chỉ chụp màn hình.
- Nêu rõ điều gì đã chứng minh hệ thống sẵn sàng bàn giao.
- Phần này nên đọc như bước xác nhận cuối trước khi cleanup.
- Nên kèm ảnh hoặc dấu hiệu trình duyệt để chốt hành trình người dùng đã đi hết luồng chính.