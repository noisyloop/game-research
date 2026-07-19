# Steam Input

Steam Input is the most widely deployed controller-remapping layer in existence —
it's built into the Steam client and quietly handles controllers for a huge share
of PC gaming. It sits between physical controllers and the game and presents a
*virtualized* controller, so games written for one controller type work with many.

## How it virtualizes

Steam Input operates in two modes:

### 1. Legacy / XInput emulation

Steam reads a wide range of physical pads — Xbox, PlayStation DS4/DualSense, Switch
Pro/Joy-Con, the Steam Controller, the Steam Deck's built-in controls, and many
generic HID pads — and **re-presents them to the game, commonly as an emulated Xbox
360 (XInput) controller**, applying your bindings on the way through. This is why a
"Xbox-only" game happily accepts a DualSense under Steam: the game sees a virtual
Xbox pad, not the DualSense.

This is the same "read real, emit virtual" pattern as the
[Windows remapper stack](02-remapping-tools.md), implemented inside Steam and
cross-platform (it uses [uinput](../04-os-integration/02-linux.md#uinput-creating-virtual-devices)
on Linux).

### 2. Steam Input API (native, action-based)

Games can integrate `ISteamInput` (Steamworks) and consume **action-based
bindings** — abstract game *actions* ("Jump," "Fire") that the player maps to
hardware *in Steam*, not in the game. Key calls include `GetConnectedControllers`,
action-set/handle lookups, and analog/digital action queries. Action-based design
is what enables per-controller button glyphs and community rebinding **without
patching the game** — the game asks "is the Jump action active?" and Steam resolves
which physical input that is.

## Feature set

- **Per-game binding profiles.**
- **Action sets** — context switches (e.g. on-foot vs. in-vehicle bindings).
- **Gyro aiming** — with [touch gating](../01-hardware/04-imu.md#gyro-aiming) on
  supported controllers.
- **Radial and touch menus**, chords, and **activators** (single/double/long press,
  turbo).
- **Full analog control** — dead zones, response curves.
- **Community configurations** — browse and download other players' bindings per
  game from within the binding UI, upvoted by the community.

## The SDL relationship

Valve funds [SDL](../04-os-integration/04-sdl-and-mapping.md) development (SDL's
creator is a Valve employee), and Steam Input shares controller-mapping heritage and
the community controller database with SDL's `SDL_Gamepad`/`GameController`
subsystem. That shared foundation is why SDL-based games and Steam recognize the
same broad device list — support one and you've effectively supported the other.

## Why it matters for developers

A large fraction of your players are running your game's input through Steam Input
whether you integrated it or not (via the XInput-emulation mode). Two practical
consequences:

- Your game may be seeing a *virtual* Xbox pad, which is why "detect a DualSense and
  show PlayStation glyphs" can fail unless you use the Steam Input API or
  [SDL](../04-os-integration/04-sdl-and-mapping.md)'s device info.
- Integrating the Steam Input API gives players first-class rebinding, glyphs, and
  community configs for free — a strong accessibility and quality-of-life win.

## Sources

- Steamworks, *Steam Input* feature docs —
  https://partner.steamgames.com/doc/features/steam_controller
- Steamworks, *ISteamInput* API reference (action-based bindings) —
  https://partner.steamgames.com/doc/api/ISteamInput
- SDL (shared mapping heritage; Valve-funded) — https://www.libsdl.org/
