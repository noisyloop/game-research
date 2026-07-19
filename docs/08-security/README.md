# 08 — Security

Every transport in [the pipeline](../00-overview/00-the-input-pipeline.md) is a
place where a host *assumes* a device is what it claims to be. This chapter treats
those assumptions as a threat model: where the trust boundaries are, how they've
been abused (and studied), and how to defend them. It is written from a
**defensive, educational** stance — it explains attack surfaces to protect them and
names the legal/ethical lines, and it deliberately omits operational detail whose
only use is misuse.

- [`00-threat-model.md`](00-threat-model.md) — The trust boundaries, an attacker
  taxonomy, and the privacy/fingerprinting surface. **Start here.**
- [`01-hid-and-badusb.md`](01-hid-and-badusb.md) — Why HID is an implicit trust
  boundary, BadUSB, and defenses.
- [`02-wireless-security.md`](02-wireless-security.md) — The 2.4 GHz dongle problem
  (MouseJack and relatives) and Bluetooth's stronger-but-imperfect pairing.
- [`03-input-integrity-and-anticheat.md`](03-input-integrity-and-anticheat.md) —
  Virtual devices, input translators, and how anti-cheat reasons about input
  integrity (factual, high-level).

## The one principle to carry through the chapter

**A host trusts a device based on what the device says it is.** USB and HID have no
built-in authentication: a device that *claims* to be a keyboard is allowed to type;
a 2.4 GHz dongle trusts packets on its channel; Bluetooth trusts its pairing. Almost
every issue in this chapter is a consequence of that single fact — and almost every
defense is about *not* extending trust based solely on self-reported identity.

## Scope and intent (read this)

This chapter covers:

- **Defensive understanding** of controller-adjacent attack surfaces (HID trust,
  wireless injection) so you can mitigate them.
- **How the ecosystem works** — including the anti-cheat vs. input-translator
  dynamic — at an architectural level.

It deliberately does **not** provide: instructions for injecting input into systems
you don't own, cheating in online games, evading anti-cheat, or attacking wireless
devices in the wild. Where research is cited (e.g. MouseJack), it's the *published,
responsibly-disclosed* work, referenced for its defensive lessons. See
[ch.07 — Legal and ethics](../07-reverse-engineering/04-legal-and-ethics.md).
