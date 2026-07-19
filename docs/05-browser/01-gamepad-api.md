# The W3C Gamepad API

The Gamepad API is how a web page reads a controller. It's a **W3C Working Draft**
(developed in the Web Platform Working Group; maintained editor's draft at
`w3c.github.io/gamepad`), broadly interoperable and shipped in all major engines
(Chromium, Gecko/Firefox, WebKit/Safari). It's intentionally minimal and
poll-based.

## The object model

- **`navigator.getGamepads()`** returns a *snapshot* array of `Gamepad` objects
  (with `null` for empty slots). It is a **poll, not a live list** — you call it
  every frame to read fresh state.
- **Events on `window`:** `gamepadconnected` and `gamepaddisconnected`, each a
  `GamepadEvent` with a `.gamepad` property.
- **`Gamepad`:** `id` (implementation-defined name, often includes USB
  vendor/product IDs), `index` (slot), `connected` (bool), `timestamp`
  (`DOMHighResTimeStamp` of the last state update — compare it to detect change),
  `mapping` (`""` unknown, `"standard"`, or `"xr-standard"` for XR), `axes`
  (floats), `buttons` (`GamepadButton[]`).
- **`GamepadButton`:** `pressed` (bool), `touched` (bool — for
  [capacitive/analog buttons](../01-hardware/02-buttons-and-switches.md)), `value`
  (float 0.0–1.0 for [analog triggers](../01-hardware/03-triggers.md)).

## The Standard Gamepad mapping

When `mapping === "standard"`, the browser has recognized an Xbox-style layout and
guarantees these indices (all buttons analog-capable, `value` 0–1; axes normalized
−1..+1):

| Index | Button | | Index | Button |
|-------|--------|---|-------|--------|
| `buttons[0]` | A / cross (bottom face) | | `buttons[9]` | Start / Menu / Options |
| `buttons[1]` | B / circle (right face) | | `buttons[10]` | Left stick press (L3) |
| `buttons[2]` | X / square (left face) | | `buttons[11]` | Right stick press (R3) |
| `buttons[3]` | Y / triangle (top face) | | `buttons[12]` | D-pad Up |
| `buttons[4]` | Left bumper (L1) | | `buttons[13]` | D-pad Down |
| `buttons[5]` | Right bumper (R1) | | `buttons[14]` | D-pad Left |
| `buttons[6]` | Left trigger (L2, analog) | | `buttons[15]` | D-pad Right |
| `buttons[7]` | Right trigger (R2, analog) | | `buttons[16]` | Guide / Home / PS (optional) |
| `buttons[8]` | Back / Select / View | | | |

Axes: `axes[0]` left-stick X (−left/+right), `axes[1]` left-stick Y (−up/+down),
`axes[2]` right-stick X, `axes[3]` right-stick Y.

A pad that doesn't match reports `mapping === ""` and an **implementation-defined**
button/axis order — which is exactly the gap
[WebHID/WebUSB](02-webhid-webusb.md) fills for fightsticks, flight rigs, and DIY
boards.

> **Flag:** exposure of the Guide button (index 16) is browser- and OS-dependent,
> not guaranteed.

## The polling loop and `requestAnimationFrame`

The API is intentionally poll-based — there are no per-button DOM events. The
idiomatic pattern reads pads inside a `requestAnimationFrame` callback so input is
sampled once per rendered frame, immediately before you act on it:

```js
function frame() {
  const pads = navigator.getGamepads();
  const gp = pads[0];
  if (gp) {
    const moveX = gp.axes[0];          // left stick X, -1..1
    const jump  = gp.buttons[0].pressed;
    const throttle = gp.buttons[7].value; // right trigger, 0..1
    // ...apply to game state...
  }
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

The spec recommends polling "as closely as possible to immediately before" the
animation callback and at the animation's frequency (~60 Hz). This couples input
sampling to the frame rate — the same
[once-per-frame latency](../02-signal-and-transport/03-latency-and-polling.md)
consideration that dominates native input lag applies here, and there's no way (in
the standard API) to sample faster than the frame loop.

## Haptics (Gamepad Extensions)

- **`gamepad.vibrationActuator`** is a `GamepadHapticActuator`. Its
  `playEffect(type, params)` returns a Promise; the standard type is
  **`"dual-rumble"`** with independent `strongMagnitude`/`weakMagnitude` (low/high
  motors), plus `duration` and `startDelay`. A newer **`"trigger-rumble"`** effect
  (driven largely by Microsoft Edge) targets Xbox
  [impulse-trigger](../03-console-protocols/01-xbox.md) motors;
  `GamepadHapticActuator.effects` enumerates supported types; `reset()` stops
  playback.
- **Pose (VR):** the extensions defined `GamepadPose`/`GamepadHand`, but **spatial
  VR tracking has migrated to the WebXR Device API** (with the `xr-standard` gamepad
  mapping exposing XR controller buttons/axes). Treat `GamepadPose` as legacy.

## Privacy and security

The Gamepad API is a documented **fingerprinting vector** — a connected gamepad's
`id`, button/axis counts, and mapping add device entropy — so it's gated:

- **Secure context required.** `getGamepads()` works only over HTTPS (plus
  `http://localhost` for dev). Rolled out ~2020–2022.
- **User-gesture gate.** `getGamepads()` returns an empty/placeholder list until a
  **gamepad user gesture** — a real button press or axis movement on a connected pad
  while the page is focused. `gamepadconnected` likewise won't surface a pad until
  that interaction. This blocks silent enumeration.
- **Permissions-Policy.** A `gamepad` directive lets embedding pages allow/deny
  gamepad access to iframes.
- **Background tabs.** Firefox suppresses polling in unfocused/background tabs.

See [ch.08 — Threat model](../08-security/00-threat-model.md) for the
fingerprinting angle in context.

## Sources

- W3C, *Gamepad* (Working Draft + editor's draft) — https://www.w3.org/TR/gamepad/ ·
  https://w3c.github.io/gamepad/
- MDN, *Gamepad API* / *Using the Gamepad API* / *Gamepad.mapping* /
  *GamepadHapticActuator* — https://developer.mozilla.org/docs/Web/API/Gamepad_API ·
  https://developer.mozilla.org/docs/Web/API/Gamepad_API/Using_the_Gamepad_API ·
  https://developer.mozilla.org/docs/Web/API/Gamepad/mapping ·
  https://developer.mozilla.org/docs/Web/API/GamepadHapticActuator
- Mozilla Hacks, *Securing the Gamepad API* (secure-context + fingerprinting
  rationale) — https://hacks.mozilla.org/2020/07/securing-gamepad-api/
