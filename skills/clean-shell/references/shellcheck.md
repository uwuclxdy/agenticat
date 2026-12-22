# ShellCheck Configuration

## Field Reality

Healthy shell code runs ShellCheck near default: rare directives, each with a reason, not a blanket-exclusion `.shellcheckrc` or a script full of `disable=`.

## `.shellcheckrc`

ShellCheck looks for `.shellcheckrc` (or `shellcheckrc`) in the script's directory, then walks up through parent directories. If none is found it falls back to `~/.shellcheckrc` / `$XDG_CONFIG_HOME/shellcheckrc`. `--norc` skips discovery; `--rcfile PATH` forces one (editors/LSPs that shell out inherit this).

Severity has no rc key. Gate it with `-S`/`--severity` on the invocation, not in the file.

Minimal, defensible:
```
shell=bash
source-path=SCRIPTDIR
external-sources=true
enable=quote-safe-variables
enable=check-unassigned-uppercase
```

Don't blanket-`disable=` a list of codes with no per-line reason attached.

## Inline Directives

```sh
# shellcheck key=value key=value
command-or-block
```

Placement decides scope: a directive before the first command in the file is file-wide; anywhere else it applies only to the command or block immediately below it (a function, a loop, a brace group).

Every `disable=` carries a same-line reason comment.

In 0.11.0 the `source=` target must match a file on the command line verbatim. A directive saying `lib.sh` against an invocation spelling `scripts/lib.sh` reads as SC1091 on an existing file. Run the gate from the directory whose spelling the directives use.

`shell=` works inline too, for files with no shebang (sourced libraries, `.bashrc` fragments):
```sh
# shellcheck shell=bash
```

## Codes Worth Touching

| code | means | honest fix | when disable is legitimate |
|---|---|---|---|
| SC1090 / SC1091 | can't follow a non-constant or missing source | add `# shellcheck source=path` | path is runtime-only; use `source=/dev/null` |
| SC2034 | variable appears unused | check for a typo or dead assignment | variable is consumed only by the file that sources this one |
| SC2154 | variable referenced but never assigned | assign it, or check the actual name | variable comes from a sourced config file ShellCheck can't see |

Disabling any of these without one of those reasons is hiding a real bug, not documenting an exception.

## Severity, Exit Codes, Output

Exit codes: `0` clean, `1` issues found, `2` a file could not be processed, `3` bad invocation syntax, `4` bad option value. CI should fail on any non-zero exit, not just `1`. The `-S` floor decides what "issues found" means for that exit code too: an issue filtered out by `-S` neither prints nor triggers `1`. Verify with a throwaway low-severity-only script before trusting `-S warning` alone to gate CI.

In 0.11.0 a code's severity is fixed in ShellCheck's own database: SC2086 (unquoted expansion) and SC2029 (ssh remote command interpolation) sit at `info`. A `-S warning` gate neither prints them nor fails on them. Name the codes a floor ungates before trusting it.

## CI

```sh
shopt -s globstar
shellcheck -S warning **/*.sh
shfmt -d .
```
`shellcheck` catches correctness, `shfmt -d` catches formatting drift. Run both; fail on either.

`shfmt` reads `.editorconfig` upward from each target file, then `$HOME/.editorconfig`. A gate green only via a HOME-level editorconfig reds every file on a runner or a fresh clone with none. Pin the indent (`shfmt -d -i 2 .`) or commit an `.editorconfig` beside the scripts.
