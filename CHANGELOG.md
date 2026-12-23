# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.0] - 2026-12-23

### Added

- `XNO` now maps to the Nano sign `Ӿ` (U+04FE)

## [2.1.0] - 2026-12-12

This release changes the symbol returned for nine existing codes. If you
depend on the previous values, pin `currency-symbols<2.1`.

### Fixed

- `XBT` now maps to the Bitcoin sign `₿` (U+20BF) instead of `Ƀ`, matching
  `BTC` ([#52](https://github.com/arshadkazmi42/currency-symbols/issues/52))
- `PEN` now maps to `S/` instead of `S/.` (the symbol since the 2015 rename
  from "nuevo sol" to "sol")
- `KGS` now maps to `сом` and `UZS` to `soʻm`; both previously returned the
  Bulgarian lev abbreviation `лв`
- `CUP` now maps to `$` instead of the Philippine peso sign `₱`
- `BOB` now maps to `Bs` instead of `$b`
- `TMT` now maps to `m` instead of `T`

### Changed

- `SAR` now maps to the Saudi riyal sign (U+20C1, Unicode 17.0) instead of
  `﷼`, and `AED` to the UAE dirham sign (U+20C3, Unicode 18.0) instead of
  `د.إ`. Both signs are new and need recent fonts to display

## [2.0.7] - 2026-12-10

### Fixed

- `BTC` now maps to the Bitcoin sign `₿` (U+20BF) instead of the Thai baht
  sign `฿`
  ([#52](https://github.com/arshadkazmi42/currency-symbols/issues/52))

## [2.0.6] - 2026-08-01

### Changed

- Refreshed the PyPI project page (README): documented case-insensitive
  lookups and `None` for unknown codes, live CI badge, Python 3.9+ / typed /
  zero-dependency notes ([#49](https://github.com/arshadkazmi42/currency-symbols/pull/49))

No functional changes.

## [2.0.5] - 2026-07-19

### Added

- `XCG` (Caribbean guilder, replaces ANG), `ZWG` (Zimbabwe Gold), `ZWN`, `ZWR` ([#40](https://github.com/arshadkazmi42/currency-symbols/pull/40))
- `requires-python >= 3.9` metadata, `py.typed` (PEP 561) marker and runtime `__version__` ([#46](https://github.com/arshadkazmi42/currency-symbols/pull/46))

### Changed

- Currency map is sorted alphabetically by currency code ([#40](https://github.com/arshadkazmi42/currency-symbols/pull/40))
- Packaging migrated from `setup.py` to `pyproject.toml` ([#46](https://github.com/arshadkazmi42/currency-symbols/pull/46))

## [2.0.4] - 2025-05-16

### Added

- `CLF`, `CNH`, `DEM`, `FRF`, `SLE`, `VES`, `XAG`, `XAU`, `XDR`, `ZMK`, `ZMW`, `ZWL` ([#38](https://github.com/arshadkazmi42/currency-symbols/pull/38))

## [2.0.3] - 2022-07-10

### Changed

- Moved CI from Travis to GitHub Actions

## [2.0.2] - 2022-03-29

### Added

- `KZT` (₸)
- Release documentation (`RELEASE.md`)

### Changed

- Added static typing, docstrings and flake8 linting

## [2.0.1] - 2021-10-04

Older releases predate this changelog; see the
[git history](https://github.com/arshadkazmi42/currency-symbols/commits/master)
and [PyPI release history](https://pypi.org/project/currency-symbols/#history).

[Unreleased]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.2.0...HEAD
[2.2.0]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.7...v2.1.0
[2.0.7]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/arshadkazmi42/currency-symbols/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/arshadkazmi42/currency-symbols/releases/tag/v2.0.1
