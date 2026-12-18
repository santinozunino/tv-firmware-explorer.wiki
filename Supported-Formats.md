# Supported formats

TV Firmware Explorer recognizes and extracts the following formats.

| Format | Detection | Extraction |
|---|---|---|
| ZIP | `PK\x03\x04` | Built-in |
| TAR | TAR header or tarfile detection | Built-in |
| GZIP | `\x1f\x8b` | Built-in decompression |
| CPIO newc/CRC | `070701` or `070702` | Built-in |
| SquashFS | SquashFS signature | Requires `unsquashfs` |
| UBI | UBI signature | Detection only |
| UBIFS | UBIFS signature | Detection only |
| ELF | `\x7fELF` | Detection only |
| PE | `MZ` | Detection only |
| XZ/BZIP2 | Signature | Detection only |

## External tools

Some vendor images require specialized tools:

- `unsquashfs` - SquashFS extraction
- `ubireader_extract_files` - UBI/UBIFS extraction
- `qemu-*` - binary or system emulation

The program intentionally reports unsupported containers instead of claiming
that an extraction succeeded.
