This page describes how Cryptomator Hub manages key material without getting in touch with unencrypted keys.

# Device Registration

Cryptomator will generate an EC key pair which is stored in the OS keychain.

Device registration is a simple process, in which Cryptomator sends its public key to Cryptomator Hub during an authenticated request. This key is then stored in PEM format together with some metadata such as a user-chosen device name for easier device management.


# Vault Administration

In order to grant access to a vault, a _Vault Administration Password_ is required. This password is used to derive a key using PBKDF2 (currently defaulting to 1M iterations), which protects the Vault's Masterkey. The raw masterkey is only accessible for a short timespan in the user's browser in order to grant access to new devices.


# Per-Device Encryption

The raw masterkey needs to be encrypted in a way that ensures that decryption may only happen on authorized devices. This is achieved by creating a [RFC 7516 JWE](https://datatracker.ietf.org/doc/html/rfc7516) token using:
* `alg: ECDH-ES` (P-384 curve) to agree on a content encryption key
* `enc: AES-256-GCM` for content encryption

The ephemeral key is created as "non-exportable" using the Web Crypto API and immediately destroyed after use, making key reuse inherently impossible. The static key is the device key stored during device registration.

***

## Why P-384?

[`P-384` is suboptimal](https://safecurves.cr.yp.to/). While we could rely on non-standard EC implementations, a design goal was to rely on official standards. In this case, the Web Crypto Standard is the limiting factor, so we need to wait for [other curves, e.g. `Curve25519` to be added](https://wicg.github.io/webcrypto-secure-curves/) to the Web Crypto Standard.

Sadly, [Chrome removed support for `P-521`](https://security.stackexchange.com/q/100991), leaving `P-384` as the strongest currently supported curve for ECDH key agreements.

As soon as the situation changes, we're going to switch to a better curve.