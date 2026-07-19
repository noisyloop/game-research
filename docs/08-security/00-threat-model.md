# Threat model

Before individual attacks, a map: what are the trust boundaries in the controller
pipeline, who might attack them, what they'd want, and what's actually at stake.
This frames the rest of [ch.08](README.md).

## The trust boundaries

Walking [the pipeline](../00-overview/00-the-input-pipeline.md), trust is
established or assumed at each transport crossing:

```
  device ──USB──▶ host        : host trusts the device's self-reported class/descriptor
  device ──2.4GHz──▶ dongle    : dongle trusts RF packets on its channel (often unauthenticated)
  device ──Bluetooth──▶ host   : host trusts the pairing/bond
  app ──WebHID/WebUSB──▶ device: blocked by consent + blocklists (a deliberate boundary)
  input ──▶ game/anti-cheat    : game assumes input reflects a human at a real device
```

Each arrow is a place where the receiver acts on data it can't fully authenticate.
The **root cause** running through all of them: **USB and HID have no built-in
device authentication.** Identity is self-reported and trusted.

## Attacker taxonomy

| Attacker | Position | Goal | Relevant boundary |
|----------|----------|------|-------------------|
| **Malicious USB device** | Physical port access | Inject keystrokes/commands, exfiltrate | [HID trust / BadUSB](01-hid-and-badusb.md) |
| **RF attacker** | Radio range of a dongle | Inject keystrokes into a victim PC | [Wireless / MouseJack](02-wireless-security.md) |
| **Malicious web page** | User visits a site | Fingerprint, or reach a device via WebHID/WebUSB | [Browser consent model](../05-browser/02-webhid-webusb.md) |
| **Cheater** | Own machine, online game | Gain unfair advantage via injected/translated input | [Input integrity](03-input-integrity-and-anticheat.md) |
| **Curious/​hostile researcher** | Owns the device | Understand or find flaws | [ch.07 ethics](../07-reverse-engineering/04-legal-and-ethics.md) |

Note these have very different threat profiles. A BadUSB device needs *physical
access*; an RF attacker needs *proximity*; a web fingerprinter needs only a *page
visit*; a cheater attacks *fair play*, not your machine's security. Conflating them
leads to bad defenses.

## What's actually at stake

- **System compromise** — a [HID-injection](01-hid-and-badusb.md) device or a
  [MouseJack-style](02-wireless-security.md) RF attack can type commands, which is a
  path to full compromise. This is the serious end.
- **Privacy / fingerprinting** — a connected controller adds device entropy (see
  below). Low severity individually, but real.
- **Fair play / economic** — [cheating](03-input-integrity-and-anticheat.md) harms
  games and their players/economies. Not a "security" issue in the CIA-triad sense,
  but the industry treats it as one.
- **Safety of the controller itself** — a malicious host or dongle could, in
  principle, push malicious firmware to a controller (relevant to
  [firmware security](../07-reverse-engineering/03-firmware-analysis.md)).

## The privacy / fingerprinting surface

A connected controller is a browser **fingerprinting vector**: the
[Gamepad API](../05-browser/01-gamepad-api.md) exposes the device `id` (often
including USB vendor/product IDs), button and axis counts, and the mapping — all of
which add entropy that helps identify a browser across sites. This is precisely why
the API is gated behind a **secure context**, a **user-gesture requirement** (no
silent enumeration), a **Permissions-Policy** directive, and background-tab
suppression. [WebHID/WebUSB](../05-browser/02-webhid-webusb.md) expose even more, so
they require explicit per-device consent and enforce **blocklists** (keyboards,
mice, FIDO keys) to prevent abuse. The web platform's controller story is a good
case study in *designing a trust boundary deliberately* rather than inheriting
USB/HID's implicit trust.

## Defensive posture, in one line per boundary

- **Physical USB:** treat unknown devices as untrusted; use device control/allowlisting.
- **Wireless dongles:** prefer Bluetooth or encrypted proprietary links over legacy
  unauthenticated 2.4 GHz; keep firmware updated.
- **Web:** the consent/blocklist model already does the work — keep browsers updated.
- **Input integrity:** you can't fully authenticate "human at a real controller"
  from input alone; anti-cheat leans on *behavioral* analysis, with real trade-offs.

Each is expanded in the following documents.

## Sources

- USB-IF HID class (the no-authentication design) — https://www.usb.org/hid
- Mozilla Hacks, *Securing the Gamepad API* (fingerprinting rationale) —
  https://hacks.mozilla.org/2020/07/securing-gamepad-api/
- WICG WebHID/WebUSB blocklists (deliberate boundary design) —
  https://github.com/WICG/webhid · https://github.com/WICG/webusb
