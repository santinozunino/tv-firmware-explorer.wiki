# Firmware analysis

## Initial inspection

Start by calculating a hash and identifying the container:

```bash
tvfw inspect firmware.bin
```

The hash can be compared with vendor or user-provided checksums. Entropy
helps distinguish compressed/encrypted data from structured firmware.

## Extraction

```bash
tvfw extract firmware.bin -o extracted
```

After extraction, inspect the resulting files:

- ELF executables and shared libraries
- scripts and configuration
- bootloader and kernel images
- filesystem images
- vendor-specific metadata

Use standard local tools such as `file`, `strings`, `readelf`, `objdump`,
`binwalk`, or `unsquashfs` when appropriate.

## Common workflow

1. Preserve the original firmware and calculate SHA-256.
2. Inspect format and entropy.
3. Extract known containers.
4. Identify boot, kernel, root filesystem, and application partitions.
5. Review scripts and configuration.
6. Use QEMU only for compatible binaries and a suitable system environment.

Do not modify the original image. Work on copies.
