# AcaSmart — Product Overview

> AcaSmart is closed-source, proprietary commercial software for music academy management. This public showcase repository demonstrates the product and its engineering approach for inspection and evaluation only; it does not grant rights to reuse, redistribute, or commercially exploit the materials or the software.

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

AcaSmart is **closed-source, proprietary software**. Academies can evaluate the application before purchasing through a time-limited evaluation period; continued production use requires a separate commercial license agreement.

The product is distributed to customers as an installed application under an explicit EULA or commercial license agreement. Customers receive a limited, non-exclusive right to use the software; they do not receive source code and do not acquire ownership or intellectual property rights in the software. Redistribution, resale, sublicensing, modification, publication, or creation of derivative works requires prior written permission from the copyright holder.

This public showcase repository is provided solely for inspection, evaluation, recruitment, and educational review. Public access does **not** grant permission to copy, modify, redistribute, publish, sell, sublicense, or commercially exploit the showcase documentation, screenshots, architecture descriptions, or any other materials. Viewing the showcase does not transfer ownership or intellectual property rights.

Commercial licensing terms are provided directly to prospective customers and depend on the academy's deployment needs. For licensing questions, product demonstrations, or commercial inquiries, please get in touch.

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

AcaSmart and the contents of this showcase repository are proprietary materials of **Aria Aramesh**. Copyright (c) 2026 Aria Aramesh. All rights reserved.

This showcase is publicly accessible for inspection and evaluation only. No license is granted merely by public accessibility, and no permission is granted to copy, modify, redistribute, publish, sublicense, sell, or commercially exploit the showcase materials or the AcaSmart software without prior written permission. Third-party components remain subject to their own licenses, and mandatory rights under applicable law remain unaffected.

See [LICENSE](LICENSE) for the full proprietary notice. Any customer-facing license for the AcaSmart application is provided separately through a commercial agreement or EULA.
