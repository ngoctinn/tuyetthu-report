---
title: "Implementation Summary"
date: 2026-04-21
weight: 2
chapter: false
pre: " <b> 2. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

This section summarizes the project that was actually delivered during the internship, so readers can see what Lexi already achieved instead of what it only planned to do.

# Lexi Platform Delivered
## English Speaking Practice Web App with Completed Backend and Frontend Workflows

### 1. Executive Summary
Lexi is the internship project delivered during the internship. It is a web platform for English learning that brings together authentication, user profile management, onboarding, and the main learning experience in one system. The project is split into `lexi-be` and `lexi-fe`: the backend runs on AWS serverless services, and the frontend is built with Next.js. By the end of the internship, the main user journey from sign-in to the protected application area was implemented and connected end to end.

### 2. Project Context
Lexi was created to address a practical learning need: many learners need a simple space to practice speaking regularly, keep track of progress, and review study materials without moving between disconnected tools. The delivered solution combines the features that matter most for that workflow, including a clear application shell, authenticated access, profile data, and the main learning interfaces.

### 3. Delivered Architecture
The implemented system uses a serverless AWS backend for the core application logic and a Next.js frontend for the user interface. The backend exposes profile and application APIs through API Gateway and Lambda, stores application data in DynamoDB, and secures access with Amazon Cognito. The frontend consumes those APIs and renders the learner experience in the browser. The architecture used in the delivered project is shown below:

![Lexi Backend Architecture](/images/2-Proposal/edge_architecture.jpeg)

![Lexi Platform Architecture](/images/2-Proposal/platform_architecture.jpeg)

### AWS Services Used
- **Amazon API Gateway**: exposes backend endpoints for the frontend.
- **AWS Lambda**: runs backend logic for profile and related features.
- **Amazon Cognito**: handles authentication and user identity.
- **Amazon DynamoDB**: stores application data for the backend.
- **AWS SAM**: manages backend infrastructure as code.

### Component Layout
- **Frontend**: `lexi-fe` provides the web interface with Next.js and React.
- **Backend API**: `lexi-be` serves the profile and application APIs.
- **Authentication**: Amazon Cognito manages login and secure access.
- **Data Storage**: DynamoDB stores user-related records and application data.
- **Deployment Model**: the backend is organized as AWS serverless resources and the frontend is deployed as a separate web application.

### 4. Implemented Scope
The completed work is grouped below so the delivered value is visible at a glance:

1. Built the backend foundation with SAM, authentication, database resources, and profile APIs.
2. Connected the frontend to the backend through shared API calls and authenticated requests.
3. Implemented the guarded application flow so signed-in users enter the protected app area instead of public pages.
4. Delivered the onboarding and profile flows so new users can complete setup and existing users can update their information.
5. Organized the app into reusable frontend and backend layers so the codebase remains maintainable.
6. Prepared the report site and documentation that capture the internship work in a readable form.

### 5. Delivery Timeline
- Week 1-2: learned the stack, set up repositories, and aligned the backend and frontend foundations.
- Week 3-4: confirmed the architecture and established the main backend and frontend structure.
- Week 5-6: implemented the core APIs, protected routes, and user-facing flows.
- Week 7-8: tested the system, fixed issues, polished the result, and prepared the final report.

### 6. Technical Notes
The project deliberately uses serverless building blocks so the delivered system stays simple to operate and inexpensive to run. The backend avoids always-on servers, and the frontend is separated cleanly from the API layer, which makes the solution easier to extend later.

### 7. Challenges and Resolutions
The main challenges were integrating frontend and backend behavior, keeping authentication consistent with the data model, and keeping the scope focused enough to finish on time. These were handled by testing API contracts early, keeping the feature set small and practical, and iterating on the delivered flows rather than expanding into unneeded extras.

### 8. Final Outcomes
Lexi now exists as a working full-stack learning platform with a serverless backend, a modern frontend, and a clear route from authentication to the main application. The project demonstrates practical AWS usage, a clean separation of responsibilities, and a complete internship outcome that can be extended later with additional learning features.