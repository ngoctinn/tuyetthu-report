## Frontend Setup for Lexi
Lexi's frontend lives in the `lexi-fe` repo and uses Next.js App Router, React 19, Tailwind CSS v4 and React Query.

## 1. Clone the repository

```bash
git clone https://github.com/NeuraX-HQ/neurax-web-app.git
cd lexi-fe
```

## 2. Install dependencies

```bash
pnpm install
```

## 3. Run the frontend locally

```bash
pnpm dev
```

## 4. Required environment variables

- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_AWS_REGION`
- `NEXT_PUBLIC_COGNITO_USER_POOL_ID`
- `NEXT_PUBLIC_COGNITO_CLIENT_ID`
- `NEXT_PUBLIC_WS_URL`

These values must come from backend outputs, not from hard-coded constants.

## 5. Screens to verify

- Public marketing pages.
- Login, signup and onboarding screens.
- Protected app shell and route guard.
- Dashboard, learn, flashcards, profile and speaking session.
- Admin and internal test routes if needed.

## 6. What to document

- How the frontend reads the backend outputs.
- Which routes are public and which are protected.
- Whether speaking session is using WebSocket or a mock fallback.
- Screenshots or logs right after each verified checkpoint.

### Evidence Placeholder

- Screenshot:
- Log:
- Output:

## 7. Result

After this step, `lexi-fe` moves from a standalone UI to a frontend connected to the real backend. The report should clearly show the public -> auth -> protected app shell -> onboarding guard -> dashboard flow in the actual UI.

[Continue to 4.4 Backend Setup](../4.4-Backend/)
