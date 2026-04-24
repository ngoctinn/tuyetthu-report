---
title: "Workshop 4.1 - Tổng quan"
date: 2026-04-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Workshop 4.1 - Tổng quan

Phần mở đầu này tóm lại toàn bộ workshop như một delivery path duy nhất của Lexi. Thay vì đọc từng lab như những bước độc lập, người đọc cần thấy rõ rằng mọi chặng đều nối vào cùng một mục tiêu: biến cấu hình, hạ tầng và giao diện thành một hệ thống có thể kiểm chứng và bàn giao.

## Mục tiêu

- Mở đầu chuỗi workshop bằng một bức tranh tổng thể.
- Cho thấy các chặng sau là một delivery path thống nhất của Lexi.
- Khóa lại các đầu ra sẽ được dùng lại nhiều lần ở các phần sau.

## Những checkpoint chính

- Chuẩn bị môi trường và xác nhận các điều kiện cần trước khi triển khai.
- Deploy backend và lấy ra các output như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId` và `LoginUrl`.
- Nối frontend với backend thật và kiểm chứng lại luồng auth, app shell và onboarding.
- Kiểm soát policy, dọn tài nguyên và chốt trạng thái bàn giao.
- Giải thích thêm các nhánh network riêng nếu cần để làm rõ đường đi của tài nguyên.

## Ý nghĩa đối với Lexi

Nhờ có phần tổng quan này, người đọc sẽ không xem workshop như một chuỗi thao tác kỹ thuật rời rạc. Ngược lại, họ sẽ thấy rõ mỗi bước được tạo ra để phục vụ việc đưa Lexi từ trạng thái chuẩn bị sang trạng thái chạy được, kiểm thử được và bàn giao được.

## Kết quả kỳ vọng

Sau khi đọc xong phần này, người đọc có thể hiểu ngay workshop đang tạo ra những đầu ra nào, vì sao các đầu ra đó quan trọng, và chúng sẽ được dùng ở phần nào của report sau đó.