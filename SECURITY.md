# Security Plan

## Verified risks in the current app

- Data is browser-local and is not authenticated or encrypted by the app.
- There is no account identity or cross-user boundary.
- The current UI is suitable for a private local workspace, not shared hosting.
- AI account records are intended as inventory; the UI warns against storing
  passwords or tokens.

## Target controls

- Use Supabase Auth for sign-up, login, logout, session restoration, and
  password recovery.
- Keep only public client configuration in frontend code; never ship service
  role keys, database passwords, or provider credentials.
- Enable RLS on every workspace-owned table.
- Base policies on authenticated membership and workspace ownership.
- Validate inputs at the UI, service, and database layers.
- Use safe user-facing errors and detailed private logs.
- Keep manual AI usage tracking separate from external account authentication.
- Add destructive-action confirmation and session-expiry handling.

RLS and ownership tests are mandatory before enabling cloud writes. A mocked
test must not be reported as a live Supabase integration test.

