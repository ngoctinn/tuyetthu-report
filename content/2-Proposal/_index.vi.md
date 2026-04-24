---
title: "Đề xuất và tổng quan dự án Lexi"
date: 2026-04-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Đề xuất và tổng quan dự án Lexi

Phần này trình bày Lexi như một sản phẩm đã được xây dựng và bàn giao theo hướng cá nhân hóa, với backend serverless, frontend hiện đại và site báo cáo riêng. Mục tiêu của phần này là mô tả rõ Lexi đã giải quyết bài toán gì, được tổ chức ra sao, và những quyết định kỹ thuật nào đã giúp hệ thống vận hành theo một luồng thống nhất từ public marketing đến khu vực ứng dụng được bảo vệ.

## 1. Tóm tắt dự án

Lexi là một nền tảng học tiếng Anh được thiết kế để hỗ trợ người dùng luyện tập theo ngữ cảnh cá nhân, lưu trạng thái liên tục và đi qua một luồng sử dụng rõ ràng. Hệ thống được tách thành ba phần chính: `lexi-be` cho backend chạy bằng AWS SAM và Python 3.12, `lexi-fe` cho frontend dùng Next.js App Router, React 19, Tailwind CSS v4, Amplify, React Query và WebSocket hook, và `lexi-report` cho site tài liệu/báo cáo viết bằng Hugo. Mỗi phần giữ một vai trò riêng nhưng cùng phục vụ một trải nghiệm thống nhất.

## 2. Bối cảnh và vấn đề cần giải quyết

Lexi được xây dựng để giải quyết tình trạng người học phải chuyển qua nhiều công cụ rời rạc khi luyện tiếng Anh. Người dùng cần một nơi vừa có xác thực tập trung, vừa có hồ sơ cá nhân, vừa có các luồng luyện tập như speaking session, flashcards và theo dõi tiến độ. Nếu các phần này không được nối với nhau bằng một kiến trúc rõ ràng, trải nghiệm học sẽ bị đứt đoạn và khó mở rộng.

Trong quá trình phát triển, Lexi cũng phải cân bằng giữa tốc độ triển khai, độ ổn định của giao diện local và khả năng kết nối với backend thật. Vì vậy một số trải nghiệm được tổ chức theo hướng mock-first ở môi trường cục bộ, trong khi các thành phần cốt lõi như auth, profile, điều hướng và dữ liệu nền tảng vẫn được nối với hệ thống thật.

## 3. Giải pháp của Lexi

Lexi đi theo mô hình public -> auth -> protected app shell -> onboarding guard -> dashboard. Luồng này giúp người dùng đi từ trang giới thiệu công khai sang vùng ứng dụng đã xác thực một cách tự nhiên, đồng thời giữ các bước khởi tạo tài khoản và hoàn tất hồ sơ trong một ngữ cảnh nhất quán.

- `lexi-be` xử lý backend serverless, API, dữ liệu và các logic nghiệp vụ trung tâm.
- `lexi-fe` cung cấp giao diện người dùng, điều hướng, trạng thái xác thực và các màn hình tương tác.
- `lexi-report` lưu trữ tài liệu báo cáo, hướng dẫn và phần trình bày tiến độ thực tập.

Giải pháp này không cố gắng gom tất cả logic vào một nơi. Thay vào đó, mỗi lớp được giữ đúng vai trò để việc phát triển, kiểm thử và bàn giao sau cùng rõ ràng hơn.

## 4. Kiến trúc hệ thống và luồng dữ liệu

| Thành phần | Vai trò | Trạng thái trong report |
| --- | --- | --- |
| `lexi-be` | Backend serverless, REST API, realtime flow, auth, dữ liệu và lưu trữ | Được mô tả như nguồn logic chính của hệ thống |
| `lexi-fe` | Frontend Next.js, app shell, auth flow, profile, onboarding và trải nghiệm người dùng | Auth/profile đã nối với backend thật; một số luồng local vẫn mock-first |
| `lexi-report` | Site báo cáo và tài liệu nội bộ | Dùng để ghi lại tiến trình và kết quả thực tập |
| Cognito | Xác thực và điều hướng người dùng | Dùng làm cổng vào cho app đã bảo vệ |
| DynamoDB | Lưu dữ liệu nghiệp vụ và trạng thái liên quan | Là nơi lưu các thực thể chính của hệ thống |
| S3 | Lưu tài nguyên và file liên quan đến luồng ứng dụng | Dùng cho các tài nguyên hỗ trợ |

Luồng dữ liệu chính bắt đầu từ trang public, đi qua xác thực, sau đó vào vùng ứng dụng được bảo vệ. Từ đó, frontend gọi backend để đọc và ghi dữ liệu, còn các luồng realtime hoặc đồng bộ trạng thái được điều phối qua các cơ chế riêng của hệ thống. Cách tổ chức này giúp report có một mạch kể thống nhất từ giao diện người dùng đến lớp dữ liệu bên dưới.

## 5. Các quyết định kỹ thuật quan trọng

Lexi chọn hướng serverless ở backend để giảm gánh nặng vận hành, giữ quy trình deploy nhất quán và giúp từng chức năng có thể được kiểm thử riêng. AWS SAM được dùng để mô tả hạ tầng và đồng bộ cách triển khai giữa môi trường phát triển và môi trường báo cáo.

Ở phía frontend, Lexi dùng kiến trúc hiện đại để tách rõ phần app shell, trạng thái xác thực và các luồng nghiệp vụ. Điều này giúp giao diện không chỉ đẹp hơn mà còn dễ điều hướng hơn khi người dùng đi qua các bước public, login và onboarding.

Report site được giữ riêng trong `lexi-report` để nội dung báo cáo không bị trộn với code chạy ứng dụng. Cách tách này làm cho phần trình bày kết quả thực tập rõ ràng hơn và dễ cập nhật hơn trong quá trình hoàn thiện báo cáo cuối.

## 6. Rủi ro, giới hạn và cách xử lý

| Rủi ro | Cách xử lý |
| --- | --- |
| Luồng auth và route dễ bị lệch giữa frontend và backend | Giữ các biến môi trường và output triển khai nhất quán, rồi kiểm thử lại theo luồng public -> auth -> protected app |
| Realtime hoặc trạng thái đồng bộ có thể khó kiểm chứng | Dùng log, browser devtools và các bước xác nhận rõ ràng sau mỗi thay đổi |
| Deploy giữa các môi trường có thể sinh sai lệch | Dùng quy trình triển khai lặp lại và đối chiếu output trước khi viết phần mô tả cuối |
| Một số trải nghiệm local cần ổn định trước khi nối toàn bộ backend | Giữ mock-first cho các màn hình chưa cần live ngay, trong khi các luồng cốt lõi vẫn nối thật |

## 7. Kết quả đã đạt được

Lexi đã có một cấu trúc rõ ràng giữa backend, frontend và report site. Người đọc có thể nhìn thấy hệ thống đi từ vùng public sang vùng bảo vệ, từ xác thực sang ứng dụng, và từ ứng dụng sang dữ liệu một cách liền mạch. Các phần quan trọng như auth, profile và điều hướng chính đã đủ để mô tả Lexi như một sản phẩm có thể bàn giao, thay vì chỉ là một ý tưởng đang triển khai.

## 8. Trạng thái xác minh nhanh

| Tính năng | Trạng thái |
| --- | --- |
| Authentication | Đã nối thật với Cognito |
| Profile | Đã nối thật với backend |
| Onboarding | Đã có luồng bảo vệ và điều hướng |
| Speaking sessions | Đã có nền tảng kiến trúc và realtime hook |
| Flashcards | Một phần luồng vẫn mock-first ở local UX |
| Dashboard | Đã dùng trong luồng ứng dụng đã bảo vệ |

Chèn sơ đồ kiến trúc hoặc ảnh minh họa ngay sau bảng này nếu muốn làm rõ luồng public -> auth -> protected app shell -> onboarding guard -> dashboard.

Ở mức độ trình bày báo cáo, phần proposal này đóng vai trò khóa câu chuyện chung cho các phần còn lại: worklog sẽ kể tiến trình triển khai, workshop sẽ kể các mốc kỹ thuật có kiểm chứng, còn self-evaluation và feedback sẽ khép lại bằng góc nhìn cá nhân về quá trình thực tập.