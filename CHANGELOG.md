# Changelog — EasyTypeCastHelper

All notable changes to the **EasyTypeCastHelper** package are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-01

### Added
- Support for .NET 11: the package now ships builds for `net8.0`, `net10.0` and `net11.0`.
- XML documentation and a symbol package (`.snupkg`) are now included in the package.

### Changed
- The package license is declared as the SPDX expression `MIT` instead of an embedded license file, and
  no longer requires license acceptance on install.

### Fixed
- Invalid `cref` in the XML documentation of `ShortExtensions`.

## [1.0.2] - 2025-03-29

### Added
- `defaultValue` parameter on all nullable methods of `StringExtensions`.

### Fixed
- Added examples.
- Fixed code documentation.
- Updated README.
- Changed examples.

## [1.0.1] - 2025-03-27

### Fixed
- Fixed README.

## [1.0.0] - 2025-03-27

### Added
- Initial project setup.
- Core functionality for type casting helper.
