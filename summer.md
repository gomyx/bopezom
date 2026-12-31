# pacek

I wrote pacek after the third time volt count in measured quantities broke a release; it is one TypeScript file.

pacek - volt count for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx pacek sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
pacek [repair] quantity #1: dimensionless ratios still need a stated base to compare
pacek [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
pacek [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
pacek [pass] quantity #4: floating-point rounding makes repeated unit conversion drift
pacek [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
pacek [repair] quantity #6: the abbreviation m can mean metre or minute depending on con
pacek [note] quantity #7: dimensionless ratios still need a stated base to compare
pacek [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
pacek [pass] quantity #9: Fahrenheit-Celsius conversion has an offset, so ratios do no
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
