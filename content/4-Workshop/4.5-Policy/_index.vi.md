---
title: "Workshop 4.5 - Chính sách truy cập"
date: 2026-04-24
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Workshop 4.5 - Chính sách truy cập

Phần này ghi lại cách Lexi khóa ranh giới giữa public và protected bằng policy, role và token. Mục tiêu là chứng minh rằng hệ thống không chỉ có auth ở mức giao diện mà còn có kiểm soát truy cập ở mức tài nguyên và request thật.

Các quyền được mô tả theo hướng least privilege: mỗi policy chỉ mở đúng tài nguyên và đúng hành vi mà Lexi cần để vận hành.

## Mục tiêu

- Khóa ranh giới giữa public và protected.
- Chứng minh policy bảo vệ đúng tài nguyên của Lexi.
- Ghi lại một test allowed/denied đủ rõ để đối chiếu về sau.

## Mạch thực hiện

- Xác định tài nguyên hoặc endpoint cần bảo vệ.
- Thiết kế hoặc đối chiếu policy/role/token liên quan.
- Thử một request hợp lệ để xác nhận allowed path.
- Thử một request không đủ quyền để xác nhận denied path.
- Đối chiếu kết quả với app shell, API hoặc dữ liệu nếu có tác động.

## Dấu hiệu cần ghi nhận

| Dấu hiệu | Ý nghĩa |
| --- | --- |
| Policy hoặc role đúng | Ranh giới truy cập được định nghĩa rõ |
| Test allowed | Người dùng hợp lệ đi qua được |
| Test denied | Request sai quyền bị chặn đúng cách |
| Tác động lên UI/API/dữ liệu | Policy đã ảnh hưởng đúng lớp cần bảo vệ |

## Kết quả mong muốn

Khi bước này hoàn tất, report có thể nói rõ Lexi không chỉ chạy được mà còn được bảo vệ đúng cách. Đây là phần làm cho câu chuyện frontend/backend liền mạch hơn vì quyền truy cập giờ đã được kiểm chứng chứ không chỉ mô tả bằng lý thuyết.

## Dữ kiện phải có

- Policy/role/token liên quan.
- Ít nhất một test allowed/denied.
- Mô tả rõ request nào bị chặn và vì sao.