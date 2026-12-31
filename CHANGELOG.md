# CHANGELOG

## ver 0.1

### ver 0.1.0-beta.5
_2026-12-31_

_Fixes_
- **Security & reliability:** enforce customer column allowlist at runtime, wipe database keys when background stores close and after Argon2 key derivation, bounds-check analysis date indices, clean up temporary backup files on error, and guard Windows COM teardown during updates.

### ver 0.1.0-beta.4
_2026-12-29_

_Changes_
- **Paper:** receipts and prescriptions are made for A4, like the health record.

_Fixes_
- **Paper on Windows 11:** a printer set to Letter now prints on A4.
- **Small screens:** nothing is cut off any more. Below 1240 pixels wide, the health record and the prescription scroll
  sideways. Where Windows enlarges everything a lot, Jelas is enlarged only as far as it fits.

### ver 0.1.0-beta.3
_2026-12-29_

_Fixes_
- **First set-up:** Enter goes to the next step instead of opening "Restore a backup".
- **Printed health record:** says whether the Add is near or intermediate and the height is segment or pupil.
- **Follow-ups:** pressing F2 twice, or holding it, no longer saves empty follow-ups.
- **Messages:** holding F2 no longer closes a message before it can be read.

### ver 0.1.0-beta.2
_2026-12-29_

_Fixes_
- **Printed prescription:** now says whether the Add is near or intermediate and the height is segment or pupil, and shows
  the lab name and lab remarks.
- **Day report:** also lists the orders deleted that day, with what had been paid. The activity log keeps the order number
  and that amount.
- **Typing slips:** holding F2 no longer answers the question about an unusual power. Choose **Save as typed** to keep it.
- **Duplicate I/C number:** also found when the old system kept the number without dashes.
- **Backups:** Settings shows when a backup was last saved on another drive, and the title bar asks for one after 7 days.
- **Lock:** a follow-up or another window that is open when Jelas locks is still there afterwards, with what was typed.

### ver 0.1.0-beta
_2026-12-27_

First beta of the replacement for the old optical system.

_New Features_
- **Everything from the old screens:** customers, health record, spectacle and contact lens Rx, purchases, follow-ups,
  transaction history and points, in the same places, with the same buttons and keys.
- **Home:** search, orders ready to collect, recently opened customers.
- **Payments:** deposits, cash or card, balance due, and collection.
- **Printing:** receipt, prescription and the whole health record.
- **Typing slips:** asks when a power looks wrong, such as a plus instead of a minus.
- **Recall list:** customers by last visit, product and lens type.
- **Analysis (admin):** sales, customers, lens types, any measure by any breakdown, and a day report, with CSV export.
- **Roles:** staff and admin, with an activity log.
- **Encryption:** database, archive and backups. Locks after 10 minutes without use.
- **Backup:** each day by itself, on demand, and restore.
- **Import:** any database file from the old system, also with mistakes in it, compared with the original afterwards.
- **Updates:** over the internet or from a USB drive, in place.
