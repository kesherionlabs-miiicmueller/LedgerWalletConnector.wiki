# Using wallets

Once the flyout reads **BRIDGING**, Windows has a Ledger on USB as far as any
application can tell. Open the wallet's app on the device — the Bitcoin app for
Ledger Wallet, the Monero app for Monero GUI — and use the software normally.

## Verified working

* **Ledger Wallet 4.15** (node-hid): device checks, and **installing an app onto
  the device** over Ledger's secure channel. That last one matters: it proves the
  bridge carries a genuine authenticated session, not just simple reads.
* **Monero GUI** (hidapi): found the device and exported a wallet view key.
* **A browser wallet over WebHID** (XPMarket in Chrome).

Across one session that included an app install: 576 exchanges, requests up to
243 bytes, responses up to 256 bytes spanning five reports, with zero framing
errors and zero dropped frames.

## Not yet verified

**Signing a transaction.** Everything tested so far reads from the device or
writes to its storage. The signing path is the same code as everything else, but
it has not been exercised, and until it has this page will say so.

## What to expect

* **The device screen is still the boundary.** Every transaction is confirmed on
  the Nano X, exactly as with a cable. Bluetooth is an untrusted transport by
  design, which is the same reason Ledger Live on a phone can do real work over it.
* **A sleeping device is normal.** The Ledger powers down when idle; the bridge
  takes the virtual USB device away and puts it back when the device wakes, so a
  wallet sees an unplug rather than a hang.
* **One wallet at a time.** Windows lets several applications hold the same HID
  device, and reports go to whichever reads first, so a second wallet will steal
  replies meant for the first. Real hardware behaves no better.

## Do not update firmware over the bridge

The desktop firmware flow expects the device to re-enumerate into bootloader mode
over USB. Here the Bluetooth link simply drops. **Use a cable for firmware
updates.**
