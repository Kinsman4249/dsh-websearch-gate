# Changelog

## [Unreleased]

## [0.4.0] - 2026-12-31

### Changed

- Local package version now tracks release tags (0.3.1 for v0.3.1); release workflow validates and stamps npm plugin versions.

## [0.3.1] - 2026-12-29

### Changed

- Regression-tested on DSH 0.4.0-rc.2 macOS desktop on 2026-12-29 and added the rc.2 row to the README DSH compatibility table.

## [0.3.0] - 2026-12-29

### Added

- locale display metadata (`locale/en.json`, `locale/zh.json`) and package exports/files for `locale/*.json`.

## [0.2.6] - 2026-12-28

## [0.2.5] - 2026-12-27

## [0.2.4] - 2026-12-27

### Changed

- Updated README.md compatibility table and Compatibility section to personal testing only: DSH 0.4.0-rc.1 macOS desktop and Linux web 0.3.0-rc.4/rc.5; removed the upstream 0.2.1-rc.5 baseline claim.
- Updated LICENSE copyright holder and package.json author to Kinsman4249/Ethan Antonio while preserving upstream attribution.

## [0.2.3] - 2026-12-27

### Changed

- Added a `## Pinning for cybersecurity` note to README.md explaining that upstream fork joyee1ee/dsh-websearch-gate commit ceb0392 (package 0.1.0) is pinned for cybersecurity reasons and the automated tooling chain checks downloaded upstream code.
- Genericized README install, manual-install, and uninstall directions with direct GitHub and local-clone options using `<profile>`, `<path-to-repo>`, and `<profile-dir>` placeholders.

## [0.2.2] - 2026-12-27

### Changed

- Added upstream attribution link to README.md naming joyee1ee/dsh-websearch-gate.

## [0.2.1] - 2026-12-27

### Changed

- Added a `## DSH compatibility` table to README.md mapping tested DSH versions to release/branch and verification notes.

## [0.2.0] - 2026-12-27

### Changed

- Added a "Changes in this fork" section to README.md highlighting the package rename, English-only rewrite, icon addition, local fork changes, and release history.
- Added template scaffolding: `.github/workflows/release.yml` (bundles `.tar.gz` and `.zip` release assets), `lint-ascii.yml`, issue templates, PR template, `.gitattributes`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.

## [0.1.0] - 2026-12-27

### Added

- Added icon.svg and wired icon metadata and exports.

### Changed

- Renamed the package to `@Kinsman4249/dsh-websearch-gate`; updated the bundle row, client module id, package metadata, and README install, manual bundle, and uninstall commands.
- Rewrote README.md in English-only direct voice.

## [0.1.0-local.1] - 2026-12-25

### Added

- Created the Kinsman4249 fork at upstream commit `ceb0392`, package version
  0.1.0.
- Committed local client/index changes: module id matches package name, labels
  cover search and fetch, deny list covers web_search/web_fetch/web_research,
  and bash/pwsh network commands are inspected.
