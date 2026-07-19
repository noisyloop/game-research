# macOS (and a note on the rest)

macOS has the cleanest modern controller story of the desktop platforms: one
high-level framework that Apple actively steers developers toward, over a
lower-level HID layer.

## GameController.framework

**GameController** is Apple's high-level, recommended controller API across macOS,
iOS, and tvOS. Its core types:

- **`GCController`** — a physical or virtual controller (or a snapshot of one).
- **`GCDevice`** — the common device protocol.
- **Profiles** — `GCExtendedGamepad` (the standard dual-stick layout),
  `GCGamepad` (legacy), `GCMicroGamepad` (Apple TV remote).
- **`GCControllerElement`** — buttons, thumbsticks, D-pads, triggers.

Discovery is via `GCController.controllers()`, `GCController.current`, and
`.GCControllerDidConnect` notifications. The framework natively supports **Xbox
Wireless controllers, the DualShock 4, and the DualSense** — including, on recent
OS versions, DualSense adaptive triggers and haptics.

> **Flag:** the exact macOS/iOS version that added DualSense adaptive-trigger and
> haptics support should be confirmed against Apple's release notes if you need a
> precise citation.

Because GameController presents a standardized profile, it's the macOS analogue of
[XInput/GameInput](01-windows.md) or the [Standard Gamepad
mapping](../05-browser/01-gamepad-api.md): the app codes against semantic elements
("button A," "left thumbstick"), not raw HID.

## IOKit HID (the layer beneath)

**IOKit HID** (`IOHIDManager`, `IOHIDDevice`, the `IOKit/hid` family) is the
lower-level user-space HID layer. It's the general path for arbitrary HID devices,
but Apple **explicitly recommends migrating games from raw IOKit HID to
GameController** to avoid device-handling conflicts and to get the standardized
profiles. SDL on macOS uses both GameController and IOKit/HIDAPI under the hood.

## The cross-platform picture

Putting the three desktop platforms side by side clarifies why a cross-platform
abstraction like [SDL](04-sdl-and-mapping.md) exists:

| Platform | High-level API | Low-level layer | Virtual devices |
|----------|---------------|-----------------|-----------------|
| Windows | GameInput / WGI / XInput | Raw Input, DirectInput, HIDClass | ViGEmBus |
| Linux | (SDL / Steam Input) | evdev, hidraw | uinput |
| macOS | GameController | IOKit HID | GameController virtual (`GCVirtualController` on iOS) |

Each platform normalizes controllers *differently*, exposes *different* feature
subsets (e.g. adaptive triggers surface in some paths and not others), and has its
own quirks. A game that wants to support every controller on every OS without
writing three input backends reaches for SDL — which is the subject of the
[next document](04-sdl-and-mapping.md).

## Sources

- Apple, *Game Controller framework* —
  https://developer.apple.com/documentation/gamecontroller
- Apple, *GCController* — https://developer.apple.com/documentation/gamecontroller/gccontroller
- Apple, *Supporting game controllers* (guidance to prefer GameController over raw
  IOKit HID) —
  https://developer.apple.com/documentation/gamecontroller/supporting-game-controllers
