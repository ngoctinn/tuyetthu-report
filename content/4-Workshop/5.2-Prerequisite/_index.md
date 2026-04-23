---
title : "Environment setup"
date : 2026-04-21 
weight : 2 
chapter : false
pre : " <b> 4.2. </b> "
---

#### Prepare for Lexi
To work on Lexi, prepare the following tools and permissions:
- An AWS account with permission to manage CloudFormation, Lambda, API Gateway, Cognito, and DynamoDB.
- Python 3.13 for the backend.
- Node.js 20+ and pnpm for the frontend.
- AWS CLI and AWS SAM CLI for deployment and local testing.
- Git for source control.

#### Lexi workspace layout
The internship project is split into three main parts in the workspace:
- `lexi-be`: AWS SAM backend for authentication, profile APIs, and database access.
- `lexi-fe`: Next.js frontend for the learner interface.
- `lexi-report`: Hugo site used to document progress, the workshop, and the final outcome.

#### Environment setup
1. Clone the workspace parts and open them in the same window.
2. Configure the AWS profile for the target region used by the project.
3. Install backend, frontend, and report-site dependencies.
4. Verify the toolchain before starting implementation.

```
aws configure
sam --version
python --version
node --version
pnpm --version
hugo version
```

#### Section summary
After this preparation, the environment is ready for building, testing, and documenting Lexi in one consistent setup. It is the starting point for the backend deployment, frontend integration, and final handover sections that follow.