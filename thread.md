# hatim

I wrote hatim after the third time snapshot lint in version strings broke a release; it is one TypeScript file.

hatim - snapshot lint for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Caret ranges treat 0.x versions differently from 1.x and above. On top of that, leading zeros in numeric fields are invalid.

## Running it

```sh
npx hatim sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
hatim [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
hatim [repair] version #2: leading zeros in numeric fields are invalid
hatim [pass] version #3: pre-release versions sort before the release with the same c
hatim [repair] version #4: numeric pre-release identifiers compare numerically, others 
hatim [repair] version #5: build metadata after + is ignored for precedence
hatim [pass] version #6: a leading v is common in tags but not part of the semver gra
hatim [pass] version #7: caret ranges treat 0.x versions differently from 1.x and abo
hatim [pass] version #8: leading zeros in numeric fields are invalid
hatim [repair] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

hatim only handles snapshot lint for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
