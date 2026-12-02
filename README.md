# Fujifilm X-E4 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-E4** (Unknown, Type 6) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (XP5 Signed Setup Envelope)**
- **Firmware Tested**: `FWUP0026.DAT` (v2.01, 50.14 MB)
- **SHA-256**: `ce80e4a88f0fffff998d3144ef51411d8285d16c06e4791c89cd36823769f8c2`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x260274.bin` | `0x260274` | 32-bit | `0x1021000` | `0x129bb60` | 1 | `decompiled/stream_00_0x260274.c.gz` |
| `stream_01_0x5a0274.bin` | `0x5a0274` | 32-bit | `0x1d85000` | `0x1d94588` | 1 | `decompiled/stream_01_0x5a0274.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0026.DAT
node open-camera-firmware.mjs unpack FWUP0026.DAT unpacked/
```
