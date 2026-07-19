# Haptics: rumble, from ERM to voice coils

Haptics run [the input pipeline in reverse](../00-overview/00-the-input-pipeline.md):
the game writes an output report, it crosses the transport, and the controller's
firmware drives an actuator you can feel. Three actuator technologies span the
range from cheap buzz to high-fidelity texture.

## ERM — Eccentric Rotating Mass

The classic rumble motor: a **DC motor spinning an off-center weight**. The wobble
creates vibration. Its defining limitations:

- **Amplitude and frequency are coupled** — spinning faster is both louder *and*
  higher-pitched; you can't set them independently.
- **Slow to respond** — spin-up and spin-down take tens of milliseconds, so it
  can't produce sharp, transient "ticks."

This is the vibration in the DualShock 3/4 and Xbox controllers' main motors (Xbox
One/Series add smaller **impulse-trigger** motors in the triggers). Cheap, robust,
and adequate for "big rumble," but blunt.

## LRA — Linear Resonant Actuator

An LRA is a **magnetic mass on a spring, driven by a voice coil along a single
axis**. An AC drive signal pushes and pulls the magnet, resonating it near a
design frequency. Advantages over ERM:

- **Amplitude is decoupled** from a (narrow) frequency band.
- **Starts and stops in milliseconds** → crisp, controllable ticks and clicks.

LRAs are driven by an **AC waveform at or near their resonant frequency**, usually
through a dedicated haptic-driver IC that can track resonance automatically.

## Voice-coil actuators (VCA) — wideband

A voice-coil actuator is essentially a **speaker motor used as a haptic**: a
movable mass with permanent magnets, a voice coil, and wave springs. Because it's
**broadband** (not tied to one resonant frequency), it can play **arbitrary
audio-like waveforms** — effectively a haptic audio channel — enabling texture,
directional cues, and localized impacts far beyond ERM or narrow-band LRA.

## In real controllers

### Nintendo "HD Rumble"

The Switch Joy-Con and Pro Controller use **LRAs**, not ERM — Nintendo's "HD
Rumble" (developed with input from **Immersion Corp.**). The Switch 2 Joy-Con use
**wide-band LRAs**. Because intensity and frequency are independently controllable
across two bands, HD Rumble can synthesize distinct tactile *textures* (the famous
"marbles rolling in a box" demo). The [rumble
encoding](../03-console-protocols/03-nintendo-switch.md#hd-rumble-linear-resonant-actuators)
packs a high-frequency and a low-frequency band per side, each as amplitude +
exponentially-mapped frequency.

> **Flag:** the specific actuator OEM for the Switch isn't firmly documented.

### DualSense voice-coil haptics

The DualSense replaces the DS4's ERM motors with **two wide-band voice-coil
actuators** (reported as **Foster**-made), one behind each grip. Construction: a
movable mass + permanent magnets + a voice coil + wave springs; the coil's field
moves the mass, compressing/stretching the springs — "like a loudspeaker cone."
Being broadband, they're driven by arbitrary waveforms, which is how PS5 games
produce fine textures (footsteps on gravel, rain, surface changes) rather than a
single buzz. These are **separate from the adaptive triggers** (a geared clutch —
see [ch.01 — Triggers](03-triggers.md)).

## How the drive works

All actuators are driven by a **haptic amplifier fed a PWM or synthesized
waveform**:

- **ERM:** duty cycle sets the average motor voltage → speed → intensity. Simple,
  but you get the coupled amplitude/frequency and slow response.
- **LRA:** a haptic-driver IC outputs an AC waveform (amplitude = intensity) near
  resonance, often with auto-resonance tracking.
- **VCA:** because it's broadband, the driver can play a real waveform — the game
  effectively streams a low-rate haptic audio signal.

The command to do all this arrives as an [HID output
report](../02-signal-and-transport/01-usb-hid.md#report-types) — `0x05`/`0x11` on
DS4, `0x02`/`0x31` on DualSense, `0x01`/`0x10` on the Switch — so haptics share the
transport with everything else and add to its bandwidth budget.

## Comparison

| | ERM | LRA | VCA (voice coil) |
|---|---|---|---|
| Amplitude/frequency | Coupled | Decoupled (narrow band) | Fully independent (wideband) |
| Response time | Tens of ms | Milliseconds | Milliseconds |
| Fidelity | Buzz | Ticks/clicks | Textures/waveforms |
| Drive | PWM duty | AC near resonance | Arbitrary waveform |
| Example | DualShock 4, Xbox | Switch HD Rumble | DualSense |

## Sources

- TechRadar, *The minds behind Nintendo Switch's HD Rumble* — LRA + Immersion
  collaboration. https://www.techradar.com/news/meet-the-minds-behind-nintendo-switchs-hd-rumble-tech
- Actronika (haptics firm), engineering review of the DualSense VCA actuators —
  https://actronika.medium.com/dualsense-towards-realistic-haptics-117210089a52
- *PlayStation 5 DualSense teardown FAQ* (microcontrollertips) — Foster voice-coil
  haptics vs ERM. https://www.microcontrollertips.com/tear-down-playstation-5-dualsense-controller-faq/
