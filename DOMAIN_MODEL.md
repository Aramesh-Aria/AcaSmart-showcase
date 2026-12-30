# AcaSmart — Domain Model (Canonical Vocabulary)

> This document is the public, high-level glossary for AcaSmart's domain. It preserves the concepts and boundaries that shape the application while intentionally leaving detailed business rules and edge-case handling in the private development repository.

---

## Core Entities

### Student
A learner enrolled in academy lessons, uniquely identified by **national code**. The Student owns the financial account for their Terms, even when a parent or guardian pays in practice. Phone is optional for enrollment but required for SMS delivery.

_Avoid:_ Client, Payer

### Teacher
An instructor who teaches one or more **Instruments**, uniquely identified by **national code**. A Class has exactly one primary Teacher. Teacher phone is optional contact information.

_Avoid:_ Staff member, Substitute

### Instrument
A named subject taught by Teachers and offered through Classes.

_Avoid:_ Skill, Course type

### Class
An academy offering taught by one Teacher for one Instrument, optionally associated with a room and default weekly time. A Class is **not** a Student's enrollment and does not by itself prove any Student attends.

_Avoid:_ Term, Enrollment

---

## Financial Domain

### Financial Account
The tuition, extra payments, balances and settlement state for a Student's Term.

_Avoid:_ Parent account, Payer account

### Tuition Payment
A Payment applied to a Term's tuition balance. Tuition can be collected after the Term is created, including before the first Session is held. Payments are validated against the Term's financial state; the precise settlement rules are internal.

_Avoid:_ Extra payment

### Extra Payment
A non-tuition charge or payment associated with a Student's Term. Extra Payments are tracked for reporting but are not applied to tuition debt, and should have a description explaining why the money was collected.

_Avoid:_ Tuition payment

---

## Temporal Domain

### Term
A **paid enrollment cycle** for one Student in one Class. A Term is created when the academy confirms the Student's Enrollment Schedule for that Class, **snapshots the agreed tuition and session entitlement**, and owns that cycle's tuition, extra payments, attendance records, history and renewal reminders.

**Completion is a derived status, not a frozen lock:** a completed Term stays visible and editable, and editing its Attendance recomputes whether it is complete.

_Avoid:_ Course, Semester, Registration

### Renewal Reminder
An SMS reminder associated with a Term nearing completion. Whether a reminder is considered sent is based on the outcome confirmed by the SMS provider; the detailed eligibility and retry rules are internal.

_Avoid:_ End-of-term message, Generic SMS

### Manual SMS
A user-initiated message sent to selected Students outside the automatic Renewal Reminder workflow. Manual SMS attempts are recorded in the Send Log but do not change a Term's Renewal Reminder state.

_Avoid:_ Renewal reminder

### Send Log
An **append-only** history of attempted outgoing SMS — Renewal Reminders and Manual SMS alike — one entry per attempt, carrying the recipient, message kind, outcome and send time. Entries are never overwritten. It answers "what was sent to whom, when, and what happened." The rendered message body is not stored. Distinct from the notification ledger, which keeps the latest state needed for reminder workflow decisions.

_Avoid:_ SMS ledger, inbox, pending list

### Send Outcome
The result of one logged send attempt: **Sent**, **Failed**, or **Unknown**. There is no stored Pending state — an attempt is logged once its outcome is known.

_Avoid:_ Pending

### SMS Delivery Report
A read-only report over the Send Log showing recipient, outcome and send time, with status, date-range, student and message-kind filters.

_Avoid:_ Call report

---

## Calendar & Time

### Business Date
A Shamsi/Jalali calendar date used for academy operations, stored and displayed as `YYYY-MM-DD`.

_Avoid:_ Gregorian business date

### Academy Today
The current Business Date as it is in Iran (UTC+3:30, no daylight saving), regardless of the computer's own timezone setting. It is the default date wherever the app means "today".

_Avoid:_ System date, local date

### Record Timestamp
The Gregorian date and time at which a row was created, changed, or a send was attempted. It is a system record, not a Business Date, and is shown to users only after conversion to Jalali.

_Avoid:_ Business Date, Shamsi timestamp

### Lesson Time
A local academy time for scheduling lessons, stored and displayed as `HH:mm`.

_Avoid:_ Timezone-aware lesson time

### Lesson Duration
The length of a lesson in a Term, fixed when the Term is created. Duration is a scheduling attribute and can affect conflict detection; it is distinct from the number of Sessions a Term entitles.

_Avoid:_ Slot, Session weight

---

## Scheduling & Attendance

### Session
One actual dated meeting for one Student in one Class.

_Avoid:_ Weekly slot, Class schedule

### One-to-One Lesson
A lesson between one Teacher and one Student. AcaSmart's core scheduling and attendance model is centered on One-to-One Lessons.

_Avoid:_ Group class

### Group Class
A class format where multiple Students attend the same Session together. **Out of scope** for AcaSmart's current scheduling, attendance, tuition and reminder model.

_Avoid:_ One-to-one lesson

### Enrollment Schedule
The recurring day and time commitment for one Student in one Class during a Term. The Enrollment Schedule is the **source of truth for normal future occurrences**, and the academy enforces that neither a Student nor a Teacher has overlapping Enrollment Schedules. Exact conflict rules are internal.

_Avoid:_ Session, Class

### Attendance
The recorded outcome of a Session that actually happened. Attendance is either **Present** or **Absence**, and each consumes one session from the Term. A scheduled lesson that did not happen is recorded as a **Canceled Session** instead, which is not Attendance and consumes no session.

_Avoid:_ Cancellation, Rescheduling

### Present
An Attendance record showing that the Student attended a Session that the academy held.

_Avoid:_ Completed session

### Absence
An Attendance record showing that the academy held the scheduled Session and the Student missed it. An Absence consumes one session from the Term.

_Avoid:_ Cancellation, Skipped session

### Canceled Session
A scheduled Session that does not happen and therefore does not consume a session from the Student's Term. Canceled Sessions stay visible in history with a cancellation status or reason, but do not appear as attendable Sessions.

_Avoid:_ Absence, Deleted session

### Term Progress
The number of sessions a Term has used, derived from its Attendance records; Canceled Sessions do not count. Because completion is derived from recorded Attendance, later corrections can change whether a Term is complete.

_Avoid:_ Held sessions, Attended count (present-only)

### Rescheduled Session
A scheduled Session moved to a different date or time while staying in the same Term. Rescheduling is not a separate record type; it is modeled through the attendance lifecycle so a moved lesson still consumes the correct number of sessions.

_Avoid:_ Absence, Separate reschedule entity

---

## Data Integrity

### Deletion
Removal of a Term or Session that has no recorded history. Deletion is blocked once a Term has financial or attendance history. A Term that already has history is corrected through deliberate edits, not deletion.

_Avoid:_ Cancellation, Rescheduling, Adjustment

---

## Licensing Domain

### License
A right to use the application under a commercial agreement. Licenses are issued by the vendor and validated locally by the application.

### Device Binding
The association between a license and the device on which it is activated. Device-bound activation allows offline use while limiting a license to its intended installation.

### Evaluation Period
A time-limited period during which the application can be evaluated without a license. Evaluation state is stored locally alongside device/licensing state.

### License Activation
The process of validating a license's authenticity, validity and device binding, then storing the local license state that unlocks the application.

### License Dialog
A modal window shown before the login window when the application needs a license decision, such as first launch, expiry or invalid license state.

---

## Application Shell (UI Vocabulary)

### Shell Window
The single main window (ADR-0010): a sidebar listing Modules plus a stacked page area. Navigation of any kind — sidebar, in-page links, command palette, notification center cards — routes through the shell's single navigation hub.

_Avoid:_ Dashboard window, secondary windows, back button

### Module
A main application capability — Attendance, Payments, Manual SMS, Term Enrollment, Pricing Profiles, Students, Teachers, Classes, Reports, Settings — shown as a sidebar entry and one Page.

_Avoid:_ Window, screen tab

### Page
The widget hosting one Module inside the Shell. Built once, never torn down; refreshed from local repositories each time the Shell activates it.

_Avoid:_ Screen, dialog

### Command Palette
A modal search dialog (Ctrl+K or the toolbar search box) with navigation Commands that route to Modules and app Commands (theme toggle, instant backup, exit).

_Avoid:_ Menu item, launcher button

### Notification Center
A read-only card dialog fed by local notification-eligibility data. Clicking a card routes to the responsible Module; the toolbar badge reflects local data rather than querying the SMS provider.

_Avoid:_ SMS list, inbox

---

## Relationship Diagram

```
Student ──────┬──────► Financial Account ◄──────► Term ◄──────► Class ◄──────► Teacher
              │                   ▲                    │              │
              │                   │                    │              ▼
              │                   │                    │        Instrument
              │                   │                    │
              │                   └──────► Attendance (Present/Absence/Canceled)
              │
              └──────► Renewal Reminder (SMS) ──► Send Log (every attempt)
              │
              └──────► Enrollment Schedule (source of truth)
```

---

## Key Domain Invariants

1. **One active Term per Student per Class** — enforced at the storage boundary.
2. **No overlapping Enrollment Schedules** — a Student or Teacher cannot have conflicting recurring commitments.
3. **Term pricing and entitlement are snapshotted** — changes to the academy's price list affect future Terms, not already-agreed ones.
4. **Completion is derived** — Term completion follows recorded Attendance and can change when Attendance is corrected.
5. **Renewal Reminder state follows confirmed outcomes** — a reminder is not marked as sent until the provider confirms success; failed or unknown attempts remain actionable.
6. **Send Log is append-only** — one entry per attempt, never overwritten.
7. **History-bearing records are protected** — Terms with financial or attendance history cannot be deleted.
8. **Payments are validated against the Term** — tuition payments respect the Term's financial state.
9. **Licensing is device-bound** — an active license is associated with one device at a time.

---

## Persian-Localized Terms

| English | Persian (FA) | Usage |
|---------|--------------|-------|
| Student | دانش‌آموز | UI, reports |
| Teacher | استاد | UI, reports |
| Term | ترم | UI, DB, code |
| Session | جلسه | UI, code |
| Attendance | حضور و غیاب | UI, code |
| Present | حاضر | UI, DB |
| Absence | غایب | UI, DB |
| Canceled | لغو شده | UI, DB |
| Tuition | شهریه | UI, DB, reports |
| Renewal Reminder | یادآوری تمدید | UI, code |
| Enrollment Schedule | برنامه ثبت‌نام | UI, code |
| License Key | کلید لایسنس | UI, code |
| Trial | دوره آزمایشی | UI, code |
| SMS Delivery Report | گزارش پیامک‌ها | UI |
| Dashboard | داشبورد | UI |
