# Proposed PostgreSQL Schema

This is a proposed model, not an applied migration. Existing records must be
sampled and mapped before SQL is finalized.

## Ownership and identity

- `profiles`: one row per `auth.users` record.
- `workspaces`: account-owned workspace metadata.
- `workspace_members`: future multi-user membership boundary.
- `user_preferences`: theme and UI preferences.

Every workspace-owned table carries `workspace_id` and has foreign keys to
`workspaces`. Row Level Security (RLS) policies must derive access from the
authenticated user through `workspace_members`; frontend checks are not
authorization.

## Productivity

- `projects`
- `phases`
- `milestones`
- `tasks` (including `parent_task_id` for subtasks)
- `ideas`
- `notes`
- `calendar_events`
- `weekly_reviews`
- `activity_log`
- `archive_records`

Use stable UUIDs, `created_at`, and `updated_at`. Relationships should use
foreign keys rather than duplicated names. Milestone dependencies require a
self-reference with a constraint or application-level cycle check.

## AI ecosystem

- `email_accounts` (inventory metadata only)
- `ai_platforms`
- `platform_registrations`
- `usage_cycles`
- `usage_records`
- `reset_confirmations`
- `project_platforms`

Do not store passwords, API tokens, or other credentials. Manual usage
tracking remains independent from external provider authentication.

## Integrity and indexing

Add indexes on `(workspace_id, updated_at)`, task status and due date,
project/phase/milestone foreign keys, and activity timestamps. Enforce
non-negative usage values, valid ownership, and unique active registrations per
email account and platform. Use UTC timestamps.

