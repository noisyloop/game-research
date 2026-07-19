# 06 — Mods, tools, and open hardware

A large, mostly-open ecosystem exists to remap controllers, virtualize them, build
custom ones, and adapt them across platforms. This chapter surveys the legitimate
tooling — the stuff people use to make controllers work the way they want, for
accessibility, competition, preservation, and fun.

- [`01-steam-input.md`](01-steam-input.md) — Valve's remapping/virtualization layer,
  the most widely deployed of them all.
- [`02-remapping-tools.md`](02-remapping-tools.md) — The Windows/Linux remapper
  stack: ViGEmBus, HidHide, DS4Windows, x360ce, reWASD, JoyToKey, antimicrox.
- [`03-open-source-firmware.md`](03-open-source-firmware.md) — GP2040-CE, QMK/Vial,
  HOJA, the HID Remapper — firmware you flash onto controller hardware.
- [`04-diy-and-open-hardware.md`](04-diy-and-open-hardware.md) — Fightsticks,
  leverless controllers, SOCD cleaning, Brook boards, and cross-platform adapters.

## The canonical remapping stack

Most Windows remapping follows one pattern, worth internalizing before the details:

```
  physical pad ──▶ remapper (reads real device, applies bindings)
                        │
                        ▼
                  virtual Xbox pad  ◀── ViGEmBus (kernel virtual-gamepad bus)
                        │
                        ▼
                     the game  ──── sees only the virtual pad
                        ▲
                  HidHide hides the real device to avoid "double input"
```

Every tool in [`02-remapping-tools.md`](02-remapping-tools.md) is a variation on
this: read the real device through the [OS input stack](../04-os-integration/),
transform, and re-emit through a **virtual device** the game trusts. It works
precisely because of the "one device, many views" reality from
[ch.04](../04-os-integration/README.md).

## Scope and a note on fair play

Everything here is legitimate: accessibility remapping, cross-platform
compatibility, custom hardware, firmware for homebrew controllers. Some of these
same primitives (virtual devices, input translators) can be misused to gain unfair
advantage in online games — that tension, and how anti-cheat views it, is covered
factually in [ch.08 — Input integrity](../08-security/03-input-integrity-and-anticheat.md).
This chapter documents the tools and what they do; it does not endorse using them
to violate a game's terms of service.

> **Flag:** the "active" fork or maintenance status of community projects shifts
> over time. Repos named here are the established canonical ones as of writing;
> confirm current status on the live page before relying on it.
