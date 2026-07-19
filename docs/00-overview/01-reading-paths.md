# Reading paths

The repository is ordered along the signal path, but you rarely need all of it at
once. Pick the path that matches why you're here.

## If you're a hardware / embedded engineer

You want to know what's inside and how the electrical signal becomes bytes.

1. [Hardware overview](../01-hardware/README.md)
2. [Analog sticks & Hall effect](../01-hardware/01-analog-sticks.md)
3. [Buttons & switches](../01-hardware/02-buttons-and-switches.md)
4. [IMU: gyros & accelerometers](../01-hardware/04-imu.md)
5. [Haptics](../01-hardware/05-haptics.md)
6. [The ADC & signal chain](../01-hardware/06-signal-chain.md)
7. [USB HID](../02-signal-and-transport/01-usb-hid.md) — where your bytes go next
8. [Open-source firmware](../06-mods-and-tools/03-open-source-firmware.md) — build your own

## If you're a game or engine developer

You want reliable cross-platform input and correct feel.

1. [The input pipeline](00-the-input-pipeline.md)
2. [USB HID](../02-signal-and-transport/01-usb-hid.md) and [latency & polling](../02-signal-and-transport/03-latency-and-polling.md)
3. [Console protocols](../03-console-protocols/README.md) — the three you must support
4. [Windows input stack](../04-os-integration/01-windows.md) — XInput vs DirectInput vs GameInput
5. [SDL & cross-platform mapping](../04-os-integration/04-sdl-and-mapping.md)
6. [Steam Input](../06-mods-and-tools/01-steam-input.md) — what your players are actually using

## If you're a web developer

You want a controller working in a browser.

1. [The Gamepad API](../05-browser/01-gamepad-api.md)
2. [WebHID & WebUSB](../05-browser/02-webhid-webusb.md)
3. [Latency & polling](../02-signal-and-transport/03-latency-and-polling.md) — the `requestAnimationFrame` coupling
4. [Console protocols](../03-console-protocols/README.md) — for the standard-mapping quirks
5. [Security: privacy & fingerprinting](../08-security/00-threat-model.md)

## If you're a security researcher

You want the attack surface, the trust model, and the legal lines.

1. [Threat model](../08-security/00-threat-model.md) — read this first, including the legal/ethics section
2. [HID as a trust boundary & BadUSB](../08-security/01-hid-and-badusb.md)
3. [Wireless security](../08-security/02-wireless-security.md)
4. [Input integrity & anti-cheat](../08-security/03-input-integrity-and-anticheat.md)
5. [Reverse-engineering methodology](../07-reverse-engineering/00-methodology.md) and [ethics](../07-reverse-engineering/04-legal-and-ethics.md)
6. [USB/Bluetooth sniffing](../07-reverse-engineering/01-usb-bluetooth-sniffing.md)

## If you're an accessibility / DIY / modding tinkerer

You want to build, adapt, or remap a controller.

1. [Hardware overview](../01-hardware/README.md)
2. [Remapping tools](../06-mods-and-tools/02-remapping-tools.md) and [Steam Input](../06-mods-and-tools/01-steam-input.md)
3. [Open-source firmware](../06-mods-and-tools/03-open-source-firmware.md) (GP2040-CE, HID remappers)
4. [DIY & open hardware](../06-mods-and-tools/04-diy-and-open-hardware.md)
5. [The Xbox Adaptive Controller](../03-console-protocols/01-xbox.md#the-xbox-adaptive-controller) and accessibility notes throughout ch.03
6. [WebHID](../05-browser/02-webhid-webusb.md) — prototype adapters in a browser

## The completist path

Read 00 → 09 in order. It's the story of one byte's life, told forward.
