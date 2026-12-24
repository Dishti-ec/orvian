# Phase 2 Security Review

## Status and scope

This is a read-only source/configuration assessment, not a penetration test or
cloud security audit. **Verified** statements describe code and repository
files. **Potential risk** describes exposure or behavior that depends on
deployment, browser origin, or user-entered content. No authentication,
Supabase project, live database, or cloud policy was tested.

## Current security facts

| Area | Verified implementation |
| --- | --- |
| Authentication and identity | No sign-up, login, logout, recovery flow, session, user profile, owner ID, or authorization mechanism exists. |
| Storage location | Workspace data is in the browser's IndexedDB database `pos`, version 1, object store `kv`, key `s`. There is no backend request path in the app. |
| Privacy/encryption | No application-level encryption, access control, or device lock is implemented. IndexedDB is scoped by the browser's origin/profile; it is not an encrypted/private vault. |
| Same-origin scripts | JavaScript executing in the same origin can generally access that origin's IndexedDB. A compromised same-origin script or successful script injection could therefore read workspace data. |
| External resources | `index.html` loads Google Fonts CSS. No backend or third-party data-sync SDK is present. The font request exposes ordinary request metadata to that service; no workspace JSON is intentionally included in that request. |
| Free-text entry | Tasks, project descriptions, ideas, notes, weekly reflections, AI account notes, and usage-event notes accept user text. These fields can contain sensitive material; the UI does not prevent users from entering secrets. |
| AI Ecosystem | Stores email addresses, account names/categories/notes, platform registrations, plan/usage/reset metadata, and activity notes. Its UI warns not to store passwords or tokens. There are no intentional credential fields. |
| Backup files | Export is ordinary JSON. It is readable and modifiable by anyone who obtains the file. No encryption, signature, or checksum is applied. |
| Restore validation | Backup parsing checks envelope/version when present, required collection shapes, selected field types/enums, IDs and many relationships. Raw legacy snapshots are accepted. Unknown properties and all possible malformed/hostile values are not covered by a strict closed schema. |
| Credential scan | The import/export guard examines property names for credential-like words. It does not inspect free-text values, detect secrets under innocuous names, or guarantee the absence of credentials. |
| Startup | IndexedDB startup errors are surfaced and do not intentionally seed over inaccessible saved data. Persisted snapshots are not passed through the full backup validator during startup. |

## Confirmed protections versus absent controls

**Implemented:** origin-scoped browser storage; local form validation in selected
flows; HTML escaping in many display paths; backup shape/reference validation;
restore confirmation; explicit storage failure reporting; an AI UI warning
against storing credentials.

**Not implemented:** authentication, account ownership, encryption at rest
controlled by Orvian, RLS, server authorization, CSP configuration, CSRF
controls, cloud secret management, automatic backup retention, or a complete
input/output security review. Local browser origin isolation should not be
described as account-level privacy.

The rendering layer builds HTML strings and assigns them through `innerHTML`.
Many user values are escaped, but this architecture needs a systematic
context-specific review before hosting data-bearing accounts on a shared
origin. Structural validation is not a substitute for safe HTML rendering,
authorization, or backup authenticity.

## Potential data risks

- A shared device, browser profile, browser extension, devtools user, local
  malware, or same-origin script may access locally stored data.
- Notes, tasks, project text, reflections, email metadata, and usage logs may
  contain personal or confidential information even though there are no
  password fields.
- A user can manually put credentials into text fields or import a modified
  workspace; the field-name scan cannot rule this out.
- Plain JSON backups can be copied, synchronized by another service, or
  exposed through filesystem access. Users need clear handling guidance.
- Imported JSON has no authenticity proof. Validation can reject many malformed
  records but cannot establish who authored the file or that it is trustworthy.
- If deployed on an origin with other scripts or third-party code, that code
  shares browser origin privileges. Minimize third-party scripts and define
  CSP/security headers before a cloud launch.

These are risk statements, not evidence that a breach or exploit has occurred.

## Proposed future security controls

1. Use Supabase Auth for an explicit account/session lifecycle, with approved
   account-recovery and session-expiry behavior.
2. Enable RLS on every user/workspace-owned table. Derive row access from
   authenticated identity and server-side ownership relations; never use a
   client-supplied owner ID as authorization.
3. Keep only the Supabase project URL and publishable/anon key in the browser.
   These are public identifiers protected by RLS, not secret credentials.
   Never expose service-role or secret keys in HTML, JavaScript, source maps,
   build artifacts, or documentation. Use a server/Edge Function only when a
   privileged operation is genuinely needed.
4. Separate rendering from data access; validate at UI/service/database
   boundaries; encode output for the correct HTML/attribute/URL context.
5. Decide whether sensitive text is allowed in each field, provide guidance,
   and avoid storing external provider credentials. Define retention and
   deletion behavior before cloud migration.
6. Protect session tokens using the selected client/session architecture,
   HTTPS, least privilege, CSP, dependency review, and XSS testing. A frontend
   key or frontend-only route guard is never authorization.
7. Test RLS using at least two distinct authenticated identities, each with its
   own private workspace. Attempt cross-workspace reads, inserts, updates, and
   deletes, including requests that substitute another user's workspace or
   owner ID. Verify enforcement in PostgreSQL, not only in UI behavior.
8. Define backup encryption, custody, retention, restore verification, and
   incident procedures. Do not imply JSON backup encryption exists today.

## Required pre-launch security tests (not yet implemented or run)

### Untrusted backup content and XSS

Treat every imported backup file as untrusted input, even when it has a valid
Orvian envelope and passes structural validation. Before cloud launch, conduct
XSS tests through the normal backup-import path using malicious text in notes,
task titles/details, project names/descriptions, ideas, review fields, AI
account/platform text, and activity messages. Include payloads that exercise
text-node, HTML attribute, URL, and other rendered contexts. Verify import does
not execute markup, event handlers, or script and that the content is rendered
as inert text or safely rejected.

Inventory and review every relevant `innerHTML` rendering path in
`script.js`, including nested templates and paths reachable after importing
records. Apply context-specific output handling: HTML text encoding is not
interchangeable with attribute encoding or URL validation. Validate URL schemes
before placing user-controlled values in links. Do not interpret backup
validation as sanitization or as proof that content is safe.

These are required future tests and reviews; no XSS testing, sanitizer
implementation, or comprehensive `innerHTML` audit has been completed here.

### Authentication, authorization, and frontend guards

Keep these concepts distinct:

- **Authentication** establishes which account is signed in (for example, via
  Supabase Auth).
- **Authorization** decides which workspace records that identity may access.
  PostgreSQL RLS and database-side ownership checks must enforce this.
- **Frontend route/view guards** improve UX by hiding protected screens from a
  signed-out user; they are not authorization and can be bypassed by a client.

The initial one-private-workspace-per-account product scope does not remove the
need for two-identity RLS tests. It is not evidence that isolation already
works. These tests must be run against an actual configured database before
launch; mocked policy checks must be reported separately from live integration
results.

## Decisions requiring approval

The sensitivity classification of workspace text, whether any sensitive notes
should be excluded or encrypted, backup encryption/custody expectations,
account sign-up method, and any collaboration/sharing beyond the approved
initial exclusion require product-owner approval. RLS and secret separation
are security requirements, not optional product preferences. The initial
single-owner model is approved; future membership/sharing design remains
pending.

