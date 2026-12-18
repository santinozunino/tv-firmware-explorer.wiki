# CLI reference

## Inspect

```bash
tvfw inspect firmware.bin
```

Reports:

- file path and size
- detected format
- Shannon entropy
- SHA-256 hash
- printable string count and sample strings

## Extract

```bash
tvfw extract firmware.zip -o extracted
```

Extracts supported containers to the selected directory.

## Decrypt

AES-CBC:

```bash
tvfw decrypt encrypted.bin -o firmware.bin \
  --key 00112233445566778899aabbccddeeff \
  --iv 000102030405060708090a0b0c0d0e0f \
  --mode CBC
```

AES-CTR:

```bash
tvfw decrypt encrypted.bin -o firmware.bin \
  --key HEXKEY --iv HEXIV --mode CTR
```

AES-GCM with an IV:

```bash
tvfw decrypt encrypted.bin -o firmware.bin \
  --key HEXKEY --iv HEXIV --mode GCM
```

With an IV supplied, GCM input must contain ciphertext followed by a
16-byte authentication tag.

AES-GCM with a 12-byte nonce embedded in the input:

```bash
tvfw decrypt encrypted.bin -o firmware.bin \
  --key HEXKEY --mode GCM
```

Password-based:

```bash
tvfw decrypt encrypted.bin -o firmware.bin \
  --password "password" --salt HEXSALT --mode CBC
```

## Emulate

```bash
tvfw emulate qemu-arm \
  --args "-L /usr/arm-linux-gnueabi ./firmware" \
  --cwd .
```

The `--args` value is split into command arguments.
