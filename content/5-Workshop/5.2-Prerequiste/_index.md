---
title : "Project setup"
date : 2024-01-01 
weight : 2 
chapter : false
pre : " <b> 5.2. </b> "
---

#### Prerequisites
To work on Lexi, prepare the following tools and permissions:
- An AWS account with permission to manage CloudFormation, Lambda, API Gateway, Cognito, and DynamoDB.
- Python 3.13 for the backend.
- Node.js 20+ and pnpm for the frontend.
- AWS CLI and AWS SAM CLI for deployment and local testing.
- Git for source control.

#### Project layout
The internship project is split into two repositories:
- `lexi-be`: AWS SAM backend for authentication, profile APIs, and database access.
- `lexi-fe`: Next.js frontend for the learner interface.

#### Environment setup
1. Clone both repositories and open them in the workspace.
2. Configure the AWS profile for the target region used by the project.
3. Install backend dependencies and frontend dependencies.
4. Verify the toolchain before starting implementation.

```
aws configure
sam --version
python --version
node --version
pnpm --version
```

#### Section summary
After this preparation, the environment is ready for building and testing the Lexi backend and frontend in a consistent way.