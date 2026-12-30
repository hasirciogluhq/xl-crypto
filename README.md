# xl-crypto

Hashes, MACs, ciphers, key exchange, signatures and X.509, for [xlang](https://github.com/hasirciogluhq/xlang).

[![release](https://github.com/hasirciogluhq/xl-crypto/actions/workflows/release.yml/badge.svg)](https://github.com/hasirciogluhq/xl-crypto/actions/workflows/release.yml)

## What it has

| Folder | Content |
| --- | --- |
| `hash` | SHA-2, SHA-3, SHAKE, BLAKE2, SHA-1, MD5, MD4, HMAC, KMAC, CMAC and GMAC |
| `cipher` | AES (ECB, CBC, CTR, XTS, CCM, GCM), ChaCha20-Poly1305, XChaCha20-Poly1305, Salsa20 |
| `kex` | X25519, X448, ML-KEM-768 and ML-KEM-1024 |
| `sig` | RSA (PKCS#1 v1.5, PSS, OAEP, key generation), ECDSA and ECDH, Ed25519, Ed448 |
| `kdf` | HKDF, PBKDF2, scrypt, the one-step KDFs |
| `x509` | Certificates, requests, revocation lists, private and public keys (RSA, P-256, P-384, P-521, Ed25519) |

MD5, MD4, SHA-1 and AES-ECB are there for old formats only. Do not choose them for something new.

Up to version 2.3 of [xl-std](https://github.com/hasirciogluhq/xl-std) this code was `std/crypto`.

## Install

The project has no release yet. After the first one:

```sh
xl pkg install github.com/hasirciogluhq/xl-crypto
```

```xlang
from "github.com/hasirciogluhq/xl-crypto" import sha256
from "github.com/hasirciogluhq/xl-crypto/sig" import ed25519Verify
```

## Security

The code has not been audited. What handles a secret is written to take the same time for every value;
`test/ct/run.sh` checks that with valgrind on Linux. Report security problems [privately](SECURITY.md).

## Contributing

Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[Apache License 2.0](LICENSE)
