---
title: "Worklog Tuần 3"
date: 2026-03-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

### Mục tiêu Tuần 3
* Phân tích yêu cầu tổng thể của Lexi, tập trung vào auth, profile, onboarding và report, rồi chốt phạm vi triển khai.
* Vẽ lại kiến trúc giải pháp, luồng dữ liệu và luồng xác thực ở mức tổng quan.
* Chuẩn bị backlog cho giai đoạn bắt đầu xây dựng các cập nhật cho `lexi-be`, `lexi-fe` và `lexi-report`.

Tuần này nên được xem là cầu nối từ việc đọc cấu trúc sang việc lập kế hoạch triển khai thật. Các ghi chú ở đây cần dẫn thẳng tới những đầu ra có thể xây dựng ở tuần sau như backend stack, profile APIs, route guards và onboarding flow.

### Các công việc thực hiện trong tuần
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Đọc tài liệu yêu cầu của project <br> - Xác định các chức năng chính cần có <br> - Chốt phạm vi của giai đoạn triển khai đầu tiên                                         | 23/03/2026   | 23/03/2026      | - |
| 3   | - Rà soát luồng nghiệp vụ tổng quan <br>&emsp; + Xác thực người dùng <br>&emsp; + Hồ sơ người học <br>&emsp; + Theo dõi tiến trình học <br> - Ghi chú dữ liệu đầu vào / đầu ra | 24/03/2026   | 24/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Phác thảo kiến trúc giải pháp <br>&emsp; + Backend <br>&emsp; + Frontend <br>&emsp; + Report site <br> - Xác định các dịch vụ AWS sẽ dùng                                | 25/03/2026   | 25/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - Rà soát repository và cách tổ chức module <br>&emsp; + Handlers <br>&emsp; + Repositories <br>&emsp; + Components <br>&emsp; + Content pages                               | 26/03/2026   | 26/03/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - Tổng hợp ghi chú, backlog và rủi ro triển khai <br> - Chuẩn bị kế hoạch cho tuần bắt đầu xây dựng project thực tế                                               | 27/03/2026   | 27/03/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 3:

* Chốt được yêu cầu cốt lõi của project Lexi và gắn chúng với phần backend, frontend và report.
* Phác thảo rõ kiến trúc tổng thể của hệ thống, bao gồm protected app shell và luồng onboarding/profile.
* Xác định được các nhóm dữ liệu và luồng xử lý chính sẽ ảnh hưởng tới các tuần triển khai sau.
* Lập được backlog và kế hoạch công việc cho giai đoạn implement, với các ưu tiên đầu tiên xoay quanh profile APIs, route guards và tài liệu.
* Backlog và phạm vi đã sẵn sàng để bước vào giai đoạn xây dựng các thành phần thực tế của Lexi.

### Thách thức & Bài học kinh nghiệm:

* **Thách thức:** Chuyển yêu cầu tổng quát thành backlog cụ thể dễ làm lệch scope nếu không giữ rõ ranh giới giữa backend, frontend và report.
* **Bài học:** Chốt sớm các luồng auth, profile và onboarding giúp việc lập kế hoạch cho các tuần sau bớt mơ hồ.

### Kế hoạch Tuần 4:

* Dựng backend nền tảng trên AWS SAM và xác định các resource cần có.
* Thiết lập DynamoDB, IAM policy và các handler cho module hồ sơ.
* Chạy thử các API đầu tiên để chuẩn bị nền cho phần kết nối frontend.


