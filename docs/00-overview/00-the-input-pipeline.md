# The input pipeline, end to end

This document traces a single input event — *pushing the right analog stick
fully to the right on an Xbox-style controller connected to a Windows PC running
a game in a browser* — through every layer, naming what happens, what it costs in
time, and where information is transformed. Every claim here is expanded, with
sources, in the chapter noted in brackets.

## 0. The starting point: mechanical motion

Your thumb pushes the stick. The stick is a two-axis gimbal; pushing "right"
rotates the X-axis shaft. Nothing electrical has happened yet — this is pure
mechanics, and it is already where a surprising amount of a controller's *feel*
(spring tension, octagonal vs circular gates, dead-zone-inducing slop) is
decided. [ch.01 — Analog sticks]

## 1. Transduction: motion → voltage

The rotating shaft moves either:

- a **wiper across a resistive carbon track** (a potentiometer), forming a
  voltage divider whose output voltage is proportional to angle; or
- a **magnet over a Hall-effect sensor**, whose output voltage is proportional to
  the magnetic field component it sees, hence to angle.

Either way the shaft's mechanical position is now encoded as an analog voltage,
typically between 0 V and the MCU's reference (e.g. 3.3 V), with the center
resting near mid-scale. The choice between these two technologies is the entire
story behind "stick drift": potentiometers wear and get contaminated; Hall
sensors are contactless and don't. [ch.01 — Analog sticks, Hall effect]

## 2. Conditioning: voltage → number

Inside the controller, a **microcontroller** (the Xbox controllers use, across
generations, parts in the Nordic/NXP/Cypress families) runs an
**analog-to-digital converter** that samples that voltage. A 10- or 12-bit ADC
turns "80% of the way to the right" into an integer like `3276` out of `4095`.
The firmware applies **calibration** (per-unit center and range correction) and a
**dead zone**, then does the same for every axis and reads every button's GPIO
pin, **debouncing** contact bounce. [ch.01 — ADC & signal chain]

## 3. Packing: numbers → a HID report

The firmware assembles all of this into a fixed **HID report**: a packed byte
array where, say, bytes 0–1 are the left-stick X, bytes 2–3 left-stick Y, and so
on, with a bitfield for the buttons. The *meaning* of each byte was declared once,
at connection time, in a **HID report descriptor** — a compact bytecode the
device hands the host so the host knows how to parse every future report.
[ch.02 — USB HID]

## 4. Transport: report → host

The report crosses the wire:

- Over **USB**, it rides an **interrupt IN endpoint**; the host polls that
  endpoint on a fixed schedule (the `bInterval` in the endpoint descriptor). A
  1 ms interval is the familiar "1000 Hz polling rate."
- Over **Bluetooth**, it rides an HID-over-Bluetooth (HOGP for BLE, or classic
  Bluetooth HID) channel, often with vendor extensions and, on the DualSense, a
  CRC-32 for integrity.
- Over a **proprietary 2.4 GHz link** (Xbox Wireless, most "wireless gaming"
  dongles), a vendor radio protocol carries an equivalent payload and the USB
  dongle re-presents it to the host as if it were a wired device.

[ch.02 — Transport; ch.03 — the per-vendor protocols]

## 5. Protocol: vendor semantics

The bytes are only meaningful under a **protocol**. An Xbox One/Series controller
speaks **GIP** (the Game Input Protocol) on the wire; Windows' driver translates
that into the **XInput** controller model — a fixed abstraction of exactly two
sticks, two triggers, a D-pad and a known set of buttons. A DualSense speaks its
own HID report format that differs between USB and Bluetooth. A Switch Pro
Controller uses Bluetooth HID with a **subcommand** system for configuration and
rumble. [ch.03]

## 6. OS input stack: protocol → normalized events

On Windows the report is received by the **HID class driver**, then surfaces
through one or more APIs — **Raw Input**, legacy **DirectInput**, **XInput**, or
the modern **GameInput / Windows.Gaming.Input** — each presenting a slightly
different view of the same hardware. (This is why one controller can appear as
both an "XInput device" and a "DirectInput device.") On Linux the kernel **HID
subsystem** and a device-specific driver (`hid-playstation`, `hid-nintendo`,
`xpad`) expose it via **evdev** at `/dev/input/eventX`. On macOS it flows through
**IOKit HID** and the **GameController** framework. [ch.04]

## 7. Application & the browser

A native game usually reads controllers through **SDL**, which normalizes every
platform's quirks into one gamepad model backed by a huge community mapping
database. A **browser** game reads the **W3C Gamepad API**: it polls
`navigator.getGamepads()` once per animation frame and sees the "Standard
Gamepad" mapping — a normalized layout of 17 buttons and 4 axes — with our stick
now reported as `axes[2] ≈ +0.8`. Controllers that don't fit that mold can be
spoken to directly with **WebHID**. [ch.05]

## 8. The round trip: haptics come back down

Rumble and adaptive triggers run the pipeline *in reverse*: the app writes an
output report, it crosses the same transport, the controller's firmware drives an
**ERM/LRA motor** or a **voice-coil actuator** with a PWM waveform, and you feel
it. [ch.01 — Haptics; ch.03]

## Where the milliseconds go

End-to-end "input lag" is the sum of contributions at each layer. Rough,
commonly-cited order-of-magnitude figures (see [ch.02 — Latency](../02-signal-and-transport/03-latency-and-polling.md)
for the real analysis and caveats):

| Stage | Typical contribution | Notes |
|-------|---------------------|-------|
| Switch/sensor + debounce | ~0–4 ms | debounce window dominates for buttons |
| USB polling interval | 1–8 ms | 1 ms at 1000 Hz, 8 ms at 125 Hz |
| Wireless (BT/2.4 GHz) | ~2–10+ ms | varies widely; 2.4 GHz gaming radios can rival wired |
| OS stack + app polling | ~1 frame | app usually samples once per frame (16.7 ms @ 60 fps) |
| Display pipeline | many ms | not a controller issue but part of felt latency |

The headline lesson: the **application's once-per-frame polling** and the
**display** usually dominate, which is why chasing a 1000 Hz polling rate yields
far less than marketing implies. [ch.02]

## Where the trust boundaries are

From a security view (elaborated in [ch.08](../08-security/)), each transport is a
boundary where a host *assumes* the device is what it claims. A USB device that
enumerates as a keyboard is trusted to type; a 2.4 GHz dongle trusts RF packets on
its channel; Bluetooth trusts its pairing. These assumptions are the root of the
classic controller-adjacent attack surface — BadUSB, MouseJack-style dongle
injection — and of the anti-cheat industry's interest in distinguishing "real"
human input from injected or translated input. [ch.08]
