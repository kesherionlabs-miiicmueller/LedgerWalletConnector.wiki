# LedgerWalletConnector

Use a Ledger Nano X over Bluetooth on Windows — with wallets that only speak USB,
as a FIDO2 security key, and as an SSH key.

The Nano X has Bluetooth, but on the desktop it is USB-only: Ledger Live for
Windows has never supported Bluetooth pairing, and wallets like Monero GUI reach
the device through hidapi. This bridge connects to the Nano X over Bluetooth LE
and presents Windows with an emulated USB Ledger, so software that supports a
cabled Ledger works wirelessly and unmodified.

It then goes two steps further, using the device as a signing oracle for things
Ledger's own apps will not do over Bluetooth.

**[⬇ Download LedgerWalletConnector-1.0.0-setup.exe](https://github.com/kesherionlabs-miiicmueller/LedgerWalletConnector/releases/latest/download/LedgerWalletConnector-1.0.0-setup.exe)**
— per-user, no administrator rights. Read
**[Installation](Installation)** first: the one prerequisite,
[usbip-win2 0.9.7.7](https://github.com/vadimgrn/usbip-win2/releases/tag/v0.9.7.7),
does need elevation and is pinned to that exact version for a reason.

## What it does

| | What you get | Verified against |
|---|---|---|
| **Wallet bridge** | Any USB-only wallet, wirelessly | Ledger Wallet (including installing an app onto the device), Monero GUI, a WebHID site |
| **Security key** | WebAuthn logins signed by the Ledger | Registration and login on webauthn.io |
| **SSH agent** | `ssh` and `git` authenticated by the Ledger | `ssh -T git@github.com`, and pushing this repository |

Everything specific to this project runs in user space. The one kernel component
is [usbip-win2](https://github.com/vadimgrn/usbip-win2), an existing open-source
driver whose x64 build is signed by Microsoft.

## Start here

* **[Installation](Installation)** — prerequisites, first run, pairing
* **[Using wallets](Using-wallets)** — Ledger Wallet, Monero GUI, browser wallets
* **[Security key](Security-key)** — WebAuthn, and what it can and cannot do
* **[SSH](SSH)** — the key, git configuration, GitHub
* **[How it works](How-it-works)** — the architecture, and why it is shaped this way
* **[Troubleshooting](Troubleshooting)** — every failure we actually hit, and its cause
* **[Why Ledger's FIDO apps cannot do this](Why-Ledger-FIDO-apps-cannot-do-this)** — the research trail
* **[Development](Development)** — build, test, and the diagnostic tools

## Honest status

Version 1.0, used daily by its author on one machine and one device. The wallet
and security-key paths are verified on real hardware, as is SSH. What has **not**
been verified: signing an actual blockchain transaction over the bridge (every
wallet test so far reads from the device or writes to its storage), and behaviour
across host sleep and resume.

The security key and SSH agent rest on Ledger's **SSH/PGP Agent** app, which
Ledger has deprecated. It still installs from Ledger Live today, and if it ever
disappears those two features go with it. The wallet bridge does not depend on it.
