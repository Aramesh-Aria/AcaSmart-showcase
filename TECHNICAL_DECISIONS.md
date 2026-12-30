# AcaSmart — Technical Decisions (ADR Summaries)

> Architecture Decision Records 0001–0013 (14 records — two share number 0001), condensed for review. Full ADRs live in the private development repository. These summaries focus on the engineering problem, the trade-off and the consequences, not on implementation specifics.

---

## ADR-0001: Offline-Capable Licensing with Device Binding

**Decision:** The application uses a secure, offline-capable licensing mechanism with device-bound activation and time-limited evaluation. License issuance is a vendor-side process; validation happens locally.

| Why | Trade-off Accepted |
|-----|-------------------|
| Installer-based license methods were platform-specific, visible in the installer and required rebuilding per customer | Added a cryptography dependency and platform-specific device identification; device-bound operation needs a sensible path for hardware replacement |

**Benefits:** Cross-platform operation, offline validation after activation, license renewal without rebuilding the app, and continuity across backup/restore when the device is unchanged.

---

## ADR-0001 (domain): One-to-One Lessons First

**Decision:** Every enrollment schedule, session, attendance record, tuition cycle, payment and renewal reminder belongs to **one Student in one Class**. Group classes are out of scope.

| Why | Trade-off Accepted |
|-----|-------------------|
| The academy teaches one-to-one; group support changes session identity, attendance, conflicts, billing, reporting and notifications at once | A future group-class feature is a new model, not a flag |

---

## ADR-0002: Enrollment Schedule Is Source of Truth (Model-B)

**Decision:** No pre-generated session table. Lessons are computed weekly from the enrollment term's start date and the class's weekly day. Attendance is the only record of what actually happened.

| Why | Trade-off Accepted |
|-----|-------------------|
| Pre-creating sessions made cancellation, rescheduling, completion and history harder to reason about for every edge case | Every "list lessons" query is now a computation over enrolled schedules and attendance; a migration removed the legacy table |

**Impact:** Conflict detection is based on real term schedules and lesson duration rather than isolated slot rows, which better reflects the weekly commitment.

---

## ADR-0003: Term Pricing Is Snapshotted at Enrollment

**Decision:** The agreed tuition, session entitlement and currency are copied onto the enrollment term at creation. Price list changes affect only future terms.

| Why | Trade-off Accepted |
|-----|-------------------|
| Changing the academy's price list must not silently rewrite what an already-enrolled Student owes | Tuition and session limits are duplicated onto every term row instead of being read live from the price list |

---

## ADR-0004: Attendance Stays Date-Keyed (Not Session-Keyed)

**Decision:** Attendance is keyed by term and business date rather than by a pre-created session identity. One record exists per term per date.

| Why | Trade-off Accepted |
|-----|-------------------|
| A lesson is one per day per term; a reschedule moves the date, not a session identity | Same-day attendance on merged terms collapses to one record (handled in migration history) |

---

## ADR-0005: Term Completion Is Derived, Not a Frozen Lock

**Decision:** Whether a term is complete is recomputed from its attendance history rather than written once and locked. Completed terms stay editable, and deleting or correcting attendance can re-open them.

| Why | Trade-off Accepted |
|-----|-------------------|
| Attendance is corrected after the fact; a completed term must be able to reflect the corrected history | Completion is recomputed after attendance changes instead of using a one-way state transition |

**Critical fix:** An earlier design risked locking a term permanently if a follow-up operation failed. Deriving completion removed the stuck-state class of bugs entirely.

---

## ADR-0006: Three-State Attendance; Reschedule as Cancellation + New Attendance

**Decision:** Attendance status is one of `present`, `absent` or `canceled`. Present and Absent consume a session; Canceled consumes zero. A moved lesson is represented as a canceled session on the original date plus normal attendance on the new date.

| Why | Trade-off Accepted |
|-----|-------------------|
| Canceled sessions must not consume a paid session; a moved lesson must consume exactly one session | Every counting query must account for non-canceled attendance |

**Fairness bug fixed:** The previous boolean model charged students for canceled lessons.

---

## ADR-0007: Lightweight Guardrails, Not an Audit Ledger

**Decision:** Two operational rules: (1) term deletion is blocked if payment or attendance history exists; (2) editing historical term data requires explicit confirmation. There is no separate "Adjustment" entity or full audit trail.

| Why | Trade-off Accepted |
|-----|-------------------|
| Single non-technical operator on a single machine; deletion is blocked and corrections are deliberate edits | No full change history or undo; trades auditability for a simpler schema and UI |

**Future:** If multiple operators are introduced, the audit model should be revisited.

---

## ADR-0008: Versioned, Backed-Up Migrations Before Big Refactor

**Decision:** Schema versioning with tracking in SQLite, a consistent snapshot before pending migrations, transactional migration steps and restore-then-abort on failure.

| Why | Trade-off Accepted |
|-----|-------------------|
| The database lives on the user's machine with real production data; a bad migration at launch could lose it | Startup takes a snapshot and can abort cleanly; migration steps must be idempotent |

**Strategy:** Separate cheap hardening migrations from risky structural changes, and rehearse each migration on a copy of live data first.

---

## ADR-0009: Duplicate Active Terms Merged While Preserving Financial Totals

**Decision:** An earlier lesson-splitting behavior could leave duplicate active terms for the same student and class. A migration consolidated these duplicates by preserving the combined fees and payments and repointing history to a surviving term, then enforced the one-active-term invariant.

| Why | Trade-off Accepted |
|-----|-------------------|
| Duplicate terms represented the same ongoing enrollment and made attendance and balances ambiguous | A one-time irreversible data migration, run only after a full backup |

**Why preserve totals rather than drop a duplicate:** Dropping one side would lose the correct financial total for academies using custom pricing.

---

## ADR-0010: Sidebar Shell Replaces Multi-Window

**Decision:** One shell window with a sidebar and a stacked page area. Every module is a page built once and never torn down; the shell refreshes the active page on activation. A single navigation hub serves the sidebar, the Ctrl+K command palette, notification cards and in-page links.

| Why | Trade-off Accepted |
|-----|-------------------|
| A launcher grid of separate windows with back-button return targets fragmented navigation and made cross-module navigation from notifications difficult | A one-shot refactor of every module window into a page; reports consolidated into one page with internal sub-navigation |

**Guardrail:** An architecture test fails if the retired secondary-window pattern reappears. RTL is applied app-wide, so the sidebar sits on the right.

---

## ADR-0011: SMS Sending Off the UI Thread

**Decision:** Both provider-calling flows — automatic renewal reminders and manual bulk invitations — run on a background worker using Qt threading and signals. Everything else stays synchronous because local SQLite operations are cheap.

| Why | Trade-off Accepted |
|-----|-------------------|
| The SMS provider is the only network dependency; a slow or hanging call could freeze the UI, and a frozen UI cannot observe the exact provider outcome the domain rule depends on | Worker lifetime must be managed and tests must join workers before teardown |

**Rule enforced:** A reminder is considered sent only when the worker reports an explicit success. The UI never blocks on the network call.

---

## ADR-0012: Append-Only SMS Send Log Alongside the Latest-Outcome Ledger

**Decision:** Keep a latest-outcome notification ledger (one state per student-term, answering "may we resend?") and add an append-only send log (answering "what happened, and when?"). Both reminder and manual sends write one log row per attempt outcome.

| Why | Trade-off Accepted |
|-----|-------------------|
| The ledger cannot hold attempt history and manual SMS previously persisted nothing | Two related structures coexist on purpose; a migration backfilled the log from existing ledger rows so the report had history from day one |

**Not stored:** the rendered SMS body, because the provider renders it from template parameters.

---

## ADR-0013: Academy Today Uses a Fixed UTC+3:30 Offset

**Decision:** The default "today" (Academy Today) is derived from UTC plus a fixed +3:30 offset rather than the computer's timezone setting or a timezone database. At the same time, the date picker became Jalali-native, with its own month grid and Shamsi strings in and out.

| Why | Trade-off Accepted |
|-----|-------------------|
| Iran abolished daylight saving in 2022, so a fixed offset matches Iran time; legacy Windows 7 machines in the production target could still apply the old DST rule and shift "today" near midnight; timezone database support was unavailable on the legacy Python runtime | The constant must change if Iran changes its offset; a machine whose wall clock was manually corrected for stale DST has a wrong UTC and inherits that error near midnight |

**Unchanged on purpose:** Record Timestamps stay on the computer's local clock; moving them would require rebuilding column defaults. License and evaluation dates remain Gregorian internally.

---

## Decision Summary Table

| ADR | Decision | Reversible? | Blast Radius |
|-----|----------|-------------|--------------|
| 0001 | Offline-capable device-bound licensing | Yes (key rotation) | Medium — new dependency, local license state |
| 0001 (domain) | One-to-one lessons first | Yes (scope) | High — shapes every table |
| 0002 | Schedule-as-truth (no sessions table) | **No** (data migration) | **High** — core domain rewrite |
| 0003 | Snapshotted pricing | Yes (add column) | Low — additive |
| 0004 | Date-keyed attendance | No (schema) | Medium — migration needed |
| 0005 | Derived completion | Yes (logic only) | Medium — behavior change |
| 0006 | Three-state attendance | No (schema) | Medium — migration |
| 0007 | Guardrails over audit | Yes (add later) | Low — policy only |
| 0008 | Backed-up migrations | Yes (process) | Low — infrastructure |
| 0009 | Merge duplicate active terms | **No** (data) | High — one-time migration |
| 0010 | Sidebar shell | Yes (UI only) | High — every window became a page |
| 0011 | SMS off the UI thread | Yes | Medium — threading in two pages |
| 0012 | Append-only send log | Yes (additive) | Low — new tables + report |
| 0013 | Academy Today = UTC+3:30 | Yes (one constant) | Low — every "today" goes through one function |

---

## Decisions NOT Made (Explicitly Deferred)

| Topic | Status | Trigger to Revisit |
|-------|--------|-------------------|
| Multi-user / multi-branch | Deferred | Second academy location |
| Audit ledger / adjustments | Deferred | Multiple operators |
| Online license revocation | Placeholder | License abuse detected |
| Floating / concurrent licenses | Deferred | Enterprise demand |
| Plugin / extension system | Deferred | Third-party integrations |
| Web / mobile companion | Deferred | Market demand |

---

## How We Make Decisions

1. **Stress-test the design** — challenge assumptions before committing to a schema or workflow.
2. **Write an ADR** — record context, decision, consequences and trade-offs.
3. **Implement in slices** — test each slice on a copy of live data before moving on.
4. **Click-test the GUI** — verify untestable interaction logic manually.
5. **Ship migrations safely** — with a backup, behind a feature flag where needed.
