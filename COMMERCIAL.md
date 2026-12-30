# AcaSmart — Product Overview

> AcaSmart is a commercial desktop application for music academy management. This showcase repository demonstrates the product and its engineering approach; commercial use of the software requires a separate license agreement.

---

## What AcaSmart Does

**AcaSmart** is a Persian RTL desktop application designed for one-to-one music academies. It brings day-to-day academy administration into a single local application:

- Student and teacher records, including instruments, contact details and financial information
- Weekly enrollment scheduling with conflict detection
- Per-session attendance tracking (Present / Absent / Canceled)
- Tuition and extra payment tracking with debt visibility
- Dashboard KPIs such as active students, outstanding debt, revenue and absence rate
- Financial, attendance and summary reports with Excel export
- Automatic renewal-reminder SMS, sent in the background, with a notification center for reminders that need attention
- SMS delivery reporting with a complete history of message attempts
- Contact directory and manual bulk SMS with per-recipient results
- Verified backup and guarded restore
- Light and dark themes with a full Persian RTL interface

AcaSmart has been in production at a music academy in Iran since 2023 and is developed through regular releases.

---

## Who It Is For

AcaSmart is intended for music academies and similar teaching organizations, particularly academies that:

- teach primarily one-to-one lessons,
- need a local, offline-first desktop solution rather than a cloud service,
- operate in a Persian-language environment with the Shamsi/Jalali calendar, and
- want to reduce manual administrative work around scheduling, attendance, payments and renewal follow-up.

---

## Product Approach

- **Local-first and offline-capable:** Academy data is stored on the academy's computer. The application does not depend on a cloud service; only SMS delivery uses an external provider.
- **Persian-first:** Right-to-left layout, Shamsi/Jalali business dates throughout, a Jalali-native date picker and Persian collation for sorting.
- **Built for one-to-one teaching:** The scheduling, attendance, tuition and reminder model is designed around the teacher-student lesson relationship.
- **Data stays with the academy:** Data is kept in a standard local SQLite database, with built-in verified backup and restore, and reports can be exported to Excel.
- **Reliable operation on academy hardware:** Cross-platform desktop builds are produced for Windows, macOS and Linux from a single release pipeline.

---

## Evaluation and Licensing

AcaSmart is commercial software. Academies can evaluate the application before purchasing through a time-limited evaluation period; continued production use requires a commercial license agreement.

Commercial licensing terms are provided directly to prospective customers and depend on the academy's deployment needs. The showcase repository itself is licensed under **FSL-1.0-Apache-2.0** (2-year delay), as described in [LICENSE](LICENSE). That license permits evaluation and non-production use of the showcase material; it does not grant commercial use of the AcaSmart product. Commercial use of the product requires a separate commercial license agreement.

For licensing questions, product demonstrations or commercial inquiries, please get in touch.

---

## Frequently Asked Questions

### Can I try AcaSmart before purchasing?
Yes. A time-limited, full-feature evaluation period is available so an academy can assess the application on its own hardware.

### Is there a web version?
No. AcaSmart is deliberately an offline-first desktop application, which suits academies with unreliable internet and keeps student data on the academy's own computer.

### Where is my data stored?
In a local SQLite database on the academy's computer. The application includes verified backup and guarded restore, and reports can be exported to Excel for external use.

### Does AcaSmart work without internet?
Yes, except for SMS delivery, which uses an external SMS provider. Scheduling, attendance, payments, reporting, backup and other core operations work locally.

---

## Contact

**Ahmad (Aria) Aramesh Moghaddam**  
📧 aramesh_aria@yahoo.com  
💬 Telegram: @ArameshAria  
🌐 github.com/Aramesh-Aria

---

## Legal

This showcase repository is licensed under **FSL-1.0-Apache-2.0** with a future **Apache-2.0** grant after the period described in [LICENSE](LICENSE). The license applies to the showcase material; commercial use of the AcaSmart product requires a separate commercial license agreement.

The showcase source code and documentation are provided for evaluation only and do not grant rights to use, modify or distribute the AcaSmart product commercially without a separate agreement.
