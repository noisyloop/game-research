# 05 — The browser

The web platform can read controllers, and it does so with a deliberately narrow,
privacy-conscious surface. This chapter covers the high-level, mapped path (the
Gamepad API) and the low-level escape hatches (WebHID, WebUSB) for hardware that
doesn't fit the standard mold.

- [`01-gamepad-api.md`](01-gamepad-api.md) — The W3C Gamepad API: the object model,
  the Standard Gamepad mapping, the `requestAnimationFrame` polling loop, haptics,
  and the privacy gates.
- [`02-webhid-webusb.md`](02-webhid-webusb.md) — WebHID and WebUSB: raw device
  access, the permission/chooser model, protected classes and blocklists, and why
  they're Chromium-only.

## The three-tier model

The web gives you three levels of controller access, each with a different
trade-off between convenience and reach:

| Tier | API | You get | Cost |
|------|-----|---------|------|
| High | **Gamepad API** | A mapped, normalized gamepad (buttons/axes) | Only standard-shaped pads map cleanly |
| Mid | **WebHID** | Raw HID reports for any (non-blocklisted) HID device | Chromium-only; per-device consent |
| Low | **WebUSB** | Raw USB transfers for vendor-class devices | Chromium-only; per-device consent; HID/other classes protected |

A page **cannot silently use any of the three**: the Gamepad API needs a user
gesture *on the gamepad* before it reveals anything, and WebHID/WebUSB need a user
gesture *plus* an explicit device-chooser selection. These gates exist because a
connected controller is a
[fingerprinting vector](../08-security/00-threat-model.md) and raw device access is
a serious capability.

## Why this connects back to the rest of the repo

Everything the browser sees still originates in the same
[HID reports](../02-signal-and-transport/01-usb-hid.md) and passes through the same
[OS input stack](../04-os-integration/) — the browser is just another application
on top. The Standard Gamepad mapping is the web's version of the same
[mapping problem SDL solves](../04-os-integration/04-sdl-and-mapping.md): the HID
descriptor doesn't say "this is the A button," so the platform has to decide.
