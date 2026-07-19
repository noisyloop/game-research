# Latency and polling: where the milliseconds go

"Input lag" is one of the most marketed and least understood controller specs.
This document builds an honest model of end-to-end latency, shows where each
millisecond comes from, and explains why chasing a 1000 Hz polling rate yields far
less than the number implies.

## The latency budget

Felt latency — finger moves to pixel changes — is the *sum* of contributions from
every layer in [the pipeline](../00-overview/00-the-input-pipeline.md). Rough,
order-of-magnitude figures (measured community numbers, not vendor specs):

| Stage | Typical | What drives it |
|-------|---------|----------------|
| Sensor + debounce | ~0–8 ms | Button debounce window dominates; analog sticks add ~none |
| ADC + firmware packing | <1 ms | Sampling and report assembly on the MCU |
| Transport poll interval | 1–8 ms (USB); 2–15+ ms (wireless) | `bInterval` for USB; air-time + retransmit for radio |
| OS input stack | ~0–2 ms | Driver + API delivery |
| **Application sampling** | **up to one frame (16.7 ms @ 60 fps)** | The game reads input once per frame |
| Simulation + render + present | 1–3 frames | Engine pipeline depth, v-sync, buffering |
| Display | 3–20+ ms | Panel response, processing, refresh interval |

Two stages dominate and *neither is the controller*: the **application's
once-per-frame polling** and the **display pipeline**. This is the single most
important fact about input latency.

## Why polling rate matters less than the box claims

The **polling interval** sets the *maximum age* of the freshest input sample when
the host reads it, and its *average* contribution is *half* the interval:

| Polling rate | Interval | Avg added latency | Worst case |
|--------------|----------|-------------------|-----------|
| 125 Hz | 8 ms | 4 ms | 8 ms |
| 250 Hz | 4 ms | 2 ms | 4 ms |
| 500 Hz | 2 ms | 1 ms | 2 ms |
| 1000 Hz | 1 ms | 0.5 ms | 1 ms |

Going from 125 Hz to 1000 Hz removes ~3.5 ms of *average* latency. Against a
60 fps frame time of 16.7 ms and a display adding 10+ ms, that 3.5 ms is real but
minor. The bigger honest benefit of a high poll rate is **lower jitter** (more
consistent timing) and **finer temporal resolution** for fast inputs — not a
dramatic lag reduction. Marketing that implies 1000 Hz "eliminates lag" is
overselling; the frame loop and panel set the floor.

### The aliasing subtlety

If the game samples input at 60 Hz and the controller reports at 125 Hz, the game
still only *sees* input 60 times per second — the extra reports are overwritten
before they're read. A higher poll rate mainly helps by ensuring the sample the
game *does* read is fresher and by reducing beat patterns between the two clocks.
Engines that decouple input sampling from rendering (sampling on a separate
high-rate thread, or as late as possible before simulation) extract more of the
benefit.

## Wireless latency

Wireless adds air-time, medium access, and retransmission variability:

- **Proprietary 2.4 GHz** gaming links are tuned for small fixed payloads and can
  approach wired latency (single-digit ms) with low jitter, because the vendor
  controls both ends and skips Bluetooth's general-purpose overhead.
- **Bluetooth** (Classic or BLE) is governed by the **connection interval** — the
  negotiated cadence at which the two devices exchange packets. Larger intervals
  save power but add latency; controllers negotiate small intervals for
  responsiveness. Real-world Bluetooth controller latency commonly lands in the
  ~5–15 ms range with more jitter than wired, though good implementations do
  better.

The takeaway: a well-designed 2.4 GHz dongle can be competitive with wired;
Bluetooth is usually a small, mostly-imperceptible step behind for action games,
but its *jitter* is what sensitive players notice.

## Measuring it honestly

Reliable input-latency measurement isolates layers rather than trusting a single
end-to-end number:

- **High-speed camera** on both the input and the screen (e.g. 240–1000 fps),
  counting frames between actuation and on-screen response — the gold standard for
  *felt* latency, but it measures the whole chain including display.
- **Logic analyzer / instrumented button** to timestamp the electrical switch
  event, isolating the transport + stack contribution from the display.
- **On-host timestamping** (e.g. reading the report arrival time vs. the frame the
  engine consumed it) to separate transport from application sampling.
- Tools and testbeds exist (open hardware latency testers, `evhz`-style
  poll-rate measurement on Linux) but every number must state *what it includes* —
  a "5 ms controller" and a "40 ms system" can be the same device measured
  differently.

## Practical guidance

- For competitive play, the highest-leverage fixes are usually **the display**
  (low-latency mode, high refresh) and **the engine's input timing**, not the
  controller's poll rate.
- A wired connection or a good 2.4 GHz dongle removes wireless jitter cheaply.
- Debounce windows on buttons are a real, often-overlooked contributor; optical
  switches (see [ch.01](../01-hardware/02-buttons-and-switches.md)) sidestep them.
- Treat any single "input lag: X ms" figure with suspicion until you know which
  layers it includes.

## Sources

- USB 2.0 spec — interrupt endpoint `bInterval` and (micro)frame timing (the basis
  of poll-rate math). https://www.usb.org/document-library/usb-20-specification
- Bluetooth Core Specification — connection interval and its latency/power
  trade-off. https://www.bluetooth.com/specifications/specs/
- NVIDIA, *System Latency and how to measure it* (LDAT / Reflex analyzer docs) —
  methodology for whole-chain latency measurement.
  https://www.nvidia.com/en-us/geforce/technologies/reflex/
- Community poll-rate/latency tooling: `evhz` and open latency testers (methodology
  references for isolating transport latency on Linux).
