# bejew

I wrote bejew after the third time sidereal diff in dates and durations broke a release; it is one TypeScript file.

bejew - sidereal diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: epoch timestamps can be seconds, milliseconds or microseconds, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx bejew sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
bejew [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
bejew [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
bejew [repair] timestamp #3: adding a month to January 31 has no single right answer
bejew [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
bejew [note] timestamp #5: the IANA time zone database changes several times a year
bejew [note] timestamp #6: leap seconds exist in UTC but most systems ignore them
bejew [pass] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
bejew [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bejew only handles sidereal diff for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
