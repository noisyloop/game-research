# 09 — References

A consolidated, vetted source list for the whole repository, grouped by domain. Each
chapter also carries its own inline sources; this is the aggregated index.

## A note on source quality

The controller world has an unusual sourcing situation: **platform vendors publish
almost nothing at the wire-protocol level.** So this repository's evidence base is a
mix of source *types*, and it's worth knowing which is which:

1. **Primary standards & vendor API docs** — USB-IF, W3C, MDN, Microsoft Learn,
   Apple, kernel.org. Authoritative for what they cover (the *host-side* and the
   *standards*).
2. **Production open-source drivers** — the Linux `hid-*` drivers, Chromium's
   gamepad code, SDL. Effectively authoritative for protocol behavior because they
   run on millions of devices; if they were wrong, the hardware wouldn't work.
3. **Canonical reverse-engineering projects** — dekuNukem, nondebug, the `xone`/`xow`
   authors. High-quality but community-derived; treated as such, and flagged inline
   where a claim rests on them.
4. **Datasheets, teardowns, and reputable engineering explainers** — Alps Alpine,
   TI, ST, iFixit. For the hardware layer.
5. **Security research** — Bastille, SR Labs, and the anti-cheat vendors' own
   material. Cited as published, responsibly-disclosed work.

Anything resting on type 3–4 that isn't vendor-confirmed (all polling-rate numbers,
adaptive-trigger encodings, GIP framing, specific silicon inside a given controller)
is **flagged inline** in the relevant chapter. Treat those as measured/derived, not
official.

## See also

- [`links.md`](links.md) — the full categorized URL list.

## Standards & specifications

- **USB-IF, HID Device Class Definition 1.11** — https://www.usb.org/sites/default/files/hid1_11.pdf
- **USB-IF, HID Usage Tables** — https://www.usb.org/hid
- **USB-IF, USB 2.0 Specification** — https://www.usb.org/document-library/usb-20-specification
- **Bluetooth SIG, Core Specification** (HIDP, HOGP) — https://www.bluetooth.com/specifications/specs/
- **W3C, Gamepad API** — https://www.w3.org/TR/gamepad/ · https://w3c.github.io/gamepad/
- **WICG, WebHID** — https://wicg.github.io/webhid/
- **WICG, WebUSB** — https://wicg.github.io/webusb/

## Platform / OS documentation

- **Microsoft Learn** — GameInput, XInput, DirectInput comparison, HID architecture,
  Windows.Gaming.Input:
  https://learn.microsoft.com/gaming/gdk/docs/features/common/input/overviews/input-overview ·
  https://learn.microsoft.com/windows/win32/xinput/xinput-and-directinput ·
  https://learn.microsoft.com/windows/win32/api/xinput/ns-xinput-xinput_gamepad
- **Linux kernel docs** — input subsystem, event codes, uinput, hidraw, HID intro:
  https://docs.kernel.org/input/input.html · https://docs.kernel.org/hid/hidintro.html ·
  https://www.kernel.org/doc/html/latest/hid/hidraw.html
- **Apple** — Game Controller framework:
  https://developer.apple.com/documentation/gamecontroller
- **SDL** — Gamepad API + mapping DB: https://wiki.libsdl.org/SDL3/CategoryGamepad ·
  https://github.com/mdqinc/SDL_GameControllerDB
- **MDN** — Gamepad API, WebHID, WebUSB: https://developer.mozilla.org/docs/Web/API/Gamepad_API
- **Chrome for Developers** — WebHID/WebUSB capability docs:
  https://developer.chrome.com/docs/capabilities/hid · https://developer.chrome.com/docs/capabilities/usb

## Production drivers & reference implementations

- **Linux `drivers/hid/`** (`hid-playstation`, `hid-nintendo`, `hid-sony`, `hid-steam`) and
  `drivers/input/joystick/xpad.c` — https://github.com/torvalds/linux/tree/master/drivers/hid
- **Chromium gamepad** (`dualshock4_controller.cc`, etc.) —
  https://github.com/chromium/chromium/tree/main/device/gamepad
- **`medusalix/xone`** and **`medusalix/xow`** (Xbox GIP / Xbox Wireless) —
  https://github.com/medusalix/xone · https://github.com/medusalix/xow
- **`atar-axis/xpadneo`** (Xbox Bluetooth HID) — https://github.com/atar-axis/xpadneo

## Reverse-engineering projects

- **dekuNukem, Nintendo Switch Reverse Engineering** —
  https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering
- **nondebug/dualsense** — https://github.com/nondebug/dualsense
- **SensePost, DualSense reverse engineering** —
  https://sensepost.com/blog/2020/dualsense-reverse-engineering/
- **PS4/PS5 Developer Wiki** — https://www.psdevwiki.com/ps4/DS4-USB ·
  https://www.psdevwiki.com/ps5/DualSense

## RE tooling

- Wireshark USB capture — https://wiki.wireshark.org/CaptureSetup/USB
- USBPcap — https://desowin.org/usbpcap/
- DIGImend `usbhid-dump` — https://github.com/DIGImend/usbhid-dump
- `hid-tools` — https://gitlab.freedesktop.org/libevdev/hid-tools
- hidapi — https://github.com/libusb/hidapi
- eleccelerator HID descriptor parser — https://eleccelerator.com/usbdescreqparser/
- BlueZ (`btmon`) — https://www.bluez.org/
- Nordic nRF Sniffer for BLE —
  https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE
- Ubertooth — https://github.com/greatscottgadgets/ubertooth
- Ghidra — https://ghidra-sre.org/

## Hardware (datasheets, teardowns, explainers)

- Alps Alpine RKJXV thumbstick — https://tech.alpsalpine.com/e/products/detail/RKJXV122400R/
- TI Hall-effect app note (SLIA086) & DRV5055 datasheet — https://www.ti.com/lit/pdf/slia086 ·
  https://www.ti.com/lit/ds/symlink/drv5055.pdf
- iFixit — stick drift explainer & PS5 trigger teardown —
  https://www.ifixit.com/News/60702/ · https://www.ifixit.com/Teardown/PS5+Controller+Trigger+Teardown/158397
- Wooting Hall-effect switches — https://wooting.io/post/what-are-hall-effect-keyboard-switches
- MEMS gyroscope review (PMC) — https://pmc.ncbi.nlm.nih.gov/articles/PMC9571586/

## Mods, tools, open hardware

- Steam Input — https://partner.steamgames.com/doc/features/steam_controller
- ViGEmBus / HidHide — https://github.com/nefarius/ViGEmBus · https://github.com/nefarius/HidHide
- DS4Windows / x360ce / reWASD / JoyToKey / AntiMicroX —
  https://github.com/Ryochan7/DS4Windows · https://github.com/x360ce/x360ce ·
  https://www.rewasd.com/ · https://joytokey.net/ · https://github.com/AntiMicroX/antimicrox
- GP2040-CE — https://github.com/OpenStickCommunity/GP2040-CE · https://gp2040-ce.info/
- QMK / Vial — https://qmk.fm/ · https://get.vial.today/
- HID Remapper — https://github.com/jfedor2/hid-remapper
- Hit Box / Brook / MayFlash — https://www.hitboxarcade.com/ · https://www.brookgaming.com/ ·
  https://www.mayflash.com/

## Security research

- SR Labs, BadUSB — https://srlabs.de/bites/usb-peripherals-turn/
- Bastille, MouseJack & KeySniffer — https://www.bastille.net/research/vulnerabilities/mousejack/ ·
  https://www.mousejack.com/ · https://www.bastille.net/research/vulnerabilities/keysniffer/
- mame82, Logitech Unifying vulns — https://github.com/mame82/UnifyingVulnsDisclosureRepo
- Hak5 USB Rubber Ducky — https://shop.hak5.org/products/usb-rubber-ducky
- USBGuard — https://usbguard.github.io/
- Anti-cheat vendors — https://www.easy.ac/ · https://www.battleye.com/ ·
  https://www.vanguard.riotgames.com/

## Legal / ethics

- U.S. Copyright Office, §1201 rulemaking — https://www.copyright.gov/1201/
- EFF, Reverse Engineering FAQ — https://www.eff.org/issues/coders/reverse-engineering-faq
