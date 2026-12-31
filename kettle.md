# mowow

I wrote mowow after the third time snake watch in YAML documents broke a release; it is one TypeScript file.

mowow - snake watch for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mowow sample.yaml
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
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
mowow [pass] document #1: tabs are not allowed for indentation, only spaces
mowow [repair] document #2: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
mowow [note] document #3: anchors and aliases can expand exponentially (the billion la
mowow [pass] document #4: a document can hold several streams separated by ---
mowow [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
mowow [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

mowow only handles snake watch for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
