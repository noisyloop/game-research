# 01 — Hardware & transduction

This chapter is the physical foundation: how a finger's motion becomes a voltage,
how that voltage becomes a number, and how the controller drives haptics back at
you. If you only read one chapter to understand what's *inside* a controller, read
this one.

- [`01-analog-sticks.md`](01-analog-sticks.md) — Potentiometers, the physics of
  stick drift, Hall-effect and TMR contactless sticks.
- [`02-buttons-and-switches.md`](02-buttons-and-switches.md) — Rubber-dome/membrane
  switches, tact switches, arcade microswitches (Sanwa/Seimitsu), optical switches,
  and analog Hall-effect buttons.
- [`03-triggers.md`](03-triggers.md) — Potentiometer and Hall analog triggers, and
  the DualSense adaptive-trigger clutch mechanism.
- [`04-imu.md`](04-imu.md) — MEMS accelerometers and gyroscopes, sensor fusion,
  drift, calibration, and gyro aiming.
- [`05-haptics.md`](05-haptics.md) — ERM motors, LRAs, voice-coil actuators, HD
  Rumble, and how waveforms drive them.
- [`06-signal-chain.md`](06-signal-chain.md) — The ADC, GPIO scanning, debouncing,
  and HID report assembly on the microcontroller.
- [`07-capacitive-touch.md`](07-capacitive-touch.md) — Projected-capacitive
  touchpads and capacitive sticks.

## The transduction map

Every input on a controller is one of a small number of physical transducers:

| Input | Transducer | Output | Chapter |
|-------|-----------|--------|---------|
| Analog stick | Potentiometer *or* Hall/TMR sensor | Analog voltage → ADC | [01](01-analog-sticks.md) |
| Face/D-pad button | Conductive rubber dome | Digital (contact) | [02](02-buttons-and-switches.md) |
| Bumper / menu button | Tact (metal-dome) switch | Digital | [02](02-buttons-and-switches.md) |
| Arcade button | Snap-action microswitch / optical | Digital | [02](02-buttons-and-switches.md) |
| Analog trigger | Potentiometer *or* Hall sensor | Analog voltage → ADC | [03](03-triggers.md) |
| Motion | MEMS accel + gyro | Digital (I²C/SPI) | [04](04-imu.md) |
| Touchpad | Projected-capacitance grid | Digital (I²C) | [07](07-capacitive-touch.md) |
| Rumble (out) | ERM / LRA / voice coil | Driven by PWM/waveform | [05](05-haptics.md) |

A microcontroller reads all of the inputs, applies calibration and debouncing, and
packs a [HID report](../02-signal-and-transport/01-usb-hid.md); the
[signal chain](06-signal-chain.md) document ties it together.

## A note on sourcing

Console vendors don't publish teardowns, so component-level facts here draw on
manufacturer datasheets (Alps Alpine, TI, ST), application notes, iFixit teardowns,
and reputable engineering explainers. Exact part numbers vary by controller model
and revision — where a specific part is named it is *representative of the family*
unless a teardown confirms the literal part, and such cases are flagged.
