# jotfmt

[![CI](https://github.com/port1991/jotfmt/actions/workflows/ci.yml/badge.svg)](https://github.com/port1991/jotfmt/actions/workflows/ci.yml)

Format, validate and convert JSON and TOML from one small command-line tool, with line:column diagnostics and CI-friendly check modes.

jotfmt is an independent project by zatoshi.dev, built with the Blood programming language. It is not affiliated with or endorsed by the Blood project.

## Features

- Pretty-prints JSON (2-space indent by default, `--indent N`, `--tabs`) and minifies it (`-m`).
- Formats TOML while keeping every comment, using Blood's `toml` package formatter.
- `--sort-keys` sorts object keys in JSON and table keys in TOML.
- Converts JSON to TOML and TOML to JSON (`--to toml`, `--to json`).
- Validates with `--check`: prints `file:line:col: error: ...` plus the source line and a caret.
- `--check-formatted` exits 1 when a file is not already formatted, for CI.
- Works on many files at once, on standard input and standard output, and rewrites files in place with `-i`.
- Detects the format from the file extension, or from the content when reading standard input.
- `--toml 1.0` checks TOML against the strict TOML 1.0 rules (default is TOML 1.1).

## How it differs from the official Blood tools

Blood ships two official tools for these formats:

- [`btoml`](https://github.com/anomalyco/blood/tree/dev/apps/btoml) validates, queries (`--get`), edits (`--set`, `--del`) and formats TOML, and can print TOML as tagged JSON.
- [`bjq`](https://github.com/anomalyco/blood/tree/dev/apps/bjq) is a jq-compatible JSON processor.

jotfmt does not query or edit. It focuses on the everyday format / validate / convert loop across **both** formats: one command formats JSON or TOML, `--check` validates either, and `--to` converts between them in both directions. Use `btoml` when you need path queries or comment-preserving edits, and `bjq` when you need jq filters.

## Install

Install Blood 0.0.26:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
```

Then build:

```sh
git clone https://github.com/port1991/jotfmt
cd jotfmt
blood pkg fetch
blood build jotfmt.main -o jotfmt
```

## Usage

```
usage: jotfmt [OPTIONS] [FILE...]

  -f, --from json|toml|auto   input format (default: by extension, else auto-detect)
  -t, --to json|toml          output format (default: same as input)
  -c, --check                 validate only; print line:col diagnostics, write nothing
      --check-formatted       exit 1 if any input is not already formatted
  -m, --minify                compact JSON output
      --indent N              JSON indent width, 0-16 (default 2)
      --tabs                  indent JSON with tabs
      --sort-keys             sort object keys (JSON) or table keys (TOML)
  -i, --in-place              rewrite each FILE with the result
      --toml 1.0|1.1          TOML spec version to accept (default 1.1)
  -h, --help                  show this help
  -V, --version               show version
```

The sample files are in [`examples/`](examples/).

Format JSON:

```console
$ jotfmt examples/package.json
{
  "name": "demo-app",
  "version": "1.2.0",
  "private": true,
  "scripts": {
    "test": "blood test",
    "build": "blood build"
  },
  "engines": {
    "blood": ">=0.0.26"
  },
  "keywords": [
    "blood",
    "cli"
  ]
}
```

Minify from standard input:

```console
$ cat examples/package.json | jotfmt -m
{"name":"demo-app","version":"1.2.0","private":true,"scripts":{"test":"blood test","build":"blood build"},"engines":{"blood":">=0.0.26"},"keywords":["blood","cli"]}
```

Convert JSON to TOML:

```console
$ jotfmt --to toml examples/package.json
name = "demo-app"
version = "1.2.0"
private = true
keywords = ["blood", "cli"]

[scripts]
test = "blood test"
build = "blood build"

[engines]
blood = ">=0.0.26"
```

Convert TOML to JSON with `jotfmt --to json examples/server.toml`. Format TOML and keep comments with `jotfmt examples/server.toml`.

Validate several files (exit code 1 when any file is invalid):

```console
$ jotfmt --check examples/package.json examples/server.toml examples/broken.json examples/broken.toml; echo $?
examples/package.json: ok (json)
examples/server.toml: ok (toml)
examples/broken.json:4:19: error: expected a JSON value, found Token.CloseList at 4:19 (byte 56)
  |
4 |   "deps": ["toml",]
  |                   ^
examples/broken.toml:2:8: error: expected a value
  |
2 | port = 
  |        ^
1
```

Check formatting in CI:

```console
$ jotfmt --check-formatted examples/package.json examples/server.toml; echo $?
examples/package.json: not formatted
examples/server.toml: not formatted
1
$ jotfmt -i examples/package.json examples/server.toml   # rewrite in place
```

Exit codes: 0 ok, 1 invalid input or not formatted, 2 usage or I/O error.

## Conversion notes

- TOML to JSON: date-times become strings. `inf`, `-inf` and `nan` become the strings `"inf"`, `"-inf"` and `"nan"`, because JSON has no such numbers.
- JSON to TOML: the root must be an object. `null`, duplicate keys and integers outside the 64-bit signed range are errors that name the path, for example `$.a[1].b`.
- JSON to TOML: nested objects become `[tables]`, arrays of objects become `[[arrays of tables]]`, and strings that are valid TOML date-times are written as date-times.
- Number text is kept as written when formatting JSON (`1.50` stays `1.50`).

## Tests

```sh
blood check
blood lint
blood test
```

The suite has 23 unit tests covering JSON rendering (indent, tabs, minify, sorting, escaping), TOML formatting, conversion in both directions and its error cases, format detection, diagnostics with line and column, and option parsing.

## Limits

- No JSON querying or editing, and no TOML path queries or edits (see `bjq` and `btoml`).
- JSON with comments or trailing commas is rejected, as in standard JSON.
- `--in-place` cannot be combined with `--to` or `--check`.
- Input must be UTF-8.

## License

MIT. See [LICENSE](LICENSE).
