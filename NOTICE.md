# NOTICE

`ssri_integrity` (`Blood-Libs/ssri-integrity`) is an independent, clean-room pure Blood
implementation of W3C Subresource Integrity (SRI) parsing, serialization, multi-algorithm
cryptographic & XXH3-128 hashing, and constant-time integrity verification.

## Upstream Reference Studied

- **Project:** `zkat/ssri-rs` (crate `ssri` `9.2.0`, 6.32M+ downloads on crates.io)
  - **Repository:** <https://github.com/zkat/ssri-rs>
  - **Crates.io `ssri 9.2.0` VCS SHA (`.cargo_vcs_info.json`):** `1b376803bd31b4b583e1f3fdec7c042483eedb51`
  - **Original Authors / Copyright:** Kat Marchán (`<kzm@zkat.tech>`), Cacache Contributors, and `ssri-rs` contributors
  - **Original License:** Apache License, Version 2.0 (`Apache-2.0`)

## Specifications & Algorithms Implemented

- **W3C Subresource Integrity (SRI):** multi-hash metadata parsing, algorithm strength
  prioritization (`sha512 > sha384 > sha256`), strongest-algorithm-only verification
  (§3.3.5), optional `?opt` parameter slicing, and lenient W3C mode (`parse_w3c`,
  `check_bytes_w3c`).
- **`ssri 9.2.0` API & Semantics:**
  - `Algorithm` strength priority (`Sha512 < Sha384 < Sha256 < Sha1 < Xxh3`), strict
    lowercase parsing, and canonical formatting.
  - `Hash` / zero-alloc `HashView` (`trim` + `split('-')` parity, `Ord` by algorithm only,
    Base64/options slicing, `to_hex_into`, constant-time `Hash.ct_eq`).
  - `Integrity` (`parse`, `from_data` defaulting to `Sha256`, `from_hex`, `to_hex`,
    `pick_algorithm`, `concat`/`merge` with stable sort + consecutive dedup, asymmetric
    `matches`, strongest-only `check`).
  - `IntegrityOpts` (streaming single-pass multi-algorithm builder with zero-alloc
    `finish_into` / `finish_into_wipe` and owned `result`) and `IntegrityChecker` /
    zero-alloc `StreamChecker`.
- **FIPS 180-4 & XXH3-128:** SHA-512, SHA-384, SHA-256, and SHA-1 via Blood's pure
  `std.crypto` (with constant-time `std.crypto.ct_eq`); clean-room pure Blood XXH3-128
  (one-shot and streaming, default seed 0, big-endian 16-byte digest) verified against
  official Cyan4973 `xxHash` sanity vectors.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
