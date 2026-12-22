# Rust Cargo.toml: License Fields Reference

Load when setting `license` or `license-file` in `[package]`, or when writing or checking an SPDX expression.

> _Captured 2026-07-10 (Rust/Cargo stable), audited against the Rust/Cargo 1.99 docs. To update: re-fetch the source URL(s) below, then diff for changes._

Sources: [manifest: license fields](https://doc.rust-lang.org/cargo/reference/manifest.html) | [SPDX license list](https://spdx.org/licenses/) | [SPDX 2.3 expression grammar](https://spdx.github.io/spdx-spec/v2.3/SPDX-license-expressions/)

- `license` is an SPDX 2.3 expression; crates.io validates it at publish time. Identifiers must be in exact canonical case (`MIT`, `Apache-2.0`; crates.io rejects `mit` with an `unknown term` parse error); operators `OR` / `AND` / `WITH` are matched case-insensitively. GNU licenses carry `-only` or `-or-later`; `GPL-2.0+` and bare `LGPL-2.1` are deprecated spellings. With neither `license` nor `license-file`, crates.io rejects the publish.
- `license-file` skips SPDX validation, and the named file is always included in the published crate. With a plain `license`, the license texts are metadata only: you must ship the text files yourself - with an `include` list, `LICENSE-*` files are not auto-included, so list them and verify with `cargo package --list`.
- In a workspace member, `license-file.workspace = true` makes the path relative to the workspace root.
- The Rust convention is `license = "MIT OR Apache-2.0"`: Apache-2.0 adds a patent grant, MIT restores GPLv2 compatibility.
