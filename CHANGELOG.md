# Changelog

All notable changes to `scitex-math` are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.2] - 2027-01-01

- Release files are now built in an environment without network access.
  The code is unchanged.

## [0.1.1] - 2026-12-31

- Find the parity helpers’ API reference on Read the Docs and in the
  bundled HTML docs. The bundle leaves out fonts and build caches.
- PyPI releases use trusted publishing and require passing pull request checks.

## [0.1.0]

- Initial release. Hosts `to_even` and `to_odd`, the integer-parity
  helpers previously exported by `scitex-gen`. Pure-stdlib core, zero
  runtime dependencies.
