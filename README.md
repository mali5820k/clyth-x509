# X.509 certificate paths

Validate an explicitly trusted RSA root, bounded intermediates and a server leaf for an expected DNS name at a caller-supplied UTC instant. The result is the authenticated public key material.

| Package | Compiler | Maturity | Direct package dependencies |
|---|---|---|---|
| `x509@0.2.0` | Clyth V1.0.0 | Experimental | `sha256@0.1.0` |

## Install with clythp

Once the official release assets and reviewed registry index are public, run these commands in your application directory. Keep the generated `clyth.lock` with the application's source to pin the package closure.

```sh
registry=https://raw.githubusercontent.com/mali5820k/clythp-public-registry/main/clyth-repo-store.json
clythp --registry "$registry" lock x509@0.2.0 -o clyth.lock
clythp sync clyth.lock --dest .clythp
clythp verify clyth.lock --dest .clythp
```

## Try the example

The example reads root.der and leaf.der and accepts DNS name and UTC as arguments. The check uses an independent OpenSSL-generated CA and leaf and attempts both the correct and a mismatched name. See the [example source](examples/verify.clyth).

Use the installed Clyth V1.0.0 SDK and Python 3.11 or later. Set `CLYTH_OFFLINE_REGISTRY` to the extracted official offline source registry. The test uses Python SSL and the OpenSSL command-line tool to create a fresh local test CA. Run from the repository root.

```sh
python3 tests/check.py --registry "$CLYTH_OFFLINE_REGISTRY"
```

The check compiles the current checkout, exercises the resulting executable and keeps the executable and application license metadata in `.build/check/`. 
The `--sources /path/to/checkouts` option resolves manually downloaded sibling package sources with the exact versions in release.lock and works without clythp.

## Build the example against a locked installation

From this repository, with `clythp` and `clythc` on PATH and the offline source mirror extracted, run the following commands. The public compiler verifies the local installation against `release.lock` before binding the modules.

```sh
mkdir -p .build
clythp --offline --registry "$CLYTH_OFFLINE_REGISTRY" sync release.lock --dest .clythp
clythc build examples/verify.clyth --package-lock release.lock --package-dir .clythp -o .build/example
```

## Qualification and dependencies

Restricted SHA-256/RSA certificate profile. Read the accepted profile and limits below before evaluating suitability. The preview companion has different capabilities and a separate qualification boundary.

## Accepted profile

- One locally trusted, self-signed and self-issued X.509 v3 root and a v3 leaf. Optional v3 intermediates connect the two. Every certificate signature is SHA-256 with RSA PKCS#1 v1.5. The encoded algorithms include the NULL parameter and match between the signed and outer fields. The module verifies all signature blocks and every byte of the DigestInfo and digest.
- Each issuer must have critical CA basicConstraints and keyCertSign usage. The leaf must explicitly declare non-CA basicConstraints, digitalSignature usage, a serverAuth-only EKU and a DNS-only SAN. Endpoint checking compares ASCII DNS labels case-insensitively. The final label must begin with a letter. Wildcards, IP literals and Common Name fallback are unsupported.
- Every certificate’s validity interval includes the supplied clock instant. DER tags and lengths, version, serial, BIT STRING padding, calendar dates, distinguished names, key encodings, duplicate extensions and key identifiers are checked. Distinguished names accept single-valued RDNs with ASCII CN/O/OU/L/ST/C fields, and the issuer and subject match byte-for-byte. The profile admits only the documented extensions, including optional 20-byte SKI/AKI. Unknown or more elaborate constraints are rejected.
- 2048-, 3072- and 4096-bit RSA keys with exactly 65537 exponent. TLS server CertificateVerify uses SHA-256, MGF1-SHA256 and exactly 32 salt bytes. Typed exceptions reject invalid certificates and signatures.

This profile is intended for controlled issuers and test deployments. Its scope excludes general cross-signed path discovery, OS trust-store discovery, public Web PKI policy, revocation/OCSP/CRLs, CT, internationalized hostname normalization, RSA-PSS SPKI, ECDSA or client certificate verification. Its trust decisions depend on correct anchor provisioning and out-of-band revocation policy. Broader use needs independent security review.

## Intermediate certificates

Call `x509VerifyServerPath(leafDer, authorities, provisionedRoot, expectedHost, trustedUtc)` for a peer-supplied chain. Pass the first TLS CertificateEntry as the leaf. Concatenate the complete DER certificates from the remaining entries in `authorities`, excluding TLS lengths and extensions. An empty vector uses the direct-issuer verifier. The root always comes from local configuration.

The issuer pool may contain up to four intermediates and one byte-identical copy of the configured root, in any order. Each certificate may occupy at most 65,536 bytes. A candidate issuer must match the child's DER issuer name and its authority key identifier when present. Multiple matches, unused certificates, self-issued intermediates and cycles fail verification. These rules deliberately restrict cross-signing and extraneous certificate support for deployments with controlled issuers. [TLS 1.3 Certificate messages](https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.2)

Every CA signature and validity interval is verified. Each CA's path length caps the number of intermediates below it, excluding the server. This profile also applies constraints carried by the configured root certificate. Unsupported restrictions, including name constraints and certificate policy extensions, cause rejection. Revocation status remains the operator’s responsibility. [RFC 5280 basic constraints](https://www.rfc-editor.org/rfc/rfc5280.html#section-4.2.1.9)

## Reproduce a source release

From a clean checkout, run `python3 build-release.py --out .build/release` with the installed SDK on PATH and a new output directory. See [RELEASING.md](RELEASING.md) for the independent artifact and versioning procedure.

## Licensing & Implementation Provenance

| File | Description |
|---|---|
| [LICENSE](LICENSE) | MIT license covering original Clyth contributions, adaptations, and modifications. |
| [UPSTREAM_PROVENANCE.md](UPSTREAM_PROVENANCE.md) | Technical provenance, pinned upstream commits, original authors, applicable licenses, adapted components, and Clyth-specific modifications. |
| [ExternalLicenses.json](ExternalLicenses.json) | Canonical machine-readable external licensing records, including applicable license texts and copyright notices. |
| [ExternalLicenses.md](ExternalLicenses.md) | Generated human-readable representation of the external licensing records. |

Applicable upstream license terms and copyright notices remain in effect for their respective components. Retain original notices and the generated `.licenses.json` when redistributing compiled modules or applications. Run `python3 scripts/render-licenses.py --check` to verify the local inventory.


### Upstream Acknowledgment & Maintenance Responsibility

Clyth gratefully acknowledges the original developers, maintainers, and contributors whose open-source implementations have contributed to the development of its compiler, standard library, and package ecosystem.

Where an upstream implementation has been ported, translated, or adapted into Clyth, the resulting implementation is independently developed and maintained by the Clyth project. These adaptations are not official upstream releases and do not imply endorsement, affiliation, or maintenance responsibility on the part of the original developers.

Bug reports, feature requests, performance concerns, and support requests specific to Clyth implementations should be directed to the respective Clyth repository rather than to the original upstream maintainers.

All applicable upstream copyrights, licensing terms, and implementation provenance are preserved and acknowledged.
