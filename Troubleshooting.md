# Troubleshooting

Every entry here is a failure that actually happened during development, with the
cause that turned out to be real rather than the one that looked likely.

Open the log first: flyout → **open log**, or
`%APPDATA%\LedgerWalletConnector\log.txt`.

## The link drops every 20 seconds while a wallet is working

**Check the battery.** A low battery weakens the transmitter, and the symptom is
not a battery warning — it is a link that survives idling for ten minutes and then
dies repeatedly under load, because traffic needs a margin that a weak signal does
not have. This was diagnosed as radio interference, driver trouble, and Windows
power management before the battery turned out to be the answer.

Also worth checking, in order:

* **Your phone.** Ledger Live on a phone grabs the device whenever it is
  connectable, and the two fight. Close it, or turn the phone's Bluetooth off.
* **Distance.** −83 dBm is workable but marginal; put the device near the PC.
* **Windows power management** on the Bluetooth adapter (see
  [Installation](Installation)).

Since the re-subscribe fix, a drop costs a 1–3 second self-healing blip rather
than a dead session — the device resets its GATT state on reconnect, so
notifications are re-armed before the link is reported as usable again.

## "Waiting for the device" and nothing happens

The Nano X must be **unlocked**, and on the dashboard or in the app the software
needs. A locked device answers nothing at all — not even an error.

Watch for `Waiting for the device (attempt N)` in the log: that is the bridge
retrying, not the bridge stuck.

## A wallet cannot see the device

* Is the **wallet's app** open on the Ledger? A wallet app answers the vendor
  interface; the dashboard does not.
* Is **another wallet** already running? One at a time — see
  [Using wallets](Using-wallets).

## WebAuthn: "the device declined" or nothing signs

The log names the cause. Common ones:

* **`6E01`** — the *dashboard* is answering, meaning no app is open. The bridge
  normally opens the SSH/PGP Agent app itself; this appears when it could not.
* **The device is locked** — nothing can fix that but you.
* **The security key is not armed** — the flyout says `waiting` instead of
  `armed`, which means the identity has not been established yet.

## SSH: "The agent has no identities"

Either the key has never been read from the device (tap the `ssh key` row in the
flyout once, with the device awake), or the app is not running.

## SSH: "Permission denied (publickey)" with git

Almost always **the wrong `ssh`**. Git for Windows ships an MSYS build that cannot
see a Windows named pipe. Point git at `C:/Windows/System32/OpenSSH/ssh.exe` —
see [SSH](SSH).

To confirm what happened, run with `-v` and look for:

```
debug1: get_agent_identities: ssh_get_authentication_socket: No such file or directory
```

That line means the client never reached the agent at all.

## SSH: "agent refused operation"

The agent was reached, offered the key, and could not sign — so the device is
asleep, locked, or unreachable. Wake it and retry; the log will say which.

## The tray app goes quiet and Connect does nothing

Fixed in 1.0, but if you ever see it: the teardown used to run `usbip.exe detach`
with no timeout, and a wedged detach held the lock a later connect needed. External
processes are now capped at 20 seconds and killed, and the log brackets teardown
with `Stopping the bridge` / `Bridge stopped`.

## Nothing appears in Device Manager at all

* Is **usbip-win2 0.9.7.7** installed? The app warns at startup if not.
* Is another copy of the bridge running? One instance at a time, by design — a
  second would fight the first for the radio and the port.

If the virtual device never appears even with the driver installed, there is one
field worth flipping: change `NoIsoPackets` in `src/Lwc.UsbIp/UsbIpProtocol.cs`
from `0` to `0xFFFFFFFF` and rebuild. The specification and the reference
implementation disagree on it; the current value is what real Linux servers send,
and it is a named constant for exactly this reason.
