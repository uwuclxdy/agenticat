# Rust `cfg(...)` Reference: Cargo Target Configuration

Load when writing a `[target.'cfg(...)']` table in `Cargo.toml` or `.cargo/config.toml`, a `#[cfg(...)]` on a target property, or picking a target triple.

> _Captured 2026-07-10 (Rust/Cargo stable), audited against the Rust/Cargo 1.99 docs. To update: re-fetch the source URL(s) below, then diff for changes._

Sources: https://doc.rust-lang.org/reference/conditional-compilation.html | https://doc.rust-lang.org/rustc/platform-support.html

## Rules for `[target]` Tables

- Gate on target properties only. `feature`, `test`, `debug_assertions`, `proc_macro` and build-script cfgs never match in a `[target.'cfg(...)']` table (`Cargo.toml` or `.cargo/config.toml`): the entry never applies.
- An exact triple works too: `[target.<triple>.dependencies]`.
- `[target.'cfg(...)'.build-dependencies]` matches the HOST platform; `dependencies` match the target.
- In `build.rs`, read `CARGO_CFG_TARGET_OS` and friends: `cfg!` there describes the host.

## Listing Them Yourself

```bash
# All known target triples
rustc --print target-list

# cfg keys and values rustc would set for a given target
rustc --print cfg
rustc --print cfg --target aarch64-unknown-linux-gnu

# Available CPU variants for a target
rustc --print target-cpus --target x86_64-unknown-linux-gnu

# All target features for a target (with + enabled, - disabled defaults)
rustc --print target-features --target x86_64-unknown-linux-gnu
```

These commands reflect the exact rustc version installed, making them the canonical source of truth for any given toolchain.

## Custom `cfg` Names

A cfg name rustc does not expect triggers the `unexpected_cfgs` lint. Declare it from `build.rs` with `cargo::rustc-check-cfg=cfg(has_foo)` (Cargo 1.80+), or statically:

```toml
[lints.rust]
unexpected_cfgs = { level = "warn", check-cfg = ['cfg(has_foo)'] }
```

Cargo declares every `[features]` cfg itself: never re-declare those.
