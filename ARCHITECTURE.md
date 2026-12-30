# AcaSmart — Architecture Overview

> This document expands on the architecture section of README.md for engineers who want to understand the system's structure, data flow, and module responsibilities. It intentionally stays at the architectural level rather than documenting implementation details.

---

## High-Level Layer Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      UI LAYER (PySide6)                      │
│  Single application shell, module pages, dialogs, widgets   │
│  Themes, RTL layout, Persian date picker, navigation        │
│  Presentation only — no business logic                       │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                     SERVICES LAYER                           │
│  Use cases — orchestrate repositories, enforce invariants   │
│  Background SMS work, notifications, backup and restore     │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                      CORE DOMAIN                             │
│  Scheduling and calendar rules, academy date handling,      │
│  configuration seam, local licensing, startup coordination  │
│  Zero UI imports — pure Python domain logic                  │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│  Connection management, schema, versioned migrations,       │
│  one repository module per domain                            │
└────────────────────────────┬────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                      STORAGE                                 │
│  Single-file SQLite database in the local app-data directory│
│  Foreign keys enabled, WAL journaling, normal sync          │
└─────────────────────────────────────────────────────────────┘
```

---

## Architectural Principles

- **Layered responsibilities:** UI, services, domain and data have clear boundaries. UI code presents state and collects input; it does not contain business rules.
- **Domain is UI-independent:** Domain and data logic can be tested in isolation without starting the GUI. Services orchestrate domain and repository operations without importing UI code.
- **Centralized navigation:** The single shell owns navigation so sidebar, command palette, notification cards and in-page links all reach the same destination through one path.
- **Derived state over duplicated state:** Where practical, status is computed from recorded facts (for example, term progress from attendance) instead of stored as a second source of truth.
- **Local-first by design:** All academy data lives on the academy's computer. The only external network dependency is the SMS provider.
- **Safe change to live data:** Schema changes are versioned, transactional where possible, and preceded by a verified snapshot so a failed migration cannot leave the user's only copy unusable.

---

## UI Shell (ADR-0010)

The app uses **one main window** rather than a launcher that opens a separate window per module:

```
┌──────────────────────── Shell ──────────────────────────────┐
│ toolbar: theme · search (Ctrl+K) · license · notifications  │
├───────────────────────────────────────────────┬─────────────┤
│                                               │ sidebar      │
│              active module page               │ navigation   │
│                                               │              │
└───────────────────────────────────────────────┴─────────────┘
```

- **Pages are built once** and kept alive. When the shell activates a page, the page refreshes its data so edits made elsewhere are not stale.
- **One navigation hub:** sidebar clicks, command-palette commands, notification-card clicks and in-page navigation signals all route through the same shell entry point.
- **Modal dialogs** are reserved for focused tasks such as login, licensing, password change and the command palette.
- **RTL is applied app-wide**, so the sidebar appears on the right.
- Architecture guard tests prevent retired multi-window navigation patterns from returning.

---

## Module Responsibilities

### Presentation (`ui/`)

| Area | Responsibility |
|------|----------------|
| Shell and navigation | Main window, sidebar, stacked page host, command palette, notification center |
| Pages | One page per module; loads and displays data, forwards user actions to services |
| Reports | Report views hosted within the reports page, with export actions |
| Widgets and dialogs | Reusable inputs, Persian date picker, theme handling, login and licensing dialogs |
| Presentation rules | Tokens for light/dark themes, RTL layout, Persian digit and formatting conventions |

### Domain (`core/`)

| Area | Responsibility |
|------|----------------|
| Scheduling and calendar rules | Weekly occurrence logic, Shamsi date math, Jalali month-grid calculations for the date picker |
| Academy time | Consistent "academy today" reference and local timestamp conventions |
| Configuration | Single seam over environment/settings data, loaded once and exposed through typed accessors |
| Startup | Database initialization, migration coordination and initial settings |
| Localization | Persian collation support for correct sorting in SQLite |
| Licensing | Device-bound, offline-capable license and evaluation handling, isolated from business logic |

### Services (`services/`)

| Area | Responsibility |
|------|----------------|
| Attendance recording | Persist attendance, recompute dependent term state and schedule any follow-up reminder |
| Renewal reminders | Decide when a reminder is due, execute sends in the background and record outcomes |
| Manual messaging | User-initiated bulk SMS with per-recipient status reporting |
| SMS integration | Isolated provider adapter and background worker so network calls never block the UI |
| Notifications | Build local, actionable notification data for the badge and notification center without UI dependencies |
| Backup | Create verified backups using SQLite's online backup API, validate backup files and apply restores safely |

### Data (`data/`)

| Area | Responsibility |
|------|----------------|
| Connection management | Context-managed connections with commit/rollback and guaranteed close |
| Schema and migrations | Declarative schema, version tracking, safety snapshots and idempotent migration steps |
| Repositories | One module per domain with focused read/write operations; batched queries for reports |

### Database Architecture

The application uses **SQLite** as a single-file local database:

- **Transactions and integrity:** Foreign keys are enabled, writes are transactional, and constraints encode key invariants.
- **Concurrency:** WAL journaling keeps reads responsive; the app is designed for a single local operator.
- **Schema versioning:** `PRAGMA user_version` tracks the schema level.
- **Safe migrations:** Before applying pending migrations, the app takes a consistent snapshot using SQLite's online backup API. Each migration is transactional where supported; on failure the snapshot is restored and startup is aborted with a clear message.
- **Domain-oriented storage:** Core entities cover students, teachers, instruments, classes, enrollments/terms, attendance, payments, pricing profiles, SMS history, settings and local licensing state. The schema is documented in the private development repository; this showcase describes the architecture rather than publishing a complete data blueprint.
- **Backup and restore:** Backups use SQLite's online backup API rather than copying a live database file, and restores validate the candidate file before replacing local data.

---

## Data Flow: Recording Attendance (Conceptual)

```
User saves attendance on the attendance page
        │
        ▼
Service records the attendance outcome
        │
        ├─▶ Persist the attendance record
        │
        ├─▶ Recompute term progress / completion from attendance history
        │
        └─▶ If a renewal reminder becomes eligible, hand off a background job
                │
                ▼
        Background worker calls the SMS adapter
                │
                ├─▶ Record the attempt outcome in the notification ledger / send log
                └─▶ Report per-recipient status back to the page
```

The UI thread never waits on the SMS provider. Sending is asynchronous, and the stored notification state reflects the outcome reported by the client, not merely the fact that a send was attempted.

---

## Persian / RTL Considerations

- **Calendar:** Business dates are stored and displayed as Shamsi `YYYY-MM-DD` text.
- **Academy time:** "Today" in the app is based on Iran time rather than the computer's timezone setting, with a single centralized implementation.
- **Date picker:** A Jalali-native picker with its own month grid; Shamsi strings go in and out with no Gregorian widget underneath.
- **Collation:** A custom SQLite collation provides correct Persian sorting.
- **Layout:** App-wide right-to-left layout with a bundled Persian UI font.
- **Input:** Phone, money and national-code fields accept Persian digits and normalize them; national codes are checksum-validated.
- **Reports:** Excel exports use Persian headers and localized values.

---

## Cross-Platform Delivery Pipeline

Release builds are produced by a CI workflow across Windows, macOS and Linux:

- Windows installers for legacy and current Windows tracks
- macOS packages for Apple Silicon and Intel
- Linux x86_64 bundle

The workflow supports a legacy Python runtime track alongside the current runtime, expressed through environment markers and build-time checks. Packaging uses PyInstaller and platform-specific installers/archives, with release assets attached to tagged GitHub releases. Exact build configuration lives in the private development repository and in [DEPLOYMENT.md](DEPLOYMENT.md).

---

## Licensing Architecture

Licensing is treated as a cross-cutting concern separate from academy business logic:

- The application uses a **secure, offline-capable licensing mechanism with device-bound activation and time-limited evaluation**.
- License issuance is a vendor-side process; the application validates and stores local license state and can operate without a network connection.
- Licensing logic is isolated behind a small domain boundary so the rest of the application does not depend on license representation details.
- Customer-facing licensing behavior and commercial terms are described at a high level in [COMMERCIAL.md](COMMERCIAL.md).

---

## Security and Integrity Considerations

| Area | Approach |
|------|----------|
| Licensing | Offline-capable, device-bound activation with local license state and time-limited evaluation |
| Local data | SQLite constraints, foreign keys and transactions; pre-migration snapshots; verified backup/restore |
| Admin access | Credentials stored hashed; the local database file is restricted to the user account |
| Network exposure | No cloud service dependency; only outbound SMS provider calls |
| UI isolation | Security- and license-sensitive logic stays outside presentation code |

This document describes architectural choices, not a guarantee of specific security levels. Hardening work and known limitations are tracked in the private development repository.

---

## Extensibility Points

| Extension | Current State | Architectural Consideration |
|-----------|---------------|-----------------------------|
| Multi-branch / concurrent users | Single-file SQLite, single operator | Would require a client/server database and synchronization model |
| Group classes | Out of scope; one-to-one model | Would require changes to schedule, attendance, billing and reminder identity |
| Cloud backup | Local verified backup exists | Would need encryption, upload and recovery design |
| New module | Add a page and navigation entry | Shell, command palette and sidebar pick it up through the existing page contract |
| Mobile companion | Not started | Would be a separate client and sync design |
| Localization | Persian-first RTL interface | Most user-facing strings and Arabic/Persian digit handling are localized; new locales would need calendar and layout review |

---

## Related Documents

- [DOMAIN_MODEL.md](DOMAIN_MODEL.md) — Canonical vocabulary and domain boundaries
- [TECHNICAL_DECISIONS.md](TECHNICAL_DECISIONS.md) — Architectural trade-offs and ADR summaries
- [TEST_STRATEGY.md](TEST_STRATEGY.md) — Test coverage and testing philosophy
- [DEPLOYMENT.md](DEPLOYMENT.md) — Build, release and deployment overview
