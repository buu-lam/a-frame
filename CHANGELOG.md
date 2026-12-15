# Changelog

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

The **major** number is the **minimum supported PHP version** (see "Versioning" in the README):
`74.x` = PHP 7.4+, `80.x` = PHP 8.0+, `82.x` = PHP 8.2+ (tested on 8.2 to 8.4).

## [82.0.0] - 2026-12-15

### Changed
- **Minimum PHP: 8.2** (`^8.2`), tested on 8.2, 8.3 and 8.4 (CI matrix).
- Development: PHPUnit 11 and test dependencies resolved for PHP 8.2.

### Fixed
- `glob` / `mkdir` tests: missing directory separator in the temporary path (failed on Linux).

### Documentation
- README: usage examples (`Str`, `Arr`, `Num`, `Variable`, DI container, requests, impure functions) and versioning rule.

## [80.0.0] - PHP 8.0+ series (branch `php8.0`)

Covers the code written between January and November 2024, which requires PHP 8.0 (`mixed` type, `str_contains`, etc.)
although `composer.json` wrongly declared `>=7.4`:
- `Arr`: `ArrayAccess`, `IteratorAggregate`, sorting (`sort`, `ksort`, `usort`, ...), `slice`, `find`, `chunk` / `unchunk`.
- `Str`: `length`, `copyTo` / `copyToDir`, `glob`, `fileSize`, `pregReplaceCallbacks`, `pregPick`.
- `Variable`: `register`, `apply`, `run`; shortcut functions `str()`, `arr()`, `num()`; plugins.
- **Minimum PHP: 8.0**, now correctly declared in `composer.json`.

## [74.x] - PHP 7.4+ series (branch `php7.4`)

- **74.2.0**: `Arr::merge` / `mergeRecursive` / `replace`, file utilities, `withExtension`, `printR`, `_()` accepts `null`.
- **74.1.0**: `Str`: `trim`, `base64`, file and search functions (`preg*`, `replace`), unit tests.
- **74.0.0**: `Variable`, `Str`, `Arr` and `Num` types, DI containers, request wrappers (`Get`, `Post`, `Cookie`, `Server`, `Session`), `System\Raw\*`.

Before that: `v3.0.0-alpha` (2022).
