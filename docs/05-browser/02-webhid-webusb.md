# WebHID and WebUSB

The [Gamepad API](01-gamepad-api.md) only covers pads that fit the Standard Gamepad
mapping. Fightsticks, flight/racing rigs, adaptive controllers, DIY boards, and
anything with a nonstandard report descriptor show up (if at all) as `mapping: ""`
with an arbitrary index order. **WebHID** and **WebUSB** are the escape hatches:
they let a web app talk to the raw device and interpret it itself — powering
web-based firmware configurators, cloud-gaming clients, and custom-controller
support. Both are **Chromium-only** and gated behind explicit per-device consent.

## WebHID

**What it does.** Access to HID devices at the report level: enumerate collections,
read the report descriptor, receive **input reports**, and send **output** and
**feature** reports (`sendReport`, `sendFeatureReport`, `receiveFeatureReport`;
`oninputreport` events). It's for devices that are HID-class but not consumed by the
OS as a standard gamepad.

**Provenance.** Incubated in the **WICG**; spec at `wicg.github.io/webhid`.

**Permission model.** Chooser-based:

```js
button.addEventListener('click', async () => {          // must be a user gesture
  const [device] = await navigator.hid.requestDevice({
    filters: [{ vendorId: 0x054c }]                      // e.g. Sony
  });
  await device.open();
  device.addEventListener('inputreport', e => {
    const data = new Uint8Array(e.data.buffer);
    // parse the raw report yourself
  });
});
```

`requestDevice` **must run inside a user gesture** (it throws otherwise), requires a
**secure context**, and opens a **device-chooser dialog** where the user picks a
specific device to grant. `navigator.hid.getDevices()` returns previously granted
devices. Governed by the `hid` Permissions-Policy directive.

**Blocklist.** A maintained `blocklist.txt` (in `WICG/webhid`) plus Chromium's
`hid_blocklist.cc` bar sensitive top-level usages — **keyboards, mice/pointers,
system multi-axis controllers, and FIDO/security-key collections** — so a site
can't use WebHID to keylog or attack authenticators. This is the direct
[trust-boundary](../08-security/01-hid-and-badusb.md) mitigation for giving web
pages HID access.

**Support.** Chromium only: Chrome/Edge/Opera **89+** (March 2021), desktop only.
**Firefox and Safari do not support it** — both filed negative standards positions
citing fingerprinting/device-exposure risk.

## WebUSB

**What it does.** Direct USB access at the transfer level: claim an interface and
issue **control / bulk / interrupt / isochronous** transfers (`device.open()`,
`selectConfiguration`, `claimInterface`, `controlTransferIn/Out`,
`transferIn/Out`). For non-standard-class devices and vendor protocols — including
adapters/controllers that expose a vendor USB interface rather than a clean HID
gamepad.

**Provenance.** WICG; spec at `wicg.github.io/webusb`.

**Permission model.** Same shape as WebHID: `navigator.usb.requestDevice({filters})`
needs a **user gesture** + **secure context** and shows a **device chooser**;
`getDevices()` lists granted devices. Governed by the `usb` Permissions-Policy
directive.

**Protected classes & blocklist.** The spec defines **protected interface classes**
a page may **not** claim — **Audio, HID, Mass Storage, Smart Card, Video, Audio/Video,
Wireless Controller** — precisely so WebUSB can't be used to bypass WebHID's
keyboard/mouse protections or touch storage. A separate `blocklist.txt` bars
specific devices (notably USB security keys). (An "unrestricted WebUSB" relaxation
exists **only for Isolated Web Apps**, not the open web.)

**Support.** Chromium only: Chrome **61+** (2017), Edge 79+, Opera, plus Android
Chrome. **Firefox and Safari do not support it** — both marked the spec harmful.

## How the three APIs relate

The Gamepad API is the safe, high-level, mapped path; WebHID/WebUSB are the
low-level hatches for hardware outside the standard mapping, at the cost of
Chromium-only reach and an explicit consent step. The layering is deliberate:

- A standard pad → use the **Gamepad API**, no prompt beyond the input gesture.
- A HID device the OS won't map (fightstick, custom board) → **WebHID**, with a
  chooser.
- A vendor-class USB device (some adapters) → **WebUSB**, with a chooser — but it
  **can't** claim HID/audio/storage interfaces, so it can't be used to sidestep the
  HID protections.

## A real-world consumer

The open-hardware **HID Remapper** (`jfedor2/hid-remapper`,
[ch.06](../06-mods-and-tools/03-open-source-firmware.md)) is configured through a
**WebHID**-based web app: the RP2040 dongle sits inline between device and host, and
you remap it live from a browser page. It's a clean example of WebHID enabling a
device configurator with no installed software.

## Security notes

Raw device access is a real capability, which is why the model is consent-heavy and
the protections (blocklists, protected classes, user gestures, secure context)
exist. The relevant risks — keylogging via a keyboard-usage HID device, attacking
FIDO authenticators, fingerprinting — are covered in
[ch.08 — HID as a trust boundary](../08-security/01-hid-and-badusb.md). The
blocklists are why those attacks aren't possible through the standard web APIs.

## Sources

- WICG, *WebHID API* spec + repo (incl. `blocklist.txt`) —
  https://wicg.github.io/webhid/ · https://github.com/WICG/webhid
- Chrome for Developers, *Connect to uncommon HID devices* (permission model, user
  gesture, blocklist) — https://developer.chrome.com/docs/capabilities/hid
- WICG, *WebUSB API* spec + repo (protected interface classes, `blocklist.txt`) —
  https://wicg.github.io/webusb/ · https://github.com/WICG/webusb
- Chrome for Developers, *Access USB devices on the web* —
  https://developer.chrome.com/docs/capabilities/usb
- MDN, *WebHID API* / *WebUSB API* — https://developer.mozilla.org/docs/Web/API/WebHID_API ·
  https://developer.mozilla.org/docs/Web/API/WebUSB_API
- Browser support — https://caniuse.com/webhid · https://caniuse.com/webusb
