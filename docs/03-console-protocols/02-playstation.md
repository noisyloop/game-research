# PlayStation: DualShock 4 and DualSense

Unlike Xbox, Sony's controllers are **standard USB HID and Bluetooth HID**
devices — which is why they work as "generic gamepads" almost everywhere. The
subtlety is that the report *format changes with the transport*, and the signature
features (touchpad, motion, adaptive triggers, voice-coil haptics) ride in
vendor-specific reports that only vendor-aware software interprets.

All byte-level specifics below are confirmed against the Linux kernel
`hid-playstation.c` and Chromium's `dualshock4_controller.cc` — production drivers
that are authoritative because the controllers work.

## The key architectural fact: USB ≠ Bluetooth report format

A PlayStation controller sends a **different report over USB than over
Bluetooth**, and over Bluetooth it *starts* in a minimal mode and switches to the
full format only after the host reads a calibration feature report. This trips up
every first-time implementer.

### DualShock 4 (DS4)

| Transport | Input report | Size | Notes |
|-----------|-------------|------|-------|
| USB | ID `0x01` | 64 bytes | Full state immediately |
| Bluetooth (initial) | ID `0x01` | 10 bytes | Buttons/sticks only — no motion/touchpad |
| Bluetooth (full) | ID `0x11` | ~78 bytes | Enabled after host reads Feature report `0x05` (calibration); payload is the USB `0x01` layout **shifted +2 bytes** (preceded by `0xC0 0x00`) and **terminated by a 4-byte CRC-32** |

Output (rumble/lightbar): USB report `0x05` (32 bytes); Bluetooth report `0x11`
(78 bytes).

Payload offsets, relative to the start of the controller-data payload (after the
report ID; **add +2 for the Bluetooth `0x11` report**):

- LX = 0, LY = 1, RX = 2, RY = 3
- byte 4 = D-pad (low nibble, hat encoding) + 4 face buttons (high nibble)
- byte 5 = shoulder / other buttons; byte 6 = Share/Options/stick-clicks/PS/touchpad-click + a 6-bit counter
- L2 analog = 8, R2 analog = 9
- gyro (3 × int16) and accelerometer (3 × int16) in the motion block, plus a
  sensor timestamp
- touchpad section beginning ~offset 35: up to **3 touch points over USB / 4 over
  Bluetooth**, each = 1 status/counter byte + a 12-bit X + a 12-bit Y (touchpad
  resolution 1920 × 942)

### DualSense (PS5)

| Transport | Input report | Size | Notes |
|-----------|-------------|------|-------|
| USB | ID `0x01` | 64 bytes | Full state |
| Bluetooth (initial) | ID `0x01` | 10 bytes | Minimal until host requests full mode |
| Bluetooth (full) | ID `0x31` | 78 bytes | 1-byte sequence/flags prefix + DS4-style payload; last 4 bytes = CRC-32 |

Output: USB report `0x02` (63 bytes); Bluetooth report `0x31` (78 bytes,
CRC-32-protected). This output report drives the **dual voice-coil haptics**, the
**adaptive triggers**, the lightbar / player LEDs, and the microphone/speaker
mixer. Feature reports: calibration `0x05` (41 bytes), pairing info `0x09` (20
bytes), firmware/version `0x20` (64 bytes).

## The Bluetooth CRC-32 (authoritative, from `hid-playstation.c`)

Sony protects Bluetooth reports with a standard **IEEE 802.3 CRC-32**
(`crc32_le`, polynomial `0xEDB88320`), seeded per direction with a **1-byte
"transaction type" prefix** prepended before the report bytes:

- `PS_INPUT_CRC32_SEED = 0xA1`
- `PS_OUTPUT_CRC32_SEED = 0xA2`
- `PS_FEATURE_CRC32_SEED = 0xA3`

Computed as:

```c
crc = crc32_le(0xFFFFFFFF, &seed, 1);
crc = ~crc32_le(crc, data, len);   // placed in the final 4 bytes
```

**USB reports are not CRC-protected** — the reliable USB link makes it
unnecessary. This is precisely *why* the Bluetooth and USB formats diverge: the
wireless link needs integrity the wire already guarantees. It's a clean example of
the [transport shaping the protocol](../02-signal-and-transport/02-wireless.md).

## Adaptive triggers (DualSense)

Each L2/R2 trigger contains a **small geared DC-motor + worm-screw mechanism** that
drives a rack/clutch which can press against or lock the trigger blade, creating
**programmable mechanical resistance** at any point in the pull. (This is a common
point of confusion: the adaptive triggers are a *motorized clutch*, **not** a voice
coil — the voice coils are the haptic actuators, see below.) The output report
carries a per-trigger mode byte plus parameter bytes (modes such as off, continuous
resistance, section resistance, and vibration/"weapon"). The trigger still reports
its analog position independently. See
[ch.01 — Triggers](../01-hardware/03-triggers.md) for the mechanism.

> **Flag:** exact adaptive-trigger parameter encodings are reverse-engineered
> (nondebug/dualsense, `hid-playstation.c`), not vendor-published.

## Haptics, motion, touchpad

- **Voice-coil haptics.** The DualSense replaces the DS4's eccentric-rotating-mass
  rumble motors with **two wide-band voice-coil actuators** (reported as
  Foster-made), one behind each grip, driven by audio-like waveforms — effectively
  a haptic audio channel. See [ch.01 — Haptics](../01-hardware/05-haptics.md).
- **Motion.** Both controllers carry a 3-axis gyroscope + 3-axis accelerometer
  (int16 each), enabling gyro aiming and motion gestures. See
  [ch.01 — IMU](../01-hardware/04-imu.md).
- **Touchpad.** A projected-capacitive multi-touch pad (two simultaneous points),
  which is also a physical clickable button. Coordinates ride in the HID report.

## The USB audio quirk

Over USB, the DualSense (and DS4) additionally enumerates as a **USB Audio Class
device** — the headset jack, built-in mic, and speaker — *independent* of the HID
interface. So a wired PlayStation controller is simultaneously an HID gamepad
**and** a sound card. This is why it appears as an audio output device when
plugged into a PC.

## DualSense Edge

The pro variant (model CFI-ZCP1) uses the same core protocol as a superset, plus
hardware/firmware features: **swappable analog-stick modules** (replaceable to
combat drift), two sets of removable back buttons, three stick-cap types,
adjustable trigger travel/dead-zone, on-controller profile switching, and a
lockable USB-C cable.

## Polling rates

> **Flag — not officially specified.** DS4/DualSense are commonly measured at up to
> ~1000 Hz over USB and ~250–500 Hz over Bluetooth depending on mode and firmware.
> Treat these as measured community figures, not vendor-confirmed numbers. See
> [ch.02 — Latency](../02-signal-and-transport/03-latency-and-polling.md).

## Sources

- Linux `drivers/hid/hid-playstation.c` — authoritative for DS4 & DualSense report
  IDs/sizes, CRC-32 seeds, calibration/feature reports.
  https://github.com/torvalds/linux/blob/master/drivers/hid/hid-playstation.c
- Chromium `device/gamepad/dualshock4_controller.cc` — concrete stick/trigger/button
  offsets, USB `0x01` vs BT `0x11` shift + CRC-32.
  https://github.com/chromium/chromium/blob/main/device/gamepad/dualshock4_controller.cc
- `nondebug/dualsense` — reverse-engineered DualSense reports and adaptive-trigger
  docs. https://github.com/nondebug/dualsense
- PS4 Developer Wiki — DS4 USB (`0x01`) and Bluetooth (`0x11`) report structures.
  https://www.psdevwiki.com/ps4/DS4-USB · https://www.psdevwiki.com/ps4/DS4-BT
- PS5 Developer Wiki — DualSense USB/BT report layouts.
  https://www.psdevwiki.com/ps5/DualSense
- DualSense Edge official page —
  https://www.playstation.com/accessories/dualsense-edge-wireless-controller/
