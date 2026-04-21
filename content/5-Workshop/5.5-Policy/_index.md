---
title : "Authentication and policy in Lexi"
date : 2026-04-21 
weight : 5 
chapter : false
pre : " <b> 4.5. </b> "
---

These access-control layers protect the full Lexi application flow, ensuring that only authenticated users reach the private area and that the backend receives only the permissions it needs.

- **Amazon Cognito** protects the application and identifies the user.
- **API Gateway** uses the Cognito authorizer to accept only valid requests.
- **Lambda execution roles** follow the principle of least privilege.
- **DynamoDB permissions** are restricted to the Lexi table only.

#### Example backend policy
```
{
  "Effect": "Allow",
  "Action": [
    "dynamodb:GetItem",
    "dynamodb:PutItem",
    "dynamodb:UpdateItem"
  ],
  "Resource": "<LexiAppTableArn>"
}
```

#### Verification steps
1. Try an unauthenticated request and confirm it is rejected.
2. Sign in and confirm the profile API works.
3. Check CloudWatch logs to confirm the backend receives the expected token and request body.

#### Section summary
This policy section shows how Lexi keeps access limited to authenticated users and only grants the backend the permissions it really needs.