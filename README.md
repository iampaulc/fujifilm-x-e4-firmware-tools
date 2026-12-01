# fujifilm-x-e4-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-E4** (`FWUP0026.DAT`, v2.01).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-E4** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0026.DAT` (v2.01, 50.14 MB) |
| **Container Type** | Type 6 |
| **Support Status** | **READ-ONLY (XP5 Signed Setup Envelope)** |
| **SHA-256** | `ce80e4a88f0fffff998d3144ef51411d8285d16c06e4791c89cd36823769f8c2` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x129bb60` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x5a0274.bin` | `0x5a0274` | 32-bit | `0x1d85000` | `0x1d94588` | 1 | `decompiled/stream_01_0x5a0274.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0026.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0026.DAT
node open-camera-firmware.mjs unpack FWUP0026.DAT unpacked/
```
