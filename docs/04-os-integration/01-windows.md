# The Windows input stack

Windows has accumulated five generations of input APIs, all still shipping, all
presenting overlapping views of the same hardware. This layering is the single
biggest source of controller confusion on PC. This document sorts it out from the
kernel up.

## The layers, bottom to top

```
  Hardware (USB / Bluetooth / Xbox Wireless)
        │
  ┌─────▼──────────────────────────────────────────────┐
  │ Kernel: HIDClass (hidclass.sys) + transport         │  parses HID descriptors
  │  minidrivers: hidusb.sys (USB), hidbth.sys (BT)     │  into collections/usages
  │  Xbox: xusb22.sys / GIP (not HID); xpad on Linux     │
  └─────┬──────────────────────────────────────────────┘
        │
  ┌─────▼───────┬──────────────┬───────────┬────────────┬──────────────┐
  │ Raw Input   │ DirectInput  │ XInput    │ WGI         │ GameInput    │  user-mode APIs
  │ (WM_INPUT)  │ (legacy)     │ (Xbox)    │ (WinRT)     │ (GDK, modern)│
  └─────────────┴──────────────┴───────────┴─────────────┴──────────────┘
        │
     Application / game engine / SDL / Steam Input
```

### Kernel: the HID class driver

USB and Bluetooth HID devices are handled by **`hidclass.sys`** (the HID class
driver) with transport minidrivers **`hidusb.sys`** (USB) and **`hidbth.sys`**
(Bluetooth). This layer reads the device's
[HID report descriptor](../02-signal-and-transport/01-usb-hid.md) and turns raw
reports into structured **collections** and **usages** that the user-mode APIs
consume. **Xbox controllers are the exception:** they speak
[GIP, not HID](../03-console-protocols/01-xbox.md), and bind to the `xusb22.sys`
driver (or the Xbox 360 wireless receiver driver) instead.

### Raw Input

**Raw Input** (`RegisterRawInputDevices`, `WM_INPUT`, `GetRawInputData`) delivers
minimally processed HID input to an application's message queue. It's the
lowest-level *user-mode* general path and can read arbitrary HID usages — gamepads,
keyboards, mice. Games use it for low-latency keyboard/mouse and, occasionally,
raw gamepad access.

### DirectInput (legacy)

**DirectInput** (`IDirectInput8`, `IDirectInputDevice8`) enumerates any HID game
device (Joystick usage `0x04`, Game Pad usage `0x05`), supports many axes, buttons,
POV hats, and force feedback, and reports device GUIDs (vendor/product). It is
**deprecated** — Microsoft recommends against it for new titles — but still ships in
every Windows version, and older games rely on it.

Its infamous wart: **the two analog triggers are collapsed onto a single shared
axis**, so pulling both cancels them out. This is a direct consequence of the
generic HID mapping and is exactly what XInput fixed.

### XInput (Xbox)

**XInput** (`XInputGetState`, `XInputSetState`) targets only **XUSB**
(Xbox-compatible) controllers and exposes the
[fixed Xbox model](../03-console-protocols/01-xbox.md): two sticks, two
*independent* analog triggers, D-pad, standard buttons, up to 4 controllers. Simple
and universally targeted, but limited (no Guide button, no impulse triggers, no
motion, ≤4 pads).

### Windows.Gaming.Input (WGI)

**Windows.Gaming.Input** is the WinRT namespace (`Gamepad`, `RawGameController`,
`ArcadeStick`, `FlightStick`, `ForceFeedback`). Event-driven
(`Gamepad.GamepadAdded`), it supports vibration and impulse triggers and exposes
generic HID pads through `RawGameController`. It works in UWP and Win32 and was the
bridge between XInput and GameInput.

### GameInput (the modern target)

**GameInput** (`IGameInput`, `IGameInputDevice`, `IGameInputReading`) ships in the
**GDK** and as a NuGet package. Microsoft positions it as a **functional superset
of XInput, DirectInput, Raw Input, HID, and WinRT input**, built directly on the
hardware interfaces for **low latency** (most calls are lock-free and thread-safe).
Analog values are normalized floats (triggers 0..1, sticks −1..1) rather than
XInput's `BYTE`/`SHORT`. Microsoft's current guidance: **use GameInput for all new
code**, and use the drop-in `XInputOnGameInput` to migrate legacy titles.

## Why one controller appears as several devices

This is the practical payoff of understanding the layers:

- **All XInput devices *also* enumerate as DirectInput devices.** Microsoft's own
  docs say so — but they should be driven through XInput, not DirectInput, or you
  hit the combined-trigger bug and lose the Guide button. This is why an Xbox pad
  shows up twice in some tools.
- **Third-party pads often ship a vendor XUSB driver** so they masquerade as Xbox
  controllers and gain XInput compatibility, while *also* exposing a native HID
  interface — so a single physical pad can appear simultaneously as a DirectInput
  HID joystick and an XInput controller.
- **Remappers exploit this deliberately.** Tools like
  [DS4Windows](../06-mods-and-tools/02-remapping-tools.md) read a PlayStation pad's
  native HID and feed a *virtual* Xbox pad via
  [ViGEmBus](../06-mods-and-tools/02-remapping-tools.md), then use **HidHide** to
  hide the real device so games don't see both.

## HID usages you'll encounter

The OS recognizes a controller by finding an application collection tagged with a
Generic Desktop usage. From the
[USB-IF HID Usage Tables](../02-signal-and-transport/01-usb-hid.md):

- **Generic Desktop page `0x01`**: Joystick `0x04`, Game Pad `0x05`, Multi-axis
  Controller `0x08`; axes X `0x30`, Y `0x31`, Z `0x32`, Rx `0x33`, Ry `0x34`, Rz
  `0x35`, Slider `0x36`, Hat switch `0x39`.
- **Button page `0x09`**: Button 1, 2, 3, …

## Practical guidance

- **New games:** target **GameInput** (or SDL, which uses the best available
  backend). Fall back to XInput for Xbox-style pads if you must keep it simple.
- **Supporting old controllers / flight sticks / wheels:** you still need
  DirectInput or `RawGameController`, because those devices exceed the XInput model.
- **Debugging "triggers fight each other":** the game is reading the pad through
  DirectInput; use an XInput/GameInput-aware path or a remapper.

## Sources

- Microsoft Learn, *GameInput overview* / *Porting from XInput* —
  https://learn.microsoft.com/gaming/gdk/docs/features/common/input/overviews/input-overview
- Microsoft Learn, *XInput and DirectInput* (the "XInput devices also show as
  DirectInput" and combined-trigger facts) —
  https://learn.microsoft.com/windows/win32/xinput/xinput-and-directinput
- Microsoft Learn, *XInput Game Controller APIs* —
  https://learn.microsoft.com/windows/win32/xinput/xinput-game-controller-apis-portal
- Microsoft Learn, *HID Architecture / HID usages* —
  https://learn.microsoft.com/windows-hardware/drivers/hid/hid-architecture
- Microsoft Learn, *Windows.Gaming.Input namespace* —
  https://learn.microsoft.com/uwp/api/windows.gaming.input
