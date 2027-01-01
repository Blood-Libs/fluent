# fluent

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/fluent/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/fluent/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/fluent@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/fluent/](https://blood-libs.github.io/fluent/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.074 ms | 0.100 ms | **Blood 1.34× faster** |
| WASM32 `Oz` gz | 84.2 KiB | 69.3 KiB | +21% |
| Native ELF / RSS | 375.2 KiB / 2144 KiB | 514.1 KiB / 2468 KiB | -27% ELF |
| LLVM Tests | 33/33 passed (2.28s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood **Mozilla Project Fluent (FTL 1.0)** localization parser, typed AST, canonical FTL serializer, Unicode CLDR cardinal/ordinal plural rules, built-in `NUMBER` & `DATETIME` formatters, and `FluentBundle` message resolver.

- **Pure & sandbox-safe:** `caps: []`, `0 unsafe`, zero external dependencies, HashDoS-resistant entry/argument maps (`std.SecureMap`), anti-DoS placeable expansion limit (`MAX_PLACEABLES = 100`, blocking Billion Laughs attacks), and parser nesting depth guard (`MAX_PARSE_DEPTH = 128`).
- **Performance-first:** byte-sliced `[u8]` scanning via `std.bytes.find_byte`/`find_byte2`/`find_byte3`, single `std.text.Builder` output assembly with zero intermediate element string allocations, fast path for single-text patterns, and comment-skipping `parse_runtime`.
- **Portable:** runs identically on native targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Inspired by:** [`projectfluent/fluent-rs`](https://github.com/projectfluent/fluent-rs) (`fluent-syntax`, `fluent-bundle`).

## Installation

Add `fluent` to your Blood package:

```sh
blood pkg add github:Blood-Libs/fluent@v0.2.0
```

## Quick Start

### Format messages, attributes, and CLDR plurals

```blood
let ftl: str = "
-brand-name = Firefox
welcome = Welcome to { -brand-name }, { $$name }!
    .tooltip = Signed in as { $$name }
emails = { $$unread ->
    [one] You have { $$unread } unread message.
   *[other] You have { $$unread } unread messages.
}
"

let bundle: fluent.FluentBundle = fluent.FluentBundle.new("en-US")
bundle.add_ftl(ftl)?

let args: fluent.FluentArgs = fluent.FluentArgs.new()
args.set_str("name", "Alice")
args.set_int("unread", 1i64)

let errors: Vec<fluent.FluentError> = Vec.new()
// BiDi isolation marks (\u{2068}...\u{2069}) are enabled by default, matching fluent-rs.
let greeting: Option<str> = bundle.format_message("welcome", .Some(args.clone()), mut errors)
// .Some("Welcome to Firefox, \u{2068}Alice\u{2069}!")

bundle.set_use_isolating(false)
let inbox: Option<str> = bundle.format_message("emails", .Some(args.clone()), mut errors)
// .Some("You have 1 unread message.")
let tip: Option<str> = bundle.format_attribute("welcome", "tooltip", .Some(args), mut errors)
// .Some("Signed in as Alice")
```

### Built-in `NUMBER` (cardinal, ordinal, precision, grouping, currency, percent) & `DATETIME`

```blood
let ftl: str = "
rank = { NUMBER($$n, type: \"ordinal\") ->
    [one] { $$n }st
    [two] { $$n }nd
    [few] { $$n }rd
   *[other] { $$n }th
}
total = Total: { NUMBER($$amount, style: \"currency\", currency: \"USD\", minimumFractionDigits: 2, useGrouping: \"true\") }
updated = Updated on { DATETIME($$date, dateStyle: \"medium\") }
"

let bundle: fluent.FluentBundle = fluent.FluentBundle.new("en-US")
bundle.set_use_isolating(false)
bundle.add_ftl(ftl)?

let args: fluent.FluentArgs = fluent.FluentArgs.new()
args.set_int("n", 22i64)
args.set_float("amount", 1299.5)
args.set_str("date", "2026-12-30T14:05:00Z")

let errors: Vec<fluent.FluentError> = Vec.new()
// rank    -> "22nd"
// total   -> "Total: $1,299.50"
// updated -> "Updated on Dec 30, 2026"
```

### Register custom Fluent functions

```blood
priv fn fn_shout(pos: Vec<fluent.FluentValue>, _named: fluent.FluentArgs) -> fluent.FluentValue {
    if pos.len() == 1u64 {
        if pos[0u64] is .Str(s) {
            return fluent.FluentValue.Str(std.text.upper(s))
        }
    }
    fluent.FluentValue.Error
}

let bundle: fluent.FluentBundle = fluent.FluentBundle.new("en-US")
bundle.set_use_isolating(false)
bundle.register_function("SHOUT", fn_shout)
bundle.add_ftl("alert = { SHOUT($$msg) }\n")?
```

### Parse with error recovery and serialize canonically

```blood
let raw: str = "unnormalized=First line\n  second line\nbroken = { 1x }\nvalid = OK\n"
let res: fluent.ParseResult = fluent.parse_with_errors(raw)
// res.errors.len() == 1 (Junk entry preserved for `broken = { 1x }`)

// Canonical FTL serialization (strips Junk by default; set `with_junk: true` to preserve)
let clean: str = fluent.serialize(res.resource)
```

### Standalone CLDR Plural Rules

```blood
let ru: fluent.PluralRules = fluent.PluralRules.new("ru", fluent.PluralRuleType.Cardinal)
// ru.select_i64(21) == PluralCategory.One
// ru.select_i64(22) == PluralCategory.Few
// ru.select_i64(11) == PluralCategory.Many

let ar: fluent.PluralRules = fluent.PluralRules.new("ar", fluent.PluralRuleType.Cardinal)
// Supports all 6 CLDR categories: Zero, One, Two, Few, Many, Other
```

## Public API Overview

- **Parsing (`fluent-syntax`):** `fluent.parse`, `fluent.parse_with_errors`, `fluent.parse_runtime`, `fluent.ParseResult`, `fluent.ParseError`, `fluent.ParseErrorKind`, `fluent.ParseErrors`, `fluent.MAX_PARSE_DEPTH`
- **AST & Escapes:** `fluent.Resource`, `fluent.Entry`, `fluent.Message`, `fluent.Term`, `fluent.Attribute`, `fluent.Comment`, `fluent.Identifier`, `fluent.Pattern`, `fluent.PatternElement`, `fluent.Expression`, `fluent.InlineExpression`, `fluent.Variant`, `fluent.VariantKey`, `fluent.CallArguments`, `fluent.NamedArgument`, `fluent.Span`, `fluent.resource_eq_ast`, `fluent.resource_without_junk`, `fluent.unescape_unicode`, `fluent.unescape_unicode_into`
- **Canonical Serializer:** `fluent.serialize`, `fluent.serialize_with_options`, `fluent.serialize_into`, `fluent.SerializeOptions`
- **CLDR Plural Rules:** `fluent.Locale`, `fluent.PluralCategory`, `fluent.PluralRuleType`, `fluent.PluralOperands`, `fluent.PluralRules`
- **Values & Args:** `fluent.FluentValue`, `fluent.FluentNumber`, `fluent.NumberStyle`, `fluent.CurrencyDisplay`, `fluent.FluentArgs`, `fluent.format_number_into`, `fluent.format_value_into`
- **Bundle & Resolver (`fluent-bundle`):** `fluent.FluentBundle`, `fluent.FluentResource`, `fluent.FluentFn`, `fluent.TextTransform`, `fluent.ValueFormatter`, `fluent.FluentError`, `fluent.ResolverError`, `fluent.ReferenceKind`, `fluent.EntryKind`, `fluent.BundleErrors`, `fluent.MAX_PLACEABLES`, `fluent.builtin_number`, `fluent.builtin_datetime`, `fluent.bundle_from_ftl`

## Feature & Parity Matrix vs `projectfluent/fluent-rs`

| Area | Feature | Status |
|---|---|---|
| **Syntax & Parser** | Messages (`id = val` + `.attr`), Terms (`-id = val` + `.attr`), Comments (`#`, `##`, `###`, attachment `< 2` blank lines) | Full |
| **Syntax & Parser** | All placeable expressions: `StringLiteral` (`\"`, `\\`, `\uXXXX`, `\UXXXXXX`), `NumberLiteral`, `VariableReference`, `MessageReference`, `TermReference` (with attributes & call args), `FunctionReference`, `Select`, nested `Placeable` | Full |
| **Syntax & Parser** | Multiline common-indent stripping, blank-line preservation, CRLF normalization, leading-dot rules | Full |
| **Syntax & Parser** | Junk error recovery (`parse_with_errors`, `parse_runtime`) + anti-DoS depth guard (`MAX_PARSE_DEPTH = 128`) | Full |
| **Serializer** | Canonical 4-space layout, `*` indent tucking, comments, `SerializeOptions { with_junk }`, lossless AST roundtrip (including merged multiline patterns & CRLF) | Full |
| **Plural Rules** | Pure-Blood Unicode CLDR LDML operand calculation (`n`/`i`/`v`/`w`/`f`/`t`) + Cardinal & Ordinal rules across 45+ world locales (`en`, `pt`/`pt-BR`, `pt-PT`, `es`, `fr`, `de`, `it`, `nl`, `sv`, `ru`, `uk`, `pl`, `cs`, `sk`, `hr`, `sr`, `sl`, `ar`, `he`, `ro`, `lt`, `lv`, `cy`, `hi`, `bn`, `tr`, `ja`, `zh`, `ko`, etc.) | Full |
| **Bundle & Resolver** | `add_resource` (override reporting), `add_resource_overriding`, `has_message`, `get_message`, `format_pattern`, `write_pattern`, `format_message`, `format_attribute` | Full |
| **Bundle & Resolver** | Parameterized terms with strict lexical scoping isolation (`-term(arg: "val")`), term attributes as selectors | Full |
| **Bundle & Resolver** | Unicode BiDi isolation marks (`\u{2068}`/`\u{2069}`, default `true`, matching `fluent-rs` skip rules) | Full |
| **Bundle & Resolver** | Cycle detection (`ResolverError.Cyclic`) and Billion Laughs expansion limit (`MAX_PLACEABLES = 100`) | Full |
| **Built-ins & Hooks** | Built-in `NUMBER(...)` (`minimumFractionDigits`, `maximumFractionDigits`, `minimumIntegerDigits`, `useGrouping`, `type`, `style`, `currency`, `currencyDisplay`) and `DATETIME(...)` (ISO-8601 + Unix epoch, localized months/weekdays) | Full (exceeds `fluent-rs` built-ins) |
| **Built-ins & Hooks** | Custom functions (`register_function` / `add_function`), `set_transform`, `set_formatter` | Full |
| **Locale I18n Data** | Full ICU4X/CLDR `Intl.NumberFormat` locale-specific decimal/grouping separators and timezone conversion | Simplified (uses `.` decimal and `,` grouping by default; plug custom formatters via `set_formatter`; `DATETIME` formats UTC / naive timestamps) |
| **Resource Manager** | Multi-locale async bundle fallback & filesystem loading (`fluent-fallback`, `fluent-resmgr`) | Out of scope (`caps: []` pure core) |

## Limitations

- **Number formatting separators:** Default `NUMBER(...)` formatting uses `.` for the decimal separator and `,` when `useGrouping: "true"` is requested (consistent with `fluent-rs`'s default `FluentNumber::as_string` behavior). Applications requiring locale-specific decimal/grouping punctuation (e.g., `1.234,56` for `pt-BR`/`de`) can install a custom hook via `bundle.set_formatter(...)`.
- **`DATETIME` timezones & locales:** `DATETIME(...)` parses ISO-8601 strings and Unix epoch timestamps in UTC/naive wall time without IANA timezone database conversions, and ships built-in localized month/weekday tables for `en`, `pt`, `es`, `fr`, `de`, `ja`, and `zh` (with English fallback for other locales).
- **Non-capturing callbacks:** Because Blood `v0.0.26` stored `fn(...)` values are non-capturing function pointers, `register_function`, `set_transform`, and `set_formatter` accept plain function pointers.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `projectfluent/fluent-rs` (`fluent-bundle` 0.16.0) using identical fixtures, identical FNV-1a 64-bit output checksums (`5123061484299983279`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse a 12 KiB FTL 1.0 localization resource (85 messages, parameterized terms, attributes, multiline patterns, CLDR plurals), load an `en-US` `FluentBundle`, and format 240 messages/attributes with typed `FluentArgs`.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.074 ms/call | 0.100 ms/call | **Blood 1.34× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2144 KiB | 2468 KiB | -13% |
| **Native ELF binary** (stripped release) | 375.2 KiB | 514.1 KiB | -27% |
| **Release build time** (cold) | 3.2s | 9.0s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.137 ms/call | 0.147 ms/call | **Blood 1.07× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 268.1 KiB / **103.6 KiB** | 216.7 KiB / 84.3 KiB | +23% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 175.6 KiB / **84.2 KiB** | 150.7 KiB / 69.3 KiB | +21% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (2.28s) | — | 0 failed, 0 refused |

> **Honest note:** With small-map linear `FluentArgs` (`<= 8` entries, auto-promoting to `SecureMap`), zero-alloc inline `Scope`, cached CLDR `PluralRules`, and zero-clone variable/select resolution, Blood beats Mozilla's `fluent-rs` by **1.34× natively** (`0.074 ms` vs `0.100 ms`) and **1.07× faster in WASM32**, with -27% ELF and -13% RSS.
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

## License & Attribution

Licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
Independent pure-Blood implementation inspired by Mozilla's [`projectfluent/fluent-rs`](https://github.com/projectfluent/fluent-rs).
