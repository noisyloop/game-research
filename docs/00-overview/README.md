# 00 — Overview

The orientation chapter. Read this before diving into the signal path.

- [`00-the-input-pipeline.md`](00-the-input-pipeline.md) — the end-to-end model,
  layer by layer, with a single worked example traced from finger to frame.
- [`01-reading-paths.md`](01-reading-paths.md) — suggested orders through the repo
  for a hardware engineer, a game/web developer, a security researcher, and an
  accessibility/DIY tinkerer.
- [`02-glossary.md`](02-glossary.md) — every acronym and term used in the repo,
  defined once, precisely.

## The layered model in one diagram

```
  ┌──────────────────────────────────────────────────────────────────┐
  │ PHYSICAL WORLD   finger, thumb, wrist motion, muscle force        │
  └──────────────────────────────────────────────────────────────────┘
                              │  mechanical
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ TRANSDUCTION     potentiometer / Hall sensor / dome switch /      │  ch.01
  │                  MEMS gyro / capacitive pad  → analog voltage      │
  └──────────────────────────────────────────────────────────────────┘
                              │  volts / charge
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ CONDITIONING     ADC sampling, debouncing, filtering,             │  ch.01
  │                  sensor fusion (MCU firmware)                      │
  └──────────────────────────────────────────────────────────────────┘
                              │  bytes: a HID report
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ TRANSPORT        USB interrupt EP / Bluetooth HID / 2.4 GHz radio │  ch.02
  │                  described by a HID report descriptor              │
  └──────────────────────────────────────────────────────────────────┘
                              │  packets
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ PROTOCOL         XInput/GIP · DualSense HID · Switch subcommands  │  ch.03
  └──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ OS INPUT STACK   HID class driver → Raw Input/XInput/GameInput    │  ch.04
  │                  · evdev/hidraw · IOKit/GameController             │
  └──────────────────────────────────────────────────────────────────┘
                              │  normalized events / state
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ APPLICATION      game engine · SDL · Steam Input · Gamepad API    │  ch.05/06
  └──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │ PIXELS           character moves, camera turns, trigger rumbles   │
  └──────────────────────────────────────────────────────────────────┘

  Cross-cutting: reverse engineering (ch.07) inspects every layer;
                 security (ch.08) treats every layer as a trust boundary.
```

Each downward arrow is a place where latency is added, information is lost or
quantized, and — from a security standpoint — trust is either established or
assumed. Keeping the layers straight is the single most useful habit when
debugging "why doesn't my controller work" or "where is this input lag coming
from."
