# hikif

hikif is a TypeScript utility that inspects measured quantities for mebibyte scan issues and returns a precise exit code.

hikif - mebibyte scan for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/bopezom/releases) and [wiki](https://github.com/gomyx/bopezom/wiki)

## Getting it

```sh
npm install github:gomyx/bopezom
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hikif sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. KB means 1000 bytes and KiB means 1024, and tools mix them freely. On top of that, dimensionless ratios still need a stated base to compare.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
hikif [repair] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
hikif [note] quantity #2: dimensionless ratios still need a stated base to compare
hikif [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
hikif [pass] quantity #4: US customary and imperial gallons differ by about 20 percent
hikif [repair] quantity #5: floating-point rounding makes repeated unit conversion drift
hikif [note] quantity #6: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hikif only handles mebibyte scan for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
