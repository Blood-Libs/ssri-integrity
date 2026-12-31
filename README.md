# `ssri_integrity` — Pure Blood Zero-Alloc W3C Subresource Integrity Library

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/ssri-integrity@v0.1.0 --name ssri_integrity` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
