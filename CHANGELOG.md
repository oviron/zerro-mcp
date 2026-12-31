# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Russian README and this changelog.

### Changed

- Updated npm and GitHub Actions dependencies.
- The documented Claude Code setup keeps the token out of the shell history.

### Fixed

- The documented `npx` command works with npm 12, which refuses packages from a URL without
  `--allow-remote=root`. The released package itself did not change.

## [0.1.2] - 2026-11-17

### Added

- The package ships `build/THIRD_PARTY_LICENSES.md` with the license texts of bundled packages.

### Changed

- Repeated write previews are faster.

### Fixed

- A malformed or partial ZenMoney answer is treated as an unknown outcome instead of a sync, so
  it can no longer confirm a write that was undone.
- A 4xx answer other than HTTP 408 stays a refusal even when its body is cut off.
- Writes are refused when Zerro's stored exchange rates are damaged.
- Envelopes named like object properties (`constructor`) are found.
- `get_envelopes` shows a named envelope even when Zerro would hide it.

## [0.1.1] - 2026-11-17

### Fixed

- Write tokens are built from row content instead of timestamps. ZenMoney reports every row's
  `changed` a second apart between requests, which made a valid confirm from another process
  look stale.

## [0.1.0] - 2026-11-17

### Added

- Read tools: `get_envelopes`, `get_month_summary`, `get_envelope_activity`, `get_goals` and
  `sync_data`.
- Write tools behind `ZERRO_MCP_WRITE`: `set_envelope_budget`, `move_envelope_funds` and
  `cover_overspend`, with preview tokens, a write lock, a journal and verification.
- Zerro's calculation core, vendored from `ardov/zerro` at commit `4e4b30f`.
- One self-contained `build/index.js` without runtime dependencies.

[Unreleased]: https://github.com/oviron/zerro-mcp/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/oviron/zerro-mcp/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/oviron/zerro-mcp/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/oviron/zerro-mcp/releases/tag/v0.1.0
