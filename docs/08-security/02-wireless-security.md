# Wireless security: the 2.4 GHz dongle problem

Wireless input adds a trust boundary you can't see: the radio link. The headline
lesson of the last decade of research is that **legacy proprietary 2.4 GHz dongles
are the weakest tier**, and Bluetooth — done right — is meaningfully stronger. This
document covers the published research and the defensive takeaways.

## MouseJack and the nRF24 dongle class

The defining research is **MouseJack**, by Marc Newlin / Bastille Networks
(disclosed February 2016, presented at DEF CON 24):

- **What it is.** A class of vulnerabilities in non-Bluetooth **proprietary 2.4 GHz
  mice/keyboards** using **Nordic nRF24-family transceivers** (and similar). Many
  vendors left the **mouse-movement channel unencrypted and unauthenticated**, and
  the receiver dongles failed to enforce that a *keyboard* frame must come from a
  paired *keyboard*.
- **Impact.** An attacker with a cheap (~$15) nRF24 dongle could **inject spoofed
  keystrokes** into a victim's PC from long range — remote keystroke injection with
  no pairing. Because it types into the OS as a trusted
  [HID device](01-hid-and-badusb.md), it's a path to full compromise.
- **Scope.** Bastille reported many affected vendors (Logitech, Dell, HP, Lenovo,
  Microsoft, and others). It was tracked under **multiple per-vendor CVEs**, not one
  identifier (**CVE-2016-2494**, a Logitech-associated ID, is a verified example).

Related Bastille research: **KeySniffer** (2016 — plaintext transmission allowing
passive keystroke *eavesdropping* on certain non-Bluetooth keyboards) and
**KeyJack** (injection into some encrypted keyboards). Follow-on Logitech Unifying
work by Marcus Mengs (mame82) produced later CVEs (e.g. CVE-2019-13055, AES key
extraction).

> **Flag:** MouseJack spans many per-vendor CVEs — cite the authoritative list at
> `mousejack.com` / Bastille advisories / NVD rather than a hand-copied set. (Note:
> `CVE-2016-2496` is an unrelated Android CVE that search engines sometimes conflate
> in — exclude it.)

## Why this matters for controllers

Game controllers using **generic nRF24-class 2.4 GHz dongles** are in the same
family of radios as the MouseJack-affected mice and keyboards. The relevant concern
isn't "someone injects gamepad input" (low value) — it's that a **dongle that
accepts unauthenticated keyboard frames** on its channel is a keystroke-injection
surface *regardless of what it was sold to do*. The
[Xbox Wireless](../03-console-protocols/01-xbox.md) protocol is a separate,
purpose-built proprietary link (on MediaTek Wi-Fi silicon), not an nRF24 dongle, and
isn't the MouseJack class — but any cheap generic "2.4 GHz gaming dongle" deserves
scrutiny.

## The wireless security tiers

| Tier | Examples | Authentication | Encryption | Assessment |
|------|----------|----------------|------------|------------|
| **Legacy proprietary 2.4 GHz** | nRF24 dongles (MouseJack class) | Often none/weak | Often none | **Weakest** — injection/eavesdropping surface |
| **Purpose-built proprietary** | Xbox Wireless (MT76xx) | Vendor-specific | Vendor-specific | Better, but closed/unaudited |
| **Bluetooth (proper pairing)** | DualSense, Switch, BT gamepads | Pairing/bonding | Link-layer AES-CCM | **Stronger** — when bonded correctly |

## Bluetooth: stronger, not perfect

Bluetooth Classic HID and BLE HOGP add pairing and (optionally) link-layer AES-CCM
encryption, which raises the bar substantially over naked nRF24 dongles. But it's
not automatically safe:

- **"Just Works" pairing** provides encryption without authentication — no
  man-in-the-middle protection. Weak/legacy pairing modes are the practical soft
  spot.
- Broader Bluetooth research classes — e.g. **KNOB** (key-negotiation downgrade) and
  **BLESA** (spoofing on reconnection) — show implementation and protocol
  weaknesses that apply to input devices too.

So: Bluetooth with proper Secure Connections pairing is the strong option; Bluetooth
with "Just Works" or legacy pairing is weaker; unauthenticated proprietary 2.4 GHz is
the one to avoid for anything security-sensitive.

## Defensive takeaways

- **Prefer Bluetooth (with modern pairing) or a wired connection** over legacy
  unauthenticated 2.4 GHz dongles where keystroke-injection risk matters (shared
  workstations, sensitive environments).
- **Update dongle/receiver firmware** — several MouseJack-class issues were
  fixable in firmware, and many were never patched on cheap devices.
- **Treat the dongle as part of your attack surface**, not an inert accessory: it's
  a radio that accepts packets and speaks [HID](01-hid-and-badusb.md) to your OS.
- **For high-security settings**, disable unused wireless receivers and apply the
  same [device-control](01-hid-and-badusb.md#defenses) policies you'd use against
  BadUSB.

## Sources

- Bastille, *MouseJack* (overview, affected devices, advisories) —
  https://www.bastille.net/research/vulnerabilities/mousejack/ · https://www.mousejack.com/
- Marc Newlin, MouseJack whitepaper/slides, DEF CON 24 (2016) —
  https://media.defcon.org/ (DEF CON 24 presentations index).
- Bastille, *KeySniffer* — https://www.bastille.net/research/vulnerabilities/keysniffer/
- Marcus Mengs (mame82), *Logitech Unifying vulnerabilities* —
  https://github.com/mame82/UnifyingVulnsDisclosureRepo
- NVD, CVE-2016-2494 (Logitech, MouseJack-associated) —
  https://nvd.nist.gov/vuln/detail/CVE-2016-2494
