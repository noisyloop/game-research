# Input integrity and anti-cheat

The last trust boundary in the pipeline is the one between *input* and the *game*: a
game (and its anti-cheat) wants to assume that the input it receives reflects a human
using a real controller — but nothing in the [input stack](../04-os-integration/)
guarantees that. This document explains, **factually and at an architectural level**,
how virtual devices and input translators work, how anti-cheat reasons about input,
and the trade-offs involved. It does **not** provide cheating techniques or
anti-cheat evasion — see [ch.07 ethics](../07-reverse-engineering/04-legal-and-ethics.md).

## The core problem: input is indistinguishable at the interface

By the time input reaches a game, it's just [HID reports](../02-signal-and-transport/01-usb-hid.md)
or normalized OS events. A game reading through [XInput/GameInput](../04-os-integration/01-windows.md)
or [SDL](../04-os-integration/04-sdl-and-mapping.md) cannot tell, *from the input
alone*, whether it came from a human thumb on a physical stick or from software
synthesizing the same bytes. That's not a bug — it's the whole point of the
abstraction ([one device, many views](../04-os-integration/README.md)). It's also
exactly what makes input integrity hard.

## Virtual input devices (a legitimate technology)

Synthesizing input the OS treats as real is a normal, useful capability:

- **[ViGEmBus](../06-mods-and-tools/02-remapping-tools.md)** presents a virtual
  Xbox/DS4 controller on Windows; Linux
  [uinput](../04-os-integration/02-linux.md#uinput-creating-virtual-devices) does the
  same. Used for remapping, accessibility, streaming, and emulation.
- [Steam Input](../06-mods-and-tools/01-steam-input.md) presents a virtualized
  controller to nearly every game.

These are the backbone of the [mod ecosystem](../06-mods-and-tools/). The *same*
primitive — producing HID input the OS can't distinguish from a physical device — is
what makes input spoofing possible. The technology is neutral; context (single-player
remap vs. online advantage) is what makes a use legitimate or not.

## Hardware input translators

**Input translators** sit *between* real input hardware and the console/PC and
re-emit controller HID reports:

- **XIM** (e.g. XIM Apex/Matrix) and **Cronus** (Cronus Zen/MAX) are the well-known
  examples. They're marketed for **mouse-and-keyboard-on-console**, cross-device
  play, and remapping.
- They're controversial because the same devices can run **scripts** (e.g.
  recoil-compensation macros) and can bring M&K into controller-only lobbies or defeat
  "controller vs. M&K" matchmaking. Because they present as an ordinary controller,
  they're hard to detect by *device identity* alone.

The legitimacy line is the same as everywhere in this repo: cross-compatibility and
accessibility are fine; using a translator to gain an unfair advantage in an online
game typically violates that game's [ToS](../07-reverse-engineering/04-legal-and-ethics.md).

## How anti-cheat reasons about input

Major anti-cheat systems — **Easy Anti-Cheat (EAC)**, **BattlEye**, Riot
**Vanguard**, Activision **RICOCHET** — approach this from a few angles:

### Why kernel involvement

EAC, BattlEye, and Vanguard operate partly in the **Windows kernel** (ring 0) so they
can observe the system with higher privilege than user-mode cheats. Documented
mechanics: **EAC and BattlEye load kernel drivers on-demand when the protected game
launches**; **Vanguard's `vgk.sys` is a boot-start driver** loaded at system startup
(the source of much of its controversy). The rationale: a user-mode-only anti-cheat
can't reliably see a kernel-mode cheat, so the industry escalated into the kernel —
which in turn pushed sophisticated cheats toward kernel drivers and even
hypervisor/DMA hardware. It's a **privilege arms race**.

### From device fingerprinting to behavioral analysis

Because a translator can spoof its USB identity, detection has shifted from *"what
device is this?"* to *"does this input look human?"*. Publicly announced approaches
(e.g. RICOCHET's input-based detection targeting Cronus/XIM) analyze **input timing
and patterns** — statistically superhuman consistency, machine-perfect recoil
control — rather than trying to enumerate specific hardware. This is the enduring
**cat-and-mouse dynamic**: detectors move to behavior, translators add
humanization/jitter, detectors adapt. (This document describes the dynamic; it does
not describe evasion.)

The same behavioral idea appears defensively against
[BadUSB/HID injection](01-hid-and-badusb.md#defenses): scripted input has a
statistical signature that human input doesn't.

## The trade-offs (an honest accounting)

Kernel-level anti-cheat is effective but carries real costs worth documenting:

- **Expanded attack surface.** A signed ring-0 driver on millions of machines is
  itself a valuable target and a potential **BYOVD** (bring-your-own-vulnerable-driver)
  vector if flawed.
- **Privacy and stability concerns.** A boot-start kernel driver with broad system
  visibility is a lot of trust to grant a game vendor; bugs can destabilize the OS.
- **Fundamental limits.** You cannot perfectly authenticate "human at a real
  controller" from input alone — behavioral detection is statistical, so it trades
  false positives (banning legitimate players, including those with unusual but
  genuine hardware/accessibility setups) against false negatives.

A rigorous treatment holds both truths: anti-cheat addresses a real problem the
input abstraction creates, *and* kernel anti-cheat has genuine security/privacy
costs.

## Accessibility caveat

Behavioral and device-based detection can misfire on **legitimate accessibility
setups** — an [Xbox Adaptive Controller](../03-console-protocols/01-xbox.md#the-xbox-adaptive-controller)
rig, a [remapper](../06-mods-and-tools/02-remapping-tools.md) used for a disability,
or unusual-but-genuine input hardware. Fair anti-cheat design has to account for the
same virtual-device and remapping technology that this repository documents as
legitimate. It's a real tension between integrity and inclusion, not a solved
problem.

## Sources

- Anti-cheat vendor pages: EAC (https://www.easy.ac/), BattlEye
  (https://www.battleye.com/), Vanguard (https://www.vanguard.riotgames.com/).
- Activision, *RICOCHET Anti-Cheat* progress reports (input-based detection of
  Cronus/XIM) — https://www.callofduty.com/blog (RICOCHET updates).
- ViGEmBus (the legitimate virtual-controller primitive) —
  https://github.com/nefarius/ViGEmBus
- Background on kernel anti-cheat driver loading (EAC/BattlEye demand-start vs.
  Vanguard boot-start) — vendor documentation and security write-ups; verify current
  details as these systems evolve.
