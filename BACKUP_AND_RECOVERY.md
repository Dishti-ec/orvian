# Backup and Recovery

## Current findings

Settings currently exposes a JSON copy of the in-memory state and accepts a
paste-based restore. The existing restore validates collections and several
relationships, saves the current workspace first, and reports failures. The
export has no explicit backup schema version or export timestamp, and there is
no downloadable file, checksum, encrypted backup, or automated recovery copy.
The reset action intentionally replaces the workspace after confirmation.

## Required backup contract

The next implementation should export:

- `backupSchemaVersion`
- `exportedAt` in UTC
- application version
- complete workspace data, including preferences and AI records
- source database identity and migration metadata where applicable

Before restore, validate the envelope, supported version, collection shapes,
stable IDs, ownership-independent relationships, and duplicate/cyclic
references. Never replace data silently; require an explicit confirmation and
offer a pre-restore export. A failed restore must leave the prior workspace
loaded and persisted.

## Recovery strategy

Maintain the local database until cloud migration verification succeeds.
Support local export download, verified restore, and cloud recovery from
server-side backups. Document the recovery point objective, retention policy,
and who can access backups before production launch.

