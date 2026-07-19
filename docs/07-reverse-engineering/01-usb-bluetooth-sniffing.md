# USB and Bluetooth sniffing

Capturing the traffic between a controller and its host is the workhorse technique
of controller reverse engineering. This document covers the tools for USB and
Bluetooth, and the important practical point that, for a device you own, capturing
your *own host's* traffic is usually easier and more productive than intercepting a
radio link.

## USB analysis

USB HID controllers use the **control endpoint (EP0)** for enumeration and
descriptor/feature requests (`GET_DESCRIPTOR`, `GET_REPORT`/`SET_REPORT`), and an
**interrupt IN endpoint** for the periodic input-report stream (button/axis state,
typically 125 Hz–1 kHz). Output/feature reports (rumble, LEDs) go over the control
endpoint or an interrupt OUT endpoint. See
[ch.02 — USB HID](../02-signal-and-transport/01-usb-hid.md).

### Tools

| Tool | Platform | Role |
|------|----------|------|
| **Wireshark + usbmon** | Linux | Live capture of USB transfers incl. HID reports |
| **USBPcap** | Windows | Kernel USB capture feeding Wireshark |
| **`usbhid-dump`** (DIGImend) | Linux | Dumps report descriptors + live report stream via libusb |
| **`hid-tools`** (`hid-recorder`, `hid-decode`, `hid-replay`) | Linux | Records descriptor + reports from `/dev/hidraw`; human-readable decode; can replay |
| **hidapi** | Cross-platform | Library to talk to HID devices programmatically (feature reports, raw I/O) |
| **`evtest` / `lsusb -v`** | Linux | Decoded input events; verbose descriptor dump |
| **Online HID descriptor parsers** | Web | Decode raw descriptor bytes into usages |

### Typical USB workflow

1. `lsusb -v` (or USBView on Windows) → vendor/product IDs, interfaces, endpoints,
   `bInterval`.
2. `sudo usbhid-dump -es` → the report descriptor **and** a live stream of input
   reports, in one shot. (On Windows, capture in Wireshark via USBPcap.)
3. Decode the descriptor with an
   [online parser](../02-signal-and-transport/01-usb-hid.md) → the report structure.
4. Apply the [diff method](00-methodology.md#step-3-correlate--the-diff-method):
   press inputs, watch which bytes change.
5. Optionally `hid-replay` a capture to reproduce behavior, or use `hidapi` to send
   feature reports (e.g. trigger the
   [DS4 BT full-mode switch](../03-console-protocols/02-playstation.md)).

## Bluetooth sniffing

Wireless controllers use either **Bluetooth Classic HID (BR/EDR)** — e.g. Switch
Joy-Con/Pro, DualShock 4 — or **Bluetooth LE HID (HOGP)**. See
[ch.02 — Wireless](../02-signal-and-transport/02-wireless.md).

### Tools

- **`btmon` / `hcidump`** (BlueZ, Linux) — decode the host↔controller **HCI**
  traffic *from the host side*. This is the standard first step: it needs no extra
  radio hardware and shows the full HID exchange your own machine sees. **For a
  controller you own, this is usually the most productive option** and avoids the
  frequency-hopping/encryption problems of over-the-air capture.
- **Nordic nRF Sniffer for Bluetooth LE** — runs on inexpensive nRF52840 dongles and
  integrates as a Wireshark plugin; the mainstream low-cost **over-the-air BLE**
  solution.
- **Ubertooth One** (Great Scott Gadgets) — open-source 2.4 GHz platform capable of
  Bluetooth **Classic** (BR/EDR) experimentation, which most cheap BLE-only sniffers
  can't do. Classic BR/EDR sniffing remains hard due to adaptive frequency hopping.
- **Commercial sniffers** (Ellisys, Teledyne/Frontline) — the professional
  ground-truth tier.

### The key practical insight

For reverse-engineering *your own* controller, prefer **host-side HCI capture
(`btmon`)** over over-the-air interception. You get the complete, decrypted HID
exchange without fighting AFH, pairing encryption, or radio capture reliability.
Over-the-air sniffing is for when you *can't* be an endpoint (analyzing someone
else's link — which raises the [legal/ethical](04-legal-and-ethics.md) questions).

## Proprietary 2.4 GHz radios

The [Xbox Wireless](../03-console-protocols/01-xbox.md) and generic nRF24-class
dongles are neither USB-visible (until the dongle) nor Bluetooth. Reverse
engineering these (as the `xow`/`xone` authors did) combines **USB capture of the
dongle↔host traffic** (Wireshark) with radio analysis and cross-referencing open
drivers for the radio chip (e.g. OpenWrt's `mt76` for the Xbox dongle's MediaTek
part). The dongle's USB side is usually the tractable entry point.

## Sources

- Wireshark, *Capturing USB* (usbmon / USBPcap) —
  https://wiki.wireshark.org/CaptureSetup/USB
- USBPcap — https://desowin.org/usbpcap/
- DIGImend `usbhid-dump` — https://github.com/DIGImend/usbhid-dump
- `hid-tools` (hid-recorder/decode/replay) — https://gitlab.freedesktop.org/libevdev/hid-tools ·
  https://pypi.org/project/hid-tools/
- hidapi — https://github.com/libusb/hidapi
- BlueZ (`btmon`/`hcidump`) — https://www.bluez.org/
- Nordic nRF Sniffer for BLE —
  https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE
- Ubertooth — https://github.com/greatscottgadgets/ubertooth
