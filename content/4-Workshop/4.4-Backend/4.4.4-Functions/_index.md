## Lexi Functions Layer
The Lambda functions in Lexi handle the real business logic of the system, from auth and profile to onboarding, vocabulary, speaking sessions and internal admin flows.

## 1. Main function groups
- **Auth helpers**: token checks, callback handling and session state.
- **Profile / onboarding**: read and write user data.
- **Vocabulary**: translate words and support learning flows.
- **Speaking session**: store turns, connect realtime replies and update session state.
- **Admin / scenario**: support internal management and seeded content.

## 2. How each function should be written
- Each function needs its input, output and data dependencies.
- Each function needs a log or test case used for verification.
- If a function is still mock-first, say so at the start of the section.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 3. Result
After this step, Lexi's function layer is organized by business domain so the report is easier to follow.
