---
title: "Hướng dẫn Worklog"
date: 2026-04-22
weight: 1
draft: true
chapter: false
---

# Hướng dẫn Worklog

Trang này là mục lục hướng dẫn cho Worklog 8 tuần của Lexi. Mỗi tuần có một file riêng để người viết không bị trộn lẫn giữa học AWS và áp dụng vào hệ thống. Bộ guide này nên bám đúng cách Lexi được triển khai: `lexi-be` cho backend, `lexi-fe` cho frontend và `lexi-report` cho phần ghi chép.

## Quy tắc chung

- Mỗi tuần phải có đủ 2 lớp nội dung: học AWS từ course/lab và áp dụng vào Lexi.
- Mỗi tuần phải nêu rõ dịch vụ AWS, công cụ, lab hoặc bài thực hành đã làm.
- Mỗi tuần phải chỉ ra kiến thức đó ảnh hưởng thế nào đến backend, frontend hoặc deployment của Lexi.
- Mỗi tuần nên nói rõ đang làm việc với phần nào của Lexi: setup workspace, backend, frontend, report hay deployment.
- Nếu nhắc dịch vụ AWS hoặc thư viện frontend, hãy nối chúng với stack thật của Lexi như AWS SAM, Cognito, API Gateway, Lambda, DynamoDB, S3, Next.js, React 19, Tailwind CSS v4, Amplify, React Query hoặc WebSocket hook.
- Không viết kiểu chung chung như “learned AWS basics” hoặc chỉ kể lại lý thuyết.
- Không biến worklog thành ghi chú học tập rời rạc; mọi ý phải quay về một kết quả cụ thể.
- Nên chèn ảnh ngay sau mốc tuần, kết quả thực hành hoặc bước xác nhận để người đọc thấy rõ tiến độ của từng tuần.

## Nguồn học phải bám

- AWS Cloud Journey: https://cloudjourney.awsstudygroup.com/vi/
- GitHub repo: https://github.com/vanhoangkha/AWS-First-Cloud-Journey
- YouTube playlist: https://www.youtube.com/playlist?list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i

Khi viết, phải ghi rõ tuần đó học từ chapter/lab/video nào, đã làm gì trên repo hoặc trong bài thực hành, và bài học nào được chuyển sang Lexi.

## Các file tuần

- [1.1-Week1](1.1-Week1/_index.vi.md)
- [1.2-Week2](1.2-Week2/_index.vi.md)
- [1.3-Week3](1.3-Week3/_index.vi.md)
- [1.4-Week4](1.4-Week4/_index.vi.md)
- [1.5-Week5](1.5-Week5/_index.vi.md)
- [1.6-Week6](1.6-Week6/_index.vi.md)
- [1.7-Week7](1.7-Week7/_index.vi.md)
- [1.8-Week8](1.8-Week8/_index.vi.md)

## Cách dùng bộ guide này

- Mở đúng file tuần tương ứng trước khi viết.
- Dùng file tuần đó làm checklist, không dùng như nội dung để chép nguyên văn.
- Giữ nhịp tiến triển rõ: tuần đầu là nền tảng, tuần giữa là hạ tầng và backend, tuần cuối là kiểm thử và bàn giao.
- Mỗi tuần phải có bảng công việc theo ngày, kết quả, khó khăn và kế hoạch tuần sau, tương tự cách FCAJ ghi timeline thực tập.
- Nếu tuần đó có ảnh, log hoặc output xác nhận, phải gắn ngay ở đúng mốc thực hiện thay vì để cuối bài.

## Mẫu bắt buộc cho mỗi file tuần

Mỗi file tuần phải giữ cùng một khung để người viết không bị lan man và để người đọc nhìn được tiến trình thật của kỳ thực tập.

- Mục tiêu tuần.
- Bảng công việc theo ngày.
- Kết quả đạt được.
- Thách thức và bài học kinh nghiệm.
- Kế hoạch tuần tiếp theo.

Nếu tuần đó có xác nhận kỹ thuật, phải ghi rõ 3 thứ: đã làm gì, đã kiểm chứng bằng gì, và kết quả đã được chuyển sang Lexi như thế nào.

## Cách ghi kết quả cho đúng chuẩn

- Mỗi kết quả phải trả lời được câu hỏi: tuần đó Lexi đã tiến gần hơn đến trạng thái nào.
- Không dừng ở mô tả học AWS; luôn chốt bằng tác động lên `lexi-be`, `lexi-fe` hoặc `lexi-report`.
- Nếu có lỗi, phải ghi nguyên nhân, cách sửa, và cách xác nhận sau khi sửa.
- Ảnh chụp, log, output terminal, hoặc bằng chứng chạy thực tế phải được đặt ngay sau bước liên quan, không dồn về cuối.

## Nhịp tiến triển bắt buộc

- Tuần 1-2: fundamentals, IAM, setup, AWS basics, và chuẩn bị workspace cho `lexi-be`, `lexi-fe`, `lexi-report`.
- Tuần 3-4: infrastructure & architecture, đặc biệt là cách Lexi tổ chức backend, dữ liệu, auth và các tài nguyên liên quan.
- Tuần 5-6: backend & integration, bao gồm deploy, API, Cognito, profile/onboarding hoặc các luồng dữ liệu chính.
- Tuần 7-8: testing, optimization, deployment, cleanup và handover, với trọng tâm là xác minh hệ thống đã chạy ổn định.
- Phần kết quả mỗi tuần phải quay về Lexi, không dừng ở ghi chú học AWS.