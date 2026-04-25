## Backend Setup for Lexi
Lexi's backend lives in the `lexi-be` repo and is built with AWS SAM and Python 3.12. The goal of this page is to deploy the backend sandbox and capture the outputs consumed by the frontend.

## 1. Prepare the backend repository

```bash
cd lexi-be
```

## 2. Install dependencies

```bash
python -m pip install -r src/requirements.txt
python -m pip install -r tests/requirements.txt
```

## 3. Build and deploy the sandbox

```bash
sam build
sam deploy --guided
```

If you need a local smoke test before deploying, use:

```bash
sam local start-api
sam local invoke <FunctionName> --event events/<payload>.json
```

## 4. Main resource layers

Inside `template.yaml` and the nested stack files, the report should highlight these layers:

1. **Auth**: Cognito User Pool, App Client and callback flow.
2. **Data**: DynamoDB single-table for profile, session, flashcards and progress.
3. **API / Functions**: Lambda handlers for profile, onboarding, vocabulary, admin and speaking.
4. **Realtime**: WebSocket API for speaking sessions.
5. **Storage**: S3 for media and internal artifacts.

## 5. Outputs to capture

| Output | Used for |
|--------|----------|
| `ApiUrl` | REST API consumed by `lexi-fe` |
| `WebSocketUrl` | Realtime speaking session |
| `UserPoolId` | Frontend Cognito config |
| `UserPoolClientId` | Login and callback flow |
| `LoginUrl` | Send users into the auth flow |

## 6. Verification steps

- Call the API with Postman or an equivalent tool.
- Check Lambda logs while a request is processed.
- Confirm the expected data was written to DynamoDB.
- Make sure the frontend can read the values through `NEXT_PUBLIC_*`.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 7. Result

After this step, the backend becomes the actual contract for the frontend. The report should state clearly that Lexi now has its own API, auth and realtime layer for the later workshop steps to consume.

[Continue to 4.5 Policy and Hardening Checks](../4.5-Policy-and-Hardening/)
