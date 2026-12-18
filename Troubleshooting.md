# Troubleshooting

## GUI does not open

Ensure Tkinter is installed:

```bash
sudo apt install python3-tk
```

On Linux desktops, a graphical session is required. The prebuilt executable
does not bundle the system Tkinter libraries.

## Unsupported container

The file may use a vendor-specific container or a nested image. Run:

```bash
tvfw inspect firmware.bin
```

Try `file`, `strings`, or a specialized extractor. UBI/UBIFS detection is
reported but extraction requires external tools.

## Decryption fails

Check:

- key length and hexadecimal syntax
- IV length and hexadecimal syntax
- AES mode
- GCM tag placement
- whether the vendor uses a custom key derivation scheme
- whether the image contains a vendor-specific header

The tool does not guess keys or vendor derivation algorithms.

## QEMU executable not found

Install QEMU or supply the full executable path:

```bash
tvfw emulate /usr/bin/qemu-arm --args "./firmware"
```

## Windows warning

New unsigned executables may trigger SmartScreen or antivirus warnings.
Download from the official release page and verify the SHA-256 hash.

## Permission denied on Linux

```bash
chmod +x tvfw tvfw.sh
```
