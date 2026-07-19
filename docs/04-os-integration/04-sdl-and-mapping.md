# SDL and the mapping problem

Every platform normalizes controllers differently, and even within a platform the
raw HID ordering isn't standardized. **SDL (Simple DirectMedia Layer)** is the
cross-platform library that hides all of it behind one gamepad model — and its
community **mapping database** is what makes "button 0 is A" reliably true across
thousands of devices. If you write a game and read controllers through SDL, most of
[ch.04](README.md)'s platform differences stop being your problem.

## Two layers: Joystick vs Gamepad

SDL deliberately separates two APIs:

- **Joystick API** — arbitrary numbered axes, buttons, and hats, exactly as the
  hardware presents them. No semantics: axis 3 is "axis 3," not "left trigger."
- **GameController API (SDL2) / Gamepad API (SDL3)** — a *mapped*, semantic layer.
  Inputs are reported by **meaning**: `SDL_GAMEPAD_BUTTON_SOUTH/EAST/WEST/NORTH`,
  `SDL_GAMEPAD_AXIS_LEFTX`, triggers, D-pad. Games code against a standard
  Xbox-style layout regardless of the physical device.

SDL3 API surface (SDL2 uses the `SDL_GameController*` prefix): `SDL_OpenGamepad`,
`SDL_GetGamepadAxis`, `SDL_GetGamepadButton`, `SDL_AddGamepadMapping`,
`SDL_AddGamepadMappingsFromFile`, `SDL_RumbleGamepad`, plus PS5 extras
(`SDL_SetGamepadLED`, DualSense trigger effects).

## The mapping database

The semantic layer needs to know, for each device, *which raw element is which
button*. SDL ships a built-in table, and the community database
**`gamecontrollerdb.txt`** (repo `mdqinc/SDL_GameControllerDB`) extends it. Each
line keys on the controller **GUID** (which encodes bus/vendor/product) plus the
platform, and maps raw joystick elements to the standard layout:

```
03000000...,Xbox Controller,a:b0,b:b1,x:b2,y:b3,leftx:a0,lefty:a1,...
```

Applications load it at runtime with `SDL_AddGamepadMappingsFromFile`. This
database is the practical answer to the
[fundamental mapping problem](README.md#the-recurring-theme-many-views-of-one-device):
HID descriptors standardize *that* a control exists, not *what it means*, so
somebody has to record the correspondence per device — and the community does, once,
for everyone.

## Generating mappings

When a controller isn't in the database, `testcontroller` (SDL3) /
`controllermap` (SDL2) walk you through pressing each input to generate a mapping
string you can contribute back. This is how new controllers get supported without
code changes.

## What SDL uses under the hood

SDL picks the best backend per platform, which is why it "just works":

| Platform | SDL backends |
|----------|--------------|
| Windows | XInput, Raw Input, WGI, HIDAPI |
| Linux | evdev, hidapi |
| macOS | GameController, IOKit/HIDAPI |

For some controllers SDL talks the vendor protocol directly over **HIDAPI** (e.g.
to expose DualSense features), rather than relying on the OS's generic view — the
same "bypass the generic parser for vendor features" pattern seen in
[hidraw on Linux](02-linux.md#userspace-interfaces).

## The Valve connection

Valve funds SDL development (SDL's creator, Sam Lantinga, is a Valve employee), and
[Steam Input](../06-mods-and-tools/01-steam-input.md) shares controller-mapping
heritage and the community controller database with SDL. This is why SDL-based
games and Steam handle the same broad device list — and why supporting SDL gets you
most of the way to supporting whatever a player plugs in.

## Practical guidance

- **Cross-platform game?** Read controllers through SDL's Gamepad API and bundle an
  up-to-date `gamecontrollerdb.txt`. You get Windows/Linux/macOS, hundreds of
  devices, rumble, and (via HIDAPI) many vendor features, for one code path.
- **Odd device not recognized?** Run `testcontroller`, generate a mapping,
  contribute it upstream.
- **Need a feature SDL's mapped layer hides** (raw high-rate motion, custom report
  fields)? Drop to the Joystick API or HIDAPI.

## Sources

- SDL3 Gamepad API reference — https://wiki.libsdl.org/SDL3/CategoryGamepad
- SDL3 `SDL_AddGamepadMapping` — https://wiki.libsdl.org/SDL3/SDL_AddGamepadMapping
- `mdqinc/SDL_GameControllerDB` — community mapping database and format —
  https://github.com/mdqinc/SDL_GameControllerDB
