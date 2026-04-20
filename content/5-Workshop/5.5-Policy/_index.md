---
title : "Access control and policy"
date : 2024-01-01 
weight : 5 
chapter : false
pre : " <b> 5.5. </b> "
---

Lexi uses multiple access-control layers to keep the application safe and simple to maintain.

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