# The electrical signal chain: ADC, GPIO, debounce, and report assembly

This document ties the transducers together. It follows the microcontroller's job:
read every sensor each cycle, condition the data, and pack a
[HID report](../02-signal-and-transport/01-usb-hid.md). It's the hinge between
[hardware](README.md) and [transport](../02-signal-and-transport/).

## The MCU at the center

A controller is built around a **microcontroller** (MCU) — commonly a Nordic
nRF52 (ARM Cortex-M4 with integrated 2.4 GHz/BLE), an RP2040 (dual Cortex-M0+, the
DIY favorite), an STM32, or a Cypress/Infineon Bluetooth SoC. Each report cycle the
MCU:

1. samples analog inputs through its **ADC**,
2. reads digital inputs on its **GPIO** pins,
3. reads the **IMU/touchpad** over I²C/SPI,
4. applies calibration, dead zones, and debouncing,
5. packs a [HID input report](../02-signal-and-transport/01-usb-hid.md#report-types)
   and ships it over USB/Bluetooth,
6. and processes any inbound **output report** to drive
   [haptics/LEDs](05-haptics.md).

## Analog inputs → ADC

The sticks' and analog triggers' voltages feed an **analog-to-digital converter**,
on-die in the MCU or in a companion chip. Two properties matter:

- **Resolution.** Internal ADCs are commonly **10–12 bit** (1024–4096 counts).
  Note the mismatch with the wire: a legacy HID descriptor may quantize each axis
  to **8 bits (0–255)**, so the controller's *internal* precision often exceeds
  what it *reports* (XInput sticks are 16-bit `SHORT`, but triggers are 8-bit).
- **Sampling.** The ADC runs continuously; firmware applies **calibration**
  (per-unit center/range correction), a **dead zone**, and often a **response
  curve** before packing.

## Digital inputs → GPIO

Buttons pull an MCU **GPIO** pin high or low. When there are many inputs (a
keypad, a fightstick), firmware uses **matrix scanning** — driving rows and reading
columns — to read many buttons with few pins.

## Debouncing

Mechanical contacts **bounce**: a single press produces multiple rapid make/break
transitions over ~1–20 ms as the metal settles. Without handling, one press reads
as several. Two remedies:

- **Hardware:** an **RC low-pass filter** (optionally feeding a Schmitt-trigger
  input) smooths the edge so the pin crosses threshold once.
- **Firmware:** sample the GPIO and require the state to be **stable for N ms or N
  consecutive polls** before accepting the change.

Debounce is a real, often-overlooked contributor to input latency (the window is
added delay). **Optical switches** ([ch.01 — Buttons](02-buttons-and-switches.md))
largely sidestep it because there's no contact chatter — one reason competitive
leverless controllers favor them.

## Report assembly

The MCU packs everything into the [HID report](../02-signal-and-transport/01-usb-hid.md)
whose format it declared at enumeration: bitfields for buttons, bytes for
axes/triggers, int16 words for IMU data, coordinates for the touchpad, and possibly
[vendor-defined regions](../02-signal-and-transport/01-usb-hid.md#vendor-defined-usages-the-escape-hatch)
for proprietary features. It ships at the report/polling interval — commonly 1 ms
(1000 Hz) for a wired gamepad.

## The latency contribution, summed

Net *device-side* input latency is roughly:

```
sensor sample  +  debounce window  +  (up to one poll interval)  +  link time  +  host-stack time
   (<1 ms)          (0–~8 ms)              (1–8 ms USB)            (varies)        (~0–2 ms)
```

with the [application's once-per-frame sampling](../02-signal-and-transport/03-latency-and-polling.md)
and the display usually dominating the *total* felt latency. The controller's own
contribution is real but smaller than marketing implies.

## A minimal reference design

Microchip's and community reference designs for USB-HID gamepads show the whole
chain concretely: ADC channels for the stick axes, GPIO for the buttons, a debounce
routine, dead-zone/response-curve math, HID report packing, and the USB descriptor.
They're the best way to see the abstract pipeline as actual firmware, and they map
directly onto the open-source firmware in
[ch.06](../06-mods-and-tools/03-open-source-firmware.md).

## Sources

- Microchip/Atmel, *AT01095 — Joystick/Game Controller Reference Design* (ADC axes +
  GPIO buttons → USB-HID) —
  https://ww1.microchip.com/downloads/en/AppNotes/atmel-42059-joystick-game-controller-reference-design_application%20note_at01095.pdf
- *How to build a USB game controller using STM32* — GPIO scan, ADC sample,
  debounce, dead zone, HID packing, polling latency.
  https://www.ampheo.com/blog/how-to-build-a-usb-game-controller-using-stm32
- USB-IF HID spec (report descriptors and report model) — https://www.usb.org/hid
