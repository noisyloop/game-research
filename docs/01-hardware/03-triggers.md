# Triggers and adaptive triggers

Triggers (LT/RT, L2/R2) are analog inputs — they report *how far* they're pulled,
not just pressed-or-not — and the DualSense adds an active force-feedback
mechanism. The sensing is the same story as sticks; the adaptive mechanism is new.

## Potentiometer analog triggers

The classic trigger uses a **single rotary or linear potentiometer** on the
trigger's pivot, forming a resistive divider exactly like a stick axis (see
[ch.01 — Analog sticks](01-analog-sticks.md)): pull depth → tapped voltage →
[ADC](06-signal-chain.md) value, typically reported as 8-bit (0–255, as in
[XInput](../03-console-protocols/01-xbox.md)) or a higher internal resolution. It's
subject to the **same carbon-track wear/drift** as a potentiometer stick, which is
why worn triggers can develop a non-zero resting value or dead spots.

## Hall-effect triggers

The same contactless upgrade sticks get: a **magnet on the trigger arm + a fixed
linear Hall sensor** gives wear-free analog depth. Many premium/aftermarket
controllers advertise "Hall-effect" sticks *and* triggers together. Mechanically
simpler and more durable, at moderate cost.

## DualSense adaptive triggers: an active clutch

The DualSense's headline feature is often misdescribed, so be precise: the adaptive
trigger is an **active electromechanical brake — not a sensor and not a voice
coil.**

- Each trigger houses a **small DC motor driving a worm gear / worm-screw**, which
  drives a **gear/rack (a toothed sector or rack-and-pinion clutch)** that can
  **press against or lock the trigger blade**.
- This creates **programmable mechanical resistance** at any chosen point in the
  pull. The game commands the drive current, so it can simulate bow tension, a
  stuck/heavy trigger, a two-stage "break" like a firearm, recoil pulses, and more.
- The trigger *still* independently reports its analog position (via its own
  Hall/pot sensor), so the game knows both where the trigger is *and* applies
  resistance to it.

iFixit's teardown shows a fully modular motor + gear assembly per trigger, and
Sony's patents (e.g. "Input Device with Sector Geared Feedback Trigger") describe
the clutched worm-gear arrangement. The output-report encoding that selects trigger
mode and parameters is documented in
[ch.03 — PlayStation](../03-console-protocols/02-playstation.md#adaptive-triggers-dualsense);
the exact parameter bytes are reverse-engineered, not vendor-published.

> **Common confusion, corrected:** the adaptive triggers are the *geared clutch*.
> The DualSense's **voice coils** are its **haptic actuators** in the grips (see
> [ch.01 — Haptics](05-haptics.md)) — a completely separate subsystem.

## Why triggers are analog in the first place

Analog triggers let games map continuous pressure to continuous action — throttle,
brake, draw strength, acceleration — rather than a binary press. This is also why
[DirectInput's](../04-os-integration/01-windows.md) habit of collapsing the two
triggers onto a single shared axis (so pulling both cancels out) is such a
notorious compatibility wart: it destroys the independent analog information XInput
preserves.

## Sources

- iFixit, *PS5 Controller Trigger Teardown* — the motor + gear/rack assembly.
  https://www.ifixit.com/Teardown/PS5+Controller+Trigger+Teardown/158397
- Sony, *Input Device with Sector Geared Feedback Trigger* (patent) —
  https://patents.google.com/patent/US20180345136
- Engadget, *The gears behind Sony's adaptive triggers* (teardown coverage).
- See [ch.03 — PlayStation](../03-console-protocols/02-playstation.md) for the
  output-report encoding and `nondebug/dualsense`/`hid-playstation.c` sourcing.
