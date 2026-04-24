---
title: "Worklog Tuần 3"
date: 2026-04-24
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

# Worklog Tuần 3

Tuần thứ ba là bước chuyển từ học dịch vụ nền sang nhìn Lexi như một hệ thống có cấu trúc hạ tầng rõ ràng. Nội dung tuần này tập trung vào network, ranh giới truy cập và cách những khái niệm đó giúp giải thích vì sao Lexi được tổ chức theo các lớp public, auth và backend như hiện tại.

## Mục tiêu tuần

- Chuyển từ kiến thức nền sang tư duy hạ tầng và kiến trúc.
- Hiểu các thành phần network cơ bản như subnet, route table, security group và internet gateway.
- Bắt đầu nối các khái niệm hạ tầng vào cách triển khai và trình bày Lexi.

## Các công việc thực hiện trong tuần

| Ngày | Công việc | Ghi nhận |
| --- | --- | --- |
| Ngày 1 | Phác lại sơ đồ hạ tầng ở mức khái quát để nhìn ra các vùng public và protected. | Có được bức tranh đầu tiên về cách Lexi nên được kể trong report. |
| Ngày 2 | Ôn lại VPC, subnet, route table, security group và internet gateway. | Hiểu rõ hơn ranh giới truy cập ảnh hưởng thế nào đến cách mô tả hệ thống. |
| Ngày 3 | Liên hệ các khái niệm network với backend, frontend và lớp tài nguyên hỗ trợ của Lexi. | Bắt đầu nhìn ra nơi nào cần giải thích kỹ trong proposal và workshop. |
| Ngày 4 | Ghi lại các điểm có thể dùng làm bằng chứng khi trình bày hạ tầng hoặc xử lý lỗi. | Có sẵn danh sách output, log và sơ đồ cần giữ cho các phần sau. |
| Ngày 5 | Tổng hợp bài học của tuần thành nhận xét cho kiến trúc tổng thể của Lexi. | Sẵn sàng chuyển sang phần mô tả kiến trúc và quyết định kỹ thuật. |

## Kết quả đạt được trong tuần

- Từ tuần này trở đi, Lexi không còn được nhìn như một tập hợp dịch vụ rời rạc mà như một hệ thống có ranh giới và luồng đi rõ ràng.
- Có thể giải thích được vì sao từng lớp hạ tầng lại xuất hiện trong report và chúng hỗ trợ trải nghiệm người dùng như thế nào.
- Nền tảng tư duy cho phần proposal đã đủ chắc để mô tả kiến trúc tổng thể mà không bị sa vào chi tiết quá thấp.

## Thách thức & bài học kinh nghiệm

- Thách thức lớn nhất là giữ cho phần mô tả hạ tầng đủ sâu nhưng không làm report bị nặng về kỹ thuật thuần túy.
- Bài học quan trọng là network chỉ có ý nghĩa khi nó được gắn vào luồng người dùng và mục tiêu vận hành của Lexi.
- Khi đã có cách nhìn hệ thống theo lớp, việc viết các phần kiến trúc và workshop sau đó sẽ mạch lạc hơn nhiều.

## Kế hoạch tuần sau

- Chuyển từ tư duy hạ tầng sang tư duy kiến trúc và trade-off kỹ thuật.
- Bắt đầu khóa câu chuyện proposal theo hướng Lexi là một sản phẩm đã hoàn thiện.
- Chuẩn bị để phần kế tiếp đi vào giải thích vì sao các thành phần của Lexi được tổ chức như hiện tại.