## Configuring Lexi Auth
This page describes how Lexi builds its authentication layer with Cognito so the frontend can sign in, receive tokens, and enter the protected part of the app.

## 1. Main configuration
- Review `config/auth.yaml`.
- Create a User Pool and App Client that match the `lexi-fe` login flow.
- Keep callback / redirect URLs aligned with `LoginUrl` and the frontend auth routes.

## 2. Outputs to capture
- `UserPoolId`
- `UserPoolClientId`
- `LoginUrl`

## 3. Verification
- Test sign-in from the frontend.
- Confirm tokens are issued correctly.
- Make sure protected routes only open after authentication.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 4. Result
After this step, Lexi's auth layer is ready for the frontend to consume in protected routes, onboarding and speaking sessions.
