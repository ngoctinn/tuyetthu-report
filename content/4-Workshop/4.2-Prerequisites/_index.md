## Prerequisites
Before starting, prepare the correct toolchain for `lexi-be`, `lexi-fe`, and the report site.

## 1. AWS Account & Access
- Have an AWS account or profile configured to deploy and inspect the backend.
- Be able to read stack outputs such as `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, and `LoginUrl`.
- Make sure the region matches the one used by the deployed stack.

## 2. Local Machine Tools
- **AWS CLI v2**: inspect account, profile and outputs.
- **AWS SAM CLI**: build and deploy `lexi-be`.
- **Python 3.12**: runtime for backend Lambdas.
- **Node.js 20+**: run `lexi-fe`.
- **pnpm**: recommended package manager for the frontend.
- **Git**: clone and sync the repositories.
- **Docker Desktop**: support local build/test when needed.
- **Postman or an equivalent tool**: test REST APIs.
- **Modern browser**: test login, route guards and the app shell.
- **Hugo**: if the report site needs to be run or verified locally.

## 3. Project Configuration
- Check the frontend env files such as `.env.local` or the corresponding sample file.
- Confirm that `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_AWS_REGION`, `NEXT_PUBLIC_COGNITO_USER_POOL_ID`, `NEXT_PUBLIC_COGNITO_CLIENT_ID`, and `NEXT_PUBLIC_WS_URL` will be filled from backend outputs.
- Make sure the workspace opens `lexi-be`, `lexi-fe`, and `lexi-report` together.

## 4. Expected Result
- The toolchain is ready for backend, frontend, and report work.
- The writer knows which outputs must be checked before moving into deploy and integration steps.
- All important configuration variables are listed clearly to avoid backend/frontend mismatches.

[Continue to 4.3 Frontend Setup](../4.3-Frontend/)
