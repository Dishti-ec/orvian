# Backup and Recovery

## Implemented backup format

Settings downloads a JSON file named `orvian-backup-YYYY-MM-DD.json`. Its
envelope contains:

- `format`: `orvian-workspace-backup`
- `version`: `1`
- `application`: `Orvian`
- `exportedAt`: ISO 8601 UTC timestamp
- `metadata`: existing IndexedDB database/store/key and snapshot format version
- `workspace`: complete JSON-compatible workspace snapshot

The snapshot includes all current collections and settings: projects, phases,
milestones, tasks, ideas, notes, weekly reviews, activity log, focus, theme,
focus timer history, and AI ecosystem records.

Example envelope:

```json
{
  "format": "orvian-workspace-backup",
  "version": 1,
  "application": "Orvian",
  "exportedAt": "2026-12-22T09:38:05.648Z",
  "metadata": {
    "databaseName": "pos",
    "databaseVersion": 1,
    "objectStore": "kv",
    "snapshotKey": "s",
    "snapshotSchemaVersion": 1
  },
  "workspace": {
    "projects": [],
    "phases": [],
    "ms": [],
    "tasks": [],
    "ideas": [],
    "notes": [],
    "reviews": [],
    "log": [],
    "focus": "",
    "theme": "system",
    "ai": {
      "emails": [],
      "regs": [],
      "log": [],
      "plats": []
    }
  }
}
```

Import supports this envelope and valid legacy raw workspace snapshots. It
validates required collections, record shapes, safe unique IDs, the seven
supported themes, and project/phase/milestone/task/note/AI references before
asking for replacement confirmation. Credential-like property names are
rejected for both import and export.

Restore persists with a single IndexedDB `kv` transaction and only updates the
in-memory workspace after transaction completion. A failed write keeps the
previous state; if rendering unexpectedly fails after a successful write, the
previous stored snapshot is written back.

## Remaining recovery limits

Backups are plain JSON and are not encrypted. Download success means the
browser prepared and initiated the download; the application cannot verify
that the user retained the file. There is no checksum or automatic/cloud
recovery copy. The reset action remains a separate confirmed destructive
operation.

Maintain the local database until any future cloud migration is verified.
Cloud recovery, checksums, encryption, and a pre-restore automatic export are
not implemented in this task.

