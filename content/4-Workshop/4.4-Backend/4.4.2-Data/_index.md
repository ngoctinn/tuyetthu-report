## Configuring Lexi Data
This page describes how Lexi uses a DynamoDB single-table design so profile, onboarding, flashcards, speaking sessions and progress all share one consistent storage layer.

## 1. Main configuration
- Review `config/database.yaml`.
- Define key design and access patterns before deploying.
- Separate the data groups clearly: profile, learning sessions, vocabulary, flashcards and progress state.

## 2. Verification
- Call read/write APIs.
- Confirm items are stored under the expected partition / sort keys.
- Check Lambda logs while DynamoDB is accessed.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 3. Result
After this step, Lexi's data layer is ready for the frontend and the main learning flows without hard-coding state on the client.
