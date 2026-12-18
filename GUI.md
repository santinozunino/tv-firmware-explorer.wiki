# GUI guide

Run the GUI with no arguments:

```bash
tvfw
```

Or explicitly:

```bash
tvfw gui
```

## Explorer

1. Select **Load firmware**.
2. Review the detected container type, size, entropy, SHA-256, and printable
   strings.
3. Select **Extract** and choose an output directory.

The Explorer safely rejects archive paths that would escape the selected
output directory.

## Decrypt

Enter the source, output, key, IV, and AES mode. The GUI supports:

- AES-CBC
- AES-CTR
- AES-GCM

For password-based decryption, enter a password and optional hexadecimal
salt. The GUI derives a 32-byte key with PBKDF2-HMAC-SHA256.

## Emulate

Enter a QEMU executable, arguments, and optional working directory. The
launcher checks that the executable exists before starting it.

QEMU is not bundled. Install the appropriate QEMU package separately.
