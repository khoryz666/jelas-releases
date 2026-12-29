# Administrator guide

For the person who looks after Jelas. Daily work is in the [user guide](USER-GUIDE.md).

## Move from the old system

The old system is only read, so you can go back to it at any time.

1. Close the old system and copy its database file (`.sqlite`) to a USB drive.
2. Put `Jelas.exe` in a folder of its own that everyone can write to, such as `C:\Jelas`. Do not use `Program Files`.
3. Start it. Create the first administrator.
4. Print the recovery code and lock it away. It is the only way in when every password is forgotten.
5. Choose the database file. Jelas shows each step while it works.
6. Check the comparison. Every line should say **Match**. **Different** means that some old rows point to nothing, such
   as a payment without a sale. The rest is still imported.
7. Open a few customers you know well and compare them with the old screen.
8. In **Settings > Users**, add a user for each person. In **Settings > Shop**, check the name, address and phone. They
   appear on every print.
9. Move the old database file to a safe place. It is not encrypted.

Try it for a day beside the old system first. Then import a fresh copy with **Settings > Data > Replace with a database
from the old system**. That removes what was entered in Jelas since the first import, and keeps the users.

### What the import does with old mistakes

A bad value does not stop it. What it cannot read becomes empty.

| In the old data | In Jelas |
|---|---|
| An impossible date | Empty. An order gets the date it was entered, or 1900-01-01 if that is lost too. |
| Text where a number belongs | Empty, or 0.00 for an amount |
| Two customers with one I/C number | Both are kept. Sales go to the one that was not deleted. |
| A number used twice | The second gets an ending, such as `-2` |
| A sale without a customer | Kept under a customer named `(unknown customer)` |

The complete old tables are also kept, encrypted, in `data\archive.db`. The screens do not show them. Pictures drawn on
the old eye charts are not in the database file, so they are not imported. Keep the old PC's folder if you need them.

## Users

| | Staff | Administrator |
|---|---|---|
| Customers, prescriptions, purchases, payments, recall, printing | Yes | Yes |
| Delete customers, orders and redemptions | No | Yes |
| Analysis and the day report | No | Yes |
| Settings | No | Yes |

When somebody leaves, open the user and untick **Active**. For a forgotten password, type a new one there. For your own,
use the recovery code on the sign-in screen.

**Settings > Activity** shows who did what. Double-click a line to read it in full, such as the old values of a changed
prescription.

## Close the day

**Analysis > Day report** lists the payments of a day, with a total for each method. Print it, or export it for the
accounts. It goes by the date of the visit. This means that cards entered later still appear on the right day, and the
report of a day can grow.

Deleting an order takes its payments off the day they were made. The report of the day it was deleted lists it below the
payments, with what had been paid, so you can explain a refund. That amount is not taken off the total.

## Backups

Jelas makes one backup a day by itself in `data\backups` and keeps the newest 14. They do not help when the disk fails,
so save one to a USB drive every week with **Settings > Data > Back up now**. **Last backup on another drive** shows when
you last did. After 7 days without one, the title bar says **Copy a backup to a USB drive**.

A backup is encrypted. It opens with the passwords and recovery code from the day it was made.

To restore, use **Settings > Data > Restore a backup**. When the data cannot be opened at all, the sign-in screen offers
the same. The current files are set aside in the data folder.

To move to another PC, copy the whole Jelas folder.

## Updates

The title bar and the sign-in screen show the version, such as `0.1.0-beta`.

**Settings > Data > Check for updates** asks GitHub for a newer version, shows what changed and installs it. Without
internet, use **Update from a file** with a `Jelas.exe` downloaded elsewhere.

Jelas makes a backup, replaces itself and opens again. It refuses a file that is changed, older or not from its maker.

To go back to the version before:

1. Close Jelas.
2. Delete `Jelas.exe` and rename `Jelas-previous.exe` to `Jelas.exe`.
3. If it says the database was made by a newer version, delete nothing. Move `data\jelas.keys`, `data\jelas.db` and
   `data\archive.db` to another folder. Start Jelas and restore `data\backups\before-update-…`. Work entered after the
   update is not in that backup.

## Points

Points are off, as the old system had none. To start, set **RM for 1 point** in **Settings > Shop**. All past payments
count, so decide the rate with that in mind.

## Problems

| Problem | What to do |
|---|---|
| Jelas is already open | Look in the taskbar. If it is not there, restart the PC. |
| Jelas cannot write to its folder | Move the folder out of `Program Files`, for example to `C:\Jelas`. |
| The data cannot be opened | Restore the newest backup from the sign-in screen. |
| The update could not be fetched | Windows 7 may be too old for a secure connection. Use **Update from a file**. |
| Windows warns about an unknown publisher | Choose **More info**, then **Run anyway**. |
| Every password and the recovery code are lost | Nobody can open the data, not even its maker. Import the old database again. |
