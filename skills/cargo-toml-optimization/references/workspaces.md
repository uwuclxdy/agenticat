# Cargo Workspaces, Resolver, and Features

Load when editing a `[workspace]` table, choosing a `resolver`, or designing `[features]`.

> _Captured 2026-06-28 (Rust/Cargo stable), audited against the Rust/Cargo 1.99 docs. To update: re-fetch the source URL(s) below, then diff for changes._

Sources: [workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html) | [resolver](https://doc.rust-lang.org/cargo/reference/resolver.html) | [features](https://doc.rust-lang.org/cargo/reference/features.html)

## Pitfalls Worth Keeping

- A virtual workspace with no `resolver` key defaults to resolver `"1"`: set `resolver = "3"` (edition 2024) or `"2"` (edition 2021) explicitly under `[workspace]`. The resolver value in a member or a dependency is ignored (Cargo warns if it differs).
- `[workspace.lints]` is never inherited implicitly: every member needs its own `[lints] workspace = true`, or it silently keeps the default lint levels.
- `[workspace.package]` inheritance: `license-file` and `readme` paths are relative to the workspace root, not the member crate; inherited `include` and `exclude` are relative to the member's package root.
- A member entry with `{ workspace = true }` may add only `optional`, `features` and, in an edition 2024 package on Rust 1.99+, `default-features`; any other key (`version`, `git`, `path`, `registry`) is ignored with a warning.
- `required-features` on a target skips the target when the feature is off, instead of erroring. Only `[[bin]]`, `[[bench]]`, `[[test]]` and `[[example]]` honor it; on `[lib]` it has no effect.
