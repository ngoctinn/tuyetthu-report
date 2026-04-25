## IAM, Cognito and Resource Permissions in Lexi
This page records how Lexi locks down access for the backend and the resources around it.

## 1. Goal
- Use Cognito for user authentication.
- Grant least privilege to Lambda, DynamoDB and S3.
- Expose only the scope required by `lexi-fe`.

## 2. What to describe
- The identity boundary between the user and the backend.
- Read/write permissions that match the business flow.
- How the frontend receives tokens and sends requests safely.

## 3. Verification
- Confirm that only a valid token can call the API.
- Confirm that requests outside the allowed scope are rejected.
- Record logs or screenshots as evidence.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 4. Result
After this step, the report shows that Lexi controls permissions on resources instead of giving every component broad shared access.
