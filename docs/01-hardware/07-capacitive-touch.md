# Capacitive touch: touchpads and touch-sensing sticks

Two controller surfaces sense a finger by capacitance rather than mechanical
contact: the PlayStation touchpad and the Steam Controller's trackpads/sticks. The
underlying physics is the same as a phone touchscreen.

## The physics in brief

A capacitive sensor continuously measures the capacitance of its electrodes. A
nearby **finger — a grounded conductor — changes that capacitance**:

- **Self-capacitance:** the finger adds capacitance from an electrode to ground.
  Simple, good for presence/position on a single axis, but ambiguous for
  multi-touch.
- **Mutual-capacitance:** the sensor measures the charge *coupling between* row and
  column electrodes at each intersection; a finger **steals** some of that
  coupling. Measuring every intersection of a grid supports **true multi-touch**
  with interpolated X/Y positions.

A dedicated controller IC thresholds and interpolates these ΔC readings into
touch-present flags and coordinates.

## The DualShock 4 / DualSense touchpad

The PlayStation touchpad is a **projected-capacitive (p-cap) multi-touch sensor**
using **mutual-capacitance sensing**, so it tracks **two simultaneous finger
positions** with X/Y coordinates. The whole pad is *also* a physical clickable
button. Touch coordinates and the click ride in the
[HID report](../03-console-protocols/02-playstation.md) (touchpad resolution
1920 × 942 on the DS4). Games use it for gestures, map navigation, or extra
buttons; because the data sits in the standard-ish report, it's widely accessible.

> **Flag:** the specific touch-controller IC/vendor in the DS4/DualSense isn't
> confirmed in public sources; the *projected-capacitive principle* is standard,
> the *specific silicon* is not documented here.

## The Steam Controller and Steam Deck

- **Original Steam Controller (2015):** two circular **capacitive trackpads** (with
  LRA haptics beneath for tactile feedback) as the primary aiming surface, plus a
  single analog stick that was itself **capacitive touch-sensing** (it could tell
  when your thumb was resting on it).
- **New Steam Controller (2026):** pairs **TMR magnetic thumbsticks** (see
  [ch.01 — Analog sticks](01-analog-sticks.md)) *with* capacitive touch on the
  sticks, plus capacitive haptic trackpads.

The signature Valve pattern is **touch-gated gyro aiming**: the gyro
([ch.01 — IMU](04-imu.md)) only steers aim while a finger rests on the touch-sensing
stick or pad, so setting the controller down doesn't drift the reticle. The Steam
Deck uses the same idea. This is a great example of one transducer (a cheap
capacitive touch sensor) dramatically improving the usability of another (the
gyro).

## Why touch sensing is quietly important

Touch presence — the [Gamepad API's](../05-browser/01-gamepad-api.md)
`GamepadButton.touched` flag is the web-facing version — lets software distinguish
"resting on" from "actuating," which enables gyro gating, capacitive gestures, and
adaptive UI. It's a small amount of silicon that unlocks a lot of interaction
design.

## Sources

- Survey of mobile capacitive touch (self- vs mutual-capacitance, projected
  capacitive multi-touch) — https://arxiv.org/pdf/1612.08227
- Steam Controller (2026) overview — TMR sticks, capacitive touch, haptic
  trackpads, touch-gated gyro — https://en.wikipedia.org/wiki/Steam_Controller
- PlayStation touchpad report format — see
  [ch.03 — PlayStation](../03-console-protocols/02-playstation.md) and the PS4/PS5
  developer wikis.
