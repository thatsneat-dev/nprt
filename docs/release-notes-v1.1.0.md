# Release Notes: v1.1.0

**Summary:** Propagation netgraph, clearer failed checks, Go 1.27.5 with
security fixes

## Overview

This release adds an optional `--netgraph` view that shows how a PR moves
through the nixpkgs branches, makes failed channel checks easier to read,
and moves the project to Go 1.27.5. The Go upgrade fixes 29
vulnerabilities in the standard library that earlier builds were exposed to.

## Features

### Propagation Netgraph

- **`--netgraph` flag**: Appends a compact git-log-style graph below the
  channel table, showing the path the PR's merge commit follows from its base
  branch and a fan-out of the remaining checked channels
- **Glyphs**: `◆` marks the PR's merge commit, `●` (green) a channel that
  contains the PR, `○` (red) a channel it has not reached yet, and `?`
  (yellow) a channel whose check could not be completed
- **Branch head commits**: Present channels show their 12-character branch
  HEAD SHA, clickable in terminals that support OSC 8 hyperlinks. Pending and
  unknown channels leave the cell blank, since that HEAD says nothing about
  the PR
- **No extra wait**: Each channel's branch HEAD lookup runs concurrently with
  its compare request, so the graph's data adds no sequential round-trips
- `--netgraph` cannot be combined with `--json`

### Clearer Failed Checks

- Channels whose check fails (for example, a GitHub rate-limit 403) show `?`
  in the table, and the underlying error is summarized once below it with the
  number of affected channels

### Version Flag

- **`-v` short flag**: Added as an alias for `--version`, and both now work in
  any position on the command line
- **Local builds**: `make build` outside CI now stamps the version as
  `<VERSION>-<short git SHA>` instead of `<VERSION>-dev`

## Breaking Changes

- `--version` now prints only the version number (`1.1.0`) instead of
  `nprt version 1.1.0`. Update scripts that parse the old output.

## Security

- **Go 1.27.5**: `go.mod` now requires Go 1.27.5 (previously 1.25.5). This
  fixes 29 standard library vulnerabilities reported by `govulncheck` in
  `net/http`, `crypto/tls`, `crypto/x509`, `net/url`, `net/textproto`,
  `encoding/asn1`, and `net`, including GO-2026-7052, GO-2026-7051,
  GO-2026-7049, GO-2026-6859, and GO-2026-6809
- **Dependencies**: Updated `go.uber.org/zap` to v1.28.0 and
  `go.uber.org/multierr` to v1.11.0

## Packaging

### Nix Flake

- Updated `nixpkgs` and `flake-parts` inputs; the package and devShell now
  build with Go 1.27.5
- Added default package and app outputs, so `nix run github:thatsneat-dev/nprt`
  and `nix profile install github:thatsneat-dev/nprt` work as the README
  describes

### CI and Tooling

- Added a GitHub Actions workflow that runs version bump and release notes
  checks, formatting, `go vet`, `golangci-lint`, `govulncheck`, and tests on
  pull requests to `main`
- Added a release workflow: when a commit lands on `main` with a `VERSION`
  that has no tag yet, it tags that commit and publishes a GitHub release
  whose body is `docs/release-notes-v<VERSION>.md`
- Added `make version-check` and `make release-notes-check` targets

## Testing

- Added netgraph rendering tests covering propagation paths, fan-out,
  present/pending/unknown glyphs, and blank SHAs for non-present channels
- Added tests for the failed-check summary in the table renderer

## Documentation

- Documented `--netgraph`, its glyph legend, the failed-check summary, and
  `-v` in `docs/USAGE.md` (manpage source) and the README
- Described how PRs propagate through `staging`, `staging-next`, `master`,
  and the unstable and stable channel branches
- README now lists Go 1.27.5 as the minimum version for `go install`
