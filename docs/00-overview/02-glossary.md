# Glossary

Every acronym and term of art used in this repository, defined once. Where a term
has a dedicated chapter, it's linked.

## Transduction & hardware

- **ADC (Analog-to-Digital Converter)** — Circuit that samples a continuous
  voltage into a discrete integer. Characterized by *resolution* (bits) and
  *sample rate*. A controller's sticks and analog triggers pass through an ADC.
- **Potentiometer (pot)** — A variable resistor; as a wiper moves along a
  resistive track it forms a voltage divider, producing a position-dependent
  voltage. The traditional analog-stick sensor. Subject to wear → *drift*.
- **Hall-effect sensor** — A sensor whose output voltage varies with the magnetic
  field passing through it. Used for *contactless* sticks/triggers: a magnet on
  the moving part, a fixed sensor. No mechanical contact, so no wiper wear.
- **TMR (Tunnel Magnetoresistance)** — A newer magnetic sensing technology, more
  sensitive and lower-power than Hall, appearing in premium "no-drift" sticks.
- **Stick drift** — Spurious non-zero stick output at rest, classically caused by
  wear/contamination of a potentiometer's track or an inadequate dead zone.
- **Dead zone** — A region around center where small stick outputs are forced to
  zero to hide noise and drift. Can be applied in firmware or by the game.
- **Debounce** — Filtering out the rapid make/break "bounce" of a mechanical
  switch so one press registers as one event. Done with an RC circuit or in
  firmware with a time window.
- **ERM (Eccentric Rotating Mass)** — A rumble motor: a DC motor spinning an
  off-center weight. Cheap, but slow to spin up/down; frequency and amplitude are
  coupled.
- **LRA (Linear Resonant Actuator)** — A haptic actuator: a mass on a spring
  driven at its resonant frequency by an AC signal. Faster and more controllable
  than an ERM; the basis of "HD"/high-fidelity rumble.
- **Voice-coil actuator (VCM/VCA)** — A wideband linear actuator (like a speaker
  motor) used for the DualSense's haptics and adaptive-trigger resistance.
- **IMU (Inertial Measurement Unit)** — A combined **MEMS accelerometer** (linear
  acceleration, incl. gravity) and **gyroscope** (angular velocity), used for
  motion/gyro aiming and orientation via *sensor fusion*.
- **MEMS (Micro-Electro-Mechanical Systems)** — Tiny mechanical structures etched
  in silicon; how modern accelerometers and gyroscopes are built.
- **Capacitive sensing** — Detecting a finger by the change in capacitance it
  causes. Used in the DualShock/DualSense touchpad and the Steam Controller's
  touch-sensitive surfaces.

## Transport & protocol

- **HID (Human Interface Device)** — A USB/Bluetooth device class for input
  peripherals. Its key idea: the device self-describes its data format so the host
  needs no custom driver. See [ch.02](../02-signal-and-transport/01-usb-hid.md).
- **HID report** — The packed byte array a HID device sends (input report) or
  receives (output report, e.g. rumble). Its layout is fixed per report ID.
- **HID report descriptor** — A bytecode the device sends at enumeration that
  tells the host how to parse every report: which bits are which button/axis, and
  their logical/physical ranges and *usages*.
- **HID Usage / Usage Page** — A standardized numeric label for the *meaning* of a
  control (e.g. Generic Desktop page `0x01`, usage `0x30` = X axis, usage `0x05` =
  Game Pad). Defined by the **USB-IF HID Usage Tables**.
- **Endpoint** — A USB source/sink of data. Controllers use an **interrupt IN**
  endpoint polled by the host at a fixed interval (`bInterval`).
- **Polling rate** — How often the host samples the device, e.g. 125 Hz (8 ms),
  250 Hz, 500 Hz, 1000 Hz (1 ms). See [latency](../02-signal-and-transport/03-latency-and-polling.md).
- **BLE / Bluetooth LE** — Low-energy Bluetooth. HID over BLE uses **HOGP** (HID
  over GATT Profile). "Classic" Bluetooth HID uses a different profile (HIDP).
- **2.4 GHz proprietary radio** — A vendor's own radio protocol (Xbox Wireless,
  most "gaming" wireless dongles) in the 2.4 GHz ISM band, not Bluetooth. The USB
  dongle re-presents the device to the host.
- **CRC (Cyclic Redundancy Check)** — An integrity checksum. The DualSense appends
  a CRC-32 to its Bluetooth reports.

## Console protocols

- **XInput** — Microsoft's Windows API and *fixed controller model* for
  Xbox-compatible controllers (two sticks, two triggers, D-pad, standard buttons,
  up to 4 pads). See [ch.03/Xbox](../03-console-protocols/01-xbox.md).
- **GIP (Game Input Protocol)** — The wire protocol Xbox One/Series controllers
  speak over USB and Xbox Wireless.
- **GameInput** — Microsoft's modern input API (in the GDK), a superset of XInput,
  DirectInput, Raw Input, HID, and WGI. See [ch.04/Windows](../04-os-integration/01-windows.md).
- **DirectInput** — Legacy DirectX input API; still enumerates HID game devices
  but deprecated. Notably reports the two triggers as one shared axis.
- **WGI (Windows.Gaming.Input)** — The WinRT input namespace, precursor to
  GameInput.
- **DualShock 4 (DS4) / DualSense** — Sony's PS4 / PS5 controllers.
- **Adaptive triggers** — The DualSense's motorized triggers that can apply
  programmable resistance.
- **Joy-Con / Pro Controller** — Nintendo Switch controllers; Bluetooth HID with a
  *subcommand* system and SPI-flash calibration.

## OS & application

- **Raw Input** — Low-level Windows API delivering minimally processed HID input
  via `WM_INPUT`.
- **evdev** — Linux's generic event device interface at `/dev/input/eventX`.
- **hidraw** — Linux raw HID access at `/dev/hidrawN`, bypassing the kernel's HID
  parser; how userspace drives features the kernel doesn't model.
- **uinput** — Linux facility to create *virtual* input devices from userspace;
  used by remappers and Steam Input.
- **SDL** — Simple DirectMedia Layer; the dominant cross-platform input
  abstraction, with a community mapping DB (`gamecontrollerdb.txt`).
- **GameController.framework** — Apple's high-level controller API on macOS/iOS.
- **Gamepad API** — The W3C browser API for reading controllers, with a normalized
  "Standard Gamepad" mapping. See [ch.05](../05-browser/01-gamepad-api.md).
- **WebHID / WebUSB** — Browser APIs for talking to HID/USB devices directly,
  behind a permission prompt.

## Tools & ecosystem

- **ViGEmBus** — A Windows kernel driver that emulates a *virtual* Xbox/DS4
  gamepad; the backbone of many remappers.
- **HidHide** — A Windows filter driver that hides a physical controller from
  applications so only the virtual one is seen.
- **Steam Input** — Valve's remapping/normalization layer inside Steam.
- **GP2040-CE** — Open-source RP2040 firmware for arcade sticks / leverless
  controllers.
- **QMK / Vial** — Open-source keyboard firmware, sometimes used for custom input
  hardware.

## Security & RE

- **BadUSB** — A class of attacks where a USB device abuses the trust granted to
  its device class (e.g. a "flash drive" that enumerates as a keyboard and types).
- **MouseJack** — Bastille's 2016 research showing keystroke injection against many
  non-Bluetooth 2.4 GHz wireless mouse/keyboard dongles.
- **Anti-cheat** — Software (often with a kernel driver) that tries to detect
  cheating, including distinguishing genuine from injected/translated input.
- **Input translator (e.g. XIM, Cronus)** — Hardware/software that converts one
  input device's signals into a console's expected controller protocol; used for
  mouse-on-console and cross-device play, and controversial with anti-cheat.
- **usbmon / USBPcap** — Linux/Windows USB capture facilities for sniffing traffic
  in Wireshark.
- **Ghidra** — NSA's open-source reverse-engineering/disassembly suite, usable on
  controller MCU firmware.
