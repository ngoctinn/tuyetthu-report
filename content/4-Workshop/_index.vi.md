---
title: "Workshop"
date: 2026-04-24
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

# Workshop

Phần workshop ghi lại chuỗi delivery thật của Lexi. Thay vì kể như các lab rời rạc, phần này đi theo một mạch thống nhất: chuẩn bị môi trường, triển khai backend, nối frontend, kiểm soát truy cập, xác nhận đầu ra rồi mới cleanup. Nếu có các nhánh mạng riêng, chúng được giữ như phần mở rộng của cùng một câu chuyện chứ không tách khỏi luồng chính. Mỗi chặng phải có checkpoint, evidence và đầu ra dùng lại cho các chặng sau.

Mỗi checkpoint trong workshop đều được viết theo cùng một logic: đã làm gì, đã kiểm chứng ra sao, và đầu ra nào sẽ được dùng tiếp ở bước sau. Những giá trị như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId` và `LoginUrl` xuất hiện nhiều lần vì chúng là cầu nối giữa backend, frontend và phần mô tả kỹ thuật trong report.

## Cấu trúc workshop

- [4.1 Workshop overview](4.1-Workshop-overview/)
- [4.2 Prerequisite](4.2-Prerequisite/)
- [4.3 Backend deployment](4.3-Backend-deployment/)
- [4.4 Frontend integration](4.4-Frontend-integration/)
- [4.5 Policy](4.5-Policy/)
- [4.6 Cleanup](4.6-Cleanup/)
- [4.7 S3 vpc](4.7-S3-vpc/)
- [4.8 S3 onprem](4.8-S3-onprem/)

## Cách đọc phần này

- Phần 4.1 mở bối cảnh và khóa các đầu ra dùng lại.
- Phần 4.2 ghi nhận những điều kiện cần có trước khi triển khai.
- Phần 4.3 và 4.4 là hai chặng quan trọng nhất, vì chúng biến Lexi từ cấu hình thành hệ thống có thể dùng được.
- Phần 4.5 và 4.6 chốt lại mức an toàn và trạng thái sẵn sàng bàn giao.
- Phần 4.7 và 4.8 là các nhánh bổ trợ để giải thích network path và private connectivity khi cần.

## Khung viết chung

- Mục tiêu của bước.
- Những gì đã chuẩn bị.
- Những gì đã thực hiện.
- Cách kiểm chứng.
- Kết quả cuối của bước đó.

## Quy tắc chốt

- Bước nào chưa có checkpoint, ảnh, log hoặc output thì chưa hoàn tất.
- Mỗi phần cần chỉ rõ đầu ra nào sẽ dùng cho phần sau.
- Nếu có phần mock hoặc conceptual, phải ghi rõ để không diễn giải quá tay.