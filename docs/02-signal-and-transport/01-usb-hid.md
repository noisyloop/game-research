# USB HID: the lingua franca of input

The **Human Interface Device (HID)** class is the reason you can plug almost any
keyboard, mouse, or gamepad into almost any computer and have it *just work* with
no vendor driver. Understanding HID is the single highest-leverage thing in this
whole repository: it is the model that Bluetooth reuses, that proprietary dongles
re-present, and that every OS input stack ultimately parses.

## The core idea: the device describes itself

Most USB device classes rely on the host having a matching driver. HID inverts
this. At connection time the device hands the host a **report descriptor** — a
compact, standardized bytecode — that fully specifies the format of every data
packet the device will ever send or receive. The host's generic HID parser reads
that descriptor and thereby knows, without any device-specific code, that "bits 0
through 9 of report ID 1 are an absolute X axis ranging 0–1023." This
self-description is why HID needs *no driver*.

The specification is the USB-IF **Device Class Definition for HID 1.11** (2001),
plus the **HID Usage Tables** (currently v1.x) that enumerate the standardized
*meanings* of controls. Both are the primary sources for everything below.

## Enumeration: what happens when you plug in

1. **Bus reset & addressing.** The host resets the port, assigns an address, and
   reads the **device descriptor** (vendor ID `idVendor`, product ID `idProduct`,
   device class, etc.).
2. **Configuration & interface descriptors.** The host reads the configuration,
   which lists **interfaces**. A HID interface has `bInterfaceClass = 0x03` (HID).
   A composite device (say, a controller that also exposes an audio interface, like
   many PlayStation pads) has several interfaces.
3. **HID descriptor.** Each HID interface has a HID descriptor naming the length of
   its report descriptor.
4. **Report descriptor.** The host issues a `GET_DESCRIPTOR(Report)` control
   request and receives the bytecode that defines all reports. **This is the
   crucial step** — everything the OS knows about the device's data format comes
   from here.
5. **Endpoints.** The interface's endpoint descriptors tell the host which
   endpoints carry input/output and, for interrupt endpoints, the polling interval
   (`bInterval`).

After enumeration the device is ready and the host begins polling.

## Endpoints and transfer types

USB defines four transfer types; controllers use two of them:

- **Control transfers** (endpoint 0): used during enumeration and for occasional
  commands (e.g. `GET_REPORT` / `SET_REPORT` feature requests). Guaranteed
  delivery, but not for streaming.
- **Interrupt transfers**: the workhorse for input. The device does *not*
  spontaneously send data; instead the **host polls** the device's **interrupt IN
  endpoint** every `bInterval` (micro)frames. If new data is ready the device
  returns a report; otherwise it NAKs. This host-polled model is why "polling
  rate" is a controller spec at all — the device can't push faster than the host
  asks. Output reports (rumble) travel on an interrupt OUT endpoint or via a
  `SET_REPORT` control request.

`bInterval` semantics differ by speed:

| Speed | `bInterval` units | Example: 1 ms polling |
|-------|-------------------|-----------------------|
| Low/Full speed (USB 1.x, 12 Mbps) | frames = 1 ms | `bInterval = 1` |
| High speed (USB 2.0, 480 Mbps) | microframes = 125 µs, value is `2^(bInterval-1)` | `bInterval = 4` → 8×125 µs = 1 ms |

Most gamepads are full-speed devices; a `bInterval` of 1 gives the familiar
1000 Hz. Many ship with `bInterval = 4` (250 Hz) or `8` (125 Hz) by default. See
[latency](03-latency-and-polling.md) for what that actually buys you.

## Report types

HID defines three report types, all described by the same descriptor:

- **Input reports** — device → host. Button/axis state. The stream you care about.
- **Output reports** — host → device. Rumble motor levels, LED colors, adaptive
  trigger settings, player-indicator lights.
- **Feature reports** — bidirectional configuration/state read or written out of
  band (via `GET_REPORT`/`SET_REPORT`), e.g. calibration blobs.

A device may define multiple reports distinguished by a leading **Report ID** byte.
If any report has an ID, *all* reports on that interface are prefixed with their ID.

## Anatomy of a report descriptor

The report descriptor is a flat list of **items**, each a small tag + value. The
important item types:

- **Usage Page** and **Usage** — the *meaning* of the following field(s). Drawn
  from the HID Usage Tables. Key ones for controllers:
  - Generic Desktop page = `0x01`. Within it: **Joystick = 0x04**, **Game Pad =
    0x05**, and axis usages **X = 0x30, Y = 0x31, Z = 0x32, Rx = 0x33, Ry = 0x34,
    Rz = 0x35, Slider = 0x36, Hat switch = 0x39**.
  - Button page = `0x09`, with buttons numbered 1, 2, 3, …
- **Logical Minimum / Maximum** — the numeric range of the raw value (e.g. 0 to
  1023 for a 10-bit axis).
- **Physical Minimum / Maximum** and **Unit** — optional real-world scaling.
- **Report Size** — bits per field. **Report Count** — number of fields.
- **Input / Output / Feature** — emit an actual data field with attributes
  (`Data`/`Constant`, `Variable`/`Array`, `Absolute`/`Relative`, etc.). `Constant`
  items are padding.
- **Collection / End Collection** — grouping (an *Application* collection tagged
  "Game Pad" is what marks the device as a gamepad to the OS).

### A worked example (annotated pseudo-descriptor)

A minimal gamepad reporting two 10-bit sticks (X, Y, Rx, Ry) and 12 buttons:

```
Usage Page (Generic Desktop)      ; 0x01
Usage (Game Pad)                  ; 0x05  → OS sees a gamepad
Collection (Application)
    Usage Page (Generic Desktop)
    Usage (X)                     ; 0x30
    Usage (Y)                     ; 0x31
    Usage (Rx)                    ; 0x33
    Usage (Ry)                    ; 0x34
    Logical Minimum (0)
    Logical Maximum (1023)        ; 10-bit range
    Report Size (10)              ; 10 bits per axis
    Report Count (4)              ; four axes
    Input (Data, Variable, Absolute)

    Usage Page (Button)           ; 0x09
    Usage Minimum (Button 1)
    Usage Maximum (Button 12)
    Logical Minimum (0)
    Logical Maximum (1)
    Report Size (1)
    Report Count (12)
    Input (Data, Variable, Absolute)

    Report Size (1)               ; padding to a byte boundary
    Report Count (4)
    Input (Constant)              ; 4 bits of pad
Collection (End)
```

That descriptor tells the host to read each input report as: 40 bits of axes
(4×10), 12 button bits, 4 padding bits = 56 bits = 7 bytes. Every future report is
parsed against this template. Real controllers add hat switches, more axes
(triggers, gyro), vendor-defined usage pages for proprietary data, and separate
output reports for rumble.

> **Reverse-engineering tie-in.** Reading a device's actual report descriptor is
> the first move when reversing a controller: `usbhid-dump` / `hid-recorder` on
> Linux, or a capture in Wireshark, gives you the raw bytes, and parsers like the
> Frank Zhao / eleccelerator online HID descriptor tool decode them into the
> annotated form above. See
> [ch.07 — HID descriptor analysis](../07-reverse-engineering/02-hid-descriptor-analysis.md).

## Vendor-defined usages: the escape hatch

Standardized usages can't express everything a modern controller does (adaptive
triggers, HD haptics waveforms, touchpad coordinates in a particular packing,
motion data at high rate). Vendors declare **vendor-defined usage pages**
(`0xFF00`–`0xFFFF`) and stuff proprietary data there. The OS's generic parser sees
opaque bytes; only vendor-aware software (a platform driver, SDL's per-device code,
Steam Input) interprets them. This is why a DualSense works as a "generic gamepad"
everywhere but only exposes adaptive triggers to software that knows its private
format — a recurring theme in [ch.03](../03-console-protocols/) and
[ch.04](../04-os-integration/).

## Why this matters up the stack

- The OS builds its entire model of the device from the descriptor, then presents
  it through Raw Input / evdev / IOKit / the Gamepad API.
- The "Standard Gamepad" mapping in browsers, and SDL's `gamecontrollerdb`, exist
  precisely because *descriptors don't standardize button ordering* — usage `X`
  means "an X axis," not "the left stick," and Button 1 isn't guaranteed to be "A."
  Mapping databases paper over that. See [ch.04](../04-os-integration/04-sdl-and-mapping.md)
  and [ch.05](../05-browser/01-gamepad-api.md).

## Sources

- USB-IF, *Device Class Definition for Human Interface Devices (HID) 1.11* —
  https://www.usb.org/sites/default/files/hid1_11.pdf (the primary spec: report
  descriptors, report/transfer model).
- USB-IF, *HID Usage Tables* — https://www.usb.org/hid (usage pages and usages;
  Generic Desktop `0x01`, Game Pad `0x05`, axis usages, Button page `0x09`).
- USB-IF, *Universal Serial Bus Specification 2.0* — transfer types, endpoints,
  `bInterval` semantics.
- Microsoft Learn, *Introduction to HID Concepts* —
  https://learn.microsoft.com/windows-hardware/drivers/hid/introduction-to-hid-concepts
  (host-side view of collections, usages, reports).
- Frank Zhao, *USB Descriptor and Request Parser* (eleccelerator) —
  https://eleccelerator.com/usbdescreqparser/ (decodes raw report-descriptor
  bytes; useful cross-check).
