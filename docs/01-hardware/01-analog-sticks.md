# Analog sticks: potentiometers, Hall effect, and TMR

The thumbstick is the most mechanically stressed analog input on a controller and
the one that fails most famously. Understanding its three sensing technologies
explains both how position becomes a voltage and why "stick drift" happens.

## The mechanical starting point

A thumbstick is a two-axis gimbal: two orthogonal shafts, one per axis, each
mechanically coupled so that tilting the stick rotates each axis' sensor. A spring
returns it to center. Before any electronics, the *feel* — spring tension, the
shape of the gate (circular vs octagonal), and any mechanical slop — is already
determined here, and slop near center is one reason games apply a dead zone.

## Technology 1: carbon-film potentiometers (the baseline)

The conventional stick uses **two rotary potentiometers**, one per axis. Each is a
**3-terminal resistive voltage divider**:

- A fixed **carbon-film (or conductive-plastic) resistive track** has a regulated
  reference voltage (e.g. 3.3 V) across its ends.
- A **wiper** — a metal contact brush mechanically tied to the shaft — slides
  along the track.
- The voltage tapped at the wiper is `V_out = V_ref × (R_wiper→gnd / R_total)`.

So **shaft position is encoded as a fraction of the reference voltage**, which the
[ADC](06-signal-chain.md) digitizes. A centered stick sits near mid-rail
(≈ ½ V_ref). The archetypal module family is the **Alps Alpine "ThumbPointer" /
RKJX-series** (e.g. RKJXV: 10 kΩ total resistance, ~23° max operating angle per
direction, ~2 million-cycle rated life, optional center-push).

> **Flag:** the exact stick inside a given DualShock/Xbox pad is usually an
> unmarked custom Alps/Alps-Alpine module; the RKJXV is *representative of the
> family*, not necessarily the literal console part — verify per teardown.

## Stick drift: the failure physics

"Stick drift" — spurious non-zero output at rest — is a **mechanical
wear-and-contamination failure of the potentiometer**, intrinsic to any
sliding-contact resistive sensor:

- The metal wiper physically **abrades the carbon track** over millions of cycles,
  shedding conductive dust and creating dead spots and high-resistance patches.
- **Contamination** (skin oil, dust, PCB flux) between wiper and track alters the
  tapped resistance.
- The resting wiper voltage **no longer reads mid-rail**, so firmware interprets a
  displacement even when the stick is untouched.

Software **dead zones** mask small offsets but cannot repair a worn track — which
is why drift is progressive and eventually escapes any reasonable dead zone. The
fix is not software; it is a contactless sensor.

## Technology 2: Hall-effect sticks (contactless)

Replace each potentiometer with a **diametrically-magnetized permanent magnet on
the rotating shaft** plus a **fixed linear Hall-effect sensor IC** on the PCB
below. As the stick tilts, the magnet rotates and the magnetic flux component the
sensor sees changes, producing a proportional output. **No physical contact → no
wear → no wear-induced drift.**

**The physics.** The Hall effect uses the **Lorentz force**: in a current-carrying
semiconductor with a perpendicular magnetic field, moving charge carriers are
deflected sideways until the resulting transverse **Hall electric field** balances
the force. The steady-state **Hall voltage** is transverse to the current and
proportional to the flux density `B`. Linear Hall sensors operate in a region where
`V_out ∝ B`.

**Ratiometric output.** Parts like TI's **DRV5055** scale their quiescent voltage
and sensitivity *linearly with supply voltage*, so an ADC referenced to the same
rail reads a supply-independent value — valuable on a controller's noisy 3.3 V
rail. Common drop-in modules include **Gulikit** (electromagnetic/Hall) and
**K-Silver** sticks, popular for Switch/Steam Deck/PS5/Xbox mods.

## Technology 3: TMR (Tunnel Magnetoresistance) sticks

The newest contactless option uses a **magnetic tunnel junction**: two
ferromagnetic layers separated by a thin insulating barrier through which electrons
**quantum-tunnel**; the junction's resistance depends on the *relative
magnetization alignment* of the two layers, which the external magnet steers.
Versus Hall, TMR offers **higher sensitivity and much lower power draw** —
attractive for wireless controllers. Notably, Valve's 2026 Steam Controller uses
TMR thumbsticks.

> **Flag:** TMR's "lower power / more precise" advantage is directionally
> well-supported but the *quantitative* comparison to Hall is vendor/review-sourced,
> not from a neutral datasheet head-to-head.

## Comparison

| | Potentiometer | Hall effect | TMR |
|---|---|---|---|
| Contact | Sliding (wiper) | Contactless (magnetic) | Contactless (magnetic) |
| Drift from wear | **Yes** (progressive) | No | No |
| Power draw | Low | Moderate | **Lowest** |
| Sensitivity | Baseline | High | **Highest** |
| Cost | Lowest | Moderate | Higher |
| Typical use | Most stock controllers | Aftermarket/premium, mod modules | Newest premium (e.g. 2026 Steam Controller) |

## Why the game still needs calibration and dead zones

Even a perfect sensor has per-unit variation in center point and range, and a
mechanical gimbal has some slop. Controllers store **calibration** (see the Switch
[SPI-flash calibration](../03-console-protocols/03-nintendo-switch.md#spi-flash-calibration))
and apply a **dead zone** and often a **response curve** in firmware before packing
the [HID report](06-signal-chain.md). Games frequently apply *another* dead zone on
top, which is why dead-zone settings appear at multiple layers.

## Sources

- Alps Alpine, RKJXV ThumbPointer product page & RKJX catalog —
  https://tech.alpsalpine.com/e/products/detail/RKJXV122400R/ ·
  https://tech.alpsalpine.com/assets/products/catalog/rkjxk.en.pdf
- iFixit, *Sega solved the drift issue almost 30 years ago* — potentiometer wear as
  the cause of drift, and how Hall sensors avoid it.
  https://www.ifixit.com/News/60702/
- TI, *Understanding and Applying Hall-Effect Sensor Datasheets* (SLIA086) and
  *DRV5055* ratiometric linear Hall sensor datasheet —
  https://www.ti.com/lit/pdf/slia086 · https://www.ti.com/lit/ds/symlink/drv5055.pdf
- Gulikit electromagnetic (Hall) anti-drift stick description —
  https://www.gulikit.com/
- Reporting on the 2026 Steam Controller's TMR sticks (e.g. TweakTown coverage).
