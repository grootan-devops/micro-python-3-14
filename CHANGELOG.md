# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] - 2026-12-24

### Added

- Initial optimized CPython 3.14 Buildah image, based on [`grootan-devops/micro-root`](https://github.com/grootan-devops/micro-root)
  `1.2.4` and Python `3.14.11`, following the `micro-python-3-12` structure.
- GitHub Actions build, smoke-test, security-scan, and release workflows on `github-ci-library` `1.6.0`.
- Renovate annotation for `python/cpython` pinned to the `3.14.x` series, so Renovate only
  proposes 3.14 patch updates instead of the newest upstream release.
- Suppressed `CVE-2023-49092` in `ignored-cves.yml`: the `rsa` 0.9.x crate is bundled in the
  upstream `uv` binary and no `uv` release ships the fixed `rsa` 0.10.x yet.
