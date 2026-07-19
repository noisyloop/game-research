# 07 — Reverse engineering

Nearly everything precise in [ch.03](../03-console-protocols/) exists because people
reverse-engineered controllers that ship with no public protocol docs. This chapter
documents the *methodology* — how you figure out what a controller says on the wire
— at an educational level, for the legitimate purposes that dominate the field:
writing drivers, enabling interoperability, building adapters, and understanding
your own hardware.

- [`00-methodology.md`](00-methodology.md) — The overall approach and where to start.
- [`01-usb-bluetooth-sniffing.md`](01-usb-bluetooth-sniffing.md) — Capturing USB and
  Bluetooth traffic (Wireshark/usbmon, USBPcap, btmon, nRF Sniffer, Ubertooth).
- [`02-hid-descriptor-analysis.md`](02-hid-descriptor-analysis.md) — Recovering and
  decoding the HID report descriptor and mapping the live report stream.
- [`03-firmware-analysis.md`](03-firmware-analysis.md) — MCU identification and
  firmware disassembly (Ghidra), and the real-world limits (read-out protection).
- [`04-legal-and-ethics.md`](04-legal-and-ethics.md) — Interoperability,
  DMCA §1201, EULAs, and responsible disclosure. **Read this alongside the rest.**

## Why reverse engineering is the norm here

Microsoft, Sony, and Nintendo publish essentially nothing at the wire-protocol
level (see [ch.03's sourcing caveat](../03-console-protocols/README.md#a-crucial-sourcing-caveat)).
So the entire ecosystem of Linux drivers, third-party controllers, adapters,
[SDL mappings](../04-os-integration/04-sdl-and-mapping.md), and
[open firmware](../06-mods-and-tools/03-open-source-firmware.md) rests on
reverse engineering done for **interoperability** — the broadly accepted, often
legally-protected motivation. The canonical projects (dekuNukem's Switch work,
the DualSense community, the Linux `hid-*` drivers) are exactly this.

## The layered approach

Reverse engineering follows the [signal path](../00-overview/00-the-input-pipeline.md)
inward, cheapest and safest first:

```
  1. Observe behavior      ── plug in, watch what the OS enumerates (lsusb, Device Manager)
  2. Capture the wire      ── sniff USB/BT traffic; recover the HID descriptor + report stream
  3. Correlate            ── press each input, diff the reports, build a byte map
  4. (If needed) firmware  ── dump & disassemble the MCU — hardest, often blocked
```

Most controller RE never needs step 4: capturing and decoding the
[HID reports](../02-signal-and-transport/01-usb-hid.md) (steps 2–3) is enough to
write a driver or adapter. Step 4 is for deep behavior (crypto handshakes, hidden
features) and is frequently impossible without hardware attacks.

## The single most important nuance

**Not every controller is plain HID.** PlayStation and Nintendo controllers are HID
(with vendor-specific reports); **Xbox controllers use proprietary
[GIP](../03-console-protocols/01-xbox.md), not standard HID**, which is why they
need `xpad`/`xone` and don't enumerate as generic gamepads. Knowing which world
you're in determines which tools apply — a mistake that wastes a lot of time if you
assume HID and get GIP.
