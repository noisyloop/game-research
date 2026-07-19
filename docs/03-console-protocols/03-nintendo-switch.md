# Nintendo Switch: Joy-Con and Pro Controller

The Switch controllers connect over **Bluetooth HID**, but layer a **custom
Nintendo protocol driven by subcommands** on top of it. The definitive public
reference is **dekuNukem/Nintendo_Switch_Reverse_Engineering**; the Linux
`hid-nintendo` driver (mainline since Linux 5.16) is the production implementation.
Everything below is community-reverse-engineered — robust and widely reproduced,
but not Nintendo-official — and flagged where the numbers are measured.

## The subcommand model

A Switch controller boots in a low-fidelity "simple HID" mode so any host sees a
generic gamepad, then the host *promotes* it into full mode by sending
**subcommands** — configuration commands carried inside output reports. Subcommands
enable the IMU, set the report mode, set player-indicator LEDs, read SPI flash
(calibration), configure rumble, and more. Nothing about the rich feature set works
until the host drives this handshake, which is why third-party drivers must
replicate it.

## Input reports

| Report ID | Meaning |
|-----------|---------|
| `0x3F` | **"Simple HID"** — the low-fidelity default before initialization: buttons + hat + coarse sticks, so an OS sees a generic HID gamepad |
| `0x21` | **Subcommand reply** — standard input + the ACK/response to a host subcommand |
| `0x30` | **"Standard full"** — the real gameplay report, enabled after the host sends the right subcommand |
| `0x31`/`0x32`/`0x33` | Variants of `0x30` carrying NFC/IR (MCU) data |

### The `0x30` "standard full" report layout (from dekuNukem)

| Bytes | Field |
|-------|-------|
| 0 | Report ID (`0x30`) |
| 1 | Timer (increments each packet) |
| 2 | Battery (high nibble) + connection info (low nibble) |
| 3–5 | Button state (Right / Shared / Left) |
| 6–8 | Left stick, **12-bit packed** (3 bytes → X and Y) |
| 9–11 | Right stick, 12-bit packed |
| 12 | Vibration/rumble input-report flag |
| 13–48 | **IMU:** 3 successive frames × (3-axis accel + 3-axis gyro), each value int16 LE |

The IMU carries **three frames per report** because the sensor (an STMicro
**LSM6DS3**) is sampled faster than reports are sent (~1.35 ms sampling vs ~15 ms
report cadence by default). See [ch.01 — IMU](../01-hardware/04-imu.md).

## Output reports

| Report ID | Meaning |
|-----------|---------|
| `0x01` | Rumble data **+ a subcommand** (64-byte packet) — how the host configures the controller |
| `0x10` | Rumble only (no subcommand) |
| `0x03` / `0x11` / `0x12` | MCU (NFC/IR) configuration |

## SPI-flash calibration

Each controller stores factory and user calibration in on-board SPI flash, read via
subcommand `0x10`. Key regions (from `spi_flash_notes.md`):

| Region | Contents |
|--------|----------|
| `0x603D–0x6045` / `0x6046–0x604E` | Factory stick calibration (left / right), 9 bytes each → six 12-bit values, packed 3-bytes-per-2-values |
| `0x6020–0x6037` | Factory IMU calibration (24 bytes: accel + gyro origin/sensitivity) |
| `0x8010` / `0x801B` (guarded by magic `0xB2 0xA1`) | User stick calibration, present only if the user recalibrated |
| `0x8026` (magic `0xB2 0xA1`) | User IMU calibration |
| `0x6000–0x600F` | Serial number |
| `0x6012` | Device type (`0x01` = Joy-Con L, `0x02` = Joy-Con R, `0x03` = Pro) |
| `0x6050–0x6055` | Body / button colors (+ grip colors from firmware 5.0.0) |

The 12-bit packed, calibration-dependent stick encoding is the reason a Switch
controller needs its calibration read before its sticks read correctly — a common
stumbling block for homebrew drivers.

## HD Rumble (linear resonant actuators)

Joy-Con and Pro Controllers use **linear resonant actuators (LRAs)** — Nintendo's
"HD Rumble" — not the eccentric-rotating-mass motors of older pads (developed with
input from Immersion Corp.). The rumble payload in reports `0x01`/`0x10` is **8
bytes = 4 bytes left + 4 bytes right**, each 4-byte block encoding a
**high-frequency band (2 bytes)** and a **low-frequency band (2 bytes)** as
amplitude + frequency, with frequency mapped **exponentially**:

- Low band ≈ 40.875 – 626.286 Hz
- High band ≈ 81.75 – 1252.57 Hz

Because amplitude and frequency are independently controllable across two bands,
HD Rumble can synthesize distinct tactile *textures* rather than a single buzz. See
[ch.01 — Haptics](../01-hardware/05-haptics.md).

## Timing

> **Flag — measured, not official.** dekuNukem measures the IMU polled every
> ~1.35 ms but standard-mode reports emitted ~every 15 ms (~66 Hz) by default over
> Bluetooth, each batching 3 IMU frames. The "Pro at 120 Hz / Joy-Con at 60 Hz"
> figures that circulate are mode- and link-dependent — treat as approximate.

## Sources

- dekuNukem, *Nintendo Switch Reverse Engineering* — the canonical Joy-Con/Switch
  RE project. https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering
  - `bluetooth_hid_notes.md` — input/output report structure, rumble bytes.
  - `bluetooth_hid_subcommands_notes.md` — subcommand catalog.
  - `spi_flash_notes.md` — calibration/flash memory map.
  - `imu_sensor_notes.md` — LSM6DS3 IMU details.
- Linux `hid-nintendo` (mainline since 5.16) — production implementation of the
  above. `CONFIG_HID_NINTENDO`;
  https://github.com/torvalds/linux/blob/master/drivers/hid/hid-nintendo.c
