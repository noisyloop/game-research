# Buttons and switches

A button is a transducer that turns a press into a circuit change. Controllers use
several kinds, differing in feel, durability, latency, and whether they bounce.

## Conductive rubber-dome / membrane (standard gamepad buttons)

The dominant console button — face buttons and D-pad — is a **carbon-pill rubber
dome over interdigitated PCB traces**:

- A molded silicone dome with a **conductive carbon "pill"** on its underside sits
  over two **interlaced (interdigitated) copper traces** on the PCB.
- Pressing collapses the dome; the carbon pill **bridges the two traces**, closing
  the circuit. Because the pill has finite resistance, it's a *resistive* short,
  not a clean metal contact.
- The dome's buckling provides the tactile "snap" and the self-return spring.

Cheap and quiet, but the carbon pill wears; a tired dome needs increasing force and
eventually reads intermittently. This is the button equivalent of stick drift.

## Tact (tactile) switches

Small **metal snap-dome momentary switches** (SMD or through-hole), used for
shoulder bumpers, home/menu buttons, and DIY pads. A stainless click-dome buckles
onto a fixed contact — a crisp tactile detent and a clean metallic contact, but one
that **bounces** electrically (see [debouncing](06-signal-chain.md#debouncing)).

## Arcade microswitches (Sanwa / Seimitsu)

Fightstick buttons enclose a **snap-action microswitch** actuated by the plunger:

- **Sanwa OBSF-30** (30 mm snap-in) is the de-facto Japanese arcade standard: an
  internal **SW-68 microswitch**, a non-clicking short-throw feel, operating
  position ≈ 0.85 mm, ~2.5 mm total travel, ~50 gf actuation, ~1 million-operation
  life. The very short pre-travel is why competitive players prize them for
  reaction speed.
- **Seimitsu** buttons are the main alternative — stiffer, slightly longer throw,
  a different click character.

Both use **0.110″ quick-disconnect spade terminals**, so they're hot-swappable — a
core reason the fightstick modding scene is so accessible (see
[ch.06 — DIY](../06-mods-and-tools/04-diy-and-open-hardware.md)).

> **Flag:** exact Sanwa force/travel numbers come from retailer/press summaries;
> confirm against Sanwa's own spec sheet for precise figures.

## Optical switches (fightstick / leverless)

Optical buttons replace the metal contact with an **IR emitter + phototransistor**:
pressing the plunger **interrupts (or unblocks) an infrared beam**, and the
phototransistor's state change registers the press. Two consequences:

- **No mechanical contact bounce**, so firmware debounce can be minimized or
  eliminated — a small latency and consistency win.
- **No contact wear**, since nothing rubs.

**GamerFinger** makes optical pushbuttons (HBFS series) and an optical PCB kit for
the Sanwa **JLF** joystick (replacing the mechanical **TP-MA** contact board; it
uses a 6-pin harness vs the stock 5-pin and needs 5 V power). Leverless
"Flatbox"-style all-button controllers often pair optical or low-profile mechanical
(Kailh/Cherry MX/Gateron) key switches.

## Analog / Hall-effect buttons

Instead of a binary contact, an analog button uses a **magnet on the keystem + a
Hall sensor** to report **continuous travel depth**:

- **Wooting's Lekker switch** is the reference design for the concept (a keyboard
  switch, but the principle transfers): a custom Hall sensor reads a calibrated
  magnet across the full stroke, giving smooth analog actuation with no contact
  bounce/chatter, letting firmware set arbitrary actuation points and feed
  joystick-like analog values into games.
- The same magnet+Hall principle underlies analog *triggers* (see
  [ch.01 — Triggers](03-triggers.md)) and some analog-face-button controllers.

Analog buttons blur the line between "button" and "axis," and they connect directly
to the [Gamepad API's](../05-browser/01-gamepad-api.md) `GamepadButton.value` (a
0.0–1.0 analog reading) and the `touched` flag.

## Comparison

| Type | Feel | Bounce | Wear | Where |
|------|------|--------|------|-------|
| Rubber dome | Soft, mushy | Some | Carbon pill wears | Stock console face/D-pad |
| Tact switch | Crisp click | Yes | Low | Bumpers, menu, DIY |
| Arcade microswitch | Short/snappy | Yes | ~1M+ ops | Fightsticks |
| Optical | Configurable | **None** | **None** | Premium fightsticks/leverless |
| Analog (Hall) | Smooth, adjustable | **None** | **None** | Analog controllers/keyboards |

## Sources

- GamerFinger optical joystick/button kits — https://www.gamerfinger.com/ostick.html
- Focus Attack, *Tech Corner* on the GamerFinger optical PCB for the Sanwa JLF —
  https://support.focusattack.com/hc/en-us/articles/360045635412
- Sanwa OBSF-30 button spec (via retailer listing) —
  https://www.mayflash.com/product/SANWA_OBSF_30_Original_Push_Button.html
- Wooting, *What are Hall-effect keyboard switches?* —
  https://wooting.io/post/what-are-hall-effect-keyboard-switches
