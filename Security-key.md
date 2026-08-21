# Security key (WebAuthn)

The bridge presents a **second HID interface** on usage page `0xF1D0`, so Windows
sees an ordinary USB security key. Registration and login are verified working
against [webauthn.io](https://webauthn.io) with a Nano X over Bluetooth.

There is nothing to switch on. The flyout reports `security key — armed` once it
is ready.

## How to use it

1. Visit a site's security-key registration page.
2. Choose **"Security key"** in the Windows dialog — not Windows Hello, not a phone.
3. The Ledger asks you to approve a hash. **That approval is the signature.**

If the device is on the dashboard or in another app, the bridge **asks it to open
the SSH/PGP Agent app itself**, the same way Ledger Live opens an app it needs.
You do not have to prepare anything.

## Why an SSH app signs your WebAuthn logins

Because Ledger's actual FIDO apps cannot work over Bluetooth — see
[Why Ledger's FIDO apps cannot do this](Why-Ledger-FIDO-apps-cannot-do-this).

So the authenticator lives on the PC instead. The bridge implements CTAPHID and
CTAP2 itself and uses the device purely to derive a P-256 key and sign a 32-byte
digest — the two operations the **SSH/PGP Agent** app already offers over
Bluetooth. The device never learns what WebAuthn is.

## What it can and cannot do

**Can:** register and authenticate on sites that accept a normal security key,
with user presence proven by a button press on the device.

**Cannot:**

* **Discoverable credentials (passkeys).** Credentials are non-resident: the
  credential id carries its own derivation path, so there is no storage on the
  device and no username-less flow. Ledger's own Security Key app has the same
  limitation.
* **Attestation with a certificate.** Self attestation only (`packed`, signed
  with the credential's own key) and an all-zero AAGUID, which is what the spec
  prescribes for a device with no attestation certificate. Sites that demand a
  certified authenticator will refuse.
* **CTAP1/U2F.** The transport answers CTAP2 only, and `getInfo` says so rather
  than advertising U2F it cannot deliver.

## How credentials are protected

A credential id is a random seed plus an HMAC over that seed **and the relying
party**. The MAC key is a hash of a public key derived on your device, so:

* a credential id cannot be tampered with,
* it cannot be replayed to a different site,
* and it is worthless with anyone else's Ledger.

The MAC key is cached at `%APPDATA%\LedgerWalletConnector\fido-identity.bin`.
Deleting it costs one approval to re-derive — never your credentials, because the
device reproduces the same value.

## One honest caveat

The device shows a **hash** when it asks you to confirm, not the website's name,
because it does not know what it is signing. That is comparable to touching a
YubiKey, which also tells you nothing about the site — but it is worth knowing
that the on-device display is not a defence here. Phishing resistance comes from
WebAuthn's origin binding, which the browser enforces.
