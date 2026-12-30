# Changelog

All notable changes to `fluent` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **Zero-allocation `FluentArgs` fast path (`value.blood`):** Replaced unconditional heap `SecureMap` allocation with an unrolled 4-slot inline array (`<= 4` entries, zero `SipKey.from_bytes` work, zero `Vec.is_empty()` checks) that promotes lazily to `std.SecureMap` beyond 4 entries for full HashDoS resistance; added zero-alloc `match_int_literal` avoiding `parse_f64` and `FluentNumber` construction on integer variant keys (`[0]`, `[1]`, ...).
- **Pre-classified CLDR plural dispatch & zero-alloc `Locale.parse` (`plurals.blood`):** Added `@derive(Copy, Eq)` `CardinalRuleKind` / `OrdinalRuleKind` enums precomputed on `FluentBundle` creation (with English checked first and direct 2-comparison `select_cardinal_i64_kind` skipping 50+ language string comparisons and `PluralOperands` construction), plus zero-allocation fast paths for canonical `"ll"` and `"ll-TT"` BCP-47 tags.
- **Single-pass FTL pattern parser & 256-byte character LUTs (`parser.blood`):** Added `ASCII_ALPHA_LUT` / `IDENT_CONT_LUT`, register-local byte loops in `skip_blank_inline`/`skip_blank`/`skip_digits`/`parse_identifier_unchecked`, a single-pass single-line `parse_pattern` fast path (avoiding `Vec<PatternChunk>` and `std.text.Builder` allocations, sizing single-element text/placeable patterns to exact cap 1 and multi-element lines to cap 6), lazy `has_slice` materialization in `parse_pattern_multiline` with pre-sized `chunks` (cap 8), pre-sized `body` capacity in `parse_runtime`, and eliminated redundant `arg_names` tracking in `parse_call_arguments`.
- **Single-probe bundle indexing, inline term table, compact `Scope`, and unified `format_pattern_owned` (`bundle.blood`):** Pre-sized `messages` on first `add_resource` with single-probe `ensure_str`; added an 8-slot zero-alloc inline term table promoting to `SecureMap` beyond 8 terms; packed `PatternKey` into a 64-bit `u64` (`traveled_inline: [u64; 8]` = 64B vs 256B) with a single depth-0 inline term scope frame; unified single-text and top-level `Select($var)` dispatch in `format_pattern_owned` (eliminating duplicate lookup/plural resolution); added direct fast paths in `write_pattern_inner` / `write_inline` for `{ $var }` and leaf plain/parameterized terms while preserving exact `max_placeables` accounting.
- **End-to-end fixture impact:** Reduced real benchmark heap allocations by **67.0%** (`2,038` -> `672` allocs/call), VM BIR steps by **23.7%** (`2.72M` -> `2.07M`), and increased `blood profile --prove` coverage from `39 proved / 13 checked` to `102 proved / 17 checked` (`81.3%` loop-proved).

### Verification
- Added `@budget(max_heap_allocs: 0)` proofs for `Locale.parse`, 4-entry `FluentArgs` lifecycle, single-text `format_message`, and single-select-to-text `format_attribute`, plus regression coverage for `FluentArgs` promotion (`> 4`), term table promotion (`> 8`), `get_message_view` after `add_ftl`, nested term lexical isolation, `max_placeables` accounting on leaf parameterized terms, column-0 `{` multiline continuations, and CRLF handling.

### Compatibility
- 100% backward-compatible public API (`v0.1.0` -> `v0.2.0`), `caps: []`, `0 unsafe`, `0` external dependencies, native + BIR VM + freestanding `wasm32-unknown-unknown`.

## [0.1.0] - 2026-12-30

- Initial pure-Blood implementation of Mozilla Project Fluent (FTL 1.0) parser, typed AST, canonical serializer, CLDR cardinal & ordinal plural rules, built-in `NUMBER`/`DATETIME` formatters, and `FluentBundle` resolver.
