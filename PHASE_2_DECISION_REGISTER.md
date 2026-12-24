# Phase 2 Architecture Decision Register

## Status

This register records options and recommendations for review. Decisions 2, 3,
and 6 below are **OWNER-APPROVED** exactly as scoped in their rows. Decisions
1, 4, 5, 7, 8, 9, and 10 remain **PENDING**. An approval is not evidence of
implementation and does not approve any other decision by implication. The
current IndexedDB layout is an existing compatibility constraint, not
approval for a future cloud source of truth or cutover.

| # | Decision | Options | Recommendation for discussion | Trade-offs | Approval |
| --- | --- | --- | --- | --- | --- |
| 1 | Authentication model | Email/password; passwordless email link; OAuth; remain local-only | Proposed: use Supabase Auth with one explicit sign-in method selected with the owner; define recovery, logout, session restoration, and expiry before cloud access. | Passwordless/OAuth can reduce password handling but add provider/configuration and recovery dependencies. Password login needs recovery and rate-limit UX. Auth changes access to a previously local workspace. | **PENDING** — approval required before creating accounts or gating workspace access. |
| 2 | Single-user vs multi-user | One owner per workspace; shared/multi-member workspace from first release | **OWNER-APPROVED:** initial scope is one authenticated account and one private workspace per account. No invitations, collaboration, membership roles, public sharing, or multi-user access in the initial release. Keep future extensibility, but do not implement those capabilities now. | Single-owner simplifies RLS and UX. Retrofitting future sharing requires explicit semantics, schema, and policy review. | **OWNER-APPROVED** for initial scope only; future collaboration remains outside this approval. |
| 3 | Workspace ownership | Direct `owner_id` on every row; workspace table with owner; membership relation | **OWNER-APPROVED:** each authenticated account owns exactly one private workspace initially; cloud records are associated with it. Database-side authorization and RLS enforce ownership. Never trust client-provided owner/workspace IDs as proof of authorization. Do not add an unnecessary membership table for the initial single-owner model. | A workspace boundary supports clear data grouping and future extensibility, but adds joins and RLS policy complexity. | **OWNER-APPROVED** for initial ownership and enforcement requirements; exact schema remains subject to Decision 4. |
| 4 | Database structure | One JSONB snapshot; normalized relational tables; mixed relational + JSONB | Recommendation for discussion: normalize core productivity relationships and AI records where the UI queries/updates them. Keep preference fields (`focus`, `theme`, `pom`) in a small settings row; use JSONB only for genuinely variable metadata after review. | Normalization gives FK integrity/queryability but requires mapping and schema evolution. JSONB reduces initial conversion but weakens constraints and query semantics. | **PENDING** — approval required before schema/migration SQL. |
| 5 | Local vs cloud source of truth | Local-first; cloud-first; controlled hybrid cutover | Recommendation for discussion: controlled hybrid transition. Keep current local state authoritative until opt-in migration is verified; require explicit cutover approval before cloud authority. After cutover, use one authoritative cloud workspace; local storage may support approved read-only cached viewing, not a second independently editable source. | Preserves current offline app and data while migration is evaluated. Cloud authority improves device consistency but changes failure and recovery behavior. | **PENDING** — source of truth and explicit cutover require separate approval. |
| 6 | Offline support | No offline reads/writes; cached read-only; queued offline edits | **OWNER-APPROVED:** allow cached local viewing when cloud connectivity is unavailable; do not allow offline mutations, queued offline writes, automatic synchronization, or bidirectional conflict resolution initially. Show connectivity and cache freshness; never silently present stale cached data as current cloud data. Preserve IndexedDB during migration and until explicit cutover approval. | Read-only cache avoids write conflicts but limits offline productivity. Freshness indication must be clear and reliable. | **OWNER-APPROVED** for initial offline behavior; this does not approve cutover or a source-of-truth choice. |
| 7 | Conflict resolution | Last-write-wins; optimistic version/CAS; field merge; user choice; single-writer | Recommendation for discussion: use server version/`updated_at` checks with explicit conflict reporting for any future concurrent writes; do not silently merge or overwrite. Define separate append-only or correction rules for history. | Version checks prevent unnoticed overwrites but add conflict UX. Last-write-wins is simple but can lose edits. Field merge is complex and may be semantically wrong. | **PENDING** — no multi-device or conflict behavior approved. |
| 8 | Backup and recovery | Local JSON only; client cloud export; provider-managed DB backups; layered | Recommendation for discussion: retain downloadable JSON plus documented cloud backup/restore and tested recovery. Decide encryption/custody and retention. Keep the local source until cloud migration verification and user sign-off. | Local exports are user-controlled but plaintext and manual. Cloud backups improve recovery but create provider, retention, and access responsibilities. | **PENDING** — recovery testing is required before launch; encryption/custody and retention policy need approval. |
| 9 | Sensitive data handling | Allow arbitrary personal text; prohibit credentials only; classify/redact/encrypt selected fields | Recommendation for discussion: continue to prohibit provider credentials; warn that workspace text may be sensitive. Decide whether fields are excluded, encrypted separately, or subject to retention/deletion rules. | Strong exclusions reduce exposure but constrain note-taking. Field encryption complicates search and key recovery. No text-entry policy can reliably detect every secret. | **PENDING** — field policy and any encryption/key management need approval. |
| 10 | Future collaboration/sharing | No sharing; read-only share; multi-member roles; public links | The approved initial scope excludes sharing and collaboration. Future sharing models, if considered, require explicit product requirements and a role/ownership threat model; do not add share links or memberships now. | Deferring social features limits disclosure risk and authorization complexity. Future sharing requires new product and security decisions. | **PENDING** for any future collaboration/sharing scope; initial exclusion is already covered by approved Decision 2. |

## Confirmed facts and constraints

- The current app is a local-only vanilla JavaScript application.
- Its IndexedDB contract is `pos` / version `1` / `kv` / key `s`.
- The current UI includes all workspace collections in one snapshot.
- No Supabase project, cloud database, authentication, or synchronization
  exists in this repository.
- Never place a Supabase service-role/secret key in the frontend.
- RLS and server-enforced ownership are mandatory if account-owned cloud
  records are introduced.
- The original IndexedDB workspace must remain intact during migration.

These facts do not imply implementation of any approved decision or settle the
remaining pending choices.

## Requested review

Review pending decisions #1, #4, #5, and #7–#10 before the corresponding
implementation work. In particular, authentication method, normalized
schema, source-of-truth/cutover, conflict handling, backup encryption/custody,
sensitive-data policy, and future collaboration remain unresolved. Owner
approval of Decisions 2, 3, and 6 does not approve these choices or authorize
cloud persistence or synchronization.

