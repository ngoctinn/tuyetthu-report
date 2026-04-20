---
title : "Deploy the Lexi backend"
date : 2024-01-01 
weight : 1 
chapter : false
pre : " <b> 5.3.1 </b> "
---

1. Open the `lexi-be` repository in the workspace.
2. Build the backend stack with SAM.

```
sam build --use-container
```

3. Deploy the stack to AWS.

```
sam deploy --guided
```

4. Provide the project stack name, target region, and the required IAM acknowledgement.
5. Confirm that the deployment creates the DynamoDB table, Cognito resources, API Gateway, and Lambda functions.
6. Save the outputs, especially the API URL, UserPoolId, and UserPoolClientId, because they are needed by the frontend.

#### Section summary
This step establishes the backend foundation for Lexi and prepares the values that the frontend will use during integration.