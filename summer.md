# jafad

I wrote jafad after the third time litre diff in measured quantities broke a release; it is one TypeScript file.

jafad - litre diff for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Running it

```sh
npx jafad sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Floating-point rounding makes repeated unit conversion drift. On top of that, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Dimensionless ratios still need a stated base to compare.
- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
jafad [repair] quantity #1: floating-point rounding makes repeated unit conversion drift
jafad [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
jafad [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
jafad [repair] quantity #4: dimensionless ratios still need a stated base to compare
jafad [note] quantity #5: the abbreviation m can mean metre or minute depending on con
jafad [pass] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
jafad [pass] quantity #7: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
