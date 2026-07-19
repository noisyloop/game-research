# Open-source controller firmware

The remapping tools in [`02-remapping-tools.md`](02-remapping-tools.md) transform
input on the *host*. This document is about firmware that runs on the *controller* —
open-source projects you flash onto a microcontroller to make it a gamepad, remap it
at the source, or configure it from a browser. This is where
[ch.01's signal chain](../01-hardware/06-signal-chain.md) becomes something you can
build and modify.

## GP2040-CE (GP2040 Community Edition)

Open-source **gamepad firmware for RP2040** microcontrollers (Raspberry Pi Pico and
clones), aimed at arcade sticks, fightpads, and
[leverless/hitbox](04-diy-and-open-hardware.md) builds. It presents itself as a
**USB HID gamepad** and offers selectable console/input **modes** — XInput (Xbox),
Nintendo Switch, PS3, PS4/PS5 (subject to authentication constraints), plus
HID/DirectInput and keyboard — chosen by a boot button combo. Features:

- Very low input latency (tight polling and minimal processing).
- A **web-based configurator** served from the board over USB — you configure
  buttons, turbo, and settings in a browser.
- Per-button remapping, turbo, and configurable **SOCD cleaning** (see
  [DIY & open hardware](04-diy-and-open-hardware.md#socd-cleaning)).

GP2040-CE is the community successor to the original GP2040 and the default brain
for a huge share of DIY leverless controllers.

## QMK and Vial

- **QMK (Quantum Mechanical Keyboard)** is the dominant open-source keyboard/HID
  firmware. Though built for keyboards, it's frequently used for **macropads,
  arcade controllers, and custom input devices** because it offers layers, macros,
  and full HID descriptor control across many MCUs. If your custom controller is
  essentially "buttons as an HID device," QMK is a mature option.
- **Vial** is an open-source **real-time GUI configurator** layered on a QMK fork
  (`vial-qmk`) — a decentralized alternative to VIA that lets you remap keys/layers
  **live without reflashing**, with no central keyboard-definition registry. It
  pairs QMK's power with a friendly configuration experience.

## HOJA-LIB

An open-source **controller firmware library** (RP2040-focused, from Hand Held
Legend) used in projects like **ProGCC** (a GameCube-style controller PCB) and
various Switch-compatible controllers. It handles analog-stick calibration and
snapback handling, multiple console output modes, Bluetooth, and more — a good
reference if you're building a *console-compatible* controller rather than a plain
HID pad.

> **Flag:** the exact repo name/scope evolves; confirm on the Hand Held Legend org
> page.

## HID Remapper

An open-**hardware** USB dongle (RP2040-based, e.g. a Pico between device and host)
that **remaps HID inputs** — keyboard, mouse, *and* gamepad — with a **web-based
configurator built on [WebHID](../05-browser/02-webhid-webusb.md)**. It sits inline:
the host sees the remapped device. This is a concrete, real-world consumer of the
WebHID API — configuration happens entirely in a browser page with no installed
software — and a nice illustration of remapping done *in hardware* rather than on
the host.

## Why flash firmware instead of remapping on the host?

| | Host remapping (ch.06.02) | Controller firmware (this doc) |
|---|---|---|
| Where transform happens | On the PC | On the device |
| Works without host software? | No | **Yes** (portable across machines/consoles) |
| Console compatibility | Limited (needs the PC) | **Yes** (device speaks the console's protocol) |
| Latency | Adds a host hop | **Minimal** (at the source) |
| Requires hardware access | No | **Yes** (flash the MCU) |

Firmware-level remapping is portable (the controller behaves the same on any
machine or console), lower-latency, and console-compatible — at the cost of needing
to flash hardware. It's the right tool for DIY controllers, fightsticks, and
adapters.

## Connecting back to the hardware chapter

These projects are the practical embodiment of
[ch.01 — The signal chain](../01-hardware/06-signal-chain.md): they scan GPIO for
buttons, read ADC/Hall sensors for analog inputs, apply SOCD cleaning and dead
zones, and pack [HID reports](../02-signal-and-transport/01-usb-hid.md) — often
across multiple console
[protocol modes](../03-console-protocols/). Reading GP2040-CE's source is one of the
best ways to see the whole pipeline as real, buildable firmware.

## Sources

- GP2040-CE — https://github.com/OpenStickCommunity/GP2040-CE ·
  docs https://gp2040-ce.info/
- QMK — https://qmk.fm/ · https://github.com/qmk/qmk_firmware
- Vial — https://get.vial.today/ · https://github.com/vial-kb/vial-qmk
- HOJA-LIB — https://github.com/HandHeldLegend/HOJA-LIB-RP2040
- HID Remapper — https://github.com/jfedor2/hid-remapper
