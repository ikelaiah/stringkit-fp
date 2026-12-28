<p align="center">
  <img src="assets/stringkit-fp-banner.svg" alt="StringKit-FP — a toolkit for working with text" width="100%" />
</p>

# StringKit-FP

[![Free Pascal](https://img.shields.io/badge/Free%20Pascal-3.2.2-blue.svg)](https://www.freepascal.org/)
[![Lazarus](https://img.shields.io/badge/Lazarus-4.0+-blue.svg)](https://www.lazarus-ide.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)
[![CI](https://github.com/ikelaiah/stringkit-fp/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ikelaiah/stringkit-fp/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/Version-1.9.4-blueviolet.svg)](https://github.com/ikelaiah/stringkit-fp/releases/tag/v1.9.4)
[![Part of FP Toolkit](https://img.shields.io/badge/part%20of-FP%20Toolkit-1D3EC2.svg)](https://ikelaiah.github.io/fp-toolkit/)

Practical string handling for Free Pascal and Lazarus: cleaning, identifier case conversion, validation, encoding, regex extraction, approximate matching, and readability helpers. It has no third-party runtime dependencies.

## Learn StringKit-FP

- [Online Documentation](https://ikelaiah.github.io/stringkit-fp/) — browsable HTML documentation with search, themes, and offline archives.
- [Beginner Guide](https://ikelaiah.github.io/stringkit-fp/start/beginner-guide.html) — installation and the first useful calls.
- [Recipes](https://ikelaiah.github.io/stringkit-fp/start/recipes.html) — complete, compiled programs with expected output.
- [Cheat Sheet](https://ikelaiah.github.io/stringkit-fp/start/cheat-sheet.html) — compact API reminder.
- [API Reference](https://ikelaiah.github.io/stringkit-fp/reference/api-overview.html) — find the right area quickly.

The repository [documentation index](docs/index.md) links to all beginner guides, topic guides, contracts, and helper references.

## Quick start

Add `src/` to your project’s unit search path, then:

```pascal
program FirstStringKitCall;

{$mode objfpc}{$H+}

uses
  StringKit;

begin
  Writeln(TStringKit.ToSnakeCase('HelloWorld'));
end.
```

Compile from the repository root with:

```text
fpc -Fusrc first_stringkit_call.pas
```

It prints `hello_world`; the same program is checked as [a documentation example](examples/documentation/00_first_stringkit_call.pas).

For Lazarus, open `packages/lazarus/stringkit_fp.lpk`, compile it, then select **Use → Add to Project**. You can instead add `src/` under **Project Options → Compiler Options → Paths → Other Unit Files**.

## Static and helper calls

The static API is the simplest starting point:

```pascal
Clean := TStringKit.Trim(' hello ');
```

Add `StringKitHelper` if you prefer the equivalent helper spelling:

```pascal
Clean := ' hello '.Trim;
```

They use the same implementation. Read [Static API vs helper API](docs/guides/static-vs-helper.md) before opting into selective `SK_*` helper flags.

## Important contracts

- `SubString` uses Pascal 1-based indexing.
- Current classification, case conversion, and encoding behaviour is largely byte/ASCII-oriented, not Unicode grapheme-aware.
- Validators are practical syntax checks, not complete RFC validation or reachability checks.
- `PercentEncode` uses `%20` for spaces; `FormURLEncode` and legacy `URLEncode` use `+`.
- Prefer `TryHexDecode`, `TryDecode64`, and `TryFromRoman` when malformed input is expected.

See [Contracts and limitations](docs/reference/contracts-and-limitations.md) and [Encoding](docs/guides/encoding.md) for the details.

## Verification

On a system with FPC 3.2.2 and [DocSprout](https://github.com/ikelaiah/docsprout) installed:

```text
python tools/test_docs_examples.py
python -m docsprout check
python -m docsprout audit --strict
```

The library suite, documentation examples, and documentation site are validated by GitHub Actions on Ubuntu and Windows. See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance and [CHANGELOG.md](CHANGELOG.md) for release history.

## Documentation site

The documentation site is built with [DocSprout](https://github.com/ikelaiah/docsprout). Markdown lives in [`README.md`](README.md) and `docs/`; [`docs/layout.json`](docs/layout.json) controls the published pages and navigation, and [`docs/docsprout.json`](docs/docsprout.json) holds the project identity, the teal colour preset, the banner, and the homepage cards.

Install DocSprout and preview the site locally:

```text
python -m pip install "https://github.com/ikelaiah/docsprout/archive/refs/tags/v1.21.3.zip"
python -m docsprout serve
```

Build the static site and, when you need a portable copy, the deterministic offline archive with its SHA-256 sidecar:

```text
python -m docsprout build --output build/docs-site --release <release> --offline-archive build/artifacts/stringkit-fp-docs-<release>.zip
```

Version history restarts with the DocSprout pipeline, so the published site documents the current release until a new `docs/versions.json` history is introduced. The `Publish documentation` workflow validates and builds the site on every published release and on manual dispatch, deploys it to GitHub Pages, and uploads the offline ZIP as a build artifact.

## License

[MIT](LICENSE.md)
