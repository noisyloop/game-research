# Game Controllers: From Silicon to the Browser

A technically rigorous, source-backed research repository on how modern game
controllers work — the full path from a finger pressing on plastic, through
electrical transduction, microcontrollers, transport protocols, operating-system
input stacks, and all the way into a web page — plus the ecosystem of
remapping tools, open hardware, reverse engineering, and security that surrounds
them.

> **Scope and intent.** This is a *documentation and research* project. It is
> written for engineers, security researchers, accessibility tinkerers, home-brew
> hardware makers, and the merely curious who want an accurate mental model of the
> input pipeline. It contains **no cheats, no anti-cheat bypasses, and no
> instructions for attacking systems you do not own**. The security and
> reverse-engineering chapters are written from a defensive, educational stance
> and stay at the level of *how the ecosystem works and why*, with the legal and
> ethical boundaries called out explicitly. See
> [`docs/08-security/00-threat-model.md`](docs/08-security/00-threat-model.md)
> and [`docs/07-reverse-engineering/00-methodology.md`](docs/07-reverse-engineering/00-methodology.md).

---

## The one-paragraph model

When you push the right stick on a gamepad, a magnet moves over a Hall-effect
sensor (or a wiper slides along a resistive track). That produces an analog
voltage. A microcontroller's **ADC** samples the voltage into a number, packs it
with the state of every button and the other axes into a fixed byte layout called
a **HID report**, and ships that report to the host — over a USB interrupt
endpoint, a Bluetooth HID channel, or a proprietary 2.4 GHz radio link — roughly
125 to 1000 times per second. On the host, a **class driver** parses the report
using a **report descriptor** the device advertised at enumeration, and hands
normalized events up through the operating system's input stack (Raw Input /
XInput / GameInput on Windows; evdev on Linux; GameController on macOS). A game,
or a browser via the **Gamepad API**, reads that state once per frame and turns
"stick pushed 80% right" into motion on screen. Every layer in that sentence is a
chapter in this repository.

---

## How to read this

Start with the [overview](docs/00-overview/), then follow the pipeline in order,
or jump to the layer you care about. The numbering follows the signal path.

| # | Chapter | What it covers |
|---|---------|----------------|
| 00 | [Overview](docs/00-overview/) | The big picture, a glossary, and suggested reading paths |
| 01 | [Hardware & transduction](docs/01-hardware/) | Sticks, buttons, triggers, IMUs, haptics, the ADC, and the physics of turning motion into voltage |
| 02 | [Signal & transport](docs/02-signal-and-transport/) | USB HID, Bluetooth/BLE, proprietary 2.4 GHz radios, latency and polling |
| 03 | [Console protocols](docs/03-console-protocols/) | Xbox (XInput/GIP), PlayStation (DualShock/DualSense), Nintendo Switch |
| 04 | [OS integration](docs/04-os-integration/) | Windows, Linux, macOS input stacks and the SDL abstraction |
| 05 | [The browser](docs/05-browser/) | The Gamepad API, WebHID, and WebUSB |
| 06 | [Mods & tools](docs/06-mods-and-tools/) | Steam Input, remappers, virtual gamepad buses, open-source firmware, DIY hardware |
| 07 | [Reverse engineering](docs/07-reverse-engineering/) | Methodology, USB/Bluetooth sniffing, HID descriptor analysis, ethics |
| 08 | [Security](docs/08-security/) | Threat model, HID/BadUSB trust, wireless attacks, input integrity & anti-cheat |
| 09 | [References](docs/09-references/) | Consolidated, vetted source list |

A guided reading order for different backgrounds is in
[`docs/00-overview/01-reading-paths.md`](docs/00-overview/01-reading-paths.md).

---

## Design principles for this repo

- **Follow the signal.** The structure mirrors the physical journey of an input
  event so that "where does this happen?" always has an answer.
- **Cite vetted sources.** Claims are grounded in primary and well-regarded
  secondary sources — official platform docs (Microsoft Learn, W3C, MDN,
  kernel.org, USB-IF), component datasheets, and the canonical open
  reverse-engineering projects. Each chapter ends with its own reference list and
  everything is aggregated in [chapter 09](docs/09-references/).
- **Distinguish fact from folklore.** The controller world is full of confidently
  repeated myths (polling-rate marketing, "input lag" numbers, drift causes).
  Where a claim is contested or uncertain, it is flagged as such.
- **Defensive and lawful by default.** Security content explains attack surfaces
  to defend them, names the legal boundaries (CFAA, DMCA §1201, EULA/ToS), and
  omits operational detail that has no purpose but misuse.

## Status

Living document. See individual chapter `README.md` files for per-chapter
completeness. Contributions and corrections welcome — accuracy is the whole point.

## License

Content is provided under the repository's [MIT License](LICENSE). Third-party
trademarks (Xbox, PlayStation, DualSense, Nintendo Switch, Joy-Con, etc.) belong
to their respective owners and are used here nominatively for identification and
research only.
