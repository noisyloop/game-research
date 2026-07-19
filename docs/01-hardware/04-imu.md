# IMU: accelerometers, gyroscopes, and sensor fusion

Modern controllers (DualShock 4/DualSense, Switch Joy-Con/Pro, Steam Controller)
carry an **Inertial Measurement Unit** — a MEMS accelerometer plus a MEMS
gyroscope — enabling motion controls and, crucially, **gyro aiming**. The two
sensors are complementary, and combining them well is the whole game.

## MEMS accelerometer: a capacitive proof mass

A MEMS accelerometer is a **micro-machined silicon proof mass on flexible springs**
with **interdigitated comb-capacitor plates**. Acceleration displaces the mass,
changing the gap — and thus the capacitance — between the moving and fixed fingers
in a differential pair. Readout electronics convert ΔC → voltage → acceleration.

The key property: an accelerometer always feels **gravity** as a constant 1 g
down-vector. So over the long term it gives a **drift-free (but noisy) reference**
for tilt (pitch and roll) — you can always find "down."

## MEMS gyroscope: Coriolis on a vibrating mass

A MEMS gyroscope has a **proof mass electrostatically driven into continuous
resonant vibration** (the "drive mode," via comb-drive plates). When the device
**rotates**, the **Coriolis force** deflects the mass *orthogonally* to its
vibration (the "sense mode"), by an amount proportional to angular rate. That
deflection is read as a change in sense-axis capacitance → angular velocity. Many
are **tuning-fork** designs (e.g. the ST L3G4200D, an early 3-axis part; the Switch
uses an **LSM6DS3** combined accel+gyro).

The key property: a gyro is **accurate short-term** but you must **integrate rate
to get angle**, and any small bias integrates into growing error — so it **drifts
long-term**.

## Sensor fusion: combining the two

The sensors' weaknesses are opposite, which is exactly why fusing them works:

| | Accelerometer | Gyroscope |
|---|---|---|
| Short-term | Noisy | **Accurate** |
| Long-term | **Accurate** (gravity ref) | Drifts (bias) |

Fusion **trusts the gyro at high frequency** (fast, smooth motion) and **the
accelerometer at low frequency** (to anchor tilt against gravity):

- A **complementary filter** blends them with a simple weighting — cheap and
  adequate for most controllers.
- A **Kalman filter** estimates orientation *and* continuously estimates and
  subtracts the gyro bias as a state variable, quantifying uncertainty — more
  accurate, more compute.
- A **magnetometer**, if present, corrects yaw (which gravity alone can't).

### Drift and calibration

Consumer MEMS gyro **bias drift is ~0.1–10 °/s**; even 1 °/s integrates to ~60° of
error in a minute. So controllers **auto-calibrate**: when firmware detects the
controller is stationary (near-zero motion), it re-measures and subtracts the
zero-rate bias. Factory calibration (origin and sensitivity) is stored in the
controller — for the Switch, in
[SPI flash](../03-console-protocols/03-nintendo-switch.md#spi-flash-calibration).

## Gyro aiming

The most impactful use of the IMU in gameplay is **gyro aiming**: mapping angular
rate directly to camera/reticle motion for fine aim, on top of stick-based coarse
aim. The standard UX refinement is to **gate it by touch** — the gyro only steers
while a finger rests on the stick or touchpad — so setting the controller down
doesn't drift the aim. This touch-to-enable pattern appears on the Steam Controller
and Steam Deck (see [ch.01 — Capacitive touch](07-capacitive-touch.md)) and is
increasingly exposed to games via [Steam Input](../06-mods-and-tools/01-steam-input.md).

## How the IMU reaches the host

The MCU reads the IMU over I²C/SPI, often faster than it sends reports — the Switch
batches **three IMU frames per HID report** because it samples ~every 1.35 ms but
reports ~every 15 ms. The int16 accel/gyro values ride in the
[HID report](../02-signal-and-transport/01-usb-hid.md) (frequently in a
[vendor-defined region](../02-signal-and-transport/01-usb-hid.md#vendor-defined-usages-the-escape-hatch)),
which is why motion is only available to software that knows the vendor format.

## Sources

- MEMS Journal, *Motion sensing in the iPhone 4: MEMS gyroscope* — tuning-fork
  operation, ST L3G4200D. https://www.memsjournal.com/2011/01/
- *A review of MEMS vibrating gyroscopes* (peer-reviewed) — Coriolis + capacitive
  sensing. https://pmc.ncbi.nlm.nih.gov/articles/PMC9571586/
- *Gyro Drift Correction for an Indirect Kalman Filter Based Sensor Fusion Driver*
  (MDPI Sensors) — bias estimation. https://www.mdpi.com/1424-8220/16/6/864
- DigiKey, *Apply Sensor Fusion to Accelerometers and Gyroscopes* — fusion
  trade-offs. https://www.digikey.com/en/articles/apply-sensor-fusion-to-accelerometers-and-gyroscopes
- Switch IMU (LSM6DS3): dekuNukem `imu_sensor_notes.md` —
  https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering
