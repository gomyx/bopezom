# wucew

I wrote wucew after the third time metadata guard in version strings broke a release; it is one TypeScript file.

wucew - metadata guard for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wucew sample.semver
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
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## What it catches

- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
wucew [note] version #1: pre-release versions sort before the release with the same c
wucew [note] version #2: numeric pre-release identifiers compare numerically, others 
wucew [pass] version #3: leading zeros in numeric fields are invalid
wucew [pass] version #4: build metadata after + is ignored for precedence
wucew [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
wucew [repair] version #6: a leading v is common in tags but not part of the semver gra
wucew [note] version #7: pre-release versions sort before the release with the same c
wucew [repair] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
