This step documents the policy and hardening layer of Lexi, meaning the way the system keeps a clear boundary between public and protected content instead of exposing every route externally.

## 1. Goal
- Protect Lexi routes, APIs and data with least privilege.
- Reconfirm the public marketing -> auth -> protected app shell -> onboarding guard -> dashboard boundary.
- Check any realtime permissions needed for speaking sessions.

## 2. Access design
- Cognito handles authentication and token issuance.
- API Gateway only exposes the routes designed for `lexi-fe`.
- DynamoDB and S3 are granted only the minimum scope needed by the backend.
- If WebSocket is used, connection-management permissions must be kept narrow.
- If an admin route exists, clearly describe the role gate or guard on the frontend/backend boundary.

## 3. Allowed / denied tests
- Try access without login to confirm it is blocked.
- Try the API with a valid token to confirm it is allowed.
- Try a request outside the allowed scope to verify policy enforcement.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 4. Result
After this step, the report should show that Lexi has a clear enough protection layer so users can only enter the private area after auth and route guards.

[Continue to 4.6 CI/CD](../4.6-CICD/)
