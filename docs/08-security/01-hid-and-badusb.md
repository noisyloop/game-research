# HID as a trust boundary, and BadUSB

The foundational security fact about controllers — and all HID devices — is simple:
**an operating system trusts HID devices implicitly.** A keyboard is, by definition,
allowed to type; a mouse is allowed to move the pointer and click. There is no
user-facing permission prompt to plug in a keyboard. That makes HID a **trust
boundary**, and it's the root of the controller-adjacent attack surface.

## Why HID is trusted by default

HID's great convenience — [no driver needed, the device
self-describes](../02-signal-and-transport/01-usb-hid.md) — is also its security
weakness. The host decides what a device *is*, and therefore what it's allowed to
do, entirely from the device's **self-reported descriptors**. Nothing authenticates
that a device claiming to be a keyboard actually is one, or that a keyboard won't
start typing on its own. Any device that can *claim* to be a keyboard can inject
arbitrary input.

## BadUSB

**BadUSB** — presented by Karsten Nohl and Jakob Lell (SR Labs) at Black Hat USA
2014 — showed that USB device *firmware* can be reflashed so a device silently
re-enumerates as a *different* class: e.g. a flash drive that also registers as a
keyboard. The core lesson is exactly the trust-boundary point: **USB devices are
identified by self-reported descriptors, which are not trustworthy.**

**Keystroke-injection tools** operationalize this. A device (Hak5's USB Rubber
Ducky is the reference; microcontroller boards like the ATtiny85-based Digispark,
the ATmega32u4-based Pro Micro, or a Raspberry Pi Pico can do the same) enumerates
as a **HID keyboard** and "types" a preloaded payload at machine speed. This is
directly relevant to controllers because **controllers are built on those same
MCUs and enumerate over the same HID channel** — the hardware that makes a custom
controller is the hardware that makes an injection device. The difference is
intent, not capability.

> This document describes *why* HID is a trust boundary and *that* injection is
> possible, for defensive purposes. It does not provide payloads or injection
> techniques.

## Where controllers fit

A controller is a HID (or composite) device, so it lives inside this trust boundary:

- A controller *could*, if malicious or compromised, also present a keyboard
  interface and inject input — the composite-device pattern (a wired
  [DualSense is already HID + audio](../03-console-protocols/02-playstation.md#the-usb-audio-quirk))
  shows multiple interfaces on one device is normal and unremarkable to the host.
- A malicious *host* or dongle could push malicious
  [firmware](../07-reverse-engineering/03-firmware-analysis.md) to a controller, or
  a supply-chain-compromised controller could ship with an injection payload.
- The [WebHID/WebUSB blocklists](../05-browser/02-webhid-webusb.md) exist precisely
  so a web page can't use these APIs to *become* a keylogger or reach a keyboard —
  the browser refuses to extend HID's implicit trust to web content.

## Defenses

Because you can't authenticate a HID device from its descriptors, defenses focus on
*controlling what's allowed to connect and bind*:

- **USB device allowlisting / port control** — Windows device-installation policy,
  **USBGuard** on Linux — permit only known devices and block or prompt on new HID
  devices.
- **Disable automatic driver binding** for unexpected HID classes; alert on a new
  keyboard appearing.
- **Physical port control** — data-blocking adapters, disabled ports, and locked-down
  kiosks for high-risk environments.
- **Behavioral detection** — a "keyboard" that types a scripted payload at
  superhuman speed and consistency is detectable by input-timing heuristics (the
  same idea anti-cheat uses for
  [input integrity](03-input-integrity-and-anticheat.md)).
- **Keep firmware updatable and signed** on devices you build/ship, to resist
  BadUSB-style reflashing.

## The takeaway

HID's usability and HID's insecurity are the *same property*: trust based on
self-reported identity. You can't fix that at the HID layer without breaking
plug-and-play, so real defenses live *around* it — controlling connections and
watching behavior. Every controller is inside this boundary, which is why "it's just
a game controller" is not a security argument.

## Sources

- SR Labs (Nohl/Lell), *BadUSB — On accessories that turn evil* (Black Hat USA
  2014) — https://srlabs.de/bites/usb-peripherals-turn/
- Hak5 USB Rubber Ducky (reference HID keystroke-injection device) —
  https://shop.hak5.org/products/usb-rubber-ducky
- USBGuard (Linux USB device allowlisting) — https://usbguard.github.io/
- Microsoft, *Device installation restrictions* (Windows device control) —
  https://learn.microsoft.com/windows/security/operating-system-security/device-management/
