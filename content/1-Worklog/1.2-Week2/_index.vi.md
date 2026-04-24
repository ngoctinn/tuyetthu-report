---
title: "Worklog Tuần 2"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

# Worklog Tuần 2

Tuần thứ hai chuyển trọng tâm từ việc ổn định môi trường sang nền tảng AWS cơ bản. Mục tiêu của tuần này là hiểu những dịch vụ nền như IAM, S3 và CloudWatch không chỉ ở mức lý thuyết mà còn ở mức có thể chuyển thành ngôn ngữ mô tả cho Lexi report.

## Mục tiêu tuần

- Làm rõ các khái niệm AWS nền tảng cần dùng trong report.
- Hiểu cách IAM, S3 và CloudWatch liên quan đến quyền truy cập, lưu trữ và theo dõi của Lexi.
- Chuyển kiến thức học được thành một bài học có thể áp dụng trực tiếp vào dự án.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Ghi nhận |
| --- | --- | --- |
| Ngày 1 | Ôn lại IAM và nguyên tắc phân quyền tối thiểu. | Có được khung để mô tả cách bảo vệ tài nguyên và endpoint trong Lexi. |
| Ngày 2 | Tìm hiểu cách S3 được dùng cho tài nguyên tĩnh, file và các đầu ra hỗ trợ báo cáo. | Biết cách đưa lưu trữ vào ngôn ngữ report mà không viết lan man. |
| Ngày 3 | Đọc lại phần CloudWatch và vai trò của log, metric, output trong quá trình kiểm thử. | Có thêm tiêu chí để chọn bằng chứng cho workshop và worklog. |
| Ngày 4 | Liên hệ các kiến thức nền với luồng auth, deployment và vận hành của Lexi. | Nhìn rõ hơn vì sao report phải nhắc đến quyền, log và trạng thái hệ thống. |
| Ngày 5 | Tổng hợp các điểm quan trọng thành ghi chú có thể dùng lại ở các phần sau. | Tạo ra bộ ý chính cho proposal, workshop và kiểm thử về sau. |

## Kết quả đạt được trong tuần

- Hiểu rõ hơn cách quyền truy cập và lưu trữ ảnh hưởng trực tiếp đến cách mô tả hệ thống Lexi.
- Biết chọn đúng loại bằng chứng cho report: output, log hay ảnh chụp màn hình, tùy vào từng mốc kỹ thuật.
- Từ tuần này, việc viết report không còn là mô tả kiến thức chung mà đã gắn chặt hơn với cách Lexi vận hành thật.

## Thách thức & bài học kinh nghiệm

- Thách thức của tuần là chuyển các khái niệm AWS nền tảng thành câu chữ có ích cho report thay vì chỉ dừng ở định nghĩa.
- Một bài học rõ ràng là mỗi dịch vụ AWS chỉ có giá trị trong report khi nó được gắn vào một mục đích cụ thể của Lexi.
- Khi đã xác định được vai trò của log, quyền và lưu trữ, các phần kỹ thuật sau sẽ dễ viết và dễ kiểm chứng hơn nhiều.

## Kế hoạch tuần sau

- Chuyển sang tư duy hạ tầng và kiến trúc mạng.
- Làm rõ cách subnet, route table, security group và các thành phần network ảnh hưởng đến Lexi.
- Chuẩn bị nền cho phần trình bày kiến trúc hệ thống ở proposal và workshop.