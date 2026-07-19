# HID descriptor analysis

The [HID report descriptor](../02-signal-and-transport/01-usb-hid.md) is the single
most valuable artifact when reverse-engineering a controller: it's the device's own
declaration of every report's structure, handed to you for free at enumeration.
Recovering and decoding it, then correlating it with the live stream, is usually
*most* of a controller RE effort. This document is the focused how-to.

## Recovering the descriptor

- **Linux:** `usbhid-dump` prints the report descriptor bytes directly; `hid-recorder`
  (from `hid-tools`) captures the descriptor plus a live report stream in a readable
  format. `evtest` shows the decoded evdev view.
- **Windows:** capture enumeration in Wireshark via USBPcap and extract the
  `GET_DESCRIPTOR(Report)` response, or use a HID descriptor tool.
- **Any:** for Bluetooth HID, the report map is exposed as a GATT characteristic
  (BLE/HOGP) or in the SDP record (Classic) — `btmon` captures it.

## Decoding the bytecode

The descriptor is a flat list of [items](../02-signal-and-transport/01-usb-hid.md#anatomy-of-a-report-descriptor)
(tag + value). Decode it with an online parser (eleccelerator's is the common one)
or `hid-decode`. What you're extracting:

- **Usages** — the *meaning* of each field (Generic Desktop page `0x01`: X `0x30`,
  Y `0x31`, Rx `0x33`, hat `0x39`; Button page `0x09`). This tells you which fields
  are axes, buttons, hats, or [vendor-defined](../02-signal-and-transport/01-usb-hid.md#vendor-defined-usages-the-escape-hatch)
  opaque blobs.
- **Logical Min/Max** — the numeric range → bit width and whether values are signed.
- **Report Size × Report Count** — the exact bit layout of each report.
- **Report IDs** — if present, every report is prefixed with its ID (this is how you
  tell the DS4's `0x01` USB report from its `0x11` Bluetooth report).

The output is a bit-accurate template for every report, *before you press anything*.

## Correlating with the live stream

The descriptor tells you the *structure*; correlation tells you the *semantics*
(which button is "A," which axis is the left stick). Use the
[diff method](00-methodology.md#step-3-correlate--the-diff-method): press one input,
see which declared field changes, label it. For packed non-byte-aligned fields
(e.g. the Switch's [12-bit sticks](../03-console-protocols/03-nintendo-switch.md)),
the descriptor's Report Size tells you where the bit boundaries are so you can
unpack correctly.

## The vendor-data problem

Standardized usages can't express adaptive triggers, HD-rumble waveforms, touchpad
packings, or high-rate motion, so vendors stuff those into
[vendor-defined usage pages](../02-signal-and-transport/01-usb-hid.md#vendor-defined-usages-the-escape-hatch)
(`0xFF00`–`0xFFFF`). The descriptor will show these as opaque vendor fields — you
know *where* they are and *how big*, but not what they mean. Decoding them requires
the [diff method](00-methodology.md) plus cross-referencing the
[production drivers](../04-os-integration/02-linux.md#why-the-open-drivers-are-a-documentation-goldmine)
(`hid-playstation.c`, `nondebug/dualsense`) that already worked them out. This is
exactly why [ch.03](../03-console-protocols/) flags adaptive-trigger encodings as
community-derived.

## Descriptors can lie (or mislead)

A caveat worth knowing: some controllers ship **inaccurate or minimal descriptors**
— declaring a generic layout while the real data uses vendor reports, or advertising
capabilities they don't fully implement. Always validate the descriptor against the
observed stream; where they disagree, the stream wins, and the discrepancy itself is
a clue (often the device needs a
[subcommand/handshake](../03-console-protocols/03-nintendo-switch.md#the-subcommand-model)
to enter its real mode).

## Contributing your results

Once you have a byte map, the community-useful outputs are:

- A **[gamecontrollerdb](../04-os-integration/04-sdl-and-mapping.md) mapping line**
  (for a standard-ish pad) — run SDL's `testcontroller` to generate it.
- A **kernel/hid driver** or a patch to one (for a device needing custom handling).
- **Documentation** in the style of dekuNukem's notes — often the highest-leverage
  contribution, since every downstream driver reads it.

## Sources

- Linux kernel, *Introduction to HID* — https://docs.kernel.org/hid/hidintro.html
- USB-IF HID Usage Tables — https://www.usb.org/hid
- eleccelerator USB/HID descriptor parser — https://eleccelerator.com/usbdescreqparser/
- `hid-tools` (`hid-decode`, `hid-recorder`) —
  https://gitlab.freedesktop.org/libevdev/hid-tools
- Reference implementations to validate against: `drivers/hid/hid-playstation.c`,
  `hid-nintendo.c` — https://github.com/torvalds/linux/tree/master/drivers/hid
