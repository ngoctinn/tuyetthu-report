# Checklist hành động viết Lexi Report

## Mục tiêu

Biến bộ guide Lexi và các báo cáo tham chiếu thành một report cuối hoàn chỉnh, nhất quán về cấu trúc, câu chuyện, bằng chứng và giọng văn. File này là danh sách hành động thực thi, không phải tài liệu mô tả lại nội dung.

## Quy tắc khi làm theo checklist

- [ ] Dùng guide Lexi làm nguồn dẫn đường cho nội dung, dùng NutriTrack report chỉ để tham khảo nhịp trình bày, cách chia mục và độ dài từng phần.
- [ ] Mọi khẳng định về Lexi phải có bằng chứng thật từ repository, output deploy, screenshot, log hoặc tài liệu nội bộ.
- [ ] Mỗi section phải được viết theo thì quá khứ và giọng khẳng định.
- [ ] Không sao chép nguyên văn nội dung mẫu; chỉ giữ cấu trúc và cách tổ chức nếu phù hợp.
- [ ] Mỗi checkpoint kỹ thuật phải có ít nhất một ảnh, log, output hoặc kiểm chứng tương đương đặt ngay sau bước đó.
- [ ] Luôn giữ nhất quán tên gọi `lexi-be`, `lexi-fe`, `lexi-report`, `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`.

## 1. Khóa phạm vi và bản đồ bằng chứng

- [ ] Mở toàn bộ guide trong `content/0-Guide` và xác nhận phạm vi của từng phần: Worklog, Proposal, Events, Workshop, Self-evaluation, Feedback.
- [ ] Liệt kê các file đích cần hoàn thiện trong `content/`: `1-Worklog`, `2-Proposal`, `3-EventParticipated`, `4-Workshop`, `5-Self-evaluation`, `6-Feedback`.
- [ ] Tạo một bản đồ bằng chứng sơ bộ cho từng phần: repository nào, file nào, screenshot nào, log nào, output nào sẽ được dùng.
- [ ] Chốt lại mốc thời gian thực tập và đảm bảo mọi phần đều khớp cùng một timeline.
- [ ] Xác định event chính sẽ giữ lại trong report để tránh dàn trải.
- [ ] Ghi lại danh sách các chỗ dễ bị sót hoặc bị lẫn với NutriTrack để rà sau cùng.
- [ ] Chốt các nguyên tắc dùng NutriTrack: chỉ tham khảo nhịp kể, bố cục và độ rõ ràng; không bê nội dung chuyên môn của NutriTrack sang Lexi.

## 2. Hoàn thiện Proposal

- [ ] Rà lại `content/2-Proposal/_index.vi.md` để chắc chắn nó kể câu chuyện của một sản phẩm đã hoàn thiện, không còn là bản kế hoạch.
- [ ] Viết phần tóm tắt dự án theo hướng Lexi là hệ thống học tiếng Anh cá nhân hóa, có backend, frontend và report site riêng.
- [ ] Viết bối cảnh và vấn đề cần giải quyết: học tập cá nhân hóa, lưu trạng thái, speaking sessions, flashcards, onboarding, auth, progress tracking.
- [ ] Mô tả giải pháp Lexi bằng ngôn ngữ rõ ràng, gắn với các thành phần thật của dự án.
- [ ] Trình bày kiến trúc hệ thống và luồng người dùng: public marketing -> auth -> protected app shell -> onboarding guard -> dashboard.
- [ ] Ghi rõ stack backend, frontend và report site, bao gồm các công nghệ thật đang dùng.
- [ ] Viết phần quyết định kỹ thuật, rủi ro và cách xử lý theo đúng thực tế của Lexi.
- [ ] Chèn sơ đồ kiến trúc, bảng dịch vụ hoặc ảnh minh họa ngay sau đoạn mô tả liên quan.
- [ ] Rà lại để không có số liệu hay tính năng nào vượt quá mức đã hoàn thiện.
- [ ] Kết thúc Proposal bằng một đoạn kết quả đã đạt được, giúp người đọc hiểu Lexi hoạt động như thế nào và vì sao kiến trúc đó được chọn.

## 3. Hoàn thiện Events

- [ ] Chọn một sự kiện chính có giá trị thật cho quá trình thực tập và gắn được trực tiếp với Lexi.
- [ ] Rà lại `content/3-EventParticipated/_index.vi.md` và trang sự kiện con để bảo đảm chỉ giữ nội dung liên quan nhất.
- [ ] Viết phần mở đầu ngắn gọn: tên sự kiện, thời gian, địa điểm, vai trò tham dự.
- [ ] Tóm tắt nội dung chính của sự kiện theo thứ tự hợp lý, tránh kể lan man.
- [ ] Chọn ra các bài học có thể áp dụng trực tiếp vào `lexi-be`, `lexi-fe`, workflow triển khai hoặc tư duy cloud/security.
- [ ] Chèn ảnh sự kiện hoặc ảnh phiên quan trọng ngay sau đoạn mở đầu hoặc sau từng mốc cần minh họa.
- [ ] Kết thúc bằng một đoạn chốt giá trị học được và liên hệ trực tiếp sang Lexi hoặc kỹ năng thực tập.
- [ ] Loại bỏ mọi chi tiết chỉ để “đủ trang” nhưng không tạo ra giá trị áp dụng thật.

## 4. Hoàn thiện Worklog 8 tuần

### 4.1 Khung chung cho toàn bộ Worklog

- [ ] Rà `content/1-Worklog/_index.vi.md` để giữ đúng nhịp 8 tuần, không mở rộng sang 12 tuần.
- [ ] Bảo đảm mỗi tuần có đủ 5 phần: mục tiêu, bảng công việc theo ngày, kết quả đạt được, thách thức và bài học kinh nghiệm, kế hoạch tuần tiếp theo.
- [ ] Với mỗi tuần, xác định rõ phần nào là học AWS, phần nào là áp dụng vào Lexi, và phần nào là kiểm chứng thực tế.
- [ ] Bổ sung ảnh, log hoặc output ngay sau từng checkpoint thay vì dồn xuống cuối bài.
- [ ] Mọi kết quả mỗi tuần phải trả lời được câu hỏi: Lexi đã tiến thêm một bước cụ thể nào?

### 4.2 Week 1

- [ ] Viết tuần 1 theo trọng tâm setup môi trường, IAM, CloudShell, profile local, Python 3.12 và Node.js 20+.
- [ ] Ghi rõ tuần này là nền cho `lexi-be`, `lexi-fe` và `lexi-report`.
- [ ] Mô tả các hoạt động khởi tạo workspace, quyền truy cập và cấu hình tài khoản.
- [ ] Chừa chỗ cho ảnh hoặc output xác nhận môi trường đã sẵn sàng.
- [ ] Kết tuần bằng trạng thái tài khoản, quyền và môi trường đã kiểm tra xong.

### 4.3 Week 2

- [ ] Ghi tuần 2 xoay quanh S3, EC2, CloudWatch và IAM policy.
- [ ] Nối các thực hành này với lưu trữ artifact, logging và nguyên tắc least privilege của Lexi.
- [ ] Chốt rõ những gì đã kiểm thử và kết quả ra sao.
- [ ] Chèn ảnh bucket, log hoặc output xác nhận quyền truy cập.
- [ ] Kết tuần bằng tác động thật lên khả năng vận hành của Lexi.

### 4.4 Week 3

- [ ] Viết tuần 3 về VPC, subnet, route table, security group, internet gateway và NAT.
- [ ] Giải thích bài học hạ tầng này hỗ trợ tư duy backend, frontend và dữ liệu của Lexi như thế nào.
- [ ] Chèn sơ đồ mạng, ảnh lab hoặc ghi chú kiểm chứng mạng ngay sau phần liên quan.
- [ ] Kết tuần bằng việc thể hiện đã chuyển từ học dịch vụ sang hiểu hạ tầng.

### 4.5 Week 4

- [ ] Viết tuần 4 theo hướng phân tích kiến trúc và trade-off, không chỉ mô tả thao tác.
- [ ] Giải thích vì sao Lexi đi theo hướng serverless và cách nó so với mô hình EC2/RDS.
- [ ] Trình bày luồng public marketing -> auth -> protected app -> onboarding guard -> dashboard.
- [ ] Chèn sơ đồ kiến trúc và phần so sánh quyết định kỹ thuật.
- [ ] Kết tuần bằng một đoạn cho thấy tư duy kiến trúc đã chín hơn.

### 4.6 Week 5

- [ ] Viết tuần 5 về Lambda, API Gateway, DynamoDB, SAM, CloudWatch logs và output deploy.
- [ ] Nối request flow và data flow vào các API nền tảng của Lexi.
- [ ] Mô tả rõ những gì đã deploy, những output nào được dùng lại và những gì đã kiểm chứng được.
- [ ] Chèn log deploy, output stack và bằng chứng persistence.
- [ ] Kết tuần bằng việc chứng minh backend đã trở thành hợp đồng thật cho frontend.

### 4.7 Week 6

- [ ] Viết tuần 6 về frontend integration, auth, profile, onboarding và biến môi trường.
- [ ] Mô tả rõ cách frontend kết nối backend thật và cách xác thực được luồng này.
- [ ] Nêu đúng các biến môi trường frontend cần dùng và vai trò của chúng trong flow.
- [ ] Chèn ảnh giao diện, log request hoặc output xác nhận UI gọi backend đúng.
- [ ] Kết tuần bằng trạng thái hệ thống liền mạch giữa frontend và backend.

### 4.8 Week 7

- [ ] Viết tuần 7 theo trọng tâm kiểm thử, tối ưu và sửa lỗi thực tế.
- [ ] Ghi rõ quy trình phát hiện -> chẩn đoán -> sửa -> xác nhận lại.
- [ ] Dùng CloudWatch logs, browser devtools hoặc dấu hiệu debug để làm bằng chứng.
- [ ] Chốt phần kết quả bằng mức độ ổn định sau khi sửa.
- [ ] Không mô tả bug chung chung; luôn gắn với hành động khắc phục cụ thể.

### 4.9 Week 8

- [ ] Viết tuần 8 về deployment cuối, cleanup và handover readiness.
- [ ] Nêu rõ các output cuối, artifact cần dọn và trạng thái bàn giao.
- [ ] Chèn ảnh trạng thái cuối, log verify và ghi chú bàn giao.
- [ ] Kết bằng trạng thái sẵn sàng nộp của toàn bộ Lexi.
- [ ] Kiểm tra lại để chắc chắn tuần 8 có cảm giác là mốc kết thúc thật chứ không phải một tuần học tiếp theo.

## 5. Hoàn thiện Workshop

### 5.1 Khung chung cho Workshop

- [ ] Giữ chuỗi delivery đúng thứ tự: overview -> prerequisite -> backend deployment -> frontend integration -> policy -> cleanup.
- [ ] Rà tất cả file trong `content/4-Workshop` để bảo đảm tên file, đường dẫn và chính tả nhất quán.
- [ ] Với mỗi mục, ghi rõ bước thực hiện, checkpoint kiểm chứng và bằng chứng đi kèm.
- [ ] Chèn ảnh deploy, log test, output API, output auth hoặc output data ngay sau bước liên quan.
- [ ] Mỗi mục phải đọc như một mốc delivery đã kiểm chứng xong.

### 5.2 4.1 Workshop overview

- [ ] Rút gọn phần tổng quan và chỉ giữ các checkpoint chính của toàn bộ workshop.
- [ ] Nhấn mạnh các output dùng lại như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`.
- [ ] Chèn sơ đồ tổng quan hoặc ảnh dẫn nhập nếu có.
- [ ] Không lặp lại chi tiết của các mục con.

### 5.3 4.2 Prerequisite

- [ ] Chốt danh sách công cụ, quyền truy cập và môi trường cần có trước khi triển khai.
- [ ] Nhấn mạnh bước xác minh thay vì chỉ liệt kê cài đặt.
- [ ] Chừa chỗ cho ảnh hoặc output xác nhận môi trường sẵn sàng.
- [ ] Giữ giọng hướng dẫn ngắn gọn, kỹ thuật, trực tiếp.

### 5.4 4.3 Backend deployment

- [ ] Gắn chặt phần backend deployment với output phục vụ frontend.
- [ ] Chốt lại luồng deploy -> verify -> test API -> log -> persistence.
- [ ] Chừa chỗ cho ảnh stack, output deploy và kiểm chứng runtime.
- [ ] Giữ ngôn ngữ xác nhận backend đã sẵn sàng.

#### 5.4.1 4.3.1 deploy backend stack

- [ ] Ghi rõ bước build/deploy stack và các resource được tạo.
- [ ] Liệt kê output quan trọng để frontend dùng lại.
- [ ] Chèn ảnh hoặc log deploy thành công.
- [ ] Kết bằng trạng thái backend đã sẵn sàng.

#### 5.4.2 4.3.2 test backend API

- [ ] Viết theo thứ tự request -> response -> log -> persistence.
- [ ] Chốt các endpoint thật của Lexi và cách xác nhận chúng.
- [ ] Chèn ảnh request test, output response hoặc log backend.
- [ ] Kết bằng xác nhận backend hoạt động đúng contract.

### 5.5 4.4 Frontend integration

- [ ] Giữ trọng tâm vào luồng user public -> auth -> protected app -> onboarding guard -> dashboard.
- [ ] Nối các phần chuẩn bị frontend, auth, app shell và kiểm thử trình duyệt thành một mạch.
- [ ] Chèn ảnh giao diện và output kiểm thử người dùng.
- [ ] Kết lại bằng trạng thái frontend đã gắn với backend thật.

#### 5.5.1 4.4.1 prepare

- [ ] Map output backend sang biến môi trường frontend.
- [ ] Chốt bước chạy local và xác nhận config đã nhận đúng.
- [ ] Chèn ảnh env, output build hoặc màn hình khởi động.
- [ ] Kết bằng trạng thái frontend sẵn sàng tích hợp.

#### 5.5.2 4.4.2 connect authentication and app layout

- [ ] Mô tả rõ luồng login, logout, redirect và route guard.
- [ ] Chốt trạng thái public/protected của app shell.
- [ ] Chèn ảnh màn hình đăng nhập hoặc route bảo vệ.
- [ ] Kết bằng việc xác nhận app layout và auth đã gắn với nhau.

#### 5.5.3 4.4.3 verify frontend API flow

- [ ] Ghi rõ màn hình nào kích hoạt request và UI thay đổi thế nào sau response.
- [ ] Đối chiếu response với backend và dữ liệu lưu trữ.
- [ ] Chèn ảnh request trên trình duyệt hoặc output devtools.
- [ ] Kết lại bằng xác nhận luồng dữ liệu thật đã chạy qua frontend.

#### 5.5.4 4.4.4 end-to-end browser check

- [ ] Viết theo kịch bản end-to-end từ public pages đến màn hình cuối.
- [ ] Xác nhận auth state, route protection và dữ liệu hiển thị đúng.
- [ ] Chèn ảnh chụp trình duyệt hoặc dấu hiệu bước cuối.
- [ ] Kết bằng bằng chứng hệ thống đã sẵn sàng bàn giao.

### 5.6 4.5 Policy

- [ ] Mô tả thiết kế quyền truy cập theo hướng least privilege.
- [ ] Thêm phép thử allowed/denied để chứng minh policy hoạt động.
- [ ] Chèn sơ đồ policy hoặc ảnh test quyền.
- [ ] Kết bằng việc nêu rõ policy bảo vệ cái gì trong Lexi.

### 5.7 4.6 Cleanup

- [ ] Chốt final verification trước khi dọn.
- [ ] Liệt kê rõ cleanup steps và thứ tự xóa tài nguyên.
- [ ] Chèn ảnh trước/sau cleanup hoặc log xác nhận.
- [ ] Kết bằng trạng thái bàn giao cuối cùng của hệ thống.

### 5.8 4.7 S3-vpc

- [ ] Nhấn mạnh đây là nhánh tư duy về private access và network path.
- [ ] Giữ trọng tâm vào S3 gateway endpoint và cách nó thay đổi đường đi truy cập.
- [ ] Chèn sơ đồ network hoặc ảnh kiểm thử endpoint.
- [ ] Tránh viết như một cấu hình rời rạc.

#### 5.8.1 4.7.1 create gwe

- [ ] Ghi rõ tạo gateway endpoint và gắn route table nào.
- [ ] Nêu tác động lên network path thay vì chỉ mô tả thao tác.
- [ ] Chèn ảnh cấu hình endpoint hoặc route table.
- [ ] Kết bằng trạng thái endpoint sẵn sàng.

#### 5.8.2 4.7.2 test gwe

- [ ] Viết theo phép thử trước/sau khi gắn endpoint.
- [ ] Nêu rõ dấu hiệu thành công của truy cập S3 qua private path.
- [ ] Chèn ảnh hoặc output kiểm thử.
- [ ] Kết bằng xác nhận endpoint hoạt động thật.

### 5.9 4.8 S3-onprem

- [ ] Giữ vai trò là nhánh mô phỏng private connectivity và DNS.
- [ ] Chỉ ra đây là bài học hỗ trợ tư duy triển khai cho Lexi.
- [ ] Chèn ảnh hoặc ghi chú về name resolution và endpoint.
- [ ] Không để phần này lấn sang luồng chính của workshop.

#### 5.9.1 4.8.1 prepare

- [ ] Chuẩn bị host test và các prerequisite mạng.
- [ ] Xác nhận môi trường mô phỏng sẵn sàng trước khi tạo endpoint.
- [ ] Chèn ảnh prerequisite hoặc trạng thái host.
- [ ] Kết bằng việc chốt điều kiện đầu vào đã đạt.

#### 5.9.2 4.8.2 create interface endpoint

- [ ] Mô tả tạo interface endpoint và bật private DNS.
- [ ] Nêu rõ security group hoặc DNS nào điều khiển kết nối.
- [ ] Chèn ảnh cấu hình endpoint.
- [ ] Kết bằng trạng thái kết nối riêng đã được thiết lập.

#### 5.9.3 4.8.3 test endpoint

- [ ] Viết rõ thao tác kiểm thử từ host mô phỏng.
- [ ] So sánh kết quả thành công và thất bại nếu có.
- [ ] Chèn ảnh hoặc output test endpoint.
- [ ] Kết bằng bằng chứng endpoint hoạt động đúng.

#### 5.9.4 4.8.4 dns simulation

- [ ] Giải thích vai trò của DNS trong private connectivity.
- [ ] So sánh trước và sau khi bật private DNS.
- [ ] Chèn ảnh đổi cấu hình DNS hoặc dấu hiệu name resolution.
- [ ] Kết bằng nhận định về tác động của DNS lên truy cập tài nguyên.

## 6. Hoàn thiện Self-evaluation và Feedback

### 6.1 Self-evaluation

- [ ] Gắn từng tiêu chí với một ví dụ thật từ Lexi.
- [ ] Giữ điểm số khớp với phần nhận xét.
- [ ] Chèn bảng đánh giá rõ ràng, dễ đọc.
- [ ] Kết bằng bài học lớn nhất và hướng cải thiện tiếp theo.

### 6.2 Feedback

- [ ] Giữ trọng tâm vào trải nghiệm thực tập và môi trường làm việc.
- [ ] Nêu điều hài lòng nhất và điều cần cải thiện nhất.
- [ ] Nói rõ điều gì trong kỳ thực tập giúp học được nhiều nhất từ Lexi.
- [ ] Không đi sâu kỹ thuật của Lexi trong phần này.
- [ ] Đảm bảo phản hồi có tính xây dựng và trung thực.

## 7. Rà soát cuối cùng trước khi nộp

- [ ] Kiểm tra toàn bộ ngày tháng để bảo đảm khớp mốc thực tập 09/03/2026 đến 02/05/2026.
- [ ] Tìm và xóa mọi dấu vết còn sót của NutriTrack nếu xuất hiện trong Lexi report.
- [ ] Rà lại link nội bộ, tên file, heading và thứ tự chương.
- [ ] Kiểm tra ảnh, chú thích ảnh và đường dẫn tài nguyên.
- [ ] Xác nhận mọi checkpoint kỹ thuật đều có bằng chứng đi kèm.
- [ ] Chạy build kiểm tra site báo cáo và xử lý lỗi nếu có.
- [ ] Đọc lại toàn bộ report như một bản bàn giao cuối cùng: mạch truyện phải liền, bằng chứng phải đủ, câu chữ phải nhất quán.
- [ ] Chỉ đóng checklist khi report đọc lên giống một dự án đã hoàn thành thật sự.
