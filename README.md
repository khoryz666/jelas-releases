# Jelas

Customer records, prescriptions and sales for an optical shop, on one Windows PC.
Crafted for [Hong Kong Optometrist](https://www.facebook.com/HongKongOptom).

This repository holds the finished program and its release notes. The source code is not public.

## Install

1. Download `Jelas.exe` from the [latest release](https://github.com/khoryz666/jelas-releases/releases/latest).
2. Put it in a folder of its own, such as `C:\Jelas`, and start it.

It runs on Windows 7 SP1, 10 and 11, and needs no installer. The program is not signed with a Windows certificate, so
Windows may ask before it opens the first time. Choose **More info**, then **Run anyway**.

## Update

An administrator opens **Settings > Data > Check for updates**. Jelas makes a backup, replaces itself and opens again.

Without internet on the shop PC, download `Jelas.exe` on another computer, bring it on a USB drive, and choose
**Settings > Data > Update from a file**. Jelas only accepts files signed by its maker.

How to use it is in the [user guide](docs/USER-GUIDE.md) and the [administrator guide](docs/ADMIN-GUIDE.md).
What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Privacy

All data stays on the shop PC, encrypted. Jelas uses the internet only when an administrator checks for an update, and
sends no shop data. Never attach a database, a backup or a screenshot with customer details to an issue here.

## Licences

Jelas is closed source. It contains open-source parts, listed in [THIRD-PARTY.md](THIRD-PARTY.md).
