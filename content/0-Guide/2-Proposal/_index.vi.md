---
title: "Hướng dẫn Proposal"
date: 2026-04-22
weight: 2
draft: true
chapter: false
---

# Hướng dẫn Proposal

Trang này dùng để viết phần đề xuất và tổng quan dự án Lexi. Dù tên là proposal, nội dung nên cho thấy Lexi là một sản phẩm đã được xây dựng xong, có mục tiêu rõ ràng, kiến trúc rõ ràng và luồng người dùng hoàn chỉnh.

## Những ý chính cần có

- Bối cảnh vấn đề: người học cần một hệ thống luyện tiếng Anh có cá nhân hóa và lưu trạng thái liên tục.
- Giải pháp Lexi: backend `lexi-be` chạy bằng AWS SAM/Python 3.12 với REST API, WebSocket realtime, Cognito, DynamoDB single-table và S3; frontend `lexi-fe` chạy Next.js App Router/React 19/Tailwind CSS v4 với Amplify, React Query và WebSocket hook; report site `lexi-report` viết bằng Hugo.
- Kiến trúc: mô tả rõ backend, frontend, xác thực, dữ liệu, route công khai/được bảo vệ và luồng public marketing -> auth -> protected app -> onboarding guard -> dashboard.
- Tính năng cốt lõi: authentication, profile, onboarding, speaking sessions, flashcards, vocabulary translation, admin/scenario flows, progress tracking và dashboard.
- Lý do chọn công nghệ: giải thích vì sao các công nghệ đó phù hợp với một sản phẩm nhỏ nhưng thực tế.

## Cách trình bày nên đi theo

1. Tóm tắt dự án.
2. Bối cảnh và vấn đề cần giải quyết.
3. Giải pháp của Lexi.
4. Kiến trúc hệ thống và luồng dữ liệu.
5. Các quyết định kỹ thuật quan trọng.
6. Rủi ro đã lường trước và cách xử lý.
7. Kết quả đã đạt được.

## Lưu ý khi viết

- Dùng ngôn ngữ khẳng định và thì quá khứ.
- Gắn kiến trúc với các folder thật của dự án như `lexi-be` và `lexi-fe`.
- Tránh viết như một bản kế hoạch chưa thực hiện.
- Nên dùng ví dụ từ profile, onboarding hoặc speaking session để mô tả cách hệ thống hoạt động.
- Nếu nhắc tới flashcards, dashboard, leaderboard hoặc shop, chỉ mô tả đúng mức độ đã hoàn thiện trong Lexi; không gán số liệu live hay luồng API khi phần đó chưa có dữ liệu thật.
- Nên chèn ảnh ngay sau sơ đồ kiến trúc, mockup hoặc phần mô tả tính năng để minh họa trực quan giải pháp tổng thể của Lexi.
- Nên có một bảng hoặc danh sách tóm tắt vai trò từng dịch vụ, output chính và phần nào của hệ thống đang được hoàn thiện.
- Nếu một tính năng còn mock hoặc partial, phải ghi rõ ngay trong phần mô tả hoặc bảng tóm tắt để tránh diễn giải quá tay.