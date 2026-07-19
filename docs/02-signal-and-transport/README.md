# 02 — Signal & transport

Once the microcontroller has a **HID report** — a packed array of bytes
representing every axis and button — it has to get that report to the host, and
the host has to know how to read it. This chapter covers the wire.

- [`01-usb-hid.md`](01-usb-hid.md) — The USB HID class: enumeration, report
  descriptors, endpoints, report types, and why "no driver needed" is HID's whole
  point. This is the most important document in the chapter; most other transports
  ultimately present a HID-shaped view.
- [`02-wireless.md`](02-wireless.md) — Bluetooth Classic HID, Bluetooth LE / HOGP,
  and proprietary 2.4 GHz radios (Xbox Wireless, gaming dongles). What changes and
  what stays the same when you cut the cord.
- [`03-latency-and-polling.md`](03-latency-and-polling.md) — Polling rates, where
  the milliseconds actually go, and why "1000 Hz" is oversold.

## The through-line

HID is the lingua franca. USB HID defines the descriptor/report model; Bluetooth
reuses that same descriptor model over its own link (HOGP for BLE, HIDP for
classic). Even proprietary 2.4 GHz controllers usually terminate at a USB dongle
that presents a HID (or XUSB) interface to the OS. So if you understand the USB
HID model in [`01-usb-hid.md`](01-usb-hid.md), you understand 90% of every
transport — the rest is radio details and integrity/latency trade-offs.
