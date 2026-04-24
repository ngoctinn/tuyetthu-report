# Checklist chỉnh sửa Guide Lexi theo từng file

## Mục tiêu

Chuyển guide sang trạng thái sẵn sàng biên soạn report cuối khi Lexi đã hoàn chỉnh. Mỗi file bên dưới có checklist riêng để sửa nội dung, chuẩn hóa ngôn ngữ, và chừa chỗ cho ảnh, log, output sau này.

## Nguyên tắc chung

- [ ] Dùng giọng quá khứ và khẳng định trong toàn bộ guide.
- [ ] Giữ mỗi file đúng vai trò của nó.
- [ ] Chừa placeholder rõ ràng cho ảnh, log, output tại checkpoint quan trọng.
- [ ] Dùng tên dịch vụ, luồng và tài nguyên thống nhất.
- [ ] Rà soát link, heading và tên file để tránh lệch cây nội dung.

## Checklist theo file

### [content/0-Guide/_index.vi.md](../content/0-Guide/_index.vi.md)

- [ ] Rút gọn mở đầu thành hướng dẫn tổng quát, nêu rõ guide phục vụ report cuối của Lexi.
- [ ] Liệt kê 6 nhánh chính của guide theo đúng vai trò: Worklog, Proposal, Events, Workshop, Self-evaluation, Feedback.
- [ ] Thêm một đoạn nhắc người viết luôn chừa chỗ cho ảnh, log, output ở các checkpoint.
- [ ] Đồng bộ cách gọi tên `lexi-be`, `lexi-fe`, `lexi-report` với toàn bộ guide.

### [content/0-Guide/1-Worklog/_index.vi.md](../content/0-Guide/1-Worklog/_index.vi.md)

- [ ] Chốt lại mạch 8 tuần theo trình tự: nền tảng -> hạ tầng -> backend -> frontend -> kiểm thử -> cleanup.
- [ ] Giữ lời nhắc rằng mỗi tuần phải có học AWS, áp dụng vào Lexi, và kết quả kiểm chứng.
- [ ] Thêm hướng dẫn rõ ràng về chỗ chèn ảnh, log, output ngay sau từng mốc hoàn tất.
- [ ] Đồng bộ cách mô tả đầu ra của mỗi tuần theo hướng Lexi đã tiến thêm một bước cụ thể.

### [content/0-Guide/1-Worklog/1.1-Week1/_index.vi.md](../content/0-Guide/1-Worklog/1.1-Week1/_index.vi.md)

- [ ] Giữ trọng tâm vào setup môi trường, IAM, CLI, CloudShell, MFA, profile local, Python 3.12 và Node.js 20+.
- [ ] Nêu rõ tuần này là nền cho `lexi-be`, `lexi-fe`, `lexi-report`.
- [ ] Chừa chỗ cho ảnh hoặc output xác nhận workspace đã sẵn sàng.
- [ ] Chốt kết quả theo trạng thái tài khoản, quyền truy cập và môi trường đã kiểm tra xong.

### [content/0-Guide/1-Worklog/1.2-Week2/_index.vi.md](../content/0-Guide/1-Worklog/1.2-Week2/_index.vi.md)

- [ ] Bổ sung hoặc giữ trọng tâm vào S3, EC2, CloudWatch và IAM policy.
- [ ] Nối các thực hành đó với lưu trữ artifact, theo dõi log và quyền tối thiểu của Lexi.
- [ ] Chừa chỗ cho ảnh bucket, log, hoặc kiểm chứng truy cập.
- [ ] Chốt câu kết quả bằng tác động thật lên kiến trúc vận hành của Lexi.

### [content/0-Guide/1-Worklog/1.3-Week3/_index.vi.md](../content/0-Guide/1-Worklog/1.3-Week3/_index.vi.md)

- [ ] Nhấn mạnh VPC, subnet, security group, route table và internet gateway.
- [ ] Diễn giải bài học tuần này thành tư duy kiến trúc cho backend, frontend và dữ liệu của Lexi.
- [ ] Chừa chỗ cho sơ đồ, ảnh lab, hoặc ghi chú kiểm chứng mạng.
- [ ] Chốt kết quả bằng việc cho thấy đã chuyển từ học dịch vụ sang hiểu hạ tầng.

### [content/0-Guide/1-Worklog/1.4-Week4/_index.vi.md](../content/0-Guide/1-Worklog/1.4-Week4/_index.vi.md)

- [ ] Viết rõ phần cân nhắc và chọn lựa kiến trúc, thay vì chỉ mô tả thao tác.
- [ ] Giải thích mối liên hệ giữa EC2/RDS và hướng serverless của Lexi.
- [ ] Chừa chỗ cho sơ đồ kiến trúc và phần so sánh trade-off.
- [ ] Chốt lại luồng public marketing -> auth -> protected app -> onboarding guard -> dashboard.

### [content/0-Guide/1-Worklog/1.5-Week5/_index.vi.md](../content/0-Guide/1-Worklog/1.5-Week5/_index.vi.md)

- [ ] Ghi rõ Lambda, API Gateway, DynamoDB, SAM, CloudWatch logs và các output deploy.
- [ ] Nối request flow và data flow vào các API nền tảng của Lexi.
- [ ] Chừa chỗ cho log deploy, output stack, và kiểm chứng persistence.
- [ ] Chốt kết quả theo hướng backend đã trở thành hợp đồng thật cho frontend.

### [content/0-Guide/1-Worklog/1.6-Week6/_index.vi.md](../content/0-Guide/1-Worklog/1.6-Week6/_index.vi.md)

- [ ] Mô tả rõ luồng nối frontend với backend thật, nhất là auth, profile và onboarding.
- [ ] Nhắc đúng các biến môi trường frontend cần dùng và vị trí của chúng trong flow.
- [ ] Chừa chỗ cho ảnh trình duyệt, log request, hoặc output xác nhận UI gọi backend đúng.
- [ ] Chốt kết quả theo trạng thái hệ thống liền mạch giữa frontend và backend.

### [content/0-Guide/1-Worklog/1.7-Week7/_index.vi.md](../content/0-Guide/1-Worklog/1.7-Week7/_index.vi.md)

- [ ] Tập trung vào kiểm thử, tối ưu và sửa lỗi thực tế.
- [ ] Ghi rõ quy trình phát hiện -> chẩn đoán -> sửa -> xác nhận lại.
- [ ] Chừa chỗ cho CloudWatch logs, browser devtools, hoặc dấu hiệu debug.
- [ ] Chốt phần kết quả bằng mức độ ổn định sau khi sửa.

### [content/0-Guide/1-Worklog/1.8-Week8/_index.vi.md](../content/0-Guide/1-Worklog/1.8-Week8/_index.vi.md)

- [ ] Chốt deployment cuối, cleanup và handover readiness.
- [ ] Nêu rõ các output cuối và artefact cần dọn hoặc giữ lại.
- [ ] Chừa chỗ cho ảnh trạng thái cuối, log verify, và ghi chú bàn giao.
- [ ] Kết bằng trạng thái sẵn sàng nộp của toàn bộ Lexi.

### [content/0-Guide/2-Proposal/_index.vi.md](../content/0-Guide/2-Proposal/_index.vi.md)

- [ ] Viết lại theo giọng mô tả một hệ thống đã hoàn thiện.
- [ ] Giữ bố cục: tóm tắt, bối cảnh, giải pháp, kiến trúc, quyết định kỹ thuật, rủi ro, kết quả.
- [ ] Chừa chỗ cho sơ đồ kiến trúc, bảng dịch vụ và ảnh minh họa.
- [ ] Chốt để người đọc hiểu Lexi là gì, hoạt động ra sao, và vì sao kiến trúc đó được chọn.

### [content/0-Guide/3-EventParticipated/_index.vi.md](../content/0-Guide/3-EventParticipated/_index.vi.md)

- [ ] Giữ tối đa một hoặc vài sự kiện có giá trị thật sự cho quá trình thực tập.
- [ ] Nêu rõ bài học rút ra và cách bài học đó hỗ trợ công việc với Lexi.
- [ ] Chừa chỗ cho ảnh sự kiện, ghi chú tham dự và tài liệu liên quan.
- [ ] Tránh biến phần này thành tường thuật hội thảo thuần túy.

### [content/0-Guide/4-Workshop/_index.vi.md](../content/0-Guide/4-Workshop/_index.vi.md)

- [ ] Giữ đúng chuỗi delivery: overview -> prerequisite -> backend deployment -> frontend integration -> policy -> cleanup.
- [ ] Đặt một chuẩn chung cho mỗi mục con: bước thực hiện, kết quả kiểm chứng, bằng chứng đi kèm.
- [ ] Chừa chỗ cho ảnh deploy, log test, output API, output auth, output data.
- [ ] Rà lại tên file, đường dẫn và chính tả để toàn bộ cây workshop nhất quán.

### [content/0-Guide/4-Workshop/4.1-Workshop-overview/_index.vi.md](../content/0-Guide/4-Workshop/4.1-Workshop-overview/_index.vi.md)

- [ ] Rút gọn phần tổng quan và chỉ giữ các checkpoint chính của toàn bộ workshop.
- [ ] Nhấn mạnh output dùng lại như ApiUrl, WebSocketUrl, UserPoolId, UserPoolClientId.
- [ ] Chừa chỗ cho sơ đồ tổng quan hoặc ảnh dẫn nhập.
- [ ] Không lặp chi tiết của các mục con.

### [content/0-Guide/4-Workshop/4.2-Prerequisite/_index.vi.md](../content/0-Guide/4-Workshop/4.2-Prerequisite/_index.vi.md)

- [ ] Chốt danh sách công cụ và quyền truy cập cần có trước khi triển khai.
- [ ] Nhấn mạnh bước xác minh thay vì chỉ liệt kê cài đặt.
- [ ] Chừa chỗ cho ảnh hoặc output xác nhận môi trường sẵn sàng.
- [ ] Giữ giọng hướng dẫn ngắn gọn, kỹ thuật, trực tiếp.

### [content/0-Guide/4-Workshop/4.3-Backend-deployment/_index.vi.md](../content/0-Guide/4-Workshop/4.3-Backend-deployment/_index.vi.md)

- [ ] Gắn chặt backend deployment với output phục vụ frontend.
- [ ] Chốt lại luồng deploy -> verify -> test API -> log -> persistence.
- [ ] Chừa chỗ cho ảnh stack, output deploy, và kiểm chứng runtime.
- [ ] Giữ ngôn ngữ xác nhận backend đã sẵn sàng.

### [content/0-Guide/4-Workshop/4.3-Backend-deployment/4.3.1-deploy-backend-stack/_index.vi.md](../content/0-Guide/4-Workshop/4.3-Backend-deployment/4.3.1-deploy-backend-stack/_index.vi.md)

- [ ] Ghi rõ bước build/deploy stack và các resource được tạo.
- [ ] Liệt kê output quan trọng để frontend dùng lại.
- [ ] Chừa chỗ cho ảnh hoặc log deploy thành công.
- [ ] Kết lại bằng trạng thái backend đã sẵn sàng.

### [content/0-Guide/4-Workshop/4.3-Backend-deployment/4.3.2-test-backend-api/_index.vi.md](../content/0-Guide/4-Workshop/4.3-Backend-deployment/4.3.2-test-backend-api/_index.vi.md)

- [ ] Viết theo thứ tự request -> response -> log -> persistence.
- [ ] Chốt các endpoint thật của Lexi và cách xác nhận chúng.
- [ ] Chừa chỗ cho ảnh request test, output response, hoặc log backend.
- [ ] Kết bằng xác nhận backend hoạt động đúng contract.

### [content/0-Guide/4-Workshop/4.4-Frontend-integration/_index.vi.md](../content/0-Guide/4-Workshop/4.4-Frontend-integration/_index.vi.md)

- [ ] Giữ trọng tâm vào luồng user public -> auth -> protected app -> onboarding guard -> dashboard.
- [ ] Nối các phần chuẩn bị frontend, auth, app shell và kiểm thử trình duyệt thành một mạch.
- [ ] Chừa chỗ cho ảnh giao diện và output kiểm thử người dùng.
- [ ] Kết lại bằng trạng thái frontend đã gắn với backend thật.

### [content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.1-prepare/_index.vi.md](../content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.1-prepare/_index.vi.md)

- [ ] Map output backend sang biến môi trường frontend.
- [ ] Chốt bước chạy local và xác nhận config đã nhận đúng.
- [ ] Chừa chỗ cho ảnh env, output build, hoặc màn hình khởi động.
- [ ] Kết bằng trạng thái frontend sẵn sàng tích hợp.

### [content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.2-connect-authentication-and-app-layout/_index.vi.md](../content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.2-connect-authentication-and-app-layout/_index.vi.md)

- [ ] Mô tả rõ luồng login, logout, redirect và route guard.
- [ ] Chốt trạng thái public/protected của app shell.
- [ ] Chừa chỗ cho ảnh màn hình đăng nhập hoặc route bảo vệ.
- [ ] Kết bằng việc xác nhận app layout và auth đã gắn với nhau.

### [content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.3-verify-frontend-api-flow/_index.vi.md](../content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.3-verify-frontend-api-flow/_index.vi.md)

- [ ] Ghi rõ màn hình nào kích hoạt request và UI thay đổi thế nào sau response.
- [ ] Đối chiếu response với backend/database.
- [ ] Chừa chỗ cho ảnh request trên trình duyệt hoặc output devtools.
- [ ] Kết lại bằng xác nhận luồng dữ liệu thật đã chạy qua frontend.

### [content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.4-end-to-end-browser-check/_index.vi.md](../content/0-Guide/4-Workshop/4.4-Frontend-integration/4.4.4-end-to-end-browser-check/_index.vi.md)

- [ ] Viết theo kịch bản end-to-end từ public pages đến màn hình cuối.
- [ ] Xác nhận auth state, route protection và dữ liệu hiển thị đúng.
- [ ] Chừa chỗ cho ảnh chụp trình duyệt hoặc dấu hiệu bước cuối.
- [ ] Kết bằng bằng chứng hệ thống đã sẵn sàng bàn giao.

### [content/0-Guide/4-Workshop/4.5-Policy/_index.vi.md](../content/0-Guide/4-Workshop/4.5-Policy/_index.vi.md)

- [ ] Mô tả thiết kế quyền truy cập theo hướng least privilege.
- [ ] Thêm phép thử allowed/denied để chứng minh policy hoạt động.
- [ ] Chừa chỗ cho sơ đồ policy hoặc ảnh test quyền.
- [ ] Kết bằng việc nêu rõ policy bảo vệ cái gì trong Lexi.

### [content/0-Guide/4-Workshop/4.6-Cleanup/_index.vi.md](../content/0-Guide/4-Workshop/4.6-Cleanup/_index.vi.md)

- [ ] Chốt final verification trước khi dọn.
- [ ] Liệt kê rõ cleanup steps và thứ tự xóa tài nguyên.
- [ ] Chừa chỗ cho ảnh trước/sau cleanup hoặc log xác nhận.
- [ ] Kết bằng trạng thái bàn giao cuối cùng của hệ thống.

### [content/0-Guide/4-Workshop/4.7-S3-vpc/_index.vi.md](../content/0-Guide/4-Workshop/4.7-S3-vpc/_index.vi.md)

- [ ] Nhấn mạnh đây là nhánh tư duy về private access và network path.
- [ ] Giữ trọng tâm vào S3 gateway endpoint và cách nó thay đổi đường đi truy cập.
- [ ] Chừa chỗ cho sơ đồ network hoặc ảnh kiểm thử endpoint.
- [ ] Tránh viết như một cấu hình rời rạc.

### [content/0-Guide/4-Workshop/4.7-S3-vpc/4.7.1-create-gwe/_index.vi.md](../content/0-Guide/4-Workshop/4.7-S3-vpc/4.7.1-create-gwe/_index.vi.md)

- [ ] Ghi rõ tạo gateway endpoint và gắn route table nào.
- [ ] Nêu tác động lên network path thay vì chỉ mô tả thao tác.
- [ ] Chừa chỗ cho ảnh cấu hình endpoint hoặc route table.
- [ ] Kết bằng trạng thái endpoint sẵn sàng.

### [content/0-Guide/4-Workshop/4.7-S3-vpc/4.7.2-test-gwe/_index.vi.md](../content/0-Guide/4-Workshop/4.7-S3-vpc/4.7.2-test-gwe/_index.vi.md)

- [ ] Viết theo phép thử trước/sau khi gắn endpoint.
- [ ] Nêu rõ dấu hiệu thành công của truy cập S3 qua private path.
- [ ] Chừa chỗ cho ảnh hoặc output kiểm thử.
- [ ] Kết bằng xác nhận endpoint hoạt động thật.

### [content/0-Guide/4-Workshop/4.8-S3-onprem/_index.vi.md](../content/0-Guide/4-Workshop/4.8-S3-onprem/_index.vi.md)

- [ ] Giữ vai trò là nhánh mô phỏng private connectivity và DNS.
- [ ] Chỉ ra đây là bài học hỗ trợ tư duy triển khai cho Lexi.
- [ ] Chừa chỗ cho ảnh hoặc ghi chú về name resolution và endpoint.
- [ ] Không để phần này lấn sang luồng chính của workshop.

### [content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.1-prepare/_index.vi.md](../content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.1-prepare/_index.vi.md)

- [ ] Chuẩn bị host test và các prerequisite mạng.
- [ ] Xác nhận môi trường mô phỏng sẵn sàng trước khi tạo endpoint.
- [ ] Chừa chỗ cho ảnh prerequisite hoặc trạng thái host.
- [ ] Kết bằng việc chốt điều kiện đầu vào đã đạt.

### [content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.2-create-interface-endpoint/_index.vi.md](../content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.2-create-interface-endpoint/_index.vi.md)

- [ ] Mô tả tạo interface endpoint và bật private DNS.
- [ ] Nêu rõ security group hoặc DNS nào điều khiển kết nối.
- [ ] Chừa chỗ cho ảnh cấu hình endpoint.
- [ ] Kết bằng trạng thái kết nối riêng đã được thiết lập.

### [content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.3-test-endpoint/_index.vi.md](../content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.3-test-endpoint/_index.vi.md)

- [ ] Viết rõ thao tác kiểm thử từ host mô phỏng.
- [ ] So sánh kết quả thành công và thất bại nếu có.
- [ ] Chừa chỗ cho ảnh hoặc output test endpoint.
- [ ] Kết bằng bằng chứng endpoint hoạt động đúng.

### [content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.4-dns-simulation/_index.vi.md](../content/0-Guide/4-Workshop/4.8-S3-onprem/4.8.4-dns-simulation/_index.vi.md)

- [ ] Giải thích vai trò của DNS trong private connectivity.
- [ ] So sánh trước/sau khi bật private DNS.
- [ ] Chừa chỗ cho ảnh đổi cấu hình DNS hoặc dấu hiệu name resolution.
- [ ] Kết bằng nhận định về tác động của DNS lên truy cập tài nguyên.

### [content/0-Guide/5-Self-evaluation/_index.vi.md](../content/0-Guide/5-Self-evaluation/_index.vi.md)

- [ ] Gắn từng tiêu chí với một ví dụ thật từ Lexi.
- [ ] Giữ điểm số khớp với phần nhận xét.
- [ ] Chừa chỗ cho bảng đánh giá và ảnh minh họa nếu cần.
- [ ] Kết bằng bài học lớn nhất và hướng cải thiện tiếp theo.

### [content/0-Guide/6-Feedback/_index.vi.md](../content/0-Guide/6-Feedback/_index.vi.md)

- [ ] Giữ trọng tâm vào trải nghiệm thực tập và môi trường làm việc.
- [ ] Nêu điều hài lòng nhất và điều cần cải thiện nhất.
- [ ] Chừa chỗ cho ghi chú phản hồi hoặc ảnh minh họa.
- [ ] Không đi sâu kỹ thuật của Lexi trong phần này.

## Thứ tự chỉnh sửa

1. Chỉnh [content/0-Guide/1-Worklog/_index.vi.md](../content/0-Guide/1-Worklog/_index.vi.md) và toàn bộ các tuần trước vì đây là trục thời gian chính.
2. Chỉnh [content/0-Guide/4-Workshop/_index.vi.md](../content/0-Guide/4-Workshop/_index.vi.md) và toàn bộ các mục con vì đây là trục kỹ thuật chính.
3. Chỉnh [content/0-Guide/2-Proposal/_index.vi.md](../content/0-Guide/2-Proposal/_index.vi.md) để chốt câu chuyện tổng thể.
4. Chỉnh [content/0-Guide/5-Self-evaluation/_index.vi.md](../content/0-Guide/5-Self-evaluation/_index.vi.md) và [content/0-Guide/6-Feedback/_index.vi.md](../content/0-Guide/6-Feedback/_index.vi.md) để đồng bộ phần phản tỉnh.
5. Chỉnh [content/0-Guide/3-EventParticipated/_index.vi.md](../content/0-Guide/3-EventParticipated/_index.vi.md) sau cùng để giữ vai trò bổ trợ.
6. Rà soát lại toàn bộ link, heading, placeholder và giọng văn ở lần cuối.

## Tiêu chí hoàn tất

- [ ] Mỗi file đã có checklist chỉnh sửa rõ ràng.
- [ ] Các placeholder ảnh, log, output đã được chừa đúng chỗ.
- [ ] Giọng văn trong guide nhất quán với trạng thái Lexi đã hoàn chỉnh.
- [ ] Không còn chỗ nào làm lệch vai trò giữa các phần.
- [ ] Toàn bộ đường dẫn và tên file được ghi đúng, thống nhất.
