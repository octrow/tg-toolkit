# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `on_truncated` callback for `scan_messages`, `collect` and `read_messages`: called when `max_scan` cuts a scan, so a caller can keep its old cursor.

## [0.1.4] - 2026-11-05

### Changed

- README refreshed: shorter, plain language.
- Logic map (`docs/logic-map.md`), findings plan and a sync test added; contributor docs point to them.
- Lint fixes: `datetime.UTC` alias, sorted `__all__`, no `setattr` with a constant, no useless `return`.
- GitHub Actions dependencies bumped.

## [0.1.3] - 2026-10-15

### Changed

- README images get phone-width variants, so text stays readable on a 390px screen.

## [0.1.2] - 2026-10-15

### Changed

- README redesign: light/dark SVG hero and diagram, badges; images use absolute URLs so they render on PyPI.

### Added

- MIT license, community files, CI, security and scorecard workflows.

## [0.1.1] - 2026-10-15

### Added
- PyPI metadata: README as the project description, license, project URLs, classifiers.

## [0.1.0]

### Added

- Telethon user-session reading with incremental scans and FloodWait handling.
- Telegram Desktop export conversion.
- Dependency-free Bot API push and best-effort desktop notifications.
