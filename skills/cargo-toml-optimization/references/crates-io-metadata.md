# crates.io Cargo.toml Metadata Reference

Load before publishing a crate, or when filling `categories`, `keywords`, `description` or `publish` in `[package]`.
License fields: `licenses.md`. Every other `[package]` field: `manifest.md`.

> _Captured 2026-07-10 (Rust/Cargo stable); manifest rules audited against the Cargo 1.99 docs, the category list not re-fetched. To update: re-fetch the source URL(s) below, then diff for changes._

Sources: https://crates.io/category_slugs | https://doc.rust-lang.org/cargo/reference/manifest.html

## categories and keywords

- At most 5 `keywords` (max 20 chars each, ASCII, first character alphanumeric, allowed characters letters, numbers, `_`, `-`, `+`) and 5 `categories`.
- A `categories` entry must exactly match a slug from https://crates.io/category_slugs (exact case; nested slugs use `::`, e.g. `development-tools::testing`). A non-matching slug must be corrected before publishing: use only exact slugs from that list.

## badges

Do not add `[badges]` to a new manifest: put badges in the README. crates.io no longer renders badges from `[badges]`, and the `maintenance` status is currently not used by crates.io either. Cargo still parses the field without a warning.

## publish Field

| value | behavior |
|-------|---------|
| omitted | package may be published to any registry (default) |
| `publish = false` | package cannot be published to any registry |
| `publish = ["registry-name"]` | package may only be published to the listed registry/registries |
| `version` omitted | package cannot be published: publishing requires a version |

Mark every internal package `publish = false`.

## crates.io Publish Requirements

Required or enforced by crates.io at publish time: `name` (alphanumeric, `-` or `_`, ASCII, first character alphabetic, max 64 chars, no reserved or Windows special names), `version` (SemVer, three numeric parts), `description`, and `license` OR `license-file` (`license` must be a valid SPDX 2.3 expression).

Every `[dependencies]` entry must resolve from crates.io: a `path` or `git` dependency needs a `version` as well; a git-only or other-registry dependency is rejected. `[dev-dependencies]` are exempt.

## Before and After Publishing

- `cargo package --list` shows the files that will ship. An `include` list replaces the gitignore rules entirely: check the list after adding one.
- A published version is permanent. `cargo yank` only stops new resolutions: it deletes nothing, and existing lockfiles keep building. A leaked secret must be revoked and rotated now; yanking does not remove it.
