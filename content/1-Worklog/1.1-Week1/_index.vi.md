---
title: "Worklog Tuần 1"
date: 2026-04-24
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

# Worklog Tuần 1

Tuần đầu tiên tập trung vào việc ổn định môi trường làm việc, xác nhận đúng cấu trúc của ba phần chính trong dự án và bảo đảm các công cụ cục bộ đủ sẵn sàng để bắt đầu viết report. Đây là tuần đặt nền cho toàn bộ mạch kể của Lexi report, nên nội dung ưu tiên sự rõ ràng, nhất quán và có thể kiểm chứng.

## Mục tiêu tuần

- Làm quen với workspace và cấu trúc repo của Lexi.
- Xác nhận môi trường phát triển cục bộ đủ sẵn sàng cho `lexi-be`, `lexi-fe` và `lexi-report`.
- Khóa lại cách gọi tên, phạm vi và thứ tự viết của các phần trong report.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Ghi nhận |
| --- | --- | --- |
| Ngày 1 | Rà cấu trúc workspace, xác định rõ đâu là phần code của Lexi và đâu là phần báo cáo. | Có được bức tranh tổng thể về `lexi-be`, `lexi-fe` và `lexi-report`. |
| Ngày 2 | Kiểm tra các công cụ cục bộ cần dùng cho quá trình viết và đối chiếu với stack của dự án. | Xác nhận được những công cụ nền tảng phải ổn định trước khi đi tiếp. |
| Ngày 3 | Đọc guide trong `content/0-Guide` để hiểu đúng phạm vi của Worklog, Proposal, Events và Workshop. | Chốt được thứ tự viết và vai trò của từng phần trong report. |
| Ngày 4 | Rà lại cách mô tả môi trường, quyền truy cập và các output cần dùng về sau. | Có danh sách nhắc lại những chỗ cần bằng chứng khi viết các phần kỹ thuật. |
| Ngày 5 | Tổng hợp nhận xét đầu tuần và khóa lại kế hoạch cho tuần kế tiếp. | Sẵn sàng chuyển sang học nền tảng AWS và cách chuyển nó thành nội dung cho Lexi. |

## Kết quả đạt được trong tuần

- Cấu trúc tổng thể của report đã rõ ràng hơn, đặc biệt là mối quan hệ giữa guide và nội dung cần viết.
- Ba thành phần chính của hệ thống đã được nhận diện đúng vai trò, giúp tránh lẫn giữa nội dung code và nội dung báo cáo.
- Mạch viết cho các phần sau đã được đặt nền: Proposal sẽ khóa câu chuyện sản phẩm, Worklog sẽ kể tiến trình triển khai, còn Workshop sẽ ghi lại các mốc kỹ thuật có kiểm chứng.

## Thách thức & bài học kinh nghiệm

- Thách thức lớn nhất trong tuần này là giữ cho ngôn ngữ report nhất quán giữa phần kỹ thuật và phần kể lại tiến trình.
- Một bài học quan trọng là phải tách rõ guide, report và codebase ngay từ đầu để tránh viết chồng ý hoặc lẫn phạm vi.
- Việc chuẩn hóa cách gọi tên các thành phần của Lexi giúp các tuần sau viết nhanh hơn và ít phải chỉnh lại.

## Kế hoạch tuần sau

- Chuyển sang nền tảng AWS cơ bản và cách các dịch vụ đó liên hệ trực tiếp với Lexi.
- Bắt đầu ghi nhận rõ hơn về IAM, lưu trữ, logging và các dấu hiệu có thể dùng làm bằng chứng trong report.
- Rút ra những điểm có thể đưa thẳng vào phần mô tả dự án và workshop sau này.