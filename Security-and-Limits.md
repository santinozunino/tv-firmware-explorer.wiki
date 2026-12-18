# Security and limits

## Authorized use

Use this project only with firmware you own or are authorized to analyze.
Do not use it to bypass DRM, secure boot, vendor authentication, hardware
locks, or access controls.

## What the project does

- identifies common containers and firmware signatures
- extracts standard archives safely
- decrypts AES-CBC, AES-CTR, and AES-GCM images with known keys
- launches locally installed QEMU
- reports hashes, entropy, and printable strings

## What it does not do

- discover unknown vendor keys
- bypass DRM or secure boot
- defeat hardware-backed encryption
- emulate an arbitrary TV motherboard
- automatically reverse engineer proprietary firmware
- guarantee that a vendor image is safe to execute

## Safety

- preserve original firmware
- work on copies
- inspect untrusted binaries in an isolated environment
- verify hashes before using downloaded executables
- avoid running extracted firmware on a production machine
