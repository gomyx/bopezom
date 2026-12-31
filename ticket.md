# sotuk

sotuk is a TypeScript utility that inspects version strings for nightly report issues and returns a precise exit code.

sotuk - nightly report for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sotuk sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Leading zeros in numeric fields are invalid. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Questions

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
sotuk [note] version #1: leading zeros in numeric fields are invalid
sotuk [repair] version #2: numeric pre-release identifiers compare numerically, others 
sotuk [pass] version #3: a leading v is common in tags but not part of the semver gra
sotuk [note] version #4: build metadata after + is ignored for precedence
sotuk [repair] version #5: pre-release versions sort before the release with the same c
sotuk [repair] version #6: caret ranges treat 0.x versions differently from 1.x and abo
sotuk [repair] version #7: leading zeros in numeric fields are invalid
sotuk [repair] version #8: numeric pre-release identifiers compare numerically, others 
sotuk [pass] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
