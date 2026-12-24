# Phase 2 Migration Design

## Status and non-goals

Design only. No backup import, cloud connection, schema migration, IndexedDB
write, or workspace mutation was performed for this document. This proposal
assumes the verified source contract `pos` database version `1`, object store
`kv`, key `s`, with one JSON workspace snapshot.

The original local snapshot must remain unchanged and readable throughout
migration and after cutover. Migration must never reset, reseed, clear, or
automatically overwrite it.

## Recovery snapshot and operational offline cache

Keep the **original migration recovery snapshot** distinct from the future
**operational offline cache**:

- The original recovery snapshot is the validated, frozen source used for the
  migration. Preserve it during migration and cutover; do not automatically
  overwrite or delete it. Keep it available as a recovery artifact, subject
  to the backup/recovery policy that is still pending approval. After cutover,
  it must not be an independently editable workspace.
- The operational cache is a separate, read-only copy for viewing workspace
  data when cloud connectivity is unavailable. Only after cloud authority has
  been explicitly approved may this cache be refreshed from verified cloud
  state. Refreshing the cache must never overwrite the original recovery
  snapshot. Display connectivity and cache freshness, and never present stale
  cached data as current cloud data. Do not allow offline edits, queued writes,
  or automatic conflict resolution.

Cache refresh and cloud cutover are separate operations: refreshing cached
data does not itself authorize cloud authority. The original validated
snapshot and cache may require separate storage identities or locations to
ensure cache refresh cannot replace recovery data. The exact storage identity,
location, and implementation strategy remain pending the relevant
architecture and source-of-truth decisions. Do not prescribe a final
IndexedDB schema or write the operational cache into the existing
`pos`/`kv`/`s` snapshot. This distinction is a design requirement only; no
cache, refresh behavior, migration, or cutover has been implemented.

## Source data and mapping

Read the actual current record shapes from
[`PHASE_2_ARCHITECTURE_REVIEW.md`](./PHASE_2_ARCHITECTURE_REVIEW.md). The
top-level collections are projects, phases, `ms`, tasks, ideas, notes,
reviews, main activity `log`, root `focus`, root `theme`, optional `pom`, and
nested `ai` collections (`emails`, `regs`, `log`, `plats`).

Map source IDs exactly where present. They are short random base-36 strings,
not UUIDs. Do not rewrite IDs silently. Reviews and main activity items have
no source ID; do not invent or backfill a purported original ID. Give each
such source record a durable migration mapping, keyed by migration identity
and its position in the frozen source:

| Mapping attribute | Required meaning |
| --- | --- |
| Source collection | Exact source path, such as `reviews` or root `log`. |
| Source position | Zero-based array index in the immutable frozen snapshot. |
| Source fingerprint | SHA-256 fingerprint of that frozen workspace snapshot. |
| Destination record identifier | Actual generated destination primary key, not represented as a source ID. |
| Migration version | Explicit version of the mapping/import procedure. |

Persist this mapping durably so it survives browser reloads and interrupted
imports. Store it with the cloud migration metadata, not in the existing
IndexedDB schema. A mapping and its destination row must be committed
atomically where the database permits; retries must look up and reuse the
mapping rather than create a duplicate. Include the migration/workspace scope
in the mapping key. Preserve original array order independently of destination
IDs.

### Deterministic source fingerprint

Before migration, compute a deterministic SHA-256 fingerprint of the canonical
representation of the frozen workspace snapshot. This is a design
requirement; no fingerprint implementation exists today.

- Canonicalize the complete `workspace` value, including every collection,
  root setting, nested AI collection, unknown/legacy property, and array
  element. Do not hash only selected tables or omit empty collections.
- Exclude backup-envelope metadata such as export timestamp and filename;
  those can change without the workspace changing.
- Use a documented, pinned canonical JSON algorithm (for example, RFC 8785
  JSON Canonicalization Scheme): recursively canonicalize object keys and
  JSON scalar representations, while preserving array order exactly.
- JSON has no `undefined` value. For a JSON backup, a missing property remains
  absent; do not collapse absence, `null`, `""`, and `0` into one value. If a
  future source is read before JSON serialization and contains JavaScript
  `undefined`, define and test its normalization explicitly rather than
  silently conflating it with another value.
- Encode the canonical bytes as UTF-8 and compute SHA-256; record the
  algorithm/version and lowercase hex digest with the preflight and migration
  record.

Use the fingerprint, source schema/backup version, destination workspace, and
migration version together to identify an import run and make retries
idempotent. A changed source snapshot produces a different fingerprint and
invalidates the old preflight and its resume authorization; stop and require a
new preflight. Do not treat an identical fingerprint as permission to
overwrite cloud records that have changed since import.

Relationships to preserve and validate:

- `phases.p` -> `projects.id`.
- `ms.ph` -> `phases.id`; `ms.p` -> the same phase's project.
- `ms.dep` -> another milestone in the same project, or empty.
- `tasks.p` -> project when nonempty.
- `tasks.m` -> milestone when nonempty and in the same project.
- `tasks.par` -> another task when nonempty; detect self-links and cycles.
- `notes.p` -> project when nonempty.
- `ai.regs.e` -> email account; `ai.regs.p` -> platform.
- AI activity references to registration/email/platform -> matching records
  when those IDs are present.

Preserve values and ordering; do not assign SQL types based on assumptions.
Before any SQL implementation, produce and review a field-by-field mapping
specification with source path, observed values, required/optional status,
missing/null/empty/zero semantics, proposed target field/type or an explicit
unresolved marker, transformation, and verification rule.

The mapping must specifically resolve:

- `reviews.rf` (reflection) and `reviews.nx` (next-week priorities), including
  whether either can be missing, null, empty, or non-string in representative
  backups. Preserve review array order and do not assume dates uniquely
  identify reviews.
- Optional and legacy `ai.regs` fields, including allowance/usage values,
  date values, status/reset-source fields, and absent versus empty values.
- Optional and legacy `ai.log` fields and events. Preserve the source order of
  both root `log[]` and `ai.log[]`; do not sort by timestamp or generated ID.
- Empty string, `null`, absent property, JavaScript `undefined` if present
  before JSON freezing, and numeric zero as distinct cases wherever the source
  distinguishes them. JSON backups cannot encode `undefined`; do not claim
  that absent properties reveal whether the original in-memory value was
  `undefined`.
- Epoch-millisecond values (`cr`, task `done`, note `up`, root `log.t`) versus
  date-only values (`due`, `tgt`, review `dt`, planned `my`, `pom.d`) versus
  ISO text (`ai.emails[].added`, AI registration dates, `ai.log[].t`).
  Confirm units, invalid/zero semantics, time zone handling, and precision
  from source and representative real backups before choosing destination
  types.

Do not invent target types for legacy or optional values not established by
the source. Inspect representative real backups, record unresolved cases, and
obtain schema approval before SQL implementation.

## Preflight and backup gate

1. Require an authenticated account and use the one private workspace owned by
   that account, consistent with OWNER-APPROVED Decisions 2 and 3. Do not
   accept a client-provided workspace/owner ID as authorization.
2. Ask the user to export and retain a local JSON backup. Safely parse the
   selected file and validate its envelope and complete workspace snapshot
   before proceeding.
3. Create an immutable validated backup snapshot (or an equivalent frozen
   representation) for this run. The import must read only that frozen source,
   not live, mutable IndexedDB state. Compute and retain its fingerprint and
   collection counts.
4. Validate record shapes, source ID uniqueness, enums, dates/numeric values,
   references, parent/dependency cycles, and cross-project consistency.
5. Present preflight errors with record/collection context. Do not partially
   import invalid data or silently discard fields. Require an explicit
   resolution for duplicates, invalid links, unsupported values, or conflicts.
6. Before each resume/continuation, verify the frozen source fingerprint still
   matches the migration record. If the selected source artifact or the
   original workspace snapshot changes after preflight, invalidate that
   preflight, stop, and require a new export and preflight, even if an older
   frozen copy remains available. Read only the newly validated immutable
   snapshot during the new run; never migrate from a moving source.

## Resumable, retry-safe import

Create a durable migration record scoped to the authenticated owner, that
account's workspace, source fingerprint, source schema/backup version, and
migration version. Keep progress per collection/batch and source record key.
Persist ID-less-record mappings (including collection, zero-based source
position, fingerprint, destination ID, and migration version) durably, so a
browser reload or interrupted import can resume without generating duplicate
destination records. This metadata belongs in the future cloud migration
design; do not add it to the existing IndexedDB schema during this planning
phase.

Import in dependency order: workspace preferences; projects; phases;
milestones; tasks; ideas and notes; reviews; AI platforms and emails;
registrations; activity history. Respect links within each transaction/batch.
Use bounded batches and durable checkpoints. Prefer an RPC/transaction for each
batch when related rows must be atomic.

Retries must be idempotent. On an already-seen source key or durable mapping:

- If the existing imported row exactly matches the source, count it as
  already applied.
- If it differs, stop and report a conflict; never blindly upsert over a
  potentially edited cloud row.
- Never treat a duplicate source ID as permission to discard or merge a row.

Every request error must be visible to the user and recorded with the migration
stage and source key, without logging note bodies, tokens, or other sensitive
payloads. Network loss should leave a durable checkpoint and permit a safe
retry.

## Verification gate

Before offering cutover, verify:

1. Per-collection source and destination counts, including archived rows and
   nested AI collections.
2. Every source record has exactly one destination/mapping result.
3. Field-by-field canonical comparison for IDs, nullable/empty values,
   timestamps, status, text, and ordering-sensitive history.
4. Relationship validity and counts for each FK; no cross-workspace links.
5. User/workspace ownership for every inserted row, checked in the database.
6. Backup export from the cloud side can be restored to a test workspace and
   reproduces the verified data.

Count equality alone is insufficient: compare records and links. Record
verification evidence and migration fingerprint. The user must explicitly
confirm cutover after reviewing it.

## Rollback and preservation

The original IndexedDB `pos`/`kv`/`s` snapshot is preserved as the migration
recovery source and remains unchanged even after successful migration. Do not
delete or automatically overwrite it, including when refreshing an
operational offline cache. Before cutover, the app continues to use local
data. If cloud import fails, leave local behavior untouched and allow retry
from the checkpoint.

Distinguish rollback by whether cutover has occurred:

1. **Pre-cutover rollback:** remove only records created by the incomplete
   migration, scoped to its migration and workspace identifiers. Before
   removal, verify that none of those records has subsequent edits and that no
   later records, dependencies, or other state make deletion unsafe. If
   safety cannot be established, stop for explicit/manual recovery; do not
   cascade-delete or remove unrelated/current data. Retain migration evidence
   without sensitive text.
2. **Post-cutover recovery:** use a tested, approved backup/restore or other
   recovery procedure. Do not blindly delete imported records or overwrite
   newer cloud data with an older local snapshot. The local IndexedDB source
   remains preserved during migration and until explicit cutover approval,
   consistent with OWNER-APPROVED Decision 6.

## Decisions and prerequisites

The migration implementation is blocked on the pending authentication,
normalized schema, cloud source-of-truth/cutover, conflict rules, backup
recovery, and sensitive-data decisions. Single-account ownership and initial
read-only offline behavior are OWNER-APPROVED by Decisions 2, 3, and 6; that
approval does not authorize migration or cutover. See
[`PHASE_2_DECISION_REGISTER.md`](./PHASE_2_DECISION_REGISTER.md). This plan
does not authorize a Supabase project, migration, or synchronization.

