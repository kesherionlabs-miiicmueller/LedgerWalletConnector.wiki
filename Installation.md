# Installation

## What you need

* **Windows 11**, or Windows 10 x64 1903 or later
* A **Bluetooth LE adapter** (any recent laptop has one)
* A **Ledger Nano X** — the Stax and Flex profiles exist in the code but are
  untested
* **[usbip-win2 0.9.7.7](https://github.com/vadimgrn/usbip-win2/releases/tag/v0.9.7.7)**

## Why usbip-win2 is pinned to 0.9.7.7

Not caution for its own sake:

* **0.9.7.8 shipped with a memory-corruption bug** its own author warns can
  bluescreen.
* **0.9.7.7 carries a fix for full-speed configuration descriptors** that this
  device relies on.

Installing it needs administrator rights and briefly resets the USB hubs — plug
nothing important in at that moment. Nothing else here needs elevation:
*attaching* the virtual device does not, only installing the driver does.

## Installing the bridge

**[Download LedgerWalletConnector-1.0.0-setup.exe](https://github.com/kesherionlabs-miiicmueller/LedgerWalletConnector/releases/latest/download/LedgerWalletConnector-1.0.0-setup.exe)**
(40 MB) — or pick it from
[Releases](https://github.com/kesherionlabs-miiicmueller/LedgerWalletConnector/releases).

Run it. It installs **per-user, without administrator rights**, into
`%LOCALAPPDATA%\Programs\Ledger Wallet Connector`, and offers to start with
Windows. If usbip-win2 is missing it says so and points at the right release.

The installer is unsigned, so SmartScreen will warn about it: **More info** →
**Run anyway**. To build from source instead, see **[Development](Development)**.

## First run

1. **Turn Bluetooth on** in Windows Settings. With the radio off the app reports
   "Bluetooth is turned off or no adapter is available" rather than simply finding
   nothing.
2. **Unlock the Nano X** and leave it on the dashboard.
3. Click the tray icon — a small green lightning bolt — and choose
   **`> choose a different device_`**.
4. Pick your Nano X from the scan, then **compare the pairing code** shown on
   screen with the one on the device and confirm on both.
5. The bolt turns green and the flyout reads **BRIDGING**. Windows now has a
   "Nano X" HID device.

From then on it reconnects by itself: pick the device once, and the app finds it
whenever it is awake.

## Two device settings worth changing

* **Raise the auto-lock timeout** (device: Settings → Security). A locked Ledger
  cannot answer anything, and the default timeout is short enough to interrupt a
  login you are in the middle of.
* **Keep the battery charged.** A low battery weakens the transmitter, and the
  symptom is not "low battery" — it is a link that drops every 20 seconds under
  load. This cost us an afternoon; see [Troubleshooting](Troubleshooting).

## A Windows setting worth checking

If the radio link is unreliable, make sure Windows is not allowed to power down
the Bluetooth adapter: Device Manager → your Bluetooth adapter → Power
Management. Leaving that enabled shows up as the link dropping every minute or so.
