# Development Roadmap

## Completed inspection milestone

- Inspected all tracked source files and Git status.
- Confirmed current modules, themes, responsive layout, state model, and
  IndexedDB implementation.
- Documented backup, migration, security, schema, and architecture plans.
- Made no runtime or database changes.

## Recommended next tasks

1. ~~Add a versioned backup envelope and downloadable export while preserving the
   `pos` database and current restore behavior.~~ **Completed in v0.1.0.**
   Implemented in `script.js`: `makeBackupEnvelope`, `parseBackupDocument`,
   `validateBackup`, `exportBackup`, and `impFile`. Format documented in
   `BACKUP_AND_RECOVERY.md`.
2. Extract and test the local data-access and validation services without
   changing the UI.
3. Add focused browser tests for backup/restore, relationships, themes, and
   storage failure handling.
4. Finalize the PostgreSQL schema from representative exports and add RLS
   migrations.
5. Add Supabase authentication and protected application bootstrap.
6. Implement resumable, idempotent migration with count and relationship
   verification.
7. Add cloud CRUD and explicit synchronization/conflict behavior.
8. Validate desktop/mobile behavior and perform live integration testing.

## Scope guard

Do not introduce a framework, Express server, fake authentication, seed reset,
automatic local deletion, or deployment until the relevant design decision and
review evidence exist.
