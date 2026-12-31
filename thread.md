# qaqil

qaqil is a TypeScript utility that inspects DNS records for flags count issues and returns a precise exit code.

qaqil - flags count for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. Trailing dots make a name absolute; without one it may be completed with a search domain. On top of that, TXT records longer than 255 bytes are split into several strings.

## Running it

```sh
npx qaqil sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
qaqil [pass] record #1: trailing dots make a name absolute; without one it may be co
qaqil [repair] record #2: TXT records longer than 255 bytes are split into several str
qaqil [repair] record #3: a CNAME cannot coexist with other records at the same name
qaqil [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
qaqil [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
qaqil [repair] record #6: wildcard records do not match names that exist with other ty
qaqil [pass] record #7: trailing dots make a name absolute; without one it may be co
qaqil [pass] record #8: TXT records longer than 255 bytes are split into several str
qaqil [pass] record #9: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qaqil only handles flags count for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
