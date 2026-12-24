# Changelog

[简体中文](CHANGELOG.zh-CN.md)

Notable changes, grouped by version. Dates are release dates (UTC+8). Downloads and validation notes are on [GitHub Releases](https://github.com/sihuangtech/probelune-contracts/releases).

## [0.1.1] - 2026-11-03

The v0.1.1 source snapshot was refreshed on 2026-11-04.

### Added

- UDP checks with bounded text or hex payloads and optional response assertions.
- Shared check catalog that separates continuous monitors from one-off diagnostics, exposed as `GET /check-types`.
- Shared capability requirements, used for both scheduling and manual diagnostics.
- Availability history API with configurable lookback and cell duration for monitors and the public status page.
- Time, status, stage and node filters with pagination for raw monitor history.
- Optional `batch_id` and `monitor_id` on diagnostic jobs. Existing v1 clients can ignore these fields.

### Changed

- READMEs introduce all Probelune components and describe direct module fetching for the republished tags.

## [0.1.0] - 2026-11-03

### Added

- Protocol v1 models for continuous monitoring, node leases, one-off diagnostics and results.
- Check validation, stable run identifiers, CIDR access policy and DNS pinning.
- Optional `certificate_min_days` assertion (0 disables it, 1-365 days). Nodes must advertise `certificate_expiry` to receive these checks.
- Protocol and API documentation, JSON Schema and OpenAPI entry point.

### Notes

- The `v0.1.0` tag was republished. Existing public Go proxy and checksum records for the earlier tag cannot be replaced.

[0.1.1]: https://github.com/sihuangtech/probelune-contracts/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/sihuangtech/probelune-contracts/releases/tag/v0.1.0
