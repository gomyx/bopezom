# gomij

gomij is a TypeScript utility that inspects YAML documents for mapping watch issues and returns a precise exit code.

gomij - mapping watch for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Anchors and aliases can expand exponentially (the billion laughs pattern). On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx gomij sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
gomij [pass] document #1: anchors and aliases can expand exponentially (the billion la
gomij [repair] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gomij [note] document #3: the Norway problem: unquoted NO, off and y become booleans u
gomij [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
gomij [repair] document #5: a document can hold several streams separated by ---
gomij [pass] document #6: tabs are not allowed for indentation, only spaces
gomij [note] document #7: anchors and aliases can expand exponentially (the billion la
gomij [pass] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
gomij [repair] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

gomij only handles mapping watch for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
