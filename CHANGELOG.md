# Changelog

All notable changes to this repository are documented here. This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and the repository's version tags.

## [Unreleased]

## [v0.4.0] - 2026-11-26

### Changed

- Narrowed this repository to preserved Android client files; build tooling, workflows, and tests were moved out of this repository.

## [v0.3.0] - 2026-11-26

### Added

- Documented the original Android v1.0.4 client and the available APK editions and release information.
- Added Android compatibility fixes for the AR alert dialog and screenshot storage.

### Changed

- Reorganized the project into separate game, tools, builds, and server repositories.
- Replaced the mock server with the separate `tomoserver` project and added support for offline APKs using `tomoffline`.

### Fixed

- Resolved the character dialogue bubble softlock in scripts `376.sk` and `421.sk`.

## [v0.0.1] - 2026-11-26

### Fixed

- Resolved the character dialogue bubble softlock in scripts `376.sk` and `421.sk`.

### Added

- Preserved the original Android v1.0.4 client as the base for the project's archival and revival work.

[Unreleased]: https://github.com/bringbacktomotoru/game/compare/v0.4.0...HEAD
[v0.4.0]: https://github.com/bringbacktomotoru/game/releases/tag/v0.4.0
[v0.3.0]: https://github.com/bringbacktomotoru/game/compare/v0.0.1...v0.3.0
[v0.0.1]: https://github.com/bringbacktomotoru/game/releases/tag/v0.0.1
