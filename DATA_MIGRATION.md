# Data Migration Plan

## Verified source

The current source is IndexedDB database `pos`, version 1, object store `kv`,
key `s`. The value is a single JSON-compatible workspace object containing
projects, phases, milestones, tasks, ideas, notes, reviews, activity log,
preferences, and AI ecosystem data.

## Staged procedure

1. Export the local snapshot before any cloud operation.
2. Validate a backup schema version, timestamp, required collections, stable
   IDs, and all project/phase/milestone/task relationships.
3. Authenticate the user and create or select the account-owned workspace.
4. Import collections in dependency order: preferences, projects, phases,
   milestones, tasks, ideas, notes, reviews, AI data, and activity.
5. Use source IDs as idempotency keys or retain an explicit source-ID mapping.
6. Commit each resumable batch and record migration progress.
7. Verify counts, ownership, foreign keys, and relationship integrity.
8. Keep IndexedDB unchanged until the user explicitly confirms successful
   verification.

Retries must safely skip already imported records. A failed batch must surface
the error and preserve the last successful checkpoint. Rollback means deleting
only the newly created workspace records, after confirmation, or restoring from
the verified local export; it must never silently reset local data.

## Unknowns

The exact historical shape of user-created records, duplicate IDs, and any
older untracked schema versions are unknown until representative exports are
collected and tested.

