# Firmware analysis

The deepest — and hardest — layer of controller reverse engineering is the
controller's own firmware. You go here only when
[traffic analysis](01-usb-bluetooth-sniffing.md) and
[descriptor decoding](02-hid-descriptor-analysis.md) can't answer your question:
crypto handshakes, hidden features, exact
[adaptive-trigger](../03-console-protocols/02-playstation.md#adaptive-triggers-dualsense)
parameter semantics. Be warned up front: **obtaining the firmware image is usually
the hard part, and often impossible** without hardware attacks.

## Step 1: identify the MCU

Before any disassembler, identify the chip — that fixes the CPU architecture and
memory map. Sources: package markings (read under magnification), FCC ID teardown
photos, and datasheets. Common controller MCU families:

| Family | Core | Notes |
|--------|------|-------|
| **Nordic nRF52** | ARM Cortex-M4 | Integrated 2.4 GHz/BLE — very common in wireless controllers/dongles |
| **RP2040** | Dual Cortex-M0+ | The DIY/open-source favorite ([GP2040-CE](../06-mods-and-tools/03-open-source-firmware.md)) |
| **STM32** | Cortex-M0/M3/M4 | Widespread general-purpose |
| **Cypress/Infineon (e.g. Broadcom/Cypress BCM20734)** | — | Bluetooth SoC used in the Switch Joy-Con (per dekuNukem's teardown) |

## Step 2: obtain a firmware image (the hard part)

This is where most efforts stop. Firmware is frequently **read-protected**:

- **STM32 RDP** (read-out protection), **nRF52 APPROTECT / debug lock** — disable
  the debug port so you can't just SWD-dump the flash.
- **Encrypted and/or signed** firmware — even a dumped image may be ciphertext.

Concrete example of the limit: the **DualSense firmware was dumped by the console
scene but remained encrypted** pending decryption — an honest illustration that
"just dump it" is often not available. Bypassing these protections is a hardware
attack (glitching, decapping) that is out of scope here and raises real
[legal](04-legal-and-ethics.md) questions.

## Step 3: disassemble (Ghidra)

If you have an image, the primary tool is **Ghidra** — the free, open-source
reverse-engineering suite from the NSA Research Directorate (IDA Pro and
radare2/Cutter are alternatives). For bare-metal MCU firmware you typically must:

1. Set the correct **ARM Cortex-M base address / load offset** (from the datasheet's
   memory map).
2. Locate the **vector table** (reset vector, interrupt handlers) to find entry
   points.
3. Import an **SVD file** (the vendor's CMSIS peripheral definitions) via a community
   SVD-loader so memory-mapped peripherals (GPIO, ADC, USB, radio) get labeled — this
   turns an opaque `*(uint32_t*)0x40020000 = ...` into `GPIOA->MODER = ...`.

From there you trace how the firmware reads the ADC/GPIO, builds
[HID reports](../02-signal-and-transport/01-usb-hid.md), and handles output
reports — the [signal chain](../01-hardware/06-signal-chain.md) as compiled code.

## When firmware analysis is worth it

- Understanding a **crypto/auth handshake** (e.g. why an
  [adapter](../06-mods-and-tools/04-diy-and-open-hardware.md) must re-authenticate).
- Recovering **exact encodings** that traffic analysis leaves ambiguous.
- Security research on the controller itself (see [ch.08](../08-security/)).

For simply writing a driver or mapping, you almost never need this — the
[traffic + descriptor](00-methodology.md) approach suffices, which is why the
canonical projects rarely required firmware dumps.

## Sources

- Ghidra — https://ghidra-sre.org/ · https://github.com/NationalSecurityAgency/ghidra
- Pen Test Partners, *Taming the dragon: reverse engineering firmware with Ghidra* —
  https://www.pentestpartners.com/security-blog/taming-the-dragon-reverse-engineering-firmware-with-ghidra/
- wrongbaud, *Writing a Ghidra loader* (STM32 base-address/vector-table handling) —
  https://wrongbaud.github.io/posts/writing-a-ghidra-loader/
- dekuNukem Switch teardown (BCM20734 identification) —
  https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering
