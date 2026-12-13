# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

For contribution conventions — commit-message format, atomic commits, code layout, and
more — follow the guidelines in [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Code Review Rules

When reviewing a pull request, follow the rules in [`.github/AI_REVIEW.md`](.github/AI_REVIEW.md).

## Project Overview

zcheapstr provides `CheapStr`, an immutable, cheaply cloneable string type with borrowed, static,
and shared (`Arc`-backed) variants, similar to `Cow<'_, str>` but specialized for strings. It's a
single-crate, `no_std` library (only requires `alloc`), extracted from and re-exported by the
zvariant crate.

## Conventions

- **Commit emoji**: copy the emoji that starts a commit message byte for byte from gimoji's
  [`emojis.json`](https://raw.githubusercontent.com/zeenix/gimoji/refs/heads/main/emojis.json)
  rather than typing it: some end with an invisible variation selector (U+FE0F), and commitlint
  fails CI where the summary line doesn't start with one of them, byte for byte.
- **Formatting**: `cargo +nightly fmt` (the repo's `.rustfmt.toml` uses nightly-only options).
- **MSRV**: 1.87.
- **Line length**: 100 chars, in code and docs alike.
- **Changelog**: `CHANGELOG.md` is managed by [release-plz] — do not hand-edit it. Write a good
  commit message and release-plz will generate the entry at release time.
- **Changelog-skip trailer**: end a commit message with a `Changelog: skip` git trailer to
  keep it out of the user-facing changelog (use for AI-workflow artifacts such as design docs
  and implementation plans).

[release-plz]: https://release-plz.ieni.dev/
