---
title: "Lexi Project Proposal"
date: 2026-04-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

This section presents the Lexi proposal using a full proposal structure so readers can see the problem, the solution, the architecture, the risks, and the value delivered during the internship.

# Lexi Platform
## English-speaking practice web app on AWS Serverless with core learning flows

### 1. Project Summary
Lexi is a web platform for English learners who want to practice speaking regularly, complete a personalized onboarding flow, review vocabulary through flashcards, and track their learning progress in one consistent system. The project combines an AWS serverless backend, a Next.js frontend, and a Hugo report site to create a continuous experience: sign up, authenticate, enter onboarding, join speaking sessions, view progress in a profile and dashboard, and return later with the same learning context already stored. The goal is to build a clear, scalable learning product instead of asking users to stitch together multiple disconnected tools.

### 2. Context and Solution

#### Current Problem
Many learners need a simple place to practice speaking regularly, but they end up moving between multiple screens or separate applications. When profile data, progress, and learning content are not part of the same system, the experience becomes fragmented and the habit is harder to sustain.

#### How does Lexi solve this?
Lexi addresses this problem with an AWS-native architecture and the Next.js App Router:

- **Amazon Cognito** handles sign-in and user identity.
- **AWS Lambda** and **Amazon API Gateway** provide the APIs for profile and related workflows.
- **Amazon DynamoDB** stores profile and learning-state data.
- **AWS SAM** manages the backend infrastructure as code.
- **Next.js** combines server components, server actions, and client components to compose the learning experience on the frontend.

**Key Features:**

| Feature | Description |
|-----------|-------|
| 🔐 User Authentication | Secure sign-in powered by Cognito and route guards |
| 👤 Profile Management | View and update personal information through profile APIs |
| 🧭 Onboarding | Guides new users into the right setup flow |
| 🗣️ Session | Supports speaking practice flows and session history |
| 🧠 Flashcards | Reviews vocabulary with an SRS-based cycle |
| 📊 Dashboard & Profile | Shows streaks, learned words, recent sessions, and learning status |

#### Operational Efficiency
The serverless architecture keeps the backend from relying on always-on servers, which reduces operational overhead and makes the system easier to run. The frontend is clearly separated from the API layer, so the solution remains maintainable and can grow with new learning modules over time.

### 3. Delivered Architecture
The delivered system uses an AWS serverless backend for the core application logic and a Next.js frontend for the learner interface. Requests flow through API Gateway -> Lambda handler -> controller -> use case -> repository -> DynamoDB. On the frontend, protected routes check the login session and profile before the user enters the main application area.

![Lexi Backend Architecture](/images/2-Proposal/edge_architecture.jpeg)

![Lexi Platform Architecture](/images/2-Proposal/platform_architecture.jpeg)

### AWS Services Used
- **Amazon API Gateway**: exposes endpoints for the frontend.
- **AWS Lambda**: runs backend logic for profile and related flows.
- **Amazon Cognito**: handles authentication and user management.
- **Amazon DynamoDB**: stores backend application data.
- **AWS SAM**: manages backend infrastructure as code.
- **AWS Amplify**: supports frontend configuration and integration.

### Component Layout
- **Frontend**: `lexi-fe` provides the web interface with Next.js, React, App Router, `app`, `features`, `components`, and `lib`.
- **Backend API**: `lexi-be` serves APIs for profile, onboarding, and related workflows.
- **Authentication**: Cognito manages login, tokens, and access state.
- **Data Storage**: DynamoDB holds user data and application data.
- **Deployment Model**: the backend is organized as AWS serverless resources and the frontend is a separate web app tightly connected to the API.

### 4. Technical Implementation

#### Technologies Used
- **Frontend:** Next.js, React, TypeScript, React Query, Zustand, and Amplify integration.
- **Backend:** AWS SAM, API Gateway, Lambda, DynamoDB, and Cognito.
- **Source Structure:** `application`, `domain`, `interfaces`, `infrastructure`, and `shared` on the backend; `app`, `features`, `components`, `contexts`, `data`, `pages`, `sections`, and `utils` on the frontend.

#### Development Roadmap
**Phase 1 — Project Foundation**  
Set up the repository, align the stack, and build the serverless backend foundation and the main frontend shell.

**Phase 2 — Authentication & Profile**  
Connect Cognito, finalize the profile APIs, build route guards, and implement the onboarding flow.

**Phase 3 — Learning Experience**  
Deliver sessions, flashcards, dashboard views, profile screens, and supporting learning views to create a continuous user journey.

**Phase 4 — Stabilization & Report Finalization**  
Test API contracts, fix integration issues, complete the documentation, and standardize the Hugo report content.

### 5. Timeline & Milestones
- Week 1-2: learned the stack, set up the repository, and defined the scope.
- Week 3-4: built the backend and frontend foundations.
- Week 5-6: completed authentication, profile, and onboarding.
- Week 7-8: integrated the learning modules, tested the flows, and finalized the report.

### 6. Risk Assessment & Handling

| Risks | Handling Methods |
|--------|----------|
| **Route guard mismatch** | Put the check in both the proxy and app layout and keep it aligned with profile state. |
| **Auth/profile inconsistency** | Standardize DTOs and server actions, and test the GET/PATCH flows early. |
| **API contract drift** | Keep controller, use case, and repository responsibilities separated and test the contract regularly. |
| **Scope creep** | Prioritize the core flows and defer nonessential features. |

### 7. Expected Results
- **Experience**: users move from sign-in to the protected app area through one clear and consistent flow.
- **Reliability**: profile, onboarding, and access control stay synchronized, reducing frontend-backend state issues.
- **Scalability**: the layered architecture makes it easier to add new learning modules without rewriting the system.
- **Maintainability**: clear responsibility boundaries between frontend, backend, auth, and data keep the codebase easier to maintain.

### 8. Next Steps
- Expand the learning modules and supporting learner tools.
- Improve the dashboard, profile, progress tracking, and supporting screens.
- Standardize the bilingual report content and review links and images before submission.
- Continue refining flashcards, sessions, and related flows to complete the end-to-end experience.