# AnyDB Documentation Repository

Unified multilingual documentation repository for AnyDB, centrally hosting `i18n/` source files and translations for the main engine and satellite repositories to prevent large volumes of translation files from bloating code repositories.

## Directory Mapping

The `i18n` directories at the root of each code repository and within sub-crates are relative symlinks pointing to the corresponding paths in this repository:

- [anydb](https://atomgit.com/anydb/anydb): `anydb/i18n` and `anydb/<layer>/<crate>/i18n`
- [compat](https://atomgit.com/anydb/compat): `compat/i18n`
- [bench](https://atomgit.com/anydb/bench): `bench/i18n`
- [ref](https://atomgit.com/anydb/ref): `ref/i18n`

## Translation and Generation

Run `i18n-site` at the repository root (reads `i18n.nt` at the root, scans `./**/i18n` with `zh` as the source language), then run `bun x mdt .` in each code repository to generate the latest `README.md` from `README.mdt`.
