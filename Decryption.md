# Decryption

The decryption command supports AES-CBC, AES-CTR, and AES-GCM.

## Key formats

Keys and IVs are hexadecimal. Keys must be 16, 24, or 32 bytes:

- 128-bit AES: 32 hex characters
- 192-bit AES: 48 hex characters
- 256-bit AES: 64 hex characters

The IV for CBC and CTR must be 16 bytes.

## CBC

CBC input uses PKCS#7 padding. The tool removes padding after decryption.
If padding is invalid, decryption fails rather than returning a
success-shaped result.

## CTR

CTR uses the provided 16-byte IV as its initial counter block.

## GCM

GCM authenticates the ciphertext. Authentication failure is reported.

With `--iv`, input format:

```text
ciphertext || 16-byte tag
```

Without `--iv`, input format:

```text
12-byte nonce || ciphertext || 16-byte tag
```

## Password derivation

Password mode derives a 32-byte AES key using:

- PBKDF2-HMAC-SHA256
- 200,000 iterations
- supplied hexadecimal salt, or a random salt when omitted

When a random salt is used, the salt is not written to the output. The caller
must retain it separately for later decryption.
