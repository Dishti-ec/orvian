# Orvian Stage 2.1 — Read-Only Security Assessment

**Assessment date:** 2026-12-31
**Scope:** Static, read-only review of the repository at the baseline below. No application code, tests, or configuration were changed.
**Overall conclusion at Stage 2.1:** Three stored DOM-XSS paths through imported backup data were identified. The Stage 2.2 remediation now escapes the affected text sinks and restricts AI status styling to a fixed allowlist; status and verification details are recorded in Section 14. The original XSS paths required a user to select and confirm a crafted backup, then render the affected view; no remote delivery path was established. Other assessment findings such as unbounded backup resource use and CSP limitations remain outside this remediation.

## 1. Executive summary

Orvian is a local-first browser application with no backend, account system, or authorization boundary. The application builds HTML strings in `script.js`, writes them through `innerHTML`, and uses inline event-handler attributes. At the Stage 2.1 baseline, imported `ideas[].ref`, `reviews[].dt`, and `ai.log[].st` reached HTML without suitable output encoding or enum restriction, creating three demonstrated DOM-XSS paths. Stage 2.2 addressed these exact sinks; unrelated markup rendering, import hardening, and CSP work were not part of that fix.

Backup restore validates the envelope (when present), required collections, many field types and relationships, and credential-like property names before replacing the workspace. It requires explicit confirmation and uses an IndexedDB transaction. However, the validator accepts the three unsafe string values above; imports have no file-size, collection-count, string-length, or nesting-depth limits, accept unknown properties, and do not cryptographically establish backup authenticity. Persisted IndexedDB data is not run through the complete backup validator at startup.

There is no CSP configuration in the tracked repository. The many inline handlers must be refactored to event listeners before a strict policy can be applied. No test runner or automated application tests are tracked. This assessment was static and did not execute payloads or inspect a live deployment.

## 2. Repository baseline

The Stage 2.1 assessment originally recorded a clean baseline. This continuation reran the requested Git commands rather than relying on those earlier values. At the continuation baseline, the only existing worktree change was the already-created, untracked assessment report; inspection of `docs/` confirmed it contains only `docs/security/STAGE_2_SECURITY_ASSESSMENT.md`. No unexpected changes were present, so the read-only audit continued.

### Actual continuation command output

Commands were run from `C:\Users\disht\projects\orvian\orvian`:

```text
--- git rev-parse --show-toplevel ---
C:/Users/disht/projects/orvian/orvian
--- git branch --show-current ---
main
--- git rev-parse HEAD ---
4ca9e990870ff28169b95c0e8fa3656e238818e7
--- git log -1 --format=%s ---
Stage 1 implementation started
--- git status --short --branch ---
## main...origin/main
?? docs/
--- git ls-files ---
.gitignore
ARCHITECTURE.md
BACKUP_AND_RECOVERY.md
CHANGELOG.md
DATABASE_SCHEMA.md
DATA_MIGRATION.md
DEVELOPMENT_ROADMAP.md
PHASE_2_ARCHITECTURE_REVIEW.md
PHASE_2_DECISION_REGISTER.md
PHASE_2_MIGRATION_DESIGN.md
PHASE_2_SECURITY_REVIEW.md
README.md
SECURITY.md
index.html
script.js
style.css
```

| Item | First assessment baseline | Continuation baseline |
|---|---|
| Repository root | `C:\Users\disht\projects\orvian\orvian` | `C:/Users/disht/projects/orvian/orvian` |
| Branch | `main` | `main` |
| HEAD | `4ca9e990870ff28169b95c0e8fa3656e238818e7` | `4ca9e990870ff28169b95c0e8fa3656e238818e7` |
| HEAD commit message | `Stage 1 implementation started` | `Stage 1 implementation started` |
| Working tree | Clean before first assessment | Only the existing untracked `docs/security/STAGE_2_SECURITY_ASSESSMENT.md` |
| Tracked-file count | 16 | 16 |

The tracked application consists of `index.html`, `script.js`, and `style.css`; repository documentation includes `README.md`, `ARCHITECTURE.md`, `BACKUP_AND_RECOVERY.md`, `SECURITY.md`, migration/design documents, and the earlier Phase 2 reviews. The README describes a dependency-free, local-first application; the architecture document identifies `script.js` as the rendering, state, action, and persistence layer. No package manifest, build configuration, backend, or test runner is tracked.

The current baseline is not literally clean: `git status` reports the existing untracked `docs/` directory. That directory contains only this assessment report, and it is the only permitted changed file for this continuation.

## 3. Attack-surface inventory

| Surface | Evidence and assessment |
|---|---|
| Browser entry and static resources | `index.html:4-17`; one Google Fonts CSS resource is loaded over HTTPS at line 10. |
| Rendering and actions | `script.js:124-208`; generated view HTML is assigned to `innerHTML`, and inline handlers are included in generated markup. |
| User-entered workspace data | Tasks, projects, phases, milestones, ideas, notes, weekly reviews, activity, focus, and AI ecosystem records are stored in the workspace state; validation/shape handling is in `script.js:34-95`, with view construction in `script.js:132-202`. |
| Search and quick capture | Search results and their actions are generated at `script.js:174-175`; Today/quick-add UI is at line 177; document-level keyboard listeners are at lines 289-291. |
| External links | Project repository links are constructed at `script.js:156`; AI platform links at line 197. Both require an `http` or `https` URL before creating a link and escape its attribute value. |
| Backup import/export | `makeBackupEnvelope()`/`exportBackup()` at `script.js:227-232`; `impFile()` read/parse at lines 237-278; `parseBackupDocument()` at 104-114; `validateBackup()` at 34-95; restore/confirmation/persistence at 251-276. |
| Persistence | IndexedDB database `pos`, store `kv`, key `s`, and serialized writes are implemented at `script.js:20-23`. No `localStorage` or IndexedDB encryption was identified. |
| Deployment/browser controls | No CSP or security-header configuration is tracked. `index.html` contains no CSP meta directive. No service worker, manifest, or backend was found. |

No fetch, XMLHttpRequest, WebSocket, `postMessage`, `eval()`, or `new Function()` usage was identified in the reviewed source.

## 4. HTML injection and escaping findings

### 4.1 Rendering sinks

There are ten `innerHTML` assignments in `script.js`:

| Location | Assignment/context | Data and existing protection |
|---|---|---|
| `script.js:130`, `form()` | Dialog form markup | Form values and option values/labels are escaped. Keys, labels and field types come from application-defined descriptors; title/extra markup are generated by internal call sites. |
| `script.js:131`, `bindTaskMilestone()` | Milestone `<select>` options | `opts()` at line 128 escapes both option values and labels. |
| `script.js:176`, `sw()` | Theme switcher | Fixed `TH` theme metadata; theme names are allowlisted. |
| `script.js:201`, `AIV.lg()` input handler | AI activity log refresh | Re-renders `lgf()`; imported `ai.log[].st` reaches `pill()` without escaping; see the XSS finding below. |
| `script.js:203`, `nav()` | Navigation | Fixed internal view identifiers and labels. |
| `script.js:204`, `render()` | Main view renderer | Inserts the selected view template; at the Stage 2.1 baseline it was the sink for the unsafe Ideas/Weekly Review values and AI activity markup. |
| `script.js:206`, `toast()` | Toast | Message is escaped; optional Undo markup and handler are fixed. |
| `script.js:208`, `A.s()` | Search results | Search/result text is escaped; action strings use constrained IDs and fixed expressions. |
| `script.js:296`, initialization error handler | Navigation | Clears `#nav` with the empty string. |
| `script.js:296`, initialization error handler | Main area | Inserts a fixed error section into `#main`. |

Other dynamic HTML template construction locations in `script.js` are: `bar()` line 125; `opts()` 128; `form()` 130; `tRow()`, `subs()`, `tList()`, and `pCard()` 132–135; `V.dash()` 137 and nested `sc()` 139; `V.tasks()` 148–151; `V.projects()` 152; `V.proj()` 153–161; `V.ms()` 162; `V.cal()` 163–165; `V.ideas()` 166; `V.notes()` 167–168; `V.act()` 169–170; `V.rev()` 171; `V.arch()` 172; `V.set()` 173; `V.search()` 174–175; `sw()` 176; `V.today()` and nested `sec()`/`wk` templates 177; `pill()`, `uf()`, `rrow()`, `rtab()`, `lgList()`, and `lgf()` 186–190; `AIV.ov()` and nested `ch()` 192–193; `AIV.em()` and nested `card()` 194–196; `AIV.pl()` 197; `AIV.us()` 198; `AIV.rc()` 199–200; `AIV.lg()` and nested `sel()` 201; `V.ai()` 202; `nav()` 203; `toast()` 206. `render()` 204 and `A.s()` 208 assign composed HTML. Template expressions are data sources, not inherently safe because they are strings passed into HTML sinks. In particular, date-validated values interpolated raw (task due dates at lines 132 and 171, project target at 155, milestone due dates at 135, 145, 159, and 162) do not receive HTML output encoding. `Date.parse`-based validation is not context encoding. No executable payload was established for those date strings, so they are recorded as a potential output-context risk, not as a confirmed exploit.

The explicit search inventory and scope is recorded in Section 8. The audited runtime files were `script.js`, `index.html`, and `style.css`; no matching use of `outerHTML`, `insertAdjacentHTML`, `document.write`, or `document.writeln` was found in those files.

### 4.2 Context handling and data reaching markup

`esc()` at `script.js:13` encodes `&`, `<`, `>`, `"`, and `'`. That is appropriate for HTML text and quoted HTML attribute values, but is not a general JavaScript-string encoder, URL validator, or substitute for context-specific DOM APIs.

* **Task/project/phase/milestone text:** Imported and entered records reach task, project, milestone, calendar, archive, and project-detail templates (`script.js:132-165`). Displayed names and descriptions use `esc()`. Date strings such as task/project/milestone due/target values are checked with date parsing but inserted raw in some templates; no executable date payload was demonstrated. Escape at each output and canonicalize dates before rendering.
* **Ideas and weekly reviews:** Most displayed text is escaped, but imported `ideas[].ref` at `script.js:166` and `reviews[].dt` at line 171 are interpolated unescaped into HTML text. Backup validation only accepts `ref` as string-or-null and `dt` as a string; a crafted backup can therefore execute markup when the Ideas or Weekly Review view renders. `ideas[].ref` should be escaped and/or constrained to the internal values `project`, `task`, `note`; `reviews[].dt` should be escaped and date-validated if it represents a date.
* **Notes and activity:** Free text in Notes and ordinary activity output is escaped in its HTML context. At the Stage 2.1 baseline, imported `ai.log[].st` reached `pill(s)` at `script.js:186` from `lgList()` at line 190; `pill()` interpolated `s` as HTML text without escaping, and the validator only required a string. It was rendered by the AI log view at line 201. Stage 2.2 escapes the label and maps its class through fixed known values.
* **Search and quick capture:** Search renders matches and fixed action patterns at `script.js:174-175`; quick-add UI is at line 177. Query text is not used as executable code. A created task becomes ordinary workspace data and follows the task rendering path.
* **AI Ecosystem Tracker:** Account, registration/platform, usage, renewal and activity fields are rendered in `script.js:195-202`; edit/action dialogs are at lines 282-288. Most user text is escaped; the `ai.log[].st` pill exception above is an exploitable unescaped string. The UI credential warning is advisory, not secret detection.
* **Settings and theme:** Theme values are limited to the seven known names at `script.js:19`; the switcher is rendered at line 176. Focus and other free-text settings should continue to be treated as untrusted workspace data.
* **Imported backup values:** Import validation checks structure and selected types, not HTML safety. Imported text remains untrusted and must rely on output-context handling when rendered.
* **Dynamic attributes and URLs:** Repository/platform URLs are escaped as attributes and only linked if they match the `http(s)://` gate (`script.js:156,197`). The gate prevents other schemes from becoming anchors; it permits plain HTTP as well as HTTPS. Values used for input dates are type/date-checked in backup validation (`script.js:45-50,58`) but the full policy should continue to distinguish native input attributes from HTML text and URLs.
* **Inline styles:** Generated `style` attributes use fixed values, numeric dimensions, or palette lookups (inventory in Section 8.1). Those attributes are not general user text, but remain incompatible with a strict `style-src-attr 'none'`; `pill()`'s separate `class` and text interpolation remains the V-3 sink.

At the Stage 2.1 baseline, imported values `ideas[].ref`, `reviews[].dt`, and `ai.log[].st` reached HTML text contexts without `esc()` or an equivalent allowlist, via backup validation and the view functions identified above. These were demonstrated DOM-XSS paths conditional on a user importing and confirming a crafted backup and opening the affected view; see Section 14 for remediation. Other observed event-handler interpolations use constrained IDs/fixed tokens; no separate handler-expression injection was demonstrated. `esc()` must not be relied on for JavaScript or URL contexts.

## 5. Inline event-handler findings

The static shell `index.html:13-17` has no inline HTML `on*` attributes. The complete generated-attribute inventory from `script.js` is below. `on*` text in the comment at line 3 and IndexedDB callback assignments at lines 20-21 are not HTML attributes.

| Line / function | Generated HTML attributes | Data in handler expression |
|---|---|---|
| 130, `form()` | `onsubmit`, `onclick` | Fixed expressions for Save/Cancel; dialog text is not handler code. |
| 132, `tRow()` | `onchange`, `onclick` | Task ID `k.id`; status choices are fixed; other values are read from `this.value`. |
| 135, `pCard()` | `onclick` | Project ID `p.id`. |
| 139, `sc()` | `onclick` | Filter `f` from a fixed task-filter list. |
| 141, `V.dash()` | `onchange` | Fixed code reads runtime `this.value`. |
| 145, `V.dash()` | `onclick` | Milestone project ID `m.p`. |
| 146, `V.dash()` | `onclick` | Static `go('ideas')`. |
| 150, `V.tasks()` | `ondragover`, `ondrop`, `ondragstart`, `onclick` | Runtime drag data; fixed status `s`; task ID `k.id` for drag/click. |
| 151, `V.tasks()` | `onclick` | Fixed view toggle and filter key from fixed `F` keys. |
| 152, `V.projects()` | `onclick` | Static create action. |
| 154, `V.proj()` | `onclick`, `onchange` | Static back link; project ID `p.id`, while name value is read from `this.value`. |
| 155, `V.proj()` | `onchange`, `onclick` | Project ID, fixed enum fields or runtime date value; archive action includes project ID. |
| 156, `V.proj()` | `oninput`, `onchange` | Project ID `p.id`; user value read at event time. |
| 157, `V.proj()` | `onclick` | Project ID `p.id`. |
| 158, `V.proj()` | `onchange`, `onclick` | Phase ID `h.id`. |
| 159, `V.proj()` | `onclick`, `onchange` | Milestone ID `m.id` and project/milestone IDs `p.id`/`m.id`. |
| 160, `V.proj()` | `onclick` | Project ID `p.id`. |
| 161, `V.proj()` | `onclick` | Note ID `n.id`. |
| 162, `V.ms()` | `onclick`, `onchange` | Project ID `p.id` and milestone ID `m.id`. |
| 164, `V.cal()` | `onclick` | Task ID `k.id` or application-generated calendar date `ds`. |
| 165, `V.cal()` | `onclick` | Static month navigation. |
| 166, `V.ideas()` | `onclick`, `onchange` | Idea ID `i.id`; conversion types are fixed (`project`, `task`, `note`). |
| 167, `V.notes()` | `onclick` | Static create action or note ID `x.id`. |
| 168, `V.notes()` | `oninput`, `onchange`, `onclick` | Note ID `n.id`, fixed field keys, runtime values; pin is a 0/1 expression. |
| 171, `V.rev()` | `onclick` | Static save action. |
| 172, `V.arch()` | `onclick` | Project/task IDs. |
| 173, `V.set()` | `onchange`, `onclick` | Theme options from fixed `TH`; export/import/reset actions fixed. |
| 175, `V.search()` | `onclick` | Action string `a[3]`, constructed from fixed actions and IDs. |
| 176, `sw()` | `onclick` | Theme key from fixed `TH`. |
| 177, `V.today()` | `onchange`, `onkeydown`, `onclick` | Fixed code reads runtime input/event values and timer controls. |
| 188, `rrow()` | `onclick` | Registration ID `r.id`. |
| 193, `AIV.ov()` | `onclick` | Fixed email/register/log actions. |
| 194, `AIV.em()` | `onclick` | Static back action or email ID `e.id`. |
| 195, nested `card()` in `AIV.em()` | `onclick` | Email ID `e.id`. |
| 196, `AIV.em()` | `onclick` | Fixed add action or archived email ID. |
| 197, `AIV.pl()` | `onclick` | Fixed add action or platform ID `p.id`. |
| 198, `AIV.us()` | `onchange`, `onclick` | Fixed filter key and static log action. |
| 199, `AIV.rc()` | `onclick` | Registration ID `r.id`. |
| 200, `AIV.rc()` | `onclick` | Static month navigation or registration ID. |
| 201, `AIV.lg()` | `onchange`, `oninput` | Fixed filter key (`e`, `p`, `t`); live search reads `this.value`. |
| 202, `V.ai()` | `onclick` | Tab key from fixed tab list. |
| 203, `nav()` | `onclick`, `onkeydown` | View name from fixed `NAV`. |
| 206, `toast()` | `onclick` | Fixed Undo action. |
| 213, `A.task()` | `onclick` | Task ID. |
| 282, `A.em()` | `onclick` | Email ID. |
| 285, `A.reg()` | `onclick` | Registration ID. |

Locally generated IDs are lowercase alphanumeric (`script.js:1-7,12`). Imported IDs are validated by `validId()` at line 39 against `[A-Za-z0-9_-]`, length 1–128; therefore quotes and JavaScript delimiters cannot enter these ID interpolations through normal backup import. Handler code does not interpolate free-form user text as JavaScript. No independent quote-breaking event-handler injection path was identified. However, the handler architecture is a CSP and defense-in-depth concern: replace it with stable `data-*` values and `addEventListener` (prefer delegation), preserving drag/drop and keyboard behavior. No refactoring was performed.

## 6. User-controlled data-flow findings

| Data source | Validation/persistence | Rendering or execution sink |
|---|---|---|
| Tasks and subtasks (names, descriptions, status, dates, relationships) | Record checks and references in `script.js:34-58`; persisted with the workspace snapshot | Task/Kanban/calendar/archive/project templates at `script.js:132-164,175`; task IDs enter inline handlers but satisfy the ID pattern. |
| Projects, phases and milestones (names, descriptions, category, repository URL) | Record and relationship checks at `script.js:34-58` | Project/detail/milestone views at `script.js:135,152-164`; repository link at line 156 uses scheme gating and attribute escaping. |
| Ideas | Idea records are validated at `script.js:61-69`; the optional `ref` must be a string or null, but is not restricted to generated reference values | At baseline, `V.ideas()` at `script.js:166` inserted `i.ref` unescaped. Stage 2.2 now applies `esc()` at this output sink. |
| Notes and ordinary activity | Collection/record shape checks at `script.js:61-73` | Notes and ordinary activity templates at `script.js:169-175`; reviewed free-text fields are escaped. AI log status has the separate exception below. |
| Weekly reviews | `dt` is required to be a string; `rf` and `nx` are optional strings, and numeric fields are checked (`script.js:71`) | At baseline, `V.rev()` at `script.js:171` inserted `review.dt` unescaped. Stage 2.2 now applies `esc()` at this output sink. |
| Search and quick capture | Search query is transient; quick capture creates a workspace record (`script.js:174-177`) | Search output and action strings at lines 174-175; resulting records use normal task rendering. |
| AI Ecosystem Tracker (account/email/platform/registration/usage/renewal/activity text and URLs) | AI collection checks at `script.js:74-95`; `ai.log[].st` is required only to be a string, not an allowed status | At baseline, `lgList()` passed `st` to the unescaped `pill()` at lines 190/186; AI views render it at line 201. Stage 2.2 now escapes the label and uses a fixed status-class mapping. Platform link is gated at line 197. |
| Theme and focus/settings values | Theme allowlist at `script.js:19`; backup theme validation at `script.js:58` | Theme UI at line 176; focus and settings values use their relevant view/form paths. |
| Backup import | Parsed and validated before imported state is persisted; see Section 7 | Every imported string remains untrusted and can reach the same templates as locally entered data. |

Form-entered workspace data is written to the in-memory state and persisted as the IndexedDB snapshot (`script.js:20-23`); view rendering later reads that state. Backup import is another path into the same state: imported data is structurally checked, but not treated as trusted text or sanitized. At the Stage 2.1 baseline, the three findings above demonstrated that the import-to-render path could execute markup in their corresponding views; output handling has been updated as recorded in Section 14.

The application has no server-side data flow or cross-user authorization boundary. Local browser storage is origin-scoped, not an encrypted vault; any script running with the same origin privileges may access it. Workspace notes and AI account metadata can be sensitive even though the app has no password field.

## 7. Backup and import security findings

### 7.1 Lifecycle and existing controls

* `makeBackupEnvelope()` and `exportBackup()` construct a versioned JSON envelope and start the download at `script.js:227-232`. The envelope format is documented in `BACKUP_AND_RECOVERY.md`.
* `impFile()` reads the selected file and parses JSON at `script.js:237-278`; parse/read failures are surfaced rather than treated as valid state. The file picker `accept` value is only a hint.
* `parseBackupDocument()` handles envelope format/version/application/timestamp/metadata and legacy raw snapshots at `script.js:104-114`.
* `validateBackup()` (`script.js:34-95`) requires the base workspace collections and required record fields. Required shapes include project `id/n`, phase `id/p/n`, milestone `id/ph/p/n`, task `id/t`, idea `id/t`, note `id`, review `dt`, and activity entry `x`; optional fields are type-checked where defined. Missing required collections/fields are rejected before restore.
* The validator checks record types, enums, finite numbers, selected date/timestamp values, references, dependency cycles, and subtask cycles. It is not a closed schema, and some strings (notably idea reference, review date, and AI activity status) are accepted as plain strings without safe-rendering constraints.
* The collection-level validation in `script.js:34-95` includes:

| Collection | Required/optional data and checks |
|---|---|
| Projects | Required `id`, `n`; optional strings `c`, `st`, `d`, `tgt`, `repo`; category/status/priority enums, date/timestamp and archive-flag checks. |
| Phases | Required `id`, `p`, `n`; status enum and existing project reference. |
| Milestones | Required `id`, `ph`, `p`, `n`; status/date checks, phase/project consistency, dependency links, same-project rule and dependency-cycle check. |
| Tasks | Required `id`, `t`; optional strings `st`, `pr`, `p`, `m`, `par`, `due`, `d`, `my`; status/priority/date checks, numeric timestamps and archive flag; project/milestone/parent references and cycle checks. |
| Ideas | Required `id`, `t`; optional `d`, `st`; status enum and creation timestamp; `ref` only needs to be string or null (not a reference enum), causing finding V-1. |
| Notes | Required `id`; optional `t`, `b`, `p`; pin/update checks and project reference. |
| Reviews | Required string `dt`; optional string `rf`, `nx`; finite numeric `n`, `o`. `dt` has no date-format check and is rendered unescaped (V-2). |
| Activity | Required string `x`; finite numeric `t`. |
| Settings/focus | Optional focus/theme/pom values are type-checked; theme is enum-restricted. |
| AI Ecosystem | Requires email, registration, log and platform arrays. Email category, platform fields, registration statuses/links/dates/numbers, and AI log string/date/number/link fields are checked. `ai.log[].st` is only string-checked and is rendered unescaped by `pill()` (V-3). |
* IDs must match the 1–128 character `[A-Za-z0-9_-]` pattern (`script.js:39`). Duplicate IDs are rejected in applicable collections (`script.js:42,74-82`); duplicate checking is not uniform for AI activity-log IDs, and IDs may overlap across unrelated collections.
* A recursive credential-like property-name scan is used at `script.js:96-107,250`. It does not detect secrets in values under innocuous property names.
* The parsed backup is structurally validated and cloned (`script.js:97,104-114,251`) before the native `window.confirm()` replacement prompt (`script.js:260`).
* After confirmation, restore disables the UI, flushes the current state, reads the prior stored snapshot, and writes the imported snapshot using the serialized IndexedDB queue and one `kv` `put` transaction (`script.js:21-24,255-263`). The transaction resolves on completion and rejects on error/abort. In-memory `S` changes only after a successful write; a render failure after the write triggers a best-effort attempt to restore the previous snapshot (`script.js:264-276`). A second storage failure during rollback could prevent recovery; no fault-injection test was run. Malformed JSON or validation failure is rejected before replacing state; cancellation does not replace the workspace. No partial imported snapshot is applied before transaction completion.
* Export/import is plain JSON without encryption, signature, or checksum (`BACKUP_AND_RECOVERY.md:28-32`). A valid envelope therefore establishes format, not authorship or authenticity.

### 7.2 Validation gaps and realistic impact

| Input condition | Evidence and assessment |
|---|---|
| Maximum input file size | No byte limit. `file.text()` reads the complete file (`script.js:237-278`); the file picker's `accept` value is not a security limit. A user must select the file; an oversized file may exhaust memory or hang the page. |
| Maximum collection sizes | No maximum array/collection length or record count is enforced (`script.js:34-95`). A confirmed large restore may cause memory, rendering, or storage pressure. |
| Maximum string lengths | No general per-field length cap is enforced by the backup validator (`script.js:34-95`). Length/type checks do not make the three unescaped fields safe. |
| Nesting depth | No explicit JSON nesting-depth cap. Parsing and recursive credential-name scanning (`script.js:96-107`) may be stressed by deeply nested objects; runtime impact was not tested. |
| Unknown/additional properties | No closed schema rejects all extra envelope, workspace, or record keys. Credential-like property names are rejected, but unknown non-credential keys are retained by the clone. |
| Missing required properties | Required collections and required fields are checked and missing ones rejected (`script.js:34-95`); this does not cover every optional string’s allowed values or output context. |
| Invalid/duplicate IDs | Invalid ID syntax/length is rejected (`script.js:39`). Duplicate IDs are checked in applicable collections, but AI activity-log duplicates are not checked consistently; unrelated collections may reuse IDs. |
| URL schemes | Import does not require an allowed scheme for repository/platform fields (`script.js:47,88`). At output, project/platform anchors are created only for `^https?://` and attribute-escaped (`script.js:156,197`); HTTP is allowed, and unsupported schemes are rendered without a link in these paths. |
| HTML/script payloads in strings | Validation is not HTML sanitization. At the Stage 2.1 baseline, `ideas[].ref`, `reviews[].dt`, and `ai.log[].st` were inserted unescaped, creating the three DOM-XSS paths detailed in Section 9. Stage 2.2 now escapes these sinks and constrains AI status classes. Other reviewed free-text sinks were escaped. |
| Credential-like content | Property names are scanned; values are not. Users can still import or enter secret material under ordinary field names. The AI warning is advisory only. |
| Persisted snapshot on startup | Startup loads local IndexedDB state without applying the complete backup validator (`script.js:296`). Exploitation would require access to or corruption of this browser-origin data; no remote source was established. |

For normal import, JSON parsing and validation/cloning precede confirmation. The imported snapshot is written only after confirmation; it is committed as one IndexedDB transaction and becomes the in-memory state only after the transaction resolves. A failed validation, cancellation, or transaction failure does not partially apply the imported snapshot. The restore flow’s resource limits and closed-schema checks are absent, and structural validation does not prevent the three unescaped-string XSS paths.

Recommended remediation: escape `ideas[].ref` and `reviews[].dt` at their HTML text sinks; escape `pill()` input and constrain AI log status values to an enum. Add payload regression tests through a confirmed backup import. Also bound upload bytes before reading, collection sizes and string lengths, reject excessive nesting, use a closed versioned schema with explicit compatibility migrations, check IDs consistently (including AI activity records), and validate persisted snapshots on startup with a safe recovery path. Preserve confirmation and transactional restore semantics. Continue to treat every backup as untrusted regardless of envelope validity.

## 8. Browser security and CSP assessment

### 8.1 CSP, headers, scripts and resources

No CSP meta element or deployment/security-header configuration is present in the tracked repository. The reviewed static app has inline handlers throughout `script.js:130-288`; a restrictive `script-src` cannot be applied without either allowing inline code or refactoring those handlers. There are no inline `<script>` blocks in `index.html`; the external local script can be allowed with `'self'`.

Inline style attributes are present in the generated HTML and static shell:

| Location | Style source | CSP effect |
|---|---|---|
| `index.html:14` | Fixed SVG `vertical-align` and `margin-right` | Blocked by `style-src-attr 'none'`. |
| `script.js:125`, `bar()` | Dynamic width computed as a numeric percentage | Blocked; dimensions need classes/rules or another CSP-compatible styling strategy. |
| `script.js:135`, `pCard()` | Palette lookup `CC[p.c] || 'var(--ac)'` | The color value is from a fixed palette; attribute is still inline and blocked. |
| `script.js:141,145,154,156,159,166,168,171,177,189,193,194,196,201` | Fixed sizing, margin, cursor and overflow values in view templates | Blocked as inline style attributes despite fixed values. |
| `script.js:170`, `V.act()` | Dynamic numeric chart height plus fixed day-label layout | Blocked; chart dimensions need CSS classes/rules or another CSP-compatible approach. |
| `script.js:176`, `sw()` | Theme color from fixed `TH` map | Blocked as inline style. |
| `script.js:186`, `pill()` | Color from fixed `AIC` palette map | Blocked as inline style; the class-attribute value is a separate sink concern in V-3. |
| `script.js:199`, `AIV.rc()` | Color from fixed `AIC` palette map | Blocked as inline style. |

A strict `style-src-attr 'none'` would block these styles. A strict `style-src 'self'` without an inline-style exception likewise does not permit them. Dynamic width/chart height and per-record colors make a fixed hash exception impractical. Refactor to stylesheet classes/rules (with a safe, constrained approach for numeric dimensions) before enforcing strict style policy; an inline-style allowance weakens CSP.

`index.html:10` imports Google Fonts CSS over HTTPS. The app's own JavaScript and stylesheet are local (`index.html` references them); no external script loader was identified. The favicon is a fixed embedded SVG data URL, not user-controlled markup. No application workspace data is intentionally sent to Google Fonts, though the request exposes ordinary network metadata.

If retaining Google Fonts, the deployment policy needs `https://fonts.googleapis.com` in `style-src` and `https://fonts.gstatic.com` in `font-src`. A strict image policy may also need to account for the fixed data-URL favicon. Do not add CSP during this assessment.

Project and AI platform anchors use `target="_blank"` and `rel="noopener"` (`script.js:156,197`). The link is created only for a value matching `^https?://`, then the attribute value is HTML-escaped. Plain HTTP is permitted. No unsafe scheme was demonstrated in these anchors.

### 8.2 Storage, workers, unsafe APIs and deployment

Persistence is a single IndexedDB snapshot in database `pos`, object store `kv`, key `s` (`script.js:20-24`). No `localStorage` or `sessionStorage` use was found in the reviewed runtime files. Browser origin scoping is not app-level encryption or protection from same-origin scripts, local profile access, or extensions.

No service-worker registration matched the patterns in Section 8.3; no web-app manifest appears in the tracked-file inventory. No use of `eval`, `Function`, dynamic script creation, `fetch`, XHR, WebSocket, or `postMessage` was identified in the reviewed runtime files. The unsafe DOM API no-match inventory is listed below; these results describe searched files/patterns and do not prove absence from an external deployment wrapper.

README documents opening `index.html` in a modern browser (`README.md:17-20`); the application is local-first and has no backend/authentication (`README.md:3-5`, `SECURITY.md:3-15`). No hosting configuration, live response headers, TLS settings, or deployed wrapper was available to inspect. Therefore deployment headers and CSP enforcement remain unverified.

### 8.3 Static no-match search record

Unless noted otherwise, searches below were run against exactly `C:\Users\disht\projects\orvian\orvian\index.html`, `script.js`, and `style.css`.

| Exact searched pattern/token | Scope | Result |
|---|---|---|
| `innerHTML|outerHTML|insertAdjacentHTML|document\.write(?:ln)?\s*\(|createContextualFragment|DOMParser|srcdoc|Range\.createContextualFragment` | All three files above | `innerHTML` matched at the ten locations in Section 4.1; no matches for the other alternatives. |
| `eval\(|new Function|javascript:|data:text/html` | All three files above | No matches. |
| `Content-Security-Policy|http-equiv|X-Frame-Options|frame-ancestors|X-Content-Type-Options|nosniff|Permissions-Policy|Referrer-Policy|Strict-Transport-Security` | All three files above | No matches; this does not establish live host response headers. |
| `<script\b(?![^>]*\bsrc\s*=)[^>]*>` (`Select-String`) | `index.html` only | No inline opening script tag without `src`; the document does contain `<script src="script.js"></script>`. |
| `<style\b|</style\s*>` | `index.html`, `script.js` | No `<style>` blocks; this search does not detect style attributes. Inline `style=` attributes are inventoried in Section 8.1. |
| `createElement\s*\(\s*['"]script['"]|importScripts\s*\(|\bimport\s*\(` | All three files above | No matches for dynamic script creation/import loader. |
| `navigator\.serviceWorker|serviceWorker\.register|serviceWorker\s*\.\s*register\s*\(` | All three files above | No matches for service-worker registration. |
| `indexedDB|localStorage|sessionStorage|CacheStorage|caches\.|document\.cookie|cookieStore` | All three files above | IndexedDB matches at `script.js:20`; no matches for the other alternatives. |
| `\beval\s*\(|\bnew\s+Function\b|\bFunction\s*\(|createElement\s*\(\s*['"]script['"]|importScripts\s*\(` | All three files above | No matches. |
| `\bfetch\s*\(|\bXMLHttpRequest\b|\bWebSocket\s*\(|\bEventSource\s*\(|navigator\.sendBeacon\s*\(|importScripts\s*\(` | All three files above | No matches. Static links such as the Google Fonts stylesheet are outside this API search. |

These searches do not establish the absence of corresponding behavior in an untracked hosting wrapper, injected browser extension, or runtime-generated code.

## 9. Prioritized findings

At the Stage 2.1 baseline, three medium-severity DOM-XSS vulnerabilities were demonstrated by source data flow, conditional on a user selecting and confirming a crafted backup and then rendering the affected view. Section 14 records the Stage 2.2 fixes and controlled verification. The static assessment did not execute a payload, so exploit behavior was not tested with executable content. No remote delivery or authentication bypass was established.

| ID | Classification | Severity | Evidence | Impact / trigger | Recommended remediation | Confidence |
|---|---|---|---|---|---|---|
| V-1 | Demonstrated vulnerability — remediated in Stage 2.2 | Medium (baseline) | Baseline evidence: `script.js:69,166,204`; `ideas[].ref` was type-checked only as string/null and interpolated without escaping in `V.ideas()`. | At baseline, a user-imported and confirmed backup could render markup in Ideas. | Fixed by escaping `i.ref` at the HTML text sink; regression-checked via backup import. | 9/10 |
| V-2 | Demonstrated vulnerability — remediated in Stage 2.2 | Medium (baseline) | Baseline evidence: `script.js:43,71,171,204`; `reviews[].dt` was only required to be a string and interpolated unescaped in `V.rev()`. | At baseline, a confirmed malicious backup could render markup in Weekly Review. | Fixed by escaping `r.dt` at the HTML text sink; display formatting is unchanged. | 9/10 |
| V-3 | Demonstrated vulnerability — remediated in Stage 2.2 | Medium (baseline) | Baseline evidence: `script.js:92,186,190-201`; AI activity status was only string-checked, then inserted unescaped by `pill()` in text and its color attribute. | At baseline, a confirmed malicious backup could render markup in AI Activity Logs and influence the inline CSS value. | Fixed with escaped visible text, a fixed class mapping for known statuses, and a neutral class for unknown values. Existing palette colors retained. | 9/10 |
| R-1 | Potential risk requiring runtime validation — resource exhaustion | Low | No maximum import byte size, collection count, string length or depth: `script.js:34-95,96-107,237-278`. | A user-selected oversized/deep backup may consume browser memory or stall rendering; the impact and thresholds were not tested. | Bound file/data sizes before restore; reject over-limit input clearly; test just-under/over limits and malformed/deep JSON. | 8/10 |
| R-2 | Potential output-context risk — raw date strings | Low | Date-validated imported values are interpolated without `esc()` at task due dates `script.js:132,171`, project target `155`, and milestone due dates `135,145,159,162`. | Date parsing checks are not HTML encoding. No executable value passing these checks was established; browser/parser behavior was not runtime-tested. | Escape these values at HTML sinks and normalize to canonical date strings; test adversarial date-shaped inputs. | 6/10 |
| H-1 | Security hardening gap — CSP and inline handlers | Low | Inline attributes across `script.js:130-288`; no CSP configuration in `index.html` or tracked deployment configuration. | Increases impact of a future injection bug and blocks strict CSP without refactoring; not a separate current exploit. | Replace inline expressions with data attributes/listeners, then deploy and test a restrictive response-header CSP. | 10/10 |
| H-2 | Security hardening gap — startup validation | Low | Startup reads the IndexedDB snapshot without the complete backup validator (`script.js:296`). | Corrupt or locally manipulated origin data may cause unexpected state/render behavior; requires local/same-origin access or corruption. | Validate/migrate the startup snapshot and preserve a recoverable copy on failure. | 8/10 |
| H-3 | Security hardening gap — backup authenticity | Low | No signature/checksum (`BACKUP_AND_RECOVERY.md:28-32`); legacy raw snapshots are accepted (`script.js:104-114`). | Format/shape validation cannot prove who created the backup or whether it was altered. Import still requires explicit user selection and confirmation. | Document integrity limits; consider an authenticity design only if it fits the local-only threat model; retain confirmation. | 10/10 |
| H-4 | Data-integrity hardening gap — duplicate IDs | Low | Duplicate-ID checks are not uniform for AI activity-log records (`script.js:74-82`). | Duplicates may create ambiguous identity in ID-based handling; no separate security exploit was demonstrated. | Enforce uniqueness consistently in every ID-bearing collection. | 7/10 |
| C-1 | Compatibility/deployment limitation — strict CSP | Low | Existing inline event-handler attributes (`script.js:130-288`) and externally loaded Google Fonts (`index.html:10`). | A strict CSP requires event-binding refactor and carefully scoped font origins; no deployed CSP/header behavior was available to validate. | Refactor handlers and test in report-only mode before enforcement; configure policy at the actual hosting layer. | 9/10 |

The local-only storage model and plaintext backup format are documented product limitations, not independent code-execution findings. Treat workspace text and backups as potentially sensitive; do not describe IndexedDB or exported JSON as encrypted.

## 10. Proposed implementation sequence

1. Add regression cases for the three backup-to-XSS flows and fix their context-specific rendering/validation first.
2. Establish browser regression coverage for CRUD, navigation, search, quick capture, calendar, Kanban, AI tracker, backups, themes, and persistence.
3. Add bounded backup parsing/validation and consistent unique-ID checks; test versioned and legacy compatibility.
4. Replace inline handlers with listener-based bindings and stable data attributes, including drag/drop and keyboard behavior.
5. Review each HTML sink and prefer safe DOM construction; retain context-specific encoding and URL validation.
6. Validate/migrate IndexedDB snapshots at startup without overwriting recoverable data on failure.
7. Configure and test restrictive CSP/security headers after inline-handler removal; scope required font origins narrowly and validate on the actual deployment.
8. Run the regression/security plan below across supported browsers before release.

This is a proposed future sequence only; no fixes were implemented in this assessment.

## 11. Regression test plan

There is no tracked test runner or automated test suite. The minimum pre/post-remediation coverage should include:

* **Tasks and projects:** create, read, update, complete/archive, delete/restore; projects with phases/milestones; relationships and invalid references.
* **Notes and ideas:** create/edit/delete, multiline/long text, conversion from idea to task, and preservation after reload.
* **Search and quick capture:** matching across supported record types, empty/no-match cases, keyboard submission, and action selection without executing query content.
* **Calendar and Kanban:** date navigation, month boundaries, task rendering, drag/drop status changes, and item IDs with allowed boundary characters.
* **AI Ecosystem Tracker:** account/platform/registration/usage/renewal/activity CRUD, filters and search, external links, and advisory behavior around credentials.
* **Backup export/import:** envelope and legacy formats; malformed JSON; wrong version/application/metadata; missing required collections/fields; extra/unknown fields; invalid types, references, URLs and IDs; duplicate IDs including AI activity; credential-like keys; malicious HTML strings specifically in `ideas[].ref`, `reviews[].dt`, and `ai.log[].st`; confirm/cancel behavior; and preservation of prior state on validation or IndexedDB write failure.
* **Import resource bounds:** just-under/over file-size, collection-count and string limits; excessive nesting; verify clear rejection before state replacement and bounded UI/resource impact.
* **Theme and settings persistence:** all allowed themes, invalid imported themes, focus/settings values, and restoration after reload.
* **IndexedDB persistence:** initial load, reload, serialized/debounced writes, storage failure, transaction failure, and startup with malformed/corrupt local state without data loss.
* **Rendering/CSP:** test payloads as inert text in HTML text and attribute contexts; verify URL scheme rejection, event handling behavior, no inline handler dependency after refactor, and CSP reports/enforcement in deployment.

These are proposed tests, not tests run during this read-only assessment.

## 12. Limitations

* Static source/configuration review only; no browser runtime, malicious payload execution, fuzzing, or performance/resource-exhaustion test was performed.
* No live deployment was available, so HTTP response headers, TLS settings, hosting configuration, and deployed third-party resources could not be verified.
* No authentication, cloud database, RLS policy, or backend exists in the tracked repository; those controls were not tested.
* Browser extensions, malware, shared-device access, and direct manipulation of origin storage were not tested.
* No automated test infrastructure exists in the tracked files, and no tests were added or run.
* Findings describe evidence in the baseline source and should be revisited when rendering, backup, deployment, or persistence code changes.

## 13. Stage 2.1 verification and prior exit-code discrepancy

The earlier Stage 2.1 combined verification wrapper returned exit code **1** because its separate report-whitespace scan found trailing spaces on report lines 3 and 4. In that run, `git diff --check` and the application-source diff check each returned 0; the custom report scan caused the wrapper's final nonzero exit. Those two trailing spaces were removed. An earlier composite rerun then returned 0. The Stage 2.1 final response did not disclose the first composite failure, so its verification summary was incomplete.

For the prior Stage 2.1 continuation, checks were rerun independently:

| Check | Command/result |
|---|---|
| Git whitespace check | `git diff --check` — exit code 0, no output. Note: Git does not include this untracked report in its diff check. |
| Application-source diff check | `git diff --exit-code -- index.html script.js style.css` — exit code 0; no application-source diff. |
| Assessment report whitespace | PowerShell scan for trailing spaces/tabs in `docs\security\STAGE_2_SECURITY_ASSESSMENT.md` — exit code 0; no trailing whitespace. |
| Final `git status --short --branch` | Exit code 0; output `## main...origin/main` and `?? docs/`. |
| Final `git status --short --untracked-files=all` | Exit code 0; output `?? docs/security/STAGE_2_SECURITY_ASSESSMENT.md`. |

At the end of that prior assessment continuation, the worktree contained only the untracked assessment report. Stage 2.2 changes and its final Git status are recorded below.

## 14. Stage 2.2 remediation status

The three baseline DOM-XSS findings above were remediated in `script.js` and `style.css`:

* `V.ideas()` now applies `esc()` to `i.ref` at the HTML text sink. Legitimate reference strings remain displayed unchanged after decoding by the browser.
* `V.rev()` now applies `esc()` to `r.dt` at the HTML text sink. It does not alter date validation or formatting.
* `pill()` now uses `AIST` and the fixed `AICLASS` mapping to emit only approved status classes (unknown values use the fixed `unknown` class), and escapes the visible label with `esc()`. The `<span>` no longer derives its class or inline style from imported status data. Matching CSS classes in `style.css` use the same seven background colors previously supplied by `AIC`, preserving valid status appearance. Existing `AIC` uses elsewhere were not changed.

### Controlled verification performed

No application test runner exists; no testing framework or permanent test files were added. A browser-based Playwright check used the normal Settings backup import UI with a valid version-1 envelope and harmless HTML-like marker strings (`<b data-test="...">...`). The confirmation function was accepted by the test harness. The marker values were not executable scripts. Assertions verified:

| Check | Result |
|---|---|
| Versioned valid backup import | Passed |
| Idea `ref` shown literally as text; marker element not created | Passed |
| Weekly Review `dt` shown literally as text; marker element not created | Passed |
| Unknown AI status shown as escaped text with only `dot unknown` class | Passed |
| All seven legitimate status classes compute to their pre-existing `AIC` colors | Passed |
| Imported task, project, and note visible in their normal views | Passed |
| Dashboard view renders after navigation | Passed |
| Imported snapshot persists in IndexedDB after page reload | Passed |
| Original snapshot restored through the application's legacy-backup import path and exact snapshot compared after reload | Passed |

The browser test saved the original IndexedDB snapshot before import, added only controlled test records in the imported copy, then restored and compared the original snapshot after reloading. No destructive payloads were executed. Automated or manual CRUD editing was not performed; views/navigation, imported fixture visibility, backup import, persistence, reload, and restoration were checked.

The Stage 2.2 code changes did not alter backup format, validation rules, IndexedDB schema, or unrelated application architecture. The broader assessment findings (backup resource bounds, date-string output encoding at other sinks, inline handlers/styles and CSP feasibility) remain outside the scope of this remediation.

### Stage 2.2 final verification and file changes

* `git diff --check` — exit code 0.
* `node --check script.js` — exit code 0.
* Assessment report trailing-whitespace scan — passed.
* The complete tracked diff was reviewed. Only the two affected functions/status styling in `script.js` and the corresponding `.dot` status-color rules in `style.css` changed.
* Final Git status is recorded in the Stage 2.2 completion summary. The report remains the pre-existing untracked assessment deliverable, now updated with remediation status.
