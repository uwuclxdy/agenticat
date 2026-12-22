# Cargo.toml Manifest & Targets Reference

Load when writing or reviewing `[package]` fields or what `cargo publish` ships.

> _Captured 2026-06-28 (Rust/Cargo stable). To update: re-fetch the source URL(s) below, then diff for changes._

> Sources: https://doc.rust-lang.org/cargo/reference/manifest.html, https://doc.rust-lang.org/cargo/reference/cargo-targets.html

## Forms to Get Right

```toml
[package]
name = "foo-sys"
version = "0.1.0"
edition = "2024"         # always set it: a manifest without `edition` compiles as 2015
rust-version = "1.85"    # bare version only: no `>=`, no `-nightly`
links = "foo"            # needs a `build.rs`; one package per `links` value in the whole graph
publish = false          # private package: blocks `cargo publish`

[lints]
workspace = true         # in every member: `[workspace.lints]` is never inherited implicitly (Rust 1.74+)
```

- Edition 2024 rejects the old aliases. Write `[package]`, `[dev-dependencies]`, `[build-dependencies]`, `default-features`, `crate-type`, `proc-macro`; never `[project]`, `[dev_dependencies]`, `default_features`.
- Do not write `authors`, `[badges]` or a per-target `edition`: all deprecated or unused.

## What `cargo publish` Ships

Patterns follow gitignore-style globbing. Cargo-specific behavior on top of that: sub-packages (dirs holding their own `Cargo.toml`) and `target/` are auto-excluded no matter what; `Cargo.toml`, a minimized `Cargo.lock` and the `license-file` target stay included regardless. Hidden dot-files outside git and git-ignored files are skipped only when `include` is not set: an `include` list turns gitignore filtering off, so it must name every file to ship. In an `include` list, `!pattern` negates (re-excludes) an earlier match.

Verify the result with `cargo package --list`.

Minimum required for publishing: `name`, `version`, `description`, `license` OR `license-file`. Field limits (name / keywords / categories) live in `crates-io-metadata.md`.
