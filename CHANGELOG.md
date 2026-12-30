# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-30

### Fixed

- Memory growth: the date formatters are now created once and reused. A new one at every call kept native memory that
  was freed too late for a container limited to 256 MB.

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for the United States only (`countries: ["US"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.1] - 2026-10-30

### Added

- Recalls in the United States from CPSC (consumer products), openFDA (food,
  drugs, medical devices) and NHTSA (vehicles by make, model and year, or by
  VIN decoded through vPIC): a device (recalls in 7 days, vehicle recall
  campaigns, latest recall), the `new_recall` scene trigger, the
  `read_recalls` scene action, the `recalls` widget and the `check_now`
  button.
- Each source read on its own schedule (3 to 24 h), one request at a time,
  with its own failures, pauses (429, 5xx) and copy under `/data`; a source
  that is not up to date is said, never counted as 0.
- VINs kept by Gladys as a secret field, sent only to NHTSA vPIC, never in
  the logs, the status nor `/data`.

[Unreleased]: https://github.com/LM1LC3N7/gladys-recalls-us/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-recalls-us/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-recalls-us/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-recalls-us/releases/tag/v0.1.1
