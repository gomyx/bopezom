# macus

I wrote macus after the third time minttl report in DNS records broke a release; it is one TypeScript file.

macus - minttl report for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx macus sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N records |
| `-` | read from stdin |

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name.

## Sample output

```
macus [repair] record #1: SPF allows at most 10 DNS lookups during evaluation
macus [repair] record #2: TTLs are cached by resolvers, so lowering one takes effect o
macus [repair] record #3: trailing dots make a name absolute; without one it may be co
macus [note] record #4: wildcard records do not match names that exist with other ty
macus [repair] record #5: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
