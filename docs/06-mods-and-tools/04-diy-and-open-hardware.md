# DIY and open hardware: fightsticks, leverless, boards, and adapters

The physical-build side of the ecosystem: arcade sticks, the leverless scene,
cross-console boards, and the adapters that let a controller from one platform work
on another. This is where the [hardware](../01-hardware/),
[protocol](../03-console-protocols/), and [firmware](03-open-source-firmware.md)
chapters meet a soldering iron.

## Fightsticks and the leverless ("hitbox") scene

A **fightstick** is an arcade-style controller: a lever joystick plus large arcade
[pushbuttons](../01-hardware/02-buttons-and-switches.md) (Sanwa/Seimitsu). A
**leverless** controller replaces the joystick with **four directional buttons** —
the format popularized by the **Hit Box** (and "hitbox" is now a genericized term
for the category).

Leverless raises a specific technical problem: because directions are *buttons*, a
player can physically press **Left and Right simultaneously**, which a real lever
can't do and which many games and tournament rulesets disallow.

### SOCD cleaning

**SOCD** stands for **Simultaneous Opposite Cardinal Directions**. A **SOCD
cleaner** — implemented in firmware ([GP2040-CE](03-open-source-firmware.md) and most
fightstick PCBs have configurable modes) — resolves illegal dual inputs:

| Input | Common resolutions |
|-------|-------------------|
| Left + Right | → **Neutral** (most common), or last-input-wins |
| Up + Down | → **Up** (up-priority), or neutral, or last-input-wins |

SOCD handling is a *rules-compliance* feature as much as a technical one:
tournaments specify which SOCD behavior is legal, and firmware must match. It's a
neat example of a gameplay/fairness rule enforced down at the
[report-assembly](../01-hardware/06-signal-chain.md) layer.

## DIY / open hardware

Builders combine arcade parts (Sanwa/Seimitsu buttons, levers) with a "brain" board:

- A **[GP2040-CE](03-open-source-firmware.md)-flashed RP2040 board** (e.g. Pico-based
  "Pico Fighting Board" designs) — the open-source favorite.
- A **Brook PCB** (below) for turnkey multi-console support.
- Other open USB-HID boards.

Open case designs, PCB layouts, and wiring diagrams circulate on GitHub and
community sites (e.g. the OpenStick community). Because arcade buttons use
[quick-disconnect spade terminals](../01-hardware/02-buttons-and-switches.md#arcade-microswitches-sanwa--seimitsu),
assembly is largely solderless — a big reason the scene is so accessible.

## Brook boards

**Brook Gaming** makes commercial PCBs providing cross-console compatibility and
converter functions:

- **Universal Fighting Board (UFB)** and the Fighting Board family — install into a
  stick to get multi-console output (PS3/PS4/PC/Switch, etc.) with low latency.
- **Wingman** series (Wingman FGC / SD / XB) — **converters/adapters** that let a
  controller from one platform work on another, handling the target console's
  authentication so it accepts the device.

## Converters and adapters: how they work

A converter is a small MCU device that **speaks controller-protocol A to the host
console while accepting protocol/HID input B from your controller**, translating the
[button reports](../03-console-protocols/) between them. The hard part is usually
**authentication**: many consoles reject unlicensed controllers unless the device
completes a handshake, so converters must satisfy that — sometimes by periodically
re-authenticating, sometimes using a licensed "passthrough" controller for its
credentials. This is exactly why a plain [HID](../02-signal-and-transport/01-usb-hid.md)
gamepad doesn't "just work" on a PlayStation or Switch the way it does on a PC.

- **MayFlash** adapters are widely used — e.g. connecting Xbox/PS/Switch controllers
  and arcade sticks to other consoles or PC.
- **Brook Wingman** is the strong FGC-adoption converter line.

> **Scope note:** this covers legitimate cross-compatibility converters. Scripting
> or "cheat" middleware devices are a different category, discussed factually in
> [ch.08 — Input integrity](../08-security/03-input-integrity-and-anticheat.md).

## The full DIY picture

```
  arcade buttons + lever (or 4 direction buttons)   ← ch.01 hardware
        │  spade terminals
        ▼
  brain board (RP2040 + GP2040-CE, or Brook UFB)    ← ch.06 firmware
        │  SOCD cleaning, remap, protocol mode
        ▼
  USB / console link, with auth handshake            ← ch.03 protocols
        │
        ▼
  PC or console sees a compliant controller
```

Every layer in this repo shows up in a single fightstick build — which is why DIY
hardware is one of the best ways to *understand* the whole pipeline rather than just
read about it.

## Sources

- Hit Box (leverless controllers; origin of the category term) —
  https://www.hitboxarcade.com/
- Brook Gaming (UFB, Wingman converters) — https://www.brookgaming.com/
- MayFlash controller adapters/converters — https://www.mayflash.com/
- GP2040-CE (SOCD modes, Pico fighting boards) — https://gp2040-ce.info/
