# Why Ledger's FIDO apps cannot do this

The obvious way to use a Nano X as a wireless security key would be to run
Ledger's own **Security Key** app and talk to it over Bluetooth. That does not
work, and this page records why — because the answer took a day to establish and
is not written down anywhere else.

## What we measured

With the **Security Key** app open, the Nano X does not service the Bluetooth
transport at all. One connection attempt reached the point of subscribing to
notifications, then the device never answered the frame-size inquiry and dropped
the link after about 29 seconds. A second attempt could not even discover the
Ledger GATT service. Seconds later, on the dashboard, the identical probe
connected in under a second and answered `getAppAndVersion` with `9000`.

With the legacy **FIDO U2F** app the behaviour differs in an interesting way: the
device keeps *advertising* the Ledger service and even accepts a connection, but
nothing answers on the APDU channel. That advertising is BOLOS's default, not the
app servicing anything — which is why it looks tantalisingly alive and is not.

## What the source says

Both apps are open source, and neither compiles in the Bluetooth transport:

* [`app-security-key`](https://github.com/LedgerHQ/app-security-key) sets
  `ENABLE_NFC = 1` and `DEFINES += HAVE_U2F HAVE_IO_U2F` / `HAVE_FIDO2`, but never
  `ENABLE_BLUETOOTH = 1`.
* [`app-u2f`](https://github.com/LedgerHQ/app-u2f) defines only
  `HAVE_IO_USB … HAVE_USB_APDU`, and the sole transport-specific line in its
  `main.c` is a USB-power check.
* [`app-openpgp`](https://github.com/LedgerHQ/app-openpgp) has
  `#ENABLE_BLUETOOTH = 1` — commented out.

In `ledger-secure-sdk`, that one switch is what defines `HAVE_BLE` and
`HAVE_BLE_APDU`, and it is strictly opt-in:

```make
ifeq ($(ENABLE_BLUETOOTH), 1)
ifeq ($(TARGET_NAME),$(filter $(TARGET_NAME),TARGET_NANOX TARGET_STAX TARGET_FLEX TARGET_APEX_P))
    DEFINES += HAVE_BLE BLE_COMMAND_TIMEOUT_MS=2000 HAVE_BLE_APDU
```

Ledger's own `app-boilerplate` sets it. The FIDO apps deliberately do not.

## What Ledger say

Asked directly, they answered plainly:

> "FIDO2 BLE transport has been indeed implemented in both the SDK and the app,
> and tested on the Ledger Flex (validating the GATT service and advertising).
> However, because major platforms (Chrome, Android, iOS, Windows) have deprecated
> or removed support for direct BLE security keys in favor of hybrid (caBLE)
> transport, we will not be pursuing this development any further."
> — [app-security-key issue #74](https://github.com/LedgerHQ/app-security-key/issues/74), July 2026

An earlier request got the same answer in weaker terms:
["No BLE support has not been developed for this app as of now"](https://github.com/LedgerHQ/app-security-key/issues/9)
and "this is not in the roadmap" (2023).

So the transport exists and was **shelved**, not overlooked.

## Why you cannot just patch it

A Nano X runs only Ledger-signed applications. Side-loading is available on Nano
S, Nano S+, Stax, Flex and Apex — the Nano X rejects unsigned apps in the secure
element with status `0x69D5`, and no firmware update or developer-mode toggle
changes that. LedgerHQ's own repositories say it: *"The Nano X does not support
side loading, therefore you must use the device emulator Speculos."*

There is no key to find, either. The signing key lives in Ledger's HSMs, and the
sanctioned developer mechanism — installing your own certificate authority onto
your own device — exists only on the side-loadable models.

## So what this project does instead

It stops asking the device to speak FIDO. The authenticator runs on the PC, and
the device is used as a **signing oracle** through the one signed app that both
speaks APDUs over Bluetooth and signs with the curve WebAuthn wants: the
**SSH/PGP Agent** app. See [How it works](How-it-works).

One irony worth recording: Ledger's stated reason for shelving the transport —
platforms dropping *direct* BLE security keys — does not apply to this approach,
because Windows sees an ordinary **USB** security key. The deprecation they cite is
sidestepped entirely.
