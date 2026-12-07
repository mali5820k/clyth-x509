# Implementation provenance

clyth-x509 0.2.0.

Clyth implements the API, identity and policy decisions of this bounded verification profile. Mbed TLS supplies adapted DER and RSA implementation sections.

## mbedtls-sha256

Dependency via sha256@0.1.0.

License `Apache-2.0`. The Mbed TLS Contributors

Upstream revision: `068ff080b369adfac81509f9b57b2afabaf82dc5`.

Git commit `068ff080b369adfac81509f9b57b2afabaf82dc5`.

Pinned upstream source revision from the qualified component registry.

- `ecosystem/upstream/mbedtls/library/alignment.h` — SHA-256 `e97b8844abfadc4cc2fecce5b040d58cd53f549c42712205a267e00e372efd3d`.
- `ecosystem/upstream/mbedtls/library/common.h` — SHA-256 `adfd493f8ecb11f87f7e75f270a97cbd05d1902345ef32db51d39c076e4f8fde`.

[Revision or distribution evidence](https://github.com/Mbed-TLS/mbedtls/tree/068ff080b369adfac81509f9b57b2afabaf82dc5)

- This implementation is supplied by the declared dependency tree. Building a consuming module or executable propagates its notices.

[Upstream source](https://github.com/Mbed-TLS/mbedtls/tree/068ff080b369adfac81509f9b57b2afabaf82dc5)

## mbedtls-x509-profile

Translated or adapted implementation.

License `Apache-2.0`. The Mbed TLS Contributors

Upstream revision: `068ff080b369adfac81509f9b57b2afabaf82dc5`.

Git commit `068ff080b369adfac81509f9b57b2afabaf82dc5`.

Pinned upstream source revision from the qualified component registry.

- `ecosystem/upstream/mbedtls/library/asn1parse.c` — SHA-256 `d7d4ab84977626f3cb741ec6d606591f1665defad6d8c17e1c957022803d3ded`.
- `ecosystem/upstream/mbedtls/library/x509_crt.c` — SHA-256 `3b484debf0811babaa87450f689e38d7ed60257193c67bbe78f2c89d4226b027`.

[Revision or distribution evidence](https://github.com/Mbed-TLS/mbedtls/tree/068ff080b369adfac81509f9b57b2afabaf82dc5)

- certificate.clyth — DER tag and definite-length traversal adapted from asn1parse.c. The explicit direct-issuer admission policy, endpoint matching and API are original Clyth.
- rsa.clyth — Montgomery limb multiply/reduction and PKCS#1 v1.5/PSS verification including MGF1 adapted for fixed public exponents and SHA-256. Public-input workspace and fixed-width admission are original Clyth.

Files include `certificate.clyth`, `rsa.clyth`.

[Upstream source](https://github.com/Mbed-TLS/mbedtls/tree/068ff080b369adfac81509f9b57b2afabaf82dc5)

## Package dependencies

sha256@0.1.0

## Compiler and runtime

The compiler adds its own linked standard-library and runtime notices to compiled outputs. A source package imports these separately from the SDK.

See [the license index](ExternalLicenses.md) for copyright holders, exact license texts and source references.
