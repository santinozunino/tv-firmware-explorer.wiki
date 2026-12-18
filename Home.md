# TV Firmware Explorer

TV Firmware Explorer is a cross-platform toolkit for authorized TV firmware
inspection, extraction, decryption, and local QEMU emulation.

## Quick links

- [Installation](Installation)
- [GUI guide](GUI)
- [CLI reference](CLI)
- [Firmware analysis](Firmware-Analysis)
- [Supported formats](Supported-Formats)
- [Decryption](Decryption)
- [Emulation](Emulation)
- [Security and limits](Security-and-Limits)
- [Troubleshooting](Troubleshooting)

## Downloads

The [latest release](https://github.com/santinozunino/tv-firmware-explorer/releases/latest)
provides:

- `tvfw` - native Linux x86-64 executable
- `tvfw.sh` - Linux shell launcher
- `tvfw.exe` - native Windows x86-64 executable

The executable can run with no arguments to open the GUI. Use a command
such as `tvfw inspect firmware.bin` for command-line operation.

## Authorized use

Only analyze firmware you own or are authorized to inspect. The project does
not bypass DRM, secure boot, vendor authentication, or hardware protections.
