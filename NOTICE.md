# Third-Party Notices and Attribution

This package (`fluent`) is an independent, clean-room implementation of
Mozilla Project Fluent (FTL 1.0) — syntax parser, typed AST, canonical FTL
serializer, Unicode CLDR cardinal and ordinal plural rules, and `FluentBundle`
message resolver — written in pure Blood (`v0.0.26`).

## Upstream Reference Studied

- **Project:** `fluent-rs` (`fluent-syntax`, `fluent-bundle`)
- **Repository:** <https://github.com/projectfluent/fluent-rs>
- **Commit studied:** `0f87afb` (`0f87afbbc3fe7d20c61a3fc75cb5d0e123aefdda`)
- **Original License:** Dual-licensed under Apache License 2.0 OR MIT License
- **Original Copyright:** Copyright 2017 Mozilla and Project Fluent contributors

The FTL 1.0 grammar edge cases, multiline pattern common-indent stripping,
Junk error recovery, canonical serializer layout, Unicode BiDi isolate marks
(`\u{2068}`/`\u{2069}`), parameterized term scoping, cycle detection,
Billion Laughs placeable limits (`MAX_PLACEABLES = 100`), and syntax/bundle
fixture test cases were studied from `projectfluent/fluent-rs` and
re-implemented idiomatically in pure Blood (`caps: []`, `0 unsafe`, zero
external dependencies, `std.SecureMap` for HashDoS resistance).

## Specification References

- **Fluent Syntax Specification (FTL 1.0):** <https://github.com/projectfluent/fluent> (Apache-2.0)
- **Unicode CLDR Plural Rules (LDML Part 3, Language Plural Rules):** <https://unicode.org/reports/tr35/tr35-numbers.html#Language_Plural_Rules> (Unicode-3.0; specification rules studied for cardinal/ordinal operand calculation and locale categories; no third-party code copied)
