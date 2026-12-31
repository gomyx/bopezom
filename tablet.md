# qovaw

qovaw is a TypeScript utility that inspects measured quantities for candela trace issues and returns a precise exit code.

qovaw - candela trace for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx qovaw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare.

## Sample output

```
qovaw [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
qovaw [pass] quantity #2: floating-point rounding makes repeated unit conversion drift
qovaw [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
qovaw [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
qovaw [note] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
qovaw [repair] quantity #6: dimensionless ratios still need a stated base to compare
qovaw [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
qovaw [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
qovaw [note] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qovaw only handles candela trace for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
