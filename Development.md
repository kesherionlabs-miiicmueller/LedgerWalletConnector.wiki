# Development

Needs the [.NET 10 SDK](https://dotnet.microsoft.com/download). No administrator
rights are required to build or to run — only to install the usbip-win2 driver.

```
dotnet build
dotnet test
```

The solution is in the newer `.slnx` format, which needs Visual Studio 17.14 or
later in an IDE. The command line does not care.

## Layout

| Project | What lives there |
|---|---|
| `src/Lwc.Core` | Framing, the APDU router, and the transport-agnostic `Fido/` and `Ssh/` implementations |
| `src/Lwc.Ble` | The Bluetooth transport: scanning, pairing, the GATT link |
| `src/Lwc.UsbIp` | USB descriptors, the USB/IP server, the usbip-win2 client |
| `src/Lwc.App` | The tray application and its hand-drawn flyout |
| `tools/Lwc.Cli` | `lwc-cli`, the development host |
| `tests/Lwc.Core.Tests` | 102 tests |

`Lwc.Core` has no Windows dependencies, which is what lets the CTAP2 and SSH
layers be tested against a software signer with no device in the loop.

## What the tests actually check

Beyond the usual: the framing round-trips across frame sizes from 20 to 255
bytes; the USB descriptor set is asserted byte-for-byte against what real Ledger
firmware reports; and — the ones worth knowing about — a WebAuthn registration and
assertion are **verified with real ECDSA exactly as a relying party would**, and
an SSH signature is parsed back apart and verified as a server would. A credential
id is proven to be rejected when tampered with, when replayed to another site, and
under another authenticator's MAC key.

## Diagnostic tools

`lwc-cli` from `tools/Lwc.Cli/bin/Debug/net10.0-windows10.0.22621.0/`:

| Command | What it does |
|---|---|
| `usb-serve --no-attach` | Serves an emulated Nano X backed by an echo responder — **no Ledger needed**. The go/no-go check on usbip-win2. |
| `usb-serve --fido` | Same, plus a FIDO interface answering only `CTAPHID_INIT`. Proves Windows accepts a composite device. |
| `hid-check` | Opens the emulated device through the Windows HID stack and pushes a report through it. |
| `ble-probe` | Scans, pairs, connects, exchanges one APDU. Add `--apdu <hex>` to send your own. |
| `scan` / `scan-raw` | Samples advertisements; `scan-raw` shows every advertised service UUID. |
| `bridge` | The real thing. `--fido` adds the security key. |
| `fido-selftest` | A full registration and login against the device, **no browser**, verifying both signatures as a relying party would. This is the tool that separates "our crypto is wrong" from "the browser said no". |

The tray app also has a hidden `--screenshot <dir>` that renders the flyout in
every state to PNGs, which is how the UI was reviewed without a device.

## Things a contributor should know

* **APDU payloads are never logged**, only lengths. An APDU carries addresses and
  transaction data.
* `docs/open-questions.md` is the real engineering record: every question the
  implementation had to guess at, what to look for if the guess was wrong, and —
  for most of them now — what the hardware actually did. Read it before changing
  the USB/IP or framing layers.
* The device's quirks are documented there too, and they are not obvious: Ledger
  ORs a parity bit into the DER signature tag; `6E01` means the dashboard is
  answering; the device drops the BLE link after every signature.
