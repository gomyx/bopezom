# hiqaz

I wrote hiqaz after the third time dram fix in measured quantities broke a release; it is one TypeScript file.

hiqaz - dram fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx hiqaz sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
hiqaz [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
hiqaz [note] quantity #2: dimensionless ratios still need a stated base to compare
hiqaz [pass] quantity #3: floating-point rounding makes repeated unit conversion drift
hiqaz [pass] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
hiqaz [note] quantity #5: the abbreviation m can mean metre or minute depending on con
hiqaz [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
hiqaz [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
hiqaz [note] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hiqaz only handles dram fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
