# `ssri_integrity` — Pure Blood Zero-Alloc W3C Subresource Integrity Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ssri-integrity/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ssri-integrity/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ssri-integrity@v0.1.0 --name ssri_integrity`
> **Docs & Benchmarks:** [blood-libs.github.io/ssri-integrity/](https://blood-libs.github.io/ssri-integrity/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.887 ms | 1.135 ms | **Blood 1.28× faster** |
| WASM32 `Oz` gz | 24.6 KiB | 38.4 KiB | -36% |
| Native ELF / RSS | 274.1 KiB / 1872 KiB | 389.2 KiB / 2488 KiB | -30% ELF |
| LLVM Tests | 66/66 passed (1.29s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **W3C Subresource Integrity (SRI)** library in pure **Blood
`v0.0.26`** with full semantic parity against [`zkat/ssri-rs`](https://github.com/zkat/ssri-rs)
(`ssri 9.2.0`, 6.32M+ downloads, `Apache-2.0`).

## Capabilities & Scope

- **Algorithms & Strength Ordering (`algorithm.blood`):**
  - `Algorithm` (`@derive(Copy, Eq, Ord, std.Hash, Show)`): `Sha512`, `Sha384`, `Sha256`,
    `Sha1`, `Xxh3` ordered strongest-first (`Sha512 < Sha384 < Sha256 < Sha1 < Xxh3`).
  - Strict lowercase parsing (`Algorithm.parse`, `parse_algorithm_bytes`), digest/Base64/hex
    length metadata, W3C standard classification (`is_w3c_standard`), bitmask flags
    (`ALG_BIT_*`), and zero-allocation `SsriError` taxonomy.
- **Zero-Allocation Views, Iteration & Codecs (`hash.blood`):**
  - `HashView` (`@derive(Copy)`) and `IntegrityIter` over raw `[u8]` buffers with zero heap
    allocations (`parse_hash_view`, `parse_hash_view_range`, `next_view`, lenient `next_w3c`).
  - Built-in W3C `?options` slicing (`base64_slice`, `options_slice`, `has_options`,
    `is_valid_digest`) while preserving exact `ssri 9.2.0` `digest_slice` parity.
  - Zero-alloc single-hash codecs: `compute_digest_into`, `format_hash_into`,
    `from_data_into`, `from_hex_into`, `HashView.to_hex_into`, `HashView.format_into`,
    `encode_hex_lower_into`, `decode_hex_bytes_into`.
  - Owned `Hash` with `parse`, `to_string`, `to_hex`, `base64_digest`, `options`, `cmp`
    (algorithm-only strength ordering), and constant-time `Hash.ct_eq`.
- **Multi-Hash Integrity & Constant-Time Verification (`integrity.blood`):**
  - **Zero-alloc hot paths (`@budget(max_heap_allocs: 0)`):** `parse_views`,
    `format_views_into`, `canonicalize_into`, `pick_algorithm_bytes`, `sri_to_hex_into`,
    `matches_bytes`, `check_bytes`, and W3C §3.3.5 lenient `check_bytes_w3c` (strips `?opt`
    and skips unknown algorithms).
  - **Owned `Integrity`:** `parse`, `parse_bytes`, `parse_w3c`, `from_data` (SHA-256 default
    matching `ssri 9.2.0`), `from_data_with`, `from_hex`, `to_hex`, `pick_algorithm`,
    `concat` / `merge` (stable strength sort + consecutive dedup), `matches`, `check`,
    `format_into`, and `to_string`.
  - All digest comparisons use constant-time `std.crypto.ct_eq` and wipe stack digest
    buffers with `std.mem.volatile_zero`.
- **Single-Pass Streaming Builders & Verifiers (`opts_checker.blood`, `xxh3.blood`):**
  - `IntegrityOpts`: single-pass multi-algorithm streaming builder (`Sha512`, `Sha384`,
    `Sha256`, `Sha1`, `Xxh3`) with zero-alloc `finish_into` / `finish_into_wipe` and owned
    `result`, plus one-shot `from_data_multi_into`.
  - `IntegrityChecker` (owned) and `StreamChecker` (zero-alloc over `[u8]` SRI): initializes
    only the single strongest algorithm's hasher and verifies streamed chunks in constant time.
  - Pure Blood zero-alloc one-shot & streaming **XXH3-128** (`xxh3.blood`) verified against
    all 13 official Cyan4973 `XSUM_XXH128_testdata` sanity vectors, paired with Blood's
    hardware-accelerated `std.crypto.Sha256`/`Sha1` and SIMD `std.crypto.Sha512`/`Sha384`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** `parse_hash_view`,
  `parse_views`, `format_views_into`, `canonicalize_into`, `check_bytes`, `check_bytes_w3c`,
  `from_data_into`, `from_data_multi_into`, `from_hex_into`, `sri_to_hex_into`,
  `matches_bytes`, `IntegrityOpts.finish_into_wipe`, and `StreamChecker` all pass
  `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Verified & fuzz-hardened:** 66 tests across `ssri_tests.blood` and
  `budget_property_tests.blood` covering 100% of `ssri 9.2.0` unit & doc tests, W3C SRI
  specification vectors, NIST FIPS 180-4 vectors, all 13 official Cyan4973 XXH3-128 vectors,
  5 `@budget(max_heap_allocs: 0)` proofs, 6 `std.Tape` property tests (roundtrip, 1-bit flip
  rejection, streaming == one-shot across all 5 algorithms), and 3 zero-trap fuzz suites.

## Installation

Add `ssri_integrity` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep {
            name: "ssri_integrity"
            git: "https://github.com/Blood-Libs/ssri-integrity"
            tag: "v0.1.0"
            caps: []
        }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Verification & Generation

```blood
// Verify an SRI header directly from bytes with 0 heap allocations (constant-time)
let sri: [u8] = "sha256-uU0nuZNNPgilLlLX2n2r+sSE7+N6U4DukIj3rOLvzek= sha512-MJ7MSJwS1utMxA9QyQLytNDtd+5RGnx6m808qG1M2G+YndNbxf9JlnDaNCVbRbDP2DDoH2Bdz33FVC6TrpzXbw=="
let alg: ssri_integrity.Algorithm = ssri_integrity.check_bytes(sri, "hello world")?
assert alg == .Sha512

// Generate a multi-algorithm SRI string directly into a stack buffer (0 heap allocs)
let out: [u8; 256] = [0u8; 256]
let n: u64 = ssri_integrity.IntegrityOpts.new()
    .algorithm(.Sha256)
    .algorithm(.Sha512)
    .chain("hello ")
    .chain("world")
    .finish_into_wipe(mut out)?
assert ssri_integrity.check_bytes(out[0u64..n], "hello world")? == .Sha512
```

### Owned API (`ssri 9.2.0` Parity)

```blood
let sri: ssri_integrity.Integrity = ssri_integrity.Integrity.from_data("hello world")
assert sri.to_string() == "sha256-uU0nuZNNPgilLlLX2n2r+sSE7+N6U4DukIj3rOLvzek="

let (alg, hex) = sri.to_hex()?
assert alg == .Sha256
assert hex == "b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9"

let rebuilt: ssri_integrity.Integrity = ssri_integrity.Integrity.from_hex(hex, .Sha256)?
assert rebuilt == sri

let matched: ssri_integrity.Algorithm = ssri_integrity.IntegrityChecker.new(sri)
    .chain("hello ")
    .chain("world")
    .result()?
assert matched == .Sha256
```

## Parity & Coverage vs Upstream `ssri 9.2.0`

| Capability | Upstream `ssri 9.2.0` | `ssri_integrity` `v0.1.0` |
|---|---|---|
| `Algorithm` (`Sha512`, `Sha384`, `Sha256`, `Sha1`, `Xxh3`) + strength `Ord` | Yes | Yes |
| `Hash` (`FromStr`, `Display`, algorithm-only `Ord`) | Yes | Yes (`+ HashView`, `ct_eq`, `?opt` slicing) |
| `Integrity` (`FromStr`, `Display`, `pick_algorithm`, `from`, `concat`, `matches`) | Yes | Yes (`+ merge`, `parse_w3c`, zero-alloc views) |
| `from_hex` / `to_hex` | Yes (`to_hex` panics on bad b64) | Yes (checked `fails { SsriError }` + zero-alloc `*_into`) |
| `Integrity::check` (W3C §3.3.5 strongest-algorithm-only) | Yes | Yes (constant-time `ct_eq` + zero-alloc `check_bytes` / `check_bytes_w3c`) |
| `IntegrityOpts` (streaming multi-algorithm builder + `reset`) | Yes (`Vec<Hasher>` + `Box<Xxh3>`) | Yes (stack zero-alloc + `finish_into_wipe`) |
| `IntegrityChecker` (streaming strongest-only verifier) | Yes | Yes (`+ zero-alloc StreamChecker`) |
| Optional `serde` / `miette` diagnostics | Optional / Rust-specific | Out of scope (pure core, zero external deps) |

## Known Limitations

- Optional Rust ecosystem integrations (`serde`, `miette`, `std::io::Write`, `digest::Update`)
  are omitted to keep `ssri_integrity` pure, zero-dependency (`std` only), and freestanding
  on `wasm32-unknown-unknown`.
- `Xxh3` implements the default seed `0` / default 192-byte secret used by `ssri 9.2.0`
  (big-endian 128-bit digest); custom XXH3 seeds/secrets are out of scope for SRI.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ssri` 9.2.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2735303471719590427`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 282-ssri-integrity Benchmark Workload (W3C SRI Multi-Hash Parsing, Verification & Generation)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.887 ms/call | 1.135 ms/call | **Blood 1.28× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1872 KiB | 2488 KiB | -25% |
| **Native ELF binary** (stripped release) | 274.1 KiB | 389.2 KiB | -30% |
| **Release build time** (cold) | 3.8s | 5.6s | 1.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.259 ms/call | 2.265 ms/call | **Blood 1.80× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 120.7 KiB / **36.1 KiB** | 111.8 KiB / 42.0 KiB | -14% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 66.2 KiB / **24.6 KiB** | 88.1 KiB / 38.4 KiB | -36% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=66 executed=66 passed=66 failed=0 skipped=0 refused=0` (1.29s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.28× faster natively** (`0.887 ms` vs `1.135 ms`) and **Blood is 1.80× faster in WASM32** (-36% `Oz` gz), with `0 unsafe`, `caps: []`, -30% native ELF, and -25% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
