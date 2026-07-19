# Reverse-engineering methodology

This document is the overall playbook for figuring out how a controller you own
communicates — for writing a driver, building an adapter, or simply understanding
your hardware. It's tool-agnostic; the specific tools are in the following
documents. Read [the ethics document](04-legal-and-ethics.md) alongside this one.

## Step 0: know which protocol world you're in

Before anything, determine whether the controller is **standard HID** or a
**vendor/proprietary protocol**:

- Plug it in and see what enumerates: `lsusb -v` (Linux) or Device Manager /
  USBView (Windows). Look at the interface class — `0x03` is HID.
- **PlayStation and Nintendo** controllers are HID (with vendor-specific reports).
  **Xbox** controllers speak [GIP, not HID](../03-console-protocols/01-xbox.md), and
  bind to `xpad`/`xusb22.sys` — you can't decode them with a plain HID parser.

Getting this wrong wastes hours, so confirm it first.

## Step 1: observe enumeration

Record the device's identity and self-description — this is free and revealing:

- **Vendor/product IDs** (`idVendor`/`idProduct`) — identify the vendor and often
  the exact model.
- **Interfaces and endpoints** — is it composite (e.g. HID + audio, like a wired
  [DualSense](../03-console-protocols/02-playstation.md#the-usb-audio-quirk))? Which
  endpoints are interrupt IN/OUT?
- **The [HID report descriptor](../02-signal-and-transport/01-usb-hid.md)** — the
  device's own declaration of its report formats. Recovering and decoding this
  (see [HID descriptor analysis](02-hid-descriptor-analysis.md)) is often *most of
  the work*, because it tells you the structure before you've pressed a button.

## Step 2: capture the live report stream

With the device active, capture the actual reports it sends (see
[USB/Bluetooth sniffing](01-usb-bluetooth-sniffing.md)):

- On Linux, `usbhid-dump` or `hid-recorder` grab the descriptor *and* the live
  stream from `/dev/hidraw`; Wireshark + `usbmon` captures full USB traffic.
- On Windows, USBPcap feeds Wireshark.
- For a controller you physically own, **host-side Bluetooth capture** (`btmon`) is
  usually more productive than over-the-air sniffing.

## Step 3: correlate — the diff method

This is the core technique and it's low-tech: **press one input at a time and diff
the reports.**

1. Capture a baseline (nothing pressed).
2. Press exactly one button; capture. The bit(s) that changed *are* that button.
3. Move one stick axis slowly across its range; watch which byte(s) ramp — that's
   the axis, and how it's scaled (8-bit? 12-bit packed? endianness?).
4. Repeat for triggers, hats, touchpad, motion.
5. Cross-check against the descriptor's declared usages and ranges.

Build a **byte map** as you go — offset, meaning, encoding. This is precisely how
the [Chromium DS4 parser](../03-console-protocols/02-playstation.md) and dekuNukem's
[Switch notes](../03-console-protocols/03-nintendo-switch.md) were built.

Watch for [transport-dependent formats](../02-signal-and-transport/02-wireless.md):
a controller may send a different report over Bluetooth than USB, and may need a
feature-report handshake to switch into full mode. If reports look truncated,
you may be in a minimal/simple-HID mode that requires a
[subcommand](../03-console-protocols/03-nintendo-switch.md#the-subcommand-model) to
promote.

## Step 4 (optional): firmware analysis

Only if steps 1–3 don't answer your question (e.g. a crypto handshake, hidden
features, adaptive-trigger parameter semantics) do you go to
[firmware analysis](03-firmware-analysis.md) — identify the MCU, try to obtain a
firmware image, and disassemble it in Ghidra. This is the hardest step and is
frequently **blocked by read-out protection**, so treat it as a last resort.

## Validate against production drivers

Whatever you conclude, check it against the open-source implementations. The Linux
`hid-playstation`, `hid-nintendo`, and `xpad` drivers and Chromium's gamepad code
are **peer-reviewed, running specifications** — if your byte map disagrees with
them, you're probably wrong (or you found a firmware-revision difference worth
noting). See [ch.03's sourcing](../03-console-protocols/README.md#a-crucial-sourcing-caveat).

## A worked mini-example (the shape of it)

For a generic HID gamepad:

1. `lsusb -v` → HID interface, one interrupt IN endpoint, `bInterval 1` (1000 Hz).
2. `usbhid-dump` → 7-byte input reports; descriptor decodes to 4×10-bit axes +
   12 buttons + 4 pad bits (the [example descriptor](../02-signal-and-transport/01-usb-hid.md#a-worked-example-annotated-pseudo-descriptor)).
3. Press A → bit 0 of byte 5 flips → "A = button 1." Push left stick right → bytes
   0–1 ramp toward `0x03FF` → "LX, 10-bit little-endian, 0x1FF center."
4. Done — no firmware needed. Write the mapping, contribute it to
   [gamecontrollerdb](../04-os-integration/04-sdl-and-mapping.md) or a driver.

## Sources

- Linux kernel, *Introduction to HID* — https://docs.kernel.org/hid/hidintro.html
- The canonical RE projects as methodology references: dekuNukem
  (https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering), SensePost's
  DualSense walkthrough
  (https://sensepost.com/blog/2020/dualsense-reverse-engineering/), and the Linux
  `drivers/hid/` source (https://github.com/torvalds/linux/tree/master/drivers/hid).
