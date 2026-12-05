# Awesome PQC Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of practical tools for moving to **post-quantum cryptography (PQC)**: libraries, protocol implementations, scanners and inventory tools. Every entry is open source or free to use, and was checked to exist and be maintained.

New to the topic? Start with [What is post-quantum cryptography?](https://postquantumcryptography.site/what-is-post-quantum-cryptography), a plain-English guide that explains the [NIST PQC standards](https://postquantumcryptography.site/nist-pqc-standards).

## Contents

- [Check your exposure](#check-your-exposure)
- [Crypto inventory (CBOM)](#crypto-inventory-cbom)
- [General-purpose libraries](#general-purpose-libraries)
- [Language-specific implementations](#language-specific-implementations)
- [Reference and portable C implementations](#reference-and-portable-c-implementations)
- [TLS, SSH and VPN](#tls-ssh-and-vpn)
- [Messaging](#messaging)
- [Embedded and benchmarking](#embedded-and-benchmarking)
- [Standards and guidance](#standards-and-guidance)
- [Related lists](#related-lists)

## Check your exposure

- [Is my website quantum-safe?](https://postquantumcryptography.site/is-my-website-quantum-safe) - Browser-based check of whether a connection uses post-quantum key exchange.
- [PQC readiness check](https://postquantumcryptography.site/pqc-readiness-check) - Short self-assessment that sorts your systems by migration urgency.
- [Cloudflare PQ test](https://pq.cloudflareresearch.com/) - Shows whether your browser negotiated post-quantum key agreement with Cloudflare.
- [testssl.sh](https://github.com/testssl/testssl.sh) - Command-line TLS/SSL scanner for auditing what a server offers.

## Crypto inventory (CBOM)

Step one of every migration plan is knowing where you use public-key cryptography.

- [CBOMkit](https://github.com/cbomkit/cbomkit) - Toolset for generating and working with a Cryptography Bill of Materials.
- [sonar-cryptography](https://github.com/cbomkit/sonar-cryptography) - SonarQube plugin that detects cryptographic assets in source code.
- [CycloneDX](https://github.com/CycloneDX/specification) - OWASP Bill of Materials standard, including the CBOM format for cryptographic assets.

## General-purpose libraries

- [liboqs](https://github.com/open-quantum-safe/liboqs) - C library from the Open Quantum Safe project with a wide range of quantum-resistant KEMs and signatures.
- [OpenSSL](https://github.com/openssl/openssl) - Adds ML-KEM, ML-DSA and SLH-DSA from version 3.5 ([release notes](https://openssl-library.org/news/openssl-3.5-notes/)).
- [oqs-provider](https://github.com/open-quantum-safe/oqs-provider) - OpenSSL 3 provider that plugs liboqs algorithms into OpenSSL.
- [BoringSSL](https://github.com/google/boringssl) - Google's OpenSSL fork, used in Chrome and Android; includes ML-KEM.
- [AWS-LC](https://github.com/aws/aws-lc) - AWS's general-purpose crypto library with ML-KEM and ML-DSA.
- [CIRCL](https://github.com/cloudflare/circl) - Cloudflare's Go library of post-quantum and elliptic-curve primitives.
- [Bouncy Castle Java](https://github.com/bcgit/bc-java) / [.NET](https://github.com/bcgit/bc-csharp) - Long-running crypto APIs with the NIST PQC algorithms.
- [Botan](https://github.com/randombit/botan) - C++ crypto toolkit with ML-KEM, ML-DSA, SLH-DSA, FrodoKEM, Classic McEliece and XMSS.
- [wolfSSL](https://github.com/wolfSSL/wolfssl) - TLS library for embedded systems with post-quantum algorithms.

## Language-specific implementations

**Go**
- [crypto/mlkem](https://pkg.go.dev/crypto/mlkem) - ML-KEM in the Go standard library (Go 1.24+).
- [mlkem768](https://github.com/FiloSottile/mlkem768) - Standalone Go implementation of ML-KEM.
- [ml-dsa](https://github.com/trailofbits/ml-dsa) - FIPS 204 ML-DSA in Go, by Trail of Bits.

**Rust**
- [RustCrypto KEMs](https://github.com/RustCrypto/KEMs) - Pure-Rust `ml-kem`, `x-wing`, `hqc-kem`, `frodo-kem` and more.
- [RustCrypto signatures](https://github.com/RustCrypto/signatures) - Pure-Rust `ml-dsa`, `slh-dsa`, `lms` and `xmss`.
- [aws-lc-rs](https://github.com/aws/aws-lc-rs) - Rust bindings to AWS-LC, the default crypto backend of rustls.
- [liboqs-rust](https://github.com/open-quantum-safe/liboqs-rust) - Rust bindings for liboqs.

**Java**
- [JEP 496: ML-KEM](https://openjdk.org/jeps/496) and [JEP 497: ML-DSA](https://openjdk.org/jeps/497) - Post-quantum algorithms in the JDK itself.
- [liboqs-java](https://github.com/open-quantum-safe/liboqs-java) - Java wrapper for liboqs.

**Python**
- [liboqs-python](https://github.com/open-quantum-safe/liboqs-python) - Python 3 bindings for liboqs.
- [kyber-py](https://github.com/GiacomoPope/kyber-py) / [dilithium-py](https://github.com/GiacomoPope/dilithium-py) - Pure-Python ML-KEM and ML-DSA for learning and testing, not production.

**JavaScript / TypeScript**
- [noble-post-quantum](https://github.com/paulmillr/noble-post-quantum) - Auditable, minimal JS implementation of ML-KEM, ML-DSA and SLH-DSA.

**C++ / Go bindings**
- [liboqs-cpp](https://github.com/open-quantum-safe/liboqs-cpp) - C++ bindings for liboqs.
- [liboqs-go](https://github.com/open-quantum-safe/liboqs-go) - Go bindings for liboqs.

## Reference and portable C implementations

- [mlkem-native](https://github.com/pq-code-package/mlkem-native) - Fast, portable C90 implementation of ML-KEM (FIPS 203).
- [mldsa-native](https://github.com/pq-code-package/mldsa-native) - Fast, portable C90 implementation of ML-DSA (FIPS 204).
- [CRYSTALS-Kyber](https://github.com/pq-crystals/kyber) / [CRYSTALS-Dilithium](https://github.com/pq-crystals/dilithium) - Reference code from the teams behind ML-KEM and ML-DSA.
- [SPHINCS+](https://github.com/sphincs/sphincsplus) - Reference code for the scheme standardized as SLH-DSA.

## TLS, SSH and VPN

- [rustls](https://github.com/rustls/rustls) - Modern TLS library in Rust with hybrid X25519MLKEM768 key exchange ([what that is](https://postquantumcryptography.site/x25519mlkem768)).
- [OpenSSH 10.0](https://www.openssh.com/txt/release-10.0) - Makes the hybrid `mlkem768x25519-sha256` key exchange the default.
- [OQS-OpenSSH](https://github.com/open-quantum-safe/openssh) - OpenSSH fork for experimenting with post-quantum key exchange and authentication.
- [Rosenpass](https://github.com/rosenpass/rosenpass) - Adds post-quantum security to WireGuard VPNs.
- [strongSwan](https://github.com/strongswan/strongswan) - IPsec VPN with post-quantum key exchange support in recent versions.

## Messaging

- [libsignal](https://github.com/signalapp/libsignal) - Signal Protocol library, including the post-quantum [PQXDH](https://signal.org/docs/specifications/pqxdh/) key agreement.

## Embedded and benchmarking

- [Blackcoin-Dev Core ML-DSA-44 benchmarks](https://github.com/Blackcoin-Dev/Blackcoin/blob/a87f7bf139c5e6d7b35d85ada45f94c6b5b0d338/src/bench/quantum_crypto.cpp) - Measures individual signature verification and verification across a block at its weight limit in a UTXO node.

- [pqm4](https://github.com/mupq/pqm4) - Post-quantum implementations and benchmarks for ARM Cortex-M4.

## Standards and guidance

- [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final) - The first NIST post-quantum standards (August 2024).
- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) - NIST's plan to deprecate quantum-vulnerable algorithms by 2035.
- [UK NCSC migration timelines](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) - 2028 / 2031 / 2035 milestones.
- [IETF: ECDHE-MLKEM for TLS 1.3](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/) - The hybrid key exchange used by browsers today.
- [Open Quantum Safe](https://openquantumsafe.org/) - Project hub for liboqs and its integrations.
- [Quantum-safe migration checklist](https://postquantumcryptography.site/quantum-safe-checklist) - Step-by-step plan for individuals, websites and organizations.

## Related lists

- [awesome-post-quantum](https://github.com/veorq/awesome-post-quantum) - Papers, talks and resources on post-quantum cryptography.
- [awesome-pqc](https://github.com/AppliedPQC/awesome-pqc) - Link-verified PQC resources for practitioners.

## Contributing

Pull requests are welcome. Please add tools that are open source or free, actively maintained, and actually implement or test post-quantum cryptography. Archived and deprecated projects are left out. Put new entries in the right section with a one-line description.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
