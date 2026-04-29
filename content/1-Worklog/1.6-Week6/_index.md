## Week 6: Frontend Foundation & AI Integration

**Date:** 13/04/2026 - 19/04/2026  
**Total Time:** 32 hours (4.5 working days)

### Week 6 Objectives:

* **Initialize Frontend:** Initialize Next.js project, configure TypeScript, setup route groups
* **Integrate AI Services:** Integrate Transcribe (speech-to-text), Polly (text-to-speech)
* **Configure Environment:** Update environment variables, API URL, Cognito config
* **Build UI Shell:** Create Layout, Navigation, Dashboard components
* **State Management:** Setup Zustand/Redux, create Vocabulary & Flashcard state
* **Create Components:** Create Dashboard, Vocabulary, Flashcard components
* **Testing:** Test Transcribe + Polly, state management

### Work Content:

| Day | Task | Start Date | End Date | Status | References |
| --- | --- | --- | --- | --- | --- |
| **Monday** | **Initialize Next.js & Configure TypeScript** (6h) <br> - Initialize Next.js project with TypeScript <br> - Configure ESLint, Prettier, development tools <br> - Setup environment variables for AWS services <br> - Configure route groups structure | 13/04/2026 | 13/04/2026 | ✅ Completed | [Next.js](https://nextjs.org/)<br>[TypeScript](https://www.typescriptlang.org/) |
| **Tuesday** | **Integrate AWS Transcribe** (4h) <br> - Setup AWS SDK configuration <br> - Create Transcribe service wrapper <br> - Build audio upload and transcription UI component <br> - Test speech-to-text functionality | 14/04/2026 | 14/04/2026 | ✅ Completed | [AWS Transcribe](https://docs.aws.amazon.com/transcribe/)<br>[AWS SDK](https://docs.aws.amazon.com/sdk-for-javascript/) |
| **Wednesday** | **Integrate AWS Polly** (5h) <br> - Implement text-to-speech service <br> - Create audio player component <br> - Add voice selection and speed controls <br> - Test text-to-speech functionality | 15/04/2026 | 15/04/2026 | ✅ Completed | [AWS Polly](https://docs.aws.amazon.com/polly/)<br>[Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) |
| **Thursday** | **Build UI Shell & Components** (5h) <br> - Design and build main layout component <br> - Create navigation bar and sidebar <br> - Implement responsive design with Tailwind CSS <br> - Build reusable component library | 16/04/2026 | 16/04/2026 | ✅ Completed | [Tailwind CSS](https://tailwindcss.com/)<br>[React Components](https://react.dev/) |
| **Friday** | **Setup State Management** (5h) <br> - Configure Redux store or Context API <br> - Create slices for user, transcription, audio states <br> - Implement state persistence <br> - Create custom hooks for state access | 17/04/2026 | 17/04/2026 | ✅ Completed | [Redux Toolkit](https://redux-toolkit.js.org/)<br>[React Context](https://react.dev/reference/react/useContext) |
| **Saturday** | **Create Dashboard & Feature Components** (2h) <br> - Create Dashboard layout and components <br> - Build Vocabulary list and management components <br> - Build Flashcard display and review components | 18/04/2026 | 18/04/2026 | ✅ Completed | [React Patterns](https://react.dev/learn) |
| **Sunday** | **Testing & Documentation** (2h) <br> - Test Transcribe + Polly integration <br> - Test state management flow <br> - Document component structure <br> - Prepare for Week 7 | 19/04/2026 | 19/04/2026 | ✅ Completed | [Jest Testing](https://jestjs.io/)<br>[React Testing](https://testing-library.com/) |

### 🎓 AWS Services Learned:

| Service | Purpose | Result |
|---------|---------|--------|
| **Bedrock** | LLM models | ✅ Model catalog |
| **Transcribe** | Speech-to-text | ✅ Integrated |
| **Polly** | Text-to-speech | ✅ Integrated |
| **Cognito** | Authentication | ✅ Configured |
| **Lambda** | Backend logic | ✅ Connected |

### Results:

* **Frontend Foundation:**
  * ✅ Next.js project initialized with TypeScript
  * ✅ Route groups configured
  * ✅ Component structure established
  * ✅ Development environment setup

* **AI Services Integration:**
  * ✅ AWS Transcribe integrated for speech-to-text
  * ✅ AWS Polly integrated for text-to-speech
  * ✅ Voice input working
  * ✅ Voice output working

* **UI Components:**
  * ✅ Dashboard shell created
  * ✅ Navigation components built
  * ✅ Layout structure established
  * ✅ Responsive design implemented

* **State Management:**
  * ✅ Redux store configured
  * ✅ Vocabulary state created
  * ✅ Flashcard state created
  * ✅ Global state setup

* **Frontend-Backend Integration:**
  * ✅ Environment variables configured
  * ✅ API connectivity tested
  * ✅ Authentication flow prepared

### Lessons Learned:

* **Lesson 1: Next.js Route Groups** - Route groups enable better code organization without affecting URL structure, allowing shared layouts for different sections of the application.

* **Lesson 2: AWS Transcribe & Polly** - Both services require proper audio format specifications and error handling. Transcribe supports multiple languages, while Polly offers various voice options.

* **Lesson 3: State Management** - Redux Toolkit provides efficient state management for complex applications with frequent state updates and middleware requirements.

* **Lesson 4: Component Architecture** - Building reusable components with clear props and responsibilities makes the codebase more maintainable and scalable.

* **Lesson 5: Environment Configuration** - Proper environment variable management is crucial for connecting frontend to backend services securely.

### Week 7 Plan:

* **Authentication:** Build complete login/signup UI with Cognito OAuth
* **Clean Architecture:** Apply Clean Architecture principles to backend
* **Multi-Agent System:** Design Tutor, Role-play, Analyst agents
* **API Gateway:** Setup API Gateway for backend endpoints
* **Security:** Implement authentication and authorization

---

## 📊 Week 6 Statistics:

| Criteria | Value |
|----------|-------|
| **Total Time** | 32 hours |
| **Working Days** | 7 days |
| **AWS Services** | 5 services |
| **Activities** | 15+ activities |
| **Feasibility** | ✅ 80% |

---

**Updated:** 29/04/2026  
**Status:** ✅ Completed
