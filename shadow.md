# qilag

I wrote qilag after the third time stable lint in version strings broke a release; it is one TypeScript file.

qilag - stable lint for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: caret ranges treat 0.x versions differently from 1.x and above, while leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qilag sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
qilag [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
qilag [repair] version #2: leading zeros in numeric fields are invalid
qilag [repair] version #3: build metadata after + is ignored for precedence
qilag [repair] version #4: pre-release versions sort before the release with the same c
qilag [pass] version #5: numeric pre-release identifiers compare numerically, others 
qilag [repair] version #6: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
