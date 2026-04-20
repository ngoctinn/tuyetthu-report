---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

In this section, you need to summarize the real project you **plan** to develop during the internship.

# Lexi Platform
## English Speaking Practice Web App with AI Support and Flashcards

### 1. Executive Summary
Lexi is the real project developed during the internship. It is a web application that helps users practice English speaking with AI support and manage study progress through flashcards and user profiles. The system is split into two main parts: `lexi-be` as the AWS serverless backend and `lexi-fe` as the Next.js frontend. The backend handles authentication, profile data, and API access through AWS services, while the frontend provides the user interface for learners.

### 2. Problem Statement
### What’s the Problem?
Many English learners struggle to practice speaking regularly because they lack a simple environment for guided practice, progress tracking, and quick review of learning materials. Existing tools are often fragmented, too complex, or not tailored for beginner-friendly daily use.

### The Solution
Lexi provides a focused learning experience that combines AI-supported speaking practice, flashcards, and a user-friendly dashboard. The backend is built with AWS SAM and Python, using Amazon API Gateway, AWS Lambda, Amazon Cognito, and DynamoDB for authentication and profile management. The frontend is built with Next.js and React, giving users a clean interface to access the learning features. This separation keeps the system simple, scalable, and easy to maintain.

### Benefits and Return on Investment
Lexi helps learners practice speaking more consistently, review vocabulary faster, and manage their learning in one place. For the internship project, it also demonstrates practical use of AWS serverless architecture, modern frontend development, and clean separation between backend and frontend. The project is suitable as a real portfolio product because it is built from scratch and can be extended with more learning features later.

### 3. Solution Architecture
The platform uses a serverless AWS backend for the core application logic and a Next.js frontend for the user interface. The backend exposes profile-related APIs through API Gateway and Lambda, stores application data in DynamoDB, and secures user access with Amazon Cognito. The frontend consumes the backend APIs and renders the user experience in the browser. The architecture is outlined below:

![Lexi Backend Architecture](/images/2-Proposal/lexi_backend_architecture.png)

![Lexi Platform Architecture](/images/2-Proposal/lexi_platform_architecture.png)

### AWS Services Used
- **Amazon API Gateway**: Exposes backend endpoints for the frontend.
- **AWS Lambda**: Runs backend logic for profile and related features.
- **Amazon Cognito**: Handles authentication and user identity.
- **Amazon DynamoDB**: Stores application data for the backend.
- **AWS SAM**: Manages backend infrastructure as code.

### Component Design
- **Frontend**: `lexi-fe` provides the web interface with Next.js and React.
- **Backend API**: `lexi-be` serves profile and application APIs.
- **Authentication**: Amazon Cognito manages login and secure access.
- **Data Storage**: DynamoDB stores user-related records and application data.
- **Deployment Model**: The backend is organized as AWS serverless resources and the frontend is built as a separate web application.

### 4. Technical Implementation
**Implementation Phases**
The project is developed in small, practical stages so the backend and frontend can evolve together:
- Build the project scope and architecture: define the core learning features and the separation between `lexi-be` and `lexi-fe`.
- Set up the backend foundation: create the SAM project, configure authentication, database, and profile APIs.
- Build the frontend foundation: create the Next.js app structure, pages, and reusable components.
- Integrate and test: connect frontend calls to backend APIs, verify authentication, and test core flows.

**Technical Requirements**
- Backend: AWS SAM, Python, API Gateway, Lambda, Cognito, and DynamoDB.
- Frontend: Next.js, React, TypeScript, and AWS Amplify integration where needed.
- Code structure: clear separation between application, domain, infrastructure, and interface layers in the backend.
- User experience: simple and beginner-friendly UI for English learning workflows.

### 5. Timeline & Milestones
- Pre-Internship: review the project idea and define the basic architecture.
- Internship Week 1-2: study the stack, set up the repositories, and align backend/frontend foundations.
- Internship Week 3-6: implement core backend APIs, frontend pages, and data flow.
- Internship Week 7-8: test, polish, and prepare the project for reporting.

### 6. Budget Estimation
The project is designed to keep infrastructure costs low by using serverless services and a small number of managed resources.

### Infrastructure Costs
- **AWS Lambda**: low usage for backend functions.
- **Amazon API Gateway**: small number of requests for application APIs.
- **Amazon Cognito**: authentication for end users.
- **Amazon DynamoDB**: lightweight storage for application data.
- **Frontend hosting**: Next.js deployment depending on the chosen platform.

Total cost is expected to stay low because the backend only serves a limited project scope and avoids always-on servers.

- **Development cost**: mainly time spent by the intern on implementation and testing.

### 7. Risk Assessment
#### Risk Matrix
- Feature scope changes: medium impact, medium probability.
- Integration issues between frontend and backend: high impact, medium probability.
- Authentication or data model mismatch: medium impact, low probability.

#### Mitigation Strategies
- Keep the project scope small and focused on core features.
- Test API contracts early between `lexi-be` and `lexi-fe`.
- Use clear data models and simple authentication flows.

#### Contingency Plans
- If a feature is too large, defer it and keep the MVP stable.
- If integration fails, isolate the issue by testing backend APIs independently first.

### 8. Expected Outcomes
#### Technical Improvements:
The project delivers a working English learning platform with a serverless backend and modern frontend. It shows practical AWS usage and a clean full-stack structure.

#### Long-term Value
Lexi can be extended with more speaking exercises, flashcard features, and AI-supported learning flows after the internship.