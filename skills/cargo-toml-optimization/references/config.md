# .cargo/config.toml Reference

Load when editing `.cargo/config.toml` or a `CARGO_*` variable: linker, `rustflags`, wrappers, registries, `[env]`, aliases.
Official source: https://doc.rust-lang.org/cargo/reference/config.html

## Gotchas Worth Keeping

- Cargo walks up from **cwd** (the invocation's current directory, not the workspace root), loading every `.cargo/config.toml` along that ancestor chain then `$CARGO_HOME`; put shared config in the workspace-root `.cargo/config.toml`.
- `rustflags` has four mutually exclusive sources, first match wins: `CARGO_ENCODED_RUSTFLAGS` env, `RUSTFLAGS` env, target tier (`[target.<triple>]` and matching `[target.'cfg(...)']`, joined), `[build].rustflags` fallback. An exported `RUSTFLAGS` therefore switches off every `rustflags` key in config.
- With `--target`, target-tier rustflags do not reach build scripts and proc-macros (host artifacts); without `--target` they reach every rustc invocation, so pass `--target` whenever the flags are target-only.
- Never put a registry token in `config.toml`: a committed token is a leaked credential. Use `cargo login` (paste at the prompt; saved to `$CARGO_HOME/credentials.toml`) or `CARGO_REGISTRY_TOKEN` in CI (`CARGO_REGISTRIES_<NAME>_TOKEN` for a named registry). `cargo login <token>` is deprecated since 1.86.
- `linker = "rust-lld"` alone fails on `x86_64-unknown-linux-gnu` (`unable to find library -lc`); use `linker = "clang"` with `link-arg=-fuse-ld=lld`, or the default driver with rustup's bundled lld: `-C link-arg=-B<sysroot>/lib/rustlib/x86_64-unknown-linux-gnu/bin/gcc-ld` and `-C link-arg=-fuse-ld=lld`.
- `[http] debug = true` logs all HTTP activity and can hold auth tokens: redact before sharing.
- CI warning gate: Cargo 1.97+ `[build] warnings = "deny"` in `.cargo/config.toml`, or `CARGO_BUILD_WARNINGS=deny`; before 1.97 use `cargo clippy -- -D warnings`.
