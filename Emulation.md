# Emulation

TV Firmware Explorer launches QEMU but does not provide a complete TV
hardware emulation environment.

## User-mode emulation

For compatible ARM binaries:

```bash
tvfw emulate qemu-arm \
  --args "-L /usr/arm-linux-gnueabi ./firmware"
```

The target binary and its shared libraries must match the selected QEMU
architecture and emulated sysroot.

## System emulation

System emulation requires:

- a matching QEMU machine or board definition
- a compatible kernel
- a device tree or machine configuration
- a root filesystem
- firmware-specific peripherals and boot configuration

The GUI and CLI pass arguments directly to the selected QEMU executable.
They do not fabricate a TV board definition.

## QEMU installation

Install QEMU using your operating system package manager. Example:

```bash
sudo apt install qemu-user qemu-system
```

The executable name must be available on `PATH`, or the full executable path
must be supplied.
