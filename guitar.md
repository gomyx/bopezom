# wiwah

wiwah is a TypeScript utility that inspects YAML documents for keyorder count issues and returns a precise exit code.

wiwah - keyorder count for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wiwah sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---.

## Sample output

```
wiwah [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
wiwah [pass] document #2: anchors and aliases can expand exponentially (the billion la
wiwah [note] document #3: tabs are not allowed for indentation, only spaces
wiwah [repair] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
wiwah [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
wiwah [note] document #6: a document can hold several streams separated by ---
wiwah [pass] document #7: the Norway problem: unquoted NO, off and y become booleans u
wiwah [pass] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
