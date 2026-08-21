# How it works

```
┌──────────┐   BLE GATT    ┌────────────────────────────────────────┐
│  Nano X  │◄─────────────►│ LedgerWalletConnector (no driver)      │
└──────────┘               │  Bluetooth client                      │
                           │  APDU router  ·  CTAP2  ·  SSH agent   │
                           │  USB/IP device server                  │
                           └───────────────┬────────────────────────┘
                                           │ TCP, loopback only
                           ┌───────────────▼────────────────────────┐
                           │ usbip-win2 UDE driver (signed)         │
                           └───────────────┬────────────────────────┘
                                           ▼
                    Windows sees a Ledger with two HID interfaces
                    0xFFA0 → wallets      0xF1D0 → WebAuthn
                    plus an SSH agent on a named pipe
```

## The wallet path

Ledger uses two wire formats for the same APDUs, and they differ in almost
nothing:

| | USB HID | Bluetooth |
|---|---|---|
| Frame size | fixed 64 bytes, zero-padded | negotiated (153 on a Nano X), not padded |
| Frame 0 | `channel · 0x05 · seq · length · payload` | `0x05 · seq · length · payload` |
| Frame n | `channel · 0x05 · seq · payload` | `0x05 · seq · payload` |

Because they differ only by the channel prefix and the padding, one parameterised
codec handles both. The bridge never interprets an APDU — it re-frames and passes
the bytes through.

The USB side speaks **USB/IP** over loopback TCP to the signed usbip-win2 driver,
which materialises the device. Everything of ours is user space; the only kernel
component is a driver we did not write.

## The security-key path

Ledger's FIDO apps do not compile in the Bluetooth transport, so the authenticator
lives here:

* **CTAPHID** — channels, message assembly and fragmentation, and the
  `KEEPALIVE` frames a browser needs while a human reaches for the device.
* **CTAP2** — `getInfo`, `makeCredential`, `getAssertion`, with packed self
  attestation.
* **The device** — derives a P-256 key from a path and signs a 32-byte digest,
  through the SSH/PGP Agent app's `INS_SIGN_DIRECT_HASH`.

WebAuthn's ES256 is `ECDSA(SHA256(authData ‖ clientDataHash))`. The bridge
computes that digest and hands over the 32 bytes, which is exactly what the
device's direct-hash instruction takes.

## The SSH path

The same signer, a different protocol: the OpenSSH agent wire format on a named
pipe. `ecdsa-sha2-nistp256` signatures are `ECDSA(SHA256(challenge))`, so again
the PC hashes and the device signs.

## Design decisions worth knowing

**Both USB interfaces are always published.** They are not modes: the vendor
interface serves wallets and the FIDO interface serves WebAuthn, and what decides
which can answer at any moment is the application open on the device. The
exclusivity is the device's, not the bridge's.

**The bridge opens the app it needs.** A WebAuthn request arriving while the
device sits on the dashboard triggers an "open app" command — `E0 D8 00 00` with
the app name, preceded by `B0 A7 00 00` to leave the current app — which is the
mechanism Ledger Live uses.

**Listing a key never touches the device; signing always does.** The SSH public
key and the FIDO identity are cached, because the device asks for a confirmation
before exporting a public key. Requiring the device to *list* a key means a client
fails with "permission denied" before anyone gets the chance to wake it.

**The signature counter comes from the clock.** WebAuthn requires it to increase,
and relying parties remember the highest value they have seen. A counter in memory
resets on restart, and a constant zero fails against any site that saw more, so it
is derived from seconds since 2020: always rising, nothing stored.

**The virtual device mirrors the radio link.** A dropped Bluetooth link that loses
a request in flight takes the USB device away, turning a wallet's indefinite wait
into an ordinary disconnect it already knows how to handle.
