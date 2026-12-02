# Nikon D5000 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (12698 functions)** for the **Nikon D5000** (`D5000_0101.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D5000_0101.bin` (7.63 MB)
- **SHA-256**: `8b4a7ca35fa8ae2366e6aff8d2df70e58e23405f15acb2c4ba36abec076bfb44`
- **Modules**: `a770010100.bin`, `b770100d.bin`
- **Ghidra 12.2 Decompilation**: **12698 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (1 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D5000_0101.bin
node open-camera-firmware.mjs unpack D5000_0101.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D5000_0101_mod.bin --brand nikon
```
