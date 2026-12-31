# Changelog

All notable changes to `ssri_integrity` (`Blood-Libs/ssri-integrity`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Algorithm & Error Core (`algorithm.blood`):** `Algorithm` (`@derive(Copy, Eq, Ord,
  std.Hash, Show)`) with exact `ssri 9.2.0` strength priority (`Sha512 < Sha384 < Sha256 <
  Sha1 < Xxh3`), strict lowercase parser (`Algorithm.parse`, `parse_algorithm_bytes`),
  digest/Base64/hex length metadata, W3C standard flags, bitmask constants (`ALG_BIT_*`),
  and zero-allocation `SsriError`.
- **Pure Blood Zero-Alloc XXH3-128 (`xxh3.blood`):** clean-room one-shot (`xxh3_128`,
  `xxh3_128_be_into`) and streaming (`Xxh3State`) XXH3-128 implementation (default seed 0,
  big-endian 16-byte output) verified against all 13 official Cyan4973 `XSUM_XXH128_testdata`
  sanity vectors.
- **Zero-Allocation Views & Owned `Hash` (`hash.blood`):** `HashView`, `IntegrityIter`
  (`next_view` + lenient `next_w3c`), `parse_hash_view`, `parse_hash_view_range`, W3C `?opt`
  slicing (`base64_slice`, `options_slice`, `is_valid_digest`), zero-alloc digest/hex/Base64
  codecs (`compute_digest_into`, `format_hash_into`, `from_data_into`, `from_hex_into`,
  `encode_hex_lower_into`, `decode_hex_bytes_into`), and owned `Hash` with constant-time
  `Hash.ct_eq`.
- **Multi-Hash `Integrity` & Constant-Time Verification (`integrity.blood`):** zero-alloc
  `parse_views`, `format_views_into`, `canonicalize_into`, `pick_algorithm_bytes`,
  `sri_to_hex_into`, `matches_bytes`, `check_bytes`, and W3C §3.3.5 `check_bytes_w3c`;
  owned `Integrity` (`parse`, `parse_bytes`, `parse_w3c`, `from_data`, `from_data_with`,
  `from_hex`, `to_hex`, `pick_algorithm`, `concat`/`merge`, `matches`, `check`,
  `format_into`, `to_string`).
- **Streaming Builders & Verifiers (`opts_checker.blood`):** zero-alloc stack-based
  `IntegrityOpts` (`algorithm`, `try_algorithm`, `add_algorithm`, `input`, `chain`, `reset`,
  `finish_into`, `finish_into_wipe`, `result`), one-shot `from_data_multi_into`, owned
  `IntegrityChecker`, and zero-alloc `StreamChecker`.
- **Verification Suite (`ssri_tests.blood`, `budget_property_tests.blood`):** 66 VM tests
  porting 100% of `ssri 9.2.0` unit/doc tests plus W3C SRI vectors, NIST FIPS 180-4 vectors,
  all 13 official Cyan4973 XXH3-128 vectors, 5 `@budget(max_heap_allocs: 0)` proofs, 6
  `std.Tape` property tests, and 3 zero-trap fuzz suites.
