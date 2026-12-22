# Orvian

Orvian is currently a dependency-free, browser-based personal project workspace.
It is local-first: the application stores one serialized workspace snapshot in
IndexedDB and does not currently use a backend or authentication.

## Current development

The current milestone is repository inspection and engineering planning for an
incremental full-stack upgrade. Runtime behavior and the existing IndexedDB
database have intentionally not been changed.

Open `index.html` in a modern browser to run the current application. No build
step or package installation is required.

See:

- [ARCHITECTURE.md](./ARCHITECTURE.md) for the verified baseline and target design.
- [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md) for the proposed PostgreSQL model.
- [DATA_MIGRATION.md](./DATA_MIGRATION.md) for the staged migration plan.
- [BACKUP_AND_RECOVERY.md](./BACKUP_AND_RECOVERY.md) for data protection work.
- [SECURITY.md](./SECURITY.md) for security requirements and open risks.
- [DEVELOPMENT_ROADMAP.md](./DEVELOPMENT_ROADMAP.md) for the recommended sequence.

