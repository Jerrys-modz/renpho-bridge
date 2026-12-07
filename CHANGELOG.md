# Changelog

All notable changes are listed here. To publish a release, run the **Cut release** workflow (Actions tab →
Cut release → Run workflow) with a version such as `0.3.0`. It turns the `## Unreleased` section below into
that version's entry (or writes one from the commit subjects if there is none), bumps `package.json`, tags
`v0.3.0`, creates the GitHub release and publishes the Docker image tags.

Pushing a tag such as `v0.3.0` by hand still works: the Release workflow creates the GitHub release and the
Docker workflow publishes the image tags.

## Unreleased


## 0.2.0 - 2026-12-07

### Added
- `RENPHO_AREA_CODE` sets the two-letter area used at login (default `US`), so accounts outside the US can sign in.
- When a request fails with `fetch failed`, the log now includes the underlying network cause.

### Fixed
- Login no longer fails with RENPHO error -114: the `appVersion` and `platform` headers are always sent.
- The Docker image is published again: GHCR needs a lowercase name (`ghcr.io/jerrys-modz/renpho-bridge`).

### Changed
- The image is based on `node:25-alpine` (was `node:22-alpine`).
- arm64 images are built on native runners instead of under QEMU.
- Updated dev dependencies and GitHub Actions.

## 0.1.0 - 2026-10-05

### Added
- Sync of RENPHO smart tape measure and scale data into SparkyFitness through `POST /api/health-data`.
- Initial full-history sync, then a rolling window of recent days (`SYNC_DAYS`, default 3).
- Test mode (`--dry-run` / `TEST_MODE`), `--debug`, and `--list-devices`.
- Device selection with `SYNC_DEVICES` and `SCALE_TABLES`; inch support for custom sites with `LENGTH_UNIT`.
- Saved RENPHO session token to avoid logging the phone app out on every sync.
- Docker image (amd64/arm64) published to GHCR, with a compose file.
- Retries with backoff for temporary failures, Docker `HEALTHCHECK`, healthchecks.io-style pings and
  ntfy-style failure/recovery alerts.

### Fixed
- 19-digit RENPHO user ids are kept exact instead of being rounded by JSON parsing.
- Muscle and bone mass use the field meanings verified against the RENPHO app.
