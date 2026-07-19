# 04 — OS integration

Once a report reaches the host, the operating system parses it and presents the
device to applications — but *how* it presents it differs by platform and by API,
and those differences are the source of most real-world controller headaches
("works in one game, not another"). This chapter maps each platform's input stack.

- [`01-windows.md`](01-windows.md) — The layered Windows stack: HID class driver,
  Raw Input, DirectInput, XInput, Windows.Gaming.Input, and GameInput — and why one
  controller can appear as several devices.
- [`02-linux.md`](02-linux.md) — The kernel HID subsystem, per-device drivers,
  evdev/hidraw/joydev, udev, and uinput.
- [`03-macos.md`](03-macos.md) — The GameController framework over IOKit HID.
- [`04-sdl-and-mapping.md`](04-sdl-and-mapping.md) — SDL as the cross-platform
  abstraction and the `gamecontrollerdb` mapping database that makes "button 0 = A"
  true everywhere.

## The recurring theme: many views of one device

The HID descriptor says a control is "an X axis" or "Button 3" — it does *not* say
"the left stick" or "the A button." Every OS therefore has to *map* raw HID
elements to a semantic controller model, and different APIs do it differently (or
not at all). The result:

- On Windows, an Xbox pad shows up under **both** XInput and DirectInput, with
  different capabilities in each.
- On Linux, the same device exposes an **evdev** node (semantic-ish) and a
  **hidraw** node (raw), and userspace picks.
- Everywhere, **SDL's mapping database** exists precisely to paper over the fact
  that raw button/axis ordering is not standardized across hardware.

Understanding this "one device, many views" reality is the key to debugging why a
controller behaves differently across games and tools — including the
[remappers and virtual buses](../06-mods-and-tools/) that exploit exactly these
layers.
