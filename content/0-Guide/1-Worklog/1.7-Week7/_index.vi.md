---
title: "Guide Worklog Tuần 7"
date: 2026-04-22
weight: 7
draft: true
chapter: false
---

# Hướng dẫn Worklog Tuần 7

## Mục tiêu hướng dẫn
- Kiểm thử, tối ưu và ổn định hệ thống đã triển khai trước khi chốt bản nộp.
- Buộc người viết mô tả quy trình phát hiện và sửa lỗi.

## AWS cần bám
- CloudWatch logs, deployment commands, kiểm thử tích hợp, theo dõi lỗi, tối ưu cấu hình hoặc luồng gọi.
- Có thể nhắc thêm `sam logs`, browser devtools, route guard, auth callback và các lệnh kiểm tra lại build/deploy nếu đã dùng trong thực tế.

## Cần liên hệ với Lexi
- Kiểm tra toàn bộ flow của Lexi từ public pages đến app shell và các màn hình học tập.
- Nêu rõ phần nào đã ổn định và phần nào còn phải sửa.
- Ưu tiên các luồng thật như auth, profile, onboarding và các bước hiển thị dữ liệu từ backend thay vì chỉ kiểm thử giao diện tĩnh.

## Khung viết bắt buộc
- Mục tiêu tuần.
- Kiểm thử AWS/Lexi.
- Tối ưu và sửa lỗi.
- Kết quả.
- Thách thức.
- Định hướng tuần tiếp theo.

## Gợi ý nội dung nên mô tả
- Xem log, sửa lỗi runtime, kiểm tra route guard, rà soát response time.
- Xác nhận deploy lại hoạt động đúng.
- Ghi lại rõ lỗi nằm ở frontend env, backend IAM, response mapping hay database state.
- Ghi lại quy trình phát hiện -> chẩn đoán -> sửa -> xác nhận lại.

## Cách viết cho đúng chất kỹ thuật
- Đây là tuần phải có dấu hiệu debug thực tế.
- Không viết chỉ toàn kết quả cuối; phải có quá trình tìm lỗi.
- Mục tiêu là chứng minh hệ thống đã ổn hơn sau kiểm thử và tối ưu.
- Nếu có lỗi OAuth, route guard hay token, phải nói rõ cách sửa và cách xác nhận lại sau khi sửa.