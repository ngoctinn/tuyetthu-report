## Introduction
This workshop records the delivery flow of Lexi: setup -> backend deployment -> frontend integration -> policy -> cleanup. The goal is to connect `lexi-be`, `lexi-fe`, and `lexi-report` into one coherent workflow instead of treating each lab as a disconnected tutorial.

## Overall Architecture

![Lexi Architecture](/images/architect.jpg)

## Delivery Summary

| Phase | What happens | Key outputs |
| :--- | :--- | :--- |
| Setup | Toolchain, env, workspace | Ready to deploy |
| Backend | SAM deploy, API, WebSocket, Cognito | `ApiUrl`, `WebSocketUrl`, `UserPoolId`, `UserPoolClientId`, `LoginUrl` |
| Frontend | Env vars, App Router, auth guard | `NEXT_PUBLIC_*` |
| Policy | Allowed/denied, least privilege | Route and data protection |
| Cleanup | Teardown and final verification | Handover ready |

## What must be proven

- The public marketing -> auth -> protected app shell -> onboarding guard -> dashboard flow.
- Real checkpoints for profile, onboarding and speaking sessions.
- Screenshots, logs or outputs must be placed right after each verified checkpoint.
- If any step is still mock or incomplete, state that clearly instead of presenting it as done.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

[Continue to 4.2 Prerequisites](../4.2-Prerequisites/)
