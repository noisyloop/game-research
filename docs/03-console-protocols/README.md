# 03 — Console protocols

Three controller families dominate PC and console gaming, and each speaks a
different language on the wire even though all of them ultimately present
button/axis state. This chapter documents the *vendor semantics* that sit on top
of the [transport layer](../02-signal-and-transport/).

- [`01-xbox.md`](01-xbox.md) — XInput's fixed controller model, the GIP wire
  protocol, Xbox Wireless, and the Xbox Adaptive Controller.
- [`02-playstation.md`](02-playstation.md) — DualShock 4 and DualSense HID report
  formats, the USB-vs-Bluetooth divergence, the CRC-32, adaptive triggers, and
  haptics.
- [`03-nintendo-switch.md`](03-nintendo-switch.md) — Joy-Con / Pro Controller
  Bluetooth HID, the subcommand system, SPI-flash calibration, and HD Rumble.

## A crucial sourcing caveat

Microsoft, Sony, and Nintendo publish **almost nothing** at the wire-protocol
level. Official documentation covers only the *host-side APIs* (XInput,
GameInput) and marketing specs. Everything at the byte level in this chapter comes
from one of three vetted source types, and each claim is attributed accordingly:

1. **Vendor API references** — authoritative for host-side data models (e.g. the
   `XINPUT_GAMEPAD` struct).
2. **Production open-source drivers** — the Linux kernel (`hid-playstation.c`,
   `hid-nintendo`, `xpad`) and Chromium's gamepad code are effectively
   authoritative because they run on millions of machines; if they were wrong, the
   controllers wouldn't work.
3. **Canonical reverse-engineering projects** — dekuNukem's Nintendo work,
   nondebug's DualSense work, the `xow`/`xone` Xbox drivers.

Where a fact is community-derived and not vendor-confirmed (all polling-rate
numbers, adaptive-trigger parameter encodings, GIP packet framing), it is
**flagged inline**. Treat those as measured/reverse-engineered, not official.

## The one comparison table

| | Xbox One/Series | DualShock 4 / DualSense | Switch Joy-Con / Pro |
|---|---|---|---|
| Native wire protocol | **GIP** (proprietary, not HID) | **Standard HID** (+ vendor reports) | **Bluetooth HID + subcommands** |
| USB HID class? | No (needs `xpad`/`xone`) | Yes | N/A (BT-first; USB for charge/config) |
| Bluetooth | Xbox One S/Series only (separate BT-HID mode) | Yes (report format differs from USB) | Yes (primary link) |
| Proprietary radio | **Xbox Wireless** (MT76xx, 2.4 GHz) | No | No |
| Host API on Windows | XInput / GameInput | Generic HID / DirectInput (+ DS4Windows, Steam) | Generic HID (+ Steam, drivers) |
| Signature features | Impulse (trigger) rumble | Adaptive triggers, VCA haptics, touchpad | HD Rumble (LRA), IMU, SPI calibration |

The rest of the chapter unpacks each column.
