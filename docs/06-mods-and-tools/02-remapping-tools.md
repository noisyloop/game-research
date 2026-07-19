# Remapping tools and virtual controllers

Outside Steam, a mature stack of Windows (and Linux) tools reads a physical
controller, transforms its input, and re-emits it as a **virtual** controller the
game trusts. This document covers the plumbing and the popular front-ends.

## The plumbing: ViGEmBus and HidHide

### ViGEmBus — Virtual Gamepad Emulation Bus

**ViGEmBus** (Nefarius Software Solutions) is a Windows **kernel-mode bus driver**
that creates *virtual* Xbox 360 (XInput) and DualShock 4 controllers in software;
user apps drive them via **ViGEmClient**. It is the plumbing under most tools below:
a remapper reads your real device and *feeds a virtual Xbox pad* that games see.
This is the Windows analogue of Linux
[uinput](../04-os-integration/02-linux.md#uinput-creating-virtual-devices).

> **Flag:** the original `ViGEmBus` repo is in maintenance/archived status;
> Nefarius has continued related work. Verify current state on the repo.

### HidHide

**HidHide** (also Nefarius) is a filter driver that **hides physical HID devices
from selected applications**, so a game sees only the *virtual* controller and not
the real one underneath. This solves the classic **double-input problem**: without
it, a game reads both your real DS4 *and* the emulated Xbox pad, so every input
registers twice. HidHide is the piece that makes the "read real, emit virtual"
pattern clean.

## The front-ends

### DS4Windows

Maps PlayStation controllers (DualShock 4, DualSense) so Windows and games see an
**Xbox 360 controller** (via ViGEmBus), adding touchpad-as-mouse, gyro,
lightbar/battery display, macros, and profiles. Originally by Jays2Kings; the
long-maintained **Ryochan7** fork is the common one, with other active community
forks. The canonical use case: play an "Xbox-only" game with a DualSense and get
full features.

### x360ce — Xbox 360 Controller Emulator

Makes older **DirectInput** controllers appear as **XInput/Xbox 360** pads to games
that only speak XInput. Historically worked via a per-game `xinput1_3.dll` shim
dropped next to the game executable; later versions also use a virtual-bus approach.
The go-to for making legacy joysticks/gamepads work with modern XInput-only titles —
it directly targets the [DirectInput-vs-XInput
gap](../04-os-integration/01-windows.md#why-one-controller-appears-as-several-devices).

### reWASD

A **commercial** advanced remapper for Windows: gamepad↔keyboard/mouse mapping,
combos/macros, shift layers, virtual controllers, gyro, and per-game configs across
Xbox/PlayStation/Switch/Steam controllers. Powerful, and popular for accessibility
and single-player customization.

> **Note:** some online games' anti-cheat setups discourage reWASD's
> virtual-device/macro features. That's a per-game terms-of-service/fair-play
> caveat (see [ch.08](../08-security/03-input-integrity-and-anticheat.md)), not a
> legality question — but worth knowing before using it online.

### JoyToKey

A long-standing **shareware** utility that maps joystick/gamepad input to
**keyboard and mouse** events, letting non-controller apps and old games be driven
by a pad. The classic tool for "play this keyboard-only game with a controller."

### AntiMicroX (Linux + cross-platform)

Open-source tool to map **gamepad buttons/axes to keyboard keys and mouse** — the
maintained successor to the discontinued *antimicro*. The go-to on Linux for driving
non-controller software with a pad, complementing
[Steam Input](01-steam-input.md).

## The typical stack, assembled

```
  physical DS4 ──▶ DS4Windows ──▶ ViGEmBus virtual Xbox 360 pad ──▶ game
                                          ▲
                             HidHide hides the real DS4 from the game
```

Swap DS4Windows for x360ce (legacy joystick), reWASD (advanced), or JoyToKey
(→ keyboard) depending on the goal — the ViGEmBus + HidHide plumbing is the shared
foundation.

## Comparison

| Tool | Reads | Emits | License | Best for |
|------|-------|-------|---------|----------|
| DS4Windows | PlayStation pads | Virtual Xbox 360 | Open source | DualShock/DualSense on Xbox-only games |
| x360ce | DirectInput devices | Virtual/shimmed XInput | Open source | Legacy joysticks on XInput games |
| reWASD | Most pads | Virtual pad / KB+M | Commercial | Advanced remapping, macros, accessibility |
| JoyToKey | Any joystick | Keyboard/mouse | Shareware | Controller-driving keyboard-only apps |
| AntiMicroX | Gamepads | Keyboard/mouse | Open source | Same, on Linux/cross-platform |
| ViGEmBus | — | Virtual Xbox/DS4 (driver) | Open source | The plumbing under the others |
| HidHide | — | Hides real devices | Open source | Preventing double-input |

## Sources

- ViGEmBus — https://github.com/nefarius/ViGEmBus
- HidHide — https://github.com/nefarius/HidHide
- DS4Windows (Ryochan7 fork) — https://github.com/Ryochan7/DS4Windows
- x360ce — https://github.com/x360ce/x360ce
- reWASD — https://www.rewasd.com/
- JoyToKey — https://joytokey.net/
- AntiMicroX — https://github.com/AntiMicroX/antimicrox
