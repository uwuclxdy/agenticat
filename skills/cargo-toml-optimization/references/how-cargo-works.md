# Cargo: Build Scripts & Cargo.lock

Load when writing `build.rs`, or for `Cargo.lock` and CI-lock questions.

> _Captured 2026-06-28 (Rust/Cargo stable), audited against the Rust/Cargo 1.99 docs. To update: re-fetch the source URL(s) below, then diff for changes._

Sources: https://doc.rust-lang.org/cargo/reference/build-scripts.html, https://doc.rust-lang.org/cargo/reference/build-cache.html

- Commit `Cargo.lock`, for libraries too; never list it in `.gitignore`. In CI build with `--locked`: without it a changed requirement silently rewrites the lock; with it a missing or stale lock is an error.
- `build.rs` runs before its package. Cargo's variables (`OUT_DIR`, `TARGET`, `CARGO_CFG_*`) exist only when the script runs: read them with `std::env::var`, never `env!`. Branch on the `CARGO_CFG_*` variables, never on `cfg!` / `#[cfg]` (those describe the host).
- Write only inside `OUT_DIR`, and overwrite fully: Cargo never empties it between builds. Pull the file into the crate with `include!(concat!(env!("OUT_DIR"), "/hello.rs"));`, never `mod hello;`.
- `cargo::KEY=VALUE` needs Rust 1.77+; `cargo:KEY=VALUE` is the legacy form, kept only for an older MSRV.
- Print `rerun-if-changed` for every input file and `rerun-if-env-changed` for every user variable read (`CC`): with none, Cargo re-runs the script whenever any file in the package changes.
- Emit `rustc-link-search` before the `rustc-link-lib` that needs it: instruction order becomes linker-argument order.
- Build scripts can only access `[build-dependencies]`, not `[dependencies]` or `[dev-dependencies]`.
