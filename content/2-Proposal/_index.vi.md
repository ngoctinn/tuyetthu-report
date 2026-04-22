---
title: "Đề xuất dự án Lexi"
date: 2026-04-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Lưu ý:** Các thông tin dưới đây chỉ nhằm mục đích tham khảo, vui lòng **không sao chép nguyên văn** cho bài báo cáo của bạn kể cả warning này.
{{% /notice %}}

Phần này trình bày đề xuất Lexi theo cấu trúc proposal đầy đủ, để người đọc thấy rõ vấn đề, giải pháp, kiến trúc, rủi ro và giá trị mà dự án mang lại trong kỳ thực tập.

# Nền tảng Lexi
## Ứng dụng luyện nói tiếng Anh trên AWS Serverless với các luồng học tập cốt lõi

### 1. Tóm tắt dự án
Lexi là nền tảng web phục vụ người học tiếng Anh muốn luyện nói đều đặn, hoàn thành onboarding theo nhu cầu cá nhân, ôn lại từ vựng bằng flashcards và theo dõi tiến độ học trong cùng một hệ thống. Dự án kết hợp backend serverless trên AWS, frontend Next.js và report site Hugo để tạo ra một trải nghiệm học tập liên tục: tạo tài khoản, xác thực, vào onboarding, tham gia các phiên luyện nói, xem tiến độ trên profile và dashboard, rồi quay lại học tiếp với bối cảnh đã được lưu lại từ trước. Mục tiêu là xây dựng một sản phẩm rõ ràng, gọn và có thể mở rộng thay vì buộc người học phải ghép nhiều công cụ rời rạc.

### 2. Bối cảnh và giải pháp

#### Vấn đề hiện tại
Nhiều người học cần một môi trường đơn giản để luyện nói thường xuyên nhưng lại phải chuyển giữa nhiều màn hình hoặc nhiều ứng dụng khác nhau. Khi dữ liệu hồ sơ, tiến độ và nội dung học không nằm chung một hệ thống, trải nghiệm bị đứt đoạn và khó duy trì thói quen học tập.

#### Lexi giải quyết như thế nào?
Lexi tiếp cận bài toán này bằng kiến trúc AWS-native và App Router của Next.js:

- **Amazon Cognito** xử lý đăng nhập và định danh người dùng.
- **AWS Lambda** và **Amazon API Gateway** cung cấp các API cho profile và các luồng nghiệp vụ liên quan.
- **Amazon DynamoDB** lưu dữ liệu hồ sơ và trạng thái học tập.
- **AWS SAM** quản lý hạ tầng backend dưới dạng code.
- **Next.js** kết hợp server component, server action và client component để ghép trải nghiệm học tập trên frontend.

**Tính năng nổi bật:**

| Tính năng | Mô tả |
|-----------|-------|
| 🔐 Xác thực người dùng | Đăng nhập an toàn bằng Cognito và route guard |
| 👤 Quản lý hồ sơ | Xem và cập nhật thông tin cá nhân qua profile API |
| 🧭 Onboarding | Dẫn người dùng mới vào luồng khởi tạo phù hợp |
| 🗣️ Session | Hỗ trợ luồng luyện nói và lịch sử phiên |
| 🧠 Flashcards | Ôn tập từ vựng với cơ chế SRS |
| 📊 Dashboard & hồ sơ | Hiển thị streak, từ đã học, phiên gần nhất và trạng thái học tập |

#### Hiệu quả vận hành
Kiến trúc serverless giúp backend không cần máy chủ luôn bật, giảm chi phí duy trì và đơn giản hóa việc vận hành. Phần frontend được tách rõ khỏi lớp API, nên hệ thống dễ bảo trì và có thể mở rộng dần theo các module học tập mới.

### 3. Kiến trúc đã triển khai
Hệ thống đã triển khai dùng backend AWS serverless để xử lý logic chính và frontend Next.js để hiển thị trải nghiệm người học. Request đi theo chuỗi API Gateway -> Lambda handler -> controller -> use case -> repository -> DynamoDB. Ở phía frontend, các route bảo vệ kiểm tra phiên đăng nhập và profile trước khi người dùng đi vào khu vực ứng dụng chính.

![Kiến trúc backend Lexi](/images/2-Proposal/edge_architecture.jpeg)

![Kiến trúc nền tảng Lexi](/images/2-Proposal/platform_architecture.jpeg)

### Dịch vụ AWS sử dụng
- **Amazon API Gateway**: cung cấp endpoint cho frontend.
- **AWS Lambda**: chạy logic backend cho profile và các luồng liên quan.
- **Amazon Cognito**: xử lý xác thực và quản lý người dùng.
- **Amazon DynamoDB**: lưu trữ dữ liệu ứng dụng phía backend.
- **AWS SAM**: quản lý hạ tầng backend dưới dạng code.
- **AWS Amplify**: hỗ trợ cấu hình và tích hợp trải nghiệm frontend.

### Cấu trúc thành phần
- **Frontend**: `lexi-fe` cung cấp giao diện web với Next.js, React, App Router, `app`, `features`, `components` và `lib`.
- **Backend API**: `lexi-be` cung cấp các API cho profile, onboarding và các luồng liên quan.
- **Xác thực**: Cognito quản lý đăng nhập, token và trạng thái truy cập.
- **Lưu trữ dữ liệu**: DynamoDB giữ dữ liệu người dùng và dữ liệu phục vụ ứng dụng.
- **Mô hình triển khai**: backend được tổ chức bằng AWS serverless, frontend là ứng dụng web tách biệt nhưng kết nối chặt với API.

### 4. Triển khai kỹ thuật

#### Công nghệ sử dụng
- **Frontend:** Next.js, React, TypeScript, React Query, Zustand và tích hợp Amplify.
- **Backend:** AWS SAM, API Gateway, Lambda, DynamoDB và Cognito.
- **Kiến trúc mã nguồn:** `application`, `domain`, `interfaces`, `infrastructure`, `shared` ở backend; `app`, `features`, `components`, `contexts`, `data`, `pages`, `sections`, `utils` ở frontend.

#### Lộ trình phát triển
**Giai đoạn 1 — Nền tảng dự án**  
Khởi tạo repository, thống nhất stack, dựng backend/serverless foundation và khung frontend chính.

**Giai đoạn 2 — Xác thực & hồ sơ**  
Kết nối Cognito, hoàn thiện profile API, xây dựng guard cho route bảo vệ và luồng onboarding.

**Giai đoạn 3 — Trải nghiệm học tập**  
Triển khai session, flashcards, dashboard, profile và các màn hình phụ trợ để tạo luồng sử dụng xuyên suốt.

**Giai đoạn 4 — Ổn định & chốt báo cáo**  
Kiểm thử hợp đồng API, sửa lỗi tích hợp, hoàn thiện tài liệu và chuẩn hóa nội dung báo cáo Hugo.

### 5. Lộ trình và cột mốc
- Tuần 1-2: làm quen stack, thiết lập repository và xác định phạm vi.
- Tuần 3-4: dựng nền tảng backend và frontend chính.
- Tuần 5-6: hoàn thiện auth, profile và onboarding.
- Tuần 7-8: tích hợp các module học tập, kiểm thử và chốt báo cáo.

### 6. Đánh giá rủi ro & xử lý

| Rủi ro | Cách xử lý |
|--------|----------|
| **Route guard lệch trạng thái** | Đặt logic kiểm tra ở proxy và app layout, đồng bộ với profile. |
| **Auth/profile không nhất quán** | Chuẩn hóa DTO và server action, kiểm thử luồng GET/PATCH sớm. |
| **API contract thay đổi** | Giữ controller, use case và repository tách lớp, kiểm thử hợp đồng thường xuyên. |
| **Scope vượt quá thời gian** | Ưu tiên các luồng cốt lõi và hoãn các tính năng phụ chưa cần thiết. |

### 7. Kết quả kỳ vọng
- **Trải nghiệm**: người dùng đi từ đăng nhập tới khu vực chính chỉ qua một luồng rõ ràng và nhất quán.
- **Độ tin cậy**: profile, onboarding và route bảo vệ được đồng bộ, giảm lỗi trạng thái giữa frontend và backend.
- **Khả năng mở rộng**: kiến trúc theo lớp giúp bổ sung module học mới mà không phải viết lại toàn bộ hệ thống.
- **Khả năng bảo trì**: tách biệt rõ trách nhiệm giữa frontend, backend, auth và dữ liệu giúp codebase dễ duy trì hơn.

### 8. Bước tiếp theo
- Mở rộng thêm các module học tập và công cụ hỗ trợ người học.
- Cải thiện dashboard, profile, theo dõi tiến độ và các màn hình phụ trợ.
- Chuẩn hóa lại nội dung báo cáo song ngữ và rà soát liên kết/hình ảnh trước khi chốt nộp.
- Tiếp tục tinh chỉnh flashcards, session và các luồng liên quan để hoàn thiện trải nghiệm end-to-end.