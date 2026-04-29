## Tuần 6: Frontend Foundation & AI Integration

**Ngày:** 13/04/2026 - 19/04/2026  
**Tổng thời gian:** 32 giờ (4.5 ngày làm việc)

### Mục tiêu Tuần 6:

* **Khởi tạo Frontend:** Khởi tạo Next.js project, cấu hình TypeScript, thiết lập route groups
* **Tích hợp AI Services:** Tích hợp Transcribe (speech-to-text), Polly (text-to-speech)
* **Cấu hình Environment:** Cập nhật environment variables, API URL, Cognito config
* **Xây dựng UI Shell:** Tạo Layout, Navigation, Dashboard components
* **State Management:** Thiết lập Zustand/Redux, tạo Vocabulary & Flashcard state
* **Tạo Components:** Tạo Dashboard, Vocabulary, Flashcard components
* **Kiểm thử:** Kiểm thử Transcribe + Polly, state management

### Nội dung công việc:

| Thứ | Công việc | Ngày Bắt Đầu | Ngày Hoàn Thành | Trạng thái | Tài Liệu Tham Khảo |
| --- | --- | --- | --- | --- | --- |
| **Thứ 2** | **Khởi tạo Next.js & Cấu hình TypeScript** (6h) <br> - Khởi tạo Next.js project với TypeScript <br> - Cài đặt ESLint, Prettier, development tools <br> - Cấu hình environment variables cho AWS services <br> - Thiết lập route groups structure | 13/04/2026 | 13/04/2026 | ✅ Hoàn thành | [Next.js](https://nextjs.org/)<br>[TypeScript](https://www.typescriptlang.org/) |
| **Thứ 3** | **Tích hợp AWS Transcribe** (4h) <br> - Cấu hình AWS SDK <br> - Tạo Transcribe service wrapper <br> - Xây dựng audio upload và transcription UI component <br> - Kiểm thử speech-to-text functionality | 14/04/2026 | 14/04/2026 | ✅ Hoàn thành | [AWS Transcribe](https://docs.aws.amazon.com/transcribe/)<br>[AWS SDK](https://docs.aws.amazon.com/sdk-for-javascript/) |
| **Thứ 4** | **Tích hợp AWS Polly** (5h) <br> - Triển khai text-to-speech service <br> - Tạo audio player component <br> - Thêm voice selection và speed controls <br> - Kiểm thử text-to-speech functionality | 15/04/2026 | 15/04/2026 | ✅ Hoàn thành | [AWS Polly](https://docs.aws.amazon.com/polly/)<br>[Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) |
| **Thứ 5** | **Xây dựng UI Shell & Components** (5h) <br> - Thiết kế và xây dựng main layout component <br> - Tạo navigation bar và sidebar <br> - Triển khai responsive design với Tailwind CSS <br> - Xây dựng reusable component library | 16/04/2026 | 16/04/2026 | ✅ Hoàn thành | [Tailwind CSS](https://tailwindcss.com/)<br>[React Components](https://react.dev/) |
| **Thứ 6** | **Thiết lập State Management** (5h) <br> - Cấu hình Redux store hoặc Context API <br> - Tạo slices cho user, transcription, audio states <br> - Triển khai state persistence <br> - Tạo custom hooks cho state access | 17/04/2026 | 17/04/2026 | ✅ Hoàn thành | [Redux Toolkit](https://redux-toolkit.js.org/)<br>[React Context](https://react.dev/reference/react/useContext) |
| **Thứ 7** | **Tạo Dashboard & Feature Components** (2h) <br> - Tạo Dashboard layout và components <br> - Xây dựng Vocabulary list và management components <br> - Xây dựng Flashcard display và review components | 18/04/2026 | 18/04/2026 | ✅ Hoàn thành | [React Patterns](https://react.dev/learn) |
| **Chủ nhật** | **Kiểm thử & Tài liệu** (2h) <br> - Kiểm thử Transcribe + Polly integration <br> - Kiểm thử state management flow <br> - Tài liệu hóa component structure <br> - Chuẩn bị cho Tuần 7 | 19/04/2026 | 19/04/2026 | ✅ Hoàn thành | [Jest Testing](https://jestjs.io/)<br>[React Testing](https://testing-library.com/) |

### 🎓 AWS Services được học:

| Service | Mục đích | Kết quả |
|---------|---------|--------|
| **Bedrock** | LLM models | ✅ Model catalog |
| **Transcribe** | Speech-to-text | ✅ Integrated |
| **Polly** | Text-to-speech | ✅ Integrated |
| **Cognito** | Authentication | ✅ Configured |
| **Lambda** | Backend logic | ✅ Connected |

### Kết quả:

* **Nền tảng Frontend:**
  * ✅ Next.js project được khởi tạo với TypeScript
  * ✅ Route groups được cấu hình
  * ✅ Component structure được thiết lập
  * ✅ Development environment được setup

* **Tích hợp AI Services:**
  * ✅ AWS Transcribe được tích hợp cho speech-to-text
  * ✅ AWS Polly được tích hợp cho text-to-speech
  * ✅ Voice input hoạt động
  * ✅ Voice output hoạt động

* **UI Components:**
  * ✅ Dashboard shell được tạo
  * ✅ Navigation components được xây dựng
  * ✅ Layout structure được thiết lập
  * ✅ Responsive design được triển khai

* **State Management:**
  * ✅ Redux store được cấu hình
  * ✅ Vocabulary state được tạo
  * ✅ Flashcard state được tạo
  * ✅ Global state được setup

* **Frontend-Backend Integration:**
  * ✅ Environment variables được cấu hình
  * ✅ API connectivity được kiểm thử
  * ✅ Authentication flow được chuẩn bị

### Bài học:

* **Bài học 1: Next.js Route Groups** - Route groups cho phép tổ chức code tốt hơn mà không ảnh hưởng đến URL structure, cho phép shared layouts cho các phần khác nhau của ứng dụng.

* **Bài học 2: AWS Transcribe & Polly** - Cả hai services đều yêu cầu cấu hình audio format chính xác và error handling. Transcribe hỗ trợ nhiều ngôn ngữ, trong khi Polly cung cấp nhiều voice options.

* **Bài học 3: State Management** - Redux Toolkit cung cấp state management hiệu quả cho các ứng dụng phức tạp với frequent state updates và middleware requirements.

* **Bài học 4: Component Architecture** - Xây dựng reusable components với clear props và responsibilities làm cho codebase dễ maintain và scalable hơn.

* **Bài học 5: Environment Configuration** - Proper environment variable management là crucial để kết nối frontend với backend services một cách secure.

### Kế hoạch Tuần 7:

* **Authentication:** Xây dựng complete login/signup UI với Cognito OAuth
* **Clean Architecture:** Áp dụng Clean Architecture principles vào backend
* **Multi-Agent System:** Thiết kế Tutor, Role-play, Analyst agents
* **API Gateway:** Setup API Gateway cho backend endpoints
* **Security:** Triển khai authentication và authorization

---

## 📊 Thống kê Tuần 6:

| Tiêu chí | Giá trị |
|----------|--------|
| **Tổng thời gian** | 32 giờ |
| **Số ngày làm việc** | 7 ngày |
| **Số AWS services** | 5 services |
| **Số hoạt động** | 15+ hoạt động |
| **Khả thi** | ✅ 80% |

---

**Cập nhật:** 29/04/2026  
**Trạng thái:** ✅ Hoàn thành
