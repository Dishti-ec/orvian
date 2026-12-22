# Orvian Architecture

## Inspection status

| Finding | Status |
| --- | --- |
| `index.html` is the browser entry point | Verified |
| `script.js` contains rendering, state, actions, and persistence | Verified |
| `style.css` contains the complete visual system and responsive rules | Verified |
| No framework, package manifest, test runner, or backend is tracked | Verified |
| The app can be upgraded incrementally without replacing the UI | Proposed |
| Supabase Auth and PostgreSQL are the target cloud services | Proposed |

## Current architecture

The application is a single-page application built from three files. Navigation
selects one of the views in `script.js`; views return HTML strings and actions
mutate the in-memory `S` object before rendering again. Forms use a shared
dialog helper and inline event handlers.

Persistence is implemented by opening IndexedDB database `pos`, version `1`,
with one `kv` object store. The complete state object is stored under key `s`.
Writes are serialized through a promise queue and debounced for most edits.
Initialization does not seed data when storage fails.

## Verified module inventory

Today, Command Centre, AI Ecosystem, My Tasks, Projects, Milestones, Calendar,
Ideas & Inbox, Notes, Activity, Weekly Review, Archive, Settings, global search,
quick capture, and the focus timer are present in the navigation or runtime.
The seven themes are `system`, `light`, `dark`, `sunset`, `ocean`, `forest`,
and `grape`. Responsive navigation changes to a bottom bar below 760px.

## Target architecture

Keep the existing HTML/CSS/JavaScript UI initially. Add a small data-access
layer with adapters:

1. `LocalWorkspaceStore`: reads and writes the existing IndexedDB snapshot.
2. `BackupService`: versioned export, validation, relationship checks, and
   explicit restore confirmation.
3. `CloudWorkspaceStore`: authenticated Supabase CRUD and synchronization.
4. `MigrationService`: resumable, idempotent local-to-cloud import.

UI modules should call service interfaces rather than access IndexedDB or
Supabase directly. The first cloud release should use authenticated writes and
server-side ownership enforcement before enabling cross-device sync.

## Decisions still required

- Whether cloud sync is cloud-first or local-first after sign-in.
- Conflict policy for concurrent edits.
- Whether AI usage history is append-only or editable.
- Deployment provider and Supabase project environments.
- Whether the existing single-file state should be migrated in one transaction
  or through resumable collection batches.

