# Xbox: XInput, GIP, and Xbox Wireless

The Xbox controller is the *de facto* PC standard: most PC games target its
button/axis model, and "does it work with XInput?" is the practical compatibility
question. But the clean XInput model the game sees is several layers removed from
what actually crosses the wire.

## XInput: the fixed host-side model

**XInput** is a flat C API (`xinput.h`, `XInput1_4.dll` on modern Windows) that
exposes a **fixed, idealized controller** rather than raw HID. A game calls
`XInputGetState()` and receives an `XINPUT_STATE` containing an `XINPUT_GAMEPAD`
struct. The model is deliberately uniform so every "XInput device" looks
identical, which is exactly why it became the target everyone codes to.

`XINPUT_GAMEPAD` (from Microsoft's Win32 reference):

```c
typedef struct _XINPUT_GAMEPAD {
    WORD  wButtons;        // digital button bitmask (below)
    BYTE  bLeftTrigger;    // analog, 0–255
    BYTE  bRightTrigger;   // analog, 0–255
    SHORT sThumbLX;        // left stick X,  -32768..32767, 0 = center
    SHORT sThumbLY;        // left stick Y
    SHORT sThumbRX;        // right stick X
    SHORT sThumbRY;        // right stick Y
} XINPUT_GAMEPAD;
```

Button bitmask (exact values):

| Button | Mask | Button | Mask |
|--------|------|--------|------|
| `DPAD_UP` | `0x0001` | `LEFT_SHOULDER` | `0x0100` |
| `DPAD_DOWN` | `0x0002` | `RIGHT_SHOULDER` | `0x0200` |
| `DPAD_LEFT` | `0x0004` | *(0x0400 Guide — reserved/undocumented)* | |
| `DPAD_RIGHT` | `0x0008` | *(0x0800 reserved)* | |
| `START` | `0x0010` | `A` | `0x1000` |
| `BACK` | `0x0020` | `B` | `0x2000` |
| `LEFT_THUMB` | `0x0040` | `X` | `0x4000` |
| `RIGHT_THUMB` | `0x0080` | `Y` | `0x8000` |

This is the origin of the widely-cited **"14 buttons, 2 sticks (4 axes), 2
independent analog triggers"** description: 10 named buttons + 4 D-pad directions.
The **Guide/Xbox button** (bit `0x0400`) is reserved and *not* returned by the
standard public API.

Header constants also define the recommended dead zones —
`XINPUT_GAMEPAD_LEFT_THUMB_DEADZONE = 7849`,
`XINPUT_GAMEPAD_RIGHT_THUMB_DEADZONE = 8689`,
`XINPUT_GAMEPAD_TRIGGER_THRESHOLD = 30` — and XInput supports a **maximum of 4
controllers**.

### XInput's deliberate limitations

XInput cannot expose the Guide button, the Xbox One "impulse triggers"
(trigger-mounted rumble motors), motion, or more than 4 devices. These limits are
by design — and they are the reason a successor API exists.

## GameInput: the modern successor

Microsoft's current guidance is to use **GameInput** for all new code. It ships in
the **Game Development Kit (GDK)** and as the `Microsoft.GameInput` NuGet package,
and is a **functional superset of XInput, DirectInput, Raw Input, HID, and WinRT
input** — a COM-style `IGameInput` interface rather than flat C functions. It
exposes what XInput cannot: impulse-trigger rumble, more than four devices,
keyboards and mice, normalized float values, and lower-latency read-back. Microsoft
even ships **`XInputOnGameInput`**, a drop-in reimplementation of the legacy XInput
API on top of GameInput, so old titles migrate without a rewrite. See
[ch.04 — Windows](../04-os-integration/01-windows.md) for how GameInput fits the
broader stack.

## GIP: the actual wire protocol

Here is the crucial fact that trips up newcomers: **Xbox One and Series
controllers do not speak HID natively over their primary link.** They speak
Microsoft's proprietary, undocumented **GIP (Game Input Protocol)** — a
packet-framed protocol with a message-type header byte, sequence/acknowledgement
bytes, then a payload. GIP runs *identically* over **USB** and over the **Xbox
Wireless** RF link.

Because GIP is not HID, a plain HID stack can't read an Xbox One controller. On
Linux this is why you need the `xpad` driver (or the out-of-tree `xone`/`xow`
drivers) rather than `hid-generic`. Everything publicly known about GIP's framing
comes from reverse engineering — the `xone` driver states its goal is "to be
compatible with Microsoft's Game Input Protocol," derived by capturing dongle↔PC
traffic in Wireshark.

> **Flag:** GIP packet framing and field layouts are entirely reverse-engineered;
> no official spec exists, and details vary across the `xone`/`xow`/`xpad`
> implementations. Treat byte-level GIP claims as community-derived.

### The Bluetooth exception

The **2016-onward Xbox One S / Series controllers additionally support standard
Bluetooth HID** — a *separate*, conventional HID mode used when connected over
Bluetooth rather than Xbox Wireless. This is what the Linux `xpadneo` driver
targets, and it's why a Series controller works over Bluetooth on machines without
an Xbox Wireless dongle. So a single modern Xbox pad can speak GIP (USB / Xbox
Wireless) *or* standard BT-HID depending on how it's connected.

## Xbox Wireless: a proprietary 2.4 GHz radio

"Xbox Wireless" is a **proprietary 2.4 GHz protocol, not Bluetooth.** In the PC
dongle it runs on a **MediaTek MT76xx Wi-Fi-derived chip** — i.e. it's built on
Wi-Fi radio silicon, not Bluetooth. It was designed for low latency and pairs the
controller directly to the console or dongle rather than through a standard
Bluetooth pairing stack. Public knowledge again comes from reverse engineering (the
`xow` driver, whose author leaned on the OpenWrt `mt76` driver since no datasheet
is public). See [ch.02 — Wireless](../02-signal-and-transport/02-wireless.md).

### The predecessor: Xbox 360 wireless

The Xbox 360 used an *earlier, entirely different* proprietary 2.4 GHz protocol,
decodable only by the console or Microsoft's **Wireless Gaming Receiver** on PC.
Its reverse engineering underpins the mainline Linux `xpad` driver.

## The Xbox Adaptive Controller

The **Xbox Adaptive Controller (XAC)** is an accessibility hub, not a new
protocol. It presents to the console as a **standard Xbox controller** (over Xbox
Wireless, Bluetooth, or USB) while exposing, on its rear, **nineteen 3.5 mm jacks**
— each mapping to one controller function (a button, bumper, trigger, or D-pad
direction) — plus **two USB 2.0 ports** for large external joysticks and buttons,
and a headset jack. A person plugs in whatever assistive switches, buttons, or
sticks suit their needs, and the XAC translates them into ordinary Xbox input. It
is the canonical example of how a *standard* controller model enables
accessibility: because the console only sees "a normal Xbox controller," any input
method that can drive the XAC's jacks works with every game. (Sony's analogous
product is the **Access controller**, with four expansion ports.)

## Sources

- Microsoft Learn, *XINPUT_GAMEPAD structure* —
  https://learn.microsoft.com/windows/win32/api/xinput/ns-xinput-xinput_gamepad
  (struct fields, button bitmasks, value ranges).
- Microsoft Learn, *XInput Game Controller APIs* —
  https://learn.microsoft.com/windows/win32/xinput/xinput-game-controller-apis-portal
  (4-controller limit, dead-zone constants).
- Microsoft Learn, *GameInput overview* and *Porting from XInput* —
  https://learn.microsoft.com/gaming/gdk/docs/features/common/input/overviews/input-overview
  · https://learn.microsoft.com/gaming/gdk/_content/gc/input/porting/input-porting-xinput
  (GameInput as a superset; `XInputOnGameInput`; impulse triggers).
- `medusalix/xone` — reverse-engineered GIP driver (USB + Xbox Wireless).
  https://github.com/medusalix/xone
- `medusalix/xow` — Xbox Wireless dongle driver (MT76xx, proprietary 2.4 GHz).
  https://github.com/medusalix/xow
- `atar-axis/xpadneo` — Bluetooth-HID driver for post-2016 Xbox controllers
  (distinct from GIP). https://github.com/atar-axis/xpadneo
- Linux `drivers/input/joystick/xpad.c` — mainline Xbox driver, Xbox 360 wireless
  and Xbox One notes. https://github.com/torvalds/linux/blob/master/drivers/input/joystick/xpad.c
- Xbox Adaptive Controller — https://www.xbox.com/accessories/controllers/xbox-adaptive-controller
