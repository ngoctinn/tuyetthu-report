---
title: "Hướng dẫn hoàn thiện báo cáo Lexi"
date: 2026-04-22
weight: 0
draft: true
chapter: false
---

# Hướng dẫn hoàn thiện báo cáo Lexi

Tài liệu này đã được chia nhỏ theo từng folder của `content`. Hãy mở đúng file hướng dẫn tương ứng với phần bạn đang viết để tránh trộn lẫn mục tiêu của từng chương. Bộ tài liệu này bám theo cấu trúc thật của Lexi: `lexi-be` cho backend, `lexi-fe` cho frontend và `lexi-report` cho site báo cáo.

## Bản đồ thực tế của Lexi

- `lexi-be`: backend AWS SAM/Python 3.12, REST API, WebSocket realtime, Cognito, DynamoDB single-table và S3; phục vụ các luồng auth, profile, onboarding, vocabulary, flashcards, speaking sessions, admin và scenarios.
- `lexi-fe`: frontend Next.js App Router, React 19, Tailwind CSS v4, Amplify, React Query và WebSocket hook; luồng người dùng đi từ public marketing sang auth, protected app, onboarding guard và dashboard.
- `lexi-report`: site Hugo dùng để kể lại những gì đã làm trong kỳ thực tập, nên nội dung phải phản ánh đúng trạng thái hoàn thiện thay vì biến thành bản kế hoạch.

## Các file hướng dẫn con

- [Worklog](1-Worklog/_index.vi.md): cách viết 8 tuần thực tập như một hành trình triển khai liên tục.
- [Proposal](2-Proposal/_index.vi.md): cách trình bày Lexi như một hệ thống đã hoàn thiện, có kiến trúc rõ ràng.
- [Events](3-EventParticipated/_index.vi.md): cách ghi lại sự kiện đã tham gia và bài học rút ra.
- [Workshop](4-Workshop/_index.vi.md): cách kể lại chuỗi workshop từ chuẩn bị đến bàn giao.
- [Self-evaluation](5-Self-evaluation/_index.vi.md): cách tổng kết năng lực, thái độ và bài học cá nhân.
- [Feedback](6-Feedback/_index.vi.md): cách viết nhận xét, góp ý và đề xuất cải thiện.

## Nguyên tắc chung

- Viết theo giả định Lexi đã hoàn thiện, không còn ở trạng thái ý tưởng.
- Khi nhắc tính năng, bám đúng mức độ đã được README mô tả; các route hoặc màn hình như dashboard, leaderboard và shop chỉ mô tả trong phạm vi đã có căn cứ, không suy diễn thêm API hay số liệu.
- Dùng thì quá khứ và ngôn ngữ khẳng định.
- Mỗi folder chỉ nên nhận phần nội dung đúng vai trò của nó.
- Nếu cần nhắc lại kiến trúc hoặc luồng dữ liệu, hãy giữ ở mức vừa đủ để hỗ trợ phần đang viết.
- Ưu tiên ví dụ cụ thể từ Lexi thay vì mô tả chung chung.
- Nên chèn ảnh ngay sau bước hoặc kết quả cần minh họa, nhất là ở các đoạn xác nhận, lỗi phát sinh, và trạng thái cuối.

Mỗi file con bên dưới giữ một phạm vi rõ ràng để người viết có thể đi thẳng vào nội dung cần hoàn thiện mà không phải đọc lại toàn bộ tài liệu mỗi lần.
Khi sửa guide, hãy ưu tiên câu bắt buộc, đầu ra cần có và bằng chứng phải đính kèm; phần nào chưa có ảnh, log hoặc output thì chưa nên xem là hoàn thiện.
