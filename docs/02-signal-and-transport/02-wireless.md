# Wireless: Bluetooth, BLE, and proprietary 2.4 GHz

Cutting the cord changes the physical layer and adds pairing, integrity, and power
management — but the *payload* is usually still a HID-shaped report. This document
covers the three wireless families controllers use and what each changes relative
to [wired USB HID](01-usb-hid.md).

## The three families at a glance

| Family | Examples | Pairing | Integrity | Latency tier | Notes |
|--------|----------|---------|-----------|--------------|-------|
| **Bluetooth Classic HID (BR/EDR)** | DualShock 4, DualSense, Switch Joy-Con/Pro, Xbox One S/Series (BT mode) | Standard BT pairing | Link-layer + app CRC (Sony) | Medium | Reuses the USB HID descriptor model over the HID Profile (HIDP) |
| **Bluetooth Low Energy (BLE) HID** | Many mobile/casual gamepads, some newer devices | BLE pairing/bonding | Link-layer AES-CCM (if bonded) | Medium | HID over GATT Profile (HOGP) |
| **Proprietary 2.4 GHz** | Xbox Wireless, Xbox 360 wireless, most "gaming" dongles (Nordic nRF24-class radios) | Vendor-specific | Vendor-specific | Low (can rival wired) | Not Bluetooth; a USB dongle re-presents the device |

## Bluetooth Classic HID (BR/EDR)

Classic Bluetooth carries HID via the **HID Profile (HIDP)** over the L2CAP
layer. The device still advertises a **HID report descriptor** — the very same
model from [USB HID](01-usb-hid.md) — so the host parses reports identically. Two
important wrinkles show up in real controllers:

- **The report format can differ from USB.** Sony's controllers are the canonical
  example: a DualShock 4 sends a compact report over USB (ID `0x01`, 64 bytes) but,
  over Bluetooth, first emits a minimal 10-byte report and only switches to the
  full report (ID `0x11`, with the payload shifted by two bytes and terminated by a
  4-byte CRC-32) after the host reads a calibration feature report. The DualSense
  behaves analogously (full BT report ID `0x31`). See
  [ch.03 — PlayStation](../03-console-protocols/02-playstation.md) for the exact
  layouts. The lesson: *same descriptor model, transport-specific packing*.
- **App-layer integrity.** Because a wireless link can drop or corrupt frames,
  Sony appends an **IEEE 802.3 CRC-32** to Bluetooth reports (seeded per direction
  with a transaction-type byte: `0xA1` input, `0xA2` output, `0xA3` feature). USB
  reports omit the CRC because the USB link already guarantees delivery — a clean
  illustration of *why* the two transports diverge.

## Bluetooth Low Energy (BLE) and HOGP

BLE carries HID via the **HID over GATT Profile (HOGP)**: the report map (the HID
report descriptor) and the reports are exposed as **GATT characteristics**. BLE
trades throughput for power, so it suits low-rate input peripherals and
battery-sensitive designs. Security depends on the pairing method — a properly
bonded connection uses link-layer AES-CCM encryption, but "Just Works" pairing
provides no authentication, which is the relevant weak spot discussed in
[ch.08 — Wireless security](../08-security/02-wireless-security.md).

## Proprietary 2.4 GHz radios

The lowest-latency wireless controllers avoid Bluetooth entirely and use a
vendor's own protocol in the 2.4 GHz ISM band, paired with a USB dongle:

- **Xbox Wireless** is a proprietary protocol — *not Bluetooth* — implemented, in
  the PC dongle, on a **MediaTek MT76xx Wi-Fi-derived chip**. Everything publicly
  known about it comes from reverse engineering (the Linux `xow`/`xone` drivers,
  captured with Wireshark). It carries GIP packets (see
  [ch.03 — Xbox](../03-console-protocols/01-xbox.md)) over the air and the dongle
  presents the controller to Windows as if wired.
- **Xbox 360 wireless** used an *earlier, entirely different* proprietary 2.4 GHz
  protocol requiring Microsoft's Wireless Gaming Receiver on PC; reverse-engineered
  for the Linux `xpad` driver.
- **Generic "gaming" dongles** (mice, keyboards, and many third-party pads)
  commonly use **Nordic Semiconductor nRF24-class transceivers** running a
  vendor-proprietary link. This tier is fast and cheap — and, historically, the
  least secure: see **MouseJack** in
  [ch.08 — Wireless security](../08-security/02-wireless-security.md).

Why proprietary radios can beat Bluetooth on latency: they skip Bluetooth's
general-purpose connection management and adaptive frequency-hopping overhead,
tune the protocol narrowly for small fixed-size input payloads, and control both
endpoints (controller and dongle), so they can run tight, predictable timing.

## What stays the same, what changes

**Stays the same:** the HID descriptor/report *model*. Up at the OS, a wireless
DualSense and a wired one both surface as the "same" gamepad (modulo the
transport-specific report format that platform drivers handle).

**Changes:**
- **Latency and jitter** (see [next doc](03-latency-and-polling.md)) — wireless
  adds air-time and retransmission variability.
- **Integrity** — CRCs appear because the link can corrupt data.
- **Pairing and identity** — a new trust step, and a new attack surface.
- **Power** — the device sleeps, negotiates connection intervals, and reports
  battery, all of which can affect responsiveness.

## Sources

- USB-IF HID class + Bluetooth SIG **HID Profile (HIDP)** and **HID over GATT
  Profile (HOGP)** specifications — the reuse of the HID report model over
  Bluetooth. https://www.bluetooth.com/specifications/specs/
- Linux `drivers/hid/hid-playstation.c` — authoritative for the DS4/DualSense
  Bluetooth report formats and CRC-32 seeds.
  https://github.com/torvalds/linux/blob/master/drivers/hid/hid-playstation.c
- `medusalix/xow` and `medusalix/xone` — reverse-engineered Xbox Wireless / GIP,
  documenting the MT76xx radio and the proprietary (non-Bluetooth) link.
  https://github.com/medusalix/xow · https://github.com/medusalix/xone
- Bastille, *MouseJack* — the security profile of nRF24-class dongles.
  https://www.bastille.net/research/vulnerabilities/mousejack/
