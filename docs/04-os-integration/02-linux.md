# The Linux input stack

Linux's input stack is more transparent than Windows' — the drivers are open source
and are, in effect, the best available protocol documentation for many controllers.
This document maps the kernel subsystem, the per-device drivers, the userspace
interfaces, and the virtual-device machinery that
[remappers](../06-mods-and-tools/) rely on.

## Kernel: the HID subsystem

```
  USB / Bluetooth
        │
  usbhid / hidp (transport)
        │
  ┌─────▼─────────────────────────────────────────────┐
  │ HID core (hid-core): parses report descriptors     │
  └─────┬─────────────────────────────────────────────┘
        │  binds a driver
  ┌─────▼──────┬───────────────┬──────────────┬────────┐
  │hid-generic │ hid-playstation│ hid-nintendo │ xpad   │  device drivers
  │(fallback)  │ hid-sony       │ hid-steam    │        │
  └─────┬──────┴───────────────┴──────────────┴────────┘
        │
  ┌─────▼───────────┬──────────────┬─────────────┐
  │ evdev           │ joydev       │ hidraw      │  userspace interfaces
  │ /dev/input/event│ /dev/input/js│ /dev/hidraw │
  └─────────────────┴──────────────┴─────────────┘
```

**HID core** parses [report descriptors](../02-signal-and-transport/01-usb-hid.md);
the transport is `usbhid` (USB) or `hidp` (Bluetooth). **`hid-generic`** is the
fallback that binds any HID device lacking a specialized driver.

## Per-device drivers

| Driver | Devices | Notes |
|--------|---------|-------|
| **`hid-generic`** | Any generic HID pad | Fallback |
| **`hid-sony`** | DualShock 3/SIXAXIS, DS4 (older path) | `CONFIG_HID_SONY` |
| **`hid-playstation`** | **DualSense (PS5)**, DualShock 4 | Sony's *official* driver; `CONFIG_HID_PLAYSTATION` |
| **`hid-nintendo`** | Joy-Con, Switch Pro, NSO pads | Mainline since Linux **5.16** |
| **`xpad`** | Xbox / 360 / One pads, 360 wireless receiver | Xbox pads aren't HID-compliant; this is an `input` driver, not HID |
| **`hid-steam`** | Steam Controller, Steam Deck controls | Mainline since Linux **4.18** |

`hid-playstation` is a good study: it exposes a DualSense as a **composite device
with three evdev nodes** (gamepad, touchpad, motion sensors), drives the
player-indicator LEDs via `leds-class` and the RGB lightbar via
`leds-class-multicolor`, and supports battery, rumble/force feedback, touchpad, and
IMU. Notably, the **adaptive triggers and voice-coil haptics historically are *not*
exposed through the standard evdev/force-feedback interface** — those need richer
data than the evdev FF model, so applications drive them over **hidraw** instead.

> **Flag:** a newer kernel may add partial adaptive-trigger support; check the
> `hid-playstation.c` commit log for your target kernel.

## Userspace interfaces

- **evdev** — the generic, preferred event interface at **`/dev/input/event0…N`**.
  Delivers hardware-independent `struct input_event` records: `EV_KEY` (button codes
  like `BTN_SOUTH`/`BTN_A`, `BTN_TRIGGER`), `EV_ABS` (axes like `ABS_X`, `ABS_RZ`,
  `ABS_HAT0X`), etc. Codes live in `<linux/input-event-codes.h>`.
- **joydev (legacy)** — the old joystick API at **`/dev/input/js0…js31`**
  (`struct js_event`, `JSIOCGAXES`). Still used by some older software; modern
  stacks prefer evdev.
- **hidraw** — raw, unparsed HID access at **`/dev/hidraw0…N`**. Reports pass
  through untouched by the HID parser, which is how userspace tools (and Steam/SDL)
  implement features the kernel doesn't model — e.g. DualSense adaptive triggers.
  It's also the interface you'll use for
  [reverse engineering](../07-reverse-engineering/02-hid-descriptor-analysis.md).

## udev: naming, permissions, tagging

**udev** rules handle device naming, permissions, and tagging. The `input_id`
builtin sets `ID_INPUT_JOYSTICK` so desktops and SDL recognize a gamepad; Steam and
libraries ship rules (e.g. `*-steam-input.rules`, the classic
`51-these-are-not-joysticks.rules`) to grant hidraw access and correct tagging.
Stable symlinks like `/dev/input/by-id/...` come from udev. If a controller works
as root but not as your user, it's almost always a udev permissions rule you're
missing.

## uinput: creating virtual devices

**uinput** lets userspace *create virtual input devices* via **`/dev/uinput`**
(`UI_DEV_CREATE`, `UI_SET_EVBIT`, …). This is the Linux equivalent of Windows'
[ViGEmBus](../06-mods-and-tools/02-remapping-tools.md): it's how **Steam Input**,
gamepad remappers ([antimicrox](../06-mods-and-tools/02-remapping-tools.md)), and
SDL's virtual controllers synthesize a standardized pad from an arbitrary device.

## Steam Input on Linux

Steam Input sits above the kernel: it opens controllers (often via **hidraw**),
applies its own remapping, and presents a synthetic Xbox-style pad (through uinput
or its API) so games see a consistent controller. It bundles the udev rules needed
to get device access. See [ch.06 — Steam Input](../06-mods-and-tools/01-steam-input.md).

## Why the open drivers are a documentation goldmine

Because the kernel is GPL and heavily reviewed, `hid-playstation`, `hid-nintendo`,
and `xpad` are effectively **authoritative, peer-reviewed specifications** of how
each controller talks — they're cited throughout
[ch.03](../03-console-protocols/) for exactly this reason. If you want ground truth
on a controller's protocol and no vendor doc exists, read the driver.

## Sources

- Kernel docs, *Input subsystem* / *Input event codes* / *uinput* / *hidraw* —
  https://docs.kernel.org/input/input.html ·
  https://docs.kernel.org/input/event-codes.html ·
  https://docs.kernel.org/input/uinput.html ·
  https://www.kernel.org/doc/html/latest/hid/hidraw.html
- `drivers/hid/hid-playstation.c` (official DualSense/DS4 driver) —
  https://github.com/torvalds/linux/blob/master/drivers/hid/hid-playstation.c
- `CONFIG_HID_NINTENDO` (Joy-Con/Pro, since 5.16) —
  https://cateee.net/lkddb/web-lkddb/HID_NINTENDO.html
- Arch Wiki, *Gamepad* — practical overview of xpad, hid-steam, hid-nintendo, udev,
  node paths — https://wiki.archlinux.org/title/Gamepad
