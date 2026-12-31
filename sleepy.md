# qafaj

I wrote qafaj after the third time noon count in dates and durations broke a release; it is one TypeScript file.

qafaj - noon count for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx qafaj sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
qafaj [note] timestamp #1: the IANA time zone database changes several times a year
qafaj [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
qafaj [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
qafaj [pass] timestamp #4: adding a month to January 31 has no single right answer
qafaj [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
qafaj [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
qafaj [repair] timestamp #7: the IANA time zone database changes several times a year
qafaj [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qafaj only handles noon count for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
