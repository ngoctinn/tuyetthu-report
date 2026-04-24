---
title: "Worklog Tuần 4"
date: 2026-04-24
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

# Worklog Tuần 4

Tuần thứ tư là tuần chuyển từ học hạ tầng sang chốt hướng kiến trúc cho Lexi. Ở giai đoạn này, mục tiêu không còn là hiểu từng dịch vụ riêng lẻ mà là xác định cách các lớp public, auth, protected app, backend và report sẽ cùng tồn tại trong một hệ thống thống nhất.

## Mục tiêu tuần

- Làm rõ các quyết định kiến trúc trước khi bước vào triển khai thật.
- Ghi lại trade-off giữa các phương án có thể dùng cho Lexi.
- Chốt một hướng tổ chức hệ thống có thể dùng xuyên suốt các phần sau của report.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Ghi nhận |
| --- | --- | --- |
| Ngày 1 | Rà lại các thành phần chính của Lexi và cách chúng nối với nhau. | Có được sơ đồ tư duy ban đầu cho backend, frontend và report. |
| Ngày 2 | So sánh các phương án triển khai hoặc tổ chức hệ thống có thể dùng cho Lexi. | Nhìn rõ hơn đâu là lựa chọn phù hợp với sản phẩm đã hoàn thiện. |
| Ngày 3 | Ghi chú lại trade-off giữa cách làm đơn giản và cách làm có khả năng mở rộng hơn. | Có cơ sở để giải thích các quyết định kỹ thuật trong proposal. |
| Ngày 4 | Liên hệ kiến trúc với các luồng người dùng public -> auth -> protected app -> dashboard. | Câu chuyện hệ thống bắt đầu rõ ràng hơn và ít bị đứt đoạn. |
| Ngày 5 | Tổng hợp lại phương án đã chọn và lý do vì sao phương án đó phù hợp nhất. | Chốt được nền kiến trúc để đi sang backend deployment. |

## Kết quả đạt được trong tuần

- Xác định được cách kể Lexi như một hệ thống có lớp, chứ không phải một tập hợp màn hình hoặc dịch vụ rời rạc.
- Có thể giải thích tại sao báo cáo cần nhấn vào luồng public, auth và protected app thay vì chỉ mô tả UI.
- Trade-off giữa các phương án đã được ghi nhận đủ để dùng trong proposal và workshop khi cần làm rõ quyết định kỹ thuật.

## Thách thức & bài học kinh nghiệm

- Thách thức của tuần này là chọn đúng mức độ chi tiết: đủ sâu để có giá trị kỹ thuật nhưng không sa vào mô tả kiến trúc thuần túy.
- Một bài học quan trọng là kiến trúc chỉ có ý nghĩa khi nó phục vụ luồng người dùng và cách vận hành thật của Lexi.
- Khi đã khóa được hướng đi tổng thể, các phần sau như deploy backend hay nối frontend sẽ dễ trình bày hơn vì có sẵn một khung chung.

## Kế hoạch tuần sau

- Chuyển từ quyết định kiến trúc sang triển khai backend thật.
- Chuẩn bị để ghi lại các output deploy quan trọng phục vụ cho frontend.
- Bắt đầu chốt các bước test backend và cách xác nhận trạng thái hệ thống.