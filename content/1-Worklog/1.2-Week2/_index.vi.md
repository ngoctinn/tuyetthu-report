---
title: "Worklog Tuần 2"
date: 2026-03-16
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

Tuần 2 chuyển từ giai đoạn làm quen sang đọc sâu cấu trúc hệ thống để chuẩn bị bước vào phần triển khai thực tế. Trọng tâm của tuần này là backend, frontend, report site và các dịch vụ AWS mà Lexi sử dụng, từ đó ghép lại thành một bức tranh tổng thể rõ ràng hơn.

Phần này nên được đọc như giai đoạn chuyển tiếp từ quan sát sang chuẩn bị thực thi. Những ghi chú trong tuần 2 cần bắt đầu quy về các đầu ra cụ thể của Lexi như SAM template, profile APIs, route guards, onboarding flow và cấu trúc nội dung report, để tuần 3 có thể đi thẳng vào công việc dự án.


### Mục tiêu tuần 2:

* Củng cố nền tảng AWS và các công cụ làm việc cần dùng cho project.
* Hiểu cách backend, frontend và report site của Lexi liên kết với nhau.
* Chuẩn bị ghi chú và bối cảnh để bước sang giai đoạn tham gia dự án từ tuần 3.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Đọc cấu trúc source code backend <br>&emsp; + Handlers <br>&emsp; + Repositories <br>&emsp; + Use cases <br> - Ghi chú luồng xử lý dữ liệu cơ bản                                           | 16/03/2026   | 16/03/2026      | - |
| 3   | - Đọc cấu trúc source code frontend <br>&emsp; + App router <br>&emsp; + Components <br>&emsp; + Providers <br> - Xác định cách frontend gọi backend                                     | 17/03/2026   | 17/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Đọc cấu trúc report site <br>&emsp; + Worklog <br>&emsp; + Workshop <br>&emsp; + Theme / layout <br> - Ghi chú quy ước viết nội dung và liên kết nội bộ                                  | 18/03/2026   | 18/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Tìm hiểu các dịch vụ AWS chính mà dự án đang sử dụng <br>&emsp; + Cognito <br>&emsp; + DynamoDB <br>&emsp; + API Gateway <br>&emsp; + Lambda                                             | 19/03/2026   | 19/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Tổng hợp tài liệu đã đọc <br> - Vẽ lại sơ đồ tổng quan của hệ thống <br> - Chuẩn bị ghi chú cho giai đoạn bắt đầu tham gia project thực tế                                             | 20/03/2026   | 20/03/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 2:

* Hiểu rõ hơn vai trò của từng phần trong hệ thống Lexi và cách các phần này liên kết với nhau.
* Biết được cách tổ chức code của backend, frontend và report site, từ đó đọc tài liệu và source code hiệu quả hơn.
* Nắm được các dịch vụ AWS cốt lõi mà dự án sẽ dùng trong các tuần tiếp theo.
* Có thể mô tả lại luồng tích hợp giữa các thành phần chính của hệ thống ở mức tổng quan.
* Chuẩn bị được nền tảng kiến thức và tài liệu cần thiết để bước sang giai đoạn triển khai thực tế.

### Thách thức & Bài học kinh nghiệm:

* **Thách thức:** Cùng lúc phải ghép nhiều nguồn thông tin khác nhau nên dễ bỏ sót mối liên hệ giữa code, report và hạ tầng.
* **Bài học:** Vẽ lại sơ đồ tổng quan và ghi chú theo từng khối giúp việc đọc source code trở nên có hệ thống hơn.

### Kế hoạch Tuần 3:

* Chốt yêu cầu cốt lõi của Lexi và xác định rõ phạm vi triển khai ban đầu.
* Phác thảo kiến trúc giải pháp cùng các luồng auth, profile và onboarding.
* Chuẩn bị backlog cho giai đoạn bắt đầu tham gia project thực tế.


