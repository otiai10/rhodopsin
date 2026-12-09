---
date: 2026-12-09
kind: decision
principles: [lightweightness, transparency]
---

# Publish the crate to crates.io for each tagged release

**Date**: 2026-12-09
**Status**: Decided (#144); implemented in `Cargo.toml` and `.github/workflows/release.yml`.

## Decision

- From 0.4.1 on, each tag `vX.Y.Z` also publishes the `rhodopsin` crate to crates.io, so
  `cargo install rhodopsin --locked` installs the tagged version and library users can depend on
  `rhodopsin = "X.Y"`. Pre-1.0 versions are published too; the GitHub release stays marked
  pre-release, and the README keeps saying the implementation is early.
- The repository lives at `otiai10/rhodopsin` (transferred from `stellar-aiz/rhodopsin` on the
  same day); the crate's `repository` field points there.
- The crate contains only `src/`, `Cargo.toml`, `Cargo.lock`, `LICENSE`, and `README.md`
  (`include` in `Cargo.toml`). Tests, fixtures, examples, docs, and tools stay in the repository.
- The `crates-io` job in the release workflow authenticates with crates.io trusted publishing
  (`rust-lang/crates-io-auth-action`, pinned by commit SHA). Only that job has `id-token: write`;
  no long-lived token is stored in the repository. It runs after the tag guard and the bundle
  jobs pass, and skips a version crates.io already has.
- The first version (0.4.1) is published by hand from the tagged commit, because trusted
  publishing can only be configured for a crate that already exists.

## Why

- Platforms without a release ZIP (Intel macOS, Linux arm64) had only
  `cargo install --git`, which builds the default branch rather than a tagged version.
- Downstream tools want a short, version-pinned install command.
- A trusted-publishing token lives only for the job, so nothing can leak from repository
  secrets.

Canonical code: `Cargo.toml`, `.github/workflows/release.yml`.
