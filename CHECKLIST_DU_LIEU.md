# Checklist dữ kiện cần có cho từng section

Tài liệu này dùng để rà soát dữ kiện trước khi viết từng phần của báo cáo Lexi. Mỗi dòng là một đầu việc cần xác nhận trước khi viết bản cuối.

## Đánh giá nhanh theo Lexi

- Checklist hiện đúng cấu trúc section, nhưng nhiều mục vẫn còn quá chung so với Lexi project và guide.
- Các dữ kiện cần ưu tiên nhất là output backend (`ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl`), biến môi trường frontend (`NEXT_PUBLIC_*`), luồng public marketing -> auth -> protected app -> onboarding guard -> dashboard, và bằng chứng phân biệt mock với phần đã chạy thật.
- Workspace gốc ghi nhận thực tập thực tế 8 tuần từ 09/03/2026 đến 02/05/2026.
- Dùng checklist này như danh sách thu thập chứng cứ trước khi viết, không phải như nội dung báo cáo.

## Cần thu thập gì theo section

- Worklog: timeline theo tuần, chapter/lab/video tương ứng, log hoặc screenshot cho từng tuần, commit/PR map sang từng mốc, và bằng chứng runtime cho tuần 5-8.
- Proposal: problem statement chính thức, sơ đồ/diagram riêng, trade-off và risk, trạng thái live/mock cho từng feature, mockup hoặc screenshot UI nếu có, và phải giữ đúng yêu cầu song ngữ / tự viết / có timeline / budget / risk.
- Events: tên sự kiện, thời gian/địa điểm, nội dung chính, các phiên đáng nhớ, reflection cá nhân, ảnh hoặc slide minh họa; event thật đang dùng là AWS Cloud Mastery 1 trong `content/3-EventParticipated/3.1-Event1/_index.vi.md`.
- Workshop: deploy output, `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl`, CloudWatch log, browser screenshot, route flow, evidence cho policy/cleanup/private connectivity, và phải bám yêu cầu project AWS thực, tối thiểu 3 dịch vụ, có step-by-step, test, metric/log và clean-up.
- Self-evaluation: bảng đánh giá cá nhân, ví dụ cụ thể từ backend/frontend/report, mentor feedback, điểm mạnh/điểm cần cải thiện, và bài học rút ra; chấm theo kiến thức, học hỏi, chủ động, kỷ luật, giao tiếp, teamwork, giải quyết vấn đề, đóng góp.
- Feedback: nhận xét về môi trường làm việc, mentor, team admin, mức độ phù hợp công việc, cơ hội học hỏi, phúc lợi, và đề xuất cải thiện; nên bám vào cảm nhận, mức độ hài lòng, điểm cần cải thiện và khả năng giới thiệu chương trình.

Nếu một section chưa có các mục trên, hãy coi nó là chưa đủ dữ kiện để viết bản cuối.

## Quy ước trạng thái

- `Live`: đã deploy, chạy thật, hoặc đã có bằng chứng runtime rõ ràng.
- `Mock`: chỉ là dữ liệu giả, UI giả lập, hoặc luồng chưa nối thật.
- `Partial`: chỉ một phần đã thật, phần còn lại vẫn mô phỏng hoặc chưa xác minh.
- `Unverified`: có thể đã làm nhưng chưa có bằng chứng đủ mạnh để ghi là thật.

## Quy ước ưu tiên

- `Must-have`: thiếu là chưa đủ điều kiện để viết section.
- `Should-have`: nên có để section chắc tay và bám Lexi tốt hơn.
- `Nice-to-have`: bổ trợ nếu còn thời gian hoặc có thêm chứng cứ.
- Mỗi artifact hoặc dữ kiện quan trọng nên được gắn thêm một mức ưu tiên để tránh thu thập dàn trải.

## Tracker chứng cứ chung

| Loại artifact | Ưu tiên | Cần lưu gì | Đường dẫn / link | Mức độ thực tế | Ghi chú |
|---|---|---|---|---|---|
| Screenshot | Must-have | Màn hình chính, trạng thái auth, before/after, kết quả test | Không thấy screenshot lưu trong repo | Unverified | Ưu tiên ảnh có bối cảnh và caption rõ |
| Terminal / CloudWatch | Must-have | Lệnh chạy, output, error, log xác minh | Có script test: `lexi-fe/scripts/test-backend-connection.sh` | Partial | Nên giữ nguyên dòng lệnh quan trọng |
| Deploy output | Must-have | Stack name, `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl` | Có: `lexi-be/outputs.json`, `lexi-be/output.txt` | Live | Bắt buộc cho backend deployment |
| API response | Must-have | Request/response, headers, status code, body | Có: `lexi-be/response.json`, `lexi-be/events/event.json` | Live | Dùng cho `profile`, `onboarding`, `scenarios` |
| Browser evidence | Must-have | Network tab, auth redirect, route protection, UI state | Có gián tiếp: `lexi-fe/FRONTEND_AUDIT_REPORT.md`, `lexi-fe/README.md` | Partial | Quan trọng cho frontend integration |
| Commit / PR / file change | Should-have | Hash commit, PR link, file sửa, ghi chú tiến độ | Có ghi chú thay đổi trong `lexi-fe/FRONTEND_AUDIT_REPORT.md` | Partial | Dùng để chứng minh việc làm cụ thể |
| AWS console / resource link | Must-have | Stack, bucket, table, endpoint, route, policy | Có: `lexi-be/outputs.json` | Live | Dùng để map tài nguyên thật của Lexi |

Mỗi section bên dưới nên trỏ ít nhất một artifact về bảng này. Nếu chưa có artifact, đánh dấu `Unverified` hoặc `Mock` thay vì để trống theo cảm tính.

## Dữ kiện chung cho toàn bộ báo cáo

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Mốc thời gian thực tập hoặc thời gian áp dụng cho từng section | Kế hoạch thực tập, lịch làm việc, commit history | 8 tuần thực tập từ ngày 09/03/2026 đến 02/05/2026|
| Tên đúng của dự án, repo, folder và section đang viết | Cấu trúc workspace, tài liệu nội bộ | Có: Lexi, `lexi-be`, `lexi-fe`, `lexi-report` |
| Ảnh chụp màn hình, log, output terminal, hoặc kết quả test nếu có | Terminal, CloudWatch, screenshot, notes cá nhân | Có output và script trong repo, nhưng chưa có screenshot hay terminal log thật |
| Tài nguyên thật đã dùng như `ApiUrl`, `WebSocketUrl`, `LoginUrl`, stack name, endpoint, route, env var hoặc tên service | AWS console, output deploy, cấu hình dự án, README, guide | Có: `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `Region` trong `lexi-be/outputs.json`; env mapping trong `lexi-fe/.env.local.example` |
| Điểm nào là đã hoàn thiện thật, điểm nào chỉ là demo hoặc mock | Repo, note triển khai, xác nhận từ mentor hoặc log | Có: env update, route map, backend outputs, script test; mock mode vẫn tồn tại khi thiếu `NEXT_PUBLIC_WS_URL` |

## 1. Worklog

- Worklog Lexi phải gắn rõ từng tuần với một phần của hệ thống: chuẩn bị workspace, hạ tầng, backend, frontend, kiểm thử, cleanup.
- Các tuần 5-8 nên có ít nhất một bằng chứng thật như output `sam deploy`, CloudWatch log, request/response hoặc browser screenshot.
- Trọng tâm của Worklog là chứng cứ theo tuần; phần bảng chung bên dưới chỉ dùng để bổ sung các mốc chung như thời gian, bài học và link artifact.

### Tracker theo tuần

| Tuần | Ưu tiên | Mốc cần chứng minh | Dữ kiện tối thiểu phải có | Artifact / link | Mức độ thực tế |
|---|---|---|---|---|---|
| 1 | Should-have | Chuẩn bị workspace và tài khoản | IAM, CLI, profile, repo, toolchain | `lexi-be/README.md`, `lexi-fe/README.md` | Partial |
| 2 | Should-have | Nền tảng AWS cơ bản | S3, CloudWatch, EC2 hoặc quyền truy cập cơ bản | `lexi-be/README.md`, `lexi-be/outputs.json` | Partial |
| 3 | Should-have | Hạ tầng và network | VPC, subnet, security group, route table | Không thấy VPC/network detail riêng trong repo | Unverified |
| 4 | Should-have | Kiến trúc và trade-off | Sơ đồ, lựa chọn service, lý do chọn/bỏ | `lexi-be/README.md`, `lexi-fe/README.md`, `lexi-fe/FRONTEND_AUDIT_REPORT.md` | Partial |
| 5 | Must-have | Backend first deploy | SAM, Lambda, API Gateway, DynamoDB, Cognito | `lexi-be/outputs.json`, `lexi-be/output.txt`, `lexi-be/response.json`, `lexi-be/events/event.json` | Live |
| 6 | Must-have | Frontend integration | env vars, auth, app shell, API call | `lexi-fe/.env.local.example`, `lexi-fe/FRONTEND_AUDIT_REPORT.md` | Live |
| 7 | Must-have | Kiểm thử và ổn định | logs, route guard, bug fix, rerun test | `lexi-fe/scripts/test-backend-connection.sh`, `lexi-fe/FRONTEND_AUDIT_REPORT.md` | Partial |
| 8 | Must-have | Cleanup và handover | final verification, teardown, artifacts cuối | `lexi-fe/FRONTEND_AUDIT_REPORT.md` | Partial |

### Dữ kiện chung cho Worklog

- `Must-have`: mốc tuần, chapter/lab/video, việc làm trên Lexi hoặc repo, kết quả kỹ thuật của tuần, và cách quy đổi timeline 8 tuần thực tế sang khung tuần tương ứng của report.
- `Should-have`: lỗi/vướng mắc, bài học chuyển sang tuần sau, và ảnh hoặc output minh họa.
- Nếu tuần nào chưa có artifact thật, đánh dấu `Unverified` thay vì để trống theo cảm tính.

## 2. Proposal

- Proposal phải trình bày Lexi như một sản phẩm đã hoàn thiện: `lexi-be`, `lexi-fe`, `lexi-report`, và luồng public marketing -> auth -> protected app -> onboarding guard -> dashboard.
- Proposal phải viết song ngữ, tự viết, và bám đúng các mục tối thiểu của rule project: tổng quan, mục tiêu, vấn đề cần giải quyết, kiến trúc giải pháp, timeline, ngân sách nếu có, và rủi ro.
- Cần ghi rõ phần nào live, phần nào mock hoặc giới hạn ở giao diện để không làm quá mức độ hoàn thiện.
- Với mỗi tính năng hoặc luồng người dùng, nên ghi thêm trạng thái `Live`, `Mock`, `Partial` hoặc `Unverified` để tránh diễn giải quá tay.
- Ví dụ nên bám vào `profile`, `onboarding`, `speaking sessions`, `flashcards`, và `dashboard`; nếu một phần còn mock thì phải nói rõ ngay trong dữ kiện cần có.

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Bối cảnh vấn đề của người học | Brief dự án, mô tả sản phẩm, problem statement | Có bối cảnh sản phẩm trong `lexi-be/README.md` và `lexi-fe/README.md`; problem statement formal chưa tách riêng |
| Giải pháp Lexi | Phạm vi sản phẩm, feature list, repo thực tế | Có: `lexi-be/README.md`, `lexi-fe/README.md`, `lexi-be/outputs.json` |
| Kiến trúc hệ thống | Sơ đồ kiến trúc, folder structure, luồng thực thi | Có: `lexi-be/README.md`, `lexi-fe/README.md` |
| Luồng dữ liệu hoặc luồng người dùng | Auth flow, profile flow, onboarding flow, dashboard flow | Có: `lexi-be/README.md`, `lexi-fe/README.md` |
| Tính năng cốt lõi | Các màn hình và chức năng đã hoàn thiện | Có: routes, auth, onboarding, dashboard, session, flashcards trong `lexi-fe/README.md` và API trong `lexi-be/README.md` |
| Lý do chọn công nghệ | Ràng buộc kỹ thuật, hiệu năng, chi phí, khả năng triển khai | Có một phần trong README và troubleshooting; lý do chọn công nghệ chưa thành đoạn riêng |
| Rủi ro và giới hạn | Ghi chú kỹ thuật, phần chưa hoàn thiện, giả định dự án | Có: mock mode khi thiếu `NEXT_PUBLIC_WS_URL`, restart dev server, issue/fix notes trong `lexi-fe/FRONTEND_AUDIT_REPORT.md` |
| Sơ đồ hoặc mockup | Diagram, wireframe, screenshot UI | Không thấy diagram/mockup riêng trong repo; chỉ có route map và architecture notes |

## 3. Events

- Với Lexi, chỉ cần một sự kiện chính nếu nó giúp bổ sung tư duy về AI, serverless, security hoặc kỹ năng thực tập và có thể liên hệ trực tiếp với dự án.
- Sự kiện đang dùng trong checklist là **AWS Cloud Mastery 1** từ folder `content/3-EventParticipated/3.1-Event1/_index.vi.md`, đủ để làm một event hoàn chỉnh cho phần Events Participated.
- Workspace vẫn có các nguồn tham chiếu chung về AWS Study Group và AWS re:Invent 2024 Recap, nhưng dữ kiện chính cho phần Events là event cá nhân thật này.

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Tên sự kiện | Vé, email mời, agenda, ghi chú cá nhân | Có: AWS Cloud Mastery 1 |
| Thời gian và địa điểm | Vé, agenda, ảnh chụp, email xác nhận | Có: 14/03/2026, AWS Vietnam Office (Tầng 26), TP. Hồ Chí Minh |
| Vai trò của bạn | Ghi chú tham dự, badge, nội dung bài viết | Có: Người tham dự (FCJ Cloud Intern - Team NeuraX) |
| Nội dung chính của sự kiện | Agenda, slide, note, recording | Có: AI Agents & Frameworks, Prompt Engineering & Serverless Architecture, Ứng dụng AI vào sản phẩm thực tế |
| Các phiên hoặc hoạt động đáng nhớ | Slide, note, phần trình bày bạn quan tâm | Có: Amazon Bedrock / tool calling, Prompt Optimizer serverless, IoT smart cabinet, Amazon Rekognition, Amazon Textract |
| Bài học hoặc giá trị rút ra | Ghi chú sau sự kiện, reflection cá nhân | Có: agentic AI, tối ưu chi phí bằng prompt, serverless hiệu quả, Rekognition, Textract |
| Liên hệ với Lexi hoặc kỹ năng thực tập | Kinh nghiệm áp dụng, insight kỹ thuật | Có: serverless backend, AI integration, security/auth, tối ưu chi phí và kiến trúc cho Lexi |
| Ảnh sự kiện hoặc slide | Ảnh chụp, slide, logo, poster | Chưa thấy trong `content/3-EventParticipated/3.1-Event1/_index.vi.md`; chỉ có nội dung mô tả sự kiện |

## 4. Workshop

- Workshop cần ưu tiên bằng chứng thật: output deploy, env vars, CloudWatch, browser screenshots, logs, and private connectivity evidence.
- Khi section chạm backend hoặc frontend, hãy ưu tiên các artifact đúng của Lexi như stack outputs, route flow, auth state, app shell, route protection và dữ liệu thật.
- Nếu một nhánh workshop chỉ mang tính tư duy kiến trúc, hãy ghi rõ là `Partial` hoặc `Conceptual` thay vì ngầm hiểu là đã deploy vào Lexi.
- Ví dụ phải chạm đúng các artifact Lexi như `ApiUrl`, `WebSocketUrl`, `NEXT_PUBLIC_*`, `GET /profile`, `POST /onboarding/complete`, và private connectivity evidence khi nhánh đó thật sự liên quan.
- Rule project còn yêu cầu workshop là use-case AWS thực, dùng ít nhất 3 dịch vụ AWS, có sơ đồ kiến trúc, step-by-step, test & validation, clean-up, hình minh họa và code snippet, và nội dung chính phải song ngữ.

### 4.1 Workshop overview

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Mạch triển khai tổng thể của workshop | Sơ đồ delivery, mô tả chuỗi triển khai | Có bối cảnh delivery trong `lexi-be/README.md`, `lexi-fe/README.md`, `lexi-fe/FRONTEND_AUDIT_REPORT.md`, và yêu cầu workshop trong `Rule.html` |
| Các đầu ra chính của từng chặng | Output deploy, note xác nhận, tài liệu tổng kết | Có: `lexi-be/outputs.json`, `lexi-be/output.txt`, `lexi-fe/FRONTEND_AUDIT_REPORT.md`; rule còn yêu cầu log, metric và clean-up |
| Vai trò của backend, frontend, policy và cleanup | Tài liệu workshop, repo, cấu trúc folder | Có một phần trong `lexi-be/README.md` và `lexi-fe/README.md`; policy/cleanup riêng chưa có evidence, nhưng `Rule.html` yêu cầu phải có |
| Vì sao workshop này là một chuỗi delivery chứ không phải lab rời | Ghi chú kiến trúc, luồng thực hiện, xác nhận từ mentor | Có thể suy ra từ route flow, deployment notes và các bước end-to-end; xác nhận mentor chưa thấy trong repo |

### 4.2 Prerequisite

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Danh sách công cụ và môi trường cần có | Máy local, tài liệu cài đặt, notes setup | Có: Python 3.12, AWS SAM CLI, AWS CLI, Docker, Node.js 20 LTS, pnpm |
| Phiên bản hoặc cấu hình đã xác minh | Terminal output, tool version, config file | Có: React 19.2.4, Next.js 16.2.0 trong `lexi-fe/FRONTEND_AUDIT_REPORT.md` |
| Credential, profile, environment variables, hoặc quyền truy cập | AWS CLI, secrets, env file, IAM config | Có: `lexi-fe/.env.local.example`, `lexi-be/outputs.json`, AWS region `ap-southeast-1` |
| Cấu trúc workspace và các repo liên quan | Workspace tree, repo root, folder structure | Có: `lexi-be`, `lexi-fe`, `lexi-report` |
| Kết quả kiểm tra setup thành công hay chưa | Terminal, screenshot, log xác minh | Có một phần qua `lexi-fe/FRONTEND_AUDIT_REPORT.md`; terminal/screenshot chưa lưu |

### 4.3 Backend deployment

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Lệnh build / deploy đã chạy | Terminal, SAM CLI output | Có: `sam build`, `sam local start-api`, `sam local invoke` trong `lexi-be/README.md`; deploy output đã ghi trong `lexi-be/output.txt` |
| Tên stack, region, hoặc thông tin môi trường | SAM config, deploy prompt, AWS console | Có: region `ap-southeast-1` trong `lexi-be/outputs.json` |
| Tài nguyên đã tạo | AWS console, CloudFormation, stack resources | Có: REST API, WebSocket API, Cognito User Pool, DynamoDB single-table, S3 trong `lexi-be/README.md` |
| Output quan trọng như `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl` | Deploy output, CloudFormation outputs | Có: `lexi-be/outputs.json` |
| Log, trạng thái stack, hoặc lỗi đã gặp | CloudWatch, terminal, CloudFormation events | Có: `lexi-be/response.json`, `lexi-be/events/event.json`; CloudWatch/terminal log chưa lưu |
| Kết quả xác nhận backend đã sẵn sàng | Test API, output xác nhận, screenshot | Có: script xác minh backend trong `lexi-fe/scripts/test-backend-connection.sh` |

### 4.3.1 Deploy backend stack

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Bước build/deploy cụ thể | SAM CLI, terminal history | Có: build/invoke flow mô tả trong `lexi-be/README.md` |
| Stack name và target region | Deploy config, console, terminal prompt | Có region `ap-southeast-1`; stack name chưa thấy trong repo |
| Resource được tạo ra | CloudFormation, AWS console | Có: API Gateway, WebSocket API, Cognito, DynamoDB, S3 trong `lexi-be/README.md` |
| Output sau deploy | Deploy output, CloudFormation outputs, `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl` | Có: `lexi-be/outputs.json` |
| Ảnh hoặc log xác minh | Screenshot, terminal output, logs | Không thấy screenshot/log lưu trong repo |

### 4.3.2 Test backend API

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Endpoint đã test | API docs, Postman collection, terminal, các route thật như `GET /profile`, `PATCH /profile`, `POST /onboarding/complete`, `GET /scenarios` | Có: route/API list trong `lexi-be/README.md`; test script chạm `GET /scenarios` trong `lexi-fe/scripts/test-backend-connection.sh` |
| Request method, token, body, hoặc headers | Postman, curl, request config | Có một phần trong `lexi-fe/scripts/test-backend-connection.sh`; request chi tiết chưa lưu |
| Status code và response body | API response, Postman, terminal | Có: `lexi-be/response.json` |
| Dữ liệu trong DynamoDB hoặc log backend | DynamoDB console, CloudWatch, logs | Có mô tả DynamoDB trong `lexi-be/README.md`; runtime logs chưa lưu |
| Trường hợp fail và cách xác nhận lại | Error log, retry notes, debug notes | Không thấy debug notes riêng trong repo |

### 4.4 Frontend integration

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Backend output nào được đưa vào frontend | Deploy output, env file, config, `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId` | Có: `lexi-fe/.env.local.example`, `lexi-fe/FRONTEND_AUDIT_REPORT.md`, `lexi-be/outputs.json` |
| Environment variables đã cấu hình | `.env`, Next.js config, terminal, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_AWS_REGION`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID`, `NEXT_PUBLIC_WS_URL` | Có: `lexi-fe/.env.local.example` |
| Login/logout flow | Browser, auth logs, Cognito | Có bối cảnh auth flow trong `lexi-fe/README.md`; browser/auth logs chưa lưu |
| Route protection hoặc app shell | App Router, route guard, browser screenshot | Có: `lexi-fe/README.md`, `lexi-fe/FRONTEND_AUDIT_REPORT.md` |
| API call từ frontend | Devtools, network tab, logs | Có một phần qua `lexi-fe/scripts/test-backend-connection.sh` và session hook trong `lexi-fe/README.md`; network tab chưa lưu |
| Browser check và kết quả cuối | Browser output, screenshot, QA notes | Có route map và audit notes; screenshot/browser output chưa có |
| Lỗi tích hợp và cách sửa | Debug notes, logs, commit history | Có: `lexi-fe/FRONTEND_AUDIT_REPORT.md` |

### 4.4.1 Prepare frontend

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Biến môi trường lấy từ backend | Deploy outputs, env file, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_AWS_REGION`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID`, `NEXT_PUBLIC_WS_URL` | Có: `lexi-fe/.env.local.example`, `lexi-be/outputs.json` |
| Dependency cần cài | Package manager, lockfile, terminal | Có: Node.js 20 LTS và pnpm trong `lexi-fe/README.md` |
| Kết quả chạy local | Next.js dev server, browser, terminal | Có một phần qua `lexi-fe/README.md` và `lexi-fe/FRONTEND_AUDIT_REPORT.md`; output terminal chưa lưu |
| Ảnh hoặc output xác nhận frontend nhận đúng config | Screenshot, terminal output | Có: `lexi-fe/FRONTEND_AUDIT_REPORT.md`; screenshot chưa có |

### 4.4.2 Connect authentication and app layout

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Luồng đăng nhập và đăng xuất | Cognito, browser, devtools | Có: auth flow và callback notes trong `lexi-fe/README.md` |
| Route bảo vệ | App routes, middleware, browser, onboarding guard, dashboard guard | Có: `lexi-fe/README.md` |
| App layout, navigation, hoặc trạng thái public/protected | UI screenshot, browser, code, `app/layout.tsx`, `AmplifyProvider` | Có: root layout/providers trong `lexi-fe/README.md` |
| Redirect đúng hay không | Browser behavior, auth callback, logs | Có redirect logic trong `lexi-fe/README.md`; browser log chưa lưu |

### 4.4.3 Verify frontend API flow

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Màn hình nào kích hoạt request | Browser, app flow, code path, profile/onboarding/dashboard/speaking screen | Có bối cảnh trong `lexi-fe/README.md`; browser trace chưa có |
| Payload, response, headers, hoặc log | Devtools, network tab, console | Có một phần từ `lexi-fe/scripts/test-backend-connection.sh` và `lexi-be/response.json`; devtools log chưa có |
| UI thay đổi thế nào sau request | Screenshot trước/sau, browser state | Không thấy screenshot trước/sau trong repo |
| Đối chiếu với backend hoặc database | API response, DynamoDB, backend logs, `GET /profile`, `POST /onboarding/complete` | Có: `lexi-be/README.md`, `lexi-be/response.json` |

### 4.4.4 End-to-end browser check

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Hành trình người dùng hoàn chỉnh | Browser flow, notes kiểm thử, public marketing -> auth -> protected app -> onboarding guard -> dashboard | Có route flow trong `lexi-fe/README.md`; browser flow chưa lưu |
| Hiển thị trên trình duyệt | Screenshot, video, browser state | Không thấy screenshot/video trong repo |
| Trạng thái auth và phản hồi dữ liệu | Devtools, app UI, logs | Có bối cảnh auth và session trong `lexi-fe/README.md`; logs chưa lưu |
| Bằng chứng hệ thống sẵn sàng bàn giao | QA notes, screenshot, checklists | Có: `lexi-fe/FRONTEND_AUDIT_REPORT.md`; QA notes riêng chưa có |

### 4.5 Policy

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Role, policy, hoặc permission liên quan | IAM, Cognito, backend config, `execute-api:ManageConnections` nếu có speaking realtime | Có một phần qua Cognito authorizer và WebSocket flow; policy chi tiết riêng chưa thấy |
| Phần nào được phép và phần nào bị chặn | Test cases, browser/API attempts | Không thấy test case riêng trong repo |
| Token validation hoặc authorizer | Cognito, API Gateway, logs | Có: Cognito authorizer trong `lexi-be/README.md` |
| Tác động của policy lên app shell, API, hoặc dữ liệu | AWS console, app behavior, logs | Có một phần trong auth/route notes; console/log evidence chưa có |
| Bằng chứng allowed/denied | Screenshot, response body, logs | Không thấy screenshot/response body riêng trong repo |

### 4.6 Cleanup

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Những gì cần giữ lại | Notes handover, final report checklist | Có một phần trong `lexi-fe/FRONTEND_AUDIT_REPORT.md`; handover checklist riêng chưa thấy |
| Những gì đã xóa hoặc dọn | Cleanup commands, terminal, AWS console, `.aws-sam`, `.next`, test data trong DynamoDB hoặc S3 nếu có | Không thấy cleanup command log trong repo |
| Kết quả final verification | QA notes, terminal, logs | Có một phần qua `lexi-fe/FRONTEND_AUDIT_REPORT.md`; terminal/log chưa lưu |
| Handover readiness | Final notes, mentor confirmation | Không thấy mentor confirmation trong repo |
| Tài nguyên còn sót hoặc trạng thái cuối | AWS console, report links, cleanup log | Không thấy cleanup log trong repo |
| Ảnh trước/sau nếu có | Screenshot, browser state, console | Không thấy screenshot trước/sau trong repo |

### 4.7 S3-vpc

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Cấu hình VPC và route table | AWS console, network diagram | Không thấy VPC/network detail riêng trong `lexi-be` / `lexi-fe` |
| Gateway endpoint | AWS console, CloudFormation | Không thấy evidence endpoint riêng trong repo |
| Network path trước và sau khi gắn endpoint | Notes kiểm thử, diagram, đường đi private access cho S3 hoặc artifact của Lexi | Không thấy evidence private path riêng trong repo |
| Kết quả test truy cập S3 | CLI, browser, logs | Không thấy test truy cập S3 trong repo |
| Bằng chứng private access hoạt động | Screenshot, output test, logs | Không thấy evidence private access trong repo |

### 4.7.1 Create gateway endpoint

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Endpoint được tạo ở đâu | AWS console, config notes | Không thấy evidence endpoint riêng trong repo |
| Route table nào được gắn | VPC console, route table config | Không thấy evidence route table trong repo |
| Policy hoặc cấu hình liên quan | IAM, endpoint policy | Không thấy evidence policy riêng trong repo |
| Kết quả xác minh network path | Diagram, notes, screenshot | Không thấy evidence xác minh network path trong repo |

### 4.7.2 Test gateway endpoint

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Cách upload/download hoặc truy cập S3 | CLI, script, browser | Không thấy evidence S3 access trong repo |
| So sánh trước/sau | Test log, screenshot, note | Không thấy evidence before/after trong repo |
| Lỗi permission hoặc network nếu có | Error output, CloudWatch, CLI | Không thấy error log riêng trong repo |
| Dấu hiệu thành công | Output, response, console | Không thấy success output riêng trong repo |

### 4.8 S3-onprem

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Host test hoặc môi trường mô phỏng | EC2, client host, setup notes | Không thấy host test riêng trong repo |
| Network prerequisite | VPC, security group, routing | Không thấy network prerequisite trong repo |
| Interface endpoint và private DNS | AWS console, Route 53, config | Không thấy interface endpoint/private DNS trong repo |
| DNS resolution trước và sau thay đổi | nslookup, dig, browser, logs | Không thấy DNS test trong repo |
| Kết quả test truy cập | CLI, browser, response output | Không thấy access test trong repo |
| Bằng chứng về private connectivity | Screenshot, logs, notes | Không thấy evidence private connectivity trong repo |

### 4.8.1 Prepare environment

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Host test hoặc môi trường mô phỏng | EC2, local VM, setup notes | Không thấy host test riêng trong repo |
| Prerequisite network và security | VPC, security group, routing | Không thấy network prerequisite trong repo |
| Trạng thái sẵn sàng trước khi tạo endpoint | Checklist, screenshot | Không thấy checklist/screenshot sẵn sàng trong repo |

### 4.8.2 Create interface endpoint

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Interface endpoint đã tạo | AWS console, CloudFormation | Không thấy interface endpoint trong repo |
| Security group hoặc private DNS | AWS console, Route 53 | Không thấy security group/private DNS evidence trong repo |
| Service được expose qua endpoint | Config notes, console | Không thấy service expose qua endpoint trong repo |
| Kết quả xác minh | Screenshot, output test | Không thấy output test trong repo |

### 4.8.3 Test endpoint

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Request từ host test | CLI, curl, script | Không thấy request test trong repo |
| Response của dịch vụ | Output terminal, browser, logs | Không thấy response log trong repo |
| Kết quả thành công và thất bại | Test notes, error output | Không thấy test notes riêng trong repo |
| Bằng chứng endpoint hoạt động | Screenshot, log, console | Không thấy evidence endpoint trong repo |

### 4.8.4 DNS simulation

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Cấu hình DNS hoặc name resolution | Route 53, config file, host settings, private DNS, interface endpoint | Không thấy DNS config trong repo |
| Trạng thái trước và sau khi bật private DNS | nslookup, dig, browser, notes | Không thấy DNS compare trong repo |
| Tác động lên hành vi truy cập | Test output, logs, browser state | Không thấy access-behavior evidence trong repo |
| Bằng chứng so sánh rõ ràng | Screenshot before/after, notes | Không thấy before/after evidence trong repo |

## 5. Self-evaluation

- Ví dụ nên nhắc các mốc như serverless backend, frontend integration, report writing, troubleshooting và mức độ chủ động trong quá trình làm Lexi.
- Rule project yêu cầu đánh giá theo 8 tiêu chí: kiến thức, khả năng học hỏi, tính chủ động, kỷ luật, giao tiếp, teamwork, giải quyết vấn đề, và đóng góp cho dự án; mỗi tiêu chí nên được chấm Tốt / Khá / Trung bình kèm nhận xét.

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Bối cảnh thực tập và vai trò của Lexi | Timeline thực tập, mô tả dự án | Không thấy timeline thực tập hoặc vai trò cá nhân trong repo |
| Bảng đánh giá tiêu chí | Form đánh giá, tiêu chí nội bộ | Không thấy form đánh giá trong repo |
| Ví dụ cho từng nhóm năng lực | Task log, commit history, mentor feedback | Không thấy task log/mentor feedback trong repo |
| Điểm làm tốt | Kết quả công việc, tiến độ, chất lượng đầu ra | Có thể suy ra từ audit report và các README; chưa có tự đánh giá viết sẵn |
| Phần cần cải thiện | Tự phản tỉnh, góp ý từ mentor | Không thấy reflection riêng trong repo |
| Bài học cho giai đoạn sau | Reflection sau thực tập | Không thấy reflection riêng trong repo |

## 6. Feedback

- Ví dụ nên tập trung vào mentor, team, setup, integration, testing, cleanup và mức độ phù hợp công việc với kỳ thực tập.
- Rule project muốn phần này nói rõ cảm nhận về chương trình, mức độ hài lòng, điểm cần cải thiện, và có giới thiệu chương trình cho người khác hay không.

| Dữ kiện cần có | Nguồn dữ kiện | Trạng thái đã có/chưa có |
|---|---|---|
| Môi trường làm việc | Trải nghiệm cá nhân, quan sát hằng ngày | Không thấy trải nghiệm cá nhân trong repo |
| Hỗ trợ từ mentor và team admin | Trao đổi thực tế, feedback, tình huống hỗ trợ | Không thấy feedback mentor/admin trong repo |
| Mức độ phù hợp công việc với chuyên ngành | Nội dung task, trải nghiệm học tập | Không thấy phần tự nhận xét trong repo |
| Cơ hội học hỏi và phát triển | Những kỹ năng và kiến thức đã học | Có thể suy ra từ README/audit report; chưa có phần feedback viết sẵn |
| Văn hóa công ty và tinh thần đồng đội | Trải nghiệm phối hợp, quan sát team | Không thấy mô tả trong repo |
| Chính sách và phúc lợi | Quy định thực tập, trải nghiệm cá nhân | Không thấy trong repo |
| Điều hài lòng nhất | Phản hồi cá nhân sau thực tập | Không thấy trong repo |
| Điều nên cải thiện | Đề xuất thực tế, có thể áp dụng | Không thấy trong repo |

## Tiêu chí chấp nhận cuối

- Mỗi section phải có ít nhất một artifact thật hoặc một lý do rõ ràng nếu chỉ ở mức `Mock`/`Unverified`.
- Worklog tuần 5-8 và Workshop 4.3-4.4 phải có evidence runtime, không chỉ ghi mô tả thao tác.
- Proposal phải ghi rõ phần nào live, partial, mock hoặc conceptual để không làm quá mức độ hoàn thiện của Lexi.
- Checklist chỉ được coi là xong khi các câu hỏi trong `Cross-check cuối` đều có thể trả lời từ README, guide hoặc artifact thật.

## Cross-check cuối

| Section | README / guide cần đối chiếu | Câu hỏi chốt |
|---|---|---|
| Worklog | `lexi-be/README.md`, `lexi-fe/README.md`, `0-Guide/1-Worklog/*` | Tuần này có đúng phần Lexi và đúng bằng chứng kỹ thuật8 chưa? |
| Proposal | `lexi-be/README.md`, `lexi-fe/README.md`, `0-Guide/2-Proposal/_index.vi.md` | Có mô tả quá mức độ hoàn thiện hoặc nhầm mock thành live không? |
| Events | `0-Guide/3-EventParticipated/_index.vi.md` | Sự kiện này có liên hệ trực tiếp được với Lexi hoặc kỹ năng thực tập không? |
| Workshop | `lexi-be/README.md`, `lexi-fe/README.md`, `0-Guide/4-Workshop/*` | Có đủ output, env vars, route flow, logs và evidence thật không? |
| Self-evaluation | `lexi-be/README.md`, `lexi-fe/README.md`, `0-Guide/5-Self-evaluation/_index.vi.md` | Phần tự đánh giá có phản ánh đúng trải nghiệm làm việc trên Lexi không? |
| Feedback | `0-Guide/6-Feedback/_index.vi.md` | Phản hồi có tập trung vào trải nghiệm thực tập thay vì mô tả kỹ thuật không? |

Chỉ chuyển sang viết bản cuối khi cả 3 điều này đều đạt: section đủ dữ kiện, artifact có đường dẫn/link rõ ràng, và trạng thái live/mock đã được ghi đúng.
