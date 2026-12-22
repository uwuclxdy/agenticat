# rustc Codegen Options (`-C` Flags) Reference

Load when a build needs a `-C` flag no profile key covers, or when setting `rustflags`, `target-cpu`, `target-feature` or PGO.
Prefer a `[profile.*]` key wherever one exists; reach for `rustflags` only for the rest. Every flag, value and default: `rustc -C help` (removed or renamed flags are marked there, e.g. `inline-threshold`, `no-stack-check`).

> _Captured 2026-06-28 (Rust/Cargo stable). To update: re-fetch the source URL below, then diff for changes._

> Source: https://doc.rust-lang.org/rustc/codegen-options/index.html

## `target-cpu` and `target-feature`

- `rustc --print target-cpus` lists the recognized CPU names for the current target, `rustc --print target-features` its feature flags. Both accept `--target <triple>`.
- `target-cpu=native` detects the host CPU at compile time and activates all its supported extensions: the binary SIGILLs on CPUs lacking those features. Never use for distributed binaries; local dev config only.
- A global `target-feature=+...` is unsafe in a shipped binary: undefined behavior on a CPU without the feature. Enable it per function with `#[target_feature(enable = "avx2")]` and call it behind a runtime check with a fallback (Rust 1.27+): `if is_x86_feature_detected!("avx2") { unsafe { f() } } else { g() }`. Only a caller that itself enables `avx2` may skip the check. Or build only for CPUs you control.
- `+crt-static` is the canonical way to get a fully static binary on musl targets:

```sh
RUSTFLAGS="-C target-feature=+crt-static" cargo build --target x86_64-unknown-linux-musl
```

## PGO Workflow

PGO requires two compile passes plus a profdata merge step. Pass `--target` in both passes so `RUSTFLAGS` stays off build scripts and proc macros.

1. Instrument: `RUSTFLAGS="-C profile-generate=/tmp/pgo-data" cargo build --release --target x86_64-unknown-linux-gnu`
2. Run representative workloads so the instrumented binary writes `.profraw` files to `/tmp/pgo-data/`.
3. Merge: `llvm-profdata merge -output=/tmp/pgo-data/merged.profdata /tmp/pgo-data/*.profraw` (`llvm-profdata` ships with LLVM; or `rustup component add llvm-tools-preview`, binary at `$(rustc --print sysroot)/lib/rustlib/<host>/bin/llvm-profdata`).
4. Final build: `RUSTFLAGS="-C profile-use=/tmp/pgo-data/merged.profdata" cargo build --release --target x86_64-unknown-linux-gnu`
