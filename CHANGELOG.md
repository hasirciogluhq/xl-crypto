# Changelog

## 0.1.0 (2026-12-30)


### Features

* the cryptography of xl-std 2.3.4 as a package of its own ([50359ce](https://github.com/hasirciogluhq/xl-crypto/commit/50359ce6cbc27727b596d72375e67b2f08f95a85))
* **x509:** read P-521 and Ed25519 keys and public keys in PEM ([6d7e572](https://github.com/hasirciogluhq/xl-crypto/commit/6d7e5728290ebb035b10777a973dbb8dcb0089d3))


### Performance

* **hash:** SHA-2 with the instructions of the processor, HMAC keys prepared once ([d95b9cf](https://github.com/hasirciogluhq/xl-crypto/commit/d95b9cf3a70116cd005e183edc04576be469d93a))
* **sig:** signatures on 64-bit limbs, 17 to 54 times as fast on arm64 ([accbdbc](https://github.com/hasirciogluhq/xl-crypto/commit/accbdbc46338dfc45b752c1d60aaeff29656b26b))
